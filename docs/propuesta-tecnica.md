# Propuesta Técnica — Plataforma AI SRE para Monitoreo e Investigación de Incidentes

**Cliente:** [Banco — pendiente]
**Fecha:** 2026-11-25
**Estado:** Borrador para revisión interna
**Alcance:** 9 clusters Kubernetes (OpenShift OCP + EKS AWS)

---

## 1. Resumen ejecutivo

El banco necesita reducir el tiempo de detección y resolución de incidentes en sus 9 clusters Kubernetes (OpenShift y EKS), donde hoy la alerta llega pero la investigación del causa raíz es manual. Se propone desplegar **Robusta** (plataforma AI SRE con el agente HolmesGPT): un agente ligero por cluster que agrupa alertas duplicadas, investiga cada incidente con contexto completo (logs, métricas, eventos, cambios de configuración) y entrega causa raíz, blast radius y fix sugerido a Slack/Teams.

**Por qué encaja:**
- Soporte oficial y documentado para **OpenShift** (SCC baseline) y **EKS** — las dos plataformas del banco, sin excepciones.
- Un solo mecanismo de instalación (Helm) para los 9 clusters; heterogeneidad resuelta en los values.
- **SOC 2**, read-only por defecto, audit trail en cada paso, opción de despliegue self-hosted y BYO LLM — requisitos típicos de compliance bancario.
- Arquitectura multi-cluster nativa: todos los clusters reportan a una sola plataforma con vista unificada.

---

## 2. Problema actual

| Aspecto | Situación hoy |
|---------|---------------|
| Detección | Alertas de Prometheus/AlertManager disponibles, sin agrupación ni enriquecimiento |
| Investigación | Manual: un ingeniero reconstruye el contexto (logs, eventos, métricas) por cada alerta |
| Ruido | Alertas duplicadas generan fatiga; incidentes reales se pierden en el volumen |
| Conocimiento | Cada investigación se reparte en personas; no hay memoria de incidentes resueltos |
| Escalabilidad | 9 clusters hoy + EKS a futuro multiplican el volumen de alertas sin multiplicar el equipo |

**Resultado:** MTTD/MTTR elevados, dependencia de personas específicas, y riesgo operacional al crecer la flota.

---

## 3. Solución propuesta

### 3.1 Arquitectura

```
┌─ Cluster OCP / EKS ─────────────────────────┐
│  Agente Robusta (Helm chart)                 │
│  ├── Runner (playbooks, enriquecimiento)     │
│  ├── HolmesGPT (investigación AI)            │
│  └── Kubewatch (eventos de Kubernetes)       │
│  Lee: Prometheus, AlertManager, logs, pods   │
└──────────────┬──────────────────────────────┘
               │ webhook saliente (TLS)
┌──────────────▼──────────────────────────────┐
│  Plataforma Robusta                          │
│  ├── Agrupación de alertas en incidentes     │
│  ├── Investigación AI con memoria            │
│  ├── UI: triage, timeline, evidencia         │
│  └── Slack / Teams / PagerDuty / webhooks    │
└─────────────────────────────────────────────┘
```

### 3.2 Flujo operativo

1. Alerta disparada (Prometheus/AlertManager o cualquier fuente).
2. Robusta **agrupa** duplicados en un incidente único.
3. HolmesGPT **investiga automáticamente**: logs, eventos, métricas, cambios recientes.
4. Entrega al canal de Slack/Teams: **causa raíz, blast radius, fix sugerido**.
5. Escala a humano solo cuando no puede resolver; el equipo empieza desde una respuesta, no desde una alerta cruda.
6. Los resultados quedan **memorizados**: el mismo problema no se investiga dos veces.

### 3.3 Componentes por cluster

| Componente | Rol | Nota |
|------------|-----|------|
| `robusta` Helm chart | Agente in-cluster completo | Mismo chart para OCP y EKS; solo cambian values |
| HolmesGPT | Agente de investigación AI | Incluido en el chart (o install Holmes-only sin runner) |
| Conector Prometheus/AlertManager | Ingesta de alertas y queries | Se apunta al Prometheus de cada distribución |
| Sink Slack/Teams | Entrega de incidentes | Configurado una vez por plataforma |

---

## 4. Requisitos por plataforma

### 4.1 OpenShift (OCP) — guía dedicada de Robusta

| Requisito | Detalle |
|-----------|---------|
| Values | `openshift.enabled: true`, `createScc: true` |
| Prometheus | Ruta de `openshift-monitoring`: `oc get routes -n openshift-monitoring prometheus-k8s` |
| AlertManager | Ruta de `openshift-monitoring`: `oc get routes -n openshift-monitoring alertmanager-main` |
| Permisos | **Baseline SCC es suficiente** para todas las investigaciones (HolmesGPT), KRR, log analysis, alert correlation |
| Privileged SCC | NO requerido (solo aplica a 3 playbooks clásicos de debug irrelevantes para HolmesGPT) |
| Restricción | No instalar en el proyecto default de OpenShift — namespace dedicado p.ej. `robusta` |

**Acción del banco:** aprobar creación del SCC baseline para el ServiceAccount de Robusta (trámite de seguridad/operaciones OCP).

### 4.2 EKS (AWS)

| Requisito | Detalle |
|-----------|---------|
| Instalación | Estándar: `helm install robusta/robusta` con el mismo `generated_values.yaml` |
| Prometheus | Soporta Prometheus in-cluster, **AWS Managed Prometheus (AMP)** y CloudWatch como fuentes |
| Identidad | `--set clusterName=<nombre-único>` por cluster |
| Futuro | Cero rediseño: cada cluster EKS nuevo = un helm install más |

### 4.3 Multi-cluster (los 9 clusters)

- Una sola cuenta Robusta para todos los clusters.
- Un único `generated_values.yaml` compartido (contiene secretos — protegerlo según práctica del banco).
- Nombre único de cluster por instalación — es como la plataforma los distingue en la UI.

---

## 5. Opciones de despliegue (para compliance)

| Opción | Datos salen del banco | Modelo LLM | Plan |
|--------|----------------------|------------|------|
| **SaaS** (regiones US/EU/AP) | Alertas/investigaciones van a infra de Robusta | Robusta-hosted o BYO key | Free tier para empezar; paid tiers |
| **VPC dedicada** | Dentro de infra propia en cloud | A definir | Enterprise |
| **Self-hosted total** | Nada sale; air-gapped viable | **BYO LLM key** (podés deshabilitar modelos de Robusta del todo) | Enterprise (contacto directo) |

**Garantías de la plataforma (aplican a todas las opciones):**
- SOC 2 audítico (reporte disponible bajo NDA).
- **Read-only por defecto** — enforcement via IAM/RBAC; remediación automática es opt-in explícito.
- **Audit trail en cada paso**: toda query, log y conclusión queda registrada y reproducible.
- **Nunca entrenan con tus datos** — los datos se usan solo para responder las preguntas del incidente.

> Para un banco: la opción self-hosted con LLM propio es la que cierra de entrada cualquier objeción de residencia de datos. Pedir cotización de las tres opciones para comparar costo.

---

## 6. Pricing — datos conocidos

**No hay precios públicos listados.** Todo es quote-based. Datos de referencia obtenidos:

| Fuente | Dato |
|--------|------|
| Página oficial pricing | "Contact us" / book a call — sin montos publicados |
| AWS Marketplace (listing público) | **USD 30.000 / 12 meses** (Robusta SRE Agent — HolmesGPT Enterprise); private offer posible vía sales |
| Free tier | SaaS gratis para empezar (alertas builtin, automation engine, routing, multi-cluster básico) |
| Trial | 14 días |
| Modelo de valor | Pago por incidente investigado, no por alerta (su calculadora asume ~USD 2,50/investigación como benchmark DIY) |
| Self-hosted | Solo enterprise plan (contacto support@robusta.dev) |

**Implicación para 9 clusters:** el listing de USD 30k/año es un punto de partida publicado, pero el precio final para 9 clusters (especialmente con opción self-hosted) debe cotizarse. **Acción:** solicitar quote explicitando: 9 clusters, mezcla OCP+EKS, opción self-hosted + BYO LLM, y roadmap EKS.

---

## 7. Riesgos y mitigaciones

| Riesgo | Impacto | Mitigación |
|--------|---------|------------|
| Adquisición por Freshworks (anunciada 28-oct-2026) | Incertidumbre de roadmap para clientes standalone | Preguntar en la cotización: compromisos a clientes existentes, continuidad de HolmesGPT (es CNCF sandbox, MIT — no desaparece), cláusula de salida en el contrato |
| Aprobación de SCC en OCP | Retraso de despliegue | Iniciar trámite de seguridad OCP en paralelo desde el día 1; el baseline SCC no requiere privileged |
| Datos hacia SaaS | Objeción de compliance | Ofrecer self-hosted + BYO LLM como opción primaria en la propuesta |
| Vendor lock-in | Dependencia | HolmesGPT es open source (MIT/CNCF): la capa de investigación es portable; export de datos disponible (Alert Export API) |
| Calidad de investigación AI | Falsos positivos/negativos | Piloto con 1 cluster y 2-4 semanas de medición antes del rollout total |
| Falta de precios públicos | Incertidumbre de costo | Cotización formal + comparar contra alternativas (ver §8) |

---

## 8. Alternativas evaluadas (benchmark)

| Alternativa | Fortaleza | Debilidad vs Robusta |
|-------------|-----------|----------------------|
| DIY (Claude + MCPs) | Flexibilidad total | Sin agrupación: paga por investigar cada alerta (su benchmark: ~100× más caro), sin memoria, sin UI |
| Datadog / Dynatrace / New Relic | Observabilidad amplia | No son AI SRE de investigación; precio por host se dispara con 9 clusters |
| Akmatori | Self-hosted simple, open source | Menor profundidad en K8s, ecosistema más chico |
| HolmesGPT standalone (OSS) | Gratis, MIT, CNCF | CLI sin UI, sin agrupación ni triage automático — la plataforma es la que aporta eso |

---

## 9. Plan de implementación (propuesto)

| Fase | Duración | Entregable |
|------|----------|------------|
| **0. Cotización y aprobación** | 2-3 semanas | Quote de Robusta (3 opciones de deploy), aprobación de seguridad (SCC OCP), decisión de plan |
| **1. Piloto** | 2-4 semanas | 1 cluster OCP + 1 cluster EKS (o 2 OCP): agente instalado, alertas fluyendo, métricas de MTTD/MTTR vs baseline |
| **2. Rollout** | 2-4 semanas | Remaining clusters (misma plantilla Helm, `clusterName` único c/u), sinks Slack/Teams por equipo |
| **3. EKS a futuro** | continuo | Proceso repetible: helm install + values → cluster visible en la plataforma |
| **4. Operación** | continuo | Revisión mensual de incidentes agrupados, tuning de ruido, onboarding de equipos |

### Criterios de aceptación del piloto

- [ ] Alertas de al menos 1 cluster OCP y 1 EKS llegan agrupadas a Slack/Teams
- [ ] HolmesGPT entrega causa raíz con evidencia en ≥80% de incidentes de prueba (nodo caído, pod CrashLoop, disco lleno)
- [ ] Ningún dato sensible sale del perímetro definido en la opción elegida
- [ ] Audit trail verificable de cada investigación
- [ ] MTTD/MTTR medido vs baseline pre-piloto

---

## 10. Próximos pasos

1. **Técnico (inmediato):** pedir demo + cotización a Robusta informando 9 clusters OCP/EKS y las 3 opciones de despliegue.
2. **Seguridad (paralelo):** iniciar revisión de SCC baseline en OCP y cuestionario de vendor security al banco.
3. **Legal/comercial (paralelo):** revisar contrato considerando la adquisición por Freshworks (cláusulas de continuidad y salida).
4. **Decisión:** comparar cotización vs alternativas y ejecutar fase piloto.

---

*Documento en borrador — completar: nombre del cliente, inventario exacto de los 9 clusters (versión OCP/EKS, Prometheus por cluster), resultados de la cotización, y aprobaciones de seguridad/legal.*
