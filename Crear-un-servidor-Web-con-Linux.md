Con Ubuntu Server 14.04 instalado en nuestra máquina virtual, vamos a instalar un servidor LAMP, sobre Linux, Apache + MySQL + php.  

Tenemos dos opciones, podemos optar por la instalación manual con `apt-get install`, en la que habremos de instalar por separado apache2, mysql y php5 o podemos usar la herramienta Tasksel que nos instalará los tres paquetes como un todo y hara unas configuraciones que nosotros deberiamos hacer manualmente. Por tanto vamos a optar por utilizar "Tasksel".  

Lo primero es actualizar nuestro sistema:  

`sudo apt-get update`  
`sudo apt-get upgrade`  

Ejecutamos la herramienta Tasksel:  

`sudo tasksel`  

Se nos abrira una ventanaa donde seleccionaremos los paquetes que vamos a instalar, en este caso LAMP Server y pulsamos "continuar".  
La herramienta descargará los paquetes necesarios, los instalará y hará las configuraciones necesarias.  
Durante la instalación, tan solo habremos de introducir la contraseña deseada para mysql y confirmarla.  

Una vez finalizada la instalación de LAMP, instalaremos phpmyadmin:  

`sudo apt-get install phpmyadmin`  

Cuando nos lo solicite le indicaremos que vamos a utilizar Apache como servidor web y le indicaremos después que utilize "dbconfig-common" para configurar la base de datos de phpmyadmin.  

Con el servidor web instalado vamos a poner una IP estática a nuestro servidor.  

Editamos el archivo /etc/network/interfaces:  

`sudo nano /etc/network/interfaces`  

En este archivo debemos comentar la linea de:  

`# iface eth0 inet dhcp`  

Y añadir las siguientes:  

`iface eth0 inet static`  
`address 192.168.1.240` La IP que tu quieras para tu servidor.  
`netmask 255.255.255.0`  
`gateway 192.168.1.1`  
`dns-nameservers 8.8.8.8` Vamos a utilizar los de Google.  

Ahora debemos reiniciar la maquina virtual con el adaptador dde red en modo puente.  

Ejecutamos `ifconfig` y podemos ver como ahora tenemos la IP que le habiamos asignado a nuestro servidor.  

Editamos el archivo /etc/resolv.conf y tiene que quedar así:  

`nameserver 8.8.8.8`  
`nameserver 8.8.4.4`  

Ahora vamos a instalar el paquete "openssh server" que nos permitirá conectarnos de forma remota a nuestro servidor.  

`sudo apt-get install openssh-server`  

Con una aplicación como "PUTTY" podemos probar que la instalación se ha realizado correctamente.  

Para intalar el servicio de FTP, debemos instalar el paquete "vsftpd":  

`sudo apt-get install vsftpd`  

Finalizada la instalación editaremos el archivo /etc/vsftpd.conf:  

`sudo nano /etc/vsftpd.conf`  

Nos debemos asegurar que las siguientes opciones esten omo las siguientes:  

`anonymous_enable=NO`  
`local_enable=YES`    
`write_enable=YES`   
`local_umask=022`  
`chroot_local_user=YES`  

 Con un cliente FTP como Filezilla podemos conectarnos a nuestro servidor y ver que todo funciona correctamente.

Para instalar una web, vamos a instalar Wordpress. Despues de descargarlo de su [web oficial](https://es.wordpress.org/wordpress-4.1-es_ES.zip)  
Una vez descargado y descomprimido, con un editor de texto plano, editamos el archivo `wp-config-sample.php`. Introduciremos los datos de identificación de la base de datos para wordpress que debemos de haber creado con "phpmyadmin". Finalmente guardamos el archivo com `wp-config.php`.
Una vez hecho esto, con Filezilla seleccionamos la carpeta wordpress y la subimos al servidor a la ubicación /var/www/html.  

Tan solo nos restará terminar la instalación rellenando uno pocos campos de datos.













