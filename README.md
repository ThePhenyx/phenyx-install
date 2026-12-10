# RODAS — Instalación en hospital

Este paquete instala **RODAS**, la aplicación de agenda y planificación de radioterapia de Phenyx Health (frontend + backend + rodaskernel + PostgreSQL opcional) en un servidor del hospital usando Docker Compose. Las imágenes se descargan desde el registro privado de Phenyx Health (`54.217.115.82:5000`) con las credenciales que te hemos facilitado.

> **Servidor sin internet:** el servidor no necesita internet para funcionar. Solo durante la instalación debe tener salida a **una única IP**, la del registro (`54.217.115.82`, puerto TCP `5000`). Una vez descargadas las imágenes (Paso 3) se puede cerrar toda la salida: el sistema arranca y funciona sin conexión.

> **Motor de base de datos:** RODAS requiere **PostgreSQL** (13 o superior). Puedes usar la instancia Postgres que despliega este paquete en un contenedor, o apuntar a un servidor PostgreSQL propio del hospital. Otros motores (MySQL, MariaDB, SQL Server, Oracle…) no están soportados.

> **Importante:** sigue los pasos **en orden**. El único paso automatizado es la generación del `docker-compose.yml`; todo lo demás son comandos que tú ejecutas y revisas.

---

## Antes de nada: comprueba que Docker funciona

**Antes de empezar la instalación, Docker tiene que estar instalado, arrancado y comprobado en el servidor donde va a correr RODAS** (Docker Desktop en Windows y macOS, Docker Engine en Linux). Es imprescindible. En entornos corporativos y en servidores virtualizados es habitual que Docker se instale pero no llegue a arrancar: WSL2 sin actualizar, virtualización anidada sin activar, políticas del equipo… Es mucho mejor descubrirlo ahora que a mitad de la instalación. Algunos de estos problemas tienen solución en **Troubleshooting**.

Ejecuta en el servidor (en Windows, en PowerShell):

```bash
docker version
docker compose version
docker compose ls
```

Docker está listo si:

- `docker version` muestra **dos** secciones, `Client:` y `Server:`, y en `Server:` aparece `OS/Arch: linux/amd64`. Si solo sale `Client:` seguida de un error, el motor de Docker no está arrancado.
- `docker compose version` muestra `Docker Compose version v2.…`.
- `docker compose ls` responde con la cabecera `NAME   STATUS   CONFIG FILES`, aunque la lista esté vacía. Este comando tiene que hablar con el motor: si falla con `Cannot connect to the Docker daemon` o `open //./pipe/dockerDesktopLinuxEngine`, Docker no está funcionando.

**Si algo de esto falla, no sigas**: resuélvelo primero.

---

## Qué vas a instalar

Todo el sistema corre en **una sola máquina** del hospital (el servidor Docker). Los cuatro servicios (`phenyxhealthfrontend`, `phenyxhealthbackend`, `rodaskernel` y `phenyxdb`) son contenedores en la misma red interna de Docker Compose. Desde fuera **solo se expone el puerto del frontend**; el resto de servicios no son alcanzables desde la red del hospital.

El navegador de cada usuario habla únicamente con el frontend. Nginx (dentro del contenedor del frontend) sirve la SPA y actúa como proxy inverso: todas las llamadas a `/api/*` las redirige al backend por la red interna de Docker. Así el usuario ve un único origen HTTP(S) y no hay CORS entre navegador y backend.

```
  Navegador del usuario (PC del hospital)
       │
       │ http(s)    (único puerto público: el del frontend)
       ▼
┌──────────────────────────────────────────────────────────────────┐
│  Servidor Docker del hospital                                    │
│                                                                  │
│   phenyxhealthfrontend ──► phenyxhealthbackend ──┬─► rodaskernel │
│   (FRONTEND_PORT)          (interno)             │               │
│        nginx                                     └─► phenyxdb    │
│    /api/ → phenyxhealthbackend:8080                 o BD propia *│
│                                                                  │
│   Solo phenyxhealthfrontend publica puerto en el host;           │
│   el resto queda dentro de la red interna de Docker              │
└──────────────────────────────────────────────────────────────────┘

  * Si usas BD propia del hospital, `phenyxdb` no se despliega y
    `phenyxhealthbackend` se conecta a tu servidor Postgres por la
    red del hospital (tu responsabilidad de red/firewall).
```

Solo `phenyxhealthfrontend` publica un puerto en el host (`FRONTEND_PORT`). `phenyxhealthbackend`, `rodaskernel` y la BD Postgres incluida **no publican puertos en el host**: solo son accesibles desde dentro de la red interna de Docker Compose (el frontend alcanza al backend como `phenyxhealthbackend:8080`).

---

## Requisitos

- **Docker 24+** y **Docker Compose v2** (`docker compose`, no `docker-compose`), ya instalados y comprobados como se explica en **Antes de nada**: la instalación de Docker no se hace desde el registro.
- En Windows, **WSL2 actualizado**: Docker Desktop lo necesita y puede negarse a arrancar con una versión antigua. Ver **WSL2 desactualizado** en Troubleshooting.
- Durante la instalación, salida TCP al puerto `5000` de `54.217.115.82`. No hace falta DNS ni ningún otro destino.
- **Antes de empezar, comunícanos la IP pública con la que saldrá el servidor**: el registro solo acepta conexiones de las IPs que autorizamos.
- Un puerto libre en el host: por defecto `80` (frontend). El generador te deja elegir otro en el **Paso 1** si está ocupado. Backend, `rodaskernel` y Postgres incluido no se publican y no consumen puertos del host.

---

## Datos que te hemos facilitado

Recíbelos por el canal seguro acordado y tenlos a mano durante la instalación:

| Dato | Valor |
| --- | --- |
| Registro | `54.217.115.82:5000` |
| Usuario | (te lo hemos enviado) |
| Contraseña | (te la hemos enviado) |

Estas credenciales sirven **solo** para descargar las imágenes Docker; no dan acceso a ningún otro recurso.

---

## Paso 1 — Generar el `docker-compose.yml`

Desde el directorio de este paquete, ejecuta el generador. Te hará unas preguntas y creará el `docker-compose.yml`.

**Linux / macOS:**
```bash
chmod +x install.sh
./install.sh
```

**Windows (PowerShell):**
```powershell
.\install.ps1
```

Preguntas que te hará:

- **Puerto del host (frontend)** — por defecto `80`. Cámbialo si está ocupado en esta máquina. Es el único puerto que los PCs del hospital necesitarán alcanzar. Backend, `rodaskernel` y Postgres no se publican: solo son accesibles desde dentro de Docker.

- **JWT secret** — por defecto se genera uno aleatorio fuerte; recomendado aceptarlo.

- **Usuario admin inicial** — nombre y contraseña con los que se creará el usuario administrador la **primera vez** que el backend arranque contra una base de datos vacía. Por defecto el nombre es `admin`. La contraseña debe tener **al menos 8 caracteres**: si es más corta, el generador la vuelve a pedir, y tras tres intentos fallidos se detiene sin crear el fichero.

  > **Aviso (creación única):** el usuario admin se crea **solo** cuando el backend encuentra la base de datos vacía. Una vez creado, volver a ejecutar `docker compose up -d` **no** vuelve a crearlo ni actualiza su contraseña, aunque cambies `DEFAULT_USER_NAME` o `DEFAULT_USER_PASSWORD` en el `docker-compose.yml`. A partir de ese momento, los cambios de usuario/contraseña se hacen **desde la propia aplicación**. Lo mismo aplica si apuntas a una BD propia que ya contiene usuarios: estas variables se ignoran.

  > **Aviso (contraseña en claro):** la contraseña que introduzcas queda **guardada en claro** dentro del `docker-compose.yml` generado (variable `DEFAULT_USER_PASSWORD`). Protege ese fichero (permisos restrictivos, copias de seguridad cifradas) y cambia la contraseña desde la aplicación tras el primer login.

- **Base de datos** — el backend **solo soporta PostgreSQL** (versión 13 o superior). Otros motores (MySQL, MariaDB, SQL Server, Oracle…) **no** son compatibles. Elige entre:
  - **Incluida** (Postgres en un contenedor): la opción por defecto, para piloto/preproducción. No se publica puerto en el host; si necesitas conectarte con un cliente SQL, ver la sección **Conectarse a la BD incluida desde fuera**.
  - **Propia**: un servidor **PostgreSQL** que mantiene el hospital. Te pedirá `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASS`. En ese caso el `docker-compose.yml` **no** incluirá el servicio `phenyxdb`.

  > **Aviso (credenciales de BD en claro):** los datos de conexión a la base de datos (`DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER` y, en particular, `DB_PASS`) quedan **guardados en claro** dentro del `docker-compose.yml` generado, tanto si usas el Postgres incluido como si apuntas a un servidor propio del hospital. Protege el fichero (permisos restrictivos, copias de seguridad cifradas, no subirlo a repositorios) y, si usas BD propia, usa un usuario de BD con privilegios limitados a la base de datos de RODAS.

El script solo **crea el fichero**. No arranca nada todavía.

> **¿Generas el fichero en otro equipo?** Puedes ejecutar el generador en un equipo distinto del servidor (por ejemplo, un portátil) y llevar al servidor solo el `docker-compose.yml`. Déjalo en la carpeta donde vaya a quedar la instalación, porque los datos de la BD incluida se guardan en `phenyx-db-data`, junto al `docker-compose.yml`, y pásalo por un medio seguro: contiene contraseñas en claro. El certificado `registry-ca.crt` no tiene por qué estar en el servidor: se importa **en la máquina que vaya a descargar las imágenes** (Paso 2), sea cual sea, no en la que generaste el fichero. Si esa máquina no es el servidor, ver **Si descargas las imágenes en otra máquina**, en el Paso 3.

---

## Paso 2 — Confiar en el registro y hacer login

A partir de aquí necesitas la salida a `54.217.115.82:5000` abierta. Este paso y el siguiente se hacen **en la máquina que va a descargar las imágenes**, aunque hayas generado el `docker-compose.yml` en otro equipo.

El registro usa un certificado firmado por nuestra propia autoridad, así que primero hay que decirle a Docker que confíe en ella con el fichero `registry-ca.crt`, incluido en este paquete. Es un certificado público: no contiene ninguna clave. Después se hace `docker login`, que te pedirá el usuario y la contraseña que te facilitamos.

> Haz el login con **el mismo usuario** del sistema con el que vas a lanzar `docker compose`: Docker guarda la sesión en el perfil de ese usuario.

**Linux:**
```bash
sudo install -d -m 0755 /etc/docker/certs.d/54.217.115.82:5000
sudo install -m 0644 registry-ca.crt /etc/docker/certs.d/54.217.115.82:5000/ca.crt
docker login 54.217.115.82:5000
```

**Windows (PowerShell como administrador):**

> Abre PowerShell con clic derecho → **Ejecutar como administrador**; si no, `Import-Certificate` falla con `Acceso denegado`. Si Windows te pide la contraseña de **otra** cuenta para elevar, importa el certificado en esa ventana, pero haz el `docker login` y el resto de pasos en una PowerShell normal con tu usuario.

```powershell
Import-Certificate -FilePath .\registry-ca.crt -CertStoreLocation Cert:\LocalMachine\Root
# Reinicia Docker (Docker Desktop: Restart) para que lea el certificado
# y espera a que Docker Desktop indique "Engine running" antes de seguir
docker login 54.217.115.82:5000
```

**macOS (Docker Desktop):**
```bash
mkdir -p ~/.docker/certs.d/54.217.115.82:5000
cp registry-ca.crt ~/.docker/certs.d/54.217.115.82:5000/ca.crt
docker desktop restart
docker login 54.217.115.82:5000
```

> En Mac no sirve el bloque de Linux: Docker Desktop corre dentro de una máquina virtual y no lee `/etc/docker/certs.d`, así que daría `x509: certificate signed by unknown authority`. Tampoco hace falta `sudo`. Si `docker desktop restart` no existe en tu versión de Docker Desktop, reinícialo desde el icono de la ballena → **Restart**.

Debes ver `Login Succeeded`.

---

## Paso 3 — Descargar las imágenes

```bash
docker compose pull
docker image ls
```

`docker compose pull` descarga del registro todas las imágenes, Postgres incluido. `docker image ls` debe listar las de `54.217.115.82:5000` (`phenyxhealthfrontend`, `phenyxhealthbackend` y `phenyxhealthrodaskernel`, más `postgres` si elegiste la BD incluida). Cuando termine sin errores, cierra la sesión del registro, que ya no hace falta:

```bash
docker logout 54.217.115.82:5000
```

**En este punto ya se puede cerrar la salida a internet del servidor.** Los pasos siguientes no necesitan conexión.

### Si descargas las imágenes en otra máquina

Los Pasos 2 y 3 se pueden hacer en otra máquina con Docker (por ejemplo, un portátil) y llevar después las imágenes al servidor en un fichero. Es útil si el servidor no puede abrir la salida al registro. Esa máquina necesita el `docker-compose.yml`, el certificado importado y el `docker login` del Paso 2. El servidor no necesita ni el certificado, ni el login, ni salida a internet.

1. En la máquina que ha descargado las imágenes, después del `docker compose pull`, guárdalas en un único fichero (unos 2 GB):

   **Linux / macOS:**
   ```bash
   docker save -o rodas-imagenes.tar $(docker compose config --images)
   ```

   **Windows (PowerShell):**
   ```powershell
   docker save -o rodas-imagenes.tar (docker compose config --images)
   ```

   `docker compose config --images` lista las imágenes del `docker-compose.yml`: las tres de RODAS, más `postgres` si elegiste la BD incluida.

2. Copia `rodas-imagenes.tar` al servidor (pendrive, carpeta compartida…). Solo contiene las imágenes: ni contraseñas ni datos.

3. En el servidor, desde la carpeta de la instalación:
   ```bash
   docker load -i rodas-imagenes.tar
   docker image ls
   ```
   Debe mostrar `Loaded image: …` para cada imagen. Sigue con el **Paso 4**: `docker compose up -d` usa las imágenes cargadas y no intenta descargar nada.

> Las imágenes son para servidores x86-64 (Intel o AMD). Si la máquina que descarga es un Mac con Apple Silicon, haz el pull con `DOCKER_DEFAULT_PLATFORM=linux/amd64 docker compose pull`; si no, falla con `no matching manifest for linux/arm64`. Si `docker save` falla con `content digest … not found`, añade `--platform linux/amd64` al `docker save` (Docker 28 o superior).

---

## Paso 4 — Arrancar el sistema

```bash
docker compose up -d
docker compose ps
```

`docker compose ps` debe mostrar los servicios con estado `Up` (o `running`):

- `phenyx-frontend`, `phenyx-backend`, `phenyx-rodaskernel`, y
- `phenyx-db` **solo** si elegiste BD incluida.

> **¿Necesitas cambiar el puerto del frontend, el `JWT_SECRET` o la configuración de la base de datos?** Vuelve a ejecutar `install.sh` / `install.ps1` (el generador guarda un backup automático del `docker-compose.yml` anterior) y luego haz `docker compose up -d` para aplicar la nueva configuración. La contraseña del usuario admin **no** se puede cambiar por esta vía una vez creado el usuario: hazlo desde la propia aplicación.

---

## Paso 5 — Verificación

> **La primera vez, espera unos 5 minutos antes de entrar.** Con la base de datos vacía, el backend tiene que crear todas las tablas y el usuario admin antes de aceptar el login. Durante ese tiempo la página puede cargar, pero el login falla. Solo pasa en la primera instalación: en los arranques siguientes y en las actualizaciones tarda mucho menos.

1. En el propio servidor, abre un navegador en `http://localhost:<puerto>`, con el puerto que elegiste en el **Paso 1** (con el `80` por defecto basta `http://localhost`). Desde otro PC del hospital, `http://<IP-del-servidor>:<puerto>`. Debe cargar la aplicación.
2. Entra con el **usuario y la contraseña de admin** que indicaste en el **Paso 1**. Después, cambia la contraseña desde la propia aplicación.
3. Comprueba que el frontend habla con el backend: abre la consola del navegador (F12 → Network) y verifica que las peticiones a `/api/...` (mismo host y puerto que el frontend) devuelven `200`.
4. Revisa los logs del backend:
   ```bash
   docker compose logs -f phenyxhealthbackend
   ```
   No debe haber errores de conexión a la base de datos.

---

## Actualizar a una nueva versión

Cuando publiquemos una nueva versión de las imágenes:

1. Vuelve a abrir la salida a `54.217.115.82:5000` (puerto TCP `5000`). Si la IP pública del servidor ha cambiado, comunícanosla antes.
2. Haz `docker login 54.217.115.82:5000` como en el **Paso 2**. El certificado ya está instalado y no hay que repetirlo.
3. Descarga las nuevas imágenes, cierra la sesión y recrea los contenedores:
   ```bash
   docker compose pull
   docker logout 54.217.115.82:5000
   docker compose up -d
   docker compose ps
   ```
4. Vuelve a cerrar la salida a internet.

Si las imágenes se descargan en otra máquina, los pasos 1 a 3 se hacen allí (con el `docker compose up -d` sustituido por el `docker save` del Paso 3). Después se lleva `rodas-imagenes.tar` al servidor y allí se ejecuta `docker load -i rodas-imagenes.tar` y `docker compose up -d`.

No hace falta volver a ejecutar `install.sh` salvo que quieras cambiar algún dato (puerto público, contraseña de BD, etc.).

---

## Base de datos propia

Si elegiste **BD propia** en el Paso 1:

- **Debe ser PostgreSQL** (13 o superior). El backend no soporta otros motores.
- El `docker-compose.yml` no incluye el servicio `phenyxdb` ni lo referencia en el `depends_on` del backend.
- El usuario SQL que proporcionaste necesita privilegios para **crear tablas e índices** en la base de datos indicada (o equivalente; el esquema lo aplica el backend al arrancar).
- Si la base de datos ya contiene datos de una instalación previa, contáctanos antes de arrancar: puede requerir migración.

---

## Troubleshooting

| Error | Causa | Solución |
| --- | --- | --- |
| `.\install.ps1` falla con «la ejecución de scripts está deshabilitada en este sistema» en Windows | La política de ejecución de PowerShell no permite scripts: es lo habitual en Windows 10 y 11, y en Windows Server si el paquete se descargó de internet | Lanzar el generador así, sin cambiar nada del sistema: `powershell -ExecutionPolicy Bypass -File .\install.ps1` |
| `Import-Certificate : Acceso denegado` (`0x80070005`, `E_ACCESSDENIED`) en Windows | La PowerShell no se abrió como administrador: importar en `Cert:\LocalMachine\Root` afecta a todo el equipo | Abrir PowerShell con clic derecho → **Ejecutar como administrador**, ir a la carpeta del paquete (entre comillas si la ruta tiene espacios) y repetir el `Import-Certificate` del **Paso 2** |
| `x509: certificate signed by unknown authority` | Docker no confía en el certificado del registro | Revisar que `registry-ca.crt` esté en la ruta del **Paso 2** que corresponde a tu sistema (en macOS es `~/.docker/certs.d`, no `/etc/docker/certs.d`) y, en Windows y macOS, reiniciar Docker después |
| `open //./pipe/dockerDesktopLinuxEngine: The system cannot find the file specified` en Windows (el `docker login` sí funciona) | Docker Desktop no está arrancado o aún se está iniciando: `docker login` no necesita el motor de Docker, pero `pull` y `up` sí | Abrir Docker Desktop, esperar a que indique **Engine running** y comprobar que `docker version` muestra la sección `Server:`. Si no arranca, actualizar WSL2 (ver **WSL2 desactualizado**, más abajo) y reiniciar el equipo; si el servidor es una máquina virtual, ver **Docker no arranca en un servidor virtualizado**. Docker debe estar en modo de contenedores Linux: el menú de la ballena tiene que ofrecer **Switch to Windows containers…** |
| Docker Desktop pide actualizar WSL al instalarse o al arrancar, o no arranca y menciona WSL | WSL2 está desactualizado | Ver **WSL2 desactualizado**, más abajo |
| Docker Desktop no arranca en una máquina virtual: `Docker Desktop failed to start because virtualisation support wasn't detected`, `WSL2 is not supported with your current machine configuration` (`Wsl/Service/CreateVm/0x80370102`) o `one of the Hyper-V components is not running` | El servidor es una VM sin **virtualización anidada** (*nested virtualization*): Docker Desktop necesita crear su propia máquina virtual dentro | Ver **Docker no arranca en un servidor virtualizado**, más abajo |
| Timeout o `connection refused` contra `54.217.115.82:5000` | La salida al registro está cerrada, o no hemos autorizado la IP pública del servidor | Comprobar el firewall del hospital y confirmar con nosotros la IP de salida |
| `no basic auth credentials` o `unauthorized` al hacer `pull` | No hay sesión iniciada en el registro (después del Paso 3 se cierra a propósito) | Repetir el `docker login` del **Paso 2** |
| `up` intenta descargar y falla sin internet | Falta alguna imagen en local | Repetir el **Paso 3** con la salida abierta |
| `port is already allocated` al `up` | Puerto del host ocupado | Re-ejecutar `install.sh` / `install.ps1` y responder con otro puerto |
| `service "phenyxhealthbackend" depends on undefined service "phenyxdb"` | Bloque `depends_on` incoherente | Re-ejecutar `install.sh` eligiendo de nuevo el tipo de BD |
| En la primera instalación la aplicación carga, pero el login falla | El backend aún está creando las tablas y el usuario admin. Si pasa mucho más tiempo, lo habitual es que `phenyx-db-data` ya existiera de un intento anterior, con otro admin y otra contraseña | Esperar unos 5 minutos y volver a probar. Si sigue fallando, revisar `docker compose logs phenyxhealthbackend` y el aviso de **creación única** del Paso 1: para empezar de cero, `docker compose down`, borrar `phenyx-db-data` y `docker compose up -d` |
| Frontend carga pero `/api/...` devuelve 502 | El contenedor `phenyxhealthbackend` no está levantado o falló al arrancar | `docker compose ps` y `docker compose logs phenyxhealthbackend` |
| Backend con errores de conexión a BD | Credenciales / host / puerto erróneos, o firewall | Comprobar con `psql` desde el host Docker antes de reintentar |
| `docker compose: 'compose' is not a docker command` | Docker Compose v1 | Actualizar a Docker Engine reciente (incluye Compose v2) |

Comandos de diagnóstico útiles:

```bash
docker compose config          # valida el YAML generado
docker compose logs -f         # logs en vivo de todos los servicios
docker compose logs phenyxhealthbackend  # logs solo del backend
docker compose ps              # estado de los contenedores
```

### WSL2 desactualizado (Windows)

Docker Desktop corre sobre WSL2 y, si la versión instalada es antigua, pide actualizarla al instalarse o no llega a arrancar. Es buena práctica tener **WSL2 siempre actualizado** antes de instalar o actualizar Docker Desktop. Para ver la versión instalada:

```powershell
wsl --version
```

Si en vez de la versión muestra la ayuda de `wsl`, es el WSL antiguo que trae Windows y hay que actualizarlo.

**Con salida a internet** (PowerShell como administrador):

```powershell
wsl --update
wsl --shutdown
```

Si `wsl --update` falla porque la Microsoft Store está bloqueada en el equipo (es habitual en entornos corporativos), descárgalo directamente desde GitHub:

```powershell
wsl --update --web-download
wsl --shutdown
```

**Sin salida a internet:**

1. En un equipo con internet, descarga el instalador de la última versión estable (no la marcada como *Pre-release*) desde <https://github.com/microsoft/WSL/releases>: el fichero `wsl.<versión>.x64.msi` (o `arm64` si el servidor es ARM).
2. Cópialo al servidor e instálalo con doble clic, o desde una PowerShell como administrador:
   ```powershell
   msiexec /i .\wsl.<versión>.x64.msi
   ```
3. Reinicia el equipo, comprueba con `wsl --version` que ha cambiado la versión y arranca Docker Desktop.

### Docker no arranca en un servidor virtualizado

Si el servidor Windows es una máquina virtual (VMware, Hyper-V, Proxmox, Azure…), Docker Desktop necesita crear **dentro** de ella su propia máquina virtual Linux. Para eso, la VM tiene que tener activada la **virtualización anidada** (*nested virtualization*), y no suele venir activada por defecto. Sin ella, Docker Desktop no arranca y muestra errores como `Docker Desktop failed to start because virtualisation support wasn't detected`, `WSL2 is not supported with your current machine configuration` o `one of the Hyper-V components is not running`.

Lo tiene que activar el administrador de la virtualización del hospital, con la VM **apagada**:

- **Hyper-V**, en el anfitrión: `Set-VMProcessor -VMName "<nombre-de-la-VM>" -ExposeVirtualizationExtensions $true`
- **VMware vSphere / ESXi**: en la configuración de la VM → CPU → **Expose hardware assisted virtualization to the guest OS**.
- **Proxmox**: tipo de CPU `host` y virtualización anidada activada en el nodo.
- **Azure**: un tamaño de VM que admita virtualización anidada.

Algunas plataformas no la admiten (por ejemplo, Citrix Hypervisor / XenServer). En ese caso, la alternativa es un servidor **Linux** con Docker Engine, que no necesita virtualización anidada.

---

## Conectarse a la BD incluida desde fuera

Por defecto, el servicio `phenyxdb` **no publica puerto en el host**: solo el backend (a través de la red interna de Docker) puede alcanzarlo. Si necesitas conectarte con un cliente SQL (pgAdmin, DBeaver, `psql`) para una operación puntual:

**Opción A — desde el propio servidor**, usando el cliente `psql` dentro del contenedor:

```bash
docker compose exec phenyxdb psql -U postgres -d postgres
```

**Opción B — publicar el puerto temporalmente**: edita el `docker-compose.yml` y añade un bloque `ports:` al servicio `phenyxdb` (por ejemplo `"5432:5432"`), luego `docker compose up -d`. Cuando termines, quita ese bloque y vuelve a hacer `docker compose up -d`.

---

## Seguridad

- La contraseña del registro **no debe** quedar en ficheros, scripts ni en el historial de shell: escríbela solo cuando la pida `docker login` y cierra la sesión con `docker logout` al terminar de descargar.
- Cierra la salida a `54.217.115.82:5000` en cuanto termines de instalar o actualizar.
- El `docker-compose.yml` generado contiene **en claro** tanto las **credenciales de la base de datos** (`DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASS`) como la **contraseña del usuario admin inicial** (`DEFAULT_USER_PASSWORD`) y el `JWT_SECRET`. Protege el fichero con permisos restrictivos, no lo subas a repositorios y, si haces copias de seguridad del mismo, cífralas.
- Si aceptaste la contraseña de BD autogenerada por `install.sh`, anótala en tu gestor de secretos: solo queda dentro del `docker-compose.yml`.
- La contraseña del **usuario admin inicial** (`DEFAULT_USER_PASSWORD`) solo se usa para crear el admin la primera vez; cambiarla después en el `docker-compose.yml` **no** cambia la contraseña del usuario ya creado (eso se hace desde la aplicación). Cambia la contraseña del admin desde la aplicación tras el primer login.
- Cambia el `JWT_SECRET` si por cualquier motivo dejó de ser secreto (re-ejecuta `install.sh`).

---

## Desinstalación

```bash
docker compose down -v       # detiene y borra contenedores y volúmenes
rm -rf phenyx-db-data phenyx-rodaskernel   # borra datos persistentes (si existen)
```

> `down -v` elimina también los datos de la BD incluida. Si usaste **BD propia**, sus datos **no** se tocan.
