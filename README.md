---
titulo: "Levante — torre de control y portal white-label para agencias de aduanas"
estado: "tesis cerrada / pre-MVP"
fecha: "2026-12-03"
version: "1.0"
confianza: "A/B"
relacionados:
  - "00-veredicto.md"
  - "01-mercado-y-competencia.md"
  - "02-problema-y-propuesta.md"
  - "03-producto-mvp.md"
  - "04-modelo-de-negocio.md"
  - "05-arquitectura-integraciones-costos.md"
  - "06-ia-y-mejoras.md"
  - "07-go-to-market-buenaventura.md"
  - "08-riesgos-y-cierre.md"
  - "09-fuentes.md"
  - "10-costos-y-roi.md"
  - "datos/README.md"
---

# Popochudo Levante

**El levante sin perseguir a nadie.**

Levante es una **torre de control y un portal white-label** para agencias de aduanas en Colombia: recibe correos y PDFs de navieras, terminales y clientes, extrae hitos, marca excepciones, coordina inspecciones y le da al importador un portal con el estado de su carga, sin reemplazar el software de declaración de la agencia.

No es un ERP aduanero. No es un motor de declaraciones. No es un BPO. No toca SYGA, VUCE ni NSGA en el MVP.

**Empresa:** Popochudo.  
**Producto:** Levante.  
**Repositorio:** `github.com/DanielRRL/popochudo-adunas` (privado).  
**Cliente:** agencias de aduanas Nivel 1 y 2 en Buenaventura, Cartagena, Barranquilla y Santa Marta.  
**Usuario:** jefe de operaciones y analistas de la agencia.  
**Beneficiario:** el importador, que recibe un portal white-label.

---

## Alcance del repositorio

Este repositorio contiene únicamente el expediente de **Levante**: tesis, mercado, producto, precios, costos, cotización, go-to-market y validación. No incluye exploraciones de otros sectores ni proyectos anteriores.

---

## Veredicto en una línea

> **GO condicional con contactos en puerto:** la tesis es correcta, pero solo se construye si consigues **3 pilotos y 1 agencia ancla en 30–45 días**.  
> **Ventana:** 12–18 meses antes de que WiseTech/E2open empaquete visibilidad global.

| Indicador | Meta |
|---|---:|
| Agencias objetivo | **70–90** (N1/N2 + N3 con volumen) |
| Clientes a 12 meses | **10–15** |
| Ingreso mensual | **$25–40M COP** |
| Margen bruto | **75–80 %** |
| Setup por agencia | **$2,5M COP** |
| Plan N2 | **$1,8M + IVA/mes** |
| Plan N1 | **$3,2M + IVA/mes** |
| Pilotos | **3** |
| Agencia ancla | **1** |

---

## Qué vende la idea

> **“Tus importadores ven el estado de su carga sin llamarte. Tú te ves como una agencia moderna. Nosotros no tocamos tu software de aduana.”**

La agencia no compra “ahorro de bodegaje”: el bodegaje lo paga el importador. La agencia compra:

1. **Menos persecución:** menos correos y llamadas de “¿cómo va mi carga?”.
2. **Menos reclamos:** alertas antes de que el sobrecosto se convierta en reclamo.
3. **Retención:** un portal white-label que la hace ver profesional frente a sus importadores.
4. **Eficiencia operativa:** excepciones y documentos en una sola bandeja.
5. **Tranquilidad:** auditoría y trazabilidad de cada operación.

El **ahorro de bodegaje/demora** es el argumento para el importador, no para la agencia.

---

## Índice

| Documento | Qué contiene |
|---|---|
| [00-veredicto.md](00-veredicto.md) | Decisión, condiciones, ventana y qué haría fracasar la idea. |
| [01-mercado-y-competencia.md](01-mercado-y-competencia.md) | ~178 agencias (170–180), 70–90 objetivo, puertos, Open/WiseTech/E2open y competidores. |
| [02-problema-y-propuesta.md](02-problema-y-propuesta.md) | Incentivo, fricción física, inspecciones y propuesta white-label. |
| [03-producto-mvp.md](03-producto-mvp.md) | 3 pantallas, flujo, alcance, exclusiones y aceptación. |
| [04-modelo-de-negocio.md](04-modelo-de-negocio.md) | Precios, IVA, unit economics, CAC y contratos. |
| [05-arquitectura-integraciones-costos.md](05-arquitectura-integraciones-costos.md) | Go/Postgres/Next.js, integraciones, costos y SLA. |
| [06-ia-y-mejoras.md](06-ia-y-mejoras.md) | IA, guardrails, roadmap y mejoras. |
| [07-go-to-market-buenaventura.md](07-go-to-market-buenaventura.md) | Cómo conseguir la primera reunión y los 3 pilotos. |
| [08-riesgos-y-cierre.md](08-riesgos-y-cierre.md) | WiseTech/E2open, BPO, datos, seguridad y cierre. |
| [09-fuentes.md](09-fuentes.md) | Fuentes, enlaces y notas de verificación. |
| [10-costos-y-roi.md](10-costos-y-roi.md) | Costo del dolor, ROI, costo de servir y decisiones de precio. |

### Anexos

| Archivo | Contenido |
|---|---|
| [anexos/one-pager.md](anexos/one-pager.md) | One-pager para la primera reunión. |
| [anexos/cotizacion.md](anexos/cotizacion.md) | Plantilla de cotización N1/N2 con IVA y retefuente. |
| [anexos/guia-entrevista.md](anexos/guia-entrevista.md) | 52 preguntas para jefes de operaciones. |
| [anexos/piloto-kpi.md](anexos/piloto-kpi.md) | Piloto de 3 semanas y KPI. |
| [anexos/precios.csv](anexos/precios.csv) | Planes, IVA, retefuente y neto. |

### Datos

| Archivo | Contenido |
|---|---|
| [datos/README.md](datos/README.md) | Qué datos faltan, fuentes y reglas de captura. |
| [datos/agencias.csv](datos/agencias.csv) | Plantilla del universo de agencias. |
| [datos/entrevistas.csv](datos/entrevistas.csv) | Plantilla de entrevistas y dolor. |
| [datos/costos.csv](datos/costos.csv) | Plantilla de costos, demora y precios. |

---

## Lo que Levante no es

- No es un software de declaración.
- No es un prevalidador.
- No es un ERP aduanero.
- No es un BPO: tu equipo no opera expedientes.
- No integra SYGA, VUCE ni NSGA en el MVP.
- No usa WhatsApp en el MVP.
- No reemplaza a Open COMEX, Suaduana, AduanaLink ni CargoWise.

---

## La regla de oro

> **No se escribe código de producción hasta tener 3 pilotos y 1 agencia ancla.**

El primer piloto se opera con correos reenviados, una bandeja simple y un portal básico. El software se construye para quitarle trabajo a la agencia, no para “probar si funciona”.

---

## Primer paso

1. Pedir **5 reuniones** en Buenaventura con jefes de operaciones.
2. Mostrar el one-pager y un mockup con sus propios correos.
3. Ofrecer **piloto gratis de 3 semanas** con KPI y compromiso de compra.
4. Cerrar **1 agencia ancla** que dé acceso a correos/PDFs y co-diseñe.
5. Si no hay 3 pilotos, no construir.

Ver [07-go-to-market-buenaventura.md](07-go-to-market-buenaventura.md).

---

## Registro de cambios

| Fecha | Cambio |
|---|---|
| 2026-12-03 | Se crea la tesis Levante con costos/ROI, cotización y plantillas de datos. |
| 2026-12-03 | Se deja el repositorio con el alcance exclusivo de Levante. |
