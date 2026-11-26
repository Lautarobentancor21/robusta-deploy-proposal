# Pitch — Agente AI SRE para los clusters del banco

> **Boceto de venta** — para pulir antes de llevar al banco. La propuesta técnica detallada está en [`propuesta-tecnica.md`](propuesta-tecnica.md); este documento es el relato de venta.

---

## La frase de venta

> **"Preguntale a tu infraestructura. El agente te responde con evidencia — y te avisa por los canales de tu equipo antes de que el problema escale."**

---

## El problema en 30 segundos

- **9 clusters** (OpenShift + EKS a futuro), equipos de guardia acotados.
- Las alertas llegan, pero **sin contexto**: mil alertas, cinco problemas reales, y nadie sabe cuál es cuál sin investigar a mano.
- Cada incidente = alguien reconstruye el relato (logs, eventos, métricas, "¿qué cambió ayer?") — **horas de diagnóstico antes de tocar el fix**.
- El conocimiento operativo vive en la cabeza de dos o tres personas.

---

## El producto: cómo se ve en la práctica

### Escenario 1 — Preguntás, responde

En el canal de Slack del equipo:

> **@holmes** ¿por qué el servicio de pagos está tirando 500 en cluster-app-prod?

El agente **investiga solo**: pods, logs, eventos, métricas, cambios de configuración recientes — y responde con **causa raíz, evidencia y fix sugerido**. En minutos, no en horas.

### Escenario 2 — Te avisa, con diagnóstico incluido

Se muere un nodo a las 3 AM. Las 40 alertas derivadas (pods evicted, probes fallando, PVC desconectados) **se agrupan en un solo incidente**. El agente investiga y manda al canal de guardia:

> 🔴 **Incidente: nodo worker-3 caído** — causa: disco lleno por logs de X, blast radius: 12 pods en 3 namespaces, acción sugerida: rotar logs + drenar nodo.

El on-call **arranca desde una respuesta, no desde una alerta cruda**.

### Escenario 3 — Recuerda

El mismo problema vuelve un mes después. El agente ya lo investigó: la respuesta es instantánea, con el historial de la vez anterior.

---

## Qué es, técnicamente (para el que quiera profundizar)

| Pieza | Qué es |
|-------|--------|
| **HolmesGPT** | El motor de investigación — **open source (MIT), proyecto sandbox de la CNCF** |
| **Robusta Platform** | Agrupación de alertas, triage, UI, memoria de incidentes |
| **Agente por cluster** | Instalación Helm liviana en cada cluster; una plataforma central para los 9 |
| **Integraciones** | Slack / Teams / PagerDuty / Prometheus / AlertManager / CloudWatch |

- Soporte **oficial y documentado para OpenShift y EKS** — las dos plataformas del banco.
- Read-only por defecto · audit trail en cada paso · SOC 2 · opción self-hosted con LLM propio (**ningún dato sale del banco**).

---

## El valor en una línea por público

| Público | Mensaje |
|---------|---------|
| Gerencia | Menor MTTR y menor dependencia de personas clave; infraestructura que escala sin escalar el equipo linealmente |
| Guardias / SRE | Dejan de ser traductores de alertas; reciben diagnósticos y hacen el fix |
| Seguridad | Read-only, audit trail, self-hosted, open source (sin lock-in) |

---

## Modelo de engagement (baja la barrera de entrada)

1. **Piloto de 4 semanas** — 1 cluster OCP + 1 EKS, criterios de éxito medibles (causa raíz en ≥80% de incidentes de prueba, MTTD/MTTR vs baseline).
2. **Rollout** a los 9 clusters con la misma plantilla.
3. **Operación** — cada cluster nuevo (EKS a futuro) es un `helm install` de minutos.

**Pricing:** por cotización (referencia pública: USD 30.000/año en AWS Marketplace). El piloto es la forma de validar valor antes de comprometer el contrato.

---

## El ask (lo que necesitamos del banco)

- Acceso de **lectura** a 2 clusters para el piloto.
- Un sponsor de seguridad que apruebe el SCC baseline en OCP (trámite acotado, sin privilegios elevados).
- 1 hora con el equipo de guardia para definir canales y routing.

---

*Pendiente de pulir: nombre del interlocutor, datos reales de MTTR del banco si los tenemos, y el cierre comercial (quién factura, términos del piloto).*
