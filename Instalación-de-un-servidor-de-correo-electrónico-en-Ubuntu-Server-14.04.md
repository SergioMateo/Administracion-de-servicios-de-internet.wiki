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
#### POSTFIX O QMAIL  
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