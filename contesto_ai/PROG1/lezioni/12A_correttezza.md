---
corso: PROG1
lezione: 12A
titolo: Correttezza
data: 2026-12-09
docenti: Elvio Amparore
simboli_logici: quantificatori
sopratitolo: Programmazione I · Teoria · Canale B · Lezione 12A
descrizione: >-
  Appunti della lezione 12A di Programmazione I (canale B): che cosa vuol dire che un programma è corretto,
  precondizioni, invarianti e postcondizioni scritte con assert, la notazione logica estesa e la sua traduzione in C,
  gli invarianti sul prefisso, la sentinella con i due invarianti, come si ricava la postcondizione, le triple di
  Hoare, con tutti i programmi provati, i dodici esercizi delle slide, quiz ed esercizi.
lede: >-
  Un programma che passa i test può essere sbagliato lo stesso. Per sapere che è corretto bisogna scrivere che cosa
  deve essere vero all'inizio, a ogni giro del ciclo e alla fine, e controllare che il codice lo mantenga. In C queste
  frasi si scrivono con assert.
materiale: slide
scheda:
  Slide: 12A_correttezza («Correttezza. Il programma come traduzione di un ragionamento, il ruolo delle asserzioni») · 63 pagine
  Lezione: mercoledì 09/12
  Corso: Prof. Elvio Amparore · A.A. 2026/27
  Tempo di studio: 100 minuti, con carta e penna per le tabelle dei giri
fonte: >-
  Slide «Correttezza. Il programma come traduzione di un ragionamento, il ruolo delle asserzioni» (12A_correttezza),
  Programmazione I – Teoria, canale B, A.A. 2026/27
appunti_html: appunti/PROG1/12A_correttezza.html
genera_html: true
---

## In breve

- Un programma è **corretto** se rispetta la sua **specifica** per tutti gli input ammessi. I test mostrano che ci sono errori, non che non ce ne sono.
- Il ragionamento che sta dietro al codice si scrive in tre tipi di frasi: la **precondizione** (vera all'inizio), l'**invariante** (vero a ogni giro del ciclo) e la **postcondizione** (vera alla fine).
- In C queste frasi si scrivono con `assert`. Per dire «tutti gli elementi», «esiste un elemento» e «la somma degli elementi» le slide usano una **notazione logica estesa**, che non è C ma si traduce sempre in una funzione con un ciclo.
- Negli algoritmi che scorrono un array l'invariante parla del **prefisso** `[0, i)`: gli elementi già guardati.
- Con una variabile **sentinella** gli invarianti sono due, uno per ogni valore della sentinella, scritti come «se… allora…».
- **Invariante più condizione del ciclo falsa** danno la postcondizione. È lo schema delle **triple di Hoare**.

> [!CANALI]
> **Canale B.** Sul Moodle del corso queste slide sono nella settimana del 7 dicembre, insieme al laboratorio 9. In quella settimana c'è stata una sola lezione di teoria, mercoledì 09/12, perché l'8 era festa: ho messo quella data. Il Moodle non dice fino a che pagina si è arrivati in aula.
>
> **Canali A e C.** Le slide 2026/27 dei canali A e C su questo argomento non le ho viste. L'esame è unico.
>
> **Quattro avvisi sulle slide.**
>
> - Le asserzioni con $\forall$, $\exists$ e $\Sigma$ sono **pseudo-C**: non si compilano. In questa pagina ogni esempio ha anche la versione in C vero, con una funzione di supporto al posto della formula.
> - Slide 10: la riga `(aLen == 0) → sum == (Σ …) == 0` va letta «se l'array è vuoto, `sum` vale 0, come la somma di zero elementi». Scritta così in C sarebbe un confronto tra un vero/falso e 0.
> - Slide 34 e 39: `ordinatoNonDecr` ha due `return`. All'esame le funzioni iterative ne devono avere una sola: la versione con una `return` è negli esercizi.
> - Slide 57 e 62: gli esercizi usano `INT_MIN` e `INT_MAX`, che stanno in `<limits.h>`.
>
> Tutti i programmi li ho compilati con gcc 16.1, con `-Wall -Werror`, ed eseguiti. Le funzioni con le asserzioni le ho provate su 20 000 array a caso, anche vuoti e con il puntatore `NULL`: nessuna asserzione è mai risultata falsa, e i risultati coincidono con un calcolo fatto a parte.

## Funziona non vuol dire corretto (slide 2–5)

Questa funzione dovrebbe restituire il massimo di un array:

```c
int massimoSbagliato(size_t aLen, const int a[]) {
    int maxVal = 0;
    for (size_t i = 0; i < aLen; i++) {
        if (a[i] > maxVal) {
            maxVal = a[i];
        }
    }
    return maxVal;
}
```

Sull'array `{4, -1, 7, 2}` restituisce 7, che è giusto. Su `{-5, -2, -9}` restituisce 0, che nell'array non c'è nemmeno: il massimo è $-2$. Chi prova la funzione solo con numeri positivi la vede funzionare sempre.

È il punto di partenza delle slide: un programma può stampare risultati plausibili ed essere sbagliato, passare i test e fallire in un caso limite. Dijkstra lo ha detto così: i test possono mostrare la presenza di errori, mai la loro assenza.

Per parlare di correttezza serve prima dire **che cosa** il programma deve fare. Questa descrizione è la **specifica**: quali input sono ammessi, e quale risultato deve uscire per ognuno.

> [!DEF] Programma corretto (slide 3)
> Un programma è **corretto** se rispetta la specifica per **tutti** gli input ammissibili: quando le condizioni iniziali sono valide, il risultato finale è quello previsto.

**Come si legge.** «Corretto» è sempre rispetto a una specifica. `massimoSbagliato` è corretta per la specifica «massimo di un array non vuoto di numeri positivi», e sbagliata per «massimo di un array di interi».

Il codice dice **come** avviene il calcolo. Non dice **perché** il risultato è giusto: quel ragionamento sta nella testa di chi programma. L'idea della lezione è scriverlo accanto al codice, in frasi che il programma stesso controlla mentre gira. In C lo strumento c'è già dalla [06B](06B_chiamata_funzioni.html): `assert(condizione)`, da `<assert.h>`, ferma il programma se la condizione è falsa. Le slide le chiamano trappole logiche: scattano quando succede qualcosa che, secondo il ragionamento, non poteva succedere.

::: prova Per quale specifica `massimoSbagliato` è corretta anche sull'array vuoto?
Per una specifica che dica «restituisce 0 se l'array è vuoto, altrimenti il massimo tra 0 e gli elementi». Con l'array vuoto il ciclo non gira e la funzione restituisce 0.
:::

> [!RICORDA]
> - Corretto = specifica rispettata per tutti gli input ammessi.
> - I test trovano errori, non dimostrano che non ce ne sono.
> - Il perché del codice si scrive con le asserzioni.

## Tre momenti, tre tipi di condizioni (slide 6 e 14)

Le condizioni da scrivere sono di tre tipi, uno per ogni momento dell'esecuzione.

| Tipo | Quando vale | Che cosa dice |
|---|---|---|
| **Precondizione** | prima, all'ingresso della funzione | gli argomenti e i dati sono quelli che l'algoritmo si aspetta |
| **Invariante** | durante, a ogni giro del ciclo | le variabili sono in una relazione che non cambia mai |
| **Postcondizione** | dopo, all'uscita | il risultato è quello promesso dalla specifica |

```grafico
titolo: I tre momenti. La precondizione P vale all'ingresso. L'invariante I vale prima del primo giro e dopo ogni giro. La postcondizione Q vale all'uscita, e si ricava dall'invariante più il fatto che la condizione del ciclo è diventata falsa
x: 0 12
y: 0 4.4
assi: no
griglia: no
proporzioni: libere
poligono: 0.4 1.4 2.8 1.4 2.8 2.8 0.4 2.8 | blu
testo: 1.6 2.3 | blu | "P"
testo: 1.6 1.8 | blu | "prima"
freccia: 2.8 2.1 4.4 2.1 | grigio
poligono: 4.4 1.4 7.6 1.4 7.6 2.8 4.4 2.8 | ambra
testo: 6.0 2.3 | ambra | "I"
testo: 6.0 1.8 | ambra | "a ogni giro"
freccia: 7.6 2.1 9.2 2.1 | grigio
poligono: 9.2 1.4 11.6 1.4 11.6 2.8 9.2 2.8 | verde
testo: 10.4 2.3 | verde | "Q"
testo: 10.4 1.8 | verde | "dopo"
arco: 6.0 2.8 1.0 0.35 2.79 | ambra
testo: 6.0 4.1 | ambra | "il ciclo ripete"
testo: 8.4 0.8 | grigio | "condizione falsa"
```

In un'esecuzione regolare **tutte le asserzioni sono vere**. Se una risulta falsa, c'è un errore logico: è stata violata una precondizione (chi ha chiamato la funzione ha sbagliato), un invariante o una postcondizione (ha sbagliato chi ha scritto la funzione).

::: prova In una funzione che calcola la media di un array, «la lunghezza è maggiore di zero» che tipo di condizione è? E «il valore restituito è la somma divisa per la lunghezza»?
La prima è una precondizione: deve valere all'ingresso, altrimenti si divide per zero. La seconda è una postcondizione: descrive il risultato.
:::

> [!RICORDA]
> - Precondizione: prima. Invariante: a ogni giro. Postcondizione: dopo.
> - Un'asserzione falsa segnala un errore nel ragionamento o nel codice.

## La notazione logica estesa (slide 7–12)

Molte condizioni sugli array parlano di **tutti** gli elementi, o di **almeno uno**, o della loro **somma**. In C per dirlo serve un ciclo, e dentro una `assert` un ciclo non ci sta. Le slide adottano allora una scrittura più compatta, simile a quella di Fondamenti, che chiamano **notazione logica estesa**.

Tre esempi, con la lettura:

| Formula | Si legge | È vera quando |
|---|---|---|
| `∀ j∈[0,aLen) : a[j] >= 0` | «per ogni `j` da 0 ad `aLen` escluso, `a[j]` è maggiore o uguale a 0» | tutti gli elementi sono non negativi |
| `∃ j∈[0,n) : a[j] == key` | «esiste un `j` da 0 a `n` escluso con `a[j]` uguale a `key`» | almeno uno dei primi `n` elementi è `key` |
| `Σ j∈[0,n) : a[j]` | «la somma degli `a[j]` per `j` da 0 a `n` escluso» | è un numero: la somma dei primi `n` elementi |

La forma è sempre la stessa: un **operatore**, una **variabile** con il suo **intervallo**, i due punti, e l'**espressione** da valutare per ogni valore della variabile.

- $\forall$ e $\exists$ danno un vero o falso. Sono i **quantificatori**.
- $\Sigma$, $\Pi$, `max` e `min` danno un numero. Le slide li chiamano **operatori di riduzione**: riducono tanti valori a uno solo.

L'intervallo è **semiaperto**: `[a, b)` comprende `a` ed esclude `b`, quindi va da `a` a `b - 1`. `[0, aLen)` sono esattamente gli indici validi dell'array. `[0, 0)` è vuoto.

Gli altri simboli sono i connettivi: `∧` è `&&`, `∨` è `||`, `¬` è `!`, e la freccia `→` è il «se… allora…».

> [!TRAPPOLA] L'intervallo vuoto
> Su un intervallo vuoto un «per ogni» è **vero**, un «esiste» è **falso** e una somma vale **0**. È lo stesso fatto visto nella [07A](07A_algoritmi_su_array.html) con l'array vuoto: non c'è nessun elemento che possa smentire il «per ogni», e nessuno che possa confermare l'«esiste».

### Dalla formula al C

La notazione estesa **non è C**: non si compila. Ma ogni formula si traduce in una funzione di supporto, che la `assert` chiama. Per `∀ j∈[0,aLen) : a[j] >= 0`:

```c
// realizza  ∀ j∈[0,n) : a[j] >= 0
bool tuttiNonNegativi(size_t n, const int a[]) {
    bool tutti = true;
    for (size_t j = 0; j < n && tutti; j++) {
        if (a[j] < 0) {
            tutti = false;   // trovato un controesempio
        }
    }
    return tutti;
}

void funzioneSuArrayNonNegativo(size_t aLen, const int a[]) {
    assert(tuttiNonNegativi(aLen, a));   // ∀ j∈[0,aLen) : a[j] >= 0
    // ... resto dell'algoritmo ...
}
```

È lo schema del «per ogni» della 07A: si parte da `true` e si cerca un controesempio.

Resta da tradurre la freccia. In C non c'è un operatore «se… allora…», ma un'implicazione è falsa in un caso solo: ipotesi vera e conclusione falsa. Quindi:

| Notazione estesa | In C |
|---|---|
| `p → q` | `!p \|\| q` |
| `!found → ...` | `found \|\| ...` |
| `p ↔ q`, con `p` e `q` di tipo `bool` | `p == q` |

::: prova Scrivi in notazione estesa: «nessuno dei primi `i` elementi di `a` è uguale a `key`». Quanto vale con `i = 0`?
`∀ j∈[0,i) : a[j] != key`. Con `i = 0` l'intervallo è vuoto e la formula è vera.
:::

> [!RICORDA]
> - `∀` tutti, `∃` almeno uno, `Σ` somma; l'intervallo `[a, b)` esclude `b`.
> - Sull'intervallo vuoto: `∀` vero, `∃` falso, `Σ` zero.
> - Non è C: ogni formula diventa una funzione con un ciclo. `p → q` si scrive `!p || q`.

## Le precondizioni (slide 15–19)

Una precondizione dice che cosa deve essere vero **quando la funzione comincia** perché il suo comportamento abbia senso. Le slide la paragonano a un contratto: la funzione è scritta supponendo che la precondizione valga, e se non vale non garantisce niente.

La più comune riguarda l'array ricevuto:

```c
void stampaArray(size_t aLen, const int a[]) {
    assert(aLen == 0 || a != NULL);
    for (size_t i = 0; i < aLen; i++) {
        printf("%d ", a[i]);
    }
    printf("\n");
}
```

Il ragionamento che porta a quella riga:

1. la funzione legge `a[i]` per gli indici in `[0, aLen)`;
2. se `aLen` è maggiore di 0, legge almeno `a[0]`: il puntatore `a` non può essere `NULL`;
3. se `aLen` è 0, non legge niente: `a` può anche essere `NULL`.

A parole: «se la lunghezza è maggiore di zero, allora il puntatore non è nullo». È un'implicazione, e tradotta con la regola di prima dà `aLen == 0 || a != NULL`.

Gli altri tre esempi delle slide:

| Funzione | Precondizione | Che cosa garantisce |
|---|---|---|
| `processaIntervallo(aLen, a, left, right)` | `left <= right && right <= aLen` | l'intervallo `[left, right)` è ben fatto e sta dentro l'array |
| `dividi(num, den)` | `den != 0` | la divisione è definita |
| `selezionaInRange(bLen, b, aCap, p_aLen, a, minVal, maxVal)` | `bLen == 0 \|\| b != NULL`, `aCap == 0 \|\| a != NULL`, `p_aLen != NULL`, `minVal <= maxVal` | i due array sono validi, c'è dove scrivere la lunghezza del risultato, l'intervallo dei valori non è rovesciato |

Nell'ultima le precondizioni sono quattro asserzioni separate, una per riga: se una scatta, il messaggio dice quale.

> [!TRAPPOLA] Precondizione e input dell'utente
> Una precondizione falsa è un errore **di chi chiama la funzione**, cioè del programma. Non è il modo per controllare quello che scrive l'utente: un denominatore 0 letto con `scanf` va gestito con un `if` e un messaggio, prima di chiamare `dividi`.

::: prova Una funzione `copia(size_t n, const int src[], int dst[])` copia `n` elementi da `src` a `dst`. Quali precondizioni scrivi?
`assert(n == 0 || src != NULL);` e `assert(n == 0 || dst != NULL);`. Con `n` uguale a 0 la funzione non tocca nessuno dei due array.
:::

> [!RICORDA]
> - Precondizione: il contratto con chi chiama.
> - Array valido: `aLen == 0 || a != NULL`.
> - Una asserzione per ogni condizione.

## L'invariante parla del prefisso (slide 20–24)

Un **invariante** di un ciclo è una condizione che è vera prima del primo giro e resta vera dopo ogni giro. Spiega **perché** il ciclo funziona: se a ogni passo la proprietà si conserva, alla fine vale ancora, e da lì si ricava il risultato.

Molti algoritmi scorrono l'array da sinistra a destra con un indice `i`. Dopo `i` giri hanno guardato gli elementi di indice da 0 a `i - 1`, cioè l'intervallo `[0, i)`. Le slide lo chiamano **prefisso**.

```grafico
titolo: Il prefisso [0, i) a metà della scansione di un array di 6 elementi, con i = 3. In verde gli elementi già guardati, in ambra quello che sta per essere guardato, in grigio quelli ancora da guardare. L'invariante dice qualcosa solo sulla parte verde
x: 0 10
y: 0.6 4.2
assi: no
griglia: no
proporzioni: libere
poligono: 1.0 2.0 2.3 2.0 2.3 3.0 1.0 3.0 | verde | pieno
poligono: 2.3 2.0 3.6 2.0 3.6 3.0 2.3 3.0 | verde | pieno
poligono: 3.6 2.0 4.9 2.0 4.9 3.0 3.6 3.0 | verde | pieno
poligono: 4.9 2.0 6.2 2.0 6.2 3.0 4.9 3.0 | ambra | pieno
poligono: 6.2 2.0 7.5 2.0 7.5 3.0 6.2 3.0 | grigio
poligono: 7.5 2.0 8.8 2.0 8.8 3.0 7.5 3.0 | grigio
testo: 1.65 1.6 | grigio | "0"
testo: 2.95 1.6 | grigio | "1"
testo: 4.25 1.6 | grigio | "2"
testo: 5.55 1.6 | ambra | "i = 3"
testo: 6.85 1.6 | grigio | "4"
testo: 8.15 1.6 | grigio | "5"
testo: 2.95 3.6 | verde | "prefisso [0, i)"
testo: 7.5 3.6 | grigio | "da guardare"
```

Il principio delle slide: **l'invariante si scrive come proprietà del prefisso già elaborato.** Prima del primo giro il prefisso è `[0, 0)`, vuoto. A ogni giro cresce di un elemento. Alla fine è `[0, aLen)`, tutto l'array.

L'esempio è la somma:

```text
int sommaArray(size_t aLen, const int a[]) {
    size_t i = 0;   // indice della scansione
    int s = 0;      // valore iniziale della somma
    while (i < aLen) {
        assert(s == Σ j∈[0,i) : a[j]);      // invariante di ciclo
        s += a[i];
        i++;
    }
    assert(s == Σ j∈[0,aLen) : a[j]);       // postcondizione
    return s;
}
```

L'invariante dice: «`s` è la somma del prefisso `[0, i)`». Sull'array `{4, -1, 7, 2}`, all'inizio di ogni giro:

| `i` | prefisso `[0, i)` | somma del prefisso | `s` |
|---|---|---|---|
| 0 | vuoto | 0 | 0 |
| 1 | `{4}` | 4 | 4 |
| 2 | `{4, -1}` | 3 | 3 |
| 3 | `{4, -1, 7}` | 10 | 10 |
| uscita, 4 | `{4, -1, 7, 2}` | 12 | 12 |

Le ultime due colonne sono uguali in ogni riga: è l'invariante. Il perché, in tre passi:

1. **all'inizio** `i` vale 0, il prefisso è vuoto, la sua somma è 0, e `s` vale 0;
2. **a ogni giro** il corpo aggiunge `a[i]` a `s` e aumenta `i`: il prefisso guadagna proprio l'elemento appena sommato;
3. **alla fine** `i` vale `aLen`, il prefisso è tutto l'array, e `s` è la somma di tutto l'array.

In C vero la formula diventa una funzione di supporto:

```c
// realizza  Σ j∈[0,n) : a[j]
int sommaPrefisso(size_t n, const int a[]) {
    int s = 0;
    for (size_t j = 0; j < n; j++) {
        s += a[j];
    }
    return s;
}

int sommaArray(size_t aLen, const int a[]) {
    assert(aLen == 0 || a != NULL);            // precondizione
    int s = 0;
    size_t i = 0;
    while (i < aLen) {
        assert(s == sommaPrefisso(i, a));      // invariante
        s += a[i];
        i++;
    }
    assert(s == sommaPrefisso(aLen, a));       // postcondizione
    return s;
}
```

> [!NOTA] Non è un controllo circolare?
> `sommaPrefisso` calcola la somma con lo stesso ciclo di `sommaArray`, quindi qui l'asserzione controlla poco. Il valore sta nella **formula**: obbliga a dire che cosa vale `s` a metà del lavoro, e non solo alla fine. Le asserzioni così rallentano molto il programma (a ogni giro rifanno la somma da capo): sono uno strumento per ragionare e per provare, e con `-DNDEBUG` spariscono.

> [!TRAPPOLA] Gli estremi dell'intervallo
> L'asserzione sta **all'inizio** del corpo, prima di `s += a[i]`: in quel punto `a[i]` non è ancora stato sommato. Per questo l'intervallo è `[0, i)` e non `[0, i]`. L'ho provato: con `[0, i]` la condizione è falsa già al primo giro, con `[1, i)` è falsa dal secondo. È la prima domanda degli esercizi delle slide.

::: prova Un ciclo calcola il prodotto degli elementi di un array con `p = 1` all'inizio e `p *= a[i]` nel corpo. Qual è l'invariante? Che cosa restituisce sull'array vuoto?
`p == Π j∈[0,i) : a[j]`: `p` è il prodotto del prefisso. Sull'array vuoto restituisce 1, il prodotto di zero fattori.
:::

> [!RICORDA]
> - Prefisso `[0, i)`: gli elementi già guardati.
> - L'invariante è una proprietà del prefisso.
> - All'inizio il prefisso è vuoto, alla fine è tutto l'array.

## Con la sentinella, due invarianti (slide 25–33)

La ricerca di un elemento si ferma appena lo trova. Usa una variabile booleana, la **sentinella**, che ricorda se l'elemento è stato trovato:

```c
bool found = false;   // sentinella
size_t i = 0;         // indice di scansione
while (i < aLen && !found) {
    if (a[i] == key) {
        found = true;
    } else {
        i++;
    }
}
```

Quando trova `key`, il ciclo **non** aumenta `i`: così all'uscita `i` è rimasto sulla posizione trovata. Sull'array `{4, -1, 7, 2}` con `key` uguale a 7:

| Giro | `i` | `a[i]` | Che cosa fa | `found` dopo |
|---|---|---|---|---|
| 1 | 0 | 4 | diverso: `i++` | `false` |
| 2 | 1 | $-1$ | diverso: `i++` | `false` |
| 3 | 2 | 7 | uguale: `found = true`, `i` resta 2 | `true` |

Poi la condizione `i < aLen && !found` è falsa, perché `!found` è falso, e il ciclo finisce con `i` uguale a 2.

Qui il ciclo può trovarsi in **due stati diversi**, e per ognuno c'è una frase vera:

- finché `found` è `false`: nessun elemento del prefisso `[0, i)` è uguale a `key`. Il prefisso è stato escluso;
- quando `found` è `true`: `a[i]` è uguale a `key`, e prima di `i` non c'era. Quindi `i` è la **prima occorrenza**.

Ognuna delle due frasi vale in uno stato solo. Per farne due condizioni vere **sempre** le slide le scrivono come implicazioni:

> [!DEF] I due invarianti della ricerca (slide 26)
> - **INV1**, non trovato: `!found → ∀ j∈[0,i) : a[j] != key`
> - **INV2**, trovato: `found → i < aLen && a[i] == key && ∀ j∈[0,i) : a[j] != key`

**Come si legge.** INV1: «se non ho ancora trovato `key`, allora nel prefisso non c'è». INV2: «se l'ho trovato, allora `i` è un indice valido, `a[i]` è `key`, e nel prefisso non c'era». Un'implicazione con l'ipotesi falsa è vera qualunque cosa dica la conclusione: quando `found` è `false`, INV2 è vero senza che ci sia niente da controllare, e viceversa.

Il controllo si fa in tre momenti.

**All'inizio.** `i` vale 0 e `found` è `false`. INV1: il prefisso è vuoto, e un «per ogni» sul vuoto è vero. INV2: l'ipotesi `found` è falsa, quindi l'implicazione è vera.

**A ogni giro**, due casi:

1. `a[i] != key`. L'elemento corrente si aggiunge a quelli esclusi: dopo `i++`, INV1 vale sul prefisso nuovo. `found` è ancora `false`, quindi INV2 resta vero;
2. `a[i] == key`. Si mette `found = true` e `i` non si muove. INV2 vale: `i < aLen` per la condizione del ciclo, `a[i] == key` per il test appena fatto, e il prefisso era escluso per INV1. INV1 diventa vero perché la sua ipotesi `!found` è falsa.

**All'uscita** la condizione `i < aLen && !found` è falsa. Quindi vale `i == aLen` oppure `found`:

1. si esce con `found` vero: per INV2, `a[i]` è `key` ed è la prima occorrenza;
2. si esce con `i == aLen` e `found` falso: per INV1, nessun elemento di `[0, aLen)` è `key`.

Mettendo insieme i due esiti con un «oppure» si ottiene la postcondizione:

```text
assert( ( found && i < aLen  && a[i] == key && ∀ j∈[0,i) : a[j] != key) ||
        (!found && i == aLen && ∀ j∈[0,aLen) : a[j] != key) );
```

A parole: o `key` è stato trovato, `i` è la sua posizione ed è la prima; oppure non è stato trovato, l'array è stato guardato tutto e gli elementi sono tutti diversi da `key`.

La funzione completa, in C vero:

```c
// realizza  ∀ j∈[0,n) : a[j] != key
bool nessunoUguale(size_t n, const int a[], int key) {
    bool nessuno = true;
    for (size_t j = 0; j < n && nessuno; j++) {
        if (a[j] == key) {
            nessuno = false;
        }
    }
    return nessuno;
}

bool esisteInArray(size_t aLen, const int a[], int key) {
    assert(aLen == 0 || a != NULL);                               // precondizione
    bool found = false;
    size_t i = 0;
    while (i < aLen && !found) {
        assert(found || nessunoUguale(i, a, key));                // INV1
        if (a[i] == key) {
            found = true;
            assert(!found || (i < aLen && a[i] == key
                              && nessunoUguale(i, a, key)));      // INV2
        } else {
            i++;
        }
    }
    assert((found && i < aLen && a[i] == key && nessunoUguale(i, a, key))
           || (!found && i == aLen && nessunoUguale(aLen, a, key)));   // postcondizione
    return found;
}
```

`!found → …` è diventato `found || …`, e `found → …` è diventato `!found || …`, con la regola della freccia.

::: prova Sull'array `{4, -1, 7, 2}` con `key` uguale a 5, con quali valori di `i` e `found` finisce il ciclo? Quale dei due invarianti dice qualcosa?
Finisce con `i` uguale a 4 e `found` falso. Dice qualcosa INV1: nessun elemento di `[0, 4)` è uguale a 5. INV2 è vero a vuoto, perché `found` è falso.
:::

> [!RICORDA]
> - Sentinella: due stati, due invarianti, scritti come implicazioni.
> - Quando si trova l'elemento `i` non avanza: resta sulla prima occorrenza.
> - Postcondizione: i due esiti dell'uscita, uniti da «oppure».

## Lo stesso schema: l'array ordinato (slide 34–39)

`ordinatoNonDecr` restituisce `true` se ogni elemento è minore o uguale al successivo. Lo schema è quello della ricerca, con tre differenze:

- si confrontano **coppie** di vicini, `a[i-1]` e `a[i]`, quindi si parte da `i` uguale a 1;
- il prefisso delle coppie già controllate è `[1, i)`;
- la sentinella `ordinato` parte da `true` e diventa `false` alla prima coppia fuori posto. È un «per ogni», mentre la ricerca era un «esiste».

```text
bool ordinatoNonDecr(size_t aLen, const int a[]) {
    assert(aLen == 0 || a != NULL);
    if (aLen < 2)
        return true;   // vuoto o con un elemento: ordinato
    size_t i = 1;
    bool ordinato = true;
    while (i < aLen && ordinato) {
        assert(ordinato → ∀ j∈[1,i) : a[j-1] ≤ a[j]);                     // INV1
        if (a[i-1] > a[i]) {
            ordinato = false;
            assert(!ordinato → (i < aLen) && (a[i-1] > a[i]) &&
                               (∀ j∈[1,i) : a[j-1] ≤ a[j]));              // INV2
        } else {
            i++;
        }
    }
    assert( (ordinato && i == aLen) || (!ordinato && i < aLen) );
    assert(( ordinato && ∀ j∈[1,aLen) : a[j-1] ≤ a[j]) ||
           (!ordinato && (i < aLen) && (a[i-1] > a[i]) && (∀ j∈[1,i) : a[j-1] ≤ a[j])) );
    return ordinato;
}
```

I due invarianti:

- **INV1**: se `ordinato` è vero, tutte le coppie del prefisso `[1, i)` sono in ordine;
- **INV2**: se `ordinato` è falso, la coppia `(i-1, i)` è fuori posto, ed è la **prima**: prima di lei era tutto in ordine.

Sull'array `{1, 5, 4, 9}`: con `i` uguale a 1 la coppia `(1, 5)` è in ordine e `i` diventa 2; con `i` uguale a 2 la coppia `(5, 4)` è fuori posto, `ordinato` diventa `false` e `i` resta 2. All'uscita INV2 dice che la prima violazione è tra le posizioni 1 e 2.

All'inizio `i` vale 1 e il prefisso `[1, 1)` è vuoto: INV1 è vero a vuoto. Il resto del controllo è uguale a quello della ricerca. Il caso `aLen < 2` è trattato a parte per l'array vuoto: lì `i` parte da 1, che è già oltre `aLen`. La prima asserzione dopo il ciclo chiede `i == aLen`, e sarebbe falsa.

::: prova Sull'array `{2, 2, 3}`, quante volte gira il ciclo e con quali valori finisce?
Due volte: le coppie `(2, 2)` e `(2, 3)` sono in ordine. Finisce con `i` uguale a 3 e `ordinato` vero. INV1 con `i == aLen` dice che tutte le coppie sono in ordine.
:::

> [!RICORDA]
> - «Esiste»: sentinella che parte da `false`. «Per ogni»: sentinella che parte da `true`.
> - Coppie di vicini: si parte da 1, prefisso `[1, i)`.

## Dall'invariante alla postcondizione (slide 40–42)

La **postcondizione** dice che cosa è vero alla fine, se il programma è corretto e la precondizione valeva. Non va inventata: si **ricava**. All'uscita dal ciclo si sanno due cose, l'invariante (che vale ancora) e la condizione del ciclo falsa.

Per la somma:

| | |
|---|---|
| invariante | `s == Σ j∈[0,i) : a[j]` |
| condizione falsa | `i == aLen` |
| quindi | `s == Σ j∈[0,aLen) : a[j]` |

Basta sostituire `i` con `aLen` nell'invariante. Con la sentinella la condizione falsa lascia due possibilità, e la postcondizione ha due rami uniti da «oppure», come nella sezione sulla ricerca.

Una postcondizione può avere una riga in più per i **casi limite**. Per la somma:

```text
assert((aLen == 0) → (s == 0));   // array vuoto: la somma è zero
```

In C: `assert(aLen != 0 || s == 0);`. Scriverla obbliga a chiedersi che cosa fa la funzione sull'array vuoto. `massimoSbagliato` dell'inizio cade proprio su un caso che nessuno aveva guardato.

> [!METODO] Ricavare la postcondizione di un ciclo
> 1. Scrivi l'invariante.
> 2. Scrivi la negazione della condizione del ciclo. Se la condizione è `A && B`, la negazione è «non `A`, oppure non `B`».
> 3. Per ogni modo di uscire, metti insieme l'invariante e quel modo, e scrivi che cosa si può concludere.
> 4. Unisci i risultati con «oppure».
> 5. Aggiungi i casi limite: array vuoto, un solo elemento.

::: prova Un ciclo `while (i < aLen)` ha l'invariante «`maxVal` è maggiore o uguale a tutti gli elementi di `[0, i)`». Qual è la postcondizione che se ne ricava? Basta per dire che `maxVal` è il massimo?
«`maxVal` è maggiore o uguale a tutti gli elementi di `[0, aLen)`». Non basta: anche un numero enorme la rispetta. Per il massimo serve in più che `maxVal` sia uno degli elementi, cioè `∃ j∈[0,aLen) : a[j] == maxVal`, quando l'array non è vuoto.
:::

> [!RICORDA]
> - Postcondizione = invariante + condizione del ciclo falsa.
> - Con la sentinella: un ramo per ogni modo di uscire.
> - Una riga per i casi limite.

## Lo schema generale: le triple di Hoare (slide 43–49)

Quello che si è fatto negli esempi ha una forma generale, che porta il nome di Hoare (1969).

> [!DEF] Tripla di Hoare (slide 45)
> $$\{P\}\ C\ \{Q\}$$
> $P$ è la precondizione, $C$ è il programma (o il ciclo), $Q$ è la postcondizione. La tripla dice: se $P$ è vera prima di eseguire $C$, e $C$ termina, allora $Q$ è vera dopo.

**Come si legge.** È una promessa con due condizioni: vale solo partendo da uno stato in cui $P$ è vera, e solo se $C$ finisce. Della terminazione la tripla non dice niente: va mostrata a parte.

Quando $C$ è un ciclo, la tripla si dimostra con un invariante $I(i)$, che dipende dall'indice. Servono tre controlli:

| Controllo | Che cosa si mostra | Nella somma |
|---|---|---|
| **base** | $I(0)$ vale prima del ciclo | prefisso vuoto, `s` vale 0 |
| **passo** | se valgono $I(i)$ e la condizione, dopo il corpo vale $I(i+1)$ | sommando `a[i]` il prefisso cresce di uno |
| **fine** | $I$ con l'indice finale, più la condizione falsa, danno $Q$ | con `i == aLen` il prefisso è tutto l'array |

Base e passo sono un'**induzione sul numero di giri**: è lo stesso schema delle lezioni di Fondamenti sugli invarianti ([20](../FDA/20_invarianti_potenza_veloce.html) e [21](../FDA/21_invarianti_vettori_somma_zeri.html)).

In C la struttura diventa tre gruppi di asserzioni:

```text
// { P }  precondizione
assert(aLen == 0 || a != NULL);
int s = 0;
size_t i = 0;
while (i < aLen) {
    // { I(i) }  invariante
    assert(s == Σ j∈[0,i) : a[j]);
    s += a[i];
    i++;
}
// { Q }  postcondizione
assert(s == Σ j∈[0,aLen) : a[j]);
return s;
```

Le asserzioni hanno due usi. Rendono **visibile il ragionamento**: chi legge vede le ipotesi e le proprietà che il codice deve rispettare. E fanno emergere **subito** un errore: un'ipotesi violata ferma il programma nel punto in cui succede, invece di produrre un risultato sbagliato molte righe dopo.

::: prova Nella tripla $\{P\}\ C\ \{Q\}$ di `dividi`, che cosa sono $P$ e $Q$?
$P$ è `den != 0`. $Q$ è «il valore restituito è `num / den`». Se `den` vale 0 la tripla non promette niente.
:::

> [!RICORDA]
> - $\{P\}\ C\ \{Q\}$: se vale $P$ e $C$ termina, dopo vale $Q$.
> - Per un ciclo: base, passo, fine.
> - Base e passo sono un'induzione sui giri.

## I simboli di questa lezione

| Simbolo | Si legge | Vuol dire | Esempio |
|---|---|---|---|
| `∀ j∈[0,n) : …` | «per ogni j da 0 a n escluso» | la condizione vale per tutti gli indici dell'intervallo | `∀ j∈[0,aLen) : a[j] >= 0` |
| `∃ j∈[0,n) : …` | «esiste un j da 0 a n escluso» | la condizione vale per almeno un indice | `∃ j∈[0,n) : a[j] == key` |
| `Σ j∈[0,n) : a[j]` | «somma degli a[j] per j da 0 a n escluso» | la somma dei primi `n` elementi | 12 per `{4, -1, 7, 2}` e `n = 4` |
| `[a, b)` | «da a a b escluso» | gli interi da `a` a `b - 1` | `[0, 3)` è 0, 1, 2 |
| `p → q` | «se p allora q» | falsa solo con `p` vero e `q` falso; in C `!p \|\| q` | `!found → …` |
| `p ↔ q` | «p se e solo se q» | `p` e `q` hanno lo stesso valore | `tuttiNeg ↔ ∀ …` |
| `\|{ j∈[0,n) : … }\|` | «il numero dei j per cui…» | quanti indici rispettano la condizione | quanti elementi pari |
| $\{P\}\ C\ \{Q\}$ | «P, C, Q» | tripla di Hoare | `{den != 0} r = num / den; {…}` |

## Verso l'esame

Nello scritto al PC c'è una parte sulla **correttezza**. Le slide chiudono con dodici domande a scelta, tutte dello stesso tipo: un pezzo di codice con un commento che dice a parole che cosa deve valere, una `assert(INV)`, `assert(PRECOND)` o `assert(POSTCOND)`, e quattro formule tra cui scegliere. Di questa lezione servono:

1. **leggere** una formula in notazione estesa e dire quando è vera;
2. **gli estremi**: `[0, i)` e non `[0, i]`, `[0, i)` e non `[0, aLen)` dentro il ciclo;
3. **il quantificatore giusto**: «tutti» è $\forall$, «almeno uno» è $\exists$;
4. **il verso dell'implicazione** con la sentinella: `!found → …` per la ricerca, `ordinato → …` per l'ordinamento;
5. **la postcondizione** come invariante più uscita dal ciclo, con i casi limite.

Negli appelli degli anni scorsi c'era anche un secondo tipo di domanda, il ragionamento **all'indietro** dalla postcondizione alla precondizione (un esempio è nella [raccolta di esercizi d'esame](https://github.com/DonFlammer/unito-informatica/blob/main/contesto_ai/PROG1/esercizi_esame.md), sezione A). In queste slide non c'è.

### Una domanda delle slide, letta insieme

*Slide 62.* La funzione calcola il minimo, e il commento dice: «alla fine `minVal` è il minimo elemento dell'array se `aLen > 0`; se l'array è vuoto, `minVal` è il valore sentinella `INT_MAX`».

```c
int minArray(size_t aLen, const int a[]) {
    int minVal = INT_MAX;
    size_t i;
    for (i = 0; i < aLen; i++) {
        if (a[i] < minVal) { minVal = a[i]; }
    }
    assert(POSTCOND);
    return minVal;
}
```

Le quattro proposte:

1. `(aLen > 0 → (∀ j∈[0,aLen) : a[j] ≥ minVal) ∧ (∃ j∈[0,aLen) : a[j] == minVal)) ∧ (aLen == 0 → minVal == INT_MAX)`
2. `(aLen == 0 → minVal != INT_MAX) ∧ (aLen > 0 → minVal == a[i])`
3. `(minVal == a[aLen-1])`
4. `(∀ j∈[0,aLen) : a[j] > minVal) ∧ (minVal != INT_MAX)`

Come si ragiona:

1. il commento ha **due casi**, array non vuoto e array vuoto: la formula giusta deve avere due implicazioni, una per caso. La 3 e la 4 non le hanno;
2. «`minVal` è il minimo» vuol dire due cose: nessun elemento è più piccolo, e `minVal` **è** uno degli elementi. Sono il $\forall$ con `≥` e l'$\exists$ con `==`;
3. la 4 usa `>` stretto: chiederebbe che ogni elemento sia più grande del minimo, compreso il minimo stesso. È falsa su qualunque array non vuoto;
4. la 2 dice che sull'array vuoto `minVal` è **diverso** da `INT_MAX`, il contrario del commento; e `a[i]` all'uscita ha `i == aLen`, fuori dall'array;
5. la 3 dice che il minimo è l'ultimo elemento.

Resta la prima, che è la risposta delle slide.

> [!METODO] Scegliere la formula in una domanda sulla correttezza
> 1. Leggi il commento e contane i casi: ogni «se» diventa un'implicazione.
> 2. Guarda **dove** sta l'asserzione: dentro il ciclo parla di `[0, i)`, dopo il ciclo di `[0, aLen)`.
> 3. «Tutti» o «nessuno» è $\forall$; «almeno uno» o «esiste» è $\exists$.
> 4. Controlla gli estremi: `[0, i]` e `[1, i)` sono quasi sempre sbagliati.
> 5. Con la sentinella, controlla il verso: l'invariante utile ha per ipotesi lo stato in cui il ciclo **continua**.
> 6. Prova la formula scelta all'inizio, con il prefisso vuoto: deve essere vera.

### Errori da evitare

- Scrivere l'invariante su `[0, aLen)`: dentro il ciclo si sa qualcosa solo del prefisso.
- Sbagliare di uno gli estremi: `[0, i]` comprende `a[i]`, che non è ancora stato guardato.
- Usare $\exists$ dove serve $\forall$: «tutti positivi» non è «ce n'è uno positivo».
- Rovesciare l'implicazione: `found → ∀ j∈[0,i) : a[j] != key` non dice niente finché `found` è falso, cioè per quasi tutto il ciclo.
- Dimenticare che su un intervallo vuoto $\forall$ è vero e $\exists$ è falso.
- Usare `assert` per controllare l'input dell'utente.
- Pensare che le formule con $\forall$ e $\Sigma$ si compilino.

## Quiz

Le prime sei domande sono esercizi delle slide (pagine 51–61), con le loro quattro proposte e la soluzione di pagina 63.

```quiz
D: Slide 51. Nel ciclo `while (i < aLen) { assert(INV); s += a[i]; i++; }`, con `s = 0` e `i = 0` all'inizio, quale formula per `INV` dice che `s` contiene la somma del prefisso già elaborato?
+ `s == Σ j∈[0,i) : a[j]`
- `s == Σ j∈[0,aLen) : a[j]`
- `s == Σ j∈[1,i) : a[j]`
- `s == Σ j∈[0,i] : a[j]`
= All'inizio del corpo sono stati sommati gli elementi da 0 a `i - 1`, cioè `[0, i)`. La formula su `[0, aLen)` vale solo alla fine. Quella su `[1, i)` dimentica `a[0]`. Quella su `[0, i]` comprende `a[i]`, che in quel punto non è ancora stato sommato.

D: Slide 52. Ricerca con sentinella: `while (i < aLen && !found) { assert(INV); if (a[i] == key) { found = true; } else { i++; } }`. Quale `INV` dice che, finché `found` è falso, nessun elemento esaminato è uguale a `key`?
+ `!found → ∀ j∈[0,i) : a[j] != key`
- `found → ∀ j∈[0,i) : a[j] != key`
- `!found → ∃ j∈[0,i) : a[j] == key`
- `!found && a[i] == key`
= L'ipotesi deve essere lo stato «non trovato», quindi `!found`, e «nessuno è uguale» è un «per ogni» con `!=`. La formula con ipotesi `found` non dice niente mentre si cerca. Quella con `∃` e `==` dice che l'elemento c'è già nel prefisso. `!found && a[i] == key` è falsa ogni volta che l'elemento corrente è diverso da `key`.

D: Slide 53. `while (i < aLen && allPos) { assert(INV); if (a[i] <= 0) { allPos = false; } else { i++; } }`. Quale `INV` dice che, finché `allPos` è vero, gli elementi già esaminati sono tutti positivi?
+ `allPos → ∀ j∈[0,i) : a[j] > 0`
- `!allPos → ∀ j∈[0,i) : a[j] > 0`
- `allPos → ∃ j∈[0,i) : a[j] > 0`
- `∀ j∈[0,aLen) : a[j] >= 0`
= Lo stato in cui il ciclo continua è `allPos` vero, e «tutti positivi» è `∀` con `> 0`. Con `∃` basterebbe un solo positivo, ed è falsa sul prefisso vuoto. La formula su `[0, aLen)` parla di tutto l'array, che non è ancora stato guardato, e accetta lo zero.

D: Slide 55. Quale precondizione dice che l'array di `stampaArray` è valido: il puntatore non è `NULL`, a meno che la lunghezza sia zero?
+ `aLen == 0 || a != NULL`
- `a == NULL || aLen == 0`
- `aLen > 0 && a == NULL`
- `aLen == 0 && a != NULL`
= «Se la lunghezza è maggiore di zero, il puntatore non è nullo»: `aLen == 0 || a != NULL`. `a == NULL || aLen == 0` rifiuta ogni array non vuoto con un puntatore buono. `aLen > 0 && a == NULL` descrive proprio il caso da vietare. `aLen == 0 && a != NULL` accetta solo array vuoti.

D: Slide 60. Dopo il ciclo della ricerca con sentinella, quale postcondizione dice: se `found` è vero allora `a[i] == key` e `i` è valido; se è falso, il ciclo ha visitato tutto l'array?
+ `(found && i < aLen && a[i] == key) || (!found && i == aLen)`
- `(found && a[i] != key) || (!found && i < aLen && a[i] == key)`
- `(found → i == aLen) || false`
- `(i == 0) → !found`
= Sono i due modi di uscire dal ciclo, uniti da «oppure». La formula con `a[i] != key` nel ramo `found` dice il contrario. `found → i == aLen` è falsa quando l'elemento viene trovato, perché `i` resta dentro l'array. `(i == 0) → !found` è falsa se `key` è il primo elemento.

D: Slide 61. `tuttiNegativi` restituisce `tuttiNeg`. Il commento dice: «alla fine `tuttiNeg` è vero se e solo se tutti gli elementi dell'array sono negativi». Quale postcondizione lo esprime?
+ `tuttiNeg ↔ ∀ j∈[0,aLen) : a[j] < 0`
- `tuttiNeg → ∃ j∈[0,aLen) : a[j] < 0`
- `tuttiNeg → ∀ j∈[0,aLen) : a[j] <= 0`
- `!tuttiNeg → ∀ j∈[0,aLen) : a[j] >= aLen`
= «Se e solo se» è la doppia freccia: `tuttiNeg` vero quando sono tutti negativi, falso quando almeno uno non lo è. Con `∃` basterebbe un negativo. Con `<=` passerebbe anche lo zero, che non è negativo, e la freccia in un verso solo non dice niente quando `tuttiNeg` è falso. La formula con `>= aLen` confronta gli elementi con la lunghezza.

D: Quanto vale `∀ j∈[0,0) : a[j] > 100` su un array qualsiasi?
+ Vero, perché l'intervallo è vuoto
- Falso, perché l'intervallo è vuoto
- Dipende da `a[0]`
- Non si può dire senza conoscere la lunghezza dell'array
- È un errore: l'intervallo non è ammesso
= `[0, 0)` non contiene indici: nessun elemento può smentire il «per ogni», che quindi è vero. `a[0]` non viene guardato. Un intervallo vuoto è ammesso: è quello del prefisso prima del primo giro.

D: Come si scrive in C l'asserzione `assert(!found → nessunoUguale(i, a, key))`?
+ `assert(found || nessunoUguale(i, a, key));`
- `assert(!found || nessunoUguale(i, a, key));`
- `assert(!found && nessunoUguale(i, a, key));`
- `assert(found && !nessunoUguale(i, a, key));`
- `if (!found) nessunoUguale(i, a, key);`
= `p → q` è `!p || q`; qui `p` è `!found`, e `!(!found)` è `found`. Con `!found ||` si è tradotta l'implicazione con ipotesi `found`. Con `&&` l'asserzione è falsa appena `found` diventa vero. L'`if` chiama la funzione ma non controlla niente.

D: Un ciclo `while (i < aLen && !found)` è appena terminato. Che cosa si sa di sicuro?
+ `i == aLen` oppure `found` è vero
- `i == aLen` e `found` è vero
- `i < aLen` e `found` è falso
- `found` è vero
- `i == aLen`
= All'uscita la condizione è falsa, e la negazione di «`A` e `B`» è «non `A`, oppure non `B`». Siccome `i` non supera mai `aLen`, «non `i < aLen`» è `i == aLen`. Possono valere tutte e due, ma di sicuro se ne sa una sola, e non si sa quale.

D: In una tripla di Hoare `{P} C {Q}` la precondizione `P` è falsa quando parte `C`. Che cosa dice la tripla su `Q`?
+ Niente: la promessa vale solo se `P` è vera
- Che `Q` è falsa
- Che `Q` è vera lo stesso
- Che `C` non termina
- Che il programma viene fermato
= La tripla è «se `P` è vera e `C` termina, allora `Q`». Con `P` falsa non promette niente: `Q` può essere vera o falsa. A fermare il programma è una `assert(P)`, se c'è; la tripla da sola è una frase, non un controllo.

D: Qual è l'invariante di `while (i < aLen) { assert(INV); if (a[i] > maxVal) { maxVal = a[i]; } i++; }`, con `maxVal = INT_MIN` all'inizio (slide 57)?
+ `∀ j∈[0,i) : a[j] ≤ maxVal`
- `∃ j∈[0,i) : a[j] ≤ maxVal`
- `∀ j∈[0,aLen) : a[j] ≤ maxVal`
- `maxVal == a[i]`
- `∀ j∈[0,i] : a[j] ≤ maxVal`
= `maxVal` è maggiore o uguale a tutti gli elementi già visitati, cioè del prefisso `[0, i)`. Con `∃` basterebbe un elemento, ed è falsa sul prefisso vuoto. Su `[0, aLen)` vale solo alla fine. `maxVal == a[i]` è falsa quasi sempre. Su `[0, i]` comprende `a[i]`, che all'inizio del corpo non è stato ancora confrontato.
```

## Esercizi

::: esercizio base Riscaldamento: leggere le formule
Per l'array `{3, 0, -2, 5}` di lunghezza 4, di' quanto vale ognuna: `∀ j∈[0,4) : a[j] >= 0`; `∃ j∈[0,2) : a[j] == 0`; `Σ j∈[1,3) : a[j]`; `∀ j∈[2,2) : a[j] > 10`; `|{ j∈[0,4) : a[j] % 2 == 0 }|`.
::: soluzione
Falso: `a[2]` è $-2$. Vero: `a[1]` è 0 e l'indice 1 sta in `[0, 2)`. $-2$: `a[1] + a[2]` è $0 - 2$. Vero: l'intervallo `[2, 2)` è vuoto. 2: sono pari 0 e $-2$.
:::

::: esercizio base Riscaldamento: la tabella dell'invariante
Per `sommaArray` sull'array `{2, 5, -3}` scrivi, per ogni giro, `i`, il prefisso, la sua somma e `s`. Poi di' in quale riga la formula con `[0, i]` al posto di `[0, i)` risulta falsa per la prima volta.
::: soluzione
| `i` | prefisso | somma | `s` |
|---|---|---|---|
| 0 | vuoto | 0 | 0 |
| 1 | `{2}` | 2 | 2 |
| 2 | `{2, 5}` | 7 | 7 |
| uscita, 3 | `{2, 5, -3}` | 4 | 4 |

Con `[0, i]` già nella prima riga: la somma di `[0, 0]` è 2, ma `s` vale 0.
:::

::: esercizio medio Contare i pari (slide 58)
Scrivi `contaPari`, che restituisce quanti elementi pari ha un array, con la precondizione, l'invariante e la postcondizione in C vero. Per l'invariante serve una funzione di supporto che realizzi `|{ j∈[0,n) : a[j] % 2 == 0 }|`.
::: soluzione
```c
// realizza  |{ j∈[0,n) : a[j] % 2 == 0 }|
size_t quantiPari(size_t n, const int a[]) {
    size_t c = 0;
    for (size_t j = 0; j < n; j++) {
        if (a[j] % 2 == 0) {
            c++;
        }
    }
    return c;
}

size_t contaPari(size_t aLen, const int a[]) {
    assert(aLen == 0 || a != NULL);           // precondizione
    size_t count = 0;
    size_t i = 0;
    while (i < aLen) {
        assert(count == quantiPari(i, a));    // invariante
        if (a[i] % 2 == 0) {
            count++;
        }
        i++;
    }
    assert(count == quantiPari(aLen, a));     // postcondizione
    return count;
}
```

L'invariante: `count` è il numero di pari nel prefisso `[0, i)`. È la risposta delle slide, la formula con `[0,i)`. Su `{4, -1, 7, 2}` restituisce 2.
:::

::: esercizio medio Il massimo, questa volta corretto
Riscrivi `massimoSbagliato` in modo che funzioni con qualunque array di interi, con invariante e postcondizione. Che cosa restituisce sull'array vuoto?
::: soluzione
```c
// realizza  ∀ j∈[0,n) : a[j] <= m
bool tuttiMinoriUguali(size_t n, const int a[], int m) {
    bool tutti = true;
    for (size_t j = 0; j < n && tutti; j++) {
        if (a[j] > m) {
            tutti = false;
        }
    }
    return tutti;
}

int massimoArray(size_t aLen, const int a[]) {
    assert(aLen == 0 || a != NULL);
    int maxVal = INT_MIN;
    size_t i = 0;
    while (i < aLen) {
        assert(tuttiMinoriUguali(i, a, maxVal));   // invariante
        if (a[i] > maxVal) {
            maxVal = a[i];
        }
        i++;
    }
    assert(tuttiMinoriUguali(aLen, a, maxVal));    // nessuno è più grande
    assert(aLen != 0 || maxVal == INT_MIN);        // caso limite
    return maxVal;
}
```

Serve `<limits.h>` per `INT_MIN`. Su `{-5, -2, -9}` restituisce $-2$. Sull'array vuoto restituisce `INT_MIN`, e la terza asserzione lo dice. Per una postcondizione completa manca «`maxVal` è uno degli elementi, se l'array non è vuoto»: si aggiunge con una funzione che realizza l'`∃`.
:::

::: esercizio esame `ordinatoNonDecr` con una sola `return`
All'esame le funzioni iterative devono avere una sola `return`. Riscrivi `ordinatoNonDecr` senza il `return true` iniziale. Che cosa cambia nelle asserzioni dopo il ciclo?
::: soluzione
```c
// realizza  ∀ j∈[1,n) : a[j-1] <= a[j]
bool coppieInOrdine(size_t n, const int a[]) {
    bool inOrdine = true;
    for (size_t j = 1; j < n && inOrdine; j++) {
        if (a[j - 1] > a[j]) {
            inOrdine = false;
        }
    }
    return inOrdine;
}

bool ordinatoNonDecr1(size_t aLen, const int a[]) {
    assert(aLen == 0 || a != NULL);
    size_t i = 1;
    bool ordinato = true;
    while (i < aLen && ordinato) {
        assert(!ordinato || coppieInOrdine(i, a));      // INV1
        if (a[i - 1] > a[i]) {
            ordinato = false;
        } else {
            i++;
        }
    }
    assert((ordinato && i >= aLen && coppieInOrdine(aLen, a))
           || (!ordinato && i < aLen && a[i - 1] > a[i] && coppieInOrdine(i, a)));
    return ordinato;
}
```

Con l'array vuoto `i` parte da 1 e `aLen` vale 0: il ciclo non gira, ma `i == aLen` è falso. Per questo nel ramo «ordinato» la condizione diventa `i >= aLen`. Provata insieme alla versione delle slide su 20 000 array a caso: stesso risultato.
:::

::: esercizio difficile Base, passo e fine per il conteggio
Per `contaPari` scrivi i tre controlli dello schema di Hoare: base, passo e fine. Poi di' perché il ciclo termina.
::: soluzione
**Base.** Prima del ciclo `i` vale 0 e `count` vale 0. Nel prefisso vuoto ci sono 0 elementi pari.

**Passo.** Suppongo che `count` sia il numero di pari in `[0, i)` e che `i < aLen`. Se `a[i]` è pari, `count` aumenta di uno, e i pari di `[0, i+1)` sono uno in più di quelli di `[0, i)`. Se è dispari, `count` non cambia, e nemmeno il numero dei pari. In tutti e due i casi, dopo `i++`, `count` è il numero di pari del nuovo prefisso.

**Fine.** All'uscita `i < aLen` è falsa e `i` non supera `aLen`: quindi `i == aLen`, e `count` è il numero di pari di `[0, aLen)`.

**Terminazione.** `aLen - i` è un numero naturale che cala di uno a ogni giro: dopo `aLen` giri è zero e la condizione è falsa.
:::

## Domande di ripasso

::: domanda Che cosa vuol dire che un programma è corretto?
Che rispetta la sua specifica per tutti gli input ammissibili: se le condizioni iniziali valgono, il risultato è quello previsto.
:::

::: domanda Perché i test non bastano?
Perché provano solo alcuni input. Un programma può passarli tutti e sbagliare su un caso non provato, come `massimoSbagliato` sugli array di soli negativi.
:::

::: domanda Che differenza c'è tra precondizione, invariante e postcondizione?
La precondizione vale all'ingresso e riguarda gli argomenti. L'invariante vale prima del ciclo e dopo ogni giro. La postcondizione vale all'uscita e descrive il risultato.
:::

::: domanda Perché l'invariante della somma usa `[0, i)` e non `[0, i]`?
Perché l'asserzione è all'inizio del corpo, quando `a[i]` non è ancora stato sommato: gli elementi già sommati sono quelli da 0 a `i - 1`.
:::

::: domanda Perché con la sentinella gli invarianti si scrivono come implicazioni?
Perché il ciclo ha due stati, e ogni frase vale in uno solo. Con l'implicazione la frase diventa vera sempre: nello stato che non la riguarda l'ipotesi è falsa.
:::

::: domanda Come si ricava la postcondizione di un ciclo?
Mettendo insieme l'invariante e la negazione della condizione del ciclo. Se i modi di uscire sono due, la postcondizione ha due rami uniti da «oppure».
:::

::: domanda Che cosa dice una tripla di Hoare, e che cosa non dice?
Dice che se la precondizione è vera e il programma termina, dopo vale la postcondizione. Non dice che il programma termina, e non dice niente quando la precondizione è falsa.
:::

## Glossario

```glossario
Specifica | La descrizione di che cosa il programma deve fare: quali input sono ammessi e quale risultato deve dare.
Correttezza | Un programma è corretto se rispetta la specifica per tutti gli input ammissibili.
Asserzione | Condizione che deve essere vera in un punto del programma; in C si scrive con assert e ferma il programma se è falsa.
Precondizione | Condizione che deve valere all'ingresso di una funzione perché il suo comportamento sia definito.
Invariante di ciclo | Condizione vera prima del ciclo e dopo ogni giro.
Postcondizione | Condizione vera all'uscita, che descrive il risultato promesso.
Notazione logica estesa | Scrittura con i quantificatori e la sommatoria su intervalli di indici, usata nelle asserzioni; non è C.
Operatore di riduzione | Operatore che da tanti valori ne produce uno: somma, prodotto, massimo, minimo.
Intervallo semiaperto | [a, b): gli interi da a compreso a b escluso.
Prefisso | L'intervallo [0, i) degli elementi già esaminati da una scansione.
Sentinella | Variabile booleana che ricorda se un evento è avvenuto e fa terminare il ciclo.
Vero a vuoto | Detto di un «per ogni» su un intervallo vuoto, o di un'implicazione con l'ipotesi falsa.
Tripla di Hoare | La scrittura {P} C {Q}: se P vale prima di C e C termina, dopo vale Q.
```

## Checklist

```checklist
- So dire che cosa vuol dire «corretto» e perché i test non bastano.
- So distinguere precondizione, invariante e postcondizione.
- So leggere una formula con per ogni, esiste e sommatoria su un intervallo semiaperto.
- So quanto valgono per ogni, esiste e somma su un intervallo vuoto.
- So tradurre una formula in una funzione di supporto e un'implicazione in C.
- So scrivere la precondizione di un array valido e spiegarla.
- So scrivere l'invariante di una scansione come proprietà del prefisso [0, i).
- So scrivere i due invarianti di un ciclo con la sentinella.
- So ricavare la postcondizione dall'invariante e dalla condizione falsa.
- So dire che cosa promette una tripla di Hoare e fare base, passo e fine.
```

## Fonti

- Slide «Correttezza. Il programma come traduzione di un ragionamento, il ruolo delle asserzioni» (12A_correttezza), Programmazione I – Teoria, canale B, prof. Elvio Amparore, A.A. 2026/27: 63 pagine. Sul Moodle del corso sono nella settimana del 7 dicembre. Le domande del quiz dalla prima alla sesta e l'ultima sono gli esercizi delle pagine 51–61, con le soluzioni di pagina 63.
- Tutti i programmi sono stati compilati con gcc 16.1 (`-Wall -Werror`, anche con `-DNDEBUG`) ed eseguiti. Le funzioni con le asserzioni sono state provate su 20 000 array a caso, anche vuoti e con il puntatore `NULL`, e confrontate con un calcolo indipendente. Le funzioni di supporto (`tuttiNonNegativi`, `sommaPrefisso`, `nessunoUguale`, `coppieInOrdine`, `tuttiMinoriUguali`, `quantiPari`), `massimoSbagliato`, `massimoArray`, `ordinatoNonDecr1` e le soluzioni degli esercizi sono mie.
- [Raccolta di esercizi d'esame](https://github.com/DonFlammer/unito-informatica/blob/main/contesto_ai/PROG1/esercizi_esame.md): la domanda sul ragionamento all'indietro del Moodle 2023/24.
