---
corso: PROG1
lezione: 10B
titolo: Ricorsione su array
data: 2026-12-02
docenti: Elvio Amparore
simboli_logici: quantificatori
sopratitolo: Programmazione I · Teoria · Canale B · Lezione 10B
descrizione: >-
  Appunti della lezione 10B di Programmazione I (canale B): l'array come testa e coda, la somma ricorsiva con indice e
  involucro, lo schema a indice crescente, stampa nei due versi, conteggio, minimo e massimo con l'elemento neutro,
  «per ogni» ed «esiste» ricorsivi, ricerca del primo indice, lunghezza di una stringa, intervalli semiaperti
  [left, right) e la palindroma con i salti, con tutti i programmi provati, quiz ed esercizi.
lede: >-
  Un array è un elemento seguito da un array più corto: è già una struttura ricorsiva. Tutti gli schemi della 07A,
  somma, conteggio, massimo, «per ogni», «esiste», ricerca, si riscrivono senza cicli, con un indice che avanza a ogni
  chiamata. È la forma dell'esercizio ricorsivo dell'esame.
materiale: slide
scheda:
  Slide: 10B_ricorsione_array («Ricorsione su array. Array come struttura dati ricorsiva, algoritmi ricorsivi su array») · 55 pagine
  Lezione: mercoledì 02/12 (registrazioni della settimana anche il 01 e il 04/12)
  Corso: Prof. Elvio Amparore · A.A. 2026/27
  Tempo di studio: 100 minuti, con gcc a portata di mano
fonte: >-
  Slide «Ricorsione su array. Array come struttura dati ricorsiva, algoritmi ricorsivi su array»
  (10B_ricorsione_array), Programmazione I – Teoria, canale B, A.A. 2026/27
appunti_html: appunti/PROG1/10B_ricorsione_array.html
genera_html: true
---

## In breve

- Un array non vuoto è una **testa**, il primo elemento, seguita da una **coda**, che è un array più corto. L'array vuoto è il caso base.
- In C la coda non si costruisce: si passa lo stesso array con un **indice** `i` che dice da dove comincia la parte ancora da guardare. Caso base `i == aLen`, passo su `a[i]`, chiamata con `i + 1`.
- Una **funzione involucro** fa partire la ricorsione con `i = 0`.
- Lavoro nel **prologo**: gli elementi vengono trattati da sinistra a destra. Nell'**epilogo**: da destra a sinistra.
- Il valore del caso base è l'**elemento neutro** della combinazione: 0 per somma e conteggio, `INT_MAX` per il minimo, `INT_MIN` per il massimo, `true` per «per ogni», `false` per «esiste».
- Per la ricerca il caso base restituisce il valore sentinella `aLen`.
- Lo schema più generale lavora su un **intervallo semiaperto** `[left, right)`, che si restringe da sinistra, da destra o da tutti e due i lati. Caso base: intervallo vuoto.

> [!CANALI]
> **Canale B.** Sul Moodle del corso queste slide sono nella settimana del 30 novembre, tra la [10A](10A_ricorsione.html) e la [11A](11A_ricerca_binaria.html), con tre registrazioni: martedì 01/12, mercoledì 02/12 e venerdì 04/12. Quale gruppo di slide sia stato fatto in quale giorno il Moodle non lo dice: ho messo una lezione per giorno, nell'ordine dei file. Servono la ricorsione della [10A](10A_ricorsione.html) (caso base, passo induttivo, prologo ed epilogo, involucro), gli array come parametri della [06B](06B_chiamata_funzioni.html) e gli schemi della [07A](07A_algoritmi_su_array.html).
>
> **Canali A e C.** Le slide 2026/27 dei canali A e C su questo argomento non le ho viste. L'esame è unico.
>
> **I nomi dell'esame.** Negli esercizi d'esame la ricorsione con l'indice che cresce si chiama **contro-variante**, quella con l'indice che decresce **co-variante**. Queste slide dicono «indice crescente» e «decrescente». Il tipo chiesto dal testo va rispettato: una soluzione giusta del tipo sbagliato non vale.
>
> **Un avviso sulle slide.** Nelle slide 29–41 la condizione `Cond` è usata senza essere definita: negli appunti è una funzione scritta sopra ogni esempio. Tutti i programmi li ho compilati con gcc 16.1, con `-Wall -Werror`, ed eseguiti.

## L'array come testa e coda (slide 2–6)

Nella [10A](10A_ricorsione.html) la ricorsione lavorava su un numero, che diventava più piccolo a ogni chiamata. Si può fare lo stesso con un array, perché un array si descrive in termini di sé stesso: togliendo il primo elemento resta un array più corto.

> [!DEF] Definizione ricorsiva di array (slide 3 e 6)
> Un array è l'array vuoto, oppure un elemento di **testa** (*head*) seguito da una **coda** (*tail*), che è a sua volta un array. In simboli: `array = [] | [x|xs]`, dove `[x|xs]` vuol dire «l'elemento `x` seguito dalla coda `xs`».

**Come si legge.** `[3, 7, 4]` è `[3|[7, 4]]`: testa 3, coda `[7, 4]`. A sua volta `[7, 4]` è `[7|[4]]`, e `[4]` è `[4|[]]`: testa 4, coda vuota. Testa e coda esistono solo per un array non vuoto. Quando una struttura è definita così, la ricorsione che la segue si chiama **ricorsione strutturale**.

```grafico
titolo: L'array `[3, 7, 4]` visto in modo ricorsivo: una testa, in ambra, e una coda, in blu, che è un array più corto. Si ripete finché la coda è vuota
x: 0 10
y: 0.3 5.6
assi: no
griglia: no
poligono: 1.0 4.0 2.4 4.0 2.4 4.9 1.0 4.9 | ambra | pieno
testo: 1.7 4.45 | ambra | "3"
poligono: 2.4 4.0 3.8 4.0 3.8 4.9 2.4 4.9 | blu | pieno
testo: 3.1 4.45 | blu | "7"
poligono: 3.8 4.0 5.2 4.0 5.2 4.9 3.8 4.9 | blu | pieno
testo: 4.5 4.45 | blu | "4"
testo: 5.5 4.45 | grigio | e | "testa 3, coda [7, 4]"
poligono: 2.4 2.6 3.8 2.6 3.8 3.5 2.4 3.5 | ambra | pieno
testo: 3.1 3.05 | ambra | "7"
poligono: 3.8 2.6 5.2 2.6 5.2 3.5 3.8 3.5 | blu | pieno
testo: 4.5 3.05 | blu | "4"
testo: 5.5 3.05 | grigio | e | "testa 7, coda [4]"
poligono: 3.8 1.2 5.2 1.2 5.2 2.1 3.8 2.1 | ambra | pieno
testo: 4.5 1.65 | ambra | "4"
testo: 5.5 1.65 | grigio | e | "testa 4, coda vuota"
testo: 5 0.65 | grigio | "coda vuota: caso base"
```

Un'operazione su un array si descrive allora in due righe:

- **caso base**: l'array vuoto, per cui il risultato è noto subito. La somma di un array vuoto è 0; la stampa di un array vuoto non stampa niente;
- **passo induttivo**, su un array non vuoto: la porzione minima è la testa, il resto del problema è la coda, affidata alla chiamata ricorsiva. La combinazione unisce il risultato della coda con l'informazione della testa.

::: prova Scrivi `[5, 9, -2]` nella forma testa e coda, fino alla coda vuota.
`[5|[9, -2]]`, poi `[9|[-2]]`, poi `[-2|[]]`.
:::

> [!RICORDA]
> - Array = vuoto, oppure testa seguita da una coda che è un array.
> - Caso base: array vuoto. Passo: lavoro sulla testa, ricorsione sulla coda.

## La somma ricorsiva (slide 7–9)

Con testa e coda la somma si definisce in due righe:

- `sommaR([]) = 0`
- `sommaR([x|xs]) = x + sommaR(xs)`

Su `[3, 7, 4]`: $3 + \text{sommaR}([7, 4]) = 3 + (7 + \text{sommaR}([4])) = 3 + (7 + (4 + 0)) = 14$.

In C un array non si può «accorciare» togliendo la testa. Si passa sempre lo stesso array, con in più un **indice di ricorsione** `i`: la coda ancora da sommare è la parte dall'indice `i` in poi.

```c
#include <stddef.h>

int sommaR(const size_t aLen, const int a[], size_t i) {
    // Caso base: coda array vuota
    if (i == aLen) {
        return 0;
    }
    // Passo ricorsivo: testa + sommaR(coda)
    return a[i] + sommaR(aLen, a, i + 1);
}

int somma(const size_t aLen, const int a[]) {
    return sommaR(aLen, a, 0);
}
```

- **Parametri**: l'array, come sempre con lunghezza e dati, e l'indice `i`. `aLen` e `a` sono parametri di contesto: passano uguali a ogni chiamata.
- **Caso base**: `i == aLen`. Dall'indice `aLen` in poi non ci sono elementi: la coda è vuota.
- **Passo**: la testa è `a[i]`, la coda comincia a `i + 1`.
- **Involucro**: `somma` fa partire la ricorsione da `i = 0`. Chi usa la funzione non vede l'indice.

```grafico
titolo: La catena di `sommaR` su `[3, 7, 4]`. Scendendo l'indice avanza e la coda si accorcia; il caso base, con `i == aLen`, restituisce 0, e risalendo ogni chiamata aggiunge la sua testa
x: 0 10
y: 0.2 9.2
assi: no
griglia: no
testo: 2.3 8.78 | rosa | "espansione ↓"
testo: 7.8 8.78 | verde | "↑ contrazione"
poligono: 0.9 6.9 9.1 6.9 9.1 8.4 0.9 8.4 | blu | pieno
testo: 5 7.98 | blu | "↓ i = 0: 3 + sommaR(…, 1)"
testo: 5 7.32 | blu | "↑ ritorna 3 + 11 = 14"
poligono: 0.9 5.15 9.1 5.15 9.1 6.65 0.9 6.65 | viola | pieno
testo: 5 6.23 | viola | "↓ i = 1: 7 + sommaR(…, 2)"
testo: 5 5.57 | viola | "↑ ritorna 7 + 4 = 11"
poligono: 0.9 3.4 9.1 3.4 9.1 4.9 0.9 4.9 | ambra | pieno
testo: 5 4.48 | ambra | "↓ i = 2: 4 + sommaR(…, 3)"
testo: 5 3.82 | ambra | "↑ ritorna 4 + 0 = 4"
poligono: 0.9 1.65 9.1 1.65 9.1 3.15 0.9 3.15 | verde | pieno
testo: 5 2.73 | verde | "i = 3 = aLen: caso base"
testo: 5 2.07 | verde | "↑ ritorna 0"
freccia: 0.45 8.4 0.45 1.65 | grigio
freccia: 9.55 1.65 9.55 8.4 | grigio
testo: 5 0.9 | grigio | "risultato finale: 14"
```

Come per ogni array passato a una funzione, nello stack non c'è nessuna copia: ogni frame di `sommaR` contiene l'indirizzo dello stesso array, `aLen` e il suo valore di `i`.

::: prova Che cosa restituisce `somma(0, a)`? Quante chiamate di `sommaR` vengono fatte?
0, con una sola chiamata: `sommaR(0, a, 0)` è subito nel caso base, perché `i == aLen`. L'array non viene mai letto.
:::

> [!RICORDA]
> - La coda non si costruisce: è la parte dell'array da `i` in poi.
> - Caso base `i == aLen`, passo su `a[i]`, chiamata con `i + 1`.
> - L'involucro fa partire `i` da 0.

## Lo schema con l'indice crescente (slide 10–11)

Tutte le funzioni di questa lezione hanno la stessa forma. Qui è riempita con un esempio che la usa tutta: una funzione che stampa ogni elemento scendendo e risalendo, e conta quanti ne ha visti.

```c
#include <stddef.h>
#include <stdio.h>

size_t visitaR(const size_t aLen, const int a[], size_t i) {
    if (i == aLen) {
        return 0;                               // valore base
    }
    // PROLOGO: opera seguendo la catena delle chiamate in espansione
    printf("giu %d ", a[i]);
    // Riduzione e combinazione
    size_t retVal = 1 + visitaR(aLen, a, i + 1);
    // EPILOGO: opera seguendo la catena dei ritorni in contrazione
    printf("su %d ", a[i]);
    return retVal;
}
// Involucro
size_t visita(const size_t aLen, const int a[]) {
    return visitaR(aLen, a, 0);
}
```

Su `[3, 7, 4]` stampa `giu 3 giu 7 giu 4 su 4 su 7 su 3` e restituisce 3.

La ricorsione è definita sull'intervallo semiaperto `[i, aLen)`: sono gli indici ancora da guardare. A ogni chiamata l'intervallo perde il suo primo indice, e quando è vuoto, cioè `i == aLen`, c'è il caso base. Durante tutta la ricorsione vale $0 \le i \le aLen$.

Siccome `i` cresce, il **prologo** incontra gli elementi da sinistra a destra, `a[0]`, `a[1]`, …, e l'**epilogo** da destra a sinistra. È il contrario della [10A](10A_ricorsione.html), dove il parametro decresceva.

::: prova In `visitaR`, con un array di 5 elementi, quanti frame della funzione ci sono nello stack quando viene eseguito il caso base?
Sei: uno per ogni valore di `i` da 0 a 5. Quello con `i == 5` è il caso base.
:::

> [!RICORDA]
> - Intervallo ancora da guardare: `[i, aLen)`. Vuoto quando `i == aLen`.
> - Indice crescente: prologo da sinistra a destra, epilogo da destra a sinistra.

## Stampare nei due versi (slide 12–17)

Stampare un array dal primo all'ultimo elemento e dall'ultimo al primo sono lo stesso codice, con la `printf` spostata.

- `stampaArrayC([x|xs])`: stampa `x`, poi stampa la coda.
- `stampaArrayD([x|xs])`: stampa la coda, poi stampa `x`.

```c
#include <stddef.h>
#include <stdio.h>

void stampaArrayC_rec(const size_t aLen, const int a[], size_t i) {
    if (i == aLen)
        return; // base
    // PROLOGO: stampa a[i]
    printf("%d ", a[i]);
    stampaArrayC_rec(aLen, a, i + 1); // riduzione
}
// involucro (wrapper)
void stampaArrayC(const size_t aLen, const int a[]) {
    stampaArrayC_rec(aLen, a, 0);
}

void stampaArrayD_rec(const size_t aLen, const int a[], size_t i) {
    if (i == aLen)
        return; // base
    stampaArrayD_rec(aLen, a, i + 1); // riduzione
    // EPILOGO: stampa a[i]
    printf("%d ", a[i]);
}
// involucro (wrapper)
void stampaArrayD(const size_t aLen, const int a[]) {
    stampaArrayD_rec(aLen, a, 0);
}
```

Su `[3, 7, 4]` la prima stampa `3 7 4`, la seconda `4 7 3`. Caso base e riduzione sono identici: in `stampaArrayD` le tre chiamate scendono senza stampare niente, e le stampe avvengono al ritorno, con `i` che vale 2, poi 1, poi 0.

In una funzione `void` il caso base è un `return;` senza valore: l'array vuoto non ha niente da stampare.

::: prova Che cosa stampa `stampaArrayD` su `[1, 2, 3, 4]`? In che momento viene stampato l'1?
`4 3 2 1`. L'1 viene stampato per ultimo, nell'epilogo della prima chiamata, quando tutte le altre sono già tornate.
:::

> [!RICORDA]
> - `printf` prima della chiamata: ordine dell'array. Dopo la chiamata: ordine rovesciato.

## Contare gli elementi che contano (slide 18–21)

Contare quanti elementi soddisfano una condizione è una somma, dove ogni elemento vale 1 se soddisfa la condizione e 0 se no. Con «non negativo» come condizione:

- `countNonNegR([]) = 0`
- `countNonNegR([x|xs]) = 1 + countNonNegR(xs)` se `x` è non negativo
- `countNonNegR([x|xs]) = countNonNegR(xs)` altrimenti

```c
#include <stddef.h>

size_t countNonNegR(const size_t aLen, const int a[], size_t i) {
    if (i == aLen)
        return 0;  // caso base: sequenza finita
    return (a[i] >= 0 ? 1 : 0) + countNonNegR(aLen, a, i + 1);
}
// involucro: inizializza ricorsione con i=0
size_t countNonNeg(const size_t aLen, const int a[]) {
    return countNonNegR(aLen, a, 0);
}
```

Su `[3, -1, 5]` restituisce 2. Il tipo di ritorno è `size_t`, perché è un conteggio. L'operatore `? :` trasforma la condizione nel numero da sommare; le due righe della definizione diventano una sola.

::: prova Come cambia la funzione per contare gli elementi pari?
Cambia solo la condizione: `(a[i] % 2 == 0 ? 1 : 0) + …`. Caso base, riduzione e combinazione restano gli stessi.
:::

> [!RICORDA]
> - Conteggio: caso base 0, e nel passo 1 oppure 0 più il conteggio della coda.

## Minimo e massimo (slide 22–25)

Il minimo di un array è il più piccolo tra la testa e il minimo della coda. Il problema è il caso base: qual è il minimo di un array vuoto?

Serve un valore che, confrontato con qualunque elemento, perda sempre: l'**elemento neutro** del minimo. Per gli interi è il più grande `int` che esiste, `INT_MAX`; per il massimo è il più piccolo, `INT_MIN`. Stanno in `<limits.h>`.

```c
#include <stddef.h>
#include <limits.h>   // INT_MAX / INT_MIN

int minArrayR(size_t aLen, const int a[], size_t i) {
    if (i == aLen)
        return INT_MAX; // elemento neutro minimo
    int tailMin = minArrayR(aLen, a, i + 1);  // riduzione
    return (a[i] < tailMin) ? a[i] : tailMin; // combinazione
}
// involucro: inizializza ricorsione con i=0
int minArray(size_t aLen, const int a[]) {
    return minArrayR(aLen, a, 0);
}

int maxArrayR(size_t aLen, const int a[], size_t i) {
    if (i == aLen)
        return INT_MIN; // elemento neutro massimo
    int tailMax = maxArrayR(aLen, a, i + 1);  // riduzione
    return (a[i] > tailMax) ? a[i] : tailMax; // combinazione
}
// involucro: inizializza ricorsione con i=0
int maxArray(size_t aLen, const int a[]) {
    return maxArrayR(aLen, a, 0);
}
```

Su `{5, 9, -2, 6, 1, 4}` il minimo è −2 e il massimo 9. Il risultato della chiamata ricorsiva viene salvato in una variabile locale, `tailMin`, perché serve due volte: nel confronto e come possibile risultato. Scrivendo la chiamata due volte la funzione smetterebbe di essere lineare.

È la stessa idea dello 0 per la somma: il valore del caso base è quello che non cambia il risultato della combinazione.

| Combinazione | Elemento neutro |
|---|---|
| somma, conteggio | 0 |
| prodotto | 1 |
| minimo | `INT_MAX` |
| massimo | `INT_MIN` |
| «per ogni», `&&` | `true` |
| «esiste», `\|\|` | `false` |

> [!TRAPPOLA] Il minimo di un array vuoto
> `minArray(0, a)` restituisce 2147483647, cioè `INT_MAX`: non è un elemento dell'array, è il segnale che l'array era vuoto. Chi chiama la funzione deve saperlo, oppure l'involucro deve trattare a parte l'array vuoto. Lo stesso valore esce anche da un array che contiene davvero `INT_MAX`: i due casi non si distinguono.

::: prova Perché scrivere `return (a[i] < minArrayR(aLen, a, i + 1)) ? a[i] : minArrayR(aLen, a, i + 1);` è una cattiva idea?
Perché la chiamata ricorsiva può venire fatta due volte per ogni elemento. Ogni chiamata ne genera due, e il numero totale raddoppia a ogni livello, come per Fibonacci.
:::

> [!RICORDA]
> - Caso base = elemento neutro: `INT_MAX` per il minimo, `INT_MIN` per il massimo.
> - Il risultato della chiamata va salvato in una variabile, non ricalcolato.

## «Per ogni» ed «esiste» (slide 26–39)

Sono i due test d'ipotesi della [07A](07A_algoritmi_su_array.html), senza sentinella e senza ciclo.

«Tutti gli elementi soddisfano `Cond`» è vero quando lo soddisfa la testa **e** lo soddisfano tutti gli elementi della coda. Sull'array vuoto è vero, per vacuità: non ci sono controesempi.

- `allR([]) = true`
- `allR([x|xs]) = Cond(x) ∧ allR(xs)`

«Esiste un elemento che soddisfa `Cond`» è vero quando lo soddisfa la testa **oppure** ne esiste uno nella coda. Sull'array vuoto è falso: non ci sono testimoni.

- `anyR([]) = false`
- `anyR([x|xs]) = Cond(x) ∨ anyR(xs)`

```c
#include <stddef.h>
#include <stdbool.h>

bool Cond(const int x) {
    return x >= 0;
}

bool allR(size_t aLen, const int a[], size_t i) {
    // Caso base: nessuna evidenza contro H0 → true
    if (i == aLen)
        return true;
    // Passo induttivo con cortocircuitazione:
    // Cond deve valere per l'elemento corrente
    // e ricorsivamente per tutta la coda
    return Cond(a[i]) && allR(aLen, a, i + 1);
}
// involucro
bool all(size_t aLen, const int a[]) {
    return allR(aLen, a, 0);
}

bool anyR(size_t aLen, const int a[], size_t i) {
    // Caso base: nessun testimone contro H0 → false
    if (i == aLen)
        return false;
    // Passo induttivo con cortocircuitazione:
    // Cond deve valere per l'elemento corrente
    // oppure ricorsivamente per almeno un elemento della coda
    return Cond(a[i]) || anyR(aLen, a, i + 1);
}
// involucro
bool any(size_t aLen, const int a[]) {
    return anyR(aLen, a, 0);
}
```

Con `Cond(x)` uguale a «`x` è non negativo»:

- `all` su `[3, 0, 5]`: tre test veri, si arriva al caso base, `true` risale per tutta la catena;
- `all` su `[3, -1, 5]`: con `i = 1` il test è falso, `&&` non fa partire la chiamata sulla coda, e `false` risale. Il 5 non viene mai guardato;
- `any` su `[-3, -5, 8, -7]`: con `i = 2` il test è vero, `||` si ferma, `true` risale;
- `any` su `[-3, -5, -7]`: tre test falsi, caso base, `false`.

Le slide scrivono anche una versione con due `if`, che fa le stesse cose:

```c
bool allR_if(size_t aLen, const int a[], size_t i) {
    // Caso base: nessuna evidenza contro H0 → true
    if (i == aLen)
        return true;
    // Porzione minima: se trovo controesempio, rifiuto H0
    if (!Cond(a[i]))
        return false;
    // Altrimenti continuo la ricerca di controesempi a H0
    return allR_if(aLen, a, i + 1);
}
```

Nella versione con `&&` il cortocircuito fa il lavoro del secondo `if`.

::: prova `all` e `any` vengono chiamate su un array vuoto. Che cosa restituiscono? E qual è la relazione tra `all` con `Cond` e `any` con la condizione negata?
`all` dà `true`, `any` dà `false`. «Tutti soddisfano `Cond`» è la negazione di «esiste uno che non la soddisfa»: sono le due ipotesi $H_0$ e $H_1$ dello stesso test.
:::

> [!RICORDA]
> - `allR`: caso base `true`, passo `Cond(a[i]) && allR(…, i + 1)`.
> - `anyR`: caso base `false`, passo `Cond(a[i]) || anyR(…, i + 1)`.
> - Il cortocircuito ferma la discesa al primo elemento che decide.

## Trovare il primo indice (slide 40–43)

Sapere che un elemento esiste spesso non basta: serve sapere **dove**. La funzione restituisce l'indice del primo elemento che soddisfa `Cond`, oppure il valore sentinella `aLen` se non ce n'è nessuno, come la ricerca lineare della 07A.

```c
#include <stddef.h>
#include <stdbool.h>

bool pari(const int x) {
    return x % 2 == 0;
}

size_t findFirstR(size_t aLen, const int a[], size_t i) {
    if (i == aLen)
        return aLen; // base: ritorna valore sentinella
    if (pari(a[i]))
        return i; // short-circuit: trovato!
    else
        return findFirstR(aLen, a, i + 1);
}
// involucro
size_t findFirst(size_t aLen, const int a[]) {
    return findFirstR(aLen, a, 0);
}
```

Su `[3, 5, 8, 7]` restituisce 2: alla terza chiamata la condizione è vera e l'indice 2 risale senza essere toccato. Su `[3, 5, 7]` si arriva al caso base e risale 3, cioè `aLen`, che non è un indice valido.

Qui non c'è combinazione: il risultato della chiamata sulla coda viene restituito così com'è. Tutto il lavoro è nel prologo, ed è per questo che l'indice trovato è il **primo**.

::: prova Sia `k` il risultato di `findFirst`. Che cosa si sa degli elementi con indice minore di `k`?
Che nessuno soddisfa la condizione: la funzione è passata da tutti loro, e ha proseguito. Vale anche quando `k == aLen`: nessun elemento dell'array la soddisfa.
:::

> [!RICORDA]
> - Ricerca: caso base con la sentinella `aLen`, `return i` appena la condizione è vera.
> - Nessuna combinazione: il risultato risale invariato.

## La lunghezza di una stringa (slide 44–45)

Una stringa non ha una lunghezza da passare: finisce con `'\0'`. Il caso base è allora il terminatore, e la coda è la stringa che comincia dal carattere dopo, cioè il puntatore `s + 1`.

```c
#include <stddef.h>

size_t strlenR(const char* s) {
    // Caso base: terminatore NUL, quindi lunghezza 0
    if (*s == '\0')
        return 0;
    // Passo induttivo: 1 (carattere corrente) + lunghezza del suffisso
    return 1 + strlenR(s + 1);
}
```

`strlenR("Ciao")` vale $1 + (1 + (1 + (1 + 0))) = 4$. Niente indice e niente involucro: il puntatore `s` fa da indice, la testa è `*s` e la coda è `s + 1`.

::: prova Che cosa restituisce `strlenR("")`? E quante chiamate servono per una stringa di 10 caratteri?
0: il primo carattere è già il terminatore. Per 10 caratteri servono 11 chiamate, una per carattere più il caso base.
:::

> [!RICORDA]
> - Stringhe: caso base `*s == '\0'`, testa `*s`, coda `s + 1`.

## Intervalli semiaperti generali (slide 46–49)

Finora l'intervallo degli indici validi si accorciava sempre dallo stesso lato, quello sinistro. Lo schema generale ha due indici, e l'intervallo `[left, right)` può restringersi da tutte e due le parti.

> [!DEF] Ricorsione su un intervallo semiaperto (slide 47)
> Con $0 \le left \le right \le len$:
>
> - **caso base**: `left >= right`, intervallo vuoto;
> - **passo induttivo**: si usa `a[left]` e si ricorre su `[left+1, right)`, oppure si usa `a[right-1]` e si ricorre su `[left, right-1)`;
> - **involucro**: fa partire `left` da 0 e `right` da `len`.

**Come si legge.** L'intervallo contiene gli indici ancora da guardare; `right - left` è quanti sono, e a ogni chiamata diminuisce: per questo la ricorsione termina. L'ultimo elemento dell'intervallo è `a[right-1]`, non `a[right]`, perché `right` è escluso.

```grafico
titolo: Tre modi di restringere l'intervallo `[left, right)`, in blu gli indici ancora da guardare. Crescente: si usa `a[left]` e avanza `left`. Decrescente: si usa `a[right-1]` e arretra `right`. Mista: si muovono tutti e due
x: 0 10
y: 0.2 7.4
assi: no
griglia: no
testo: 0.3 6.95 | grigio | e | "crescente: [left+1, right)"
poligono: 0.6 5.7 2.0 5.7 2.0 6.5 0.6 6.5 | ambra | pieno
poligono: 2.0 5.7 3.4 5.7 3.4 6.5 2.0 6.5 | blu | pieno
poligono: 3.4 5.7 4.8 5.7 4.8 6.5 3.4 6.5 | blu | pieno
poligono: 4.8 5.7 6.2 5.7 6.2 6.5 4.8 6.5 | blu | pieno
poligono: 6.2 5.7 7.6 5.7 7.6 6.5 6.2 6.5 | blu | pieno
testo: 1.3 6.1 | ambra | "usato"
testo: 0.3 4.55 | grigio | e | "decrescente: [left, right-1)"
poligono: 0.6 3.3 2.0 3.3 2.0 4.1 0.6 4.1 | blu | pieno
poligono: 2.0 3.3 3.4 3.3 3.4 4.1 2.0 4.1 | blu | pieno
poligono: 3.4 3.3 4.8 3.3 4.8 4.1 3.4 4.1 | blu | pieno
poligono: 4.8 3.3 6.2 3.3 6.2 4.1 4.8 4.1 | blu | pieno
poligono: 6.2 3.3 7.6 3.3 7.6 4.1 6.2 4.1 | ambra | pieno
testo: 6.9 3.7 | ambra | "usato"
testo: 0.3 2.15 | grigio | e | "mista: [left+1, right-1)"
poligono: 0.6 0.9 2.0 0.9 2.0 1.7 0.6 1.7 | ambra | pieno
poligono: 2.0 0.9 3.4 0.9 3.4 1.7 2.0 1.7 | blu | pieno
poligono: 3.4 0.9 4.8 0.9 4.8 1.7 3.4 1.7 | blu | pieno
poligono: 4.8 0.9 6.2 0.9 6.2 1.7 4.8 1.7 | blu | pieno
poligono: 6.2 0.9 7.6 0.9 7.6 1.7 6.2 1.7 | ambra | pieno
testo: 1.3 1.3 | ambra | "usato"
testo: 6.9 1.3 | ambra | "usato"
```

Lo schema di prima è il caso particolare con `left` che cresce e `right` fermo a `aLen`. Il caso con `left` fermo a 0 e `right` che decresce è la ricorsione a indice decrescente, quella che all'esame si chiama co-variante: si lavora su `a[right-1]` e il caso base è `right == 0`. La somma, scritta così:

```c
#include <stddef.h>

// Ricorsione a indice decrescente: somma degli elementi in [0, n)
int sommaDecR(const int a[], size_t n) {
    if (n == 0) {
        return 0;                       // intervallo vuoto
    }
    return sommaDecR(a, n - 1) + a[n - 1];
}

int sommaDec(const size_t aLen, const int a[]) {
    return sommaDecR(a, aLen);
}
```

Dà 14 su `[3, 7, 4]`, come `sommaR`. Qui la lunghezza stessa fa da indice: l'involucro passa `aLen`, e a ogni chiamata il problema è «gli stessi dati, con un elemento in meno in fondo».

::: prova In `sommaDecR` l'elemento usato è `a[n - 1]`. Perché non `a[n]`?
Perché l'intervallo è `[0, n)`, con `n` escluso: l'ultimo indice valido è `n - 1`. Alla prima chiamata `n` vale `aLen`, e `a[aLen]` sarebbe fuori dall'array.
:::

> [!RICORDA]
> - `[left, right)`: caso base `left >= right`, lunghezza `right - left`.
> - Da sinistra: uso `a[left]`, poi `[left+1, right)`. Da destra: uso `a[right-1]`, poi `[left, right-1)`.
> - Indice crescente = contro-variante, decrescente = co-variante.

## La palindroma con i salti (slide 50–54)

Il problema che usa tutte e due le estremità: dire se una frase è palindroma guardando solo lettere e cifre, senza distinguere maiuscole e minuscole. «Ai lati d'Italia» lo è: tolti gli spazi e l'apostrofo, si legge uguale nei due versi.

Si confrontano il primo e l'ultimo carattere dell'intervallo, e si stringe da tutti e due i lati. Un carattere che non è alfanumerico viene saltato, stringendo solo dal suo lato.

| Situazione | Che cosa fa la funzione |
|---|---|
| `left >= right` | caso base: `true` |
| `s[left]` non alfanumerico | salta: ricorsione su `[left+1, right)` |
| `s[right-1]` non alfanumerico | salta: ricorsione su `[left, right-1)` |
| tutti e due alfanumerici e diversi | `false` |
| tutti e due alfanumerici e uguali | ricorsione su `[left+1, right-1)` |

```c
#include <stddef.h>   // size_t
#include <stdbool.h>  // bool
#include <string.h>   // strlen
#include <ctype.h>    // isalnum, tolower
// Ricorsione su intervallo semiaperto [left, right)
bool palSkipR(const char s[], size_t left, size_t right) {
    if (left >= right)
        return true; // Caso base: intervallo vuoto
    // Se carattere a sinistra non è alfanumerico, salta e ricorri
    if (!isalnum(s[left]))
        return palSkipR(s, left + 1, right);
    // Se carattere a destra non è alfanumerico, salta e ricorri
    if (!isalnum(s[right - 1]))
        return palSkipR(s, left, right - 1);
    // Entrambi alfanumerici: confronta (case-insensitive)
    if (tolower(s[left]) != tolower(s[right - 1]))
        return false; // short circuit se troviamo coppia diversa
    // Riduci entrambi i lati e continua ricorsione
    return palSkipR(s, left + 1, right - 1);
}
bool is_palindrome_skip_nonalnum(const char s[]) { // Involucro
    return palSkipR(s, 0, strlen(s));
}
```

```grafico
titolo: «Ai lati d'Italia», 16 caratteri. In rosa i tre che non sono alfanumerici e vengono saltati: due spazi e l'apostrofo. Gli altri si confrontano a coppie dalle estremità verso il centro, senza distinguere maiuscole e minuscole; la `d`, da sola al centro, si confronta con sé stessa
x: 0 10
y: 0.3 3.4
assi: no
griglia: no
poligono: 0.2 1.6 0.8 1.6 0.8 2.5 0.2 2.5 | blu | pieno
testo: 0.5 2.05 | blu | "A"
poligono: 0.8 1.6 1.4 1.6 1.4 2.5 0.8 2.5 | blu | pieno
testo: 1.1 2.05 | blu | "i"
poligono: 1.4 1.6 2.0 1.6 2.0 2.5 1.4 2.5 | rosa | pieno
poligono: 2.0 1.6 2.6 1.6 2.6 2.5 2.0 2.5 | blu | pieno
testo: 2.3 2.05 | blu | "l"
poligono: 2.6 1.6 3.2 1.6 3.2 2.5 2.6 2.5 | blu | pieno
testo: 2.9 2.05 | blu | "a"
poligono: 3.2 1.6 3.8 1.6 3.8 2.5 3.2 2.5 | blu | pieno
testo: 3.5 2.05 | blu | "t"
poligono: 3.8 1.6 4.4 1.6 4.4 2.5 3.8 2.5 | blu | pieno
testo: 4.1 2.05 | blu | "i"
poligono: 4.4 1.6 5.0 1.6 5.0 2.5 4.4 2.5 | rosa | pieno
poligono: 5.0 1.6 5.6 1.6 5.6 2.5 5.0 2.5 | verde | pieno
testo: 5.3 2.05 | verde | "d"
poligono: 5.6 1.6 6.2 1.6 6.2 2.5 5.6 2.5 | rosa | pieno
testo: 5.9 2.05 | rosa | "'"
poligono: 6.2 1.6 6.8 1.6 6.8 2.5 6.2 2.5 | blu | pieno
testo: 6.5 2.05 | blu | "I"
poligono: 6.8 1.6 7.4 1.6 7.4 2.5 6.8 2.5 | blu | pieno
testo: 7.1 2.05 | blu | "t"
poligono: 7.4 1.6 8.0 1.6 8.0 2.5 7.4 2.5 | blu | pieno
testo: 7.7 2.05 | blu | "a"
poligono: 8.0 1.6 8.6 1.6 8.6 2.5 8.0 2.5 | blu | pieno
testo: 8.3 2.05 | blu | "l"
poligono: 8.6 1.6 9.2 1.6 9.2 2.5 8.6 2.5 | blu | pieno
testo: 8.9 2.05 | blu | "i"
poligono: 9.2 1.6 9.8 1.6 9.8 2.5 9.2 2.5 | blu | pieno
testo: 9.5 2.05 | blu | "a"
testo: 0.5 2.95 | grigio | "0"
testo: 5.3 2.95 | grigio | "8"
testo: 9.5 2.95 | grigio | "15"
testo: 5 0.85 | grigio | "rosa: saltati · blu: confrontati a coppie"
```

La catena, sull'esempio: `[0, 16)` confronta `A` e `a`, uguali; `[1, 15)` confronta `i` e `i`; `[2, 14)` trova uno spazio a sinistra e lo salta; poi `l`, `a`, `t` e `i` con `I`; `[7, 10)` salta lo spazio a sinistra; `[8, 10)` salta l'apostrofo a destra; `[8, 9)` confronta la `d` con sé stessa; `[9, 8)` è vuoto, e risale `true`.

In tutto 11 chiamate per 16 caratteri. La funzione dà `true` anche per `"Anna"`, per la stringa vuota e per `"!?"`, che non ha caratteri da confrontare; dà `false` per `"Ciao"`.

In ogni chiamata la funzione sceglie **una sola** delle tre riduzioni: la ricorsione resta lineare. E siccome a ogni chiamata l'intervallo si accorcia di uno o di due, la ricorsione termina.

::: prova Con `"a,b"`, scrivi gli intervalli delle chiamate e il risultato.
`[0, 3)`: `a` e `b` sono alfanumerici e diversi, quindi `false` subito, con una sola chiamata. La virgola non viene nemmeno guardata.
:::

> [!RICORDA]
> - Due indici, tre riduzioni possibili: da sinistra, da destra, da tutti e due i lati.
> - A ogni chiamata se ne sceglie una sola: la ricorsione resta lineare.

## I simboli di questa lezione

| Simbolo | Si legge | Vuol dire | Esempio |
|---|---|---|---|
| `[]` | «array vuoto» | l'array senza elementi: il caso base | `sommaR([]) = 0` |
| `[x\|xs]` | «x seguito da xs» | testa `x` e coda `xs` | `[3\|[7, 4]]` |
| `head`, `tail` | «testa», «coda» | il primo elemento e l'array di tutti gli altri | `head([3, 7, 4]) = 3` |
| `[i, aLen)` | «da i ad aLen escluso» | gli indici ancora da guardare | caso base `i == aLen` |
| `[left, right)` | «da left a right escluso» | intervallo semiaperto che si restringe | caso base `left >= right` |
| `INT_MAX`, `INT_MIN` | «int max», «int min» | il più grande e il più piccolo `int` | elementi neutri di minimo e massimo |
| `fR`, `f` | «effe erre», «effe» | la funzione ricorsiva e il suo involucro | `sommaR` e `somma` |

## Verso l'esame

All'esame l'esercizio ricorsivo al PC è quasi sempre su un array: un involucro `e2` e una ricorsiva `e2R`, con il tipo di ricorsione scritto nel testo. Nelle funzioni ricorsive i cicli non sono ammessi; più `return` sì. Di questa lezione servono:

1. **lo schema con l'indice**: caso base `i == aLen`, lavoro su `a[i]`, chiamata con `i + 1`, involucro con `i = 0`;
2. **lo schema a indice decrescente**: caso base `n == 0`, lavoro su `a[n-1]`, chiamata con `n - 1`;
3. **il valore del caso base** per ogni tipo di combinazione;
4. **prologo o epilogo** quando l'ordine conta: stampe, copie in un altro array;
5. **i parametri di contesto**, compresi quelli puntatore, che passano uguali a tutte le chiamate;
6. **gli intervalli semiaperti**, senza confondere `right` con l'ultimo indice.

### Una domanda vera, letta insieme

*Pre-esame 2023/24, esercizio ricorsivo.* «`e2` prende un array (`aLen`, `a`), un secondo array (`*p_bLen`, `b`) e un valore `val`; è un involucro che chiama la ricorsiva `e2R`. `e2R` considera ciascun elemento di `a`: se è strettamente maggiore di `val` copia in `b` la differenza con `val`. Al più `*p_bLen` elementi vengono scritti; alla fine `*p_bLen` contiene il numero di elementi effettivamente scritti.» Il tipo chiesto era la ricorsione contro-variante.

**In pratica chiede**: una selezione con dimensione e capacità, come nella [07A](07A_algoritmi_su_array.html), scritta senza ciclo. All'ingresso `*p_bLen` è la capacità di `b`; all'uscita è la sua dimensione.

**Soluzione.**

1. L'involucro salva la capacità in una variabile, azzera `*p_bLen` e chiama `e2R` con `i = 0`.
2. `e2R` è contro-variante: indice crescente, caso base `i == aLen`.
3. Il lavoro va nel **prologo**, prima della chiamata: così gli elementi finiscono in `b` nello stesso ordine in cui stanno in `a`.
4. Si copia solo se l'elemento passa il test **e** c'è ancora posto.
5. `p_bLen`, `cap`, `b` e `val` sono parametri di contesto.

```c
#include <stddef.h>

void e2R(size_t aLen, const int a[], size_t *p_bLen, size_t cap, int b[], int val, size_t i) {
    if (i < aLen) {
        if (a[i] > val && *p_bLen < cap) {
            b[*p_bLen] = a[i] - val;
            *p_bLen = *p_bLen + 1;
        }
        e2R(aLen, a, p_bLen, cap, b, val, i + 1);
    }
}

void e2(size_t aLen, const int a[], size_t *p_bLen, int b[], int val) {
    size_t cap = *p_bLen;      // capacità di b in ingresso
    *p_bLen = 0;               // caso iniziale: nessun elemento scritto
    e2R(aLen, a, p_bLen, cap, b, val, 0);
}
```

Viene dalla [raccolta di esercizi d'esame](https://github.com/DonFlammer/unito-informatica/blob/main/contesto_ai/PROG1/esercizi_esame.md). L'ho riprovata: con `a = {5, 1, 9, 3, 7}`, `val = 3` e capacità 5 scrive `{2, 6, 4}` e lascia 3 in `*p_bLen`; con capacità 2 scrive `{2, 6}` e lascia 2; con l'array vuoto lascia 0. Il caso base qui è il ramo che manca: quando `i == aLen` la funzione non fa niente.

> [!METODO] Una funzione ricorsiva su un array
> 1. Leggi nel testo il tipo di ricorsione: indice crescente, decrescente, oppure intervallo `[left, right)`.
> 2. Scrivi il caso base: intervallo vuoto, con il valore neutro della combinazione.
> 3. Scrivi la porzione minima: il test o il conto su `a[i]`, su `a[n-1]`, oppure sulle due estremità.
> 4. Scrivi la chiamata sull'intervallo più corto e l'operazione che combina.
> 5. Se l'ordine conta, decidi tra prologo ed epilogo.
> 6. Scrivi l'involucro con gli indici iniziali, e prova a mano l'array vuoto e uno di due elementi.

### Errori da evitare

- Usare un ciclo nella funzione ricorsiva.
- Dimenticare l'involucro, o farlo partire con l'indice sbagliato.
- Scrivere il caso base come `i == aLen - 1`: con `size_t` e l'array vuoto, `aLen - 1` è un numero enorme.
- Usare `a[right]` in un intervallo `[left, right)`.
- Fare due volte la stessa chiamata ricorsiva invece di salvarne il risultato.
- Scrivere una ricorsione a indice crescente quando il testo chiede quella decrescente, o viceversa.

## Quiz

```quiz
D: In `sommaR(aLen, a, i)`, che cosa rappresenta l'indice `i`?
+ il punto da cui comincia la parte dell'array ancora da sommare
- il numero di elementi già sommati più uno
- l'ultimo indice valido dell'array
- la somma calcolata fino a quel momento
- il numero di chiamate ancora da fare
= La coda è l'intervallo `[i, aLen)`. La più insidiosa è «il numero di elementi già sommati più uno»: gli elementi prima di `i` sono proprio `i`, ma in `sommaR` non sono stati ancora sommati da nessuno, perché le somme si fanno risalendo.

D: Quante chiamate di `sommaR` vengono fatte per sommare un array di 6 elementi, contando anche il caso base?
N: 7
= Una per ogni valore di `i` da 0 a 6.

D: Che cosa stampa `stampaArrayD` sull'array `[2, 4, 6]`?
+ `6 4 2`
- `2 4 6`
- `6 4`
- `2 4 6 6 4 2`
- niente
= La `printf` è nell'epilogo, quindi gli elementi escono dall'ultimo al primo. La più insidiosa è `2 4 6`, che è l'uscita di `stampaArrayC`, con la `printf` nel prologo.

D: Qual è il valore giusto per il caso base di una funzione ricorsiva che calcola il massimo di un array di `int`?
+ `INT_MIN`
- `INT_MAX`
- 0
- `a[0]`
- -1
= Serve un valore che perda il confronto con qualunque elemento. La più insidiosa è 0: funziona finché l'array ha almeno un elemento positivo, e sbaglia con un array di soli negativi.

D: `all` con la condizione «non negativo» viene chiamata su `[3, -1, 5]`. Quali elementi vengono letti?
+ 3 e −1
- 3, −1 e 5
- solo −1
- solo 3
- nessuno
= Con `i = 1` la condizione è falsa e `&&` non fa partire la chiamata sulla coda. La più insidiosa è «3, −1 e 5»: sarebbe così senza il cortocircuito.

D: `findFirst` cerca il primo elemento pari in `[3, 5, 7]`. Che cosa restituisce?
N: 3
= Non ci sono elementi pari: risale il valore sentinella `aLen`, che per questo array è 3.

D: In una ricorsione sull'intervallo `[left, right)`, qual è l'ultimo elemento dell'intervallo e quando l'intervallo è vuoto?
+ l'ultimo è `a[right-1]`; è vuoto quando `left >= right`
- l'ultimo è `a[right]`; è vuoto quando `left > right`
- l'ultimo è `a[right-1]`; è vuoto quando `left == right - 1`
- l'ultimo è `a[right]`; è vuoto quando `left == right`
- l'ultimo è `a[left]`; è vuoto quando `right == 0`
= `right` è escluso dall'intervallo. La più insidiosa è «l'ultimo è `a[right-1]`; è vuoto quando `left == right - 1`»: con `left == right - 1` l'intervallo ha ancora un elemento.

D: Quante chiamate di `palSkipR` servono per la stringa `"abba"`, contando anche il caso base?
N: 3
= `[0, 4)` confronta le due `a`, `[1, 3)` le due `b`, `[2, 2)` è vuoto.
```

## Esercizi

::: esercizio base Riscaldamento: il prodotto
Scrivi `int prodottoR(size_t aLen, const int a[], size_t i)` e il suo involucro `prodotto`, che moltiplica tutti gli elementi. Che cosa deve restituire sull'array vuoto?
::: soluzione
1, l'elemento neutro del prodotto.
```c
int prodottoR(size_t aLen, const int a[], size_t i) {
    if (i == aLen) {
        return 1;
    }
    return a[i] * prodottoR(aLen, a, i + 1);
}

int prodotto(size_t aLen, const int a[]) {
    return prodottoR(aLen, a, 0);
}
```
Provata: 84 per `{3, 7, 4}`, 1 per l'array vuoto.
:::

::: esercizio base Riscaldamento: contare le occorrenze
Scrivi `size_t contaR(size_t aLen, const int a[], int key, size_t i)` con l'involucro `conta`, che dice quante volte `key` compare nell'array. Quali parametri sono di contesto?
::: soluzione
`aLen`, `a` e `key` sono di contesto; `i` controlla la ricorsione.
```c
size_t contaR(size_t aLen, const int a[], int key, size_t i) {
    if (i == aLen) {
        return 0;
    }
    return (a[i] == key ? 1 : 0) + contaR(aLen, a, key, i + 1);
}

size_t conta(size_t aLen, const int a[], int key) {
    return contaR(aLen, a, key, 0);
}
```
Provata: su `{4, 7, 4, 1, 4}` dà 3 per 4 e 0 per 9.
:::

::: esercizio medio Ordinato, senza cicli
Scrivi `bool ordinatoR(size_t aLen, const int a[], size_t i)` con l'involucro `ordinato`, che dice se l'array è ordinato in modo non decrescente. Ricorda dalla 07A che la proprietà riguarda le coppie `(a[i-1], a[i])`.
::: soluzione
È un «per ogni» sulle coppie, con `i` in `[1, aLen)`. Il caso base è `i >= aLen`, e non `i == aLen`: con l'array vuoto l'involucro parte da 1, che è già oltre `aLen`.
```c
bool ordinatoR(size_t aLen, const int a[], size_t i) {
    if (i >= aLen) {
        return true;
    }
    return a[i - 1] <= a[i] && ordinatoR(aLen, a, i + 1);
}

bool ordinato(size_t aLen, const int a[]) {
    return ordinatoR(aLen, a, 1);
}
```
Provata: `true` per `{2, 4, 4, 7}`, per un elemento solo e per l'array vuoto; `false` per `{2, 5, 3, 7}`.
:::

::: esercizio medio Rovesciare sul posto
Scrivi `void rovesciaR(int a[], size_t left, size_t right)` che rovescia gli elementi dell'intervallo `[left, right)` scambiando le estremità, e l'involucro `rovescia(size_t aLen, int a[])`.
::: soluzione
Ricorsione mista: a ogni chiamata l'intervallo perde un elemento per lato. Con zero o un elemento non c'è niente da scambiare.
```c
void rovesciaR(int a[], size_t left, size_t right) {
    if (right - left >= 2) {
        int tmp = a[left];
        a[left] = a[right - 1];
        a[right - 1] = tmp;
        rovesciaR(a, left + 1, right - 1);
    }
}

void rovescia(size_t aLen, int a[]) {
    rovesciaR(a, 0, aLen);
}
```
La condizione è scritta con `right - left`, la lunghezza dell'intervallo: vale perché l'involucro garantisce `left <= right`, e con passi di uno per lato i due indici non si scavalcano mai finché la lunghezza è almeno 2. Provata: `{1, 2, 3, 4, 5}` diventa `{5, 4, 3, 2, 1}`, `{1, 2}` diventa `{2, 1}`, l'array vuoto resta vuoto.
:::

::: esercizio esame Multipli di k, co-variante
«Scrivere una funzione `e2` che riceve un array di interi (`aLen`, `a`) e un intero `k` diverso da 0, e ritorna quanti elementi di `a` sono multipli di `k`. `e2` è un involucro e chiama la funzione ricorsiva `e2R`, che deve essere co-variante e non contiene cicli.»
::: soluzione
Co-variante vuol dire indice decrescente: la lunghezza fa da indice, il caso base è `n == 0` e si lavora su `a[n-1]`.
```c
size_t multipliR(const int a[], size_t n, int k) {
    if (n == 0) {
        return 0;
    }
    return multipliR(a, n - 1, k) + (a[n - 1] % k == 0 ? 1 : 0);
}

size_t multipli(size_t aLen, const int a[], int k) {
    return multipliR(a, aLen, k);
}
```
Qui le due funzioni si chiamano `multipli` e `multipliR` per non confonderle con quelle della sezione «Verso l'esame»: all'esame sarebbero `e2` e `e2R`. Provata: su `{6, 7, -9, 0, 4}` con `k = 3` dà 3, perché 6, −9 e 0 sono multipli di 3; sull'array vuoto dà 0.
:::

::: esercizio difficile L'ultimo indice
Scrivi `size_t findLastR(size_t aLen, const int a[], int key, size_t i)` a indice **crescente**, con l'involucro `findLast`, che restituisce l'indice dell'ultima occorrenza di `key`, oppure `aLen` se non c'è. Dove va fatto il confronto, nel prologo o nell'epilogo?
::: soluzione
Nell'epilogo: prima si chiede alla coda se contiene `key`; solo se la coda risponde «no», cioè restituisce `aLen`, si guarda la testa.
```c
size_t findLastR(size_t aLen, const int a[], int key, size_t i) {
    if (i == aLen) {
        return aLen;
    }
    size_t dopo = findLastR(aLen, a, key, i + 1);
    if (dopo == aLen && a[i] == key) {
        return i;
    }
    return dopo;
}

size_t findLast(size_t aLen, const int a[], int key) {
    return findLastR(aLen, a, key, 0);
}
```
Qui non c'è cortocircuito: la funzione scende sempre fino in fondo, perché l'ultima occorrenza può essere ovunque. Provata: su `{4, 7, 4, 1}` dà 2 per 4, 3 per 1 e 4 per 9.
:::

## Domande di ripasso

::: domanda In che senso un array è una struttura ricorsiva?
È l'array vuoto, oppure una testa seguita da una coda che è a sua volta un array. Un'operazione si definisce dicendo che cosa fa sul vuoto e come combina la testa con il risultato sulla coda.
:::

::: domanda Come si rappresenta la coda in C?
Con lo stesso array e un indice `i`: la coda è la parte da `i` in poi, cioè l'intervallo `[i, aLen)`. Per le stringhe basta il puntatore `s + 1`.
:::

::: domanda Perché serve l'involucro?
Perché la funzione ricorsiva ha un parametro in più, l'indice, che chi la usa non deve conoscere. L'involucro lo fa partire dal valore giusto.
:::

::: domanda Che cosa si intende per elemento neutro, e perché è il valore del caso base?
È il valore che non cambia il risultato della combinazione: 0 per la somma, 1 per il prodotto, `INT_MAX` per il minimo, `true` per `&&`. Il caso base rappresenta l'array vuoto, che non deve contribuire al risultato.
:::

::: domanda Che differenza c'è tra ricorsione a indice crescente e decrescente?
Crescente: caso base `i == aLen`, si lavora su `a[i]`, si chiama con `i + 1`. Decrescente: caso base `n == 0`, si lavora su `a[n-1]`, si chiama con `n - 1`. All'esame si chiamano contro-variante e co-variante.
:::

::: domanda Come funziona la palindroma con i salti?
Lavora su un intervallo `[left, right)`. Salta da sinistra o da destra i caratteri non alfanumerici e confronta le due estremità senza distinguere maiuscole e minuscole. Se sono uguali stringe da tutti e due i lati, finché l'intervallo è vuoto.
:::

## Glossario

```glossario
Ricorsione strutturale | Ricorsione che segue la definizione ricorsiva di una struttura dati, come testa e coda per un array.
Testa (head) | Il primo elemento di un array non vuoto.
Coda (tail) | L'array di tutti gli elementi dopo la testa.
Indice di ricorsione | Il parametro che dice dove comincia la parte dell'array ancora da guardare.
Elemento neutro | Il valore che non cambia il risultato di un'operazione: è il valore del caso base.
Intervallo semiaperto | L'insieme degli indici da left compreso a right escluso, scritto [left, right).
Ricorsione crescente (contro-variante) | Ricorsione in cui l'indice parte da 0 e cresce fino ad aLen.
Ricorsione decrescente (co-variante) | Ricorsione in cui l'indice parte da aLen e decresce fino a 0, lavorando su a[n-1].
Ricorsione mista | Ricorsione su [left, right) in cui l'intervallo si restringe da tutti e due i lati.
Valore sentinella | Valore fuori dall'intervallo valido usato per dire «non trovato»: qui aLen.
Palindroma | Sequenza che si legge uguale nei due versi.
```

## Checklist

```checklist
- So scrivere un array nella forma testa e coda.
- So scrivere la somma ricorsiva con indice e involucro.
- So dire in che ordine vengono trattati gli elementi nel prologo e nell'epilogo.
- So scrivere conteggio, minimo e massimo ricorsivi con il valore giusto nel caso base.
- So scrivere «per ogni» ed «esiste» ricorsivi su un array.
- So scrivere la ricerca del primo indice con il valore sentinella.
- So scrivere una funzione ricorsiva su una stringa usando il terminatore.
- So scrivere una ricorsione a indice decrescente.
- So lavorare con un intervallo semiaperto [left, right) senza sbagliare l'ultimo indice.
- So seguire a mano la palindroma con i salti.
```

## Fonti

- Slide «Ricorsione su array. Array come struttura dati ricorsiva, algoritmi ricorsivi su array» (10B_ricorsione_array), Programmazione I – Teoria, canale B, prof. Elvio Amparore, A.A. 2026/27: 55 pagine. Sul Moodle del corso sono nella settimana del 30 novembre.
- Tutti i programmi sono stati compilati con gcc 16.1 (`-Wall -Werror`) ed eseguiti. `visitaR`, `sommaDecR` e le soluzioni degli esercizi sono miei.
- [Raccolta di esercizi d'esame](https://github.com/DonFlammer/unito-informatica/blob/main/contesto_ai/PROG1/esercizi_esame.md): esercizio ricorsivo del pre-esame 2023/24 e nomi dei tipi di ricorsione.
