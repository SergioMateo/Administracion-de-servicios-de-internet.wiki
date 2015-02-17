#### SMTP, POP o IMAP  

El estándar **SMTP** son las siglas de Simple Mail Transfer Protocol (Protocolo Simple de Transferencia de Correo).  
Es el protocolo de envio y recepción de mensajes, seria como el cartero o el transportista de mensajeria que lleva los mensajes de un sitio para otro.  El protocolo **SMTP** no tiene forma de verificar si el remitente de un email es realmente quien dice ser. A partir de los años 1990 la incapacidad de verificación del remitente comenzó a ser un problema importante y lo que ha permitido el continuo incremento del SPAM y otros usos malintencionados del email, como la transferencia de virus o el email spoofing (suplantación de identidad). Por ejemplo, un programa puede buscar en el buzón de email y enviar un virus como archivo adjunto a toda la lista de contactos de una persona en nombre de esa persona en la que los receptores confían. Se han realizado avances para mejorar la seguridad del estándar **SMTP** pero está aún muy lejos de ser verdaderamente seguro.    
**POP** es el acrónimo de Post Office Protocol (Protocolo de Oficina Postal). **POP3** en su versión más moderna.  
**IMAP** (Internet Message Access Protocol) es otro protocolo de almacenamiento más moderno que **POP3** y con más posibilidades.  
![smtp](http://grabilla.com/05211-48157062-95dc-4162-bf7f-709e9df93a97.jpg)  
Estos dos últimos protocolos son los encargados del almacenamiento de los mensajes, serian algo así como los buzones o los apartados de correo que almacenan los mensajes hasta que el cliente los reclame.  
El protocolo IMAP es más moderno y ofrece más posibilidades que POP3. Por ejemplo, permite administrar varias bandejas de entrada, varios accesos a la vez o múltiples criterios de organización y previsualizar los mensajes sin necesidad de descargarlos.  

#### Que servidor instalar:
Evidentemente vamos a pasar de instalar Microsoft Exchange. Exim nos permitiría el envio de correo, pero solo de forma local, aunque se puede configurar junto con una cuenta externa para usarlo de forma local y enviar correos al exterior. Por tanto, descartado. Sendmail es un MTA de otra epoca en la que en internet se conocia todo el mundo y no habia necesidad de progamar con una alta seguridad, descartado también. Con las opciones que nos habian dado, tan solo tenemos dos posibilidades.   

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{font-family:Arial, sans-serif;font-size:14px;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg th{font-family:Arial, sans-serif;font-size:14px;font-weight:normal;padding:10px 5px;border-style:solid;border-width:1px;overflow:hidden;word-break:normal;}
.tg .tg-s6z2{text-align:center}
.tg .tg-hgcj{font-weight:bold;text-align:center}
</style>
<table class="tg">
  <tr>
    <th class="tg-s6z2">MTA</th>
    <th class="tg-hgcj">DESARROLLO</th>
    <th class="tg-hgcj">SEGURIDAD</th>
    <th class="tg-hgcj">CARACTERÍSTICAS</th>
    <th class="tg-hgcj">RENDIMIENTO</th>
    <th class="tg-hgcj">COMP. SENDMAIL</th>
    <th class="tg-hgcj">MODULAR</th>
  </tr>
  <tr>
    <td class="tg-hgcj">qmil</td>
    <td class="tg-s6z2">normal</td>
    <td class="tg-s6z2">alta</td>
    <td class="tg-s6z2">altas</td>
    <td class="tg-s6z2">alto</td>
    <td class="tg-s6z2">complementos</td>
    <td class="tg-s6z2">sí</td>
  </tr>
  <tr>
    <td class="tg-hgcj">sendmail</td>
    <td class="tg-s6z2">alto</td>
    <td class="tg-s6z2">baja</td>
    <td class="tg-s6z2">altas</td>
    <td class="tg-s6z2">bajo</td>
    <td class="tg-s6z2">X</td>
    <td class="tg-s6z2">no</td>
  </tr>
  <tr>
    <td class="tg-hgcj">postfix</td>
    <td class="tg-s6z2">bajo</td>
    <td class="tg-s6z2">alta</td>
    <td class="tg-s6z2">normales</td>
    <td class="tg-s6z2">alto</td>
    <td class="tg-s6z2">sí</td>
    <td class="tg-s6z2">sí</td>
  </tr>
  <tr>
    <td class="tg-hgcj">exim</td>
    <td class="tg-s6z2">normal</td>
    <td class="tg-s6z2">baja</td>
    <td class="tg-s6z2">altas</td>
    <td class="tg-s6z2">normal</td>
    <td class="tg-s6z2">sí</td>
    <td class="tg-s6z2">no</td>
  </tr>
</table>
#### Postfix o Qmail  
Ambos son unos MTA extendidos, con una gran comunidad y con suficiente documentación disponible, pero si nos decantamos por la sencillez de configuración optaremos por **Postfix** y si prferimos sacrificar un poco de sencillez en pro de un poco más de seguridad podemos instalar **Qmail**

#### Que es un Webmail  
Webmail, correo electrónico de sitio web o correo basado en web o correo web, es un servicio que permite acceder a tu cuenta de correo electrónico a través de una página web utilizando un navegador y sin descargar los mensajes al propio ordenador.

Este servicio es muy útil, ya que puedes leer, enviar y organizar tu correo electrónico desde cualquier ordenador, desde cualquier parte del mundo, con conexión a Internet.

La privacidad de los usuarios de webmail se lleva a cabo mediante la utilización de nombres de usuario y contraseña únicos.

Los principales servidores de webmail son:

*  hotmail
*  gmail
*  yahoo  

Ventajas de webmail:  
*  Los mensajes pueden leerse, escribirse y enviarse desde cualquier lugar con un explorador y conexión a Internet.
*  Los mensajes no tienen que descargarse al ordenador.
*  Las cuentas de correo pueden crearse fácilmente, lo que permite crear cuentas para uso anónimo fácilmente.

Desventajas de webmail:  
*  El usuario tiene que estar conectado a Internet mientras lee y escribe los mensajes.
*  Los servidores de webmail comerciales normalmente ofrecen espacio limitado para el almacenamiento de los mensajes y muestran propaganda en los mensajes
*  No se pueden guardar los mensajes en el disco duro.
*  Cuando la conexión a Internet es lenta, puede ser difícil enviar los mensajes.
*  Los mensajes enviados utilizando webmail son unas veinte veces más grandes, ya que el mensaje se envuelve en código html, por lo que hace más lento su uso.

#### Instalación de qmail  
Para instalar cualquier MTA primero habremos de configurar en nuestro servidor el servicio de DNS.  

Primero actualizaremos nuestro sistema:
 
`sudo apt-get update`  

`sudo apt-get upgrade`  

Instalamos **bind9** que nos proporcionara el servicio de DNS, pero primero nos logearemos com root:  

`sudo -s`

`sudo apt-get install bind9`  

Despues de instalar bind9 vamos a editar un archivo de configuración, pero primero haremos una copia de seguridad del mismo:

`cp /etc/bind/named.conf.local /etc/bind/named.conf.local.backup`  

Una vez hecha la copia de seguridad, editamos el archivo "/etc/bind/named.conf.local":

`nano /etc/bind/named.conf.local`  

Y añadimos las siguientes lineas:  

![](http://grabilla.com/05211-1a08b434-e1d0-4c61-bdec-d0b7dd620b5b.jpg)  

Una vez hecho esto ejecutamos el comando named-checkconf y si no nos da ninguna linea de error, todo va bien:  

`named-checkconf`  

Vamos a editar otro archivo de configuración, pero primero haremos una copia de seguridad del mismo:

`cp /etc/bind/db.local /etc/bind/db.servidor3.com`  

Una vez hecha la copia de seguridad, editamos el archivo "/etc/bind/db.servidor3.com" en el debemos sustituir "localhost" por el nombre de dominio de nuestro servidor:  

`nano /etc/bind/db.servidor3.com`  

Nos debe quedar de la siguiente manera:  

![](http://grabilla.com/05211-c1dbce88-e74b-4a42-879c-91adf33008d6.jpg)  

Una vez hecho esto ejecutamos el comando "named-checkzone servidor3.com /etc/bind/db.servidor3.com si no nos da ninguna linea de error, todo va bien:  

`named-checkzone servidor3.com /etc/bind/db.servidor3.com`  

Ahora vamos a editar nuestra busqueda inversa, para ello hacemos una copia del archivo a modificar y la editamos:  

`cp /etc/bind/db.127 /etc/bind/db.192.168.1`    

`nano /etc/bind/db.192.168.1`  

Y volvemos a sustituir todas las ocurrencias de "localhost" por "servidor3.com" y quedará la de siguiente manera:    


