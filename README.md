# Battute.json

Repository minimale che raccoglie in formato JSON barzellette, giochi di parole, proverbi rivisitati in chiave informatica e "leggi fisiche" sulla cucina, tutto in italiano. I file sono pensati come fonte dati riutilizzabile per bot Discord, skill vocali, applicazioni web oppure per piccoli esperimenti di NLP dedicati all'umorismo.

## Contenuto del repository

### `battute.json`

Oggetto JSON con due array di stringhe:

- `jokes`: battute e giochi di parole autonomi.
- `itProverbs`: proverbi italiani rivisitati in chiave tech/lavorativa.

Non vengono usati campi aggiuntivi (autore, categoria, ecc.) per restare compatibile con strumenti semplici.

### `funnyLaws.json`

Oggetto JSON con l'array `foodLaws`: buffe "leggi" scientifiche sul cibo e sulla cucina. Ogni elemento è un oggetto con:

- `title`: nome della legge (es. "Principio di indeterminazione di Garofalo").
- `short`: breve riassunto della legge.
- `description`: descrizione estesa.
- `tag`: array di stringhe, utili per filtrare per tema (es. `pasta`, `formaggio`, `conservazione`).
- `latexFormula` (opzionale): formula in LaTeX, presente in circa un terzo delle leggi.
- `variants` (opzionale): array di nomi di corollari/varianti correlate.

Le battute puntano a un tono leggero e adatto a un pubblico generalista; verifica comunque l'aderenza al tuo contesto prima di usarle automaticamente.

## Come usare i file

1. Copia i file nella tua applicazione o aggiungi questo repository come submodule/subtree.
2. Carica il JSON con il linguaggio che preferisci. Esempio in Node.js:

```js
import { readFileSync } from 'node:fs';

const { jokes, itProverbs } = JSON.parse(readFileSync('battute.json', 'utf8'));
const { foodLaws } = JSON.parse(readFileSync('funnyLaws.json', 'utf8'));

// Estrai una battuta casuale
const randomJoke = jokes[Math.floor(Math.random() * jokes.length)];
console.log(randomJoke);

// Estrai una legge alimentare casuale e filtra per tag
const randomLaw = foodLaws[Math.floor(Math.random() * foodLaws.length)];
const lawsAboutPasta = foodLaws.filter((law) => law.tag.includes('pasta'));
```

Esempio in Python:

```python
import json
import random

with open("battute.json", encoding="utf-8") as f:
    jokes = json.load(f)["jokes"]

print(random.choice(jokes))
```

3. (Opzionale) Implementa filtri, categorie o tagging aggiuntivi se ti servono regole personalizzate.
