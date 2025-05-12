# Objetivo 2: Escalabilidad con Balanceador de Carga

## Descripción del Objetivo

Reestructurar el despliegue monolítico anterior para permitir **escalabilidad horizontal** mediante múltiples instancias EC2 con la aplicación BookStore. El acceso se realiza a través de un **Balanceador de Carga (Load Balancer)** de AWS, manteniendo la gestión de certificados SSL y el uso de subdominios.

---

## Arquitectura del Nuevo Despliegue

### 1. **Balanceador de Carga (ELB)**

- Se creó un **Elastic Load Balancer (Application Load Balancer)** en AWS.
- Se registraron múltiples instancias EC2 como *targets*.
- El balanceador distribuye el tráfico entre estas instancias de forma automática.
- El certificado SSL fue asociado directamente al ELB para asegurar conexiones HTTPS.

---

### 2. **Instancia EC2 con BookStore**

- Se desplego una instancia EC2 donde esta la aplicación.
- Se creo una AMI el cual copia la instancia de la aplicación.
- Cada instancia ejecuta:
  - Un contenedor Docker con la aplicación Flask.
  - Un servidor NGINX para redireccionar tráfico al contenedor.
- Las instancias se conectan a una misma base de datos.

---

### 2. **Instancias EC2 con base de datos**

- Se desplegó una instancia con mysql para la base de datos.
- Se creo una base de datos en donde se hará la persistencia de datos de la aplcación.

---

### 3. **Dominio y Subdominios**

- El dominio `mitiendatelematica.store` fue apuntado al Load Balancer desde GoDaddy.
- Los subdominios `app.mitiendatelematica.store` y `www.mitiendatelematica.store` también redirigen al ELB.
- La validación y asociación del dominio al certificado se realizó en AWS ACM (AWS Certificate Manager).

---

### 4. **Configuración del NGINX en las Instancias**

- Cada instancia EC2 ejecuta NGINX como proxy inverso hacia la app Flask que corre en un contenedor Docker.
- El tráfico entra por el ELB (puerto 443), y llega a cada instancia en el puerto 80.
- El certificado SSL está gestionado por el ELB, por lo que NGINX no necesita configuraciones SSL en esta etapa.

```nginx

```
