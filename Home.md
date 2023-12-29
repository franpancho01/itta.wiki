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

## CARACTERISTICAS:
El EV3 Color Sensor es un sensor óptico que se utiliza para detectar colores y tonos. El sensor funciona utilizando una luz LED que ilumina el objeto que se va a detectar. Luego, el sensor mide la cantidad de luz reflejada y utiliza esta información para determinar el color o tono del objeto.

El sensor está diseñado para ser fácil de usar y se puede controlar de varias maneras diferentes. Por ejemplo, se puede programar en el software EV3 para que detecte colores específicos y tome acciones en consecuencia. También se puede controlar directamente a través del control remoto EV3 incluido en el kit. Esto permite a los usuarios controlar el sensor de forma manual, lo que es útil para proyectos en los que se necesita una respuesta rápida del sensor.


El sensor tiene una serie de características adicionales que lo hacen adecuado para proyectos de robótica avanzados. Por ejemplo, tiene una función de calibración que permite al sensor adaptarse a diferentes niveles de luz y colores. También tiene una función de luz ambiental que permite al sensor detectar la luz ambiente y ajustar su sensibilidad en consecuencia.





     







 
