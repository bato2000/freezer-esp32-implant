# TEMPORARY-REGWATCH: borrar al terminar la investigación del compresor

Sondeo **solo de lectura** de registros sin nombre (`0C/10`, `0C/08`, `0C/07`, `0C/2B`, `0C/2F`, ...) para ver si
alguno sigue al compresor. Está desactivado por defecto y es temporal.

## Activar (solo durante la prueba)

En el YAML, dentro de `freezer_bus:`:

    register_watch: true   # TEMPORARY-REGWATCH

Después: "Clean Build Files", compilar, y poner el nivel del log en INFO. Salen líneas como
`regwatch 0C/2B f40: 00 A0 -> 00 90` (y `first:` la primera vez que se lee cada registro). Comparar la hora de cada
cambio con las horas de arranque/parada de `binary_sensor.cocina_compresor_nevera`.

## Borrar al terminar

`grep -rn TEMPORARY-REGWATCH .` lista todo. Hay que quitar:

- `components/freezer_bus/__init__.py`: `CONF_REGISTER_WATCH`, la opción del esquema y el `add_build_flag`.
- `components/freezer_bus/node02_engine.h/.cpp`: bloques `#ifdef FREEZER_REGWATCH` (`Inflight::Watch`,
  `WATCH_LIST`, `is_watch_reply`, `apply_watch`, `take_watch_change`, el bloque de `build_answer`, el `case` de `commit`).
- `components/freezer_bus/bus_c3.h/.cpp`: `Kind::RegWatch`, campos `w*`, cola de 64 y el vaciado de cambios.
- `components/freezer_bus/freezer_bus_component.cpp`: el `case BusEvent::Kind::RegWatch`.
- `host-test/test/test_engine/test_engine.cpp`: `test_regwatch_reads_and_logs_changes` y su `RUN_TEST`.
- Este archivo, y la línea comentada del YAML de ejemplo.
- El apartado "Pendiente: borrar el sondeo de registros" de `claude/modos-de-la-nevera.md` en el Project "Nevera".
