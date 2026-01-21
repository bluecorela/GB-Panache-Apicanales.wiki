# Arquitectura de Alto Nivel

## Descripción General

<a href="https://github.com/user-attachments/assets/2b284c77-217e-4368-a58f-f62d72c21c4b" target="_blank">
  <img width="779" height="354" alt="DAR"
       src="https://github.com/user-attachments/assets/2b284c77-217e-4368-a58f-f62d72c21c4b" />
</a>
<br>
<br>
<br>
La arquitectura presentada integra tres entornos principales:

- **On-Premises (WOMAC Data Center)**
- **Azure Cloud**
- **AWS Cloud**

Estos entornos se comunican de forma segura mediante túneles **VPN Site-to-Site (IPsec/IKE)** y están protegidos por capas de seguridad como **Firewalls, WAF, NGFW y Reverse Proxy**, garantizando alta disponibilidad, segmentación por zonas y control de acceso.

El diseño está distribuido en múltiples regiones y zonas de disponibilidad para asegurar **resiliencia, escalabilidad y continuidad del negocio**.

---

## Componentes Principales

### 1. Usuarios Externos
- Acceden desde Internet a través de:
  - WAF (Imperva / WAF AWS)
  - Load Balancers
  - API Gateway
  - CloudFront

---

### 2. Capa de Seguridad

- WAF PROD 1, WAF PROD 2, WAF DEVTEST  
- Firewall Cluster  
- Cloud NGFW  
- Reverse Proxy  
- DMZ para servicios expuestos  
- MTLS para integraciones seguras  

---

### 3. Integraciones Externas

- Twilio (mensajería)
- BioCatch (biometría comportamental)
- Jumio (verificación de identidad)
- ForgeRock (identidad y autenticación)
- DGI (integración gubernamental)
- Innovación & Pagos

Estas integraciones se conectan mediante:
- VPN Site-to-Site
- MTLS
- API Management

---

### 4. Plataforma Cloud AWS

Componentes principales:

- VPC por región
- Subredes privadas por zona de disponibilidad (A, B, C)
- AWS Fargate (contenedores)
- Amazon API Gateway (REST API privado)
- Amazon Aurora (Base de datos)
- Amazon EventBridge
- AWS Lambda
- Amazon CloudWatch
- Amazon ECR
- Network Load Balancer
- AWS Transit Gateway
- AWS Site-to-Site VPN
- AWS Amplify
- Amazon CloudFront

Arquitectura diseñada en múltiples zonas para alta disponibilidad.

---

### 5. Plataforma Azure

- Azure AD Domain Services
- Firewall
- Conexión VPN hacia WOMAC
- Servicios intermedios para integración con AWS y On-Premises

---

### 6. Plataforma On-Premises (WOMAC)

Contiene:

- COBIS Central
- COBIS Branch
- COBIS Canales
- Backoffice
- Mobil Server
- Proxy y Reverse Proxy
- Controlador de Dominio
- Gestión de Imágenes de Cheques (CTS 4.6)
- Clústeres de:
  - Base de Datos
  - Módulos
  - Perfilamientos
  - Canales
  - CMM
  - Token/VU

---

## Flujo General

1. El usuario externo accede por Internet.
2. Pasa por WAF y Load Balancer.
3. Entra a API Gateway o servicios web.
4. Los servicios se ejecutan en contenedores Fargate.
5. Persisten en Aurora.
6. Si requiere sistemas core, se conecta por VPN hacia On-Premises.
7. Integraciones externas se conectan por VPN o MTLS.
8. Todo el monitoreo se centraliza en CloudWatch.

---

## Objetivos de la Arquitectura

- Alta disponibilidad multi-zona  
- Seguridad por capas  
- Integración híbrida (Cloud + On-Prem)  
- Escalabilidad por contenedores  
- Separación de ambientes (PROD, DEV, TEST)  
- Monitoreo y trazabilidad completa  

---

## Decisiones de Arquitectura

ADR-004 – Microservicios en Contenedores (AWS Fargate)

Contexto:
Los servicios digitales requieren despliegues rápidos y escalables.

Decisión:
Ejecutar microservicios en:

AWS Fargate

Contenedores gestionados

ECR como registry