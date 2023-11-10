# SENSOR DE COLOR EV3
## ESTRUCTURA DEL SENSOR
El sensor de color ev3 tiene 2 partes fundamentales: una foto resistencia y un led.

En este caso la foto resistencia funciona como receptor y el led como un emisor y funciona al detectar el porcentaje de luz reflegada que rebota sobre una superficie.
![](https://www.electricbricks.com/images/45506-1.png)
## FUNCION DEL SENSOR DE COLOR

es un sensor digital que puede detectar el color o la intensidad de la luz que ingresa por la pequeña ventana de la cara del sensor. El sensor puede detectar siete colores diferentes: negro, azul, verde, amarillo, rojo, blanco y marrón.
Para programarlo en bloque se encuentra en la paleta amarilla como todos los sensores
## PROGRMACION DEL SENSOR EV3

Y en paython se tiene q descargar en visual studio una libreria python y una libreria ev3

Una pagina que sirve mucho para usar el sensor de color en python y los sensores en general es:

https://pybricks.com/ev3-micropython/ev3devices.html#pybricks.ev3devices.ColorSensor.color

Hay que establecerlo como un sensor.Por ejemplo:

 sensor_de_color = ColorSensor(S2)

en la parte de  Create your objects here.

## DIFERENTES FORMAS DE INVOCARLO

color():
Mide el color de una superficie.
Devuelve : Color.BLACK, Color.BLUE, Color.GREEN, Color.YELLOW, Color.RED, Color.WHITE, Color.BROWN o nada.
ambient()
Mide la intensidad de la luz ambiental.
devuelve : Intensidad de la luz ambiental, que oscila entre 0 (oscuro) y 100 (brillante).
reflection()
Mide el reflejo de una superficie utilizando una luz roja.
devuelve : Reflexión, desde 0 (sin reflexión) hasta 100 (alta reflexión).
rgb()
Mide el reflejo de una superficie usando una luz roja, verde y luego azul.

devuelve : Tupla de reflexiones para luz roja, verde y azul, cada una con un rango de 0,0 (sin reflexión) a 100,0 (alta reflexión).

EJEMPLOS
*  `if color == Color.BLUE:`

      `ev3.speaker.say('blue')`

      `belt_motor.run_target(500, 10)`

*  `elif color == Color.GREEN:`

      `ev3.speaker.say('green')`

      `belt_motor.run_target(500, 132)`

*  `elif color == Color.YELLOW:`

      `ev3.speaker.say('yellow')`

      `belt_motor.run_target(500, 360)`

*  `elif color == Color.RED:`

      `ev3.speaker.say('red')`

      `belt_motor.run_target(500, 530)`




     







 
