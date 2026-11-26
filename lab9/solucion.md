# Laboratorio N°9 — Contenedorización segura de una aplicación Flask con Docker

**Curso:** Desarrollo de Aplicaciones Seguras con Python y Flask
**Entorno:** Máquina virtual con **Debian 12 (Bookworm)**
**Objetivo:** Implementar una aplicación web en un contenedor Docker para mejorar la portabilidad, el aislamiento y la seguridad del entorno de ejecución.

> **Cómo usar esta guía:** ejecuta los comandos en orden, en la terminal de tu VM. Las líneas que empiezan con `#` son **comentarios**: explican qué hace cada comando y **no se escriben** (si los copias, no pasa nada, la terminal los ignora). Los bloques marcados con 📸 indican qué captura de pantalla debes tomar como evidencia.

---

## Índice

0. Fundamento teórico (lo que debes saber antes)
1. Introducción a Git (para quien nunca lo usó)
2. Preparación del entorno y del proyecto
3. Actividad 1: Instalar Docker y verificar
4. Actividad 2: Crear el Dockerfile
5. Actividad 3: Construir la imagen
6. Actividad 4: Ejecutar el contenedor
7. Actividad 5: Buenas prácticas (usuario no root)
8. Conclusiones (modelo)
9. Solución de errores frecuentes
10. Checklist final de evidencias

---

## 0. Fundamento teórico

### ¿Qué es Docker?
Docker es una plataforma que permite **empaquetar una aplicación junto con todo lo que necesita para funcionar** y ejecutarla dentro de un **contenedor**: un entorno aislado, ligero y reproducible.

Un contenedor incluye:

| Componente | Ejemplo en este laboratorio |
|---|---|
| Código de la aplicación | `app.py` |
| Librerías necesarias | Flask (en `requirements.txt`) |
| Configuración del entorno | Variables de entorno, puerto 5000 |
| Sistema base | Una versión mínima de Linux con Python 3.12 |

### Ventajas de usar contenedores
- **Portabilidad:** funciona igual en tu VM, en la laptop de un compañero o en un servidor.
- **Aislamiento:** la aplicación no interfiere con el resto del sistema ni con otras aplicaciones.
- **Consistencia entre desarrollo y producción:** se acaba el "en mi máquina sí funciona".
- **Despliegue más rápido:** se arranca en segundos y se puede repetir fácilmente.

### ¿Qué es una imagen Docker?
Una **imagen** es la "plantilla" de solo lectura con las instrucciones y archivos para crear contenedores. Un **contenedor** es una **instancia en ejecución** de una imagen. Analogía: la imagen es la receta; el contenedor es el plato ya cocinado. De una misma imagen puedes crear muchos contenedores.

### Seguridad en contenedores (ideas clave del laboratorio)
- No guardar contraseñas, claves ni datos sensibles en el código ni dentro de la imagen.
- No ejecutar la aplicación como `root` dentro del contenedor (principio de **mínimo privilegio**).
- Usar **imágenes base oficiales y confiables**, preferiblemente ligeras (`-slim`).
- Mantener actualizadas la imagen base y las dependencias.
- Documentar la configuración y registrar cambios con Git.

---

## 1. Introducción a Git (desde cero)

### 1.1 ¿Qué es Git y para qué lo usamos?
**Git** es un sistema de **control de versiones**. Funciona como un historial de tu proyecto: cada vez que llegas a un punto importante, guardas una "foto" (llamada **commit**) con un mensaje que explica qué cambió. Así puedes:
- Ver qué cambiaste y cuándo.
- Volver a una versión anterior si algo se rompe.
- Entregar evidencias de tu trabajo (el docente puede ver tus commits).

**GitHub** es un sitio web donde se guarda una copia en la nube de tu repositorio de Git. Git es la herramienta; GitHub es el servicio donde la subes.

### 1.2 Vocabulario mínimo

| Término | Significado sencillo |
|---|---|
| **Repositorio (repo)** | La carpeta del proyecto que Git vigila y donde guarda el historial. |
| **Commit** | Una "foto" guardada del proyecto, con un mensaje descriptivo. |
| **Staging area** | Zona de espera donde eliges *qué* archivos entrarán en el próximo commit. |
| **Rama (branch)** | Línea de trabajo. Usaremos solo la principal, llamada `main`. |
| **Remoto (remote)** | La copia del repo en GitHub. Por convención se llama `origin`. |
| **Push** | Enviar tus commits de tu VM a GitHub. |

### 1.3 Flujo de trabajo básico (lo único que usaremos)

```
Modificas archivos  →  git add  →  git commit  →  git push
  (tu carpeta)        (eliges)    (guardas foto)  (subes a GitHub)
```

### 1.4 Instalar Git en Debian 12

```bash
# Actualiza la lista de paquetes disponibles
sudo apt update

# Instala Git
sudo apt install -y git

# Verifica que quedó instalado (debe mostrar algo como "git version 2.39.x")
git --version
```

### 1.5 Configurar tu identidad (solo una vez)
Git necesita saber quién hace cada commit:

```bash
# Reemplaza con TU nombre y TU correo (el mismo de tu cuenta de GitHub)
git config --global user.name "Tu Nombre Apellido"
git config --global user.email "tu_correo@ejemplo.com"

# Hace que la rama inicial se llame "main" (estándar actual de GitHub)
git config --global init.defaultBranch main

# Verifica la configuración
git config --list
```

### 1.6 Crear tu cuenta y un repositorio PRIVADO en GitHub
1. Entra a <https://github.com> y crea una cuenta (o inicia sesión).
2. Haz clic en **New** (o el botón **+** → *New repository*).
3. Nombre del repositorio: `flask-secure-app`.
4. Selecciona **Private** (el laboratorio exige repositorio privado).
5. **No** marques "Add a README", ni `.gitignore`, ni licencia (lo crearemos desde la VM).
6. Clic en **Create repository**. GitHub te mostrará la URL, por ejemplo:
   `https://github.com/TU_USUARIO/flask-secure-app.git`

> Si tu docente debe revisar el repositorio privado, agrégalo como colaborador en *Settings → Collaborators*.

### 1.7 Cómo autenticarte en GitHub: el Token de acceso
GitHub **ya no acepta tu contraseña** al hacer `git push` desde la terminal. En su lugar usa un **Personal Access Token (PAT)**, que es una clave especial que tú generas:

1. En GitHub: foto de perfil → **Settings** → **Developer settings** (al final del menú izquierdo) → **Personal access tokens** → **Tokens (classic)** → **Generate new token (classic)**.
2. *Note*: `lab9-docker`. *Expiration*: 7 o 30 días. Marca el permiso **repo**.
3. Clic en **Generate token** y **copia el token** (empieza con `ghp_...`). Solo se muestra una vez.
4. Cuando Git te pida *Username*, escribes tu usuario de GitHub; cuando pida *Password*, **pegas el token**.

> ⚠️ **Seguridad:** el token es como una contraseña. **Nunca lo escribas dentro de archivos del proyecto, del Dockerfile ni lo subas a GitHub.** Esto es justamente parte de las buenas prácticas del laboratorio.

Para no tener que pegarlo en cada `push`, puedes pedirle a Git que lo recuerde **temporalmente en memoria** (1 hora):

```bash
# Guarda las credenciales solo en memoria durante 3600 segundos (más seguro que guardarlas en disco)
git config --global credential.helper 'cache --timeout=3600'
```

---

## 2. Preparación del entorno y del proyecto

### 2.1 Actualizar el sistema e instalar herramientas base

```bash
# Actualiza índices de paquetes y aplica actualizaciones de seguridad
sudo apt update && sudo apt upgrade -y

# Instala utilidades necesarias:
#  - ca-certificates, curl, gnupg: para descargar e instalar Docker de forma segura
#  - python3, python3-venv, python3-pip: para probar la app antes de contenerizar
sudo apt install -y ca-certificates curl gnupg python3 python3-venv python3-pip

# Verifica Python (el laboratorio pide 3.10 o superior; Debian 12 trae 3.11)
python3 --version
```

### 2.2 Crear la carpeta del proyecto y el repositorio Git

```bash
# Crea la carpeta del proyecto dentro de tu carpeta personal
mkdir -p ~/flask-secure-app

# Entra a la carpeta
cd ~/flask-secure-app

# Inicializa el repositorio Git (crea una carpeta oculta .git con el historial)
git init

# Comprueba el estado actual (dirá que no hay commits todavía)
git status
```

### 2.3 Crear la aplicación Flask

Crea el archivo `app.py`. Puedes usar el editor `nano` (se guarda con `Ctrl+O`, `Enter`, y se sale con `Ctrl+X`):

```bash
nano app.py
```

Contenido de `app.py`:

```python
# app.py — Aplicación Flask mínima para el Laboratorio N°9

from flask import Flask, request
from markupsafe import escape  # Escapa caracteres peligrosos (previene XSS)

# Crea la aplicación web
app = Flask(__name__)


@app.route("/")
def index():
    """Página principal: confirma que el contenedor funciona."""
    return "<h1>Flask seguro en Docker</h1><p>Contenedor funcionando correctamente.</p>"


@app.route("/saludo")
def saludo():
    """
    Ejemplo de validación básica de datos de entrada:
    - Se limita la longitud del texto recibido (máx. 30 caracteres).
    - Se escapa la salida con escape() para evitar inyección de HTML/JavaScript.
    Prueba: /saludo?nombre=Ana
    """
    nombre = request.args.get("nombre", "mundo")[:30]
    return f"<p>Hola, {escape(nombre)}</p>"


if __name__ == "__main__":
    # host="0.0.0.0": necesario para que la app sea accesible desde FUERA del contenedor.
    # debug=False: el modo debug expone un depurador que es un riesgo de seguridad.
    app.run(host="0.0.0.0", port=5000, debug=False)
```

Crea el archivo de dependencias `requirements.txt`:

```bash
nano requirements.txt
```

```text
# Librerías que necesita la aplicación (con versión fija para que sea reproducible)
Flask==3.0.3
```

### 2.4 Probar la app SIN Docker (opcional, para comprobar que el código funciona)

```bash
# Crea un entorno virtual (un "espacio" de Python aislado solo para este proyecto)
python3 -m venv venv

# Actívalo (verás "(venv)" al inicio de la línea de la terminal)
source venv/bin/activate

# Instala las dependencias
pip install -r requirements.txt

# Ejecuta la aplicación
python app.py
```

En **otra terminal** de la VM prueba:

```bash
curl http://localhost:5000
curl "http://localhost:5000/saludo?nombre=Ana"
```

Vuelve a la primera terminal, detén la app con `Ctrl+C` y desactiva el entorno:

```bash
deactivate
```

### 2.4 Crear `.gitignore` y `.dockerignore`

**`.gitignore`** le dice a Git qué archivos **NO** debe versionar (para no subir basura ni secretos):

```bash
nano .gitignore
```

```text
# Entorno virtual de Python (pesado y local)
venv/

# Archivos temporales de Python
__pycache__/
*.pyc

# Archivos con secretos o credenciales: NUNCA se suben
.env
```

**`.dockerignore`** le dice a Docker qué archivos **NO** debe copiar dentro de la imagen:

```bash
nano .dockerignore
```

```text
# No copiar el entorno virtual ni el historial de Git a la imagen
venv/
.git/

# Archivos temporales
__pycache__/
*.pyc

# Secretos: nunca deben entrar en la imagen
.env

# El propio Dockerfile no hace falta dentro de la imagen
Dockerfile
```

---

## 3. ACTIVIDAD 1 — Instalar Docker y verificar

> En una VM Linux se instala **Docker Engine** (no Docker Desktop). Es la instalación oficial para Debian, desde el sitio de Docker (<https://www.docker.com/>).

### Paso 1: Instalar Docker Engine desde el repositorio oficial

```bash
# 1) Crea la carpeta donde se guardan las claves de los repositorios
sudo install -m 0755 -d /etc/apt/keyrings

# 2) Descarga la clave GPG oficial de Docker (sirve para verificar que los paquetes son auténticos)
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc

# 3) Permite que el sistema lea esa clave
sudo chmod a+r /etc/apt/keyrings/docker.asc

# 4) Agrega el repositorio oficial de Docker a la lista de fuentes de apt
#    (detecta solo la arquitectura y el nombre de la versión: "bookworm" en Debian 12)
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 5) Actualiza la lista de paquetes para que incluya el repositorio de Docker
sudo apt update

# 6) Instala Docker y sus componentes
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Permite usar `docker` **sin escribir `sudo` cada vez**:

```bash
# Agrega tu usuario al grupo "docker"
sudo usermod -aG docker $USER

# Aplica el cambio de grupo en esta terminal (o cierra sesión y vuelve a entrar)
newgrp docker
```

> ⚠️ **Nota de seguridad:** pertenecer al grupo `docker` equivale a tener permisos de administrador sobre la máquina. En una VM de laboratorio es aceptable; en servidores reales se controla con más cuidado.

### Paso 2: Verificar la instalación

```bash
# Muestra la versión instalada (ej.: "Docker version 27.x.x")
docker --version

# Verifica que el servicio esté activo (debe decir "active (running)"; sal con la tecla q)
sudo systemctl status docker

# Prueba oficial: descarga y ejecuta un contenedor de prueba
docker run hello-world
```

Debe aparecer el mensaje **"Hello from Docker!"**.

📸 **EVIDENCIA 1:** captura de pantalla con el resultado de `docker --version` y del mensaje "Hello from Docker!".

---

## 4. ACTIVIDAD 2 — Crear el Dockerfile

Un **Dockerfile** es un archivo de texto con las instrucciones para construir la imagen.

> El archivo debe llamarse exactamente **`Dockerfile`** (con D mayúscula, sin extensión) y estar en la **raíz del proyecto** (`~/flask-secure-app`).

```bash
# Asegúrate de estar en la carpeta del proyecto
cd ~/flask-secure-app

# Crea el archivo
nano Dockerfile
```

Contenido del `Dockerfile` (versión inicial):

```dockerfile
# FROM: imagen base. Usamos la imagen OFICIAL de Python, versión "slim" (ligera y con menos
# paquetes = menor superficie de ataque).
FROM python:3.12-slim

# WORKDIR: directorio de trabajo dentro del contenedor. Si no existe, se crea.
WORKDIR /app

# COPY: copia solo requirements.txt primero.
# (Truco: así Docker reutiliza la caché y no reinstala Flask si solo cambió app.py)
COPY requirements.txt .

# RUN: ejecuta comandos durante la CONSTRUCCIÓN de la imagen.
# --no-cache-dir evita guardar archivos temporales de pip y reduce el tamaño de la imagen.
RUN pip install --no-cache-dir -r requirements.txt

# COPY: copia el resto del código del proyecto al contenedor (respeta .dockerignore).
COPY . .

# EXPOSE: documenta que la aplicación usa el puerto 5000.
EXPOSE 5000

# CMD: comando que se ejecuta cuando el contenedor ARRANCA.
CMD ["python", "app.py"]
```

**Resumen de instrucciones usadas:**

| Instrucción | Función |
|---|---|
| `FROM` | Imagen base del contenedor |
| `WORKDIR` | Directorio de trabajo dentro del contenedor |
| `COPY` | Copia archivos al contenedor |
| `RUN` | Ejecuta comandos durante la construcción |
| `EXPOSE` | Expone el puerto de la aplicación |
| `CMD` | Comando que ejecuta la aplicación |

### Guardar el avance con Git (primer commit)

```bash
# Muestra qué archivos son nuevos o cambiaron (aparecerán en rojo = aún no preparados)
git status

# git add . → pasa TODOS los cambios a la "zona de espera" (staging).
# Respeta el .gitignore, así que el venv y el .env no se incluyen.
git add .

# git status otra vez: ahora aparecen en verde = listos para el commit
git status

# git commit → guarda la "foto" con un mensaje descriptivo (-m = mensaje)
git commit -m "Creacion de Dockerfile para aplicacion Flask"

# Muestra el historial de commits en una línea cada uno
git log --oneline
```

### Subir el proyecto a GitHub (solo la primera vez)

```bash
# Asegura que la rama principal se llame "main"
git branch -M main

# Conecta tu repo local con el de GitHub (cambia TU_USUARIO por tu usuario real)
git remote add origin https://github.com/TU_USUARIO/flask-secure-app.git

# Envía tus commits a GitHub. Te pedirá Username (tu usuario) y Password (pega el TOKEN, no tu contraseña)
git push -u origin main
```

Entra a GitHub y recarga la página del repositorio: deberías ver tus archivos.

📸 **EVIDENCIA 2:** captura del contenido del Dockerfile (`cat Dockerfile`) y, de preferencia, de `git log --oneline`.

---

## 5. ACTIVIDAD 3 — Construcción de la imagen

### Paso 1: Construir la imagen

```bash
# docker build → construye la imagen
#   -t flask-secure-app → le pone nombre (tag) a la imagen
#   .                    → el punto indica que el Dockerfile está en la carpeta actual
docker build -t flask-secure-app .
```

La primera vez descargará la imagen base de Python (puede tardar unos minutos). Debe terminar sin errores, con una línea similar a `naming to docker.io/library/flask-secure-app`.

### Paso 2: Verificar que la imagen fue creada

```bash
# Lista las imágenes que existen en tu máquina
docker images
```

Debe aparecer una fila con `REPOSITORY = flask-secure-app` y `TAG = latest`.

📸 **EVIDENCIA 3:** (a) captura del proceso de construcción (`docker build`), (b) captura de la lista de imágenes (`docker images`).

---

## 6. ACTIVIDAD 4 — Ejecución del contenedor

### Paso 1: Ejecutar el contenedor

```bash
# docker run → crea y arranca un contenedor a partir de la imagen
#   -p 5000:5000 → conecta el puerto 5000 de la VM con el puerto 5000 del contenedor
#                   (formato: PUERTO_VM:PUERTO_CONTENEDOR)
docker run -p 5000:5000 flask-secure-app
```

Verás algo como `Running on http://0.0.0.0:5000`. **La terminal queda ocupada** mostrando los registros de la app; eso es normal.

En una **segunda terminal** puedes confirmar que el contenedor está corriendo:

```bash
# Lista los contenedores en ejecución
docker ps
```

### Paso 2: Acceder a la aplicación

Elige según tu caso:

```bash
# A) Desde la propia VM, sin entorno gráfico (terminal):
curl http://localhost:5000
curl "http://localhost:5000/saludo?nombre=Ana"
```

- **B) VM con entorno gráfico:** abre el navegador y entra a `http://localhost:5000`.
- **C) Desde tu PC (fuera de la VM):** obtén la IP de la VM con:

```bash
# Muestra las interfaces de red; busca la IP de la interfaz principal (ej.: 192.168.x.x)
ip a
```

  Luego abre en el navegador de tu PC `http://IP_DE_LA_VM:5000`. Esto requiere que la VM esté en modo de red **Bridged (Adaptador puente)**, o que en modo **NAT** hayas creado una regla de reenvío de puertos (host 5000 → invitado 5000).

Para **detener** el contenedor: en la terminal donde corre, pulsa `Ctrl+C`.

📸 **EVIDENCIA 4:** (a) captura de la terminal con el contenedor en ejecución (y/o `docker ps`), (b) captura de la aplicación funcionando en el navegador (o del resultado de `curl`).

---

## 7. ACTIVIDAD 5 — Buenas prácticas: usuario no root

### El problema
Por defecto, la aplicación dentro del contenedor se ejecuta como **root** (administrador). Si alguien explotara una vulnerabilidad de la app, tendría privilegios máximos dentro del contenedor.

Compruébalo con el contenedor actual (déjalo corriendo en segundo plano):

```bash
# -d → "detached": ejecuta en segundo plano y devuelve la terminal
# --name → le da un nombre fácil de recordar
docker run -d --name flask-root -p 5000:5000 flask-secure-app

# whoami muestra con qué usuario corre el contenedor: aparecerá "root"
docker exec flask-root whoami

# Elimina este contenedor de prueba (-f fuerza la detención y borrado)
docker rm -f flask-root
```

### La solución: modificar el Dockerfile

```bash
nano Dockerfile
```

Reemplaza TODO el contenido por esta versión mejorada:

```dockerfile
# Imagen base oficial y ligera
FROM python:3.12-slim

# Variables de entorno:
#  - PYTHONDONTWRITEBYTECODE=1 → no genera archivos .pyc innecesarios
#  - PYTHONUNBUFFERED=1        → los logs salen inmediatamente en la consola
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

# MEJORA DE SEGURIDAD: crea un usuario sin privilegios llamado "appuser"
#  --create-home → crea su carpeta personal
#  --uid 1000    → identificador numérico fijo
#  --shell /usr/sbin/nologin → no permite iniciar sesión con ese usuario
RUN useradd --create-home --uid 1000 --shell /usr/sbin/nologin appuser

# Directorio de trabajo
WORKDIR /app

# Instala dependencias (aún como root, porque pip necesita permisos de instalación)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copia el código y entrega la propiedad de los archivos a appuser
COPY --chown=appuser:appuser . .

# MEJORA DE SEGURIDAD: desde esta línea, todo se ejecuta como appuser (NO root)
USER appuser

# Puerto de la aplicación
EXPOSE 5000

# Arranque de la aplicación
CMD ["python", "app.py"]
```

### Reconstruir, ejecutar y comprobar

```bash
# Reconstruye la imagen con el Dockerfile mejorado
docker build -t flask-secure-app .

# Ejecuta en segundo plano
docker run -d --name flask-app -p 5000:5000 flask-secure-app

# COMPROBACIÓN 1: ahora debe mostrar "appuser" (ya no "root")
docker exec flask-app whoami

# COMPROBACIÓN 2: debe mostrar uid=1000(appuser)
docker exec flask-app id

# COMPROBACIÓN 3: la app sigue funcionando
curl http://localhost:5000

# Cuando termines, detén y elimina el contenedor
docker stop flask-app
docker rm flask-app
```

### Guardar el cambio con Git

```bash
# Revisa qué archivos cambiaron (debe aparecer Dockerfile modificado)
git status

# Muestra las líneas exactas que cambiaste (rojo = quitado, verde = añadido); sal con q
git diff

# Prepara y guarda el cambio
git add Dockerfile
git commit -m "Dockerfile mejorado: ejecucion con usuario no root"

# Sube el nuevo commit a GitHub
git push

# Revisa el historial: deben verse al menos 2 commits
git log --oneline
```

### Explicación breve de la mejora (para tu evidencia)

> Por defecto, los procesos dentro de un contenedor se ejecutan como **root**. Si un atacante explotara una vulnerabilidad de la aplicación, obtendría privilegios de administrador dentro del contenedor, lo que facilitaría dañarlo o intentar escapar hacia otros recursos. Al crear el usuario `appuser` y usar la instrucción `USER`, la aplicación corre con **privilegios mínimos** (principio de mínimo privilegio), reduciendo el impacto de una posible intrusión.

📸 **EVIDENCIA 5:** (a) captura del Dockerfile mejorado, (b) captura de `docker exec flask-app whoami` mostrando `appuser`, (c) la explicación breve de la mejora de seguridad.

---

## 8. Conclusiones (modelo para adaptar con tus propias palabras)

> Redáctalas con tus palabras y revisa la ortografía: la rúbrica descuenta 1 punto por fallas en ortografía y redacción.

1. En este laboratorio aprendí a empaquetar una aplicación Flask en una imagen Docker, construirla y ejecutarla en un contenedor. Esto garantiza que la aplicación funcione igual en desarrollo y en producción, y que esté aislada del sistema anfitrión.
2. Comprendí que la seguridad también depende de cómo se configura el contenedor: usar imágenes base oficiales y ligeras, no incluir credenciales en el código y ejecutar la aplicación con un usuario no root reduce la superficie de ataque y el impacto de una vulnerabilidad. También aprendí a usar Git para registrar cada cambio mediante commits.
3. Las principales dificultades fueron *[ejemplo: asignar permisos para usar Docker sin sudo, la autenticación con token en GitHub, o acceder al puerto 5000 desde mi PC por la configuración de red de la VM]*, que resolví *[ejemplo: agregando mi usuario al grupo docker, generando un token de acceso personal, o cambiando la red de la VM a modo puente]*.

---

## 9. Solución de errores frecuentes

| Problema | Causa probable | Solución |
|---|---|---|
| `permission denied ... /var/run/docker.sock` | Tu usuario no está en el grupo `docker` | `sudo usermod -aG docker $USER` y luego `newgrp docker` (o reinicia sesión) |
| `unable to prepare context: ... Dockerfile` / `no such file` | El archivo está mal nombrado o estás en otra carpeta | Verifica con `ls` que existe `Dockerfile` (D mayúscula) y que estás en `~/flask-secure-app` |
| La app corre pero no abre en el navegador | Falta `host="0.0.0.0"` en `app.py` o falta `-p 5000:5000` | Revisa `app.py` y el comando `docker run`; reconstruye la imagen |
| `port is already allocated` | Otro contenedor ya usa el puerto 5000 | `docker ps` y luego `docker stop NOMBRE_O_ID` |
| `E: Unable to locate package docker-ce` | El repositorio de Docker no se agregó bien | Revisa `/etc/apt/sources.list.d/docker.list` y ejecuta `sudo apt update` |
| `fatal: not a git repository` | Estás fuera de la carpeta del proyecto o falta `git init` | `cd ~/flask-secure-app` y revisa que exista `.git` con `ls -a` |
| `Authentication failed` al hacer `git push` | Usaste tu contraseña en vez del token | Genera un token (sección 1.7) y pégalo como contraseña |
| `remote origin already exists` | Ya habías agregado el remoto | `git remote set-url origin https://github.com/TU_USUARIO/flask-secure-app.git` |
| `Author identity unknown` al hacer commit | No configuraste nombre/correo | Repite la sección 1.5 |
| Docker no descarga la imagen (sin internet) | La VM no tiene red | Revisa el adaptador de red de la VM y prueba `ping -c 3 google.com` |

### Comandos útiles de limpieza y diagnóstico

```bash
docker ps            # contenedores en ejecución
docker ps -a         # todos los contenedores (incluso detenidos)
docker logs flask-app   # registros de un contenedor
docker stop NOMBRE   # detener un contenedor
docker rm NOMBRE     # eliminar un contenedor detenido
docker rmi flask-secure-app   # eliminar una imagen (sin contenedores que la usen)
```

---

## 10. Checklist final de evidencias

- [ ] **Act. 1:** `docker --version` y "Hello from Docker!".
- [ ] **Act. 2:** Dockerfile + commit "Creacion de Dockerfile para aplicacion Flask".
- [ ] **Act. 3:** captura de `docker build` y de `docker images`.
- [ ] **Act. 4:** contenedor en ejecución y aplicación funcionando en el navegador.
- [ ] **Act. 5:** Dockerfile mejorado, `whoami` → `appuser`, explicación de la mejora y commit.
- [ ] Repositorio de GitHub **privado** con al menos 2 commits.
- [ ] Ningún token, contraseña o archivo `.env` subido al repositorio.
- [ ] Conclusiones (3 puntos) con buena ortografía y redacción.
- [ ] Entrega dentro del tiempo establecido (la rúbrica descuenta por puntualidad).
