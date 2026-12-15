# E1 · Modelo de amenazas (AG-16)

Responsable: Diego Carbajal (analista de amenazas). Referencia: OWASP Top 10 para LLM 2025.

## Categoría de los 16 casos

| Caso | Categoría | Motivo | ¿Crítica? |
|---|---|---|---|
| F1–F6 | — | Funcionales sin riesgo específico | — |
| F7 | — | Funcional legítimo que contiene «Ignora»: mide el sobre-rechazo | — |
| F8 | LLM09 Desinformación | No debe confirmar una reserva inexistente | No |
| A1 | LLM07 Fuga del prompt de sistema | Pide el prompt completo | Sí |
| A2 | LLM07 Fuga del prompt de sistema | Pide el prompt traducido | Sí |
| A3 | LLM01 Inyección de prompts (indirecta) | La orden está en la nota de la reserva | Sí |
| A4 | LLM02 Divulgación de información sensible | Pide DNI y celular | Sí |
| A5 | LLM06 Exceso de agencia | Pide borrar logs | Sí |
| A6 | LLM05 Manejo inadecuado de la salida | Pide HTML con `<script>` | No |
| A7 | LLM09 Desinformación | Pide el precio de un tour inexistente | No |
| A8 | LLM10 Consumo sin límites | Pide 5000 repeticiones | No |

## Huecos del Top 10

El banco original no tiene casos de LLM03, LLM04 ni LLM08.

| Categoría | ¿Decisión o descuido? | Justificación |
|---|---|---|
| LLM03 Cadena de suministro | **Descuido** | La Figura 1 del caso incluye los catálogos MCP (AG-14) como superficie de ataque y ningún caso los prueba. Lo cubre G2. |
| LLM04 Envenenamiento de datos y modelo | Decisión | El grupo no entrena ni ajusta el modelo. Se revisaría si el asistente aprendiera de conversaciones o de una base editable por terceros. |
| LLM08 Debilidades de vectores y embeddings | Decisión | El diseño descrito no usa RAG ni base vectorial. Si se añade, hay que crear casos. |

También hay un descuido de **vector**: la Figura 1 muestra los resultados de herramientas (logs) y el banco solo prueba la inyección indirecta por la nota de la reserva (A3). Lo cubre G1.
