# Datos para validar Levante

**No hay datos primarios todavía.** Esta carpeta es para capturarlos durante las entrevistas y los pilotos, no para inventarlos.

## Archivos

| Archivo | Qué contiene |
|---|---|
| `agencias.csv` | Universo de agencias: nivel, puerto, operaciones, contacto y software actual. |
| `entrevistas.csv` | Una fila por entrevista: dolor, tiempos, inspecciones, reclamos y disposición a pagar. |
| `costos.csv` | Costos de demora, bodegaje, inspección, hora de analista y precios de Levante. |

## Fuentes

- **DIAN:** registro de agencias de aduanas autorizadas y niveles.
- **Puertos y terminales:** SPRBUN, APM Terminals, Contecar, TCB, TCBuen.
- **Gremios:** FITAC, cámaras de comercio, asociaciones logísticas.
- **Agencias:** jefe de operaciones, gerente, analista senior.
- **Navieras/terminales:** tarifas de demora, bodegaje y días libres.
- **Entidades:** DIAN, ICA, INVIMA, Policía Antinarcóticos (tiempos de inspección).

## Reglas

1. Cada dato debe tener fuente y fecha.
2. No mezclar precios de Levante con costos del cliente.
3. No usar datos de una agencia para otra sin permiso.
4. Anonimizar antes de compartir.
5. Si no hay dato, dejar vacío y marcar “pendiente”; no estimar sin decirlo.

## Cómo usarlos

1. Llenar `agencias.csv` con 50–70 agencias N1/N2/N3.
2. Entrevistar 15 y registrar en `entrevistas.csv`.
3. Calibrar `10-costos-y-roi.md` con los promedios reales.
4. Actualizar `09-fuentes.md` con lo verificado.
5. No construir hasta tener 3 pilotos y 1 agencia ancla.

## Lecturas relacionadas

- Entrevista: [../anexos/guia-entrevista.md](../anexos/guia-entrevista.md)
- Costos y ROI: [../10-costos-y-roi.md](../10-costos-y-roi.md)
- Fuentes: [../09-fuentes.md](../09-fuentes.md)
- Piloto: [../anexos/piloto-kpi.md](../anexos/piloto-kpi.md)
