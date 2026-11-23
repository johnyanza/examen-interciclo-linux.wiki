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
* **Evidencias de identificación y conectividad (10 paquetes ICMP a Internet):**
  * **01 Identificación del servidor:**

<img width="940" height="735" alt="image" src="https://github.com/user-attachments/assets/71a62782-1174-4189-a365-7a97a0fa166d" />
  * **02 Prueba de ping hacia Internet (8.8.8.8 — 10 paquetes):**

<img width="940" height="458" alt="image" src="https://github.com/user-attachments/assets/f9060f6c-eafe-42ad-b8e9-0f426aa590eb" />
  * **03 Prueba de ping hacia DNS externo (google.com — 10 paquetes):**

<img width="940" height="679" alt="image" src="https://github.com/user-attachments/assets/c6ba7791-9544-4a84-a47b-8ffd4fefe0c1" />

  * **04 Verificación de SELinux en modo Enforcing:**

<img width="525" height="113" alt="image" src="https://github.com/user-attachments/assets/7f11d5cf-821a-4259-adb8-cbf84726d325" />

  * **05 Verificación de Firewall activo:**

<img width="940" height="408" alt="image" src="https://github.com/user-attachments/assets/e2a45a63-d90d-4041-88c8-077704807e5d" />

  * **06 Reglas iniciales de Firewall:**

<img width="940" height="460" alt="image" src="https://github.com/user-attachments/assets/584232cf-3d00-41b2-9257-f7d1557ed2a1" />
* **07 Carpeta de respaldos `/root/backups_interciclo`

<img width="844" height="183" alt="image" src="https://github.com/user-attachments/assets/f5c8277c-cebe-4f9a-acf1-f8e5d7bd59ce" />
* **08 Hostname e IP final:**
 
<img width="940" height="494" alt="image" src="https://github.com/user-attachments/assets/32d75734-589e-4a1d-b5cf-fa57886fbc64" />


* **Troubleshooting (Incidente y Solución):**
  * **Incidente:** El usuario estándar `jyanza` no tenía permisos de escritura ni lectura directa sobre `/root/backups_interciclo` al intentar listar o copiar configuraciones sin elevación de privilegios (`Permission denied`).
  * **Solución:** Se mantuvo el permiso estricto `chmod 700` por seguridad para proteger copias de archivos críticos del sistema y se ejecutaron todas las operaciones de respaldo anteponiendo `sudo`.
