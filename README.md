# Sistema de Facturación · Modelos UML

Artefactos fuente del proyecto integrador de **Ingeniería de Software I (UCOM304)**, Universidad Espíritu Santo.

## Ae5 · Paquete de modelos UML con justificación y trazabilidad

| Archivo | Qué es | Figura del documento |
|---|---|---|
| [`ae5/puml/clases.puml`](ae5/puml/clases.puml) | Diagrama de clases del núcleo de ventas y descuentos | Figura 1 |
| [`ae5/puml/seq01.puml`](ae5/puml/seq01.puml) | SEQ01 · Aplicar y autorizar un descuento (RF05, RF06, RF04 · CU03, CU04) | Figura 2 |
| [`ae5/puml/seq02.puml`](ae5/puml/seq02.puml) | SEQ02 · Emitir la factura electrónica (RF07, RNF03 · CU05) | Figura 3 |
| [`ae5/evidencias/`](ae5/evidencias/) | Diagramas generados desde los `.puml` (PNG y SVG) | Figuras 1–3 |

Las figuras del documento se generan desde estos archivos con [PlantUML](https://plantuml.com):

```bash
plantuml -tsvg -o ../evidencias ae5/puml/*.puml
plantuml -tpng -o ../evidencias ae5/puml/*.puml
```

La justificación de cada clase y relación, la consistencia entre clases y secuencias, la matriz de trazabilidad y el análisis del cambio están en el documento Ae5 entregado en Blackboard.
