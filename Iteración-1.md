# 🔄 Iteración 1 – Elaboración

## 📌 ¿Qué se ha realizado en la Iteración 1?

El Requisito Funcional 1 (RF01) ha sido mapeado al Caso de Uso 1 (CDU1), definido en la **Iteración 0**. Este Caso de Uso corresponde al grupo funcional **GF1 – Inicio de sesión SSO** y será implementado tanto en la Aplicación Cliente como en la Aplicación Servidor.

**RF01:** El sistema debe permitir el inicio de sesión mediante el sistema de autenticación única (SSO) de la Universidad de Castilla-La Mancha.

Dado que esta iteración forma parte de la **Fase de Elaboración**, se centra en desarrollar uno de los casos de uso más críticos del sistema. La autenticación mediante SSO es esencial para el acceso seguro al sistema de gestión bibliotecaria.

---

## 📑 Índice

1. [Requisitos](#requisitos)
2. [Análisis](#análisis)
3. [Diseño](#diseño)
4. [Implementación](#implementación)
5. [Pruebas](#pruebas)

---

##  Requisitos

**👤 Realizado por:** Imane

Esta fase incluye el desarrollo de las siguientes tareas en el archivo `.vpp`:

###  Análisis Textual del Caso de Uso

El análisis textual describe los flujos principales y alternativos del caso de uso CDU1 - Inicio de sesión SSO. Este análisis es común para cliente y servidor.

<img width="913" height="176" alt="requi1" src="https://github.com/user-attachments/assets/dd8fce11-5250-410b-8b46-5a8e8bae7984" />

---

##  Análisis

**👤 Realizado por:** Imane 

Esta fase incluye el desarrollo de las siguientes tareas en los archivos `.vpp` del cliente y servidor:

###  Vista Estática - Diagrama de Clases de Análisis

####  Aplicación Cliente:

<img width="491" height="278" alt="casocliente" src="https://github.com/user-attachments/assets/ebc02092-0c1c-4f2a-97e5-623d7222fbb1" />

####  Aplicación Servidor:

<img width="530" height="257" alt="casoservidor" src="https://github.com/user-attachments/assets/2b1ea946-9e57-49b7-a008-02781defbc2f" />

---

##  Diseño

**👤 Realizado por:** Imane

Esta fase incluye el desarrollo de las siguientes tareas en los archivos `.vpp` del cliente y servidor:

###  Vista Estática - Diagrama de Clases de Diseño

####  Aplicación Cliente:
![Cliente-Clases](https://github.com/user-attachments/assets/27ee35b3-dc63-43cd-af09-ac6522bcb048)

####  Aplicación Servidor:
![ServidorClase](https://github.com/user-attachments/assets/75860c2e-99bf-4cc6-9dd1-a96ab9491639)

---

###  Vista Dinámica - Diagrama de Secuencia de Diseño

####  Aplicación Cliente:
![ClienteDiseno](https://github.com/user-attachments/assets/4ceb481c-11f7-41cd-90ee-cd252134d470)

####  Aplicación Servidor:
![ServidorDiseno](https://github.com/user-attachments/assets/14718071-c715-48e1-9157-c088bd8f61dc)

---

##  Implementación

**👤 Realizado por:** Victor y Sergey  
En esta fase se generaron los métodos y clases de los diagramas en Eclipse aplicando **Ingeniería Directa (Forward Engineering)**.

###  Diagrama de Clases de Implementación

####  Aplicación Cliente:
<img width="205" height="166" alt="clienteImpl1" src="https://github.com/user-attachments/assets/dd1e33d8-c426-40ca-8a26-24e9f36308f7" />

####  Aplicación Servidor:
<img width="194" height="115" alt="serverImpl1" src="https://github.com/user-attachments/assets/3b22d1af-502d-4e2c-835d-68cb49043d18" />

---

###  Código Generado

El código está disponible en las siguientes ramas:

** Aplicación Cliente:**
- Rama: [`ClienteComponente01`](https://github.com/asufgs1/2025-ISO-II-B1/tree/ClienteComponente01/src/Cliente/Componente01)

** Aplicación Servidor:**
- Rama: [`ServidorComponente01`](https://github.com/asufgs1/2025-ISO-II-B1/tree/ServidorComponente01/src/Servidor/Componente01)

---

##  Pruebas

**👤 Realizado por:** Adrián y Arturo 

En esta fase se probó el código implementado utilizando pruebas unitarias con **JUnit**.

### ✅ Resultados de las Pruebas

####  Aplicación Cliente:
Todas las pruebas se ejecutaron con éxito:

<img width="228" height="128" alt="ClienteTes1" src="https://github.com/user-attachments/assets/6861d7fd-61f1-4d79-bc11-26811ae638a0" />


####  Aplicación Servidor:
Todas las pruebas se ejecutaron con éxito:

<img width="185" height="97" alt="ServerTest1" src="https://github.com/user-attachments/assets/06e84f9c-e2e8-44d3-89a2-8d08c3effd18" />


---

## 📊 Resumen de la Iteración 1

| Fase | Responsables | Estado | Observaciones |
|-------|------------|--------|--------------|
| Requisitos | Imane | ✅ Completado | Análisis textual |
| Análisis | Imane | ✅ Completado | Diagramas de clases de análisis creados |
| Diseño | Imane | ✅ Completado | Diagramas de clases y secuencia de diseño finalizados |
| Implementación | Victor, Sergey | ✅ Completado | Ingeniería directa aplicada, código generado |
| Pruebas | Adrián, Arturo | ✅ Completado | Todas las pruebas unitarias pasadas |

**⏱️ Horas Totales:** 21 h  
**💰 Coste Total:** 970 €  
**📅 Duración:** 1 día y 3 horas


