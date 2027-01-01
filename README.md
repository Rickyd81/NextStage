# Next Stage ⛳

Un videogioco 2D di minigolf (solo putt) che si gioca nel browser, da computer con la tastiera o da telefono con il touch.

## Regole

- Un giro è di **9 buche**.
- Ogni buca va chiusa in **massimo 2 colpi**. Se non ce la fai, **ricominci il percorso dalla buca 1**.
- **Power up, hole in one**: se imbuchi al primo colpo, alla buca successiva hai **3 colpi** invece di 2.
- Ogni giro completato dà **vittorie** in base alla difficoltà del percorso (da 3 a 10). Le vittorie si spendono nel **Negozio** per comprare nuovi personaggi.

## Token golf 🪙

Ogni volta che fai buca, in qualsiasi percorso, c'è l'**1%** di probabilità di trovare il **token golf**: la buca si illumina e compare "Complimenti, hai trovato il token golf!". Per **24 ore** (anche chiudendo e riaprendo il gioco) tutti i personaggi del Negozio si possono usare gratis. Allo scadere restano solo quelli comprati con le vittorie.

## Comandi

| | Tastiera | Telefono |
|---|---|---|
| Mirare | `←` `→` (con `Shift` più preciso) | trascina il dito all'indietro, come una fionda |
| Potenza e tiro | tieni premuto `Spazio`, rilascia per tirare | più trascini, più forte; lascia per tirare |
| Pausa | `Esc` | pulsante ❚❚ in alto a destra |
| Menu | frecce + `Invio` | tocca i pulsanti |

## Personaggi

| Personaggio | Prezzo | Com'è fatto |
|---|---|---|
| Gino | iniziale | Golfista normale: polo rossa e pantaloncini |
| Acquaman | 8 vittorie | Fatto interamente d'acqua, lascia goccioline |
| Elicus | 8 vittorie | Ha un'elica che gira al posto della testa |
| Magmo | 9 vittorie | Roccia vulcanica con crepe di lava e una fiammella in testa |
| Spinoso | 9 vittorie | Un cactus con un fiore in testa |
| Bullone | 10 vittorie | Robot con antenna lampeggiante |
| Nuvolo | 10 vittorie | Una nuvoletta con le gambe a goccia che piove |
| Bandiera 2027 | 15 vittorie | Una bandiera che sventola con scritto 2027, spara coriandoli |
| Baffodrago | 20 vittorie | Un draghetto fantastico con i baffi a forma di 2027 |

Ogni personaggio speciale lascia una scia diversa dietro la pallina. Vittorie e personaggi vengono salvati nel browser (localStorage) del dispositivo.

## I percorsi

Ci sono 11 percorsi da 9 buche: si sceglie quale giocare dopo aver premuto *Gioca*. Più il percorso è difficile, più vittorie vale.

| Percorso | Vittorie | Ostacoli |
|---|---|---|
| Il Prato | 3 | muretti, sabbia, pendenze, funghi, blocchi mobili |
| La Spiaggia | 4 | lagune, dune, un molo stretto, onde che si muovono |
| Il Ghiacciaio | 5 | lastre di ghiaccio che fanno scivolare, eliche rotanti, crepacci |
| Il Vulcano | 7 | fiumi di lava, rampe acceleratrici, pistoni |
| Lo Spazio | 8 | portali IN → OUT, asteroidi, satelliti in orbita, gravità che spinge di lato |
| La Giungla | 10 | fiumi, radici, un tempio, la palude e la cascata che spinge indietro |
| Il Deserto | 4 | dune di sabbia, cactus che rimbalzano, un'oasi, la piramide |
| La Città | 6 | palazzi, macchine che passano agli incroci, un tombino-portale, il cantiere |
| Il Castello | 7 | fossato, ponte levatoio, torri, il mulino del re, la segreta con la lava |
| Le Nuvole | 9 | vento che spinge, nuvole che rimbalzano, arcobaleni-portale, fulmini |
| La Caverna | 10 | stalattiti, fiume sotterraneo, gallerie con due portali, lago di lava |

**Acqua e lava**: se la pallina ci finisce dentro torna dove l'hai colpita e il colpo è perso.

## Come avviarlo

Non serve installare niente: apri `index.html` nel browser.

Per giocarci dal telefono la cosa più comoda è **GitHub Pages**: nel repo vai su *Settings → Pages*, scegli *Deploy from a branch*, branch `main`, cartella `/ (root)` e salva. Dopo un minuto il gioco è online su `https://rickyd81.github.io/NextStage/`.

## Struttura

- `index.html`, `style.css`: pagina e schermate (menu, negozio, regole, pausa, risultato)
- `js/physics.js`: fisica della pallina e disegno degli 11 percorsi
- `js/characters.js`: personaggi (prezzi, descrizioni, disegno)
- `js/game.js`: logica di gioco, comandi, negozio e salvataggi
- `tools/verifica-buche.js`: controlla con Node che ogni buca si possa chiudere in 2 colpi (`node tools/verifica-buche.js` oppure `node tools/verifica-buche.js spiaggia` per un solo percorso)
