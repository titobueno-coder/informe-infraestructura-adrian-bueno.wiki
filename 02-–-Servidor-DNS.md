# 2. Configuración y Validación del Servidor DNS (BIND)

## 2.1 Parámetros globales de configuración

Se inspecciona el archivo principal de configuración de BIND:

```bash
sudo cat /etc/named.conf
```
<img width="612" height="650" alt="Captura de pantalla 2026-11-21 174637" src="https://github.com/user-attachments/assets/a7ec3c93-054d-4df7-8a52-6b98298d3d4a" />

Se comprueban las directivas para escuchar peticiones DNS por el puerto 53 y permitir consultas.

## 2.2 Archivo de zona directa

Se revisa el archivo de configuración de la zona:

```bash
sudo cat /var/named/bueno.lab.zone
```
<img width="675" height="305" alt="Captura de pantalla 2026-11-21 174721" src="https://github.com/user-attachments/assets/a1d3e4a2-4e15-42c4-86eb-8f3cd450f0b4" />

La zona `bueno.lab` contiene los registros SOA, NS y A. Los registros `@`, `ns1`, `web` y `ssh` apuntan a la dirección IP `10.0.2.15`.

El número de serie configurado es `2026112001`.

## 2.3 Validación de sintaxis

Se comprueba que los archivos de configuración no tengan errores:

```bash
sudo named-checkconf
sudo named-checkzone bueno.lab /var/named/bueno.lab.zone
```
<img width="562" height="95" alt="Captura de pantalla 2026-11-21 174746" src="https://github.com/user-attachments/assets/cc094940-2792-4d1b-8ec1-0bcf1800c20f" />

La validación de la zona confirma el resultado `OK`.

## 2.4 Estado operativo del servicio DNS

Se consulta el estado del servicio BIND:

```bash
sudo systemctl status named
```
<img width="693" height="480" alt="Captura de pantalla 2026-11-21 174833" src="https://github.com/user-attachments/assets/9d51dcef-e5e0-4ed3-9af8-98e9d4baa5fd" />

Se verifica que el servicio `named.service` esté habilitado (`enabled`) y en ejecución (`active (running)`).

## 2.5 Pruebas de resolución de nombres

Se realizan consultas DNS al servidor local mediante:

```bash
dig @127.0.0.1 bueno.lab
dig @127.0.0.1 web.bueno.lab
dig @127.0.0.1 ssh.bueno.lab
```
<img width="685" height="651" alt="Captura de pantalla 2026-11-21 174856" src="https://github.com/user-attachments/assets/a126c32e-750d-48ea-95c8-3f77e1188402" />

Las consultas devuelven el estado `NOERROR` y resuelven los nombres hacia la dirección IP `10.0.2.15`.