Este documento define la estructura estándar del proyecto frontend, estableciendo la organización de carpetas, responsabilidades y buenas prácticas.  
Su objetivo es asegurar consistencia, mantenibilidad y escalabilidad en los desarrollos.

```mermaid
graph LR
    ROOT[📁 mi-proyecto/]
    
    ROOT --> SRC[📁 src/]
    ROOT --> PUBLIC[📁 public/]
    ROOT --> TESTS[📁 tests/]
    ROOT --> DOCS[📁 docs/]
    ROOT --> CONFIG[📁 config/]
    ROOT --> SCRIPTS[📁 scripts/]
    ROOT --> ARTIFACTS["📁 artifacts/ (JFrog)"]
    ROOT --> TOOLS[📁 tools/]
    
    SRC --> COMPONENTS[📁 components/]
    SRC --> PAGES[📁 pages/]
    SRC --> SERVICES[📁 services/]
    SRC --> UTILS[📁 utils/]
    SRC --> HOOKS[📁 hooks/]
    SRC --> STORE[📁 store/]
    SRC --> ASSETS[📁 assets/]
    SRC --> STYLES[📁 styles/]
    SRC --> API[📁 api/]
    
    TESTS --> UNIT[📁 unit/]
    TESTS --> INTEGRATION[📁 integration/]
    TESTS --> E2E[📁 e2e/]
    
    STORE --> ACTIONS[📁 actions/]
    STORE --> REDUCERS[📁 reducers/]
    
    ASSETS --> IMAGES[📁 images/]
    ASSETS --> ICONS[📁 icons/]
    ASSETS --> FONTS[📁 fonts/]
    
    ARTIFACTS --> BUILDS[📁 builds/]
    ARTIFACTS --> RELEASES[📁 releases/]
    ARTIFACTS --> SNAPSHOTS[📁 snapshots/]
    
    TOOLS --> JASMINE[📁 jasmine/]
    TOOLS --> ESLINT[📁 eslint/]
    TOOLS --> PRETTIER[📁 prettier/]
    
    style ROOT fill:#ff9999,stroke:#333,stroke-width:3px,color:#000
    
    style SRC fill:#99ccff,stroke:#333,stroke-width:2px,color:#000
    style PUBLIC fill:#99ccff,stroke:#333,stroke-width:2px,color:#000
    style TESTS fill:#99ccff,stroke:#333,stroke-width:2px,color:#000
    style DOCS fill:#99ccff,stroke:#333,stroke-width:2px,color:#000
    style CONFIG fill:#99ccff,stroke:#333,stroke-width:2px,color:#000
    style SCRIPTS fill:#99ccff,stroke:#333,stroke-width:2px,color:#000
    style ARTIFACTS fill:#99ccff,stroke:#333,stroke-width:2px,color:#000
    
    style COMPONENTS fill:#99ff99,stroke:#333,stroke-width:2px,color:#000
    style PAGES fill:#99ff99,stroke:#333,stroke-width:2px,color:#000
    style SERVICES fill:#99ff99,stroke:#333,stroke-width:2px,color:#000
    style UTILS fill:#99ff99,stroke:#333,stroke-width:2px,color:#000
    style HOOKS fill:#99ff99,stroke:#333,stroke-width:2px,color:#000
    style STORE fill:#99ff99,stroke:#333,stroke-width:2px,color:#000
    style ASSETS fill:#99ff99,stroke:#333,stroke-width:2px,color:#000
    style STYLES fill:#99ff99,stroke:#333,stroke-width:2px,color:#000
    style API fill:#99ff99,stroke:#333,stroke-width:2px,color:#000
    
    style UNIT fill:#ffccff,stroke:#333,stroke-width:2px,color:#000
    style INTEGRATION fill:#ffccff,stroke:#333,stroke-width:2px,color:#000
    style E2E fill:#ffccff,stroke:#333,stroke-width:2px,color:#000
    style ACTIONS fill:#ffccff,stroke:#333,stroke-width:2px,color:#000
    style REDUCERS fill:#ffccff,stroke:#333,stroke-width:2px,color:#000
    style IMAGES fill:#ffccff,stroke:#333,stroke-width:2px,color:#000
    style ICONS fill:#ffccff,stroke:#333,stroke-width:2px,color:#000
    style FONTS fill:#ffccff,stroke:#333,stroke-width:2px,color:#000
    style BUILDS fill:#ffccff,stroke:#333,stroke-width:2px,color:#000
    style RELEASES fill:#ffccff,stroke:#333,stroke-width:2px,color:#000
    style SNAPSHOTS fill:#ffccff,stroke:#333,stroke-width:2px,color:#000
```
## 📂 Estructura General del Proyecto

### 📁 mi-proyecto/

Carpeta raíz del proyecto. Contiene todo el código fuente, configuraciones, documentación, scripts y artefactos generados durante el ciclo de vida del desarrollo.

---

## 🧠 Código Fuente

### 📁 src/

Contiene el código principal de la aplicación.

#### 📁 components/
Componentes reutilizables de interfaz de usuario (UI).
- Botones
- Modales
- Inputs
- Tablas
- Componentes compartidos

#### 📁 pages/
Pantallas o vistas principales de la aplicación.
- Login
- Dashboard
- Catálogos
- Formularios

#### 📁 services/
Servicios encargados de la comunicación con APIs y lógica de integración externa.

#### 📁 api/
Definición y configuración de endpoints, clientes HTTP, DTOs y mapeos.

#### 📁 hooks/
Hooks personalizados que encapsulan lógica reutilizable y manejo de estado local.

#### 📁 store/
Gestión de estado global de la aplicación.
- actions: definición de acciones
- reducers: manejo de cambios de estado

#### 📁 utils/
Funciones utilitarias y helpers comunes.
- Validaciones
- Formateo
- Constantes
- Funciones compartidas

#### 📁 styles/
Estilos globales del proyecto.
- CSS / SCSS
- Variables
- Temas
- Mixins

#### 📁 assets/
Recursos estáticos del proyecto.
- images: imágenes
- icons: íconos
- fonts: fuentes

---

## 🧪 Pruebas

### 📁 tests/

Estructura de pruebas automatizadas del proyecto.
- unit: pruebas unitarias
- integration: pruebas de integración
- e2e: pruebas end-to-end

---

## 🌐 Público y Documentación

### 📁 public/

Archivos públicos accesibles directamente desde el navegador.
- index.html
- favicon
- recursos estáticos

### 📁 docs/

Documentación técnica y funcional del proyecto.
- Arquitectura
- Decisiones técnicas
- Diagramas
- Manuales

---

## ⚙️ Configuración y Automatización

### 📁 config/

Archivos de configuración del proyecto.
- Variables de entorno
- Configuración de build
- Configuración de CI/CD

### 📁 scripts/

Scripts para tareas automatizadas.
- Build
- Deploy
- Limpieza
- Versionado

---

## 📦 Artefactos

### 📁 artifacts/

Carpeta destinada a los artefactos generados por los pipelines de integración continua (JFrog).
- builds: builds intermedios
- releases: versiones productivas
- snapshots: versiones en desarrollo

---

## 🛠️ Herramientas de Desarrollo

### 📁 tools/

Configuración de herramientas de calidad y pruebas.
- eslint: reglas de análisis estático
- prettier: formato de código
- jasmine: framework de pruebas

---

## ✅ Buenas Prácticas

- Separar claramente UI, lógica de negocio y servicios
- Mantener componentes pequeños y reutilizables
- Centralizar la comunicación con APIs
- Documentar cambios relevantes
- Mantener pruebas actualizadas
- Versionar correctamente los artefactos
