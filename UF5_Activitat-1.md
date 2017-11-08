## UF5_Activitat 1

Es tracta de fer un estudi estadístic dels pobles de Catalunya fent us de diferents estructures de dades. Descomposarem el problema en diferents fases per anar treballant cada una de les estructures de dades.

### fase 1:

Crear una classe Comarca per desar info de les comarques de catalunya. De cada comarca volem saber el seu codi, nom, el nombre de municipis que té, la seva superficie i el nombre total d'habitants.

Començarem per llegir un fitxer anomenat "Comarques.txt" on trobarem codi i nom de comarca. Es tracta de desar aquesta informació en un vector on el índex sigui el codi de comarca, i mostrar-lo ordenat per codi o per nom de municipi invertit (Rasquera->areuqsaR)

### fase 2:

Crear una classe Pais on tindrem les comarques i els municipis, així com la població total i la superficie total. Aquestes dades les anirem acumulant a partir de la informació dels municipis.

Crear una classe Municipi per desar info dels municipis de Catalunya, de cada municipi hem de saber el codi de comarca, el codi de municipi, el nom, el nombre d'habitants i la superficie del terme municipal, en Km2.

Llegirem les dades dels municipis del fitxer "Municipis.txt" on trobarem tota l'informació necessaria en l'ordre abans indicat. Cal desar tots els municipis en un ArrayList.

Al llegir els municipis cal actualitzar les dades de Comarca i Pais.

A Pais cal definir un mètode per tornar el municipi amb més/menys habitants, amb mes/menys superficie i amb mes/menys densitat de població.

### Fase 3:

A cada municipi pot haver EMDs (Entitats Municipals Descentralitzades), dels quals volem saber el codiMunicipi al que pertanyen, el codiEMD que els identifica (compte, és un nombre prou gran) i el seu nom. Trobem tots els EMD en un fitxer anomenat "EMDs.txt".

Refer l'aplicació anterior per tal de tenir una estructura de dades jeràrquica: A Pais tindrem una estructura amb totes les Comarques, a cada comarca tindrem una estructura amb tots els Municipis, i a cada municipi tindrem una estructura amb totes les EMDs.

Amb les dades organitzades d'aquesta forma, refer els mètodes per calcular el municipi amb més/menys habitants, amb mes/menys superficie i amb mes/menys densitat de població.

Afegir mètodes per mostrar la Comarca amb mes/menys habitants.

Afegir mètodes per cercar un municipi per nom o per codiMunicipi.

Afegir un mètode per mostrar el municipi que tingui més EMD.


### Fase 5:

Modificar les classes Comarca i Municipi per tal d'afegir constants de classe per poder fer les diferents comparacions requerides en l'anterior fase.

Implementeu en totes dos classes una ordenació natural per codi de comarca i codi de municipi.