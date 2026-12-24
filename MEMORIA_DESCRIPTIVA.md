# Memoria Descriptiva del Proyecto: EcoAlerta (Cerro de Pasco)

---

## 1. Información General

- **Nombre del proyecto:** EcoAlerta — Plataforma de Monitoreo Ambiental y Seguridad Ciudadana
- **Ámbito geográfico:** Provincia de Pasco — Cerro de Pasco, Perú (distritos de **Yanacancha**, **Chaupimarca** y **Simón Bolívar**)
- **Tipo de sistema:** Aplicación web progresiva (PWA) con arquitectura cliente-servidor en tiempo real
- **Backend:** Python 3.12, Django 5+, Django REST Framework (DRF), Django Channels y Uvicorn (ASGI)
- **Frontend:** Rust (edición 2021) con framework reactivo **Leptos 0.6** compilado a **WebAssembly (WASM)** mediante Trunk
- **Persistencia y mensajería:** PostgreSQL 15 (SQLite en desarrollo local) y Redis 7 (capa de canales Pub/Sub y caché distribuida opcional)
- **Contenerización y CI/CD:** Docker multi-stage, Docker Compose, Nginx 1.27 Alpine y GitHub Actions

---

## 2. Planteamiento del Problema y Justificación

Cerro de Pasco enfrenta problemáticas críticas vinculadas a la actividad minera (relaves, polvo en suspensión y exposición a metales pesados), la gestión de residuos sólidos urbanos (puntos críticos de acumulación y horarios de recolección), la calidad del agua y del aire, así como incidentes de seguridad ciudadana que requieren atención oportuna.

Los canales tradicionales de denuncia suelen carecer de geolocalización precisa, evidencia verificable, trazabilidad del estado de atención, transparencia pública y seguimiento en tiempo real. **EcoAlerta** integra en una sola plataforma:

1. **Ciencia ciudadana y fiscalización ambiental** con mapa interactivo, evidencia fotográfica y seguimiento público del ciclo de vida de cada incidente.
2. **Gestión de residuos y flota municipal** mediante estaciones de acopio clasificadas, editor de rutas ajustado a la red vial (OSRM) y seguimiento GPS en vivo de camiones recolectores.
3. **Módulo de seguridad ciudadana (Serenazgo)** con protección de identidad del denunciante, almacenamiento privado de evidencia, vigencia temporal efímera (máximo 6 horas) y notificaciones inmediatas.
4. **Asistencia inteligente y transparencia** con análisis de evidencia mediante Google Gemini Vision API (opcional y configurable), generación de actas de fiscalización en PDF, exportación CSV y verificación pública de alertas.

---

## 3. Objetivos

### 3.1 Objetivo General
Desarrollar e implementar una plataforma web progresiva en tiempo real que permita a la ciudadanía y a las autoridades de Cerro de Pasco reportar, validar, visualizar y gestionar incidentes ambientales, rutas de recolección municipal y alertas de seguridad ciudadana de manera segura, transparente y eficiente.

### 3.2 Objetivos Específicos
- Proveer una interfaz rápida, responsiva e instalable (PWA) compilada a WebAssembly para optimizar el rendimiento en dispositivos móviles y conexiones de baja velocidad.
- Centralizar reportes georreferenciados en un mapa interactivo con sincronización en tiempo real mediante WebSockets (`ws/map/`) y respaldo HTTP condicional (`ETag`).
- Garantizar la integridad de la evidencia mediante compresión WebP, detección de duplicados (`SHA-256` y hash perceptual `dHash`), verificación de proximidad GPS y controles anti-spam.
- Proteger la privacidad y seguridad en denuncias de seguridad ciudadana mediante anonimato público, almacenamiento privado de archivos y control de acceso por roles.
- Facilitar la gestión municipal de rutas de recolección, paradas y seguimiento GPS en vivo de la flota sin exponer datos personales del conductor ni la placa del vehículo al público.
- Incorporar mecanismos de auditoría, transparencia, notificaciones inmediatas (Web Push VAPID y Telegram) y verificación automatizada mediante pruebas unitarias y pipeline CI/CD.

---

## 4. Arquitectura del Sistema

EcoAlerta implementa una arquitectura desacoplada basada en servicios contenerizados:

```mermaid
graph TD
    User([Ciudadano / Autoridad / Conductor / Serenazgo]) -->|HTTPS| FE[Frontend: Rust + Leptos WASM / Nginx]
    FE <-->|WebSocket WSS /ws/map/| BE[Backend: Django Channels + Uvicorn ASGI]
    FE -->|REST API HTTPS /api/| BE
    BE -->|ORM SQL| DB[(PostgreSQL 15 / SQLite dev)]
    BE -.->|Channel Layer y Caché| RD[(Redis 7)]
    BE -.->|Análisis Visual Opcional| AI[Google Gemini Vision API]
    BE -.->|Ajuste Vial de Rutas| OSRM[Servidor OSRM]
    BE -.->|Alertas Inmediatas| PUSH[Web Push VAPID / Telegram Bot API]
    FE -.->|Mapas Base| MAP[OpenStreetMap / Esri ArcGIS]
    FE -.->|OAuth / Anti-Bot| EXT[Google Identity Services / Cloudflare Turnstile]
```

### 4.1 Capas de la Arquitectura
1. **Capa de Presentación (`frontend-wasm/`)**:
   - Aplicación SPA/PWA desarrollada en **Rust + Leptos 0.6** (CSR) compilada a WebAssembly.
   - Estilizada con Tailwind CSS y diseño responsivo adaptativo con soporte para escritorio y móviles.
   - Servida con **Nginx 1.27 Alpine** con compresión Gzip (nivel 6) para binarios `.wasm` y caché inmutable de 1 año en activos con hash.
   - `docker-entrypoint.sh` inyecta dinámicamente `BACKEND_URL` en `<meta name="ecoalerta-api-url">` al iniciar el contenedor.
   - Puente JavaScript en `index.html` para Leaflet (mapas, heatmap, editor de rutas), rastreador GPS offline (`ecoTracker`), Google Identity Services (GIS), Cloudflare Turnstile, exportación PDF (`html2pdf.js`) y mensajería con el Service Worker.
2. **Capa de Aplicación y Tiempo Real (`backend/`)**:
   - **Django 5+** y **Django REST Framework** exponen la API REST autenticada con `TokenAuthentication`.
   - **Django Channels** sobre **Uvicorn (ASGI)** gestiona conexiones WebSocket full-duplex en `/ws/map/` (`MapLiveConsumer`).
   - Las señales de Django (`alerts/signals.py`) agrupan y emiten cambios tras confirmar transacciones (`transaction.on_commit`), evitando eventos inconsistentes.
   - Cuando se configura `REDIS_URL`, utiliza `RedisPubSubChannelLayer` y caché Redis; de lo contrario, opera con `InMemoryChannelLayer` y `LocMemCache` para despliegues de una sola instancia.
3. **Capa de Persistencia**:
   - **PostgreSQL 15** en producción y **SQLite** en desarrollo local (con soporte para `DATABASE_URL` o parámetros individuales `DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_PORT`).
   - Almacenamiento persistente de imágenes públicas en `/app/media/uploads/` y evidencias privadas de seguridad ciudadana en `backend/private_media/evidence/`.
4. **Servicios Externos Integrados**:
   - **Mapas base:** OpenStreetMap, Esri World Imagery (Satélite) y Esri World Topo Map.
   - **Enrutamiento:** Servidor OSRM configurable (`OSRM_URL` o `SystemConfig`), por defecto `https://router.project-osrm.org` para demostración.
   - **Inteligencia Artificial:** Google Gemini Vision API (descubrimiento dinámico de modelos, validación y análisis de evidencia).
   - **Autenticación y Anti-Bot:** Google Identity Services (GIS) y Cloudflare Turnstile.
   - **Notificaciones:** Web Push estándar (VAPID ECDSA P-256 mediante `pywebpush`) y Telegram Bot API.

---

## 5. Roles y Control de Acceso

| Rol | Identificación en Backend | Capacidades Principales |
| :--- | :--- | :--- |
| **Ciudadano / Visitante** | Anónimo o usuario autenticado | Visualizar alertas vigentes, puntos de acopio, rutas publicadas y camiones en vivo. Con sesión iniciada: crear reportes, subir evidencia, confirmar alertas (`+1`) y consultar su perfil con medallas. |
| **Conductor Recolector** | Grupo `recolectores` con camión asignado | Acceder al **Modo Recolector**, iniciar/pausar/reanudar/finalizar turnos de su camión asignado y transmitir posiciones GPS con soporte de búfer offline. |
| **Serenazgo / Seguridad Ciudadana** | Grupo `serenazgo` | Gestionar denuncias del dominio `ciudadana`, visualizar evidencia privada restringida, consultar historial y recibir notificaciones Web Push y Telegram. |
| **Autoridad / Staff Ambiental** | `is_staff = True` | Verificar, resolver o descartar alertas ambientales; adjuntar evidencia de cierre; gestionar puntos de acopio, camiones y rutas de recolección; exportar CSV y generar actas PDF. |
| **Superadministrador** | `is_superuser = True` | Acceso total a todos los dominios, Django Admin, configuración de parámetros del sistema (`SystemConfig`), API Key de Gemini, Telegram y llaves VAPID. |

---

## 6. Módulos Funcionales

### 6.1 Gestión de Alertas Ambientales y Seguridad Ciudadana
- **Dominio Ambiental (`ambiental`)**: categorías `mineria`, `basura`, `agua` y `aire`.
- **Dominio Seguridad Ciudadana (`ciudadana`)**: categorías `seguridad` (delincuencia/robo), `convivencia` (ebrios/disturbios) y `riesgo_urbano` (zona oscura/peligro).
  - Anonimato público automático (`is_anonymous_public = True`).
  - Evidencia fotográfica privada accesible únicamente por Serenazgo, superadministrador o el propio denunciante (`hide_media_public = True`).
  - Vigencia efímera en el mapa público con expiración máxima de **6 horas** (`expires_at`).
- **Severidad:** `critico`, `medio`, `bajo`.
- **Ciclo de vida:** `pending` → `verified` → `solved` o `dismissed`, con registro histórico (`history_log`), comentario y fotografía de resolución.
- **Validación comunitaria:** los usuarios autenticados pueden respaldar alertas de terceros (`+1`), bloqueándose la autoconfirmación.

### 6.2 Integridad de Evidencia y Anti-Spam
- **Compresión y normalización:** las imágenes subidas se redimensionan (máximo 1600 px) y se convierten a **WebP** con `Pillow`.
- **Detección de duplicados visuales:** cálculo de hash criptográfico **`SHA-256`** y hash perceptual **`dHash`** (`evidence_sha256_1/2`, `evidence_phash_1/2`) comparados mediante distancia de Hamming.
- **Verificación en sitio:** registro de origen de captura (`capture_source`), coordenadas del reportante y distancia en metros calculada mediante fórmula de **Haversine** (`gps_verified`, `gps_distance_meters`).
- **Control anti-spam:** tiempo de espera entre reportes (cooldown), rechazo de duplicados cercanos de la misma categoría (radio de 50 m), Cloudflare Turnstile y límites de tasa (`throttling`) en DRF.

### 6.3 Puntos de Acopio y Reciclaje (`WastePoint`)
- Registro geolocalizado por tipo de residuo (`general`, `organic`, `recyclable`).
- Indicador de nivel de llenado (`low`, `medium`, `full`), dirección, horario de recolección, imagen y recomendaciones ciudadanas.
- Inicialización segura e idempotente mediante `python manage.py seed_waste_points --if-empty`.

### 6.4 Flota de Recolección y Seguimiento GPS en Vivo
- **Modelado de flota:** camiones (`Truck`), rutas (`CollectionRoute`), paradas ordenadas (`RouteStop`), turnos (`RouteRun`) e historial de posiciones (`TruckPosition`).
- **Restricción de integridad:** `UniqueConstraint` parcial que impide más de un turno abierto (`active`/`paused`) simultáneamente por camión.
- **Ajuste a calles con OSRM:** el endpoint `POST /api/routes/snap/` convierte puntos de control en un trazo vial real, aplica simplificación **Ramer-Douglas-Peucker** (máximo 2000 vértices) y almacena el resultado en caché por 24 horas.
- **Filtrado GPS (`backend/alerts/tracking.py`):**
  - Precisión máxima aceptada: `60 m`.
  - Velocidad máxima plausible: `110 km/h`.
  - Intervalo mínimo entre lecturas aceptadas: `2 s`.
  - Muestreo persistido en base de datos: cada `15 s` o `40 m`.
  - Lote máximo offline: `200` puntos por solicitud.
  - Privacidad pública: el payload público de `truck_position` y `truck_run_upserted` omite nombre del conductor y placa del camión.

### 6.5 Inteligencia Artificial (Google Gemini Vision)
- Integración configurable desde el panel de administración o dashboard (`SystemConfig`: `gemini_api_key`, `gemini_model`, `gemini_enabled`).
- Descubrimiento y verificación dinámica de modelos disponibles (`TestGeminiView`).
- Caché previa y bloqueo de concurrencia en `AnalyzeEvidenceAIView` para evitar re-invocaciones simultáneas.
- Límites de consumo independientes: por usuario/minuto (`3/min`), por usuario/día (`25/day`) y por IP (`6/min`).

### 6.6 Notificaciones Inmediatas
- **Web Push (VAPID):** generación automática de par de llaves ECDSA P-256 en `SystemConfig` (o lectura desde variables de entorno). El Service Worker (`sw.js`) recibe notificaciones push con vibración, agrupación por alerta y apertura directa de la denuncia. Las suscripciones expiradas (HTTP `404`/`410`) se desactivan automáticamente.
- **Telegram Bot API:** envío asíncrono fuera de la transacción de base de datos para denuncias de Seguridad Ciudadana y alertas ambientales críticas, con enlace directo a Google Maps y a la vista correspondiente de EcoAlerta.

### 6.7 Transparencia, Fiscalización y Experiencia de Usuario
- **Panel de Autoridades (`AuthorityDashboard`):** moderación de incidentes, métricas, filtros por dominio/distrito/estado, pestaña de **Rutas y Flota** y configuración del sistema.
- **Portal de Transparencia (`TransparencyPortal`):** resumen público de estado de atención y trazabilidad de alertas.
- **Actas de Fiscalización en PDF (`InspectionReportModal`):** generación del documento desde el navegador mediante `html2pdf.js`.
- **Verificación Pública:** consulta de autenticidad y estado mediante `GET /api/alerts/<id>/verify/`.
- **Perfil Ciudadano (`UserProfileModal`):** historial de reportes y sistema de medallas por participación.
- **Guía de Ayuda (`HelpGuideModal`)**, **Banner de Emergencia (`EmergencyBanner`)**, **Carrusel de Alertas (`AlertsCarousel`)** y **Mapa de Calor (`leaflet.heat`)**.

---

## 7. Modelo de Datos

El esquema está gestionado mediante **14 migraciones** de Django (`0001_initial.py` a `0014_pushsubscription.py`).

| Modelo | Propósito | Campos Clave |
| :--- | :--- | :--- |
| `Alert` | Incidentes ambientales y denuncias de seguridad ciudadana | `domain`, `title`, `description`, `category`, `severity`, `district`, `address`, `latitude`, `longitude`, `status`, `image_url`, `image_url_2`, `evidence_sha256_1/2`, `evidence_phash_1/2`, `capture_source`, `gps_verified`, `gps_distance_meters`, `is_anonymous_public`, `hide_media_public`, `expires_at`, `reported_by`, `confirmed_by`, `confirmations_count`, `resolution_comment`, `resolution_image_url`, `history_log` |
| `WastePoint` | Estaciones municipales de acopio y reciclaje | `name`, `description`, `address`, `latitude`, `longitude`, `type`, `fill_level`, `truck_schedule`, `image_url`, `recommendations` |
| `SystemConfig` | Parámetros dinámicos de operación (IA, OSRM, VAPID, Telegram) | `key` (único), `value`, `description`, `updated_at` |
| `Truck` | Vehículos compactadores/recolectores de la flota municipal | `code` (público, único), `plate` (único), `description`, `waste_type`, `driver`, `is_active` |
| `CollectionRoute` | Rutas planificadas de recolección | `name`, `description`, `district`, `waste_type`, `color`, `schedule`, `path` (JSON), `waypoints` (JSON), `snap_to_roads`, `default_truck`, `is_active` |
| `RouteStop` | Paradas ordenadas dentro de una ruta | `route`, `order`, `name`, `latitude`, `longitude`, `waste_point`, `eta_offset_minutes` |
| `RouteRun` | Turno operativo de un camión en una ruta | `route`, `truck`, `driver`, `status` (`active`, `paused`, `finished`), `started_at`, `ended_at`, `last_latitude`, `last_longitude`, `last_heading`, `last_speed_kmh`, `last_position_at` |
| `TruckPosition` | Historial muestreado de posiciones GPS de un turno | `run`, `latitude`, `longitude`, `accuracy_m`, `speed_kmh`, `heading`, `recorded_at`, `received_at` |
| `PushSubscription` | Suscripciones Web Push VAPID de usuarios autorizados | `user`, `endpoint` (único), `p256dh`, `auth`, `user_agent`, `district_filter`, `notify_ciudadana`, `notify_ambiental`, `is_active`, `last_notified_at` |

---

## 8. Interfaces de Comunicación (API REST y WebSockets)

### 8.1 Endpoints Principales de la API REST (`/api/`)

| Área | Método / Ruta | Descripción |
| :--- | :--- | :--- |
| **Autenticación** | `POST /api/auth/login/`, `POST /api/auth/logout/`, `POST /api/auth/register/` | Inicio/cierre de sesión por Token DRF y registro de ciudadanos |
| **Google OAuth** | `POST /api/auth/google/`, `GET /api/auth/google/config/` | Autenticación con Google Identity Services y obtención del Client ID |
| **Perfil** | `GET /api/auth/profile/` | Datos, estadísticas y medallas del usuario autenticado |
| **Sincronización y Salud** | `GET /api/sync/`, `GET /api/health/` | Snapshot sincronizado con `ETag` (`304 Not Modified`) y verificación de estado |
| **Alertas** | `GET/POST /api/alerts/`, `GET/PATCH/DELETE /api/alerts/<id>/` | Listado, creación y moderación de alertas |
| **Acciones de Alertas** | `POST /api/alerts/<id>/confirm/`, `GET /api/alerts/<id>/evidence/<1\|2>/`, `GET /api/alerts/export/`, `GET /api/alerts/<id>/verify/` | Confirmación comunitaria (`+1`), evidencia privada autenticada, exportación CSV y verificación pública |
| **Carga de Archivos** | `POST /api/upload/`, `GET /api/evidence/private/<filename>` | Subida y compresión WebP; descarga protegida de evidencia privada |
| **Puntos de Acopio** | `GET/POST /api/waste-points/`, `GET/PATCH/DELETE /api/waste-points/<id>/` | Gestión de estaciones de acopio y reciclaje |
| **Rutas y Flota** | `/api/routes/`, `POST /api/routes/snap/`, `/api/trucks/` | CRUD de rutas y camiones; ajuste vial con OSRM |
| **Turnos y GPS** | `/api/runs/`, `GET /api/runs/driver-context/`, `POST /api/runs/start/`, `POST /api/runs/<id>/{pause\|resume\|finish\|positions}/` | Operación del Modo Recolector e ingesta GPS por lotes |
| **IA (Gemini)** | `POST /api/ai/analyze-evidence/`, `POST /api/system/test-gemini/` | Análisis visual de evidencia y verificación de modelos/API Key |
| **Sistema y Push** | `GET/POST /api/system/settings/`, `POST /api/system/test-telegram/`, `GET /api/push/vapid-key/`, `POST /api/push/subscribe/`, `POST /api/push/test/` | Configuración del sistema, prueba de Telegram y gestión de suscripciones Web Push |

### 8.2 Canal WebSocket en Tiempo Real (`/ws/map/`)
- **Cliente → Servidor:** `ping`, `auth`, `request_snapshot` (con límite de frecuencia de 3 segundos).
- **Servidor → Cliente:** `initial_snapshot`, `pong`, `auth_invalid`, `throttled`, `alert_upserted`, `alert_deleted`, `waste_point_upserted`, `waste_point_deleted`, `route_upserted`, `route_deleted`, `truck_run_upserted`, `truck_run_ended`, `truck_position`.
- Valida la cabecera `Origin` en producción contra `CORS_ALLOWED_ORIGINS`, `CSRF_TRUSTED_ORIGINS` y `ALLOWED_HOSTS`.

---

## 9. Estructura del Repositorio

```text
EcoAlerta/
├── .github/
│   └── workflows/
│       └── deploy.yml              # Pipeline CI/CD (Django check/test, Cargo check WASM, Coolify)
├── backend/
│   ├── alerts/
│   │   ├── management/commands/    # ensure_admin, seed_waste_points, seed_collection_routes, seed_data
│   │   ├── migrations/             # 14 migraciones de esquema (0001 a 0014)
│   │   ├── templates/admin/        # Plantilla personalizada para configuración Gemini en Django Admin
│   │   ├── admin.py                # Registro y gestión administrativa
│   │   ├── consumers.py            # Consumidor WebSocket (MapLiveConsumer)
│   │   ├── models.py               # Modelos de datos y helpers de permisos
│   │   ├── notifications.py        # Web Push VAPID y Telegram Bot API
│   │   ├── road_snapping.py        # Integración OSRM y simplificación RDP
│   │   ├── routing.py              # Enrutamiento ASGI WebSocket
│   │   ├── serializers.py          # Serializadores DRF
│   │   ├── signals.py              # Difusión WebSocket y notificaciones post-commit
│   │   ├── tests.py                # Suite de 62 pruebas automatizadas
│   │   ├── tracking.py             # Filtrado, persistencia y difusión GPS de camiones
│   │   ├── urls.py                 # Rutas de la API REST
│   │   └── views.py                # Lógica de negocio y endpoints API
│   ├── ecoalerta_backend/
│   │   ├── asgi.py                 # Enrutador ASGI (HTTP + WebSocket)
│   │   ├── settings.py             # Configuración de seguridad, DB, Redis, CORS, DRF
│   │   ├── urls.py                 # URLs raíz
│   │   └── wsgi.py                 # Punto de entrada WSGI
│   ├── Dockerfile                  # Imagen Python 3.12 Slim + Uvicorn
│   ├── .env.example                # Plantilla de variables de entorno
│   ├── manage.py                   # CLI de Django
│   └── requirements.txt            # Dependencias Python
├── frontend-wasm/
│   ├── src/
│   │   ├── components/             # 17 componentes Leptos (mapa, dashboard, editor, modales, panel)
│   │   ├── api.rs                  # Construcción de URLs REST/WebSocket y helpers
│   │   ├── geo.rs                  # Cálculo Haversine y referencias geográficas de Pasco
│   │   ├── main.rs                 # Estado reactivo global y ciclo de sincronización
│   │   ├── models.rs               # Estructuras y enums serializables (serde)
│   │   └── storage.rs              # Persistencia local de sesión y cooldown
│   ├── Cargo.toml / Cargo.lock     # Dependencias Rust
│   ├── Trunk.toml                  # Servidor de desarrollo y proxies /api, /ws, /media
│   ├── index.html                  # Plantilla HTML, estilos y puente JS (Leaflet, GIS, Turnstile, Tracker)
│   ├── manifest.json               # Manifiesto PWA
│   ├── sw.js                       # Service Worker (caché offline y Web Push)
│   ├── nginx.conf                  # Nginx con soporte MIME WASM, Gzip y políticas de caché
│   ├── docker-entrypoint.sh        # Inyección dinámica de BACKEND_URL
│   └── Dockerfile                  # Build multi-stage (Rust -> Nginx 1.27 Alpine)
├── docker-compose.yml              # Orquestación local/servidor (PostgreSQL, Redis, Backend, Frontend)
├── MEMORIA_DESCRIPTIVA.md          # Presente documento técnico
└── README.md                       # Guía rápida de ejecución
```

---

## 10. Seguridad y Buenas Prácticas Implementadas

- **Configuración segura por defecto:** `DEBUG=False` por defecto; `SECRET_KEY` obligatoria en producción.
- **Protección de cabeceras y cookies (cuando `DEBUG=False`):** `SESSION_COOKIE_SECURE`, `CSRF_COOKIE_SECURE`, `SECURE_CONTENT_TYPE_NOSNIFF`, `SECURE_BROWSER_XSS_FILTER` y `X_FRAME_OPTIONS = "DENY"`.
- **Soporte seguro para Reverse Proxy HTTPS:** `USE_X_FORWARDED_HOST` y `SECURE_PROXY_SSL_HEADER`.
- **Autenticación y autorización granular:** DRF `TokenAuthentication`, invalidación de token al cerrar sesión, validación de roles (`is_staff`, `is_superuser`, `recolectores`, `serenazgo`) y protección contra asignación masiva de campos privilegiados (`status`, resolución).
- **Límites de tasa (`throttling`):**
  - `anon`: `60/min`, `user`: `300/min`, `sync`: `1200/min`
  - `alert_create`: `10/h`, `alert_confirm`: `30/min`, `image_upload`: `15/min`
  - `login_attempt`: `10/min`, `register`: `10/h`, `gps_ingest`: `120/min`
  - `gemini_user_minute`: `3/min`, `gemini_user_day`: `25/day`, `gemini_ip`: `6/min`
- **Anti-bot y privacidad:** integración con Cloudflare Turnstile, ocultamiento de identidad/evidencia en alertas de Seguridad Ciudadana y ocultamiento de conductor/placa en el seguimiento público de camiones.
- **Exclusión de secretos:** el archivo `.gitignore` excluye archivos `.env`, bases de datos locales, archivos subidos y artefactos de compilación (`target/`, `dist/`, `staticfiles/`).

---

## 11. Variables de Entorno Relevantes

| Variable | Servicio | Descripción |
| :--- | :--- | :--- |
| `SECRET_KEY` | Backend | Clave secreta de Django (obligatoria en producción). |
| `DEBUG` | Backend | Modo de depuración (`False` en producción). |
| `ALLOWED_HOSTS` | Backend | Dominios permitidos separados por comas. |
| `CORS_ALLOWED_ORIGINS` | Backend | Orígenes permitidos para CORS y WebSocket. |
| `CSRF_TRUSTED_ORIGINS` | Backend | Orígenes confiables para protección CSRF. |
| `DATABASE_URL` / `DB_*` | Backend | Conexión PostgreSQL (`DB_HOST`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_PORT`). |
| `REDIS_URL` | Backend | URL de Redis para `channels-redis` y caché (opcional en instancia única). |
| `GOOGLE_CLIENT_ID` | Backend | Client ID de Google Cloud Console para OAuth (opcional). |
| `TURNSTILE_SITEKEY` / `TURNSTILE_SECRET_KEY` / `TURNSTILE_ENABLED` | Backend | Configuración anti-bot de Cloudflare Turnstile. |
| `GEMINI_API_KEY` / `GEMINI_MODEL` | Backend | Clave y modelo de Google Gemini Vision (también configurable en Admin). |
| `OSRM_URL` | Backend | URL de servidor OSRM propio para producción (también configurable en Admin). |
| `VAPID_PRIVATE_KEY` / `VAPID_PUBLIC_KEY` / `VAPID_CLAIM_EMAIL` | Backend | Llaves VAPID para Web Push (auto-generadas si se omiten). |
| `TELEGRAM_ENABLED` / `TELEGRAM_BOT_TOKEN` / `TELEGRAM_CHAT_ID` | Backend | Integración con Bot de Telegram para alertas inmediatas. |
| `PUBLIC_APP_URL` | Backend | URL pública del frontend para enlaces en notificaciones. |
| `ADMIN_USERNAME` / `ADMIN_PASSWORD` / `ADMIN_EMAIL` | Backend | Credenciales iniciales usadas por `ensure_admin` (definir siempre valores seguros en producción). |
| `BACKEND_URL` | Frontend | URL pública de la API inyectada en `index.html` por Nginx al arrancar. |

---

## 12. Despliegue y Operación

### 12.1 Docker Compose (Local / Servidor)
El archivo `docker-compose.yml` levanta cuatro servicios: `db` (PostgreSQL 15 Alpine), `ecoalerta_redis` (Redis 7 Alpine), `backend` (Django + Uvicorn en puerto 8000 con volumen `media_data`) y `frontend` (Nginx sirviendo WASM en puerto 80).

```bash
docker compose up --build
```

Al iniciar el contenedor `backend`, se ejecuta automáticamente:
1. `python manage.py migrate --noinput`
2. `python manage.py collectstatic --noinput`
3. `python manage.py seed_waste_points --if-empty`
4. `python manage.py seed_collection_routes --if-empty`
5. `python manage.py ensure_admin`
6. `uvicorn ecoalerta_backend.asgi:application --host 0.0.0.0 --port 8000 --proxy-headers --forwarded-allow-ips='*' --ws-ping-interval 25 --ws-ping-timeout 30`

### 12.2 Despliegue en Producción (Coolify / VPS)
Para producción se recomienda desplegar tres recursos independientes con certificados SSL gestionados automáticamente (HTTPS / WSS):
1. **PostgreSQL** (`ecoalerta-db`) con volumen persistente.
2. **Backend** construido desde `/backend/Dockerfile`, exponiendo el puerto `8000`, con almacenamiento persistente montado en `/app/media` y las variables de entorno definidas en la sección 11. Opcionalmente añadir un servicio **Redis** para despliegues con múltiples réplicas.
3. **Frontend** construido desde `/frontend-wasm/Dockerfile`, exponiendo el puerto `80` y configurando `BACKEND_URL` con la URL HTTPS pública del backend (sin barra final `/`).

### 12.3 Integración y Entrega Continua (GitHub Actions)
El flujo `.github/workflows/deploy.yml` se ejecuta en cada `push` o `pull_request` hacia `main` con tres trabajos:
1. **`backend-ci`**: instala dependencias en Python 3.12, ejecuta `python manage.py check` y la suite `python manage.py test alerts`.
2. **`frontend-ci`**: configura Rust estable con target `wasm32-unknown-unknown`, reutiliza caché de Cargo y verifica la compilación con `cargo check --manifest-path frontend-wasm/Cargo.toml --target wasm32-unknown-unknown`.
3. **`deploy`**: si ambas verificaciones aprueban en `main` y existe el secreto `COOLIFY_DEPLOY_WEBHOOK_URL`, dispara el redespliegue automático mediante webhook.

---

## 13. Pruebas y Verificación

El proyecto cuenta con una suite de **62 pruebas automatizadas** en `backend/alerts/tests.py` que cubren:
- Autenticación, registro, cierre de sesión con invalidación de token y control de permisos por rol (`ciudadano`, `recolectores`, `serenazgo`, `is_staff`, `is_superuser`).
- Creación, moderación, confirmación comunitaria (`+1`), anti-spam (cooldown y proximidad de 50 m), protección contra asignación masiva y exportación CSV.
- Subida y compresión automática de imágenes a WebP, detección de duplicados por hash (`SHA-256` / `dHash`) y privacidad de evidencia ciudadana.
- Vigencia efímera (TTL 6 h) y anonimato público en denuncias de Seguridad Ciudadana.
- Gestión de rutas, paradas, privacidad de camiones, restricción de turno único abierto, comandos de inicialización (`seed_collection_routes`, `seed_waste_points`), difusión WebSocket, filtrado/ingesta GPS por lotes y ajuste vial OSRM.
- Configuración de Google Gemini Vision, caché previa, bloqueo de concurrencia y permisos.
- Despacho de notificaciones Web Push (VAPID) y Telegram Bot API.

Además, el frontend se valida con compilación estática para el target `wasm32-unknown-unknown` de Rust.

---

## 14. Recomendaciones para Producción y Mejoras Futuras

- **Servidor OSRM propio:** reemplazar el endpoint público de demostración (`router.project-osrm.org`) por una instancia propia cargada con el extracto de OpenStreetMap de Perú mediante `OSRM_URL`.
- **Claves reales de servicios externos:** sustituir las claves de prueba de Cloudflare Turnstile, definir una `SECRET_KEY` aleatoria robusta y configurar credenciales de administrador seguras mediante variables de entorno (`ADMIN_USERNAME`, `ADMIN_PASSWORD`, `ADMIN_EMAIL`) antes de exponer la plataforma públicamente.
- **Almacenamiento persistente y respaldos:** programar copias de seguridad periódicas de PostgreSQL y de los volúmenes `/app/media` y evidencia privada.
- **Evolución futura:** integración de sensores IoT ambientales (calidad de aire/agua), analítica predictiva de acumulación de residuos y aplicación móvil nativa para conductores y personal de Serenazgo.
