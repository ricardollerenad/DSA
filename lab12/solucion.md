# Aplicativo de Login con Flask, MySQL y Docker

![Flask](https://img.shields.io/badge/Flask-3.1-000000?logo=flask&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.4-4479A1?logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-proxy%20reverso-009639?logo=nginx&logoColor=white)

Guía paso a paso para desplegar una aplicación web con **Flask + MySQL + phpMyAdmin** en contenedores **Docker**, publicada detrás de **Nginx**, con inicio de sesión (sesión + JWT) y creación de usuarios desde un panel, usando **HTMX** y **Tailwind CSS**.

> [!NOTE]
> Esta guía está pensada para estudiantes de instituto. Cada fase termina con una **verificación**: no avances a la siguiente fase si la anterior no funciona.

## Tabla de contenido

- [Qué vas a construir](#qué-vas-a-construir)
- [Requisitos previos](#requisitos-previos)
- [Estructura final del proyecto](#estructura-final-del-proyecto)
- [Fase 1: Preparación del entorno](#fase-1-preparación-del-entorno)
- [Fase 2: Login con sesión y JWT](#fase-2-login-con-sesión-y-jwt)
- [Fase 3: Crear usuarios y contraseñas](#fase-3-crear-usuarios-y-contraseñas)
- [Fase 4: Próximos pasos](#fase-4-próximos-pasos)
- [Solución de problemas](#solución-de-problemas)
- [Seguridad y buenas prácticas](#seguridad-y-buenas-prácticas)
- [Glosario](#glosario)

---

## Qué vas a construir

```text
Navegador ──► Nginx (puerto 80) ──┬──► Flask + Gunicorn (127.0.0.1:5000) ──► MySQL
                                  └──► phpMyAdmin       (127.0.0.1:8080) ──► MySQL
```

| Fase | Resultado |
|------|-----------|
| 1 | Flask, MySQL y phpMyAdmin corriendo en Docker, con Nginx como puerta de entrada |
| 2 | Pantalla de login, panel privado y token JWT |
| 3 | Formulario para crear usuarios (solo admin) con tabla que se actualiza sin recargar |

## Requisitos previos

| Requisito | Para qué sirve |
|-----------|----------------|
| Servidor Linux (Debian/Ubuntu) con acceso `sudo` | Donde se instalará todo |
| [Docker](https://docs.docker.com/engine/install/) y Docker Compose v2 | Ejecutar los contenedores |
| Conocimientos básicos de terminal | Crear carpetas y ejecutar comandos |
| Un editor de texto (VS Code, nano, etc.) | Crear los archivos |

Comprueba que Docker funciona:

```bash
docker --version
docker compose version
```

## Estructura final del proyecto

```text
aplicativo/login/
├── .env                  # Secretos reales (NO se sube a GitHub)
├── .env.example          # Plantilla sin secretos (SÍ se sube)
├── .gitignore
├── docker-compose.yml
├── Dockerfile
├── requirements.txt
├── README.md
└── app/
    ├── app.py
    └── templates/
        ├── login.html
        └── dashboard.html
```

> [!NOTE]
> El archivo de configuración de Nginx vive **fuera** del proyecto, en `/etc/nginx/conf.d/`.

---

## Fase 1: Preparación del entorno

### Paso 1: Crear la estructura de carpetas

```bash
mkdir -p aplicativo/login/app
cd aplicativo/login
touch .env .env.example .gitignore docker-compose.yml Dockerfile requirements.txt app/app.py
```

### Paso 2: Variables de entorno

Las variables de entorno guardan contraseñas y configuración **fuera del código**.

**`.env`**

```ini
# MySQL
MYSQL_ROOT_PASSWORD=cambiar_root_password_seguro
MYSQL_DATABASE=flask_db
MYSQL_USER=flask_user
MYSQL_PASSWORD=cambiar_user_password_seguro
MYSQL_PORT=3306

# Flask
FLASK_ENV=production
SECRET_KEY=cambiar_secret_key_muy_larga_y_aleatoria
APP_INTERNAL_PORT=5000

# phpMyAdmin
PMA_INTERNAL_PORT=8080
```

> [!TIP]
> Para generar una `SECRET_KEY` aleatoria ejecuta: `openssl rand -hex 32`

**`.env.example`** (copia del anterior pero **sin** contraseñas reales; esta sí se sube a GitHub):

```ini
MYSQL_ROOT_PASSWORD=
MYSQL_DATABASE=flask_db
MYSQL_USER=flask_user
MYSQL_PASSWORD=
MYSQL_PORT=3306
FLASK_ENV=production
SECRET_KEY=
APP_INTERNAL_PORT=5000
PMA_INTERNAL_PORT=8080
```

**`.gitignore`**

```gitignore
.env
__pycache__/
*.pyc
.venv/
.idea/
.vscode/
```

> [!CAUTION]
> **Nunca subas el archivo `.env` a GitHub.** Contiene contraseñas. El `.gitignore` de arriba evita que Git lo incluya.

### Paso 3: Aplicación Flask mínima

**`requirements.txt`**

```text
Flask==3.1.0
gunicorn==23.0.0
PyMySQL==1.1.1
python-dotenv==1.0.1
```

**`app/app.py`**: incluye un endpoint `/health` que comprueba que Flask realmente puede hablar con MySQL.

```python
import os

import pymysql
from flask import Flask, jsonify, request

app = Flask(__name__)
app.config["SECRET_KEY"] = os.getenv("SECRET_KEY", "dev-secret")


def get_db_connection():
    """Abre una conexión nueva a MySQL usando las variables de entorno."""
    return pymysql.connect(
        host=os.getenv("DB_HOST", "db"),
        port=int(os.getenv("DB_PORT", "3306")),
        user=os.getenv("MYSQL_USER"),
        password=os.getenv("MYSQL_PASSWORD"),
        database=os.getenv("MYSQL_DATABASE"),
        cursorclass=pymysql.cursors.DictCursor,
        connect_timeout=5,
    )


def request_client_ip():
    """IP real del cliente (Nginx la envía en X-Forwarded-For)."""
    return request.headers.get("X-Forwarded-For", request.remote_addr)


@app.get("/")
def index():
    return jsonify({
        "service": "flask-api",
        "status": "ok",
        "forwarded_for": request_client_ip(),
    }), 200


@app.get("/health")
def health():
    try:
        conn = get_db_connection()
        with conn.cursor() as cursor:
            cursor.execute("SELECT 1 AS db_ok;")
            row = cursor.fetchone()
        conn.close()
        return jsonify({"status": "healthy", "db": row}), 200
    except Exception as exc:
        return jsonify({"status": "unhealthy", "error": str(exc)}), 500
```

### Paso 4: Imagen Docker de Flask

Usamos una imagen ligera de Python y **Gunicorn** (servidor de producción) escuchando en el puerto 5000 dentro de la red de Docker.

**`Dockerfile`**

```dockerfile
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /code

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY ./app /code/app

EXPOSE 5000

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "--workers", "2", "--threads", "4", "--timeout", "60", "app.app:app"]
```

### Paso 5: Orquestación con Docker Compose

Definimos tres servicios:

| Servicio | Función | Detalle |
|----------|---------|---------|
| `db` | Base de datos MySQL 8.4 | Volumen persistente y *healthcheck* |
| `web` | Flask + Gunicorn | Espera a que MySQL esté sano antes de arrancar |
| `phpmyadmin` | Administrador visual de MySQL | Publicado solo en `127.0.0.1` |

**`docker-compose.yml`**

```yaml
services:
  db:
    image: mysql:8.4
    container_name: flask_mysql_db
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    volumes:
      - mysql_data:/var/lib/mysql
    networks:
      - backend_net
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-u", "root", "-p${MYSQL_ROOT_PASSWORD}"]
      interval: 5s
      timeout: 5s
      retries: 15
      start_period: 15s

  web:
    build: .
    container_name: flask_gunicorn_web
    restart: unless-stopped
    env_file:
      - .env
    environment:
      DB_HOST: db
      DB_PORT: 3306
    ports:
      - "127.0.0.1:${APP_INTERNAL_PORT:-5000}:5000"
    depends_on:
      db:
        condition: service_healthy
    networks:
      - backend_net

  phpmyadmin:
    image: phpmyadmin:5.2
    container_name: flask_phpmyadmin
    restart: unless-stopped
    environment:
      PMA_HOST: db
      PMA_PORT: 3306
    ports:
      - "127.0.0.1:${PMA_INTERNAL_PORT:-8080}:80"
    depends_on:
      db:
        condition: service_healthy
    networks:
      - backend_net

networks:
  backend_net:
    driver: bridge

volumes:
  mysql_data:
```

> [!NOTE]
> Los puertos se publican como `127.0.0.1:5000`, lo que significa que **solo se puede entrar desde el propio servidor**. El acceso desde fuera lo da Nginx en el siguiente paso.

Levanta los contenedores y verifica:

```bash
docker compose up -d --build
docker compose ps
curl -i http://127.0.0.1:5000/health
```

Resultado esperado: los tres contenedores en estado `Up` y `/health` respondiendo `200 OK`.

### Paso 6: Nginx como proxy reverso

Nginx recibe las peticiones en el puerto 80 y las reenvía a Flask o a phpMyAdmin.

Instalar Nginx:

```bash
sudo apt update
sudo apt install -y nginx
sudo systemctl enable --now nginx
```

Crear **`/etc/nginx/conf.d/flask_ip_proxy.conf`**:

```nginx
upstream flask_upstream {
    server 127.0.0.1:5000;
    keepalive 16;
}

upstream pma_upstream {
    server 127.0.0.1:8080;
    keepalive 8;
}

server {
    listen 80;
    server_name _;

    client_max_body_size 16M;

    # Aplicación Flask en la raíz de la IP
    location / {
        proxy_pass http://flask_upstream;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 10s;
        proxy_read_timeout 60s;
    }

    # phpMyAdmin bajo la ruta /pma/
    location /pma/ {
        # Para limitar el acceso a tu IP, descomenta estas dos líneas:
        # allow TU.IP.DE.ADMIN;
        # deny all;

        proxy_pass http://pma_upstream/;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Valida la sintaxis y recarga Nginx:

```bash
sudo nginx -t
sudo systemctl reload nginx
```

> [!TIP]
> Si al abrir la IP ves la página "Welcome to nginx" en lugar de tu aplicación, el sitio por defecto de Nginx está tomando prioridad. Desactívalo con:
> `sudo rm /etc/nginx/sites-enabled/default && sudo systemctl reload nginx`

### Paso 7: Verificación de la Fase 1

Define la IP de tu servidor una sola vez (cambia el valor por el tuyo) y úsala en todos los comandos:

```bash
export SERVER_IP=192.168.1.101
```

| # | Qué se comprueba | Comando | Resultado esperado |
|---|------------------|---------|--------------------|
| 1 | Nginx llega a Flask | `curl -i http://$SERVER_IP/` | `200 OK` y `forwarded_for` con tu IP |
| 2 | Flask llega a MySQL | `curl -i http://$SERVER_IP/health` | `200 OK` con `"db": {"db_ok": 1}` |
| 3 | Nginx llega a phpMyAdmin | `curl -I http://$SERVER_IP/pma/` | Respuesta sin bucle de redirecciones |
| 4 | Aislamiento de puertos | `sudo ss -tulpn \| grep -E '5000\|8080\|3306'` | 5000 y 8080 en `127.0.0.1`; 3306 **no** aparece |

Lista de control:

- [ ] `docker compose ps` muestra los 3 contenedores `Up`
- [ ] `/` responde 200
- [ ] `/health` responde 200 con `db_ok: 1`
- [ ] `/pma/` carga el login de phpMyAdmin
- [ ] MySQL (3306) no está expuesto hacia afuera

---

## Fase 2: Login con sesión y JWT

### Cómo funciona

Antes de escribir código, entendamos qué papel cumple cada pieza:

| Pieza | Para qué sirve |
|-------|----------------|
| **Sesión de Flask** | Una cookie firmada que recuerda que ya iniciaste sesión en el navegador |
| **JWT** | Un token firmado que sirve para autorizar peticiones a una API (`Authorization: Bearer <token>`) |
| **HTMX** | Envía el formulario y actualiza partes de la página **sin recargarla** |
| **Tailwind CSS** | Da estilos con clases directamente en el HTML |

Flujo del login:

1. El usuario envía el formulario (`POST /auth/login`).
2. Flask busca el usuario en MySQL y verifica la contraseña con `check_password_hash`.
3. Si es correcta, genera un JWT y guarda al usuario en la sesión.
4. Responde con `HX-Redirect: /dashboard` para llevarlo al panel.

> [!NOTE]
> Estamos accediendo por IP con HTTP. En HTTP plano la opción `Secure` de las cookies no funciona; actívala cuando pases a HTTPS. Mientras tanto usamos `SESSION_COOKIE_HTTPONLY = True` y `SESSION_COOKIE_SAMESITE = "Lax"`.

### Parte 1: Dependencias

Agrega PyJWT a **`requirements.txt`**:

```text
Flask==3.1.0
gunicorn==23.0.0
PyMySQL==1.1.1
python-dotenv==1.0.1
PyJWT==2.9.0
```

Crea la carpeta de plantillas:

```bash
mkdir -p app/templates
touch app/templates/login.html app/templates/dashboard.html
```

### Parte 2: Pantalla de login (`app/templates/login.html`)

Decisiones de diseño:

- **Contraste claro:** fondo oscuro suave y un color de acento (`indigo`) para la acción principal.
- **Accesibilidad:** etiquetas asociadas con `for`/`id`, `autocomplete`, mensaje de error con `role="alert"` y botón para mostrar/ocultar la contraseña.
- **HTMX:** `hx-post="/auth/login"` envía el formulario y `hx-target="#login-feedback"` muestra el resultado sin recargar.

> [!IMPORTANT]
> Por defecto HTMX **no muestra** las respuestas con error (401, 400, etc.). La etiqueta `<meta name="htmx-config" ...>` del `<head>` le indica que sí debe mostrarlas; sin ella, los mensajes de "credenciales inválidas" no aparecerían.

<details>
<summary><strong>Ver código completo de <code>login.html</code></strong></summary>

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="htmx-config" content='{"responseHandling":[{"code":"204","swap":false},{"code":"[23]..","swap":true},{"code":"[45]..","swap":true,"error":true},{"code":"...","swap":true}]}' />
  <title>Iniciar sesión · Acceso Seguro</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://unpkg.com/htmx.org@2.0.4"></script>
</head>
<body class="min-h-screen bg-slate-950 text-slate-100 flex items-center justify-center p-4 antialiased">
  <main class="w-full max-w-md">
    <div class="bg-slate-900 border border-slate-800 rounded-2xl shadow-2xl p-6 sm:p-8 space-y-6">
      <!-- Encabezado -->
      <div class="space-y-1.5">
        <div class="inline-flex items-center gap-2 text-xs font-medium text-indigo-400 bg-indigo-500/10 border border-indigo-500/20 px-2.5 py-1 rounded-full">
          <span>Sesión + JWT</span>
        </div>
        <h1 class="text-2xl font-semibold tracking-tight text-white">Bienvenido</h1>
        <p class="text-sm text-slate-400">Ingresa tus credenciales para acceder a tu sesión.</p>
      </div>

      <!-- Aquí HTMX muestra los mensajes de éxito o error -->
      <div id="login-feedback" aria-live="polite" class="min-h-[1.25rem]"></div>

      <!-- Formulario HTMX -->
      <form
        id="login-form"
        hx-post="/auth/login"
        hx-target="#login-feedback"
        hx-swap="innerHTML"
        hx-disabled-elt="find button[type='submit']"
        class="space-y-4"
        novalidate
      >
        <div>
          <label for="username" class="block text-sm font-medium text-slate-300 mb-1.5">
            Usuario o correo
          </label>
          <input
            id="username"
            name="username"
            type="text"
            required
            autocomplete="username"
            placeholder="ej. admin"
            class="w-full rounded-xl bg-slate-950 border border-slate-700 px-3.5 py-2.5 text-sm text-white placeholder-slate-500 focus:outline-none focus:border-indigo-500 focus:ring-2 focus:ring-indigo-500/30 transition"
          />
        </div>

        <div>
          <div class="flex items-center justify-between mb-1.5">
            <label for="password" class="block text-sm font-medium text-slate-300">
              Contraseña
            </label>
            <button
              type="button"
              id="toggle-password"
              class="text-xs font-medium text-indigo-400 hover:text-indigo-300 focus:outline-none focus:underline"
            >
              Mostrar
            </button>
          </div>
          <input
            id="password"
            name="password"
            type="password"
            required
            autocomplete="current-password"
            placeholder="••••••••"
            class="w-full rounded-xl bg-slate-950 border border-slate-700 px-3.5 py-2.5 text-sm text-white placeholder-slate-500 focus:outline-none focus:border-indigo-500 focus:ring-2 focus:ring-indigo-500/30 transition"
          />
        </div>

        <div class="flex items-center justify-between text-xs text-slate-400 pt-1">
          <label class="inline-flex items-center gap-2 cursor-pointer select-none">
            <input
              type="checkbox"
              name="remember"
              value="1"
              class="rounded border-slate-700 bg-slate-950 text-indigo-500 focus:ring-indigo-500/30"
            />
            <span>Mantener sesión activa</span>
          </label>
          <span>Ruta: <code>/login</code></span>
        </div>

        <button
          type="submit"
          class="w-full inline-flex items-center justify-center gap-2 rounded-xl bg-indigo-600 hover:bg-indigo-500 active:bg-indigo-700 disabled:opacity-60 disabled:cursor-not-allowed text-white text-sm font-medium py-2.5 px-4 shadow-lg shadow-indigo-600/20 focus:outline-none focus:ring-2 focus:ring-indigo-500/50 transition"
        >
          <span>Iniciar sesión</span>
          <span class="htmx-indicator text-xs opacity-90">Validando...</span>
        </button>
      </form>
    </div>
  </main>

  <script>
    // Botón "Mostrar/Ocultar" contraseña
    const pwdInput = document.getElementById("password");
    const toggleBtn = document.getElementById("toggle-password");
    toggleBtn.addEventListener("click", () => {
      const isHidden = pwdInput.type === "password";
      pwdInput.type = isHidden ? "text" : "password";
      toggleBtn.textContent = isHidden ? "Ocultar" : "Mostrar";
    });
  </script>
</body>
</html>
```

</details>

### Parte 3: Panel privado (`app/templates/dashboard.html`)

Muestra al usuario autenticado, permite ver/copiar el JWT y cerrar sesión. Ya incluimos HTMX aquí porque lo necesitaremos en la Fase 3.

<details>
<summary><strong>Ver código completo de <code>dashboard.html</code></strong></summary>

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="htmx-config" content='{"responseHandling":[{"code":"204","swap":false},{"code":"[23]..","swap":true},{"code":"[45]..","swap":true,"error":true},{"code":"...","swap":true}]}' />
  <title>Panel principal · {{ user.username }}</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://unpkg.com/htmx.org@2.0.4"></script>
</head>
<body class="min-h-screen bg-slate-950 text-slate-100 antialiased selection:bg-indigo-500/30 selection:text-indigo-200">
  <div class="max-w-4xl mx-auto px-4 sm:px-6 py-8 space-y-6">
    <!-- Barra superior adaptable -->
    <header class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4 bg-slate-900/95 border border-slate-800 rounded-2xl px-6 py-5 shadow-lg shadow-black/25">
      <div class="space-y-1">
        <div class="inline-flex items-center gap-2 text-xs font-medium text-emerald-400">
          <span class="h-2 w-2 rounded-full bg-emerald-400"></span>
          <span>Sesión activa</span>
        </div>
        <h1 class="text-xl sm:text-2xl font-semibold tracking-tight text-white">
          Hola, {{ user.username }}
        </h1>
        <p class="text-xs sm:text-sm text-slate-400">
          Rol asignado: <span class="text-slate-200 font-medium">{{ user.role }}</span>
        </p>
      </div>

      <form method="POST" action="/auth/logout" class="shrink-0">
        <button
          type="submit"
          class="w-full sm:w-auto inline-flex items-center justify-center rounded-xl bg-slate-800 hover:bg-slate-700 active:bg-slate-800 border border-slate-700 px-4 py-2.5 text-sm font-medium text-slate-200 focus:outline-none focus:ring-2 focus:ring-slate-500 transition cursor-pointer"
        >
          Cerrar sesión
        </button>
      </form>
    </header>

    <!-- Tarjetas de resumen -->
    <section aria-label="Resumen de cuenta" class="grid grid-cols-1 sm:grid-cols-2 gap-4">
      <div class="bg-slate-900/80 border border-slate-800 rounded-2xl p-5 space-y-1.5">
        <p class="text-xs uppercase tracking-wider text-slate-400 font-medium">Identificador</p>
        <p class="text-lg font-semibold text-white">#{{ user.id }}</p>
        <p class="text-xs text-slate-500">Registrado en base de datos MySQL</p>
      </div>

      <div class="bg-slate-900/80 border border-slate-800 rounded-2xl p-5 space-y-1.5">
        <p class="text-xs uppercase tracking-wider text-slate-400 font-medium">Estado de seguridad</p>
        <p class="text-lg font-semibold text-emerald-300">Sesión + JWT emitidos</p>
        <p class="text-xs text-slate-500">Cookie HTTP-only activa en el navegador</p>
      </div>
    </section>

    <!-- Bloque de inspección del JWT -->
    <section aria-label="Token JWT" class="bg-slate-900/80 border border-slate-800 rounded-2xl p-6 space-y-3">
      <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2">
        <div>
          <h2 class="text-base font-semibold text-white">Token JWT de sesión</h2>
          <p class="text-xs sm:text-sm text-slate-400">
            Útil para autorizar peticiones hacia endpoints protegidos mediante cabecera <code class="text-slate-300">Authorization: Bearer</code>.
          </p>
        </div>
        <button
          type="button"
          id="copy-jwt-btn"
          class="self-start sm:self-auto rounded-lg bg-slate-800 hover:bg-slate-700 border border-slate-700 px-3 py-1.5 text-xs font-medium text-slate-200 focus:outline-none focus:ring-2 focus:ring-indigo-500/40 transition cursor-pointer"
        >
          Copiar token
        </button>
      </div>

      <div
        id="jwt-value"
        class="rounded-xl bg-slate-950 border border-slate-800/90 p-4 text-xs text-slate-300 font-mono break-all leading-relaxed select-all"
      >{{ jwt_token }}</div>
    </section>

    <!-- FASE 3: aquí se agregará la sección "Crear usuario y contraseña" -->
  </div>

  <script>
    // Botón "Copiar token"
    (function () {
      const copyBtn = document.getElementById("copy-jwt-btn");
      const jwtEl = document.getElementById("jwt-value");
      if (!copyBtn || !jwtEl) return;

      copyBtn.addEventListener("click", async function () {
        const text = jwtEl.textContent.trim();
        if (!text) return;
        try {
          await navigator.clipboard.writeText(text);
          const prev = copyBtn.textContent;
          copyBtn.textContent = "Copiado";
          setTimeout(() => {
            copyBtn.textContent = prev;
          }, 1800);
        } catch (_) {
          copyBtn.textContent = "Selecciona y copia";
        }
      });
    })();
  </script>
</body>
</html>
```

</details>

> [!NOTE]
> `navigator.clipboard` solo funciona en HTTPS o en `localhost`. Si pruebas por IP con HTTP y el botón "Copiar token" falla, selecciona el texto manualmente (el bloque tiene `select-all`).

### Parte 4: Backend con Sesión y JWT (`app/app.py`)

Reemplaza todo el contenido de `app/app.py` por este código. Qué hace:

1. **`ensure_auth_schema()`** crea la tabla `users` si no existe y un usuario inicial `admin`.
2. **`POST /auth/login`** valida usuario y contraseña, genera el JWT, guarda la sesión y responde con un fragmento HTML (HTMX) o con JSON (otros clientes).
3. **`GET /api/me`** valida un JWT enviado en `Authorization: Bearer <token>`.

```python
import datetime
import os

import jwt
import pymysql
from flask import (
    Flask,
    jsonify,
    make_response,
    redirect,
    render_template,
    request,
    session,
    url_for,
)
from werkzeug.security import check_password_hash, generate_password_hash

app = Flask(__name__)
app.config["SECRET_KEY"] = os.getenv("SECRET_KEY", "cambia-esta-clave-en-produccion")
app.config["SESSION_COOKIE_HTTPONLY"] = True
app.config["SESSION_COOKIE_SAMESITE"] = "Lax"
app.config["PERMANENT_SESSION_LIFETIME"] = datetime.timedelta(hours=8)

JWT_ALGORITHM = "HS256"
JWT_EXP_HOURS = int(os.getenv("JWT_EXP_HOURS", "8"))


def get_db_connection():
    return pymysql.connect(
        host=os.getenv("DB_HOST", "db"),
        port=int(os.getenv("DB_PORT", "3306")),
        user=os.getenv("MYSQL_USER"),
        password=os.getenv("MYSQL_PASSWORD"),
        database=os.getenv("MYSQL_DATABASE"),
        cursorclass=pymysql.cursors.DictCursor,
        connect_timeout=5,
        autocommit=True,
    )


def ensure_auth_schema():
    """Crea la tabla users y el usuario admin inicial si no existen."""
    conn = get_db_connection()
    try:
        with conn.cursor() as cur:
            cur.execute(
                """
                CREATE TABLE IF NOT EXISTS users (
                    id INT AUTO_INCREMENT PRIMARY KEY,
                    username VARCHAR(80) NOT NULL UNIQUE,
                    password_hash VARCHAR(255) NOT NULL,
                    role VARCHAR(32) NOT NULL DEFAULT 'user',
                    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
                ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
                """
            )
            cur.execute("SELECT id FROM users WHERE username = %s;", ("admin",))
            if not cur.fetchone():
                cur.execute(
                    "INSERT INTO users (username, password_hash, role) VALUES (%s, %s, %s);",
                    ("admin", generate_password_hash("Admin1234!"), "admin"),
                )
    finally:
        conn.close()


def create_jwt(user_row: dict) -> str:
    now = datetime.datetime.now(datetime.timezone.utc)
    payload = {
        "sub": str(user_row["id"]),
        "username": user_row["username"],
        "role": user_row["role"],
        "iat": now,
        "exp": now + datetime.timedelta(hours=JWT_EXP_HOURS),
    }
    return jwt.encode(payload, app.config["SECRET_KEY"], algorithm=JWT_ALGORITHM)


def decode_jwt(token: str) -> dict:
    return jwt.decode(token, app.config["SECRET_KEY"], algorithms=[JWT_ALGORITHM])


@app.get("/")
def index():
    if session.get("user"):
        return redirect(url_for("dashboard"))
    return redirect(url_for("login_page"))


@app.get("/login")
def login_page():
    if session.get("user"):
        return redirect(url_for("dashboard"))
    return render_template("login.html")


@app.post("/auth/login")
def auth_login():
    ensure_auth_schema()
    username = (request.form.get("username") or "").strip()
    password = request.form.get("password") or ""
    remember = request.form.get("remember") == "1"
    is_htmx = request.headers.get("HX-Request") == "true"

    if not username or not password:
        msg = "Completa tu usuario y contraseña."
        if is_htmx:
            html = (
                f'<div role="alert" class="rounded-xl bg-amber-500/10 border border-amber-500/30 '
                f'px-3.5 py-2.5 text-xs text-amber-200">{msg}</div>'
            )
            return make_response(html, 400)
        return jsonify({"error": msg}), 400

    conn = get_db_connection()
    try:
        with conn.cursor() as cur:
            cur.execute(
                "SELECT id, username, password_hash, role FROM users WHERE username = %s;",
                (username,),
            )
            user = cur.fetchone()
    finally:
        conn.close()

    if not user or not check_password_hash(user["password_hash"], password):
        msg = "Credenciales inválidas. Verifica tu usuario y contraseña."
        if is_htmx:
            html = (
                f'<div role="alert" class="rounded-xl bg-rose-500/10 border border-rose-500/30 '
                f'px-3.5 py-2.5 text-xs text-rose-200">{msg}</div>'
            )
            return make_response(html, 401)
        return jsonify({"error": msg}), 401

    token = create_jwt(user)
    session.permanent = remember
    session["user"] = {
        "id": user["id"],
        "username": user["username"],
        "role": user["role"],
    }
    session["jwt"] = token

    if is_htmx:
        html = (
            '<div class="rounded-xl bg-emerald-500/10 border border-emerald-500/30 '
            'px-3.5 py-2.5 text-xs text-emerald-200">Acceso correcto. Redirigiendo...</div>'
        )
        resp = make_response(html, 200)
        resp.headers["HX-Redirect"] = url_for("dashboard")
        return resp

    return jsonify({"status": "authenticated", "user": session["user"], "access_token": token}), 200


@app.get("/dashboard")
def dashboard():
    user = session.get("user")
    if not user:
        return redirect(url_for("login_page"))
    return render_template("dashboard.html", user=user, jwt_token=session.get("jwt", ""))


@app.post("/auth/logout")
def auth_logout():
    session.clear()
    return redirect(url_for("login_page"))


@app.get("/api/me")
def api_me():
    auth_header = request.headers.get("Authorization", "")
    if not auth_header.startswith("Bearer "):
        return jsonify({"error": "Falta token Bearer"}), 401
    token = auth_header.split(" ", 1)[1].strip()
    try:
        claims = decode_jwt(token)
        return jsonify({"valid": True, "claims": claims}), 200
    except jwt.ExpiredSignatureError:
        return jsonify({"error": "Token expirado"}), 401
    except jwt.InvalidTokenError:
        return jsonify({"error": "Token inválido"}), 401


@app.get("/health")
def health():
    try:
        ensure_auth_schema()
        conn = get_db_connection()
        with conn.cursor() as cur:
            cur.execute("SELECT 1 AS db_ok;")
            row = cur.fetchone()
        conn.close()
        return jsonify({"status": "healthy", "db": row}), 200
    except Exception as exc:
        return jsonify({"status": "unhealthy", "error": str(exc)}), 500
```

> [!WARNING]
> El usuario inicial es `admin` con contraseña `Admin1234!`. **Es solo para aprender.** En un servidor real cambia esa contraseña de inmediato.

### Parte 5: Reconstruir y probar

Desde la carpeta del proyecto (`aplicativo/login`), reconstruye el contenedor `web` para instalar PyJWT y cargar las plantillas:

```bash
docker compose up -d --build web
docker compose logs --tail=20 web
```

Pruebas (usa la variable `SERVER_IP` definida en la Fase 1):

```bash
# 1. La pantalla de login carga -> debe imprimir 200
curl -s -o /dev/null -w "%{http_code}\n" http://$SERVER_IP/login

# 2. Credenciales inválidas por HTMX -> debe devolver 401 con un mensaje HTML
curl -i -s -X POST http://$SERVER_IP/auth/login \
  -H "HX-Request: true" \
  -d 'username=admin&password=malpassword'

# 3. Credenciales válidas por HTMX -> 200, cabecera HX-Redirect y cookie de sesión
curl -i -s -c /tmp/cookies.txt -X POST http://$SERVER_IP/auth/login \
  -H "HX-Request: true" \
  -d 'username=admin&password=Admin1234!'

# 4. Login como API (sin HTMX) -> devuelve JSON con access_token; luego se valida en /api/me
TOKEN=$(curl -s -X POST http://$SERVER_IP/auth/login \
  -d 'username=admin&password=Admin1234!' \
  | python3 -c "import sys, json; print(json.load(sys.stdin)['access_token'])")

curl -i http://$SERVER_IP/api/me -H "Authorization: Bearer $TOKEN"
```

Lista de control:

- [ ] `/login` responde 200
- [ ] Contraseña incorrecta → 401 con mensaje de error
- [ ] Contraseña correcta → 200 + `HX-Redirect: /dashboard`
- [ ] `/api/me` con un token válido → `"valid": true`
- [ ] En el navegador, el login te lleva al panel y muestra tu usuario

---

## Fase 3: Crear usuarios y contraseñas

Vamos a permitir que un **admin** cree usuarios desde el panel, con HTMX, Tailwind y MySQL.

**En el backend (`app/app.py`):**

- Verificar que haya sesión activa y rol `admin` antes de crear usuarios.
- Validar los campos, comprobar duplicados y guardar siempre `generate_password_hash(password)` (**nunca** la contraseña en texto plano).
- Listar usuarios **sin** exponer `password_hash`.

**En el frontend (`app/templates/dashboard.html`):**

- Formulario HTMX (`hx-post="/admin/users"`) con botón mostrar/ocultar contraseña y selector de rol.
- Tabla `#users-list` que se actualiza al instante sin recargar la página.

### Paso 1: Actualizar `app/app.py`

**1.1.** Agrega este import junto a los demás, al inicio del archivo:

```python
from markupsafe import escape
```

> [!IMPORTANT]
> `escape()` convierte caracteres como `<` y `>` en texto inofensivo. Como aquí armamos HTML a mano con datos que escribe el usuario, **sin `escape()` alguien podría crear un usuario con código malicioso** (ataque XSS) que se ejecutaría en el panel del admin.

**1.2.** Agrega estas funciones auxiliares y la ruta nueva al final de `app.py`:

```python
def list_users_safe():
    """Devuelve los usuarios SIN la contraseña (password_hash)."""
    conn = get_db_connection()
    try:
        with conn.cursor() as cur:
            cur.execute("SELECT id, username, role, created_at FROM users ORDER BY id DESC;")
            return cur.fetchall()
    finally:
        conn.close()


def render_users_table_html(users: list) -> str:
    """Genera la tabla HTML de usuarios (con datos escapados)."""
    rows = []
    for u in users:
        rows.append(
            f'<tr class="border-b border-slate-800/80 last:border-0">'
            f'<td class="py-2.5 pr-4 text-xs text-slate-400 font-mono">#{u["id"]}</td>'
            f'<td class="py-2.5 pr-4 text-sm font-medium text-white">{escape(u["username"])}</td>'
            f'<td class="py-2.5 pr-4 text-xs"><span class="rounded-md bg-slate-800 border border-slate-700 px-2 py-0.5 text-slate-200">{escape(u["role"])}</span></td>'
            f'<td class="py-2.5 text-xs text-slate-400">{u["created_at"]}</td>'
            f"</tr>"
        )
    body = "".join(rows) or (
        '<tr><td colspan="4" class="py-4 text-center text-xs text-slate-500">No hay usuarios registrados.</td></tr>'
    )
    return (
        '<table class="w-full text-left border-collapse">'
        '<thead><tr class="border-b border-slate-800 text-[11px] uppercase tracking-wider text-slate-400">'
        '<th class="pb-2 pr-4">ID</th><th class="pb-2 pr-4">Usuario</th><th class="pb-2 pr-4">Rol</th><th class="pb-2">Creado</th>'
        f"</tr></thead><tbody>{body}</tbody></table>"
    )


@app.post("/admin/users")
def admin_create_user():
    current_user = session.get("user")
    is_htmx = request.headers.get("HX-Request") == "true"

    # 1) ¿Hay sesión?
    if not current_user:
        if is_htmx:
            return make_response('<div class="text-xs text-rose-300">Sesión expirada.</div>', 401)
        return jsonify({"error": "No autenticado"}), 401

    # 2) ¿Es admin?
    if current_user.get("role") != "admin":
        msg = "Solo los usuarios con rol admin pueden crear nuevas cuentas."
        if is_htmx:
            return make_response(
                f'<div role="alert" class="rounded-xl bg-rose-500/10 border border-rose-500/30 px-3.5 py-2.5 text-xs text-rose-200">{msg}</div>',
                403,
            )
        return jsonify({"error": msg}), 403

    # 3) Leer y validar los datos del formulario
    ensure_auth_schema()
    username = (request.form.get("new_username") or "").strip()
    password = request.form.get("new_password") or ""
    role = (request.form.get("new_role") or "user").strip()

    if role not in ("user", "admin"):
        role = "user"

    if len(username) < 3 or len(password) < 6:
        msg = "El usuario debe tener al menos 3 caracteres y la contraseña al menos 6."
        if is_htmx:
            return make_response(
                f'<div role="alert" class="rounded-xl bg-amber-500/10 border border-amber-500/30 px-3.5 py-2.5 text-xs text-amber-200">{msg}</div>',
                400,
            )
        return jsonify({"error": msg}), 400

    # 4) Comprobar duplicados y guardar
    conn = get_db_connection()
    try:
        with conn.cursor() as cur:
            cur.execute("SELECT id FROM users WHERE username = %s;", (username,))
            if cur.fetchone():
                if is_htmx:
                    return make_response(
                        f'<div role="alert" class="rounded-xl bg-amber-500/10 border border-amber-500/30 px-3.5 py-2.5 text-xs text-amber-200">El usuario &#39;{escape(username)}&#39; ya existe.</div>',
                        409,
                    )
                return jsonify({"error": f"El usuario '{username}' ya existe."}), 409

            password_hash = generate_password_hash(password)
            cur.execute(
                "INSERT INTO users (username, password_hash, role) VALUES (%s, %s, %s);",
                (username, password_hash, role),
            )
        users = list_users_safe()
    finally:
        conn.close()

    # 5) Responder
    if is_htmx:
        # El mensaje va al #create-user-feedback; la tabla se refresca con hx-swap-oob
        table_oob = f'<div id="users-list" hx-swap-oob="true" class="overflow-x-auto">{render_users_table_html(users)}</div>'
        alert_ok = (
            f'<div class="rounded-xl bg-emerald-500/10 border border-emerald-500/30 px-3.5 py-2.5 text-xs text-emerald-200">'
            f'Usuario <strong>{escape(username)}</strong> creado con rol <strong>{escape(role)}</strong>.</div>'
        )
        return make_response(alert_ok + table_oob, 201)

    return jsonify({"status": "created", "username": username, "role": role}), 201
```

**1.3.** Actualiza la ruta `/dashboard` para que envíe la lista de usuarios a la plantilla:

```python
@app.get("/dashboard")
def dashboard():
    user = session.get("user")
    if not user:
        return redirect(url_for("login_page"))
    users = list_users_safe()
    return render_template("dashboard.html", user=user, jwt_token=session.get("jwt", ""), users=users)
```

### Paso 2: Actualizar `app/templates/dashboard.html`

**2.1.** Reemplaza el comentario `<!-- FASE 3: ... -->` (dentro del `<div class="max-w-4xl mx-auto ...">`) por esta sección:

<details>
<summary><strong>Ver código de la sección "Crear usuario y contraseña"</strong></summary>

```html
    <!-- Gestión de usuarios y contraseñas (HTMX + Tailwind) -->
    <section aria-label="Crear usuario" class="bg-slate-900/80 border border-slate-800 rounded-2xl p-6 space-y-5">
      <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2">
        <div>
          <h2 class="text-base font-semibold text-white">Crear usuario y contraseña</h2>
          <p class="text-xs sm:text-sm text-slate-400">
            La contraseña se almacena cifrada (hash) en MySQL al registrar la cuenta.
          </p>
        </div>
        <span class="self-start sm:self-auto text-xs text-indigo-300 bg-indigo-500/10 border border-indigo-500/20 px-2.5 py-1 rounded-full">
          Requiere rol admin
        </span>
      </div>

      <!-- Aquí HTMX muestra el mensaje de éxito o error -->
      <div id="create-user-feedback" aria-live="polite" class="min-h-[1rem]"></div>

      <form
        id="create-user-form"
        hx-post="/admin/users"
        hx-target="#create-user-feedback"
        hx-swap="innerHTML"
        hx-on::after-request="if(event.detail.successful) this.reset();"
        class="grid grid-cols-1 sm:grid-cols-3 gap-4"
      >
        <div class="space-y-1.5">
          <label for="new_username" class="block text-xs font-medium text-slate-300">
            Nuevo usuario
          </label>
          <input
            id="new_username"
            name="new_username"
            type="text"
            required
            placeholder="ej. operador1"
            class="w-full rounded-xl bg-slate-950/90 border border-slate-700/90 px-3.5 py-2.5 text-sm text-white placeholder-slate-500 focus:outline-none focus:border-indigo-400 focus:ring-2 focus:ring-indigo-500/30 transition"
          />
        </div>

        <div class="space-y-1.5">
          <div class="flex items-center justify-between">
            <label for="new_password" class="block text-xs font-medium text-slate-300">
              Contraseña inicial
            </label>
            <button
              type="button"
              id="toggle-new-password"
              class="text-[11px] font-medium text-indigo-400 hover:text-indigo-300 focus:outline-none"
            >
              Mostrar
            </button>
          </div>
          <input
            id="new_password"
            name="new_password"
            type="password"
            required
            placeholder="Mín. 6 caracteres"
            class="w-full rounded-xl bg-slate-950/90 border border-slate-700/90 px-3.5 py-2.5 text-sm text-white placeholder-slate-500 focus:outline-none focus:border-indigo-400 focus:ring-2 focus:ring-indigo-500/30 transition"
          />
        </div>

        <div class="space-y-1.5">
          <label for="new_role" class="block text-xs font-medium text-slate-300">
            Rol
          </label>
          <div class="flex gap-2">
            <select
              id="new_role"
              name="new_role"
              class="w-full rounded-xl bg-slate-950/90 border border-slate-700/90 px-3 py-2.5 text-sm text-white focus:outline-none focus:border-indigo-400 focus:ring-2 focus:ring-indigo-500/30 transition"
            >
              <option value="user">user</option>
              <option value="admin">admin</option>
            </select>
            <button
              type="submit"
              class="shrink-0 rounded-xl bg-indigo-600 hover:bg-indigo-500 active:bg-indigo-700 text-white text-sm font-medium px-4 py-2.5 shadow-lg shadow-indigo-600/20 focus:outline-none focus:ring-2 focus:ring-indigo-400 transition cursor-pointer"
            >
              Crear
            </button>
          </div>
        </div>
      </form>

      <!-- Tabla de usuarios (HTMX la reemplaza al crear uno nuevo) -->
      <div id="users-list" class="overflow-x-auto pt-2">
        <table class="w-full text-left border-collapse">
          <thead>
            <tr class="border-b border-slate-800 text-[11px] uppercase tracking-wider text-slate-400">
              <th class="pb-2 pr-4">ID</th>
              <th class="pb-2 pr-4">Usuario</th>
              <th class="pb-2 pr-4">Rol</th>
              <th class="pb-2">Creado</th>
            </tr>
          </thead>
          <tbody>
            {% for u in users %}
            <tr class="border-b border-slate-800/80 last:border-0">
              <td class="py-2.5 pr-4 text-xs text-slate-400 font-mono">#{{ u.id }}</td>
              <td class="py-2.5 pr-4 text-sm font-medium text-white">{{ u.username }}</td>
              <td class="py-2.5 pr-4 text-xs">
                <span class="rounded-md bg-slate-800 border border-slate-700 px-2 py-0.5 text-slate-200">{{ u.role }}</span>
              </td>
              <td class="py-2.5 text-xs text-slate-400">{{ u.created_at }}</td>
            </tr>
            {% endfor %}
          </tbody>
        </table>
      </div>
    </section>
```

</details>

**2.2.** Agrega este script justo antes de `</body>` (después del script que ya existe) para mostrar/ocultar la contraseña nueva:

```html
  <script>
    // Botón "Mostrar/Ocultar" de la contraseña del nuevo usuario
    (function () {
      const newPwdInput = document.getElementById("new_password");
      const toggleNewPwd = document.getElementById("toggle-new-password");
      if (!newPwdInput || !toggleNewPwd) return;

      toggleNewPwd.addEventListener("click", function () {
        const showing = newPwdInput.type === "text";
        newPwdInput.type = showing ? "password" : "text";
        toggleNewPwd.textContent = showing ? "Mostrar" : "Ocultar";
      });
    })();
  </script>
```

### Paso 3: Reconstruir y verificar

Reconstruye el servicio web para aplicar los cambios de código y plantillas:

```bash
docker compose up -d --build web
docker compose ps
```

Resultado esperado: `flask_gunicorn_web` en estado `Up`.

**Prueba funcional en el navegador:**

1. Entra como `admin` en `http://<IP_DEL_SERVIDOR>/login`.
2. En "Crear usuario y contraseña" registra un usuario de prueba.
3. Cierra sesión.
4. Inicia sesión con el usuario nuevo.

Lista de control:

- [ ] Aparece el mensaje de confirmación en verde
- [ ] El nuevo usuario figura en la tabla **sin recargar** la página
- [ ] Crear el mismo usuario dos veces muestra un aviso de "ya existe"
- [ ] El login con las nuevas credenciales redirige a `/dashboard`
- [ ] Si entras con un usuario de rol `user` e intentas crear otro, aparece el mensaje de que solo el admin puede

---

## Fase 4: Próximos pasos

> [!NOTE]
> Esta fase está pendiente de desarrollo. Ideas para continuar:

- [ ] Definir el esquema de tablas con **SQLAlchemy**
- [ ] Escribir pruebas automáticas con **pytest** para validar endpoints y base de datos
- [ ] Activar **HTTPS** (por ejemplo con Certbot) y habilitar `SESSION_COOKIE_SECURE = True`
- [ ] Mover la contraseña inicial del `admin` a una variable de entorno

---

## Solución de problemas

| Síntoma | Causa probable | Solución |
|---------|----------------|----------|
| Se ve "Welcome to nginx" | El sitio por defecto tiene prioridad | `sudo rm /etc/nginx/sites-enabled/default` y recargar Nginx |
| `502 Bad Gateway` | El contenedor `web` no está corriendo | `docker compose ps` y `docker compose logs web` |
| `/health` devuelve 500 | Flask no conecta con MySQL | Revisa las variables del `.env` y `docker compose logs db` |
| Cambié el `.env` y nada cambia | Los contenedores usan la configuración anterior | `docker compose up -d --force-recreate` |
| MySQL ignora la contraseña nueva del `.env` | El volumen ya fue inicializado con la anterior | `docker compose down -v` (**borra los datos**) y volver a levantar |
| El login con contraseña incorrecta no muestra mensaje | Falta la etiqueta `htmx-config` | Verifica el `<meta name="htmx-config" ...>` en el `<head>` |
| phpMyAdmin redirige a la raíz del host | Usa rutas absolutas detrás del proxy | Agrega `PMA_ABSOLUTE_URI: http://<IP_DEL_SERVIDOR>/pma/` en el servicio `phpmyadmin` |
| `TemplateNotFound` | Carpeta o nombre de plantilla incorrecto | Deben estar en `app/templates/` |
| Cambié el código y no se refleja | La imagen no se reconstruyó | `docker compose up -d --build web` |

Comandos útiles:

```bash
docker compose ps                  # estado de los contenedores
docker compose logs -f web         # ver logs de Flask en vivo
docker compose restart web         # reiniciar solo Flask
docker compose down                # detener todo (conserva los datos)
```

## Seguridad y buenas prácticas

> [!WARNING]
> Esta guía es **didáctica**. Antes de usarla en un servidor real, revisa estos puntos.

- **No subas secretos a GitHub:** `.env` debe estar en `.gitignore`. Si subiste uno por error, cambia todas las contraseñas (borrar el archivo después no basta: queda en el historial de Git).
- **Cambia la contraseña del `admin`** (`Admin1234!`) y usa una `SECRET_KEY` larga y aleatoria.
- **Protege phpMyAdmin:** limita `/pma/` a tu IP en Nginx o no lo publiques en servidores reales.
- **Usa HTTPS** en cuanto tengas dominio; en HTTP las contraseñas viajan sin cifrar.
- **Nunca guardes contraseñas en texto plano:** siempre `generate_password_hash`.
- **Escapa los datos del usuario** cuando armes HTML a mano (`escape()`).
- **Tailwind por CDN** es cómodo para aprender, pero para producción se recomienda compilarlo.

## Glosario

| Término | Significado sencillo |
|---------|----------------------|
| **Contenedor** | Una "cajita" aislada que ejecuta un programa con todo lo que necesita |
| **Docker Compose** | Herramienta para definir y levantar varios contenedores con un solo archivo |
| **Proxy reverso** | Servidor (Nginx) que recibe las visitas y las reenvía a la aplicación correcta |
| **Gunicorn** | Servidor de Python para ejecutar Flask en producción |
| **Hash** | Transformación irreversible de una contraseña; se guarda el hash, no la contraseña |
| **Sesión** | Cookie firmada que mantiene tu inicio de sesión en el navegador |
| **JWT** | Token firmado que prueba quién eres al llamar a una API |
| **HTMX** | Librería que actualiza partes de la página sin recargarla |
| **Healthcheck** | Prueba automática para saber si un servicio está funcionando |
| **Variable de entorno** | Valor de configuración guardado fuera del código |
