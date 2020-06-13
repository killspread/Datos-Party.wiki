# Breve Descripción del Problema #
Este proyecto se desarrolló bajo un contexto hipotético: el equipo de trabajo fue contratado por un cliente que solicita un videojuego, bajo el nombre de _Datos Party_. Este es un juego familiar, que se puede jugar desde 2 hasta 4 jugadores. Su idea principal es moverse en un tablero de juego, recolectando tantas monedas como pueda, con el objetivo de usarlas para comprar estrellas dentro del juego. La condición que determina al ganador, se basa en la cantidad de monedas y estrellas compradas que cada uno posea, teniendo como prioridad el número de estrellas.


# Diagrama de Clases #
![diagrama](https://user-images.githubusercontent.com/48813191/84559726-71d7f000-acfa-11ea-9ed1-450243f6be96.png)
[lucidchart_invitation](https://app.lucidchart.com/invitations/accept/45e49507-b791-46a7-a9af-bf796c932ed6)  

# Descripción de las estructuras de datos desarrolladas #
Para este proyecto, se le solicitó al equipo de trabajo la implementación de _Tipos de Datos Abstractos_ o ADTs, de los que se especificaba: listas simple y circular, tanto simplemente como doblemente enlazadas. Para esto, se requería una construcción de las estructuras que comenzara desde cero, evitando implementaciones de interfaces o clases ya predeterminadas en los kits de desarrollo de java. 


### Base del desarrollo: memoria dinámica #
Todas las estructuras construídas por el equipo de trabajo se basan en clases que convencionalmente se denominan `Node`, llamados `Square` en este contexto, estos son la base de construcción para memoria dinámica en la que se tiene un dato almacenado, y referencia a los otros nodos con los que se compone una estructura.

Una vez que se estudió y aplicó el concepto de "los espacios en memoria con referencias a otras posiciones" que componen a los nodos, se inició el desarrollo de las estructuras: las listas.

### Listas Enlazadas #
Estas estructuras se desarrollaron al tomar como base los nodos que, tomando las precauciones de accesibilidad necesarias, permitieron la programación de métodos que le facilitan al usuario de estas estructuras la construcción de un conjunto de datos dinámico, es decir, que se puede añadir o remover elementos a este sin que deba crearse un nuevo conjunto de datos, o una nueva reservación de memoria para uno de estos. Algunos de estos métodos utilizan nombres definidos por convención para las listas, como `append()` para añadir elementos al final, `remove()` para remover un elemento, `insert()` para insertar uno en la posición que desee el usuario. Estas estructuras se encargan de controlar las referencias a las direcciones en memoria, para que así se logren utilizar de forma sencilla y concisa tal como se haría con las ya existentes en las librerías de Java. Consecuentemente, se describe brevemente las variantes de listas que se implementaron en este proyecto.

### Lista Simplemente Enlazada #
La forma más básica de estas listas. Se puede recorrer y acceder a los datos en un único sentido, pues los nodos que utiliza mantienen solo una referencia a otro de ellos, para cada dato que se añada. Tiene referencia directa únicamente a la _cabeza_ de la estructura.

### Lista Doblemente Enlazada #
Muy similar a la anterior, varía en que esta se puede recorrer y acceder en ambos sentidos, sus nodos tienen la característica de mantener referencias en ambas direcciones, para todos los datos añadidos. Tiene referencia directa a la _cabeza_ y la _cola_ de la estructura.

### Lista Circular Simple #
Una implementación casi idéntica a la lista simple, con la diferencia de que esta puede recorrerse continuamente en el mismo único sentido, ya que, como su nombre infiere, se toma el primer elemento añadido (o cabeza) como el siguiente en referencias posicionales del último añadido (la cola).

### Lista Circular Doble #
Manteniendo el patrón descrito hasta esta sección, esta funciona de forma similar a la Circular Simple. Varía en que esta puede recorrerse continuamente en ambos sentidos, se categoriza como la estructura más compleja de las implementadas, por la manera en que los nodos de la lista deben mantener referencias entre sí.  
  
A continuación, una representación del tablero conformado por listas utilizado en el proyecto.
![tablero](https://user-images.githubusercontent.com/48813191/84559788-07737f80-acfb-11ea-9524-a77211b2acfa.png)


### Destacado: Lista como superclase #
Para simplificar la implementación de estas estructuras, dado que consisten de diferentes tipos, se decidió crear la clase `List` que funge como la superclase de las listas mencionadas anteriormente. Esto tuvo dos utilidades: se redujo el duplicado de bloques de código que funcionaban de la misma forma en los diferentes algoritmos de las listas, y le permitió al equipo de trabajo considerar todas las instancias de las estructuras como subtipos/heredados de la clase `List`.  

# Descripción detallada de los algorimos desarrollados
### Método move (Clase GameBoardController)  
Este método se encarga de la mayoría de la lógica del juego. Se llama al darle click al botón move en la interfaz de GameBoard. El siguiente bloque de código toma al jugador actual del array de jugadores con el índice `currentPlayer`(atributo de la clase). El primer if se corre siempre que al jugador le quede movimiento disponible (cada click al botón move avanza solo un espacio), y hace varios chequeos de condiciones.  
La primera condición `if (this.currentMove == 1)` se da cuando el jugador está en el penúltimo cuadro antes de terminar su movimiento, y esa posición se guarda por si cae en un espacio donde haya otro jugador, se active un duelo, pierda y haya que devolverlo a la casilla anterior.  
La condición `if (player.getPosition().getPathLink() != null && !player.getPathChanged())` verifica si el jugador está en una celda que se conecta a un camino alternativo y si no ha cambiado recientemente de camino. Si es así, se activa un método que le pregunta si desea cambiar de lugar y lo cambia de posición de ser así. Se verifica si no ha cambiado de camino recientemente ya que si el jugador se encuentra en un camino alternativo y llega al punto de regreso al camino principal, no se le pregunta si quiere cambiar o no, ya que está obligado a volver.  
La condición `else if (player.getBackwards())` verifica un atributo del jugador que indica si está caminando hacia atrás, es decir, si se mueve con getPrev. Esto solo se da en listas doblemente enlazadas.  
El `else` lo cambia de posición a la siguiente celda como se haría normalmente.  
Por último, se le resta uno al movimiento.
```Player player = this.playerArray[currentPlayer];
        if (this.currentMove >= 1) {
            if (this.currentMove == 1) {
                Square prevSquare = player.getPosition();
            }
            if (player.getPosition().getPathLink() != null && !player.getPathChanged()) {
                this.pathSel(player);
            }
            else if (player.getBackwards()) {
                player.setPosition(player.getPosition().getPrev());
                player.setPathChanged(false);
            }
            else {
                player.setPosition(player.getPosition().getNext());
                player.setPathChanged(false);
            }
            this.currentMove--;
        }
```  
El siguiente bloque se realiza una vez que el jugador se ha movido una celda. Obtiene la fila y la columna del Square (nodo) en el que se movió, para mover su imagen asociada en el gridPane que representa el tablero principal. Es importante remover primero la imagen antes de colocarla otra vez, ya que si no se hace esto, se produce un error ya que no se puede agregar la misma imagen dos veces.  
Se actualiza la label que muestra el movimiento restante.  
Se chequea si el jugador está en la misma casilla que una estrella, y si lo está, ejecuta un método para preguntarle si la desea comprar o no (si tiene las monedas suficientes).  

``` int row = player.getPosition().getRow();
        int col = player.getPosition().getCol();
        this.boardGrid.getChildren().remove(this.imageArray[currentPlayer]);
        this.boardGrid.add(this.imageArray[currentPlayer], col, row);

        rollLabel.setText(Integer.toString(currentMove));

        if (this.star.getPosition() == player.getPosition()) {
            this.starBuy(player, currentPlayer);
        }
```  
La siguiente porción del código se hace si el jugador ya llegó a la última casilla. El botón de move se oculta (en realidad se le asigna una posición fuera de la ventana posible).  
Se debe hacer un chequeo para saber si el jugador cayó en una celda donde otro jugador está, para activar un duelo (al momento de redactar esta documentación, falta hacer la llamada en el código):
Se hace un switch, cuyos casos son los diferentes tipos de Squares en el tablero. Los Squares con valor de `data = 1` son neutrales por lo que no se verifican. Los `data = 2` le dan tres monedas al jugador, y los `data = 3` le quitan tres monedas. Los Squares con `data = 4` son casillas de eventos.  
Si el jugador cae en 2 o 3, se llama a un método que le enseña una ventana donde le avisa lo que sucedió, con un método true or false (gana o pierde). Se actualiza el valor del atributo coins del jugador, y también se actualiza el valor del TextField correspondiente al jugador en la interfaz para mostrar sus nuevas monedas.  
Si el jugador cae en una casilla de valor 4, se llama al método que activa un evento de la pila de eventos, y se chequea si al agarrar este evento de la pila está vacía, para así volver a barajar los eventos.  
  
Luego, se chequea si el jugador actual es el último, para así chequear: si esta es la última ronda se termina el juego y se muestran los jugadores (falta agregarlo código al momento de la redacción), y si no, se resetea el índice del jugador actual a 0 (el primer jugador), se suma uno a las rondas jugadas y se juega un minijuego (falta implementación).  
Y  si el jugador actual no es el último, simplemente se aumentan en uno las rondas jugadas y el índice para el siguiente jugador.  
  
Por último, el botón de roll se trae a la ventana.
```if (this.currentMove == 0) {
           this.moveButton.setLayoutY(-100);

           //TODO duel check

           switch (player.getPosition().getData()) {
               case 2:
                    this.changeCoins(true);
                    player.updateCoins(3);
                    this.coinsArray[this.currentPlayer].setText(Integer.toString(player.getCoins()));
                    break;
               case 3:
                    this.changeCoins(false);
                    player.updateCoins(-3);
                    this.coinsArray[this.currentPlayer].setText(Integer.toString(player.getCoins()));
                    break;
               case 4:
                   this.eventSelecter(currentPlayer);
                   this.checkLength();
                   break;
            }
            if (this.currentPlayer == this.numberOfPlayers - 1) {
                if (this.roundsPlayed == this.numberOfRounds) {
                    //TODO Finish game, show reward scene
                }
                else {
                    this.currentPlayer = 0;
                    this.roundsPlayed++;
                    //TODO play minigame
                    this.roundsText.setText(Integer.toString(this.roundsPlayed));
                }
            }
            else {
                this.currentPlayer++;
            }
            this.playerText.setText(this.playerArray[currentPlayer].getName());
            this.rollButton.setLayoutY(36);
        }
```  
  
### Método positionStar (Clase Star)
Primero se checkea el atributo de la estrella para saber si ya ha sido posicionada la primera vez, esto porque existe una restricción para posicionar la estrella la primera vez. Se consiguen dos números random que son el path al que entrará la estrella y el nodo en el cual se posicionará. El primer número es usado en un array que contiene los 5 caminos, el segundo numero es usado para conseguir un “índice” dentro del length del camino escogido. Luego al conseguir este nodo, se lo colocamos en el atributo de posición a la estrella.  
  
### Método stealStar (Clase GameBoardController)
Es un evento el cual es activado por un jugador que cae en una casilla amarilla, el atributo “currentPlayer” es enviado como parámetro, para que luego podamos escoger el jugador que activo el evento. Se hace un check para saber si al menos uno de los jugadores tiene una estrella para ser robada. Si este check se pasa, seleccionamos de manera aleatoria a uno de los jugadores que tiene al menos una estrella, después de esto se abrirá una de dos ventanas dependiendo de si existe un jugador con al menos una estrella o si ningún jugador tiene estrellas.  

### Método teleport (Clase GameBoardController)
Este algoritmo es muy parecido al de la estrella, solo que no existe la restricción para ser posicionada, además se le pide al jugador que si entra en uno de los caminos donde el puede escoger la dirección, es decir, entra a una de las listas doblemente enlazadas, el debe escoger la dirección que desea tomar.
  
### Método donateCoins (Clase GameBoardController)
Es un evento el cual es activado por un jugador que cae en una casilla amarilla, este algoritmo primero checkea si la mitad de las monedas del jugador es mayor al numero de jugadores menos uno. Esto para saber si es posible que el jugador pueda donar monedas o no, lo cual abrirá una de las dos ventanas según esta posibilidad. Después de esto seleccionamos un numero random y checkeamos si es posible que esta sea divido equitativamente entre el resto de los jugadores y sino, entra a un while del cual saldrá cuando se consiga un numero divisible entre los jugadores a los que se les donara monedas. Después se le dará la cantidad respectiva de monedas a cada jugador.  

# Problemas encontrados en forma de bugs en Jira (detallando cualquier problema que no se haya podido resolver en el proyecto) #
Durante el desarrollo del trabajo, utilizando github como la herramienta de control de versiones, se decidió utilizar el archivo `.gitignore` que se encarga de ignorar directorios o extensiones específicas a la hora de cargar un proyecto a la nube, y comparar estos cambios con los repositorios locales. Se utilizó una plantilla generada por el sitio [gitignore.io](https://www.toptal.com/developers/gitignore/api/intellij) para ignorar los archivos relacionados a _IntelliJ_, el IDE que se utilizó en común por los integrantes del equipo a la hora de utilizar aplicaciones de java para resolver el problema. Más adelante, este archivo provocó  un problema de compatibilidad con los repositorios, que al intentar solucionar, se dañaron los archivos `.iml` de la construcción del proyecto local en cada copia clonada de este proyecto, por lo que se le dio una solución temporal al revertir el cambio en la rama `master` y clonando el repositorio en un directorio nuevo. No se logró implementar el `.gitignore` con la totalidad de sus funciones, ya que este siguió considerando los directorios de Datos-Party/out/ al comparar las diferentes copias clonadas.


# Lecciones aprendidas: recomendaciones para futuros proyectos con respecto al trabajo realizado #
Durante el desarrollo de este proyecto, el equipo manejó la distribución de tareas en la plataforma de Jira Software, con esta, se logró cuantificar la pérdida de presición que hay al definir una fecha tentativa para un _sprint_ de tareas, gracias a las gráficas que esta herramienta presta a sus usuarios para comparar los datos tentativos contra los reales a lo largo de un _sprint_.


Los integrantes del equipo de trabajo evidenciaron un aumento de su eficiencia al trabajar en conjunto para las tareas que lo ameritaron, optando por esa opción en lugar de la división individual de estas.
Un aprendizaje importante fue la implementación de archivos `.fxml` como el contenedor principal de los componentes de una GUI, en lugar de generarlos con el código de los archivos `.java`. Con este aspecto también se logró profundizar el concepto del Modelo-Vista-Controlador (_MVC_).


Se logró abordar de forma más completa el concepto de las historias de usuario al ponerlas en práctica con el caso solicitado.


Sobre las habilidades y campos de preferencia que tiene el equipo, se favoreció la retroinspección de lo que cada integrante prefiere hacer al desarrollar un proyecto, esto de utilizó en favor del equipo, ya que primero se dedicó tiempo a lo que cada integrante gustaba en programar, posteriormente se mezclaron las tareas entre los ámbitos de la lógica, las vistas de la GUI y la implementación de estructuras para que el aprendizaje adquirido se mantuviera parejo entre los integrantes del equipo.