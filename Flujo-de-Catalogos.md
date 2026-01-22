```mermaid
   sequenceDiagram
    participant U as Usuario
    participant UI as Interfaz Web
    participant Auth as Servicio Auth
    participant Cat as Servicio Catálogos
    participant DB as Base de Datos

    Note over U,DB: FLUJO 1: CREAR CATÁLOGO

    U->>UI: Clic en "Nuevo Catálogo"
    UI->>U: Mostrar formulario
    U->>UI: Completar datos del catálogo
    UI->>Cat: POST /api/crear-catalogo
    Cat->>Auth: Validar token JWT
    Auth-->>Cat: Token válido
    Cat->>Cat: Validar datos
    Cat->>DB: INSERT INTO catalogos
    DB-->>Cat: Catálogo creado (ID)
    Cat-->>UI: 201 Created + datos
    UI->>U: Mostrar mensaje de éxito
    UI->>UI: Actualizar lista

    Note over U,DB: FLUJO 2: CREAR ELEMENTO

    U->>UI: Seleccionar catálogo
    UI->>Cat: GET /api/catalogos/{id}
    Cat->>Auth: Validar token JWT
    Auth-->>Cat: Token válido
    Cat->>DB: SELECT catálogo
    DB-->>Cat: Datos del catálogo
    Cat-->>UI: 200 OK + datos
    UI->>U: Mostrar catálogo
    U->>UI: Clic en "Nuevo Elemento"
    UI->>U: Mostrar formulario de elemento
    U->>UI: Completar datos del elemento
    UI->>Cat: POST /api/crear-elemento
    Cat->>Auth: Validar token JWT
    Auth-->>Cat: Token válido
    Cat->>Cat: Validar datos
    Cat->>DB: Verificar que catálogo existe
    DB-->>Cat: Catálogo válido
    Cat->>DB: INSERT INTO elementos
    DB-->>Cat: Elemento creado (ID)
    Cat-->>UI: 201 Created + datos
    UI->>U: Mostrar mensaje de éxito
    UI->>UI: Actualizar lista de elementos

    Note over U,DB: FLUJO 3: CREAR DESCRIPCIÓN

    U->>UI: Seleccionar elemento
    UI->>Cat: GET /api/elementos/{id}
    Cat->>Auth: Validar token JWT
    Auth-->>Cat: Token válido
    Cat->>DB: SELECT elemento
    DB-->>Cat: Datos del elemento
    Cat-->>UI: 200 OK + datos
    UI->>U: Mostrar detalle del elemento
    U->>UI: Clic en "Agregar Descripción"
    UI->>U: Mostrar editor de descripción
    U->>UI: Ingresar descripción
    UI->>Cat: POST /api/crear-descripcion
    Cat->>Auth: Validar token JWT
    Auth-->>Cat: Token válido
    Cat->>Cat: Validar datos
    Cat->>DB: Verificar que elemento existe
    DB-->>Cat: Elemento válido
    Cat->>DB: INSERT INTO descripciones
    DB-->>Cat: Descripción creada (ID)
    Cat-->>UI: 201 Created + datos
    UI->>U: Mostrar mensaje de éxito
    UI->>UI: Actualizar vista

    Note over U,DB: FLUJO 4: CREAR ORÍGENES

    U->>UI: Seleccionar elemento
    UI->>U: Mostrar detalle del elemento
    U->>UI: Clic en "Agregar Origen"
    UI->>U: Mostrar formulario de origen
    U->>UI: Completar datos del origen
    UI->>Cat: POST /api/crear-origenes
    Cat->>Auth: Validar token JWT
    Auth-->>Cat: Token válido
    Cat->>Cat: Validar datos
    Cat->>DB: Verificar que elemento existe
    DB-->>Cat: Elemento válido
    Cat->>DB: INSERT INTO origenes
    DB-->>Cat: Origen creado (ID)
    Cat-->>UI: 201 Created + datos
    UI->>U: Mostrar mensaje de éxito
    UI->>UI: Actualizar lista de orígenes

    Note over U,DB: MANEJO DE ERRORES

    alt Error de validación
        Cat-->>UI: 400 Bad Request
        UI->>U: Mostrar errores en formulario
    else Error de autenticación
        Auth-->>Cat: 401 Unauthorized
        Cat-->>UI: No autenticado
        UI->>U: Redirigir a login
    else Error de permisos
        Auth-->>Cat: 403 Forbidden
        Cat-->>UI: Sin permisos
        UI->>U: Mostrar mensaje de error
    else Recurso no encontrado
        DB-->>Cat: No existe
        Cat-->>UI: 404 Not Found
        UI->>U: Mostrar mensaje de error
    else Error de servidor
        Cat-->>UI: 500 Internal Server Error
        UI->>U: Mostrar mensaje genérico
    end
```