# Introducció
El treball que s'havia de fer, era principalment treballar amb el motor de jocs web phaser. Els objectius principals del joc, a part d'implementar el que ja teníem fet d'altres pràctiques a phaser, era dissenyar i implementar un nou mode de joc infinit, implementar una taula de puntuacions on es vegi qui són els millors resultats, i poder guardar i carregar una partida anterior.

# Descripció del disseny de joc
Els canvis més rellevants en el menú principal, són els següents:
- S'ha afegit una taula de puntuacions per veure el rànquing.
- Si entrem a Jugar, ara es demana al jugador dues coses; el mode que vulgui jugar, i el nom del jugador, ja que les puntuacions es guarden amb el nom que l'usuari insereixi
- A les opcions es poden modificar els paràmetres de dificultat. Tant del mode 1 com del mode 2
- Finalment, a l'opció de partides, el jugador pot tornar a una partida que hagi guardat amb anterioritat. Es pot guardar la partida en tot moment mentre l'usuari està jugant.

# Descripció de les parts més rellevants de la implementació
A part de la implementació en phaser, les parts més importants del programa, són:
- Fer visible un gran nombre de cartes: El mode 2 feia que la pantalla tingues moltes més cartes que a les pràctiques anteriors, per tant, s'havia de fabricar més cartes i afegir-les amb la resta. Un problema que sorgia, era que les cartes se sortien de la pantalla, en conseqüència, havíem de calcular la mida que podria tenir cada carta, el nombre de cartes que pot haver-hi en una fila, i la longitud que hi ha entre aquestes, per poder fer bé la implantació de l'escena.

- A l'hora d'afegir el segon mode, s'havia de diferenciar quin és el mode escollit pel jugador. Per això, s'utilitza sessionStorage, que guarda aquesta informació. També s'havia de canviar la quantitat de cartes que es veu per pantalla, ja que depenent de la dificultat, aquestes aniran creixent de manera progressiva. Per això, es posa una condició al principi del codi que determina la quantitat de parelles que sortiran per pantalla. El temps de visualització de les cartes, està lligat en tot moment amb el nivell de dificultat del mode 1, per tant, aquest no canvia a mesura que el jugador va avançant a les rondes.

- Guardar i carregar partida: Per implementar aquesta funció, primer s'ha de guardar una variable que faci de partida amb les variables que la determinen. Després es carrega la partida pressionant el botó de partides en el menú, això fa que es recuperi la informació que havia guardat de la partida anterior.

- Rànquing: Per fer el rànquing, es guarda la informació de cada usuari, les rondes a les quals ha arribat, i el seu nom, i s'insereixen de manera ordenada en la taula de puntuacions.

# Conclusions i problemes trobats
La implementació del rànquing i la de guardar i carregar una partida, han sigut les parts més complexes del treball, ja que ha implicat molt assaig i error, i buscar bastant documentació.

En conclusió, ha sigut un treballar bastant útil per aprendre ha utilitzat phaser.