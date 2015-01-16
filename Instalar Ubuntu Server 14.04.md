####Instalación de Ubuntu Server sobre una máquina virtual  

Vamos a instalar [Ubuntu Server 14.04](http://www.ubuntu.com/download/server) sobre una máquina virtual, para el ejemplo vamos a utilizar [Oracle VM VirtualBox](https://www.virtualbox.org/wiki/Downloads) como máquina virtual.  
Una vez instalado VirtualBox, lo iniciamos y nos mostrará la siguiente ventana:  
<br /><br />
![Ventana inicio de VirtualBox](http://grabilla.com/0510e-5e1203f8-8246-4f02-ace3-42622b86fa05.jpg)  
Pulsamos en **Nueva** para crear una nueva máquina virtual.  
<br /><br />
![VirtualBox Nombre de la máquina](http://grabilla.com/0510f-6ff9a8f7-b075-4c8b-b10f-0de48a268b2e.jpg)  
A continuación le damos un nombre a nuestra nueva máquina.  
<br /><br />
![VirtualBox Asignación de memoria RAM](http://grabilla.com/0510e-e113e22b-8f5d-4d5a-b4a4-a840007bf231.jpg)  
Le asignamos la cantidad de memoria RAM que necesitemos.  
<br /><br />
![VirtualBox Selección de disco duro](http://grabilla.com/0510e-c1482b7e-3e6c-4b98-8454-d50eced3eea0.jpg)  
Seleccionamos la opción de crear un disco virtual ahora con la recomendación de 8Gb.  
<br /><br />
![VirtualBox Selección del tipo de diso duro](http://grabilla.com/0510e-10e65305-5725-4a00-9cf4-bf5b355f097b.jpg)  
Seleccionamos la opción marcada por defecto.  
<br /><br />
![VirtualBox Reserva de memoria](http://grabilla.com/0510e-cc08136c-6fd9-47be-8626-9704ebc8b08e.jpg)  
Seleccionamos la opción de **Reservado dinámicamente**. De este manera iremos ocupando espacio en el disco conforme lo vayamos necesitando hasta los 8Gb.  
<br /><br />
![VirtualBox seleccion tamaño de disco](http://grabilla.com/0510e-b0cbfb35-6181-4651-8d89-c8bfa4226f6a.jpg)  
En esta ventana podemos modificar el nombre de la compilación o el tamaño que reservará en disco. Lo dejamos tal cual.  
<br /><br />
![VirtualBox Nueva máquina virtual creada](http://grabilla.com/0510e-8cd30c6e-53bd-4abc-880d-0410ebe9dffd.jpg)   
Ahora tan solo tenemos que iniciar la nueva máquina virtual que hemos creado para comenzar con la instalación.  
<br /><br />  
![Selección de la imagen del SO](http://grabilla.com/0510f-24460108-2d25-4c93-a861-8f9f5dd48540.jpg)  
A continuación seleccionamos la imagen que vamos a instalar y pulsamos iniciar.  
<br /><br />  
![Pantalla de selección de idioma](http://grabilla.com/0510f-af109155-9978-4c57-89bb-9edb16f536d3.jpg)  
Con las teclas de dirección seleccionamos nuestro idioma y pulsamos **INTRO**  
<br /><br />  
![Instalar Ubuntu Server](http://grabilla.com/0510f-6ad12677-12eb-40f7-90ac-654f42c14f38.jpg)  
Seleccionamos **Instalar Ubuntu Server**  
<br /><br />  
![Selección de nuestra ubicación](http://grabilla.com/0510f-8cc5a6a4-67b1-4d60-8806-3883a897448c.jpg)  
Sleccionamos nuestra ubicación.  
<br /><br />  
![Selección de teclado](http://grabilla.com/0510f-3f7fcce4-05cf-438a-a70c-b462bec97faa.jpg)  
A continuación seleccionamos nuestro teclado. Tenemos dos opciones, pulsando no seleccionamos el teclado de una lista y pulsando si, seguiremos unas instrucciones para que el sistema detecte el tipo de teclado que usamos.  
<br /><br />   
![Instalación ubuntu server](http://grabilla.com/0510f-e9a1f21c-3afe-427c-9a54-b4ff5ca75902.jpg)  
Tras la selección de teclado continuará con la instación.  
<br /><br />
![Selección del nombre de la máquina](http://grabilla.com/0510f-df203d4e-c552-4b5c-89ed-7503b67f6e6e.jpg)  
Cuando nos lo solicite le asignamos un nombre a la máquina.  
<br /><br />
![Selección del nombre de usuario](http://grabilla.com/0510f-ebb7654d-c088-41f1-8849-f2a81ccce558.jpg)  
Seguidamente elegimos un nombre de usuario y una contraseña.  
<br /><br />
![Cifrado de la carpeta personal](http://grabilla.com/0510f-aa8d36ab-7b3e-42fc-acd7-7b4e8eace183.jpg)  
En nuestro caso no queremos cifrar la carpeta personal.  
<br /><br />
![Particionado del disco](http://grabilla.com/0510f-5a82556c-e572-4e1f-958d-f2f3cbcc18b4.jpg)  
Seleccionamos el modo guiado y la totalidad del disco y si toda la información es correcta finalizamos la partición y comenzará la copia de datos.  
<br /><br />
![Selección de programas a instalar](http://grabilla.com/0510f-edbc192e-be0b-434e-83eb-0b8cdbdc8f34.jpg)   
En la pantalla d selección de programas podemos seleccionar los programas que queremos instalar con la compilación, nosotros seleccionamos la opcion de instalción manual para instalar más tarde los programas conforme los necesitemos.  
<br /><br />
![Pantalla aptitude](http://grabilla.com/0510f-5c92c0f2-2389-4045-8869-88517140a989.jpg)  
Al seleccionar la instalación manual de los paquetes, se nos abrirá una pantalla de información del repositorio. La cerramos pulsando **q**, esto copiará el repositorio a nuestra compilación.  
<br /><br />
![Pantalla de arranque GRUB](http://grabilla.com/0510f-aa76a13c-644e-4f7b-8cf8-5927b1a22c56.jpg)  
Como estamos en una VM y es el único SO, podemos instalar el arranque GRUB.  
<br /><br />
![Pantalla login ubuntu server](http://grabilla.com/0510f-391d8009-2517-46f3-bd3d-5670705f93ba.jpg)  
Una vez finalizada la instalación se reiniciara la VM y nos pedirá el login.


