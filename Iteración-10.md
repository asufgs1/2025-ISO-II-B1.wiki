# **ITERACIÓN 10 – CDU18: GESTIÓN DE USUARIOS (ALTA, BAJA, MODIFICACIÓN)**

## 📌 **¿Qué se ha realizado en la Iteración 10?**

El **Requisito Funcional 18 (RF18)** ha sido mapeado al **Caso de Uso 18 (CDU18)**, definido en la **Iteración 10**. Este Caso de Uso corresponde a la **Gestión de Usuarios (Alta, Baja, Modificación)** y se implementa únicamente en el **Servidor**, ya que es una funcionalidad administrativa gestionada por el **Personal Bibliotecario**.

**RF18:** El sistema debe permitir el alta, baja y modificación de usuarios de la biblioteca.

Esta iteración forma parte de la **Fase de Construcción** y se centra en desarrollar un caso de uso esencial para la administración del sistema de biblioteca, permitiendo gestionar los registros de usuarios.

---

## 📑 **Índice**

1. [Requisitos](#requisitos)
2. [Análisis](#análisis)
3. [Diseño](#diseño)
4. [Implementación](#implementación)
5. [Pruebas](#pruebas)

---

## **Requisitos**

**👤 Realizado por:**  Chorouk  
Esta fase incluye el desarrollo de las siguientes tareas en el archivo `.vpp`:

### **Análisis Textual del Caso de Uso**

El análisis textual describe los flujos principales y alternativos del caso de uso **CDU18 – Gestión de Usuarios**. Este análisis se enfoca en el lado del servidor, ya que la gestión de usuarios es responsabilidad del Personal Bibliotecario.

<img width="1850" height="546" alt="image" src="https://github.com/user-attachments/assets/991dc7bc-44f8-4f99-bb30-8d23e41b5007" />


---

## **Análisis**

**👤 Realizado por:** Chorouk  
Esta fase incluye el desarrollo de las siguientes tareas en los archivos `.vpp` del servidor:

### **Vista Estática - Diagrama de Clases de Análisis**

#### **Aplicación Servidor:**
<img width="781" height="576" alt="image" src="https://github.com/user-attachments/assets/10268d5c-2faf-4674-af71-9522f503dc4e" />

---

## **Diseño**

**👤 Realizado por:** chorouk
Esta fase incluye el desarrollo de las siguientes tareas en los archivos `.vpp` del servidor:

### **Vista Estática - Diagrama de Clases de Diseño**

#### **Aplicación Servidor:**

<img width="823" height="552" alt="image" src="https://github.com/user-attachments/assets/c20e5687-9e54-42b2-860f-1c28517551e0" />


---

### **Vista Dinámica - Diagrama de Secuencia de Diseño**

#### **Aplicación Servidor:**

![Sequence Diagram10](https://github.com/user-attachments/assets/fca5a603-9595-43ae-b578-8c06a4843576)


---

## **Implementación**

**👤 Realizado por:**  Victor  
En esta fase se generaron los métodos y clases de los diagramas en Eclipse aplicando **Ingeniería Directa (Forward Engineering)**.

### **Diagrama de Clases de Implementación**

#### **Aplicación Servidor:**

<img width="460" height="544" alt="image" src="https://github.com/user-attachments/assets/10b0dec1-179c-42ac-9c63-36e9fb53b752" />


---

### **Código Generado**

El código está disponible en la siguiente rama:

**📂 Aplicación Servidor:**  
- **Rama:** [`ServidorComponente08`](https://github.com/asufgs1/2025-ISO-II-B1/tree/ServidorComponente08/src/Servidor/Componente08)


---

## **Pruebas**

**👤 Realizado por:** Adrián 
En esta fase se probó el código implementado utilizando pruebas unitarias con **JUnit** y pruebas de integración con **Spring Boot Test**.

### **✅ Resultados de las Pruebas**

#### **Aplicación Servidor:**

Todas las pruebas se ejecutaron con éxito:

<img width="480" height="426" alt="image" src="https://github.com/user-attachments/assets/aa22c3a0-31cf-4d0f-b745-4310e707432e" />


---

## **📊 Resumen de la Iteración 10**

| Fase | Responsables | Estado | Observaciones |
|-------|------------|--------|--------------|
| **Requisitos** |  Chorouk | ✅ Completado | Análisis textual del caso de uso |
| **Análisis** |  Chorouk | ✅ Completado | Diagramas de clases de análisis creados |
| **Diseño** | chorouk| ✅ Completado | Diagramas de clases y secuencia de diseño finalizados |
| **Implementación** | Victor | ✅ Completado | Ingeniería directa aplicada, código generado |
| **Pruebas** | Adrián| ✅ Completado | Todas las pruebas unitarias e integración pasadas |

**⏱️ Horas Totales:** 19 h  
**💰 Coste Total:** 850 €  
**📅 Duración:** 1 día y 3 horas  
**🔧 Tipo:** Servidor  
**🎯 RF Asociado:** RF18  

