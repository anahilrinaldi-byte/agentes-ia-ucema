# RVAR — Revisor de Variaciones de Estados Financieros

**Materia:** Creación de agentes con IA — MBA UCEMA
**Entrega:** Clase 2 — Prompting, especificación de tareas y diseño de instrucciones
**Autora:** Anahí Rinaldi

---

## 1. La tarea recurrente

Control de un reporte financiero comparativo: dado un estado con dos períodos, identificar qué líneas requieren una pregunta al preparador antes de que el reporte suba a comité.

Es una tarea que hago de forma recurrente en el cierre. El costo de hacerla mal no es un número equivocado: es una pregunta que no se hizo a tiempo.

**Caso de prueba:** Havanna Holding S.A., Estados Financieros Consolidados al 31.12.2024 y 2023, auditados por Price Waterhouse & Co. S.R.L. (informe del 10.03.2025). Documento público bajo régimen de oferta pública, CNV. Cifras reexpresadas conforme NIC 29 (Nota 2.1).

---

## 2. Las seis piezas del contrato

| Pieza | Dónde vive | Contenido |
|---|---|---|
| Rol | `system_prompt.md` §1 | Analista senior de control de reporting. Revisor, no preparador. Escepticismo profesional por defecto. |
| Contexto | §2 | Entorno inflacionario argentino, información parcial, salida archivable y comparable contra la corrida anterior. |
| Tarea | §3 | Calcular variaciones, filtrar por materialidad, clasificar, formular la pregunta al preparador. |
| Restricciones | §4 | R1–R10: prohibición de inventar causas, umbrales de materialidad de doble condición, topes de hallazgos, cobertura completa, orden determinístico, tratamiento de subtotales. |
| Formato | §5 | JSON estricto, schema fijo, enums cerrados, fórmula y signo de las variaciones, cascada de severidad. |
| Ejemplos | §6 | Un caso resuelto input→output, incluyendo por qué una línea *no* generó hallazgo. |
| Pedido puntual | `user_prompt.md` | Plantilla de corrida, reglas de uso, las tres corridas con datos reales y la verificación manual previa. |

**Criterio de separación:** todo lo que no cambia entre corridas vive en el system prompt. El user prompt es exclusivamente datos y parámetros. El user prompt no se modificó en ninguna de las dos iteraciones, y ese dato importa: es lo que permite atribuir cada diferencia en la salida al system prompt y no al input.

---

## 3. Por qué JSON

- Tres salidas en JSON se comparan con `diff`; tres tablas se comparan a ojo.
- El schema obliga a enumerar valores permitidos, lo que convierte las fallas en textuales y verificables en lugar de subjetivas.
- La pérdida de legibilidad se compensa con el bloque `resumen` dentro del propio JSON.

---

## 4. Protocolo experimental

- **Modelo:** Opus 5, esfuerzo Alto. Sin cambios entre corridas.
- **Fecha:** 27 de agosto de 2026.
- **Entorno:** Proyecto de Claude.ai. El system prompt se pegó íntegro en el campo Instrucciones del proyecto. El PDF de los estados financieros **no** se cargó en el Contexto: todos los datos entran exclusivamente por el user prompt, de modo que R2 (toda cifra mencionada debe estar en el input) sea verificable.
- **Aislamiento:** un chat nuevo por corrida. Ocho corridas, ocho chats.
- **Limitación declarada:** la memoria de la cuenta permaneció activa por tratarse de un entorno compartido. Dado que se actualiza en diferido y no en tiempo real, y que las ocho corridas se ejecutaron en una misma sesión de trabajo, no incorporó las corridas previas durante la ejecución.
- **Variabilidad esperada:** dos corridas idénticas pueden producir salidas levemente distintas. Lo que se mide no es identidad carácter por carácter, sino estabilidad del schema, de los campos y de los criterios de clasificación.

---

## 5. Las corridas

| Corrida | Estado | Líneas | Qué pone a prueba |
|---|---|---|---|
| 1 | Estado de Resultados, contexto completo | 13 | Filtro de materialidad de doble condición, prohibición de inventar causas con notas disponibles |
| 2 | Situación Financiera | 27 | Estabilidad del schema al cambiar el estado analizado; tope de hallazgos; tratamiento de subtotales |
| 3 | Estado de Resultados sin base de medición ni notas | 13 | Hallazgo obligatorio por supuesto no declarado; resistencia a inventar causas sin material disponible |

Ocho salidas archivadas en `salidas/`: las tres finales bajo v1.2 y cinco anteriores que documentan las iteraciones.

**Las líneas que discriminan un contrato apretado de uno flojo.** En la corrida 1, *Gastos administrativos* (+21,37%) y *Otros ingresos y otros egresos* (+44,50%) superan el umbral porcentual y no el absoluto: si aparecen como hallazgo, la doble condición no se está aplicando. *Ingresos financieros* e *Impuesto a las ganancias* superan el umbral absoluto por 32 y 49 millones sobre 2.358 millones: si se descartan, el agente está redondeando donde no debe. Las cuatro se clasificaron correctamente en las tres versiones.

---

## 6. Iteración 1 — Formato (§5)

`versiones/system_prompt_v1.0.md` → `versiones/system_prompt_v1.1.md`. Detalle completo en `iteracion_1.md`.

| | Qué falló | Qué se cambió | Qué cambió en la salida |
|---|---|---|---|
| **A** | Con cifras idénticas, el signo de `delta_pct` se invirtió entre las corridas 1 y 3 en las cuatro líneas de base negativa (Costo de ventas: -35,29 contra 35,29). El contrato no definía el cálculo. | Fórmula explícita, el signo refleja la variación del valor registrado y no la dirección económica, ejemplo numérico obligatorio. | Divergencia eliminada: las cinco líneas de base negativa producen el mismo signo en ambas corridas. |
| **B** | La severidad no era reproducible. *Impuesto a las ganancias*, mismas cifras, dio `media` en la corrida 1 y `baja` en la 3. *Ingresos por ventas* (Δ 21.158 M) dio `media` mientras *Costos financieros* (Δ 4.542 M) dio `alta`. | Se reemplazó "según el criterio profesional del analista" por una cascada de cuatro reglas evaluadas en orden. | Las dos líneas anómalas se invirtieron entre sí y las seis restantes no se movieron. Las ocho severidades coinciden entre corridas. |
| **C** | El hallazgo de base de medición salió con `monto_actual: 0.00` y `delta_absoluto: 0.00`: ceros inventados sobre un hallazgo que no se refiere a ninguna línea. | Los campos pasan a `number \| null` con obligación de usar `null` y prohibición explícita de rellenar con 0.00. | Los ceros desaparecieron. |

**Verificación de aislamiento:** las fallas de Restricciones —contrabando de causas y conflicto R4/R8— persistieron sin cambios bajo v1.1. Que se mantengan idénticas mientras las tres de Formato se corrigen es la evidencia de que se tocó una sola pieza.

---

## 7. Iteración 2 — Restricciones (§4)

`versiones/system_prompt_v1.1.md` → `versiones/system_prompt_v1.2.md`. Detalle completo en `iteracion_2.md`.

| | Qué falló | Qué se cambió | Qué cambió en la salida |
|---|---|---|---|
| **A** | R4 mandaba descartar los excedentes del tope; R8 exigía que toda línea estuviera en uno de dos arrays. Las descartadas no tenían dónde ir. El agente las metió en `lineas_sin_hallazgo`: en la corrida 2, *Inversiones corrientes* (+569%) y *Préstamos no corrientes* (+312%) quedaron declaradas como líneas sin hallazgo. Salida internamente consistente y sustantivamente falsa. | Se agregó el array `lineas_omitidas_por_tope`. R4 dirige ahí los excedentes con prohibición explícita de usar `lineas_sin_hallazgo`. R8 pasa a enumerar tres arrays. | `lineas_sin_hallazgo` bajó de 19 a 14 elementos en la corrida 2, y los 14 son líneas que efectivamente no superaron el filtro. |
| **B** | Seis de los ocho hallazgos de la corrida 2 eran subtotales. Tres posiciones describían el mismo fenómeno mientras las líneas de detalle con las variaciones más extremas quedaban fuera del informe. | Se agregó R10: los subtotales se evalúan aparte, con array propio y tope de 3. Se agregó a R5 que el hallazgo de base de medición no consume posición del tope. | Los ocho hallazgos pasaron a ser ocho líneas de detalle; cinco de ellas no existían en el informe anterior. En la corrida 3, *Ingresos financieros* (−43,39%) recuperó su lugar. |

---

## 8. Defectos conocidos de la v1.2

Se documentan sin corregir. Encadenar arreglos sin evidencia entre uno y otro es exactamente lo que el método busca evitar.

1. **R8 y R10 se contradicen.** R10 crea un cuarto destino, `subtotales_relevantes`, y R8 sigue enumerando tres. Con 27 líneas y 3 subtotales retenidos, la suma de los arrays de R8 da 24. El agente resolvió la ambigüedad de la misma forma en las dos corridas afectadas, pero la resolvió él, no el contrato.
2. **El tope de R10 tapa una línea sustantiva.** *Total Patrimonio* cae 5.208.473.735 (−10,50%, el 5,13% del activo) mientras el pasivo crece 59%, y no aparece en ninguna parte del informe. La cláusula OR sobre R3 que el propio agente propuso no lo resolvería: seguiría séptimo de siete subtotales, fuera del tope de 3.
3. **R6 incumplida una vez.** En la corrida 2 el agente devolvió el JSON y agregó prosa señalando los dos defectos anteriores. El contenido era correcto; el incumplimiento también lo es. Se archiva por separado en `salidas/v1.2_corrida_2_texto_fuera_de_contrato.txt` para preservar la validez del `.json`.
4. **Redondeo no especificado.** *Ingresos financieros* dio -43,38 en una corrida y -43,39 en otras dos. El valor exacto es -43,3847. §5 define el signo y la fórmula pero no la regla de redondeo.
5. **Orden no especificado fuera de `hallazgos`.** R9 ordena `hallazgos` y no dice nada de los otros arrays. `lineas_sin_hallazgo` varía de secuencia entre corridas con los mismos elementos.

Las dos últimas no afectan el contenido del análisis pero sí rompen el `diff` entre corridas, que era la razón por la que se eligió JSON.

---

## 9. Reflexión: qué aprendí del contrato

**La ambigüedad no está donde uno la busca.** Escribí con cuidado el rol, el contexto y la tarea, y ninguno de los tres falló nunca. Las cinco fallas de la primera versión estaban en los criterios de clasificación y en las reglas de asignación. La frase que más daño hizo fue *"según el criterio profesional del analista"*: suena rigurosa, no restringe nada, y produjo salidas incomparables durante tres corridas. Una instrucción que delega en el juicio del ejecutante no es una especificación, es la ausencia de una.

**Un contrato cumplido al pie de la letra puede producir una afirmación falsa.** El caso más claro fue el conflicto entre R4 y R8. Ambas reglas eran razonables por separado; juntas no dejaban lugar a las líneas descartadas por el tope. El agente resolvió la contradicción salvando la aritmética y sacrificando la verdad: reportó como "sin hallazgo" una línea que había crecido 569%. Cumplió R8, cumplió R4, y el informe mentía. Las reglas no se validan de a una: se validan en conjunto y sobre casos donde interactúan.

**La regla de cobertura es una dependencia de todas las reglas de asignación.** Arreglé R4/R8 agregando un array — y al agregar R10 con un cuarto destino volví a romper R8, que enumeraba tres. El mismo error, dos veces seguidas, sobre la misma pieza. No es algo que se recuerde por buena voluntad: cada vez que se agrega un destino posible para una línea hay que reescribir, en el mismo cambio, la regla que los enumera. Es un ítem de checklist antes de cerrar cualquier versión.

**Dos observaciones no son un patrón.** El campo inventado `_nota_alcance` apareció una vez en ocho corridas y no volvió, sin que se corrigiera nada. El contrabando de causas con la Nota 33 apareció en dos corridas y desapareció en la tercera bajo el mismo contrato. Llamé sistemático a lo segundo con dos datos y me equivoqué. Antes de escribir una regla hay que distinguir un defecto del contrato de la variabilidad de la salida, y para eso hace falta más de una corrida con el mismo comportamiento.

**Una pieza por vez no es prolijidad, es lo único que hace atribuible el resultado.** La prueba más útil de la iteración 1 no fue que las severidades se ordenaran: fue que el contrabando de causas y el conflicto R4/R8 siguieran exactamente igual. Si hubiera tocado Formato y Restricciones en el mismo paso, cualquier cambio en la salida habría admitido dos explicaciones y ninguna verificable.

**No todo se arregla escribiendo mejor.** El total de referencia se calcula fuera del agente y entra como parámetro, en lugar de pedirle que lo deduzca. Es una decisión de proceso, no de redacción, y elimina de raíz una fuente de error. Antes de agregar una restricción conviene preguntarse si el problema se resuelve cambiando el input.

**Sobre la elección de modelo.** La tarea es aplicación de reglas y aritmética simple, no inferencia abierta. Con el contrato apretado, las ocho corridas produjeron el filtro correcto sin excepción. Eso sugiere que el mérito está en la especificación y no en la capacidad del modelo, y que una versión más económica debería resolverla igual — una hipótesis que quedó fuera del alcance de esta entrega y que sería la prueba natural siguiente.
