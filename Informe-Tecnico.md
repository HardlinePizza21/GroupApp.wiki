# Informe Técnico — GroupApp

## 1. Resumen ejecutivo

GroupApp es una aplicación de mensajería grupal basada en arquitectura de microservicios. El sistema está dividido en servicios de autenticación, gestión de grupos/canales, mensajería y notificaciones en tiempo real, con persistencia desacoplada por dominio y comunicación asíncrona por broker de mensajes.

La solución objetivo de despliegue contempla una instancia EC2 por microservicio (más componentes compartidos de infraestructura), y frontend estático desplegado en Amazon S3.

---

## 2. Arquitectura del sistema

### 2.1 Componentes principales

- `Frontend` (React + Vite): cliente web para autenticación, gestión de grupos/canales y chat.
- `auth-service` (Node.js + Express + Prisma): registro, login, refresh token.
- `groups-service` (Node.js + Express + Prisma): grupos, membresías, invitaciones y canales.
- `messages-service` (Node.js + Express + Prisma): historial de mensajes, envío de mensajes, adjuntos.
- `notifications-service` (Node.js + Socket.IO + RabbitMQ): fan-out de eventos a clientes conectados.
- `RabbitMQ`: bus de eventos entre microservicios.
- PostgreSQL por servicio de dominio de datos (auth/groups/messages).
- Amazon S3: almacenamiento de archivos adjuntos de mensajes.

### 2.2 Estilo arquitectónico

La solución combina:

- **REST síncrono** para operaciones CRUD y consultas.
- **Eventos asíncronos** sobre RabbitMQ para desacoplar publicación y consumo.
- **WebSocket (Socket.IO)** para notificaciones en tiempo real al frontend.

### 2.3 Flujo de alto nivel

1. Usuario se autentica vía `auth-service`.
2. Frontend consume grupos/canales en `groups-service`.
3. Usuario envía mensaje al `messages-service` (texto y/o archivo).
4. `messages-service` persiste y publica evento `message.sent`.
5. `notifications-service` consume evento y emite `receive_message` por Socket.IO a la sala del canal.
6. Frontend refresca/consulta mensaje completo usando REST cuando aplica.

---

## 3. Tecnologías por capa

- **Frontend**: React 18, Vite 5, React Router 6, Axios, Socket.IO Client.
- **Backend**: Node.js, Express, Prisma ORM, JWT, Multer.
- **Mensajería**: RabbitMQ (exchange tipo topic).
- **Base de datos**: PostgreSQL.
- **Archivos**: AWS S3 (presigned/public URL según estrategia actual del servicio).
- **Contenedores**: Docker / Docker Compose para local.

---

## 4. APIs del sistema

## 4.1 Auth Service (`/auth`)

Base local en compose: `http://localhost:3001` (mapea a puerto interno 3000).

### Endpoints

- `POST /auth/register`
  - Crea usuario.
  - Body: `{ username, email, password }`
  - Respuesta: datos de usuario y/o tokens según implementación de servicio.

- `POST /auth/login`
  - Autentica usuario.
  - Body: `{ email, password }`
  - Respuesta esperada: `accessToken`, `refreshToken`, metadata de usuario.

- `POST /auth/refresh`
  - Renueva access token usando refresh token.
  - Body: `{ refreshToken }`
  - Respuesta: nuevo `accessToken` (y potencial rotación de refresh token).

## 4.2 Groups Service

Base local en compose: `http://localhost:3002`.

### Endpoints de grupos

- `GET /groups/my` (protegido)
  - Lista grupos del usuario autenticado.

- `POST /groups` (protegido)
  - Crea grupo.
  - Body: `{ name, description }`

- `PUT /groups/:id` (protegido)
  - Actualiza grupo (validando permisos del usuario).

- `POST /groups/:id/invite` (protegido)
  - Invita usuario por `email` o `userId`.
  - Body ejemplo: `{ email }` o `{ userId }`

### Endpoints de canales

- `POST /groups/:groupId/channels` (protegido)
  - Crea canal dentro de un grupo.
  - Body: `{ name }`

- `GET /groups/:groupId/channels` (protegido)
  - Lista canales del grupo.

## 4.3 Messages Service

Base local en compose: `http://localhost:3004`.

### Endpoints

- `GET /messages/:messageId` (protegido)
  - Obtiene un mensaje por id.

- `GET /channels/:channelId/messages` (protegido)
  - Historial paginado de mensajes.
  - Query params: `page`, `limit`.

- `POST /channels/:channelId/messages` (protegido, `multipart/form-data`)
  - Envía mensaje de texto y/o adjunto.
  - Campos:
    - `content` (opcional)
    - `file` (opcional)
  - El servicio persiste, sube archivo a S3 si existe y emite evento `message.sent`.

## 4.4 Notifications Service

Base local en compose: `http://localhost:3003`.

### Endpoint REST

- `GET /health`

### Socket.IO

- Handshake autenticado por JWT (`socket.handshake.auth.token`).
- Escucha eventos de RabbitMQ (`message.sent`) y emite:
  - `receive_message` con payload mínimo (`messageId`, `channelId`, `timestamp`).

---

## 5. Modelo de datos

El proyecto maneja una base por microservicio (en local cada una en PostgreSQL separado). A continuación se resume el modelo en Prisma.

## 5.1 Auth DB

### `User`
- `id` (PK, autoincrement)
- `username`
- `email` (único)
- `password` (hash)
- `createdAt`

### `RefreshToken`
- `id` (PK)
- `token` (único)
- `userId` (FK -> `User.id`)
- `createdAt`

Relación:
- 1 usuario -> N refresh tokens.

## 5.2 Groups DB

### `Group`
- `id` (PK)
- `name`
- `description` (nullable)
- `ownerId` (id de usuario propietario)
- `createdAt`

### `GroupMember`
- `id` (PK)
- `userId`
- `groupId` (FK -> `Group.id`)
- `role` (`ADMIN` o `MEMBER`)

### `Channel`
- `id` (PK)
- `name`
- `groupId` (FK -> `Group.id`)
- `createdAt`

Relaciones:
- 1 grupo -> N miembros.
- 1 grupo -> N canales.

## 5.3 Messages DB

### `Message`
- `id` (PK)
- `content` (nullable)
- `fileUrl` (nullable; key o URL según flujo)
- `fileType` (nullable)
- `status` (`SENT`, `DELIVERED`, `READ`)
- `senderId`
- `channelId`
- `createdAt`

Notas:
- `senderId` y `channelId` se manejan como identificadores lógicos (sin FK cruzada entre dominios).
- Los adjuntos viven en S3, la DB almacena referencia.

---

## 6. Seguridad y control de acceso

- **JWT Access Token** para endpoints protegidos.
- **Refresh Token** para renovación de sesión.
- Middleware de autenticación en servicios de dominio.
- Verificación de permisos en operaciones sensibles (`updateGroup`, invitaciones, etc.).
- En WebSocket, autenticación en handshake antes de aceptar conexión.

Recomendaciones para producción:

- Rotación de secretos JWT mediante AWS Secrets Manager.
- TLS obligatorio (ALB + certificados ACM).
- CORS restringido por dominio (evitar `*` en producción).
- Políticas IAM mínimas para acceso S3.

---

## 7. Pruebas

Estado observado en repositorio:

- No hay suite formal de tests automatizados (scripts `test` son placeholder en varios servicios).
- Existe ejecución manual validada por frontend y endpoints.

Plan de pruebas mínimo recomendado para entrega:

## 7.1 Pruebas funcionales (manuales)

1. Registro de usuario.
2. Login y obtención de tokens.
3. Refresh token.
4. Creación de grupo.
5. Listado de grupos del usuario (`/groups/my`).
6. Creación de canal.
7. Invitación de usuario.
8. Envío de mensaje texto.
9. Envío de mensaje con archivo.
10. Consumo de notificación en tiempo real por Socket.IO.

## 7.2 Pruebas de integración (recomendadas)

- Auth + Groups: token válido accede a endpoints protegidos.
- Messages + RabbitMQ + Notifications: publicar `message.sent` y verificar emisión `receive_message`.
- Messages + S3: persistencia de objeto y recuperación de URL utilizable.

## 7.3 Pruebas no funcionales (recomendadas)

- Carga básica por endpoint crítico (`k6`/`Artillery`).
- Disponibilidad de health checks.
- Validación de reinicios de servicio ante caída controlada.

---

## 8. Despliegue final en AWS

Objetivo solicitado:

- **1 instancia EC2 por microservicio**.
- **Frontend estático en S3**.

## 8.1 Topología propuesta

- EC2-Auth: `auth-service`
- EC2-Groups: `groups-service`
- EC2-Messages: `messages-service`
- EC2-Notifications: `notifications-service`
- EC2-RabbitMQ (compartido)
- Bases de datos: recomendado migrar de EC2 PostgreSQL a Amazon RDS (3 instancias lógicas o 3 esquemas separados por dominio).
- Frontend: bucket S3 con hosting estático.
- Entrada pública:
  - Opción recomendada: Application Load Balancer (ALB) con path-based routing.
  - Opcional: API Gateway HTTP delante de ALB/servicios.

## 8.2 Enrutamiento sugerido (ALB)

- `/auth/*` -> target group EC2-Auth
- `/groups/*` -> target group EC2-Groups
- `/channels/*`, `/messages/*` -> target group EC2-Messages
- `/socket.io/*` -> target group EC2-Notifications (con soporte WebSocket)

Frontend en S3 apunta al dominio/API de ALB.

## 8.3 Pasos de despliegue backend (por microservicio)

1. Crear EC2 (Amazon Linux 2023 o Ubuntu LTS).
2. Instalar runtime (Node.js LTS), Docker opcional, PM2/systemd.
3. Clonar repositorio o desplegar artefacto CI.
4. Configurar variables de entorno del servicio:
   - `PORT`
   - `DATABASE_URL`
   - `JWT_SECRET` / `JWT_REFRESH_SECRET` (según servicio)
   - `RABBITMQ_URL`
   - `AWS_*` en servicio de mensajes
5. Ejecutar migraciones Prisma donde aplique.
6. Levantar servicio con PM2/systemd.
7. Exponer puerto interno solo en SG privada; acceso externo solo por ALB.
8. Definir health check:
   - Mensajes y notificaciones ya exponen `/health`.
   - Sugerido agregar `/health` en auth/groups.

## 8.4 Frontend en S3

1. Build:
   - `npm ci`
   - `npm run build`
2. Subir carpeta `dist/` al bucket S3.
3. Activar static website hosting.
4. Configurar política de bucket para lectura pública (o vía CloudFront OAC).
5. Configurar variable `VITE_API_URL` con dominio del ALB/API.
6. (Recomendado) CloudFront delante de S3 para HTTPS global y caché.

## 8.5 Seguridad de red recomendada

- VPC con subredes públicas (ALB) y privadas (EC2 backend + RDS).
- Security Groups por servicio, principio de mínimo privilegio.
- RabbitMQ no público; solo accesible desde EC2 de microservicios.
- RDS no público; solo accesible desde SG de servicios autorizados.

---

## 9. Operación y observabilidad

Mínimo recomendado para producción:

- Logs centralizados (CloudWatch Logs).
- Métricas y alarmas:
  - CPU/Memoria EC2
  - 5xx por target group
  - disponibilidad de RabbitMQ
- Trazabilidad por `request-id` propagado entre servicios.
- Dashboards por servicio y alertas de degradación.

---

## 10. Riesgos técnicos y mejoras

1. Ausencia de test suite automatizada.
2. Endpoints/health checks no homogéneos entre servicios.
3. Valores de conexión hardcodeados en entorno local (ej. host RabbitMQ en compose) deben parametrizarse completamente.
4. Falta de CI/CD formal para build, test y deploy por servicio.

Mejoras prioritarias:

- Implementar pruebas de integración y contract testing.
- Pipeline CI/CD por microservicio (GitHub Actions + despliegue automatizado).
- Centralizar secretos en AWS Secrets Manager/SSM.
- Añadir versionado de API y documentación OpenAPI por servicio.

---

## 11. Conclusión

GroupApp cumple una base sólida de sistema distribuido orientado a microservicios, con separación de dominios, comunicación asíncrona por eventos y canal de tiempo real para notificaciones. La estrategia de despliegue en AWS con EC2 por microservicio y frontend en S3 es viable y escalable para el contexto académico, y queda robustecida al incorporar RDS, ALB, CloudFront, pruebas automatizadas y observabilidad centralizada.
