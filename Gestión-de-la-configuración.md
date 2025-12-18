La gestión de la configuración en ingeniería de software tiene como objetivo **controlar, identificar y mantener la coherencia de los elementos del sistema a lo largo de su ciclo de vida**.  
Permite asegurar la trazabilidad de los cambios, el control de versiones y la correcta integración de los distintos componentes del proyecto.

En esta sección se describe el **Plan de Gestión de la Configuración** aplicado al **Sistema Integral de Gestión Bibliotecaria de la UCLM**.

---

## 🎯 Objetivo y Alcance

### Propósito del plan
El objetivo de este plan es llevar un seguimiento de las versiones obtenidas durante el desarrollo del software, así como definir las responsabilidades, limitaciones y reglas aplicables a la gestión de la configuración.

El alcance del plan coincide con el del proyecto: **el desarrollo del software solicitado por el cliente**.

### Elementos de configuración
Los elementos de configuración corresponden a los **componentes software desarrollados**.  
Cada componente debe reflejar de forma coherente el software implementado en cada iteración del proyecto.

---

## 📌 Limitaciones y Suposiciones

Durante la planificación y ejecución del proyecto se han considerado las siguientes limitaciones y supuestos:

- No se trabaja sábados ni domingos.
- Fecha máxima de entrega del proyecto: **19 de enero de 2026**.
- El equipo está compuesto por **6 recursos humanos**, con distintos costes.
- Jornada laboral establecida de **8 horas**.
- Cualquier suposición tomada durante la planificación del **PUD** puede afectar a la ejecución del plan.

---

## 🏗️ Organización del Plan

### Autoridad
El coordinador del proyecto actúa como la **máxima autoridad** en la gestión de la configuración.  
Su responsabilidad es verificar que las actividades asociadas se planifican y ejecutan correctamente.

### Responsabilidades
Todos los miembros del equipo se comprometen al cumplimiento del plan de gestión de la configuración dentro de sus áreas asignadas durante el desarrollo del software.

### Agenda
La agenda del plan debe coincidir con la planificación definida en el **PUD**.  
Las fechas indicadas se consideran estimaciones sujetas a ajustes.

---

## 🔢 Gestión de Versiones

### Estrategia de versionado
Se adopta el modelo de **Semantic Versioning**, supervisado por los responsables y el coordinador del proyecto.

### Construcción del sistema
Ambos sistemas ejecutables (**cliente** y **servidor**) parten de la versión inicial **V0.0.0**.

Por cada componente desarrollado en cada sistema:
- se incrementa el número **minor** siguiendo Semantic Versioning.

De este modo:
- El sistema **cliente**, compuesto por 9 componentes, alcanza la versión **V0.9.0**.
- El sistema **servidor**, compuesto por 19 componentes, alcanza la versión **V0.19.0**.

En caso de detectar errores tras el desarrollo de un componente:
- se desarrolla un **hotfix**,
- se incrementa el número **patch**,
- sin modificar los valores **minor** ni **major**.

---

## 🌿 Estrategia de Ramificación

### Modelo adoptado
Se ha decidido utilizar el modelo de ramificación **GitFlow**, ampliamente empleado en la comunidad GitHub.

Este modelo se basa en:
- una rama principal `main`,
- ramas de desarrollo separadas para **cliente** y **servidor**,
- ramas de características para tareas específicas.

### Flujo de trabajo
1. Las ramas de características se desarrollan de forma independiente.
2. Una vez finalizadas, se integran en la rama de desarrollo correspondiente.
3. Posteriormente, el contenido se transfiere a la rama de **Lanzamiento**, donde se realizan las pruebas.
4. Si el resultado es satisfactorio, el código se integra en `main`.

En caso de errores en `main`:
- se crea una rama **Hotfix**,
- se elabora un informe de cambios con prioridad 1,
- el código vuelve a desarrollo para su corrección.

### Rama de documentación
Existe una rama adicional denominada **Documentación**, que funciona en paralelo al desarrollo del sistema.  
Su finalidad es almacenar toda la documentación del proyecto, que posteriormente se publica en una carpeta `doc` dentro de la rama `main`.

### Estructura de ramas
- 1 rama `main`
- 2 ramas `DesarrolloPrincipal`
- 1 rama `Hotfix`
- 1 rama de `Lanzamiento`
- N ramas de `DesarrolloCaracterísticas`
- 1 rama de `Documentación`

---

## 🔄 Gestión de Peticiones de Cambio

Cualquier miembro del equipo puede proponer cambios durante el desarrollo.

Si una petición afecta a requisitos o funcionalidades críticas:
- será revisada por el coordinador,
- y aprobada por el equipo de desarrollo si se considera viable.

Todas las solicitudes de cambio se documentan para garantizar la **trazabilidad** del proyecto.

---

## 🚀 Gestión de Liberaciones y Entregas

Una vez finalizada la fase de transición y preparados ambos sistemas para el despliegue, se realiza el **lanzamiento oficial**.

Siguiendo Semantic Versioning:
- se incrementa el número **major**,
- fijando la versión final de ambos sistemas en **V1.0.0**.

### Planificación de liberaciones
El proyecto está planificado para finalizar el **19/01/2026**.

La fase de transición comienza el **02/01/2025**, con las siguientes versiones previas:

- **Versión Alpha:** del **02/01/2025** al **10/01/2025**
- **Versión Beta:** del **11/01/2025** al **17/01/2026**

Tras las pruebas y correcciones realizadas en ambas versiones, se ejecuta el lanzamiento oficial el **19/01/2026**.
