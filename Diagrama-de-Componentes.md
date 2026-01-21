# Diagrama de Componentes

Este documento describe la arquitectura del sistema a nivel de componentes, mostrando las capas, servicios y dependencias principales.

```mermaid
graph TB
    subgraph "Pantallas de Usuario"
        A[Pantalla de Login]
        B[Pantalla de Registro]
        C[Dashboard Principal]
        D[Pantalla de Perfil]
        E[Catálogo de Productos]
        F[Detalle de Producto]
        G[Carrito de Compras]
        H[Proceso de Pago]
        I[Historial de Pedidos]
        J[Configuración]
    end
    
    subgraph "Capa de Presentación"
        K[Load Balancer]
        L[Servidor Web/Nginx]
    end
    
    subgraph "Capa de Aplicación"
        M[API Gateway]
        N[Servicio de Autenticación]
        O[Servicio de Usuarios]
        P[Servicio de Productos]
        Q[Servicio de Pagos]
    end
    
    subgraph "Capa de Datos"
        R[(Base de Datos Principal<br/>PostgreSQL)]
        S[(Cache Redis)]
        T[(Base de Datos NoSQL<br/>MongoDB)]
    end
    
    subgraph "Servicios Externos"
        U[Sistema de Pagos<br/>Stripe]
        V[Servicio de Email<br/>SendGrid]
        W[Almacenamiento<br/>AWS S3]
    end
    
    A --> K
    B --> K
    C --> K
    D --> K
    E --> K
    F --> K
    G --> K
    H --> K
    I --> K
    J --> K
    
    K --> L
    L --> M
    
    M --> N
    M --> O
    M --> P
    M --> Q
    
    N --> R
    N --> S
    O --> R
    O --> S
    P --> T
    P --> S
    Q --> R
    
    Q --> U
    N --> V
    P --> W
    
    style A fill:#e1f5ff,stroke:#333,stroke-width:2px,color:#000
    style B fill:#e1f5ff,stroke:#333,stroke-width:2px,color:#000
    style C fill:#e1f5ff,stroke:#333,stroke-width:2px,color:#000
    style D fill:#e1f5ff,stroke:#333,stroke-width:2px,color:#000
    style E fill:#e1f5ff,stroke:#333,stroke-width:2px,color:#000
    style F fill:#e1f5ff,stroke:#333,stroke-width:2px,color:#000
    style G fill:#e1f5ff,stroke:#333,stroke-width:2px,color:#000
    style H fill:#e1f5ff,stroke:#333,stroke-width:2px,color:#000
    style I fill:#e1f5ff,stroke:#333,stroke-width:2px,color:#000
    style J fill:#e1f5ff,stroke:#333,stroke-width:2px,color:#000
    style K fill:#ffe1e1,stroke:#333,stroke-width:2px,color:#000
    style L fill:#ffe1e1,stroke:#333,stroke-width:2px,color:#000
    style M fill:#fff4e1,stroke:#333,stroke-width:2px,color:#000
    style N fill:#e1ffe1,stroke:#333,stroke-width:2px,color:#000
    style O fill:#e1ffe1,stroke:#333,stroke-width:2px,color:#000
    style P fill:#e1ffe1,stroke:#333,stroke-width:2px,color:#000
    style Q fill:#e1ffe1,stroke:#333,stroke-width:2px,color:#000
    style R fill:#f0e1ff,stroke:#333,stroke-width:2px,color:#000
    style S fill:#f0e1ff,stroke:#333,stroke-width:2px,color:#000
    style T fill:#f0e1ff,stroke:#333,stroke-width:2px,color:#000
```
1. ## Pantallas de Usuario

- ### Pantalla de Login  
  Permite al usuario autenticarse enviando credenciales al backend.

- ### Pantalla de Registro  
  Permite crear nuevas cuentas de usuario.

- ### Dashboard Principal  
  Vista inicial luego de iniciar sesión con información general.

- ### Pantalla de Perfil  
  Permite ver y editar datos personales.

- ### Catálogo de Productos  
  Muestra el listado completo de productos disponibles.

- ### Detalle de Producto  
  Presenta la información detallada de un producto.

- ### Carrito de Compras  
  Gestiona los productos seleccionados para compra.

- ### Proceso de Pago  
  Flujo para confirmar la orden y ejecutar el pago.

- ### Historial de Pedidos  
  Muestra las compras realizadas anteriormente.

- ### Configuración  
  Permite ajustar preferencias del usuario.

---

2. ## Capa de Presentación

- ### Load Balancer  
  Distribuye las solicitudes entre servidores web.

- ### Servidor Web / Nginx  
  Sirve el frontend y reenvía peticiones al API Gateway.

---

3. ## Capa de Aplicación

- ### API Gateway  
  Punto central de entrada a los microservicios.

- ### Servicio de Autenticación  
  Maneja login, tokens y sesiones.

- ### Servicio de Usuarios  
  Administra perfiles y datos personales.

- ### Servicio de Productos  
  Gestiona catálogo e inventario.

- ### Servicio de Pagos  
  Orquesta el proceso de pago.

---

4. ## Capa de Datos

- ### PostgreSQL  
  Base de datos principal.

- ### Redis  
  Cache de datos frecuentes y sesiones.

- ### MongoDB  
  Datos flexibles del catálogo.

---

5. ## Servicios Externos

- ### Stripe  
  Procesamiento de pagos.

- ### SendGrid  
  Envío de correos.

- ### AWS S3  
  Almacenamiento de archivos.

---

6. ## Flujo General

- El usuario interactúa con las pantallas.  
- Las solicitudes pasan por el Load Balancer y Nginx.  
- El API Gateway dirige la petición al servicio adecuado.