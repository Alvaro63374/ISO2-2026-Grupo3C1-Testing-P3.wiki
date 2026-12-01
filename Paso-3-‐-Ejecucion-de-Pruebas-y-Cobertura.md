## 🧪 Paso 3: Implementación y Ejecución de Pruebas (JUnit 5, Surefire y JaCoCo)

* **Responsables (Pareja 2):** Raúl Martínez y Silviu-Daniel Zamfir
* **Rama de pruebas:** `hotfix` (creada a partir de `develop`)
* **Documento de diseño de referencia:** `ISO2-2026-Grupo3C1.02-Testing-P3.pdf`
* **Comando ejecutado:** `mvn clean test`

---

### 1. Resumen de Ejecución (Maven Surefire)

| Clase de Prueba | Tests Ejecutados | Fallos (`Failures`) | Errores (`Errors`) | Ignorados (`@Disabled`) | Técnicas Cubiertas |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **`GestorRiegoImplTest`** | 133 | 0 | 0 | 0 | *Each Use* (`EU-01`..`EU-15`), *Pairwise* (72 casos PICT), Cobertura de Decisiones (`CD-01`..`CD-11`), MC/DC (`MC-01`..`MC-21`), valores límite y jerarquía de prioridades |
| **`DatosInvernaderoTest`** | 31 | 0 | 0 | 2 | Particiones de equivalencia, valores límite válidos/inválidos, condiciones atómicas MC/DC y conjetura de errores IEEE 754 (`Double.NaN`) |
| **`MainTest`** | 4 | 0 | 0 | 0 | Flujo completo por consola (`System.in` / `System.out` / `System.err`) y manejo de excepciones de entrada |
| **TOTAL SUITE** | **168** | **0** | **0** | **2** | **100 % de casos ejecutados sin fallos (`BUILD SUCCESS`)** |

#### Incidencia detectada durante las pruebas (`@Disabled`)
* Los 2 tests deshabilitados en `DatosInvernaderoTest` (`humedadNaN_deberiaLanzar` y `temperaturaNaN_deberiaLanzar`) evidencian un defecto real en el constructor de `DatosInvernadero`: al validar los rangos mediante `<` y `>`, el valor `Double.NaN` no cumple ninguna desigualdad y es aceptado en lugar de lanzar `IllegalArgumentException`. Se mantienen con `@Disabled` para no alterar el código de producción (`src/main`) en la rama `hotfix` y quedan reportados en un *Issue* del repositorio.

---

### 2. Informe de Cobertura de Código (JaCoCo — Paquete `es.uclm.esi.iso2.riego`)

| Clase | Cobertura Instrucciones | Instrucciones Perdidas | Cobertura Ramas | Ramas Perdidas | Complejidad (`Cxty` perdida / total) | Líneas (`Missed` / total) | Métodos (`Missed` / total) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`Main`** | 96 % | 3 / 77 | n/a | — | 1 / 2 | 1 / 24 | 1 / 2 |
| **`GestorRiegoImpl`** | 100 % | 0 / 121 | 96 % | 1 / 26 | 1 / 19 | 0 / 23 | 0 / 3 |
| **`RecomendacionRiego`** | 100 % | 0 / 38 | n/a | — | 0 / 3 | 0 / 12 | 0 / 3 |
| **`DatosInvernadero`** | 100 % | 0 / 75 | 100 % | 0 / 16 | 0 / 10 | 0 / 16 | 0 / 5 |
| **TOTAL PAQUETE** | **99 %** | **3 / 311** | **97 %** | **1 / 42** | **2 / 34** | **1 / 75** | **1 / 13** |

* **Cumplimiento del umbral ($\ge 80\%$):** Superado ampliamente tanto en cobertura de instrucciones (**99 %**) como en cobertura de ramas (**97 %**).
* **Justificación de la única rama no cubierta (`1/42` en `GestorRiegoImpl`):** Corresponde a la evaluación falsa de `!lluvia` en la cuarta condición de decisión, rama estructuralmente inalcanzable porque la decisión inmediatamente anterior (`humedad < 40 && lluvia`) ya intercepta todos los casos con lluvia y humedad baja.

---

### 3. Evidencia Gráfica del Informe JaCoCo

<img width="770" height="143" alt="Captura de pantalla 2026-12-01 104101" src="https://github.com/user-attachments/assets/8eb1cb38-ef6b-49ff-9953-4afaf97249e5" />
