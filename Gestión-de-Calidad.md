
La gestión de calidad en ingeniería de software se enfoca en entregar productos que cumplan con las expectativas de los usuarios, mantengan fiabilidad y minimicen defectos. Según ISO 9000, **la calidad es el grado en que las características inherentes cumplen con los requisitos**.

En esta sección se evalúan las características de calidad del **Sistema Integral de Gestión Bibliotecaria de la UCLM**.

---

## 🔐 Seguridad

### ¿Por qué es crítica?
El sistema gestionará información académica y personal de estudiantes, docentes e investigadores, así como el control de préstamos, reservas y acceso a recursos electrónicos. Por tanto, la protección de los datos y el control de accesos son fundamentales.

### Implementación

**Control de acceso basado en roles** (estudiantes, docentes, bibliotecarios, administradores)
- Autenticación integrada con el SSO de la universidad
- Cifrado de datos tanto en tránsito como en reposo
- Auditorías automáticas para registrar actividades del sistema

### Requisitos Asociados

> **RNF05**: El sistema debe cumplir con la normativa de protección de datos (RGPD)  
> **RNF06**: El sistema debe implementar un control de acceso basado en roles y permisos definidos  
> **RNF07**: El sistema debe registrar logs de auditoría para operaciones críticas y accesos de usuarios

---

## 🛡️ Fiabilidad

### ¿Por qué es crítica?
El sistema debe estar disponible continuamente, especialmente durante el horario académico, y debe evitar pérdidas de información. Si el sistema falla, afectaría directamente a la gestión diaria de la biblioteca.

### Implementación

**Disponibilidad**
- Arquitectura cliente-servidor distribuida que permita redundancia
- Manejo de excepciones y recuperación automática ante fallos
- Monitorización de disponibilidad y alertas automáticas

**Tolerancia a Fallos**
- Backups automáticos de bases de datos y restauración programada

### Requisitos Asociados

> **RNF01**: El sistema debe garantizar una disponibilidad mínima durante su horario operativo  
> **RNF11**: El sistema debe realizar copias de seguridad automáticas diarias  
> **RNF12**: El sistema debe poder recuperarse de los fallos de manera automática o asistida

---

## 👥 Usabilidad

### ¿Por qué es crítica?
Los usuarios del sistema son muy diversos (estudiantes, docentes, bibliotecarios y administradores), y la eficiencia del sistema dependerá de que todos puedan utilizarlo de manera intuitiva sin formación técnica avanzada.

### Implementación

- Interfaces personalizadas según el rol del usuario
- Diseño accesible conforme a estándares WCAG
- Navegación intuitiva, con menús adaptados y buscadores inteligentes
- Notificaciones claras y mensajes de error comprensibles
- Manuales y tutoriales integrados

### Requisitos Asociados

> **RNF08**: La interfaz del sistema debe ser intuitiva y accesible  
> **RNF09**: El sistema debe ser responsive, adaptándose a diferentes tamaños de pantalla  
> **RNF15**: El sistema debe ofrecer mensajes de error claros y comprensibles para el usuario final

---

## 🔄 Compatibilidad (Interoperabilidad)

### ¿Por qué es crítica?
El sistema debe integrarse con los servicios universitarios existentes (SSO, gestión académica, etc.) y además funcionar correctamente en diferentes plataformas (Windows, Linux, macOS, Android, iOS, web).

### Implementación

- APIs RESTful para interoperabilidad con sistemas de la universidad
- Diseño multiplataforma usando tecnologías compatibles
- Gestión de dependencias para coexistir con otros sistemas institucionales sin conflicto

### Requisitos Asociados

> **RNF02**: El sistema debe ser accesible desde distintos sistemas operativos (Windows, Linux, macOS, Android, iOS)  
> **RNF13**: El sistema debe permitir la integración mediante APIs con servicios externos  
> **RNF16**: El sistema debe permitir el acceso desde diferentes plataformas (aplicaciones web, móviles y de escritorio)

---

## 📊 Evaluación de Calidad

### Especificar Evaluación

A continuación se definen los tipos de usuario identificados y el peso porcentual que cada uno otorga a las características de calidad seleccionadas:

<img width="429" height="141" alt="2" src="https://github.com/user-attachments/assets/2e4abc68-e3ed-4812-99ae-0195635b63ea" />

### Diseñar Evaluación

Puntuaciones asignadas (0-100) para cada característica por tipo de usuario:

<img width="475" height="167" alt="3" src="https://github.com/user-attachments/assets/55f842d0-e4cb-47df-bca3-0104ba3f4dff" />

### Llevar a cabo la Evaluación

Cálculo de la media ponderada combinando el peso y la puntuación de cada característica:
<img width="509" height="111" alt="4" src="https://github.com/user-attachments/assets/2fca1a5d-a7c4-447a-b557-cdf4fee5fd1e" />


**Conclusión**: El usuario **Administrador del Sistema** es el más beneficiado con las características de calidad seleccionadas.

---

## 🎯 Informe de Calidad (Requisitos No Funcionales Derivados)

Se derivan los siguientes requisitos no funcionales de calidad que serán incorporados en la fase de desarrollo:

### 🔐 Seguridad
- Autenticación mediante SSO y control de accesos basado en roles
- Cifrado de datos en tránsito y almacenamiento
- Auditorías automáticas de actividades

### 🛡️ Fiabilidad
- Disponibilidad mínima del 100% durante el horario académico
- Copias de seguridad automáticas diarias y restauración en menos de 15 minutos
- Manejo de errores y recuperación automática ante fallos del servidor

### 👥 Usabilidad
- Interfaces adaptadas por tipo de usuario
- Cumplimiento de estándares WCAG 2.1
- Sistema de ayuda y tutoriales integrados

### 🔄 Compatibilidad
- Arquitectura cliente-servidor multiplataforma
- Interoperabilidad mediante APIs REST
- Coexistencia con otros sistemas del entorno universitario

