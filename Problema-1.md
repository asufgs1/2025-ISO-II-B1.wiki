# Validación y prueba de la clase Fecha

---

## 🔗 Repositorio del Proyecto

**Testing completo disponible en:**  
👉 **[ISO2-2025-GrupoB01-Testing-P1](https://github.com/adriandpr84/ISO2-2025-GrupoB01-Testing-P1)**

---

## 📋 Enunciado

Se trata de escribir y probar un método que, aceptando un objeto de tipo fecha devuelva si
pertenece a un año bisiesto. En caso de que se les pasen números negativos o letra se tiene que
lanzar una excepción que indique esta situación. Valore la posibilidad de realizar estas
comprobaciones a nivel de constructor, pero usando los métodos que aseguran el
encapsulamiento. Además, complete lo que se necesite para incluir los siguientes aspectos:

* La interfaz de usuario será en línea de comando. Desarrolle un componente con las
clases y métodos específicos para leer de teclado enteros, dobles, cadenas de
caracteres, fechas y que pueda escribir en pantalla cadenas de caracteres, y números.

*  Utilice excepciones en aquellos puntos del programa donde sea necesario controlar el
flujo del programa.

* No acople las clases de dominio con interfaz de usuario (p.ej. no genere salidas por
pantalla en las clases de la lógica de dominio)

---

## 1️⃣ Pseudocódigo del Método Principal
```java
public class Fecha {
    private int dia;
    private int mes;
    private int anyo;


    public Fecha (String strFecha) throws FormatoNoValido, FechaNoValida{
        parsearFecha(strFecha);
        comprobarFecha(); 
    }

    private void parsearFecha (String strFecha) throws FormatoNoValido{
        
        String fecha [] = {};
        fecha = strFecha.split("/");
        if (fecha.length != 3){
           throw new FormatoNoValido ("Error: La fecha debe tener el formato 'dd/mm/yyyy'."); 
        }

        try{
            dia = Integer.parseInt(fecha[0]);
            mes = Integer.parseInt(fecha[1]);
            anyo = Integer.parseInt(fecha[2]);
        }catch (NumberFormatException e){
            throw new FormatoNoValido ("Error: La fecha solo debe contener números."); 
        }
        
    }

    private void comprobarFecha() throws FechaNoValida{
        if (dia < Constantes.MIN_VALUE || mes < Constantes.MIN_VALUE || anyo < Constantes.MIN_VALUE)
            throw new FechaNoValida("Error: Los valores de día, mes y año deben ser mayor a "+Constantes.MIN_VALUE);
        if (mes > Constantes.MAX_MES_VALUE)
            throw new FechaNoValida("Error: El mes " + mes + " no es válido. Debe ser menor a: " + Constantes.MAX_MES_VALUE + ".");
        int maxDiaMes = Constantes.MAX_DIA_VALUE[mes];
        if (mes == 2 && !esBisiesto()) {
            maxDiaMes = 28;
        }
        if (dia > maxDiaMes)
            throw new FechaNoValida("Error: El día " + dia + " no es válido para el mes " + mes + ". Este mes solo tiene " + maxDiaMes + " días.");
    }

    public boolean esBisiesto(){
        boolean bisiesto = (anyo % 4 == 0 && anyo % 100 != 0) || (anyo % 400 == 0);
        return bisiesto;
    }
}
```
Constantes: 

    * MIN_VALUE ← 1 
    * MAX_MES_VALUE ← 12 
    * MAX_DIA_VALUE ← array con el número máximo de días por mes 

---

## 2️⃣ Unidades de Prueba Identificadas

### 🔵 Unidad de Prueba 1 - Clase `Fecha`

La clase Fecha concentra toda la logica de validación y cálculo del problema. Aunque la clase contiene varios métodos, son privados o no tienen punto de entrada independiente, por lo que su comportamiento solo puede observarse a través del constructor. Por ese motivo, las pruebas se realizarán a nivel de clase, no de método.

---

## 3️⃣ Variables Identificadas

Se identificaron las siguientes variables relevantes para las pruebas:

| Variable | Tipo | Descripción |
|----------|------|-------------|
|  **strFecha** | `String` | Fecha introducida por el usuario en formato dd/mm/yyyy |
|  **dia** | `int` | Día del mes |
|  **mes** | `int` | Mes del año |
|  **anyo** | `int` | Año de la fecha |

---

## 4️⃣ Valores de Pruebas Identificados

<img width="797" height="515" alt="imagen" src="https://github.com/user-attachments/assets/4838e9f9-8f09-430a-92d2-c4a0f1004434" />


###  Técnicas Aplicadas:
* **Clases de Equivalencia**: Partición del dominio en grupos representativos
* **Valores de Prueba**: Valores en los bordes de las particiones
* **Conjetura de Errores**: Valores anómalos que podrían causar fallos

Para cada parámetro se han definido valores válidos e inválidos representativos de cada clase de equivalencia, incluyendo limites inferiores y superiores, así como conjetura de errores en el parámetro strFecha. En el caso de anyo, se han considerado también años bisiestos y no bisiestos. 

El dominio de las clases de equivalencia del parámetro **dia** varía en función del **mes seleccionado**. Para facilitar la generación de los casos de prueba para **each-use** y **pair-wise**, se han elegido únicamente **meses de 31 días**. 

---

## 5️⃣ Cálculo del Número Máximo de Casos de Prueba

Se calcularon las combinaciones posibles usando diferentes estrategias:

### 🔹 a) Cobertura "Each-Use"
Se garantiza que cada valor sea probado al menos una vez.

**Fórmula:** `max(valores de cada variable)`

**Resultado:** **7 casos** (variable con más valores: dia o mes)

Los casos de prueba correspondientes a formatos incorrectos de strFecha son independientes.  Al añadir los casos de prueba definidos para este parámetro, el número total de casos de prueba asciende a **11 casos**.

### 🔹 b) Cobertura "Pairwise"
Se generan combinaciones entre pares de variables.

**Fórmula:** `Variable1 × Variable2`

**Resultado:** `7 × 7 = ` **49 casos**

### 🔹 c) Cobertura Total Combinatoria (N-wise)
Se generan todas las combinaciones posibles de valores.

**Fórmula:** `∏ todas las variables`

**Resultado:** `7 * 7 * 5 = ` **245 casos** 

El parámetro strFecha no forma parte de la combinatoria, ya que, en caso de formato incorrecto, se lanza una excepción y no se llegan a asignar valores a los parámetros dia, mes y año. 

Por tanto, los casos de prueba correspondientes a formatos incorrectos de strFecha son independientes. Al añadir los casos de prueba definidos para este parámetro, el número total de casos de prueba asciende a 249. 

---

## 6️⃣ Conjunto de Casos de Prueba para Each-Use

El conjunto de casos de prueba se ha diseñado para cumplir el criterio each-use, garantizando que cada valor aparece al menos una vez. Se han combinado los valores de forma estratégica con el objetivo de obtener la mayor cobertura posible y ver los diferentes comportamientos de la clase Fecha. 

<img width="660" height="369" alt="imagen" src="https://github.com/user-attachments/assets/b3deea6d-6391-422a-bf95-335724d8d3f3" />


---

## 7️⃣ Conjunto de Casos de Prueba para Pairwise

Se han generado los casos de prueba que cubren todas las combinaciones posibles de pares de valores entre los parámetros definidos. De esta manera, podemos reducir la combinatoria completa manteniendo una buena cobertura. 

Se utilizó la herramienta **PICT de Microsoft** 🔧 para generar automáticamente las 49 combinaciones necesarias que cubren todos los pares de valores posibles entre las variables.

### 📊 Muestra de casos generados (primeros 28):

<img width="657" height="761" alt="imagen" src="https://github.com/user-attachments/assets/7c1d8d35-7825-4354-bac8-809c48733a2c" />


*📝 [Tabla completa de 49 casos disponible en el documento fuente]*

**🔧 Herramienta utilizada:** [PICT de Microsoft](https://github.com/microsoft/pict)

---

## 8️⃣ Conjunto de Casos de Prueba para Cobertura de Decisiones

Se analizan todos los fragmentos del código que contienen decisiones (if/else if). Para cada decisión se proponen casos de prueba que garanticen que la condición global se evalúa al menos una vez a ✅ **verdadero** y una vez a ❌ **falso**.

 🔸 Decisión 1: `fecha.length != 3`

 🔸 Decisión 2: `dia < Constantes.MIN_VALUE || mes < Constantes.MIN_VALUE || anyo < Constantes.MIN_VALUE`

 🔸 Decisión 3: `mes > Constantes.MAX_MES_VALUE`

 🔸 Decisión 4: `mes == 2 && !esBisiesto()`

 🔸 Decisión 5: `dia > maxDiaMes`

 🔸 Decisión 6: `(anyo % 4 == 0 && anyo % 100 != 0) || (anyo % 400 == 0)`

<img width="658" height="537" alt="imagen" src="https://github.com/user-attachments/assets/ca8d0092-a99f-4473-8981-da2eacd6cc4e" />

Debido a que la mayoría de las decisiones decisiones de la clase Fecha provocan el lanzamiento de una excepción cuando se evalúan a True, el flujo de ejecución se interrumpe y el resto de decisiones no llegan a evaluarse. Por este motivo, ha sido necesario diseñar casos de prueba adicionales para cumplir con el criterio de cobertura de decisiones.
---

## 9️⃣ Conjunto de Casos de Prueba para Cobertura MC/DC

Para las decisiones con múltiples condiciones, se aplica MC/DC, construyendo las tablas de verdad y seleccionando casos de prueba que permiten demostrar la influencia independiente de cada condición sobre el resultado final de la decisión.  

En todas las decisiones, se han elegido casos de prueba que, manteniendo constantes el resto de las condiciones, la variación de una única condición provoca un cambio en la decisión. 

🔸 Decisión 1: `dia < Constantes.MIN_VALUE || mes < Constantes.MIN_VALUE || anyo < Constantes.MIN_VALUE`

<img width="922" height="412" alt="imagen" src="https://github.com/user-attachments/assets/62aef458-eaec-4d61-9bca-a4f2b321157d" />

🔸 Decisión 2: `mes == 2 && !esBisiesto()`

<img width="723" height="263" alt="imagen" src="https://github.com/user-attachments/assets/6faa8352-bfe1-4611-a4c5-09e9b64b471c" />

🔸 Decisión 3: `(anyo % 4 == 0 && anyo % 100 != 0) || (anyo % 400 == 0) `

<img width="919" height="405" alt="imagen" src="https://github.com/user-attachments/assets/fd9493fe-3c45-4cd4-a9ff-533acf16a63d" />


## 🔟 Análisis de Cobertura

### 📊 Comparativa de Técnicas

| Técnica | Casos | Ventajas | Desventajas |
|---------|-------|----------|-------------|
| **Combinatoria Total** | 245 | Cobertura 100% | ❌ Inviable (coste/tiempo) |
| **Each-Use** | 11 | Rápido, económico | ❌ No cubre interacciones |
| **Pairwise**  | 49 | **Equilibrio óptimo**, cobertura 70-90% | ❌ No tan preciso como N-wise |

### 💡 Influencia de la Implementación

La implementación del programa influye directamente en el diseño y número de casos de prueba, ya que la existencia de múltiples decisiones encadenadas que pueden lanzar excepciones provoca que se interrumpa la ejecución, impidiendo que el resto de las decisiones se evalúen, teniendo que diseñar casos de prueba específicos para cada decisión. Además, las decisiones con múltiples condiciones son difíciles de cubrir adecuadamente sin recurrir a criterios más exigentes como MC/DC.  

Por último, el uso de métodos privados dificulta el diseño e implementación de pruebas, ya que limita los posibles puntos de acceso a la unidad de pruebas. En el caso de la clase Fecha, hay un único punto de entrada para la ejecución de pruebas, el parámetro strFecha del constructor, a partir del cual deben validarse indirectamente las variables dia, mes y anyo, que son las que determinan gran parte del comportamiento del sistema. 

En resumen, para facilitar el diseño de casos de prueba, implementación del programa debería evitar o reducir al máximo, siempre que sea posible, las decisiones encadenadas con retorno, las decisiones con múltiples condiciones y los métodos privados. 

**✍️ Trabajo Teórico II - Testing de Software**  
**📅 Diciembre 2025**