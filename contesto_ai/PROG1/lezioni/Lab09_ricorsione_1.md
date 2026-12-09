---
corso: PROG1
lezione: Lab09
titolo: "Laboratorio 09: ricorsione (parte 1)"
data: 2026-12-07
docenti: Elisa Marengo (turno B2) e Valerio Basile (turno B1); teoria Elvio Amparore
simboli_logici: quantificatori
sopratitolo: Canale B · Laboratorio 09 · Programmazione I
descrizione: >-
  Appunti del nono laboratorio di Programmazione I (canale B, Lab09): ricorsione crescente e decrescente, «per ogni» ed
  «esiste» ricorsivi, ricorsione aritmetica, ricorsione su stringhe con i puntatori, la delezione di basi, ricorsione
  su array con indice e involucro, il sottoinsieme ricorsivo, l'algoritmo di Euclide esteso e lo slalom sciistico,
  con tutti i programmi provati.
lede: >-
  Il nono laboratorio è una palestra di funzioni ricorsive: una ventina, su numeri, stringhe e array. Sono tutte lo
  stesso schema con tre scelte da fare, il caso base, la direzione e il posto del lavoro. In fondo c'è l'esercizio
  che esce dallo schema: Euclide esteso.
materiale: slide
scheda:
  Slide: Lab09 «Ricorsione (parte 1)», laboratorio canale B · 24 pagine, più 11 pagine extra su Euclide esteso · tre esercizi su CodeRunner
  Laboratorio: Elisa Marengo (turno B2, lun 07/12) e Valerio Basile (turno B1) · 14–17 · laboratorio Turing
  Tempo di studio: 3 ore, davanti a un computer
fonte: >-
  Slide «Ricorsione (parte 1)» (Lezione nº 9 di laboratorio) e slide aggiuntive «Algoritmo di Euclide esteso»,
  Programmazione I – Laboratorio, canale B, A.A. 2026/27; per le specifiche delle funzioni e i testi degli esercizi,
  il materiale del laboratorio 2025/26
appunti_html: appunti/PROG1/Lab09_ricorsione_1.html
genera_html: true
---

## In breve

- Una ricorsione è **decrescente** se l'indice parte dal valore massimo e scende fino a 0, **crescente** se parte da 0, o dall'inizio della stringa, e sale fino alla fine.
- «Per ogni» ricorsivo: caso base `true`, passo `Cond && chiamata`. «Esiste»: caso base `false`, passo `Cond || chiamata`. Il cortocircuito ferma la catena.
- **Ricorsione aritmetica**: sui numeri, di solito decrescente, con il caso base a 0 o all'intervallo vuoto.
- **Su stringhe**: il puntatore fa da indice. Caso base `*pStr == '\0'`, si lavora su `*pStr`, si ricorre su `pStr + 1`. Non serve l'involucro.
- **Su array**: indice `i`, caso base `i == aLen`, involucro che parte da 0. Per scrivere in un secondo array, o sul posto, serve un secondo indice.
- Nelle funzioni ricorsive **niente cicli**: anche leggere un array da tastiera si fa con una chiamata ricorsiva.
- **Euclide esteso** calcola il massimo comun divisore e, risalendo, due coefficienti `x` e `y` con `a·x + b·y = MCD(a, b)`.

> [!CANALI]
> **Canale B.** È il nono laboratorio, al laboratorio Turing, dalle 14 alle 17: turno **B2** lunedì 07/12 con **Elisa Marengo** (sul Moodle del corso c'è la registrazione di quel giorno). Il turno **B1** con **Valerio Basile** è di martedì, e martedì 08/12 era festa: dal calendario il suo laboratorio successivo è martedì 15/12. Serve la teoria della [10A](10A_ricorsione.html) (caso base, passo induttivo, prologo ed epilogo, involucro) e della [10B](10B_ricorsione_array.html) (ricorsione su array e su stringhe).
>
> **Canali A e C.** Le slide 2026/27 dei canali A e C non le ho viste. Negli anni scorsi i laboratori erano gli stessi nei tre canali.
>
> **I nomi.** Le slide del laboratorio dicono ricorsione «crescente» e «decrescente»; negli esercizi d'esame si trovano «contro-variante» e «co-variante». Crescente è contro-variante, decrescente è co-variante.
>
> **Il materiale che ho e quello che non ho.** Ho le slide del laboratorio e le slide aggiuntive su Euclide esteso. Non ho il «codice iniziale09» (`aritmeticaR.c`, `base_stringheR.c`, `stringheR.c`, `base_arrayR.c`, `arrayR.c`) né i testi dei tre esercizi CodeRunner del 2026/27. Ho usato i file e i testi del laboratorio **2025/26**, che hanno gli stessi nomi: le specifiche delle funzioni sono quelle scritte nei loro commenti, e dove il file ha un `main` di collaudo le mie funzioni lo superano. Quest'anno qualche funzione può essere cambiata.
>
> **Un avviso sulle slide aggiuntive.** Slide 7: «Viceversa, se g divide d, allora il problema non ammette soluzioni intere». Manca un «non»: è quando `g` **non** divide `d` che non ci sono soluzioni.
>
> Tutte le soluzioni sono mie. Tutti i programmi li ho compilati con `gcc -Wall -Werror` (gcc 16.1, Windows 11 a 64 bit) ed eseguiti.

## Due direzioni, due quantificatori (slide 2–6)

Le prime slide ripassano i due elementi di ogni funzione ricorsiva, il caso base e il passo induttivo con riduzione e combinazione, e poi mettono in una pagina i quattro schemi che servono per metà degli esercizi.

La domanda può essere «tutti i numeri della sequenza soddisfano `Cond`?» oppure «ne esiste almeno uno?». E la sequenza si può percorrere scendendo verso 0 o salendo verso il massimo.

| | Decrescente | Crescente |
|---|---|---|
| caso base | `n == 0` | `n == nmax` |
| chiamata ricorsiva | su `n - 1` | su `n + 1` |
| «per ogni» | base `true`; passo `Cond(n) && fnR(n - 1)` | base `true`; passo `Cond(n) && fnR(n + 1)` |
| «esiste» | base `false`; passo `Cond(n) \|\| fnR(n - 1)` | base `false`; passo `Cond(n) \|\| fnR(n + 1)` |
| prima chiamata | con `nmax` | con 0 |

In tutti e quattro il test locale sta **a sinistra** dell'operatore logico. Così il cortocircuito fa quello che deve: con `&&`, se il test è falso la chiamata ricorsiva non parte; con `||`, non parte se il test è vero.

Un esempio per colonna: «nessun numero da 2 a `n` divide 97», decrescente, e «esiste un numero tra `n` e `nmax` escluso con il quadrato uguale a 144», crescente.

```c
#include <stdio.h>
#include <stdbool.h>

// decrescente: per ogni numero in [1, n], il numero non divide 97
bool nessun_divisoreR(int n) {
    if (n <= 1) {
        return true;
    }
    return (97 % n != 0) && nessun_divisoreR(n - 1);
}

// crescente: esiste un numero in [n, nmax) il cui quadrato e' 144
bool esiste_radiceR(int n, int nmax) {
    if (n == nmax) {
        return false;
    }
    return (n * n == 144) || esiste_radiceR(n + 1, nmax);
}

int main(void) {
    printf("%d %d %d\n", nessun_divisoreR(96), esiste_radiceR(0, 20), esiste_radiceR(0, 10));
    return 0;
}
```

Stampa `1 1 0`: nessun numero da 2 a 96 divide 97, che è primo; 12 al quadrato fa 144; tra 0 e 9 non c'è nessuna radice di 144.

::: prova In `esiste_radiceR(0, 20)`, quante chiamate vengono fatte in tutto?
Tredici: per `n` da 0 a 12. Con `n = 12` il test è vero, e `||` non fa partire la chiamata con 13.
:::

> [!RICORDA]
> - Decrescente: da `nmax` a 0. Crescente: da 0 a `nmax`.
> - «Per ogni»: base `true`, `&&`. «Esiste»: base `false`, `||`.
> - Il test locale a sinistra, la chiamata ricorsiva a destra.

## Ricorsione aritmetica: Es1 (slide 8–11)

Si parla di ricorsione aritmetica quando la funzione lavora su numeri, e ricalca una definizione matematica scritta in termini di sé stessa. Di solito è decrescente: si parte da `n`, ogni chiamata lo riduce, il caso base è 0 o un intervallo vuoto.

Il file `aritmeticaR.c` chiede quattro funzioni. La prima ha già le formule nel commento:

```c
// ritorna il massimo comun divisore (MCD) tra a e b usando
// l'algoritmo di Euclide per l'MCD:
//   MCD(a, 0) = a
//   MCD(a, b) = MCD(b, a mod b)
int mcd_euclideR(int a, int b) {
    // Caso base: MCD(a, 0) = a
    if (b == 0) {
        return a;
    }
    // Passo induttivo: MCD(a, b) = MCD(b, a mod b)
    return mcd_euclideR(b, a % b);
}
```

Le altre tre sono un accumulo, un prodotto e un «esiste», tutti su un intervallo di numeri che si accorcia da destra.

```c
// somma tutti gli interi dispari tra 0 ed n (incluso)
int somma_dispariR(int n) {
    if (n <= 0) {
        return 0;                               // intervallo vuoto
    }
    return (n % 2 != 0 ? n : 0) + somma_dispariR(n - 1);
}

// prodotto dei multipli di k tra n_min ed n (inclusi); 1 se non ce ne sono
int prodotto_multipli_in_intervalloR(int n_min, int n, int k) {
    if (n < n_min) {
        return 1;                               // intervallo vuoto
    }
    return (n % k == 0 ? n : 1) * prodotto_multipli_in_intervalloR(n_min, n - 1, k);
}

// true se esiste un numero tra n_min ed n (inclusi) che divide k
bool esiste_divisore_in_intervalloR(int n_min, int n, int k) {
    if (n < n_min) {
        return false;                           // intervallo vuoto: nessun testimone
    }
    return (n != 0 && k % n == 0) || esiste_divisore_in_intervalloR(n_min, n - 1, k);
}
```

Tre cose da notare:

- il **caso base è l'intervallo vuoto**, `n < n_min`, non l'intervallo di un numero solo. Il valore è quello neutro: 0 per la somma, 1 per il prodotto, `false` per l'«esiste». Il `main` del file prova apposta un intervallo vuoto, da 8 a 7, e si aspetta 1 e `false`;
- `n_min` e `k` sono **parametri invarianti**: passano uguali da una chiamata all'altra. Le slide li chiamano `arginv`;
- un elemento che non conta contribuisce con il valore neutro: `n` oppure 0 nella somma, `n` oppure 1 nel prodotto.

Con queste quattro funzioni i 24 controlli del `main` 2025/26 danno tutti `Ok`. Qualche valore: `MCD(2172, 3288)` è 12; la somma dei dispari fino a 15 è 64; il prodotto dei multipli di 10 tra 7 e 31 è 6000, cioè $10 \cdot 20 \cdot 30$.

::: prova Che cosa restituisce `prodotto_multipli_in_intervalloR(12, 15, 1)`? E perché il caso base non può essere `n == n_min`?
32760, cioè $12 \cdot 13 \cdot 14 \cdot 15$: con `k = 1` tutti i numeri sono multipli. Con `n == n_min` come caso base, una chiamata con l'intervallo già vuoto, come da 8 a 7, non lo incontrerebbe mai: `n` continuerebbe a scendere.
:::

> [!RICORDA]
> - Caso base: l'intervallo vuoto, con il valore neutro.
> - I parametri che non cambiano si passano uguali a ogni chiamata.
> - Chi non conta contribuisce con il valore neutro.

## Ricorsione su stringhe: Es2 ed Es3 (slide 13–17)

Una stringa si percorre con l'aritmetica dei puntatori, e si presta alla ricorsione crescente: il puntatore fa da indice, e il terminatore fa da caso base.

- **Caso base**: `*pStr == '\0'`.
- **Passo induttivo**: si legge `*pStr`, si ricorre su `pStr + 1`.
- **Involucro**: non serve. La prima chiamata riceve il puntatore all'inizio della stringa.

```grafico
titolo: La stringa «ciao» durante la ricorsione. Ogni chiamata riceve il puntatore a un carattere, in ambra, e passa alla successiva il puntatore al carattere dopo. La quinta chiamata trova il terminatore: è il caso base
x: 0 10
y: 0.3 5.6
assi: no
griglia: no
poligono: 1.0 3.4 2.6 3.4 2.6 4.4 1.0 4.4 | ambra | pieno
testo: 1.8 3.9 | ambra | "c"
poligono: 2.6 3.4 4.2 3.4 4.2 4.4 2.6 4.4 | blu | pieno
testo: 3.4 3.9 | blu | "i"
poligono: 4.2 3.4 5.8 3.4 5.8 4.4 4.2 4.4 | blu | pieno
testo: 5.0 3.9 | blu | "a"
poligono: 5.8 3.4 7.4 3.4 7.4 4.4 5.8 4.4 | blu | pieno
testo: 6.6 3.9 | blu | "o"
poligono: 7.4 3.4 9.0 3.4 9.0 4.4 7.4 4.4 | verde | pieno
testo: 8.2 3.9 | verde | "\0"
freccia: 1.8 2.4 1.8 3.3 | accento
testo: 1.8 2.0 | accento | "pStr"
freccia: 3.4 2.4 3.4 3.3 | grigio
testo: 3.6 1.3 | grigio | "pStr + 1"
segmento: 3.4 1.6 3.4 2.4 | grigio
freccia: 8.2 2.4 8.2 3.3 | verde
testo: 8.0 2.0 | verde | "caso base"
testo: 5 5.05 | grigio | "testa: *pStr · coda: pStr + 1"
```

Il file `base_stringheR.c` chiede di stampare una stringa, stamparla rovesciata e confrontarne due.

```c
// stampa la stringa, un carattere alla volta
void stampa_strR(const char* pStr) {
    if (*pStr != '\0') {
        printf("%c", *pStr);            // prologo: prima stampo...
        stampa_strR(pStr + 1);          // ...poi il resto
    }
}

// stampa la stringa in ordine rovesciato
void stampa_rev_strR(const char* pStr) {
    if (*pStr != '\0') {
        stampa_rev_strR(pStr + 1);      // prima il resto...
        printf("%c", *pStr);            // ...epilogo: poi stampo
    }
}

// true se le due stringhe sono uguali e della stessa lunghezza
bool str_ugualiR(const char* pStrA, const char* pStrB) {
    if (*pStrA == '\0') {
        return *pStrB == '\0';          // caso base: la prima e' finita
    }
    return *pStrA == *pStrB && str_ugualiR(pStrA + 1, pStrB + 1);
}
```

Le due stampe sono la stessa funzione con la `printf` spostata: nel prologo l'ordine è quello della stringa, nell'epilogo è rovesciato. `stampa_strR("Bora Bora")` stampa `Bora Bora`, l'altra `aroB aroB`.

Nel confronto, la domanda della slide 16 è «qual è il caso base?». Le due stringhe avanzano insieme, e il caso base è la fine della **prima**: a quel punto sono uguali solo se è finita anche la seconda. Restituire `true` senza guardarla farebbe risultare uguali `"mela"` e `"melagrana"`. Il caso opposto, la seconda che finisce prima, non ha bisogno di un caso base suo: con `"melagrana"` e `"mela"`, alla quinta chiamata si confrontano la `g` e il terminatore, sono diversi, e `&&` ferma la catena prima di leggere oltre.

Il file `stringheR.c` aggiunge funzioni che contano, verificano e modificano.

```c
// true se il carattere ch esiste nella stringa
bool trova_carattereR(const char* pStr, char ch) {
    if (*pStr == '\0') {
        return false;
    }
    return *pStr == ch || trova_carattereR(pStr + 1, ch);
}

// numero di occorrenze del carattere ch nella stringa
int conta_caratteriR(const char* pStr, char ch) {
    if (*pStr == '\0') {
        return 0;
    }
    return (*pStr == ch ? 1 : 0) + conta_caratteriR(pStr + 1, ch);
}

// true se tutti i caratteri della stringa sono lettere maiuscole
bool tutte_maiuscoleR(const char* pStr) {
    if (*pStr == '\0') {
        return true;
    }
    return isupper((unsigned char)*pStr) && tutte_maiuscoleR(pStr + 1);
}

// maiuscole -> '$', minuscole -> '*', tutto il resto -> '-'
void converti_caratteriR(char* pStr) {
    if (*pStr != '\0') {
        if (isupper((unsigned char)*pStr)) {
            *pStr = '$';
        } else if (islower((unsigned char)*pStr)) {
            *pStr = '*';
        } else {
            *pStr = '-';
        }
        converti_caratteriR(pStr + 1);
    }
}
```

`converti_caratteriR` modifica la stringa, e per questo il suo parametro è `char*` senza `const`. Su `"Ciao, Mondo 42!"` produce `$***--$****----`. Le funzioni di `<ctype.h>` vogliono un valore da `unsigned char`: è il motivo della conversione.

L'ultima richiede due puntatori, uno che legge e uno che scrive, come `elimina_vocali` del [Lab07](Lab07_operazioni_su_array.html). Qui l'involucro serve, per farli partire dallo stesso punto.

```c
// pSrc legge, pDest scrive: copia solo i caratteri diversi da ch
void filtra_carattereR(const char* pSrc, char* pDest, char ch) {
    if (*pSrc == '\0') {
        *pDest = '\0';                              // chiude la stringa accorciata
    } else if (*pSrc == ch) {
        filtra_carattereR(pSrc + 1, pDest, ch);     // lo salto: avanza solo chi legge
    } else {
        *pDest = *pSrc;
        filtra_carattereR(pSrc + 1, pDest + 1, ch); // lo tengo: avanzano tutti e due
    }
}

// involucro: all'inizio lettura e scrittura partono dallo stesso punto
void filtra_carattere(char* pStr, char ch) {
    filtra_carattereR(pStr, pStr, ch);
}
```

Togliendo la `m` da `"programmazione"` resta `"prograazione"`; togliendo la `a` da `"aaa"` resta la stringa vuota. Il caso base qui **fa** qualcosa: scrive il terminatore nel punto in cui è arrivata la scrittura. Senza, in fondo alla stringa resterebbero i caratteri vecchi.

Nel passo ci sono due chiamate ricorsive scritte, ma in ogni esecuzione ne parte una sola: la ricorsione resta lineare.

::: prova Che cosa restituisce `str_ugualiR("mela", "melagrana")`? A quale coppia di caratteri si ferma?
`false`. I primi quattro caratteri coincidono; alla quinta chiamata la prima stringa è sul terminatore e la seconda sulla `g`. È il caso base, e la seconda stringa non è finita.
:::

> [!RICORDA]
> - Stringhe: caso base `*pStr == '\0'`, lavoro su `*pStr`, chiamata su `pStr + 1`.
> - Due stringhe insieme: quando finisce la prima, deve essere finita anche la seconda.
> - Per togliere caratteri sul posto: due puntatori, e il terminatore scritto nel caso base.

## Delezione di basi: Lab09-Es1 (slide 18)

In genetica una delezione è la perdita di un tratto di una sequenza di DNA. Nell'esempio delle slide, da `ATTACGGTCATAGGCGATGGAC` sparisce `GTCAT`, e resta `ATTACG–AGGCGATGGAC`.

Il testo del 2025/26: il programma legge due stringhe di al più 100 caratteri, `seq` e `del_seq`, e stampa `seq` mettendo un carattere `-` al posto di ogni occorrenza di `del_seq`. Con `TACGCACGAT` e `ACG` stampa `T-C-AT`. Tutte le funzioni devono essere ricorsive: niente `for`, `while`, `do`.

Il suggerimento del testo è di scrivere due funzioni: una che dice se una stringa è **prefisso** di un'altra, e una che a ogni passo chiede alla prima «da qui comincia la sequenza da togliere?».

```c
#include <stdio.h>
#include <stdbool.h>

#define MAX_STR 101

// true se pPre e' un prefisso di pStr
bool prefixR(const char* pStr, const char* pPre) {
    if (*pPre == '\0') {
        return true;                    // prefisso finito: tutti i caratteri coincidevano
    }
    if (*pStr == '\0') {
        return false;                   // la stringa e' finita prima del prefisso
    }
    return *pStr == *pPre && prefixR(pStr + 1, pPre + 1);
}

// puntatore al carattere n posizioni dopo pStr
const char* avanzaR(const char* pStr, const char* pConta) {
    if (*pConta == '\0') {
        return pStr;
    }
    return avanzaR(pStr + 1, pConta + 1);
}

// stampa pSeq, con '-' al posto di ogni occorrenza di pDel
void stampa_filtro_substrR(const char* pSeq, const char* pDel) {
    if (*pSeq != '\0') {
        if (prefixR(pSeq, pDel)) {
            printf("-");
            stampa_filtro_substrR(avanzaR(pSeq, pDel), pDel);  // salta tutta l'occorrenza
        } else {
            printf("%c", *pSeq);
            stampa_filtro_substrR(pSeq + 1, pDel);
        }
    }
}

int main(void) {
    char seq[MAX_STR];
    char del_seq[MAX_STR];
    if (2 == scanf("%100s %100s", seq, del_seq)) {
        stampa_filtro_substrR(seq, del_seq);
        printf("\n");
    }
    return 0;
}
```

In `prefixR` l'ordine dei due casi base conta: prima «il prefisso è finito», poi «la stringa è finita». Se finiscono insieme, il prefisso coincide con tutta la stringa, e la risposta giusta è `true`.

Dopo un'occorrenza bisogna saltare tanti caratteri quanti ne ha `del_seq`. Senza cicli non si può nemmeno chiamare una funzione che conta con un ciclo: `avanzaR` avanza i due puntatori insieme finché quello su `del_seq` arriva al terminatore, e restituisce l'altro. Nel commento `n` è la lunghezza di `pConta`.

Provato: `TACGCACGAT` con `ACG` dà `T-C-AT`; la sequenza delle slide con `GTCAT` dà `ATTACG-AGGCGATGGAC`; `AAAA` con `AA` dà `--`; `AAA` con `AA` dà `-A`, perché la ricerca riparte dopo l'occorrenza tolta; `ACGT` con `TTT` resta `ACGT`.

::: prova Con `seq = "GATTACA"` e `del_seq = "TA"`, che cosa stampa il programma?
`GAT-CA`. La prima `T`, all'indice 2, è seguita da un'altra `T`, non da `A`: viene stampata. L'occorrenza `TA` comincia all'indice 3.
:::

> [!RICORDA]
> - Un problema ricorsivo dentro un altro: una funzione ricorsiva ne chiama un'altra.
> - Prefisso: prima il caso «prefisso finito», poi «stringa finita».
> - Senza cicli, anche «avanza di `n` posti» è una ricorsione.

## Ricorsione su array: Es5 ed Es6 (slide 19–22)

Per gli array lo schema è quello della [10B](10B_ricorsione_array.html): un indice `i` sull'intervallo semiaperto `[0, len)`, caso base quando l'intervallo è finito, involucro che parte da 0.

```c
#include <stddef.h>

// Modello di ricorsione crescente su array, riempito con la somma
int fnR(const size_t aLen, const int a[], const size_t i)
{
    if (i == aLen)
        return 0;                               // caso base: valore base
    else
        return a[i] + fnR(aLen, a, i + 1);      // E(a[i], fnR(aLen, a, i+1))
}
int fn(const size_t aLen, const int a[]) {      // involucro
    return fnR(aLen, a, 0);
}
```

I file `base_arrayR.c` e `arrayR.c` chiedono una decina di funzioni. Quelle che seguono lo schema senza sorprese, stampa, stampa rovesciata, tutti pari, somma dei dispari, raddoppio, sono negli esercizi in fondo o nella 10B. Qui ci sono le quattro che chiedono un'idea in più.

**Due array insieme.** Il confronto delle lunghezze si fa una volta sola, nell'involucro; la ricorsiva lavora sapendo che sono uguali.

```c
// true se i due array sono uguali e della stessa lunghezza
bool array_ugualiR(const size_t aLen, const int a[],
                   const size_t bLen, const int b[], const size_t i) {
    if (i == aLen) {
        return true;
    }
    return a[i] == b[i] && array_ugualiR(aLen, a, bLen, b, i + 1);
}

bool array_uguali(const size_t aLen, const int a[],
                  const size_t bLen, const int b[]) {
    return aLen == bLen && array_ugualiR(aLen, a, bLen, b, 0);
}
```

**Una posizione come risultato.** Per l'indice del massimo il lavoro va nell'epilogo: prima si chiede alla coda qual è il suo massimo, poi lo si confronta con `a[i]`.

```c
// indice dell'elemento piu' grande in [i, aLen); aLen se l'intervallo e' vuoto
size_t indice_elem_massimoR(const size_t aLen, const int a[], const size_t i) {
    if (i == aLen) {
        return aLen;                            // sentinella: nessun elemento
    }
    size_t iCoda = indice_elem_massimoR(aLen, a, i + 1);
    if (iCoda == aLen || a[i] >= a[iCoda]) {
        return i;
    }
    return iCoda;
}

// se l'array e' vuoto ritorna -1 (convertito in size_t), come chiede il file
size_t indice_elem_massimo(const size_t aLen, const int a[]) {
    size_t iMax = indice_elem_massimoR(aLen, a, 0);
    return (iMax == aLen) ? (size_t)-1 : iMax;
}
```

Il risultato della chiamata sulla coda viene salvato in una variabile, perché serve più volte. Il confronto `>=` fa vincere, a parità di valore, l'elemento più a sinistra. Sulle profondità medie dei mari del file il massimo è all'indice 8, l'Oceano Pacifico con 4028 metri.

Il file chiede −1 per l'array vuoto, ma il tipo di ritorno è `size_t`, che non ha numeri negativi: `(size_t)-1` è il più grande valore del tipo. Il `main` lo stampa convertendolo in `int`, e allora si rivede il −1.

**Scrivere in un secondo array.** Servono due indici, come suggerisce il commento del file: `i` scorre `a`, `j` conta gli elementi già copiati in `b`.

```c
// i scorre a[], j conta gli elementi gia' copiati in b[]
void copia_maggiori_diR(const size_t aLen, const int a[],
                        size_t* p_bLen, int b[], const int val,
                        const size_t i, const size_t j) {
    if (i == aLen || j == *p_bLen) {
        *p_bLen = j;                            // dimensione effettiva di b[]
    } else if (a[i] >= val) {
        b[j] = a[i];
        copia_maggiori_diR(aLen, a, p_bLen, b, val, i + 1, j + 1);
    } else {
        copia_maggiori_diR(aLen, a, p_bLen, b, val, i + 1, j);
    }
}

void copia_maggiori_di(const size_t aLen, const int a[],
                       size_t* p_bLen, int b[], const int val) {
    copia_maggiori_diR(aLen, a, p_bLen, b, val, 0, 0);
}
```

All'ingresso `*p_bLen` è la capacità di `b`; all'uscita è il numero di elementi copiati. I casi base sono due, uniti da `||`: è finito `a`, oppure `b` è pieno. È solo nel caso base che `*p_bLen` viene riscritto: fino a quel momento continua a contenere la capacità, e il test `j == *p_bLen` la può leggere.

Con `a = {32, 16, 48, 44, 12}` e `val = 20`: con capacità 2 copia `{32, 48}`, con capacità 10 copia `{32, 48, 44}`.

**Filtrare sul posto.** Lo stesso schema, con `a` che fa sia da sorgente sia da destinazione: `i` legge, `j` scrive, e `j` non supera mai `i`.

```c
// i legge, j scrive: tiene gli elementi in [min, max]
void filtro_intervalloR(size_t* p_aLen, int a[], const int min, const int max,
                        const size_t i, const size_t j) {
    if (i == *p_aLen) {
        *p_aLen = j;
    } else if (a[i] >= min && a[i] <= max) {
        a[j] = a[i];
        filtro_intervalloR(p_aLen, a, min, max, i + 1, j + 1);
    } else {
        filtro_intervalloR(p_aLen, a, min, max, i + 1, j);
    }
}

void filtro_intervallo(size_t* p_aLen, int a[], const int min, const int max) {
    filtro_intervalloR(p_aLen, a, min, max, 0, 0);
}
```

Sull'array di 13 elementi del file, `{61, 39, 10, 70, 3, 88, 35, 49, 71, 89, 90, 6, 73}`, con l'intervallo da 35 a 71 restano i sei elementi `{61, 39, 70, 35, 49, 71}`.

::: prova In `copia_maggiori_diR`, perché `*p_bLen = j` sta nel caso base e non nell'involucro, dopo la chiamata?
Perché solo la chiamata che arriva al caso base conosce il valore finale di `j`: è un suo parametro, e non risale. L'involucro dovrebbe farselo restituire, cambiando il tipo di ritorno della funzione ricorsiva.
:::

> [!RICORDA]
> - Un controllo da fare una volta sola va nell'involucro.
> - Scrivere altrove, o sul posto: un indice che legge e uno che scrive.
> - Il parametro puntatore viene aggiornato nel caso base, quando si conosce il totale.

## Sottoinsieme ricorsivo: Lab09-Es2 (slide 23)

Il programma legge due array e dice se ogni elemento del primo compare nel secondo, e viceversa. Nel file 2025/26 il `main` è già scritto: legge `aLen` e i suoi elementi, poi `bLen` e i suoi, stampa le due somme e poi i due risultati di `sottoinsieme`. Le funzioni da scrivere sono quattro, tutte ricorsive, **compresa la lettura**.

```c
#include <stdio.h>
#include <stdbool.h>
#include <stddef.h>

// legge gli elementi di indice [i, aLen)
void leggi_arrayR(const size_t aLen, int a[], const size_t i) {
    if (i < aLen) {
        scanf("%d", &a[i]);                 // prologo: prima leggo a[i]...
        leggi_arrayR(aLen, a, i + 1);       // ...poi gli elementi dopo
    }
}

void leggi_array(const size_t aLen, int a[]) {
    leggi_arrayR(aLen, a, 0);
}

int somma_arrayR(const size_t aLen, const int a[], const size_t i) {
    if (i == aLen) {
        return 0;
    }
    return a[i] + somma_arrayR(aLen, a, i + 1);
}

int somma_array(const size_t aLen, const int a[]) {
    return somma_arrayR(aLen, a, 0);
}

// esiste j in [j, aLen) con a[j] == val
bool esiste_val_in_arrayR(const size_t aLen, const int a[], const int val, const size_t j) {
    if (j == aLen) {
        return false;
    }
    return a[j] == val || esiste_val_in_arrayR(aLen, a, val, j + 1);
}

bool esiste_val_in_array(const size_t aLen, const int a[], const int val) {
    return esiste_val_in_arrayR(aLen, a, val, 0);
}

// per ogni i in [i, aLen): a[i] compare in b[]
bool sottoinsiemeR(const size_t aLen, const int a[],
                   const size_t bLen, const int b[], const size_t i) {
    if (i == aLen) {
        return true;
    }
    return esiste_val_in_array(bLen, b, a[i])
        && sottoinsiemeR(aLen, a, bLen, b, i + 1);
}

bool sottoinsieme(const size_t aLen, const int a[],
                  const size_t bLen, const int b[]) {
    return sottoinsiemeR(aLen, a, bLen, b, 0);
}

int main(void) {
    size_t aLen, bLen;

    scanf("%zu", &aLen);
    int a[aLen];
    leggi_array(aLen, a);

    scanf("%zu", &bLen);
    int b[bLen];
    leggi_array(bLen, b);

    printf("%d %d\n", somma_array(aLen, a), somma_array(bLen, b));

    printf("%d %d\n",
           sottoinsieme(aLen, a, bLen, b),
           sottoinsieme(bLen, b, aLen, a));
    return 0;
}
```

«`a` è un sottoinsieme di `b`» è la frase «**per ogni** elemento di `a` **esiste** un elemento di `b` uguale». Con i cicli sarebbero due cicli annidati e due sentinelle. Con la ricorsione sono **due funzioni ricorsive**, una per quantificatore: `sottoinsiemeR` fa il «per ogni» con `&&`, e come test locale chiama `esiste_val_in_array`, che fa l'«esiste» con `||`.

Nella lettura la `scanf` deve stare nel **prologo**: gli elementi arrivano dall'ingresso nell'ordine degli indici. Mettendola dopo la chiamata ricorsiva, il primo numero letto finirebbe nell'ultima casella.

Provato: con `3  4 9 4` e `5  1 4 7 9 2` stampa `17 23` e poi `1 0`. Il primo array è contenuto nel secondo, anche se il 4 è ripetuto; il secondo non è contenuto nel primo. Con `2  1 2` e `2  2 1` stampa `3 3` e `1 1`: l'ordine non conta.

::: prova Che cosa risponde `sottoinsieme` quando il primo array è vuoto? E quando è vuoto il secondo, ma non il primo?
Con il primo vuoto `true`: il «per ogni» è subito nel caso base. Con il secondo vuoto e il primo no, `false`: il primo elemento di `a` non si trova, perché l'«esiste» sul vuoto è falso.
:::

> [!RICORDA]
> - Due quantificatori annidati: due funzioni ricorsive, una chiama l'altra.
> - Anche la lettura è ricorsiva, con la `scanf` nel prologo.

## Euclide esteso (slide extra 1–5)

L'algoritmo di Euclide trova il massimo comun divisore con due righe: $MCD(a, 0) = a$ e $MCD(a, b) = MCD(b, a \bmod b)$. È la funzione `mcd_euclideR` di prima: il risultato del caso base risale invariato, senza combinazione.

La versione **estesa** calcola anche due interi `x` e `y` per cui

$$a \cdot x + b \cdot y = MCD(a, b)$$

È l'identità di Bézout, la stessa della lezione [D15](../MDAG/D15_algoritmo_euclide_bezout.html) di Matematica Discreta, dove i coefficienti si trovano «risalendo» le divisioni a mano. La ricorsione fa la stessa risalita nell'epilogo.

**Caso base**, `b == 0`. Il massimo comun divisore è `a`, e l'identità $a \cdot x + 0 \cdot y = a$ vale con `x = 1` e `y = 0`.

**Passo induttivo.** Sia `r` il resto di `a` diviso `b`, e `q` il quoziente: $r = a - q \cdot b$. La chiamata ricorsiva su `(b, r)` restituisce due coefficienti, chiamiamoli `x1` e `y1`, con

$$b \cdot x_1 + r \cdot y_1 = MCD(b, r)$$

Sostituendo `r` e raccogliendo `a` e `b`:

$$b \cdot x_1 + (a - q \cdot b) \cdot y_1 = a \cdot y_1 + b \cdot (x_1 - q \cdot y_1)$$

Il coefficiente di `a` è `y1`, quello di `b` è `x1 - q * y1`. Sono i due valori da restituire.

```c
#include <stdio.h>

int mcd_euclideExtR(int a, int b, int* pX, int* pY) {
    // Caso base: b==0
    if (b == 0) {
        *pX = 1;
        *pY = 0;
        return a;
    }
    // Passo induttivo:
    int x1, y1;
    int mcd = mcd_euclideExtR(b, a % b, &x1, &y1);
    *pX = y1;
    *pY = x1 - (a / b) * y1;
    return mcd;
}

int main(void) {
    int x, y;
    int g = mcd_euclideExtR(84, 30, &x, &y);
    printf("MCD = %d, x = %d, y = %d, controllo: %d\n", g, x, y, 84 * x + 30 * y);
    return 0;
}
```

Stampa `MCD = 6, x = -1, y = 3, controllo: 6`: infatti $84 \cdot (-1) + 30 \cdot 3 = 6$.

```grafico
titolo: Euclide esteso su 84 e 30. Scendendo si fanno le divisioni, come nell'algoritmo normale. Il caso base fissa `x = 1`, `y = 0`; risalendo, ogni chiamata calcola i suoi coefficienti da quelli ricevuti: il nuovo `x` è il vecchio `y`, il nuovo `y` è il vecchio `x` meno il quoziente per il vecchio `y`
x: 0 10
y: 0.2 9.2
assi: no
griglia: no
testo: 2.3 8.78 | rosa | "divisioni ↓"
testo: 7.6 8.78 | verde | "↑ coefficienti"
poligono: 0.9 6.9 9.1 6.9 9.1 8.4 0.9 8.4 | blu | pieno
testo: 5 7.98 | blu | "↓ (84, 30): q = 2, resto 24"
testo: 5 7.32 | blu | "↑ x = -1, y = 1 - 2·(-1) = 3"
poligono: 0.9 5.15 9.1 5.15 9.1 6.65 0.9 6.65 | viola | pieno
testo: 5 6.23 | viola | "↓ (30, 24): q = 1, resto 6"
testo: 5 5.57 | viola | "↑ x = 1, y = 0 - 1·1 = -1"
poligono: 0.9 3.4 9.1 3.4 9.1 4.9 0.9 4.9 | ambra | pieno
testo: 5 4.48 | ambra | "↓ (24, 6): q = 4, resto 0"
testo: 5 3.82 | ambra | "↑ x = 0, y = 1 - 4·0 = 1"
poligono: 0.9 1.65 9.1 1.65 9.1 3.15 0.9 3.15 | verde | pieno
testo: 5 2.73 | verde | "(6, 0): caso base, MCD = 6"
testo: 5 2.07 | verde | "↑ x = 1, y = 0"
freccia: 0.45 8.4 0.45 1.65 | grigio
freccia: 9.55 1.65 9.55 8.4 | grigio
testo: 5 0.9 | grigio | "84·(-1) + 30·3 = 6"
```

A ogni livello l'identità si può controllare: $24 \cdot 0 + 6 \cdot 1 = 6$, poi $30 \cdot 1 + 24 \cdot (-1) = 6$, poi $84 \cdot (-1) + 30 \cdot 3 = 6$.

Come è fatta la funzione:

- restituisce **tre** risultati: il massimo comun divisore con `return`, i due coefficienti con due parametri puntatore;
- `x1` e `y1` sono variabili **locali** della chiamata: ogni frame ha le sue, e la chiamata sotto le riempie attraverso i loro indirizzi;
- il lavoro è tutto nell'**epilogo**: i coefficienti si possono calcolare solo dopo che la chiamata ricorsiva è tornata;
- `a / b` è il quoziente intero, `a % b` il resto.

> [!TRAPPOLA] Con i numeri negativi il risultato può essere negativo
> In C il resto ha il segno del dividendo, e la funzione può restituire un «massimo comun divisore» negativo: `mcd_euclideExtR(9, -7, &x, &y)` dà −1, con `x = 3` e `y = 4`. L'identità vale lo stesso, $9 \cdot 3 + (-7) \cdot 4 = -1$, ed è l'unica cosa che serve nell'esercizio dello slalom. Chi vuole il massimo comun divisore come numero positivo deve cambiare il segno a tutti e tre i risultati.

::: prova Esegui a mano Euclide esteso su 17 e 5. Quali sono il massimo comun divisore e i coefficienti?
Divisioni: (17, 5) con quoziente 3 e resto 2; (5, 2) con quoziente 2 e resto 1; (2, 1) con quoziente 2 e resto 0; (1, 0). Risalita: (1, 0); poi `x = 0`, `y = 1`; poi `x = 1`, `y = -2`; poi `x = -2`, `y = 7`. Controllo: $17 \cdot (-2) + 5 \cdot 7 = 1$.
:::

> [!RICORDA]
> - Caso base `b == 0`: `x = 1`, `y = 0`.
> - Passo: `x = y1`, `y = x1 - (a / b) * y1`.
> - I coefficienti si calcolano risalendo, nell'epilogo.

## Slalom sciistico: Lab09-Es3 (slide 24)

Uno sciatore percorre una discesa lunga `c`. Per ogni unità di discesa sceglie se andare a destra, spostandosi di `a` metri in orizzontale, o a sinistra, spostandosi di `b` metri. Parte dalla posizione orizzontale 0 e deve arrivare in una posizione `d` compresa tra `d1` e `d2`, i limiti delle porte del traguardo.

Con `x` discese a destra e `y` a sinistra, le condizioni sono tre:

- **A.** $a \cdot x + b \cdot y = d$
- **B.** $x + y = c$
- **C.** $x \ge 0$, $y \ge 0$, e `d` nell'intervallo `[d1, d2)`

Il programma legge `a`, `b`, `c`, `d1` e `d2` e stampa una riga `d=… x=… y=…` per ogni posizione finale valida, in ordine crescente di `d`. È il testo del 2025/26; l'esempio: con `a = 9`, `b = -7` e `c = 12`, la coppia `x = 9`, `y = 3` porta a 60, che sta in `[58, 83)`.

Le slide aggiuntive risolvono il problema per un `d` fissato in quattro mosse.

1. **Una soluzione di A.** Euclide esteso dà `g` e una coppia `(xBase, yBase)` con $a \cdot xBase + b \cdot yBase = g$. Se `g` non divide `d`, la A non ha soluzioni intere. Altrimenti, moltiplicando tutto per $d / g$, viene la soluzione $x_0 = (d / g) \cdot xBase$, $y_0 = (d / g) \cdot yBase$.
2. **Tutte le soluzioni di A.** Posto $\delta_x = b / g$ e $\delta_y = a / g$, le soluzioni sono $x = x_0 + k \cdot \delta_x$ e $y = y_0 - k \cdot \delta_y$, per ogni intero `k`. Aggiungendo a `x` un multiplo di `b` e togliendo a `y` lo stesso multiplo di `a`, la somma $a \cdot x + b \cdot y$ non cambia.
3. **Quella che rispetta B.** Sostituendo in $x + y = c$ si ricava $k = (c - x_0 - y_0) / (\delta_x - \delta_y)$. Se la divisione non è esatta, non c'è soluzione intera.
4. **Il controllo di C.** La coppia trovata è unica: se `x` o `y` è negativo, per quel `d` non c'è soluzione.

Nell'esempio: `g = -1`, `xBase = 3`, `yBase = 4`. Per `d = 60`: $x_0 = -180$, $y_0 = -240$, $\delta_x = 7$, $\delta_y = -9$. Poi $k = (12 + 180 + 240) / 16 = 27$, e quindi $x = -180 + 27 \cdot 7 = 9$ e $y = -240 + 27 \cdot 9 = 3$.

Resta da provare tutti i `d` da `d1` a `d2` escluso: senza cicli, con una ricorsione crescente su `d`.

```c
#include <stdio.h>

// MCD di a e b, con i coefficienti di Bezout: a * (*pX) + b * (*pY) == MCD
int mcd_euclideExtR(int a, int b, int* pX, int* pY) {
    // Caso base: b==0
    if (b == 0) {
        *pX = 1;
        *pY = 0;
        return a;
    }
    // Passo induttivo:
    int x1, y1;
    int mcd = mcd_euclideExtR(b, a % b, &x1, &y1);
    *pX = y1;
    *pY = x1 - (a / b) * y1;
    return mcd;
}

// prova tutte le posizioni finali d in [d, d2), in ordine crescente
void slalomR(const int a, const int b, const int c, const int d, const int d2,
             const int g, const int xBase, const int yBase) {
    if (d < d2) {
        if (d % g == 0) {                       // [A.] ha soluzioni intere
            int x0 = (d / g) * xBase;
            int y0 = (d / g) * yBase;
            int dx = b / g;
            int dy = a / g;
            if ((c - x0 - y0) % (dx - dy) == 0) {   // k intero: vale anche [B.]
                int k = (c - x0 - y0) / (dx - dy);
                int x = x0 + k * dx;
                int y = y0 - k * dy;
                if (x >= 0 && y >= 0) {         // [C.]
                    printf("d=%d x=%d y=%d\n", d, x, y);
                }
            }
        }
        slalomR(a, b, c, d + 1, d2, g, xBase, yBase);
    }
}

int main(void) {
    int a, b, c, d1, d2;
    if (5 == scanf("%d %d %d %d %d", &a, &b, &c, &d1, &d2) && a != b) {
        int xBase, yBase;
        int g = mcd_euclideExtR(a, b, &xBase, &yBase);
        slalomR(a, b, c, d1, d2, g, xBase, yBase);
    }
    return 0;
}
```

Con l'ingresso `9 -7 12 58 83` stampa

```text
d=60 x=9 y=3
d=76 x=10 y=2
```

e con `3 5 4 12 21` le cinque righe da `d=12 x=4 y=0` a `d=20 x=0 y=4`.

Euclide esteso viene chiamato una volta sola, nel `main`: `g`, `xBase` e `yBase` non dipendono da `d`, e passano come parametri invarianti. La stampa è nel prologo, quindi le righe escono in ordine crescente di `d`.

Il programma esclude il caso `a == b`: lì $\delta_x - \delta_y$ vale 0 e la formula per `k` non si può usare. Con `a` uguale a `b` la direzione non conta, e l'unica posizione raggiungibile è $a \cdot c$.

> [!NOTA] Un controllo indipendente
> Dalla B si ricava $y = c - x$; sostituendo nella A si ottiene $(a - b) \cdot x = d - b \cdot c$, cioè una sola divisione. È un altro modo di arrivare alla stessa coppia, senza Euclide, ed è quello che ho usato per controllare il programma: su circa 185 000 casi a caso la soluzione trovata con Euclide esteso, o la sua assenza, coincide con quella trovata provando tutti gli `x` da 0 a `c`. L'esercizio però chiede di passare da Euclide esteso.

::: prova Con `a = 4`, `b = 6` e `c = 3`, quali posizioni finali sono raggiungibili? Che cosa stampa il programma con `d1 = 0` e `d2 = 30`?
Con 3 discese a destra 12; con 2 e 1, 14; con 1 e 2, 16; con 0 e 3, 18. Il programma stampa `d=12 x=3 y=0`, `d=14 x=2 y=1`, `d=16 x=1 y=2`, `d=18 x=0 y=3`.
:::

> [!RICORDA]
> - Euclide esteso dà una soluzione; le altre si ottengono spostandosi di $\delta_x$ e $\delta_y$.
> - Il vincolo sulla somma fissa `k`; i vincoli di segno si controllano alla fine.
> - Il ciclo sui valori di `d` è una ricorsione crescente, con la stampa nel prologo.

## I simboli di questa lezione

| Simbolo | Si legge | Vuol dire | Esempio |
|---|---|---|---|
| `fnR`, `fn` | «effe enne erre», «effe enne» | la funzione ricorsiva e il suo involucro | `somma_arrayR`, `somma_array` |
| `nmax` | «enne max» | il valore da cui parte, o a cui arriva, l'indice | `fnR(nmax)` |
| `arginv` | «argomenti invarianti» | i parametri che passano uguali a ogni chiamata | `n_min`, `k` |
| `E(n, …)` | «e di enne» | l'operazione che combina il valore locale con il risultato della chiamata | `+`, `*`, `&&`, `\|\|` |
| `*pStr`, `pStr + 1` | «il valore puntato», «pStr più uno» | la testa e la coda di una stringa | `*pStr == '\0'` |
| $MCD(a, b)$ | «emme ci di di a e b» | il massimo comun divisore | $MCD(84, 30) = 6$ |
| $a \bmod b$ | «a modulo b» | il resto della divisione di `a` per `b`: in C `a % b` | $84 \bmod 30 = 24$ |
| $\delta_x$, $\delta_y$ | «delta x», «delta y» | i passi con cui si passa da una soluzione all'altra | $b / g$ e $a / g$ |

## Verso l'esame

Questo laboratorio è l'allenamento diretto per il secondo esercizio al PC dell'esame: un involucro `e2` e una funzione ricorsiva `e2R`, senza cicli, con il tipo di ricorsione scritto nel testo. Negli appelli che ho compaiono array e stringhe, spesso con una modifica sul posto. Di questo laboratorio servono:

1. **i quattro schemi** della prima tabella, e il valore del caso base per ognuno;
2. **la ricorsione su stringhe** con `*pStr` e `pStr + 1`;
3. **i due indici**, o i due puntatori, per copiare e filtrare;
4. **l'aggiornamento del parametro puntatore** nel caso base;
5. **una funzione ricorsiva che ne chiama un'altra**, quando i quantificatori sono due.

### Una domanda vera, letta insieme

*Pre-esame 2023/24, esercizio ricorsivo.* «`e2R` modifica in-place la stringa: un carattere `c` viene mantenuto solo se non esistono altre occorrenze di `c` nel resto della stringa; la stringa va terminata con `'\0'`.» Esempio: `"banana"` diventa `"bna"`.

**In pratica chiede**: `filtra_carattere` di questo laboratorio, dove però il criterio per tenere un carattere è a sua volta una ricerca: «esiste, più avanti, un carattere uguale?». «Nel resto della stringa» vuol dire **dopo** il carattere.

**Soluzione.**

1. Una funzione ausiliaria `esisteR(s, c)`: è `trova_carattereR`. Anche lei ricorsiva: nelle ricorsive i cicli sono vietati.
2. `e2R` ha due puntatori: `r` legge, `w` scrive.
3. Caso base: la lettura è sul terminatore. Si chiude la stringa scrivendo `'\0'` in `*w`.
4. Se il carattere letto ricompare più avanti, si scarta: avanza solo `r`.
5. Altrimenti si copia, e avanzano tutti e due.
6. L'involucro fa partire `w` e `r` dallo stesso punto.

```c
#include <stdbool.h>

bool esisteR(const char *s, char c) {
    if (*s == '\0') {
        return false;
    }
    if (*s == c) {
        return true;
    }
    return esisteR(s + 1, c);
}
void e2R(char *w, const char *r) {           // w: dove scrivo, r: dove leggo (w <= r)
    if (*r == '\0') {
        *w = '\0';
    } else if (esisteR(r + 1, *r)) {
        e2R(w, r + 1);                        // c ricompare dopo: lo scarto
    } else {
        *w = *r;                              // nessuna occorrenza successiva: lo tengo
        e2R(w + 1, r + 1);
    }
}
void e2(char *s) {
    e2R(s, s);
}
```

Viene dalla [raccolta di esercizi d'esame](https://github.com/DonFlammer/unito-informatica/blob/main/contesto_ai/PROG1/esercizi_esame.md). L'ho riprovata: `"banana"` diventa `"bna"`, `"abc"` resta `"abc"`, `"aaaa"` diventa `"a"`, la stringa vuota resta vuota.

La ricerca parte da `r + 1`, non da `r`: partendo da `r` ogni carattere troverebbe sé stesso, e la stringa diventerebbe vuota. E la scrittura non rovina la lettura, perché `w` non supera mai `r`: quello che viene sovrascritto è già stato letto.

> [!METODO] Dall'enunciato alla funzione ricorsiva
> 1. Che cosa si percorre: numeri, una stringa, un array? Scegli l'indice: `n`, un puntatore, `i`.
> 2. In che verso: leggi nel testo se la ricorsione è crescente o decrescente.
> 3. Caso base: sequenza vuota, con il valore neutro. Se c'è un parametro puntatore da aggiornare, di solito è qui.
> 4. Lavoro locale, sul solo elemento corrente.
> 5. Prologo o epilogo: l'ordine conta per stampe, letture e copie.
> 6. Serve un secondo indice? Sì, se si scrive in un posto diverso da quello in cui si legge.
> 7. Involucro con i valori iniziali; controlli da fare una volta sola.

### Errori da evitare

- Scrivere un ciclo «piccolo» dentro una funzione ricorsiva, per contare o per saltare caratteri.
- Usare come caso base l'intervallo di un elemento invece di quello vuoto.
- Dimenticare il terminatore dopo aver accorciato una stringa.
- Mettere la `scanf` o la copia nell'epilogo quando l'ordine deve essere quello degli indici.
- Aggiornare `*p_bLen` a ogni chiamata, perdendo la capacità che serve al test.
- Cercare «un'altra occorrenza» partendo dal carattere stesso invece che da quello dopo.

## Quiz

```quiz
D: Una funzione ricorsiva decrescente risponde a «esiste un numero tra 1 e `n` che soddisfa `Cond`». Quali sono il caso base e il passo?
+ caso base `false`; passo `Cond(n) || fnR(n - 1)`
- caso base `true`; passo `Cond(n) || fnR(n - 1)`
- caso base `false`; passo `Cond(n) && fnR(n - 1)`
- caso base `true`; passo `Cond(n) && fnR(n - 1)`
- caso base `false`; passo `Cond(n) || fnR(n + 1)`
= Sull'intervallo vuoto non c'è nessun testimone, e basta che il test valga per `n` oppure per uno dei precedenti. La più insidiosa è «caso base `true`; passo `Cond(n) || fnR(n - 1)`»: con il caso base a `true` la funzione risponderebbe sempre `true`, perché ogni catena finisce lì.

D: Quanto vale `prodotto_multipli_in_intervalloR(8, 7, 4)`, il prodotto dei multipli di 4 tra 8 e 7?
N: 1
= L'intervallo è vuoto: il caso base restituisce l'elemento neutro del prodotto.

D: Che cosa stampa `stampa_rev_strR("Rio")`?
+ `oiR`
- `Rio`
- `oi`
- `Rio oiR`
- niente
= La `printf` è dopo la chiamata ricorsiva, quindi i caratteri escono dall'ultimo al primo. La più insidiosa è `Rio`, che è l'uscita di `stampa_strR`, con la `printf` prima della chiamata.

D: In `str_ugualiR`, che cosa deve restituire il caso base, quando la prima stringa è arrivata al terminatore?
+ `*pStrB == '\0'`: vero solo se è finita anche la seconda
- `true`: sono arrivato in fondo senza trovare differenze
- `false`: le stringhe hanno lunghezze diverse
- `*pStrA == '\0'`
- il risultato della chiamata su `pStrA + 1` e `pStrB + 1`
= Arrivare in fondo a una stringa non basta: l'altra può continuare. La più insidiosa è «`true`: sono arrivato in fondo senza trovare differenze»: con quella `"mela"` e `"melagrana"` risulterebbero uguali.

D: `copia_maggiori_di` viene chiamata con `a = {5, 30, 25, 40}`, `val = 20` e `*p_bLen` uguale a 2. Quanto vale `*p_bLen` al ritorno?
N: 2
= Gli elementi maggiori o uguali a 20 sono tre, ma la capacità di `b` è 2: copia 30 e 25 e si ferma.

D: Nella lettura ricorsiva di un array, che cosa succede se la `scanf("%d", &a[i])` viene messa dopo la chiamata ricorsiva?
+ i numeri vengono memorizzati in ordine rovesciato: il primo letto finisce nell'ultima casella
- il programma non legge niente
- l'array viene letto normalmente, ma più lentamente
- il compilatore segnala un errore
- viene letto solo l'ultimo elemento
= L'epilogo viene eseguito risalendo, quindi la prima `scanf` eseguita è quella con l'indice più grande. La più insidiosa è «l'array viene letto normalmente, ma più lentamente»: le chiamate sono le stesse, ma l'ordine delle letture rispetto agli indici è capovolto.

D: `mcd_euclideExtR(24, 6, &x, &y)`: quanto vale `y` al ritorno?
N: 1
= Il resto è 0, quindi la chiamata sotto è il caso base con `x1 = 1`, `y1 = 0`. Risalendo: `x = 0` e `y = 1 - 4 * 0 = 1`. Infatti $24 \cdot 0 + 6 \cdot 1 = 6$.

D: (Pre-esame 2023/24.) Nella funzione che tiene un carattere solo se non ricompare nel resto della stringa, che cosa diventa `"banana"`?
+ `"bna"`
- `"ban"`
- `"b"`
- `"bn"`
- `"anana"`
= Si tengono la `b`, che compare una volta, e le ultime occorrenze di `n` e di `a`. La più insidiosa è `"ban"`: sarebbe il risultato tenendo la prima occorrenza di ogni carattere, cioè guardando indietro invece che avanti.
```

## Esercizi

::: esercizio base Riscaldamento: tutti pari
Dal file `arrayR.c`: scrivi `bool tutti_pari(const size_t aLen, const int a[])` con la sua funzione ricorsiva. Che cosa deve restituire sull'array vuoto?
::: soluzione
`true`: un «per ogni» sul vuoto.
```c
bool tutti_pariR(const size_t aLen, const int a[], const size_t i) {
    if (i == aLen) {
        return true;
    }
    return a[i] % 2 == 0 && tutti_pariR(aLen, a, i + 1);
}

bool tutti_pari(const size_t aLen, const int a[]) {
    return tutti_pariR(aLen, a, 0);
}
```
Provata sugli array del file: 0 per `{0, 1, …, 8}`, 1 per `{16, 8, 24, 22, 6}`.
:::

::: esercizio base Riscaldamento: raddoppiare
Dal file `arrayR.c`: scrivi `void raddoppia_elem(const size_t aLen, int a[])`, che raddoppia tutti gli elementi con una funzione ricorsiva.
::: soluzione
```c
void raddoppia_elemR(const size_t aLen, int a[], const size_t i) {
    if (i < aLen) {
        a[i] = 2 * a[i];
        raddoppia_elemR(aLen, a, i + 1);
    }
}

void raddoppia_elem(const size_t aLen, int a[]) {
    raddoppia_elemR(aLen, a, 0);
}
```
Provata: `{16, 8, 24, 22, 6}` diventa `{32, 16, 48, 44, 12}`, come si aspetta il file. Qui prologo o epilogo è lo stesso: ogni elemento viene toccato una volta, e l'ordine non conta.
:::

::: esercizio medio Esiste un multiplo
Dal file `base_arrayR.c`: scrivi `bool esiste_multiplo(const size_t aLen, const int a[], const int val)`, che dice se nell'array c'è un multiplo di `val`. Che cosa fai se `val` è 0?
::: soluzione
Con `val` uguale a 0 il resto `a[i] % 0` non si può calcolare. Ho scelto di rispondere `false`: il test `val != 0` sta a sinistra di `&&`, e il cortocircuito evita la divisione.
```c
bool esiste_multiploR(const size_t aLen, const int a[], const int val, const size_t i) {
    if (i == aLen) {
        return false;
    }
    return (val != 0 && a[i] % val == 0) || esiste_multiploR(aLen, a, val, i + 1);
}

bool esiste_multiplo(const size_t aLen, const int a[], const int val) {
    return esiste_multiploR(aLen, a, val, 0);
}
```
Provata su `{16, 8, 24, 22, 6}`: `true` per 11, perché c'è il 22; `false` per 7; `false` sull'array vuoto.
:::

::: esercizio medio Capovolgere un array
Dal file `arrayR.c`: scrivi `void capovolgi_array(const size_t aLen, int a[])` con una funzione ricorsiva. Suggerimento: un intervallo `[left, right)` che si stringe dai due lati.
::: soluzione
```c
void capovolgi_arrayR(int a[], const size_t left, const size_t right) {
    if (right - left >= 2) {
        int tmp = a[left];
        a[left] = a[right - 1];
        a[right - 1] = tmp;
        capovolgi_arrayR(a, left + 1, right - 1);
    }
}

void capovolgi_array(const size_t aLen, int a[]) {
    capovolgi_arrayR(a, 0, aLen);
}
```
È la ricorsione mista della 10B. Con zero o un elemento nell'intervallo non c'è niente da scambiare. Provata: `{0, 1, …, 8}` diventa `{8, 7, …, 0}`.
:::

::: esercizio esame Copiare i multipli, crescente
«Scrivere una funzione `e2` che riceve un array (`aLen`, `a`), un secondo array (`*p_bLen`, `b`) e un intero `k` diverso da 0. `e2` è un involucro e chiama la funzione ricorsiva `e2R`, crescente e senza cicli, che copia in `b` gli elementi di `a` multipli di `k`, nello stesso ordine. Al più `*p_bLen` elementi vengono scritti; alla fine `*p_bLen` contiene il numero di elementi scritti.»
::: soluzione
È `copia_maggiori_di` con un altro test. Qui la capacità viene salvata in un parametro, e `*p_bLen` fa da contatore: è l'altra forma possibile, quella della domanda del pre-esame svolta nella 10B.
```c
void copiaMultipliR(size_t aLen, const int a[], size_t *p_bLen, size_t cap, int b[], int k, size_t i) {
    if (i < aLen && *p_bLen < cap) {
        if (a[i] % k == 0) {
            b[*p_bLen] = a[i];
            *p_bLen = *p_bLen + 1;
        }
        copiaMultipliR(aLen, a, p_bLen, cap, b, k, i + 1);
    }
}

void copiaMultipli(size_t aLen, const int a[], size_t *p_bLen, int b[], int k) {
    size_t cap = *p_bLen;
    *p_bLen = 0;
    copiaMultipliR(aLen, a, p_bLen, cap, b, k, 0);
}
```
Si chiamano `copiaMultipli` e `copiaMultipliR` per non confonderle con quelle della sezione «Verso l'esame»: all'esame sarebbero `e2` e `e2R`. Provata: con `a = {6, 7, -9, 0, 4, 12}` e `k = 3`, con capacità 10 scrive `{6, -9, 0, 12}` e lascia 4; con capacità 2 scrive `{6, -9}` e lascia 2.
:::

::: esercizio difficile Capovolgere una stringa sul posto (extra)
Dal file `stringheR.c`, l'esercizio extra: scrivi `void capovolgi_str(char* pStr)` con la funzione `char* capovolgi_strR(const char* pStr, char* pStrInizio)`. Il suggerimento del file: il caso base restituisce `pStrInizio`; il passo salva il carattere corrente, chiama la ricorsione, scrive il carattere salvato nel puntatore ricevuto e restituisce quel puntatore più uno. Perché il carattere va salvato **prima** della chiamata?
::: soluzione
```c
char* capovolgi_strR(const char* pStr, char* pStrInizio) {
    if (*pStr == '\0') {
        return pStrInizio;              // caso base: si comincia a scrivere dall'inizio
    }
    char ch = *pStr;                    // salvato prima: la risalita lo sovrascrive
    char* pDest = capovolgi_strR(pStr + 1, pStrInizio);
    *pDest = ch;
    return pDest + 1;
}

void capovolgi_str(char* pStr) {
    capovolgi_strR(pStr, pStr);
}
```
Scendendo, ogni chiamata mette da parte il suo carattere in una variabile locale: lo stack diventa la copia della stringa. Risalendo, l'ultima chiamata scrive per prima, all'inizio della stringa, e ogni chiamata passa a quella sopra il posto successivo. Il carattere va salvato prima perché le chiamate più profonde scrivono proprio nelle caselle iniziali: quando la prima chiamata riprende, la sua casella contiene già un altro carattere. Il terminatore non si sposta. Provata: `"ciao"` diventa `"oaic"`, la stringa vuota resta vuota.
:::

## Domande di ripasso

::: domanda Che differenza c'è tra ricorsione crescente e decrescente?
Nella decrescente l'indice parte dal massimo e scende, con il caso base a 0. Nella crescente parte da 0, o dall'inizio della stringa, e sale, con il caso base alla fine. All'esame si chiamano co-variante e contro-variante.
:::

::: domanda Perché la ricorsione su stringhe non ha bisogno dell'involucro?
Perché il puntatore fa da indice e il terminatore dice dove finisce: non servono né la lunghezza né un parametro in più. L'involucro torna a servire quando i puntatori sono due.
:::

::: domanda Come si copia o si filtra con una funzione ricorsiva?
Con due indici, o due puntatori: uno legge e avanza sempre, l'altro scrive e avanza solo quando un elemento viene tenuto. Nel caso base si aggiorna la dimensione, o si scrive il terminatore.
:::

::: domanda Come si scrivono due quantificatori annidati senza cicli?
Con due funzioni ricorsive: quella del quantificatore esterno usa come test locale una chiamata all'altra. Per il sottoinsieme: un «per ogni» con `&&` che chiama un «esiste» con `||`.
:::

::: domanda Che cosa calcola Euclide esteso, e in quale momento della ricorsione?
Il massimo comun divisore di `a` e `b` e due coefficienti con `a·x + b·y` uguale a quel valore. Il massimo comun divisore nasce nel caso base; i coefficienti vengono calcolati risalendo, nell'epilogo.
:::

## Glossario

```glossario
Ricorsione decrescente (co-variante) | Ricorsione in cui l'indice parte dal valore massimo e scende fino al caso base, di solito 0.
Ricorsione crescente (contro-variante) | Ricorsione in cui l'indice parte da 0 e sale fino al caso base, la fine della sequenza.
Ricorsione aritmetica | Ricorsione su numeri, che ricalca una definizione matematica scritta in termini di sé stessa.
Parametri invarianti | Parametri che passano uguali da una chiamata ricorsiva all'altra.
Prefisso | Una stringa è prefisso di un'altra se l'altra comincia con tutti i suoi caratteri, nello stesso ordine.
Delezione | In genetica, la perdita di un tratto di una sequenza di DNA.
Algoritmo di Euclide | Metodo per il massimo comun divisore basato su MCD(a, b) = MCD(b, a mod b).
Euclide esteso | Versione che calcola anche due coefficienti x e y con a·x + b·y = MCD(a, b).
Identità di Bézout | L'uguaglianza a·x + b·y = MCD(a, b), che ha sempre soluzioni intere.
```

## Checklist

```checklist
- So scrivere «per ogni» ed «esiste» ricorsivi, crescenti e decrescenti.
- So scegliere il caso base come sequenza vuota, con il valore neutro.
- So scrivere una funzione ricorsiva su una stringa con *pStr e pStr + 1.
- So confrontare due stringhe ricorsivamente con il caso base giusto.
- So togliere caratteri da una stringa sul posto con due puntatori.
- So scrivere indice e involucro per una funzione ricorsiva su un array.
- So copiare in un secondo array rispettando la capacità, senza cicli.
- So leggere un array da tastiera con una funzione ricorsiva.
- So scrivere due quantificatori annidati con due funzioni ricorsive.
- So eseguire a mano Euclide esteso e controllare l'identità.
```

## Fonti

- Slide «Ricorsione (parte 1)» (Lezione nº 9 di laboratorio), Programmazione I – Laboratorio, canale B, A.A. 2026/27: 24 pagine; slide aggiuntive «Algoritmo di Euclide esteso»: 11 pagine. Sul Moodle del corso sono nella settimana del 7 dicembre, con gli esercizi CodeRunner Lab09-Es1 Delezione basi, Lab09-Es2 Sottoinsieme ricorsivo, Lab09-Es3 Slalom sciistico.
- File `aritmeticaR.c`, `base_stringheR.c`, `stringheR.c`, `base_arrayR.c`, `arrayR.c` e testi di «Delezione basi», «Sottoinsieme ricorsivo» e «Slalom sciistico» del laboratorio 2025/26, dalla raccolta degli studenti e dai file di uno studente.
- Tutte le soluzioni sono mie. Tutti i programmi sono stati compilati con gcc 16.1 (`-Wall -Werror`) ed eseguiti; dove il file 2025/26 ha un `main` di collaudo, le funzioni lo superano. Lo slalom è stato confrontato con la ricerca esaustiva su circa 185 000 casi.
- [Raccolta di esercizi d'esame](https://github.com/DonFlammer/unito-informatica/blob/main/contesto_ai/PROG1/esercizi_esame.md): esercizio ricorsivo sulle stringhe del pre-esame 2023/24.
