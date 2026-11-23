# 00 — Entorno Base, Identificación del Nodo y Respaldos

## 01 Arquitectura y Requisitos
* **Rol del componente:** Configuración base del servidor Linux virtualizado en VirtualBox, validación de conectividad externa y preparación de directorio seguro de respaldos.
* **Hostname:** `srv-jyanza`
* **Usuario administrador:** `jyanza`
* **Direccionamiento IP:** `192.168.18.226/24` en interfaz `enp0s3`
* **Puertos utilizados:** Ningún puerto adicional abierto en esta fase (servicios por defecto: `ssh`, `cockpit`, `dhcpv6-client`).
* **Paquetes base:** `systemd`, `iproute`, `policycoreutils`, `firewalld`.
* **Rutas de archivos y respaldos:**
  * Archivo de versión del SO: `/etc/centos-release`
  * Directorio centralizado de respaldos: `/root/backups_interciclo/` (permisos `700`, propietario `root:root`)

## 02 Despliegue y Configuración
Comandos ejecutados para identificar el sistema, verificar la red y crear la carpeta segura de respaldos:

```bash
# Identificación del sistema operativo, usuario y hostname
cat /etc/centos-release
whoami
hostnamectl

# Verificación de interfaz y dirección IP
ip -br addr

# Creación y aseguramiento del directorio de respaldos
sudo mkdir -p /root/backups_interciclo
sudo chmod 700 /root/backups_interciclo
sudo ls -ld /root/backups_interciclo
```

## 03 Aseguramiento Seguridad SELinux/Firewall
Se mantuvo activo el control de acceso obligatorio (SELinux) en modo `Enforcing` y el cortafuegos `firewalld` en la zona `public`:

```bash
# Verificación de estado de SELinux
getenforce

# Verificación de servicio firewalld y reglas iniciales
sudo systemctl status firewalld
sudo firewall-cmd --list-all
```

* **Política aplicada:** Acceso restringido únicamente a los servicios administrativos base (`cockpit`, `dhcpv6-client`, `ssh`) sobre la interfaz `enp0s3`.

## 04 Pruebas de Aceptación y Troubleshooting
### Evidencias funcionales
* **01 Identificación del servidor:**
  ![01_identificacion_servidor.png][image1]
* **02 Prueba de ping hacia Internet (8.8.8.8 - 10 paquetes):**
  ![02_ping_internet.png][image2]
* **03 Prueba de ping hacia DNS externo (google.com - 10 paquetes):**
  ![03_ping_google_dns.png][image3]
* **04 Verificación de SELinux en modo Enforcing:**
  ![04_selinux_enforcing.png][image4]
* **05 Verificación de Firewall activo:**
  ![05_firewall_activo.png][image5]
* **06 Reglas iniciales de Firewall:**
  ![06_firewall_reglas_iniciales.png][image6]
* **07 Carpeta de respaldos `/root/backups_interciclo`:**
  ![07_carpeta_backups.png][image7]
* **08 Hostname e IP final:**
  ![08_hostname_ip_final.png][image8]

### Troubleshooting (Incidente y Solución)
* **Incidente:** El usuario estándar `jyanza` no tenía permisos de escritura ni lectura directa sobre `/root/backups_interciclo` al intentar listar o copiar configuraciones sin elevación de privilegios (`Permission denied`).
* **Solución:** Se mantuvo el permiso estricto `chmod 700` por seguridad para proteger copias de archivos críticos del sistema y se ejecutaron todas las operaciones de respaldo anteponiendo `sudo`.
