# DataSync Pro — Sistema de Registro y Envío Manual

Aplicación web desplegada en la nube con **Docker**, **PHP + Apache**, **MySQL** y envío de notificaciones transaccionales mediante la API REST de **Brevo**.

- **Autor:** Enrique de Jesús Luna Hernández
- **Repositorio:** https://github.com/2111kike1212/projec
- **Sitio activo en la nube:** https://mi-web-1op8.onrender.com

---

## Arquitectura del Servicio

1. **Cliente (Navegador):** Accede por HTTPS (puerto `443`) a la interfaz web en Render.
2. **Servidor Web (Render + Docker):** Contenedor basado en PHP/Apache (puerto interno `80`) construido automáticamente mediante **GitHub Actions** y alojado en **Docker Hub**.
3. **Base de Datos (Railway):** Servicio MySQL con almacenamiento persistente expuesto por TCP para gestionar la tabla `usuarios`.
4. **Servicio de Correo (Brevo API):** Comunicación saliente por HTTPS (`443`) hacia `https://api.brevo.com/v3/smtp/email` mediante cURL.

---

## Variables de Entorno

Copia `.env.example` a `.env` y completa los valores reales (nunca subas `.env` al repositorio):

```env
DB_HOST=tu_host_mysql
DB_USER=tu_usuario
DB_PASS=tu_password
DB_NAME=tu_base_de_datos
DB_PORT=3306
BREVO_API_KEY=xkeysib-tu_clave_api_de_brevo
MAIL_FROM=DataSync Pro <tu_correo@gmail.com>
