# Gulp Vac

![Gulp Vac](captures/portada.jpg)

Un joc arcade 3D per al navegador. Portes un monstre aspiradora que ho neteja tot: s'empassa el que troba pel terra, creix, i al final de cada mapa s'ha de menjar un objecte gegant abans que s'acabi el temps.

**[Juga-hi aquí](https://claude.ai/artifact/N5XRWBLffgHFWBfvv2W7PK)**

## Captures

| Cuina | Platja |
|---|---|
| ![Cuina](captures/cuina.jpg) | ![Platja](captures/platja.jpg) |
| **Ciutat** | **Espai** |
| ![Ciutat](captures/ciutat.jpg) | ![Espai](captures/espai.jpg) |

## Com es juga

- **Al mòbil:** arrossega el dit per moure el monstre.
- **A l'ordinador:** fes un clic i el monstre segueix el ratolí. També funciona amb les fletxes o WASD.

Només et pots menjar el que és més petit que tu. Cada objecte porta un número: verd si te'l pots menjar, vermell si encara no. Com més menges, més gran et fas, i quan arribes a la mida del gegant, és teu.

## Què té

- Mapes infinits en 6 mons diferents: cuina, habitació de joguines, platja, jardí, ciutat i espai.
- Nivells infinits: el monstre conserva la mida d'un mapa al següent i tot el que l'envolta també creix. El progrés es guarda: si perds, tornes a provar el mateix nivell.
- Combos, mode febre, imants i rellotges que donen temps extra.
- Millores de velocitat, succió i monedes, i un gatxapó de càpsules amb 20 aspectes de 4 rareses (comú, rar, èpic i llegendari) que obres amb les monedes que guanyes.
- Recompenses diàries.
- En anglès i castellà, segons l'idioma del jugador.

## Com està fet

- Tot el 3D està fet amb **three.js**. Els models, la música i els efectes de so es generen amb codi, sense imatges ni àudios externs.
- El joc sencer pesa menys d'1 MB.
- Una sola base de codi que es compila en dues versions: una per a **YouTube Playables** i una per a **Playgama**, cadascuna amb el seu SDK, desat de partida al núvol i anuncis.
- Els anuncis només surten entre pantalles, mai mentre jugues, i mentre es veuen el joc i el so s'aturen.
- La dificultat s'ha ajustat amb un bot que juga desenes de partides automàticament.
- Proves automàtiques amb un navegador sense pantalla: ordre de càrrega del SDK, pausa i represa, desat, anuncis que fallen o no responen.

## Estat

- Publicat a **Playgama** (gener 2027), en fase de qualificació.
- Sol·licitud enviada a **YouTube Playables**.

El codi font és privat.

## Autor

Fet per **Ferran Calmaestra** (Rafan93).
