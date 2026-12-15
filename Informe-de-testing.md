# Informe de testing

Resultados de las pruebas del Paso 3, hechas por la pareja 2 (Héctor Espinosa Navarro y Pablo Pardo Sánchez), rama `hotfix`, 12/12/2026. Los informes HTML se subieron el 14/12/2026.

**292 tests, 0 fallos. Cobertura: 98,3 % de instrucciones y 96,2 % de ramas**, por encima del 80 % exigido.

## Resultado de los tests (Surefire)

| Clase de test | Unidad | Tests | Fallos | Errores | Omitidos |
|---|---|---|---|---|---|
| `RecomendadorRiegoTest` | UP1 | 177 | 0 | 0 | 0 |
| `LecturaSensoresTest` | UP1 | 25 | 0 | 0 | 0 |
| `RecomendacionTest` | UP1 | 4 | 0 | 0 | 0 |
| `LectorDatosTest` | UP2 | 66 | 0 | 0 | 0 |
| `ControladorRiegoTest` | UP3 | 15 | 0 | 0 | 0 |
| `ConsolaComplementarioTest` | Complementario | 3 | 0 | 0 | 0 |
| `MainComplementarioTest` | Complementario | 1 | 0 | 0 | 0 |
| `DisenoCasosComplementarioTest` | Complementario | 1 | 0 | 0 | 0 |
| **Total** | | **292** | **0** | **0** | **0** |

## Cobertura (JaCoCo)

| Métrica | Cubierto | Total | Porcentaje |
| --- | --- | --- | --- |
| Instrucciones | 573 | 583 | 98,3 % |
| Ramas | 76 | 79 | 96,2 % |
| Líneas | 135 | 138 | 97,8 % |
| Complejidad ciclomática | 73 | 77 | 94,8 % |
| Métodos | 36 | 37 | 97,3 % |

**Por clase**

| Paquete | Clase | Instrucciones | Ramas | Líneas |
| --- | --- | --- | --- | --- |
| dominio | `LecturaSensores` | 95 de 95 (100 %) | 14 de 14 (100 %) | 25 de 25 (100 %) |
| dominio | `Recomendacion` | 73 de 73 (100 %) | 4 de 4 (100 %) | 13 de 13 (100 %) |
| dominio | `RecomendadorRiego` | 115 de 115 (100 %) | 36 de 36 (100 %) | 26 de 26 (100 %) |
| ui | `Consola` | 37 de 44 (84,1 %) | – | 11 de 13 (84,6 %) |
| ui | `ControladorRiego` | 114 de 114 (100 %) | 4 de 4 (100 %) | 28 de 28 (100 %) |
| ui | `LectorDatos` | 112 de 112 (100 %) | 18 de 21 (85,7 %) | 22 de 22 (100 %) |
| excepciones | `HoraInvalidaException` | 4 de 4 (100 %) | – | 2 de 2 (100 %) |
| excepciones | `HumedadInvalidaException` | 4 de 4 (100 %) | – | 2 de 2 (100 %) |
| excepciones | `LecturaInvalidaException` | 4 de 4 (100 %) | – | 2 de 2 (100 %) |
| excepciones | `TemperaturaInvalidaException` | 4 de 4 (100 %) | – | 2 de 2 (100 %) |
| raíz | `Main` | 11 de 14 (78,6 %) | – | 2 de 3 (66,7 %) |

La lógica de negocio (`RecomendadorRiego`, `LecturaSensores` y `Recomendacion`) está cubierta al 100 % de instrucciones y ramas.

Lo que queda sin cubrir no tiene lógica de negocio:

| Clase | Qué falta | Motivo |
|---|---|---|
| `LectorDatos` | 3 ramas de `leerDecimal` | Comprueba los sufijos `d`, `D`, `f` y `F`, y solo se diseñó el caso `12d` |
| `Consola` | 7 instrucciones de `leerLinea` | Es el tratamiento de un error de lectura del teclado |
| `Main` | 3 instrucciones | Es el constructor por defecto |

## Defectos encontrados y corregidos

El diseño del Paso 2 los detectó por conjetura de errores y valores límite. La pareja del Paso 3 los confirmó y los corrigió en el commit [`1d42898`](https://github.com/OscarCarrasco1/ISO2-2026-GrupoB04-Testing-P3/commit/1d42898b339bba7fe31982c0610d93c365047fa1).

| Caso | Entrada | Esperado | Antes | Ahora | Corrección |
|---|---|---|---|---|---|
| LD11 | `leerDecimal("12d")` | `LecturaInvalidaException` | Devolvía 12 | `LecturaInvalidaException` | Se rechazan los sufijos `d`, `D`, `f` y `F`, que Java acepta como número |
| LH09 | `leerHora("24:00")` | `HoraInvalidaException` | Devolvía 00:00 | `HoraInvalidaException` | Se valida la hora en modo estricto |

Los dos eran de gravedad baja: solo afectaban a la lectura por teclado, no a las reglas de riego.

## Informes completos

- [Carpeta del informe de JaCoCo](https://github.com/OscarCarrasco1/ISO2-2026-GrupoB04-Testing-P3/tree/hotfix/informes/jacoco) y sus [datos en CSV](https://github.com/OscarCarrasco1/ISO2-2026-GrupoB04-Testing-P3/blob/hotfix/informes/jacoco/jacoco.csv)
- [Carpeta del informe de Surefire](https://github.com/OscarCarrasco1/ISO2-2026-GrupoB04-Testing-P3/tree/hotfix/informes/surefire)
- [Informe de pruebas de la pareja](https://github.com/OscarCarrasco1/ISO2-2026-GrupoB04-Testing-P3/blob/hotfix/docs/informe-pruebas.md)
- [Código de las pruebas](https://github.com/OscarCarrasco1/ISO2-2026-GrupoB04-Testing-P3/tree/hotfix/src/test)

GitHub muestra los informes HTML como código. Para verlos como página, clona la rama `hotfix` y abre `informes/jacoco/index.html` e `informes/surefire/surefire.html` en el navegador.
