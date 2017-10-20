En aquesta pàgina us aniré proposant exercicis de la web de ProgramaMe, que podeu provar amb el jutge en línia per veure si són correctes. Cal que la sortida del vostre programa sigui la mateixa que l'esperada.

El corrector automàtic només accepta enviaments en C++ i Java. Tot i això, un cop tingueu clara la solució podeu mirar d'implementar-la en els altres llenguatges que treballem.



## 2017/09/15

Aquest primer exercici és molt fàcil. Però heu de fer una solució Orientada a Objectes, creant al menys una classe per modelar el rectangle i posant el codi necessari dins aquesta classe. També podríeu crear una classe punt per modelar els punts al pla.

https://www.aceptaelreto.com/problem/statement.php?id=155&cat=4

## 2017/09/22

L'explicació que vaig fer a classe malinterpretava l'enunciat del problema, i era un programa diferent. Intento explicar millor totes dos versions.

### Versió que us vaig donar jo:

Es llegeix un nombre que indica la súma de dígits esperada.
Es llegeix una sèrie de nombres acabada en zero. Hem de trobar el menor nombre positiu d'aquesta sèrie la suma dels dígits del qual sigui igual al primer nombre entrat.


    Exemple d'entrada
    8
    91
    23
    19
    0
    
    Exemple de sortida
    19

### Versió de l'exercici de ProgramaMe (necessaria si voleu validar la solució)

Es llegeix una sèrie de nombres acabats en 0 (no es processa) i menors de 1000.

Per cada nombre hem de mostrar el menor enter positiu tal que la suma dels seus dígits sigui igual al nombre llegit.

Aquest exercici es pot fer per força bruta, però en el cas de nombres grans pot tardar una eternitat en acabar. Cal cercar una forma més intel·ligent de resoldre'l per tal que acabi en un temps petit. Com a pista us puc dir que heu de fer servir les operacions divisió entera i residu.

De manera que la nostra sortida ha de donar un nombre per cada entrada rebuda.

    Exemple d'entrada:    
    3
    10
    18
    19
    0
    
    Exemple de sortida:
    3
    19
    99
    199

Alguns dels mètodes de String que podeu fer servir per resoldre el problema són:

    String.charAt(int posicio);
    Character.getNumericValue(char c)
    String.length();


https://www.aceptaelreto.com/problem/statement.php?id=233&cat=6


## 2017/10/20

### Quinto milenio

Es tracta de trobar missatges ocults dins un text. Per exemple, dins el text "Segons uns ferits durant els atacs xenofobs a valencia, la policia no va fer res", podem trobar el el text "son uns fatxes" Per comparar el text ocult i el altre no hem de fer cas dels espais. Al text no hi haurà caràcters accentuats, i no hem de diferenciar majúscules de minúscules.

S'entrarà el nombre de casos a analitzar, i per cada cas s'entrarà un text en pla i un text ocult. Es tracta de trobar si el text ocult està amagat dins el primer. Es mostrarà "SI"/"NO" segons si es troba.

    Exemple d'entrada:    
    4
    ...dente ...somete ... de varios periodistas ...
    te odio.
    Teo dijo "si".
    te odio.
    Y adios, que ya viene el alba.
    te odio.
    Teo subio al podio.
    te odio.

    Exemple de sortida:
    SI
    SI
    NO
    SI