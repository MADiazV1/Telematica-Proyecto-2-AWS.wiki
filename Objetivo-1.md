# Objetivo 1: Despliegue Monolítico en AWS

## Descripción del Objetivo

Desplegar la aplicación BookStore en su forma monolítica sobre una máquina virtual (VM) en AWS. Este despliegue incluye:

- Configuración de un dominio personalizado.
- Certificado SSL mediante Let's Encrypt.
- Servidor NGINX como proxy inverso hacia la aplicación Flask.
- Contenedores Docker: uno para la app BookStore y otro para la base de datos MySQL.

## 🛠️ Despliegue en AWS

### 1. **Creación de la Máquina Virtual (EC2)**

- Se utilizó Amazon EC2 con Amazon Linux 2.
- Se abrió el puerto 80 (HTTP) y 443 (HTTPS) en el **Security Group**.
- Se instaló Docker y Docker Compose en la instancia.
- Se instaló NGINX en la instancia EC2 y se configuró para actuar como proxy inverso hacia la aplicación Flask expuesta en el puerto 5000 del contenedor.

### 2. **Descarga y Ejecución de la Imagen desde Docker Hub**

- La imagen de la aplicación BookStore fue construida localmente y subida a Docker Hub.
- En la instancia EC2 se descargó la imagen y se ejecutó el contenedor junto con MySQL mediante `docker-compose`.

```bash
# Descargar imagen desde Docker Hub
docker push madiazv1/book-store-telematica:latest

# Creación del contenedor donde expone el puerto 5000 donde esta corriendo la aplicación
docker run -d --name telematica-contenedor -p 5000:5000 madiazv1/book-store-telematica:latest
```
### 3. **DNS 'mitiendatelematica.store'**

- Se adquirio un dominio en Godaddy el cual es 'mitiendatelematica.store'.
- Se crearon 2 subdominio los cuales van a servir para el resto del proyecto:
    * `app.mitiendatelematica.store`
    * `www.mitiendatelematica.store`

### 4. **Configuración del NGNIX**

- Se configuró un bloque server en NGINX para redirigir el tráfico entrante del dominio hacia el backend.
- Finalmente, se utilizó Certbot para obtener y renovar automáticamente el certificado SSL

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

### 5. **Arquitectura**

![image](https://github.com/user-attachments/assets/8556be0f-5b7a-4f3e-85eb-d824ccb9907d)

