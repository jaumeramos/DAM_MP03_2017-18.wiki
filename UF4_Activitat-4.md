# UF4_Activitat 4

Hem de crear una classe per gestionar articles. Els articles s’identifiquen per un codi que ha de ser positiu, tenen de forma obligatòria un nom que no pot ser buid, i hi ha un preu de compra i un percentatge de benefici que determina el preu de venda. Si no s'indica el contrari, el percentatge de beneficií serà un 20%.
El codi, un cop definit no ha de poder ser canviat.

* a) Definir la classe, el constructor i els accessors necessaris per satisfer els requeriments.
* b) Afegir un mètode mostrar que tregui info detallada del article.
* c) Sobreescriure el mètode equals per tal de tornar si dos Articles són iguals (nom i codi)

A partir d'aquesta classe Article hem de definir una classe Neteja que tingui un atribut grauPerillositat amb un valor que pot anar de 0 a 5.

A partir de la classe Article hem de definir un altra classe Aliment  que tingui un atribut de tipus String amb el lot de fabricació i un altre de tipus Date amb la data de caducitat obligatòria. 

* a) Definir les classs, els constructors i els accessors necessaris per satisfer els requeriments.
* b) Sobreescriure el mètode mostrar per tal que tregui info detallada del article. En la mesura del posible reutilitzar el mètode de la clase base.
* c) Crear objectes dels diferents tipus i mostrar el funcionament del polimorfisme creant una funció que dongui informació detallada de qualsevol tipus de producte (Article, Neteja o Aliment).
* d) Sobreescriure el mètode clone per tal de fer còpies dels objectes de cada tipus i verificar el seu funcionament.

Modificar la classe Article per afegir un atribut dataAlta de tipus Date. Definir un setter que rebi un paràmetre de tipus Date i en desi una còpia en l'atribut de la classe.

Crear un interficie de manera que poguem garantir que TOTES les classes que l'implementin tinguin un mètode mostrar, i hagin de sobreescriure toString().

Afegir a la classe Aliment un setter que permeti modificar la data de caducitat afegint-li un nombre de dies que rebrem com a paràmetre enter.

