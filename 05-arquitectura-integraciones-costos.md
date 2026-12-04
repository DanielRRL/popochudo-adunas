---
titulo: "Arquitectura, integraciones y costos — simple y disponible"
estado: "diseño técnico"
fecha: "2026-12-03"
version: "1.0"
confianza: "B/C"
relacionados:
  - "03-producto-mvp.md"
  - "04-modelo-de-negocio.md"
  - "06-ia-y-mejoras.md"
  - "08-riesgos-y-cierre.md"
---

# Arquitectura, integraciones y costos

## Principio

> **Un monolito Go, Postgres, Next.js y APIs externas. Sin Kubernetes, sin Redis, sin microservicios.**

El MVP debe estar en producción en 6–8 semanas, con disponibilidad 99,5 % y costo bajo.

---

## 1. Arquitectura

```mermaid
flowchart LR
    EMAIL[Correo dedicado] --> API[Go API]
    PDF[PDFs/adjuntos] --> API
    PORTAL[Portales públicos] --> SCRAPER[Scraper/lector]
    SCRAPER --> API
    API --> PG[(PostgreSQL)]
    API --> JOBS[(jobs)]
    JOBS --> AI[Worker IA]
    AI --> LLM[OpenAI/Gemini]
    API --> R2[Cloudflare R2]
    API --> WEB[Next.js panel]
    WEB --> USER[Analista/Jefe]
    API --> IMP[Portal importador]
```

### Stack

| Componente | Tecnología | Función |
|---|---|---|
| API | **Go 1.24+** | Ingesta, operaciones, excepciones, portal. |
| Worker | **Go** (mismo repo) | IA, PDFs, correos, reintentos. |
| Base de datos | **PostgreSQL 17** | Agencias, operaciones, hitos, documentos, auditoría. |
| Cola | **Postgres `jobs`** | `SKIP LOCKED`; sin Redis. |
| Frontend | **Next.js + TypeScript** | Panel de agencia y portal white-label. |
| IA | **OpenAI/Gemini** | Clasificación, extracción, resumen. |
| Archivos | **Cloudflare R2** | PDFs, imágenes, evidencias. |
| Correo | **IMAP/Graph/Resend** | Ingesta y notificaciones. |
| Deploy | **Hetzner CPX11 US East + Docker Compose** | Costo bajo, latencia aceptable. |
| Observabilidad | **Sentry + UptimeRobot** | Errores y disponibilidad. |

**No usar en MVP:** Redis, Kafka, Kubernetes, microservicios, modelo propio.

---

## 2. Flujo técnico

```
1. La agencia reenvía correo a ops@agencia.levante.app.
2. El worker lee IMAP/Graph, guarda adjuntos en R2.
3. Clasifica: naviera, terminal, cliente, entidad.
4. Extrae hitos/documentos con IA.
5. Calcula confianza por campo.
6. Si confianza < 90 %, crea excepción.
7. El analista confirma en el panel.
8. Se actualiza la operación y el portal.
9. Se audita cada cambio.
```

### Ingesta

- Correo dedicado por agencia.
- Reenvío automático desde el correo de la agencia.
- PDFs, imágenes, Excel.
- Portales públicos: lectura manual/asistida en MVP; scraping solo si es estable y permitido.

### IA

- Clasificación de correo.
- Extracción de hitos: arribo, atraque, descarga, inspección, levante, salida.
- Documentos: BL, factura, packing list, certificados, permisos.
- Confianza por campo.
- Resumen para el importador.

### Seguridad

- Aislamiento por agencia (`tenant_id` + RLS).
- Cifrado en tránsito y reposo.
- NDA/DPA.
- Auditoría inmutable.
- Backups diarios a R2.
- Retención según contrato.
- Acceso del importador por link seguro + código.

---

## 3. Integraciones

| Integración | Tipo | MVP | Costo | Nota |
|---|---|---|---|---|
| Correo de agencia | IMAP/Graph | **Sí** | $0–$50/mes | Reenvío; no acceso a toda la cuenta. |
| PDFs/adjuntos | R2 | **Sí** | $0–$20/mes | 10 GB gratis. |
| IA texto/visión | OpenAI/Gemini | **Sí** | $50–$300/mes | Por uso. |
| Portales de terminales | Lectura/asistida | **Parcial** | $0 | Sin scraping agresivo. |
| WhatsApp | API | **No** | — | Excluido por Habeas Data/API. |
| SYGA/VUCE/NSGA | API | **No** | — | No tocar en MVP. |
| ERP de agencia | API | **No** | — | No integración; coexistencia. |
| Pasarela de pago | Bold/Wompi | **No** | — | No se procesan pagos de carga. |
| Firma digital | — | **No** | — | No se firman documentos. |

**Regla:** si una integración requiere TI de la agencia o de la DIAN, no va en el MVP.

---

## 4. Costos

### Infraestructura mensual

| Rubro | Proveedor | Costo sin IVA | Con IVA 19 % |
|---|---|---:|---:|
| VPS | Hetzner CPX11 US East | ~$20 USD | ~$23,8 |
| Dominio | Cloudflare | ~$1 USD/mes | ~$1,2 |
| R2 | Cloudflare | $0–$5 | $0–$6 |
| Correo | Resend/IMAP | $0–$20 | $0–$23,8 |
| IA | OpenAI/Gemini | $50–$300 | $59,5–$357 |
| Observabilidad | Sentry/UptimeRobot | $0 | $0 |
| **Total** | | **~$71–$346/mes** | **~$84–$412/mes** |

### Costos por 10 agencias

| Rubro | Mensual sin IVA | Con IVA |
|---|---:|---:|
| Infra + IA + correo + contingencia | $1.000.000–$2.000.000 | $1.190.000–$2.380.000 |
| Soporte técnico | $3.500.000 | $4.165.000 |
| **Total** | **$4.500.000–$5.500.000** | **$5.355.000–$6.545.000** |

**Margen bruto:** $25M ingreso – $5,5M costo = **$19,5M (78 %)**. Si el soporte se comparte entre más agencias, el margen sube hacia 80–82 %.

### Costos únicos

| Rubro | Valor sin IVA | Con IVA |
|---|---:|---:|
| Constitución/legal | $500.000–$1.000.000 | $595.000–$1.190.000 |
| Contratos/DPA | $500.000–$1.000.000 | $595.000–$1.190.000 |
| Diseño/marca | $300.000–$600.000 | $357.000–$714.000 |
| **Total** | **$1,3M–$2,6M** | **$1,5M–$3,1M** |

---

## 5. Disponibilidad

| Requisito | Compromiso |
|---|---|
| Uptime | 99,5 % |
| Latencia panel | < 2 s p95 |
| Ingesta de correo | < 2 min |
| Extracción IA | < 2 min |
| Portal | < 1 s p95 |
| Soporte | 7 a.m.–7 p.m. |
| Incidente crítico | < 2 h |
| Backups | Diarios, 30 días |
| RPO | 24 h |
| RTO | 4 h |

---

## 6. Build vs buy

| Componente | Decisión |
|---|---|
| Correo | Comprar (IMAP/Graph/Resend). |
| IA | Comprar API. |
| PDF/OCR | Comprar API + validación. |
| Base de datos | PostgreSQL. |
| Cola | Postgres jobs. |
| Portal | Construir. |
| Integración DIAN/NSGA | No construir. |
| WhatsApp | No construir. |
| Facturación | No construir. |

---

## 7. Riesgos técnicos

| Riesgo | Mitigación |
|---|---|
| Correos con formatos distintos | Plantillas + IA + excepción. |
| PDFs escaneados malos | OCR + revisión del analista. |
| Confidencialidad | NDA, RLS, cifrado, acceso mínimo. |
| Portales cambian | Lectura asistida; no depender de scraping. |
| IA falla | Cola de excepciones; humano confirma. |
| Picos | Postgres + worker; escalar VPS. |
| Fuga de datos | Auditoría, backups, incident response. |

---

## 8. Qué falta por validar

- [ ] ¿La agencia reenvía correos?
- [ ] ¿IMAP/Graph funciona?
- [ ] ¿La IA extrae 90 %?
- [ ] ¿El portal es suficiente?
- [ ] ¿Cuánto cuesta soporte real?
- [ ] ¿99,5 % es suficiente?

---

## Lecturas relacionadas

- Producto: [03-producto-mvp.md](03-producto-mvp.md)
- Precios: [04-modelo-de-negocio.md](04-modelo-de-negocio.md)
- IA: [06-ia-y-mejoras.md](06-ia-y-mejoras.md)
- Riesgos: [08-riesgos-y-cierre.md](08-riesgos-y-cierre.md)
