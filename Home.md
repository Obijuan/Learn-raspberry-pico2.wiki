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

He encontrado que en la parte de File/preferences está la opción **show verbose output during [] compile [] upload**. Las he activado, y efectivamente ahora sale más informació en la consola de salida. La reproduzco aquí:

```bash
FQBN: rp2040:rp2040:rpipico2:arch=riscv
Using board 'rpipico2' from platform in folder: /home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2
Using core 'rp2040' from platform in folder: /home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2

Detecting libraries used...
/home/obijuan/.arduino15/packages/rp2040/tools/pqt-gcc-riscv/4.0.1-8ec9d6f/bin/riscv32-unknown-elf-g++ -I /home/obijuan/.cache/arduino/sketches/9D0067A39D552051537EA5CF80B2B377/core -c -Werror=return-type -Wno-psabi -DUSBD_PID=0x000f -DUSBD_VID=0x2e8a -DUSBD_MAX_POWER_MA=250 -DUSB_MANUFACTURER="Raspberry Pi" -DUSB_PRODUCT="Pico 2" -DLWIP_IPV6=0 -DLWIP_IPV4=1 -DLWIP_IGMP=1 -DLWIP_CHECKSUM_CTRL_PER_NETIF=1 -DFILE_COPY_CONSTRUCTOR_SELECT=FILE_COPY_CONSTRUCTOR_PUBLIC -DUSE_UTF8_LONG_NAMES=1 -DDISABLE_FS_H_WARNING=1 -DARDUINO_VARIANT="rpipico2" -DPICO_FLASH_SIZE_BYTES=4194304 @/home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/lib/rp2350-riscv/platform_def.txt -march=rv32imac_zicsr_zifencei_zba_zbb_zbs_zbkb -mabi=ilp32 -ffunction-sections -fdata-sections -fno-exceptions -iprefix/home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/ @/home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/lib/rp2350-riscv/platform_inc.txt @/home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/lib/core_inc.txt -I/home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/include -fno-rtti -std=gnu++17 -g -pipe -w -x c++ -E -CC -DF_CPU=150000000L -DARDUINO=10607 -DARDUINO_RASPBERRY_PI_PICO_2 -DBOARD_NAME="RASPBERRY_PI_PICO_2" -DARDUINO_ARCH_RP2040 -Os -DWIFICC=CYW43_COUNTRY_WORLDWIDE -I/home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/cores/rp2040 -I/home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/variants/rpipico2 /home/obijuan/.cache/arduino/sketches/9D0067A39D552051537EA5CF80B2B377/sketch/Test1.ino.cpp -o /dev/null
Generating function prototypes...
/home/obijuan/.arduino15/packages/rp2040/tools/pqt-gcc-riscv/4.0.1-8ec9d6f/bin/riscv32-unknown-elf-g++ -I /home/obijuan/.cache/arduino/sketches/9D0067A39D552051537EA5CF80B2B377/core -c -Werror=return-type -Wno-psabi -DUSBD_PID=0x000f -DUSBD_VID=0x2e8a -DUSBD_MAX_POWER_MA=250 -DUSB_MANUFACTURER="Raspberry Pi" -DUSB_PRODUCT="Pico 2" -DLWIP_IPV6=0 -DLWIP_IPV4=1 -DLWIP_IGMP=1 -DLWIP_CHECKSUM_CTRL_PER_NETIF=1 -DFILE_COPY_CONSTRUCTOR_SELECT=FILE_COPY_CONSTRUCTOR_PUBLIC -DUSE_UTF8_LONG_NAMES=1 -DDISABLE_FS_H_WARNING=1 -DARDUINO_VARIANT="rpipico2" -DPICO_FLASH_SIZE_BYTES=4194304 @/home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/lib/rp2350-riscv/platform_def.txt -march=rv32imac_zicsr_zifencei_zba_zbb_zbs_zbkb -mabi=ilp32 -ffunction-sections -fdata-sections -fno-exceptions -iprefix/home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/ @/home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/lib/rp2350-riscv/platform_inc.txt @/home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/lib/core_inc.txt -I/home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/include -fno-rtti -std=gnu++17 -g -pipe -w -x c++ -E -CC -DF_CPU=150000000L -DARDUINO=10607 -DARDUINO_RASPBERRY_PI_PICO_2 -DBOARD_NAME="RASPBERRY_PI_PICO_2" -DARDUINO_ARCH_RP2040 -Os -DWIFICC=CYW43_COUNTRY_WORLDWIDE -I/home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/cores/rp2040 -I/home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/variants/rpipico2 /home/obijuan/.cache/arduino/sketches/9D0067A39D552051537EA5CF80B2B377/sketch/Test1.ino.cpp -o /tmp/2011513287/sketch_merged.cpp
/home/obijuan/.arduino15/packages/builtin/tools/ctags/5.8-arduino11/ctags -u --language-force=c++ -f - --c++-kinds=svpf --fields=KSTtzns --line-directives /tmp/2011513287/sketch_merged.cpp

Compiling sketch...
/home/obijuan/.arduino15/packages/rp2040/tools/pqt-python3/1.0.1-base-3a57aed-1/python3 -I /home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/tools/signing.py --mode header --publickey /home/obijuan/Arduino/Test1/public.key --out /home/obijuan/.cache/arduino/sketches/9D0067A39D552051537EA5CF80B2B377/core/Updater_Signing.h
/home/obijuan/.arduino15/packages/rp2040/tools/pqt-gcc-riscv/4.0.1-8ec9d6f/bin/riscv32-unknown-elf-g++ -I /home/obijuan/.cache/arduino/sketches/9D0067A39D552051537EA5CF80B2B377/core -c -Werror=return-type -Wno-psabi -DUSBD_PID=0x000f -DUSBD_VID=0x2e8a -DUSBD_MAX_POWER_MA=250 "-DUSB_MANUFACTURER=\"Raspberry Pi\"" "-DUSB_PRODUCT=\"Pico 2\"" -DLWIP_IPV6=0 -DLWIP_IPV4=1 -DLWIP_IGMP=1 -DLWIP_CHECKSUM_CTRL_PER_NETIF=1 -DFILE_COPY_CONSTRUCTOR_SELECT=FILE_COPY_CONSTRUCTOR_PUBLIC -DUSE_UTF8_LONG_NAMES=1 -DDISABLE_FS_H_WARNING=1 "-DARDUINO_VARIANT=\"rpipico2\"" -DPICO_FLASH_SIZE_BYTES=4194304 @/home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/lib/rp2350-riscv/platform_def.txt -march=rv32imac_zicsr_zifencei_zba_zbb_zbs_zbkb -mabi=ilp32 -ffunction-sections -fdata-sections -fno-exceptions -MMD -iprefix/home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/ @/home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/lib/rp2350-riscv/platform_inc.txt @/home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/lib/core_inc.txt -I/home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/include -fno-rtti -std=gnu++17 -g -pipe -DF_CPU=150000000L -DARDUINO=10607 -DARDUINO_RASPBERRY_PI_PICO_2 "-DBOARD_NAME=\"RASPBERRY_PI_PICO_2\"" -DARDUINO_ARCH_RP2040 -Os -DWIFICC=CYW43_COUNTRY_WORLDWIDE -I/home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/cores/rp2040 -I/home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/variants/rpipico2 /home/obijuan/.cache/arduino/sketches/9D0067A39D552051537EA5CF80B2B377/sketch/Test1.ino.cpp -o /home/obijuan/.cache/arduino/sketches/9D0067A39D552051537EA5CF80B2B377/sketch/Test1.ino.cpp.o
Compiling libraries...
Compiling core...
Using precompiled core: /home/obijuan/.cache/arduino/cores/f91cdcca11b77092aaa03390a3ec89b0/core.a
Linking everything together...
/home/obijuan/.arduino15/packages/rp2040/tools/pqt-python3/1.0.1-base-3a57aed-1/python3 -I /home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/tools/simplesub.py --input /home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/lib/rp2350-riscv/memmap_default.ld --out /home/obijuan/.cache/arduino/sketches/9D0067A39D552051537EA5CF80B2B377/memmap_default.ld --sub __FLASH_LENGTH__ 4186112 --sub __EEPROM_START__ 272621568 --sub __FS_START__ 272621568 --sub __FS_END__ 272621568 --sub __RAM_LENGTH__ 512k --sub __PSRAM_LENGTH__ 0x000000
/home/obijuan/.arduino15/packages/rp2040/tools/pqt-gcc-riscv/4.0.1-8ec9d6f/bin/riscv32-unknown-elf-gcc -Werror=return-type -Wno-psabi -DUSBD_PID=0x000f -DUSBD_VID=0x2e8a -DUSBD_MAX_POWER_MA=250 "-DUSB_MANUFACTURER=\"Raspberry Pi\"" "-DUSB_PRODUCT=\"Pico 2\"" -DLWIP_IPV6=0 -DLWIP_IPV4=1 -DLWIP_IGMP=1 -DLWIP_CHECKSUM_CTRL_PER_NETIF=1 -DFILE_COPY_CONSTRUCTOR_SELECT=FILE_COPY_CONSTRUCTOR_PUBLIC -DUSE_UTF8_LONG_NAMES=1 -DDISABLE_FS_H_WARNING=1 "-DARDUINO_VARIANT=\"rpipico2\"" -DPICO_FLASH_SIZE_BYTES=4194304 @/home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/lib/rp2350-riscv/platform_def.txt -march=rv32imac_zicsr_zifencei_zba_zbb_zbs_zbkb -mabi=ilp32 -ffunction-sections -fdata-sections -fno-exceptions -Os -u _printf_float -u _scanf_float -c /home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/boot2/rp2350-riscv/none.S -I/home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/pico-sdk/src/rp2350-riscv/hardware_regs/include/ -I/home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/pico-sdk/src/common/pico_binary_info/include -o /home/obijuan/.cache/arduino/sketches/9D0067A39D552051537EA5CF80B2B377/boot2.o
/home/obijuan/.arduino15/packages/rp2040/tools/pqt-gcc-riscv/4.0.1-8ec9d6f/bin/riscv32-unknown-elf-g++ -L/home/obijuan/.cache/arduino/sketches/9D0067A39D552051537EA5CF80B2B377 -Werror=return-type -Wno-psabi -DUSBD_PID=0x000f -DUSBD_VID=0x2e8a -DUSBD_MAX_POWER_MA=250 "-DUSB_MANUFACTURER=\"Raspberry Pi\"" "-DUSB_PRODUCT=\"Pico 2\"" -DLWIP_IPV6=0 -DLWIP_IPV4=1 -DLWIP_IGMP=1 -DLWIP_CHECKSUM_CTRL_PER_NETIF=1 -DFILE_COPY_CONSTRUCTOR_SELECT=FILE_COPY_CONSTRUCTOR_PUBLIC -DUSE_UTF8_LONG_NAMES=1 -DDISABLE_FS_H_WARNING=1 "-DARDUINO_VARIANT=\"rpipico2\"" -DPICO_FLASH_SIZE_BYTES=4194304 @/home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/lib/rp2350-riscv/platform_def.txt -march=rv32imac_zicsr_zifencei_zba_zbb_zbs_zbkb -mabi=ilp32 -ffunction-sections -fdata-sections -fno-exceptions -Os -u _printf_float -u _scanf_float @/home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/lib/rp2350-riscv/platform_wrap.txt @/home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/lib/core_wrap.txt -Wl,--cref -Wl,--check-sections -Wl,--gc-sections -Wl,--unresolved-symbols=report-all -Wl,--warn-common -Wl,--undefined=runtime_init_install_ram_vector_table -Wl,--undefined=__pre_init_runtime_init_clocks -Wl,--undefined=__pre_init_runtime_init_bootrom_reset -Wl,--undefined=__pre_init_runtime_init_early_resets -Wl,--undefined=__pre_init_runtime_init_usb_power_down -Wl,--undefined=__pre_init_runtime_init_clocks -Wl,--undefined=__pre_init_runtime_init_post_clock_resets -Wl,--undefined=__pre_init_runtime_init_spin_locks_reset -Wl,--undefined=__pre_init_runtime_init_boot_locks_reset -Wl,--undefined=__pre_init_runtime_init_bootrom_locking_enable -Wl,--undefined=__pre_init_runtime_init_mutex -Wl,--undefined=__pre_init_runtime_init_default_alarm_pool -Wl,--undefined=__pre_init_first_per_core_initializer -Wl,--undefined=__pre_init_runtime_init_per_core_bootrom_reset -Wl,--undefined=__pre_init_runtime_init_per_core_h3_irq_registers -Wl,--undefined=__pre_init_runtime_init_per_core_irq_priorities -Wl,--script=/home/obijuan/.cache/arduino/sketches/9D0067A39D552051537EA5CF80B2B377/memmap_default.ld -Wl,-Map,/home/obijuan/.cache/arduino/sketches/9D0067A39D552051537EA5CF80B2B377/Test1.ino.map -o /home/obijuan/.cache/arduino/sketches/9D0067A39D552051537EA5CF80B2B377/Test1.ino.elf -Wl,--no-warn-rwx-segments -Wl,--start-group /home/obijuan/.cache/arduino/sketches/9D0067A39D552051537EA5CF80B2B377/sketch/Test1.ino.cpp.o /home/obijuan/.cache/arduino/sketches/9D0067A39D552051537EA5CF80B2B377/../../cores/f91cdcca11b77092aaa03390a3ec89b0/core.a /home/obijuan/.cache/arduino/sketches/9D0067A39D552051537EA5CF80B2B377/boot2.o /home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/lib/rp2350-riscv/ota.o /home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/lib/rp2350-riscv/libpico.a /home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/lib/rp2350-riscv/libipv4.a /home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/lib/rp2350-riscv/libbearssl.a -lm -lc -lstdc++ -lc -Wl,--end-group
/home/obijuan/.arduino15/packages/rp2040/tools/pqt-gcc-riscv/4.0.1-8ec9d6f/bin//riscv32-unknown-elf-objcopy -Obinary /home/obijuan/.cache/arduino/sketches/9D0067A39D552051537EA5CF80B2B377/Test1.ino.elf /home/obijuan/.cache/arduino/sketches/9D0067A39D552051537EA5CF80B2B377/Test1.ino.bin
/home/obijuan/.arduino15/packages/rp2040/tools/pqt-python3/1.0.1-base-3a57aed-1/python3 -I /home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/tools/signing.py --mode sign --privatekey /home/obijuan/Arduino/Test1/private.key --bin /home/obijuan/.cache/arduino/sketches/9D0067A39D552051537EA5CF80B2B377/Test1.ino.bin --out /home/obijuan/.cache/arduino/sketches/9D0067A39D552051537EA5CF80B2B377/Test1.ino.bin.signed
/home/obijuan/.arduino15/packages/rp2040/tools/pqt-picotool/4.0.1-8ec9d6f/picotool uf2 convert /home/obijuan/.cache/arduino/sketches/9D0067A39D552051537EA5CF80B2B377/Test1.ino.elf /home/obijuan/.cache/arduino/sketches/9D0067A39D552051537EA5CF80B2B377/Test1.ino.uf2 --family rp2350-riscv --abs-block
RP2350-E9: Adding absolute block to UF2 targeting 0x10ffff00
/home/obijuan/.arduino15/packages/rp2040/tools/pqt-gcc-riscv/4.0.1-8ec9d6f/bin/riscv32-unknown-elf-size -A /home/obijuan/.cache/arduino/sketches/9D0067A39D552051537EA5CF80B2B377/Test1.ino.elf
Sketch uses 64508 bytes (1%) of program storage space. Maximum is 4186112 bytes.
Global variables use 22064 bytes (4%) of dynamic memory, leaving 502224 bytes for local variables. Maximum is 524288 bytes.
"/home/obijuan/.arduino15/packages/rp2040/tools/pqt-python3/1.0.1-base-3a57aed-1/python3" -I "/home/obijuan/.arduino15/packages/rp2040/hardware/rp2040/4.5.2/tools/uf2conv.py" --serial "/dev/ttyACM0" --family RP2040 --deploy "/home/obijuan/.cache/arduino/sketches/9D0067A39D552051537EA5CF80B2B377/Test1.ino.uf2"
Resetting /dev/ttyACM0
Converting to uf2, output size: 189952, start address: 0x2000
Scanning for RP2040 devices
Flashing /media/obijuan/RP2350 (RP2350)
Wrote 189952 bytes to /media/obijuan/RP2350/NEW.UF2
```

Hay muchos parámetros que se pasan, y los paths son larguísimo... Voy a ir desenmarañando un poco todo

Las fuentes se guardan en esta ruta `~/.cache/arduino/sketches/9D0067A39D552051537EA5CF80B2B377/sketch`. Ese número largo es un número único que se genera. Los ficheros que nos encontramos ahí son:

```bash
obijuan@JANEL:~/.cache/arduino/sketches/9D0067A39D552051537EA5CF80B2B377/sketch$ ls
Test1.ino.cpp  Test1.ino.cpp.d  Test1.ino.cpp.o
obijuan@JANEL:~/.cache/arduino/sketches/9D0067A39D552051537EA5CF80B2B377/sketch$
```
* Test1.ino.cpp: Son las fuentes originales, ligeramente modificadas

```cpp
#include <Arduino.h>
#line 1 "/home/obijuan/Arduino/Test1/Test1.ino"
#line 1 "/home/obijuan/Arduino/Test1/Test1.ino"
void setup();
#line 5 "/home/obijuan/Arduino/Test1/Test1.ino"
void loop();
#line 1 "/home/obijuan/Arduino/Test1/Test1.ino"
void setup() {
  pinMode(LED_BUILTIN, OUTPUT);
}

void loop() {
  digitalWrite(LED_BUILTIN, HIGH);                    
}
```

Estos son los comandos ejecutados, sin paths, sin parámetros y sólo dejando lo fundamental

1. riscv32-unknown-elf-g++  Test1.ino.cpp -o /dev/null

Se compila el fichero Test1.ino.cpp, pero no se genera ejecutable, que se envía a /dev/null. Me imagino que simplemente es para comprobar si está todo ok..

2. riscv32-unknown-elf-g++ -c Test1.ino.cpp -o /tmp/2011513287/sketch_merged.cpp

Ahora se compila "de verdad" y se deja en un fichero temporal `sketch_merged.cpp`

3. ctags -u --language-force=c++ -f /tmp/2011513287/sketch_merged.cpp

El comando ctags no se bien lo que hace, pero en cualquier caso añade etiquetas o meta-información en el archivo antes creado (sketch_merged.cpp)

4. python3 signing.py --out 9D0067A39D552051537EA5CF80B2B377/core/Updater_Signing.h

Este comando se usa para firmar. Genera el archivo `Updater_Signing.h` que contiene esto:
```cpp
#define ARDUINO_SIGNING 0
```

5. riscv32-unknown-elf-g++ -c Test1.ino.cpp -o 9D0067A39D552051537EA5CF80B2B377/sketch/Test1.ino.cpp.o

Compilación del sketch

6. riscv32-unknown-elf-g++ -c Test1.ino.cpp -o Test1.ino.cpp.o



🚧 (DEBUG) 🚧
