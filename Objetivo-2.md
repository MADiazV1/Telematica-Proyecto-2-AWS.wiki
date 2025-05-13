# Objetivo 2: Escalabilidad con Balanceador de Carga

## Descripción del Objetivo

Reestructurar el despliegue monolítico anterior para permitir **escalabilidad horizontal** mediante múltiples instancias EC2 con la aplicación BookStore. El acceso se realiza a través de un **Balanceador de Carga (Load Balancer)** de AWS, manteniendo la gestión de certificados SSL y el uso de subdominios.

---

## Arquitectura del Nuevo Despliegue

### 1. **Grupo de seguridad**

- Se creo un grupo de seguridad con las siguientes reglas de entrada:
    - HTTP:80
    - HTTPS:433
    - MYSQL/AURORA:3306
    - TCP/personalizado:5000 -> Puerto de la aplcación

![image](https://github.com/user-attachments/assets/42f96dc6-c8c6-44ee-9e29-6aa98c923c8f)


---

### 2. **Balanceador de Carga (ELB)**

- Se creó un **Elastic Load Balancer (Application Load Balancer)** en AWS.
- El balanceador distribuye el tráfico entre estas instancias de forma automática.
- Se habilitan 4 zonas de disponibilidad para el balanceador:
    - east-1a
    - east-1b
    - east-1c
    - east-1d
- Se le agregan 2 agentes de escuchas:
    - HTTP:80
    - HTTPS:443
- El certificado SSL fue asociado directamente al ELB para asegurar conexiones HTTPS.

![image](https://github.com/user-attachments/assets/8eb22b8c-d389-407c-a3f6-0aa8cb8d02a1)

---

### 3. **Instancia EC2 con BookStore**

- Se desplego una instancia EC2 donde esta la aplicación.
- Se le agrego el grupo de seguridad.
- Se creo una AMI el cual copia la instancia de la aplicación.
- Cada instancia ejecuta:
  - Un contenedor Docker con la aplicación Flask.
  - Un servidor NGINX para redireccionar tráfico al contenedor.
- Las instancias se conectan a una misma base de datos.

![image](https://github.com/user-attachments/assets/365b218a-f80f-4b46-841a-1108265a1889)

![image](https://github.com/user-attachments/assets/1c4e26d9-941a-4ae7-a065-c46f07c03542)


---

### 4. **Descarga y Ejecución de la Imagen desde Docker Hub**

- La imagen de la aplicación BookStore fue construida localmente y subida a Docker Hub.
- En la instancia EC2 se descargó la imagen y se ejecutó el contenedor.

```bash
# Descargar imagen desde Docker Hub
docker pull madiazv1/book-store-telematica-punto-2

# Creación del contenedor donde expone el puerto 5000 donde esta corriendo la aplicación
docker run -d --name telematica-contenedor-punto-2 -p 5000:5000 madiazv1/book-store-telematica-punto-2
```

> [!NOTE]
> En este caso se uso la misma instancia. Se tiene que apagar el contenedor del Objetivo 1 e iniciar el nuevo contenedor.

---

### 5. **Instancias EC2 con base de datos**

- Se desplegó una instancia con mysql para la base de datos.
- Se creo una base de datos en donde se hará la persistencia de datos de la aplcación.

![image](https://github.com/user-attachments/assets/8b3f750f-bb69-49e7-98ea-6bfad28f094c)


---

### 6. **Dominio y Subdominios**

- El dominio `mitiendatelematica.store` fue apuntado al Load Balancer desde GoDaddy.
- Los subdominios `app.mitiendatelematica.store` y `www.mitiendatelematica.store` también redirigen al ELB.
- La validación y asociación del dominio al certificado se realizó en AWS ACM (AWS Certificate Manager).

---

### 7. **Configuración del NGINX en las Instancias**

- Cada instancia EC2 ejecuta NGINX como proxy inverso hacia la app Flask que corre en un contenedor Docker.
- El tráfico entra por el ELB (puerto 443), y llega a cada instancia en el puerto 80.
- El certificado SSL está gestionado por el ELB, por lo que NGINX no necesita configuraciones SSL en esta etapa.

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

### 8. **Auto Scaling**

- Se creo un Grupo de auto scaling.
- Se le agrego la imagen AMI que se creo a partir de la instancia original.
- Se le habilitó las zonas de disponibilidad del balanceador de carga.
- Se lo colocó un limite máximo de auto escalamiento de 3 (1-3).

![image](https://github.com/user-attachments/assets/74ef79b9-93fb-4239-a3dd-a089b2025884)

---

### 9. **Urls**
- http://www.mitiendatelematica.store/
- http://app.mitiendatelematica.store/
- https://www.mitiendatelematica.store/
- https://app.mitiendatelematica.store/

---

### 10. **Arquitectura**

![image](https://github.com/user-attachments/assets/341c1ebb-40f3-4d6a-91e7-a7b50b582dd0)


--- 