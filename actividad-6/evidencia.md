# Actividad 6: desplegar un backend dockerizado en EC2

Publicar en internet un backend que ya funciona con Docker, usando una instancia EC2 creada y administrada desde la consola web de AWS (guía [`activity.md`](activity.md)).

- **Proyecto desplegado:** [FleetCore API](https://github.com/Arp34/fleetcore-api) (NestJS + PostgreSQL), puerto `3000`
- **Instancia:** `backend-axel`, `t3.micro` con Amazon Linux 2023 (x86), disco de 20 GiB
- **Par de llaves:** `clave-axel`
- **Security group:** `backend-axel-sg`
- **Región:** `us-east-2`
- **URL de la API:** `http://77.113.243.0:3000/docs` (Swagger) y `http://77.113.243.0:3000/api/auth/login`. Tras detener e iniciar la instancia, la IP pasó a ser `18.222.141.226`.

> Mi IP de casa está tapada en las capturas. El `.pem` y el `.env` nunca estuvieron en el repositorio. Por indicación de clase, la instancia quedó **detenida** (no eliminada); se eliminará junto con el security group y el par de llaves.

## Parte 1: lanzar la instancia

Desde la consola: EC2 → Lanzar instancia, con Amazon Linux 2023, `t3.micro` (FleetCore es Node), el par de llaves nuevo `clave-axel`, 20 GiB de disco y un security group nuevo con dos reglas:

- SSH (22) solo desde **Mi IP**.
- TCP personalizado (3000) desde **cualquier lugar** (`0.0.0.0/0`), porque es el puerto de la API.

En **Datos de usuario** pegué el script de la Parte 3, así Docker quedó instalado al arrancar. Le añadí 2 GB de swap porque el `t3.micro` tiene 1 GB de RAM y compilar NestJS dentro de Docker puede quedarse sin memoria:

```bash
#!/bin/bash
dnf update -y
dnf install -y docker git nano
systemctl enable --now docker
usermod -aG docker ec2-user
# ... Docker Compose y Buildx como en la guía ...
dd if=/dev/zero of=/swapfile bs=128M count=16
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile
echo '/swapfile swap swap defaults 0 0' >> /etc/fstab
```

## Parte 2: conectarse

Con **EC2 Instance Connect** desde el navegador. Antes añadí una regla SSH con origen en la lista de prefijos `com.amazonaws.us-east-2.ec2-instance-connect`: Instance Connect no entra desde mi IP sino desde servidores de AWS, y la regla de "Mi IP" no le basta.

## Parte 3: comprobar Docker

```bash
sudo tail -n 3 /var/log/cloud-init-output.log   # "Cloud-init ... finished" y la swap de 2 GiB creada
docker --version
docker compose version
docker buildx version
docker ps
```

No hizo falta salir y volver a entrar: el `usermod` se ejecutó durante el arranque, antes de conectarme.

## Parte 4: subir el proyecto

```bash
git clone https://github.com/Arp34/fleetcore-api.git
cd fleetcore-api
nano .env
docker compose up -d --build
docker compose exec api node dist/database/seed.js
docker compose ps
```

En el `.env` del servidor **no** puse `DATABASE_URL`, para que la API use el Postgres del propio `docker-compose.yml` (con `DB_HOST=db`) y no una base en la nube. Puse `DB_SYNC=true` porque en FleetCore las tablas las crea TypeORM al arrancar; el seed solo inserta los datos de prueba (25 registros).

![docker compose ps](01-docker-compose-ps.png)

Postgres aparece publicado en el puerto 5432 de la instancia, pero desde internet no se puede llegar a él: el security group solo deja pasar el 22 y el 3000.

## Parte 5: probar

El login respondió desde mi PC (Git Bash):

```bash
curl -X POST http://77.113.243.0:3000/api/auth/login -H "Content-Type: application/json" -d '{"email":"admin@fleetcore.com","password":"Admin12345"}'
```

Devolvió `200` con un token, y `GET /api/users/me` con ese token devolvió el usuario administrador.

### Problema encontrado: Swagger en blanco

La primera vez, `http://77.113.243.0:3000/docs` cargaba en blanco. La causa era `helmet()`: por defecto envía la cabecera `Content-Security-Policy` con `upgrade-insecure-requests`, que obliga al navegador a pedir el CSS y el JS de Swagger por **https**. El servidor solo habla **http**, así que esos archivos fallaban. En local no pasaba porque los navegadores tratan `localhost` como seguro.

Lo arreglé quitando solo esa directiva y manteniendo el resto de protecciones de helmet ([commit `1cfc148`](https://github.com/Arp34/fleetcore-api/commit/1cfc148)):

```ts
app.use(helmet({ contentSecurityPolicy: { directives: { upgradeInsecureRequests: null } } }));
```

Y lo publiqué en el servidor como explica la Parte 6:

```bash
git pull
docker compose up -d --build
```

![Swagger desde internet (1)](02a-swagger.png)
![Swagger desde internet (2)](02b-swagger.png)
![Swagger desde internet (3)](02c-swagger.png)

Reglas de entrada del security group (22 para Instance Connect, 3000 abierto, 22 solo desde mi IP):

![Reglas de entrada](03-reglas-entrada.png)

## Parte 6: administrar desde la consola

Detuve la instancia, la volví a iniciar y probé la API sin entrar al servidor.

**¿Cambió la IP?** Sí, pasó de `77.113.243.0` a `18.222.141.226`. Al detener la instancia, AWS libera su IP pública y le da otra al encenderla. Para tener una IP fija haría falta una IP elástica.

**¿Responde sola?** Sí, con la IP nueva (`/docs` respondió `200` y el login funcionó), mientras que la IP vieja dejó de responder. Funciona porque Docker está activado al arranque (`systemctl enable docker`), los servicios del compose tienen `restart: unless-stopped` y los datos de Postgres están en el volumen `pgdata`, que vive en el disco EBS y no se borra al detener.

## Parte 7: limpiar

Por indicación de clase, la instancia se dejó **detenida**. Mientras está detenida no se cobra la máquina, solo el disco de 20 GiB. Queda pendiente terminarla y borrar `backend-axel-sg` y `clave-axel`.
