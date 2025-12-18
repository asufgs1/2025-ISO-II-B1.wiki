# 🔄 Iteración 2 – Elaboración

## 📌 ¿Qué se ha realizado en la Iteración 2?

El Requisito Funcional 2 (RF02) ha sido mapeado al Caso de Uso 2 (CDU2), definido en **la Iteración 0**. Este Caso de Uso corresponde al grupo funcional **GF2 – Integración con sistemas de gestión académica y será implementado tanto en la Aplicación Cliente como en la Aplicación Servidor.

**RF02**: El sistema debe integrarse con los sistemas de gestión académica de alumnos y profesorado de la universidad.

Dado que esta iteración forma parte de la Fase de Elaboración, se centra en una funcionalidad esencial para la correcta interoperabilidad del sistema bibliotecario con los sistemas académicos institucionales.

---

## 📑 Índice

1. [Requisitos](#requisitos)
2. [Análisis](#análisis)
3. [Diseño](#diseño)
4. [Implementación](#implementación)
5. [Pruebas](#pruebas)

---

##  Requisitos

**👤Realizado por:** Chorouk

Esta fase incluye el desarrollo de las siguientes tareas en el archivo .vpp:

###  Análisis Textual del Caso de Uso

El análisis textual describe los flujos principales y alternativos del caso de uso CDU2 – Integración con sistemas de gestión académica. Este análisis es común para cliente y servidor e incluye la descripción de la obtención, validación y actualización de datos académicos procedentes de los sistemas universitarios.


<img width="1817" height="619" alt="image" src="https://github.com/user-attachments/assets/82c22e7c-bc5c-4da0-b781-8be0fa11cca6" />

---

##  Análisis

**👤 Realizado por:** Chorouk

Esta fase incluye el desarrollo de las siguientes tareas en los archivos .vpp del cliente y servidor:


###  Vista Estática - Diagrama de Clases de Análisis

####  Aplicación Cliente:
<img width="699" height="272" alt="image" src="https://github.com/user-attachments/assets/6d2392b5-f221-4191-9e8b-86158d7da76e" />

####  Aplicación Servidor:
<img width="694" height="287" alt="image" src="https://github.com/user-attachments/assets/e3848a3b-3a51-4f57-a153-75f2575c44c1" />

---

##  Diseño

**👤 Realizado por:** Chorouk

Esta fase incluye el desarrollo de las siguientes tareas en los archivos .vpp del cliente y servidor:

###  Vista Estática – Diagrama de Clases de Diseño

####  Aplicación Cliente:
<img width="1475" height="665" alt="image" src="https://github.com/user-attachments/assets/4ce1044f-4985-4fc5-a5fe-0dbf60bfef1e" />

####  Aplicación Servidor:
![Class Diagram1](https://github.com/user-attachments/assets/26fd91d3-bff5-4ef1-8ad0-5a531b8ad0a1)

---

###  Vista Dinámica – Diagrama de Secuencia de Diseño

####  Aplicación Cliente:
<img width="969" height="623" alt="image" src="https://github.com/user-attachments/assets/a6b142a1-aacf-4b67-8007-c97565844a94" />


####  Aplicación Servidor:
<img width="919" height="370" alt="image" src="https://github.com/user-attachments/assets/4a80b9df-3e2b-4a38-bdd5-9f2c95fc19cb" />


---


##  Implementación

**👤 Realizado por:** Victor 

En esta fase se generaron los métodos y clases definidos en los diagramas de diseño correspondientes al Grupo Funcional GF2 – Integración con sistemas de gestión académica, aplicando Ingeniería Directa (Forward Engineering) en el entorno de desarrollo Eclipse.


###  Diagrama de Clases de Implementación

####  Aplicación Cliente:
<img width="501" height="566" alt="image" src="https://github.com/user-attachments/assets/fc8ee73c-fb35-4882-9061-3b690b1d6d01" />

---

####  Aplicación Servidor:
<img width="418" height="400" alt="image" src="https://github.com/user-attachments/assets/2d0f0ce7-f62d-494f-842f-f43cab16df1e" />


###  Código Generado

El código está disponible en las siguientes ramas:

**Aplicación Cliente:**

- Rama: [`ClienteComponente02`](https://github.com/asufgs1/2025-ISO-II-B1/tree/ClienteComponente02/src/Cliente/Componente02)

**Aplicación Servidor:**

- Rama: [`ServidorComponente02`](https://github.com/asufgs1/2025-ISO-II-B1/tree/ServidorComponente02/src/Servidor/Componente02)


---

**👤 Realizado por:** Adrián 

En esta fase se probó el código implementado utilizando pruebas unitarias con JUnit.


### ✅ Resultados de las Pruebas

####  Aplicación Cliente:
Todas las pruebas se ejecutaron con éxito:

<img width="464" height="456" alt="image" src="https://github.com/user-attachments/assets/5b0f3764-120a-46e9-b154-f00837ae62eb" />

####  Aplicación Servidor:
Todas las pruebas se ejecutaron con éxito:

<img width="406" height="323" alt="image" src="https://github.com/user-attachments/assets/185f3a1d-8605-4c7e-88b9-71f0fe8df9c3" />

---

##📊 Resumen de la Iteración 2

| Fase | Responsables | Estado | Observaciones |
|-------|------------|--------|--------------|
|Requisitos | Chorouk | ✅ Completado | Análisis textual|
|Análisis |  Chorouk | ✅ Completado | Diagramas de clases de análisis creados|
|Diseño |  Chorouk | ✅ Completado | Diagramas de clases y secuencia de diseño finalizados|
|Implementación | Victor | ✅ Completado |Ingeniería directa aplicada, código generado|
|Pruebas | Adrián | ✅ Completado | Todas las pruebas unitarias pasadas|

**⏱️ Horas Totales:** 25 h

**💰 Coste Total:** 1150 €

**📅 Duración:** 1 día y 6 horas

