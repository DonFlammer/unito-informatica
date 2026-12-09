---
corso: PROG1
lezione: S10
tipo: riassunto
titolo: "Settimana 10: matrici in laboratorio, ricorsione, ricerca binaria"
data: 2026-12-04
docenti: Elvio Amparore
sopratitolo: Riassunto settimanale · Programmazione I · Canale B · 30/11 – 04/12/2026
descrizione: >-
  Riassunto della settimana 10 di Programmazione I (canale B): il laboratorio 08 sulle matrici, le lezioni 10A e 10B
  sulla ricorsione, prima sui numeri e poi sugli array, e la lezione 11A sulla ricerca binaria.
lede: >-
  La settimana più densa del corso. La ricorsione arriva in due lezioni: una funzione che chiama sé stessa su un
  problema più piccolo, prima con i numeri e poi con gli array. Venerdì la ricerca binaria, che in un array ordinato
  trova un elemento in una ventina di passi anche su un milione.
materiale: slide
scheda:
  Lezioni: "[Lab08](Lab08_matrici.html) lun 30/11 (turno B2) · [10A](10A_ricorsione.html) mar 01/12 · [10B](10B_ricorsione_array.html) mer 02/12 · [11A](11A_ricerca_binaria.html) ven 04/12"
  Tempo di ripasso: 45 minuti
fonte: >-
  Gli appunti del laboratorio 08 e delle lezioni 10A, 10B e 11A di Programmazione I (canale B), scritti sulle slide di
  E. G. Amparore
appunti_html: appunti/PROG1/riassunto_settimana_10.html
genera_html: true
---

## In breve

- In laboratorio le matrici: `mat[i]` è l'array della riga `i`; una colonna si scorre con un ciclo; una **sotto-matrice** si visita con `mat[r0 + i][c0 + j]`.
- Una funzione **ricorsiva** ha un **caso base**, che risponde subito, e un **passo induttivo**, che richiama sé stessa su un problema più piccolo e completa il risultato.
- Ogni chiamata ha il **suo frame** nello stack. Il codice prima della chiamata ricorsiva (**prologo**) si esegue scendendo, quello dopo (**epilogo**) risalendo.
- Su un array: caso base `i == aLen`, passo su `a[i]`, chiamata con `i + 1`, e una **funzione involucro** che parte da 0. Il valore del caso base è l'**elemento neutro**: 0 per la somma, `true` per «per ogni», `false` per «esiste».
- «Per ogni» è un `&&` tra il test su `a[i]` e la chiamata ricorsiva, «esiste» un `||`: il cortocircuito ferma la discesa.
- La **ricerca binaria** su un array ordinato dimezza l'intervallo `[left, right)` a ogni passo: se `a[m] < key` allora `left = m + 1`, altrimenti `right = m`. Circa $\log_2 n$ passi.
- Nelle funzioni ricorsive dell'esame **non ci sono cicli**.

> [!NOTA] Le lezioni della settimana
> Laboratorio 08 del turno B2 lunedì 30/11; 10A martedì 01/12, 10B mercoledì 02/12; 11A venerdì 04/12, nel recupero della lezione saltata l'11/11. Le date vengono dal Moodle del corso.

## Lab08 · Matrici in laboratorio (lun 30/11)

Gli esercizi sono frasi con «per ogni» ed «esiste» su righe, colonne e riquadri: lo schema delle due sentinelle della settimana 9.

- **Una riga è un array**: `mat[i]` si passa a una funzione che lavora su un array. Così il test «la riga contiene tutti i numeri da 1 a 9» del sudoku si scrive una volta sola.
- **Una colonna** non ha la stessa scorciatoia: ciclo su `r`, con `c` fermo.
- **Una sotto-matrice** con angolo in alto a sinistra `(r0, c0)`: due indici `i` e `j` che partono da 0, e l'elemento è `mat[r0 + i][c0 + j]`. Per cercarla dentro una matrice più grande, l'angolo si fa scorrere solo dove il riquadro ci sta ancora.
- **Collegamenti**: in una matrice quadrata di 0 e 1, `mat[i][j] == 1` vuol dire che da `i` si arriva a `j`. «Da `a` si arriva a `b` con un cambio» è un «esiste»: una stazione `k` con `mat[a][k] == 1` e `mat[k][b] == 1`.

::: prova In una matrice 9 per 9, quali sono gli angoli `(r0, c0)` dei nove riquadri 3 per 3 del sudoku?
Le coppie con `r0` e `c0` scelti tra 0, 3 e 6. Dentro ogni riquadro `i` e `j` vanno da 0 a 2, e l'elemento è `mat[r0 + i][c0 + j]`.
:::

> [!RICORDA]
> - Riga: `mat[i]`. Colonna: ciclo con `c` fermo. Riquadro: `mat[r0 + i][c0 + j]`.
> - Ogni frase dell'esercizio si traduce quantificatore per quantificatore.

## 10A · Ricorsione (mar 01/12)

**I due pezzi.** Il fattoriale: $0! = 1$, e $n! = n \cdot (n-1)!$. Il codice ricopia la definizione.

```c
int fattoriale(int n) {
    int ris;
    if (n == 0) {
        ris = 1;
    } else {
        ris = n * fattoriale(n - 1);
    }
    return ris;
}
```

- **Caso base**: `n == 0`, si risponde senza richiamarsi.
- **Passo induttivo**: la chiamata su `n - 1` (la **riduzione**), poi il prodotto per `n` (la **combinazione**).

È l'induzione di Fondamenti: il caso base è il caso base, e la chiamata ricorsiva usa il risultato «per il numero prima» come l'ipotesi induttiva.

**Nello stack.** `fattoriale(5)` apre sei frame, da `n = 5` a `n = 0`, ognuno con la sua copia di `n`. Poi i frame si chiudono uno alla volta, e i prodotti si fanno **risalendo**.

**Prologo ed epilogo.**

```c
void stampa(int n) {
    if (n > 0) {
        printf("%d ", n);
        stampa(n - 1);
        printf("%d ", n);
    }
}
```

`stampa(3)` scrive `3 2 1 1 2 3`: la prima `printf` lavora scendendo, la seconda risalendo.

**«Per ogni» ed «esiste».** «Nessun `d` tra 2 e `m - 1` divide `m`» diventa un `&&` tra il test su un `d` e la chiamata sugli altri. Il parametro in più, `d`, lo nasconde una **funzione involucro**, che fa anche i controlli iniziali.

**Ricorsione non lineare.** `fib(n)` chiama `fib(n - 1)` e `fib(n - 2)`: le chiamate formano un albero. Per `fib(5)` sono 15, per `fib(30)` più di due milioni e mezzo.

::: prova Che cosa scrive `stampa(2)`? E se si toglie la seconda `printf`?
`2 1 1 2`. Senza la seconda `printf` resta solo il lavoro fatto scendendo: `2 1`.
:::

> [!RICORDA]
> - Caso base + passo induttivo; la chiamata ricorsiva deve avvicinarsi al caso base.
> - Un frame per chiamata aperta.
> - Prima della chiamata: ordine di discesa. Dopo: ordine di risalita.

## 10B · Ricorsione su array (mer 02/12)

Un array non vuoto è una **testa** seguita da una **coda**, che è un array più corto. In C la coda non si copia: si passa lo stesso array con un indice.

```c
int sommaR(const size_t aLen, const int a[], size_t i) {
    int ris;
    if (i == aLen) {
        ris = 0;
    } else {
        ris = a[i] + sommaR(aLen, a, i + 1);
    }
    return ris;
}

int somma(const size_t aLen, const int a[]) {
    return sommaR(aLen, a, 0);
}
```

Tutte le funzioni della lezione hanno questa forma. Cambiano due cose: il valore del caso base e come si combina `a[i]` con il risultato della chiamata.

| Funzione | Caso base | Combinazione |
|---|---|---|
| somma | 0 | `a[i] + ...` |
| conteggio | 0 | `(test ? 1 : 0) + ...` |
| «per ogni» | `true` | `test && ...` |
| «esiste» | `false` | `test \|\| ...` |
| primo indice | `aLen` | se `a[i]` va bene `i`, altrimenti la chiamata |

Per il minimo e il massimo il risultato della chiamata si salva in una variabile: scrivere la chiamata due volte nella stessa espressione raddoppia il lavoro a ogni livello.

Lo schema più generale lavora su un **intervallo semiaperto** `[left, right)`, che si può stringere da sinistra, da destra o dai due lati: così si controlla se una stringa è palindroma.

::: prova Come cambia `sommaR` per contare gli elementi positivi dell'array?
Il caso base resta 0. Nel passo, al posto di `a[i]` si somma 1 se `a[i] > 0` e 0 altrimenti: `(a[i] > 0 ? 1 : 0) + contaR(aLen, a, i + 1)`.
:::

> [!RICORDA]
> - `i == aLen`: la parte da guardare è vuota.
> - Il caso base vale l'elemento neutro.
> - Chi usa la funzione chiama l'involucro.

## 11A · Ricerca binaria (ven 04/12)

Cercare un numero in un array guardando gli elementi uno per uno costa, nel caso peggiore, tanti confronti quanti sono gli elementi. Se l'array è ordinato si può fare molto meglio.

```grafico
titolo: La ricerca di 5 in un array ordinato di 7 elementi. In blu gli elementi minori di 5, in ambra quelli maggiori o uguali. Si cerca il primo ambra, che è al posto 2. Il primo confronto è con l'elemento di mezzo, al posto 3: non è minore di 5, quindi tutto quello che sta alla sua destra si scarta
x: 0 10
y: 0.3 4.4
assi: no
griglia: no
poligono: 0.8 2.0 2.0 2.0 2.0 2.8 0.8 2.8 | blu
testo: 1.4 2.4 | blu | "1"
poligono: 2.0 2.0 3.2 2.0 3.2 2.8 2.0 2.8 | blu
testo: 2.6 2.4 | blu | "3"
poligono: 3.2 2.0 4.4 2.0 4.4 2.8 3.2 2.8 | ambra | pieno
testo: 3.8 2.4 | ambra | "5"
poligono: 4.4 2.0 5.6 2.0 5.6 2.8 4.4 2.8 | ambra
testo: 5.0 2.4 | ambra | "5"
poligono: 5.6 2.0 6.8 2.0 6.8 2.8 5.6 2.8 | ambra
testo: 6.2 2.4 | ambra | "5"
poligono: 6.8 2.0 8.0 2.0 8.0 2.8 6.8 2.8 | ambra
testo: 7.4 2.4 | ambra | "7"
poligono: 8.0 2.0 9.2 2.0 9.2 2.8 8.0 2.8 | ambra
testo: 8.6 2.4 | ambra | "9"
testo: 1.4 1.5 | grigio | "0"
testo: 2.6 1.5 | grigio | "1"
testo: 3.8 1.5 | grigio | "2"
testo: 5.0 1.5 | grigio | "3"
testo: 6.2 1.5 | grigio | "4"
testo: 7.4 1.5 | grigio | "5"
testo: 8.6 1.5 | grigio | "6"
freccia: 5.0 3.7 5.0 2.9 | accento
testo: 5.0 4.0 | accento | "m = 3"
testo: 3.8 0.8 | ambra | "k = 2"
```

In un array **ordinato** la domanda «`a[i] >= key`?» ha risposta no per un tratto iniziale e sì da un certo indice `k` in poi. La ricerca binaria trova `k`: se `a[k]` è uguale alla chiave, quella è la sua prima occorrenza; altrimenti la chiave non c'è.

```c
size_t lowerBound(const size_t aLen, const int a[], int key) {
    size_t left = 0;
    size_t right = aLen;
    while (left < right) {
        size_t m = left + (right - left) / 2;
        if (a[m] < key) {
            left = m + 1;
        } else {
            right = m;
        }
    }
    return left;
}
```

**L'invariante di separazione**, vero prima del ciclo e dopo ogni giro: gli elementi prima di `left` sono minori della chiave, quelli da `right` in poi maggiori o uguali. All'uscita `left == right`, e quel valore è `k`.

**Le due decisioni** non sono simmetriche: `left = m + 1`, perché `a[m]` è già stato scartato; `right = m`, perché `a[m]` potrebbe essere proprio `k`. Scrivere `left = m` fa girare il ciclo all'infinito quando l'intervallo ha un solo elemento.

**Il costo.** A ogni giro l'intervallo si dimezza: al massimo 7 giri per 100 elementi, 10 per mille, 20 per un milione. La ricerca lineare, nel caso peggiore, li guarda tutti.

**La versione ricorsiva** ha come caso base l'intervallo vuoto e fa una sola chiamata, sulla metà giusta.

::: prova Con `left = 0` e `right = 7` sull'array del disegno e chiave 5, quali valori prendono `left` e `right` giro per giro?
`m = 3`, `a[3]` non è minore di 5: `right = 3`. `m = 1`, `a[1] = 3` è minore: `left = 2`. `m = 2`, `a[2] = 5` non è minore: `right = 2`. Ora `left == right == 2`: tre giri.
:::

> [!RICORDA]
> - Serve un array ordinato.
> - `a[m] < key`: `left = m + 1`. Altrimenti: `right = m`.
> - Alla fine resta da controllare se `a[left]` è la chiave, dopo aver controllato che `left` sia un indice valido.

## Verso l'esame

- **Programmazione ricorsiva**: uno dei tre esercizi di programmazione è una funzione ricorsiva, quasi sempre su un array o su una stringa, con la sua funzione involucro. **Niente cicli** nella funzione ricorsiva, una sola `return` in quelle iterative.
- **Stato della memoria**: quanti frame ci sono nello stack in un certo momento, che cosa stampa una funzione con prologo ed epilogo.
- **Ricorsione dicotomica**: nel pre-esame 2023/24 la funzione ricorsiva lavorava su due metà dell'array, con i casi base «un elemento» e «due elementi».
- **Matrici**: l'esercizio iterativo, con due quantificatori.
- Appelli 2026/27: lunedì 25/01/2027 e giovedì 11/02/2027, alle 9:00.

## Domande di ripasso

::: domanda Quali sono i due pezzi di una funzione ricorsiva?
Il caso base, che risponde senza richiamarsi, e il passo induttivo, che richiama la funzione su un problema più piccolo e completa il risultato.
:::

::: domanda Che differenza c'è tra prologo ed epilogo?
Il prologo è il codice prima della chiamata ricorsiva, eseguito scendendo; l'epilogo è quello dopo, eseguito risalendo, quindi in ordine inverso.
:::

::: domanda A che cosa serve una funzione involucro?
A far partire la ricorsione con i valori iniziali dei parametri in più, e a trattare i casi speciali. Chi usa la funzione chiama l'involucro.
:::

::: domanda Perché «per ogni» su un array vuoto vale `true` ed «esiste» vale `false`?
Perché sono gli elementi neutri di `&&` e di `||`: non cambiano il risultato quando vengono combinati con i test sugli elementi.
:::

::: domanda Che cosa dice l'invariante di separazione della ricerca binaria?
Che gli elementi prima di `left` sono minori della chiave, e quelli da `right` in poi sono maggiori o uguali.
:::

::: domanda Perché nella ricerca binaria si scrive `left = m + 1` ma `right = m`?
Perché `a[m]`, quando è minore della chiave, è scartato di sicuro; quando è maggiore o uguale potrebbe essere proprio il punto cercato, e deve restare candidato.
:::

## Quiz d'esame

L'esame di Programmazione I non ha domande a crocette. Le domande qui sotto sono **sul modello** degli esercizi di teoria e di programmazione, con gli argomenti della settimana. Ho compilato e provato tutto il codice con gcc 16.1 e `-Wall -Werror`.

```quiz
D: Sul modello dello stato della memoria. Con la funzione `fattoriale` del riassunto, quante volte viene chiamata `fattoriale` in tutto per calcolare `fattoriale(5)`?
N: 6
= Con `n` uguale a 5, 4, 3, 2, 1 e 0. Sono anche i frame aperti nello stack nel momento in cui si tocca il caso base.

D: Sul modello dello stato della memoria. Che cosa scrive `stampa(3)`, con la funzione `stampa` del riassunto?
+ `3 2 1 1 2 3`
- `3 2 1 3 2 1`
- `1 2 3 3 2 1`
- `3 2 1`
- `3 3 2 2 1 1`
= La `printf` prima della chiamata lavora scendendo, quella dopo risalendo. La più insidiosa è `3 3 2 2 1 1`: sarebbe giusta se la chiamata ricorsiva venisse dopo tutte e due le `printf`.

D: Sul modello della correttezza. Con `int fib(int n)` che vale `n` per `n <= 1` e altrimenti `fib(n - 1) + fib(n - 2)`, quante chiamate servono in tutto per `fib(5)`?
N: 15
= Una per ogni nodo dell'albero delle chiamate. Per `fib(6)` sono 25: quelle di `fib(5)`, quelle di `fib(4)`, più una.

D: Sul modello della programmazione ricorsiva. Con `sommaR` e `somma` del riassunto, quante chiamate di `sommaR` servono per `somma(3, a)`, con `a = {3, 7, 4}`?
N: 4
= Con `i` uguale a 0, 1, 2 e 3: l'ultima è il caso base, che ritorna 0. Il risultato è 14.

D: Sul modello della programmazione ricorsiva. Una funzione ricorsiva `tuttiPositiviR` ritorna `true` nel caso base `i == aLen` e altrimenti `a[i] > 0 && tuttiPositiviR(aLen, a, i + 1)`. Sull'array `{2, 5, -1, 8}`, partendo da `i = 0`, quante volte viene chiamata?
+ 3 volte: si ferma a `-1`
- 4 volte: guarda tutti gli elementi
- 5 volte: arriva al caso base
- 1 volta
- 2 volte
= Con `a[2] > 0` falso, `&&` non valuta la parte destra, e la chiamata successiva non parte. La più insidiosa è «5 volte: arriva al caso base»: succederebbe se tutti gli elementi fossero positivi.

D: Sul modello della programmazione ricorsiva. La stessa funzione, su un array vuoto, che cosa ritorna?
+ `true`
- `false`
- non termina
- un valore non definito
- `aLen`
= Con `aLen` uguale a 0 si è subito nel caso base. La più insidiosa è `false`: «tutti gli elementi di un array vuoto sono positivi» è vero, perché non c'è nessun elemento che lo smentisca.

D: Sul modello della programmazione iterativa. `lowerBound` del riassunto riceve `{1, 3, 5, 5, 5, 7, 9}` e la chiave 6. Che cosa ritorna?
N: 5
= Il primo elemento maggiore o uguale a 6 è il 7, al posto 5. La chiave non c'è: `a[5]` è diverso da 6. Provato: tre giri.

D: Sul modello della correttezza. Quanti giri fa al massimo il ciclo di `lowerBound` su un array ordinato di 1000 elementi?
+ 10
- 1000
- 500
- 3
- 32
= L'intervallo passa da 1000 a 500, 250, 125, 62, 31, 15, 7, 3, 1, 0: dieci dimezzamenti. Provato su tutte le chiavi. La più insidiosa è 500: è la lunghezza dopo il primo giro, non il numero di giri.
```

## Fonti

- Le lezioni complete: [Laboratorio 08 · Matrici](Lab08_matrici.html), [10A · Ricorsione](10A_ricorsione.html), [10B · Ricorsione su array](10B_ricorsione_array.html), [11A · Ricerca binaria](11A_ricerca_binaria.html), con gli esempi, i disegni e gli esercizi.
- Slide di E. G. Amparore «Lab08 - Matrici», «10A Ricorsione», «10B Ricorsione su array» e «11A Ricerca binaria», canale B, A.A. 2026/27; pagina Moodle del corso per le date.
- Le domande del quiz sono di questi appunti, sul modello degli esercizi d'esame; il codice è compilato con gcc 16.1 e `-Wall -Werror` ed eseguito.
