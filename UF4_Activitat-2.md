# UF4_Activitat 2: Rectangles, polígons i circumferència.


A partir de l’exercici de programaMe sobre el perímetre d’un rectangle feu les següents tasques de forma Orientada a Objectes (definint diferents classes).

* Crear una classe punt amb un constructor amb les dos coordenades del punt i amb els següents mètodes:

    * distanciaPunt: Rep com a paràmetre un altre punt i dona la distància entre tots dos.

    * distanciaX: Rep com a paràmetre un altre punt i dona la distància entre tots dos en l’eix X.

    * distanciaY: Rep com a paràmetre un altre punt i dona la distància entre tots dos en l’eix Y.

    * demanarPunt: demana les dos coordenades d’un punt i retorna un nou punt amb aquestes coordenades.


Per fer-ho tots iguals farem servir aquesta notació de punts:

![Punts](https://i.imgur.com/z6an9el.png)

* Creeu una classe rectangle amb un constructor a partir dels dos punts de la diagonal principal del rectangle (la que va de P1 a P3) i amb els següents mètodes:

    * perimetre: Torna el perímetre del rectangle.

    * area: Torna l’àrea del rectangle.

    * centre: Torna el punt que està al centre del rectangle.

Si voleu repassar una mica la trigonometria podeu afegir dos mètodes que calculin els dos angles de la diagonal.

Quan tingueu l’activitat feta afegiu dos constructors diferents, un en que la relació Rectangle-punt sigui Agregació i un altre que sigui Composició.

A partir d’aquesta classe feu una classe polígon per representar un polígon tancat. Cal emmagatzemar la llista de punts fins el darrer punt, que ha de ser el mateix que el primer podeu fer servir un array. Heu de calcular el perímetre d’aquest polígon.

Una circumferència es pot definir a partir del seu radi i el seu centre. Creeu una classe Circumferencia que tingui els metodes calcularArea i calcularPerimetre.
Afegiu un nou mètode que indiqui si una circumferència és exterior, interior o secant a un altra circumferència.
