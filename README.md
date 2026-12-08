![MEOWCORE: Dispensador de alimento para mascotas](https://raw.githubusercontent.com/zonfriq/zonfriq/d0674320baa77bd6dd269ae9efeffa39ccdb4d64/docs/portadas/meowcore.webp)

# MEOWCORE

Un dispensador con carcasa inspirada en el horno de Minecraft. El alimento baja desde un depósito y sale cuando el mecanismo abre la compuerta.

## Montaje

- **Arduino Uno:** recibe la orden del pulsador y mueve el servomotor.
- **Reloj DS3231 y pantalla OLED SH1106:** el reloj lleva la hora y la pantalla muestra el estado.
- **Servo MG995, disco y varilla:** convierten el giro del motor en la apertura y el cierre de la aleta.

## Cómo se usa

El pulsador estaba programado para iniciar el ciclo manual. En la versión de banco, el reloj mostraba la hora y un temporizador de 30 segundos activaba la compuerta. Ese intervalo era solo de prueba, no un horario de alimentación.

## Qué se probó

La aleta se ajustó para que volviera a su sitio sin rozar los bordes. El informe registra una revisión con sensor reflectivo y aviso sonoro. No se midió el peso de cada porción ni su variación entre ciclos.

## Pines y dependencias del sketch

- **Servo MG995:** señal en D8. **Pulsador:** D7.
- **DS3231 y OLED:** bus I²C del Arduino Uno (SDA A4 y SCL A5); el sketch usa la dirección `0x3C` para la pantalla.
- **Bibliotecas:** `RTClib`, `Servo` y una versión compatible con el encabezado `Adafruit_SH1106.h`.

Para abrirlo en Arduino IDE, guardá el archivo como `meowcore/meowcore.ino`. Probá el ciclo con el depósito vacío primero y revisá el punto neutro del servomotor antes de cargar alimento. El sketch publicado corresponde a la prueba de banco con reloj, pantalla y pulsador; no es el código de la revisión con sensor reflectivo.

## Documentación

[Ver la ficha técnica en PDF](documentacion.pdf)

## Sketch de Arduino

[meowcore.ino](meowcore.ino)

<!-- Créditos del montaje: Montaje en equipo. El [dispensador de SalvaTronic12](https://github.com/SalvaTronic12/Dispensador-de-comida-automatica-) se consultó como referencia. -->
