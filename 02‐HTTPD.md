# 02 — Servidor Web (Apache / httpd)

## 01 Arquitectura y Requisitos
* **Rol del servicio:** Publicación de contenido web estático accesible desde clientes de la red local mediante el dominio `http://jyanza.lab`.
* **Hostname:** `srv-jyanza` (`web.jyanza.lab`)
* **Direccionamiento IP:** `192.168.18.226/24`
* **Puertos utilizados:** `80/TCP` (servicio `http`)
* **Paquetes instalados:** `httpd-2.4.63-18.el10.x86_64`
* **Rutas de archivos y respaldos:**
  * Raíz de documentos web: `/var/www/html/index.html`
  * Página de bienvenida por defecto: `/etc/httpd/conf.d/welcome.conf`
  * Respaldos previos:
    * `/root/backups_interciclo/index.html.apache.original`
    * `/root/backups_interciclo/index.html_antes_de_ajuste.html`
    * `/root/backups_interciclo/index.html_personalizada.html`

## 02 Despliegue y Configuración
1. **Verificación de versión, habilitación del servicio y respaldo de archivos:**
```bash
httpd -v
rpm -q httpd
sudo systemctl enable --now httpd
sudo systemctl status httpd --no-pager

# Verificación de respaldos realizados
sudo ls -lh /root/backups_interciclo/
```

2. **Identificación en la página de prueba:**
Se mantuvo la estructura de la página de prueba de Apache en CentOS Stream incorporando en la cabecera los datos institucionales y del estudiante (Universidad de Cuenca, John Stalyn Yanza Guaman, ID `0107417958`, Servidor `srv-jyanza`, Dominio `web.jyanza.lab`).

## 03 Aseguramiento Seguridad SELinux/Firewall
* **Reglas en Firewalld:** Se abrió únicamente el puerto `80/TCP` mediante el perfil de servicio `http`.
```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```
* **SELinux:** Se verificó que `getenforce` permanezca en `Enforcing` y que los archivos servidos en `/var/www/html/` mantengan el contexto `httpd_sys_content_t` para permitir su lectura por el proceso `httpd`.

## 04 Pruebas de Aceptación y Troubleshooting
### Evidencias funcionales
* **01 Estado del servicio `httpd` y prueba `curl`:**
  
<img width="940" height="994" alt="image" src="https://github.com/user-attachments/assets/340f0130-d7aa-425d-b804-1f107bf7e5e6" />

* **02 Apache accesible desde Windows por IP:**
  
<img width="940" height="548" alt="image" src="https://github.com/user-attachments/assets/34177423-d800-462d-99b3-ad7c8c7cf0f5" />

* **03 Respaldos, Firewall HTTP, SELinux y `flushdns`:**
  
<img width="940" height="1081" alt="image" src="https://github.com/user-attachments/assets/1a6fe375-a778-4e95-92fe-8495fcdc51bd" />

  
<img width="940" height="644" alt="image" src="https://github.com/user-attachments/assets/e826925b-5f84-4503-9e5f-2f23a1460fac" />

* **04 Página de Apache accesible por dominio (`http://jyanza.lab/`):**
  
<img width="940" height="535" alt="image" src="https://github.com/user-attachments/assets/4301db2b-9b48-426c-b853-18df58904e85" />


### Troubleshooting (Incidente y Solución)
* **Incidente:** Al ejecutar `curl -I http://jyanza.lab` directamente desde la terminal del servidor CentOS, el comando devolvió `curl: (6) Could not resolve host: web.jyanza.lab`, ya que NetworkManager seguía usando el DNS del router externo en `/etc/resolv.conf` en lugar del servidor BIND local.
* **Solución:** Se verificó la resolución apuntando al servidor local (`127.0.0.1` / `192.168.18.226`) y se actualizó la configuración DNS de la interfaz `enp0s3` para que el propio servidor consulte primero a `127.0.0.1`, resolviendo `web.jyanza.lab` correctamente.
