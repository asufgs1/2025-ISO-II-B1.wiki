# 🔄 Iteración 18 – Elaboración

## 📌 ¿Qué se ha realizado en la Iteración 18?

El Requisito Funcional 23 (RF023) ha sido mapeado al Caso de Uso 23 (CDU23), definido en la **Iteración 0**. Este Caso de Uso corresponde al grupo funcional **GF3 – Configuración de Parámetros Generales** y será implementado tanto en la Aplicación Cliente como en la Aplicación Servidor.

**RF023:**  El sistema debe permitir la configuración de parámetros generales (políticas de préstamo, horarios, etc.)

Dado que esta iteración forma parte de la **Fase de Construcción**, se centra en desarrollar casos de uso que mejoran la gestión de la biblioteca y la experiencia de uso del usuario, en este caso, la posibilidad de el/los administradores de poder cambiar o configurar los parámetros generales de la aplicación de la biblioteca como los horarios de apertura y cierre, la política de prestamos, etc.

---

## 📑 Índice

1. [Requisitos](#requisitos)
2. [Análisis](#análisis)
3. [Diseño](#diseño)
4. [Implementación](#implementación)
5. [Pruebas](#pruebas)

---

##  Requisitos

**👤 Realizado por:** Arturo

Esta fase incluye el desarrollo de las siguientes tareas en el archivo `.vpp`:

###  Análisis Textual del Caso de Uso

El análisis textual describe los flujos principales y alternativos del caso de uso CDU23 - Configuración de parámetros generales. Este análisis es común para cliente y servidor.

<img width="1517" height="186" alt="Captura de pantalla 2025-12-18 115055" src="https://github.com/user-attachments/assets/2e92b83f-18ad-4dfe-8cf6-923a453979f0" />

---

##  Análisis

**👤 Realizado por:** Arturo

Esta fase incluye el desarrollo de las siguientes tareas en los archivos `.vpp` del cliente y servidor:

###  Vista Estática - Diagrama de Clases de Análisis

####  Aplicación Cliente:

<img width="748" height="318" alt="Captura de pantalla 2025-12-18 115205" src="https://github.com/user-attachments/assets/9ab0aaeb-8dc9-4e82-b73f-8155fc94f92c" />

####  Aplicación Servidor:

<img width="732" height="296" alt="Captura de pantalla 2025-12-18 115225" src="https://github.com/user-attachments/assets/2e546855-2d68-4fd7-a7cd-900c389b201a" />

---

##  Diseño

**👤 Realizado por:** Arturo

Esta fase incluye el desarrollo de las siguientes tareas en los archivos `.vpp` del cliente y servidor:

###  Vista Estática - Diagrama de Clases de Diseño

####  Aplicación Cliente:
<img width="1262" height="357" alt="Captura de pantalla 2025-12-18 115452" src="https://github.com/user-attachments/assets/1e60b38d-3c4e-420f-8b01-8a4e502ffa3d" />

####  Aplicación Servidor:
<img width="1277" height="467" alt="Captura de pantalla 2025-12-18 115809" src="https://github.com/user-attachments/assets/52cdcecd-5458-442a-aa65-d948629aff89" />

---

###  Vista Dinámica - Diagrama de Secuencia de Diseño

####  Aplicación Cliente:
<img width="1221" height="672" alt="Captura de pantalla 2025-12-18 115548" src="https://github.com/user-attachments/assets/816840c1-1f3b-4c00-890d-094d40bb7663" />

####  Aplicación Servidor:
<img width="1412" height="658" alt="Captura de pantalla 2025-12-18 115703" src="https://github.com/user-attachments/assets/757f4554-6011-4639-b66c-a13dba753d71" />

---

##  Implementación

**👤 Realizado por:** Victor y Sergey

En esta fase se generaron los métodos y clases de los diagramas en Eclipse aplicando **Ingeniería Directa (Forward Engineering)**.

###  Diagrama de Clases de Implementación

####  Aplicación Cliente:
<img width="422" height="428" alt="Captura de pantalla 2025-12-18 120727" src="https://github.com/user-attachments/assets/d5eccd3c-08e4-4492-8e1c-c047622ca53a" />

####  Aplicación Servidor:
<img width="370" height="386" alt="Captura de pantalla 2025-12-18 120924" src="https://github.com/user-attachments/assets/44356800-d87e-444b-a4e4-4823d22adeb9" />

---

###  Código Generado

El código está disponible en las siguientes ramas:

** Aplicación Cliente:**
- Rama: [`ClienteComponente09`](https://github.com/asufgs1/2025-ISO-II-B1/tree/ClienteComponente09/src/Cliente/Componente09)

** Aplicación Servidor:**
- Rama: [`ServidorComponente12`](https://github.com/asufgs1/2025-ISO-II-B1/tree/ServidorComponente12/src/Servidor/Componente12)

---

##  Pruebas

**👤 Realizado por:** Adrián

En esta fase se probó el código implementado utilizando pruebas unitarias con **JUnit**.

### ✅ Resultados de las Pruebas

####  Aplicación Cliente:
Todas las pruebas se ejecutaron con éxito:

<img width="403" height="361" alt="Captura de pantalla 2025-12-18 120748" src="https://github.com/user-attachments/assets/f4473540-fafe-46f3-99c3-dae204b46abc" />

####  Aplicación Servidor:
Todas las pruebas se ejecutaron con éxito:

<img width="347" height="282" alt="Captura de pantalla 2025-12-18 120942" src="https://github.com/user-attachments/assets/87edf2f4-a3b9-4f81-bd0f-761dcb72df68" />

---

## 📊 Resumen de la Iteración 1

| Fase | Responsables | Estado | Observaciones |
|-------|------------|--------|--------------|
| Requisitos | Arturo | ✅ Completado | Análisis textual |
| Análisis | Arturo | ✅ Completado | Diagramas de clases de análisis creados |
| Diseño | Arturo | ✅ Completado | Diagramas de clases y secuencia de diseño finalizados |
| Implementación | Victor y Sergey| ✅ Completado | Ingeniería directa aplicada, código generado |
| Pruebas | Adrián | ✅ Completado | Todas las pruebas unitarias pasadas |

**⏱️ Horas Totales:** 12 h  
**💰 Coste Total:** 530 €  
**📅 Duración:** 7 horas