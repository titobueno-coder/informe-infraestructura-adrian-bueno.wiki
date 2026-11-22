# 5. Conclusiones y Referencias Bibliográficas

## 5.1 Conclusiones

Durante el desarrollo de esta práctica se logró configurar y comprobar diferentes servicios de red en CentOS Stream 10, aplicando comandos de administración y herramientas propias de Linux.

Se configuró el servicio DNS mediante BIND, utilizando el dominio `bueno.lab` y comprobando la resolución de los registros configurados con herramientas como `dig`.

También se instaló y configuró el servidor web Apache, verificando su funcionamiento mediante solicitudes HTTP y el acceso al sitio web desde el navegador.

En cuanto a la administración remota, se configuró el servicio SSH en el puerto personalizado 2222 y se comprobó una conexión exitosa desde Windows utilizando el dominio `ssh.bueno.lab`.

Finalmente, se verificaron las medidas de seguridad mediante SELinux en modo Enforcing y las reglas del cortafuegos firewalld, permitiendo los servicios y puertos necesarios para el funcionamiento del servidor.

En conclusión, esta práctica permitió fortalecer los conocimientos sobre administración de servidores Linux, configuración de servicios de red, conectividad y seguridad informática.

## 5.2 Referencias bibliográficas

Las siguientes fuentes corresponden a documentación oficial utilizada como apoyo para comprender y configurar los servicios de esta práctica.

1. **Internet Systems Consortium (ISC).** (s. f.). *BIND 9 Administrator Reference Manual*.  
   https://bind9.readthedocs.io/en/stable/

2. **Apache Software Foundation.** (s. f.). *Apache HTTP Server Version 2.4 Documentation*.  
   https://httpd.apache.org/docs/2.4/

3. **Red Hat.** (s. f.). *Securing networks – Using OpenSSH*.  
   https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/securing_networks/using-secure-communications-between-two-systems-with-openssh

4. **Red Hat.** (s. f.). *Using SELinux*.  
   https://docs.redhat.com/en/documentation/red_hat_enterprise_linux/9/html/using_selinux/

5. **firewalld Project.** (s. f.). *How to open a port or service*.  
   https://firewalld.org/documentation/howto/open-a-port-or-service

## 5.3 Evidencias finales

La configuración y las pruebas realizadas durante la práctica se encuentran documentadas en las páginas anteriores de este Wiki, junto con sus respectivas evidencias de funcionamiento.

