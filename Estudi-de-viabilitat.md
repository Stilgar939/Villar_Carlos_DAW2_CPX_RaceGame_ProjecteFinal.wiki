## 1.1 Establiment de l'abast del sistema

En el meu projecte he utilitzat les següents tecnologies: Una placa Adafruit Circuit Playground Bluefruit, la biblioteca Javasript THREE.JS, WebSockets, Mu-Editor, UART i Micropython. Menys la placa d'Adafruit, que s'ha de comprar, la resta es codi lliure i gratuït. 

A continuació donaré una explicació sobre les tecnologies emprades en aquest projecte: 

* **Adafruit Circuit Playground Bluefruit:** Una placa de la marca adafruit que te molts components incorporats, dintre de la seva pàgina web podem observar un munt de exemples i la capacitat que te aquesta placa es molt gran. Com a components té un accelerometre, que per aquest projecte es la part principal i la que més utilitzarem, també te sensor de temperatura, bluetooth, sensor de llum, altaveus, microfon, botons, un switch i leds neopixel,

* **THREE.JS:** Three.js és una biblioteca lleugera escrita en JavaScript per crear i mostrar gràfics animats per ordinador en 3D en un navegador web i pot ser utilitzada en conjunció amb l'element canvas d'HTML5, SVG o WebGL. El codi font està allotjat en un repositori en GitHub. S'ha popularitzat com una de les més importants per a la creació de les animacions en WebGL. Biblioteques d'alt nivell com ara Three.js o GlgE, SceneJS, PhiloGL o altres, permeten a l'autor, crear complexes animacions en 3D, a punt per ser mostrades al navegador. Sense l'esforç que es requeriria, per al cas d'una aplicació independent o tradicional, amb l'ús de connectors.


* **WebSockets:** WebSocket és una tecnologia que proporciona un canal de comunicació bidireccional i full-duplex sobre un únic socket TCP. Està dissenyada per ser utilitzada en navegadors i servidors web, però pot utilitzar-se per qualsevol aplicació client/servidor. L'API de WebSocket s'està normalitzant pel W3C, i el protocol WebSocket, a la vegada, s'està normalitzant per l'IETF. Normalment, per temes de seguretat, els administradors de xarxes bloquegen les connexions als ports diferents del port 80, així els WebSockets pretenen solucionar aquest problema, aportant una tecnologia que proporcioni una funcionalitat similar a la que s'obté obrint diferents connexions en diferents ports però multiplexant els diferents serveis a través d'un únic port TCP.


* **Mu-Editor:** Mu és un editor de codi senzill per a programadors principiants basat en una àmplia retroacció de professors i aprenents. Dit això, Mu és per a tothom que vulgui utilitzar un senzill editor "sense floritures". Mu és un editor modal amb modes per a Adafruit’s CircuitPython, la versió micro: bit de MicroPython, PyGame Zero i Python estàndard 3 (inclòs un depurador gràfic). Alguns dels modes ofereixen un REPL (ja sigui executant-se al dispositiu CircuitPython o MicroPython connectat o com a sessió iPython basada en Jupyter en mode Python3). 


* **UART:** Un transmissor/receptor asíncron universal (generalment abreujat com UART en anglès) és un tipus de «receptor/transmissor asíncron», una peça de maquinari que tradueix dades entre formes paral·leles i serials. UARTs s'utilitzen comunament en conjunció amb altres estàndards de comunicació com EIA RS-232. Un UART és generalment un (o part d'un) circuit integrat utilitzat per a comunicacions sèrie a través del port sèrie d'un ordinador o perifèric. UARTs són ara comunament inclosos en microcontroladors.


* **MicroPython:** MicroPython és una implementació de el llenguatge de programació Python 3, escrita en C, optimitzada per a poder executar-se en un microcontrolador. MicroPython és un compilador complet de l'llenguatge Python i un motor i intèrpret en temps d'execució, que funciona al maquinari de l'microcontrolador. A l'usuari se li presenta una línia d'ordres interactiva (el REPL) que suporta l'execució immediata d'ordres. S'inclou una selecció de biblioteques fonamentals de Python: MicroPython inclou mòduls que permeten el programador l'accés a l'maquinari en baix nivell.

***

## **1.2 Definició dels requisits del sistema**

![alt text](https://github.com/Stilgar939/Villar_Carlos_DAW2_CPX_RaceGame_ProjecteFinal/blob/main/WikiSrc/CasUs.png "CasUs")

***

## **1.3 Estudi de les alternatives de solució**

Alhora de escollir la placa, ara per ara, podem escollir també la placa d'Adafruit Circuit Playground Express.

![Board](https://cdn-shop.adafruit.com/970x728/3333-05.jpg)

Apart de aquesta placa es podria utilitzar practicament qualsevol que tingues UART i un accelerometre, com també podria ser la MicroBit

![Board](https://external-content.duckduckgo.com/iu/?u=http%3A%2F%2Fpplware.sapo.pt%2Fwp-content%2Fuploads%2F2016%2F06%2Fmicrobit_01.jpg&f=1&nofb=1)

També apart del Mu-Editor i el Micrpython es podria utilitzar arduino i programar-ho en C, o el IDE web de Adafruit i programar-ho en JavaScript.

Com a conexions es molt important esmenar tant WebUsb, que es una tenologia nova que permeteix comunicar-te directament amb l'ordinador, aquesta tecnologia no ha esat escollida perque no hi ha suficient documentació com per poder treballar comodament amb ella pero en un futur s'intentarà implementar una solució utilitzant aquesta tecnologia i webBluetooth que permeteix conectar la placa al navegador directament amb tecnologia bluetooth

*** 

## **1.4 Valoració de les alternatives**

Com ja he explicat en el tema de la placa, ara com esta el projecte qualsevol placa que tingui UART i un accelerometre funcionará, tot i que en etapes futures del projecte ja només funcionaran plaques que tinguin Bluetooth.

Alhora d'escollir el software és possible fer-ho tant el C, com amb Javascript i són opcions plemanent viables, si saps el que estas tocant el millor seria fer-ho amb C per que es lleuger i rapid.

Com alternativa també existeix WebUSB que seria l'ideal a possar en un futur, permet conectar directament la placa amb un navegador sense cap pas intermig, tot i que la tecnologia no esta gaire avançada i per això no s'ha utilitzat en aquest projecte.

***

## **1.5 Selecció de la solució**

La solució seleccinada es la CPB(Circuit playground Bluetooth) per que com he esmenat avanç al futur del projecte sera necessari una placa amb Bluetooth i que permeti utilitzar WebUsb, per tant la CPB ha estat escollida, com a software de desenvolupament el que ha estat escollit es Micropython, tot i que C podria ser una millor opció, la biblioteca propia de la placa fa el seu control extremadament fàcil i permet comodament fer-la funcionar i arribar al resultat desitjat.


