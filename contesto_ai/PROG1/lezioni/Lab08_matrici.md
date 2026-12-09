---
corso: PROG1
lezione: Lab08
titolo: "Laboratorio 08: matrici"
data: 2026-11-30
docenti: Elisa Marengo (turno B2) e Valerio Basile (turno B1); teoria Elvio Amparore
simboli_logici: quantificatori
sopratitolo: Canale B · Laboratorio 08 · Programmazione I
descrizione: >-
  Appunti dell'ottavo laboratorio di Programmazione I (canale B, Lab08): matrici rettangolari con dimensione nota in
  compilazione e in esecuzione, le righe come array, le funzioni di rettangolari.c, il controllo di un sudoku con le
  sotto-matrici, righe e colonne di numeri pari e non negativi, le statistiche sugli iris, la ricerca di una
  sottomatrice e i collegamenti ferroviari con un cambio, con tutti i programmi provati.
lede: >-
  L'ottavo laboratorio è tutto sulle matrici della 09A. Gli esercizi cambiano vestito, sudoku, fiori, treni, ma sotto
  ci sono sempre due cicli annidati e una o due sentinelle: il lavoro vero è capire quale «per ogni» e quale «esiste»
  si stanno scrivendo.
materiale: slide
scheda:
  Slide: Lab08 «Matrici», laboratorio canale B · 11 pagine, quattro esercizi su CodeRunner
  Laboratorio: Elisa Marengo (turno B2, lun 30/11) e Valerio Basile (turno B1) · 14–17 · laboratorio Turing
  Tempo di studio: 3 ore, davanti a un computer
fonte: >-
  Slide «Matrici» (Lezione nº 8 di laboratorio), Programmazione I – Laboratorio, canale B, A.A. 2026/27; per i file
  rettangolari.c e iris.c e per il testo del tris, il materiale del laboratorio 2025/26
appunti_html: appunti/PROG1/Lab08_matrici.html
genera_html: true
---

## In breve

- Una **matrice rettangolare** ha tutte le righe della stessa lunghezza. Gli indici di riga vanno da 0 a `ROWS` escluso, quelli di colonna da 0 a `COLS` escluso.
- Con le dimensioni fissate da `#define` il prototipo è `void fn(int m[ROWS][COLS])`. Con le dimensioni decise durante l'esecuzione vanno passate **prima** della matrice: `void fn(size_t rows, size_t cols, int m[rows][cols])`.
- `mat[i]` è l'**array della riga** `i`: si passa a qualunque funzione che lavora su un array.
- Per una colonna non c'è la stessa scorciatoia: si scorre con un ciclo su `r`, tenendo fermo `c`.
- Una **sotto-matrice** si visita con un angolo di partenza `(r0, c0)` e due indici che partono da 0: l'elemento è `mat[r0 + i][c0 + j]`.
- Quasi ogni esercizio è una frase con «per ogni» ed «esiste»: una sentinella per quantificatore, quella interna dichiarata dentro il ciclo esterno.
- Una matrice quadrata di 0 e 1 può descrivere dei **collegamenti**: `mat[i][j] == 1` vuol dire che da `i` si arriva a `j`.

> [!CANALI]
> **Canale B.** È l'ottavo laboratorio, al laboratorio Turing, dalle 14 alle 17: turno **B2** lunedì 30/11 con **Elisa Marengo** (sul Moodle del corso c'è la registrazione di quel giorno). Il turno **B1** con **Valerio Basile** dovrebbe averlo fatto martedì 01/12. Serve tutta la [09A](09A_matrici.html), e della [07A](07A_algoritmi_su_array.html) i test con «per ogni» ed «esiste».
>
> **Canali A e C.** Le slide 2026/27 dei canali A e C non le ho viste. Negli anni scorsi i laboratori erano gli stessi nei tre canali.
>
> **Il materiale che ho e quello che non ho.** Ho le slide, che per questo laboratorio sono solo undici e rimandano quasi tutto a Moodle. Non ho il «codice iniziale08» né i testi dei quattro esercizi CodeRunner del 2026/27. Che cosa ho usato al loro posto:
>
> - `rettangolari.c` e `iris.c`: i file del laboratorio **2025/26**, con le specifiche scritte nei commenti. Per gli iris i dati di quest'anno sono diversi: l'uscita attesa della slide 9 coincide con la mia solo in parte, e lo dico nella sezione;
> - **Sudoku** (Lab08-Es1) e **Ricerca di sottomatrice** (Lab08-Es3): sono esercizi nuovi, di cui conosco il titolo e una riga di descrizione. Ho scritto io una specifica ragionevole: il formato di ingresso e di uscita del testo vero può essere diverso;
> - **Righe e colonne pari e nonnegative** (Lab08-Es2): il testo del 2025/26, che ha lo stesso titolo;
> - **Cambio treni** (Lab08-Es4): nel 2025/26 usava una matrice irregolare; la slide 11 di quest'anno parla di una matrice quadrata con `mat[i][j] == 1`. Ho tenuto le tre risposte del testo vecchio e la matrice nuova.
>
> Tutte le soluzioni sono mie. Tutti i programmi li ho compilati con `gcc -Wall -Werror` (gcc 16.1, Windows 11 a 64 bit) ed eseguiti sugli esempi riportati.

## La matrice rettangolare, due sintassi (slide 2–4)

Una matrice rettangolare è una tabella in cui tutte le righe hanno lo stesso numero di elementi, e quindi tutte le colonne hanno lo stesso numero di righe. La dimensione si scrive `ROWS × COLS`, righe prima delle colonne.

```grafico
titolo: Una matrice con 4 righe e 5 colonne. Gli indici di riga vanno da 0 a 3, quelli di colonna da 0 a 4. In ambra l'elemento `mat[2][3]`: riga 2, colonna 3
x: 0 10
y: 0.3 6.9
assi: no
griglia: no
testo: 5.6 6.45 | grigio | "colonne: j da 0 a COLS escluso"
testo: 2.9 5.75 | grigio | "0"
testo: 4.25 5.75 | grigio | "1"
testo: 5.6 5.75 | grigio | "2"
testo: 6.95 5.75 | grigio | "3"
testo: 8.3 5.75 | grigio | "4"
testo: 1.6 4.95 | grigio | "0"
testo: 1.6 4.05 | grigio | "1"
testo: 1.6 3.15 | grigio | "2"
testo: 1.6 2.25 | grigio | "3"
poligono: 2.225 4.5 8.975 4.5 8.975 5.4 2.225 5.4 | blu
poligono: 2.225 3.6 8.975 3.6 8.975 4.5 2.225 4.5 | blu
poligono: 2.225 2.7 8.975 2.7 8.975 3.6 2.225 3.6 | blu
poligono: 2.225 1.8 8.975 1.8 8.975 2.7 2.225 2.7 | blu
segmento: 3.575 1.8 3.575 5.4 | blu
segmento: 4.925 1.8 4.925 5.4 | blu
segmento: 6.275 1.8 6.275 5.4 | blu
segmento: 7.625 1.8 7.625 5.4 | blu
testo: 2.9 4.95 | blu | "4"
testo: 4.25 4.95 | blu | "3"
testo: 5.6 4.95 | blu | "2"
testo: 6.95 4.95 | blu | "-1"
testo: 8.3 4.95 | blu | "-3"
testo: 2.9 4.05 | blu | "3"
testo: 4.25 4.05 | blu | "2"
testo: 5.6 4.05 | blu | "0"
testo: 6.95 4.05 | blu | "-2"
testo: 8.3 4.05 | blu | "7"
testo: 2.9 3.15 | blu | "2"
testo: 4.25 3.15 | blu | "12"
testo: 5.6 3.15 | blu | "6"
poligono: 6.275 2.7 7.625 2.7 7.625 3.6 6.275 3.6 | ambra | pieno
testo: 6.95 3.15 | ambra | "8"
testo: 8.3 3.15 | blu | "-4"
testo: 2.9 2.25 | blu | "1"
testo: 4.25 2.25 | blu | "-3"
testo: 5.6 2.25 | blu | "2"
testo: 6.95 2.25 | blu | "2"
testo: 8.3 2.25 | blu | "-4"
testo: 0.7 3.6 | grigio | "i"
testo: 5.6 0.95 | grigio | "righe: i da 0 a ROWS escluso"
```

In C ci sono due modi di fissare le dimensioni, e cambiano il prototipo delle funzioni.

**Dimensione nota in compilazione.** Le dimensioni sono costanti, di solito con `#define`. La funzione le conosce già, e riceve solo la matrice.

```c
#include <stdio.h>
#include <stddef.h>
#define ROWS  4
#define COLS  5

// Prototipo
void azzera(int m[ROWS][COLS]);

int main(void) {
    int mat[ROWS][COLS];
    azzera(mat);                    // Chiamata
    printf("%d\n", mat[3][4]);
    return 0;
}

void azzera(int m[ROWS][COLS]) {
    for (size_t i = 0; i < ROWS; i++) {
        for (size_t j = 0; j < COLS; j++) {
            m[i][j] = 0;
        }
    }
}
```

**Dimensione nota in esecuzione** (dal C99). Le dimensioni sono variabili: possono essere lette da tastiera. La funzione le riceve come parametri, e devono venire **prima** della matrice, perché il tipo `int m[rows][cols]` le usa.

```c
#include <stdio.h>
#include <stddef.h>

// Prototipo
void azzeraVar(const size_t rows, const size_t cols, int m[rows][cols]);

int main(void) {
    size_t rows = 4, cols = 5;
    int mat[rows][cols];
    azzeraVar(rows, cols, mat);     // Chiamata
    printf("%d\n", mat[3][4]);
    return 0;
}

void azzeraVar(const size_t rows, const size_t cols, int m[rows][cols]) {
    for (size_t i = 0; i < rows; i++) {
        for (size_t j = 0; j < cols; j++) {
            m[i][j] = 0;
        }
    }
}
```

Tutti e due stampano `0`. In tutti e due i casi alla funzione arriva l'indirizzo della matrice, non una copia: quello che la funzione scrive resta.

| | Compilazione | Esecuzione |
|---|---|---|
| definizione | `int mat[ROWS][COLS];` | `int mat[rows][cols];` |
| prototipo | `void fn(int m[ROWS][COLS]);` | `void fn(size_t rows, size_t cols, int m[rows][cols]);` |
| chiamata | `fn(mat);` | `fn(rows, cols, mat);` |
| inizializzazione con `{ … }` | sì | no: va riempita con un ciclo |
| esercizi che la usano | `rettangolari.c`, `iris.c`, sudoku | quelli che leggono le dimensioni dall'ingresso |

::: prova Un programma legge due numeri `r` e `c` e poi `r * c` interi. Quale delle due sintassi serve, e qual è il prototipo di una funzione che legge i dati?
Quella con la dimensione nota in esecuzione. Prototipo: `void leggi_matrice(const size_t rows, const size_t cols, int mat[rows][cols]);`.
:::

> [!RICORDA]
> - `mat[i][j]`: riga `i` in `[0, ROWS)`, colonna `j` in `[0, COLS)`.
> - Dimensioni variabili: nel prototipo vengono prima della matrice.
> - Alla funzione arriva l'indirizzo: le modifiche restano.

## Una riga è un array (slide 5)

Una matrice in C è un array di righe, e ogni riga è un array. L'espressione `mat[i]`, con un solo indice, è l'array della riga `i`: ha `COLS` elementi, e si può passare a qualunque funzione scritta per gli array.

```c
#include <stdio.h>
#include <stddef.h>

int somma_array(const size_t aLen, const int a[]) {
    int somma = 0;
    for (size_t i = 0; i < aLen; i++) {
        somma += a[i];
    }
    return somma;
}

int main(void) {
    size_t rows = 3, cols = 4;
    int mat[rows][cols];
    for (size_t i = 0; i < rows; i++) {
        for (size_t j = 0; j < cols; j++) {
            mat[i][j] = (int)(i * 10 + j);
        }
    }
    for (size_t i = 0; i < rows; i++) {
        printf("riga %zu: somma %d\n", i, somma_array(cols, mat[i]));
    }
    return 0;
}
```

Stampa le somme 6, 46 e 86. La funzione `somma_array` non sa niente di matrici: riceve la lunghezza `cols` e l'indirizzo del primo elemento della riga.

Funziona perché la matrice è memorizzata per righe: gli elementi di una riga sono vicini in memoria, uno dopo l'altro, come in un array. Per le colonne non è così: gli elementi di una colonna distano `cols` posti l'uno dall'altro, e non formano un array da passare. Una colonna si scorre con un ciclo su `r` e l'indice `c` fermo, oppure si copia prima in un array d'appoggio.

::: prova Che cosa cambia nella chiamata per sommare la sola riga 2? E si può scrivere `somma_array(rows, mat[1])`?
Per la riga 2: `somma_array(cols, mat[2])`. La seconda chiamata si compila, ma passa la lunghezza sbagliata: una riga ha `cols` elementi, non `rows`. Con `rows` minore di `cols` somma solo una parte della riga; con `rows` maggiore sconfina nella riga dopo.
:::

> [!RICORDA]
> - `mat[i]` è l'array della riga `i`, lungo `cols`.
> - Le colonne non sono array: ciclo su `r` con `c` fermo.

## Es1: le funzioni di rettangolari.c (slide 6)

Il primo esercizio è un file con un `main` già scritto, che fa da collaudo, e sei funzioni da completare su matrici 5 × 8 con le dimensioni fissate da `#define`. Le specifiche qui sotto sono quelle del file 2025/26.

**`matrici_uguali`.** «Per ogni posizione, i due elementi sono uguali»: un «per ogni» su due indici, con una sola sentinella che ferma tutti e due i cicli.

```c
bool matrici_uguali(const int matA[ROWS][COLS],
                    const int matB[ROWS][COLS])
{
    bool uguali = true;   // ipotesi: tutte le coppie di elementi sono uguali
    for (size_t r = 0; r < ROWS && uguali; r++) {
        for (size_t c = 0; c < COLS && uguali; c++) {
            if (matA[r][c] != matB[r][c]) {
                uguali = false;
            }
        }
    }
    return uguali;
}
```

**`init_alternate`.** Riempie le righe di indice pari copiando l'array `pPari` e quelle di indice dispari copiando `pDispari`. Invece di scrivere due volte il ciclo interno, si sceglie prima da quale array copiare.

```c
void init_alternate(int mat[ROWS][COLS],
                    const int* pPari, const int* pDispari)
{
    for (size_t r = 0; r < ROWS; r++) {
        const int* pSorgente = (r % 2 == 0) ? pPari : pDispari;
        for (size_t c = 0; c < COLS; c++) {
            mat[r][c] = pSorgente[c];
        }
    }
}
```

**`imposta_riga` e `imposta_colonna`.** Scrivono `val` in tutta una riga o in tutta una colonna; se l'indice non è valido non fanno niente. Il `main` le prova apposta con indici sbagliati: 5, 500, 8 e 25.

```c
void imposta_riga(int mat[ROWS][COLS], const size_t r, const int val)
{
    if (r < ROWS) {
        for (size_t c = 0; c < COLS; c++) {
            mat[r][c] = val;
        }
    }
}

void imposta_colonna(int mat[ROWS][COLS], const size_t c, const int val)
{
    if (c < COLS) {
        for (size_t r = 0; r < ROWS; r++) {
            mat[r][c] = val;
        }
    }
}
```

Il controllo è solo `r < ROWS`: un `size_t` non è mai negativo, e scrivere anche `r >= 0` non aggiunge niente. Le due funzioni sono lo stesso ciclo con i ruoli scambiati: in una gira `c` e sta fermo `r`, nell'altra il contrario.

**`elem_div_riga` e `elem_div_mat`.** Una riga ha un **elemento divisivo** in posizione `j` se tutti gli elementi della riga sono divisibili per quello di posto `j`. Una matrice è **divisiva** se ogni riga ha almeno una posizione divisiva.

```c
bool elem_div_riga(const int pRiga[COLS], const size_t j)
{
    bool divisivo = (j < COLS && pRiga[j] != 0);
    for (size_t c = 0; c < COLS && divisivo; c++) {
        if (pRiga[c] % pRiga[j] != 0) {
            divisivo = false;
        }
    }
    return divisivo;
}

bool elem_div_mat(const int mat[ROWS][COLS])
{
    bool tutte = true;                      // per ogni riga...
    for (size_t r = 0; r < ROWS && tutte; r++) {
        bool esiste = false;                // ...esiste una posizione divisiva
        for (size_t j = 0; j < COLS && !esiste; j++) {
            if (elem_div_riga(mat[r], j)) {
                esiste = true;
            }
        }
        if (!esiste) {
            tutte = false;
        }
    }
    return tutte;
}
```

Qui ci sono tre quantificatori uno dentro l'altro: «**per ogni** riga **esiste** una posizione `j` per cui **per ogni** elemento della riga…». Il più interno è chiuso dentro `elem_div_riga`, che riceve la riga come array con `mat[r]`. Gli altri due sono le due sentinelle di `elem_div_mat`: quella esterna parte da `true`, quella interna da `false` ed è dichiarata dentro il ciclo esterno, così riparte da capo a ogni riga.

Il valore iniziale `pRiga[j] != 0` evita una divisione per zero: se l'elemento di posto `j` è 0, il resto `pRiga[c] % 0` farebbe terminare il programma con un errore. Il file 2025/26 non dice che cosa fare in quel caso; ho scelto di rispondere `false`.

Con queste sei funzioni il `main` del file stampa cinque volte `Ok.`. La matrice a righe alternate è quella attesa, e così quella con le righe e le colonne impostate. Non sono divisive né la matrice che alterna le righe `3 5 7 11 13 17 19 23` e `4 8 12 … 32`, né quella con tutte le righe uguali alla prima. Quella con tutte le righe `4 8 12 … 32` lo è.

::: prova La riga `{4, 8, 12, 16, 20, 24, 28, 32}` ha un elemento divisivo? In quale posizione? E la riga `{6, 4, 12, 8, 2, 10, 14, 16}`?
La prima sì, in posizione 0: tutti sono multipli di 4. La seconda sì, in posizione 4: tutti sono multipli di 2.
:::

> [!RICORDA]
> - Un «per ogni» su tutta la matrice: una sentinella sola nelle due condizioni.
> - «Per ogni riga esiste…»: due sentinelle, quella interna dichiarata dentro il ciclo esterno.
> - Indici `size_t`: basta controllare `r < ROWS`.

## Sudoku: Lab08-Es1 (slide 7)

Un sudoku risolto è una griglia 9 × 9 in cui ogni riga, ogni colonna e ognuno dei nove riquadri 3 × 3 contiene tutte le cifre da 1 a 9, ognuna una volta. Il testo dell'esercizio non ce l'ho; la versione che ho risolto: il programma legge 81 interi, riga per riga, e stampa `VALIDO` se la griglia rispetta le tre regole, `NON VALIDO` altrimenti.

I controlli sono 27, nove per tipo, e sono tutti lo stesso controllo: «questi nove valori sono le cifre da 1 a 9, senza ripetizioni». Conviene scriverlo una volta sola, su un array, e poi dargli da controllare una riga, una colonna o un riquadro.

```c
#include <stdio.h>
#include <stdbool.h>
#include <stddef.h>

#define N 9
#define LATO 3

// true se i 9 valori contengono ogni cifra da 1 a 9 una volta sola
bool nove_cifre_diverse(const int valori[N]) {
    bool vista[N + 1] = { false };          // vista[d]: la cifra d e' gia' comparsa
    bool valido = true;
    for (size_t i = 0; i < N && valido; i++) {
        int d = valori[i];
        if (d < 1 || d > N || vista[d]) {
            valido = false;
        } else {
            vista[d] = true;
        }
    }
    return valido;
}

bool righe_valide(const int g[N][N]) {
    bool valido = true;
    for (size_t r = 0; r < N && valido; r++) {
        valido = nove_cifre_diverse(g[r]);  // una riga e' un array
    }
    return valido;
}

bool colonne_valide(const int g[N][N]) {
    bool valido = true;
    for (size_t c = 0; c < N && valido; c++) {
        int colonna[N];
        for (size_t r = 0; r < N; r++) {
            colonna[r] = g[r][c];
        }
        valido = nove_cifre_diverse(colonna);
    }
    return valido;
}

bool riquadri_validi(const int g[N][N]) {
    bool valido = true;
    for (size_t q = 0; q < N && valido; q++) {
        size_t r0 = (q / LATO) * LATO;      // riga dell'angolo in alto a sinistra
        size_t c0 = (q % LATO) * LATO;      // colonna dello stesso angolo
        int riquadro[N];
        for (size_t i = 0; i < N; i++) {
            riquadro[i] = g[r0 + i / LATO][c0 + i % LATO];
        }
        valido = nove_cifre_diverse(riquadro);
    }
    return valido;
}

int main(void) {
    int g[N][N];
    bool letto = true;
    for (size_t r = 0; r < N && letto; r++) {
        for (size_t c = 0; c < N && letto; c++) {
            letto = (1 == scanf("%d", &g[r][c]));
        }
    }
    if (letto && righe_valide(g) && colonne_valide(g) && riquadri_validi(g)) {
        puts("VALIDO");
    } else {
        puts("NON VALIDO");
    }
    return 0;
}
```

Tre modi diversi di consegnare nove valori alla stessa funzione:

- una **riga** è già un array: `g[r]`;
- una **colonna** va copiata in un array d'appoggio, con `r` che gira e `c` fermo;
- un **riquadro** è una sotto-matrice 3 × 3. Si trova il suo angolo in alto a sinistra `(r0, c0)` e si visitano le nove caselle.

```grafico
titolo: I nove riquadri del sudoku, numerati con `q` da 0 a 8, e sotto ogni numero l'angolo in alto a sinistra `(r0, c0)`. La riga dell'angolo è `(q / 3) * 3`, la colonna `(q % 3) * 3`: la divisione intera dice in quale fascia orizzontale sta il riquadro, il resto in quale fascia verticale
x: 0 10
y: 0.2 9.4
assi: no
griglia: no
poligono: 0.8 6.2 3.6 6.2 3.6 9.0 0.8 9.0 | blu
testo: 2.2 7.95 | blu | "q = 0"
testo: 2.2 7.25 | grigio | "(0, 0)"
poligono: 3.6 6.2 6.4 6.2 6.4 9.0 3.6 9.0 | blu
testo: 5.0 7.95 | blu | "q = 1"
testo: 5.0 7.25 | grigio | "(0, 3)"
poligono: 6.4 6.2 9.2 6.2 9.2 9.0 6.4 9.0 | blu
testo: 7.8 7.95 | blu | "q = 2"
testo: 7.8 7.25 | grigio | "(0, 6)"
poligono: 0.8 3.4 3.6 3.4 3.6 6.2 0.8 6.2 | blu
testo: 2.2 5.15 | blu | "q = 3"
testo: 2.2 4.45 | grigio | "(3, 0)"
poligono: 3.6 3.4 6.4 3.4 6.4 6.2 3.6 6.2 | ambra | pieno
testo: 5.0 5.15 | ambra | "q = 4"
testo: 5.0 4.45 | ambra | "(3, 3)"
poligono: 6.4 3.4 9.2 3.4 9.2 6.2 6.4 6.2 | blu
testo: 7.8 5.15 | blu | "q = 5"
testo: 7.8 4.45 | grigio | "(3, 6)"
poligono: 0.8 0.6 3.6 0.6 3.6 3.4 0.8 3.4 | blu
testo: 2.2 2.35 | blu | "q = 6"
testo: 2.2 1.65 | grigio | "(6, 0)"
poligono: 3.6 0.6 6.4 0.6 6.4 3.4 3.6 3.4 | blu
testo: 5.0 2.35 | blu | "q = 7"
testo: 5.0 1.65 | grigio | "(6, 3)"
poligono: 6.4 0.6 9.2 0.6 9.2 3.4 6.4 3.4 | blu
testo: 7.8 2.35 | blu | "q = 8"
testo: 7.8 1.65 | grigio | "(6, 6)"
```

Dentro il riquadro la stessa coppia di operazioni trasforma il contatore `i`, da 0 a 8, nei due scostamenti: `i / 3` è la riga dentro il riquadro, `i % 3` la colonna. È la formula `i * COLS + j` della 09A letta al contrario.

L'array `vista` ha 10 caselle e non 9, per poter usare la cifra stessa come indice: `vista[d]` con `d` da 1 a 9; la casella 0 resta inutilizzata. Il controllo `d < 1 || d > N` viene **prima** di `vista[d]` nella stessa condizione: con una cifra fuori intervallo il cortocircuito evita di leggere fuori dall'array.

L'ho provato con quattro griglie: una soluzione corretta dà `VALIDO`; la stessa con due caselle scambiate in una riga dà `NON VALIDO`, perché le righe vanno ancora bene ma due colonne no; un quadrato in cui ogni riga è la precedente spostata di un posto ha righe e colonne giuste e riquadri sbagliati; una griglia con uno 0 viene rifiutata.

::: prova Per il riquadro `q = 5`, quali sono `r0` e `c0`? E quale casella della griglia viene letta con `i = 7`?
`r0 = (5 / 3) * 3 = 3` e `c0 = (5 % 3) * 3 = 6`. Con `i = 7`: riga `3 + 7 / 3 = 5`, colonna `6 + 7 % 3 = 7`, cioè `g[5][7]`.
:::

> [!RICORDA]
> - Lo stesso controllo su righe, colonne e riquadri: una funzione su un array di nove valori.
> - Sotto-matrice: angolo `(r0, c0)` più gli scostamenti `i` e `j`.
> - `q / 3` e `q % 3` trasformano un numero da 0 a 8 in una coppia riga-colonna.

## Righe e colonne pari: Lab08-Es2 (slide 8)

Il programma legge una matrice rettangolare e stampa tutte le coppie di indici `r c` per cui tutti i numeri della riga `r` **e** tutti quelli della colonna `c` sono pari e non negativi. L'ingresso: le dimensioni `rows` e `cols`, poi `rows * cols` interi. L'uscita: una coppia per riga. È il testo del 2025/26.

La proprietà chiesta è fatta di due «per ogni» indipendenti, uno sulla riga e uno sulla colonna. Scritti come due funzioni, il `main` diventa la lettura della frase.

```c
#include <stdio.h>
#include <stdbool.h>
#include <stddef.h>

void leggi_matrice(const size_t rows, const size_t cols, int mat[rows][cols]) {
    for (size_t r = 0; r < rows; r++) {
        for (size_t c = 0; c < cols; c++) {
            scanf("%d", &mat[r][c]);
        }
    }
}

bool pari_non_negativo(const int x) {
    return x >= 0 && x % 2 == 0;
}

// per ogni c in [0, cols): mat[r][c] e' pari e non negativo
bool riga_ok(const size_t rows, const size_t cols, int mat[rows][cols], const size_t r) {
    bool ok = true;
    for (size_t c = 0; c < cols && ok; c++) {
        ok = pari_non_negativo(mat[r][c]);
    }
    return ok;
}

// per ogni r in [0, rows): mat[r][c] e' pari e non negativo
bool colonna_ok(const size_t rows, const size_t cols, int mat[rows][cols], const size_t c) {
    bool ok = true;
    for (size_t r = 0; r < rows && ok; r++) {
        ok = pari_non_negativo(mat[r][c]);
    }
    return ok;
}

int main(void) {
    size_t rows, cols;
    scanf("%zu %zu", &rows, &cols);
    int mat[rows][cols];
    leggi_matrice(rows, cols, mat);

    for (size_t r = 0; r < rows; r++) {
        if (riga_ok(rows, cols, mat, r)) {
            for (size_t c = 0; c < cols; c++) {
                if (colonna_ok(rows, cols, mat, c)) {
                    printf("%zu %zu\n", r, c);
                }
            }
        }
    }
    return 0;
}
```

```grafico
titolo: Una matrice 3 × 4. La riga 0 ha solo numeri pari e non negativi, e così le colonne 1 e 3, in verde. Le coppie stampate sono gli incroci tra una riga buona e una colonna buona: `0 1` e `0 3`
x: 0 10
y: 0.3 5.9
assi: no
griglia: no
testo: 3.2 5.35 | grigio | "0"
testo: 4.8 5.35 | verde | "1"
testo: 6.4 5.35 | grigio | "2"
testo: 8.0 5.35 | verde | "3"
testo: 1.7 4.45 | verde | "0"
testo: 1.7 3.55 | grigio | "1"
testo: 1.7 2.65 | grigio | "2"
poligono: 2.4 4.0 8.8 4.0 8.8 4.9 2.4 4.9 | verde | pieno
poligono: 4.0 2.2 5.6 2.2 5.6 4.9 4.0 4.9 | verde | pieno
poligono: 7.2 2.2 8.8 2.2 8.8 4.9 7.2 4.9 | verde | pieno
poligono: 2.4 2.2 8.8 2.2 8.8 4.9 2.4 4.9 | grigio
segmento: 2.4 3.1 8.8 3.1 | grigio
segmento: 2.4 4.0 8.8 4.0 | grigio
segmento: 4.0 2.2 4.0 4.9 | grigio
segmento: 5.6 2.2 5.6 4.9 | grigio
segmento: 7.2 2.2 7.2 4.9 | grigio
testo: 3.2 4.45 | verde | "2"
testo: 4.8 4.45 | verde | "4"
testo: 6.4 4.45 | verde | "0"
testo: 8.0 4.45 | verde | "6"
testo: 3.2 3.55 | grigio | "1"
testo: 4.8 3.55 | verde | "8"
testo: 6.4 3.55 | grigio | "3"
testo: 8.0 3.55 | verde | "2"
testo: 3.2 2.65 | grigio | "4"
testo: 4.8 2.65 | verde | "0"
testo: 6.4 2.65 | grigio | "5"
testo: 8.0 2.65 | verde | "8"
testo: 5.6 1.3 | grigio | "stampa: 0 1 e 0 3"
```

Con l'ingresso della figura, `3 4` seguito da `2 4 0 6`, `1 8 3 2`, `4 0 5 8`, il programma stampa `0 1` e `0 3`. Con `2 2` e la matrice `1 2`, `3 4` non stampa niente.

Due dettagli:

- lo 0 è pari e non negativo: conta come buono;
- in C il resto di un numero negativo dispari è negativo, `-3 % 2` vale −1. Il test `x % 2 == 0` per «pari» funziona con qualunque segno; quello sbagliato sarebbe `x % 2 == 1` per «dispari».

Questa versione ricontrolla ogni colonna per ogni riga buona. Va bene per le dimensioni di un esercizio. Per non ripetere i controlli, si calcola una volta un array `bool colonnaBuona[cols]` e poi lo si consulta.

::: prova Una matrice ha 2 righe buone e 3 colonne buone. Quante coppie stampa il programma?
Sei: ogni riga buona con ogni colonna buona.
:::

> [!RICORDA]
> - Due proprietà indipendenti: due funzioni, ognuna con la sua sentinella.
> - `x % 2 == 0` riconosce i pari con qualunque segno.

## Iris: statistiche riga per riga (slide 9)

Il file `iris.c` contiene le lunghezze dei petali di tre specie di iris, dai dati di Fisher del 1936: una riga della matrice per specie, un elemento per fiore misurato. Le specie non hanno lo stesso numero di campioni, quindi la matrice ha 40 colonne di capacità, e un secondo array, `rags`, dice quanti elementi di ogni riga sono in uso. È il modello dimensione-capacità del [Lab07](Lab07_operazioni_su_array.html), con una dimensione per riga.

Le funzioni da scrivere sono tre: la media di una riga, il minimo e il massimo di una riga restituiti con due puntatori, e un filtro sul posto che tiene solo i valori strettamente compresi tra il minimo e il massimo, aggiornando `rags[r]`.

```c
// calcola e ritorna la media dei valori alla riga r della matrice
float media_riga(const float mat[ROWS][COLS],
                 const size_t rags[ROWS],
                 const size_t r)
{
    float somma = 0;
    for (size_t c = 0; c < rags[r]; c++) {
        somma += mat[r][c];
    }
    float media = 0;
    if (rags[r] > 0) {
        media = somma / (float)rags[r];
    }
    return media;
}

// trova il minimo ed il massimo dei valori alla riga r
// della matrice. I valori trovati sono scritti in *pMin e *pMax
void minmax_riga(const float mat[ROWS][COLS],
                 const size_t rags[ROWS],
                 const size_t r, float *pMin, float* pMax)
{
    *pMin = mat[r][0];
    *pMax = mat[r][0];
    for (size_t c = 1; c < rags[r]; c++) {
        if (mat[r][c] < *pMin) {
            *pMin = mat[r][c];
        }
        if (mat[r][c] > *pMax) {
            *pMax = mat[r][c];
        }
    }
}

// filtra la riga r mantenendo solo gli elementi strettamente
// maggiori di min e minori di max, e aggiorna rags[r]
void filtra_riga_minmax(float mat[ROWS][COLS],
                        size_t rags[ROWS],
                        const size_t r,
                        float min, float max)
{
    size_t scritti = 0;
    for (size_t c = 0; c < rags[r]; c++) {
        if (mat[r][c] > min && mat[r][c] < max) {
            mat[r][scritti] = mat[r][c];
            scritti++;
        }
    }
    rags[r] = scritti;
}
```

Tre cose da guardare:

- i cicli vanno fino a `rags[r]`, non fino a `COLS`: le caselle oltre la dimensione della riga non contengono misure;
- `media_riga` controlla la divisione per zero: dopo il filtro una riga potrebbe restare vuota;
- `filtra_riga_minmax` è la riduzione sul posto del Lab07: un indice legge, l'altro scrive, e alla fine la dimensione diventa il numero di elementi scritti.

Con i dati del file 2025/26 (23, 18 e 31 campioni) il programma stampa:

```text
Specie            Campioni Media  Estremi
Iris Setosa          23    1.43   (min: 1.00 max: 1.70)
Iris Versicolor      18    4.26   (min: 3.30 max: 4.90)
Iris Virginica       31    5.62   (min: 4.50 max: 6.90)

Dopo eliminazione valori estremi:
Specie            Campioni Media
Iris Setosa          19    1.41
Iris Versicolor      16    4.28
Iris Virginica       29    5.61
```

L'uscita attesa della slide 9 di quest'anno ha gli stessi minimi e massimi e la stessa riga per Iris Versicolor, ma per le altre due specie dà numeri diversi: 15 campioni con media 1,40 per la Setosa e 25 con media 5,68 per la Virginica dopo il filtro. Il file di quest'anno ha quindi dati in parte diversi: i numeri da ottenere sono quelli della slide, il codice è lo stesso.

Il filtro toglie **tutti** i valori uguali al minimo o al massimo, non uno solo: nella Setosa il valore 1,7 compare tre volte, e spariscono tutte e tre le misure.

::: prova Perché in `minmax_riga` il ciclo può partire da `c = 1`? Che cosa succede se la riga è vuota?
Perché minimo e massimo partono già dal valore di `mat[r][0]`. Con la riga vuota quel valore non è una misura: la funzione dà per scontato che la riga abbia almeno un elemento, ed è una precondizione da scrivere nel commento.
:::

> [!RICORDA]
> - Una riga con meno elementi della capacità: i cicli arrivano fino alla sua dimensione.
> - Due risultati da una funzione: due parametri puntatore.
> - Filtro sul posto: un indice legge, uno scrive, poi si aggiorna la dimensione.

## Ricerca di sottomatrice: Lab08-Es3 (slide 10)

Il programma riceve due matrici e dice se la seconda è una **sottomatrice** della prima, cioè se compare da qualche parte dentro la prima come blocco rettangolare di caselle vicine. Il testo non ce l'ho; nella mia versione l'ingresso sono le dimensioni e i dati della prima matrice, poi dimensioni e dati della seconda, e l'uscita è `SI` oppure `NO`.

La frase da tradurre: «**esiste** una posizione `(r0, c0)` in cui, **per ogni** casella `(i, j)` della seconda matrice, l'elemento `a[r0 + i][c0 + j]` è uguale a `b[i][j]`». Un «esiste» fuori e un «per ogni» dentro: quattro cicli in tutto, due per quantificatore.

```c
#include <stdio.h>
#include <stdbool.h>
#include <stddef.h>

void leggi_matrice(const size_t rows, const size_t cols, int mat[rows][cols]) {
    for (size_t r = 0; r < rows; r++) {
        for (size_t c = 0; c < cols; c++) {
            scanf("%d", &mat[r][c]);
        }
    }
}

// true se b coincide con il blocco di a che ha l'angolo in alto a sinistra in (r0, c0).
// Precondizione: il blocco sta dentro a.
bool blocco_uguale(const size_t ra, const size_t ca, int a[ra][ca],
                   const size_t rb, const size_t cb, int b[rb][cb],
                   const size_t r0, const size_t c0) {
    bool uguale = true;
    for (size_t i = 0; i < rb && uguale; i++) {
        for (size_t j = 0; j < cb && uguale; j++) {
            if (a[r0 + i][c0 + j] != b[i][j]) {
                uguale = false;
            }
        }
    }
    return uguale;
}

// esiste una posizione (r0, c0) in cui b compare dentro a
bool sottomatrice(const size_t ra, const size_t ca, int a[ra][ca],
                  const size_t rb, const size_t cb, int b[rb][cb]) {
    bool trovata = false;
    if (rb <= ra && cb <= ca) {
        for (size_t r0 = 0; r0 + rb <= ra && !trovata; r0++) {
            for (size_t c0 = 0; c0 + cb <= ca && !trovata; c0++) {
                trovata = blocco_uguale(ra, ca, a, rb, cb, b, r0, c0);
            }
        }
    }
    return trovata;
}

int main(void) {
    size_t ra, ca;
    scanf("%zu %zu", &ra, &ca);
    int a[ra][ca];
    leggi_matrice(ra, ca, a);
    size_t rb, cb;
    scanf("%zu %zu", &rb, &cb);
    int b[rb][cb];
    leggi_matrice(rb, cb, b);

    puts(sottomatrice(ra, ca, a, rb, cb, b) ? "SI" : "NO");
    return 0;
}
```

```grafico
titolo: La matrice `b`, 2 × 2, cercata dentro `a`, 3 × 4. Il blocco in ambra è quello con l'angolo in `(1, 1)`: lì i quattro elementi coincidono. Le posizioni da provare sono solo quelle in cui il blocco sta tutto dentro: `r0` in `[0, 2)` e `c0` in `[0, 3)`, sei in tutto
x: 0 10
y: 0.3 5.6
assi: no
griglia: no
testo: 2.9 5.15 | grigio | "a"
poligono: 0.5 1.4 5.3 1.4 5.3 4.7 0.5 4.7 | blu
segmento: 0.5 2.5 5.3 2.5 | blu
segmento: 0.5 3.6 5.3 3.6 | blu
segmento: 1.7 1.4 1.7 4.7 | blu
segmento: 2.9 1.4 2.9 4.7 | blu
segmento: 4.1 1.4 4.1 4.7 | blu
poligono: 1.7 1.4 4.1 1.4 4.1 3.6 1.7 3.6 | ambra | pieno
testo: 1.1 4.15 | blu | "1"
testo: 2.3 4.15 | blu | "2"
testo: 3.5 4.15 | blu | "3"
testo: 4.7 4.15 | blu | "4"
testo: 1.1 3.05 | blu | "5"
testo: 2.3 3.05 | ambra | "6"
testo: 3.5 3.05 | ambra | "7"
testo: 4.7 3.05 | blu | "8"
testo: 1.1 1.95 | blu | "9"
testo: 2.3 1.95 | ambra | "10"
testo: 3.5 1.95 | ambra | "11"
testo: 4.7 1.95 | blu | "12"
testo: 8.0 5.15 | grigio | "b"
poligono: 6.8 2.5 9.2 2.5 9.2 4.7 6.8 4.7 | ambra | pieno
segmento: 6.8 3.6 9.2 3.6 | ambra
segmento: 8.0 2.5 8.0 4.7 | ambra
testo: 7.4 4.15 | ambra | "6"
testo: 8.6 4.15 | ambra | "7"
testo: 7.4 3.05 | ambra | "10"
testo: 8.6 3.05 | ambra | "11"
testo: 5 0.75 | grigio | "trovata con r0 = 1, c0 = 1"
```

Il punto delicato sono i limiti dei due cicli esterni. Il blocco con l'angolo in `(r0, c0)` occupa le righe da `r0` a `r0 + rb` escluso: sta dentro `a` solo se `r0 + rb <= ra`. Lo stesso per le colonne. La condizione è scritta come somma, `r0 + rb <= ra`, e non come `r0 <= ra - rb`: con `size_t`, se `rb` fosse più grande di `ra`, la sottrazione darebbe un numero enorme.

> [!TRAPPOLA] Il blocco che esce dal bordo
> Con `a` di 2 righe e 3 colonne, `1 2 3` e `4 5 6`, e `b` uguale a `3 4` sopra `6 7`, la risposta è `NO`. Senza il controllo sulle colonne il programma proverebbe anche `c0 = 2`, e leggerebbe `a[0][3]`. Quell'elemento non esiste, ma in memoria, dopo la fine della riga 0, c'è l'inizio della riga 1: il programma troverebbe proprio un 4, e crederebbe di aver trovato mezza sottomatrice. Nessun errore dal compilatore, nessun crash: solo una risposta che dipende da come è disposta la memoria.

L'ho provato con sei coppie di matrici: il blocco della figura (`SI`), lo stesso con l'ultimo elemento cambiato (`NO`), una `b` con più righe di `a` (`NO`), una riga sola `11 12` nell'angolo in basso a destra (`SI`), due matrici identiche (`SI`) e il caso della trappola (`NO`).

::: prova Con `a` di 4 righe e 6 colonne e `b` di 2 righe e 3 colonne, quante posizioni `(r0, c0)` vengono provate al massimo?
Dodici: `r0` può valere 0, 1 o 2, e `c0` può valere 0, 1, 2 o 3.
:::

> [!RICORDA]
> - «Esiste una posizione per cui per ogni casella…»: sentinella esterna `false`, interna `true`.
> - Il blocco deve stare dentro: `r0 + rb <= ra` e `c0 + cb <= ca`.
> - Fuori dal bordo di una riga non c'è un errore: c'è la riga dopo.

## Cambio treni: Lab08-Es4 (slide 11)

Una matrice quadrata descrive i collegamenti ferroviari tra `n` città: la città `i` è collegata alla città `j` se `mat[i][j] == 1`. Per ogni coppia di città chiesta, il programma dice se si va dall'una all'altra con un treno diretto, con un cambio, oppure no.

Le risposte, dal testo 2025/26: `DIRETTO` se c'è il collegamento; `1 CAMBIO` se non c'è, ma esiste una città intermedia collegata a tutte e due; `NO` altrimenti. L'esempio delle slide: la città 0 raggiunge la 1 con un treno diretto; la 2 raggiunge la 4 con un cambio; la 0 non raggiunge la 3 in nessuno dei due modi.

```grafico
titolo: Cinque città e i loro collegamenti, come nell'esempio delle slide. Da 0 a 1 c'è un treno diretto. Da 2 a 4 no, ma tutte e due sono collegate alla città 1: un cambio. Da 0 a 3 non basta un cambio: l'unica vicina di 3 è la 4, che non è collegata a 0
x: 0 10
y: 0.4 6.2
assi: no
griglia: no
segmento: 1.6 4.8 4.6 4.8 | grigio
segmento: 1.6 4.8 3.0 2.2 | grigio
segmento: 4.6 4.8 3.0 2.2 | grigio
segmento: 4.6 4.8 7.4 3.4 | grigio
segmento: 7.4 3.4 8.6 1.4 | grigio
punto: 1.6 4.8 | blu
punto: 4.6 4.8 | ambra
punto: 3.0 2.2 | blu
punto: 7.4 3.4 | blu
punto: 8.6 1.4 | blu
testo: 1.6 5.45 | blu | "città 0"
testo: 4.6 5.45 | ambra | "città 1"
testo: 3.0 1.55 | blu | "città 2"
testo: 7.9 4.05 | blu | "città 4"
testo: 8.3 0.8 | blu | "città 3"
```

La matrice della figura, con la città di partenza sulle righe:

| | 0 | 1 | 2 | 3 | 4 |
|---|---|---|---|---|---|
| **0** | 0 | 1 | 1 | 0 | 0 |
| **1** | 1 | 0 | 1 | 0 | 1 |
| **2** | 1 | 1 | 0 | 0 | 0 |
| **3** | 0 | 0 | 0 | 0 | 1 |
| **4** | 0 | 1 | 0 | 1 | 0 |

È **simmetrica**: se da `i` si va a `j`, si va anche da `j` a `i`, e `mat[i][j]` è uguale a `mat[j][i]`.

«Con un cambio» è un «esiste»: esiste una città `middle` con `mat[from][middle] == 1` e `mat[middle][to] == 1`. Si scorre la riga di `from` e, insieme, la colonna di `to`.

```c
#include <stdio.h>
#include <stdbool.h>
#include <stddef.h>

void leggi_matrice(const size_t n, int mat[n][n]) {
    for (size_t r = 0; r < n; r++) {
        for (size_t c = 0; c < n; c++) {
            scanf("%d", &mat[r][c]);
        }
    }
}

// esiste una citta' middle collegata sia a from sia a to
bool un_cambio(const size_t n, int mat[n][n], const size_t from, const size_t to) {
    bool esiste = false;
    for (size_t middle = 0; middle < n && !esiste; middle++) {
        if (mat[from][middle] == 1 && mat[middle][to] == 1) {
            esiste = true;
        }
    }
    return esiste;
}

int main(void) {
    size_t n;
    scanf("%zu", &n);
    int mat[n][n];
    leggi_matrice(n, mat);

    size_t q;
    scanf("%zu", &q);
    for (size_t i = 0; i < q; i++) {
        size_t from, to;
        scanf("%zu %zu", &from, &to);
        if (from >= n || to >= n) {
            puts("NO");
        } else if (mat[from][to] == 1) {
            puts("DIRETTO");
        } else if (un_cambio(n, mat, from, to)) {
            puts("1 CAMBIO");
        } else {
            puts("NO");
        }
    }
    return 0;
}
```

Il formato d'ingresso che ho usato: `n`, poi le `n * n` caselle della matrice, poi il numero `q` di richieste e le `q` coppie `from to`. Con la matrice qui sopra e le richieste `0 1`, `2 4`, `0 3` e `3 1` il programma stampa `DIRETTO`, `1 CAMBIO`, `NO` e `1 CAMBIO`: da 3 a 1 si cambia a 4.

L'ordine dei tre rami conta: prima il collegamento diretto, e solo se manca si cerca il cambio. Da 0 a 2 c'è il treno diretto, ma anche il percorso con cambio a 1: la risposta giusta è `DIRETTO`.

::: prova Con la stessa matrice, che cosa risponde il programma alle richieste `1 3` e `2 3`?
`1 3`: non c'è il diretto, ma 1 e 3 sono tutte e due collegate a 4, quindi `1 CAMBIO`. `2 3`: le vicine di 2 sono 0 e 1, e nessuna delle due è collegata a 3, quindi `NO`. Servirebbero due cambi.
:::

> [!RICORDA]
> - `mat[i][j] == 1`: da `i` si arriva a `j`. La riga `i` elenca le città raggiungibili da `i`.
> - Un cambio: esiste `middle` con `mat[from][middle]` e `mat[middle][to]` uguali a 1.
> - Prima il caso diretto, poi quello con il cambio.

## I simboli di questa lezione

| Simbolo | Si legge | Vuol dire | Esempio |
|---|---|---|---|
| `ROWS × COLS` | «righe per colonne» | la dimensione di una matrice | 4 × 5 |
| `mat[i][j]` | «mat di i, j» | l'elemento della riga `i` e della colonna `j` | `mat[2][3]` |
| `mat[i]` | «mat di i» | l'array della riga `i` | `somma_array(cols, mat[i])` |
| `(r0, c0)` | «erre zero, ci zero» | l'angolo in alto a sinistra di una sotto-matrice | `a[r0 + i][c0 + j]` |
| `q / 3`, `q % 3` | «q diviso 3», «q modulo 3» | la fascia orizzontale e quella verticale del riquadro `q` | per `q = 5`: 1 e 2 |
| `rags[r]` | «rags di erre» | quanti elementi della riga `r` sono in uso | 23, 18, 31 |

## Verso l'esame

All'esame il primo esercizio al PC è una funzione **iterativa** `e1`, e spesso lavora su una matrice: negli appelli che ho, la domanda tipica è una proprietà con due quantificatori, come «esiste una riga in cui tutti gli elementi…». Le regole: una sola `return`, niente `break`, sentinelle nelle condizioni dei cicli, `-Wall -Werror`. Di questo laboratorio servono:

1. **il prototipo** con le dimensioni prima della matrice;
2. **due sentinelle** per due quantificatori, con quella interna dichiarata dentro il ciclo esterno;
3. **righe e colonne**: saper scambiare i ruoli dei due indici;
4. **le sotto-matrici**, con il controllo che il blocco stia dentro;
5. **i casi limite**: zero righe, zero colonne, indici non validi.

### Una domanda sul modello, letta insieme

La domanda vera degli appelli su questo schema, «esiste una riga non decrescente», è svolta nella [09A](09A_matrici.html). Questa ha la stessa forma, sulle colonne, e con un conteggio al posto dell'«esiste».

«Scrivere una funzione `e1` che riceve una matrice di interi (`rows`, `cols`, `m`) e ritorna il numero di colonne i cui elementi sono tutti pari e non negativi. Se la matrice non ha righe, ogni colonna va contata.»

**In pratica chiede**: per ogni colonna, un «per ogni» sui suoi elementi; e un contatore delle colonne che lo superano.

**Soluzione.**

1. Il ciclo esterno gira sulle **colonne**: `c` fuori, `r` dentro.
2. Per ogni colonna una sentinella `tutti`, che parte da `true` ed è dichiarata dentro il ciclo esterno.
3. Il ciclo interno si ferma al primo elemento che non va bene.
4. Dopo il ciclo interno, se la sentinella è ancora `true`, il contatore aumenta.
5. Con zero righe il ciclo interno non parte e la sentinella resta `true`: ogni colonna viene contata, come chiede il testo.

```c
#include <stddef.h>
#include <stdbool.h>

size_t e1(const size_t rows, const size_t cols, int m[rows][cols]) {
    size_t quante = 0;
    for (size_t c = 0; c < cols; c++) {
        bool tutti = true;      // ipotesi: tutta la colonna c e' pari e non negativa
        for (size_t r = 0; r < rows && tutti; r++) {
            if (m[r][c] < 0 || m[r][c] % 2 != 0) {
                tutti = false;
            }
        }
        if (tutti) {
            quante++;
        }
    }
    return quante;
}
```

Provata: sulla matrice 3 × 4 della figura di «Righe e colonne pari» dà 2; su una matrice 2 × 2 di numeri dispari dà 0.

> [!METODO] Una proprietà su righe o colonne
> 1. Riscrivi la richiesta con «per ogni» ed «esiste», e decidi chi sta fuori e chi dentro.
> 2. Il quantificatore esterno decide il ciclo esterno: righe o colonne.
> 3. Una sentinella per quantificatore: `true` per «per ogni», `false` per «esiste».
> 4. La sentinella interna si dichiara dentro il ciclo esterno.
> 5. Ogni sentinella entra nella condizione del suo ciclo.
> 6. Prova a mano con zero righe e con zero colonne.

### Errori da evitare

- Mettere le dimensioni dopo la matrice nel prototipo: `rows` e `cols` non sono ancora dichiarate.
- Dichiarare la sentinella interna fuori dal ciclo esterno: dopo la prima riga non riparte più.
- Scambiare gli indici quando si scorre una colonna: `m[c][r]` al posto di `m[r][c]`.
- Passare una riga con la lunghezza sbagliata: `rows` al posto di `cols`.
- Lasciare che una sotto-matrice esca dal bordo destro: si legge l'inizio della riga dopo.
- Inizializzare con `{ … }` una matrice a dimensioni variabili: non si compila.

## Quiz

```quiz
D: Quanti elementi ha la matrice `int mat[4][5];`?
N: 20
= Quattro righe di cinque elementi ciascuna.

D: Quale prototipo va bene per una funzione che riceve una matrice con le dimensioni decise durante l'esecuzione?
+ `void fn(const size_t rows, const size_t cols, int m[rows][cols]);`
- `void fn(int m[rows][cols], const size_t rows, const size_t cols);`
- `void fn(int m[][], const size_t rows, const size_t cols);`
- `void fn(const size_t rows, const size_t cols, int m);`
- `void fn(const size_t rows, const size_t cols, int* m[]);`
= Le dimensioni devono essere dichiarate prima del parametro che le usa. La più insidiosa è `void fn(int m[rows][cols], const size_t rows, const size_t cols);`: ha gli stessi parametri, ma quando il compilatore legge `m[rows][cols]` i nomi `rows` e `cols` non esistono ancora.

D: `int mat[3][4];` e una funzione `int somma_array(const size_t aLen, const int a[]);`. Quale chiamata somma la riga 1?
+ `somma_array(4, mat[1])`
- `somma_array(3, mat[1])`
- `somma_array(4, mat[1][0])`
- `somma_array(4, mat)`
- `somma_array(12, mat[1])`
= `mat[1]` è l'array della riga 1, che ha 4 elementi. La più insidiosa è `somma_array(3, mat[1])`: passa il numero di righe al posto della lunghezza della riga, e somma solo i primi tre elementi.

D: Nel controllo del sudoku, per il riquadro `q = 7`, quanto vale `r0 = (q / 3) * 3`?
N: 6
= `7 / 3` vale 2 nella divisione intera, e `2 * 3` fa 6: il riquadro sta nella fascia più in basso.

D: Nella funzione `elem_div_mat`, «per ogni riga esiste una posizione divisiva», dove va dichiarata la sentinella dell'«esiste» e con quale valore?
+ dentro il ciclo sulle righe, con valore `false`
- prima del ciclo sulle righe, con valore `false`
- dentro il ciclo sulle righe, con valore `true`
- prima del ciclo sulle righe, con valore `true`
- non serve: basta la sentinella del «per ogni»
= Un «esiste» parte da `false`, e deve ripartire da capo a ogni riga. La più insidiosa è «prima del ciclo sulle righe, con valore `false`»: dopo la prima riga che ha una posizione divisiva resterebbe `true` per tutte le righe successive.

D: Si cerca una matrice `b` di 2 righe e 2 colonne dentro una matrice `a` di 3 righe e 5 colonne. Quante posizioni `(r0, c0)` vanno provate al massimo?
N: 8
= `r0` può valere 0 o 1, `c0` può valere 0, 1, 2 o 3: due per quattro.

D: Nella ricerca di una sottomatrice, che cosa succede se il ciclo su `c0` arriva fino a `ca` escluso, senza controllare che il blocco stia dentro?
+ il programma legge elementi oltre la fine della riga, che in memoria sono l'inizio della riga dopo, e può rispondere `SI` a torto
- il compilatore segnala un errore con `-Wall -Werror`
- il programma termina sempre con un errore durante l'esecuzione
- non succede niente: gli indici oltre il bordo valgono 0
- il programma risponde sempre `NO`
= La matrice è memorizzata per righe, senza spazi tra una riga e l'altra. La più insidiosa è «il programma termina sempre con un errore durante l'esecuzione»: finché si resta dentro la memoria della matrice non c'è nessun errore, ed è per questo che lo sbaglio non si vede.

D: Nell'esercizio dei treni, da 0 a 2 c'è un collegamento diretto, e anche un percorso con cambio a 1. Che cosa deve stampare il programma?
+ `DIRETTO`
- `1 CAMBIO`
- tutte e due le righe, `DIRETTO` e `1 CAMBIO`
- `NO`
- dipende dall'ordine in cui sono scritte le città nella matrice
= `1 CAMBIO` vale solo quando il collegamento diretto non c'è: per questo il ramo del diretto viene controllato per primo. La più insidiosa è `1 CAMBIO`: il percorso con il cambio esiste davvero, ma il testo lo vuole solo come seconda scelta.
```

## Esercizi

::: esercizio base Riscaldamento: la riga con la somma più grande
Scrivi `size_t riga_massima(const size_t rows, const size_t cols, int mat[rows][cols])` che restituisce l'indice della riga con la somma più grande, usando `somma_array` sulle righe. Se più righe hanno la stessa somma, la prima. Precondizione: almeno una riga.
::: soluzione
Ricerca del massimo con la posizione, dove il «valore» di una riga è la sua somma.
```c
size_t riga_massima(const size_t rows, const size_t cols, int mat[rows][cols]) {
    size_t migliore = 0;
    int sommaMigliore = somma_array(cols, mat[0]);
    for (size_t r = 1; r < rows; r++) {
        int somma = somma_array(cols, mat[r]);
        if (somma > sommaMigliore) {
            sommaMigliore = somma;
            migliore = r;
        }
    }
    return migliore;
}
```
Il confronto è con `>` stretto: a parità di somma resta la prima riga trovata. Provata sulla matrice `{1, 2, 3}`, `{9, 0, 1}`, `{4, 4, 2}`: le somme sono 6, 10 e 10, risultato 1.
:::

::: esercizio base Riscaldamento: matrice simmetrica
Scrivi `bool simmetrica(const size_t n, int mat[n][n])` che dice se una matrice quadrata è simmetrica, cioè se `mat[i][j] == mat[j][i]` per ogni coppia di indici. Basta guardare metà matrice: quale?
::: soluzione
Basta la parte sopra la diagonale, `j > i`: ogni coppia di caselle specchiate viene confrontata una volta sola.
```c
bool simmetrica(const size_t n, int mat[n][n]) {
    bool sim = true;
    for (size_t i = 0; i < n && sim; i++) {
        for (size_t j = i + 1; j < n && sim; j++) {
            if (mat[i][j] != mat[j][i]) {
                sim = false;
            }
        }
    }
    return sim;
}
```
Provata: `true` per la matrice dei treni, `false` cambiando una sola casella fuori dalla diagonale.
:::

::: esercizio medio La colonna con la somma più grande
Scrivi `size_t colonna_massima(const size_t rows, const size_t cols, int mat[rows][cols])`, come `riga_massima` ma sulle colonne. Qui `somma_array` non si può usare direttamente: perché?
::: soluzione
Perché una colonna non è un array: i suoi elementi non sono vicini in memoria. La somma si fa con un ciclo su `r`.
```c
size_t colonna_massima(const size_t rows, const size_t cols, int mat[rows][cols]) {
    size_t migliore = 0;
    int sommaMigliore = 0;
    for (size_t c = 0; c < cols; c++) {
        int somma = 0;
        for (size_t r = 0; r < rows; r++) {
            somma += mat[r][c];
        }
        if (c == 0 || somma > sommaMigliore) {
            sommaMigliore = somma;
            migliore = c;
        }
    }
    return migliore;
}
```
Il test `c == 0` fa partire il massimo dalla prima colonna senza dover scrivere due volte il ciclo sulla colonna. Provata sulla stessa matrice dell'esercizio prima: le somme delle colonne sono 14, 6 e 6, risultato 0.
:::

::: esercizio medio Il tris
Dal laboratorio 2025/26: il programma legge una griglia 3 × 3 di caratteri `X`, `O` e `-` e stampa `X` se vince il giocatore X, `O` se vince O, `-` se non vince nessuno. Vince chi occupa una riga, una colonna o una delle due diagonali. Al massimo un giocatore vince. Suggerimento del testo: leggere con `scanf(" %c", …)`, con lo spazio prima di `%c`.
::: soluzione
Le otto linee del tris si descrivono tutte con una casella di partenza e una direzione: una sola funzione le controlla tutte.
```c
#include <stdio.h>
#include <stdbool.h>
#include <stddef.h>

#define LATO 3

// true se il giocatore occupa tutta la linea che parte da (r0, c0)
// e avanza di (dr, dc) a ogni passo
bool linea(char g[LATO][LATO], const char giocatore,
           const size_t r0, const size_t c0, const int dr, const int dc) {
    bool tutta = true;
    for (int k = 0; k < LATO && tutta; k++) {
        if (g[(int)r0 + k * dr][(int)c0 + k * dc] != giocatore) {
            tutta = false;
        }
    }
    return tutta;
}

bool vince(char g[LATO][LATO], const char giocatore) {
    bool vinto = linea(g, giocatore, 0, 0, 1, 1)              // diagonale principale
              || linea(g, giocatore, 0, LATO - 1, 1, -1);     // l'altra diagonale
    for (size_t i = 0; i < LATO && !vinto; i++) {
        vinto = linea(g, giocatore, i, 0, 0, 1)               // riga i
             || linea(g, giocatore, 0, i, 1, 0);              // colonna i
    }
    return vinto;
}

int main(void) {
    char g[LATO][LATO];
    for (size_t r = 0; r < LATO; r++) {
        for (size_t c = 0; c < LATO; c++) {
            scanf(" %c", &g[r][c]);
        }
    }
    char esito = '-';
    if (vince(g, 'X')) {
        esito = 'X';
    } else if (vince(g, 'O')) {
        esito = 'O';
    }
    printf("%c\n", esito);
    return 0;
}
```
Lo spazio in `" %c"` fa saltare spazi e a capo prima di leggere il carattere; senza, `%c` leggerebbe anche quelli. Provato: la diagonale principale di X dà `X`, la riga centrale di O dà `O`, una griglia piena senza linee dà `-`, l'altra diagonale di O dà `O`, la prima colonna di O dà `O`.
:::

::: esercizio esame Esiste una colonna crescente
«Scrivere una funzione `e1` che riceve una matrice di interi (`rows`, `cols`, `m`) e ritorna `true` se esiste una colonna i cui elementi sono in ordine strettamente crescente dall'alto verso il basso. Una colonna con meno di due elementi è crescente.» Regole d'esame: una sola `return`, niente `break`.
::: soluzione
«Esiste una colonna per cui per ogni coppia di elementi vicini…». Le coppie sono `(m[r-1][c], m[r][c])` con `r` da 1.
```c
bool colonna_crescente(const size_t rows, const size_t cols, int m[rows][cols]) {
    bool esiste = false;
    for (size_t c = 0; c < cols && !esiste; c++) {
        bool crescente = true;
        for (size_t r = 1; r < rows && crescente; r++) {
            if (m[r - 1][c] >= m[r][c]) {
                crescente = false;
            }
        }
        if (crescente) {
            esiste = true;
        }
    }
    return esiste;
}
```
Qui si chiama `colonna_crescente` per non confonderla con la `e1` della sezione «Verso l'esame». Con zero colonne dà `false`: non c'è nessuna colonna. Con una riga sola e almeno una colonna dà `true`. Provata sulla matrice `{1, 2, 3}`, `{9, 0, 1}`, `{4, 4, 2}`: nessuna colonna è crescente, `false`; sulla matrice `{1, 5}`, `{2, 4}`, `{3, 3}`: la colonna 0 lo è, `true`.
:::

::: esercizio difficile Quante volte compare
Modifica la ricerca di sottomatrice: scrivi `size_t conta_blocchi(…)` con gli stessi parametri di `sottomatrice`, che restituisce in quante posizioni `b` compare dentro `a`, contando anche le posizioni che si sovrappongono.
::: soluzione
L'«esiste» diventa un conteggio: sparisce la sentinella esterna, e i due cicli esterni girano fino in fondo.
```c
size_t conta_blocchi(const size_t ra, const size_t ca, int a[ra][ca],
                     const size_t rb, const size_t cb, int b[rb][cb]) {
    size_t quante = 0;
    if (rb <= ra && cb <= ca) {
        for (size_t r0 = 0; r0 + rb <= ra; r0++) {
            for (size_t c0 = 0; c0 + cb <= ca; c0++) {
                if (blocco_uguale(ra, ca, a, rb, cb, b, r0, c0)) {
                    quante++;
                }
            }
        }
    }
    return quante;
}
```
Provata: in una matrice 3 × 3 di soli zeri, un blocco 2 × 2 di zeri compare 4 volte; il blocco della figura compare 1 volta nella sua matrice.
:::

## Domande di ripasso

::: domanda Che differenza c'è tra una matrice con dimensione nota in compilazione e una con dimensione nota in esecuzione?
Nella prima le dimensioni sono costanti, e la funzione riceve solo la matrice. Nella seconda sono variabili: la funzione le riceve come parametri, prima della matrice, e la matrice non si può inizializzare con le graffe.
:::

::: domanda Perché una riga si può passare a una funzione su array e una colonna no?
Perché la matrice è memorizzata per righe: gli elementi di una riga sono uno dopo l'altro in memoria, quelli di una colonna distano `cols` posti.
:::

::: domanda Come si visita una sotto-matrice?
Con l'angolo in alto a sinistra `(r0, c0)` e due indici `i` e `j` che partono da 0: l'elemento è `mat[r0 + i][c0 + j]`. Prima va controllato che il blocco stia dentro la matrice.
:::

::: domanda Come si traduce «per ogni riga esiste un elemento…» in codice?
Con due sentinelle: quella esterna parte da `true`; quella interna parte da `false` ed è dichiarata dentro il ciclo sulle righe. Dopo il ciclo interno, se quella interna è rimasta `false`, quella esterna diventa `false`.
:::

::: domanda Come si rappresentano dei collegamenti con una matrice?
Con una matrice quadrata di 0 e 1: `mat[i][j] == 1` vuol dire che da `i` si arriva a `j`. Se i collegamenti valgono nei due versi, la matrice è simmetrica.
:::

## Glossario

```glossario
Matrice rettangolare | Matrice in cui tutte le righe hanno la stessa lunghezza.
Dimensione nota in compilazione | Dimensioni fissate da costanti, di solito con #define.
Dimensione nota in esecuzione | Dimensioni contenute in variabili, decise mentre il programma gira (dal C99).
Array della riga | L'espressione mat[i]: la riga i vista come array di cols elementi.
Sotto-matrice | Blocco rettangolare di caselle vicine dentro una matrice, individuato dall'angolo in alto a sinistra e dalle sue dimensioni.
Riquadro | Nel sudoku, una delle nove sotto-matrici 3 × 3.
Elemento divisivo | Elemento di una riga che divide tutti gli elementi della riga.
Matrice simmetrica | Matrice quadrata con mat[i][j] uguale a mat[j][i] per ogni coppia di indici.
Matrice dei collegamenti | Matrice quadrata di 0 e 1 in cui mat[i][j] == 1 indica un collegamento da i a j.
```

## Checklist

```checklist
- So scrivere definizione, prototipo e chiamata per una matrice con dimensioni costanti e con dimensioni variabili.
- So passare una riga a una funzione che lavora su un array.
- So scorrere una colonna tenendo fermo l'indice di colonna.
- So scrivere un «per ogni» su tutta la matrice con una sola sentinella.
- So scrivere «per ogni riga esiste…» con due sentinelle.
- So trovare l'angolo di un riquadro del sudoku con divisione e resto.
- So visitare una sotto-matrice e controllare che stia dentro i bordi.
- So restituire due risultati con due parametri puntatore.
- So filtrare una riga sul posto aggiornando la sua dimensione.
- So leggere una matrice di collegamenti e cercare un percorso con un cambio.
```

## Fonti

- Slide «Matrici» (Lezione nº 8 di laboratorio), Programmazione I – Laboratorio, canale B, A.A. 2026/27: 11 pagine. Sul Moodle del corso sono nella settimana del 30 novembre, con gli esercizi CodeRunner Lab08-Es1 Sudoku, Lab08-Es2 Righe e colonne pari e nonnegative, Lab08-Es3 Ricerca di sottomatrice, Lab08-Es4 Cambio treni.
- File `rettangolari.c` e `iris.c` e testi del tris e di «Righe e colonne» del laboratorio 2025/26, dalla raccolta degli studenti; testo di «Cambio treni» 2025/26 dalla soluzione di uno studente. I dati degli iris vengono da R. A. Fisher, «The use of multiple measurements in taxonomic problems», 1936.
- Tutte le soluzioni sono mie. Tutti i programmi sono stati compilati con gcc 16.1 (`-Wall -Werror`) ed eseguiti sugli esempi riportati.
