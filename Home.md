# Bienvenidos Guía Base para Crear la Wiki de Proyectos – Bluecore

Esta wiki sirve como **template oficial** para que cada arquitecto documente su proyecto de forma clara, uniforme y reutilizable.  
Todos los proyectos de Bluecore deben estructurar su documentación siguiendo este modelo.

La wiki se divide en **tres grandes secciones obligatorias**.

---

## 1. **Vista General**

Esta sección explica el proyecto desde una perspectiva global y de negocio-técnico.

Debe incluir:

### 1.1 **Diagrama de Arquitectura de Alto Nivel**
- Muestra los grandes bloques del sistema  
- Canales, backend, datos, integraciones, seguridad e infraestructura  
- Enfocado en **“qué existe”** y **“cómo se conecta”**  
- Sin detalles internos innecesarios  

### 1.2 **Diagrama de Componentes**
- Desglose de módulos, servicios y capas  
- Relación entre frontend, backend, microservicios, colas, bases de datos, etc.  
- Enfocado en **“qué construimos”**  

---

## 2. **Vista de Desarrollo**

Esta sección está pensada para que cualquier desarrollador pueda entrar al proyecto y trabajar sin adivinar.

Debe incluir:

### 2.1 **Estructura de Carpetas**
- Organización real del repositorio  
- Convenciones de nombres  
- Separación por capas, módulos o dominios  

### 2.2 **Herramientas de Desarrollo**
- Lenguajes y frameworks  
- IDEs recomendados  
- Librerías clave  
- Gestión de dependencias  
- Estándares de formato y calidad  

---

## 3. **Vista de Procesos**

Esta sección explica cómo fluye el sistema en operación real.

Debe incluir:

### 3.1 **Diagramas de Secuencia**
- Flujos principales del proyecto  
- Casos normales y excepciones  
- Interacción entre usuario, sistemas, servicios y datos  
- Enfoque en **“qué pasa paso a paso”**  

---

## **Reglas del Template**

- Todas las wikis deben respetar estas **tres vistas**.  
- No se eliminan secciones; solo se adaptan al proyecto.  
- Cada diagrama debe tener una breve explicación.  
- La wiki se actualiza cuando cambia la arquitectura, no después.  
- Si no está en la wiki, no está oficialmente soportado.

Este template garantiza que todos los proyectos de Bluecore se documenten igual,  
para que cualquier equipo pueda entenderlos, operarlos y evolucionarlos sin depender de una sola persona.
