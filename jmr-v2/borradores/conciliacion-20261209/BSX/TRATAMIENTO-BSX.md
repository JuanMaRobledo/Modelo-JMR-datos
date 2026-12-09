# BSX R3 · Arrendamientos y opciones cotejados con el 10-K

La copia archivada del Form 10-K FY2025 reproduce las notas F y K del documento SEC 0000885725-26-000010. El cotejo confirma la procedencia de las entradas del libro. Las fechas no coinciden con el corte financiero de la valoración: estas dos partidas usan datos al 31-dic-2025, el balance está al 30-sep-2026 y el cierre de mercado es del 4-dic-2026.

| Partida | Form 10-K FY2025 | Tratamiento en el libro R3 |
|---|---|---|
| Vencimientos de arrendamientos operativos 2026–2030 y posteriores | USD 107 / 96 / 82 / 69 / 56 / 248 M, Nota F | La serie coincide. Su valor presente es USD 518,66 M al costo de deuda del modelo. |
| Pasivo contable y gasto anual | USD 536 M de pasivo y USD 117 M de gasto, Nota F | El saldo reportado y el valor presente modelado son medidas distintas. El gasto de 117 M alimenta el ajuste al EBIT de 52,17 M. |
| Opciones vigentes al cierre | 16,261 M, ejercicio medio US$48, vida contractual media 5,5 años, Nota K | Coinciden las tres entradas. El precio de US$106,06 corresponde a las opciones otorgadas durante 2025. |
| Volatilidad esperada de las concesiones de 2025 | 24 %, Nota K | Se usa como aproximación. Su vigencia a diciembre de 2026 queda pendiente de verificación. |

El libro capitaliza los arrendamientos de forma coherente con su EBIT ajustado y resta el valor de las opciones al patrimonio usando acciones comunes en circulación. La nota de la celda que rotula el ejercicio medio de US$48 como dato técnico contradice la Nota K y debe corregirse. La diferencia con el catálogo de USD 0,51 por acción se explica por USD 0,36 de arrendamientos y USD 0,15 de opciones.

**Criterio:** para reproducir R3, corresponde conservar ambos ajustes y documentar que se basan en el último detalle anual localizado. La deducción cero del catálogo deja fuera las opciones reportadas. El valor US$45,76 que se mostró previamente era una sensibilidad sin esa deducción y no es la corrección que resulta del 10-K.

## Comparación de las revisiones

| Revisión del libro | Arrendamientos operativos | Opciones de empleados |
|---|---|---|
| R1 | B17 = No. Los compromisos estaban cargados, pero el ajuste estaba desactivado. | B37 = No, saldo cero. El ejercicio de US$1 estaba documentado como dato técnico. |
| R2 | B17 = Sí. La misma serie de compromisos y el mismo gasto de USD 117 M permanecen en el conversor. Su valor presente es USD 520,61 M. | B37 = Sí, 16,261 M de opciones, ejercicio US$48, plazo 5,5 años y volatilidad 24 %. La nota conserva el estado anterior del convertidor. |
| R3 | B17 = Sí. Permanecen los compromisos de 107 / 96 / 82 / 69 / 56 / 248 millones. El costo de deuda vigente lleva su valor presente a USD 518,66 M. | B37 = Sí. Permanecen las entradas de R2. El cálculo vuelve a deducir opciones en el puente. |

La diferencia de USD 1,96 M en el valor presente de los arrendamientos entre R2 y R3 se debe al descuento dado que la serie de compromisos y el gasto son iguales. La activación de las opciones y la entrada de US$48 se observan por primera vez en R2 dentro de las tres revisiones examinadas. Los libros anteriores permiten rastrear el cambio de configuración. La copia archivada del 10-K acredita las entradas al 31-dic-2025. [Libro R1](https://docs.google.com/spreadsheets/d/1KQcfT-ijtnruN3nnT19Hhy7kBUbYST49Na0T5VgkOjs/edit) · [Libro R2](https://docs.google.com/spreadsheets/d/1pQkPwk4Uue68DT95mV6G6qg2MJdka1P8vHY5czYhunk/edit)

## Fuentes y alcance

- Nota F, pp. 89–90. Maturidades de arrendamientos operativos, pasivo descontado y gasto anual. [Copia archivada del 10-K](https://github.com/yixiaol2/larridin_capstone/blob/95914063eb17019b11e8d11f64b37418ab46774c/data/raw/edgar/10k/BSX.json)
- Nota K, pp. 100–101. Actividad de las opciones vigentes, ejercicio promedio, vida contractual y volatilidad de las concesiones. [Copia archivada del 10-K](https://github.com/yixiaol2/larridin_capstone/blob/95914063eb17019b11e8d11f64b37418ab46774c/data/raw/edgar/10k/BSX.json)
- El acceso directo a SEC y a relaciones con inversores seguía bloqueado por la política de red. El XBRL archivado del 10-Q, acceso 0000885725-26-000070, confirma deuda corriente de USD 1.044 M y deuda de largo plazo con arrendamientos financieros de USD 10.909 M, incluido el componente etiquetado de USD 124 M de arrendamiento financiero. Reporta USD 537 M de activo por derecho de uso operativo, que no es un pasivo. El conjunto numérico carece de una tabla de maduración de arrendamientos operativos y del cuadro de opciones vigentes con ejercicio y plazo. Se conserva por tanto el último detalle anual localizado. [Hechos XBRL del 10-Q](https://github.com/SkeieDK/finance-archive/blob/5c9bc147e8b4538ac3f62c8e4b1f9b4c3971849f/obs/fsn/0000885725/0000885725-26-000070/num.tsv.gz) · [Dimensiones del 10-Q](https://github.com/SkeieDK/finance-archive/blob/5c9bc147e8b4538ac3f62c8e4b1f9b4c3971849f/obs/fsn/0000885725/0000885725-26-000070/dim.tsv.gz). Los libros y el catálogo activo no se modificaron.
