# Paso 3: pruebas JUnit

**Hecho por la pareja 2:** Héctor Espinosa Navarro y Pablo Pardo Sánchez. Código en la rama [`hotfix`](https://github.com/OscarCarrasco1/ISO2-2026-GrupoB04-Testing-P3/tree/hotfix/src/test/java/es/uclm/esi/iso2/riego), ya fusionada en `develop`.

## Herramientas

| Herramienta | Versión | Para qué |
|---|---|---|
| JUnit Jupiter | 5.10.2 | Tests y tests parametrizados |
| Maven Surefire | 3.2.5 | Ejecución e informe de los tests |
| JaCoCo | 0.8.16 | Medida de la cobertura |
| Java | 17 | Versión de compilación |

## Qué test implementa cada caso

| Clase de test | Método | Casos del PDF | Tests |
|---|---|---|---|
| `RecomendadorRiegoTest` | `eachUseValidos` | EU01 a EU16 | 16 |
| `RecomendadorRiegoTest` | `pairwiseValidos` | PW001 a PW144 | 144 |
| `RecomendadorRiegoTest` | `decisionesUP1` | Los 6 casos PW de decisiones | 6 |
| `RecomendadorRiegoTest` | `mcdcUP1` | Los 9 casos PW de MC/DC | 9 |
| `RecomendadorRiegoTest` | `cj01RecomendarNulo`, `cj02EsFranjaInsolacionNula` | CJ01 y CJ02 | 2 |
| `LecturaSensoresTest` | `casosInvalidos` | IN01 a IN13 | 13 |
| `LecturaSensoresTest` | `decisiones` | IN01, IN07 e IN13 | 3 |
| `LecturaSensoresTest` | `mcdc` | Los 7 casos IN de MC/DC | 7 |
| `LecturaSensoresTest` | `constructorValidoYGetters`, `settersIndividuales` | Comprobaciones adicionales | 2 |
| `RecomendacionTest` | Cuatro métodos | D13 y descripciones del enumerado | 4 |
| `LectorDatosTest` | `leerDecimal`, `leerSiNo`, `leerHora` | LD01 a LD13, LS01 a LS16 y LH01 a LH15 | 44 |
| `LectorDatosTest` | `decisionesDecimal`, `decisionesSiNo`, `decisionesHora` | Los 10 casos de decisiones de UP2 | 10 |
| `LectorDatosTest` | `mcdcDecimal`, `mcdcSiNo`, `mcdcHora` | Los 12 casos de MC/DC de UP2 | 12 |
| `ControladorRiegoTest` | `ejecutarGuion` | CT01 a CT10 | 10 |
| `ControladorRiegoTest` | `decisionesYMcDc` | CT01, CT02, CT03, CT06 y CT07 | 5 |
| `ConsolaComplementarioTest` | Tres métodos | Lectura y escritura por consola | 3 |
| `MainComplementarioTest` | `mainEjecutaUnaLectura` | Arranque del programa | 1 |
| `DisenoCasosComplementarioTest` | `combinatoriaMaxima` | Cálculo del apartado 5 | 1 |
| **Total** | | | **292** |

Son **229 casos distintos del PDF**. Otros 52 tests los repiten dentro de los conjuntos de decisiones y MC/DC, y 11 son comprobaciones adicionales.

Los apartados 5 a 8 del ejercicio quedan así:

| Apartado | Dónde se comprueba | Etiqueta |
|---|---|---|
| 5. Combinatoria | `DisenoCasosComplementarioTest` comprueba el cálculo de 6600 | `complementario` |
| 6. Each use | EU, IN, CJ, LD, LS, LH y CT | `eachuse` |
| 7. Pairwise | PW001 a PW144, IN01 a IN13, CJ01 y CJ02 | `pairwise` |
| 8. Decisiones | Los 26 casos del conjunto | `decisiones` |
| 9. MC/DC (adicional) | Los 35 casos del conjunto | `mcdc` |

## Cómo están hechos

- Los datos de los casos están en una sola clase, `CasosPrueba`, y los tests los reciben con `@MethodSource`.
- Los 144 casos pairwise se leen del CSV.
- El identificador del PDF aparece en el nombre de cada test.
- Las excepciones se comprueban con su tipo exacto, y en UP2 también con el mensaje.
- `ControladorRiego` se prueba con una consola simulada en memoria, que permite probar el fin de la entrada.

```java
@ParameterizedTest(name = "{0}")
@MethodSource("guiones")
@Tag("eachuse")
@DisplayName("Each use CT01-CT10")
void ejecutarGuion(CasoGuion caso) {
    ConsolaEnMemoria consola = new ConsolaEnMemoria(caso.lineas());
    new ControladorRiego(consola, new RecomendadorRiego()).ejecutar();
    assertFragmentosEnOrden(caso, consola.salidas());
}
```

## Cómo ejecutarlas

```bash
git clone https://github.com/OscarCarrasco1/ISO2-2026-GrupoB04-Testing-P3.git
cd ISO2-2026-GrupoB04-Testing-P3
git checkout hotfix
mvn clean test surefire-report:report-only
```

- Informe de JaCoCo: `target/site/jacoco/index.html`
- Informe de Surefire: `target/reports/surefire.html`

Para ejecutar solo un conjunto se usa su etiqueta:

```bash
mvn clean test -Dgroups=mcdc
```

El resultado son 85 tests con `eachuse`, 159 con `pairwise`, 26 con `decisiones` y 38 con `mcdc` (los 35 casos y 3 comprobaciones de D13). Los casos de UP2 y UP3 no llevan la etiqueta `pairwise`, porque allí coincide con each use.
