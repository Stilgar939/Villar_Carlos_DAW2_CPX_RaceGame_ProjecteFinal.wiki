## 3.1. Arquitectura Web

### 3.1.1. Definició de nivells d’arquitectura: FrontEnd i Backend

Al meu projecte te tant FrontEnd com backend tot i que la part principal del projecte es el Frontend i en futures actualitzacións amb l'implementació de WebUsb o WebBluetooth el backend acabarà desapareixent. Ara per ara, el backend es un express on les dades de l'accelerometre del CPB es reben i s'envien al front end via WebSockets. Al frontEnd hi ha un Joc de Curses fet amb Three.js amb objectes 3D, les dades rebudes s'envien al coche del jugador que es mou segons la posició de la placa i aixi es pot jugar al Joc.

![alt text](https://github.com/Stilgar939/Villar_Carlos_DAW2_CPX_RaceGame_ProjecteFinal/blob/main/WikiSrc/esquema.png "esquema")

***

## 3.2. Revisió de casos d’ús

### 3.2.1. Requisits d’implantació

Els requisits per l'implantació són un servidor per allotjar el frontEnd, que pot ser gratuït o de pagament(el propi Github te un sistema per possar un frontEnd de manera gratuita), un servidor per allotjar el backend, i la placa Adafruit Circuit Playground Bluefruit

***

## 3.2. Anàlisi  paradigma estructurat

![alt text](https://github.com/Stilgar939/Villar_Carlos_DAW2_CPX_RaceGame_ProjecteFinal/blob/main/WikiSrc/diagramaInteraccio.png "esquema")