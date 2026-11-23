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
  *(Arrastrar aquí image29.png)*
  *(Arrastrar aquí image10.png)*
* **03 Reglas de Firewall para DNS:**
  *(Arrastrar aquí image11.png)*
* **04 Estado del servicio `named` y SELinux:**
  *(Arrastrar aquí image30.png)*
* **05 Pruebas locales con `dig` (`127.0.0.1`):**
  *(Arrastrar aquí image12.png)*
  *(Arrastrar aquí image13.png)*
* **06 Pruebas de resolución apuntando a la IP del servidor (`192.168.18.226`):**
  *(Arrastrar aquí image14.png)*
  *(Arrastrar aquí image15.png)*
* **07 Prueba de resolución desde cliente Windows (`nslookup`):**
  *(Arrastrar aquí image16.png)*

### Troubleshooting (Incidente y Solución)
* **Incidente:** Al ejecutar `nslookup web.jyanza.lab` desde la máquina cliente Windows sin especificar el servidor DNS, el cliente consultaba al router de la red y no resolvía el dominio interno `jyanza.lab`. Además, en los registros de `named` aparecían avisos de resolución externa (`network unreachable resolving` en IPv6).
* **Solución:** Se apuntó el adaptador de red del cliente Windows hacia `192.168.18.226` como servidor DNS preferido y se ejecutó `ipconfig /flushdns`, logrando resolución autoritativa inmediata para `web.jyanza.lab` y `ssh.jyanza.lab`.
