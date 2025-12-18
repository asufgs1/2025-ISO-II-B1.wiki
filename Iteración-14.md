# 🔄 ITERACIÓN 14 – Elaboración
## 📌 ¿Qué se ha realizado en la Iteración 14?
El Requisito Funcional 24 (RF24) ha sido mapeado al Caso de Uso 24 (CDU24), definido en la Iteración 14. Este Caso de Uso corresponde a la Auditoría de Actividades y se implementa únicamente en el Servidor, ya que es una funcionalidad de monitoreo y registro de seguridad gestionada principalmente por Administradores del Sistema.

**RF24:** El sistema debe permitir la auditoría de actividades.

Esta iteración forma parte de la Fase de Construcción y se centra en desarrollar un caso de uso crítico para la seguridad y trazabilidad del sistema, permitiendo registrar y consultar todas las actividades realizadas por los usuarios.

---

## 📑 Índice

1. [Requisitos](#requisitos)
2. [Análisis](#análisis)
3. [Diseño](#diseño)
4. [Implementación](#implementación)
5. [Pruebas](#pruebas)

---

##  Requisitos

**👤 Realizado por:** Chorouk

Esta fase incluye el desarrollo de las siguientes tareas en el archivo `.vpp`:

###  Análisis Textual del Caso de Uso

El análisis textual describe los flujos principales y alternativos del caso de uso CDU24 – Auditoría de Actividades. Este análisis se enfoca en el lado del servidor, ya que la auditoría es responsabilidad del Administrador del Sistema.

<img width="1830" height="487" alt="image" src="https://github.com/user-attachments/assets/8702d22d-a5bb-4109-b978-0b17e28ed9d2" />


---

##  Análisis

**👤 Realizado por:** Chorouk

Esta fase incluye el desarrollo de las siguientes tareas en los archivos `.vpp` del servidor:

###  Vista Estática - Diagrama de Clases de Análisis

####  Aplicación Servidor:

<img width="772" height="464" alt="image" src="https://github.com/user-attachments/assets/bd0dd2c3-693c-426d-85bd-b5fca5801719" />

---

##  Diseño

**👤 Realizado por:** chorouk
Esta fase incluye el desarrollo de las siguientes tareas en los archivos .vpp del servidor:

###  Vista Estática - Diagrama de Clases de Diseño

####  Aplicación Servidor:
![Componente08-servidor-clases](https://github.com/user-attachments/assets/0a43d534-53de-41bc-8c28-e5aea8cbad69)


---
###  Vista Dinámica - Diagrama de Secuencia de Diseño

####  Aplicación Servidor:

![Componente08-servidor-diseño](https://github.com/user-attachments/assets/46b4488c-7c5a-4857-aebe-0e34b3daee16)


---

##  Implementación

**👤 Realizado por:** Victor 

En esta fase se generaron los métodos y clases de los diagramas en Eclipse aplicando Ingeniería Directa (Forward Engineering).

###  Diagrama de Clases de Implementación

####  Aplicación Servidor:
<img width="381" height="406" alt="image" src="https://github.com/user-attachments/assets/d0a6d362-c550-499a-bdfe-6606aa417ea5" />



---


###  Código Generado

El código está disponible en la siguiente rama:

** Aplicación Servidor:**

- **Rama:** [`ServidorComponente08`](https://github.com/asufgs1/2025-ISO-II-B1/tree/ServidorComponente08/src/Servidor/Componente08)


---

##  Pruebas

**👤 Realizado por:** Adrián  

En esta fase se probó el código implementado utilizando pruebas unitarias con JUnit, pruebas de integración y pruebas del aspecto AOP.

### ✅ Resultados de las Pruebas

####  Aplicación Servidor:

<img width="423" height="315" alt="image" src="https://github.com/user-attachments/assets/6624a8aa-4ee0-4cb6-8ffc-791668f2e121" />


---


## 📊 Resumen de la Iteración 14

|Fase | Responsables | Estado | Observaciones|
|-------|------------|--------|--------------|
|Requisitos |  Chorouk | ✅ Completado | Análisis textual del caso de uso|
|Análisis |  Chorouk | ✅ Completado | Diagramas de clases de análisis creados|
|Diseño | Chorouk | ✅ Completado | Diagramas de clases y |secuencia de diseño finalizados|
|Implementación |  Victor | ✅ Completado | Ingeniería directa aplicada, código con AOP|
|Pruebas | Adrián | ✅ Completado | Todas las pruebas unitarias e integración pasadas|


**⏱️ Horas Totales:** 17 h

**💰 Coste Total:** 760 €

**📅 Duración:** 1 día y 2 horas
