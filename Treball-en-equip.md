# Informe de la pràctica individual #
## Introducció:

En aquesta pràctica presentarem el projecte d'un joc web.
El nostre joc web té com a temàtica un tema d'actualitat, la ruptura de la famosa parella d'en Gerard Piqué i la Shakira.
L'objectiu d'aquest joc és senzill. El nostre protagonista és en Piqué. Com que ha tallat amb la Shakira està sent assetjat per periodistes.
El mapa del joc consta de tres camins i el jugador podrà escollir en tot moment en quin dels camins posicionar-se.
A cadascun dels camins podran aparèixer periodistes, si xoques amb algun d’ells, et restaran un punt de vida, en
tindràs 3 en total, i en arribar a 0 perdràs la partida.
En Piqué cada vegada anirà més de pressa cosa que provocarà un augment en la dificultat.
Quan en Piqué arribi a casa seva guanyaràs la partida.
La partida durarà al voltant 5 min.
Durant la partida apareixerà una màscara en un dels tres camins, si aconsegueixes recollir-la tindràs
immunitat durant cert temps.

## Parts de la implementació 
### Part de GitHub/Bas
- [x] Crear organització, integrants i projecte
- [x] Crear les issues
- [ ] GitHub Pages i Bas
- [ ] Wiki

                 Breu explicació


### Part artística
- [x] Logo amb SVG
- [x] Logo programat amb xml
- [x] Animació del Logo (Hover)
- [x] Estil coherent en tota la pràctica

      Creació del LOGO

         Problemes:
                 He tingut alguns problemes per entendre i aplicar els punts adequats
                 per poder dibuixar el LOGO, ja que les coordenades dels punts tenen 
                 en compte que el (0,0) es troba a dalt a l'esquerra del "canvas" que
                 s'ha escollit. Per altra banda, he tingut uns problemes amb el CSS i
                 l'animació perquè sense voler, animava tant el logo com els botons,
                 al final era que, faltava un "}".

         Conclusions:
                 El codi SVG és bastant intuïtiu d'entendre, només que s'ha de tenir
                 en compte que les coordenades són respecte de l'origen que es troba 
                 a dalt a l'esquerra.


### Part programació
- [x] Menú principal amb Vue.js
- [ ] Estil coherent en tot el joc
- [ ] Implementar el joc en Phaser.io

   Per fer el joc en Phaser.io, hem agafat molta documentació de la pàgina oficial de Phaser, on tenen un apartat d'exemples que ens ha ajudat molt, com per exemple a què la càmera segueixi un sprite tota l'estona, a gestionar spritesheet, entre d'altes. També ens hem basat molt en el codi que se'ns va proporcionar al Moodle, ja que compartíem molts elements similars. Un dels problemes que hem tingut va ser trobar un mètode per canviar de carril a l'hora de moure el personatge, perquè ens fèiem una mica d'embolic amb les posicions.


       - Implementar vides
       - Implementar periodistes
       - Implementar quan guanyes/perds

- [x] Implementar menú de pausa (recomanable fer-ho amb Phaser.io)

                 Per fer el menú de pausa he fet en el joc principal una petita funció que,
                 quan es prem la tecla "ESC" s'atura el joc i apareix el menú, pausa. Aquest
                 menú es troba en una escena anomenada "PauseMenu" on hi ha els dos botons i
                 el títol. (Es pot trobar en el mateix arxiu del joc a sota del tot) Per una
                 banda, tenim el botó "restart" que reinicia la partida, per altra banda,
                 tenim el botó "resume" que torna al joc per on estava.


### Part de disseny
- [x] Demo del joc d'actualitat

                 Breu explicació



## Conclusió i problemes trobats:


## Manual d'usuari:
 
Aquí es troba tota la informació que és necessària per poder jugar al joc.

### Funcionament

El protagonista camina tota l'estona cap endavant (lateral dret) i en el nivell, aniran apareixent obstacles que s'han d'esquivar.

### Controls

Els controls són bastant senzills, són els següents:

- Fletxa de la dreta fa que el personatge vagi al carril de baix del tot.
- Fletxa esquerra fa que el personatge vagi al carri de dalt.
- Fletxa cap a baix per anar al carril del centre.

Altres controls:

- Botó "ESC" per obrir el menú de pausa.