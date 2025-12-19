# Validación y prueba del Recomendador de Actividades

---

## 🔗 Repositorio del Proyecto

**Testing completo disponible en:**
👉 **[ISO2-2025-GrupoB01-Testing-P3](https://github.com/asufgs1/ISO-II-B1-P3-TESTING)**

---

## 📋 Enunciado

Una empresa de aventuras desea una aplicación que genere una recomendación sobre las actividades lúdicas disponibles en función de:

* Condiciones meteorológicas
* Estado de salud del cliente
* Características y aforo de los espacios disponibles

Las reglas de negocio se basan en las siguientes condiciones:

* Si la persona **no está sana** o presenta **riesgo sanitario**, no podrá realizar ninguna actividad.
* En **condiciones meteorológicas extremas** se prioriza la seguridad.
* El **aforo** limita la disponibilidad de determinadas actividades.

---

## 1. Pseudocódigo del método principal

El método a probar es `recomendar(Clima clima, EstadoSalud estado, Espacio espacio)` de la clase `RecomendadorActividades`.

**Pseudocódigo:**

1. **Validación**: Si `clima`, `estado` o `espacio` son `null` → Lanzar `IllegalArgumentException`.

2. **Salud**: Si `!sano` **O** `riesgo` → Devolver **"No se recomienda realizar ninguna actividad."**

3. **Frío extremo** (`temp < 0`):

   * Si `lluvia` → **"Quédese en casa."**
   * Si `humedad < 15` **Y** `plazas > 0` → **"Actividades de esquí."**
   * Si `plazas <= 0` → **"Aforo completo, no se puede realizar esquí."**
   * En otro caso → **"No hay recomendación disponible."**

4. **Frío moderado** (`temp <= 15`):

   * Si `!lluvia` → **"Senderismo o escalada."**

5. **Calor extremo** (`temp >= 30`):

   * Si `plazas > 0` → **"Ir a la playa o piscina."** *(Se ignora la lluvia)*
   * Si `plazas <= 0` → **"La piscina está en aforo completo."**

6. **Cultural / Gastronómico**:

   * Si `!lluvia` **Y** `humedad <= 60` **Y** `temp > 25` → **"Actividades culturales o gastronómicas."**

7. **Catálogo general**:

   * Si `!lluvia` **Y** `humedad <= 60` → **"Actividades de catálogo primavera/verano/otoño."**

8. **Defecto**: En cualquier otro caso → **"No hay recomendación disponible."**

---

## 2. Identificación de las unidades de prueba

La unidad de prueba principal es:

* `RecomendadorActividades.recomendar(Clima, EstadoSalud, Espacio)`

Las dependencias a probar son:

* **Clima**: Temperatura, Humedad, Precipitación.
* **EstadoSalud**: Estado sano, Riesgo sanitario.
* **Espacio**: Capacidad y ocupación (aforo).

---

## 3. Variables relevantes para las pruebas

Las variables independientes del sistema son las siguientes:

| Variable        | Descripción                                    |
| --------------- | ---------------------------------------------- |
| Temperatura     | Temperatura ambiental medida en grados Celsius |
| Humedad         | Humedad relativa expresada en porcentaje       |
| Precipitación   | Existencia de lluvia o nieve                   |
| Estado de salud | Indica si el cliente está sano                 |
| Riesgo          | Indica si existe riesgo sanitario              |
| Aforo           | Plazas disponibles en el espacio               |

---

## 4. Valores de prueba y técnicas usadas

Para la selección de valores de prueba se han aplicado las siguientes técnicas:

* Clases de equivalencia
* Valores límite
* Conjetura de errores

| Variable      | Valores límite y clases                                                            |
| ------------- | ---------------------------------------------------------------------------------- |
| Temperatura   | -1 (límite esquí), 15 (límite senderismo), 26 (límite cultural), 30 (límite playa) |
| Humedad       | 14 (límite esquí), 60 (límite general)                                             |
| Precipitación | true, false                                                                        |
| Salud         | sano = true / sano = false                                                         |
| Aforo         | 1 (disponible), 0 (completo)                                                       |

---

## 5. Complejidad y combinatoria

Si se combinan todos los rangos posibles de las variables identificadas:

```
5 rangos de temperatura × 3 rangos de humedad × 2 precipitación × 2 salud × 2 aforo = 120 combinaciones
```

Este número de combinaciones hace inviable la prueba exhaustiva del sistema.

---

## 6. Conjunto de pruebas

Se ha definido un conjunto de pruebas que permite alcanzar una cobertura aproximada del 80%.

| Caso de prueba      | Entrada clave                 | Resultado esperado         | Objetivo                 |
| ------------------- | ----------------------------- | -------------------------- | ------------------------ |
| testArgumentosNulos | Parámetros null               | IllegalArgumentException   | Validación de argumentos |
| testSaludBloquea    | sano = false                  | No se recomienda actividad | Seguridad                |
| testQuedarseEnCasa  | temp < 0, lluvia = true       | Quédese en casa            | Frío extremo             |
| testEsqui           | temp < 0, hum < 15, aforo > 0 | Actividades de esquí       | Flujo válido             |
| testNoEsquiAforo    | temp < 0, hum < 15, aforo = 0 | Aforo completo             | Límite aforo             |
| testSenderismo      | temp ≤ 15, no lluvia          | Senderismo o escalada      | Clima fresco             |
| testPlaya           | temp ≥ 30, aforo > 0          | Playa o piscina            | Calor extremo            |
| testPiscinaLlena    | temp ≥ 30, aforo = 0          | Piscina completa           | Límite aforo             |
| testCultural        | temp > 25, hum ≤ 60           | Cultural/gastronómico      | Calor moderado           |
| testCatalogo        | temp 15–25, hum ≤ 60          | Catálogo general           | Condiciones óptimas      |
| testFallback        | resto de casos                | No hay recomendación       | Caso por defecto         |

---

## 7. Criterios de cobertura

### Cobertura de decisiones

Todas las decisiones del método han sido evaluadas al menos una vez a verdadero y a falso.

Ejemplo: la condición `temp < 0` se evalúa tanto en los casos de esquí como en los restantes.

### Cobertura MC/DC

En las decisiones con múltiples condiciones se ha aplicado el criterio MC/DC.

Ejemplo:

```java
if (!lluvia && humedad <= 60 && temp > 25)
```

Se han diseñado casos de prueba donde cada condición influye de forma independiente en el resultado final de la decisión.

---

**✍️ Trabajo Teórico – Testing de Software**
**📅 Diciembre 2025**