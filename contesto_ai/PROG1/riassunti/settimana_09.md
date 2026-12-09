---
corso: PROG1
lezione: S9
tipo: riassunto
titolo: "Settimana 9: operazioni su array e matrici"
data: 2026-11-25
docenti: Elvio Amparore
sopratitolo: Riassunto settimanale · Programmazione I · Canale B · 23/11 – 27/11/2026
descrizione: >-
  Riassunto della settimana 9 di Programmazione I (canale B): il laboratorio 07 sulle operazioni su array, con il
  modello dimensione-capacità e i quattro schemi, e la lezione 09A sulle matrici, dalla memoria ai cicli annidati, ai
  parametri e alle proprietà con «per ogni» ed «esiste».
lede: >-
  Due argomenti che all'esame stanno nello stesso esercizio, quello iterativo. Il laboratorio mette ordine nelle
  operazioni su un array che cambia lunghezza; la lezione passa alle tabelle con righe e colonne, dove ogni indice ha
  il suo ciclo e ogni quantificatore la sua sentinella.
materiale: slide
scheda:
  Lezioni: "[Lab07](Lab07_operazioni_su_array.html) lun 23/11 (turno B2) · [09A](09A_matrici.html) mar 24/11 e mer 25/11"
  Tempo di ripasso: 35 minuti
fonte: >-
  Gli appunti del laboratorio 07 e della lezione 09A di Programmazione I (canale B), scritti sulle slide di E. G.
  Amparore
appunti_html: appunti/PROG1/riassunto_settimana_09.html
genera_html: true
---

## In breve

- Un array con spazio di riserva ha due numeri: la **dimensione**, quanti elementi sono in uso, e la **capacità**, quanti ce ne stanno. Una funzione che cambia la dimensione la riceve con un puntatore.
- Quattro schemi sugli array: **trasformazione**, **filtro** in un secondo array, **riduzione sul posto**, **duplicazione** selettiva. Nella riduzione un indice legge e uno scrive.
- Un pezzo di array si indica con un **intervallo semiaperto**: `[left, right)` ha `right - left` elementi.
- Una **matrice** `int m[ROWS][COLS]` è una tabella: `m[i][j]` è riga `i`, colonna `j`. In memoria è una fila sola, riga dopo riga: `m[i][j]` sta al posto `i * COLS + j`.
- Si scorre con **due cicli annidati**, e si passa a una funzione mettendo **prima le dimensioni**: `(size_t rows, size_t cols, const int m[rows][cols])`.
- Una proprietà come «esiste una riga di soli zeri» è un «esiste» con dentro un «per ogni»: **due sentinelle**, quella interna dichiarata dentro il ciclo esterno.

> [!NOTA] Le lezioni della settimana
> Il laboratorio 07 del turno B2 è di lunedì 23/11. Le due lezioni di teoria, martedì 24/11 e mercoledì 25/11, sono tutte e due sulle slide 09A: sul Moodle del corso la settimana si intitola «Matrici». Dove sia finita la prima lezione non lo so, quindi il riassunto è diviso per argomento.

## Lab07 · Operazioni su array (lun 23/11)

**Dimensione e capacità.** Un array dichiarato con 10 posti può averne in uso 6. La capacità è fissa; la dimensione cambia quando si aggiungono o si tolgono elementi. Per questo una funzione che la modifica riceve `size_t *pLen`, e una che la legge soltanto riceve `size_t len`.

**I quattro schemi.**

| Schema | Che cosa fa | Indici |
|---|---|---|
| Trasformazione | cambia ogni elemento sul posto | uno |
| Filtro | copia in un secondo array gli elementi che passano un test | uno per leggere, uno per scrivere |
| Riduzione sul posto | tiene nello stesso array solo quelli che passano il test | uno per leggere, uno per scrivere |
| Duplicazione | copia in un secondo array raddoppiando alcuni elementi | due, e il secondo può avanzare di 2 |

Quando si scrive in un array con capacità limitata, la condizione del ciclo controlla anche il posto rimasto.

La riduzione sul posto, con il criterio «maggiore o uguale alla soglia»:

```c
void riduci(int a[], size_t *pLen, int soglia) {
    size_t w = 0;
    for (size_t r = 0; r < *pLen; r++) {
        if (a[r] >= soglia) {
            a[w] = a[r];
            w++;
        }
    }
    *pLen = w;
}
```

Su `{5, 1, 4, 2, 7}` con soglia 3 lascia `{5, 4, 7}` e porta la dimensione a 3. L'indice `w` non supera mai `r`, quindi non si sovrascrive niente che debba ancora essere letto.

**Stringhe.** Lo stesso schema con due puntatori toglie caratteri da una stringa: uno legge fino al terminatore, l'altro scrive, e alla fine si rimette `'\0'`. Togliendo le vocali, «informazione» diventa «nfrmzn».

**Con lo heap** il risultato ha la misura esatta: conta, alloca, copia, come nella settimana 8.

::: prova Un array ha capacità 8 e dimensione 5. Quanti elementi si possono ancora aggiungere? Quali sono gli indici validi?
Tre. Gli indici validi sono quelli degli elementi in uso, da 0 a 4: le caselle da 5 a 7 esistono, ma non contengono dati.
:::

> [!RICORDA]
> - Dimensione con puntatore se la funzione la cambia.
> - Riduzione sul posto: un indice legge, uno scrive, alla fine `*pLen = w`.
> - `[left, right)`: sinistro compreso, destro escluso, `right - left` elementi.

## 09A · Matrici: memoria, cicli, parametri

Una matrice è una tabella con righe e colonne, ma la memoria è una fila di celle. Il disegno mostra come il C mette l'una nell'altra.

```grafico
titolo: Una matrice con 2 righe e 3 colonne e, sotto, come sta in memoria: una fila sola, prima tutta la riga 0, in blu, poi tutta la riga 1, in ambra. L'elemento della riga 1 e della colonna 2 è il sesto della fila, al posto 1 · 3 + 2 = 5
x: 0 10
y: 0.2 5.4
assi: no
griglia: no
poligono: 3.2 4.0 4.4 4.0 4.4 4.8 3.2 4.8 | blu
testo: 3.8 4.4 | blu | "1"
poligono: 4.4 4.0 5.6 4.0 5.6 4.8 4.4 4.8 | blu
testo: 5.0 4.4 | blu | "2"
poligono: 5.6 4.0 6.8 4.0 6.8 4.8 5.6 4.8 | blu
testo: 6.2 4.4 | blu | "3"
poligono: 3.2 3.2 4.4 3.2 4.4 4.0 3.2 4.0 | ambra
testo: 3.8 3.6 | ambra | "4"
poligono: 4.4 3.2 5.6 3.2 5.6 4.0 4.4 4.0 | ambra
testo: 5.0 3.6 | ambra | "5"
poligono: 5.6 3.2 6.8 3.2 6.8 4.0 5.6 4.0 | ambra
testo: 6.2 3.6 | ambra | "6"
testo: 2.1 4.4 | blu | "riga 0"
testo: 2.1 3.6 | ambra | "riga 1"
poligono: 1.4 1.3 2.6 1.3 2.6 2.1 1.4 2.1 | blu
testo: 2.0 1.7 | blu | "1"
poligono: 2.6 1.3 3.8 1.3 3.8 2.1 2.6 2.1 | blu
testo: 3.2 1.7 | blu | "2"
poligono: 3.8 1.3 5.0 1.3 5.0 2.1 3.8 2.1 | blu
testo: 4.4 1.7 | blu | "3"
poligono: 5.0 1.3 6.2 1.3 6.2 2.1 5.0 2.1 | ambra
testo: 5.6 1.7 | ambra | "4"
poligono: 6.2 1.3 7.4 1.3 7.4 2.1 6.2 2.1 | ambra
testo: 6.8 1.7 | ambra | "5"
poligono: 7.4 1.3 8.6 1.3 8.6 2.1 7.4 2.1 | ambra | pieno
testo: 8.0 1.7 | ambra | "6"
testo: 5.0 0.7 | grigio | "posti 0, 1, 2, 3, 4, 5"
freccia: 6.2 3.15 7.9 2.2 | grigio
```

**Dichiarazione e accesso.** `int m[ROWS][COLS];`, prima le righe e poi le colonne; gli indici partono da 0. La dichiarazione dice quante righe e colonne ci sono, l'accesso quale elemento si vuole.

**In memoria** la matrice è una fila contigua, una riga dopo l'altra. Nella formula `i * COLS + j` compare `COLS` e non `ROWS`: per trovare un elemento serve sapere quanto è lunga una riga. È il motivo per cui nei parametri il numero di colonne è obbligatorio. `int m[][]` non compila: gcc risponde `array type has incomplete element type 'int[]'`.

**Due cicli annidati.** Quello esterno sulle righe, quello interno sulle colonne. Scambiandoli si visita per colonne: gli stessi elementi, in un altro ordine.

**Come parametro**: `(size_t rows, size_t cols, const int m[rows][cols])`, con le dimensioni **prima** della matrice, perché servono a dichiararla. `const` quando la funzione legge soltanto.

**Una riga è un array**: `m[i]` si può passare a qualunque funzione che lavora su un array di `cols` elementi. Per una colonna non c'è la stessa scorciatoia: si scorre con un ciclo su `r`, tenendo fermo `c`.

::: prova In `int a[4][5]`, a quale posto della fila in memoria sta `a[2][3]`? E quale elemento sta al posto 7?
`a[2][3]` sta al posto $2 \cdot 5 + 3 = 13$. Il posto 7 è $1 \cdot 5 + 2$: l'elemento `a[1][2]`.
:::

> [!RICORDA]
> - `m[i][j]`: riga, poi colonna. Posto nella fila: `i * COLS + j`.
> - Parametri: dimensioni prima, matrice dopo.
> - gcc non controlla gli indici: uscire da una riga vuol dire leggere la riga dopo, o fuori dalla matrice.

## 09A · Proprietà con due sentinelle

Gli schemi sono quelli degli array, uno per ciclo: accumulatore per la somma, sentinella per «per ogni» ed «esiste», parametro puntatore per restituire una posizione.

Una frase con due quantificatori si traduce da fuori a dentro. «**Esiste** una riga in cui **tutti** gli elementi sono zero»:

```c
bool esisteRigaZeri(size_t rows, size_t cols, const int m[rows][cols]) {
    bool trovata = false;
    for (size_t i = 0; i < rows && !trovata; i++) {
        bool tuttiZero = true;
        for (size_t j = 0; j < cols && tuttiZero; j++) {
            if (m[i][j] != 0) {
                tuttiZero = false;
            }
        }
        if (tuttiZero) {
            trovata = true;
        }
    }
    return trovata;
}
```

- La sentinella dell'«esiste» parte da `false` e il ciclo si ferma quando diventa `true`.
- La sentinella del «per ogni» parte da `true`, si ferma quando diventa `false`, e va **dichiarata dentro il ciclo esterno**: ogni riga ricomincia da capo.
- Niente `break`, una sola `return`: le condizioni dei cicli fanno tutto.

Per «**ogni** riga contiene **almeno uno** zero» le due sentinelle si scambiano i ruoli: fuori «per ogni», dentro «esiste».

::: prova In `esisteRigaZeri`, che cosa succede se `tuttiZero` viene dichiarata prima del ciclo esterno, una volta sola?
Dopo la prima riga che contiene un numero diverso da zero resta `false` per sempre: il ciclo interno non parte più, e la funzione ritorna `false` anche se più sotto c'è una riga di soli zeri.
:::

> [!RICORDA]
> - Un quantificatore, una sentinella, un ciclo.
> - «Esiste»: parte `false`. «Per ogni»: parte `true`.
> - La sentinella interna si azzera a ogni giro del ciclo esterno.

## Verso l'esame

- **Programmazione iterativa**: l'esercizio più frequente è una funzione su una matrice o su un array con una proprietà fatta di «per ogni» ed «esiste». Una sola `return`, niente `break`, `-Wall -Werror`.
- **Operazioni su array con dimensione e capacità**: filtro e riduzione, con la dimensione restituita in un parametro puntatore.
- **Stato della memoria**: dove sta `m[i][j]`, che cosa si legge uscendo da una riga.
- **Correttezza**: un prototipo con le dimensioni dopo la matrice, o senza il numero di colonne, non compila.
- Appelli 2026/27: lunedì 25/01/2027 e giovedì 11/02/2027, alle 9:00.

## Domande di ripasso

::: domanda Che differenza c'è tra dimensione e capacità di un array?
La capacità è quanti elementi ci stanno, ed è fissa. La dimensione è quanti sono in uso, e cambia.
:::

::: domanda Nella riduzione sul posto, perché non si perde nessun elemento?
Perché l'indice che scrive non supera mai quello che legge: si sovrascrivono solo posti già letti.
:::

::: domanda Dove sta in memoria l'elemento `m[i][j]` di una matrice con `COLS` colonne?
Al posto `i * COLS + j` della fila contigua in cui sono messe le righe, una dopo l'altra.
:::

::: domanda Perché nei parametri di una funzione le dimensioni vengono prima della matrice?
Perché il tipo della matrice, `m[rows][cols]`, usa quei due nomi, che devono essere già dichiarati.
:::

::: domanda Come si traduce in C «esiste una riga con tutti gli elementi pari»?
Con due cicli annidati e due sentinelle: fuori quella dell'«esiste», che parte da `false`; dentro quella del «per ogni», che parte da `true` ed è dichiarata dentro il ciclo esterno.
:::

## Quiz d'esame

L'esame di Programmazione I non ha domande a crocette. Ha due esercizi di teoria su CodeRunner, «correttezza» e «stato della memoria», e tre di programmazione. Le domande qui sotto sono **sul modello** di questi esercizi, con gli argomenti della settimana. Ho compilato e provato tutto il codice con gcc 16.1 e `-Wall -Werror`.

```quiz
D: Sul modello dello stato della memoria. In `int m[3][3] = {{1,2,3},{4,5,6},{7,8,9}};`, a quale posto della fila in memoria sta `m[2][1]`, contando da 0?
N: 7
= $2 \cdot 3 + 1 = 7$: due righe intere prima, poi un elemento. Lì c'è il valore 8.

D: Sul modello della correttezza. Quale prototipo compila e permette di passare una matrice di qualunque dimensione?
+ `void fn(size_t rows, size_t cols, const int m[rows][cols]);`
- `void fn(const int m[rows][cols], size_t rows, size_t cols);`
- `void fn(const int m[][], size_t rows, size_t cols);`
- `void fn(size_t rows, size_t cols, const int m[rows][]);`
- `void fn(size_t rows, size_t cols, const int m);`
= Le dimensioni vanno dichiarate prima di essere usate nel tipo della matrice. La più insidiosa è `void fn(const int m[rows][cols], size_t rows, size_t cols);`: ha tutto, ma nell'ordine sbagliato, e `rows` non è ancora dichiarato quando serve.

D: Sul modello della programmazione iterativa. La funzione `esisteRigaZeri` del riassunto riceve la matrice con le righe `{1, 0}`, `{0, 0}`, `{3, 4}`. Che cosa ritorna, e dopo aver guardato quante righe?
+ `true`, dopo due righe
- `true`, dopo tre righe
- `false`, dopo tre righe
- `true`, dopo una riga
- `false`, dopo due righe
= La riga di indice 1 è di soli zeri: `trovata` diventa `true` e la condizione `!trovata` ferma il ciclo esterno. La più insidiosa è «`true`, dopo tre righe»: senza `&& !trovata` nella condizione il risultato sarebbe lo stesso, ma la funzione guarderebbe anche la terza riga.

D: Sul modello della programmazione iterativa. Nella matrice `{{1,2,3},{4,5,6},{7,8,9}}`, quanto vale la somma degli elementi `m[i][i]`?
N: 15
= Sono 1, 5 e 9: la diagonale. Basta un ciclo solo, perché i due indici sono uguali.

D: Sul modello della programmazione iterativa. La funzione `riduci` del riassunto riceve `{5, 1, 4, 2, 7}` con dimensione 5 e soglia 3. Quanto vale la dimensione alla fine?
N: 3
= Restano 5, 4 e 7, nei primi tre posti. Provato.

D: Sul modello della correttezza. In `riduci`, perché la dimensione è un parametro `size_t *pLen` e non `size_t len`?
+ perché la funzione la cambia, e il chiamante deve vedere il valore nuovo
- perché `size_t` non si può passare per valore
- perché l'array è passato per valore e la dimensione no
- perché così la funzione può cambiare la capacità
- perché un puntatore occupa meno memoria
= Un parametro passato per valore è una copia: cambiarlo non avrebbe effetto fuori. La più insidiosa è «perché così la funzione può cambiare la capacità»: la capacità è fissata dalla dichiarazione dell'array e nessuna funzione la cambia.

D: Sul modello dello stato della memoria. Quanti elementi ha l'intervallo semiaperto di indici `[2, 6)`?
N: 4
= Gli indici 2, 3, 4 e 5: $6 - 2 = 4$. Il destro è escluso.

D: Sul modello della programmazione iterativa. Una funzione toglie sul posto le vocali da una stringa, con un puntatore che legge e uno che scrive. Che cosa resta di `"informazione"`?
+ `"nfrmzn"`
- `"nfrmzne"`
- `"infrmzn"`
- `"nfrmzn"` seguito dalle vecchie lettere, perché il terminatore non si sposta
- `"ioaioe"`
= Restano le sei consonanti, e la funzione scrive `'\0'` dopo l'ultima. La più insidiosa è quella con le vecchie lettere in coda: succede davvero se ci si dimentica di rimettere il terminatore.
```

## Fonti

- Le lezioni complete: [Laboratorio 07 · Operazioni su array](Lab07_operazioni_su_array.html) e [09A · Matrici](09A_matrici.html), con gli esempi, i disegni e gli esercizi.
- Slide di E. G. Amparore «Lab07 - Operazioni su array» e «09A Matrici», canale B, A.A. 2026/27; pagina Moodle del corso per le date.
- Le domande del quiz sono di questi appunti, sul modello degli esercizi d'esame; il codice è compilato con gcc 16.1 e `-Wall -Werror` ed eseguito.
