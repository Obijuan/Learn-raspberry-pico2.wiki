![](https://github.com/Obijuan/Learn-raspberry-pico2/blob/main/wiki/Libro-programando-la-pico-python/Images/portada.jpg)  

Experimentos y pruebas del libro "Programando la Pico: Aprende Electrónica y a programar Python con Raspberry Pi Pico", de José Antonio VVacas y Simon Monk

# 2025-06-07

El libro lo he comprado en Amazon, en este enlace: https://www.amazon.es/dp/173948746X?ref=ppx_yo2ov_dt_b_fed_asin_title

## Capítulo 2

El entorno que usan en el libro es [Thonny](https://thonny.org/). Se puede instalar con `sudo apt install python3-tk thonny`. La versión que tengo instalada es la 4.0.1 (aunque la última, que se instala con pip install, es la versión 4.1.7)

![](https://github.com/Obijuan/Learn-raspberry-pico2/blob/main/wiki/Libro-programando-la-pico-python/Images/ch2-01-thonny-ini.png)  

Para configurarlo para la pico nos vamos a **Tools/Options**...  Se abre el menú de preferencias

![](https://github.com/Obijuan/Learn-raspberry-pico2/blob/main/wiki/Libro-programando-la-pico-python/Images/ch2-02-thonny-configure.png)  

Para configurar micro-python nos vamos a la pestaña de **interpreter** y pinchamos en **Install or update MicroPython**

![](https://github.com/Obijuan/Learn-raspberry-pico2/blob/main/wiki/Libro-programando-la-pico-python/Images/ch2-03-thonny-configure.png)  

Se nos abre una ventana nueva. Ponemos la pico2 en modo **bootloader**. Seleccionamos la **Pico2** y pinchamos en **Install**

![](https://github.com/Obijuan/Learn-raspberry-pico2/blob/main/wiki/Libro-programando-la-pico-python/Images/ch2-04-thonny-configure.png)  

Se comienza la descarga del firmware y su grabación en la pico2

![](https://github.com/Obijuan/Learn-raspberry-pico2/blob/main/wiki/Libro-programando-la-pico-python/Images/ch2-05-thonny-configure-installing.png)  

Al terminar, y si todo ha ido bien, esta es al pantalla que veremos:

![](https://github.com/Obijuan/Learn-raspberry-pico2/blob/main/wiki/Libro-programando-la-pico-python/Images/ch2-06-thonny-configure-installing-done.png)  

Cerramos la ventana y también la de configuración, y nos aparece la ventana principal donde podemos ver que MicroPython aparece en la ventana inferior (la consola)

![](https://github.com/Obijuan/Learn-raspberry-pico2/blob/main/wiki/Libro-programando-la-pico-python/Images/ch2-07-thonny-micropython.png)  

Desde la configuración vamos a cambiar **el tema** para que sea **Dark**:

![](https://github.com/Obijuan/Learn-raspberry-pico2/blob/main/wiki/Libro-programando-la-pico-python/Images/ch2-08-thonny-dark.png)  

Ahora ya podemos probar Micropython. Escrimos es programa en la **consola** (en el intérprete)

```python
from machine import Pin
led = Pin("LED", Pin.OUT)
led.on()
```

¡Se enciende el LED!

La verdad es que para hacer pruebas rápidas mola mucho!!!!

Lo interesante es que se escribe en el **intérprete** interactivo

## Capítulo 3

Seguimos probando ejemplo en la consola

* Ejemplo 1:
```python
>>> from random import randint
>>> randint(1, 6)
5
>>> 
```

* Ejemplo 2:
```python
>>> x = 10
>>> x
10
>>> 
```
* Ejemplo 3:
```python
>>> x + 10
20
>>> x = x + 1
>>> x
11
>>>
```

* Ejemplo 4:

```python
>>> x += 10
>>> x
21
>>> 
```

* Ejemplo 5:

```python
>>> c = 20
>>> f = (c * 9/5) + 32
>>> f
68.0
>>>
```



🚧 (DEBUG) 🚧

