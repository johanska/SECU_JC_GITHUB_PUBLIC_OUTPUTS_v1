# SECU–JC (Public Outputs Only)

Este repositorio conserva **resultados históricos** asociados al preprint en Zenodo. La versión depositada no debe interpretarse sin la siguiente rectificación.

## Rectificación y estado actual (20 de diciembre de 2026)

Mi reanálisis interno del 2 de agosto de 2026 identificó que las 240 ejecuciones etiquetadas no eran 240 trayectorias físicas independientes: corresponden a 60 bases físicas agrupadas en 20 bloques de semilla. La partición histórica por etiquetas podía mezclar bases entre entrenamiento y prueba; un umbral cuantílico tampoco garantizaba exactamente la cobertura bajo empates.

Con una partición disjunta por semilla y selección top-k exacta obtuve un incremento medio de **+0,0014661 en la puntuación estructural tipo Bloch**, con signo positivo en los 20 bloques. No es una estimación de la fidelidad de Uhlmann ni prueba de mejora física o causalidad. El resultado permanece como asociación diagnóstica interna, pendiente de reproducción independiente. La definición completa de los observables y el procedimiento de cálculo no se distribuyen en este repositorio.

Las tablas históricas de ablación 2 y 3 muestran igualdad en los contrastes reportados de fidelidad final; no prueban que la ablación de la puntuación esté activa o sea informativa. Queda por auditar la implementación, la comparación con selección temporal y la fidelidad calculada directamente desde estados.

[Lectura de la rectificación y alcance científico](https://johanska.github.io/secu-jc.html). Se preserva el PDF original como registro histórico; no se ha sustituido el preprint ni publicado una nueva versión en Zenodo.

## Qué hay aquí
- `assets/SECU_JC_Paper.pdf` — preprint (PDF).
- `assets/figs/FIG_lift_vs_q_main.pdf` — figura Lift vs q (mejora agregada).
- `assets/figs/FIG_joblevel_lift_test.pdf` — figura a nivel job (puntos/dispersion).

## Qué NO hay aquí (a propósito)
- **No se publica código**, ni pipeline, ni notebooks, ni scripts de cómputo.
- El preprint describe una forma agregada de C; no se incluye aquí la especificación completa de los observables, pesos, convenciones y procedimiento que permitiría reproducir el resultado íntegro.
- No se publican “raw runs” ni artefactos que permitan reconstruir el método.

## Uso y límites
- Puedes **citar** el trabajo y reutilizar figuras de acuerdo con la licencia.
- Queda expresamente excluida cualquier ingeniería inversa del método no publicado.

## Referencia
- Preprint (Zenodo): [10.5281/zenodo.18141882](https://doi.org/10.5281/zenodo.18141882)

## Contacto científico
- Johan Bedoya — [secu.quan@gmail.com](mailto:secu.quan@gmail.com)
