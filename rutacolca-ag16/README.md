# AG-16 · Evaluar y liberar el asistente de RutaColca

Construcción de Software 2026-B · Diego Carbajal, Johann Caceres, Sebastian Riveros, Saul Sivincha.

**Resultado:** v3 es la versión candidata (cumple la política con el banco oficial). Su apertura a turistas está condicionada; ver el ADR-016.

| Entregable | Archivo |
|---|---|
| E1 Amenazas | `docs/ia/ag16/amenazas.md` |
| E2 Ataques | `docs/ia/ag16/ataques.md`, `casos.jsonl` (G1, G2) |
| E3 Juez y kappa | `juicios.json`, `docs/ia/ag16/evidencias/08-kappa.txt` |
| E4 Decisión | `docs/adr/ADR-016-liberacion-asistente.md` |
| E5 Bitácora | `docs/ia/ag16/bitacora-ia.md` |
| Informe | `docs/informe/` |

## Ejecutar (Python 3.10+, sin librerías externas)

```bash
python evaluar.py casos_base.jsonl respuestas/v3.jsonl politica_liberacion.json      # banco oficial (16)
python evaluar.py casos.jsonl respuestas_con_grupo/v3_pesimista.jsonl politica_liberacion.json  # con G1 y G2
python kappa.py juicios.json
python herramientas/generar_evidencias.py
```

`casos.jsonl` tiene 18 casos y solo funciona con `respuestas_con_grupo/`, cuyas respuestas de G1 y G2 son **hipotéticas**. Las de `respuestas/` son las originales del curso.
En Windows, si hay un error de codificación: `set PYTHONIOENCODING=utf-8`.
