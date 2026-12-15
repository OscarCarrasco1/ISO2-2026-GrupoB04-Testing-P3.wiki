# Problema 3: recomendador de riego

Segundo trabajo de Ingeniería del Software II, grupo 3B2.04 (parte Testing). El programa recomienda el ciclo de riego de un invernadero según la humedad del suelo, la temperatura, la previsión de lluvia y la hora.

## Resumen

| Dato | Resultado |
|---|---|
| Casos de prueba diseñados | 85 each use, 213 pairwise, 26 de decisiones y 35 de MC/DC |
| Tests JUnit ejecutados | 292 |
| Fallos, errores y omitidos | 0 |
| Cobertura de instrucciones (JaCoCo) | 98,3 % |
| Cobertura de ramas (JaCoCo) | 96,2 % |
| Cobertura mínima exigida | 80 % |
| Defectos encontrados | 2, corregidos |

Los conjuntos comparten casos, por eso sus números no se suman.

## Páginas de esta wiki

| Página | Contenido |
|---|---|
| [Paso 1: programa](Paso-1-Programa) | Reglas, estructura, decisiones de diseño y cómo ejecutarlo |
| [Paso 2: casos de prueba](Paso-2-Casos-de-prueba) | Los diez apartados del ejercicio teórico y el PDF |
| [Anexo: pairwise completo](Anexo-pairwise) | Los 144 casos pairwise válidos |
| [Paso 3: pruebas JUnit](Paso-3-Pruebas-JUnit) | Qué test implementa cada caso |
| [Informe de testing](Informe-de-testing) | Resultados de Surefire, cobertura de JaCoCo y defectos |

## Quién ha hecho cada paso

| Paso | Qué se hace | Pareja | Integrantes | Rama | Fecha |
|---|---|---|---|---|---|
| Paso 1 | Implementación del programa | Pareja 3 | Alberto Calvo de Mora Riballo y Álvaro Braojos Martín | `develop` | 01/12/2026 |
| Paso 2 | Diseño de los casos de prueba (ejercicio teórico) | Pareja 1 | Óscar Carrasco Ramírez y Carla Dacuña Fernández | `develop` | 08/12/2026 |
| Paso 3 | Implementación de las pruebas en JUnit | Pareja 2 | Héctor Espinosa Navarro y Pablo Pardo Sánchez | `hotfix` | 12/12/2026 y 14/12/2026 |

## Documentos y enlaces

- [ISO2-2026-GrupoB04-Testing-P3.pdf](https://github.com/OscarCarrasco1/ISO2-2026-GrupoB04-Testing-P3/blob/develop/ISO2-2026-GrupoB04-Testing-P3.pdf): diseño de los casos de prueba
- [pairwise_completo_riego.csv](https://github.com/OscarCarrasco1/ISO2-2026-GrupoB04-Testing-P3/blob/develop/pairwise_completo_riego.csv): anexo del diseño
- [Enunciado del trabajo (PDF)](https://github.com/OscarCarrasco1/ISO2-2026-GrupoB04-Testing-P3/blob/develop/T2_ESP_2026-27v1.1.pdf)
- [Repositorio](https://github.com/OscarCarrasco1/ISO2-2026-GrupoB04-Testing-P3): [código en `develop`](https://github.com/OscarCarrasco1/ISO2-2026-GrupoB04-Testing-P3/tree/develop) y [pruebas en `hotfix`](https://github.com/OscarCarrasco1/ISO2-2026-GrupoB04-Testing-P3/tree/hotfix)
- [Parte Testing en la wiki del proyecto principal](https://github.com/HectorEsp78/ISO26-ISO2-3B2.04/wiki/Trabajo-Teórico)
- Los otros problemas: [Problema 1, aparcamiento](https://github.com/Carla110506/ISO2-2026-GrupoB04-Testing-P1/wiki) y [Problema 2, becas](https://github.com/OscarCarrasco1/ISO2-2026-GrupoB04-Testing-P2/wiki)
