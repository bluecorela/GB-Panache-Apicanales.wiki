


Este documento define las herramientas, lenguajes, frameworks, librerías y estándares utilizados en el proyecto Angular, con el fin de asegurar calidad, consistencia y buenas prácticas en el desarrollo.

---

## 💻 Lenguajes y Frameworks

### Lenguajes

- **TypeScript – v5.x**  
  Lenguaje principal del proyecto. Proporciona tipado estático, mejor mantenibilidad y reducción de errores en tiempo de ejecución.

- **JavaScript (ES2022+)**  
  Utilizado únicamente por dependencias externas o configuraciones específicas.

- **HTML5**  
  Lenguaje de marcado para la estructura de las vistas.

- **SCSS – v1.x**  
  Preprocesador CSS utilizado para estilos globales y componentes.

---

### Framework Principal

- **Angular – v17.x**
  - Arquitectura basada en componentes
  - Standalone Components
  - Lazy Loading
  - Dependency Injection
  - Soporte completo para RxJS
  - Compatible con arquitecturas empresariales y bancarias

- **Angular CLI – v17.x**
  - Generación de componentes y servicios
  - Build y serve
  - Testing y linting
  - Integración con CI/CD

---

## 🧰 IDEs Recomendados

### Visual Studio Code (Recomendado)

- **VS Code – última versión estable**

Extensiones obligatorias:
- ESLint
- Prettier
- Angular Language Service
- EditorConfig
- GitLens

### Alternativa

- **WebStorm – 2024.x**
  - Soporte avanzado para Angular
  - Refactorización y análisis profundo de código

---

## 📦 Librerías Clave

### Angular Core

- **@angular/core – v17.x**
- **@angular/common – v17.x**
- **@angular/router – v17.x**
- **@angular/forms – v17.x**

### UI y Componentes

- **Angular Material – v17.x**
- **CDK – v17.x**

### Comunicación y Estado

- **RxJS – v7.8.x**
- **HttpClient (Angular)**  
  Cliente HTTP estándar para comunicación con APIs REST.

- **NgRx – v17.x** (si aplica)
  - Store
  - Effects
  - Entity

### Utilidades

- **Lodash – v4.17.x**
- **Day.js – v1.11.x**
- **UUID – v9.x**

---

## 🔗 Gestión de Dependencias

- **Node.js – v20.x (LTS)**
- **npm – v10.x**

Buenas prácticas:
- Mantener `package.json` y `package-lock.json` versionados
- No instalar dependencias globales innecesarias
- Revisar vulnerabilidades con `npm audit`
- Actualizar dependencias de forma controlada

---

## 📐 Estándares de Formato y Calidad

### Formato de Código

- **Prettier – v3.x**
  - Formato automático del código
  - Configuración centralizada
  - Ejecución automática en pre-commit

### Calidad y Análisis Estático

- **ESLint – v8.x**
- **@angular-eslint – v17.x**
  - Reglas específicas para Angular
  - Validación de buenas prácticas
  - Integración con pipelines CI/CD

---

## 🧪 Pruebas

### Unitarias

- **Jasmine – v5.x**
- **Karma – v6.x**

Cobertura mínima recomendada:
- 70% unitarias
- 80% servicios críticos

### End-to-End

- **Cypress – v13.x**  
  o  
- **Playwright – v1.41.x**

---

## 🔒 Buenas Prácticas de Desarrollo

- Uso obligatorio de **Angular Standalone Components**
- Separación estricta entre UI, servicios y lógica de negocio
- No consumir APIs directamente desde componentes
- Uso correcto de Observables y Async Pipe
- Manejo centralizado de errores
- Cumplimiento de principios SOLID cuando aplique
- Código revisado mediante Pull Request

---

## ✅ Cumplimiento

El uso de las herramientas, versiones y estándares definidos en este documento es **obligatorio** para todos los equipos de desarrollo.  
Cualquier excepción debe ser documentada y aprobada por el equipo de arquitectura.

