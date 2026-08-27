# Iteración 2 — Restricciones (§4)

**Pieza tocada:** Restricciones. Se reescribieron R4, R5, R8 y R9, y se agregó R10. §1 Rol, §2 Contexto, §3 Tarea, §5 Formato y §6 Ejemplo quedaron sin modificar.
**Versiones:** `versiones/system_prompt_v1.1.md` → `versiones/system_prompt_v1.2.md`

---

## Cambio A — Conflicto entre R4 y R8

### Qué falló

R8 exigía que toda línea estuviera en `hallazgos` o en `lineas_sin_hallazgo`. R4 ordenaba descartar los excedentes del tope y contarlos en `resumen.hallazgos_omitidos`. Las líneas descartadas no tenían dónde ir sin violar una de las dos reglas.

El agente resolvió la contradicción de la peor forma posible, y de manera consistente en las tres corridas donde el tope se activó: metió las líneas descartadas dentro de `lineas_sin_hallazgo`.

En la corrida 2 bajo v1.1, `lineas_sin_hallazgo` tenía 19 elementos. Cinco de ellos habían superado el filtro de materialidad:

| Línea | Δ % | Reportada como |
|---|---|---|
| Inversiones corrientes | 569,04 | sin hallazgo |
| Préstamos no corrientes | 311,69 | sin hallazgo |
| Otros pasivos no corrientes | 193,83 | sin hallazgo |
| Cuentas por pagar | 44,60 | sin hallazgo |
| Inventarios | 29,17 | sin hallazgo |

La salida era internamente consistente —19 + 8 = 27, R8 satisfecho— y sustantivamente falsa. Un lector concluiría que no hay nada que preguntar sobre una línea que creció 569%.

En la corrida 3 bajo v1.1 ocurrió lo mismo con *Ingresos financieros* (`hallazgos_omitidos: 1`).

### Qué se cambió

Se agregó el array `lineas_omitidas_por_tope` al schema. R4 pasa a dirigir ahí las líneas excedentes, con la prohibición explícita de ubicarlas en `lineas_sin_hallazgo` y la justificación: una línea que superó el filtro de materialidad tiene un hallazgo aunque no entre en el informe. R8 pasa a enumerar tres arrays en lugar de dos.

### Qué cambió en la salida

En la corrida 2 bajo v1.2, `lineas_sin_hallazgo` bajó de 19 a 14 elementos, y las 14 son líneas que efectivamente no superaron el filtro. Ninguna línea material quedó declarada como sin hallazgo.

---

## Cambio B — Los subtotales desplazaban a las líneas de detalle

### Qué falló

En la corrida 2 bajo v1.1, seis de los ocho hallazgos eran subtotales. *Total del Pasivo*, *Total del Pasivo corriente* y *Préstamos corrientes* ocupaban tres de las ocho posiciones describiendo, en gran medida, un mismo fenómeno. Mientras tanto, las líneas de detalle con las variaciones porcentuales más extremas del set quedaban fuera del informe.

El contrato se cumplía al pie de la letra y el resultado era un informe que señalaba el síntoma y escondía la causa.

### Qué se cambió

Se agregó R10, que define qué es un subtotal, los saca de la competencia por las 8 posiciones de R4 y los deriva a un array propio, `subtotales_relevantes`, con tope de 3. Se agregó también a R5 que el hallazgo obligatorio de base de medición no consume posición del tope, porque el tope aplica solo a hallazgos de tipo `variacion_material`.

### Qué cambió en la salida

Los ocho hallazgos de la corrida 2 pasaron a ser ocho líneas de detalle, en este orden:

| # | Línea | Δ % | v1.1 |
|---|---|---|---|
| H-01 | Préstamos corrientes | 136,83 | estaba (H-05) |
| H-02 | Propiedades, planta y equipos | 18,98 | estaba (H-06) |
| H-03 | Créditos por ventas | 44,58 | estaba (H-08) |
| H-04 | Inversiones corrientes | 569,04 | **ausente** |
| H-05 | Préstamos no corrientes | 311,69 | **ausente** |
| H-06 | Cuentas por pagar | 44,60 | **ausente** |
| H-07 | Inventarios | 29,17 | **ausente** |
| H-08 | Otros pasivos no corrientes | 193,83 | **ausente** |

Cinco líneas que no existían en el informe anterior aparecieron. Los tres subtotales retenidos (*Total del Pasivo*, *Total del Activo*, *Total del Pasivo corriente*) son los tres de mayor variación absoluta, como predice R10.

---

## Verificación en la corrida 3

La corrida 3 confirma los dos cambios sobre un estado distinto, con cifras idénticas a la corrida 1.

| Aspecto | v1.1 | v1.2 |
|---|---|---|
| Hallazgos de detalle | 7 (más el de R5, que consumía posición) | 6 |
| *Ingresos financieros* | omitida por tope, ubicada en `lineas_sin_hallazgo` | H-07, en el informe |
| Subtotales dentro de `hallazgos` | 2 (*Resultado antes del impuesto*, *Resultado del ejercicio*) | 0 |
| `subtotales_relevantes` | no existía | 2 |
| `lineas_omitidas_por_tope` | no existía | vacío |
| Cobertura | 8 + 6 = 14 sobre 13 líneas | 6 + 2 + 0 + 5 = 13 |

El cambio en R5 —que el hallazgo de base de medición no consuma posición del tope— es el que devuelve *Ingresos financieros* al informe. Bajo v1.1 esa línea, con una caída del 43,39%, quedaba fuera porque una regla de contexto le había ocupado el lugar a una regla de materialidad.

### Un defecto que no era tal

El campo `_nota_alcance`, que la corrida 3 bajo v1.1 había agregado por fuera del schema, no volvió a aparecer bajo v1.2. §5 no se modificó en esta iteración, de modo que no hubo corrección: el campo simplemente no se repitió.

Apareció una vez en cinco corridas. La conclusión correcta es que no era un defecto sistemático del contrato sino variabilidad de la salida, y que la hipótesis registrada en la iteración 1 —que el cambio C había abierto una ambigüedad en el borde— no se sostiene con la evidencia disponible. Haberlo tratado como patrón habría llevado a agregar una regla para un problema inexistente.

Una sola observación no distingue entre un defecto del contrato y ruido de la salida. Hacen falta al menos dos corridas con el mismo comportamiento antes de escribir una regla.

---

## Defectos detectados en la propia v1.2

La corrida 2 dejó a la vista dos problemas nuevos. Se documentan y no se corrigen, para no encadenar cambios sin evidencia.

### Defecto 1 — R8 y R10 se contradicen

R10 crea un cuarto destino posible, `subtotales_relevantes`, y R8 sigue enumerando tres. Con 27 líneas y 3 subtotales retenidos, la suma de los tres arrays de R8 da 24 y no 27.

Es **la misma contradicción que esta iteración vino a resolver, reintroducida por la propia solución**. Al arreglar R4/R8 agregando un contenedor, se rompió otra vez la regla que enumera los contenedores. Ocurrió dos veces seguidas sobre la misma pieza, lo que lo convierte en un patrón y no en un descuido: en un contrato con arrays múltiples, la regla de cobertura es una dependencia de todas las reglas de asignación, y cualquier cambio en una obliga a revisarla.

El agente resolvió la ambigüedad contando los cuatro arrays y derivando a `lineas_omitidas_por_tope` los dos subtotales que superaron R3 pero no entraron en el tope de 3. Es la interpretación correcta, pero la eligió él, no el contrato.

### Defecto 2 — El tope de R10 tapa una línea sustantiva

*Total Patrimonio* cae 5.208.473.735 (−10,50%), equivalente al 5,13% del activo total, mientras el pasivo crece 59% y la Nota 4.2 informa que el endeudamiento pasó de 0,121 a 0,400. Es una línea que un revisor querría preguntar y que no aparece en ninguna parte del informe.

El agente propuso agregar a R3 una cláusula OR: generar hallazgo si la variación absoluta supera el 5% del total de referencia aunque no llegue al 15%. **El diagnóstico es correcto y la solución propuesta no funciona.**

*Total Patrimonio* es un subtotal bajo R10, de modo que competiría en `subtotales_relevantes`, cuyo tope es 3. De los siete subtotales del set, solo cinco superan hoy el filtro de R3: *Total del Activo no corriente* (8,92%) y *Total Patrimonio* (10,50%) quedan afuera por no llegar al umbral porcentual. Con la cláusula OR ambos pasarían a ser candidatos, y el ranking por variación absoluta quedaría así:

| Subtotal | \|Δ absoluto\| | ¿Pasa R3 hoy? | ¿Pasaría con OR? |
|---|---|---|---|
| Total del Pasivo | 21.193.944.408 | Sí | Sí |
| Total del Activo | 15.985.470.673 | Sí | Sí |
| Total del Pasivo corriente | 15.938.536.950 | Sí | Sí |
| Total del Activo corriente | 10.648.539.879 | Sí | Sí |
| Total del Activo no corriente | 5.336.930.794 | No | Sí |
| Total del Pasivo no corriente | 5.255.407.458 | Sí | Sí |
| **Total Patrimonio** | **5.208.473.735** | No | Sí |

Séptimo de siete. El tope de `subtotales_relevantes` retiene los tres primeros, así que la cláusula OR haría a *Total Patrimonio* candidato sin lograr que aparezca en el informe. La regla que lo tapa es el tope de R10, no el AND de R3. Una corrección eficaz tendría que actuar sobre el tope de subtotales o excluir al patrimonio de esa categoría.

### Defecto 3 — R6 incumplida

El agente devolvió el JSON y a continuación agregó texto en prosa señalando los dos defectos anteriores. R6 prohíbe todo contenido fuera del objeto JSON.

El contenido resultó valioso, pero el incumplimiento es real: en un pipeline automatizado, ese texto rompe el parseo. Es la primera vez en cinco corridas que R6 se incumple, y ocurrió justamente cuando el agente detectó una contradicción interna en el contrato. Sugiere que las reglas de forma ceden cuando el agente encuentra un conflicto que no puede resolver dentro del formato previsto — lo que indica que un contrato debería prever un canal declarado para reportar sus propios defectos, en lugar de dejar que el agente se lo invente.


## Nota sobre el conflicto R8/R10 en las dos corridas

En la corrida 2 y en la corrida 3, el agente resolvió la contradicción de la misma manera: contando los cuatro arrays y derivando a `lineas_omitidas_por_tope` los subtotales que superaron R3 sin entrar en el tope de 3.

Que la interpretación sea estable no significa que el contrato la determine. Es la lectura razonable, pero la eligió el agente. Un contrato correcto no debería depender de que el ejecutante repare sus contradicciones, aunque las repare bien.
