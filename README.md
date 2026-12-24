# EcoAlerta — Plataforma de Monitoreo Ambiental y Seguridad Ciudadana (Cerro de Pasco)

EcoAlerta es una plataforma web progresiva (PWA) de ciencia ciudadana, gestión municipal y seguridad ciudadana en tiempo real para **Cerro de Pasco, Perú**. Permite reportar, visualizar, verificar y gestionar incidentes ambientales (minería, residuos sólidos, agua y aire), puntos de acopio municipal, flota de camiones recolectores y denuncias de seguridad ciudadana.

Para la documentación técnica completa, arquitectura, modelo de datos, API REST, WebSockets, seguridad y guía de despliegue, consulta **[MEMORIA_DESCRIPTIVA.md](MEMORIA_DESCRIPTIVA.md)**.

---

## Tecnologías Principales

- **Backend**: Python 3.12, Django 5+, Django REST Framework, Django Channels (Uvicorn ASGI), PostgreSQL y Redis (opcional para despliegue multiréplica).
- **Frontend**: Rust + Leptos (0.6) compilado a **WebAssembly (WASM)** mediante Trunk, servido con **Nginx**.
- **Tiempo real**: WebSockets (`ws/map/` / `wss://`) con respaldo HTTP de sincronización mediante `ETag`.
- **Inteligencia Artificial y Notificaciones**: Google Gemini Vision API (opcional/configurable), Web Push (VAPID) y Telegram Bot API.
- **Mapas y Enrutamiento**: Leaflet, OpenStreetMap, Esri Satellite/Topo y OSRM para ajuste vial de rutas.
- **Despliegue**: Docker multi-stage, Docker Compose y GitHub Actions.

---

## Ejecución Rápida con Docker Compose

```bash
docker compose up --build
```

- **Frontend WASM**: `http://localhost:8080`
- **Backend API**: `http://localhost:8000/api/`
- **Panel Administrativo Django**: `http://localhost:8000/admin/`

> Antes de desplegar en producción, define las variables de entorno `SECRET_KEY`, `DB_PASSWORD`, `ALLOWED_HOSTS`, `CORS_ALLOWED_ORIGINS` y `CSRF_TRUSTED_ORIGINS` (plantilla en [backend/.env.example](backend/.env.example)).

---

## Desarrollo Local

### Backend (Python / Django)

```bash
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py seed_waste_points --if-empty
python manage.py seed_collection_routes --if-empty
python manage.py runserver
```

Pruebas automatizadas:

```bash
python manage.py test alerts
```

### Frontend (Rust / Leptos WebAssembly)

Requiere Rust y Trunk:

```bash
rustup target add wasm32-unknown-unknown
cargo install --locked trunk
cd frontend-wasm
trunk serve
```

Compilación para producción:

```bash
cd frontend-wasm
trunk build --release
```

---

## Estructura del Repositorio

```text
EcoAlerta/
├── .github/workflows/deploy.yml   # Pipeline CI/CD (Backend, Frontend WASM y Coolify)
├── backend/                       # API REST, WebSockets ASGI, modelos y pruebas (Django)
│   ├── alerts/                    # Aplicación principal (alertas, acopio, flota, IA, push)
│   ├── ecoalerta_backend/         # Configuración Django, ASGI/WSGI y rutas raíz
│   ├── Dockerfile                 # Imagen de producción con Uvicorn
│   ├── .env.example               # Plantilla de variables de entorno
│   └── requirements.txt           # Dependencias Python
├── frontend-wasm/                 # Aplicación SPA/PWA en Rust + Leptos WebAssembly
│   ├── src/                       # Lógica reactiva, API, estado, geolocalización y UI
│   ├── index.html                 # Plantilla base, estilos y puente Leaflet/GIS/Turnstile
│   ├── manifest.json              # Manifiesto PWA
│   ├── sw.js                      # Service Worker (caché offline y Web Push)
│   ├── nginx.conf                 # Configuración Nginx con Gzip y caché inmutable
│   └── Dockerfile                 # Build multi-stage Rust -> Nginx
├── docker-compose.yml             # Orquestación local/servidor (DB, Redis, Backend, Frontend)
├── MEMORIA_DESCRIPTIVA.md         # Memoria descriptiva técnica del proyecto
└── README.md                      # Guía rápida de instalación y uso
```
