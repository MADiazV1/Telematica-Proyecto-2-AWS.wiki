# Objetivo 1: Despliegue Monolítico en AWS

## Descripción del Objetivo

Desplegar la aplicación BookStore en su forma monolítica sobre una máquina virtual (VM) en AWS. Este despliegue incluye:

- Configuración de un dominio personalizado.
- Certificado SSL mediante Let's Encrypt.
- Servidor NGINX como proxy inverso hacia la aplicación Flask.
- Contenedores Docker: uno para la app BookStore y otro para la base de datos MySQL.

## Despliegue en AWS

### 1. **Grupo de seguridad**

- Se creo un grupo de seguridad con las siguientes reglas de entrada:
    - HTTP:80
    - HTTPS:433
    - MYSQL/AURORA:3306
    - TCP/personalizado:5000 -> Puerto de la aplcación

![image](https://github.com/user-attachments/assets/fd94a204-588a-4793-897e-34a6d099e3de)


### 2. **Creación de la Máquina Virtual (EC2)**

- Se utilizó Amazon EC2 con Amazon Linux 2.
- Se agrego el **Grupo de seguridad**.
- Se instaló Docker y Docker Compose en la instancia.
- NGINX se configuró para actuar como proxy inverso y gestionar los certificados SSL con Certbot.

![image](https://github.com/user-attachments/assets/5abea78d-f0c4-4e88-891a-cea62e2b97d5)

```bash
sudo systemctl enable nginx
sudo systemctl enable docker
```

### 3. **Descarga y Ejecución de la Imagen desde Docker Hub**

- La imagen de la aplicación BookStore fue construida localmente y subida a Docker Hub.
- En la instancia EC2 se descargó la imagen y se ejecutó el contenedor.

```bash
# Descargar imagen desde Docker Hub
docker pull madiazv1/book-store-telematica:latest

# Creación del contenedor donde expone el puerto 5000 donde esta corriendo la aplicación
docker run -d --name telematica-contenedor -p 5000:5000 madiazv1/book-store-telematica:latest
```
### 4. **Dominio 'mitiendatelematica.store' en GoDaddy**

- Se adquirió el dominio mitiendatelematica.store mediante GoDaddy.
- Se configuraron dos subdominios para facilitar futuros despliegues escalables:
    * `app.mitiendatelematica.store`
    * `www.mitiendatelematica.store`

![image](https://github.com/user-attachments/assets/d07a4fc4-741f-4bde-b3c8-1d63ca704f60)


### 5. **Configuración del NGNIX**

- Se configuró NGINX como proxy inverso para redirigir las peticiones al backend en el contenedor.
- Certbot se utilizó para emitir y renovar el certificado SSL automáticamente.

```nginx
user nginx;
worker_processes auto;
pid /run/nginx.pid;

events {
    worker_connections 1024;
}

http {
    include       mime.types;
    default_type  application/octet-stream;

    sendfile        on;
    keepalive_timeout 65;

    server {
        server_name mitiendatelematica.store www.mitiendatelematica.store app.mitiendatelematica.store;

        location / {
            proxy_pass http://127.0.0.1:5000;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }

    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/mitiendatelematica.store/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/mitiendatelematica.store/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot
   }
   server {
        listen 80;
        server_name mitiendatelematica.store www.mitiendatelematica.store app.mitiendatelematica.store;

        location / {
                proxy_pass http://localhost:5000/;
                proxy_set_header Host $host;
                proxy_set_header X_Real_IP $remote_addr;
        }
    }
}
```
---

### 6. **URL**
- https://www.mitiendatelematica.store/
---
### 7. **Arquitectura**

![image](https://github.com/user-attachments/assets/8556be0f-5b7a-4f3e-85eb-d824ccb9907d)

