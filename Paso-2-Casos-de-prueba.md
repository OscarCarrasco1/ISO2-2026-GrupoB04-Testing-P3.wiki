# Paso 2: diseño de los casos de prueba

**Hecho por la pareja 1:** Óscar Carrasco Ramírez y Carla Dacuña Fernández. El documento completo, con todas las justificaciones, es [ISO2-2026-GrupoB04-Testing-P3.pdf](https://github.com/OscarCarrasco1/ISO2-2026-GrupoB04-Testing-P3/blob/develop/ISO2-2026-GrupoB04-Testing-P3.pdf). Esta página resume sus diez apartados.

## Suposiciones

| Id | Duda del enunciado | Decisión |
|---|---|---|
| S1 | No hay rangos válidos | Humedad en [0, 100], temperatura en [−50, 60] y hora no nula |
| S2 | Dato fuera de rango | El constructor lanza una excepción. Se comprueba humedad, temperatura y hora, en ese orden |
| S3 | «Entre el 20 % y el 40 %» | Los dos extremos se incluyen |
| S4 | Operadores de comparación | «Inferior», «superior» y «por debajo» son estrictos |
| S5 | Extremos de la franja | 12:00 y 16:00 pertenecen a la franja |
| S6 | Reglas que se solapan | Drenaje, No Regar, Riego Crítico, Riego Intenso o Ligero (se pospone en la franja) y Sin Acción |
| S7 | Riego Crítico y temperatura | Solo depende de la franja y de la humedad < 10 % |
| S8 | No se cumple ninguna regla | `SIN_ACCION`; no es un error |
| S9 | Lectura nula | `recomendar(null)` lanza `IllegalArgumentException` |
| S10 | Entrada por consola | Coma o punto decimal, S/SI/SÍ/N/NO, hora `H:mm` o `HH:mm` y espacios ignorados |

## 1. Pseudocódigo

Las etiquetas D1 a D23 marcan las decisiones que se usan en los apartados 8 y 9.

```text
LecturaSensores(humedad, temperatura, lluvia, hora)
  SI humedad es NaN O humedad < 0 O humedad > 100              // D1
    LANZAR HumedadInvalidaException
  SI temperatura es NaN O temperatura < -50 O temperatura > 60 // D2
    LANZAR TemperaturaInvalidaException
  SI hora = NULO LANZAR HoraInvalidaException                  // D3

recomendar(lectura)
  SI lectura = NULO LANZAR IllegalArgumentException            // D4
  insolación ← esFranjaInsolacion(hora)
  SI humedad > 60 Y temperatura < 5                            // D7
    DEVOLVER DRENAJE_EMERGENCIA
  SI lluvia Y humedad < 40 DEVOLVER NO_REGAR                   // D8
  SI insolación Y humedad < 10 DEVOLVER RIEGO_CRITICO          // D9
  riego ← SIN_ACCION
  SI humedad < 20 Y temperatura > 25                           // D10
    riego ← RIEGO_INTENSO
  SI NO SI humedad >= 20 Y humedad <= 40 Y temperatura > 25 Y NO lluvia   // D11
    riego ← RIEGO_LIGERO
  SI insolación Y esRiego(riego) DEVOLVER POSPONER_RIEGO       // D12
  DEVOLVER riego

esFranjaInsolacion(hora)
  SI hora = NULO LANZAR IllegalArgumentException               // D5
  DEVOLVER hora >= 12:00 Y hora <= 16:00                       // D6

esRiego(r)
  DEVOLVER r = RIEGO_INTENSO O r = RIEGO_LIGERO                // D13

leerDecimal(texto)
  SI texto = NULO O en blanco LANZAR LecturaInvalidaException  // D14
  INTENTAR DEVOLVER número (con ',' cambiada por '.')
  SI FALLA LANZAR LecturaInvalidaException                     // D15

leerSiNo(texto)
  SI texto = NULO LANZAR LecturaInvalidaException              // D16
  SEGÚN texto: s/si/sí → verdadero; n/no → falso; otro → LANZAR LecturaInvalidaException   // D17

leerHora(texto)
  SI texto = NULO O en blanco LANZAR HoraInvalidaException     // D18
  INTENTAR DEVOLVER hora con formato H:mm
  SI FALLA LANZAR HoraInvalidaException                        // D19

ejecutar()
  MIENTRAS continuar                                           // D20
    INTENTAR pedir lectura y mostrar la recomendación
    SI LecturaInvalidaException mostrar el error               // D21
    continuar ← preguntarContinuar()

preguntarContinuar()
  SI respuesta = NULO DEVOLVER falso                           // D22
  INTENTAR DEVOLVER leerSiNo(respuesta)
  SI LecturaInvalidaException DEVOLVER falso                   // D23
```

Es el pseudocódigo del diseño, anterior a las correcciones del Paso 3 en `leerDecimal` y `leerHora` (ver el [informe de testing](Informe-de-testing)).

## 2. Unidades de prueba

| Unidad | Métodos | Qué se comprueba |
|---|---|---|
| UP1 | `LecturaSensores`, `RecomendadorRiego.recomendar`, `esFranjaInsolacion` y `Recomendacion.esRiego` | Validación de los datos y recomendación según las reglas |
| UP2 | `LectorDatos.leerDecimal`, `leerSiNo` y `leerHora` | Conversión del texto o excepción de formato |
| UP3 | `ControladorRiego.ejecutar` | El bucle pide lecturas, muestra el resultado o el error y termina |

## 3. Variables

| Variable | Qué representa | Dominio válido | Límites de negocio | Decisiones |
|---|---|---|---|---|
| H | Humedad del suelo (%) | [0, 100] | 10 · 20 · 40 · 60 | D1, D7 a D11 |
| T | Temperatura (ºC) | [−50, 60] | 5 · 25 | D2, D7, D10, D11 |
| L | Previsión de lluvia | Sí o no | | D8, D11 |
| R | Hora | No nula | 12:00 · 16:00 | D3, D5, D6, D9, D12 |
| Lectura | Referencia que recibe `recomendar` | No nula | | D4 |

En UP2 la variable es el texto escrito y en UP3 la secuencia de líneas que escribe el usuario.

## 4. Valores de prueba

Técnicas: **CE** = clases de equivalencia, **VL** = valores límite, **CJ** = conjetura de errores. UP1 tiene **49 valores**: 36 válidos y 13 inválidos.

| Variable | CE | VL | CJ | Total |
|---|---|---|---|---|
| H, válidos | 5 · 15 · 30 · 50 · 80 | 0 · 9,99 · 10 · 19,99 · 20 · 39,99 · 40 · 40,01 · 60 · 60,01 · 100 | | 16 |
| H, inválidos | −5 · 120 | −0,01 · 100,01 | NaN · +∞ | 6 |
| T, válidos | −20 · 15 · 40 | −50 · 4,99 · 5 · 25 · 25,01 · 60 | | 9 |
| T, inválidos | −80 · 75 | −50,01 · 60,01 | NaN · −∞ | 6 |
| L | No · Sí | | | 2 |
| R, válidos | 08:00 · 14:00 · 20:00 | 00:00 · 11:59 · 12:00 · 16:00 · 16:01 · 23:59 | | 9 |
| R, inválido | `null` | | `null` | 1 |

Los valores válidos se numeran de menor a mayor: H1 a H16, T1 a T9 y R1 a R9. L1 es «No» y L2 es «Sí».

Fuera de la combinatoria quedan dos conjeturas: **CJ01**, `recomendar(null)`, y **CJ02**, `esFranjaInsolacion(null)`. Las dos esperan `IllegalArgumentException`.

## 5. Número máximo de casos

UP1: 22 × 15 × 2 × 10 = **6600 combinaciones**.

| Resultado | Combinaciones | Cálculo |
|---|---|---|
| `HumedadInvalidaException` | 1800 | 6 × 15 × 2 × 10 |
| `TemperaturaInvalidaException` | 1920 | 16 × 6 × 2 × 10 |
| `HoraInvalidaException` | 288 | 16 × 9 × 2 × 1 |
| Calcula una recomendación | 2592 | 16 × 9 × 2 × 9 |
| **Total** | **6600** | |

Con CJ01 y CJ02 son 6602. UP2 añade 44 casos (13 + 16 + 15) y UP3, 10. El máximo del programa es 6602 + 44 + 10 = **6656 casos**.

## 6. Each use

**85 casos**: 31 en UP1, 44 en UP2 y 10 en UP3.

### UP1, valores válidos

| Caso | Valores | Humedad (%) | Temperatura (ºC) | Lluvia | Hora | Resultado esperado |
| --- | --- | --- | --- | --- | --- | --- |
| EU01 | H1 T1 L1 R1 | 0 | −50 | No | 00:00 | `SIN_ACCION` |
| EU02 | H2 T2 L2 R2 | 5 | −20 | Sí | 08:00 | `NO_REGAR` |
| EU03 | H3 T3 L1 R3 | 9,99 | 4,99 | No | 11:59 | `SIN_ACCION` |
| EU04 | H4 T4 L2 R4 | 10 | 5 | Sí | 12:00 | `NO_REGAR` |
| EU05 | H5 T5 L1 R5 | 15 | 15 | No | 14:00 | `SIN_ACCION` |
| EU06 | H6 T6 L2 R6 | 19,99 | 25 | Sí | 16:00 | `NO_REGAR` |
| EU07 | H7 T7 L1 R7 | 20 | 25,01 | No | 16:01 | `RIEGO_LIGERO` |
| EU08 | H8 T8 L2 R8 | 30 | 40 | Sí | 20:00 | `NO_REGAR` |
| EU09 | H9 T9 L1 R9 | 39,99 | 60 | No | 23:59 | `RIEGO_LIGERO` |
| EU10 | H10 T1 L2 R1 | 40 | −50 | Sí | 00:00 | `SIN_ACCION` |
| EU11 | H11 T2 L1 R2 | 40,01 | −20 | No | 08:00 | `SIN_ACCION` |
| EU12 | H12 T3 L2 R3 | 50 | 4,99 | Sí | 11:59 | `SIN_ACCION` |
| EU13 | H13 T4 L1 R4 | 60 | 5 | No | 12:00 | `SIN_ACCION` |
| EU14 | H14 T5 L2 R5 | 60,01 | 15 | Sí | 14:00 | `SIN_ACCION` |
| EU15 | H15 T6 L1 R6 | 80 | 25 | No | 16:00 | `SIN_ACCION` |
| EU16 | H16 T7 L2 R7 | 100 | 25,01 | Sí | 16:01 | `SIN_ACCION` |

### UP1, valores inválidos y conjeturas

En IN01 a IN13 solo cambia un dato. El resto son los de una lectura válida: humedad 30, temperatura 15, sin lluvia y 08:00.

| Caso | Dato inválido | Resultado esperado |
|---|---|---|
| IN01 | Humedad −5 | `HumedadInvalidaException` |
| IN02 | Humedad −0,01 | `HumedadInvalidaException` |
| IN03 | Humedad 100,01 | `HumedadInvalidaException` |
| IN04 | Humedad 120 | `HumedadInvalidaException` |
| IN05 | Humedad NaN | `HumedadInvalidaException` |
| IN06 | Humedad +∞ | `HumedadInvalidaException` |
| IN07 | Temperatura −80 | `TemperaturaInvalidaException` |
| IN08 | Temperatura −50,01 | `TemperaturaInvalidaException` |
| IN09 | Temperatura 60,01 | `TemperaturaInvalidaException` |
| IN10 | Temperatura 75 | `TemperaturaInvalidaException` |
| IN11 | Temperatura NaN | `TemperaturaInvalidaException` |
| IN12 | Temperatura −∞ | `TemperaturaInvalidaException` |
| IN13 | Hora `null` | `HoraInvalidaException` |
| CJ01 | `recomendar(null)` | `IllegalArgumentException` |
| CJ02 | `esFranjaInsolacion(null)` | `IllegalArgumentException` |

### UP2, `leerDecimal`

| Caso | Texto | Técnica | Resultado esperado |
|---|---|---|---|
| LD01 | `null` | CE | `LecturaInvalidaException` |
| LD02 | Cadena vacía | CE | `LecturaInvalidaException` |
| LD03 | Solo espacios | CJ | `LecturaInvalidaException` |
| LD04 | `55` | CE | 55 |
| LD05 | `12,5` | CE | 12,5 |
| LD06 | `12.5` | CE | 12,5 |
| LD07 | `7` con espacios alrededor | CJ | 7 |
| LD08 | `-3` | CE | −3 (el rango lo valida `LecturaSensores`) |
| LD09 | `abc` | CE | `LecturaInvalidaException` |
| LD10 | `1,2,3` | CJ | `LecturaInvalidaException` |
| LD11 | `12d` | CJ | `LecturaInvalidaException` |
| LD12 | `NaN` | CJ | NaN (después lo rechaza `LecturaSensores`) |
| LD13 | `1e1` | CJ | 10 |

### UP2, `leerSiNo`

| Caso | Texto | Técnica | Resultado esperado |
|---|---|---|---|
| LS01 | `null` | CE | `LecturaInvalidaException` |
| LS02 | Cadena vacía | CE | `LecturaInvalidaException` |
| LS03 | `s` | CE | Verdadero |
| LS04 | `S` | CJ | Verdadero |
| LS05 | `si` | CE | Verdadero |
| LS06 | `SI` | CJ | Verdadero |
| LS07 | `sí` | CE | Verdadero |
| LS08 | `SÍ` | CJ | Verdadero |
| LS09 | `n` | CE | Falso |
| LS10 | `N` | CJ | Falso |
| LS11 | `no` | CE | Falso |
| LS12 | `NO` | CJ | Falso |
| LS13 | `s` con espacios alrededor | CJ | Verdadero |
| LS14 | `x` | CE | `LecturaInvalidaException` |
| LS15 | `yes` | CJ | `LecturaInvalidaException` |
| LS16 | `ss` | CJ | `LecturaInvalidaException` |

### UP2, `leerHora`

| Caso | Texto | Técnica | Resultado esperado |
|---|---|---|---|
| LH01 | `null` | CE | `HoraInvalidaException` |
| LH02 | Cadena vacía | CE | `HoraInvalidaException` |
| LH03 | Un espacio | CJ | `HoraInvalidaException` |
| LH04 | `9:30` | VL | 09:30 |
| LH05 | `09:30` | CE | 09:30 |
| LH06 | `00:00` | VL | 00:00 |
| LH07 | `23:59` | VL | 23:59 |
| LH08 | `12:00` | CE | 12:00 |
| LH09 | `24:00` | VL | `HoraInvalidaException` |
| LH10 | `12:60` | VL | `HoraInvalidaException` |
| LH11 | `9.30` | CE | `HoraInvalidaException` |
| LH12 | `abc` | CE | `HoraInvalidaException` |
| LH13 | `9:3` | CJ | `HoraInvalidaException` |
| LH14 | `14:00` con espacios alrededor | CJ | 14:00 |
| LH15 | `12:00:30` | CJ | `HoraInvalidaException` |

### UP3, guiones de entrada

| Caso | Líneas escritas | Técnica | Salida esperada |
|---|---|---|---|
| CT01 | 55 · 30 · n · 10:00 · n | CE | Sin acción |
| CT02 | 30 · 30 · n · 10:00 · s · 15 · 30 · n · 10:00 · n | CE | Riego Ligero y después Riego Intenso |
| CT03 | abc · n | CE | Error: la humedad debe ser numérica |
| CT04 | 120 · 30 · n · 10:00 · s · 80 · 2 · n · 10:00 · n | CE | Error de rango y después Drenaje de Emergencia |
| CT05 | (la entrada se acaba) | CJ | Error: la humedad es obligatoria |
| CT06 | 30 · 30 · n · 10:00 · quizá | CJ | Riego Ligero, y no repite |
| CT07 | 30 · 30 · n · 10:00 (la entrada se acaba) | CJ | Riego Ligero |
| CT08 | 30 · 30 · n · 25:00 · n | VL | Error: formato de la hora |
| CT09 | 30 · 30 · x · 10:00 · n | CE | Error: la lluvia debe ser S o N |
| CT10 | 9 · 30 · n · 13:00 · N | VL | Riego Crítico |

Todos los guiones terminan con «Fin del programa.».

## 7. Pairwise

UP1 tiene **159 casos**: 144 válidos (PW001 a PW144), los 13 inválidos (IN01 a IN13) y las dos conjeturas. En UP2 y UP3 no hay pares que combinar, así que se repiten los de each use. En total son 159 + 44 + 10 = **213 casos**.

Los 144 casos válidos cubren los **437 pares** (H–T 144, H–R 144, T–R 81, H–L 32, T–L 18 y R–L 18). 144 es el mínimo posible, porque H y T ya forman 16 × 9 = 144 pares. La tabla está en el [anexo](Anexo-pairwise).

Algoritmo de clase:

1. Se ordenan las variables por número de valores válidos: H (16), T (9), R (9) y L (2).
2. Se combinan las dos más grandes, H × T: 144 filas.
3. En cada fila se asignan R y L de forma cíclica, para que aparezcan todos sus pares.
4. Se comprueba con un script que no queda ningún par sin cubrir.

Los valores inválidos van aparte porque el constructor lanza la excepción antes de aplicar las reglas.

## 8. Cobertura de decisiones

Con **26 casos** (11 en UP1, 10 en UP2 y 5 en UP3) cada decisión sale verdadera y falsa al menos una vez.

| Decisión | Condición | Verdadera con | Falsa con |
|---|---|---|---|
| D1 | Humedad fuera de rango | IN01 | PW029 |
| D2 | Temperatura fuera de rango | IN07 | PW029 |
| D3 | Hora nula en la lectura | IN13 | PW029 |
| D4 | Lectura nula | CJ01 | PW029 |
| D5 | Hora nula en `esFranjaInsolacion` | CJ02 | PW029 |
| D6 | Hora entre 12:00 y 16:00 | PW029 | PW002 |
| D7 | Humedad > 60 y temperatura < 5 | PW118 | PW029 |
| D8 | Lluvia y humedad < 40 | PW002 | PW029 |
| D9 | Insolación y humedad < 10 | PW005 | PW029 |
| D10 | Humedad < 20 y temperatura > 25 | PW045 | PW029 |
| D11 | Humedad entre 20 y 40, temperatura > 25 y sin lluvia | PW061 | PW029 |
| D12 | Insolación y es un riego | PW045 | PW029 |
| D13 | Es Riego Intenso o Riego Ligero | PW045 | PW029 |
| D14 | `leerDecimal`: texto nulo o en blanco | LD01 | LD04 |
| D15 | `leerDecimal`: no es un número | LD09 | LD04 |
| D16 | `leerSiNo`: texto nulo | LS01 | LS03 |
| D17 | `leerSiNo`: sí, no u otro | LS03 (sí), LS09 (no) | LS14 (otro) |
| D18 | `leerHora`: texto nulo o en blanco | LH01 | LH05 |
| D19 | `leerHora`: formato incorrecto | LH12 | LH05 |
| D20 | `ejecutar`: continuar | CT01, CT02 | CT01 |
| D21 | `ejecutar`: lectura inválida | CT03 | CT01 |
| D22 | `preguntarContinuar`: respuesta nula | CT07 | CT01 |
| D23 | `preguntarContinuar`: respuesta inválida | CT06 | CT01 |

Casos pairwise que se usan aquí y en el apartado 9:

| Caso | Valores | Humedad (%) | Temperatura (ºC) | Lluvia | Hora | Resultado esperado |
| --- | --- | --- | --- | --- | --- | --- |
| PW002 | H1 T2 L2 R2 | 0 | −20 | Sí | 08:00 | `NO_REGAR` |
| PW005 | H1 T5 L1 R5 | 0 | 15 | No | 14:00 | `RIEGO_CRITICO` |
| PW029 | H4 T2 L1 R5 | 10 | −20 | No | 14:00 | `SIN_ACCION` |
| PW045 | H5 T9 L1 R4 | 15 | 60 | No | 12:00 | `POSPONER_RIEGO` |
| PW061 | H7 T7 L1 R4 | 20 | 25,01 | No | 12:00 | `POSPONER_RIEGO` |
| PW082 | H10 T1 L2 R1 | 40 | −50 | Sí | 00:00 | `SIN_ACCION` |
| PW088 | H10 T7 L2 R7 | 40 | 25,01 | Sí | 16:01 | `SIN_ACCION` |
| PW118 | H14 T1 L2 R5 | 60,01 | −50 | Sí | 14:00 | `DRENAJE_EMERGENCIA` |
| PW121 | H14 T4 L1 R8 | 60,01 | 5 | No | 20:00 | `SIN_ACCION` |

## 9. Cobertura MC/DC

Son **35 casos**: 18 en UP1, 12 en UP2 y 5 en UP3. Cada pareja demuestra que una condición cambia por sí sola el resultado de la decisión, teniendo en cuenta que Java no evalúa las condiciones que ya no hacen falta.

| Decisión | Condición | Pareja de casos |
|---|---|---|
| D1 | Humedad es NaN | PW029 e IN05 |
| D1 | Humedad < 0 | PW029 e IN01 |
| D1 | Humedad > 100 | PW029 e IN03 |
| D2 | Temperatura es NaN | PW029 e IN11 |
| D2 | Temperatura < −50 | PW029 e IN07 |
| D2 | Temperatura > 60 | PW029 e IN09 |
| D6 | Hora ≥ 12:00 | PW029 y PW002 |
| D6 | Hora ≤ 16:00 | PW029 y PW121 |
| D7 | Humedad > 60 | PW029 y PW118 |
| D7 | Temperatura < 5 | PW118 y PW121 |
| D8 | Lluvia | PW029 y PW002 |
| D8 | Humedad < 40 | PW002 y PW082 |
| D9 | Insolación | PW005 y PW121 |
| D9 | Humedad < 10 | PW029 y PW005 |
| D10 | Humedad < 20 | PW045 y PW061 |
| D10 | Temperatura > 25 | PW029 y PW045 |
| D11 | Humedad ≥ 20 | PW029 y PW061 |
| D11 | Humedad ≤ 40 | PW061 y PW121 |
| D11 | Temperatura > 25 | PW061 y PW082 |
| D11 | Sin lluvia | PW061 y PW088 |
| D12 | Insolación | PW045 y PW121 |
| D12 | Es un riego | PW029 y PW045 |
| D13 | Es Riego Intenso | PW029 y PW045 |
| D13 | Es Riego Ligero | PW029 y PW061 |
| D14 | Texto nulo | LD01 y LD04 |
| D14 | Texto en blanco | LD02 y LD04 |
| D18 | Texto nulo | LH01 y LH05 |
| D18 | Texto en blanco | LH02 y LH05 |

Las demás decisiones tienen una sola condición y usan los casos del apartado 8.

| Unidad | Conjunto MC/DC | Casos |
|---|---|---|
| UP1 | PW002, PW005, PW029, PW045, PW061, PW082, PW088, PW118, PW121, IN01, IN03, IN05, IN07, IN09, IN11, IN13, CJ01 y CJ02 | 18 |
| UP2 | LD01, LD02, LD04, LD09, LS01, LS03, LS09, LS14, LH01, LH02, LH05 y LH12 | 12 |
| UP3 | CT01, CT02, CT03, CT06 y CT07 | 5 |
| **Total** | | **35** |

## 10. Comentario de los resultados

| Conjunto | UP1 | UP2 | UP3 | Total | Salidas de decisión cubiertas en UP1 |
|---|---|---|---|---|---|
| Todas las combinaciones | 6602 | 44 | 10 | 6656 | 26 de 26 |
| Pairwise | 159 | 44 | 10 | 213 | 26 de 26 |
| Each use | 31 | 44 | 10 | 85 | 21 de 26 |
| MC/DC | 18 | 12 | 5 | 35 | 26 de 26 |
| Decisiones | 11 | 10 | 5 | 26 | 26 de 26 |

- **Each use se queda corto.** Sus 16 casos válidos solo dan Sin Acción (10), No Regar (4) y Riego Ligero (2). Nunca se prueban el drenaje, el Riego Crítico, el Riego Intenso ni posponer.
- **Pairwise, con el 2,4 % de las combinaciones de UP1, produce las siete recomendaciones** y cubre todas las decisiones.
- **Pairwise no cubre las interacciones de tres variables.** Por ejemplo, humedad 9,99, sin lluvia y a las 12:00 no está en el conjunto.
- **Decisiones y MC/DC no detectan una regla que falte en el código.** Para eso están los valores límite y los resultados calculados con el enunciado.
- **La implementación condiciona el diseño.** Validar en el constructor separa los casos inválidos, el orden de las reglas decide qué combinaciones son alcanzables, y la interfaz `IConsola` permite probar el programa sin teclado.

Las conjeturas de errores encontraron **dos defectos** de gravedad baja, LD11 y LH09. Se corrigieron en el Paso 3 y están descritos en el [informe de testing](Informe-de-testing).

**Nota sobre el PDF.** En el anexo B, la columna «Resultado observado» tiene erratas en LS02, LS08, LS12 y LS13. El resultado esperado es correcto y es el que se usa en esta wiki y en los tests, que pasan.
