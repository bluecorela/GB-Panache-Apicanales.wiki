> Documentación de arquitectura según la **Guía Base para Crear la Wiki de Proyectos – Bluecore**.
> Alcance: **Canales** (BFF Mobile / Web) y **Backoffice** (gb-belp-mgmt), incluido el módulo de **transacciones programadas**.

| Campo | Valor |
|---|---|
| Proyecto | BELP – Banca en Línea Personas |
| Cliente | Global Bank Panamá |
| Arquitecto responsable | Domingo Camargo |
| Última actualización | 07/12/2026 |


**Convención de colores usada en todos los diagramas**

| Color | Significado |
|---|---|
| Gris | Canal / cliente |
| Rojo | Seguridad / borde privado / errores |
| Azul | Exposición (Controller, API Gateway, NLB) |
| Verde | Negocio / servicios |
| Morado | Contratos / core transversal |
| Amarillo | Persistencia |
| Naranja | Integración saliente / asincronía |
| Turquesa | Datos y configuración |

---

## Índice

1. [Vista Lógica](#1-vista-lógica)
   - 1.1 [Diagrama de Arquitectura de Alto Nivel](#11-diagrama-de-arquitectura-de-alto-nivel)
   - 1.2 [Diagrama de Componentes](#12-diagrama-de-componentes)
2. [Vista de Desarrollo](#2-vista-de-desarrollo)
   - 2.1 [Estructura de Carpetas](#21-estructura-de-carpetas)
   - 2.2 [Herramientas de Desarrollo](#22-herramientas-de-desarrollo)
3. [Vista de Procesos](#3-vista-de-procesos)
   - 3.1 [Diagramas de Secuencia](#31-diagramas-de-secuencia)
4. [Pendientes y observaciones](#4-pendientes-y-observaciones)

---

## 1. Vista Lógica

### 1.1 Diagrama de Arquitectura de Alto Nivel

#### 1.1.1 Canales – BFF Mobile / Web (`gb-belp-mobile-*` / `gb-belp-web-*`)

**Explicación.** La app cliente entra con un Bearer de ForgeRock y el header `Channel`. El tráfico pasa por un Custom Domain (ACM, stage `v1` por ambiente) hacia un **API Gateway REST privado** cuyo OpenAPI se genera con Terraform a partir de 7 specs. Cada request es validada por un **Lambda Authorizer** que verifica el token contra ForgeRock e inyecta el `userId`. Luego, vía **VPC Link + NLB** (puertos 9000–9007), llega a los microservicios Quarkus en ECS. Todos los servicios usan el core transversal `belp-common-utils-services` para salir hacia los sistemas externos.

| Capa | Contenido |
|---|---|
| 0 · Canal | App móvil / web BELP |
| 1 · Borde y seguridad | Custom Domain + ACM, API Gateway privado, Lambda Authorizer, NLB |
| 2 · Aplicación | `affiliation :9000`, `catalogue :9002`, `consolidated :9003`, `settings :9004`, `biometric :9005`, `kuara :9006` (solo Mobile), `payment :9007` |
| 3 · Core transversal | `ExternalApiClientHelper`, `CommonResponse`, `AppException`, `ErrorCatalog`, logging BAN08 |
| 4 · Integración saliente | EBanking GBStage (core bancario + fachada Jumio), Backoffice `belp-mgmt`, Kuara, Telered y DGI, ForgeRock, BioCatch |

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, system-ui, sans-serif','fontSize':'14px','lineColor':'#4A4E69','primaryTextColor':'#0B1C33','edgeLabelBackground':'#EDEDED','clusterBkg':'#F9F9FB','clusterBorder':'#616171'},'flowchart':{'curve':'basis','nodeSpacing':40,'rankSpacing':80}}}%%
flowchart LR
    subgraph L0["Capa 0 · Canal · app cliente"]
        direction TB
        APP(["App movil BELP<br/>Bearer ForgeRock<br/>header Channel MOBILE"])
    end

    subgraph L1["Capa 1 · Borde y seguridad · gb-belp-mobile-api + functions"]
        direction TB
        DOM["Custom Domain y ACM<br/>stage v1 por ambiente"]
        AGW["API Gateway REST privado<br/>OpenAPI generado por Terraform<br/>7 specs en apis"]
        AUTHZ["Lambda Authorizer<br/>valida token e inyecta userId<br/>"]
        NLB["Network Load Balancer<br/>VPC Link · puertos 9000 a 9007"]
    end

    subgraph L2["Capa 2 · Aplicacion · gb-belp-mobile-back sobre ECS"]
        direction TB
        AFF["affiliation :9000<br/>alta de cliente y productos"]
        CAT["catalogue :9002<br/>catalogos · promociones · avatares"]
        CON["consolidated :9003<br/>cuentas · tarjetas · cheques"]
        SET["settings :9004<br/>feature flags · terminos"]
        BIO["biometric :9005<br/>KYC y riesgo de sesion"]
        KUA["kuara :9006<br/>pagos por alias<br/>solo canal Mobile"]
        TRX["payment :9007<br/>pagos y transferencias"]
    end

    subgraph L3["Capa 3 · Core transversal · belp-common-utils-services"]
        direction TB
        CORE["ExternalApiClientHelper<br/>CommonResponse · AppException<br/>ErrorCatalog · logging BAN08"]
    end

    subgraph L4["Capa 4 · Integracion saliente"]
        direction TB
        EBANK["EBanking GBStage<br/>core bancario<br/>fachada de Jumio"]
        BOFF["Backoffice belp-mgmt<br/>logs de auditoria y correo"]
        KUAX["Kuara<br/>red de pagos por alias"]
        TELE["Telered y DGI<br/>servicios y tributos"]
        FROCK["ForgeRock<br/>identidad y sesion"]
        BCATCH["BioCatch<br/>riesgo conductual"]
    end

    APP --> DOM
    DOM --> AGW
    AGW -->|"&nbsp;&nbsp;AUTORIZA&nbsp;&nbsp;"| AUTHZ
    AGW --> NLB
    NLB --> AFF & CAT & CON & SET & BIO & KUA & TRX
    AFF & CAT & CON & BIO & KUA & TRX --> CORE
    CORE --> EBANK & BOFF & KUAX & TELE & BCATCH & FROCK
    AUTHZ --> FROCK

    classDef canal fill:#e4e6ee,stroke:#4a4e69,stroke-width:1.5px,color:#0b1c33
    classDef sec fill:#ffd9de,stroke:#a32236,stroke-width:1.5px,color:#0b1c33
    classDef ctrl fill:#cfe3ff,stroke:#1f4e8c,stroke-width:1.5px,color:#0b1c33
    classDef svc fill:#d3f2df,stroke:#1c6b42,stroke-width:1.5px,color:#0b2618
    classDef cfg fill:#ffddc7,stroke:#9a4f1c,stroke-width:1.5px,color:#331705
    classDef dto fill:#efe0ff,stroke:#6b3a9c,stroke-width:1.5px,color:#25103d

    class APP canal
    class AUTHZ sec
    class DOM,AGW,NLB ctrl
    class AFF,CAT,CON,SET,BIO,KUA,TRX svc
    class CORE dto
    class EBANK,BOFF,KUAX,TELE,FROCK,BCATCH cfg

    style L0 fill:#f9f9fb,stroke:#616171,stroke-width:1px
    style L1 fill:#f9f9fb,stroke:#616171,stroke-width:1px
    style L2 fill:#f9f9fb,stroke:#616171,stroke-width:1px
    style L3 fill:#f9f9fb,stroke:#616171,stroke-width:1px
    style L4 fill:#f9f9fb,stroke:#616171,stroke-width:1px
```

#### 1.1.2 Backoffice – `gb-belp-mgmt-*`

**Explicación.** Dos tipos de entrada: el **operador de negocio** desde el frontend Angular (autenticado con JWT de Entra ID) y los **disparadores programados** (EventBridge → Lambda invoker → NLB `:9002`). El API Gateway valida con un Lambda Authorizer (JWT + rol por endpoint + sesión) y enruta por NLB a 5 microservicios Quarkus. La persistencia está centralizada en `gb-belp-mgmt-entities` (esquemas `mdl01..mdl06` en Aurora MySQL). La asincronía de salida (correo y procesamiento de pagos) va por SQS + Lambdas.

| Capa | Contenido |
|---|---|
| 0 · Canales y disparadores | Operador, Frontend Angular, EventBridge, Lambda invoker |
| 1 · Exposición y seguridad (`gb-belp-mgmt-api`) | Custom Domain + ACM, API Gateway REST, Lambda Authorizer, NLB |
| 2 · Aplicación (`gb-belp-mgmt-back`) | `catalog :9000`, `product :9001`, `client :9002`, `request :9003`, `employee :9004` |
| 3 · Dominio y persistencia (`gb-belp-mgmt-entities`) | Repositories `mdl01..mdl06`, `GenericDynamicQueryBuilder`, Request Inbox, entidades JPA |
| 4 · Core transversal (`core-utils` + `core-parent`) | `ResponseMapper`, `ExceptionHandlerUtils`, `ExternalApiClientHelper` (Vert.x, pool 200), utilidades AWS |
| 5 · Asincronía saliente (`gb-belp-mgmt-functions`) | SQS email + DLQ → Lambda send-email → SES; SQS payment-processing + DLQ; Lambda catalogue-cache-invalidator |
| 6 · Datos y configuración | Aurora RDS MySQL, DynamoDB (`scheduled-payments`, `http-codes`), S3 (imports CSV), SSM, Secrets Manager |

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, system-ui, sans-serif','fontSize':'14px','lineColor':'#4A4E69','primaryTextColor':'#0B1C33','edgeLabelBackground':'#EDEDED','clusterBkg':'#F9F9FB','clusterBorder':'#616171'},'flowchart':{'curve':'basis','nodeSpacing':40,'rankSpacing':85}}}%%
flowchart LR
    subgraph L0["Capa 0 · Canales y disparadores"]
        direction TB
        OPER(["Operador de negocio<br/>Global Bank"])
        FE["Frontend Backoffice<br/>Angular · CORS_ORIGIN"]
        EB["EventBridge Rules<br/>cron tx programadas<br/>pago.daily"]
        LINV["Lambda invoker<br/>urllib3 · NLB_URL"]
    end

    subgraph L1["Capa 1 · Exposicion y Seguridad · gb-belp-mgmt-api"]
        direction TB
        DOM["Custom Domain + ACM<br/>stage por ambiente"]
        APIGW["API Gateway REST<br/>OpenAPI catalog client<br/>employee product request"]
        AUTHZ["Lambda Authorizer<br/>JWT Entra ID · JWKS<br/>rol por endpoint · sesion"]
        NLB["Network Load Balancer<br/>infra/load-balancer"]
    end

    subgraph L2["Capa 2 · Aplicacion · gb-belp-mgmt-back · Quarkus sobre ECS"]
        direction TB
        CAT["catalog :9000<br/>Catalog Subcatalog<br/>Element Origin"]
        PRD["product :9001<br/>Product SubProduct"]
        CLI["client :9002<br/>Client Roles Permisos<br/>Pagos Tx programadas"]
        REQ["request :9003<br/>Request Progress Email<br/>Approval Coordinator"]
        EMP["employee :9004<br/>Employee Role Branch"]
    end

    subgraph L3["Capa 3 · Dominio y Persistencia · gb-belp-mgmt-entities"]
        direction TB
        REPO["Repositories mdl01..mdl06<br/>EntityRepositoryImpl"]
        QRY["GenericDynamicQueryBuilder<br/>QueryField · ServiceExecutor"]
        INBOX["Request Inbox<br/>MessageResolver · Builders<br/>ImpactedEntityResolver"]
        ENT["Entities JPA · Hibernate<br/>mdl01 Client · mdl02 Employee<br/>mdl03 Product · mdl04 Catalog<br/>mdl05 Branch · mdl06 Request"]
    end

    subgraph L4["Capa 4 · Core transversal · core-utils + core-parent"]
        direction TB
        RESP["ResponseMapper · GeneralResponse<br/>HttpCodes · ResponseStatusCode"]
        EXC["ExceptionHandlerUtils · AppException<br/>ExceptionMappers JAX-RS"]
        EXTC["ExternalApiClientHelper<br/>Vert.x WebClient · pool 200"]
        AWSU["AwsSecretsManager · UploadService<br/>S3DownloadService · DynamoDbClientUtils"]
    end

    subgraph L5["Capa 5 · Asincronia saliente · gb-belp-mgmt-functions"]
        direction TB
        SQSE["SQS email + DLQ"]
        LSEND["Lambda send-email"]
        SES["Amazon SES"]
        SQSP["SQS payment-processing + DLQ"]
        LCACHE["Lambda catalogue-cache-invalidator"]
    end

    subgraph L6["Capa 6 · Datos y Configuracion"]
        direction TB
        RDS[("Aurora RDS MySQL<br/>esquema mdl01..mdl06")]
        DYN[("DynamoDB<br/>scheduled-payments · http-codes")]
        S3[("S3<br/>imports CSV")]
        SSM[["SSM Parameter Store"]]
        SEC[["Secrets Manager"]]
    end

    OPER --> FE --> DOM --> APIGW
    APIGW -->|"authorize"| AUTHZ
    APIGW --> NLB
    EB --> LINV -->|"HTTP :9002"| NLB
    AUTHZ -.->|"valida empleado y rol"| EMP

    NLB --> CAT & PRD & CLI & REQ & EMP

    CAT & PRD & CLI & EMP --> REPO
    REQ --> INBOX --> REPO
    REPO --> QRY
    REPO --> ENT

    CLI --> EXTC
    REQ --> EXTC
    CAT --> AWSU
    REQ --> RESP
    REPO --> EXC

    REQ --> SQSE
    CLI --> SQSE
    SQSE --> LSEND --> SES
    CLI --> SQSP
    CAT -.->|"invalida cache"| LCACHE

    ENT --> RDS
    AWSU --> DYN & S3 & SEC
    EXTC -.-> SSM

    classDef canal fill:#E4E6EE,stroke:#4A4E69,stroke-width:1.5px,color:#0B1C33
    classDef seguridad fill:#FFD9DE,stroke:#A32236,stroke-width:1.5px,color:#0B1C33
    classDef exposicion fill:#CFE3FF,stroke:#184C8E,stroke-width:1.5px,color:#0B1C33
    classDef negocio fill:#D3F2DF,stroke:#1B6B43,stroke-width:1.5px,color:#0B1C33
    classDef contrato fill:#EFE0FF,stroke:#6E3DA1,stroke-width:1.5px,color:#0B1C33
    classDef persistencia fill:#FDF0C8,stroke:#886B19,stroke-width:1.5px,color:#0B1C33
    classDef integracion fill:#FFDDC7,stroke:#9A4F1B,stroke-width:1.5px,color:#0B1C33
    classDef datos fill:#CFF3F0,stroke:#0F6B63,stroke-width:1.5px,color:#0B1C33

    class OPER,FE canal
    class EB,LINV integracion
    class AUTHZ seguridad
    class DOM,APIGW,NLB exposicion
    class CAT,PRD,CLI,REQ,EMP negocio
    class ENT,INBOX contrato
    class REPO,QRY persistencia
    class RESP,EXC,EXTC,AWSU integracion
    class SQSE,LSEND,SES,SQSP,LCACHE integracion
    class RDS,DYN,S3,SSM,SEC datos

    style L0 fill:#F9F9FB,stroke:#616171,stroke-width:1px
    style L1 fill:#F9F9FB,stroke:#616171,stroke-width:1px
    style L2 fill:#F9F9FB,stroke:#616171,stroke-width:1px
    style L3 fill:#F9F9FB,stroke:#616171,stroke-width:1px
    style L4 fill:#F9F9FB,stroke:#616171,stroke-width:1px
    style L5 fill:#F9F9FB,stroke:#616171,stroke-width:1px
    style L6 fill:#F9F9FB,stroke:#616171,stroke-width:1px
```

---

### 1.2 Diagrama de Componentes

#### 1.2.1 Componentes internos de un microservicio – Canales (Mobile / Web)

**Explicación.** Patrón por dominio dentro de cada servicio de `gb-belp-mobile-back/services`. El **Controller** recibe el `dto/internal` y retorna `Uni<CommonResponse<T>>`; el **Service** orquesta, valida y mapea con un **Mapper estático** hacia el `dto/external` (contrato del banco); el **Repository** es quien llama a la fachada `externalapi` y a los clientes AWS. Está **prohibido** que el Controller llame al Repository y que el Service llame directamente a la fachada externa.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, system-ui, sans-serif','fontSize':'14px','lineColor':'#4A4E69','primaryTextColor':'#0B1C33','edgeLabelBackground':'#EDEDED','clusterBkg':'#F9F9FB','clusterBorder':'#616171'},'flowchart':{'curve':'basis','nodeSpacing':40,'rankSpacing':80}}}%%
flowchart LR
    IN(["Request HTTP<br/>/api/ruta<br/>X-User-Id · X-Channel"])

    subgraph C1["Capa 1 · Controller · controller"]
        direction TB
        CTRL["Domain Controller<br/>@Path @Blocking<br/>retorna Uni CommonResponse T"]
    end

    subgraph C2["Capa 2 · Service · service"]
        direction TB
        ISVC["IDomainService<br/>interfaz"]
        SVCI["DomainServiceImpl<br/>@ApplicationScoped<br/>orquesta · valida · mapea"]
    end

    subgraph C3["Contratos · dto y mapper"]
        direction TB
        DINT["dto/internal<br/>contrato publico de la API"]
        MAP["DomainMapper<br/>estatico · no instanciable<br/>toExternal / fromExternal"]
        DEXT["dto/external<br/>contrato del banco"]
    end

    subgraph C4["Capa 3 · Repository · repository"]
        direction TB
        IREP["IDomainRepository<br/>interfaz"]
        REPI["DomainRepositoryImpl<br/>@ApplicationScoped<br/>@PostConstruct fetchParameters"]
    end

    subgraph C5["Capa 4 · Integracion · externalapi"]
        direction TB
        EAC["ExternalApiConfiguration<br/>ExternalConfiguration<br/>fachada HTTP saliente"]
        HELP["ExternalApiClientHelper<br/>shared lib"]
        AWSP["AwsClientProducer<br/>SqsProducer"]
    end

    subgraph C6["Transversal · config y utils"]
        direction TB
        CFG["ParameterStoreConfig<br/>StaticConfigProperties<br/>ChannelHeadersOASFilter"]
        ERR["CustomExceptionMapper<br/>AppException · HttpCodesRegisters"]
    end

    subgraph C7["Destino"]
        direction TB
        EXTS["EBanking · Backoffice<br/>Kuara · Telered · DGI"]
        AWSS[("DynamoDB · SQS · S3<br/>SSM · Secrets Manager")]
    end

    IN --> CTRL
    CTRL --> ISVC
    ISVC -.->|"&nbsp;&nbsp;implementa&nbsp;&nbsp;"| SVCI
    CTRL -.->|"&nbsp;&nbsp;recibe&nbsp;&nbsp;"| DINT
    SVCI --> MAP
    MAP --> DEXT
    SVCI --> IREP
    IREP -.->|"&nbsp;&nbsp;implementa&nbsp;&nbsp;"| REPI
    DEXT -.->|"&nbsp;&nbsp;viaja a&nbsp;&nbsp;"| EAC
    REPI --> EAC
    REPI --> AWSP
    EAC --> HELP
    REPI --> CFG
    SVCI -.->|"&nbsp;&nbsp;lanza&nbsp;&nbsp;"| ERR
    REPI -.->|"&nbsp;&nbsp;lanza&nbsp;&nbsp;"| ERR
    HELP --> EXTS
    AWSP --> AWSS
    CFG -.->|"&nbsp;&nbsp;lee&nbsp;&nbsp;"| AWSS

    CTRL -.->|"&nbsp;&nbsp;PROHIBIDO&nbsp;&nbsp;"| IREP
    SVCI -.->|"&nbsp;&nbsp;PROHIBIDO&nbsp;&nbsp;"| EAC

    classDef canal fill:#e4e6ee,stroke:#4a4e69,stroke-width:1.5px,color:#0b1c33
    classDef sec fill:#ffd9de,stroke:#a32236,stroke-width:1.5px,color:#0b1c33
    classDef ctrl fill:#cfe3ff,stroke:#1f4e8c,stroke-width:1.5px,color:#0b1c33
    classDef svc fill:#d3f2df,stroke:#1c6b42,stroke-width:1.5px,color:#0b2618
    classDef repo fill:#fdf0c8,stroke:#8a6d1f,stroke-width:1.5px,color:#2e2205
    classDef cfg fill:#ffddc7,stroke:#9a4f1c,stroke-width:1.5px,color:#331705
    classDef dto fill:#efe0ff,stroke:#6b3a9c,stroke-width:1.5px,color:#25103d
    classDef data fill:#cff3f0,stroke:#0f6b63,stroke-width:1.5px,color:#0b1c33

    class IN canal
    class CTRL ctrl
    class ISVC,SVCI svc
    class DINT,MAP,DEXT dto
    class IREP,REPI repo
    class EAC,HELP,AWSP cfg
    class CFG canal
    class ERR sec
    class EXTS cfg
    class AWSS data

    style C1 fill:#f9f9fb,stroke:#616171,stroke-width:1px
    style C2 fill:#f9f9fb,stroke:#616171,stroke-width:1px
    style C3 fill:#f9f9fb,stroke:#616171,stroke-width:1px
    style C4 fill:#f9f9fb,stroke:#616171,stroke-width:1px
    style C5 fill:#f9f9fb,stroke:#616171,stroke-width:1px
    style C6 fill:#f9f9fb,stroke:#616171,stroke-width:1px
    style C7 fill:#f9f9fb,stroke:#616171,stroke-width:1px
```

#### 1.2.2 Componentes internos de un microservicio – Backoffice

**Explicación.** Mismo patrón en capas que en Canales, con dos diferencias: el Repository vive en el módulo compartido `gb-belp-mgmt-entities` (uno por esquema `mdlXX`, usando `GenericDynamicQueryBuilder`), y el servicio `request` añade un `RequestApprovalCoordinator` con handlers por dominio. Aquí el **Service** sí invoca `ExternalApiClientHelper` y `SqsProducer`; el Controller sigue sin poder tocar Repository ni la fachada externa. Los errores se resuelven con `ExceptionMappers` según el catálogo de códigos **BELM**.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, system-ui, sans-serif','fontSize':'14px','lineColor':'#4A4E69','primaryTextColor':'#0B1C33','edgeLabelBackground':'#EDEDED','clusterBkg':'#F9F9FB','clusterBorder':'#616171'},'flowchart':{'curve':'basis','nodeSpacing':45,'rankSpacing':80}}}%%
flowchart LR
    IN(["Request HTTP<br/>/api/..."])

    subgraph C1["Capa 1 · Controller"]
        direction TB
        CTRL["XxxController<br/>@Path @Blocking<br/>valida entrada<br/>retorna GeneralResponse"]
    end

    subgraph C2["Capa 2 · Service"]
        direction TB
        ISVC["XxxService<br/>interfaz"]
        SVC["XxxServiceImpl<br/>@ApplicationScoped<br/>orquesta · valida · mapea"]
        COORD["RequestApprovalCoordinator<br/>+ Handlers por dominio<br/>solo request"]
    end

    subgraph C3["Contratos · commons/dto · entities"]
        direction TB
        DTO["dto interno<br/>XxxAddRequest · XxxSearchRequest<br/>contrato publico de la API"]
        MAP["Mappers estaticos<br/>CatalogMapper · ProductMapper<br/>toEntity / toDto"]
        EDTO["dto externo<br/>contrato del banco"]
    end

    subgraph C4["Capa 3 · Repository · gb-belp-mgmt-entities"]
        direction TB
        IREPO["XxxRepository<br/>interfaz mdlXX"]
        REPOI["XxxRepositoryImpl<br/>@ApplicationScoped<br/>GenericDynamicQueryBuilder"]
    end

    subgraph C5["Capa 4 · Integracion · core-utils"]
        direction TB
        EXTCFG["ExternalApiClientHelper<br/>fachada HTTP saliente"]
        SQSP["SqsProducer<br/>AwsClientProducer"]
        AWSH["UploadService · S3DownloadService<br/>AwsSecretsManager"]
    end

    subgraph C6["Transversal · config · utils · exceptions"]
        direction TB
        CFG["ParameterStoreConfig<br/>StaticConfigProperties<br/>AwsConfigSourceFactory"]
        ERR["ExceptionMappers<br/>catalogo de codigos BELM"]
    end

    IN --> CTRL --> ISVC
    ISVC -.->|"implementa"| SVC
    SVC --> COORD
    CTRL -->|"recibe"| DTO
    SVC --> MAP --> EDTO
    EDTO -.->|"viaja a"| EXTCFG
    SVC --> IREPO
    IREPO -.->|"implementa"| REPOI
    REPOI --> AWSH
    SVC --> SQSP
    SVC --> EXTCFG
    CTRL --> CFG
    SVC -.->|"lanza"| ERR
    REPOI -.->|"lanza"| ERR
    CTRL -.->|"  PROHIBIDO  "| IREPO
    CTRL -.->|"  PROHIBIDO  "| EXTCFG

    classDef canal fill:#E4E6EE,stroke:#4A4E69,stroke-width:1.5px,color:#0B1C33
    classDef exposicion fill:#CFE3FF,stroke:#184C8E,stroke-width:1.5px,color:#0B1C33
    classDef negocio fill:#D3F2DF,stroke:#1B6B43,stroke-width:1.5px,color:#0B1C33
    classDef contrato fill:#EFE0FF,stroke:#6E3DA1,stroke-width:1.5px,color:#0B1C33
    classDef persistencia fill:#FDF0C8,stroke:#886B19,stroke-width:1.5px,color:#0B1C33
    classDef integracion fill:#FFDDC7,stroke:#9A4F1B,stroke-width:1.5px,color:#0B1C33
    classDef seguridad fill:#FFD9DE,stroke:#A32236,stroke-width:1.5px,color:#0B1C33

    class IN canal
    class CTRL exposicion
    class ISVC,SVC,COORD negocio
    class DTO,MAP,EDTO contrato
    class IREPO,REPOI persistencia
    class EXTCFG,SQSP,AWSH integracion
    class CFG canal
    class ERR seguridad

    style C1 fill:#F9F9FB,stroke:#616171,stroke-width:1px
    style C2 fill:#F9F9FB,stroke:#616171,stroke-width:1px
    style C3 fill:#F9F9FB,stroke:#616171,stroke-width:1px
    style C4 fill:#F9F9FB,stroke:#616171,stroke-width:1px
    style C5 fill:#F9F9FB,stroke:#616171,stroke-width:1px
    style C6 fill:#F9F9FB,stroke:#616171,stroke-width:1px
```

#### 1.2.3 Lambda Authorizer – Canales (Mobile / Web)

**Explicación.** Authorizer tipo `REQUEST` con identity source `Authorization`. Valida el formato Bearer (si falta → `FRE401`). Con `auth-type = oauth` hace POST al introspect de ForgeRock; por defecto usa la cookie `iPlanetDirectoryPro` con hasta 2 reintentos. Registra la sesión de forma asíncrona (HMAC de `userId` + token con la sal de Secrets Manager, en DynamoDB `belp-mobile-auth-sessions` con TTL de 30 días). La política `Allow` pasa `userId` en el contexto y la integración VPC Link inyecta `X-User-Id` y `X-Channel` hacia el microservicio. TTL de caché del authorizer: 240 s.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, system-ui, sans-serif','fontSize':'14px','lineColor':'#4A4E69','primaryTextColor':'#0B1C33','edgeLabelBackground':'#EDEDED','clusterBkg':'#F9F9FB','clusterBorder':'#616171'},'flowchart':{'curve':'basis','nodeSpacing':40,'rankSpacing':80}}}%%
flowchart LR
    subgraph A0["Capa 0 · Canal"]
        direction TB
        CLI(["App movil BELP<br/>Authorization Bearer<br/>Customer-Id · auth-type"])
    end

    subgraph A1["Capa 1 · Borde · gb-belp-mobile-api"]
        direction TB
        AGWA["API Gateway REST<br/>authorizer tipo REQUEST<br/>identity source Authorization"]
    end

    subgraph A2["Capa 2 · Authorizer · gb-belp-mobile-functions"]
        direction TB
        H1["Lee y valida el header<br/>formato Bearer<br/>si falta responde FRE401"]
        H2["Rama auth-type oauth<br/>POST a belp introspect"]
        H3["Rama por defecto<br/>Cookie iPlanetDirectoryPro<br/>reintento hasta 2 veces"]
        H4["trackSession asincrono<br/>HMAC de userId y token"]
    end

    subgraph A3["Capa 3 · Identidad y estado"]
        direction TB
        FR["ForgeRock Pgateway<br/>introspect · campo active"]
        SECA[["Secrets Manager<br/>auth-hash-salt"]]
        DDBA[("DynamoDB<br/>belp-mobile-auth-sessions<br/>TTL 30 dias")]
    end

    subgraph A4["Capa 4 · Decision"]
        direction TB
        POL["generatePolicy<br/>Allow o Deny<br/>context userId"]
    end

    subgraph A5["Capa 5 · Destino"]
        direction TB
        INT["Integracion VPC Link<br/>inyecta X-User-Id y X-Channel<br/>desde context authorizer"]
        SVCX["Microservicio destino<br/>NLB puerto del servicio"]
        DENY["Respuesta 401<br/>codigo FRE401"]
    end

    CLI --> AGWA
    AGWA --> H1
    H1 --> H2 & H3
    H2 --> FR
    H3 --> FR
    H2 --> H4
    H4 --> SECA
    H4 --> DDBA
    FR --> POL
    POL --> INT
    POL --> DENY
    INT --> SVCX

    classDef canal fill:#e4e6ee,stroke:#4a4e69,stroke-width:1.5px,color:#0b1c33
    classDef sec fill:#ffd9de,stroke:#a32236,stroke-width:1.5px,color:#0b1c33
    classDef ctrl fill:#cfe3ff,stroke:#1f4e8c,stroke-width:1.5px,color:#0b1c33
    classDef svc fill:#d3f2df,stroke:#1c6b42,stroke-width:1.5px,color:#0b2618
    classDef cfg fill:#ffddc7,stroke:#9a4f1c,stroke-width:1.5px,color:#331705
    classDef data fill:#cff3f0,stroke:#0f6b63,stroke-width:1.5px,color:#0b1c33

    class CLI canal
    class AGWA ctrl
    class H1,H2,H3,H4 sec
    class FR cfg
    class SECA,DDBA data
    class POL sec
    class INT ctrl
    class SVCX svc
    class DENY sec

    style A0 fill:#f9f9fb,stroke:#616171,stroke-width:1px
    style A1 fill:#f9f9fb,stroke:#616171,stroke-width:1px
    style A2 fill:#f9f9fb,stroke:#616171,stroke-width:1px
    style A3 fill:#f9f9fb,stroke:#616171,stroke-width:1px
    style A4 fill:#f9f9fb,stroke:#616171,stroke-width:1px
    style A5 fill:#f9f9fb,stroke:#616171,stroke-width:1px
```

#### 1.2.4 Lambda Authorizer – Backoffice

**Explicación.** El frontend envía un JWT de **Entra ID**. El handler valida la firma contra el endpoint JWKS (`jwt_manager`), busca al empleado y valida su rol para el endpoint invocado (`employee_client` → servicio `employee :9004`) y registra la sesión (`session_manager`). Con eso, `generate_policy` devuelve `Allow`/`Deny` más el contexto de autenticación que recibe el microservicio Quarkus.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, system-ui, sans-serif','fontSize':'14px','lineColor':'#4A4E69','primaryTextColor':'#0B1C33','edgeLabelBackground':'#EDEDED','clusterBkg':'#F9F9FB','clusterBorder':'#616171'},'flowchart':{'curve':'basis','nodeSpacing':45,'rankSpacing':80}}}%%
flowchart LR
    FE(["Frontend<br/>Authorization: Bearer JWT"])

    subgraph A1["Borde"]
        direction TB
        GW["API Gateway REST"]
    end

    subgraph A2["Lambda Authorizer · functions/authorizer"]
        direction TB
        H["lambda_handler<br/>auth_context.reset"]
        JWT["jwt_manager<br/>validate_token"]
        ECL["employee_client<br/>search_employee<br/>validate_access_endpoint"]
        SESS["session_manager<br/>track_session"]
        POL["utils.generate_policy<br/>Allow / Deny + context"]
    end

    subgraph A3["Proveedores de identidad y datos"]
        direction TB
        JWKS["Entra ID<br/>endpoint JWKS"]
        EMPS["employee :9004<br/>busqueda de empleado<br/>validacion de rol"]
    end

    subgraph A4["Destino"]
        direction TB
        SVC["Microservicio Quarkus<br/>ECS · recibe auth context"]
    end

    FE --> GW -->|"invoca authorizer"| H
    H --> JWT --> JWKS
    H --> ECL --> EMPS
    H --> SESS
    JWT --> POL
    ECL --> POL
    SESS --> POL
    POL -->|"Allow / Deny"| GW
    GW -->|"request + auth context"| SVC

    classDef canal fill:#E4E6EE,stroke:#4A4E69,stroke-width:1.5px,color:#0B1C33
    classDef exposicion fill:#CFE3FF,stroke:#184C8E,stroke-width:1.5px,color:#0B1C33
    classDef seguridad fill:#FFD9DE,stroke:#A32236,stroke-width:1.5px,color:#0B1C33
    classDef negocio fill:#D3F2DF,stroke:#1B6B43,stroke-width:1.5px,color:#0B1C33
    classDef integracion fill:#FFDDC7,stroke:#9A4F1B,stroke-width:1.5px,color:#0B1C33

    class FE canal
    class GW exposicion
    class H,JWT,ECL,SESS,POL seguridad
    class JWKS,EMPS integracion
    class SVC negocio

    style A1 fill:#F9F9FB,stroke:#616171,stroke-width:1px
    style A2 fill:#F9F9FB,stroke:#616171,stroke-width:1px
    style A3 fill:#F9F9FB,stroke:#616171,stroke-width:1px
    style A4 fill:#F9F9FB,stroke:#616171,stroke-width:1px
```

#### 1.2.5 Gobernanza de dependencias entre capas

**Explicación.** Las dependencias permitidas van **siempre hacia abajo**: Borde → Aplicación → Core transversal → Integración saliente → Datos y configuración. La Aplicación solo alcanza la integración saliente **a través del Repository**. Acoplamientos prohibidos:

- Un Controller no llama a un Repository ni a la fachada externa.
- Un Service no hace HTTP directo ni consulta DynamoDB.
- La Capa 3 (core transversal) no depende de la Capa 2.
- Un servicio no lee las tablas ni el estado de otro servicio.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, system-ui, sans-serif','fontSize':'14px','lineColor':'#4A4E69','primaryTextColor':'#0B1C33','edgeLabelBackground':'#EDEDED','clusterBkg':'#F9F9FB','clusterBorder':'#616171'},'flowchart':{'curve':'basis','nodeSpacing':40,'rankSpacing':80}}}%%
flowchart TB
    subgraph PERM["Dependencias permitidas · siempre hacia abajo"]
        direction TB
        D1["Capa 1 · Borde y seguridad<br/>gb-belp-mobile-api<br/>gb-belp-mobile-functions"]
        D2["Capa 2 · Aplicacion<br/>gb-belp-mobile-back/services"]
        D3["Capa 3 · Core transversal<br/>belp-common-utils-services"]
        D4["Capa 4 · Integracion saliente<br/>externalapi · SqsProducer"]
        D5["Capa 5 · Datos y configuracion<br/>SSM · DynamoDB · S3 · SQS · SES"]
    end

    subgraph VETO["Acoplamientos prohibidos por Gobernanza"]
        direction TB
        X1["Un Controller no llama<br/>Repository ni fachada externa"]
        X2["Un Service no hace HTTP directo<br/>ni consulta DynamoDB"]
        X3["La Capa 3 no depende<br/>de la Capa 2"]
        X4["Un servicio no lee las tablas<br/>ni el estado de otro servicio"]
    end

    D1 --> D2
    D2 --> D3
    D3 --> D4
    D4 --> D5
    D2 -->|"&nbsp;&nbsp;VIA REPO&nbsp;&nbsp;"| D4

    X1 ~~~ X2 ~~~ X3 ~~~ X4
    D5 ~~~ X1

    classDef ctrl fill:#cfe3ff,stroke:#1f4e8c,stroke-width:1.5px,color:#0b1c33
    classDef svc fill:#d3f2df,stroke:#1c6b42,stroke-width:1.5px,color:#0b2618
    classDef dto fill:#efe0ff,stroke:#6b3a9c,stroke-width:1.5px,color:#25103d
    classDef cfg fill:#ffddc7,stroke:#9a4f1c,stroke-width:1.5px,color:#331705
    classDef data fill:#cff3f0,stroke:#0f6b63,stroke-width:1.5px,color:#0b1c33
    classDef sec fill:#ffd9de,stroke:#a32236,stroke-width:1.5px,color:#0b1c33

    class D1 ctrl
    class D2 svc
    class D3 dto
    class D4 cfg
    class D5 data
    class X1,X2,X3,X4,X5 sec

    style PERM fill:#f9f9fb,stroke:#616171,stroke-width:1px
    style VETO fill:#f9f9fb,stroke:#616171,stroke-width:1px
```

---

## 2. Vista de Desarrollo

### 2.1 Estructura de Carpetas

#### 2.1.1 Repositorios (Bitbucket `globalbankcorporation`)

| Ámbito | Repositorio | Responsabilidad |
|---|---|---|
| Canal Mobile | `gb-belp-mobile-api` | Terraform del API Gateway: `api-gw`, `authorizer`, `endpoints` (specs en `apis/*.yml`) |
| Canal Mobile | `gb-belp-mobile-back` | Microservicios Quarkus (`services/…`) |
| Canal Mobile | `gb-belp-mobile-functions` | Lambdas (authorizer, etc.) |
| Canal Mobile | `gb-belp-mobile-infra` | Terraform de infraestructura base |
| Canal Web | `gb-belp-web-api` · `-back` · `-functions` · `-infra` | Misma estructura que Mobile |
| Compartido | `commons-core-parent` (`belp-parent`) | POM padre (versión actual en el diagrama: 1.0.167) |
| Compartido | `core-utils` (`belp-common-utils-services`) | Core transversal: respuestas, errores, cliente HTTP, utilidades AWS |
| Backoffice | `gb-belp-mgmt-api` | API Gateway, authorizer y specs OpenAPI (`catalog`, `client`, `employee`, `product`, `request`) |
| Backoffice | `gb-belp-mgmt-back` | Microservicios Quarkus `catalog`, `product`, `client`, `request`, `employee` |
| Backoffice | `gb-belp-mgmt-entities` | Entidades JPA y repositorios `mdl01..mdl06` |
| Backoffice | `gb-belp-mgmt-functions` | Lambdas: `authorizer`, `send-email`, invoker, `catalogue-cache-invalidator` |

#### 2.1.2 Estructura interna de un microservicio (Canales)

```text
gb-belp-mobile-back/
└── services/
    └── <dominio>/                       # affiliation, catalogue, consolidated, settings,
        └── src/main/java/…/              # biometric, kuara, payment
            ├── controller/              # <Dominio>Controller · @Path @Blocking · Uni<CommonResponse<T>>
            ├── service/                 # I<Dominio>Service + <Dominio>ServiceImpl (@ApplicationScoped)
            ├── repository/              # I<Dominio>Repository + <Dominio>RepositoryImpl (@PostConstruct fetchParameters)
            ├── dto/
            │   ├── internal/            # contrato público de la API
            │   └── external/            # contrato del banco
            ├── mapper/                  # <Dominio>Mapper estático, no instanciable (toExternal / fromExternal)
            ├── externalapi/             # ExternalApiConfiguration · ExternalConfiguration (fachada HTTP saliente)
            ├── config/                  # ParameterStoreConfig · StaticConfigProperties · ChannelHeadersOASFilter
            └── utils/                   # CustomExceptionMapper · HttpCodesRegisters
```

#### 2.1.3 Estructura interna de un microservicio (Backoffice)

```text
gb-belp-mgmt-back/<servicio>/            # catalog, product, client, request, employee
├── controller/                          # XxxController · @Path @Blocking · GeneralResponse
├── service/                             # XxxService + XxxServiceImpl; request: RequestApprovalCoordinator + handlers
├── config/                              # ParameterStoreConfig · StaticConfigProperties · AwsConfigSourceFactory
├── utils/
└── exceptions/                          # ExceptionMappers · catálogo BELM

commons/dto/                             # XxxAddRequest · XxxSearchRequest (dto interno) · dto externo
gb-belp-mgmt-entities/                   # XxxRepository (mdlXX) · XxxRepositoryImpl · entidades JPA · Mappers estáticos
```

#### 2.1.4 Módulos Terraform

| Repo | Módulo | Recursos |
|---|---|---|
| `*-infra` | `network` | VPC, subredes, NACL, security groups |
| `*-infra` | `load-balancer` | NLB y target groups |
| `*-infra` | `cluster` | ECS, EventBridge, log groups |
| `*-infra` | `database` | Tablas DynamoDB, VPC endpoint gateway |
| `*-infra` | `sqs` | Cola de email y DLQ |
| `*-infra` | `ses` | Dominio y DKIM en Route53 |
| `*-infra` | `data-mgmt` | Parámetros SSM y secretos |
| `*-api` | `api-gw` | REST API privada, VPC Link, custom domain y ACM |
| `*-api` | `authorizer` | Authorizer tipo REQUEST, TTL 240 s |
| `*-api` | `endpoints` | Genera el OpenAPI desde `apis/*.yml` |

#### 2.1.5 Convenciones de nombres

| Elemento | Convención | Ejemplo |
|---|---|---|
| Repositorio de canal | `gb-belp-<canal>-<tipo>` | `gb-belp-mobile-back` |
| Repositorio de backoffice | `gb-belp-mgmt-<tipo>` | `gb-belp-mgmt-entities` |
| Controller | `<Dominio>Controller` | `ClientScheduledTransactionsController` |
| Interfaz / implementación de servicio | `I<Dominio>Service` / `<Dominio>ServiceImpl` (BO: `XxxService` / `XxxServiceImpl`) | `ClientScheduledTransactionServiceImpl` |
| Repository | `<Dominio>Repository` / `<Dominio>RepositoryImpl` | `ClientScheduledTransactionRepository` |
| Esquemas de BD Backoffice | `mdl01..mdl06` | `mdl01` Client · `mdl02` Employee · `mdl03` Product · `mdl04` Catalog · `mdl05` Branch · `mdl06` Request |
| Catálogo de errores | `BELM` (backoffice), `FRE401` (authorizer canales) | — |
| Puertos de servicios | Canales `9000–9007`, Backoffice `9000–9004` | `client :9002` |

### 2.2 Herramientas de Desarrollo

| Categoría | Herramienta / estándar |
|---|---|
| Lenguaje y framework backend | Java + **Quarkus** (Mutiny `Uni`, JAX-RS `@Path`, `@Blocking`, CDI `@ApplicationScoped`, Bean Validation `@Valid`) |
| Persistencia | JPA / Hibernate sobre Aurora MySQL; DynamoDB; `GenericDynamicQueryBuilder` |
| Cliente HTTP saliente | Vert.x WebClient vía `ExternalApiClientHelper` (pool de 200) |
| Lambdas | Authorizer BO en Python (`lambda_handler`, `jwt_manager`, …); Lambda invoker con `urllib3`; _(confirmar runtime del authorizer de canales)_ |
| Frontend Backoffice | Angular |
| Gestión de dependencias | Maven, POM padre `belp-parent`, artefactos en **JFrog Artifactory** |
| CI/CD | **CircleCI** con orb `globalbank/modules` (`list-changed-modules`, `resolve-dependencies`) |
| Calidad | Tests + análisis **Sonar** en el pipeline |
| Contenedores | Imagen por servicio en **ECR**, desplegada en **ECS** |
| Infraestructura como código | **Terraform** (`*-infra`, `*-api`) |
| Contratos de API | OpenAPI (`apis/*.yml`), generado por Terraform en el API Gateway |
| Observabilidad | Logging BAN08, CloudWatch log groups |
| IDE recomendado | _(por completar)_ |
| Formato de código | _(por completar)_ |

#### 2.2.1 Flujo de entrega continua (CircleCI → Terraform)

**Explicación.** Los 4 repos de cada canal y los 2 repos compartidos se construyen en CircleCI. El orb detecta los módulos cambiados y resuelve sus dependencias; luego se compila Quarkus, se ejecutan tests y Sonar. Las librerías se publican en JFrog y cada servicio genera su imagen en ECR. El pipeline aplica Terraform en dos ramas: **infra** (network → load-balancer → cluster → database/sqs → ses / data-mgmt) y **api** (api-gw → authorizer → endpoints). El resultado son los recursos en ejecución (API Gateway, NLB, ECS, Lambda, SQS, SES, DynamoDB, S3, SSM, Secrets).

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, system-ui, sans-serif','fontSize':'14px','lineColor':'#4A4E69','primaryTextColor':'#0B1C33','edgeLabelBackground':'#EDEDED','clusterBkg':'#F9F9FB','clusterBorder':'#616171'},'flowchart':{'curve':'basis','nodeSpacing':40,'rankSpacing':80}}}%%
flowchart LR
    subgraph G0["Fuente · Bitbucket globalbankcorporation"]
        direction TB
        RMOB(["4 repos del canal<br/>api · back · functions · infra<br/>prefijo gb-belp-mobile"])
        RMOA(["4 repos del canal<br/>api · back · functions · infra<br/>prefijo gb-belp-web"])
        RSHA(["2 repos compartidos<br/>commons-core-parent y core-utils<br/>mismos que en Web"])
    end

    subgraph G1["Entrega continua · CircleCI"]
        direction TB
        CID["Orb globalbank/modules<br/>list-changed-modules<br/>resolve-dependencies"]
        CIB["Build Quarkus y tests<br/>analisis Sonar"]
        JF["JFrog Artifactory<br/>belp-parent 1.0.167<br/>belp-common-utils-services"]
        ECR["ECR<br/>imagen por servicio"]
    end

    subgraph G2["Terraform · gb-belp-mobile-infra"]
        direction TB
        TNET["network<br/>VPC · subredes · NACL<br/>security groups"]
        TLB["load-balancer<br/>NLB y target groups"]
        TCL["cluster<br/>ECS y EventBridge<br/>log groups"]
        TDB["database<br/>tablas DynamoDB<br/>VPC endpoint gateway"]
        TSQ["sqs<br/>cola email y DLQ"]
        TSE["ses<br/>dominio y DKIM en Route53"]
        TDM["data-mgmt<br/>parametros SSM y secretos"]
    end

    subgraph G3["Terraform · gb-belp-mobile-api"]
        direction TB
        TGW["api-gw<br/>REST API privada · VPC Link<br/>custom domain y ACM"]
        TAU["authorizer<br/>tipo REQUEST · TTL 240 s"]
        TEP["endpoints<br/>genera el OpenAPI<br/>desde apis/*.yml"]
    end

    subgraph G4["Recursos en ejecucion"]
        direction TB
        RUN["API Gateway · NLB · ECS<br/>Lambda authorizer · SQS · SES<br/>DynamoDB · S3 · SSM · Secrets"]
    end

    RMOB --> CID
    RMOA --> CID
    RSHA --> CIB
    CID --> CIB
    CIB --> JF
    CIB --> ECR
    CIB -->|"&nbsp;&nbsp;APPLY&nbsp;&nbsp;"| TNET
    CIB -->|"&nbsp;&nbsp;APPLY&nbsp;&nbsp;"| TGW
    TNET --> TLB
    TLB --> TCL
    TCL --> TDB
    TCL --> TSQ
    TSQ --> TSE
    TDB --> TDM
    TGW --> TAU
    TAU --> TEP
    TDM --> RUN
    TEP --> RUN
    ECR -.->|"&nbsp;&nbsp;DESPLIEGA&nbsp;&nbsp;"| RUN
    JF -.->|"&nbsp;&nbsp;MAVEN&nbsp;&nbsp;"| ECR

    classDef canal fill:#e4e6ee,stroke:#4a4e69,stroke-width:1.5px,color:#0b1c33
    classDef ctrl fill:#cfe3ff,stroke:#1f4e8c,stroke-width:1.5px,color:#0b1c33
    classDef svc fill:#d3f2df,stroke:#1c6b42,stroke-width:1.5px,color:#0b2618
    classDef cfg fill:#ffddc7,stroke:#9a4f1c,stroke-width:1.5px,color:#331705
    classDef data fill:#cff3f0,stroke:#0f6b63,stroke-width:1.5px,color:#0b1c33

    class RMOB,RMOA,RSHA canal
    class CID,CIB,JF,ECR cfg
    class TNET,TLB,TCL,TDB,TSQ,TSE,TDM svc
    class TGW,TAU,TEP ctrl
    class RUN data

    style G0 fill:#f9f9fb,stroke:#616171,stroke-width:1px
    style G1 fill:#f9f9fb,stroke:#616171,stroke-width:1px
    style G2 fill:#f9f9fb,stroke:#616171,stroke-width:1px
    style G3 fill:#f9f9fb,stroke:#616171,stroke-width:1px
    style G4 fill:#f9f9fb,stroke:#616171,stroke-width:1px
```

---

## 3. Vista de Procesos

### 3.1 Diagramas de Secuencia

> Los flujos de autorización están descritos en 1.2.3 y 1.2.4. A continuación, el ciclo completo de **transacciones programadas** en el Backoffice (servicio `client :9002`).

#### 3.1.1 Alta de transacción programada desde los canales

**Explicación.** El canal (Mobile o Web) envía `POST /api/clientScheduledTx` por un **VPC Endpoint Interface**: la API es privada (`disable_execute_api_endpoint = true`), la política de recurso niega cualquier otro `aws:SourceVpce` y la ruta no lleva authorizer. El Controller aplica Bean Validation; el Service lee la configuración de duplicados y delega al Repository, que en una sola transacción valida:

| Validación | Excepción |
|---|---|
| Pago duplicado (cliente, banco, cuenta, tipo) | `DuplicateFrequentTransactionException` |
| `frequencyCode` ∈ WEEKLY, MONTHLY, BI_WEEKLY, ONLY_TIME | `InvalidFrequencyCodeException` |
| `paymentNumber > 0` (ONLY_TIME fuerza 1) | `InvalidRepetitionValueException` |
| `executedDate` posterior a hoy | `InvalidExecutionDateException` |

Si todo es válido, persiste la transacción con `status = 1` y `scheduledStatus = 1` (y los detalles con `transactionOperationId = SCHEDULED`) y responde `200 GeneralResponse`. Las excepciones de negocio suben sin envolver y las resuelven los `ExceptionMappers` según el catálogo BELM.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, system-ui, sans-serif','fontSize':'13px','primaryTextColor':'#0B1C33','actorBkg':'#CFE3FF','actorBorder':'#1f4e8c','actorTextColor':'#0B1C33','signalColor':'#4A4E69','signalTextColor':'#0B1C33','noteBkgColor':'#FDF0C8','noteBorderColor':'#8a6d1f','noteTextColor':'#2e2205','activationBkgColor':'#D3F2DF','activationBorderColor':'#1c6b42','sequenceNumberColor':'#FFFFFF','labelBoxBkgColor':'#E4E6EE','labelBoxBorderColor':'#4a4e69','labelTextColor':'#0B1C33'}}}%%
sequenceDiagram
    autonumber
    participant CH as Canal Mobile / Web<br/>BEL_MOBILE · BEL_WEB
    participant VPCE as VPC Endpoint Interface<br/>execute-api
    participant GW as API Gateway PRIVATE<br/>client.yml
    participant NLB as Network Load Balancer<br/>via VPC Link
    participant CT as ClientScheduledTransactionsController
    participant SV as ClientScheduledTransactionServiceImpl
    participant RP as ClientScheduledTransactionRepository
    participant DB as Aurora MySQL · mdl01

    rect rgb(255, 217, 222)
        Note over CH,GW: Borde privado · sin token
        CH->>VPCE: POST /api/clientScheduledTx<br/>ClientScheduledTransactionDto<br/>trafico interno de la red bancaria
        Note right of VPCE: disable_execute_api_endpoint = true<br/>la API no es alcanzable desde internet
        VPCE->>GW: invoca la API privada
        GW->>GW: politica de recurso: Deny si<br/>aws:SourceVpce distinto del endpoint
        GW->>GW: ruta /clientScheduledTx<br/>authorization: none<br/>no se adjunta authorizer
    end

    rect rgb(207, 227, 255)
        Note over GW,CT: Capa de exposicion
        GW->>NLB: integracion VPC Link hacia el NLB
        NLB->>CT: addScheduledTransactions dto
        CT->>CT: Bean Validation @Valid
    end

    rect rgb(211, 242, 223)
        Note over CT,SV: Capa de negocio
        CT->>SV: addClientScheduledTransaction dto
        SV->>SV: lee staticConfig.getValidateDuplicated
    end

    rect rgb(253, 240, 200)
        Note over SV,DB: Capa de persistencia · @Transactional
        SV->>RP: addClientScheduledTransaction dto, validateDuplicated

        RP->>DB: exist clientId, bankId, cuenta, tipo
        DB-->>RP: conteo de coincidencias
        alt Pago duplicado
            RP-->>SV: DuplicateFrequentTransactionException
        end

        RP->>RP: valida frequencyCode<br/>WEEKLY · MONTHLY · BI_WEEKLY · ONLY_TIME
        alt Codigo de frecuencia invalido
            RP-->>SV: InvalidFrequencyCodeException
        end

        RP->>RP: ONLY_TIME fuerza paymentNumber = 1<br/>valida paymentNumber > 0
        alt Repeticiones invalidas
            RP-->>SV: InvalidRepetitionValueException
        end

        RP->>RP: validateExecutionDate<br/>executedDate posterior a hoy
        alt Fecha de ejecucion invalida
            RP-->>SV: InvalidExecutionDateException
        end

        RP->>DB: persist ClientScheduledTransactionEntity<br/>status = 1 · scheduledStatus = 1
        RP->>DB: flush
        opt Transaccion con detalles
            RP->>DB: persist ClientPaymentAffiliationDetailsEntity<br/>transactionOperationId = SCHEDULED
        end
        DB-->>RP: commit
        RP-->>SV: AddScheduledResponse
    end

    rect rgb(207, 227, 255)
        SV-->>CT: AddScheduledResponse
        CT->>CT: ResponseMapper.ok SUCCESSFUL
        CT-->>GW: 200 GeneralResponse
        GW-->>VPCE: 200
        VPCE-->>CH: 200
    end

    Note over CH,DB: Las excepciones de negocio suben sin envolver y las resuelven<br/>los ExceptionMappers segun el catalogo de codigos BELM
```

#### 3.1.2 Ejecución diaria de transacciones programadas

**Explicación.** Una regla cron de EventBridge invoca la Lambda invoker, que llama `GET /api/clientScheduledTx/execute-daily-scheduled-transactions` vía NLB. El Controller encola el trabajo en el worker pool y responde **200 de inmediato**. En background:

1. **Guarda previa:** si el core bancario está offline, se aborta sin cambiar estados.
2. **Selección:** transacciones con `executedDate = hoy` y `status = 1`.
3. **Ejecución por tipo:** pago de servicio/recarga por afiliación, o transferencia (`1` propia, `2/4/6` terceros, `3` préstamo, `5` tarjeta de crédito), con `BEL_MOBILE` o `BEL_WEB` según canal.
4. **Resolución de estado:** `3` éxito, `4` saldo insuficiente, `2` fallo genérico; si venía en `8` y vuelve a `4`, se eleva a `5`. Excepción no controlada → `5`.
5. **Auditoría y notificación:** log de transacción, log BAN08 y correo de éxito.
6. **Cierre de la maestra** cuando todas las hermanas están en `3`, `5` o `6`.
7. **Notificaciones del lote** (fallidas y saldo insuficiente) vía SQS → Lambda send-email → SES.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, system-ui, sans-serif','fontSize':'13px','primaryTextColor':'#0B1C33','actorBkg':'#CFE3FF','actorBorder':'#1f4e8c','actorTextColor':'#0B1C33','signalColor':'#4A4E69','signalTextColor':'#0B1C33','noteBkgColor':'#FDF0C8','noteBorderColor':'#8a6d1f','noteTextColor':'#2e2205','activationBkgColor':'#D3F2DF','activationBorderColor':'#1c6b42','sequenceNumberColor':'#FFFFFF','labelBoxBkgColor':'#E4E6EE','labelBoxBorderColor':'#4a4e69','labelTextColor':'#0B1C33'}}}%%
sequenceDiagram
    autonumber
    participant EB as EventBridge<br/>5 reglas cron
    participant IV as Lambda invoker
    participant NLB as Network Load Balancer
    participant CT as ClientScheduledTransactionsController
    participant WP as Worker Pool<br/>Infrastructure.getDefaultWorkerPool
    participant SV as ClientScheduledTransactionServiceImpl
    participant RP as ClientScheduledTransactionRepository
    participant DB as Aurora MySQL · mdl01
    participant EX as ExternalConfiguration<br/>core bancario
    participant OH as ExecutionOutcomeHelper
    participant EM as EmailNotificationService

    rect rgb(255, 221, 199)
        Note over EB,CT: Disparo programado
        EB->>IV: evento con endpoint_url, use_nlb, method GET
        IV->>IV: compone NLB_URL + endpoint_url
        IV->>NLB: GET :9002/api/clientScheduledTx/<br/>execute-daily-scheduled-transactions
        NLB->>CT: executeDailyScheduledTransactions
        CT->>WP: encola la ejecucion en background
        CT-->>NLB: 200 inmediato
        NLB-->>IV: 200
        IV-->>EB: statusCode 200
    end

    rect rgb(211, 242, 223)
        Note over WP,EX: Guarda previa
        WP->>SV: executeDailyScheduledTransactions<br/>@ActivateRequestContext
        SV->>EX: getBankStatus
        EX-->>SV: BankStatusResponse
        alt Core bancario offline
            SV->>SV: log warn y aborta
            Note right of SV: Ningun estado cambia
        end
    end

    rect rgb(253, 240, 200)
        Note over SV,DB: Seleccion del lote del dia
        SV->>RP: getTodayScheduledTransactions
        RP->>DB: WHERE executedDate = hoy AND status = 1
        DB-->>RP: filas
        RP-->>SV: List TodayScheduledTransactionDto
    end

    loop Por cada transaccion programada
        rect rgb(239, 224, 255)
            Note over SV,EX: Ejecucion contra el core
            SV->>SV: executeScheduledTransfer · executeByTransactionType
            alt Pago de servicio o recarga
                SV->>SV: executeServicePaymentsByAffiliation
            else Transferencia
                SV->>SV: payloadMapper.buildGenericPayload
                SV->>SV: service = BEL_MOBILE si channel es mobile<br/>si no BEL_WEB
                SV->>EX: tipo 1 ownPaymentTransfer<br/>tipo 2, 4, 6 thirdPartyTransfer<br/>tipo 3 loanPaymentTransfer<br/>tipo 5 creditCardPaymentTransfer
                EX-->>SV: respuesta del core
            end
        end

        rect rgb(255, 217, 222)
            Note over SV,DB: Resolucion del estado
            SV->>OH: wasExecutionSuccessful response
            OH-->>SV: success
            SV->>OH: resolveScheduledStatusByExecutionOutcome success, response
            OH-->>SV: 3 exito · 4 saldo insuficiente · 2 fallo generico
            alt Estado actual es 8 y el nuevo seria 4
                SV->>SV: eleva el estado a 5
            end
            SV->>RP: updateScheduledTransactionStatus id, status
            RP->>DB: merge status
        end

        rect rgb(211, 242, 223)
            SV->>SV: createTransactionLogSafe
            opt Ejecucion exitosa
                SV->>SV: createBan08TransactionLog
                SV->>EM: sendScheduledTransactionSuccess
            end
            opt Excepcion no controlada
                SV->>RP: updateScheduledTransactionStatus id, 5
                RP->>DB: merge status = 5
            end
        end

        rect rgb(253, 240, 200)
            Note over SV,DB: Cierre de la maestra
            SV->>SV: completeScheduledTransactionMasterByIndividualStatus
            SV->>RP: getClientScheduledTransactionsByMasterId masterId
            RP-->>SV: transacciones hermanas
            alt Todas las hermanas en 3, 5 o 6
                SV->>RP: completeClientScheduledTransactionMaster masterId, clientId
                RP->>DB: cierra la maestra
            end
        end
    end

    rect rgb(255, 221, 199)
        Note over SV,EM: Notificaciones del lote
        opt Hubo fallidas
            SV->>SV: parameters.getParameter<br/>DEFAULT_EMAIL_NOTIFICATION_SCHEDULE_TRANSACTION_FAILED
            SV->>EM: sendScheduledTransactionsFailed total, fallidas, email
        end
        SV->>EM: notifyClientsForInsufficientBalanceFailures
        EM->>EM: EmailService · SqsEmailHelper · SqsProducer
        Note right of EM: SQS email a Lambda send-email a Amazon SES
    end
```

#### 3.1.3 Reintento / actualización diaria

**Explicación.** `GET update-daily-scheduled-transactions` toma las transacciones del día pendientes de cierre y las particiona: las de **saldo insuficiente (4)** se notifican al cliente y pasan a `8`; las de **fallo genérico (2)** generan el correo de fallidas al buzón configurado (`DEFAULT_EMAIL_NOTIFICATION_SCHEDULE_TRANSACTION_FAILED`) y pasan a `5`. Al final se intenta cerrar cada maestra. Si la lista viene vacía, solo se registra en log.

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, system-ui, sans-serif','fontSize':'13px','primaryTextColor':'#0B1C33','actorBkg':'#CFE3FF','actorBorder':'#1f4e8c','actorTextColor':'#0B1C33','signalColor':'#4A4E69','signalTextColor':'#0B1C33','noteBkgColor':'#FDF0C8','noteBorderColor':'#8a6d1f','noteTextColor':'#2e2205','activationBkgColor':'#D3F2DF','activationBorderColor':'#1c6b42','sequenceNumberColor':'#FFFFFF','labelBoxBkgColor':'#E4E6EE','labelBoxBorderColor':'#4a4e69','labelTextColor':'#0B1C33'}}}%%
sequenceDiagram
    autonumber
    participant TR as Disparador<br/>GET update-daily-scheduled-transactions
    participant CT as ClientScheduledTransactionsController
    participant SV as ClientScheduledTransactionServiceImpl
    participant RP as ClientScheduledTransactionRepository
    participant DB as Aurora MySQL · mdl01
    participant EM as EmailNotificationService

    TR->>CT: updateDailyScheduledTransactions
    CT->>SV: updateDailyScheduledTransactions

    rect rgb(253, 240, 200)
        SV->>RP: getTodayReadyToRetryScheduledTransactions
        RP->>DB: consulta transacciones del dia<br/>pendientes de cierre
        DB-->>RP: filas
        RP-->>SV: List TodayScheduledTransactionDto
        alt Lista vacia
            SV->>SV: log y termina
        end
        SV->>SV: resolveScheduledTransactionStatus por fila<br/>y particiona: 4 saldo insuficiente · 2 fallo generico<br/>el resto se descarta
    end

    rect rgb(255, 217, 222)
        Note over SV,EM: Rama de saldo insuficiente · estado 4
        SV->>EM: notifyClientsForInsufficientBalanceFailures
        loop Por cada transaccion en estado 4
            SV->>RP: updateScheduledTransactionStatus id, 8
            RP->>DB: merge status = 8
        end
    end

    rect rgb(255, 221, 199)
        Note over SV,EM: Rama de fallo generico · estado 2
        SV->>SV: parameters.getParameter<br/>DEFAULT_EMAIL_NOTIFICATION_SCHEDULE_TRANSACTION_FAILED
        SV->>EM: sendScheduledTransactionsFailed total, total, email
        loop Por cada transaccion en estado 2
            SV->>RP: updateScheduledTransactionStatus id, 5
            RP->>DB: merge status = 5
        end
    end

    rect rgb(211, 242, 223)
        loop Por cada transaccion del lote
            SV->>SV: completeScheduledTransactionMasterByIndividualStatus
            SV->>RP: checkMasterStatus masterId, clientId
            alt Todas las hermanas en 3, 5 o 6
                RP->>DB: completeClientScheduledTransactionMaster
            end
        end
    end

    SV-->>CT: void
    CT-->>TR: 200 GeneralResponse
```

#### 3.1.4 Máquina de estados de una transacción programada

**Explicación.** Resume los estados posibles y sus transiciones. Los estados finales son `3` (exitosa), `5` (fallida notificada) y `6` (suspendida por el cliente). Los códigos de error `251033` y `201017` del core se interpretan como saldo insuficiente.

| Estado | Significado | Tipo |
|---|---|---|
| 1 | Programada activa | Inicial |
| 2 | Fallo genérico, lista para reintento | Intermedio |
| 3 | Exitosa | Final |
| 4 | Saldo insuficiente | Intermedio |
| 5 | Fallida notificada | Final |
| 6 | Suspendida | Final |
| 8 | Saldo insuficiente notificada | Intermedio |

```mermaid
%%{init: {'theme':'base','themeVariables':{'fontFamily':'Inter, Segoe UI, system-ui, sans-serif','fontSize':'13px','primaryTextColor':'#0B1C33','lineColor':'#4A4E69','edgeLabelBackground':'#EDEDED'}}}%%
stateDiagram-v2
    direction LR

    [*] --> S1: alta POST clientScheduledTx<br/>setStatus 1 · setScheduledStatus 1

    S1: 1 · Programada activa
    S2: 2 · Fallo generico<br/>lista para reintento
    S3: 3 · Exitosa
    S4: 4 · Saldo insuficiente
    S5: 5 · Fallida notificada
    S6: 6 · Suspendida
    S8: 8 · Saldo insuficiente<br/>notificada

    S1 --> S3: wasExecutionSuccessful
    S1 --> S4: error 251033 o 201017
    S1 --> S2: cualquier otro fallo
    S1 --> S5: excepcion no controlada
    S1 --> S6: suspend por el cliente

    S4 --> S8: update-daily<br/>processInsufficientBalanceRetries
    S2 --> S5: update-daily<br/>processGenericFailureRetries
    S8 --> S5: nueva ejecucion con saldo insuficiente<br/>currentStatus 8 eleva a 5

    S3 --> [*]
    S5 --> [*]
    S6 --> [*]

    note right of S3
        La maestra se cierra cuando todas
        sus hermanas quedan en 3, 5 o 6
        checkMasterStatus
    end note

    classDef ok fill:#d3f2df,stroke:#1c6b42,color:#0b2618
    classDef warn fill:#fdf0c8,stroke:#8a6d1f,color:#2e2205
    classDef err fill:#ffd9de,stroke:#a32236,color:#0b1c33
    classDef init fill:#cfe3ff,stroke:#1f4e8c,color:#0b1c33

    class S1 init
    class S3 ok
    class S2,S4,S8 warn
    class S5,S6 err
```

---
