---
titulo: "IA y mejoras — qué automatizar y qué no"
estado: "borrador avanzado"
fecha: "2026-12-03"
version: "1.0"
confianza: "B/C"
relacionados:
  - "03-producto-mvp.md"
  - "05-arquitectura-integraciones-costos.md"
  - "08-riesgos-y-cierre.md"
---

# IA y mejoras

## Principio

> **La IA extrae y sugiere; el analista de la agencia confirma. Tu equipo no opera expedientes.**

La IA debe reducir la digitación y la persecución, no tomar decisiones aduaneras.

---

## 1. IA del MVP

| Función | Qué hace | Salida |
|---|---|---|
| Clasificación de correo | Distingue naviera, terminal, cliente, entidad | Etiqueta + confianza |
| Extracción de hitos | Arribo, atraque, descarga, inspección, levante, salida | JSON estructurado |
| Extracción de documentos | BL, factura, packing list, certificados | Tipo + campos |
| Detección de excepciones | Baja confianza, documento faltante, fecha vencida | Cola de revisión |
| Resumen para el importador | Texto claro del estado | Mensaje/portal |
| Alertas | Inspección pendiente, riesgo de bodegaje | Notificación |

### Confianza

- Cada campo tiene score.
- ≥ 90 %: automático.
- < 90 %: excepción para el analista.
- El analista confirma/corrige con un clic.
- Se guarda el original y la corrección.

---

## 2. Mejoras de IA (roadmap)

| Mejora | Valor | Fase |
|---|---|---|
| Predicción de ETA por naviera/terminal | Anticipa bodegaje | v1.5 |
| Riesgo de demora por inspección | Prioriza gestión | v1.5 |
| Detección de sobrecostos | Alerta antes de factura | v1.5 |
| Resumen automático para el importador | Menos llamadas | v1 |
| Clasificación de documentos | Menos búsqueda | v1 |
| Extracción de fotos de patio | Evidencia | v1.5 |
| Comparación de hitos vs. contrato | Reclamos | v2 |
| Predicción de demora por entidad | Planificación | v2 |
| Base de conocimiento local | Buenaventura/Cartagena | v2 |
| Asistente para el analista | “¿Qué falta?” | v2 |

---

## 3. Lo que la IA no debe hacer

- Declarar.
- Clasificar mercancía para DIAN.
- Decidir régimen aduanero.
- Firmar.
- Confirmar pago.
- Reemplazar al analista.
- Inventar hitos.
- Ocultar baja confianza.

---

## 4. Datos y entrenamiento

- No entrenar modelos propios en el MVP.
- Usar APIs multimodales.
- Guardar pares (documento → extracción → corrección) para mejorar prompts.
- Evaluar con 100 documentos reales.
- Métricas: precisión por campo, recall, tasa de excepción, tiempo de confirmación.

---

## 5. Mejoras de producto

1. **Portal white-label** con la marca de la agencia.
2. **Alertas accionables**, no solo estado.
3. **Checklist por tipo de operación**.
4. **Inspecciones con evidencia**.
5. **Reporte semanal** para el jefe de operaciones.
6. **Historial por importador**.
7. **Multi-puerto**.
8. **Roles**: jefe, analista, importador.
9. **Auditoría**.
10. **Exportación** para el cliente.

---

## 6. Métricas de IA

| Métrica | Meta |
|---|---:|
| Precisión de hitos | > 90 % |
| Precisión de documentos | > 85 % |
| Tasa de excepción | < 30 % |
| Tiempo de confirmación | < 10 s |
| Correos clasificados | > 95 % |
| Alucinaciones | < 1 % |

---

## 7. Qué falta por validar

- [ ] ¿La IA lee los correos reales?
- [ ] ¿Los PDFs son escaneados o digitales?
- [ ] ¿Qué campos importan?
- [ ] ¿El analista confía?
- [ ] ¿La tasa de excepción es aceptable?
- [ ] ¿El resumen sirve al importador?

---

## Lecturas relacionadas

- Producto: [03-producto-mvp.md](03-producto-mvp.md)
- Arquitectura: [05-arquitectura-integraciones-costos.md](05-arquitectura-integraciones-costos.md)
- Riesgos: [08-riesgos-y-cierre.md](08-riesgos-y-cierre.md)
