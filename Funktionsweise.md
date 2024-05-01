Eine gute Dokumentation in Scratch zu schreiben ist nicht gerade einfach. Darum wir der größte Teil der Dokumentation hier erscheinen.

# MainFunction

````mermaid
flowchart TB

classDef pink fill:#ff6680,stroke:#ff4463, stroke-width:1.5px
classDef yellow fill:#f5c400,stroke:#c0a51d, stroke-width:1.5px

A(Start):::yellow
SC[/<a href='https://github.com/RedLion8399/EV3_rubiks_cube-solver/wiki/Funktionsweise/scan-function'>ScanCube</a>/]:::pink
WCT[<a href='https://github.com/RedLion8399/EV3_rubiks_cube-solver/wiki/Funktionsweise/whitecrosstiny'>WhiteCrossTiny</a>]:::pink
WCL[<a href='https://github.com/RedLion8399/EV3_rubiks_cube-solver/wiki/Funktionsweise/whitecrosslarge'>WhiteCrossLarge</a>]:::pink
TC[<a href='https://github.com/RedLion8399/EV3_rubiks_cube-solver/wiki/Funktionsweise/TopCorner'>TopCorner</a>]:::pink
F(Finished):::yellow

A-->SC-->WCT-->WCL-->TC-->F
````

In der Main-Function fließen alle Bestandteile des Programms zusammen. Im Original sieht die Funktion wie folgt aus:  
![Main Function](https://github.com/RedLion8399/EV3_rubiks_cube-solver/blob/ducumentation/documentation/Main_function.png)


## ScanFunction

## WhiteCrossTiny

## WhiteCrossLarge

## TopCorner

## Motor Functions