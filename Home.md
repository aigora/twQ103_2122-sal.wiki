# SAL
## Bienvenido a SAL, el juego del momento.
### Utilice su habilidad e intuición para lograr SALir.

El objetivo de nuestro juego es simple, entretener.

Eso sí, una vez usted tome la decisión de empezar a jugar, no nos hacemos cargo de las consecuencias.

El programa sigue el siguiente algoritmo:

![](https://github.com/aigora/twQ103_2122-sal/blob/master/imagenes/diagramaDeflujo.png)
 
Al abrir el programa, podrá observar el menú de inicio con tres opciones:

![](https://github.com/aigora/twQ103_2122-sal/blob/master/imagenes/menuinicio.jpg)

1. Registrarse.
Si es nuevo en esta experiencia, cree un nuevo usuario con su correo electrónico y contraseña. Sus datos como nuevo usuario se guardarán en un fichero llamado "exitj.txt"

2. Iniciar sesión.
Si no es la primera vez que juega con nosotros, puede iniciar sesión en una cuenta existente. Consultaremos nuestro fichero llamado "exitj.txt" para comprobar la existencia de su cuenta (gracias a la librería "string.h"), si coinciden los datos, podrá comenzar a jugar. En caso contrario, se le denegará el paso y volverá al menú de inicio.

![](https://github.com/aigora/twQ103_2122-sal/blob/master/imagenes/iniciodesesionfallido.jpg)

3. Salir del juego.

Comienza el juego.
Puede elegir entre jugar solo o en equipo.

También puede medir su valentía en diferentes niveles de dificultad, desde el Fácil hasta el Difícil.






Cada nivel está programado mediante una función void, que invocaremos en el main.

![](https://github.com/aigora/twQ103_2122-sal/blob/master/imagenes/funciones.jpg)

En el nivel Fácil poseerá 5 vidas, mientras que si aumenta la dificultad las oportunidades se reducen a 3.

![](https://github.com/aigora/twQ103_2122-sal/blob/master/imagenes/niveles.jpg)


Si consigue sobreponerse a nuestras pruebas, podrá regresar al menú de inicio, sino permanecerá aquí para SIEMPRE.


