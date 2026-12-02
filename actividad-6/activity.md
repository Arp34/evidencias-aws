# Actividad: desplegar un backend dockerizado en EC2

## Objetivo

Publicar en internet un backend que ya funciona con Docker, usando una instancia EC2 creada y administrada desde la consola web de AWS.

## Antes de empezar

- Tu proyecto debe funcionar en tu computador con `docker compose up`.
- El proyecto debe estar en un repositorio **público** de GitHub, con el `docker-compose.yml` en la raíz.
- Anota el **puerto** donde responde tu API (por ejemplo `8080` en Spring Boot o `3000` en Node).
- Anota una ruta para probar (por ejemplo `/api/health` o `/api/productos`).
- En la consola de AWS, verifica arriba a la derecha que estás en la región de tu proyecto.

> La instancia consume créditos mientras está encendida. Al terminar la clase, haz la Parte 7.

## Parte 1: Lanzar la instancia (consola)

1. Busca **EC2** en la barra superior y entra al servicio.
2. Haz clic en **Lanzar instancia**.
3. Llena el formulario así:

| Sección | Qué elegir |
|---|---|
| Nombre | `backend-<tu-nombre>` |
| Imagen (AMI) | **Amazon Linux 2023** (la que viene por defecto) |
| Arquitectura | **64 bits (x86)** |
| Tipo de instancia | `t3.micro` para Node · **`t3.small` para Java** |
| Par de claves | **Crear un nuevo par de claves** → nombre `clave-<tu-nombre>` → tipo RSA → formato `.pem` → se descarga solo. Guárdalo: no se puede volver a descargar |
| Configuraciones de red | Clic en **Editar** → **Crear grupo de seguridad** |
| Regla 1 (ya viene) | SSH · puerto 22 · Origen: **Mi IP** |
| Regla 2 | **Agregar regla de grupo de seguridad** → Tipo: **TCP personalizado** · Puerto: el de tu API · Origen: **Cualquier lugar (0.0.0.0/0)** |
| Almacenamiento | Cambia 8 por **20 GiB** (las imágenes de Docker ocupan espacio) |

4. **Opcional:** en **Detalles avanzados** → **Datos de usuario**, pega el script de la Parte 3. Así Docker queda instalado cuando la instancia arranque y te saltas esa parte.
5. Haz clic en **Lanzar instancia** → **Ver todas las instancias**.
6. Espera a que el **Estado de la instancia** diga `En ejecución` y las **Comprobaciones de estado** digan `2/2`.
7. Selecciona tu instancia y anota su **Dirección IPv4 pública**.

> Nunca pongas el puerto 22 en "Cualquier lugar". El único puerto abierto a todos es el de tu API.

## Parte 2: Conectarse a la instancia

Elige una de las dos opciones.

### Opción A: desde el navegador (EC2 Instance Connect)

No necesita el archivo `.pem` ni instalar nada. Es la más fácil en Windows.

**Primero, permite la conexión desde el navegador** (solo una vez):

1. Selecciona tu instancia → pestaña **Seguridad** → haz clic en el grupo de seguridad.
2. **Editar reglas de entrada** → **Agregar regla**.
3. Tipo: **SSH** · Origen: **Personalizado** → en el buscador escribe `ec2-instance-connect` y elige la lista que termina en tu región, por ejemplo `com.amazonaws.us-east-2.ec2-instance-connect`.
4. **Guardar reglas**.

**Luego, conéctate:**

1. Vuelve a **Instancias**, selecciona la tuya y haz clic en **Conectar**.
2. Pestaña **Conexión de la instancia EC2** (EC2 Instance Connect).
3. Usuario: `ec2-user` → **Conectar**.

Se abre una terminal de la instancia en una pestaña nueva.

### Opción B: desde tu terminal (SSH)

Desde la carpeta donde está tu archivo `.pem`:

```bash
# Proteger la llave (Linux y macOS, solo la primera vez)
chmod 400 clave-<tu-nombre>.pem

# Conectarse
ssh -i clave-<tu-nombre>.pem ec2-user@<ip-publica>
```

La primera vez pregunta si confías en el servidor: escribe `yes`.

En Windows funciona igual desde PowerShell, sin el `chmod`. Si se queja de los permisos del `.pem`, usa la Opción A.

Para salir de la instancia: `exit`.

## Parte 3: Instalar Docker

Dentro de la instancia, copia y pega este bloque completo:

```bash
# Actualizar e instalar Docker, Git y nano
sudo dnf update -y
sudo dnf install -y docker git nano

# Encender Docker y dejarlo activo al reiniciar
sudo systemctl enable --now docker

# Permitir usar Docker sin sudo
sudo usermod -aG docker ec2-user

# Instalar Docker Compose
sudo mkdir -p /usr/local/lib/docker/cli-plugins
sudo curl -SL https://github.com/docker/compose/releases/latest/download/docker-compose-linux-x86_64 -o /usr/local/lib/docker/cli-plugins/docker-compose
sudo chmod +x /usr/local/lib/docker/cli-plugins/docker-compose

# Instalar Buildx (lo necesita Compose para construir imágenes)
BUILDX=$(curl -s https://api.github.com/repos/docker/buildx/releases/latest | grep '"tag_name"' | cut -d '"' -f4)
sudo curl -SL "https://github.com/docker/buildx/releases/download/${BUILDX}/buildx-${BUILDX}.linux-amd64" -o /usr/local/lib/docker/cli-plugins/docker-buildx
sudo chmod +x /usr/local/lib/docker/cli-plugins/docker-buildx
```

Si lo pegas como **Datos de usuario** al lanzar, agrégale `#!/bin/bash` como primera línea.

**Sal y vuelve a conectarte** (`exit` y repite la Parte 2), para que el permiso de Docker se aplique. Luego verifica:

```bash
docker --version
docker compose version
docker buildx version
docker ps
```

Los cuatro deben responder sin error ni `permission denied`.

### Solo para Java: memoria extra

Si la instancia se congela al construir la imagen, agrégale 2 GB de memoria de intercambio (swap):

```bash
sudo dd if=/dev/zero of=/swapfile bs=128M count=16
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
free -h
```

## Parte 4: Subir el proyecto

```bash
# Clonar tu repositorio
git clone https://github.com/<usuario>/<repositorio>.git
cd <repositorio>

# Crear el archivo de variables de entorno, si tu proyecto lo usa
nano .env
```

En `nano`: pega tus variables, guarda con `Ctrl + O` y `Enter`, y sal con `Ctrl + X`.

> El `.env` se crea a mano en el servidor. Nunca se sube a GitHub.

Levantar el proyecto:

```bash
# Construir y arrancar en segundo plano
docker compose up -d --build

# Ver que los contenedores estén corriendo
docker compose ps

# Ver los logs en vivo (salir con Ctrl + C)
docker compose logs -f
```

La primera vez tarda varios minutos, sobre todo en Java.

## Parte 5: Probar

Desde tu computador:

- En el navegador: `http://<ip-publica>:<puerto>/<ruta>`
- O en la terminal: `curl http://<ip-publica>:<puerto>/<ruta>`
- O en Postman, con la misma URL.

Es `http`, no `https`.

**Resultado esperado:** tu API responde desde internet.

## Parte 6: Administrar desde la consola

Prueba cada una de estas acciones en **EC2 → Instancias**, con tu instancia seleccionada:

| Qué quieres hacer | Dónde |
|---|---|
| Ver estado, IP y tipo | Pestaña **Detalles** |
| Ver uso de CPU y red | Pestaña **Monitoreo** |
| Abrir o cerrar puertos | Pestaña **Seguridad** → grupo de seguridad → **Editar reglas de entrada** |
| Apagar sin perder nada | **Estado de la instancia** → **Detener instancia** |
| Encenderla de nuevo | **Estado de la instancia** → **Iniciar instancia** |
| Eliminarla para siempre | **Estado de la instancia** → **Terminar (eliminar) instancia** |

1. Detén la instancia, enciéndela de nuevo y compara la IP pública. ¿Cambió?
2. Vuelve a probar tu API con la IP nueva. ¿Responde sola?

> Para que los contenedores arranquen solos después de reiniciar, agrega `restart: unless-stopped` a cada servicio de tu `docker-compose.yml`.

Para publicar cambios del código:

```bash
cd <repositorio>
git pull
docker compose up -d --build
```

## Parte 7: Limpiar

Al terminar la clase, en la consola de EC2:

1. **Instancias** → selecciona la tuya → **Estado de la instancia** → **Terminar (eliminar) instancia**.
2. Espera a que diga `Terminada`.
3. **Grupos de seguridad** (menú izquierdo) → borra el que creaste.
4. **Pares de claves** (menú izquierdo) → borra el tuyo, y borra el `.pem` de tu computador.

## Entregable

- La URL de tu API funcionando: `http://<ip>:<puerto>/<ruta>`.
- Captura de la respuesta de la API en el navegador o en Postman.
- Captura de `docker compose ps` dentro de la instancia.
- Captura de las reglas de entrada de tu grupo de seguridad.
- Respuesta a la pregunta de la Parte 6.

**No incluyas tu `.pem` ni tu `.env` en las capturas.**

## Errores frecuentes

| Problema | Causa | Solución |
|---|---|---|
| La API no responde en el navegador | Falta abrir el puerto, o la URL tiene `https` | Revisar la regla del puerto y usar `http://` |
| EC2 Instance Connect no conecta | Falta la regla SSH para `ec2-instance-connect` | Hacer los pasos del inicio de la Opción A |
| `Connection timed out` con SSH | Tu IP cambió | Editar la regla del puerto 22 y elegir **Mi IP** de nuevo |
| `Permission denied (publickey)` | `.pem` equivocado o usuario equivocado | Usar tu `.pem` y el usuario `ec2-user` |
| `UNPROTECTED PRIVATE KEY FILE` | El `.pem` tiene permisos abiertos | `chmod 400 clave-<tu-nombre>.pem` |
| `permission denied ... docker.sock` | No saliste y volviste a entrar tras instalar Docker | `exit` y conectarte de nuevo |
| `compose build requires buildx` | Falta Buildx | Repetir el bloque de Buildx de la Parte 3 |
| La instancia se congela al construir | Falta memoria (común en Java) | Usar `t3.small` y agregar swap |
| `no space left on device` | Disco de 8 GB | Lanzar con 20 GB o limpiar con `docker system prune -a` |
| `exec format error` | Imagen construida en un Mac con chip Apple | Construirla en la instancia con `--build` |
| El contenedor arranca y se detiene | Error de la aplicación o falta el `.env` | Revisar `docker compose logs` |
| La API funcionaba y dejó de responder tras reiniciar | La IP pública cambió o los contenedores no arrancaron | Usar la IP nueva y agregar `restart: unless-stopped` |

## Comandos de referencia dentro de la instancia

| Comando | Qué hace |
|---|---|
| `docker compose ps` | Muestra los contenedores del proyecto |
| `docker compose logs -f` | Muestra los logs en vivo |
| `docker compose restart` | Reinicia los contenedores |
| `docker compose down` | Detiene y elimina los contenedores |
| `docker compose up -d --build` | Reconstruye y arranca |
| `docker system df` | Muestra cuánto disco usa Docker |
| `docker system prune -a` | Borra imágenes y contenedores que no se usan |
| `free -h` | Muestra la memoria disponible |
| `df -h` | Muestra el disco disponible |