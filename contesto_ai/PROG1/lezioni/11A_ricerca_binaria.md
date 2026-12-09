---
corso: PROG1
lezione: 11A
titolo: Ricerca binaria
data: 2026-12-04
docenti: Elvio Amparore
simboli_logici: quantificatori
sopratitolo: Programmazione I · Teoria · Canale B · Lezione 11A
descrizione: >-
  Appunti della lezione 11A di Programmazione I (canale B): il costo della ricerca lineare, che cosa permette un array
  ordinato, il punto di discontinuità, l'intervallo di ricerca [left, right) e l'invariante di separazione, il
  dimezzamento, la ricerca binaria iterativa e ricorsiva, due esecuzioni passo per passo, il numero di passi e il
  logaritmo, la ricorsione dicotomica dell'esame, con tutti i programmi provati, quiz ed esercizi.
lede: >-
  In un array ordinato un solo confronto con l'elemento di mezzo butta via metà degli elementi. Ripetendolo, un
  milione di elementi si esaurisce in venti passi. Il difficile non è l'idea ma i dettagli: quale metà tenere, dove
  mettere gli estremi, quando fermarsi. Li decide un invariante.
materiale: slide
scheda:
  Slide: 11A_ricerca_binaria («Ricerca binaria. Algoritmi su sequenze ordinate, proprietà degli intervalli, ricerca dicotomica iterativa e ricorsiva») · 36 pagine
  Lezione: venerdì 04/12, 15–17 (recupero dell'11/11; registrazioni della settimana anche il 01 e il 02/12)
  Corso: Prof. Elvio Amparore · A.A. 2026/27
  Tempo di studio: 90 minuti, con carta e penna per le tabelle dei passi
fonte: >-
  Slide «Ricerca binaria. Algoritmi su sequenze ordinate, proprietà degli intervalli, ricerca dicotomica iterativa e
  ricorsiva» (11A_ricerca_binaria), Programmazione I – Teoria, canale B, A.A. 2026/27
appunti_html: appunti/PROG1/11A_ricerca_binaria.html
genera_html: true
---

## In breve

- La **ricerca lineare** guarda gli elementi uno per uno: nel caso peggiore fa tanti confronti quanti sono gli elementi.
- In un array **ordinato** un confronto con un elemento qualsiasi `a[m]` dice da che parte sta la chiave, e permette di scartare tutto il resto.
- Si cerca il **punto di discontinuità** `k`: il più piccolo indice con `a[k] >= key`, oppure `aLen` se non c'è. Se `a[k]` è uguale a `key`, quella è la prima occorrenza.
- L'**intervallo di ricerca** `[left, right)` contiene gli indici ancora da guardare. L'**invariante di separazione**: prima di `left` tutti minori di `key`, da `right` in poi tutti maggiori o uguali.
- A ogni passo si guarda l'elemento di mezzo: se è minore di `key`, `left = m + 1`; altrimenti `right = m`. Quando `left == right`, quello è `k`.
- I passi sono circa $\log_2$ della lunghezza: 3 per 7 elementi, 10 per mille, 20 per un milione.
- La versione **ricorsiva** ha come caso base l'intervallo vuoto e fa una sola chiamata, su una delle due metà.

> [!CANALI]
> **Canale B.** Sul Moodle del corso queste slide sono nella settimana del 30 novembre, dopo la [10A](10A_ricorsione.html) e la [10B](10B_ricorsione_array.html), con tre registrazioni: martedì 01/12, mercoledì 02/12 e venerdì 04/12, che è il recupero della lezione annullata l'11/11 (15–17, Aula C). Quale gruppo di slide sia stato fatto in quale giorno il Moodle non lo dice: ho messo una lezione per giorno, nell'ordine dei file. Servono la ricerca lineare e gli invarianti della [07A](07A_algoritmi_su_array.html), gli intervalli semiaperti della [10B](10B_ricorsione_array.html) e, per la versione ricorsiva, la [10A](10A_ricorsione.html). Il gioco «indovina il numero» del [Lab04](Lab04_iterazioni.html) era già una ricerca per dimezzamento.
>
> **Canali A e C.** Le slide 2026/27 dei canali A e C su questo argomento non le ho viste. L'esame è unico.
>
> **Due avvisi sulle slide.**
>
> - Slide 32: il numero di iterazioni $\log_2(aLen)$ è indicato come «caso medio». Questa versione dell'algoritmo non esce mai prima: fa sempre quel numero di giri, uno in più o uno in meno, anche quando la chiave è il primo elemento guardato. Le ho contate, e sono nella sezione sui passi.
> - Slide 36: il `main` di prova non ha `return 0;`. In C è ammesso per `main`, e si compila.
>
> Tutti i programmi li ho compilati con gcc 16.1, con `-Wall -Werror`, ed eseguiti. La ricerca binaria l'ho confrontata con quella lineare su 20 000 array ordinati a caso: stesso esito e stessa posizione.

## La ricerca lineare e il suo costo (slide 2–4)

Per cercare un valore in un array qualsiasi non c'è scelta: si guardano gli elementi uno dopo l'altro, dal primo in poi, finché lo si trova o finiscono. È la ricerca lineare della [07A](07A_algoritmi_su_array.html), con la sentinella nella condizione e il valore `aLen` per «non trovato».

```c
#include <stddef.h>  // size_t
#include <stdbool.h> // bool
#include <assert.h>  // assert
// ricercaLineare
//  Cerca la prima occorrenza di key nell'array a di lunghezza aLen.
//  Ritorna true se trovato (e scrive l'indice in *pos),
//          false altrimenti (e imposta *pos al valore sentinella aLen).
bool ricercaLineare(const size_t aLen, const int a[],
                    const int key, size_t* pos)
{
    assert(pos != NULL && (aLen == 0 || a != NULL));
    bool trovato = false; // ipotesi iniziale H0: non trovato
    *pos = aLen;          // valore sentinella per "non trovato"
    for (size_t i = 0; i < aLen && !trovato; i++) {
        if (a[i] == key) {
            *pos = i;
            trovato = true;
        }
    }
    return trovato;
}
```

Quanti giri fa il ciclo dipende da dove sta la chiave. Con un array di N elementi:

| Caso | Quando | Giri |
|---|---|---|
| migliore | la chiave è il primo elemento | 1 |
| peggiore | la chiave è l'ultimo elemento, o non c'è | N |
| medio | la chiave è in una posizione a caso | circa N / 2 |

Il costo è proporzionale alla lunghezza: con il doppio degli elementi servono, in media, il doppio dei passi. Per un milione di elementi, mezzo milione di confronti in media e un milione quando la chiave non c'è.

::: prova In un array di 200 elementi tutti diversi, quanti confronti `a[i] == key` fa la ricerca lineare se la chiave è all'indice 49? E se non c'è?
50 se è all'indice 49: gli indici da 0 a 49. Se non c'è, 200.
:::

> [!RICORDA]
> - Ricerca lineare: funziona su qualunque array, costa fino a N confronti.
> - Raddoppiano gli elementi, raddoppiano i passi.

## Che cosa regala l'ordine (slide 5–9)

Se l'array è ordinato, un confronto dice molto di più di «è lui» o «non è lui». Le slide lavorano su questo array, ordinato in modo non decrescente, con la chiave 5:

| indice | 0 | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|---|
| valore | 1 | 3 | 5 | 5 | 5 | 7 | 9 |

Si prende un indice `m` qualsiasi e si guarda `a[m]`.

- Con `m = 1`: `a[1]` vale 3, minore della chiave. Siccome l'array è ordinato, anche tutto quello che sta **a sinistra** di `m` è minore o uguale a 3, quindi minore della chiave. La chiave, se c'è, sta solo a destra di `m`.
- Con `m = 4`: `a[4]` vale 5, maggiore o uguale alla chiave. Tutto quello che sta **a destra** di `m` è maggiore o uguale a 5. La **prima** occorrenza della chiave, se c'è, è `m` stesso oppure sta alla sua sinistra.

In generale, per qualunque `m`:

| Se… | allora… | e la prima occorrenza, se esiste… |
|---|---|---|
| `a[m] < key` | tutti gli elementi con indice `<= m` sono minori di `key` | sta a destra di `m` |
| `a[m] >= key` | tutti gli elementi con indice `>= m` sono maggiori o uguali a `key` | è `m`, oppure sta a sinistra di `m` |

Un solo confronto scarta un intero pezzo dell'array, senza guardarlo. Ripetendo, il pezzo che resta si restringe fino a una posizione sola.

::: prova Con lo stesso array e la chiave 7, si guarda `m = 2`. Quali indici si possono scartare?
`a[2]` vale 5, minore di 7: si scartano gli indici 0, 1 e 2. La chiave, se c'è, ha indice almeno 3.
:::

> [!RICORDA]
> - `a[m] < key`: via `m` e tutto quello che sta alla sua sinistra.
> - `a[m] >= key`: via tutto quello che sta a destra di `m`; `m` resta candidato.
> - Funziona solo se l'array è ordinato.

## Il punto di discontinuità (slide 10–13)

Conviene cambiare domanda. Invece di «dov'è la chiave?», che può non avere risposta, si chiede: «qual è il primo elemento che **non è minore** della chiave?». Questa domanda ha sempre una risposta, e da lì si capisce in un confronto se la chiave c'è.

Per ogni indice `i` si guarda se vale `key <= a[i]`. Le slide chiamano questa condizione $Q(i)$. Con la chiave 5:

```grafico
titolo: Il predicato `Q(i)`, cioè `key <= a[i]`, sull'array delle slide con `key = 5`. Siccome l'array è ordinato, `Q` vale 0 per un tratto iniziale e poi 1 fino in fondo: cambia una volta sola. Il primo indice in cui vale 1 è il punto di discontinuità `k`, qui 2
x: 0 10
y: 0.3 5.9
assi: no
griglia: no
testo: 0.7 4.45 | grigio | "a"
poligono: 1.3 4.0 2.5 4.0 2.5 4.9 1.3 4.9 | grigio
testo: 1.9 4.45 | grigio | "1"
poligono: 2.5 4.0 3.7 4.0 3.7 4.9 2.5 4.9 | grigio
testo: 3.1 4.45 | grigio | "3"
poligono: 3.7 4.0 4.9 4.0 4.9 4.9 3.7 4.9 | verde | pieno
testo: 4.3 4.45 | verde | "5"
poligono: 4.9 4.0 6.1 4.0 6.1 4.9 4.9 4.9 | verde | pieno
testo: 5.5 4.45 | verde | "5"
poligono: 6.1 4.0 7.3 4.0 7.3 4.9 6.1 4.9 | verde | pieno
testo: 6.7 4.45 | verde | "5"
poligono: 7.3 4.0 8.5 4.0 8.5 4.9 7.3 4.9 | verde | pieno
testo: 7.9 4.45 | verde | "7"
poligono: 8.5 4.0 9.7 4.0 9.7 4.9 8.5 4.9 | verde | pieno
testo: 9.1 4.45 | verde | "9"
testo: 0.7 5.35 | grigio | "i"
testo: 1.9 5.35 | grigio | "0"
testo: 3.1 5.35 | grigio | "1"
testo: 4.3 5.35 | grigio | "2"
testo: 5.5 5.35 | grigio | "3"
testo: 6.7 5.35 | grigio | "4"
testo: 7.9 5.35 | grigio | "5"
testo: 9.1 5.35 | grigio | "6"
testo: 0.7 3.35 | grigio | "Q"
testo: 1.9 3.35 | rosa | "0"
testo: 3.1 3.35 | rosa | "0"
testo: 4.3 3.35 | verde | "1"
testo: 5.5 3.35 | verde | "1"
testo: 6.7 3.35 | verde | "1"
testo: 7.9 3.35 | verde | "1"
testo: 9.1 3.35 | verde | "1"
freccia: 4.3 1.9 4.3 2.95 | accento
testo: 4.3 1.5 | accento | "k = 2"
testo: 5 0.75 | grigio | "a sinistra di k: minori di key"
```

> [!DEF] Punto di discontinuità (slide 11–12)
> Il **punto di discontinuità** è il più piccolo indice `k` in `[0, aLen)` per cui vale `key <= a[k]`. Se nessun elemento è maggiore o uguale a `key`, per convenzione `k = aLen`.

**Come si legge.** `k` è il confine tra gli elementi minori della chiave, che stanno tutti prima, e quelli maggiori o uguali, che stanno da `k` in poi. Esiste sempre, ed è unico. È anche la posizione in cui andrebbe inserita la chiave per lasciare l'array ordinato.

Trovato `k`, la ricerca si chiude con un controllo:

- se `k < aLen` e `a[k] == key`, la chiave c'è, e `k` è l'indice della sua **prima** occorrenza;
- se `k == aLen`, oppure `a[k] > key`, la chiave non c'è.

Con la chiave 6 sullo stesso array, `k` vale 5: è l'indice del 7, il primo elemento non minore di 6. E `a[5]` non è 6: la chiave non c'è.

::: prova Sull'array `{1, 3, 5, 5, 5, 7, 9}`, qual è il punto di discontinuità per le chiavi 0, 4, 9 e 10? In quali casi la chiave c'è?
Per 0 è 0; per 4 è 2; per 9 è 6; per 10 è 7, cioè `aLen`. La chiave c'è solo per 9, perché `a[6]` vale 9. Per 0 e per 4 l'elemento in `k` è più grande della chiave.
:::

> [!RICORDA]
> - `k` = primo indice con `a[k] >= key`, oppure `aLen`.
> - Prima di `k` tutti minori di `key`; da `k` in poi tutti maggiori o uguali.
> - La chiave c'è se e solo se `k < aLen` e `a[k] == key`.

## L'intervallo di ricerca e l'invariante (slide 14–17)

L'algoritmo tiene due indici, `left` e `right`, che delimitano l'intervallo semiaperto `[left, right)` degli elementi **ancora da esaminare**. All'inizio è tutto l'array, `[0, aLen)`. A ogni passo l'intervallo si restringe, e una proprietà resta sempre vera.

> [!DEF] Invariante di separazione (slide 17)
> Durante tutta la ricerca valgono due proprietà:
>
> 1. $\forall i < left : a[i] < key$
> 2. $\forall i \ge right : a[i] \ge key$

**Come si legge.** Tutto quello che sta prima di `left` è già stato scartato come «troppo piccolo». Tutto quello che sta da `right` in poi è «maggiore o uguale alla chiave». Di quello che sta in mezzo non si sa ancora niente. All'inizio le due proprietà sono vere a vuoto: prima dell'indice 0 e da `aLen` in poi non ci sono elementi.

Dalle due proprietà viene la conseguenza che serve:

$$left \le k \le right$$

Il punto di discontinuità non può stare prima di `left`, perché lì gli elementi sono minori della chiave. E non può stare dopo `right`, perché `a[right]`, se esiste, è già maggiore o uguale alla chiave. `k` può anche coincidere con `right`: `right` non è nell'intervallo degli elementi da guardare, ma è una posizione possibile per il confine.

La strategia è allora: restringere l'intervallo **senza rompere l'invariante**, finché `left == right`. A quel punto, stretto tra due numeri uguali, `k` è per forza quel numero.

::: prova A un certo punto della ricerca di `key = 5` vale `left = 2` e `right = 3`. Che cosa dice l'invariante su `a[0]`, `a[1]`, `a[2]` e `a[3]`?
`a[0]` e `a[1]` sono minori di 5. `a[3]` e tutti quelli dopo sono maggiori o uguali a 5. Su `a[2]` non dice niente: è l'unico elemento ancora da esaminare.
:::

> [!RICORDA]
> - `[left, right)`: gli elementi ancora da esaminare.
> - Invariante: prima di `left` tutti `< key`; da `right` in poi tutti `>= key`.
> - Quindi `left <= k <= right`, e quando `left == right` si è trovato `k`.

## Dimezzare: le due decisioni (slide 18–21)

Quale elemento dell'intervallo conviene guardare? Quello di mezzo: qualunque sia l'esito del confronto, se ne va circa metà dell'intervallo.

```c
size_t m = left + (right - left) / 2;
```

È il punto medio, scritto in modo da non uscire dai limiti del tipo. La forma `(left + right) / 2` dà lo stesso risultato, ma con indici molto grandi la somma può superare il massimo rappresentabile. Finché `left < right`, vale `left <= m < right`: `m` è sempre un indice dell'intervallo.

Poi si guarda `a[m]`, e ci sono due casi.

**Caso 1: `a[m] < key`.** Tutti gli elementi fino a `m` compreso sono minori della chiave. Decisione: `left = m + 1`. La proprietà 1 dell'invariante resta vera con il nuovo `left`; la 2 non è stata toccata.

**Caso 2: `a[m] >= key`.** Tutti gli elementi da `m` in poi sono maggiori o uguali alla chiave. Decisione: `right = m`. La proprietà 2 resta vera con il nuovo `right`; la 1 non è stata toccata. L'indice `m` esce dall'intervallo degli elementi da guardare, ma resta una posizione possibile per `k`, perché adesso `right` è proprio `m`.

```grafico
titolo: Un passo della ricerca. Si calcola `m` e si guarda `a[m]`: se è minore della chiave si scarta la metà sinistra, `m` compreso; altrimenti si scarta la metà destra e `m` diventa il nuovo `right`. In tutti e due i casi vale ancora `left <= k <= right`, e si ripete finché l'intervallo è vuoto
x: 0 10
y: 0.3 8.6
assi: no
griglia: no
poligono: 1.8 7.2 8.2 7.2 8.2 8.2 1.8 8.2 | blu | pieno
testo: 5 7.7 | blu | "m = left + (right - left) / 2"
freccia: 3.6 7.15 2.6 6.25 | grigio
freccia: 6.4 7.15 7.4 6.25 | grigio
poligono: 0.3 4.5 4.8 4.5 4.8 6.2 0.3 6.2 | rosa | pieno
testo: 2.55 5.75 | rosa | "a[m] < key"
testo: 2.55 4.95 | rosa | "left = m + 1"
poligono: 5.2 4.5 9.7 4.5 9.7 6.2 5.2 6.2 | verde | pieno
testo: 7.45 5.75 | verde | "a[m] >= key"
testo: 7.45 4.95 | verde | "right = m"
freccia: 2.6 4.45 3.6 3.55 | grigio
freccia: 7.4 4.45 6.4 3.55 | grigio
poligono: 1.8 2.5 8.2 2.5 8.2 3.5 1.8 3.5 | ambra | pieno
testo: 5 3.0 | ambra | "left < right? sì: ripeti"
freccia: 5 2.45 5 1.75 | grigio
testo: 5 1.3 | accento | "no: left = k = right"
```

Perché si arriva sempre alla fine: in tutti e due i casi l'intervallo diventa più corto di almeno un elemento. Nel caso 1 perde `m` e tutto quello che sta alla sua sinistra; nel caso 2 perde `m` e tutto quello che sta alla sua destra.

> [!TRAPPOLA] `left = m` non termina
> Nel caso 1 va scritto `left = m + 1`, non `left = m`. Con un intervallo di un solo elemento, per esempio `[4, 5)`, il punto medio è 4, uguale a `left`: assegnare `left = m` non cambia niente, e il ciclo gira per sempre. Nel caso 2, invece, `right = m` va bene, perché `m` è sempre minore di `right`. E `right = m - 1` sarebbe un errore di tipo diverso: butterebbe via `m`, che può essere proprio `k`.

::: prova Con `left = 4` e `right = 7`, quanto vale `m`? Quale intervallo resta nei due casi?
`m = 4 + 3 / 2 = 5`. Se `a[5] < key` resta `[6, 7)`; altrimenti resta `[4, 5)`.
:::

> [!RICORDA]
> - `m = left + (right - left) / 2`.
> - `a[m] < key`: `left = m + 1`. Altrimenti: `right = m`.
> - L'intervallo si accorcia a ogni passo, e l'invariante resta vero.

## Il codice (slide 22)

Messi insieme l'intervallo, il punto medio, le due decisioni e il controllo finale:

```c
#include <stddef.h>  // size_t
#include <stdbool.h> // bool
#include <assert.h>  // assert
// Cerca la PRIMA occorrenza di key in a[0..aLen).
// Ritorna true se trovata, scrive l'indice in *pos.
// Ritorna false altrimenti, scrive aLen in *pos (sentinella).
bool binarySearch(const size_t aLen, const int a[],
                  const int key, size_t *pos)
{
    assert(pos != NULL && (aLen == 0 || a != NULL));
    size_t left = 0, right = aLen;  // intervallo [left, right)
    while (left < right) {
        size_t m = left + (right - left) / 2;
        if (a[m] < key) {
            left  = m + 1;  // Caso (1.) conserva [m+1, right)
        } else { // a[m] >= key
            right = m;      // Caso (2.) conserva [left, m)
        }
    }
    // left == right, quindi l'invariante implica left==k==right
    if (left < aLen && a[left] == key) {
        *pos = left;  // prima occorrenza
    } else {
        *pos = aLen;  // sentinella per "non trovato"
    }
    return (*pos != aLen);
}
```

Da notare:

- il ciclo **non contiene nessun confronto di uguaglianza**. Non cerca la chiave: cerca il confine `k`. Che la chiave ci sia o no si decide dopo, con un solo `if`;
- nell'`if` finale `left < aLen` viene **prima** di `a[left] == key`: se `k` vale `aLen`, il cortocircuito evita di leggere fuori dall'array;
- con l'array vuoto il ciclo non parte, `left` vale 0 che è `aLen`, e la funzione risponde «non trovato»;
- una sola `return`, nessun `break`: rispetta le regole d'esame per le funzioni iterative. La versione che esce dal ciclo appena trova `a[m] == key` avrebbe bisogno di una sentinella in più, e con i duplicati non darebbe la prima occorrenza.

La precondizione, che il codice non controlla: l'array deve essere ordinato in modo non decrescente. Su un array non ordinato la funzione termina lo stesso, ma la risposta non vuol dire niente.

::: prova Perché non basta scrivere `if (a[left] == key)` dopo il ciclo?
Perché `left` può valere `aLen`, quando tutti gli elementi sono minori della chiave o l'array è vuoto. `a[aLen]` è fuori dall'array.
:::

> [!RICORDA]
> - Il ciclo trova `k`; l'`if` finale decide se la chiave c'è.
> - `left < aLen && a[left] == key`, in quest'ordine.
> - Precondizione: array ordinato.

## Due esecuzioni passo per passo (slide 23–30)

Le slide seguono l'algoritmo sull'array `{1, 3, 5, 5, 5, 7, 9}`, una volta con una chiave che c'è e una con una che non c'è.

**Chiave 5.**

| Passo | `[left, right)` | `m` | `a[m]` | Decisione | Nuovo intervallo |
|---|---|---|---|---|---|
| 1 | `[0, 7)` | 3 | 5 | `a[m] >= key`: `right = m` | `[0, 3)` |
| 2 | `[0, 3)` | 1 | 3 | `a[m] < key`: `left = m + 1` | `[2, 3)` |
| 3 | `[2, 3)` | 2 | 5 | `a[m] >= key`: `right = m` | `[2, 2)`, vuoto |

Fine del ciclo con `left == right == 2`. Controllo: `2 < 7` e `a[2] == 5`. Trovata, alla posizione 2.

```grafico
titolo: La ricerca di `key = 5` in tre passi. In blu l'intervallo ancora da esaminare, in ambra l'elemento di mezzo che viene guardato, in grigio quello che è già stato scartato. Al primo passo l'algoritmo guarda proprio un 5, ma non si ferma: continua finché ha isolato il primo
x: 0 10
y: 0.2 7.6
assi: no
griglia: no
testo: 5 7.15 | grigio | "indici 0–6, valori 1 3 5 5 5 7 9"
testo: 0.7 6.05 | grigio | "1"
poligono: 1.3 5.6 2.5 5.6 2.5 6.5 1.3 6.5 | blu | pieno
testo: 1.9 6.05 | blu | "1"
poligono: 2.5 5.6 3.7 5.6 3.7 6.5 2.5 6.5 | blu | pieno
testo: 3.1 6.05 | blu | "3"
poligono: 3.7 5.6 4.9 5.6 4.9 6.5 3.7 6.5 | blu | pieno
testo: 4.3 6.05 | blu | "5"
poligono: 4.9 5.6 6.1 5.6 6.1 6.5 4.9 6.5 | ambra | pieno
testo: 5.5 6.05 | ambra | "5"
poligono: 6.1 5.6 7.3 5.6 7.3 6.5 6.1 6.5 | blu | pieno
testo: 6.7 6.05 | blu | "5"
poligono: 7.3 5.6 8.5 5.6 8.5 6.5 7.3 6.5 | blu | pieno
testo: 7.9 6.05 | blu | "7"
poligono: 8.5 5.6 9.7 5.6 9.7 6.5 8.5 6.5 | blu | pieno
testo: 9.1 6.05 | blu | "9"
testo: 0.7 4.35 | grigio | "2"
poligono: 1.3 3.9 2.5 3.9 2.5 4.8 1.3 4.8 | blu | pieno
testo: 1.9 4.35 | blu | "1"
poligono: 2.5 3.9 3.7 3.9 3.7 4.8 2.5 4.8 | ambra | pieno
testo: 3.1 4.35 | ambra | "3"
poligono: 3.7 3.9 4.9 3.9 4.9 4.8 3.7 4.8 | blu | pieno
testo: 4.3 4.35 | blu | "5"
poligono: 4.9 3.9 6.1 3.9 6.1 4.8 4.9 4.8 | grigio
testo: 5.5 4.35 | grigio | "5"
poligono: 6.1 3.9 7.3 3.9 7.3 4.8 6.1 4.8 | grigio
testo: 6.7 4.35 | grigio | "5"
poligono: 7.3 3.9 8.5 3.9 8.5 4.8 7.3 4.8 | grigio
testo: 7.9 4.35 | grigio | "7"
poligono: 8.5 3.9 9.7 3.9 9.7 4.8 8.5 4.8 | grigio
testo: 9.1 4.35 | grigio | "9"
testo: 0.7 2.65 | grigio | "3"
poligono: 1.3 2.2 2.5 2.2 2.5 3.1 1.3 3.1 | grigio
testo: 1.9 2.65 | grigio | "1"
poligono: 2.5 2.2 3.7 2.2 3.7 3.1 2.5 3.1 | grigio
testo: 3.1 2.65 | grigio | "3"
poligono: 3.7 2.2 4.9 2.2 4.9 3.1 3.7 3.1 | ambra | pieno
testo: 4.3 2.65 | ambra | "5"
poligono: 4.9 2.2 6.1 2.2 6.1 3.1 4.9 3.1 | grigio
testo: 5.5 2.65 | grigio | "5"
poligono: 6.1 2.2 7.3 2.2 7.3 3.1 6.1 3.1 | grigio
testo: 6.7 2.65 | grigio | "5"
poligono: 7.3 2.2 8.5 2.2 8.5 3.1 7.3 3.1 | grigio
testo: 7.9 2.65 | grigio | "7"
poligono: 8.5 2.2 9.7 2.2 9.7 3.1 8.5 3.1 | grigio
testo: 9.1 2.65 | grigio | "9"
freccia: 4.3 1.2 4.3 2.1 | accento
testo: 4.3 0.8 | accento | "left = right = k = 2"
```

**Chiave 6.**

| Passo | `[left, right)` | `m` | `a[m]` | Decisione | Nuovo intervallo |
|---|---|---|---|---|---|
| 1 | `[0, 7)` | 3 | 5 | `a[m] < key`: `left = m + 1` | `[4, 7)` |
| 2 | `[4, 7)` | 5 | 7 | `a[m] >= key`: `right = m` | `[4, 5)` |
| 3 | `[4, 5)` | 4 | 5 | `a[m] < key`: `left = m + 1` | `[5, 5)`, vuoto |

Fine con `left == right == 5`. Controllo: `5 < 7`, ma `a[5]` vale 7 e non 6. Non trovata: in `*pos` va `aLen`, cioè 7. Il 5 è comunque un'informazione: è il posto dove il 6 andrebbe inserito.

::: prova Fai la tabella per la chiave 9 sullo stesso array.
Passo 1: `[0, 7)`, `m = 3`, `a[m] = 5 < 9`, resta `[4, 7)`. Passo 2: `m = 5`, `a[m] = 7 < 9`, resta `[6, 7)`. Passo 3: `m = 6`, `a[m] = 9 >= 9`, resta `[6, 6)`. Controllo: `a[6] == 9`, trovata alla posizione 6.
:::

> [!RICORDA]
> - Tre colonne da tenere a mano: l'intervallo, `m`, la decisione.
> - Chiave presente o assente, il ciclo finisce allo stesso modo: decide il controllo finale.

## Quanti passi servono (slide 31–32)

La lunghezza dell'intervallo a ogni passo si dimezza, più o meno: `aLen`, poi `aLen / 2`, `aLen / 4`, `aLen / 8`… fino a zero. Il numero di passi è il numero di volte che si può dimezzare `aLen`.

Lo stesso numero, visto al contrario: quante volte bisogna raddoppiare 1 per arrivare ad `aLen`. È il più piccolo esponente $e$ per cui $2^e \ge aLen$, cioè circa il **logaritmo in base 2** di `aLen`. Per 1000 elementi: $2^{10} = 1024$, quindi circa 10 passi.

Ho contato i giri del ciclo per tutte le chiavi possibili, presenti e assenti:

| Elementi | Giri del ciclo | Ricerca lineare, caso peggiore |
|---|---|---|
| 7 | 3 | 7 |
| 100 | 6 o 7 | 100 |
| 1000 | 9 o 10 | 1000 |
| 1 000 000 | 19 o 20 | 1 000 000 |

Il costo è **logaritmico**: raddoppiando gli elementi, il numero di passi aumenta di uno solo.

In questa versione il numero di giri quasi non dipende dalla chiave: il ciclo va sempre avanti fino all'intervallo vuoto, anche se ha guardato la chiave al primo colpo. Con 7 elementi sono sempre 3 giri. La ricerca lineare, quando la chiave è il primo elemento, ne fa 1: sugli array piccoli o con la chiave in testa non c'è guadagno. Il guadagno arriva con le dimensioni.

Il prezzo è la precondizione: l'array deve essere già ordinato. Se va ordinato apposta, con il bubble sort della 07A, quel lavoro costa molto più di una ricerca lineare; conviene quando sullo stesso array si fanno molte ricerche.

::: prova Quanti giri al massimo per un array di 2000 elementi? E di 4000?
11 e 12: $2^{11} = 2048$ e $2^{12} = 4096$. Raddoppiando gli elementi, un giro in più.
:::

> [!RICORDA]
> - Ricerca binaria: circa $\log_2(aLen)$ passi. Un milione di elementi, 20 passi.
> - Raddoppiano gli elementi, un passo in più.
> - Serve l'array ordinato.

## La versione ricorsiva (slide 33–36)

L'algoritmo lavora su un intervallo `[left, right)` che si restringe: è lo schema della [10B](10B_ricorsione_array.html), con una differenza. Lì l'intervallo perdeva un elemento per chiamata; qui ne perde metà.

- **Caso base**: intervallo vuoto, `left == right`. Per l'invariante quel valore è `k`.
- **Passo induttivo**: si calcola `m` e si ricorre su una sola delle due metà, `[m+1, right)` oppure `[left, m)`.

```c
#include <stdio.h>
#include <stddef.h>   // size_t
#include <stdbool.h>  // bool
#include <assert.h>   // assert
// lowerBoundR ritorna il punto di discontinuità k
//   cioè l'indice minimo k con a[k] >= key;
//   se tutti < key, ritorna aLen.
//   Precondizione: a è ordinato non-decrescente.
size_t lowerBoundR(const int a[], const size_t left, const size_t right, const int key) {
    if (left == right) {
        return left; // caso base: intervallo vuoto [left, left)
    }
    size_t m = left + (right - left) / 2;
    if (a[m] < key) {
        return lowerBoundR(a, m + 1, right, key); // Caso (1.) conserva [m+1, right)
    } else { // a[m] >= key
        return lowerBoundR(a, left, m, key);      // Caso (2.) conserva [left, m)
    }
}

// binarySearch (involucro)
// esito booleano + sentinella se assente.
//  Se trovato: *pos = indice della PRIMA occorrenza, ritorna true.
//  Altrimenti: *pos = aLen (sentinella), ritorna false.
bool binarySearch(const size_t aLen, const int a[], int key, size_t* pos) {
    assert(pos != NULL && (aLen == 0 || a != NULL));
    size_t k = lowerBoundR(a, 0, aLen, key); // ricerca su [0, aLen)
    if (k < aLen && a[k] == key) {
        *pos = k;      // prima occorrenza
    }
    else {
        *pos = aLen;   // sentinella per "non trovato"
    }
    return (*pos != aLen);
}

void testBinarySearch(const size_t aLen, const int a[],
                     int key, bool expectedFound, size_t expectedPos)
{
    size_t pos;
    bool found = binarySearch(aLen, a, key, &pos);
    // verifica del risultato
    printf("TEST %s: key=%2d, found=%d (atteso %d), pos=%2zu (atteso %2zu)\n",
           (found == expectedFound && pos == expectedPos) ? "OK" : "FAIL",
           key, found, expectedFound, pos, expectedPos);
}
int main(void) {
    #define LEN  7
    int a[LEN] = {1, 3, 5, 5, 5, 7, 9};
    printf("Ricerca binaria\n");
    // presenza (prima occorrenza)
    testBinarySearch(LEN, a, 1,  true, 0);   // bordo sinistro
    testBinarySearch(LEN, a, 5,  true, 2);   // duplicati: prima occorrenza di 5
    testBinarySearch(LEN, a, 7,  true, 5);   // valore singolo interno
    testBinarySearch(LEN, a, 9,  true, 6);   // bordo destro
    // assenza (sentinella)
    testBinarySearch(LEN, a, 6,  false, LEN);  // tra 5 e 7
    testBinarySearch(LEN, a, 0,  false, LEN);  // minore del minimo
    testBinarySearch(LEN, a, 10, false, LEN);  // maggiore del massimo
    testBinarySearch(LEN, a, 4,  false, LEN);  // tra 3 e 5
}
```

Tutti e otto i test stampano `TEST OK`. La divisione dei compiti è quella della 10A: la funzione ricorsiva, `lowerBoundR`, trova `k`; l'involucro, `binarySearch`, fa partire la ricorsione da `[0, aLen)` e fa il controllo finale.

Tre osservazioni:

- nel passo ci sono due chiamate ricorsive scritte, ma ne viene eseguita **una sola**: la ricorsione è lineare, una catena;
- non c'è combinazione: il risultato della chiamata risale invariato fino all'involucro;
- la catena è corta. Per un milione di elementi la profondità è una ventina di frame, non un milione come per la somma ricorsiva della 10B.

Gli otto test coprono i casi che vanno sempre provati: i due bordi, un valore con duplicati, un valore unico, e per l'assenza una chiave più piccola di tutti, una più grande di tutti e due in mezzo.

::: prova Scrivi la catena delle chiamate di `lowerBoundR` per `key = 6` sull'array delle slide.
`lowerBoundR(a, 0, 7, 6)` → `lowerBoundR(a, 4, 7, 6)` → `lowerBoundR(a, 4, 5, 6)` → `lowerBoundR(a, 5, 5, 6)`, che è il caso base e restituisce 5. Sono gli stessi intervalli della tabella della versione iterativa.
:::

> [!RICORDA]
> - Caso base: `left == right`, si restituisce `left`.
> - Passo: una sola chiamata, su `[m+1, right)` o su `[left, m)`.
> - L'involucro fa partire da `[0, aLen)` e controlla `a[k]`.

## I simboli di questa lezione

| Simbolo | Si legge | Vuol dire | Esempio |
|---|---|---|---|
| `key` | «chiave» | il valore cercato | `key = 5` |
| $Q(i)$ | «cu di i» | la condizione `key <= a[i]` | 0, 0, 1, 1, 1, 1, 1 |
| `k` | «cappa» | punto di discontinuità: primo indice con `a[k] >= key`, o `aLen` | 2 per la chiave 5 |
| `[left, right)` | «da left a right escluso» | gli indici ancora da esaminare | `[0, 7)` all'inizio |
| `m` | «emme» | il punto medio, `left + (right - left) / 2` | 3 per `[0, 7)` |
| $\log_2 n$ | «logaritmo in base 2 di n» | quante volte si dimezza $n$ per arrivare a 1 | $\log_2 1024 = 10$ |

## Verso l'esame

All'esame la ricerca binaria tocca tre esercizi: la funzione **ricorsiva** al PC, quando il testo chiede una «ricorsione dicotomica»; l'esercizio a mano sulle **invarianti**, dove un ciclo come questo è un candidato naturale; e l'esercizio sullo stato della memoria, se le chiamate sono ricorsive. Di questa lezione servono:

1. **l'intervallo semiaperto** `[left, right)` e il calcolo di `m`;
2. **le due decisioni**, `left = m + 1` e `right = m`, e perché non sono simmetriche;
3. **l'invariante di separazione** e la conseguenza `left <= k <= right`;
4. **il controllo finale** con `left < aLen` per primo;
5. **la tabella dei passi** fatta a mano;
6. **lo schema dicotomico**: intervallo vuoto, intervallo di un elemento, divisione a metà.

### Una domanda vera, letta insieme

*Pre-esame 2023/24, esercizio ricorsivo.* «`e2R` esegue una ricorsione dicotomica e ritorna la somma degli elementi di `a` compresi tra `-val` e `+val`, estremi inclusi; 0 se l'array è vuoto.»

**In pratica chiede**: una somma selettiva, come nella 10B, ma con il tipo di ricorsione imposto. «Dicotomica» all'esame vuol dire: dividere l'intervallo a metà e ricorrere su **tutte e due** le metà. Non è una ricerca: l'array non è ordinato e nessuna metà si può scartare.

**Soluzione.**

1. Intervallo `[l, r)`, con l'involucro che parte da `[0, aLen)`.
2. Primo caso base: intervallo vuoto, `l == r`, risultato 0.
3. Secondo caso base: un solo elemento, `r - l == 1`. È qui che si fa il lavoro: l'elemento conta se sta tra `-val` e `val`.
4. Passo: `m` a metà, somma dei risultati su `[l, m)` e su `[m, r)`.

```c
#include <stddef.h>

int e2R(const int a[], size_t l, size_t r, int val) {
    if (l == r) {
        return 0;                                  // intervallo vuoto
    }
    if (r - l == 1) {
        return (a[l] >= -val && a[l] <= val) ? a[l] : 0;
    }
    size_t m = l + (r - l) / 2;
    return e2R(a, l, m, val) + e2R(a, m, r, val);
}
int e2(size_t aLen, const int a[], int val) {
    return e2R(a, 0, aLen, val);
}
```

Viene dalla [raccolta di esercizi d'esame](https://github.com/DonFlammer/unito-informatica/blob/main/contesto_ai/PROG1/esercizi_esame.md). L'ho riprovata: con `{4, -7, 2, 9, -3}` e `val = 4` dà 3, cioè $4 + 2 - 3$; con l'array vuoto dà 0.

```grafico
titolo: La ricorsione dicotomica di `e2R` su un array di 4 elementi: ogni intervallo con più di un elemento si divide in due metà, e si ricorre su tutte e due. Le chiamate formano un albero; il lavoro vero si fa nelle foglie, gli intervalli di un elemento
x: 0 10
y: 0.4 6.2
assi: no
griglia: no
poligono: 3.6 5.0 6.4 5.0 6.4 5.8 3.6 5.8 | blu | pieno
testo: 5 5.4 | blu | "[0, 4)"
segmento: 4.4 4.95 2.9 4.15 | grigio
segmento: 5.6 4.95 7.1 4.15 | grigio
poligono: 1.4 3.3 4.2 3.3 4.2 4.1 1.4 4.1 | viola | pieno
testo: 2.8 3.7 | viola | "[0, 2)"
poligono: 5.8 3.3 8.6 3.3 8.6 4.1 5.8 4.1 | viola | pieno
testo: 7.2 3.7 | viola | "[2, 4)"
segmento: 2.3 3.25 1.4 2.45 | grigio
segmento: 3.3 3.25 3.8 2.45 | grigio
segmento: 6.7 3.25 6.2 2.45 | grigio
segmento: 7.7 3.25 8.6 2.45 | grigio
poligono: 0.3 1.6 2.4 1.6 2.4 2.4 0.3 2.4 | verde | pieno
testo: 1.35 2.0 | verde | "[0, 1)"
poligono: 2.75 1.6 4.85 1.6 4.85 2.4 2.75 2.4 | verde | pieno
testo: 3.8 2.0 | verde | "[1, 2)"
poligono: 5.15 1.6 7.25 1.6 7.25 2.4 5.15 2.4 | verde | pieno
testo: 6.2 2.0 | verde | "[2, 3)"
poligono: 7.6 1.6 9.7 1.6 9.7 2.4 7.6 2.4 | verde | pieno
testo: 8.65 2.0 | verde | "[3, 4)"
testo: 5 0.85 | grigio | "7 chiamate per 4 elementi"
```

Le due cose da non confondere:

| | Ricerca binaria | Ricorsione dicotomica d'esame |
|---|---|---|
| l'array | deve essere ordinato | qualsiasi |
| le metà | `[left, m)` e `[m+1, right)`: `m` è già stato guardato | `[l, m)` e `[m, r)`: nessun elemento va perso |
| chiamate nel passo | una sola | due |
| forma delle chiamate | una catena di circa $\log_2 n$ | un albero che tocca tutti gli elementi |
| casi base | intervallo vuoto | intervallo vuoto **e** intervallo di un elemento |

> [!TRAPPOLA] Senza il caso `r - l == 1` non termina
> Nella ricorsione dicotomica il caso base dell'intervallo di un elemento è indispensabile. Con `[l, l+1)` il punto medio è `l`: le due metà sono `[l, l)`, vuota, e `[l, l+1)`, cioè **lo stesso intervallo** di partenza. Senza quel caso base la funzione richiama sé stessa all'infinito. E trattare `l == r` come «un elemento» è l'errore opposto: con l'array vuoto leggerebbe `a[0]`.

> [!METODO] Scrivere una ricerca binaria
> 1. Decidi che cosa cerchi come confine: il primo indice con `a[i] >= key`.
> 2. Intervallo `[left, right)` con `left = 0` e `right = aLen`.
> 3. Scrivi l'invariante: che cosa sai di quello che sta prima di `left` e da `right` in poi.
> 4. Ciclo `while (left < right)`, con `m = left + (right - left) / 2`.
> 5. Due decisioni che conservano l'invariante: `left = m + 1` oppure `right = m`.
> 6. Dopo il ciclo, controllo con `left < aLen` per primo.
> 7. Prova a mano: array vuoto, un elemento, chiave più piccola di tutti, più grande di tutti, duplicati.

### Errori da evitare

- Usare la ricerca binaria su un array non ordinato.
- Scrivere `left = m`: con un intervallo di un elemento il ciclo non termina.
- Scrivere `right = m - 1`: si perde `m`, che può essere il confine; e con `size_t` e `m` uguale a 0 il risultato è un numero enorme.
- Leggere `a[left]` dopo il ciclo senza controllare prima `left < aLen`.
- Uscire dal ciclo con `break` appena `a[m] == key`: è vietato all'esame, e con i duplicati non dà la prima occorrenza.
- Nella ricorsione dicotomica, dimenticare il caso base dell'intervallo di un elemento.

## Quiz

```quiz
D: Sull'array ordinato `{2, 4, 4, 6, 8, 10}` con `key = 4`, qual è il punto di discontinuità `k`?
N: 1
= È il primo indice con `a[i] >= 4`: `a[0]` vale 2, `a[1]` vale 4.

D: Nella ricerca binaria delle slide, che cosa si fa quando `a[m] >= key`?
+ `right = m`
- `right = m - 1`
- `left = m`
- `left = m + 1`
- si esce dal ciclo, perché la chiave è stata trovata
= Da `m` in poi tutti gli elementi sono maggiori o uguali alla chiave, ma `m` può essere proprio il confine: resta come nuovo `right`. La più insidiosa è `right = m - 1`: scarterebbe `m`, e quando `a[m]` è la prima occorrenza la ricerca la perderebbe.

D: Quanti giri fa il ciclo della ricerca binaria delle slide su un array ordinato di 7 elementi?
N: 3
= L'intervallo passa da 7 elementi a 3, poi a 1, poi a 0, qualunque sia la chiave.

D: Perché nell'`if` dopo il ciclo si scrive `left < aLen && a[left] == key` e non il contrario?
+ perché `left` può valere `aLen`, e il cortocircuito evita di leggere fuori dall'array
- perché `&&` valuta prima l'operando di destra
- perché altrimenti il compilatore dà un errore con `-Wall -Werror`
- perché `a[left] == key` è più lento da calcolare
- non c'è differenza: l'ordine dei due operandi non conta
= Quando tutti gli elementi sono minori della chiave il ciclo finisce con `left == aLen`. La più insidiosa è «non c'è differenza: l'ordine dei due operandi non conta»: il valore logico sarebbe lo stesso, ma prima di calcolarlo il programma leggerebbe `a[aLen]`.

D: Che cosa dice l'invariante di separazione sugli elementi dell'intervallo `[left, right)`?
+ niente: sono gli elementi ancora da esaminare
- che sono tutti uguali alla chiave
- che sono tutti minori della chiave
- che sono tutti maggiori o uguali alla chiave
- che contengono di sicuro la chiave
= L'invariante parla di quello che sta fuori: prima di `left` tutti minori, da `right` in poi tutti maggiori o uguali. La più insidiosa è «che contengono di sicuro la chiave»: la chiave può non esserci, e la sua prima occorrenza può anche essere all'indice `right`.

D: Un array ordinato ha 1024 elementi. Di quanto aumenta il numero di giri della ricerca binaria se gli elementi diventano 2048?
+ di uno
- raddoppia
- di 1024
- di dieci
- non cambia
= Ogni giro dimezza l'intervallo: il doppio degli elementi costa un dimezzamento in più. La più insidiosa è «raddoppia», che è il comportamento della ricerca lineare.

D: Su `{1, 3, 5, 5, 5, 7, 9}` la ricerca binaria delle slide cerca `key = 4`. Che valore finisce in `*pos`?
N: 7
= Il punto di discontinuità è 2, ma `a[2]` vale 5 e non 4: non trovata, e in `*pos` va la sentinella `aLen`.

D: (Sul modello del pre-esame 2023/24.) In una ricorsione dicotomica su `[l, r)` che somma degli elementi, perché serve il caso base `r - l == 1`?
+ perché dividendo un intervallo di un elemento una delle due metà è l'intervallo stesso, e la ricorsione non terminerebbe
- perché l'intervallo vuoto non può essere un caso base
- perché rende la funzione più veloce, ma si potrebbe togliere
- perché con un solo elemento il punto medio non si può calcolare
- perché all'esame sono vietate le funzioni con un solo caso base
= Con `[l, l+1)` il punto medio è `l`, e la metà `[m, r)` è di nuovo `[l, l+1)`. La più insidiosa è «perché rende la funzione più veloce, ma si potrebbe togliere»: toglierlo porta a una ricorsione infinita.
```

## Esercizi

::: esercizio base Riscaldamento: la tabella a mano
Sull'array `{2, 4, 4, 6, 8, 10}` fai la tabella dei passi della ricerca binaria per `key = 8`. Che cosa restituisce la funzione, e che cosa scrive in `*pos`?
::: soluzione
| Passo | `[left, right)` | `m` | `a[m]` | Decisione |
|---|---|---|---|---|
| 1 | `[0, 6)` | 3 | 6 | minore: `left = 4` |
| 2 | `[4, 6)` | 5 | 10 | maggiore o uguale: `right = 5` |
| 3 | `[4, 5)` | 4 | 8 | maggiore o uguale: `right = 4` |

Fine con `left == right == 4`; `a[4] == 8`. Restituisce `true` e scrive 4.
:::

::: esercizio base Riscaldamento: quanti passi
Un elenco ordinato ha 500 nomi. Quanti confronti fa al massimo la ricerca lineare? E quanti giri, al massimo, la ricerca binaria delle slide?
::: soluzione
La lineare 500. La binaria 9: $2^8 = 256$ è meno di 500 e $2^9 = 512$ è almeno 500. Contati con un programma: per 500 elementi il ciclo fa 8 o 9 giri.
:::

::: esercizio medio Il confine destro
Scrivi `size_t upperBoundR(const int a[], size_t left, size_t right, int key)`, ricorsiva, che restituisce il primo indice con `a[i] > key` (maggiore stretto), oppure `right` se non c'è. Come si usa insieme a `lowerBoundR` per contare le occorrenze di `key`?
::: soluzione
Cambia solo il confronto: si scarta la metà sinistra anche quando `a[m]` è uguale alla chiave.
```c
size_t upperBoundR(const int a[], size_t left, size_t right, int key) {
    if (left == right) {
        return left;
    }
    size_t m = left + (right - left) / 2;
    if (a[m] <= key) {
        return upperBoundR(a, m + 1, right, key);
    }
    return upperBoundR(a, left, m, key);
}
```
Le occorrenze di `key` stanno tutte tra i due confini: sono `upperBoundR(a, 0, aLen, key) - lowerBoundR(a, 0, aLen, key)`. Provata sull'array delle slide: per 5 i confini sono 2 e 5, tre occorrenze; per 6 sono 5 e 5, nessuna. Su 20 000 array a caso il conteggio coincide con quello fatto con un ciclo.
:::

::: esercizio medio La radice quadrata intera
Scrivi `unsigned radiceIntera(unsigned n)`, iterativa, che restituisce il più grande `r` con `r * r <= n`, cercandolo per dimezzamento. Scrivi l'invariante prima del codice.
::: soluzione
Non c'è un array: l'«array ordinato» sono i quadrati dei numeri, che crescono. Invariante: `lo * lo <= n` e `n < hi * hi`. Si parte da `lo = 0` e `hi = 65536`, perché con `unsigned` da 32 bit $65536^2 = 2^{32}$ è più grande di qualunque `n`. Ci si ferma quando tra `lo` e `hi` non c'è più nessun numero.
```c
unsigned radiceIntera(unsigned n) {
    unsigned lo = 0, hi = 65536;        // invariante: lo*lo <= n < hi*hi
    while (hi - lo > 1) {
        unsigned m = lo + (hi - lo) / 2;
        if (m * m <= n) {
            lo = m;
        } else {
            hi = m;
        }
    }
    return lo;
}
```
Qui `lo = m` non blocca il ciclo, perché la condizione è `hi - lo > 1`: `m` è sempre strettamente tra i due. Provata: 0 per 0, 3 per 15, 4 per 16 e per 17, 1000 per 1 000 000, 65535 per 4 294 967 295. Sempre 16 giri.
:::

::: esercizio esame Contare i pari, dicotomica
«Scrivere una funzione `e2` che riceve un array di interi (`aLen`, `a`) e ritorna quanti elementi sono pari. `e2` è un involucro e chiama la funzione ricorsiva `e2R`, che deve eseguire una ricorsione dicotomica e non contiene cicli.»
::: soluzione
Lo schema della domanda vera, con un conteggio al posto della somma.
```c
size_t contaPariR(const int a[], size_t l, size_t r) {
    if (l == r) {
        return 0;
    }
    if (r - l == 1) {
        return a[l] % 2 == 0 ? 1 : 0;
    }
    size_t m = l + (r - l) / 2;
    return contaPariR(a, l, m) + contaPariR(a, m, r);
}

size_t contaPari(size_t aLen, const int a[]) {
    return contaPariR(a, 0, aLen);
}
```
Qui le funzioni si chiamano `contaPari` e `contaPariR` per non confonderle con quelle della sezione «Verso l'esame»: all'esame sarebbero `e2` e `e2R`. Provata: 2 per `{4, -7, 2, 9, -3}`, 0 per l'array vuoto.
:::

::: esercizio difficile Dimostrare che l'invariante regge
Dimostra che, se l'invariante di separazione vale prima di un giro del ciclo e l'array è ordinato, vale anche dopo. Poi spiega perché il ciclo termina.
::: soluzione
Prima del giro: ogni indice minore di `left` ha un elemento minore di `key`, e ogni indice da `right` in poi ne ha uno maggiore o uguale. Nel giro `left < right`, quindi `left <= m < right`.

*Caso `a[m] < key`.* Il nuovo `left` è `m + 1`. Va controllata la proprietà 1 per gli indici minori di `m + 1`. Quelli minori del vecchio `left` erano già a posto. Per gli altri, da `left` a `m`, l'ordine dà `a[i] <= a[m]`, e `a[m] < key`. La proprietà 2 non cambia, perché `right` è lo stesso.

*Caso `a[m] >= key`.* Il nuovo `right` è `m`. Va controllata la proprietà 2 per gli indici da `m` in poi. Quelli dal vecchio `right` in poi erano già a posto. Per gli altri, da `m` a `right - 1`, l'ordine dà `a[i] >= a[m]`, e `a[m] >= key`. La proprietà 1 non cambia.

*Terminazione.* La lunghezza `right - left` è un numero naturale. Nel primo caso diventa `right - m - 1`, nel secondo `m - left`: tutte e due sono minori di `right - left`, perché `left <= m < right`. Una quantità naturale che diminuisce a ogni giro arriva a 0 in un numero finito di giri, e con `right - left == 0` il ciclo si ferma. È lo stesso tipo di argomento delle lezioni sugli invarianti di [Fondamenti](../FDA/20_invarianti_potenza_veloce.html).
:::

## Domande di ripasso

::: domanda Perché la ricerca binaria ha bisogno di un array ordinato?
Perché è l'ordine che permette, da un solo confronto con `a[m]`, di sapere qualcosa su tutti gli elementi a sinistra o a destra di `m` e scartarli senza guardarli.
:::

::: domanda Che cosa si intende per punto di discontinuità?
Il più piccolo indice `k` con `a[k] >= key`, oppure `aLen` se non ce n'è. Divide l'array negli elementi minori della chiave e in quelli maggiori o uguali.
:::

::: domanda Che cosa dice l'invariante di separazione?
Che ogni elemento prima di `left` è minore della chiave, e ogni elemento da `right` in poi è maggiore o uguale. Ne viene `left <= k <= right`.
:::

::: domanda Perché le due decisioni sono `left = m + 1` e `right = m`, e non simmetriche?
Nel primo caso `a[m]` è minore della chiave: `m` non può essere il confine e si scarta. Nel secondo `a[m]` è maggiore o uguale: `m` può essere il confine, e resta come estremo destro escluso.
:::

::: domanda Quanti passi fa la ricerca binaria, e perché?
Circa il logaritmo in base 2 della lunghezza, perché a ogni passo l'intervallo si dimezza. Per un milione di elementi sono una ventina.
:::

::: domanda Che differenza c'è tra la ricerca binaria ricorsiva e la ricorsione dicotomica dell'esame?
La ricerca binaria ricorre su una sola metà e ha bisogno dell'array ordinato. La ricorsione dicotomica ricorre su tutte e due le metà, tocca tutti gli elementi e ha un caso base in più, l'intervallo di un elemento.
:::

## Glossario

```glossario
Ricerca lineare | Ricerca che esamina gli elementi uno per uno, dal primo in poi.
Ricerca binaria (dicotomica) | Ricerca su un array ordinato che a ogni passo guarda l'elemento di mezzo e scarta metà dell'intervallo.
Chiave (key) | Il valore cercato.
Punto di discontinuità | Il primo indice con a[k] >= key, oppure aLen: il confine tra gli elementi minori della chiave e gli altri.
Intervallo di ricerca | L'intervallo semiaperto [left, right) degli elementi ancora da esaminare.
Invariante di separazione | Prima di left tutti minori della chiave; da right in poi tutti maggiori o uguali.
Punto medio | L'indice m = left + (right - left) / 2.
Costo logaritmico | Numero di passi proporzionale al logaritmo della lunghezza: raddoppiando gli elementi aumenta di uno.
Ricorsione dicotomica | Ricorsione che divide l'intervallo a metà e ricorre su tutte e due le metà.
Lower bound | Nome inglese del punto di discontinuità: il primo elemento non minore della chiave.
```

## Checklist

```checklist
- So dire quanti confronti fa la ricerca lineare nei casi migliore, peggiore e medio.
- So che cosa si può scartare dopo un confronto con a[m] in un array ordinato.
- So trovare a occhio il punto di discontinuità di una chiave.
- So scrivere l'invariante di separazione e dire che cosa ne segue.
- So calcolare il punto medio e scegliere tra left = m + 1 e right = m.
- So scrivere la ricerca binaria iterativa con il controllo finale.
- So fare la tabella dei passi a mano, per una chiave presente e per una assente.
- So stimare il numero di passi con le potenze di 2.
- So scrivere la versione ricorsiva con l'involucro.
- So scrivere una ricorsione dicotomica con i due casi base.
```

## Fonti

- Slide «Ricerca binaria. Algoritmi su sequenze ordinate, proprietà degli intervalli, ricerca dicotomica iterativa e ricorsiva» (11A_ricerca_binaria), Programmazione I – Teoria, canale B, prof. Elvio Amparore, A.A. 2026/27: 36 pagine. Sul Moodle del corso sono nella settimana del 30 novembre.
- Tutti i programmi sono stati compilati con gcc 16.1 (`-Wall -Werror`) ed eseguiti. La ricerca binaria è stata confrontata con quella lineare su 20 000 array ordinati a caso; i giri del ciclo sono contati con un contatore su tutte le chiavi possibili. `upperBoundR`, `radiceIntera` e le soluzioni degli esercizi sono miei.
- [Raccolta di esercizi d'esame](https://github.com/DonFlammer/unito-informatica/blob/main/contesto_ai/PROG1/esercizi_esame.md): esercizio ricorsivo dicotomico del pre-esame 2023/24.
