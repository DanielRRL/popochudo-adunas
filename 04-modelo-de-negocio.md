---
titulo: "Modelo de negocio — precios por tramos, IVA y unit economics"
estado: "borrador avanzado"
fecha: "2026-12-03"
version: "1.0"
confianza: "A/B"
relacionados:
  - "00-veredicto.md"
  - "01-mercado-y-competencia.md"
  - "03-producto-mvp.md"
  - "07-go-to-market-buenaventura.md"
  - "anexos/precios.csv"
---

# Modelo de negocio

## 1. La estructura correcta

**No cobrar mensualidad + por operación base.** Las agencias N1 manejan 300–1.000+ operaciones/mes; un cobro por operación dispara la factura y frena la aprobación de gerencia.

**Estructura:** **SaaS por tramos + excedente**.

| Plan | Precio mensual | Incluye | Cliente |
|---|---:|---|---|
| **Agencia Nivel 2** | **$1.800.000 + IVA** | Hasta **250 operaciones/mes**, 1 portal white-label, 3 usuarios | N2 |
| **Agencia Nivel 1** | **$3.200.000 + IVA** | Hasta **600 operaciones/mes**, 2 portales, 10 usuarios | N1 |
| **Excedente** | **$6.000 + IVA / operación** | Sobre el tramo | Todos |
| **Setup** | **$2.500.000 + IVA** | Ingesta, configuración, capacitación | Todos |
| **Piloto** | **3 semanas gratis** | Hasta 50 operaciones, KPI | Primeros 5 |
| **Anual** | 2 meses gratis | 10 meses de 12 | Clientes estables |

### Reglas

- Precios en pesos + IVA.
- Sin comisión por operación base.
- Sin contrato anual obligatorio; el anual es descuento.
- Setup se puede pagar en 2 cuotas.
- El portal white-label está incluido; no se cobra al importador.
- No se cobra por usuario adicional dentro del tramo.

---

## 2. Ejemplos con IVA

| Concepto | Sin IVA | Con IVA 19 % |
|---|---:|---:|
| Plan N2 | $1.800.000 | **$2.142.000** |
| Plan N1 | $3.200.000 | **$3.808.000** |
| Setup | $2.500.000 | **$2.975.000** |
| Excedente por operación | $6.000 | **$7.140** |

### Factura típica N1

| Concepto | Valor |
|---|---:|
| Plan N1 | $3.200.000 |
| IVA 19 % | $608.000 |
| **Total** | **$3.808.000** |
| Retefuente 4 % | $128.000 |
| Neto recibido | $3.680.000 |

---

## 3. Unit economics

### 10 agencias (5 N2 + 5 N1)

| Concepto | Valor |
|---|---:|
| Ingreso mensual | **$25.000.000** |
| Soporte técnico (1 por 15 agencias) | $3.500.000 |
| IA/infra/cloud (incluye contingencia) | $2.000.000 |
| **Margen bruto** | **$19.500.000 (78 %)** |
| Setup 10 agencias | $25.000.000 one-time |
| CAC enterprise | $3.000.000–$5.000.000 |
| Payback | 2–3 meses con setup |

### 20 agencias (10 N2 + 10 N1)

| Concepto | Valor |
|---|---:|
| Ingreso mensual | **$50.000.000** |
| Soporte (2) | $7.000.000 |
| IA/infra | $3.500.000 |
| **Margen bruto** | **$39.500.000 (79 %)** |

**Lectura:** el negocio es de **pocos clientes y ticket alto**. 10 agencias ya son $25M/mes; 20 son $50M/mes. No necesitas cientos.

---

## 4. CAC y ciclo de venta

| Concepto | Valor |
|---|---:|
| Ciclo de venta | **3–6 meses** |
| Reuniones por cierre | 4–8 |
| CAC | **$3M–$5M** |
| Setup | $2,5M |
| Payback | 2–3 meses |
| Churn esperado | 1–2 %/mes |
| LTV (N2, 36 meses) | ~$60M |
| LTV (N1, 36 meses) | ~$110M |

**No es venta transaccional.** Es enterprise: gerente, jefe de operaciones, TI, seguridad, contrato. El LTV es conservador a 36 meses; no incluye expansión ni sobreprecio por operación.

Para el costo del dolor y el ROI, ver [10-costos-y-roi.md](10-costos-y-roi.md).

---

## 5. Por qué no comisión

- La agencia no quiere pagar un porcentaje de su operación.
- La comisión confunde el valor y complica la facturación.
- El cliente prefiere presupuesto predecible.
- El excedente por operación es suficiente para capturar crecimiento.

**No cobrar comisión sobre bodegaje ni sobre la operación.** El precio es fijo por tramo.

---

## 6. Piloto

- **3 semanas gratis** con KPI y compromiso de compra si se cumple.
- Hasta 50 operaciones.
- 1 portal white-label.
- 1–3 usuarios por agencia.
- KPI: reducir 50 % de llamadas de estado o 2 días de retraso en inspecciones.
- Si no se cumple, no hay compra.

Para agencias que no aceptan piloto gratis: **cobrar solo el setup** ($2,5M) y acreditar al primer mes si firman.

---

## 7. Contrato y SLA

- Contrato de servicio.
- DPA (Ley 1581).
- SLA 99,5 %.
- Soporte 7 a.m.–7 p.m.
- Incidente crítico < 2 h.
- Confidencialidad.
- No responsabilidad por decisiones aduaneras.
- Exportación de datos al terminar.
- Terminación por incumplimiento.

---

## 8. Qué falta por validar

- [ ] ¿El N2 paga $1,8M?
- [ ] ¿El N1 paga $3,2M?
- [ ] ¿Aceptan setup $2,5M?
- [ ] ¿Aceptan piloto gratis con KPI?
- [ ] ¿Cuánto cuesta el soporte real?
- [ ] ¿Cuál es el churn?
- [ ] ¿El excedente $6k es aceptable?

---

## Lecturas relacionadas

- Mercado: [01-mercado-y-competencia.md](01-mercado-y-competencia.md)
- Producto: [03-producto-mvp.md](03-producto-mvp.md)
- GTM: [07-go-to-market-buenaventura.md](07-go-to-market-buenaventura.md)
- Precios CSV: [anexos/precios.csv](anexos/precios.csv)
- Cotización: [anexos/cotizacion.md](anexos/cotizacion.md)
