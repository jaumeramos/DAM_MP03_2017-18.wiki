Instal·lar Git a Ubuntu:

`sudo apt install git`

Definir l'usuari global per Git

    git config --global user.name "jaumeramos"
    git config --global user.email "jaumeramos@iesebre.com"
    git config --global push.default simple

Per veure la configuració:

    git config --list


Clonar el repositori del mòdul

    git clone https://github.com/jaumeramos/DAM_MP03_2017-18

Si us voleu connectar per SSH per tal de no entrar usuari i password en tots els push, podeu seguir les instruccions d'aquestes pàgines:

Crear les claus SSH (imprescindible per poder intercanviar info encriptada)

https://help.github.com/articles/connecting-to-github-with-ssh/

Canviar la url del repositori (serveix per canviar SSH <--> HTTPS)

https://help.github.com/articles/changing-a-remote-s-url/


Pels mandrosos, les comandes que heu de fer són:
Generar una parella de claus SSH

    ssh-keygen -t rsa -b 4096 -C "your_email@example.com"

Afegir el contingut del fitxer ~/.ssh/id_rsa.pub com a clau pública del vostre perfil (profile/Settings) i verificar que ens podem connectar per SSH.

    ssh -T git@github.com

Canviar la URL dels repositoris ja existents. Heu d'anar a la carpeta del repositori i fer la comanda:

    git remote set-url origin git@github.com:USUARI/REPOSITORI.git

A partir d'ara quan feu push no us demanarà l'usuari.




