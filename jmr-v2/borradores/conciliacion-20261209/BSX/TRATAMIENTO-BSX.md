# BSX R3 · Revisión de deuda, arrendamientos y opciones

Corte financiero 30-sep-2026. Cierre de referencia US$44,97 al 4-dic-2026.

El libro da **US$45,61** por acción y el catálogo **US$46,12**. Ambos arrojan aproximadamente USD 76.141,06 millones de valor operativo. La diferencia se localiza en el paso de valor operativo a patrimonio.

| Partida | Libro · USD millones | Catálogo · USD millones | Efecto por acción frente al catálogo |
|---|---:|---:|---:|
| Deuda financiera de balance, que incluye arrendamientos financieros | 11.953,00 | 11.953,00 | 0,00 |
| Valor presente de arrendamientos operativos | 518,66 | 0,00 | −0,36 |
| Deducción de opciones de empleados | 221,84 | 0,00 | −0,15 |
| Acciones comunes · millones | 1.449,47 | 1.449,47 | — |

## Arrendamientos operativos

El libro agrega USD 518,66 millones de compromisos operativos descontados a la deuda financiera. También agrega USD 52,17 millones al EBIT del año base, diferencia entre el gasto de arrendamiento de USD 117 millones y la depreciación estimada de USD 64,83 millones. El EBIT base pasa de USD 3.932 millones reportados a USD 4.620,57 millones con los ajustes de arrendamientos e I+D. La capitalización es coherente dentro del libro.

Conservar la deuda de balance en los históricos y registrar el valor presente de los arrendamientos operativos como ajuste separado si el motor usa la base capitalizada del libro. El expediente cita un saldo contable de USD 536 millones al 31-dic-2025. El importe de USD 518,66 millones procede de descontar compromisos y requiere verificar origen y fecha de esa serie antes de trasladarlo a producción. [Libro BSX R3](https://docs.google.com/spreadsheets/d/10-8_F6Jqn3DUymXldOpzwlRZOp8TollUTGDi-t6InlY/edit)

## Opciones de empleados

La hoja Option value está activa. El cálculo de Black–Scholes ajustado por dilución usa 16,261 millones de opciones, ejercicio medio de US$48, vida de 5,5 años y volatilidad de 24 %. Da USD 221,84 millones. La nota junto a Input sheet!B39 describe US$48 como una entrada técnica sin respaldo como precio reportado y afirma que el convertidor está inactivo. El selector B37 y la salida del libro contradicen esa nota. El expediente cita US$106,06 para una cohorte reciente. Eso tampoco acredita el ejercicio medio de todo el saldo vigente.

Validar saldo de opciones, ejercicio medio ponderado y vida residual al corte, y documentar volatilidad y dividendo antes de recalcular el ajuste. El cero del catálogo y los USD 221,84 millones del libro son dos tratamientos observados. La evidencia disponible no acredita una deducción definitiva.

## Comparación de las revisiones

| Revisión del libro | Arrendamientos operativos | Opciones de empleados |
|---|---|---|
| R1 | B17 = No. Los compromisos estaban cargados, pero el ajuste estaba desactivado. | B37 = No, saldo cero. El ejercicio de US$1 estaba documentado como dato técnico. |
| R2 | B17 = Sí. La misma serie de compromisos y el mismo gasto de USD 117 M permanecen en el conversor. Su valor presente es USD 520,61 M. | B37 = Sí, 16,261 M de opciones, ejercicio US$48, plazo 5,5 años y volatilidad 24 %. La nota conserva el estado anterior del convertidor. |
| R3 | B17 = Sí. Permanecen los compromisos de 107 / 96 / 82 / 69 / 56 / 248 millones. El costo de deuda vigente lleva su valor presente a USD 518,66 M. | B37 = Sí. Permanecen las entradas de R2. El cálculo vuelve a deducir opciones en el puente. |

La diferencia de USD 1,96 M en el valor presente de los arrendamientos entre R2 y R3 se debe al descuento dado que la serie de compromisos y el gasto son iguales. La activación de las opciones y la entrada de US$48 se observan por primera vez en R2 dentro de las tres revisiones examinadas. Los libros anteriores permiten rastrear el cambio de configuración. La fecha y el origen primario de las obligaciones y de las entradas de opciones siguen sin acreditarse. [Libro R1](https://docs.google.com/spreadsheets/d/1KQcfT-ijtnruN3nnT19Hhy7kBUbYST49Na0T5VgkOjs/edit) · [Libro R2](https://docs.google.com/spreadsheets/d/1pQkPwk4Uue68DT95mV6G6qg2MJdka1P8vHY5czYhunk/edit)

## Impacto y alcance

Si se conserva el valor operativo del libro con sus arrendamientos y se omite solo la deducción de opciones sin respaldo, el Base ilustrativo es **US$45,76** y el umbral al 35 % **US$29,74**. Es una sensibilidad del puente, sin cambio de expediente ni de valoración oficial.

Se leyeron los valores efectivos y las fórmulas de Input sheet!B15:B22 y B37:B41, Operating lease converter!C28 y F31:F33, Option value!B4:B11 y Valuation output!B5 y B24:B33. Los enlaces a SEC devolvieron HTTP 403, así que queda pendiente contrastar las entradas con los documentos primarios. No se alteraron el libro, su aprobación ni la biblioteca activa. [10-K citado por el expediente](https://www.sec.gov/Archives/edgar/data/885725/000088572526000010/bsx-20251231.htm) · [10-Q citado por el expediente](https://www.sec.gov/Archives/edgar/data/885725/000088572526000070/bsx-20260930.htm)

### Sensibilidad del puente con arrendamientos capitalizados

Se mantiene fijo el valor operativo de cada escenario y se neutraliza únicamente la deducción de opciones del libro. Las cifras del Conservador y del Optimista se basan en las instantáneas guardadas.

| Escenario | Libro R3 | Sensibilidad sin la deducción de opciones |
|---|---:|---:|
| Conservador | US$23,62 | US$23,77 |
| Base | US$45,61 | US$45,76 |
| Optimista | US$67,60 | US$67,75 |
| Umbral del 35 % sobre el Base | US$29,64 | US$29,74 |

Para cerrar el tratamiento económico se necesitan la nota de arrendamientos con su tabla de vencimientos y la tabla de opciones vigentes con ejercicio medio ponderado y vida residual. La búsqueda en la carpeta de la valoración y por nombre en Drive localizó los libros e informes JMR, pero no los reportes primarios.
