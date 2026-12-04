---
titulo: "Piloto de 3 semanas — KPI, responsabilidades y salida"
estado: "listo para ejecución"
fecha: "2026-12-03"
version: "1.0"
relacionados:
  - "../03-producto-mvp.md"
  - "../04-modelo-de-negocio.md"
  - "../07-go-to-market-buenaventura.md"
  - "guia-entrevista.md"
---

# Piloto de 3 semanas

## Objetivo

> **Demostrar que Levante reduce la persecución y los reclamos, sin tocar el software de aduana de la agencia.**

El piloto no es una demo. Es una operación real con correos reales y un KPI firmado.

---

## 1. Condiciones

| Elemento | Detalle |
|---|---|
| Duración | **3 semanas** |
| Operaciones | Hasta **50** |
| Portal | **1** white-label |
| Usuarios | 1–3 |
| Acceso | Reenvío de correos/PDFs; **no** integración |
| Precio | **Gratis** con compromiso de compra si se cumple el KPI |
| Alternativa | Cobrar solo setup $2,5M y acreditar al primer mes |
| Datos | Anonimizados o bajo NDA/DPA |
| Salida | Exportación de datos y borrado si no continúa |

**No se pide:** acceso a SYGA, VUCE, NSGA, ERP, WhatsApp ni credenciales de la DIAN.

---

## 2. KPI

El piloto se considera exitoso si cumple **al menos uno** de estos:

| KPI | Línea base | Meta | Cómo se mide |
|---|---:|---:|---|
| Correos/llamadas de estado por operación | Medir semana 1 | **–50 %** | Conteo manual en bandeja |
| Tiempo de respuesta al importador | Medir semana 1 | **–50 %** | Timestamp de respuesta |
| Días de retraso en inspecciones | Medir semana 1 | **–2 días** | Fecha orden vs. ejecución |
| Reclamos por sobrecosto | Medir semana 1 | **–1/mes** | Registro de reclamos |
| Uso del portal por importadores | 0 | **> 60 %** | Logins únicos / importadores activos |
| Precisión de extracción IA | — | **> 90 %** | Campos correctos / campos extraídos |

**KPI principal recomendado:** reducción de correos/llamadas de estado. Es el dolor que el jefe de operaciones siente todos los días.

---

## 3. Responsabilidades

### Agencia

- Designar un **responsable del piloto** (jefe de operaciones o analista senior).
- Reenviar correos/PDFs de las operaciones seleccionadas.
- Confirmar excepciones de la IA en el panel.
- Medir línea base de llamadas/correos.
- Dar retroalimentación semanal.
- Firmar carta de intención si se cumple el KPI.

### Levante

- Configurar la cuenta y el correo dedicado.
- Procesar correos/PDFs y extraer hitos.
- Entregar el portal white-label.
- Capacitar en 1 hora.
- Dar soporte técnico 7 a.m.–7 p.m.
- Reportar métricas semanales.
- **No operar expedientes ni tomar decisiones aduaneras.**

### Importador (opcional)

- Usar el portal.
- Dar feedback de claridad.
- No paga.

---

## 4. Calendario

| Semana | Actividad | Entregable |
|---|---|---|
| **Semana 0** | Firma de NDA/DPA, kickoff, línea base | Acta y KPI firmado |
| **Semana 1** | Onboarding, reenvío de correos, primeras 20 operaciones | Panel funcionando |
| **Semana 2** | 30 operaciones, portal, ajustes de extracción | Reporte intermedio |
| **Semana 3** | 50 operaciones, medición, cierre | Reporte final y decisión |

---

## 5. Criterios de salida

### Continuar

- KPI cumplido.
- El jefe de operaciones quiere seguir.
- Hay presupuesto y firma.
- Se acuerda plan N1/N2 + setup.

### Ajustar

- KPI parcial.
- La IA falla en un tipo de documento.
- El portal no se usa.
- Se acuerda una segunda iteración de 2 semanas.

### Detener

- No hay acceso a correos.
- El KPI no se cumple.
- La agencia pide BPO.
- La agencia pide integración SYGA/NSGA como condición.
- El ciclo de compra se congela por NSGA.

---

## 6. Reporte final

Debe incluir:

1. Operaciones procesadas.
2. Hitos extraídos por operación.
3. Tasa de excepción y precisión.
4. Línea base vs. resultado de KPI.
5. Uso del portal.
6. Incidentes y tiempos de respuesta.
7. Recomendación: continuar, ajustar o detener.
8. Próximo paso comercial.

---

## 7. Riesgos del piloto

| Riesgo | Mitigación |
|---|---|
| La agencia no reenvía correos | Correo dedicado + recordatorio diario. |
| Los PDFs son escaneados malos | OCR + excepción humana. |
| El analista no confirma excepciones | Capacitación y SLA interno. |
| El importador no usa el portal | Link simple + mensaje de la agencia. |
| Se pide integración | Recordar alcance: capa complementaria. |
| Se pide operar expedientes | Rechazar; es BPO. |

---

## 8. Lecturas relacionadas

- Producto: [../03-producto-mvp.md](../03-producto-mvp.md)
- Precios: [../04-modelo-de-negocio.md](../04-modelo-de-negocio.md)
- Costos y ROI: [../10-costos-y-roi.md](../10-costos-y-roi.md)
- Cotización: [cotizacion.md](cotizacion.md)
- GTM: [../07-go-to-market-buenaventura.md](../07-go-to-market-buenaventura.md)
- Entrevista: [guia-entrevista.md](guia-entrevista.md)
