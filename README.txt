===============================================================================
===============================================================================
      ____       _      _       ____                            __     _____ 
     | __ ) _ __(_) ___| | __  / ___| __ _ _ __ ___   ___  ___  \ \   / /_ _|
     |  _ \| '__| |/ __| |/ / | |  _ / _` | '_ ` _ \ / _ \/ __|  \_\ /_/ |_| 
     | |_) | |  | | (__|   <  | |_| | (_| | | | | | |  __/\__ \   \ V /  | | 
     |____/|_|  |_|\___|_|\_\  \____|\__,_|_| |_| |_|\___||___/    \_/  |___|
              By Grupo 24 TLP 2026-2 UnalMed Games

===============================================================================
===============================================================================

BrickGamesVI reúne en un solo paquete todo el recorrido del ecosistema 
BrickScript, traduciendo juegos definidos en archivos .brick a JSON y e
jecutándolos en Tkinter con retrocompatibilidad entre las versiones clásicas,
las nuevas ediciones ampliadas y el combate de tanques.

ENLACE A VIDEOPRUEBA DEL PAQUETE COMPLETO: https://youtu.be/1fF0Esk9SD8

================================= Instalación =================================

Para jugar necesitas contar con Python 2.7 (no es compatible con Python 3 o 
superior) y tener habilitada la librería gráfica Tkinter (en Windows suele 
requerir que el componente Tcl/Tk esté incluido en tu instalador de Python 2.7,
y en Linux instalar el paquete correspondiente como python-tk); puedes 
comprobarlo ejecutando python -c "import Tkinter; print 'Tkinter listo'" en la 
terminal y luego ubicar la carpeta del proyecto en tu equipo. El paquete tiene
un peso aproximado de 628kb o 0.63mb, por lo que se puede almacenar incluso en 
un disquete de 3.5 pulgadas y 1.44mb (Hardware usado universalmente para el 
almacenamiento a finales de los 80s y en los 90s).

================================== Ejecución ==================================

Abre la consola en la carpeta del proyecto, ejecuta ./jugar y, cuando aparezca
el menú con los 5 juegos en orden alfabético, selecciona el que quieras 
escribiendo su número (1–5) o su nombre para que el sistema lo compile y abra 
la ventana del juego.

El sistema de audio se controla directamente desde la interfaz en Tkinter 
mediante un botón de ON / OFF que permite activar o desactivar la música en 
cualquier momento durante la partida. Solo las tres versiones nuevas 
(Tetris Reborn, Snake Evolved y Brick Tanks) cuentan con música integrada;
las versiones originales no tienen música.

=============================== Snake (Original) ==============================

                      /^\/^\           ____              _        
                     _|__|  O|        / ___| _ __   __ _| | _____ 
            \/     /~     \_/ \       \___ \| '_ \ / _` | |/ / _ \
             \____|__________/  \      ___) | | | | (_| |   <  __/
                    \_______      \   |____/|_| |_|\__,_|_|\_\___|
                            `\     \                 \
                              |     |                  \
                             /      /                    \
                            /     /                       \\
                          /      /                         \ \
                         /     /                            \  \
                       /     /             _----_            \   \
                      /     /           _-~      ~-_         |   |
                     (      (        _-~    _--_    ~-_     _/   |
                      \      ~-____-~    _-~    ~-_    ~-_-~    /
                        ~-_           _-~          ~-_       _-~
                           ~--______-~                ~-___-~

Lore
Eres una pequeña Anaconda llamada Mapari, vives en medio de inmensidad de 
la Selva Amazónica y tu misión es comer la mayor cantidad de frutas
para crecer y convertirte en el reptil más grande y voraz de toda la Selva.

¿De qué va el juego?
Consiste en guiar a una serpiente a través de un tablero cerrado para que coma
los objetivos que van apareciendo. Cada vez que se alimenta, su cuerpo crece 
y aumenta el reto de esquivar sin chocar.

Cómo jugar
- Controles: Usa las flechas direccionales para cambiar la dirección del 
movimiento de la serpiente en la cuadrícula.
- Dinámica: Recoge las frutas evitando chocar contra los límites del tablero o 
contra el propio cuerpo de la serpiente, ya que un impacto termina la partida.

================================= Snake Remake ================================
              
  ____                      _                          . .
 |  _ \ ___ _ __ ___   __ _| | _____                   `.  \  
 | |_) / _ \ '_ ` _ \ / _` | |/ / _ \                    \  \
 |  _ <  __/ | | | | | (_| |   <  __/                     .  \
 |_| \_\___|_| |_| |_|\__,_|_|\_\___|                     :   .
                                                          |    .
                                                          |    :
                                                          |    |
          ..._  ___                                       |    |
         `."".`''''""--..___                              |    |
         ,-\  \             ""-...__         _____________/    |
         / ` " '                    `""""""""                  .
         \                                                      L
         (>                                                      \
        /                                                         \
        \_    ___..---.                                            L
          `--'         '.                                           \
                         .                                           \_
                        _/`.                                           `.._
                     .'     -.                                             `.
                    /     __.-Y     /''''''-...___,...--------.._            |
                   /   _."    |    /                ' .      \   '---..._    |
                  /   /      /    /                _,. '    ,/           |   |
                  \_,'     _.'   /              /''     _,-'            _|   |
                          '     /               `-----''               /     |
                          `...-'                                       `...-'

Lore
Mapari luego de una inmensa busqueda de comida descubre nuevos tipos de frutas, 
desde frutas que le envenenan, hasta frutas que le dan invulnerabilidad. Mapari
ádemas en su aventura encuentra extrañas partes de la selva, donde siente que su 
cuerpo se vuelve triangular, también otras partes donde pareciera que toma la 
forma de un loco felino de arcoíris, adicionalmente teniendo que enfrentar la
espesa neblina del Amazonas.

¿De qué va el juego?
Lleva el clásico Snake a distintos niveles de dificultad (Baby, Entusiasta y 
Nyan Cat) con cambios de ritmo, formas geométricas para el cuerpo de la 
serpiente, penalizaciones más exigentes y elementos especiales en el mapa 
como frutas venenosas, nubes obstáculo y un Power-Up de supervivencia.

Cómo jugar
- Controles: Usa las flechas direccionales para dirigir la serpiente por la
cuadrícula.
- Dinámica y Power-Ups: Adapta tu ritmo según el nivel activo:
- Power-Up "No Morir": fruta especial que otorga invulnerabilidad temporal 
durante un tiempo definido en segundos, permitiéndote atravesar riesgos que 
normalmente te castigarían o eliminarían mientras el efecto esté activo.
- Riesgos y obstáculos: según el nivel, las frutas venenosas aplican 
penalizaciones, mientras que chocar contra nubes obstáculo puede hacerte 
perder todos los puntos (o provocar game over si ya no tienes puntos). 
En el nivel Nyan Cat, el ritmo se acelera y la serpiente cambia su 
apariencia visual con cabeza especial y cola multicolor.

==================================== Tanks =====================================
                            _____           _        
                           |_   _|_ _ _ __ | | _____ 
                             | |/ _` | '_ \| |/ / __|
                             | | (_| | | | |   <\__ \
                             |_|\__,_|_| |_|_|\_\___/
         |\                |\                |\                |\
         || .---.          || .---.          || .---.          || .---.
         ||/_____\         ||/_____\         ||/_____\         ||/_____\
         ||( '.' )         ||( '.' )         ||( '.' )         ||( '.' )
         || \_-_/_         || \_-_/_         || \_-_/_         || \_-_/_
         :-"`'V'//-.       :-"`'V'//-.       :-"`'V'//-.       :-"`'V'//-.
        / ,   |// , `\    / ,   |// , `\    / ,   |// , `\    / ,   |// , `\
       / /|Ll //Ll|| |   / /|Ll //Ll|| |   / /|Ll //Ll|| |   / /|Ll //Ll|| |
      /_/||__//   || |  /_/||__//   || |  /_/||__//   || |  /_/||__//   || |
      \ \/---|[]==|| |  \ \/---|[]==|| |  \ \/---|[]==|| |  \ \/---|[]==|| |
       \/\__/ |   \| |   \/\__/ |   \| |   \/\__/ |   \| |   \/\__/ |   \| |
       /\|_   | Ll_\ |   /|/_   | Ll_\ |   /|/_   | Ll_\ |   /|/_   | Ll_\ |
       `--|`^"""^`||_|   `--|`^"""^`||_|   `--|`^"""^`||_|   `--|`^"""^`||_|
          |   |   ||/       |   |   ||/       |   |   ||/       |   |   ||/
          |   |   |         |   |   |         |   |   |         |   |   |
          |   |   |         |   |   |         |   |   |         |   |   |
          |   |   |         |   |   |         |   |   |         |   |   |
          L___l___J         L___l___J         L___l___J         L___l___J
           |_ | _|           |_ | _|           |_ | _|           |_ | _|
          (___|___)         (___|___)         (___|___)         (___|___)
           ^^^ ^^^           ^^^ ^^^           ^^^ ^^^           ^^^ ^^^

Lore
¡La guerra continua! Es 1918 y eres el comandante de una división de tanques, 
debes avanzar hasta la gran ciudad del imperio por los campos y llevar a 
cabo el asedio, el imperio se caracteriza por llevar una gran producción de 
tanques, incluso las malas bocas hablan de un tal Final Boss, un mega tanque
construído en las fabricas ocultas de la gran ciudad del imperio enemigo.

¿De qué va el juego?
Es un juego de combate en cuadrícula donde controlas un tanque con puntos de
resistencia frente a distintos tipos de tanques enemigos y obstáculos, hasta
alcanzar el puntaje necesario para enfrentar a un Final Boss de gran tamaño 
y alta resistencia.

Cómo jugar
Controles: Usa las flechas direccionales para mover tu tanque por la 
cuadrícula y presiona Espacio para disparar proyectiles.

- Dinámica y Power-Ups: Avanza por la cuadrícula evitando los muros de la ciudad, 
dispara para destruir obstáculos y eliminar enemigos, y vigila tu resistencia 
ante los ataques rivales. En el campo pueden aparecer distintos tanques enemigos
con diferentes colores, cada uno asociado a variaciones en su resistencia y
habilidades, además del Power-Up de martillo amarillo, que al recogerlo recupera 
vida para mantenerte en combate. Al llegar al puntaje objetivo, se activa el 
enfrentamiento contra el Final Boss, una entidad mayor con más resistencia 
y daño; acierta tus disparos hasta derrotarlo para ganar la partida.

=============================== Tetris (Original) ==============================

         @\_______/@
        @|XXXXXXXX |.
       @ |X||    X |  .
      @  |X||    X |     .                   _____    _        _     
     @   |XXXXXXXX |        .               |_   _|__| |_ _ __(_)___
    @    |X||    X |           v              | |/ _ \ __| '__| / __|
   @     |X||   .X |              .           | |  __/ |_| |  | \__ \
  @      |X||.  .X |                 .        |_|\___|\__|_|  |_|___/   
 @      |%XXXXXXXX%||                   .
@       |X||  . . X||                      .
        |X||   .. X||                          v  . @     @
        |X||  .   X||.                              ||====%
        |X|| .    X|| .                             ||    %
        |X||.     X||   .                           ||====%
       |XXXXXXXXXXXX||     .                        ||    %
       |XXXXXXXXXXXX||         .                 .  ||====% .
       |XX|        X||                .        .    ||    %  .
       |XX|        X||                   .          ||====%   .
       |XX|        X||              .          .    ||    %     .
       |XX|======= X||============================+ || .. %  ........
===== /            X||                              ||    %
                   X||                              ||    %

Lore
Eres un maestro constructor, el dia de hoy tu misión es simple,
ordenar las piezas de manera correcta para que tu proyecto de puente
pueda llevarse a cabo, eliminando paredes innecesarias, pero evitando llegar tan 
arriba, el puente podría caer.

¿De qué va el juego?
Es la experiencia clásica de acomodar bloques que caen dentro de una cuadrícula. 
El objetivo es completar líneas horizontales sin huecos para despejarlas, 
sumar puntos y evitar que las piezas se acumulen hasta la parte superior del tablero.

Cómo jugar
- Controles: Usa las flechas direccionales para desplazar, orientar y gestionar la 
caída de las piezas en el tablero.
- Dinámica: Observa la forma de cada pieza entrante, encájala en la cuadrícula y 
limpia líneas completas antes de que se agote el espacio vertical.

================================= Tetris Reborn ================================

                                   T       ____      _                      
                                  ( )     |  _ \ ___| |__   ___  _ __ _ __  
                                  <==>    | |_) / _ \ '_ \ / _ \| '__| '_ \ 
                                   FJ     |  _ <  __/ |_) | (_) | |  | | | |
                                   ==     |_| \_\___|_.__/ \___/|_|  |_| |_|
                                  J||F
                                  F||J
                                 /\/\/\
                                 F++++J
                                J{}{}{}F         .
                             .  F{}{}{}J         T
                  .          T J{}{}{}{}F        ;;
                  T         /|\F \/ \/ \J  .   ,;;;;.
                 /:\      .'/|\\:========F T ./;;;;;;\
               ./:/:/.   ///|||\\\""""""" /x\T\;;;;;;/
              //:/:/:/\  \\\\|////..[]...xXXXx.|====|
              \:/:/:/:T7 :.:.:.:.:||[]|/xXXXXXx\|||||
              ::.:.:.:A. `;:;:;:;'=====\XXXXXXX/=====.
              `;""::/xxx\.|,|,|,| ( )( )| | | |.=..=.|
               :. :`\xxx/(_)(_)(_) _  _ | | | |'-''-'|
               :T-'-.:"":|"""""""|/ \/ \|=====|======|
               .A."""||_|| ,. .. || || |/\/\/\/ | | ||
           :;:////\:::.'.| || || ||-||-|/\/\/\+|+| | |
          ;:;;\////::::,='======='============/\/\=====.
        :;:::;""":::::;:|__..,__|===========/||\|\====|
        :::::;|=:::;:;::|,;:::::         |========|   |
        ::l42::::::(}:::::;::::::________|========|___|__ ___ ____ _

Lore
Luego de tu éxito con el puente, eres contratado por el Tsar Iván el 
terrible, tu misión esta vez, sera construir una gran Catedral en el 
centro de Moscú, Iván quiere un edificio multicolor, pero tampoco quiere
gastar demasiado en la construcción, por lo tanto debes eliminar muros 
innecesarios para la construccíón, Iván te enviara ayudas si logras avanzar
correctamente, pero Iván es despiadado, así que ten cuidado.

¿De qué va el juego?
Retoma la jugabilidad clásica de Tetris y la expande con mayor variedad 
visual y estratégica: nuevas figuras, rotaciones completas de 4 estados 
sin saltos antinaturales, colores definidos por tipo de pieza, 
selección ponderada por probabilidad y la aparición de Power-Ups 
sorpresa.

Cómo jugar
- Controles: Usa las flechas direccionales para mover y ajustar las piezas 
en la cuadrícula.
- Dinámica y Power-Ups: Limpia líneas horizontales para sumar puntaje y ten
en cuenta las distintas probabilidades de aparición de cada figura. Los 
Power-Ups funcionan como un elemento sorpresa: pueden aparecer en partida,
y limpiar tres filas otorga una alta probabilidad de obtener uno para darle
un giro a la situación en el tablero.

================================================================================

Gracias por jugar BrickGamesVI, una compilación pensada para revivir el estilo 
clásico en cuadrícula utiliza distintas mecánicas y modos bajo un mismo 
lenguaje y motor.
