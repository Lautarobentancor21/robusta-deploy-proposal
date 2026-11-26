# Robusta — Despliegue Multi-Cluster (Banco)

Repositorio de evaluación y despliegue de la plataforma **Robusta** (AI SRE con HolmesGPT) sobre los clusters Kubernetes del banco: **OpenShift (OCP)** y **EKS (AWS)**.

> **Estado:** propuesta en evaluación — aún no se ha instalado nada en ningún cluster.
> Este repo documenta *qué* se instalaría, *cómo* y *con qué controles*, para revisión del banco.

## Qué contiene

| Ruta | Contenido |
|------|-----------|
| [`docs/pitch-venta.md`](docs/pitch-venta.md) | **Pitch de venta** — el relato para llevar al banco |
| [`docs/canales-alertas.md`](docs/canales-alertas.md) | Canales de salida (sinks): Teams/Slack, PagerDuty, ServiceNow, webhook + routing |
| [`docs/propuesta-tecnica.md`](docs/propuesta-tecnica.md) | Propuesta completa: problema, solución, pricing, riesgos, plan |
| [`install/README.md`](install/README.md) | Proceso de instalación multi-cluster paso a paso |
| [`install/openshift/values.yaml`](install/openshift/values.yaml) | Values de ejemplo para clusters **OCP** (SCC, rutas monitoring) |
| [`install/eks/values.yaml`](install/eks/values.yaml) | Values de ejemplo para clusters **EKS** |
| [`install/multi-cluster.md`](install/multi-cluster.md) | Rollout a los 9 clusters + checklist de verificación |

## Arquitectura en una imagen

```
┌─ Cluster OCP / EKS ─────────────────────────┐
│  Agente Robusta (Helm)                       │
│  ├── Runner (enriquecimiento de alertas)     │
│  ├── HolmesGPT (investigación AI)            │
│  └── Kubewatch (eventos de Kubernetes)       │
└──────────────┬──────────────────────────────┘
               │ webhook saliente TLS
┌──────────────▼──────────────────────────────┐
│  Plataforma Robusta (SaaS / VPC / self-host) │
│  Agrupación → Investigación → Slack/Teams    │
└─────────────────────────────────────────────┘
```

- **Un agente por cluster** (Helm install), todos reportando a **una sola cuenta/plataforma**.
- **OpenShift**: guía oficial de Robusta, baseline SCC (sin privileged).
- **EKS**: instalación estándar; compatible con AWS Managed Prometheus / CloudWatch.

## Canales de alerta (sinks)

A dónde puede disparar el agente — detalle completo y config en [`docs/canales-alertas.md`](docs/canales-alertas.md):

| Grupo | Canales | Rol |
|-------|---------|-----|
| Chat de equipo | **MS Teams / Slack**, Discord, Mattermost, Rocket.Chat | Operación diaria; el agente responde e informa acá |
| Guardia / paging | **PagerDuty, Opsgenie** | Solo incidentes críticos que escalan a humano |
| ITSM | **ServiceNow, Jira** | Tickets abiertos por el agente, con diagnóstico incluido |
| Integración interna | Webhook, **Kafka**, DataDog, Mail | Conectar con SIEM/infraestructura existente del banco |

**Routing incluido:** por severidad (critical → guardia, warning → chat), por namespace/equipo, por horario de guardia, silencing con un click desde el chat, y agrupación de incidentes en threads.

## Puntos clave para compliance

- SOC 2 (reporte bajo NDA) · **read-only por defecto** · audit trail por investigación
- Opción **self-hosted + BYO LLM**: ningún dato sale del perímetro del banco
- HolmesGPT es **open source (MIT, CNCF sandbox)** — sin lock-in total
- Ningún secret real vive en este repo (solo placeholders `REPLACE_*`)

## Seguridad de este repo

- Los `values.yaml` son **plantillas de ejemplo** con placeholders.
- El `generated_values.yaml` real (contiene `account_id`, `signing_key`, tokens) **nunca se commitea** — ver `.gitignore`.

## Próximos pasos

1. Cotización oficial de Robusta (9 clusters, opciones SaaS/self-hosted)
2. Aprobación de seguridad (SCC baseline en OCP)
3. Piloto: 1 cluster OCP + 1 cluster EKS → criterios en la propuesta §9
