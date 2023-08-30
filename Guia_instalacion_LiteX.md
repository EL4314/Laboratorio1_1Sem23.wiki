# Guía de instalación de LiteX

### ¿Qué es LiteX?
LiteX es un framework	que provee con infraestructura conveniente y eficiente para la creación de sistemas en chip (SoC, _System-on-chip_)  corto tiempo y con la posibilidad de desplegarlos en una FPGA.

Para instalarlo en una terminal de Ubuntu puede ejecutar los siguientes comandos

#### Requisitos

`sudo apt update`

`sudo apt install python3-pip git ninja-build verilator`

`pip3 install meson`


#### Instalación LiteX

Hacer un nuevo dierctorio para LiteX

`mkdir litex`
 
 `cd litex`

 `wget https://raw.githubusercontent.com/enjoy-digital/litex/master/litex_setup.py `
 
`chmod +x litex_setup.py `

`./litex_setup.py --init --install --user --config=full `

`pip3 install ninja `

`sudo ./litex_setup.py --gcc=riscv`

### Instalar Verilator

 `sudo apt install libevent-dev libjson-c-dev verilator`
 
 ### Correr una simulacióne en LiteX
 
 Exporta el path
 
 `export PATH=$PATH:~/.local/bin # temporary (limited to the current terminal)`
 
 Debe ejecutar este comando cada vez que quiera utilizar LiteX es una terminal, o puede añadirlo permanentemente al PATH con el siguiente tutorial: [link](https://phoenixnap.com/kb/linux-add-to-path)
 
 
`litex_sim --cpu-type=vexriscv  `
 
 
 #### Si todo salió bien debería entrar a la BIOS de LiteX
 ![BIOS](https://raw.githubusercontent.com/enjoy-digital/litex/master/doc/bios_screenshot.png)
 
 Escriba `help` para ver las opciones de consola de la bios
 
 Control-C para salir (matar proceso)
 
 También puede ejecutar el siguiente [demo](https://github.com/enjoy-digital/litex/wiki/SoC-Simulator)
 
 Esta guía se basa en las siguiente referencias: 
 
 [Welcome to LiteX!
](https://github.com/enjoy-digital/litex/blob/master/README.md)
