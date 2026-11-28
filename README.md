# lunazione

Musica ambient sempre in onda sotto la stessa luna di sempre.

Una radio con un solo programma: chi la ascolta nello stesso momento sente le stesse note, ovunque sia. Non c'è uno stream e non c'è un server: la musica si genera nel browser a partire dall'orologio.

## Come funziona

- Ogni 20 minuti dell'orologio sono un capitolo. Il suo numero decide tonalità, modo, accordi, nastri e timbri.
- Da un capitolo al successivo l'armatura fa un passo sul circolo delle quinte. All'incrocio non suona mai la nota che cambia.
- Ogni voce è un loop di lunghezza diversa, come i nastri di Brian Eno in *Music for Airports*.
- Al centro c'è la luna vera, calcolata dall'orologio.
- Qualsiasi momento passato o futuro si può riascoltare identico: il link `#m-<secondi>` porta a quel momento.

## Sul sito ospitato funzionano anche

- l'ascolto offline dopo la prima visita;
- l'installazione sullo schermo home del telefono;
- la correzione automatica degli orologi sbagliati, letta dal server;
- l'uscita MIDI (Chrome e Edge): accordi sul canale 1, nastri sul canale 2.

## File

| File | A cosa serve |
|---|---|
| `index.html` | tutta la radio: partitura, suono, grafica |
| `sw.js` | tiene una copia della pagina per l'ascolto offline |
| `pioggia.m4a` | il letto sonoro di pioggia e uccelli (AAC 96 kbps, loop di 5 minuti senza giunture) |
| `manifest.webmanifest`, `icon-*.png` | nome e icona quando la installi sul telefono |

Ispirato a [etere](https://github.com/phonk/etere) di Alessandro Bonino.
