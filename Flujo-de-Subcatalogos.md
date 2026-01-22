```mermaid
sequenceDiagram
    participant U as Usuario
    participant UI as Interfaz Web
    participant Auth as Servicio Auth
    participant SubCat as Servicio Subcatálogos
    participant DB as Base de Datos

    Note over U,DB: FLUJO 1: CREAR SUBCATÁLOGO

    U->>UI: Seleccionar catálogo padre
    UI->>SubCat: GET /api/catalogos/{id}
    SubCat->>Auth: Validar token JWT
    Auth-->>SubCat: Token válido
    SubCat->>DB: SELECT catálogo
    DB-->>SubCat: Datos del catálogo
    SubCat-->>UI: 200 OK + datos
    UI->>U: Mostrar catálogo
    U->>UI: Clic en "Nuevo Subcatálogo"
    UI->>U: Mostrar formulario
    U->>UI: Completar datos del subcatálogo
    UI->>SubCat: POST /api/crear-subcatalogo
    SubCat->>Auth: Validar token JWT
    Auth-->>SubCat: Token válido
    SubCat->>SubCat: Validar datos
    SubCat->>DB: Verificar que catálogo padre existe
    DB-->>SubCat: Catálogo padre válido
    SubCat->>DB: INSERT INTO subcatalogos
    DB-->>SubCat: Subcatálogo creado (ID)
    SubCat-->>UI: 201 Created + datos
    UI->>U: Mostrar mensaje de éxito
    UI->>UI: Actualizar lista de subcatálogos

    Note over U,DB: FLUJO 2: CREAR ELEMENTO EN SUBCATÁLOGO

    U->>UI: Seleccionar subcatálogo
    UI->>SubCat: GET /api/subcatalogos/{id}
    SubCat->>Auth: Validar token JWT
    Auth-->>SubCat: Token válido
    SubCat->>DB: SELECT subcatálogo
    DB-->>SubCat: Datos del subcatálogo
    SubCat-->>UI: 200 OK + datos
    UI->>U: Mostrar subcatálogo
    U->>UI: Clic en "Nuevo Elemento"
    UI->>U: Mostrar formulario de elemento
    U->>UI: Completar datos del elemento
    UI->>SubCat: POST /api/crear-elemento
    SubCat->>Auth: Validar token JWT
    Auth-->>SubCat: Token válido
    SubCat->>SubCat: Validar datos
    SubCat->>DB: Verificar que subcatálogo existe
    DB-->>SubCat: Subcatálogo válido
    SubCat->>DB: INSERT INTO elementos
    DB-->>SubCat: Elemento creado (ID)
    SubCat-->>UI: 201 Created + datos
    UI->>U: Mostrar mensaje de éxito
    UI->>UI: Actualizar lista de elementos

    Note over U,DB: FLUJO 3: CREAR DESCRIPCIÓN

    U->>UI: Seleccionar elemento
    UI->>SubCat: GET /api/elementos/{id}
    SubCat->>Auth: Validar token JWT
    Auth-->>SubCat: Token válido
    SubCat->>DB: SELECT elemento
    DB-->>SubCat: Datos del elemento
    SubCat-->>UI: 200 OK + datos
    UI->>U: Mostrar detalle del elemento
    U->>UI: Clic en "Agregar Descripción"
    UI->>U: Mostrar editor de descripción
    U->>UI: Ingresar descripción
    UI->>SubCat: POST /api/crear-descripcion
    SubCat->>Auth: Validar token JWT
    Auth-->>SubCat: Token válido
    SubCat->>SubCat: Validar datos
    SubCat->>DB: Verificar que elemento existe
    DB-->>SubCat: Elemento válido
    SubCat->>DB: INSERT INTO descripciones
    DB-->>SubCat: Descripción creada (ID)
    SubCat-->>UI: 201 Created + datos
    UI->>U: Mostrar mensaje de éxito
    UI->>UI: Actualizar vista

    Note over U,DB: FLUJO 4: CREAR ORÍGENES

    U->>UI: Seleccionar elemento
    UI->>U: Mostrar detalle del elemento
    U->>UI: Clic en "Agregar Origen"
    UI->>U: Mostrar formulario de origen
    U->>UI: Completar datos del origen
    UI->>SubCat: POST /api/crear-origenes
    SubCat->>Auth: Validar token JWT
    Auth-->>SubCat: Token válido
    SubCat->>SubCat: Validar datos
    SubCat->>DB: Verificar que elemento existe
    DB-->>SubCat: Elemento válido
    SubCat->>DB: INSERT INTO origenes
    DB-->>SubCat: Origen creado (ID)
    SubCat-->>UI: 201 Created + datos
    UI->>U: Mostrar mensaje de éxito
    UI->>UI: Actualizar lista de orígenes

    Note over U,DB: MANEJO DE ERRORES

    alt Error de validación
        SubCat-->>UI: 400 Bad Request
        UI->>U: Mostrar errores en formulario
    else Error de autenticación
        Auth-->>SubCat: 401 Unauthorized
        SubCat-->>UI: No autenticado
        UI->>U: Redirigir a login
    else Error de permisos
        Auth-->>SubCat: 403 Forbidden
        SubCat-->>UI: Sin permisos
        UI->>U: Mostrar mensaje de error
    else Recurso no encontrado
        DB-->>SubCat: No existe
        SubCat-->>UI: 404 Not Found
        UI->>U: Mostrar mensaje de error
    else Error de servidor
        SubCat-->>UI: 500 Internal Server Error
        UI->>U: Mostrar mensaje genérico
    end
```