# Laboratorio Docker
## Ejercicio 1. Creando imagenes

Descargamos la imagen de Ubuntu en su versión 24.04
```bash
docker pull ubuntu:noble
```
Creamos una nuevo contenedor en modo interactivo y accedemos a él directamente

```bash
docker run --name noble -it ubuntu:noble bash
```
Una vez dentro actualizamos los paquetes e instalamos curl
```bash
apt update && apt install curl -y
```
Finalmente, comprobamos que funciona con 
```bash
curl --version
```
![Resultado curl](screenshots/captura_01_01.png)

Si queremos crear una imagen llamada dhr/ubuntu con la versión noble basada en este contenedor, llamado noble, podemos hacerlo con
```bash
docker commit noble dhr/ubuntu:noble
```

## Ejercicio 3
Descargamos la imagen de Postgres en su tag 17
![Pull imagen](screenshots/captura_03_01.png)
Creamos un nuevo contenedor con u volumen persistente
![Creación contenedor my-db con volumen](screenshots/captura_03_02.png)
Nos conectamos al contennedor entramos al cliente psql con el usuario postgres y creamos la tabla con un nuevo registro
![Creación tabla y registro](screenshots/captura_03_03.png)
Paramos y eliminamos el contendor my-db. A continuación creamos un nuevo contendor my-new-db pero reutilizamos el volumen persitente. Si entramos en el cliente podemos ver que la tabla existe en el nuevo contenedor
![Borrado y creación nuevo volumen](screenshots/captura_03_04.png)

## Ejercicio 4
Creamos el fichero index.html en el host
![Borrado y creación nuevo volumen](screenshots/captura_04_01.png)
Descargamos la imagen de NGINX
![Borrado y creación nuevo volumen](screenshots/captura_04_02.png)
Creamos un nuevo contenedor basado en esta imagen que mapea el puerto 80 del contenedor al 80 del host y monta el fichero local index.html en una ruta del cotenedor
![Borrado y creación nuevo volumen](screenshots/captura_04_03.png)
Si abrimos en un navegador la ruta http://localhost
![Borrado y creación nuevo volumen](screenshots/captura_04_04.png)
Podemos ver que si modificamos el archivo montado en el host
![Borrado y creación nuevo volumen](screenshots/captura_04_05.png)
El cambio se refleja en el navegador en cuanto refrescamos
![Borrado y creación nuevo volumen](screenshots/captura_04_06.png)

## Ejercicio 6
Creamos una nueva red con el comando 
```bash
docker network create my-net
```
Creamos dos contenedores basados en ubuntu conectados a la red 

![Creación contenendores](screenshots/captura_06_01.png)

Accedemos al contendor con nombre noble2 e instalamos ping

![Instalación de ping](screenshots/captura_06_02.png)

Hacemos ping a noble3 y vemos como obtenemos respuesta, por lo que ambos contenedores se pueden comunicar entre si.

![Ping a noble3](screenshots/captura_06_03.png)

## Ejercicio 9
Creamos un fichero de compose con dos servicios basados en la imagen ubuntu:noble.
Writer escribira cada 30 segundos en un fichero en un volumen compartido entre los dos servicios. Mientras reader esperará hasta que el log esta disponible  lo mostrara por consola
![Ping a noble3](screenshots/captura_09_01.png)
Levantamos el compose con compose up
![Ping a noble3](screenshots/captura_09_02.png)
Vemos que tenemos dos contenedores corriendo que corresponden a los dos servicios de compose
![Ping a noble3](screenshots/captura_09_03.png)
Se puede ver como los logs son accesibles desde el reader
![Ping a noble3](screenshots/captura_09_04.png)






