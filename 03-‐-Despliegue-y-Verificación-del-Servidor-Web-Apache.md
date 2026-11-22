# 3. Despliegue y Verificación del Servidor Web (Apache HTTP)

## 3.1 Estado operativo del servicio Apache

Se comprueba el estado del servidor web Apache mediante el siguiente comando:

```bash
sudo systemctl status httpd
```
<img width="693" height="467" alt="Captura de pantalla 2026-11-21 174931" src="https://github.com/user-attachments/assets/e2b2aa44-4843-4d04-bed4-9dbf2a7a9756" />

El resultado confirma que el servicio `httpd.service` se encuentra habilitado (`enabled`) y activo (`active (running)`), atendiendo solicitudes HTTP por el puerto 80.

## 3.2 Verificación de cabeceras HTTP locales

Se ejecuta el siguiente comando para comprobar la respuesta del servidor web:

```bash
curl -I http://localhost
```
<img width="677" height="220" alt="Captura de pantalla 2026-11-21 175002" src="https://github.com/user-attachments/assets/ffbefb73-e1a2-4ec5-8819-a410289e74c9" />

La respuesta obtenida es `HTTP/1.1 200 OK`, lo que confirma que Apache está atendiendo correctamente las solicitudes locales.

## 3.3 Verificación del dominio web

Se comprueba el funcionamiento del dominio `web.bueno.lab` mediante:

```bash
curl -I --resolve web.bueno.lab:80:127.0.0.1 http://web.bueno.lab
```
<img width="697" height="233" alt="Captura de pantalla 2026-11-21 175019" src="https://github.com/user-attachments/assets/2e030b09-dfc9-41dc-85d4-b990bc0a2f77" />

El servidor responde con `HTTP/1.1 200 OK`, confirmando el funcionamiento del acceso web mediante el dominio configurado.

## 3.4 Estructura del documento web (index.html)

Se inspecciona el archivo principal del sitio web:

```bash
sudo cat /var/www/html/index.html
```
<img width="701" height="680" alt="Captura de pantalla 2026-11-21 175104" src="https://github.com/user-attachments/assets/c5475915-ac73-46ee-9359-90a8b8cbf56c" />

El archivo contiene una página HTML5 personalizada con el título `CentOS Stream 10 | Adrian Bueno` y estilos CSS incorporados.

## 3.5 Verificación de recursos estáticos (imágenes)

Se comprueba la existencia y disponibilidad del logotipo del sitio web:

```bash
ls -l /var/www/html/imagenes/logo.png
curl -I http://localhost/imagenes/logo.png
```
<img width="687" height="283" alt="Captura de pantalla 2026-11-21 175327" src="https://github.com/user-attachments/assets/0277a6c3-2431-4ff4-940d-e27204c5aa4e" />

La respuesta HTTP confirma que el recurso gráfico está disponible y puede ser solicitado por el navegador.

## 3.6 Visualización del sitio web en el navegador

Finalmente, se accede a la siguiente dirección:

```text
http://localhost
```
<img width="902" height="620" alt="Captura de pantalla 2026-11-21 175405" src="https://github.com/user-attachments/assets/0d64c45f-b462-4732-8f53-e64ddb0873e1" />

Se verifica la visualización del logotipo institucional, la identificación del autor y el encabezado de bienvenida a CentOS Stream 10.