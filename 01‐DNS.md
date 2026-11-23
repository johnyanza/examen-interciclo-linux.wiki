# 01 — Servidor DNS (BIND / named)

## 01 Arquitectura y Requisitos
* **Rol del servicio:** Resolución autoritativa de nombres de dominio internos para la zona directa `jyanza.lab`, permitiendo el acceso por nombre a los servicios Web y SSH.
* **Hostname:** `srv-jyanza` (`ns1.jyanza.lab`)
* **Direccionamiento IP:** `192.168.18.226/24`
* **Puertos utilizados:** `53/TCP` y `53/UDP` (servicio `dns`)
* **Paquetes instalados:** `bind-9.18.33-31.el10.x86_64`, `bind-utils-9.18.33-31.el10.x86_64`
* **Rutas de archivos y respaldos:**
  * Configuración principal: `/etc/named.conf`
  * Archivo de zona directa: `/var/named/jyanza.lab.zone`
  * Respaldo previo: `/root/backups_interciclo/named.conf.original`

## 02 Despliegue y Configuración
1. **Respaldo previo y declaración de zona en `/etc/named.conf`:**
```bash
named -v
rpm -q bind bind-utils
sudo cp -a /etc/named.conf /root/backups_interciclo/named.conf.original
```

Bloque agregado al final de `/etc/named.conf`:
```text
zone "jyanza.lab" IN {
    type master;
    file "jyanza.lab.zone";
    allow-update { none; };
};
```

2. **Creación del archivo de zona `/var/named/jyanza.lab.zone`:**
```text
\$TTL 86400
@   IN  SOA     ns1.jyanza.lab. admin.jyanza.lab. (
                2026112101
                3600
                1800
                604800
                86400 )

@   IN  NS      ns1.jyanza.lab.

ns1 IN  A       192.168.18.226
web IN  A       192.168.18.226
ssh IN  A       192.168.18.226
srv IN  A       192.168.18.226
```

3. **Permisos, validación de sintaxis y arranque del servicio:**
```bash
sudo chown root:named /var/named/jyanza.lab.zone
sudo chmod 640 /var/named/jyanza.lab.zone
sudo named-checkzone jyanza.lab /var/named/jyanza.lab.zone
sudo named-checkconf
sudo systemctl enable --now named
sudo systemctl status named --no-pager
```

## 03 Aseguramiento Seguridad SELinux/Firewall
* **Reglas en Firewalld:** Se habilitó únicamente el servicio `dns` (puertos `53/tcp` y `53/udp`) de forma permanente.
```bash
sudo firewall-cmd --permanent --add-service=dns
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```
* **SELinux:** Se conservó el modo `Enforcing`. Al crear `/var/named/jyanza.lab.zone` directamente dentro de `/var/named/` y asignar propietario `root:named` con permisos `640`, el archivo heredó automáticamente el contexto `named_zone_t` requerido por `named`.

## 04 Pruebas de Aceptación y Troubleshooting
### Evidencias funcionales
* **01 BIND instalado y respaldo:**
  
<img width="940" height="319" alt="image" src="https://github.com/user-attachments/assets/f99f8a7d-dd02-43db-b1d1-45d36bdaaeac" />

* **02 Archivo de zona y validación:**
  
<img width="940" height="608" alt="image" src="https://github.com/user-attachments/assets/977020cb-d341-44b8-b674-48a34613b0ea" />
<img width="866" height="445" alt="image" src="https://github.com/user-attachments/assets/c98da1b7-dc03-4107-b6bf-dd992a9e4570" />

* **03 Reglas de Firewall para DNS:**
  
<img width="940" height="565" alt="image" src="https://github.com/user-attachments/assets/6f3e4051-4700-458f-b993-3123533353e3" />
* **04 Estado del servicio `named` y SELinux:**
  
<img width="940" height="454" alt="image" src="https://github.com/user-attachments/assets/d0dba141-bfdd-45bd-a453-00c43efa7f37" />

* **05 Pruebas locales con `dig` (`127.0.0.1`):**
  
<img width="940" height="1088" alt="image" src="https://github.com/user-attachments/assets/3429b099-ea5b-4264-b1cd-1655f7681207" />
  
<img width="940" height="906" alt="image" src="https://github.com/user-attachments/assets/63710340-633c-47b5-87cb-c25d6f9ba242" />

* **06 Pruebas de resolución apuntando a la IP del servidor (`192.168.18.226`):**
  
<img width="940" height="615" alt="image" src="https://github.com/user-attachments/assets/8b3dbf4e-fd94-4a8c-86bb-337bbfdd6a61" />

<img width="940" height="690" alt="image" src="https://github.com/user-attachments/assets/8b54b514-15af-48d5-b38f-4bd4b0979bdc" />

* **07 Prueba de resolución desde cliente Windows (`nslookup`):**
  
<img width="877" height="1152" alt="image" src="https://github.com/user-attachments/assets/95a6d328-626e-4c80-8a5a-3aadd04a057f" />

### Troubleshooting (Incidente y Solución)
* **Incidente:** Al ejecutar `nslookup web.jyanza.lab` desde la máquina cliente Windows sin especificar el servidor DNS, el cliente consultaba al router de la red y no resolvía el dominio interno `jyanza.lab`. Además, en los registros de `named` aparecían avisos de resolución externa (`network unreachable resolving` en IPv6).
* **Solución:** Se apuntó el adaptador de red del cliente Windows hacia `192.168.18.226` como servidor DNS preferido y se ejecutó `ipconfig /flushdns`, logrando resolución autoritativa inmediata para `web.jyanza.lab` y `ssh.jyanza.lab`.
