# 1. Identificación del Sistema, Conectividad y Respaldos

## 1.1 Verificación del nombre de host y usuario activo

Se comprueba la identidad del servidor mediante los siguientes comandos:

```bash
hostname
whoami
```
<img width="608" height="252" alt="Captura de pantalla 2026-11-21 174250" src="https://github.com/user-attachments/assets/7ddfaf15-f6ee-4d84-b1c1-153ec7a51b4f" />

El resultado confirma que el nombre del servidor es `srv-bueno` y el usuario activo es `estudiantes`.

## 1.2 Configuración de interfaces de red

Para inspeccionar las interfaces de red y sus direcciones IP se utiliza:

```bash
ip addr
```
<img width="610" height="431" alt="Captura de pantalla 2026-11-21 174459" src="https://github.com/user-attachments/assets/be3a70d3-5aab-4266-b853-fc71db9d571f" />

La interfaz principal `enp0s3` se encuentra operativa y tiene asignada la dirección IPv4 `10.0.2.15/24`.

## 1.3 Prueba de conectividad externa

Se comprueba la conectividad hacia Internet mediante diez paquetes ICMP:

```bash
ping -c 10 8.8.8.8
```
<img width="595" height="258" alt="Captura de pantalla 2026-11-21 174524" src="https://github.com/user-attachments/assets/881e92ef-e543-4a44-8d28-e51ec0fdd9f9" />

La prueba permite verificar la comunicación con el servidor DNS público de Google.

## 1.4 Verificación de copias de seguridad

Se revisa el directorio donde se almacenaron los respaldos de configuración:

```bash
sudo ls -lh /root/backups_interciclo/
```
<img width="618" height="112" alt="Captura de pantalla 2026-11-21 174559" src="https://github.com/user-attachments/assets/4ba6d9a5-fd80-460b-9953-dd805f6faff9" />

Se comprueba la existencia de los archivos:

- `named.conf.original`
- `sshd_config.original`


Estos respaldos permiten conservar las configuraciones originales de DNS y SSH.