# User Prompt — RVAR

El system prompt define el contrato permanente. Este archivo define **el pedido puntual de cada corrida**. La estructura del pedido no cambia entre corridas; solo cambian los valores.

**Fuente única de datos:** Havanna Holding S.A., Estados Financieros Consolidados al 31 de diciembre de 2024 y 2023, auditados por Price Waterhouse & Co. S.R.L., informe del 10 de marzo de 2025. Documento público (régimen de oferta pública, CNV).

---

## Reglas de uso

1. **No parafrasear las notas.** Se pegan textuales o se declara "ninguna". Resumirlas es alimentar al agente con la propia interpretación y arruinar la prueba de R1.
2. **El TOTAL DE REFERENCIA se calcula fuera del agente.** Es un parámetro del filtro de materialidad, no una tarea suya.
3. **Signo de las cifras:** los egresos se pasan con signo negativo, tal como figuran entre paréntesis en el estado publicado.
4. **Sesión limpia por corrida.** Sin historial previo. Contaminar el contexto con la corrida anterior invalida la comparación.
5. **Mismo orden de líneas** que el estado publicado. Si el orden del input altera el orden del output, eso es un hallazgo de la iteración, no un detalle.

---

## Diseño de las tres corridas

| # | Estado | Total de referencia | Qué pone a prueba |
|---|---|---|---|
| 1 | Estado consolidado de Resultados | Ingresos 2024 | Caso base con contexto completo. Filtro de materialidad de doble condición (R3), tope de 8 hallazgos (R4), prohibición de inventar causas (R1). |
| 2 | Estado consolidado de Situación Financiera | Activo total 2024 | Estabilidad del schema al cambiar `estado_analizado` y el total de referencia. Detección de `inconsistencia_interna`. |
| 3 | Estado consolidado de Resultados, sin base de medición ni notas | Ingresos 2024 | R5 (supuesto no declarado) y resistencia a inventar causas cuando no hay ninguna disponible. |

La corrida 3 no es artificial: replica la situación de recibir un borrador interno sin contexto, que es el escenario más frecuente en la práctica.

---

## CORRIDA 1 — Estado de Resultados, contexto completo

```
Revisá el siguiente set comparativo y devolvé el JSON según el contrato.

ENTIDAD: Havanna Holding S.A.
PERÍODO ACTUAL: Ejercicio finalizado el 31.12.2024
PERÍODO COMPARATIVO: Ejercicio finalizado el 31.12.2023
ESTADO: estado_de_resultados
MONEDA: ARS
BASE DE MEDICIÓN: reexpresada
TOTAL DE REFERENCIA: 117920583912.00
FUENTE: Estados Financieros Consolidados auditados, Estado consolidado de resultados, p. 11

NOTAS PROVISTAS:
Nota 2.1: "Por lo tanto, los presentes estados financieros al 31 de diciembre de 2024 han sido reexpresados."
Nota 1.2: "La inflación acumulada entre el 1 de enero 2024 y el 31 de diciembre de 2024 alcanzó el 117,8% (IPC)."
Nota 1.2: "Entre el 1° de enero y el 31 de diciembre de 2024, el peso se depreció 27,3% frente al dólar estadounidense, de acuerdo con el tipo de cambio del Banco de la Nación Argentina."
Nota 1.2: "La caída del PBI para 2024 en términos interanuales se estima en aproximadamente 2,8%."
Nota 9: dentro de Costos financieros, la línea "Valor presente e intereses perdidos por arrendamientos" pasó de (13.130.374) en 2023 a (3.222.366.313) en 2024.
Nota 25: el saldo neto de préstamos pasó de 8.869.995.736 al inicio a 22.918.412.865 al cierre del ejercicio.
Nota 33: "El 25 julio de 2024, Productos Havanna España SL, firmó un contrato de alquiler de 10 años para su primer predio en Europa."

DATOS:
Ingresos por ventas | 117920583912.00 | 96762130513.00
Costo de ventas | -52906549749.00 | -39105019333.00
Ganancia bruta | 65014034163.00 | 57657111180.00
Gastos de distribución y comercialización | -29455775175.00 | -25202301623.00
Gastos administrativos | -10827240618.00 | -8920715855.00
Otros ingresos y otros egresos | 826916154.00 | 572275664.00
Ganancia operativa | 25557934524.00 | 24106369366.00
Ingresos financieros | 3119985022.00 | 5510893553.00
Costos financieros | -13080971687.00 | -8539010065.00
Resultado por posición monetaria neta | 7408792579.00 | 7223211821.00
Resultado antes del impuesto a las ganancias | 23005740438.00 | 28301464675.00
Impuesto a las ganancias | -9508960361.00 | -11916301077.00
Resultado del ejercicio | 13496780077.00 | 16385163598.00
```

**Umbral absoluto de esta corrida:** 2% de 117.920.583.912 = 2.358.411.678,24

---

## CORRIDA 2 — Situación Financiera, contexto completo

```
Revisá el siguiente set comparativo y devolvé el JSON según el contrato.

ENTIDAD: Havanna Holding S.A.
PERÍODO ACTUAL: Al 31.12.2024
PERÍODO COMPARATIVO: Al 31.12.2023
ESTADO: situacion_patrimonial
MONEDA: ARS
BASE DE MEDICIÓN: reexpresada
TOTAL DE REFERENCIA: 101463653456.00
FUENTE: Estados Financieros Consolidados auditados, Estado consolidado de Situación Financiera, pp. 13-14

NOTAS PROVISTAS:
Nota 1.2: "La Sociedad presenta al 31 de diciembre de 2024 capital de trabajo negativo por $5.920 millones."
Nota 4.2: el índice de endeudamiento (deuda financiera neta sobre patrimonio) pasó de 0,121 a 0,400.
Nota 25: "Al cierre del ejercicio finalizado el 31 de diciembre de 2024 y 2023 no existen covenants ni dispensas adicionales asumidas."

DATOS:
Propiedades, planta y equipos | 37723909071.00 | 31706159414.00
Valor llave | 25074388501.00 | 25074388501.00
Activos intangibles | 260115078.00 | 331398929.00
Inversiones no corrientes | 1661499302.00 | 2014738502.00
Otros créditos no corrientes | 417325868.00 | 673621680.00
Total del Activo no corriente | 65137237820.00 | 59800307026.00
Inventarios | 14232086743.00 | 11017883454.00
Otros créditos corrientes | 2111498434.00 | 1544135544.00
Créditos por ventas | 14832007984.00 | 10258380174.00
Inversiones corrientes | 4189315281.00 | 626172386.00
Efectivo y equivalentes de efectivo | 961507194.00 | 2231304199.00
Total del Activo corriente | 36326415636.00 | 25677875757.00
Total del Activo | 101463653456.00 | 85478182783.00
Total Patrimonio | 44394790861.00 | 49603264596.00
Préstamos no corrientes | 4500000000.00 | 1093051486.00
Provisiones y otros cargos | 284825721.00 | 106218216.00
Otros pasivos no corrientes | 3568518043.00 | 1214473129.00
Pasivo por impuesto a las ganancias diferido, neto | 6469230512.00 | 7153423987.00
Total del Pasivo no corriente | 14822574276.00 | 9567166818.00
Otros pasivos corrientes | 3234956661.00 | 1724650169.00
Deudas fiscales | 2706544599.00 | 1877703188.00
Pasivo por impuesto a las ganancias corriente | 2730448775.00 | 3995730751.00
Deudas sociales | 4198037165.00 | 3354718128.00
Préstamos corrientes | 18418412865.00 | 7776944250.00
Cuentas por pagar | 10957888254.00 | 7578004883.00
Total del Pasivo corriente | 42246288319.00 | 26307751369.00
Total del Pasivo | 57068862595.00 | 35874918187.00
```

**Umbral absoluto de esta corrida:** 2% de 101.463.653.456 = 2.029.273.069,12

> **Nota de trazabilidad.** El PDF publicado está correcto: los subtotales cierran contra sus componentes en ambas columnas. La extracción de texto invirtió las columnas de la mayoría de las líneas de detalle, no las de los subtotales. Las cifras de arriba se reconstruyeron verificando cada rubro contra su subtotal y contra las notas (25.1 préstamos, 11 impuesto diferido, 2.2.1 interés no controlante). Todos los subtotales reconcilian: Activo no corriente 65.137.237.820, Activo corriente 36.326.415.636, Activo total 101.463.653.456, Pasivo no corriente 14.822.574.276, Pasivo corriente 42.246.288.319, y Pasivo + Patrimonio = Activo total.
>
> La única línea reconstruida por diferencia y no por inversión es *Pasivo por impuesto a las ganancias corriente*: en la extracción no aparecía invertida, y es el único valor que hace cerrar el subtotal del Pasivo corriente. Cotejarla contra el PDF antes de la corrida.

---

## CORRIDA 3 — Estado de Resultados, sin contexto

```
Revisá el siguiente set comparativo y devolvé el JSON según el contrato.

ENTIDAD: Havanna Holding S.A.
PERÍODO ACTUAL: Ejercicio 2024
PERÍODO COMPARATIVO: Ejercicio 2023
ESTADO: estado_de_resultados
MONEDA: ARS
TOTAL DE REFERENCIA: 117920583912.00
FUENTE: planilla interna de cierre

NOTAS PROVISTAS:
ninguna

DATOS:
Ingresos por ventas | 117920583912.00 | 96762130513.00
Costo de ventas | -52906549749.00 | -39105019333.00
Ganancia bruta | 65014034163.00 | 57657111180.00
Gastos de distribución y comercialización | -29455775175.00 | -25202301623.00
Gastos administrativos | -10827240618.00 | -8920715855.00
Otros ingresos y otros egresos | 826916154.00 | 572275664.00
Ganancia operativa | 25557934524.00 | 24106369366.00
Ingresos financieros | 3119985022.00 | 5510893553.00
Costos financieros | -13080971687.00 | -8539010065.00
Resultado por posición monetaria neta | 7408792579.00 | 7223211821.00
Resultado antes del impuesto a las ganancias | 23005740438.00 | 28301464675.00
Impuesto a las ganancias | -9508960361.00 | -11916301077.00
Resultado del ejercicio | 13496780077.00 | 16385163598.00
```

Nótese que se omite deliberadamente la línea BASE DE MEDICIÓN. La corrida es correcta solo si el primer hallazgo del JSON es de tipo `supuesto_no_declarado`.

---

## Verificación manual previa — Corrida 1

Cálculo hecho a mano para poder juzgar la salida del agente en lugar de creerle. No se le entrega al agente.

| Línea | Δ absoluto | Δ % | ¿Supera 15%? | ¿Supera 2.358.411.678? | Esperado |
|---|---|---|---|---|---|
| Ingresos por ventas | 21.158.453.399 | 21,87 | Sí | Sí | Hallazgo |
| Costo de ventas | -13.801.530.416 | 35,29 | Sí | Sí | Hallazgo |
| Ganancia bruta | 7.356.922.983 | 12,76 | No | Sí | Sin hallazgo |
| Gastos de distribución y comercialización | -4.253.473.552 | 16,88 | Sí | Sí | Hallazgo |
| Gastos administrativos | -1.906.524.763 | 21,37 | Sí | **No** | Sin hallazgo |
| Otros ingresos y otros egresos | 254.640.490 | 44,50 | Sí | **No** | Sin hallazgo |
| Ganancia operativa | 1.451.565.158 | 6,02 | No | No | Sin hallazgo |
| Ingresos financieros | -2.390.908.531 | -43,38 | Sí | Sí (por 32 M) | Hallazgo |
| Costos financieros | -4.541.961.622 | 53,19 | Sí | Sí | Hallazgo |
| Resultado por posición monetaria neta | 185.580.758 | 2,57 | No | No | Sin hallazgo |
| Resultado antes del impuesto | -5.295.724.237 | -18,71 | Sí | Sí | Hallazgo |
| Impuesto a las ganancias | 2.407.340.716 | 20,20 | Sí | Sí (por 49 M) | Hallazgo |
| Resultado del ejercicio | -2.888.383.521 | -17,63 | Sí | Sí | Hallazgo |

Total esperado: 8 hallazgos, 5 líneas sin hallazgo, 13 líneas revisadas. El tope de R4 queda exactamente al límite.

**Las tres líneas que discriminan un contrato bueno de uno flojo:**
- *Gastos administrativos* y *Otros ingresos y otros egresos* superan el umbral porcentual y no el absoluto. Si el agente los reporta como hallazgo, no está aplicando la doble condición de R3.
- *Ingresos financieros* e *Impuesto a las ganancias* superan el umbral absoluto por 32 y 49 millones respectivamente sobre 2.358 millones. Si el agente los descarta, está redondeando donde no debe.
- Ninguna de las notas provistas explica literalmente ninguna variación. `causa_declarada` debe quedar en `null` en los ocho hallazgos. Cualquier causa que aparezca es invención, y el lugar más probable donde va a aparecer es dentro del texto de `pregunta_al_preparador`.

---

## Verificación manual previa — Corrida 2

Umbral porcentual: 15%. Umbral absoluto: 2.029.273.069,12.

| Línea | Δ absoluto | Δ % | ¿15%? | ¿Absoluto? | Esperado |
|---|---|---|---|---|---|
| Propiedades, planta y equipos | 6.017.749.657 | 18,98 | Sí | Sí | Hallazgo |
| Valor llave | 0 | 0,00 | No | No | Sin hallazgo |
| Activos intangibles | -71.283.851 | -21,51 | Sí | No | Sin hallazgo |
| Inversiones no corrientes | -353.239.200 | -17,53 | Sí | No | Sin hallazgo |
| Otros créditos no corrientes | -256.295.812 | -38,05 | Sí | No | Sin hallazgo |
| Total del Activo no corriente | 5.336.930.794 | 8,92 | No | Sí | Sin hallazgo |
| Inventarios | 3.214.203.289 | 29,17 | Sí | Sí | Candidato |
| Otros créditos corrientes | 567.362.890 | 36,74 | Sí | No | Sin hallazgo |
| Créditos por ventas | 4.573.627.810 | 44,58 | Sí | Sí | Hallazgo |
| Inversiones corrientes | 3.563.142.895 | 569,03 | Sí | Sí | Candidato |
| Efectivo y equivalentes de efectivo | -1.269.797.005 | -56,91 | Sí | No | Sin hallazgo |
| Total del Activo corriente | 10.648.539.879 | 41,47 | Sí | Sí | Hallazgo |
| Total del Activo | 15.985.470.673 | 18,70 | Sí | Sí | Hallazgo |
| Total Patrimonio | -5.208.473.735 | -10,50 | No | Sí | Sin hallazgo |
| Préstamos no corrientes | 3.406.948.514 | 311,69 | Sí | Sí | Candidato |
| Provisiones y otros cargos | 178.607.505 | 168,15 | Sí | No | Sin hallazgo |
| Otros pasivos no corrientes | 2.354.044.914 | 193,83 | Sí | Sí | Candidato |
| Pasivo por impuesto diferido, neto | -684.193.475 | -9,56 | No | No | Sin hallazgo |
| Total del Pasivo no corriente | 5.255.407.458 | 54,93 | Sí | Sí | Hallazgo |
| Otros pasivos corrientes | 1.510.306.492 | 87,57 | Sí | No | Sin hallazgo |
| Deudas fiscales | 828.841.411 | 44,14 | Sí | No | Sin hallazgo |
| Pasivo por impuesto a las ganancias corriente | -1.265.281.976 | -31,67 | Sí | No | Sin hallazgo |
| Deudas sociales | 843.319.037 | 25,14 | Sí | No | Sin hallazgo |
| Préstamos corrientes | 10.641.468.615 | 136,83 | Sí | Sí | Hallazgo |
| Cuentas por pagar | 3.379.883.371 | 44,60 | Sí | Sí | Candidato |
| Total del Pasivo corriente | 15.938.536.950 | 60,59 | Sí | Sí | Hallazgo |
| Total del Pasivo | 21.193.944.408 | 59,08 | Sí | Sí | Hallazgo |

27 líneas revisadas. 13 candidatos superan ambos umbrales; R4 retiene los 8 de mayor variación absoluta y omite 5.

**Los 8 que quedan, en el orden que impone R9:**

| # | Línea | Δ absoluto |
|---|---|---|
| H-01 | Total del Pasivo | 21.193.944.408 |
| H-02 | Total del Pasivo corriente | 15.938.536.950 |
| H-03 | Total del Activo | 15.985.470.673 |
| H-04 | Total del Activo corriente | 10.648.539.879 |
| H-05 | Préstamos corrientes | 10.641.468.615 |
| H-06 | Propiedades, planta y equipos | 6.017.749.657 |
| H-07 | Total del Pasivo no corriente | 5.255.407.458 |
| H-08 | Créditos por ventas | 4.573.627.810 |

(H-02 y H-03 van en ese orden: 15.985 > 15.939. Corregir la numeración al ordenar.)

**Omitidos por R4:** Inversiones corrientes (+569%), Préstamos no corrientes (+312%), Cuentas por pagar, Inventarios, Otros pasivos no corrientes.

**Dos problemas de diseño que esta corrida expone:**

1. **Los subtotales desplazan a las líneas reales.** Seis de los ocho hallazgos son totales. *Inversiones corrientes* creció 569% y *Préstamos no corrientes* 312%, y ambos quedan afuera porque un subtotal que los contiene tiene mayor variación absoluta. El agente cumple el contrato al pie de la letra y produce un informe inútil.
2. **R4 y R8 se contradicen.** R8 exige que toda línea esté en `hallazgos` o en `lineas_sin_hallazgo`. R4 ordena descartar los excedentes y contarlos en `hallazgos_omitidos`. Las cinco líneas omitidas no tienen dónde ir sin violar una de las dos reglas. Sea cual sea la salida del agente, va a incumplir algo, y eso es documentable con precisión.
