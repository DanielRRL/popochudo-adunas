---
titulo: "Producto y MVP — simple, breve y disponible"
estado: "diseño de producto"
fecha: "2026-12-03"
version: "1.0"
confianza: "B"
relacionados:
  - "02-problema-y-propuesta.md"
  - "04-modelo-de-negocio.md"
  - "05-arquitectura-integraciones-costos.md"
  - "06-ia-y-mejoras.md"
---

# Producto y MVP

## Principio

> **Tres pantallas, una bandeja, un portal. Si el analista necesita un manual, el producto está mal.**

Levante no reemplaza el software de aduana. Se monta encima de correos, PDFs y portales para dar estado, excepciones, inspecciones y un portal white-label.

---

## 1. Las tres pantallas

### Pantalla 1 — Operaciones

- Lista de contenedores/expedientes.
- Estado actual, próximo hito, días en patio.
- Documento faltante.
- Alerta de riesgo.
- Filtros por cliente, naviera, terminal, estado.

### Pantalla 2 — Excepciones

- Lo que la IA no pudo leer o está vencido.
- Confianza por campo.
- El analista de la agencia confirma/corrige con un clic.
- Comentario y evidencia.
- Auditoría de quién confirmó.

### Pantalla 3 — Portal del importador

- Marca de la agencia.
- Estado de la carga.
- Hitos y documentos.
- Alertas.
- Historial.
- Sin login complicado: link seguro + código.

---

## 2. Flujo

```
1. La agencia reenvía correos/PDFs a una dirección dedicada.
2. El sistema ingiere y clasifica.
3. La IA extrae hitos, documentos, fechas.
4. Si confianza < 90 %, marca excepción.
5. El analista de la agencia confirma.
6. El portal del importador se actualiza.
7. Si hay riesgo, alerta al jefe de operaciones.
8. Todo queda auditado.
```

### Regla de oro

> **La excepción la confirma el analista de la agencia. Tu equipo solo da soporte técnico. Nunca opera expedientes.**

---

## 3. Alcance del MVP

| Módulo | Incluye |
|---|---|
| Ingesta | Correo dedicado, reenvío, PDFs, adjuntos. |
| IA | Clasificación, extracción de hitos/fechas/documentos, confianza. |
| Operaciones | Bandeja, estado, checklist, filtros. |
| Excepciones | Cola de revisión, confirmación por analista, auditoría. |
| Inspecciones | Estado, responsable, evidencia, recordatorio. |
| Portal | White-label, link seguro, estado, documentos, alertas. |
| Alertas | Documento faltante, inspección pendiente, riesgo de bodegaje. |
| Admin | Agencias, usuarios, roles, plantillas. |
| Auditoría | Log de acciones y cambios. |

### No incluye

- Declaración DIAN.
- Prevalidador.
- Integración SYGA/VUCE/NSGA.
- ERP/facturación.
- WhatsApp.
- Operación de expedientes por tu equipo.
- App nativa.

---

## 4. Criterios de aceptación

- [ ] La agencia reenvía un correo y en < 2 minutos aparece la operación.
- [ ] La IA extrae al menos 5 hitos por operación.
- [ ] Cada campo tiene score de confianza.
- [ ] El analista confirma una excepción en < 10 segundos.
- [ ] El portal del importador se actualiza en < 1 minuto.
- [ ] El jefe de operaciones ve todas las operaciones en una pantalla.
- [ ] Hay auditoría de cada confirmación.
- [ ] No se requiere integración con ERP/NSGA.
- [ ] El onboarding de una agencia toma < 5 días.
- [ ] El sistema funciona con correos/PDFs reales, no solo con datos de prueba.

---

## 5. Tiempo de valor

| Etapa | Tiempo |
|---|---|
| Reenvío de correo | 10 minutos |
| Primera operación | **48 horas** |
| Onboarding completo | **5 días** |
| Capacitación | 1 hora |
| Primer portal al importador | 1 semana |

**“Breve”** significa: no es un proyecto de TI; es reenviar correos y empezar.

---

## 6. Disponibilidad

| Requisito | Compromiso |
|---|---|
| Uptime | **99,5 %** |
| Soporte | 7 a.m.–7 p.m. |
| Incidente crítico | Respuesta < 2 h |
| Backups | Diarios, 30 días |
| Seguridad | Cifrado, aislamiento por agencia, auditoría |
| Retención | Según contrato |
| ISO 27001 | Camino, no requisito inicial |

---

## 7. Roadmap

| Fase | Tiempo | Alcance |
|---|---|---|
| Piloto asistido | 3 semanas | Correos reenviados, bandeja simple, portal básico. |
| MVP | 6–8 semanas | Ingesta, IA, excepciones, inspecciones, portal. |
| v1.5 | 3–4 meses | Alertas predictivas, más terminales, reportes. |
| v2 | 6–9 meses | Integraciones ligeras, multi-puerto, API. |

---

## 8. Qué falta por validar

- [ ] ¿La agencia reenvía correos?
- [ ] ¿La IA extrae hitos con 90 %?
- [ ] ¿El analista confirma excepciones?
- [ ] ¿El importador usa el portal?
- [ ] ¿El jefe de operaciones paga?
- [ ] ¿Cuánto tiempo ahorra?

---

## Lecturas relacionadas

- Problema: [02-problema-y-propuesta.md](02-problema-y-propuesta.md)
- Precios: [04-modelo-de-negocio.md](04-modelo-de-negocio.md)
- Arquitectura: [05-arquitectura-integraciones-costos.md](05-arquitectura-integraciones-costos.md)
- IA: [06-ia-y-mejoras.md](06-ia-y-mejoras.md)
