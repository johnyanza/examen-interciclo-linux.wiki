# 00 - Entorno Base

## 01. Arquitectura y requisitos

- Sistema operativo: CentOS Stream 10.
- Tipo de entorno: Máquina virtual en VirtualBox.
- Nombre del servidor: srv-jyanza.
- Usuario administrador: jyanza.
- Dirección IP del servidor: 192.168.18.226.
- Interfaz de red: enp0s3.

## 02. Despliegue y configuración

Se preparó el servidor CentOS Stream 10 para implementar los servicios DNS, HTTPD y SSH.

Se configuró el nombre del equipo y la conectividad de red para permitir el acceso desde el equipo cliente Windows.

## 03. SELinux y Firewall

- SELinux: Enforcing.
- Firewall: firewalld activo.
- Servicios habilitados: DNS y HTTP.
- Puerto SSH personalizado: 2226/tcp.

## 04. Pruebas de aceptación y solución de problemas

Se verificó la conectividad entre el servidor y el equipo cliente.

Se realizaron pruebas de comunicación mediante ping y se comprobó la resolución de nombres DNS desde Windows.

**Resultado:** entorno base preparado para la implementación de los servicios del examen.