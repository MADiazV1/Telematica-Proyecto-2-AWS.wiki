# 📚 Introducción

Este proyecto tiene como finalidad realizar una reingeniería y despliegue en nube de la aplicación **BookStore**, una plataforma de venta de libros de segunda mano publicada por los propios usuarios.

El desarrollo se divide en tres objetivos progresivos:

- **Objetivo 1**: Desplegar la aplicación monolítica de BookStore en una máquina virtual (VM) en AWS. El despliegue incluye configuración de dominio personalizado, certificado SSL y uso de NGINX como proxy inverso.

- **Objetivo 2**: Escalar la aplicación monolítica utilizando un patrón de arquitectura en la nube, con uso de múltiples instancias en autoescalamiento (Auto Scaling Group), balanceador de carga (ELB), base de datos separada (RDS o instancia dedicada) y almacenamiento compartido mediante NFS.

- **Objetivo 3**: Reestructurar la aplicación monolítica en tres microservicios independientes: Autenticación, Catálogo y Compra/Pago/Entrega. Estos microservicios se desplegarán en un clúster de Kubernetes con políticas diferenciadas de escalabilidad.

Esta documentación describe cada uno de estos objetivos, detalla los pasos realizados, tecnologías utilizadas y evidencia los resultados obtenidos en el proceso de modernización y escalabilidad de la aplicación.

