# Instal·lació de l'entorn

## Java

La forma més senzilla d'instal·lar NetBeans és fer servir el bundle que conté IDE i Java.
<http://www.oracle.com/technetwork/articles/javase/jdk-netbeans-jsp-142931.html>

Cal donar permissos d'execució al fitxer descarregat
`chmod +x jdk.....sh`


També us podeu descarregar només l'IDE de la pàgina:
<https://netbeans.org/downloads/>


## JavaScript

Cal afegir el plugin de JavaScript al NetBeans

Cal afegir Node per poder executar programes JavaScript fora del navegador. Amb Node també s'instal·la el gestor de paquets npm que ens simplificarà instal·lar extensions per JavaScript.

A Ubuntu podem afegir Node (versió 6) amb aquestes comandes (afegeixen un repositori i instal·len node)

    curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
    sudo apt-get install -y nodejs

Si volem les darreres funcionalitats de Node hem d'instal·lar la versió 8, encara en desenvolupament. Aquesta versió permet provar funcionalitats de EcmaScript 7.

    curl -sL https://deb.nodesource.com/setup_8.x | sudo -E bash -
    sudo apt-get install -y nodejs


El gestor de paquets npm requereix tenir instal·lat el mòdul build-essentials.

    sudo apt install -y build-essential



## PHP

Cal afegir el plugin de PHP al NetBeans.

El suport per PHP a Ubuntu el podem instal·lar amb:

    sudo apt install php7.0
