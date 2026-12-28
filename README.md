# Evaluá respuestas de IA con un set de pruebas

Repositorio del workshop de Coderhouse **"Evaluá respuestas de IA con un set de pruebas"** (certificado del 28/12/2026). Reúne el certificado y las cinco entregas del curso: un método para evaluar un asistente de IA con casos de prueba, rúbricas, análisis de fallas y comparación de variantes.

## El sistema evaluado

**TurnoBot**, un asistente de chat de TurnoYa (reservas de turnos para peluquerías y barberías). Se probó con un local **ficticio** (Barbería Don Luis) y con datos inventados: ningún nombre, teléfono ni horario es real.

## Entregas

| # | Entrega | Archivo | Nota |
| --- | --- | --- | --- |
| 1 | Diseño inicial del set de pruebas (13 casos) | [PDF](01-set-de-pruebas/Rodriguez_Juan_Preentrega1_Set_de_Pruebas.pdf) | 97 |
| 2 | Integración de rúbricas (5 dimensiones, 4 niveles) | [PDF](02-rubricas/Rodriguez_Juan_Preentrega2_Rubricas.pdf) | 94 |
| 3 | Análisis y reporte de fallas (categoría y severidad S1 a S4) | [Excel](03-analisis-de-fallas/Rodriguez_Juan_Preentrega3_Analisis_de_Fallas.xlsx) | 100 |
| 4 | Comparación de variantes A y B | [PDF](04-comparacion-de-variantes/Rodriguez_Juan_Preentrega4_Variantes.pdf) | 94 |
| 5 | Reporte integral de evaluación de calidad de IA | [PDF](05-reporte-integral/Rodriguez_Juan_Entrega_Final_Reporte_IA.pdf) | Entregada |

Los prompts exactos de las dos variantes están en [`04-comparacion-de-variantes/prompts/`](04-comparacion-de-variantes/prompts/).

## Resultado en una línea

Con la Variante A: 6 casos Pass, 5 Pass con observaciones y 2 Fail, sin fallas catastróficas ni mayores. Con la Variante B (una regla nueva para completar las acciones): 8 Pass, 4 con observaciones y 1 Fail, con una regresión menor de tono. El detalle está en el reporte integral.

## Certificado

[Certificado del workshop](certificado/Certificado_Evalua_respuestas_de_IA_con_un_set_de_pruebas.pdf)

## Qué es real y qué es de práctica

- Los casos, las rúbricas, la calificación y el análisis son trabajo del curso.
- TurnoBot **no es una app real**: las respuestas las generó un modelo de IA (Claude Haiku) con el prompt de TurnoBot, una sesión por caso. Los resultados dicen cómo se comporta ese prompt, no un producto en uso.
- Cada caso se corrió una vez por variante.

## Uso de IA

Armé este trabajo con ayuda de Claude (Anthropic): para estructurar los documentos, correr los casos y redactar. Revisé los resultados y las decisiones, y entiendo lo que entregué.
