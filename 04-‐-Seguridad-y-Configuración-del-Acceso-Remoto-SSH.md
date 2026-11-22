# 4. Aseguramiento de SSH, SELinux y Cortafuegos

## 4.1 Cambio de puerto de escucha en OpenSSH

Como medida de seguridad para el acceso remoto, se verifica que SSH utiliza el puerto personalizado 2222.

Comando utilizado:

```bash
sudo grep -n '^Port' /etc/ssh/sshd_config
```
<img width="631" height="43" alt="Captura de pantalla 2026-11-21 175624" src="https://github.com/user-attachments/assets/43477778-3773-4623-8423-216fd88ef7ba" />


El resultado confirma que la directiva `Port 2222` está configurada y activa en la línea 21 del archivo de configuración.

## 4.2 Validación de sintaxis y estado del servicio SSH

Se comprueba que la configuración no tenga errores y que el servicio esté funcionando correctamente.

Comandos utilizados:

```bash
sudo sshd -t
sudo systemctl status sshd
```
<img width="690" height="441" alt="Captura de pantalla 2026-11-21 175931" src="https://github.com/user-attachments/assets/4e40fee4-f7dc-4ad4-8fd7-3397b861ef86" />

La validación confirma que no existen errores de sintaxis y que el servicio SSH se encuentra activo, escuchando en el puerto 2222.

## 4.3 Verificación de conexiones en el puerto 2222

Se revisan los sockets TCP que están escuchando en el puerto personalizado.

Comando utilizado:

```bash
sudo ss -tlnp | grep 2222
```
<img width="815" height="116" alt="Captura de pantalla 2026-11-21 180001" src="https://github.com/user-attachments/assets/eae0db52-9d6a-4be0-8e22-5173e812500c" />

El resultado confirma que el proceso `sshd` mantiene abierto el puerto 2222 para conexiones IPv4 e IPv6.

## 4.4 Configuración de seguridad SELinux

Se verifica el modo de funcionamiento de SELinux y la asignación del puerto SSH.

Comandos utilizados:

```bash
getenforce
sudo semanage port -l | grep ssh
```
<img width="673" height="100" alt="Captura de pantalla 2026-11-21 180034" src="https://github.com/user-attachments/assets/b3d921a4-9a19-43eb-9906-b341d116ed48" />

El resultado indica que SELinux trabaja en modo `Enforcing` y que el puerto TCP 2222 está asociado al tipo `ssh_port_t`.

## 4.5 Configuración de reglas del cortafuegos firewalld

Se revisan las reglas de la zona activa `public` para comprobar los servicios y puertos permitidos.

Comando utilizado:

```bash
sudo firewall-cmd --list-all
```
<img width="660" height="357" alt="Captura de pantalla 2026-11-21 180104" src="https://github.com/user-attachments/assets/9789be64-c096-4a54-9cac-77af07728d4a" />

Se confirma que la interfaz `enp0s3` tiene habilitados los servicios DNS, FTP, HTTP, NTP y SSH. También se encuentra permitido el puerto personalizado `2222/tcp` y el rango pasivo `40000-40100/tcp`.

## 4.6 Prueba de acceso remoto SSH desde Windows

Finalmente, se realiza una conexión desde PowerShell de Windows hacia el servidor CentOS Stream 10.

Comando utilizado:

```bash
ssh -p 2222 estudiantes@ssh.bueno.lab
```
<img width="1371" height="280" alt="Captura de pantalla 2026-11-21 180241" src="https://github.com/user-attachments/assets/eb902a6b-aa7b-476b-8741-a68721abb7a0" />

La conexión se establece correctamente mediante el dominio `ssh.bueno.lab`, autenticando al usuario `estudiantes` en el servidor `srv-bueno`.

Esta prueba confirma que el acceso remoto SSH funciona utilizando el puerto personalizado 2222.