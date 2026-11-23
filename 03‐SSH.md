# 03 — Acceso Remoto Seguro (OpenSSH en Puerto Personalizado)

## 01 Arquitectura y Requisitos
* **Rol del servicio:** Administración remota cifrada del servidor mediante protocolo SSH sobre un puerto no estándar (`2226/TCP`) para mitigar escaneos automatizados al puerto `22`.
* **Hostname:** `srv-jyanza` (`ssh.jyanza.lab`)
* **Direccionamiento IP:** `192.168.18.226/24`
* **Puertos utilizados:** `2226/TCP` (puerto personalizado)
* **Paquetes instalados:** `openssh-server`, `openssh-clients`, `policycoreutils-python-utils`
* **Rutas de archivos y respaldos:**
  * Archivo de configuración: `/etc/ssh/sshd_config`
  * Respaldo previo: `/root/backups_interciclo/sshd_config.original`

## 02 Despliegue y Configuración
1. **Respaldo previo de `/etc/ssh/sshd_config`:**
```bash
sudo cp -a /etc/ssh/sshd_config /root/backups_interciclo/sshd_config.original
sudo ls -l /root/backups_interciclo/sshd_config.original
```

2. **Cambio de puerto en `/etc/ssh/sshd_config`:**
Se modificó la directiva `Port` en la línea 21 del archivo `/etc/ssh/sshd_config`:
```text
Port 2226
```

Verificación y reinicio del demonio `sshd`:
```bash
sudo grep -nE '^[[:space:]]*Port[[:space:]]' /etc/ssh/sshd_config
sudo sshd -t
sudo systemctl restart sshd
sudo systemctl status sshd --no-pager
sudo ss -tulpn | grep 2226
```

## 03 Aseguramiento Seguridad SELinux/Firewall
* **Etiquetado de puerto en SELinux:** Con SELinux en modo `Enforcing`, `sshd` solo tiene permiso para enlazar el tipo `ssh_port_t`. Se registró el puerto `2226/TCP` antes de reiniciar el servicio:
```bash
sudo semanage port -a -t ssh_port_t -p tcp 2226
sudo semanage port -l | grep ssh_port_t
```
* **Reglas en Firewalld:** Se habilitó el puerto `2226/TCP` y se removió el servicio predeterminado `ssh` (puerto `22`) de la zona `public`:
```bash
sudo firewall-cmd --permanent --add-port=2226/tcp
sudo firewall-cmd --permanent --remove-service=ssh
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

## 04 Pruebas de Aceptación y Troubleshooting
### Evidencias funcionales
* **01 Respaldo de `sshd_config`:**
  
<img width="940" height="123" alt="image" src="https://github.com/user-attachments/assets/e3580b02-acd3-41b0-954e-1e01ffea241f" />

* **02 Registro de puerto `2226` en SELinux:**
  
<img width="940" height="90" alt="image" src="https://github.com/user-attachments/assets/a48c6c23-88cc-4100-9b7c-b9e382dbceab" />

* **03 Reglas de Firewall para SSH (`2226/tcp`):**
  
<img width="940" height="492" alt="image" src="https://github.com/user-attachments/assets/2d93e4a6-7c68-4155-ad80-42bd56ea3717" />

* **04 Configuración de puerto en `/etc/ssh/sshd_config`:**
  
<img width="940" height="110" alt="image" src="https://github.com/user-attachments/assets/d868dc46-35a4-4c75-9e52-9c0cf4b18310" />

* **05 Estado del servicio `sshd` y puerto en escucha (`ss -tulpn`):**
  
<img width="940" height="765" alt="image" src="https://github.com/user-attachments/assets/0d0593e4-311c-4032-9fa8-bff0031c413f" />

* **06 Conexión SSH exitosa desde Windows por dominio (`ssh -p 2226 jyanza@ssh.jyanza.lab`):**
  
<img width="940" height="402" alt="image" src="https://github.com/user-attachments/assets/75a6d9e1-4e66-4c7f-ab3a-3f61dfb91ee7" />

  
<img width="940" height="527" alt="image" src="https://github.com/user-attachments/assets/30527566-0d08-45fe-9afb-f7cbe3b8dffd" />

* **07 Estado final del Firewall:**
  
<img width="940" height="504" alt="image" src="https://github.com/user-attachments/assets/321563a9-92e6-4ae6-a67d-4a8fcdec9998" />


### Troubleshooting (Incidente y Solución)
* **Incidente:** Si se cambia `Port 2226` en `/etc/ssh/sshd_config` y se reinicia `sshd` sin actualizar la política de SELinux, el servicio falla al iniciar con error `Bind to port 2226 on 0.0.0.0 failed: Permission denied`.
* **Solución:** Se utilizó `semanage port -a -t ssh_port_t -p tcp 2226` para autorizar el nuevo puerto dentro del contexto de SELinux sin desactivar la protección, y posteriormente se validó la escucha con `ss -tulpn | grep 2226` y la conexión remota desde Windows con `ssh -p 2226 jyanza@ssh.jyanza.lab`.
