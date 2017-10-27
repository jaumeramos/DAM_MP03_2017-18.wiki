# UF4_Activitat 1: Cronòmetres

Es tracta de crear un cronòmetre en Java, PHP i JavaScript. L'heu d'implementar en una classe Cronometre amb els mètodes start, stop, pause, resume, reset i kill.

Podeu començar fent un cronòmetre senzill només amb start i stop, i després aneu afegint funcionalitats. El codi final té molts condicionals per les diferents combinacions de crides que hi pot haver i que cal verificar que siguin possibles.

**Cal expressar el temps en minuts, segons i milèsimes de segon.**

Cal comptar el temps a cronometrar i el temps total que ha estat el cronòmetre engegat (incloent les pauses).

El mètode **start** ha de engegar el cronòmetre i començar a comptar (si ja està comptant cal avisar i no fer res).

El mètode **stop** ha d'aturar el cronòmetre i mostrar el temps de la darrera pausa (si hi és) i el temps total cronometrat. Si no està engegat ha d'avisar.

El mètode **pause** ha de mostrar el temps acumulat i el temps des de el darrer resume. Cal comprovar que el conòmetre estigui engegat.

El mètode **resume** ha de seguir comptant després d'una pausa. Cal verificar que estigui en pausa.

El mètode **reset** ha de posar tots els valors a zero, igual que al crear el cronòmetre. Cal verificar que estigui aturat.

El mètode **kill** ha de mostrar el temps total que ha estat funcionant el cronòmetre. Cal verificar que estigui aturat.

El mètode **start** només es pot cridar si està aturat. Si es torna a cridar cal informat que ja està engegat.

El mètode **resume** no es pot fer servir si abans no s'ha cridat a pause.

El mètode **pause** no es pot fer servir si ja està pausat.

El mètode **stop** no es pot fer servir amb el cronòmetre aturat, cal informar.

Els mètodes **kill** i **reset** només es poden cridar amb el cronòmetre aturat.


Per descomptat podeu afegir qualsevol modificació que us sembli interessant.

Per si us serveix d'ajuda us poso un exemple de funcionament amb el resultat esperat.

    public static void main(String[] args) {
        Cronometre c1 = new Cronometre();

        c1.start();
        c1.start();
        sleep(200);
        c1.pause();
        c1.pause();
        sleep(200);
        c1.resume();
        c1.resume();
        sleep(200);
        c1.show();
        sleep(200);
        c1.kill();
        c1.stop();
        c1.kill();

        c1.reset();
        sleep(200);
        c1.pause();
        sleep(200);
        c1.start();
        c1.pause();
        sleep(200);
        c1.resume();
        c1.stop();
        c1.kill();
    }

Que hauria d'obtenir la següent sortida:

    Start
    Start
    Crono ja engegat
    Pause
    Temps parcial: 
    200 mil·lèsimes 
    Pause
    Crono ja pausat
    Resume
    Resume
    Crono no pausat
    Show
    Temps parcial: 
    200 mil·lèsimes 
    Temps cronometrat: 
    400 mil·lèsimes 
    Kill
    Crono no aturat
    Stop
    Temps parcial: 
    400 mil·lèsimes 
    Temps cronometrat: 
    600 mil·lèsimes 
    Temps Engegat: 
    800 mil·lèsimes 
    Kill
    Temps amb el crono actiu: 
    800 mil·lèsimes 
    Reset
    Pause
    Crono no iniciat
    Start
    Pause
    Temps parcial: 
    0 mil·lèsimes 
    Resume
    Stop
    Temps parcial: 
    0 mil·lèsimes 
    Temps cronometrat: 
    0 mil·lèsimes 
    Temps Engegat: 
    200 mil·lèsimes 
    Kill
    Temps amb el crono actiu: 
    1 segons 401 mil·lèsimes 
    BUILD SUCCESSFUL (total time: 1 second)





Els mètodes d'interès per programar aquest cronòmetre sòn:


## Java:
Per saber el temps actual cal fer servir qualsevol d'aquestes funcions:

    long temps = System.currentTimeMillis();
    long temps = new Date().getTime();   // Returns the number of milliseconds since January 1, 1970, 00:00:00 GMT 

La resta de dos temps ens dona el temps en milisegons.

Per pausar la execució i poder provar el funcionament podem fer servir:

`Thread.sleep(4000); // Milisegons`

Aquest mètode llença la excepció InterruptedException que haureu de capturar en un bloc try/cath com per exemple:

       try {
            Thread.sleep(temps);
        } catch (InterruptedException e) {
            System.out.println("WTF!!!!");
        }


## PHP:

Podem obtenir el temps amb aquesta funció que retorna el temps en un float que representa el temps en segons amb decimals:

`$temps = microtime(true)`

Per pausar la execució podem fer servir:

`sleep(10); // Segons`

## JavaScript:

Podem obtenir el temps amb:

`var temps = new Date().getTime();`

JavaScript no té una funció sleep nativa. Podem fer servir setTimeout per esperar uns segons. El que fa no és aturar la execució del fil, sinó cridar a la funció que continua l'execució després d'un temps.

`setTimeout(function(){alert('hello'); }, 3000); // Temps en Milisegons`

La darrera versió de JavaScript suporta un concepte de programació anomenat Promise, que pot resultar molt útil per fer crides asíncrones que no volem que aturin el flux d'execució. Pels inquiets us poso un exemple amb una possible funció sleep que fa servir una promise i setTimeout. Més endevant espero poder-ho explicar, però si teniu ganes d'investigar és un tema interessant (i molt de "moda" darrerament).

    function sleep(ms) {
      return new Promise(resolve => setTimeout(resolve, ms));
    }

    async function demoPromise() {
      console.log('Esperant dos segons ...');
      await sleep(2000);
      console.log('Ok! Som-hi!!');
    }

    demoPromise();

