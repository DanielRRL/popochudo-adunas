---
titulo: "Costos, ROI y cotización — el precio contra el dolor"
estado: "modelo para validar"
fecha: "2026-12-03"
version: "1.0"
confianza: "B/C"
relacionados:
  - "04-modelo-de-negocio.md"
  - "05-arquitectura-integraciones-costos.md"
  - "07-go-to-market-buenaventura.md"
  - "anexos/cotizacion.md"
  - "anexos/piloto-kpi.md"
---

# Costos, ROI y cotización

## 0. La regla

> **A la agencia no se le vende el ahorro de bodegaje. Se le vende tiempo, retención y menos reclamos. El ahorro de demora es del importador.**

Este documento traduce el dolor operativo a pesos. Son **hipótesis de trabajo**, no verdades de mercado: se calibraron con rangos razonables y deben corregirse con los datos del piloto.

---

## 1. Unidad de análisis

| Perfil | Operaciones/mes | Plan | Precio mensual |
|---|---:|---|---:|
| Agencia N2 | 100–250 | N2 | $1.800.000 + IVA |
| Agencia N1 | 300–600+ | N1 | $3.200.000 + IVA |

Para el modelo se usan **250 operaciones/mes (N2)** y **600 operaciones/mes (N1)**.

---

## 2. Costo del dolor (hipótesis base)

### Supuestos

| Variable | Valor base | Rango a validar |
|---|---:|---:|
| Costo cargado por hora del analista | **$40.000** | $30.000–$50.000 |
| Horas/mes persiguiendo estados (N2) | **40 h** | 20–60 h |
| Horas/mes persiguiendo estados (N1) | **80 h** | 40–120 h |
| Tasa de re-trabajo/error | **10 %** de operaciones | 5–15 % |
| Minutos por evento de re-trabajo | **45 min** | 20–60 min |
| Reclamos por sobrecosto (N2) | **2/mes** | 1–3/mes |
| Reclamos por sobrecosto (N1) | **3/mes** | 1–4/mes |
| Costo por reclamo | **$500.000** | $200.000–$1.000.000 |

### Cálculo

| Concepto | N2 (250 ops) | N1 (600 ops) |
|---|---:|---:|
| Persecución de estados | 40 h × $40.000 = **$1.600.000** | 80 h × $40.000 = **$3.200.000** |
| Re-trabajo | 25 eventos × 0,75 h × $40.000 = **$750.000** | 60 eventos × 0,75 h × $40.000 = **$1.800.000** |
| Reclamos | 2 × $500.000 = **$1.000.000** | 3 × $500.000 = **$1.500.000** |
| **Costo total del dolor** | **$3.350.000/mes** | **$6.500.000/mes** |
| Dolor / precio | **186 %** | **203 %** |

**Lectura:** el dolor cuantificable es aproximadamente **2 veces** la suscripción. Eso no significa que la agencia pague el 100 % del dolor; significa que hay espacio para justificar el precio si Levante captura una parte.

### 2.1 Costos ocultos del puerto (los paga el importador)

| Costo | Referencia | Quién lo paga |
|---|---|---|
| Demora / demurrage | **$160–$230 USD/día** después de días libres | Importador |
| Bodegaje | Tarifa diaria por contenedor/tonelada; varía por terminal | Importador |
| Segunda inspección | Costo por movimiento/patio; varía por entidad y terminal | Importador |
| Reprogramación | Horas de tramitador y nuevos turnos | Agencia/importador |

**Implicación:** el ahorro de demora no se le vende a la agencia como ahorro propio. Se usa en el portal del importador y como argumento de retención para la agencia. Las tarifas deben validarse con navieras y terminales antes de usarlas en una propuesta.

---

## 3. Ahorro capturado por Levante

No todo el dolor se elimina. El piloto debe medir cuánto se captura. Escenarios:

| Captura | N2 | N1 |
|---|---:|---:|
| 50 % | $1.675.000 | $3.250.000 |
| **60 %** | **$2.010.000** | **$3.900.000** |
| 70 % | $2.345.000 | $4.550.000 |

### Precio contra ahorro

| Captura | N2: precio / ahorro | N2: ROI directo | N1: precio / ahorro | N1: ROI directo |
|---|---:|---:|---:|---:|
| 50 % | 107 % | 0,93× | 98 % | 1,02× |
| **60 %** | **90 %** | **1,12×** | **82 %** | **1,22×** |
| 70 % | 77 % | 1,30× | 70 % | 1,42× |

**Conclusión incómoda:** con 50 % de captura, N2 no se sostiene y N1 queda en break-even. Con 60 %, el ROI directo es apenas 1,1–1,2×. Con 70 %, es 1,3–1,4×.

**Implicación comercial:** el precio actual es defendible **solo si el piloto demuestra ≥60–70 % de captura** o si se suma el valor de retención. Si el piloto muestra 40–50 %, hay que bajar N2 a $1,2–$1,5M o enfocarse en N1.

---

## 4. El valor que no está en la factura: retención

La agencia no solo ahorra horas. También evita perder cuentas por falta de información.

| Dato | Valor |
|---|---:|
| Honorarios que un importador paga a la agencia | $500.000–$2.000.000/mes |
| Valor de evitar perder 1 cuenta al año | **$6M–$24M/año** |
| Equivalente en meses de suscripción N2 | **3–13 meses** |
| Equivalente en meses de suscripción N1 | **2–7 meses** |

**Cómo usarlo en la venta:**

> “No necesitas que el software te ahorre $3,2M en horas. Te basta con evitar que un importador se vaya porque no sabía dónde estaba su carga. Eso vale más que un año de suscripción.”

**Regla:** no sumar retención y ahorro directo como si fueran certeza. La retención es el argumento estratégico; el ahorro directo es el argumento operativo.

---

## 5. Costo de servir

### Por agencia

| Rubro | Mensual | Nota |
|---|---:|---|
| Infra + IA + correo | $50.000–$150.000 | Depende de volumen y tokens. |
| Soporte técnico | $250.000–$350.000 | 1 persona por cada 10–15 agencias. |
| **Total** | **$300.000–$500.000** | Sin nómina aduanera: el analista es de la agencia. |

### Margen bruto

| Plan | Ingreso | Costo | Margen |
|---|---:|---:|---:|
| N2 | $1.800.000 | $500.000 | **72 %** |
| N1 | $3.200.000 | $500.000 | **84 %** |
| Mezcla 10 agencias | $25.000.000 | $5.500.000 | **78 %** |

### Setup

| Concepto | Valor |
|---|---:|
| Horas de implementación | 20–30 h |
| Costo interno por hora | $40.000–$60.000 |
| Costo de setup | $800.000–$1.800.000 |
| Precio de setup | $2.500.000 |
| Margen de setup | **28–68 %** |

### CAC y payback

| Concepto | N2 | N1 |
|---|---:|---:|
| CAC | $3M–$5M | $3M–$5M |
| Margen mensual | $1.300.000 | $2.700.000 |
| Payback después del setup | 2–4 meses | 1–2 meses |

---

## 6. Cotización

La plantilla está en [anexos/cotizacion.md](anexos/cotizacion.md). Debe incluir:

1. Alcance y exclusiones.
2. Plan, operaciones incluidas y excedente.
3. Setup y forma de pago.
4. IVA y retefuente.
5. Piloto y KPI.
6. Vigencia y condiciones.

**Regla:** no cotizar “a ojo”. Usar la tabla de precios y el número de operaciones declarado por la agencia.

---

## 7. Qué medir en el piloto para calibrar

| Métrica | Cómo se mide | Para qué |
|---|---|---|
| Horas/semana persiguiendo estados | Registro del analista | Validar supuesto de 40/80 h. |
| Correos/llamadas por operación | Conteo en bandeja | Calcular reducción real. |
| Eventos de re-trabajo/mes | Registro de excepciones | Validar 10 %. |
| Minutos por evento | Timestamp | Calcular costo. |
| Reclamos/mes y costo | Registro de la agencia | Validar $500k. |
| Inspecciones retrasadas | Fecha orden vs. ejecución | KPI secundario. |
| Cuentas en riesgo/retendidas | CRM de la agencia | Justificar retención. |
| Costo cargado/hora | Nómina + prestaciones | Ajustar ROI. |

---

## 8. Decisión que habilita el modelo

| Resultado del piloto | Decisión |
|---|---|
| Captura < 50 % | No escalar; repreciar N2 o enfocar N1. |
| Captura 50–60 % | Mantener precio solo con argumento de retención; anual con descuento. |
| Captura 60–70 % | Precio defendible; vender ROI operativo + retención. |
| Captura > 70 % | Escalar; el precio deja margen para subir o para comisión. |

---

## 9. Lo que este modelo no prueba

- No prueba que la agencia pague.
- No prueba que la IA capture el 60 %.
- No prueba que el importador use el portal.
- No reemplaza los 3 pilotos y la agencia ancla.

**Es una hipótesis para llevar a la entrevista, no una promesa para el cliente.**

---

## Lecturas relacionadas

- Precios: [04-modelo-de-negocio.md](04-modelo-de-negocio.md)
- Costos técnicos: [05-arquitectura-integraciones-costos.md](05-arquitectura-integraciones-costos.md)
- GTM: [07-go-to-market-buenaventura.md](07-go-to-market-buenaventura.md)
- Cotización: [anexos/cotizacion.md](anexos/cotizacion.md)
- Piloto: [anexos/piloto-kpi.md](anexos/piloto-kpi.md)
