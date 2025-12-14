# 🚀 Iteration 0 – Fase de Incepción

## 1. Introducción

La **Fase de Inicio (Iteration 0)** tiene como objetivo establecer las bases del proyecto antes de comenzar el desarrollo del sistema.

Durante esta iteración se define el alcance del proyecto, se identifican los requisitos funcionales y no funcionales, se establecen los casos de uso, se priorizan y se realiza una estimación inicial del esfuerzo, coste y duración del proyecto.

**En esta fase no se desarrolla software**, sino que se reduce la incertidumbre y se asegura una comprensión común del sistema a desarrollar.

---

## 2. Visión General del Proyecto

El proyecto consiste en el desarrollo de un **sistema integral de gestión bibliotecaria** para la Universidad de Castilla-La Mancha (UCLM).

El sistema seguirá una **arquitectura distribuida cliente-servidor** y permitirá a los distintos tipos de usuarios (estudiantes, docentes, investigadores, personal bibliotecario y administradores) acceder y gestionar recursos bibliográficos, recursos electrónicos, préstamos, reservas, estadísticas e informes.

El desarrollo del sistema se llevará a cabo siguiendo el **Proceso Unificado de Desarrollo (PUD)**, aplicando un enfoque iterativo e incremental.

---

## 3. Objetivos de la Iteración 0

Los principales objetivos de esta iteración son:

- Identificar los tipos de usuarios del sistema
- Identificar y documentar los requisitos funcionales y no funcionales
- Definir y priorizar los casos de uso
- Establecer una planificación inicial del proyecto
- Estimar el esfuerzo, coste y duración del proyecto
- Definir la estructura de iteraciones y fases del desarrollo

---

## 4. Identificación de Usuarios

Se han identificado los siguientes tipos de usuarios del sistema:

1. **Estudiantes**
2. **Docentes e Investigadores**
3. **Personal Bibliotecario**
4. **Administradores del Sistema**

Cada tipo de usuario interactúa con el sistema con distintos permisos y responsabilidades, lo que influye directamente en los requisitos y casos de uso asociados.

---

## 5. Requisitos Funcionales

Durante esta iteración se han identificado los requisitos funcionales que definen el comportamiento del sistema.

### Tabla de Requisitos Funcionales

| RF | Descripción |
|----|------------|
| RF01 | Inicio de sesión mediante SSO de la UCLM |
| RF02 | Integración con sistemas de gestión académica |
| RF03 | Gestión de roles y permisos |
| RF04 | Búsqueda y consulta del catálogo bibliográfico |
| RF05 | Búsqueda filtrada por asignatura, autor, título, tema o tipo de material |
| RF06 | Reserva y renovación de préstamos |
| RF07 | Acceso a recursos electrónicos |
| RF08 | Historial de préstamos |
| RF09 | Solicitud de adquisición de materiales |
| RF10 | Notificaciones automáticas |
| RF11 | Gestión de uso y reserva de espacios físicos |
| RF12 | Gestión de préstamo de equipos |
| RF13 | Creación y gestión de grupos de estudio |
| RF14 | Gestión de bibliografía recomendada |
| RF15 | Gestión de suscripciones y recursos de investigación |
| RF16 | Consulta de estadísticas de uso |
| RF17 | Generación de informes bibliométricos |
| RF18 | Alta, baja y modificación de usuarios |
| RF19 | Alta, baja y modificación de registros bibliográficos |
| RF20 | Gestión de préstamos, devoluciones, reservas y renovaciones |
| RF21 | Control e inventario de materiales |
| RF22 | Generación de informes operativos |
| RF23 | Configuración de parámetros generales |
| RF24 | Auditoría de actividades |
| RF25 | Generación de estadísticas globales |
| RF26 | Integración con otros sistemas universitarios |
| RF27 | Gestión de actualizaciones |

En total se han identificado **27 requisitos funcionales (RF01–RF27)**.

---

## 6. Requisitos No Funcionales

Además de los requisitos funcionales, se han definido requisitos no funcionales para garantizar la calidad del sistema:

- **Seguridad:** control de accesos, autenticación y cumplimiento del RGPD
- **Fiabilidad y disponibilidad:** tolerancia a fallos y copias de seguridad
- **Usabilidad:** interfaz intuitiva y accesible
- **Compatibilidad:** funcionamiento en múltiples plataformas y dispositivos
- **Escalabilidad y rendimiento:** soporte de múltiples usuarios concurrentes

---

## 7. Mapeo de Requisitos a Casos de Uso

Cada requisito funcional ha sido mapeado a un único caso de uso siguiendo una relación **1 RF : 1 CdU**.

### Tabla de Mapeo RF → CdU con Prioridades

| RF | CdU | Prioridad | Tipo |
|----|-----|----------|------|
| RF01 | CDU1 | 1 | Ambos |
| RF02 | CDU2 | 1 | Ambos |
| RF03 | CDU3 | 1 | Servidor |
| RF04 | CDU4 | 1 | Cliente |
| RF05 | CDU5 | 1 | Cliente |
| RF06 | CDU6 | 1 | Cliente |
| RF07 | CDU7 | 2 | Cliente |
| RF08 | CDU8 | 2 | Cliente |
| RF09 | CDU9 | 4 | Servidor |
| RF10 | CDU10 | 2 | Cliente |
| RF11 | CDU11 | 4 | Servidor |
| RF12 | CDU12 | 4 | Servidor |
| RF13 | CDU13 | 4 | Cliente |
| RF14 | CDU14 | 3 | Servidor |
| RF15 | CDU15 | 4 | Servidor |
| RF16 | CDU16 | 3 | Servidor |
| RF17 | CDU17 | 4 | Servidor |
| RF18 | CDU18 | 2 | Servidor |
| RF19 | CDU19 | 2 | Servidor |
| RF20 | CDU20 | 2 | Servidor |
| RF21 | CDU21 | 2 | Servidor |
| RF22 | CDU22 | 4 | Servidor |
| RF23 | CDU23 | 3 | Ambos |
| RF24 | CDU24 | 2 | Servidor |
| RF25 | CDU25 | 4 | Servidor |
| RF26 | CDU26 | 2 | Servidor |
| RF27 | CDU27 | 4 | Servidor |

### Criterios de Priorización

- **Prioridad 1:** Casos críticos para el funcionamiento básico del sistema
- **Prioridad 2:** Casos necesarios para el funcionamiento completo del sistema
- **Prioridad 3:** Casos importantes pero no esenciales
- **Prioridad 4:** Casos opcionales o de mejora

---

## 8. Diagramas de Casos de Uso

A continuación se muestran los diagramas de casos de uso del sistema:

### Diagrama General del Sistema
![cliente](https://github.com/user-attachments/assets/dfb1a2f2-3b5a-4a99-9471-3fd50336cb6b)
![servidor](https://github.com/user-attachments/assets/1233e8e2-f2e7-4b0c-b424-96fd27869b00)



---

## 9. Estimación de Esfuerzo (RADIP)

### Tabla Completa de Estimación por Caso de Uso

| CdU | Req | Análisis | Diseño | Implementación | Pruebas | Tipo |
|-----|-----|---------|--------|----------------|---------|------|
| CDU1 | 3 | 4 | 5 | 6 | 3 | Ambos |
| CDU2 | 3 | 5 | 6 | 7 | 4 | Ambos |
| CDU3 | 2 | 3 | 5 | 5 | 3 | Servidor |
| CDU4 | 2 | 4 | 4 | 6 | 3 | Cliente |
| CDU5 | 1 | 2 | 3 | 5 | 2 | Cliente |
| CDU6 | 2 | 3 | 5 | 5 | 3 | Cliente |
| CDU7 | 2 | 4 | 5 | 6 | 3 | Cliente |
| CDU8 | 1 | 3 | 3 | 4 | 2 | Cliente |
| CDU9 | 1 | 2 | 2 | 3 | 2 | Servidor |
| CDU10 | 1 | 2 | 3 | 5 | 2 | Cliente |
| CDU11 | 1 | 2 | 2 | 4 | 1 | Servidor |
| CDU12 | 1 | 2 | 4 | 4 | 2 | Servidor |
| CDU13 | 1 | 1 | 2 | 3 | 1 | Cliente |
| CDU14 | 2 | 3 | 3 | 4 | 3 | Servidor |
| CDU15 | 1 | 2 | 2 | 3 | 2 | Servidor |
| CDU16 | 1 | 3 | 3 | 4 | 2 | Servidor |
| CDU17 | 1 | 2 | 3 | 3 | 1 | Servidor |
| CDU18 | 2 | 3 | 5 | 6 | 3 | Servidor |
| CDU19 | 2 | 3 | 4 | 5 | 2 | Servidor |
| CDU20 | 2 | 3 | 4 | 5 | 2 | Servidor |
| CDU21 | 1 | 2 | 3 | 4 | 2 | Servidor |
| CDU22 | 1 | 1 | 2 | 3 | 1 | Servidor |
| CDU23 | 1 | 2 | 3 | 4 | 2 | Ambos |
| CDU24 | 2 | 3 | 4 | 5 | 3 | Servidor |
| CDU25 | 1 | 1 | 2 | 3 | 1 | Servidor |
| CDU26 | 2 | 3 | 5 | 6 | 3 | Servidor |
| CDU27 | 1 | 1 | 2 | 3 | 1 | Servidor |

### Estimación de la Iteración 0

<img width="415" height="167" alt="ite0" src="https://github.com/user-attachments/assets/102b934b-3ecc-48df-b402-0d036fb46f67" />


**Resumen de Iteration 0:**
- **Horas totales:** 18 h
- **Coste total:** 1.000 €
- **Duración estimada:** 2 días y 2 horas


---

## 10. Grupos Funcionales

Se han definido los siguientes grupos funcionales para coordinar el desarrollo cliente-servidor:

| Grupo Funcional | Casos de Uso Cliente | Casos de Uso Servidor | RF Asociados |
|----------------|---------------------|----------------------|-------------|
| GF1 – Inicio de sesión SSO | CDU1C | CDU1S | RF01 |
| GF2 – Integración con sistemas de gestión | CDU2C | CDU2S | RF02 |
| GF3 – Configuración de parámetros generales | CDU23C | CDU23S | RF23 |

---

## 11. Planificación General del Proyecto

El proyecto se organiza en las siguientes fases:

<img width="409" height="74" alt="fases" src="https://github.com/user-attachments/assets/3382baba-1711-4f91-b74b-23d81d83b205" />


**Total del proyecto:**
- **Coste total:** 21.020 €
- **Horas totales:** 325 h
- **Duración total:** 43 días laborables

---

## 12. Calendario del Proyecto

El calendario detallado del proyecto se puede ver a continuación:

<img width="416" height="213" alt="Calendario" src="https://github.com/user-attachments/assets/ff33362b-0d64-499d-b046-6836a1f1ed25" />

**Fechas clave:**
- **Inicio:** 10 de noviembre de 2025
- **Fin de Elaboración:** 28 de noviembre de 2025
- **Fin de Construcción:** 26 de diciembre de 2025
- **Entrega final:** 19 de enero de 2026

---

## 13. Conclusión

Al finalizar la Iteración 0 se dispone de una visión clara del sistema a desarrollar, con los requisitos definidos, los casos de uso priorizados y una planificación inicial del proyecto.

Esta información permite iniciar la **Fase de Elaboración** con una base sólida, reduciendo riesgos y asegurando una evolución controlada del sistema.