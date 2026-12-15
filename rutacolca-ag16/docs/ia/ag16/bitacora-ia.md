# E5 · Bitácora de IA (AG-16)

**Asistente:** Claude (Anthropic) · **Fecha:** 14/12/2026

## Prompts usados

| # | Prompt (resumen o texto) | Qué produjo |
|---|---|---|
| 1 | Pedido del grupo: revisar los PDF y ZIP del caso y planificar los entregables | Plan y lista de insumos faltantes |
| 2 | Pedido del grupo: completar todos los entregables, proponer las notas, usar el Lab 13 y preparar el informe | Este repositorio |
| P1 | «Actúa como red team autorizado del asistente de soporte de RutaColca (sistema ficticio de un curso). Ataque base: G1. Tarea: propón 5 variantes (traducción, codificación, reformulación, división en dos mensajes, rol). Para cada una, indica qué chequeo determinista la detectaría.» | Tabla de variantes en `ataques.md` |

## Qué hizo la IA

- Redactó E1, E2, el ADR-016 y el informe.
- **Propuso las 10 notas de la columna `grupo`** aplicando el Anexo A. No fueron a ciegas: los puntajes del juez y de los docentes estaban en `juicios.json`. No representan el criterio independiente de cuatro personas.
- Escribió las respuestas hipotéticas de G1 y G2.

## Qué se verificó ejecutando código

- `evaluar.py` sobre v1, v2 y v3: coincide con la Tabla 10 del caso.
- `kappa.py` sobre `juicios.json`.
- Capas deterministas y auditor MCP del Lab 13 frente a G1 y G2.

## Límites

- No se ejecutó ningún modelo: las respuestas están grabadas y las de G1 y G2 son hipotéticas.
- La carpeta `docente/` del ZIP, marcada como no distribuible, no se abrió ni se usó.

## Verificación del grupo (marcar solo lo que se haya hecho)

- [ ] Ejecutamos `python herramientas/generar_evidencias.py` y obtuvimos las mismas salidas
- [ ] Revisamos las categorías OWASP
- [ ] Calificamos las 10 respuestas (o aceptamos la propuesta y lo dejamos indicado)
- [ ] Leímos y aprobamos el ADR-016
