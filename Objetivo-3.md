# Objetivo 3: Reingeniería con Microservicios usando Docker

## 🌟 Descripción General

En este objetivo se realiza una **reingeniería completa** de la aplicación monolítica BookStore hacia una arquitectura de **microservicios** desacoplados. Cada componente del sistema cumple una única responsabilidad y se comunica con los demás a través de interfaces REST, utilizando tokens JWT para autenticación.

Se emplea **Docker** para contenerizar cada servicio de forma independiente, asegurando portabilidad y consistencia entre entornos.

---

## 🧱 Microservicios Implementados

| Servicio          | Responsabilidad Principal                                  | Base de Datos Propia |
| ----------------- | ---------------------------------------------------------- | -------------------- |
| `auth-service`    | Registro, login y emisión de tokens JWT                    | ✅                    |
| `catalog-service` | Gestión de libros: agregar, listar, editar, eliminar       | ✅                    |
| `order-service`   | Gestión de compras, pagos y asignación de entregas         | ✅                    |
| `admin-service`   | Listado de usuarios, registro de proveedores (solo admins) | ❌ (usa otros APIs)   |
| `web-service`     | Interfaz de usuario en HTML. Orquestación de todo el flujo | ❌                    |

> Cada servicio corre como un contenedor independiente y tiene un propósito bien definido.

---

## 🔐 Autenticación y Seguridad

- Los usuarios deben iniciar sesión mediante `auth-service`.
- Se genera un token **JWT** que se almacena en la sesión del frontend.
- Este token se incluye como header `Authorization: Bearer <token>` en todas las peticiones a microservicios.
- Los servicios validan el token usando una clave secreta común.

---

## ⟳ Comunicación entre Servicios

Los servicios se comunican mediante llamadas **HTTP internas**:

- El `web-service` es el único punto de entrada del usuario.
- Este servicio orquesta las llamadas al resto: `auth`, `catalog`, `order`, `admin`.
- Toda la lógica de negocio está en los microservicios, el `web-service` solo actúa como frontend.

---

## 🌐 Estructura de Rutas y Endpoints

| Ruta del Frontend (`web-service`)     | Encaminamiento hacia |
| ------------------------------------- | -------------------- |
| `/login`, `/register`, `/logout`      | `auth-service`       |
| `/catalog`, `/add_book`, `/my_books`  | `catalog-service`    |
| `/buy/<book_id>`, `/payment/<id>`     | `order-service`      |
| `/admin/users`, `/admin/add_provider` | `admin-service`      |

### Ejemplo de flujo de compra

1. El usuario inicia sesión.
2. Visualiza el catálogo de libros.
3. Selecciona un libro, elige cantidad y compra.
4. Realiza el pago.
5. Asigna un proveedor de entrega.

---

## 🧰 Arquitectura General del Sistema

### 📆 Separación por Componentes
![Captura de pantalla 2025-05-13 220818](https://github.com/user-attachments/assets/6aaebe2e-9a1b-4ab4-a840-4f832fb47365)


### 🔷 Diagrama de Arquitectura
![image](https://github.com/user-attachments/assets/c8ad5690-fe46-4e41-bfcb-ff8400adc339)

## ✅ Características que Hacen Esto Microservicios

| Característica                          | ¿Cumplida? |
| -------------------------------------- | ---------- |
| Separación por dominio funcional        | ✅          |
| Base de datos independiente por MS      | ✅          |
| Comunicación vía HTTP REST              | ✅          |
| Tokens JWT para autorización            | ✅          |
| Despliegue aislado vía Docker           | ✅          |
| Escalabilidad por contenedor            | ✅          |
