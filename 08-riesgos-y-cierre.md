---
titulo: "Riesgos y cierre — qué blindar y cuándo parar"
estado: "borrador avanzado"
fecha: "2026-12-03"
version: "1.0"
confianza: "B"
relacionados:
  - "00-veredicto.md"
  - "01-mercado-y-competencia.md"
  - "04-modelo-de-negocio.md"
  - "05-arquitectura-integraciones-costos.md"
---

# Riesgos y cierre

## 1. Riesgos estructurales

| # | Riesgo | Impacto | Mitigación |
|---|---|---|---|
| R1 | WiseTech/E2open empaqueta visibilidad global | Muy alto | Hiperlocal: inspecciones, patio, documentos, portal white-label. |
| R2 | Open/WiseTech lanza portal white-label | Alto | Velocidad, foco en Buenaventura, relación con agencia ancla. |
| R3 | Producto se vuelve BPO | Muy alto | La excepción la confirma el analista de la agencia; tu equipo no opera. |
| R4 | Agencias no dan acceso a correos | Alto | Reenvío selectivo, NDA, piloto, datos minimizados. |
| R5 | IA no alcanza 90 % | Alto | APIs multimodales, evaluación, excepción humana. |
| R6 | NSGA congela compras | Alto | No integración; capa documental; esperar. |
| R7 | Ciclo de venta > 6 meses | Alto | Ancla, piloto corto, setup, referidos. |
| R8 | Precio no se sostiene | Medio | Tramos, setup, soporte técnico, no BPO. |
| R9 | Fuga de datos | Muy alto | RLS, cifrado, NDA, auditoría, backups. |
| R10 | Fundador solo | Medio | Ancla, socio de dominio, soporte. |

---

## 2. El riesgo WiseTech/E2open

- WiseTech compró Open Tecnología (marzo 2025) y E2open (agosto 2025).
- E2open es una red multi-actor de visibilidad; a mediano plazo puede empaquetar visibilidad global en CargoWise/Open COMEX.
- **Tu ventana:** 12–18 meses.
- **Tu defensa:**
  - Inspecciones físicas y patio.
  - Documentos locales.
  - Turnos con Antinarcóticos/ICA/INVIMA.
  - Portal white-label para la agencia.
  - Relación con la agencia ancla.
  - Conocimiento de Buenaventura.

**No compitas en “visibilidad de hitos navieros”.** Compite en la fricción que el gigante no baja a resolver.

---

## 3. El riesgo BPO

Si tu equipo revisa PDFs, eres un BPO. Con 10 agencias y $25M/mes, un analista aduanero con prestaciones se come 25–30 % del margen.

**Diseño correcto:**

- La IA extrae.
- La confianza se marca.
- El analista de la agencia confirma.
- Tu equipo solo soporte técnico.
- Tu costo operativo es soporte, no nómina aduanera.

---

## 4. El riesgo de datos

Las agencias manejan información confidencial de importadores. Debes blindar:

- NDA y DPA.
- Aislamiento por agencia.
- Cifrado.
- Acceso mínimo.
- Auditoría.
- Retención.
- Borrado al terminar.
- No usar datos para entrenar sin permiso.

---

## 5. Cuándo parar

- No consigues 3 pilotos en 45 días.
- Ninguna agencia da acceso a correos/PDFs.
- La IA no supera 80 % de precisión.
- El KPI no se cumple en 2 pilotos.
- El ciclo de venta supera 6 meses sin ancla.
- WiseTech lanza el portal white-label antes de tu primer cliente.
- El soporte consume > 30 % del ingreso.

**Acción:** no construir; documentar y buscar otra idea.

---

## 6. Cierre

Levante es una **capa de coordinación y visibilidad hiperlocal** para agencias de aduanas. No compite con Open/WiseTech en declaración; compite en la fricción física de Buenaventura y en el portal white-label del importador.

**La tesis:** la agencia paga por menos persecución, menos reclamos y retención; el importador recibe visibilidad y alertas; el ahorro de bodegaje es el argumento secundario.

**La prueba:** 3 pilotos y 1 agencia ancla en 30–45 días. Si se cumple, se construye. Si no, se detiene.

**La frase:**
> **“El levante sin perseguir a nadie.”**

---

## 7. Qué falta por validar

- [ ] ¿Las agencias dan acceso?
- [ ] ¿El KPI se cumple?
- [ ] ¿El precio se sostiene?
- [ ] ¿El soporte no se come el margen?
- [ ] ¿WiseTech reacciona?
- [ ] ¿NSGA congela?
- [ ] ¿Hay ancla?

---

## Lecturas relacionadas

- Veredicto: [00-veredicto.md](00-veredicto.md)
- Competencia: [01-mercado-y-competencia.md](01-mercado-y-competencia.md)
- Precios: [04-modelo-de-negocio.md](04-modelo-de-negocio.md)
- Arquitectura: [05-arquitectura-integraciones-costos.md](05-arquitectura-integraciones-costos.md)
