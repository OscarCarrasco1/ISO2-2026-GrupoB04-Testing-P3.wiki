# Paso 1: programa

**Hecho por la pareja 3:** Alberto Calvo de Mora Riballo y Álvaro Braojos Martín. Código en la rama [`develop`](https://github.com/OscarCarrasco1/ISO2-2026-GrupoB04-Testing-P3/tree/develop/src/main/java/es/uclm/esi/iso2/riego).

## Qué pide el enunciado

| Recomendación | Cuándo |
|---|---|
| Riego Intenso | Humedad < 20 %, temperatura > 25 ºC y sin previsión de lluvia en 24 h |
| Riego Ligero | Humedad entre 20 % y 40 %, temperatura > 25 ºC y sin previsión de lluvia |
| No Regar | Humedad < 40 % y previsión de lluvia |
| Drenaje de Emergencia | Humedad > 60 % y temperatura < 5 ºC |
| Posponer el riego | De 12:00 a 16:00 se pospone cualquier riego |
| Riego Crítico | De 12:00 a 16:00 con humedad < 10 % |

## Estructura

```text
es.uclm.esi.iso2.riego
├── Main                              punto de entrada
├── dominio
│   ├── LecturaSensores               datos de entrada, validados en el constructor
│   ├── Recomendacion                 enumerado con las siete recomendaciones
│   ├── IRecomendadorRiego            interfaz de la lógica de negocio
│   └── RecomendadorRiego             reglas de negocio
├── excepciones
│   ├── LecturaInvalidaException      excepción base (comprobada)
│   ├── HumedadInvalidaException
│   ├── TemperaturaInvalidaException
│   └── HoraInvalidaException
└── ui
    ├── IConsola                      interfaz de entrada y salida
    ├── Consola                       teclado y pantalla
    ├── LectorDatos                   convierte el texto a los tipos del dominio
    └── ControladorRiego              une la consola con el dominio
```

El dominio no conoce la interfaz. `ControladorRiego` depende de `IConsola` e `IRecomendadorRiego`, así que en las pruebas se puede usar una consola simulada.

## Datos de entrada

| Dato | Tipo | Rango válido | Si no es válido |
|---|---|---|---|
| Humedad del suelo (%) | `double` | [0, 100] | `HumedadInvalidaException` |
| Temperatura (ºC) | `double` | [−50, 60] | `TemperaturaInvalidaException` |
| Previsión de lluvia en 24 h | `boolean` | Sí o no | |
| Hora | `LocalTime` | Cualquiera no nula | `HoraInvalidaException` |

## Reglas y prioridad

Se devuelve la primera regla que se cumple:

| Orden | Condición | Resultado |
|---|---|---|
| 1 | Humedad > 60 y temperatura < 5 | `DRENAJE_EMERGENCIA` |
| 2 | Lluvia y humedad < 40 | `NO_REGAR` |
| 3 | Hora entre 12:00 y 16:00 y humedad < 10 | `RIEGO_CRITICO` |
| 4 | Humedad < 20 y temperatura > 25 | `RIEGO_INTENSO`, salvo lo que diga la regla 6 |
| 5 | Humedad entre 20 y 40, temperatura > 25 y sin lluvia | `RIEGO_LIGERO`, salvo lo que diga la regla 6 |
| 6 | El resultado es un riego (4 o 5) y la hora está entre 12:00 y 16:00 | `POSPONER_RIEGO` |
| 7 | Ninguna de las anteriores | `SIN_ACCION` |

## Decisiones de diseño

1. **Validación en el constructor.** Una `LecturaSensores` siempre tiene valores posibles. NaN también se rechaza.
2. **El drenaje tiene la máxima prioridad.** Es una medida de seguridad y no es un riego, así que no se pospone.
3. **La lluvia manda sobre el Riego Crítico.** Se da por hecho que la lluvia aportará el agua.
4. **«Lluvia inminente» y «lluvia en 24 horas» son lo mismo**, porque solo hay un dato de lluvia.
5. **Riego Crítico solo en la franja de insolación.** Fuera de ella, con humedad < 10 se aplican las reglas normales.
6. **Los extremos de los intervalos se incluyen**: 12:00 y 16:00 son franja de insolación, y 20 % y 40 % son Riego Ligero.
7. **Comparaciones estrictas** donde el enunciado dice «inferior», «superior» o «por debajo».
8. **Sin condiciones redundantes.** En Riego Intenso no se comprueba la lluvia, porque la regla 2 ya la descarta. Una condición que nunca es falsa haría imposible MC/DC.
9. **Entrada flexible.** Se admite coma o punto decimal, S/SI/SÍ/N/NO sin distinguir mayúsculas, y la hora como `H:mm` o `HH:mm`.

## Cómo compilarlo y ejecutarlo

Hace falta Java 17 o superior y Maven.

```bash
git clone https://github.com/OscarCarrasco1/ISO2-2026-GrupoB04-Testing-P3.git
cd ISO2-2026-GrupoB04-Testing-P3
git checkout develop
mvn clean package
java -jar target/ISO2-2026-GrupoB04-Testing-P3-1.0.0.jar
```

Ejemplo de ejecución:

```text
=== Recomendador de riego para invernaderos ===
Humedad del suelo (%): 15
Temperatura ambiente (ºC): 30
¿Previsión de lluvia en 24 h? (S/N): n
Hora actual (HH:mm): 10:00
Recomendación: Riego Intenso
¿Otra lectura? (S/N): s
Humedad del suelo (%): 15
Temperatura ambiente (ºC): 30
¿Previsión de lluvia en 24 h? (S/N): n
Hora actual (HH:mm): 13:00
Recomendación: Posponer riego (franja de máxima insolación)
¿Otra lectura? (S/N): n
Fin del programa.
```
