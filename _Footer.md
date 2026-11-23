# Examen Práctico de Interciclo — Infraestructura de Servicios de Red en Linux

**Estudiante:** John Stalyn Yanza Guaman  
**Identificación:** 0107417958  
**Institución:** Universidad de Cuenca  
**Asignatura:** S01 — Administración de Sistemas Operativos / Redes  
**Modalidad:** Individual  

---

## 📋 Resumen del Proyecto
Despliegue, aseguramiento (hardening) y validación de una infraestructura integrada de servicios de red sobre **CentOS Stream 10** en entorno virtualizado (VirtualBox), manteniendo activos los mecanismos de protección **SELinux (Enforcing)** y **firewalld**.

### Datos Generales del Nodo
* **Usuario administrador:** `jyanza`
* **Hostname:** `srv-jyanza`
* **IP Servidor Linux:** `192.168.18.226/24` (Interfaz `enp0s3`)
* **IP Cliente Windows:** `192.168.18.221`
* **Dominio principal:** `jyanza.lab`
* **Servicios desplegados:**
  1. **DNS (BIND 9.18.33):** Zona directa `jyanza.lab` (`ns1.jyanza.lab`, `web.jyanza.lab`, `ssh.jyanza.lab`, `srv.jyanza.lab`).
  2. **Servidor Web (Apache HTTPD 2.4.63):** Sitio institucional accesible vía `http://jyanza.lab`.
  3. **Acceso Remoto Seguro (OpenSSH):** Servicio endurecido escuchando exclusivamente en el puerto TCP `2226` vía `ssh.jyanza.lab`.

---

## 🗂️ Índice de Documentación Técnica
* [[00-Entorno-Base]] — Identificación del servidor, conectividad, directorios de respaldo y políticas base de seguridad.
* [[01-DNS]] — Implementación de servidor autoritativo BIND para la zona `jyanza.lab`.
* [[02-HTTPD]] — Despliegue de servidor web Apache, personalización institucional y validación HTTP.
* [[03-SSH]] — Cambio de puerto SSH a `2226/tcp`, gestión de contextos SELinux y acceso remoto desde cliente.
