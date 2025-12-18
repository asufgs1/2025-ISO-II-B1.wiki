# 🎫 Problema 2: Sistema de Tarifas Aéreas

## 📋 Enunciado

Se requiere implementar y probar un sistema de cálculo de tarifas aéreas que aplica diferentes descuentos según las características del pasajero y las condiciones del vuelo. El sistema debe evaluar múltiples criterios como edad, ingresos, tipo de clase, destino y situación personal para asignar la tarifa más apropiada.

### 🎯 Tarifas disponibles:
* **Pajarillo (10%)** : Menores de 18 años con al menos 6 vuelos anuales
* **Gorrión (15%)** : Personas entre 18-25 años, estudiantes, clase turista
* **Viaja ahora que puedes (5%)** : Jóvenes 18-25 años que viven con padres, ≥3 vuelos, clase turista
* **Atreviéndose a saltar del Nido (25%)** : Jóvenes 18-25 años que no viven con padres
* **Conoce Europa (15%)** 🇪🇺 / **con peques (10%)** : >25 años, ingresos 20k-35k, ≥6 vuelos, turista, destino Europa
* **Conoce el Mundo (20%)**  / **con peques (10%)** : >25 años, ingresos >35k, ≥6 vuelos, business, destino Asia/América

---

## 1️⃣ Pseudocódigo del Método Principal
```java
public class TarifaAerea {
    public static String calcularTarifa(
        int edad, int vuelosAnuales, boolean estudiante, boolean viveConPadres,
        String clase, String destino, double ingresos, boolean conNinos)
    {
        String tarifa = "Sin tarifa";
        
        // Regla 1: Pajarillo
        if (edad < 18 && vuelosAnuales >= 6) {
            tarifa = "Pajarillo (10%)";
        }
        // Regla 2: Gorrión
        else if (edad >= 18 && edad <= 25 && estudiante &&
                 clase.equalsIgnoreCase("turista")) {
            tarifa = "Gorrión (15%)";
        }
        // Regla 3: Viaja ahora / Saltar del Nido
        else if (edad >= 18 && edad <= 25 && !estudiante) {
            if (viveConPadres && vuelosAnuales >= 3 && 
                clase.equalsIgnoreCase("turista")) {
                tarifa = "Viaja ahora que puedes (5%)";
            }
            else if (!viveConPadres) {
                tarifa = "Atreviéndose a saltar del Nido (25%)";
            }
        }
        // Regla 4: Conoce Europa
        else if (edad > 25 && ingresos > 20000 && ingresos < 35000 &&
                 vuelosAnuales >= 6 && clase.equalsIgnoreCase("turista") &&
                 destino.equalsIgnoreCase("Europa")) {
            if (conNinos) {
                tarifa = "Conoce Europa con tus peques (10%)";
            } else {
                tarifa = "Conoce Europa (15%)";
            }
        }
        // Regla 5: Conoce el Mundo
        else if (edad > 25 && ingresos > 35000 && vuelosAnuales >= 6 &&
                 clase.equalsIgnoreCase("business") &&
                 (destino.equalsIgnoreCase("Asia") || 
                  destino.equalsIgnoreCase("America"))) {
            if (conNinos) {
                tarifa = "Conoce el Mundo con tus peques (10%)";
            } else {
                tarifa = "Conoce el Mundo (20%)";
            }
        }
        return tarifa;
    }
}
```

---

## 2️⃣ Unidades de Prueba Identificadas

### 🔵 Unidad de prueba 1 — Tarifa "Pajarillo" 
**Condición principal:**
* edad < 18
* vuelos ≥ 6

### 🔵 Unidad de prueba 2 — Tarifa "Gorrión" 
**Condiciones:**
* 18 ≤ edad ≤ 25
* estudiante = true
* clase = "turista"

### 🔵 Unidad de prueba 3 — Tarifa "Viaja ahora" / "Saltar del Nido" 
**Condiciones comunes:**
* 18 ≤ edad ≤ 25
* estudiante = false

**Casos dentro de la unidad:**
* **"Viaja ahora que puedes"** : viveConPadres = true, vuelos ≥ 3, clase = "turista"
* **"Atreviéndose a saltar del Nido"** : viveConPadres = false

### 🔵 Unidad de prueba 4 — Tarifas Europa 🇪🇺
**Condiciones:**
* edad > 25
* ingresos 20.000–35.000
* vuelos ≥ 6
* clase = "turista"
* destino = "Europa"

**Casos:**
* Con niños  → "Conoce Europa con tus peques"
* Sin niños → "Conoce Europa"

### 🔵 Unidad de prueba 5 — Tarifas Mundo 
**Condiciones:**
* edad > 25
* ingresos > 35.000
* vuelos ≥ 6
* clase = "business"
* destino = "Asia" o "America"

**Casos:**
* Con niños  → "Conoce el Mundo con tus peques"
* Sin niños → "Conoce el Mundo"

---

## 3️⃣ Variables Identificadas

Se identificaron las siguientes variables relevantes para las pruebas:

| Variable | Tipo | Descripción |
|----------|------|-------------|
|  **edad** | `int` | Determina el rango de edad del pasajero |
|  **vuelosAnuales** | `int` | Número de vuelos realizados en el año |
|  **estudiante** | `boolean` | Indica si el pasajero es estudiante |
|  **viveConPadres** | `boolean` | Indica si vive con sus padres |
|  **clase** | `String` | Clase del vuelo (turista/business) |
|  **destino** | `String` | Destino del vuelo (Europa/Asia/America) |
|  **ingresos** | `double` | Ingresos anuales del pasajero |
|  **conNinos** | `boolean` | Indica si viaja con niños |

---

## 4️⃣ Valores de Pruebas Identificados

<img width="680" height="291" alt="1" src="https://github.com/user-attachments/assets/cbf0b011-8462-4ed2-a77d-eeb7d39f2cbf" />


###  Técnicas Aplicadas:
* ** Clases de Equivalencia**: Partición del dominio en grupos representativos
* ** Valores Límite**: Valores en los bordes de las particiones
* ** Conjetura de Errores**: Valores anómalos que podrían causar fallos

---

## 5️⃣ Cálculo del Número Máximo de Casos de Prueba

Se calcularon las combinaciones posibles usando diferentes estrategias:

### 🔹 a) Cobertura "Each-Use"
Se garantiza que cada valor sea probado al menos una vez.

**Fórmula:** `max(valores de cada variable)`

**Resultado:** **10 casos** (variable con más valores: edad)

### 🔹 b) Cobertura "Pairwise"
Se generan combinaciones entre pares de variables.

**Fórmula:** `Variable1 × Variable2`

**Resultado:** `10 × 7 = ` **70 casos**

### 🔹 c) Cobertura Total Combinatoria (N-wise)
Se generan todas las combinaciones posibles de valores.

**Fórmula:** `∏ todas las variables`

**Resultado:** `10 × 7 × 3 × 3 × 4 × 5 × 6 × 3 = ` **226,800 casos** 

---

## 6️⃣ Conjunto de Casos de Prueba para Each-Use

<img width="716" height="292" alt="2" src="https://github.com/user-attachments/assets/bc0ff2e3-4b44-44f8-a761-b22e9a5660c0" />

---

## 7️⃣ Conjunto de Casos de Prueba para Pairwise

Se utilizó la herramienta **Pairwise PICT Online Tool** 🔧 para generar automáticamente las 70 combinaciones necesarias que cubren todos los pares de valores posibles entre las variables.

### 📊 Muestra de casos generados (primeros 20):

<img width="602" height="355" alt="3" src="https://github.com/user-attachments/assets/a1ec223e-70bb-461b-bacc-550eb44f9e1d" />


*📝 [Tabla completa de 70 casos disponible en el documento fuente]*

**🔧 Herramienta utilizada:** [Pairwise PICT Online Tool](https://pairwise.yuuniworks.com/)

---

## 8️⃣ Conjunto de Casos de Prueba para Cobertura de Decisiones

Se analizan todos los fragmentos del código que contienen decisiones (if/else if). Para cada decisión se proponen casos de prueba que garanticen que la condición global se evalúa al menos una vez a ✅ **verdadero** y una vez a ❌ **falso**.

### 🔸 Decisión 1 – Tarifa Pajarillo 
```java
if (edad < 18 && vuelosAnuales >= 6)
```

**Variables:**
* A: edad < 18
* B: vuelosAnuales ≥ 6

| A | B | A∧B |  Edad |  Vuelos | Resultado |
|---|---|-----|------|--------|-----------|
| 0 | 0 | 0 | 20 | 3 | ❌ |
| 0 | 1 | 0 | 20 | 6 | ❌ |
| 1 | 0 | 0 | 17 | 3 | ❌ |
| 1 | 1 | **1** | **17** | **6** | ✅ |

### 🔸 Decisión 2 – Tarifa Gorrión 
```java
else if (edad >= 18 && edad <= 25 && estudiante && clase == "turista")
```

**Variables:**
* A: edad ≥ 18
* B: edad ≤ 25
* C: estudiante
* D: clase = turista

| A | B | C | D |  Resultado |  Valores |
|---|---|---|---|-----------|---------|
| 1 | 1 | 1 | 1 | ✅ **TRUE** | edad=20, estudiante=true, turista |
| 0 | 1 | 1 | 1 | ❌ FALSE | edad=17 |
| 1 | 0 | 1 | 1 | ❌ FALSE | edad=26 |
| 1 | 1 | 0 | 1 | ❌ FALSE | estudiante=false |
| 1 | 1 | 1 | 0 | ❌ FALSE | clase=business |

### 🔸 Decisión 3 – Tarifa "Viaja ahora que puedes" 
```java
if (viveConPadres && vuelos >= 3 && clase == "turista")
```

**Variables:**
* A: viveConPadres
* B: vuelos ≥ 3
* C: clase = turista

| A | B | C |  Resultado |  Valores |
|---|---|---|-----------|---------|
| 1 | 1 | 1 | ✅ **TRUE** | true, 5, turista |
| 0 | 1 | 1 | ❌ FALSE | false, 5 |
| 1 | 0 | 1 | ❌ FALSE | true, 2 |
| 1 | 1 | 0 | ❌ FALSE | business |

### 🔸 Decisión 4 – Tarifa "Atreviéndose a saltar del Nido" 
```java
else if (!viveConPadres)
```

|  viveConPadres |  Resultado |
|-----------------|-----------|
| true | ❌ FALSE |
| false | ✅ **TRUE** |

### 🔸 Decisión 5 – Tarifas "Conoce Europa" 🇪🇺
```java
else if (edad > 25 && ingresos > 20000 && ingresos < 35000 &&
         vuelosAnuales >= 6 && clase == "turista" && destino == "Europa")
```

**✅ Caso TRUE:**
* edad=30, ingresos=30000, vuelos=6, clase=turista, destino=Europa

**❌ Caso FALSE:**
* ingresos=18000 (resto de condiciones verdaderas)

### 🔸 Decisión 6 – Tarifas "Conoce el Mundo" 
```java
else if (edad > 25 && ingresos > 35000 && vuelosAnuales >= 6 &&
         clase == "business" && (destino == "Asia" || destino == "America"))
```

**✅ Caso TRUE:**
* edad=40, ingresos=50000, vuelos=6, business, Asia

**❌ Caso FALSE:**
* destino=Europa

---

## 9️⃣ Conjunto de Casos de Prueba para Cobertura MC/DC

La cobertura **MC/DC** (Modified Condition/Decision Coverage)  garantiza que cada condición básica influye de manera independiente en el resultado de la decisión.

### 🔹 MC/DC – Regla Pajarillo 
```java
edad < 18 && vuelosAnuales >= 6
```

| Caso |  Edad |  Vuelos |  Resultado |  Condición Dominante |
|------|------|--------|-----------|---------------------|
| 1 | 17 | 6 | ✅ **TRUE** | A Y B |
| 2 | 18 | 6 | ❌ FALSE | A (edad) |
| 3 | 17 | 5 | ❌ FALSE | B (vuelos) |

### 🔹 MC/DC – Regla Gorrión 
```java
edad >= 18 && edad <= 25 && estudiante && clase == "turista"
```

| Caso |  Edad |  Estudiante |  Clase |  Resultado |  Condición Dominante |
|------|------|------------|-------|-----------|---------------------|
| 1 | 20 | true | turista | ✅ **TRUE** | Todas |
| 2 | 17 | true | turista | ❌ FALSE | edad≥18 |
| 3 | 26 | true | turista | ❌ FALSE | edad≤25 |
| 4 | 20 | false | turista | ❌ FALSE | estudiante |
| 5 | 20 | true | business | ❌ FALSE | clase |

### 🔹 MC/DC – Decisiones Internas (con niños) 
```java
if (conNinos)
```

|  conNinos |  Resultado |
|----------|-----------|
| true | ✅ Tarifa con peques |
| false | ✅ Tarifa estándar |

### ✅ Conclusión MC/DC
Con los casos propuestos:
* ✅ Todas las condiciones booleanas se evalúan a TRUE y FALSE
* ✅ Cada condición se demuestra independiente
* ✅ Se alcanza cobertura MC/DC completa con un número reducido de pruebas

---

## 🔟 Análisis de Cobertura

### 📊 Comparativa de Técnicas

| Técnica | Casos | Ventajas | Desventajas |
|---------|-------|----------|-------------|
| **Combinatoria Total** | 226,800 | Cobertura 100% | ❌ Inviable (coste/tiempo) |
| **Each-Use** | 10 | Rápido, económico | ❌ No cubre interacciones |
| **Pairwise**  | 70 | **Equilibrio óptimo**, detecta 70-90% errores | Pierde errores de 3+ variables (raros) |

### 💡 Influencia de la Implementación

La estructura **if-else if** con condiciones compuestas condiciona el diseño:

* **Complejidad ciclomática**: Más decisiones = más casos necesarios
* **MC/DC**: Requiere análisis independiente de cada condición
* **Exclusión mutua**: Validar que las reglas no se solapen
* **Trazabilidad**: Código claro facilita mapeo requisitos-pruebas

> **Conclusión**: Una arquitectura bien diseñada permite alta cobertura con casos razonables. **Pairwise ofrece el mejor ROI**.

---

## 🔗 Repositorio del Proyecto

**Testing completo disponible en:**  
👉 **[ISO2-2025-GrupoB01-Testing-P2](https://github.com/imane-hrd/ISO2-2025-GrupoB01-Testing-P2)**

---

**✍️ Trabajo Teórico II - Testing de Software**  
**📅 Diciembre 2025**