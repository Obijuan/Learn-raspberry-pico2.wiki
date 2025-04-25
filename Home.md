# LOG

Notas sobre la placa Raspberry pico2

# 2025-04-25

A través de Mastodón me enteré que la placa Raspberry Pico 2 incluye **2 cores** RISCV, de 32-bits. Así que me fui a Amazon y me compré una para evaluarla, y aprender sobre ella

Esta es el enlace de la compra:

https://www.amazon.es/dp/B0DCKH85WR?ref=ppx_yo2ov_dt_b_fed_asin_title

La placa me llegó muy rápido (en 2 días), y ya la tengo aquí:

![](https://github.com/Obijuan/Learn-raspberry-pico2/blob/main/wiki/Log/Images/2025-04-25-Img01-raspberry-pico2.png)  

Voy a empezar las pruebas y la documentación. Lo primero que hago es conectarla al USB a ver qué dispositivo aparece por defecto, y cómo se comporta la placa

La conecto y NO se enciende ningún led... pero se monta como una **unidad de USB** y se abre un explorador de ficheros

![](https://github.com/Obijuan/Learn-raspberry-pico2/blob/main/wiki/Log/Images/2025-04-25-Img02-nautilus.png)  

También podemos acceder desde el terminal. Vemos que hay dos archivos

![](https://github.com/Obijuan/Learn-raspberry-pico2/blob/main/wiki/Log/Images/2025-04-25-Img03-terminal.png)  

El fichero `INFO_UF2.TXT` contiene esta información:

```
UF2 Bootloader v1.0
Model: Raspberry Pi RP2350
Board-ID: RP2350
```
El otro fichero es un HTML que al pincharlo te redirije a esta web:

https://www.raspberrypi.com/documentation/microcontrollers/?version=5A09D5312E22

![](https://github.com/Obijuan/Learn-raspberry-pico2/blob/main/wiki/Log/Images/2025-04-25-Img04-navegador-raspberry-site.png)  

Esa URL es la que voy a utilizar como referencia para la documentación

La Raspberry pico 2 utiliza el [Chip RP2350](https://www.raspberrypi.com/documentation/microcontrollers/silicon.html#rp2350), desarrollado por la propia empresa Raspberry. Incluye 2 cores de ARM y 2 cores de RISC-V. NO hay 4 cores en total, sino que se pueden seleccionar los dos ARM o los 2 RISC-V. Yo estoy interesado en los RISC-V, y es en lo que quiero profundizar 

Buscando información, he visto que la placa se puede utilizar desde el Entorno de Arduino. Así que es lo primero que voy a hacer, a ver si así consigo cargar el primer hola mundo

## Entorno de Arduino

Voy a seguir las instrucciones indicadas en este vídeo de Youtube:  https://www.youtube.com/watch?v=cG89EN-pkWs

La placa no está directamente soportada por el IDE, pero se puede añadir muy fácilmente. Hay que configurarla con un fichero JSON accesible desde esta URL: https://github.com/earlephilhower/arduino-pico/releases/download/global/package_rp2040_index.json

Voy a echar un vistazo al fichero, por curiosidad. Lo he subido también a este repo. Es un fichero muy grande. Pero su estructura principal es esta:

```json
{
  "packages": [
    {
      "name": "rp2040",
      "maintainer": "Earle F. Philhower, III",
      "websiteURL": "https://github.com/earlephilhower/arduino-pico",
      "email": "earlephilhower@yahoo.com",
      "help": {
        "online": "https://arduino-pico.readthedocs.io/en/latest/"
      },
      "platforms": [...
      ],
      "tools": [...
      ]
   }
  ]
}
```

Vemos lo que hay en platforms:

```json
{
"platforms": [
        {
          "category": "Raspberry Pi Pico",
          "name": "Raspberry Pi Pico/RP2040/RP2350",
          "url": "https://github.com/earlephilhower/arduino-pico/releases/download/4.5.2/rp2040-4.5.2.zip",
          "version": "4.5.2",
          "architecture": "rp2040",
          "archiveFileName": "rp2040-4.5.2.zip",
          "boards": [...
          ],
          "help": {...},
          "size": "...",
          "checksum": "..."
        }
    ]        
}
```

Vemos que apunta al paquete `rp2040-4.5.2.zip` dado por una URL... Lo he bajado, y lo que está ahí guardado es el entorno de desarrollo pico-sdk

En tools están las toolchains, como el gcc... Están compiladas en este enlace: https://github.com/earlephilhower/pico-quick-toolchain

He echado un vistazo a este fichero:

x86_64-linux-gnu.riscv32-unknown-elf-8ec9d6f.240929.tar.gz 

Y efectivamente están todas las herramientas de gnu para el riscv. Ya compiladas

Ahora que ya tengo claro el panorama, sigo las instrucciones del vídeo: https://www.youtube.com/watch?v=cG89EN-pkWs

Lo primero es ir a File/Preferences y copiar en la zona indicada este enlace con el json:  

```
https://github.com/earlephilhower/arduino-pico/releases/download/global/package_rp2040_index.json
```

![](https://github.com/Obijuan/Learn-raspberry-pico2/blob/main/wiki/Log/Images/2025-04-25-Img05-Arduino-IDE-conf1.png)  

Al hacerlo se baja el fichero json y se instala. El siguiente paso es **instalar las toolchains** para ello pinchamos en el botón icono del lateral izquierda (Board manager). En la búsqueda ponemos `pico` y nos aparecerá la placa **Pico 2**. Pinchamos en el icono de **INSTALL**. En el pantallazo yo ya lo he instalado, por lo que aparece como ya instalado y con la posibilidad de eliminarlos. 

![](https://github.com/Obijuan/Learn-raspberry-pico2/blob/main/wiki/Log/Images/2025-04-25-Img05-Arduino-IDE-conf2.png)  

Esto se baja todas las toolchains y las instala. Antes de seguir quiero ver dónde ha instalado las toolchains

Los paquetes se han instalado aquí:  `/home/obijuan/.arduino15/packages`

* Las toolchains están aquí: `/home/obijuan/.arduino15/packages/rp2040/tools`
* El pico-sdk aquí: `/home/obijuan/.arduino15/packages/rp2040/hardware/rp2040`

Todos los binarios del gcc están aquí: `/home/obijuan/.arduino15/packages/rp2040/tools/pqt-gcc-riscv/4.0.1-8ec9d6f/bin`

Ahora seleccionamos la placa Raspberry pico 2 desde el menú **Tool/Board/Raspberry pi Pico/Raspberry pi Pico2**

![](https://github.com/Obijuan/Learn-raspberry-pico2/blob/main/wiki/Log/Images/2025-04-25-Img06-Arduino-IDE-conf3.png)  

En la parte superio vemos que está seleccionada

![](https://github.com/Obijuan/Learn-raspberry-pico2/blob/main/wiki/Log/Images/2025-04-25-Img07-Arduino-IDE-conf4.png)  

En el menú de tools encontramos la información sobre la placa. Vamos a establecer el **RISC-V**:

![](https://github.com/Obijuan/Learn-raspberry-pico2/blob/main/wiki/Log/Images/2025-04-25-Img08-Arduino-IDE-conf5.png)  

Desde **Tools/Port** seleccionamos la opción **UF2 Board**

![](https://github.com/Obijuan/Learn-raspberry-pico2/blob/main/wiki/Log/Images/2025-04-25-Img08-Arduino-IDE-conf5.png)  

En la parte inferior derecha vemos que está la Raspberry pi pico 2 con UF2 detectada

![](https://github.com/Obijuan/Learn-raspberry-pico2/blob/main/wiki/Log/Images/2025-04-25-Img10-Arduino-IDE-conf7.png)  

Ahora llega el momento clave. Hay que pulsar el botón de UPLOAD. Lo que vamos a cargar es un programa NULO. La idea es comprobar primero si las toolchains y las comunicaciones con la placa van bien

![](https://github.com/Obijuan/Learn-raspberry-pico2/blob/main/wiki/Log/Images/2025-04-25-Img11-Arduino-IDE-conf8.png)  

Empieza el proceso. Primero pone que compilando y luego subiendo...

![](https://github.com/Obijuan/Learn-raspberry-pico2/blob/main/wiki/Log/Images/2025-04-25-Img12-Arduino-IDE-conf9.png)  

y Ya termina!!!! Vemos que ahora nos pone que NO CONECTADA

![](https://github.com/Obijuan/Learn-raspberry-pico2/blob/main/wiki/Log/Images/2025-04-25-Img13-Arduino-IDE-conf10.png)  

Esto es así porque la placa ya no está MONTADA como una unidad USB. Se ha cargado el programa nulo y se está ejecutado. En la placa no vemos nada, pero ya no está en modo USB. Sin embargo sí que vemos que ha aparecido un **PUERTO SERIE**:

```
obijuan@JANEL:~$ ls /dev/ttyACM0 
/dev/ttyACM0
obijuan@JANEL:~$
```
Esta placa es la leche!! Ahora configuramos arduino para decirle que la placa está en el puerto serie, y será lo que utilicemos ahora para las cargas

![](https://github.com/Obijuan/Learn-raspberry-pico2/blob/main/wiki/Log/Images/2025-04-25-Img14-Arduino-IDE-conf11.png)  

Ahora en la parte inferior derecha vemos que pone `Raspberry pi pico2 on /dev/ttyACM0`

![](https://github.com/Obijuan/Learn-raspberry-pico2/blob/main/wiki/Log/Images/2025-04-25-Img15-Arduino-IDE-conf12.png)  

### Problemas de escritura

Si ahora repetimos el proceso, es decir, volvemos a cargar el sketch nulo pero a través del puerto serie... aparece un mensaje de error

![](https://github.com/Obijuan/Learn-raspberry-pico2/blob/main/wiki/Log/Images/2025-04-25-Img16-Arduino-IDE-error.png)  

Lo pongo aquí en modo texto:

```
Sketch uses 63928 bytes (1%) of program storage space. Maximum is 4186112 bytes.
Global variables use 21916 bytes (4%) of dynamic memory, leaving 502372 bytes for local variables. Maximum is 524288 bytes.
Resetting /dev/ttyACM0
Converting to uf2, output size: 188928, start address: 0x2000
Scanning for RP2040 devices
No drive to deploy.
Failed uploading: uploading error: exit status 1
```
En vídeo sí les funciona bien... Pero es una máquina windows... Esto huele a que es un problema de permisos con el puerto serie... Seguramente tengo que añadir algunas reglas en el **udev** para tener todal acceso a todo. Voy a buscar información sobre el tema

Según leo en este enlace:

https://github.com/raspberrypi/picotool#linux--macos

dice que para usar las picotools sin sudo hay que copiar el fichero de las reglas en el `/etc/udev/rules.d/`

Lo podemos hacer ejecutando estos dos comandos. Primero bajamos el archivo .rules y luego lo copiamos

```bash
wget https://github.com/raspberrypi/picotool/raw/refs/heads/master/udev/99-picotool.rules
sudo cp 99-picotool.rules /etc/udev/rules.d/
```
Comprobamos que efectivamente se ha copiado bien. Esto es lo que me aparece a mi:

```bash
obijuan@JANEL:~$ ls /etc/udev/rules.d/
60-libsigrok.rules              70-snap.gimp.rules
61-libsigrok-plugdev.rules      70-snap.libreoffice.rules
61-libsigrok-uaccess.rules      70-snap.snapd-desktop-integration.rules
70-snap.cheese.rules            70-snap.snapd.rules
70-snap.chromium.rules          70-snap.snap-store.rules
70-snap.cups.rules              80-fpga-ftdi.rules
70-snap.firefox.rules           99-picotool.rules
70-snap.firmware-updater.rules
obijuan@JANEL:~$ 
```

Para que tenga efecto hay que cerrar la sesión y volver a abrirla. Pero para comprobar que efectivamente tenemos permisos vamos a ejecutar este comando de prueba:

```bash
obijuan@JANEL:~$ echo "hola" > /dev/ttyACM0 
bash: /dev/ttyACM0: Permission denied
obijuan@JANEL:~$
```

Efectivamente NO tenemos acceso. Vamos a cerrar la sesión y volver a entrar, y repetimos la operación

He cerrado la sesión y vuelto a entrar: no consigo los permisos... joder...
He apagado y vuelto a encender... tampoco!!!
No obstante voy a volver a probar con el ide de arduino para cerciorarme...

Nada... no se carga. El mensaje de error es el mismo. He visto que hay una opción para cambiar el módo de carga y he seleccionado **picotool** (Está en Tools/upload Method). Sale otro mensaje de error:

```
Sketch uses 64960 bytes (1%) of program storage space. Maximum is 4186112 bytes.
Global variables use 22068 bytes (4%) of dynamic memory, leaving 502220 bytes for local variables. Maximum is 524288 bytes.
No accessible RP2040/RP2350 devices in BOOTSEL mode were found.
Failed uploading: uploading error: exit status 249
```

Así que voy a intentar lograr permisos de acceso, y luego sigo las pruebas

Miro el dispositivo. Pertenece al grupo "dialout"

```bash
obijuan@JANEL:~$ ls -l /dev/ttyACM0 
crw-rw---- 1 root dialout 166, 0 Apr 25 13:24 /dev/ttyACM0
```

Cuando conecto la Alhambra-II, veo que sus dos dispositivos pertenecen al grupo **plugdev**
obijuan@JANEL:~$ ls -l /dev/ttyUSB0
crw-rw---- 1 root plugdev 188, 0 Apr 25 13:30 /dev/ttyUSB0
obijuan@JANEL:~$ ls -l /dev/ttyUSB1
crw-rw---- 1 root plugdev 188, 1 Apr 25 13:30 /dev/ttyUSB1

En el rules de la pico NO VEO NADA DE dialout... así que voy a cambiar el grupo de dialout a plugdev a ver qué pasa

```bash
obijuan@JANEL:~$ sudo chgrp plugdev /dev/ttyACM0
obijuan@JANEL:~$ ls -l /dev/ttyACM0
crw-rw---- 1 root plugdev 166, 0 Apr 25 13:32 /dev/ttyACM0
```

Y ahora intento escribir:

```bash
obijuan@JANEL:~$ echo "hola" > /dev/ttyACM0 
obijuan@JANEL:~$
```

Siiiii!!! Bueno... esto ya lo tengo....
Ahora voy a probar con el ide de arduino

SIIIIIIIIIIIIIIIIIIII!!! Ha cargado!!!!!!

![](https://github.com/Obijuan/Learn-raspberry-pico2/blob/main/wiki/Log/Images/2025-04-25-Img17-Arduino-IDE-upload-ok.png)  

Ahora viene ya la prueba definitiva... cargar el Blink!!!

y... NO HA FUNCIONADO!! Su puta madre...

Haciendo pruebas he visto que se ha vuelto a montar el /dev/ttyACM0 en el grupo dialout... así que voy a probar otra cosa...

Mierda!!! He visto que mi usuario NO ESTÁ EN EL GRUPO dialout!!!

```bash
obijuan@JANEL:~$ groups
obijuan adm cdrom sudo dip plugdev users lpadmin
obijuan@JANEL:~$ 
```

Se añade con este comando:

```bash
obijuan@JANEL:~$ sudo usermod -a -G dialout obijuan
[sudo] password for obijuan: 
obijuan@JANEL:~$
```

He tenido algunos problemas... tras reiniciar ya consigo aparecer en el grupo correcto:


```bash
obijuan@JANEL:~$ groups
obijuan adm dialout cdrom sudo dip plugdev users lpadmin
obijuan@JANEL:~$ echo "hola" > /dev/ttyACM0
obijuan@JANEL:~$
```

SIIIIII!!! Joder... ya sí ha funcionado.... Ya tengo el blink!

![](https://github.com/Obijuan/Learn-raspberry-pico2/blob/main/wiki/Log/Images/2025-04-25-Img18-blinky.gif)  

He modificado el blink para tener un **LEDON**, que sólo deja el LED encendido. Así puedo cargar un programa u otro y comprobar que efectivamente todo va ok

![](https://github.com/Obijuan/Learn-raspberry-pico2/blob/main/wiki/Log/Images/2025-04-25-Img19-Arduino-IDE-test1.png)  

Dejo aquí un pantallazo con los valores de la configuración. He visto que ha veces el **upload method** se cambia a **picotool** y ahí falla la carga

![](https://github.com/Obijuan/Learn-raspberry-pico2/blob/main/wiki/Log/Images/2025-04-25-Img20-Arduino-IDE-parametros.png)  

La placa, entonces, ya está lista y operativa con el entorno de Arduino

### Ingenieria inversa

Antes de seguir voy a intentar descubrir en qué directorio se generan los ficheros ejecutables. Sería genial incluso poder ver qué comando se han ejecutado exactamente para compilar y cargar... no sé cómo hacer esto en arduino


🚧 (DEBUG) 🚧
