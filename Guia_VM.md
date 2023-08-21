# Guía de instalación para una máquina virtual con Ubuntu 22.04 LTS y virtual box

### Descargar la imagen de Ubuntu 22.04 LTS 

En la página oficial [aquí](https://ubuntu.com/download/desktop)

### Descargar e instalar VirtualBox
  
[Aquí](https://www.virtualbox.org) podrá encontrar una versión de VirtualBox para su versión de sistema operativo.

Una vez descargado VirtualBox y la imagen `.iso`, se procede con la setup de la máquina virtual (VM).

### VM Setup

Se utilizará la imagen `.iso` para realizar una instalación corriente de Ubuntu en una máquina virtual.

Seleccione nueva para crear una nueva máquina virtual.

![Seleccione nueva](https://lh5.googleusercontent.com/9qjVTUIYb156EpeJ_ttAPgg_lZgpmR_6CD8G25O7G0PAp1-uxI4LMhR2bEiQxSVEszjnZVqzGby3ycr6Btv1esQIs7JIItyOE1Do09hAG8HbErivtu1UCgiPm_USC8bUfPxM3e1zWTyewkFAVbkLPPR2Y1n24aOQB21yjqUdYItkneNeMQ-pnY-utcjZFQ)

Seleccione modo experto

![Modo experto](https://lh4.googleusercontent.com/QzuEtSrV0NEZyNkXQAraETw1wpM0lpCCmm0OZYKe347N4gsGIMSVaDLByWWw6rb7_2IjxgR3r_Ydodj1vYwdgWT9VvWG0eS5FAteZWupWFmNIJsXABJ_09BqYRuTop1wFPWm1OaH0c0c9cysl55o8V4qEDwXSbAPsrrBqMsy5herGsFskCq4T5lQxvi8UA)

Seleccione un nombre, una ubicación con suficiente espacio y la imagen iso de ubuntu que descargó. 

#### **Importante** 

Seleccione _Skip Unattended Installation_, esto es necesario para realizar la instalación de Ubuntu de forma manual, de lo contrario tendrá problemas de root.

![Basic](imags/vm2.jpeg)

Para el hardware asignado seleccione una cantidad generosa para que la instalación no dure demasiado, estos valores pueden editarse luego en la configuración de VirtualBox.

![Hardware](imags/vm3.jpeg)

Para el disco es importante que escoja una cantidad mayor a 25 GB, este espacio no se bloquea en su disco duro a menos que así lo especifique, seleccione disco virtual para que la memoria se asigne conforme la usa.

![Disk](imags/vm4.jpeg)

Seleccione terminar e inicie la VM, esta "booteara" a la imagen iso para realizar la instalación.


### Pasos de la instalación de Ubuntu dentro de la VM

Seleccione su lenguaje de preferencia y la opción de install Ubuntu
![Install Ubuntu](imags/vm4_1.jpeg)

Seleccione el keyboard layout de su preferencia

En este punto tal vez no pueda hacer _click_ el botón de siguiente, **utilice tab, flechas y enter para continuar (flecha derecha 2 veces).**

![Keyboard](imags/vm4_12.jpeg)

![Minimal installation](imags/vm4_2.jpeg)

Las opciones relacionadas a los discos solo viven en el espacio asignado a la VM, por lo que seleccionamos erase disk and install por simplicidad, si está siguiendo este tutorial para una instalación nativa de Ubuntu (esto es, no una VM), busque referencias para la configuración de unidades de disco.

![Erase disk](imags/vm4_3.jpeg)

![Erase disk](imags/vm4_4.jpeg)

Escriba un nombre de usuario y contraseña.
![Username](imags/vm4_5.jpeg)

Espere a que se realice la instalación y reinicie el sistema virtual.

Presione _enter_ cuando se le indica

Para poder agrandar la pantalla, vaya a Entrada/Insertar imagen de CD de las Guest Additions

![CD](imags/vm4_6.jpeg)


Luego abra la carpeta, click derecho y abrir en terminal.

![Open in terminal](imags/vm4_7.jpeg)

Corra el archivo autorun.sh con `./autorun.sh` y espere a que termine el proceso. Probablemente necesite ejecutar dicho script como `sudo`. Además, probable que antes de correr el script necesite instalar `gcc` y otras herramientas necesarias para que los drivers se construyan. Esto lo puede hacer con el comando: `sudo apt install build-essential`.

![autorun](imags/vm4_8.jpeg)
 
 Una vez hecho esto debería poder agrandar la pantalla.
 
 Ejecute en la terminal `sudo apt update` y `sudo apt upgrade` y apague y/o reinicie para actualizar el sistema.
 
 ### Para copiar y pegar archivos
 
En configuración de VirtualBox, general, avanzado, seleccione bidireccional para poder compartir el portapapeles desde y hacia la VM.
 
 ![bidireecional](imags/vm4_9.jpeg)
 
 
 Esta guía se basa en las siguientes fuentes:
  
 [How to run an Ubuntu Desktop Virtual machine using VirtualBox 7](https://ubuntu.com/tutorials/how-to-run-ubuntu-desktop-on-a-virtual-machine-using-virtualbox#1-overview)
 
 [How to Install Ubuntu 22.04 LTS on VirtualBox in Windows 11](https://www.youtube.com/watch?v=v1JVqd8M3Yc)
 
 
