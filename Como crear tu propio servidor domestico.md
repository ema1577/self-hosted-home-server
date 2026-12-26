
# Cómo crear tu propio servidor doméstico: infraestructura Self-Hosted

**Videotutorial:** [Microsoft Stream](URL_PENDIENTE)

## 1. Introducción

Actualmente, dependemos de plataformas externas como Google Drive, Google Photos o iCloud para almacenar nuestros datos. Esto puede implicar costes recurrentes, limitaciones de almacenamiento y dependencia de terceros.

Como alternativa, podemos implementar una infraestructura Self-Hosted, alojando nuestras aplicaciones y servicios en un servidor propio.

En este tutorial aprenderemos a transformar un mini PC en un servidor doméstico utilizando Proxmox, Docker y diferentes aplicaciones de código abierto, configurando un acceso remoto seguro.

## 2. Objetivos del proyecto

- Implementar una infraestructura de virtualización.
- Desplegar aplicaciones mediante contenedores Docker.
- Centralizar archivos, fotografías, vídeos y contraseñas.
- Configurar dominios personalizados y certificados HTTPS.
- Permitir la administración remota mediante una VPN.
- Mantener el control sobre nuestros datos.

## 3. Requisitos previos

### Hardware de referencia

| Componente | Características |
| --- | --- |
| Equipo | Mini PC Intel |
| Memoria RAM | 16 GB |
| SSD | 512 GB |
| Almacenamiento adicional | 1 TB |
| Conectividad | Ethernet Gigabit |

También necesitaremos un router, una memoria USB y otro ordenador desde el que administrar el servidor.

### Tecnologías utilizadas

| Tecnología | Función |
| --- | --- |
| Proxmox VE | Virtualización |
| Ubuntu Server | Sistema operativo |
| Docker y Compose | Contenedores |
| Portainer | Administración gráfica |
| Nextcloud | Nube privada |
| Immich | Fotografías |
| Jellyfin | Contenido multimedia |
| Vaultwarden | Contraseñas |
| Nginx Proxy Manager | Proxy inverso |
| Cloudflare | Gestión DNS |
| Tailscale | VPN privada |
| Pi-hole | DNS y filtrado |

## 4. Arquitectura de la infraestructura

Instalaremos Proxmox VE sobre el mini PC. Dentro de este crearemos una máquina virtual Ubuntu Server para alojar los servicios Docker y dos contenedores LXC para los servicios auxiliares de red.

    Mini PC - Proxmox VE
        |
        +-- Ubuntu Server
        |       |
        |       +-- Docker / Portainer
        |       +-- Nextcloud
        |       +-- Immich
        |       +-- Jellyfin
        |       +-- Vaultwarden
        |       +-- Nginx Proxy Manager
        |
        +-- LXC Pi-hole
        +-- LXC Tailscale

<!-- Añadir imagen de la arquitectura -->

### Direccionamiento IP de referencia

| Dispositivo | Dirección IP |
| --- | --- |
| Router | 192.168.1.1 |
| Proxmox | 192.168.1.50 |
| Ubuntu Server | 192.168.1.44 |
| Pi-hole | 192.168.1.53 |

Las direcciones IP deben adaptarse a la red local de cada usuario.

## 5. Instalación y configuración

### 5.1. Instalación de Proxmox VE

Proxmox permite crear y administrar máquinas virtuales y contenedores desde una interfaz web.

1. Descargar la ISO desde https://www.proxmox.com/.
2. Crear un USB de arranque con Rufus.
3. Iniciar el mini PC desde el USB.
4. Seleccionar el disco de instalación.
5. Configurar las credenciales y la dirección IP.
6. Finalizar la instalación y reiniciar.

**Importante:** la instalación elimina los datos del disco seleccionado.

Accedemos al panel de administración:

    https://192.168.1.50:8006

<!-- Añadir captura de Proxmox -->

### 5.2. Creación de Ubuntu Server

Descargamos Ubuntu Server desde https://ubuntu.com/download/server y subimos la ISO a Proxmox.

Seleccionamos Create VM y asignamos, como referencia:

- 4 vCPU.
- 8 GB de RAM.
- 100 GB de almacenamiento.
- Interfaz de red vmbr0.

Instalamos Ubuntu Server, habilitamos OpenSSH y configuramos una dirección IP fija.

Desde otro ordenador accedemos mediante SSH:

```bash
ssh usuario@192.168.1.44
```

Actualizamos el sistema:

```bash
sudo apt update && sudo apt upgrade -y
```

### 5.3. Instalación de Docker

Instalamos Docker Engine y Docker Compose siguiendo la documentación oficial:

https://docs.docker.com/engine/install/ubuntu/

Una vez instalado, comprobamos su funcionamiento:

```bash
sudo docker --version
sudo docker compose version
sudo docker run --rm hello-world
```

### 5.4. Instalación de Portainer

Portainer facilita la administración gráfica de los contenedores Docker.

```bash
sudo docker volume create portainer_data

sudo docker run -d \
  --name portainer \
  --restart=unless-stopped \
  -p 9443:9443 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v portainer_data:/data \
  portainer/portainer-ce:lts
```

Accedemos desde el navegador:

    https://192.168.1.44:9443

Creamos el usuario administrador y seleccionamos el entorno Docker local.

<!-- Añadir captura de Portainer -->

## 6. Despliegue de servicios Self-Hosted

Utilizaremos Docker Compose para desplegar las aplicaciones mediante archivos YAML.

Los archivos completos de configuración estarán disponibles en el repositorio de GitHub.

Para desplegar cada aplicación:

1. Acceder a Portainer.
2. Seleccionar Stacks y Add Stack.
3. Introducir el nombre del servicio.
4. Pegar su configuración Docker Compose.
5. Configurar las variables de entorno y el almacenamiento.
6. Seleccionar Deploy the stack.

También podemos realizar el despliegue desde la terminal, dentro del directorio de cada proyecto:

```bash
sudo docker compose up -d
sudo docker compose ps
```

### 6.1. Nextcloud

Permite almacenar, compartir y sincronizar archivos desde nuestra propia nube privada.

Desplegamos Nextcloud junto con su base de datos MariaDB, configuramos los volúmenes persistentes y creamos el usuario administrador.

    http://192.168.1.44:8080

<!-- Añadir captura de Nextcloud -->

### 6.2. Immich

Permite almacenar, organizar y sincronizar fotografías y vídeos desde nuestros dispositivos.

Utilizamos los archivos Docker Compose oficiales de Immich y configuramos las rutas de almacenamiento y las credenciales de su base de datos.

    http://192.168.1.44:2283

<!-- Añadir captura de Immich -->

### 6.3. Jellyfin

Permite reproducir películas, series, música y otros archivos multimedia almacenados en el servidor.

Configuramos un volumen para el contenido multimedia y añadimos las bibliotecas desde su interfaz web.

    http://192.168.1.44:8096

<!-- Añadir captura de Jellyfin -->

### 6.4. Vaultwarden

Permite gestionar contraseñas de forma centralizada utilizando nuestra propia infraestructura.

Configuramos un volumen persistente, un dominio con HTTPS y una cuenta de usuario. Después deshabilitamos el registro público y activamos la autenticación en dos pasos.

<!-- Añadir captura de Vaultwarden sin datos personales -->

## 7. Seguridad y acceso remoto

### 7.1. Nginx Proxy Manager y Cloudflare

Nginx Proxy Manager actúa como proxy inverso, permitiendo acceder a las aplicaciones mediante dominios personalizados.

Una vez desplegado mediante Docker Compose, accedemos a su panel:

    http://192.168.1.44:81

El procedimiento de publicación es:

1. Añadir nuestro dominio a Cloudflare.
2. Crear los registros DNS correspondientes.
3. Asociarlos a nuestra dirección IP pública.
4. Redirigir los puertos 80 y 443 del router hacia Nginx Proxy Manager.
5. Crear un Proxy Host para cada aplicación.
6. Indicar la dirección IP y el puerto interno.
7. Solicitar un certificado Let's Encrypt.
8. Activar Force SSL.

Si utilizamos el proxy de Cloudflare, configuramos el modo SSL/TLS Full (strict) con un certificado válido en el servidor.

Ejemplo de dominios:

| Dominio | Servicio |
| --- | --- |
| cloud.example.com | Nextcloud |
| photos.example.com | Immich |
| media.example.com | Jellyfin |
| vault.example.com | Vaultwarden |

La publicación directa requiere una IP pública accesible. Las conexiones bajo CG-NAT pueden necesitar una solución alternativa.

<!-- Añadir captura de Nginx Proxy Manager -->

### 7.2. Tailscale

Tailscale permite administrar el servidor desde fuera de casa sin exponer directamente los servicios administrativos a Internet.

Creamos un contenedor LXC en Proxmox, habilitamos el dispositivo TUN e instalamos Tailscale:

```bash
curl -fsSL https://tailscale.com/install.sh -o install.sh
sh install.sh
tailscale up
```

Autenticamos el dispositivo y comprobamos su estado:

```bash
tailscale status
```

Para acceder a toda la red local, configuramos el contenedor como subnet router, habilitando el reenvío IP y anunciando la red:

```bash
tailscale up --advertise-routes=192.168.1.0/24
```

Finalmente, aprobamos la ruta desde el panel de Tailscale e instalamos su cliente en los dispositivos autorizados.

### 7.3. Pi-hole

Pi-hole permite gestionar las consultas DNS y bloquear dominios publicitarios.

Creamos un contenedor LXC con una dirección IP fija e instalamos Pi-hole:

```bash
curl -fsSL https://install.pi-hole.net -o install.sh
bash install.sh
```

Accedemos al panel:

    http://192.168.1.53/admin

Configuramos el router para utilizar Pi-hole como servidor DNS.

### 7.4. Buenas prácticas de seguridad

- Utilizar contraseñas seguras y autenticación en dos pasos.
- Mantener actualizados los sistemas y contenedores.
- Utilizar HTTPS en los servicios publicados.
- No exponer Proxmox, SSH, Portainer ni Pi-hole a Internet.
- Administrar el servidor mediante la red local o Tailscale.
- Realizar copias de seguridad de los datos y bases de datos.
- No publicar contraseñas ni tokens en GitHub.

## 8. Comprobaciones finales

Comprobamos el estado de los contenedores:

```bash
sudo docker ps
sudo docker stats --no-stream
```

Consultamos los registros en caso de error:

```bash
sudo docker logs NOMBRE_CONTENEDOR
```

### Servicios y puertos de referencia

| Servicio | Puerto |
| --- | --- |
| Proxmox | 8006 |
| SSH | 22 |
| Portainer | 9443 |
| Nextcloud | 8080 |
| Immich | 2283 |
| Jellyfin | 8096 |
| Vaultwarden | 8081 |
| Nginx Proxy Manager | 81 |
| HTTP / HTTPS | 80 / 443 |
| Pi-hole DNS | 53 |

### Pruebas de funcionamiento

- Subir y descargar un archivo en Nextcloud.
- Sincronizar una fotografía en Immich.
- Reproducir contenido multimedia en Jellyfin.
- Guardar una credencial de prueba en Vaultwarden.
- Comprobar los certificados HTTPS.
- Acceder remotamente mediante Tailscale.
- Verificar las consultas DNS de Pi-hole.
- Comprobar la persistencia de los datos tras reiniciar.
- Validar la restauración de una copia de seguridad.

<!-- Añadir captura de los servicios activos -->

## 9. Conclusiones

Este proyecto demuestra cómo podemos transformar un mini PC en una infraestructura Self-Hosted capaz de centralizar archivos, fotografías, vídeos y contraseñas.

La combinación de Proxmox, Docker, Cloudflare y Tailscale permite construir una plataforma modular y ampliable, manteniendo un mayor control sobre nuestros datos.

Además, permite aplicar conocimientos de administración de sistemas, virtualización, redes, contenedores, ciberseguridad y DevOps.

Como mejoras futuras, podemos incorporar herramientas de automatización, monitorización y copias de seguridad como Ansible, Prometheus, Grafana y Proxmox Backup Server.

## 10. Recursos utilizados

- [Proxmox VE](https://www.proxmox.com/)
- [Docker](https://docs.docker.com/)
- [Portainer](https://docs.portainer.io/)
- [Nextcloud](https://docs.nextcloud.com/)
- [Immich](https://docs.immich.app/)
- [Jellyfin](https://jellyfin.org/docs/)
- [Vaultwarden](https://github.com/dani-garcia/vaultwarden)
- [Nginx Proxy Manager](https://nginxproxymanager.com/)
- [Cloudflare](https://developers.cloudflare.com/)
- [Tailscale](https://tailscale.com/kb/)
- [Pi-hole](https://docs.pi-hole.net/)

---

**Autor:** Emanuel Mayuri Mayorga

**LinkedIn:** [Perfil profesional](https://www.linkedin.com/in/emanuelmayuri/)

**GitHub:** [Código y recursos del proyecto](https://github.com/ema1577/self-hosted-home-server)

**Palabras clave SEO:** Self-Hosted, Home Lab, servidor doméstico, Proxmox, Docker, DevOps, Ubuntu Server, virtualización, nube privada, Cloudflare, Tailscale y ciberseguridad.


