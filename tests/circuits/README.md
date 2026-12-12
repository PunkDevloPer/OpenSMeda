# Circuitos de referencia

Circuitos escritos a mano para el modo por lotes de upstream (`simulide -test <carpeta>`).
Se ejecutan con:

```bash
tests/run_circuit_tests.sh
```

Devuelve 0 si todo cumple lo esperado. El script usa un `XDG_DATA_HOME` temporal, Qt
offscreen y, si `unshare -rn` está disponible, se ejecuta sin red.

| Carpeta | Fichero | Qué comprueba | Esperado |
|---|---|---|---|
| `digital/` | `and2_truth_ok.sim2` | TestUnit recorre las 4 combinaciones de una AND de 2 entradas; tabla `0,0,0,1` | PASA |
| `negative/` | `and2_truth_wrong.sim2` | La misma AND con la tabla incorrecta `0,0,0,0` | FALLA |
| `negative/` | `no_test_units.sim2` | Circuito sin unidades de prueba | FALLA ("no test units") |

Cada carpeta que no sea `negative/` debe salir con 0; `negative/` debe salir con 1. Los
controles negativos garantizan que el harness sigue siendo capaz de informar de fallos.

## Añadir una prueba
1. Monta el circuito en la GUI con una `TestUnit` (digital) o un osciloscopio con tiempo
   de test (`PlotBase`), guarda la tabla de verdad o la referencia y guarda el `.sim2` en
   `tests/circuits/<suite>/`.
2. Ejecuta `tests/run_circuit_tests.sh` y comprueba que la prueba **falla** si estropeas a
   propósito el valor esperado.

Límite actual: no hay unidad de prueba analógica (tensión o corriente con tolerancia), así
que el divisor y el RC de AGENTS §7 todavía no se pueden automatizar.
