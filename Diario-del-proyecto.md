# 1. Reducción del Alcance: De 28 a 18 Iteraciones

La planificación original contemplaba **28 iteraciones** distribuidas en las cuatro fases del Proceso Unificado de Desarrollo (Incepción, Elaboración, Construcción y Transición).

Sin embargo, tras revisar el calendario y las restricciones del proyecto, se identificó que **la fecha límite de entrega era el 19 de diciembre de 2025**, y no el 19 de enero de 2026 como se había estimado inicialmente. En consecuencia, se decidió establecer un punto de corte en dicha fecha, manteniendo el calendario original como referencia, pero ajustando el alcance de la entrega.

Por ese motivo, se tomó la decisión de **reducir el alcance del proyecto a un total de 18 iteraciones**, priorizando aquellos casos de uso considerados críticos para el correcto funcionamiento del sistema (prioridades 1, 2 y 3), y descartando para esta entrega las iteraciones asociadas a casos de uso de prioridad 4, definidos inicialmente como funcionalidades opcionales.

**Iteraciones excluidas de la entrega final:**
- Iteraciones 19–28 (correspondientes a casos de uso de prioridad 4)

Esta decisión permitió centrar los esfuerzos del equipo en la implementación de las funcionalidades esenciales, garantizando un sistema completamente funcional dentro del plazo de entrega establecido, sin comprometer la calidad del desarrollo.

El calendario original del proyecto se mantiene como referencia para la evolución futura del sistema. Las funcionalidades no incluidas en esta entrega podrán incorporarse mediante actualizaciones posteriores siguiendo la planificacion original.

---

# 2. Retrasos acumulados con respecto a la planificación original.
## 2.1 Retraso al comienzo de la fase de elaboración
### Situación: 
Según la planificación original, la fase de elaboración debía iniciarse el lunes 17 de noviembre. Sin embargo, durante esa semana el equipo no logró realizar avances significativos debido a la falta de claridad inicial sobre el contenido de cada iteración y sobre el flujo de trabajo con el repositorio.

Esta situación provocó el primer desfase con respecto a la planificación prevista, retrasando el inicio de la ejecución de las iteraciones.

### Medidas adoptadas:
Con el objetivo de corregir esta disviación, el domingo 23 de noviembre se convocó una reunión de coordinación en la que se estableció el reparto de las primeras seis iteraciones entre los miembros del equipo. También se estableció que se realizarían seis iteraciones semanales, una por cada integrante, fijando como fecha límite el domingo para completarlas y el lunes para la subida al repositorio.

## 2.2 Retraso en la entrega de las primeras seis iteraciones planificadas
### Situación: 
Llegada la fecha límite establecida, las iteraciones 2, 5 y 6 no estaban finalizadas, por lo que únicamente fue posible subir al repositorio la iteración 1. Esto impidió cumplir con el ritmo previsto, acumulándose un nuevo retraso con respecto a la planificación ajustada y evidenciando dificultades en la coordinación y la implicación de los miembros del equipo.

### Medidas adoptadas:
Ante esta situación, se decidió priorizar la finalización de las iteraciones pendientes y se estableció una nueva fecha límite para tener las doce primeras iteraciones completadas, el domingo 30 de noviembre, y de esta forma, poder llegar a tiempo a la fase de construcción.

## 2.3 Bloqueo del proyecto y replanificación tras la reunión con el profesor de laboratorio
### Situación 
Llegada la nueva fecha límite establecida para la finalización de las doce primeras iteraciones (domingo 30 de noviembre), se comprobó que la iteraciones 6 y 7 aún no estaban completadas. Como consecuencia, únicamente fue posible subir al repositorio hasta la iteración 5, inclumpliéndose nuevamente la planificación ajustada.

Tras este nuevo retraso, el proyecto entró en una fase de bloqueo. Entre el domingo 30 de noviembre y el miercoles 3 de diciembre no se produjo ningún avance significativo ni se realizó una nueva planificación de iteraciones, evidenciando una falta de reacción coordinada por parde del equipo ante la situación.

Ante esta situación, se solicitó una reunión con el profesor de laboratorio, en la que se analizaron los problemas de coordinacion, planificación e implicación que estaban afectando al desarrollo del proyecto.

### Medidas adoptadas
Tras la reunión con el profesor, el equipo realizó una reunión interna para coordinarse. Se acordó priorizar la subida al repositorio de las iteraciones que ya estaban completadas. De la misma manera, se realizó un nuevo reparto de las iteraciones restantes, de la 13 a la 18, estableciendo fecha limite para completarlas y subirlas al repositorio los dias 14 y 16 de diciembre respectivamente. 

Finalmente, el equipo consiguió completar y subir todas las iteraciones incluidas en el alcance final del proyecto antes de la fecha límite establecida, realizandose la subida de las últimas iteraciones el 16 de diciembre.

---

# 3. Discrepancia entre autoria de las iteraciones y su posterior subida al repositorio
En la planificación original del proyecto se estableció una asignacion de roles por fases:

* Especialistas en requisitos: encargados de las fases de requisitos y análisis.
* Programadores: encargados de las fases de diseño e implementación.
* Testers: encargados de la fase de pruebas.

Esta asignación se realizó en una fase temprana del proyecto, cuando todavía no se conocía con precisión el esfuerzo real asociado a cada fase.

Antes de comenzar la ejecucion de las iteraciones, el equipo detectó un desequilibrio significativo en la carga de trabajo entre los distintos roles. Las fases de requisitos, análisis y diseño concentraban la mayor parte del esfuerzo, mientras que las fases de implementación y pruebas suponían una carga significativamente menor.

Para corregir esta situación, y de forma previa al inicio del desarrollo, se decidió que cada integrante desarrollase las fases de requisitos, análisis y diseño al completo con el objetivo de equilibrar el esfuerzo.

No obstante, con el fin de mantener la coherencia con los roles definidos en la planificación original, la subida al repositorio se realizó por fases. De este modo, cada fase fue subida por la persona responsable de dicho rol, independientemente de quien hubiera desarrollado la iteración en su conjunto.

Como consecuencia de esta decisión, la autoría de los commits no coincide con la autoría funcional de la iteración. Esta discrepancia se encuentra documentada en las issues y la wiki del proyecto, donde se identifica al responsable principal de cada iteración, garantizando la trazabilidad del trabajo realizado.

**Responsables de las iteraciones:**

| Iteración | Responsable |
|----------|-----------|
| Iteración 1 | Imane El Harradji Aoury |
| Iteración 2 | Chorouk Chemmari |
| Iteración 3 | Adrián Díaz-Plaza Remesal |
| Iteración 4 | Víctor Cerrillo Arévalo |
| Iteración 5 | Arturo González Rojas |
| Iteración 6 | Sergey Ghukasyan Poghosyan |
| Iteración 7 | Sergey Ghukasyan Poghosyan |
| Iteración 8 | Arturo González Rojas |
| Iteración 9 | Imane El Harradji Aoury |
| Iteración 10 | Chorouk Chemmari |
| Iteración 11 | Adrián Díaz-Plaza Remesal |
| Iteración 12 | Víctor Cerrillo Arévalo |
| Iteración 13 | Adrián Díaz-Plaza Remesal |
| Iteración 14  | Chorouk Chemmari |
| Iteración 15 | Sergey Ghukasyan Poghosyan |
| Iteración 16 | Víctor Cerrillo Arévalo |
| Iteración 17 | Imane El Harradji Aoury |
| Iteración 18 | Arturo González Rojas |


---

# 4. Fechas límite, reuniones y trabajo en fines de semana
En la planificacion original del proyecto se estableció que no se realizaría trabajo durante fines de semana ni dias festivos.
No obstante, mas adelante de definió el domingo como fecha límite de entrega de las iteraciones, entendida como un hito de control y cierre, y no como un dia destinado al desarrollo habitual. Es decir, el trabajo técnico debía realizarse durante la semana, mientras que el domingo se utilizaba como punto de verificación del estado de las iteraciones y, en su caso, para su subida al repositorio. 

Respecto a las reuniones, debido a los retrasos acumulados, problemas de coordinación del grupo e incompatibilidad de horarios durante la semana, fue necesario realizar algunas reuniones el domingo. Estas reuniones no estaban orientadas a desarrollar iteraciones, sino a coordinar y a fijar objetivos para la siguiente semana.

---
# 5. Incidencia integración final en la rama main (merges)
El dia 19 de diciembre, dia de entrega del proyecto, se detectó una incidencia relacionada con la fusion de la rama correspondiente a la aplicacion cliente en la rama `main`. Debido a un merge accidental previo en esa rama y su posterior revert, la integración automática mediante el merge no reflejaba correctamente el estado completo de dicha rama. 

Con el objetivo de garantizar la coherencia del repositorio y asegurar que el estado final del proyecto y su correspondiente release coincidiera con la versión válida del cliente, se decidió realizar una **integración manual controlada** en la rama `main`. 

Esta decisión permitió garantizar una entrega estable dentro del plazo establecido, manteniendo la trazabilidad de la decisión en su correspondiente issue. 

Tras esta integración se verificó manualmnete la estructura y el contenido del repositorio para confirmar que el estado final correspondía con la entrega definitiva del proyecto.