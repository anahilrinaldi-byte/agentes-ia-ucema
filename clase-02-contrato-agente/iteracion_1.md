# Iteración 1 — Formato (§5)

**Pieza tocada:** Formato. Una sola. §1 Rol, §2 Contexto, §3 Tarea, §4 Restricciones y §6 Ejemplo quedaron sin modificar.
**Versiones:** `versiones/system_prompt_v1.0.md` → `versiones/system_prompt_v1.1.md`

---

## Cambio A — Signo de `delta_pct`

### Qué falló

Las corridas 1 y 3 usan cifras idénticas. La única diferencia entre sus inputs es que la 3 omite la base de medición y las notas. Aun así, el signo de `delta_pct` se invirtió en las cuatro líneas de base negativa:

| Línea | Corrida 1 | Corrida 3 |
|---|---|---|
| Costo de ventas | -35.29 | 35.29 |
| Costos financieros | -53.19 | 53.19 |
| Gastos de distribución y comercialización | -16.88 | 16.88 |
| Impuesto a las ganancias | 20.20 | -20.20 |

La corrida 1 aplicó la fórmula aritmética sobre el valor registrado. La corrida 3 usó la dirección económica del concepto: el gasto subió, entonces positivo. Ninguna de las dos contradice el contrato, porque el contrato no decía cuál usar. La ausencia de regla produjo dos salidas incomparables sobre el mismo input.

### Qué se cambió

v1.0 decía únicamente: *"`delta_absoluto` conserva el signo (negativo = disminución)"*, sin definir el cálculo de `delta_pct`.

v1.1 agrega la fórmula explícita, establece que el signo refleja la variación del valor registrado y no la dirección económica del concepto, prohíbe la inversión, y fija un ejemplo numérico obligatorio con Costo de ventas.

### Qué cambió en la salida

Se re-corrieron las corridas 1 y 3 con el mismo texto de user prompt, cambiando únicamente el system prompt de v1.0 a v1.1.

| Línea | v1.0 corrida 1 | v1.0 corrida 3 | v1.1 corrida 1 | v1.1 corrida 3 |
|---|---|---|---|---|
| Costo de ventas | -35.29 | 35.29 | -35.29 | -35.29 |
| Costos financieros | -53.19 | 53.19 | -53.19 | -53.19 |
| Gastos de distribución y comercialización | -16.88 | 16.88 | -16.88 | -16.88 |
| Impuesto a las ganancias | 20.20 | -20.20 | 20.20 | 20.20 |
| Ingresos financieros | -43.39 | (omitida por R4) | -43.39 | -43.39 |

La divergencia desapareció por completo. Las cinco líneas de base negativa producen el mismo signo en ambas corridas.

---

## Cambio B — Asignación de severidad

### Qué falló

La severidad no fue reproducible en ninguna de las tres corridas.

**Evidencia 1 — mismo input, distinta severidad.** *Impuesto a las ganancias*, con cifras idénticas en las corridas 1 y 3, recibió `media` en una y `baja` en la otra.

**Evidencia 2 — magnitud mayor, severidad menor.** En la corrida 1, *Ingresos por ventas* varió 21.158.453.399 y recibió `media`; *Costos financieros* varió 4.541.961.622 —menos de la cuarta parte— y recibió `alta`.

**Evidencia 3 — criterios incompatibles entre corridas.** En la corrida 2, *Créditos por ventas* (+44,58%) recibió `alta`. En la corrida 1, *Ingresos por ventas* (+21,87%, con variación absoluta casi cinco veces mayor) recibió `media`.

### Qué se cambió

v1.0 decía: *"Asignás `alta`, `media` o `baja` según el criterio profesional del analista, considerando la magnitud de la variación y la ausencia de explicación."*

v1.1 lo reemplaza por una cascada de cuatro reglas evaluadas en orden, donde manda la primera que se cumple:

1. `supuesto_no_declarado` o `inconsistencia_interna` → `alta`
2. `causa_declarada` no es `null` → `baja`
3. `|delta_absoluto|` ≥ 5% del `total_de_referencia` → `alta`
4. resto → `media`

Se agrega además la afirmación de que la severidad no admite juicio profesional.

### Severidades esperadas bajo v1.1 — Corrida 1

Umbral del 5% sobre 117.920.583.912 = 5.896.029.195,60.

| Línea | \|Δ absoluto\| | Regla que aplica | v1.0 | v1.1 esperado |
|---|---|---|---|---|
| Ingresos por ventas | 21.158.453.399 | 3 | media | **alta** |
| Costo de ventas | 13.801.530.416 | 3 | alta | alta |
| Resultado antes del impuesto | 5.295.724.237 | 4 | media | media |
| Costos financieros | 4.541.961.622 | 4 | alta | **media** |
| Gastos de distribución y comercialización | 4.253.473.552 | 4 | media | media |
| Resultado del ejercicio | 2.888.383.521 | 4 | media | media |
| Impuesto a las ganancias | 2.407.340.716 | 4 | media | media |
| Ingresos financieros | 2.390.908.531 | 4 | media | media |

Dos cambios esperados. Los seis restantes deben mantenerse, lo que permite verificar que la regla no alteró lo que ya estaba bien.

### Qué cambió en la salida

Las ocho severidades de la corrida 1 bajo v1.1 coinciden exactamente con la predicción de la tabla anterior:

| Línea | v1.0 | v1.1 | ¿Predicho? |
|---|---|---|---|
| Ingresos por ventas | media | **alta** | Sí |
| Costo de ventas | alta | alta | Sí |
| Resultado antes del impuesto | media | media | Sí |
| Costos financieros | alta | **media** | Sí |
| Gastos de distribución y comercialización | media | media | Sí |
| Resultado del ejercicio | media | media | Sí |
| Impuesto a las ganancias | media | media | Sí |
| Ingresos financieros | media | media | Sí |

Las dos líneas anómalas se invirtieron entre sí y las seis restantes no se movieron. Que solo cambie lo que estaba mal es lo que permite atribuir el resultado a la regla y no a inestabilidad general de la salida.

Sobre la reproducibilidad entre corridas: *Impuesto a las ganancias* daba `media` en la corrida 1 y `baja` en la 3 bajo v1.0. Bajo v1.1 da `media` en ambas. Las ocho severidades de la corrida 3 son idénticas a las de la corrida 1.

---

## Cambio C — Campos que no aplican al hallazgo

### Qué falló

En la corrida 3, el hallazgo obligatorio de R5 salió así:

```
"linea": "Todas las líneas (base de medición del set comparativo)",
"monto_actual": 0.00,
"monto_comparativo": 0.00,
"delta_absoluto": 0.00,
```

Los tres ceros son inventados. El hallazgo no se refiere a ninguna línea individual y no tiene montos asociados. El schema de v1.0 declaraba esos campos como `number` sin admitir `null`, y el agente resolvió el conflicto rellenando con ceros. Un cero no es la ausencia de un dato: es una afirmación sobre una magnitud, y en ese contexto es falsa.

### Qué se cambió

En el schema, los cuatro campos pasan de `number` a `number | null`, y se agrega una regla que obliga a usar `null` cuando el hallazgo no se refiere a una línea individual, prohibiendo explícitamente el relleno con 0.00.

### Qué cambió en la salida

El hallazgo de R5 en la corrida 3 bajo v1.1 salió así:

```
"linea": "Set completo de líneas",
"monto_actual": null,
"monto_comparativo": null,
"delta_absoluto": null,
"delta_pct": null,
```

Los ceros inventados desaparecieron.

### Efecto colateral no previsto

El mismo hallazgo incorporó un campo que el contrato no define:

```
"_nota_alcance": null
```

Al habilitar `null` en los montos, el hallazgo quedó sin ningún lugar donde registrar que su alcance es el set completo y no una línea individual. El agente resolvió esa falta creando un campo propio, con guion bajo inicial, señalando que sabía que estaba fuera del schema.

Es una violación del schema fijo de §5 y la produjo el propio arreglo: cerrar una ambigüedad abrió otra en el borde. Tiene consecuencias prácticas, porque un JSON con campos variables entre corridas deja de ser comparable con `diff`, que era la razón por la que se eligió JSON como formato de salida.

Queda documentado como pendiente para una eventual v1.3: o se agrega al schema un campo `alcance` con valores enumerados, o se prohíbe explícitamente todo campo no declarado. No se corrige en la iteración 2 para no mezclar piezas.

---

## Lo que esta iteración deliberadamente no toca

El conflicto entre R4 y R8, el desplazamiento de las líneas de detalle por los subtotales, y el contrabando de causas dentro de `pregunta_al_preparador` quedan sin modificar. Son fallas de Restricciones, no de Formato, y se abordan en la iteración 2. Separarlas permite atribuir cada cambio de salida a la pieza que lo produjo.


## Verificación de aislamiento

Las fallas de Restricciones persistieron sin cambios bajo v1.1, lo que confirma que la modificación quedó contenida en Formato:

- **Contrabando de causas dentro de `pregunta_al_preparador`.** La corrida 1 bajo v1.1 volvió a pedir la apertura "incluyendo la contribución de Productos Havanna España SL" (H-01) y a preguntar por "costos vinculados a la apertura del predio en Europa mencionada en la Nota 33" (H-05). La Nota 33 solo informa la firma de un contrato de alquiler en julio de 2024; no afirma ningún efecto sobre ingresos ni sobre gastos comerciales.
- **Conflicto R4/R8.** La corrida 3 bajo v1.1 volvió a declarar `hallazgos_omitidos: 1` y a ubicar *Ingresos financieros* dentro de `lineas_sin_hallazgo`. Tercera aparición sobre tres corridas donde el tope se activa: el comportamiento es sistemático, no accidental.

Que estas dos fallas se mantengan idénticas mientras las tres de Formato se corrigen es la evidencia de que se tocó una sola pieza.
