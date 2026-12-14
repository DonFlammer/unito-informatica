---
corso: PROG1
lezione: S11
tipo: riassunto
titolo: "Settimana 11: ricorsione in laboratorio e correttezza"
data: 2026-12-09
docenti: Elvio Amparore
simboli_logici: quantificatori
sopratitolo: Riassunto settimanale · Programmazione I · Canale B · 07/12 – 11/12/2026
descrizione: >-
  Riassunto della settimana 11 di Programmazione I (canale B): il laboratorio 09 sulla ricorsione (numeri, stringhe,
  array, «per ogni» ed «esiste») e la lezione 12A sulla correttezza, con precondizioni, invarianti e postcondizioni
  scritte con assert.
lede: >-
  Una settimana corta, con la festa dell'8 dicembre. In laboratorio la ricorsione diventa un mestiere: quattro
  schemi da riconoscere. A lezione si passa dal far funzionare il codice al dire perché è giusto, con le asserzioni
  e gli invarianti.
materiale: slide
scheda:
  Lezioni: "[Lab09](Lab09_ricorsione_1.html) lun 07/12 (turno B2) · [12A](12A_correttezza.html) mer 09/12"
  Tempo di ripasso: 40 minuti
fonte: >-
  Gli appunti del laboratorio 09 e della lezione 12A di Programmazione I (canale B), scritti sulle slide di
  E. G. Amparore
appunti_html: appunti/PROG1/riassunto_settimana_11.html
genera_html: true
---

## In breve

- Una ricorsione su un array è un «per ogni» o un «esiste» scritto senza ciclo: caso base sull'intervallo vuoto, poi l'elemento corrente combinato con la chiamata sul resto.
- **«Per ogni»**: caso base `true`, passo con `&&`. **«Esiste»**: caso base `false`, passo con `||`. Il cortocircuito ferma le chiamate appena la risposta è decisa.
- Sulle **stringhe** il puntatore fa da indice: caso base `*pStr == '\0'`, si ricorre su `pStr + 1`. Sugli **array** serve un indice in più e una funzione **involucro** che lo fa partire da 0.
- Un programma è **corretto** se rispetta la specifica per tutti gli input ammessi. Il ragionamento si scrive con `assert`: precondizione, invariante, postcondizione.
- L'invariante di una scansione parla del **prefisso** `[0, i)`, gli elementi già guardati. Con una sentinella gli invarianti sono due, scritti come implicazioni.
- La **postcondizione** si ricava: invariante più condizione del ciclo falsa.

> [!NOTA] Le lezioni della settimana
> Nel canale B: lunedì 07/12 il laboratorio 09 per il turno B2 (il turno B1 lo fa martedì 15/12, perché l'8 era festa) e mercoledì 09/12 la lezione 12A. Le date vengono dal Moodle del corso e dal calendario; il codice del laboratorio è quello del 2025/26.

## Lab09 · Ricorsione, parte 1 (lun 07/12)

Il laboratorio mette in pratica la ricorsione delle lezioni 10A e 10B su numeri, stringhe e array. Le regole d'esame restano: niente cicli nelle funzioni ricorsive, una sola `return` in quelle iterative.

**«Per ogni» su un array**, con l'indice che sale e l'involucro:

```c
// tutti gli elementi da i in poi sono pari?
bool tuttiPariR(size_t aLen, const int a[], size_t i) {
    bool ris;
    if (i == aLen) {
        ris = true;                                      // caso base: intervallo vuoto
    } else {
        ris = a[i] % 2 == 0 && tuttiPariR(aLen, a, i + 1);
    }
    return ris;
}

// involucro: fa partire la ricorsione da 0
bool tuttiPari(size_t aLen, const int a[]) {
    return tuttiPariR(aLen, a, 0);
}
```

Su `{2, 0, 10}` le chiamate sono 4, con `i` da 0 a 3, e il risultato è `true`. Su `{4, 8, 3, 6}` sono 3: all'indice 2 il test `a[i] % 2 == 0` è falso, e `&&` non fa partire la chiamata successiva. Sull'array vuoto il risultato è `true`.

Per un «esiste» cambiano due cose: il caso base restituisce `false` e al posto di `&&` c'è `||`.

**Su una stringa** non serve l'indice: avanza il puntatore.

```c
// quante volte compare c nella stringa
size_t contaR(const char *pStr, char c) {
    size_t ris;
    if (*pStr == '\0') {
        ris = 0;
    } else {
        ris = contaR(pStr + 1, c);
        if (*pStr == c) {
            ris++;
        }
    }
    return ris;
}
```

`contaR("banana", 'a')` restituisce 3. Il lavoro sull'elemento corrente è fatto **dopo** la chiamata, al ritorno: per un conteggio l'ordine non cambia il risultato, per una stampa sì.

**Ricorsione aritmetica.** Il massimo comun divisore con l'algoritmo di Euclide: caso base quando il secondo numero è 0, altrimenti si richiama sulla coppia formata dal secondo numero e dal resto.

```c
int mcdR(int a, int b) {
    int ris;
    if (b == 0) {
        ris = a;
    } else {
        ris = mcdR(b, a % b);
    }
    return ris;
}
```

`mcdR(84, 30)` passa per le coppie (84, 30), (30, 24), (24, 6), (6, 0) e restituisce 6. La versione **estesa**, nelle slide extra, risalendo calcola anche i due coefficienti di Bézout.

::: prova Scrivi il passo ricorsivo di `esisteNegativoR(aLen, a, i)`, che dice se c'è un elemento negativo da `i` in poi. Qual è il caso base?
Caso base: `i == aLen`, risultato `false`. Passo: `ris = a[i] < 0 || esisteNegativoR(aLen, a, i + 1);`.
:::

> [!RICORDA]
> - «Per ogni»: `true` e `&&`. «Esiste»: `false` e `||`.
> - Stringhe: `*pStr == '\0'` e `pStr + 1`. Array: indice e involucro.
> - Niente cicli nelle funzioni ricorsive.

## 12A · Correttezza (mer 09/12)

La lezione parte da un fatto: un programma può passare i test ed essere sbagliato. Una funzione che cerca il massimo partendo da 0 funziona con i numeri positivi e sbaglia su `{-5, -2, -9}`, dove restituisce 0.

**Corretto** vuol dire: rispetta la **specifica** per tutti gli input ammessi. Il ragionamento che lo garantisce si scrive con tre tipi di asserzioni.

| Tipo | Quando vale | Esempio |
|---|---|---|
| precondizione | all'ingresso della funzione | `assert(aLen == 0 \|\| a != NULL);` |
| invariante | prima del ciclo e dopo ogni giro | `s` è la somma del prefisso |
| postcondizione | all'uscita | `s` è la somma di tutto l'array |

**La notazione.** Per parlare di tutti gli elementi le slide usano formule che non sono C:

| Formula | Vuol dire |
|---|---|
| `∀ j∈[0,i) : a[j] != key` | nessuno dei primi `i` elementi è `key` |
| `∃ j∈[0,n) : a[j] == key` | almeno uno dei primi `n` elementi è `key` |
| `Σ j∈[0,i) : a[j]` | la somma dei primi `i` elementi |

L'intervallo `[0, i)` esclude `i`. Su un intervallo vuoto il «per ogni» è vero, l'«esiste» è falso e la somma è 0. L'implicazione `p → q` in C si scrive `!p || q`.

**L'invariante sul prefisso.** Nel ciclo della somma, con `s = 0` e `i = 0` all'inizio e `s += a[i]; i++;` nel corpo, l'invariante è `s == Σ j∈[0,i) : a[j]`. Sull'array `{4, -1, 7, 2}` i valori di `s` all'inizio di ogni giro sono 0, 4, 3, 10, e all'uscita 12: ogni volta la somma degli elementi già guardati.

**Con la sentinella**, come nella ricerca che si ferma appena trova `key`, gli invarianti sono due:

```text
!found → ∀ j∈[0,i) : a[j] != key
 found → i < aLen && a[i] == key && ∀ j∈[0,i) : a[j] != key
```

Il primo vale mentre si cerca, il secondo dal momento in cui si trova. L'ipotesi dell'invariante utile è sempre lo stato in cui il ciclo **continua**.

**La postcondizione** si ricava dall'invariante e dalla condizione del ciclo falsa. Per la somma: `i == aLen`, quindi `s` è la somma di `[0, aLen)`. Per la ricerca la condizione `i < aLen && !found` è falsa in due modi, e la postcondizione ha due rami:

```text
(found && i < aLen && a[i] == key) || (!found && i == aLen)
```

È lo schema delle **triple di Hoare**, `{P} C {Q}`: se la precondizione vale e il programma termina, dopo vale la postcondizione.

::: prova Un ciclo `while (i < aLen && allPos)` mette `allPos` a `false` appena trova un elemento non positivo. Qual è l'invariante?
`allPos → ∀ j∈[0,i) : a[j] > 0`: finché `allPos` è vero, gli elementi già guardati sono tutti positivi. È uno degli esercizi delle slide.
:::

> [!RICORDA]
> - Precondizione prima, invariante a ogni giro, postcondizione dopo.
> - L'invariante parla del prefisso `[0, i)`.
> - Postcondizione = invariante + condizione del ciclo falsa.

## Verso l'esame

- **Funzione ricorsiva al PC**: il testo impone il tipo di ricorsione. Prima il caso base, poi che cosa si fa con l'elemento corrente, poi su che cosa si richiama. Se serve un indice, serve anche l'involucro.
- **Correttezza**: le slide della 12A chiudono con dodici domande a scelta, tutte «quale formula per `INV`, `PRECOND` o `POSTCOND`». Si guarda dove sta l'asserzione (dentro il ciclo: `[0, i)`; dopo: `[0, aLen)`), poi il quantificatore, poi il verso dell'implicazione.
- Negli appelli degli anni scorsi c'era anche il ragionamento all'indietro dalla postcondizione alla precondizione, che in queste slide non c'è.
- **Stato della memoria**: con una funzione ricorsiva va disegnato un frame per ogni chiamata aperta.

## Domande di ripasso

::: domanda Come si scrive un «per ogni» ricorsivo su un array?
Caso base sull'intervallo vuoto, con risultato `true`; passo: la condizione sull'elemento corrente, in `&&` con la chiamata sul resto.
:::

::: domanda A che cosa serve la funzione involucro?
A nascondere i parametri in più della funzione ricorsiva, come l'indice di partenza, dandole i valori iniziali.
:::

::: domanda Che cosa vuol dire che un programma è corretto?
Che rispetta la sua specifica per tutti gli input ammissibili.
:::

::: domanda Perché l'invariante di una scansione usa `[0, i)`?
Perché all'inizio del corpo del ciclo sono stati guardati gli elementi da 0 a `i - 1`; `a[i]` non ancora.
:::

::: domanda Come si ricava la postcondizione di un ciclo?
Mettendo insieme l'invariante e la negazione della condizione del ciclo, un ramo per ogni modo di uscire.
:::

## Quiz d'esame

L'esame di Programmazione I ha esercizi al PC e domande a scelta sulla correttezza. Le prime quattro domande sono **esercizi delle slide della 12A** (pagine 54, 56, 58 e 59, con la soluzione di pagina 63), che nella lezione non sono nel quiz. Le altre tre sono **sul modello** degli esercizi sulla ricorsione, con il codice di questo riassunto: l'ho compilato con gcc 16.1 e `-Wall -Werror` ed eseguito.

```quiz
D: Slide 54 della 12A. `while (i < aLen && ordinato) { assert(INV); if (a[i-1] > a[i]) { ordinato = false; } else { i++; } }`, con `ordinato = true` e `i = 1` all'inizio. Quale `INV` dice che, finché `ordinato` è vero, le coppie contigue già viste sono in ordine non decrescente?
+ `ordinato → ∀ j∈[1,i) : a[j-1] ≤ a[j]`
- `ordinato → ∃ j∈[1,i) : a[j-1] ≤ a[j]`
- `!ordinato → ∀ j∈[1,i) : a[j-1] > a[j]`
- `∀ j∈[0,aLen) : a[j-1] ≤ a[j]`
= L'ipotesi è lo stato in cui il ciclo continua, `ordinato`, e «tutte le coppie» è un «per ogni» sul prefisso `[1, i)`. Con `∃` basterebbe una coppia in ordine, ed è falsa sul prefisso vuoto. La formula con `!ordinato` dice che tutte le coppie viste sono fuori posto. Quella su `[0, aLen)` parla di tutto l'array e con `j = 0` legge `a[-1]`.

D: Slide 56 della 12A. `while (i < aLen && !existsZero) { assert(INV); if (a[i] == 0) { existsZero = true; } else { i++; } }`. Quale `INV` dice che, finché `existsZero` è falso, nessun elemento del prefisso è zero?
+ `!existsZero → ∀ j∈[0,i) : a[j] != 0`
- `existsZero → ∃ j∈[0,i) : a[j] == 0`
- `!existsZero → ∃ j∈[0,i) : a[j] != 0`
- `existsZero && a[i] == 0`
= «Nessuno è zero» è un «per ogni» con `!=`, sotto l'ipotesi `!existsZero`. La formula con ipotesi `existsZero` è falsa quando lo zero viene trovato: lo zero è in `a[i]`, non nel prefisso `[0, i)`. Con `∃` e `!=` basterebbe un solo elemento diverso da zero. `existsZero && a[i] == 0` è falsa per tutto il tempo in cui si cerca.

D: Slide 58 della 12A. Un ciclo `while (i < aLen)` aumenta `count` quando `a[i] % 2 == 0`, e poi fa `i++`. Quale invariante dice che `count` è il numero di elementi pari nel prefisso già visitato?
+ `count == |{ j∈[0,i) : a[j] % 2 == 0 }|`
- `count == |{ j∈[0,i] : a[j] % 2 == 0 }|`
- `count == Σ j∈[0,i) : a[j]`
- `∀ j∈[0,i) : a[j] % 2 == 0`
= Le due barre contano gli indici del prefisso `[0, i)` che rispettano la condizione. Con `[0, i]` si conta anche `a[i]`, che all'inizio del corpo non è stato ancora guardato. La sommatoria somma gli elementi invece di contarli. Il «per ogni» dice che sono tutti pari, e non nomina `count`.

D: Slide 59 della 12A. Dopo `for (i = 0; i < aLen; i++) { s += a[i]; }`, con `s = 0` all'inizio, quale postcondizione dice che `s` è la somma di tutti gli elementi?
+ `(i == aLen) && (s == Σ j∈[0,aLen) : a[j])`
- `(i == aLen) → s == a[aLen-1]`
- `(s == Σ j∈[1,aLen) : a[j]) && (i < aLen)`
- `s == Σ j∈[0,i) : a[i]`
= All'uscita `i` vale `aLen` e l'invariante dà la somma di `[0, aLen)`. La formula con `a[aLen-1]` dice che `s` è l'elemento in fondo all'array. Quella con `[1, aLen)` salta `a[0]` e chiede `i < aLen`, falso all'uscita. La formula con `a[i]` dentro la sommatoria somma `i` volte lo stesso elemento, e all'uscita `i` è fuori dall'array.

D: Sul modello della ricorsione su array. Quante volte viene chiamata `tuttiPariR` in tutto, involucro escluso, per `tuttiPari` sull'array `{4, 8, 3, 6}`?
+ 3
- 4
- 5
- 2
- 1
= Con `i` uguale a 0, 1 e 2. All'indice 2 il test `a[i] % 2 == 0` è falso e `&&` non fa partire la chiamata con `i` uguale a 3. 5 sarebbero le chiamate su un array di quattro elementi tutti pari, 4 quelle di chi dimentica il cortocircuito ma non conta il caso base.

D: Sul modello della ricorsione su stringhe. Che cosa stampa `stampaR("ciao")`, se `stampaR` è: `if (*pStr != '\0') { stampaR(pStr + 1); printf("%c", *pStr); }`?
+ `oaic`
- `ciao`
- `c`
- `o`
- Niente: il caso base non stampa
= La `printf` sta dopo la chiamata ricorsiva: ogni carattere viene stampato al ritorno, quindi la `o` in fondo alla stringa esce per prima. Con la `printf` prima della chiamata stamperebbe `ciao`. Il caso base non stampa, ma le quattro chiamate precedenti sì.

D: Sul modello della ricorsione aritmetica. Quante chiamate fa in tutto `mcdR(84, 30)`, compresa la prima, e che cosa restituisce?
+ 4 chiamate, restituisce 6
- 3 chiamate, restituisce 6
- 4 chiamate, restituisce 0
- 2 chiamate, restituisce 24
- 5 chiamate, restituisce 2
= Le coppie sono (84, 30), (30, 24), (24, 6) e (6, 0): quattro chiamate, e quella con la coppia (6, 0) restituisce 6. Chi non conta la chiamata del caso base ne trova 3. Lo 0 è il secondo numero della coppia finale, non il risultato.
```

## Fonti

- Gli appunti del laboratorio [Lab09](Lab09_ricorsione_1.html) e della lezione [12A](12A_correttezza.html), scritti sulle slide del canale B di Programmazione I (prof. Elvio Amparore, A.A. 2026/27).
- Le prime quattro domande del quiz sono gli esercizi delle pagine 54, 56, 58 e 59 delle slide «Correttezza», con le soluzioni di pagina 63.
- Il codice (`tuttiPariR`, `contaR`, `mcdR`, `stampaR`) è mio, compilato con gcc 16.1 (`-Wall -Werror`) ed eseguito: uscite e numero di chiamate sono quelli stampati dal programma.
