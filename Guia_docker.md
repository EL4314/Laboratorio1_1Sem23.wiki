# ¿Qué es docker?

Docker es una plataforma de software que le permite crear, probar e implementar aplicaciones rápidamente. **Docker empaqueta software en unidades estandarizadas llamadas contenedores que incluyen todo lo necesario para que el software se ejecute, incluidas bibliotecas, herramientas de sistema, código y tiempo de ejecución.**

![docker](imags/docker-engine-1.png)

# Instalar docker

Para la instalación de docker se le proporciona este tutorial de DigitalOcean: [link](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04)

# Descargar la imagen con liteX instalado

La imagen se encuentra en docker hub, esta puede ser descargada de forma sencilla con el comando `docker pull`.

```bash
docker pull danielg1010/ubuntu-litex-1
```

Una vez lo tenga puede verificar que tiene la imagen disponible en su repositorio local de docker con:

```bash
docker images
```

# Correr la imagen de docker (contenedor)

Al correr la imagen con `docker run` se genera una instancia de la imagen, la cual es un contenedor, esto es así ya que pueden haber muchas instancias de una misma imagen corriendo, y cada uno de esos es un contenedor.

```bash
docker run -it danielg1010/ubuntu-litex-1
```

![images-containers](imags/docker_imagenes_contenedores.png)

Una vez lo tenga corriendo la terminal luce así:

```bash
root@7bf2fd434ef7:/
```

Puede usar `cd` para ir al directorio `root`, allí se encuentra una carpeta llamada `liteX`, la ruta de liteX es: `/root/litex`. 

El contenedor tiene instalado `vim` como editor de texto, puede instalar cualquier otro editor de su preferencia con `apt install`, sin embargo, todo lo que haga en el contenedor solo se mantiene por esa sesión, para guardar cambios debe hacer un `docker commit` con el cual genera otra imagen de docker basada en el estado actual del contenedor.

# Como generar una nueva imagen a partir de un contenedor que está corriendo

Corra el contenedor e instale lo que requiera, con el contendor corriendo, puede utilizar `docker ps` para ver verificar que está corriendo y también ver el ID el cual se necesita para generar la nueva imagen.


### Ejemplo

```bash
$ docker ps
CONTAINER ID   IMAGE                        COMMAND       CREATED         STATUS         PORTS     NAMES
6537107f37ce   danielg1010/ubuntu-litex-1   "/bin/bash"   4 minutes ago   Up 4 minutes             heuristic_euler
```
    
Tomamos el `CONTAINER ID` y ejecutamos `docker commit`, en este caso guardamos la nueva imagen con el nombre litex-1-nano

```bash
$ docker commit 6537107f37ce litex-1-nano
sha256:f469d021b4b564fd481c474859cb37dff2ca5f4d289f5fadd3c9498275e58ff5
```

Luego corremos `docker images` podemos verificar que la nueva imagen se guardó correctamente:

```bash
$ docker images
REPOSITORY                   TAG       IMAGE ID       CREATED         SIZE
litex-1-nano                 latest    f469d021b4b5   3 seconds ago   3.11GB
danielg1010/ubuntu-litex-1   latest    c7fd2b68cdef   5 days ago      3.11GB
```

En este caso cambiamos el nombre de la imagen, pero podemos utilizar el mismo nombre y cambiar solamente el tag:

```bash
$ docker tag danielg1010/ubuntu-litex-1:latest danielg1010/ubuntu-litex-1:v1 
```

```bash 
$ docker images
danielg1010/ubuntu-litex-1   latest    c7fd2b68cdef   5 days ago           3.11GB
danielg1010/ubuntu-litex-1   v1        c7fd2b68cdef   5 days ago           3.11GB
```

# Como compartir archivos del sistema con un contenedor 

En este ejemplo con el flag `-v` vamos a compartir el directorio `/home/daniel/arqui/lab1` con el contenedor de docker como `/root/lab1`:

```bash 
$ docker run -it -v /home/daniel/arqui/lab1:/root/lab1 danielg1010/ubuntu-litex-1:v1 
root@91e2c24e1916:/# cd
root@91e2c24e1916:~# ls      
lab1  litex
root@91e2c24e1916:~# 
```
Los cambios que haga ya sea desde su sistema o desde el contenedor son compartidos.

