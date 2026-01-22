
Este documento define los estándares y convenciones obligatorias que deben seguir todos los desarrolladores del proyecto, con el fin de asegurar calidad, consistencia, mantenibilidad y escalabilidad del código.

---

## 🧱 Convenciones de Estructura
- Respetar la estructura de carpetas definida en la wiki del proyecto.
- No crear carpetas o archivos fuera de la estructura establecida sin aprobación del equipo de arquitectura.
- Separar claramente componentes de UI, servicios, lógica de negocio, utilidades y configuración.

---

## 📝 Convenciones de Nombres

### Archivos y Carpetas
- Usar kebab-case para archivos y carpetas.
- Evitar nombres genéricos como common, misc o temp.

Ejemplos:
- user-profile.component.ts  
- order.service.ts  
- auth.guard.ts  

---

### Componentes Angular
- Sufijo obligatorio .component.ts
- Selector en kebab-case con prefijo del proyecto.

Ejemplo de selector:
app-user-profile

---

### Servicios
- Sufijo obligatorio .service.ts

Ejemplo:
AuthService

---

### Interfaces y Modelos
- Usar PascalCase
- No usar prefijo I

Ejemplo:
User, Account, Transaction

---

### Variables y Métodos
- Usar camelCase
- Nombres descriptivos y semánticos

Ejemplo:
getUserById, loadUserProfile

---

### Constantes
- Usar UPPER_SNAKE_CASE

Ejemplo:
MAX_LOGIN_ATTEMPTS

---

## 🎨 Estándares de Código
- Usar TypeScript en modo estricto
- Evitar el uso de any
- Preferir propiedades readonly cuando aplique
- Usar async pipe en lugar de subscribe en componentes
- Manejar errores de forma centralizada

---

## 🧩 Componentes
- Un componente debe tener una sola responsabilidad.
- Evitar componentes con más de 300 líneas.
- No incluir lógica de negocio en componentes.
- Delegar lógica compleja a servicios.

---

## 🔄 Servicios
- Los servicios deben ser stateless.
- Centralizar llamadas HTTP en servicios.
- Manejar errores mediante interceptores.

---

## 🔗 Gestión de Estado
- Usar NgRx solo cuando sea necesario.
- Evitar estado global innecesario.
- Mantener reducers puros y acciones simples.

---

## 🧪 Pruebas
- Todo servicio nuevo debe tener pruebas unitarias.
- Todo componente crítico debe tener pruebas automatizadas.
- Las pruebas deben ser repetibles e independientes.

---

## 📐 Formato y Estilo
- Formato automático con Prettier
- Validación obligatoria con ESLint
- No hacer commits con errores de lint

---

## 🔀 Control de Versiones (Git)

### Commits
Usar mensajes claros y descriptivos:
feat: agregar validación de login  
fix: corregir error en token  
refactor: simplificar lógica de autenticación  

### Ramas
- main: código productivo
- develop: integración
- feature/*: nuevas funcionalidades
- hotfix/*: correcciones urgentes

---

## 🔐 Seguridad
- No subir credenciales al repositorio.
- Usar variables de entorno.
- Validar entradas del usuario.
- Manejar tokens y sesiones de forma segura.

---

## 📄 Documentación
- Documentar componentes y servicios críticos.
- Actualizar la wiki ante cambios relevantes.
- Mantener consistencia entre código y documentación.

---

## ✅ Cumplimiento
El cumplimiento de estos estándares y convenciones es obligatorio.  
Cualquier desviación debe ser documentada y aprobada por el equipo de arquitectura.
