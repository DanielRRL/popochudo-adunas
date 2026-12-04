---
titulo: "Mercado y competencia — agencias, puertos y gigantes"
estado: "borrador avanzado"
fecha: "2026-12-03"
version: "1.0"
confianza: "A/B"
relacionados:
  - "00-veredicto.md"
  - "02-problema-y-propuesta.md"
  - "04-modelo-de-negocio.md"
  - "09-fuentes.md"
---

# Mercado y competencia

## 1. El mercado real

| Dato | Cifra | Nota |
|---|---:|---|
| Agencias de aduanas autorizadas | **~178** | Rango 170–180; registro DIAN, Niveles 1–4. |
| Mercado objetivo real | **70–90** | N1/N2 de alto volumen y N3 con volumen relevante; N4 no paga ticket enterprise. |
| Puertos principales | **4** | Buenaventura, Cartagena, Barranquilla, Santa Marta. |
| Terminales | SPRBUN, APM, Contecar, TCB, TCBuen | Cada una con su portal. |
| Agentes de carga / freight forwarders | ~360 | Canal y competencia. |
| Operaciones por agencia N1 | **300–1.000+/mes** | Justifica ticket $1,8M–$3,2M. |

**Conclusión:** es un mercado **concentrado y pequeño**. El volumen se concentra en ~60 agencias N1/N2; el target de 70–90 incluye N2 grandes y N3 con volumen relevante. No necesitas 178 clientes; necesitas 10–15 cuentas para $25–40M/mes.

---

## 2. Los puertos

### Buenaventura

- Principal puerto del Pacífico colombiano.
- Carga de importación/exportación, contenedores, granel.
- Fricción física: inspecciones, patios, turnos, documentos, coordinación con Antinarcóticos/ICA/INVIMA.
- Menos digitalización que Cartagena; más dependencia de correos/llamadas.
- **Es el beachhead natural** si tienes contactos.

### Cartagena

- Hub del Caribe; terminales Contecar/TCB; mayor volumen y madurez.
- Competencia de software y port community más alta.
- Buen segundo mercado.

### Barranquilla / Santa Marta

- Carga granel, carbón, fertilizantes, vehículos; procesos distintos.
- Menos competencia de visibilidad, pero menor volumen de contenedores.

**Estrategia:** empezar por **Buenaventura**, luego Cartagena. No abrir cuatro puertos a la vez.

---

## 3. El gigante: Open Tecnología + WiseTech + E2open

| Hecho | Implicación |
|---|---|
| WiseTech Global adquirió **Open Tecnología** (marzo 2025) | El incumbente local tiene respaldo global, ISO 27001, clientes N1. |
| WiseTech adquirió **E2open** (agosto 2025) | E2open es una red multi-actor de visibilidad logística. |
| Open COMEX sigue operando | Módulos de importación/exportación, VUCE, workflow, tracking, facturación, RADIAN. |
| Integraciones post-fusión lentas | **Ventana de 12–18 meses** para un producto hiperlocal. |

### Qué hace Open / Open COMEX

- Módulos aduaneros: importaciones, exportaciones, registros de importación, tránsitos.
- Regímenes especiales: temporales, transformación/ensamble, DIM-E/Zona Franca.
- Administrativos: financiero, **prevalidador**, **alertas de vencimiento**, indicadores, **workflow**, **tracking de clientes**.
- Robot de importaciones/exportaciones, openAPP, ventanilla electrónica, gestión documental.
- Facturación electrónica, RADIAN, proveedor tecnológico DIAN.
- ISO 9001 / ISO 27001.

**Conclusión:** no compitas en declaración, prevalidador ni workflow interno. Incluso el “tracking” interno ya está cubierto. La oportunidad es **cross-actor y física**: terminal, naviera, entidades, patio, inspecciones, portal white-label.

---

## 4. Competidores con IA

| Software | Qué hace bien | Punto ciego |
|---|---|---|
| **AduanaLink** | IA para importación/exportación, Plan Vallejo, revisión pre-DIAN | Centrado en declaración; poca red multi-actor. |
| **Suaduana** | Analiza documentos, detecta inconsistencias, OEA | Auditoría documental; no coordina inspecciones. |
| **Lurvex** | Formularios, C170, RIM/VUCE, requerimientos DIAN | Cumplimiento; no visibilidad operativa. |
| **Asiscomex** | Del correo a la declaración, Siglo XXI, VUCE, levante, agentes IA | Flujo interno; integración profunda. |
| **aduanasHQ** | VUCE/MUISCA, zonas francas, 17 años | Integración pesada; enterprise. |
| **P4 Software** | Nube, DIAN, zonas francas, INVIMA | Declaración/gestión; no red portuaria. |
| **TLM SIUX** | Registros de importación, VUCE | Comercio exterior; no coordinación. |
| **Softland / Synergysoft** | ERP aduanero/importaciones | ERP; no portal white-label. |
| **CargoWise / Descartes** | Global, freight/customs | Caro, complejo, implementación larga. |

### Lo que todos hacen mal

1. **Optimizan dentro de la agencia**, no entre agencia, terminal, naviera y entidades.
2. **Requieren integración/implementación**; hoy las agencias están enfocadas en NSGA.
3. **No le dan al importador un portal white-label** en tiempo real.
4. **No coordinan inspecciones físicas** con evidencia y estado.
5. **El “tracking” suele ser interno**, no una red compartida.
6. **No resuelven la fricción local** de Buenaventura/Cartagena.

---

## 5. Flujo de clientes de la competencia

1. Venta directa al dueño/gerente de la agencia.
2. Demo con caso real.
3. Implementación 1–3 meses: migración, capacitación, integración.
4. Contrato anual con soporte.
5. Referencias: agencias N1, FITAC, cámaras, terminales.
6. Bundling: declaración + facturación + workflow + RADIAN.
7. Costo de cambio alto: datos, procesos, entrenamiento, integraciones.

**Implicación:** no entras con “otro software de aduana”. Entras como **capa complementaria**, con piloto corto y sin tocar el ERP/NSGA.

---

## 6. El espacio de Levante

| Capa | Quién la cubre | Oportunidad |
|---|---|---|
| Declaración | Open, AduanaLink, Suaduana, Lurvex, Asiscomex | No competir. |
| Prevalidador / C170 | Open, Lurvex, Suaduana | No competir. |
| ERP / facturación | Open, Softland, Synergysoft, P4 | No competir. |
| Workflow interno | Open, Asiscomex | No competir de frente. |
| Portal white-label del importador | Casi nadie | **Oportunidad.** |
| Coordinación de inspecciones | Correos/llamadas | **Oportunidad.** |
| Estado cross-actor (terminal/naviera/entidades) | Portales siloizados | **Oportunidad.** |
| Fricción física en Buenaventura | Nadie la empaqueta | **Moat local.** |

---

## 7. Tamaño y economía

- 70–90 agencias objetivo (N1/N2 y N3 con volumen).
- 10–15 clientes = $25–40M/mes.
- Ticket N2 $1,8M; N1 $3,2M; setup $2,5M.
- Ciclo de venta 3–6 meses.
- CAC $3–5M; payback 2–3 meses con setup.

No es un mercado de “miles de pymes”. Es un mercado de **pocos clientes, ticket alto, venta enterprise**.

---

## 8. Qué falta por validar

- [ ] Confirmar cuántas agencias N1/N2 operan en Buenaventura.
- [ ] Volumen de operaciones por agencia.
- [ ] Cuántas inspecciones/mes y tiempos.
- [ ] Qué software usan y qué odian.
- [ ] Si Open/WiseTech ya ofrece portal white-label.
- [ ] Si aceptan piloto y acceso a correos/PDFs.
- [ ] Disposición a pagar $1,8M–$3,2M.

---

## Lecturas relacionadas

- Veredicto: [00-veredicto.md](00-veredicto.md)
- Problema: [02-problema-y-propuesta.md](02-problema-y-propuesta.md)
- Precios: [04-modelo-de-negocio.md](04-modelo-de-negocio.md)
- Fuentes: [09-fuentes.md](09-fuentes.md)
