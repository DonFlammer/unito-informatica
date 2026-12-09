---
corso: PROG1
lezione: 10A
titolo: Ricorsione
data: 2026-12-01
docenti: Elvio Amparore
simboli_logici: quantificatori
sopratitolo: Programmazione I · Teoria · Canale B · Lezione 10A
descrizione: >-
  Appunti della lezione 10A di Programmazione I (canale B): funzioni ricorsive, caso base e passo induttivo, riduzione
  e combinazione, il fattoriale, la ricorsione nello stack, espansione e contrazione, prologo ed epilogo, parametri di
  contesto, il test di primalità come «per ogni» ricorsivo, la funzione involucro, Fibonacci e la ricorsione non
  lineare, con tutti i programmi provati, quiz ed esercizi.
lede: >-
  Una funzione ricorsiva fa una piccola parte del lavoro e affida il resto a una chiamata di sé stessa su un problema
  più piccolo, fino a un caso che si risolve subito. All'esame c'è un esercizio intero da scrivere così, senza cicli.
materiale: slide
scheda:
  Slide: 10A_ricorsione («Ricorsione. Risolvere problemi riducendo, affrontando un passo alla volta e delegando il resto») · 58 pagine
  Lezione: martedì 01/12 (registrazioni della settimana anche il 02 e il 04/12)
  Corso: Prof. Elvio Amparore · A.A. 2026/27
  Tempo di studio: 100 minuti, con carta e penna per seguire lo stack
fonte: >-
  Slide «Ricorsione. Risolvere problemi riducendo, affrontando un passo alla volta e delegando il resto»
  (10A_ricorsione), Programmazione I – Teoria, canale B, A.A. 2026/27
appunti_html: appunti/PROG1/10A_ricorsione.html
genera_html: true
---

## In breve

- Una funzione **ricorsiva** chiama sé stessa su un problema più piccolo. Ha sempre un **caso base**, che si risolve subito, e un **passo induttivo**, che riduce il problema e combina i risultati.
- Nel passo induttivo ci sono due fasi: la **riduzione** (una porzione minima da fare subito, il resto a una nuova chiamata) e la **combinazione** (si unisce il risultato locale con quello della chiamata).
- Ogni chiamata ricorsiva ha il **suo frame** nello stack, con i suoi parametri e le sue variabili locali. Lo stack cresce fino al caso base e poi si svuota.
- La catena ha due versi: le chiamate **in espansione** e i ritorni **in contrazione**. Quello che sta prima della chiamata ricorsiva (**prologo**) viene eseguito scendendo, quello che sta dopo (**epilogo**) risalendo.
- «Per ogni» diventa un `&&` tra il test locale e la chiamata ricorsiva, «esiste» un `||`. Il cortocircuito ferma la catena al primo test che decide.
- Una **funzione involucro** prepara la prima chiamata e gestisce i casi speciali: chi usa la funzione chiama l'involucro, non la ricorsiva.
- La ricorsione è **lineare** se ogni chiamata ne fa al più un'altra, **non lineare** se ne fa di più: le chiamate di Fibonacci formano un albero.

> [!CANALI]
> **Canale B.** Sul Moodle del corso queste slide sono nella settimana del 30 novembre, insieme alla [10B](10B_ricorsione_array.html) e alla [11A](11A_ricerca_binaria.html), con tre registrazioni: martedì 01/12, mercoledì 02/12 e venerdì 04/12 (il recupero della lezione dell'11/11, dalle 15 alle 17). Quale gruppo di slide sia stato fatto in quale giorno il Moodle non lo dice: ho messo una lezione per giorno, nell'ordine dei file. Servono le funzioni della [06A](06A_funzioni.html), lo stack e i frame della [06B](06B_chiamata_funzioni.html), i test d'ipotesi con «per ogni» ed «esiste» della [07A](07A_algoritmi_su_array.html) e l'induzione di [Fondamenti](../FDA/18_induzione.html).
>
> **Canali A e C.** Le slide 2026/27 dei canali A e C su questo argomento non le ho viste. L'esame è unico, e l'esercizio ricorsivo c'è per tutti.
>
> **Cinque avvisi sulle slide.**
>
> - Slide 44: il titolo dice che in `stampaD` la stampa avviene «nel prologo, durante la catena di ritorni in contrazione». Il prologo si esegue durante le chiamate **in espansione**.
> - Slide 45: la traccia di `stampaC` ha le righe intitolate `stampaD`.
> - Slide 24: «calcola `fattoriale(1)`» con `n = 1`: la chiamata è `fattoriale(0)`.
> - Slide 53: `primoR(m, m-1)` risponde «primo» anche per 1. Lo corregge l'involucro della slide 55.
> - Slide 55: nel corpo di `primoR` c'è `primoR(m, n - 1)`, ma `n` non esiste: non si compila. Il messaggio è riportato sotto.
>
> Tutti i programmi li ho compilati con gcc 16.1, con `-Wall -Werror`, ed eseguiti. Le soluzioni degli esercizi delle slide 39 e 40 sono mie.

## Che cos'è una funzione ricorsiva (slide 2–10)

Per calcolare il fattoriale di 5 basta conoscere quello di 4 e moltiplicarlo per 5. Per quello di 4 basta quello di 3, e così via fino al fattoriale di 0, che vale 1 e non ha bisogno di nient'altro. Il problema si riduce a uno uguale ma più piccolo, finché diventa immediato.

Una **funzione ricorsiva** fa proprio questo: per risolvere un problema chiama sé stessa su un problema più piccolo. Il motto delle slide: «Fai il meno possibile e delega il resto».

L'esempio di Amparore è una scatola di biscotti da finire. In forma iterativa è un ciclo:

```c
int mangiaIterativo(int numBiscotti) {
    int soddisfazione = 0;
    while (numBiscotti > 0) {
        soddisfazione += mangia(numBiscotti);
        numBiscotti--;
    }
    return soddisfazione;
}
```

Tutto il lavoro avviene dentro una sola attivazione della funzione. In forma ricorsiva il ragionamento è un altro: «Ci sono ancora biscotti? Se no, ho finito. Se sì, ne mangio **uno**, e il resto della scatola lo finisce un'altra chiamata».

```c
int mangiaRicorsivo(int numBiscotti) {
    if (numBiscotti == 0) {
        // Caso base: nessun biscotto rimasto
        return 0; // Valore di base per il caso "vuoto"
    }
    else {
        // Passo induttivo
        // Riduzione: separo un biscotto dal resto
        int biscotto = numBiscotti;
        mangia(biscotto); // Mangio subito quel biscotto
        // Ricorsione: finisco i biscotti rimanenti
        int soddisfazione = mangiaRicorsivo(numBiscotti - 1);
        // Combinazione: combino il risultato per un elemento con il resto
        return soddisfazione + 1;
    }
}
```

Con una `mangia` che restituisce 1, tutte e due danno 4 per una scatola da 4. La differenza è dove sta la ripetizione: nell'iterativa in un ciclo, nella ricorsiva in una catena di chiamate, e ogni chiamata fa una cosa sola.

::: prova `mangiaRicorsivo(3)`: quante volte viene chiamata la funzione in tutto, e con quali argomenti?
Quattro volte: con 3, 2, 1 e 0. L'ultima è il caso base, che non mangia niente e restituisce 0.
:::

> [!RICORDA]
> - Ricorsiva: una funzione che chiama sé stessa su un problema più piccolo.
> - Ogni chiamata fa una porzione minima del lavoro e delega il resto.

## Caso base e passo induttivo (slide 11–12)

Ogni funzione ricorsiva ha due pezzi, e si riconoscono in qualunque esempio.

> [!DEF] Gli elementi di una funzione ricorsiva (slide 11)
> 1. **Caso base**, o condizione d'arresto: la condizione che ferma la catena delle chiamate. Il risultato si calcola subito, senza altre chiamate.
> 2. **Passo induttivo**, o passo ricorsivo, in due fasi:
>    - **riduzione**: il problema viene diviso in una porzione minima, che la funzione risolve subito, e nel resto, che viene affidato a una nuova chiamata ricorsiva;
>    - **combinazione**: la funzione unisce il risultato della porzione minima con quello della chiamata ricorsiva.

**Come si legge.** I nomi vengono dall'induzione di [Fondamenti](../FDA/18_induzione.html): il caso base è il passo base, e nel passo induttivo si usa il risultato per il problema più piccolo come lì si usa l'ipotesi induttiva. Per i biscotti: caso base la scatola vuota, con risultato 0; riduzione «un biscotto e il resto»; combinazione «più 1».

Lo schema che ne esce, per la ricorsione con una sola chiamata:

```c
int funzione(int n) {
    if (n == 0) {                   // condizione del caso base
        return 0;                   // soluzione del caso base
    }
    else {
        // passo ricorsivo: riduzione + combinazione
        return 1 + funzione(n - 1);
    }
}
```

Al posto di `n == 0`, di `0` e di `1 + …` ogni funzione mette i suoi. Senza il caso base la funzione si chiamerebbe all'infinito. Quando nel corpo non c'è nessun ramo senza la chiamata, gcc se ne accorge:

```text
inf.c:1:5: error: infinite recursion detected [-Werror=infinite-recursion]
    1 | int senzaBase(int n) { return n * senzaBase(n - 1); }
      |     ^~~~~~~~~
```

Un caso base che c'è ma non viene mai raggiunto, invece, il compilatore non lo vede: per esempio `n == 0` come caso base e una chiamata con `n` negativo.

> [!DEF] Ricorsione lineare (slide 3)
> La ricorsione è **lineare** (o naturale) quando da ogni invocazione deriva al massimo **una** nuova chiamata ricorsiva.

**Come si legge.** Le chiamate non si ramificano: formano una catena, una dopo l'altra, fino al caso base. È il tipo di ricorsione di quasi tutta la lezione, e quello dell'esame.

::: prova Nello schema qui sopra, quale riga è la riduzione e dove avviene la combinazione?
La riduzione è il passaggio da `n` a `n - 1` nell'argomento della chiamata. La combinazione è `1 + …`, che viene calcolata quando la chiamata ricorsiva è tornata.
:::

> [!RICORDA]
> - Caso base: ferma la catena e dà subito il risultato.
> - Passo induttivo: riduzione (porzione minima + resto) e combinazione.
> - Lineare: al più una chiamata ricorsiva per invocazione.

## Il fattoriale (slide 13–16)

Il fattoriale di un numero è il prodotto di tutti gli interi da 1 fino a lui. Per 4 è $4! = 4 \cdot 3 \cdot 2 \cdot 1 = 24$. La definizione che usano le slide è già ricorsiva:

$$n! = \begin{cases} 1 & \text{se } n = 0 \\ n \cdot (n-1)! & \text{se } n > 0 \end{cases}$$

Si legge: «il fattoriale di 0 è 1; il fattoriale di un numero più grande è quel numero per il fattoriale del precedente». È ricorsiva perché a destra compare di nuovo il fattoriale, ma di un numero più piccolo.

| Elemento | Nel fattoriale |
|---|---|
| parametro che misura il problema | `n`: quante moltiplicazioni restano |
| caso base | `n == 0` |
| soluzione del caso base | 1 |
| riduzione | da `n` a `n - 1` |
| combinazione | `n * (n-1)!` |

```c
#include <stdio.h>
// Funzione ricorsiva per il fattoriale
int fattoriale(int n) {
    if (n == 0) {
        // --- Caso base ---
        return 1;
    }
    else {
        // --- Passo induttivo ---
        // Fase di riduzione: il problema n! viene ridotto a (n-1)!
        // Fase di combinazione: il risultato finale è n * (n-1)!
        return n * fattoriale(n - 1);
    }
}
int main(void) {
    int n = 5;
    printf("Il fattoriale di %d è %d\n", n, fattoriale(n));
}
```

Stampa `Il fattoriale di 5 è 120`.

```grafico
titolo: La catena di `fattoriale(3)`. Scendendo ogni chiamata si ferma a metà della moltiplicazione e ne fa partire un'altra; il caso base restituisce 1, e risalendo ogni chiamata completa il suo prodotto
x: 0 10
y: 0.2 9.2
assi: no
griglia: no
testo: 2.3 8.78 | rosa | "espansione ↓"
testo: 7.8 8.78 | verde | "↑ contrazione"
poligono: 0.9 6.9 9.1 6.9 9.1 8.4 0.9 8.4 | blu | pieno
testo: 5 7.98 | blu | "↓ fattoriale(3) = 3 · fattoriale(2)"
testo: 5 7.32 | blu | "↑ ritorna 3 · 2 = 6"
poligono: 0.9 5.15 9.1 5.15 9.1 6.65 0.9 6.65 | viola | pieno
testo: 5 6.23 | viola | "↓ fattoriale(2) = 2 · fattoriale(1)"
testo: 5 5.57 | viola | "↑ ritorna 2 · 1 = 2"
poligono: 0.9 3.4 9.1 3.4 9.1 4.9 0.9 4.9 | ambra | pieno
testo: 5 4.48 | ambra | "↓ fattoriale(1) = 1 · fattoriale(0)"
testo: 5 3.82 | ambra | "↑ ritorna 1 · 1 = 1"
poligono: 0.9 1.65 9.1 1.65 9.1 3.15 0.9 3.15 | verde | pieno
testo: 5 2.73 | verde | "fattoriale(0): caso base"
testo: 5 2.07 | verde | "↑ ritorna 1"
freccia: 0.45 8.4 0.45 1.65 | grigio
freccia: 9.55 1.65 9.55 8.4 | grigio
testo: 5 0.9 | grigio | "risultato finale: 6"
```

> [!TRAPPOLA] Il risultato esce presto dall'int
> Il fattoriale cresce in fretta. Con un `int` da 32 bit, `fattoriale(12)` dà 479001600, che è giusto, ma `fattoriale(13)` stampa 1932053504, mentre $13!$ vale 6227020800: il prodotto ha superato il massimo rappresentabile. Non è un difetto della ricorsione: succede uguale con il ciclo.

::: prova Scrivi la catena di `fattoriale(4)`: quante chiamate, quante moltiplicazioni, che risultato?
Cinque chiamate, con 4, 3, 2, 1 e 0. Quattro moltiplicazioni, fatte risalendo: $1 \cdot 1$, $2 \cdot 1$, $3 \cdot 2$, $4 \cdot 6$. Risultato 24.
:::

> [!RICORDA]
> - `fattoriale(n)`: caso base `n == 0` con risultato 1, passo `n * fattoriale(n - 1)`.
> - Le moltiplicazioni vengono fatte risalendo, dopo il caso base.

## La ricorsione nello stack (slide 17–35)

Nella [06B](06B_chiamata_funzioni.html) ogni chiamata di funzione crea un frame nello stack, con i parametri, le variabili locali e i dati di controllo per tornare indietro. Con la ricorsione non cambia niente: ogni chiamata ricorsiva crea un **nuovo frame**, anche se la funzione è sempre la stessa. Il codice è uno solo, ma viene eseguito più volte insieme, ogni volta con i suoi dati.

Le slide seguono passo per passo questo programma, dove il risultato della chiamata ricorsiva viene messo in una variabile locale per vederlo nello stack:

```c
#include <stdio.h>
int fattoriale(int n) {
    if (n == 0) {
        return 1;
    }
    else {
        int result = fattoriale(n - 1);
        return n * result;
    }
}
int main(void) {
    int num = 2;
    int fatt = fattoriale(num);
    printf("%d\n", fatt);
}
```

Stampa `2`. Nelle slide il `main` finisce con l'assegnamento a `fatt`: con `-Wall -Werror` una variabile mai usata è un errore (`unused variable 'fatt'`), per questo qui c'è la stampa.

Nel momento in cui `fattoriale(0)` sta per eseguire `return 1`, lo stack contiene quattro frame:

```grafico
titolo: Lo stack quando la ricorsione tocca il fondo, per `fattoriale(2)`. Quattro frame, uno per chiamata in corso: i tre in alto sono sospesi sulla riga della chiamata ricorsiva, con `result` e `fatt` ancora da scrivere. Solo l'ultimo è attivo
x: 0 10
y: 0.3 8.6
assi: no
griglia: no
poligono: 2.4 7.48 9.6 7.48 9.6 8.2 2.4 8.2 | blu
testo: 6 7.84 | blu | "main: num = 2, fatt = ??"
poligono: 2.4 6.76 9.6 6.76 9.6 7.48 2.4 7.48 | grigio
testo: 6 7.12 | grigio | "dati di controllo"
poligono: 2.4 6.04 9.6 6.04 9.6 6.76 2.4 6.76 | viola
testo: 6 6.4 | viola | "fattoriale(2): n = 2, result = ??"
poligono: 2.4 5.32 9.6 5.32 9.6 6.04 2.4 6.04 | grigio
testo: 6 5.68 | grigio | "dati di controllo"
poligono: 2.4 4.6 9.6 4.6 9.6 5.32 2.4 5.32 | ambra
testo: 6 4.96 | ambra | "fattoriale(1): n = 1, result = ??"
poligono: 2.4 3.88 9.6 3.88 9.6 4.6 2.4 4.6 | grigio
testo: 6 4.24 | grigio | "dati di controllo"
poligono: 2.4 3.16 9.6 3.16 9.6 3.88 2.4 3.88 | verde | pieno
testo: 6 3.52 | verde | "fattoriale(0): n = 0"
freccia: 1.0 3.88 2.35 3.88 | accento
testo: 0.5 3.88 | accento | "FP"
freccia: 1.0 3.16 2.35 3.16 | blu
testo: 0.5 3.16 | blu | "SP"
poligono: 2.4 1.5 9.6 1.5 9.6 3.16 2.4 3.16 | grigio | tratteggio
testo: 6 2.33 | grigio | "libero"
testo: 6 0.85 | grigio | "pieno = frame attivo · vuoto = sospeso"
```

Da qui comincia la risalita, e i frame vengono tolti uno alla volta:

| Momento | Frame nello stack | Che cosa succede |
|---|---|---|
| `fattoriale(0)` ritorna | `main`, `fattoriale(2)`, `fattoriale(1)` | in `fattoriale(1)`: `result = 1`, poi ritorna $1 \cdot 1 = 1$ |
| `fattoriale(1)` ritorna | `main`, `fattoriale(2)` | in `fattoriale(2)`: `result = 1`, poi ritorna $2 \cdot 1 = 2$ |
| `fattoriale(2)` ritorna | `main` | `fatt = 2` |

Le slide danno un nome alle due metà del percorso.

> [!DEF] Espansione e contrazione (slide 33–35)
> - **Catena di chiamate in espansione**: lo stack cresce. Ogni chiamata riduce il problema e ne fa partire un'altra, fino al caso base. In questa fase il risultato non c'è ancora: si accumulano chiamate in sospeso.
> - **Catena di ritorni in contrazione**: lo stack decresce. Dal caso base in poi ogni frame termina, restituisce il suo risultato e viene tolto. È qui che avviene la combinazione.

**Come si legge.** Una funzione ricorsiva viene eseguita in due tempi: l'andata, fino in fondo, e il ritorno. Il numero di frame al momento del caso base si chiama **profondità** della ricorsione: per `fattoriale(n)` sono `n + 1` frame della funzione, più quello di `main`.

Senza un caso base raggiungibile lo stack continua a crescere finché supera la dimensione massima: il programma termina con un errore di **stack overflow**.

Ogni algoritmo ricorsivo si può riscrivere in forma iterativa, e viceversa, a patto di avere una memoria dove tenere lo stato intermedio: è il principio della slide 36, che risale ai lavori di Church e Turing del 1936. Per il fattoriale le due versioni sono queste:

```c
int fattorialeR(int n) {
    if (n == 0) {
        return 1;
    }
    else {
        return n * fattorialeR(n - 1);
    }
}
int fattoriale_iterativo(int n) {
    int prodotto = 1;
    for (int k = 1; k <= n; k++) {
        prodotto *= k;
    }
    return prodotto;
}
```

Il ciclo fa in modo esplicito la stessa fila di moltiplicazioni che la versione ricorsiva costruisce con lo stack. È la differenza tra la definizione ricorsiva e la produttoria $n! = \prod_{k=1}^{n} k$.

::: prova Quanti frame di `fattoriale` ci sono nello stack nel momento più profondo di `fattoriale(5)`? E subito dopo il ritorno di `fattoriale(3)`?
Sei: per 5, 4, 3, 2, 1 e 0. Dopo il ritorno di `fattoriale(3)` ne restano due, quelli di `fattoriale(5)` e `fattoriale(4)`.
:::

> [!RICORDA]
> - Un frame per ogni chiamata in corso, anche della stessa funzione.
> - Espansione: lo stack cresce fino al caso base. Contrazione: si svuota, e si combinano i risultati.
> - Senza caso base raggiungibile: stack overflow.

## Prologo ed epilogo (slide 41–45)

Il problema: stampare i numeri da 0 a `n`, una volta in ordine decrescente e una in ordine crescente. Le due funzioni sono quasi uguali, e la differenza mostra come le due catene decidono l'ordine in cui il codice viene eseguito.

> [!DEF] Prologo ed epilogo di una funzione ricorsiva (slide 42)
> In una funzione ricorsiva lineare, il **prologo** sono le istruzioni scritte **prima** della chiamata ricorsiva: vengono eseguite durante la catena di chiamate in espansione. L'**epilogo** sono le istruzioni scritte **dopo**: vengono eseguite durante la catena di ritorni in contrazione.

**Come si legge.** Il prologo di `f(5)` viene eseguito prima di quello di `f(4)`, e così via: gli argomenti scorrono in ordine decrescente. L'epilogo di `f(5)` viene eseguito per ultimo, quando tutte le chiamate sotto sono tornate: gli argomenti scorrono in ordine crescente. Qui «prologo» ed «epilogo» sono parti del codice della funzione, non i due momenti della chiamata della 06B.

```c
void stampaD(int n) {
    if (n == 0) {
        printf("0 "); // Caso base: stampa e termina
    } else {
        // Prologo: la funzione stampa il valore corrente
        printf("%d ", n);
        // Si procede con il sottoproblema (n-1)
        stampaD(n - 1);
        // Epilogo: vuoto
    }
}
void stampaC(int n) {
    if (n == 0) {
        printf("0 "); // Caso base: stampa e termina
    } else {
        // Prologo: vuoto
        // Si procede con il sottoproblema (n-1)
        stampaC(n - 1);
        // Epilogo: quando le chiamate tornano indietro,
        // si stampa il valore corrente
        printf("%d ", n);
    }
}
```

`stampaD(5)` stampa `5 4 3 2 1 0`, `stampaC(5)` stampa `0 1 2 3 4 5`. L'unica differenza è la posizione della `printf` rispetto alla chiamata.

```grafico
titolo: La stessa catena `f(3) → f(2) → f(1) → f(0)` percorsa due volte. A sinistra, scendendo, si eseguono i prologhi: gli argomenti vanno da 3 a 1. A destra, risalendo, gli epiloghi: da 1 a 3. Una stampa nel prologo esce in ordine decrescente, una nell'epilogo in ordine crescente
x: 0 10
y: 0.3 7.6
assi: no
griglia: no
testo: 2.5 7.15 | rosa | "espansione ↓"
testo: 7.5 7.15 | verde | "↑ contrazione"
poligono: 0.3 5.7 4.7 5.7 4.7 6.6 0.3 6.6 | rosa | pieno
testo: 2.5 6.15 | rosa | "prologo di f(3)"
poligono: 0.3 4.5 4.7 4.5 4.7 5.4 0.3 5.4 | rosa | pieno
testo: 2.5 4.95 | rosa | "prologo di f(2)"
poligono: 0.3 3.3 4.7 3.3 4.7 4.2 0.3 4.2 | rosa | pieno
testo: 2.5 3.75 | rosa | "prologo di f(1)"
poligono: 5.3 5.7 9.7 5.7 9.7 6.6 5.3 6.6 | verde | pieno
testo: 7.5 6.15 | verde | "epilogo di f(3)"
poligono: 5.3 4.5 9.7 4.5 9.7 5.4 5.3 5.4 | verde | pieno
testo: 7.5 4.95 | verde | "epilogo di f(2)"
poligono: 5.3 3.3 9.7 3.3 9.7 4.2 5.3 4.2 | verde | pieno
testo: 7.5 3.75 | verde | "epilogo di f(1)"
poligono: 2.8 1.7 7.2 1.7 7.2 2.6 2.8 2.6 | ambra | pieno
testo: 5 2.15 | ambra | "f(0): caso base"
freccia: 2.5 3.25 3.6 2.65 | grigio
freccia: 6.4 2.65 7.5 3.25 | grigio
testo: 5 0.95 | grigio | "si legge: giù a sinistra, su a destra"
```

::: prova Che cosa stampa una funzione che ha la `printf("%d ", n)` sia nel prologo sia nell'epilogo, chiamata con 2? Nel caso base stampa `0 `.
`2 1 0 1 2`. Scendendo stampa 2 e 1, il caso base stampa 0, risalendo stampa 1 e 2.
:::

> [!RICORDA]
> - Prologo: prima della chiamata ricorsiva, eseguito scendendo.
> - Epilogo: dopo la chiamata ricorsiva, eseguito risalendo.
> - Dove metti il lavoro decide l'ordine in cui viene fatto.

## Più parametri: i multipli (slide 46–47)

Una funzione ricorsiva può avere più parametri, con ruoli diversi: uno **controlla la ricorsione**, e si riduce a ogni chiamata fino al caso base; gli altri sono **parametri di contesto**, che restano uguali e servono a calcolare il risultato.

L'esempio: stampare in ordine crescente i primi `n` multipli non nulli di `m`.

```c
#include <stdio.h>
void multipliC(int n, const int m) {
    if (n == 0) {
        return;  // Caso base: nessuna stampa
    } else {
        // Espansione: scende nella ricorsione
        multipliC(n - 1, m);
        // Contrazione: stampa durante la risalita
        printf("%d ", m * n);
    }
}
int main(void) {
   multipliC(3, 4);
   return 0;
}
```

Stampa `4 8 12`. Somiglia alla `stampaC`, con due differenze:

- ogni valore stampato è `m * n`, e `m` passa uguale da una chiamata all'altra. Il `const` lo dice anche al compilatore;
- i multipli richiesti sono quelli per `n` da 1 in su, quindi il caso base, `n == 0`, **non stampa niente**. Un caso base «vuoto» è normale: corrisponde a un problema che non ha niente da fare.

::: prova Come cambia `multipliC` per stampare i multipli in ordine decrescente, `12 8 4`?
La `printf` va spostata prima della chiamata ricorsiva, nel prologo. Il resto è uguale.
:::

> [!RICORDA]
> - Un parametro controlla la ricorsione e si riduce; gli altri sono contesto e restano uguali.
> - Il caso base può non fare niente.

## «Per ogni» ricorsivo: i numeri primi (slide 48–53)

Un intero maggiore di 1 è primo se nessun numero tra 2 e lui escluso lo divide. È un «per ogni» della [07A](07A_algoritmi_su_array.html), e si può scrivere senza ciclo: la ricorsione scorre i divisori possibili.

Le due ipotesi del test, con `d` che varia sui divisori possibili:

- $H_0$: `m` è primo, cioè $\forall d \in [2, m) : d$ non divide `m`;
- $H_1$: `m` è composto, cioè $\exists d \in [2, m) : d$ divide `m`.

Un «per ogni» è un AND di tutte le condizioni: (2 non divide `m`) e (3 non divide `m`) e … e (`m - 1` non divide `m`). Staccando l'ultima condizione dal resto si ottiene la forma ricorsiva:

$$H_0(d) = (d \text{ non divide } m) \land H_0(d - 1)$$

Si legge: «nessun numero da 2 a `d` divide `m`» equivale a «`d` non lo divide, e nessun numero da 2 a `d - 1` lo divide». Quando `d` scende sotto 2 non restano divisori da controllare, e l'ipotesi è vera: è il caso base, lo stesso «vero sul vuoto» della 07A.

```c
#include <stdbool.h>
#include <stdio.h>
// Test ricorsivo di primalità:
//  H0: "m è primo" (ipotesi da confermare)
//  H1: "m è composto" (ipotesi alternativa)
bool primoR(int m, int d) {
    if (d < 2)
        return true; // Caso base: nessun divisore rimasto (H0 valida)
    return (m % d != 0) && primoR(m, d - 1); // AND logico, cortocircuitato
}
int main(void) {
    for (int m = 1; m <= 12; m++)
        printf("%2d -> %s\n", m, primoR(m, m-1) ? "primo" : "composto");
}
```

Come è fatta:

- **riduzione**: il test locale è `m % d != 0`, il resto del problema è lo stesso test per `d - 1`;
- **combinazione**: l'AND logico tra il risultato locale e quello della chiamata. È `&&` che traduce il «per ogni»;
- **cortocircuito**: se `m % d != 0` è falso, `&&` non valuta il secondo operando, e la chiamata ricorsiva non parte. La catena si ferma al primo divisore trovato, come la sentinella nella condizione di un ciclo.

Con `m = 9` la prima chiamata è `primoR(9, 8)`. I test su 8, 7, 6, 5 e 4 passano; con `d = 3` il resto è 0, `&&` si ferma e tutte le chiamate in sospeso restituiscono `false`.

Il programma stampa «primo» per 2, 3, 5, 7 e 11, «composto» per 4, 6, 8, 9, 10 e 12. Ma stampa «primo» anche per 1, che primo non è: con `m = 1` la chiamata è `primoR(1, 0)`, che finisce subito nel caso base. Lo sistema la sezione dopo.

Per un «esiste» lo schema è lo stesso con `||` e il caso base a `false`:

```c
bool esisteDivisoreR(int m, int d) {
    if (d < 2) {
        return false;   // Caso base: nessun divisore rimasto, nessun testimone
    }
    return (m % d == 0) || esisteDivisoreR(m, d - 1);
}
```

`esisteDivisoreR(9, 8)` dà `true`, `esisteDivisoreR(7, 6)` dà `false`.

| | «per ogni» | «esiste» |
|---|---|---|
| caso base (dominio vuoto) | `return true;` | `return false;` |
| combinazione | test locale `&&` chiamata | test locale `\|\|` chiamata |
| la catena si ferma | al primo test falso | al primo test vero |

::: prova Con `primoR(15, 14)`, a quale valore di `d` si ferma la discesa? Quante chiamate di `primoR` sono state fatte?
A `d = 5`: è il primo divisore che si incontra scendendo da 14. Le chiamate sono dieci, per `d` da 14 a 5.
:::

> [!RICORDA]
> - «Per ogni»: caso base `true`, combinazione con `&&`.
> - «Esiste»: caso base `false`, combinazione con `||`.
> - Il cortocircuito fa da sentinella: la chiamata ricorsiva non parte quando il risultato è già deciso.

## La funzione involucro (slide 54–55)

`primoR(m, d)` va chiamata con il valore giusto di `d`, cioè `m - 1`, e dà la risposta sbagliata per i numeri minori di 2. Chi vuole sapere se un numero è primo non dovrebbe occuparsi di nessuna delle due cose.

> [!DEF] Funzione involucro (slide 54)
> Una **funzione involucro** (*wrapper*) è una funzione non ricorsiva che:
>
> - prepara la chiamata ricorsiva, impostando gli indici della ricorsione;
> - gestisce i casi speciali o non validi;
> - nasconde i dettagli, offrendo a chi la usa un prototipo con i soli parametri che servono.

**Come si legge.** L'involucro è la funzione «pubblica», la ricorsiva è quella che lavora. L'involucro chiama la ricorsiva una volta; la ricorsiva chiama sé stessa. All'esame l'esercizio ricorsivo ha proprio questa forma: una funzione `e2`, l'involucro, e una `e2R`, la ricorsiva.

```c
#include <stdbool.h>
#include <stdio.h>
bool primoR(int m, int d) {
    if (d < 2)
        return true; // Caso base: nessun divisore rimasto (H0 valida)
    return (m % d != 0) && primoR(m, d - 1); // AND logico, cortocircuitato
}
bool primo(int m) {
    if (m <= 1) return false;   // casi non primi
    return primoR(m, m - 1);    // inizializza d = m-1
}
int main(void) {
    for (int m = 0; m <= 12; m++)
        printf("%2d -> %s\n", m, primo(m) ? "primo" : "composto");
}
```

Ora 0 e 1 risultano «composto», cioè non primi, e gli altri come prima. Nella slide 55 la chiamata ricorsiva è scritta `primoR(m, n - 1)`: `n` non è dichiarata, e gcc dice

```text
s55.c:6:38: error: 'n' undeclared (first use in this function)
    6 |     return (m % d != 0) && primoR(m, n - 1); // AND logico, cortocircuitato
      |                                      ^
```

Qui sopra c'è la versione corretta, con `d - 1`.

::: prova Perché il controllo `m <= 1` sta nell'involucro e non dentro `primoR`?
Perché va fatto una volta sola, all'inizio. Dentro `primoR` verrebbe ripetuto a ogni chiamata, e si mescolerebbe con il caso base, che riguarda `d` e non `m`.
:::

> [!RICORDA]
> - Involucro: prepara gli indici, tratta i casi speciali, chiama la ricorsiva una volta.
> - Chi usa la funzione chiama l'involucro.

## Ricorsione non lineare: Fibonacci (slide 56–58)

La successione di Fibonacci comincia con 0 e 1, e ogni termine dopo è la somma dei due precedenti: 0, 1, 1, 2, 3, 5, 8, 13, 21, 34…

$$F(n) = \begin{cases} 0 & \text{se } n = 0 \\ 1 & \text{se } n = 1 \\ F(n-1) + F(n-2) & \text{se } n \ge 2 \end{cases}$$

La definizione è ricorsiva, con due casi base, e nel passo compaiono **due** termini precedenti. Il codice la ricopia:

```c
int fib(int n) {
    if (n == 0)
        return 0;      // caso base 1
    if (n == 1)
        return 1;      // caso base 2
    // passo induttivo
    return fib(n - 1) + fib(n - 2);
}
```

> [!DEF] Ricorsione non lineare (slide 57)
> Una funzione ricorsiva che nel passo induttivo fa **più di una** chiamata ricorsiva è una ricorsione **non lineare**, o ramificata.

**Come si legge.** Le chiamate non formano più una catena ma un **albero**: ogni chiamata ne genera due, che a loro volta ne generano altre due, fino ai casi base.

```grafico
titolo: L'albero delle chiamate di `fib(4)`: nove chiamate per un risultato che vale 3. `fib(2)` viene calcolata due volte da capo, `fib(1)` tre volte: la funzione non ricorda i risultati già trovati
x: 0 10
y: 0.4 6.6
assi: no
griglia: no
testo: 5 6.1 | blu | "fib(4)"
segmento: 4.6 5.8 3.2 4.95 | grigio
segmento: 5.4 5.8 7.7 4.95 | grigio
testo: 3 4.6 | blu | "fib(3)"
testo: 8 4.6 | viola | "fib(2)"
segmento: 2.7 4.3 1.9 3.45 | grigio
segmento: 3.3 4.3 4.3 3.45 | grigio
segmento: 7.7 4.3 7.1 3.45 | grigio
segmento: 8.3 4.3 8.9 3.45 | grigio
testo: 1.7 3.1 | viola | "fib(2)"
testo: 4.4 3.1 | ambra | "fib(1)"
testo: 7 3.1 | ambra | "fib(1)"
testo: 9.1 3.1 | verde | "fib(0)"
segmento: 1.4 2.8 0.9 1.95 | grigio
segmento: 2.0 2.8 2.5 1.95 | grigio
testo: 0.8 1.6 | ambra | "fib(1)"
testo: 2.7 1.6 | verde | "fib(0)"
testo: 5.6 0.85 | grigio | "9 chiamate in tutto"
```

Il prezzo è il numero di chiamate. Le ho contate:

| `n` | `fib(n)` | chiamate |
|---|---|---|
| 4 | 3 | 9 |
| 5 | 5 | 15 |
| 10 | 55 | 177 |
| 30 | 832040 | 2 692 537 |

Per `fib(30)` più di due milioni e mezzo di chiamate, quasi tutte per ricalcolare valori già calcolati. Le slide la chiamano una ricorsione «inefficiente ma elegante». La versione con il ciclo del [Lab04](Lab04_iterazioni.html) fa trenta somme.

Nello stack, però, i frame non sono mai nove insieme: in ogni istante ci sono solo quelli di un ramo, dalla radice alla chiamata in corso. Per `fib(4)` al massimo quattro.

::: prova Nell'albero di `fib(5)` quante volte compare `fib(3)`? E quante foglie `fib(1)` e `fib(0)` ci sono in tutto?
`fib(3)` compare due volte: una sotto `fib(5)` e una sotto `fib(4)`. Le foglie sono otto: cinque `fib(1)` e tre `fib(0)`.
:::

> [!RICORDA]
> - Non lineare: più di una chiamata ricorsiva nel passo. Le chiamate formano un albero.
> - `fib` ricorsiva ricalcola gli stessi valori molte volte: 15 chiamate per `fib(5)`.

## I simboli di questa lezione

| Simbolo | Si legge | Vuol dire | Esempio |
|---|---|---|---|
| $n!$ | «n fattoriale» | il prodotto degli interi da 1 a $n$; $0! = 1$ | $4! = 24$ |
| $\prod_{k=1}^{n} k$ | «prodotto per k da 1 a n» | la stessa cosa, scritta come ciclo | `fattoriale_iterativo` |
| $F(n)$ | «effe di n» | il termine numero $n$ di Fibonacci | $F(5) = 5$ |
| $H_0(d)$ | «acca zero di d» | l'ipotesi «nessun numero da 2 a $d$ divide $m$» | `primoR(m, d)` |
| $\land$, `&&` | «e» | combinazione di un «per ogni» ricorsivo | `(m % d != 0) && primoR(m, d - 1)` |
| $\lor$, `\|\|` | «o» | combinazione di un «esiste» ricorsivo | `(m % d == 0) \|\| esisteDivisoreR(m, d - 1)` |
| `fR`, `f` | «effe erre», «effe» | la funzione ricorsiva e il suo involucro | `primoR` e `primo` |

## Verso l'esame

All'esame il secondo esercizio al PC è una funzione **ricorsiva**: di solito un involucro `e2` e una ricorsiva `e2R`, con il tipo di ricorsione imposto dal testo. Le regole: nelle funzioni ricorsive **niente cicli** (`for`, `while`, `do`); più `return` sono ammesse; compilazione con `-Wall -Werror`. C'è poi un esercizio a mano sullo stato della memoria, dove le chiamate ricorsive compaiono spesso. Di questa lezione servono:

1. **caso base e passo induttivo** scritti come due rami di un `if`, con il caso base per primo;
2. **il valore del caso base**: 0 per una somma, 1 per un prodotto, `true` per un «per ogni», `false` per un «esiste»;
3. **`&&` e `||` con il cortocircuito** al posto della sentinella;
4. **prologo o epilogo**: decidere se il lavoro va prima o dopo la chiamata ricorsiva;
5. **l'involucro**: controlli e valori iniziali fuori dalla funzione ricorsiva;
6. **lo stack di una ricorsione**: un frame per chiamata, con i suoi valori di `n`.

### Una domanda sul modello, letta insieme

Gli esercizi ricorsivi degli appelli che ho lavorano su array, che sono l'argomento della [10B](10B_ricorsione_array.html). Questo ha la stessa forma, involucro più ricorsiva, su un numero intero.

«Scrivere una funzione `e2` che riceve un intero `n` e una cifra `c`, e ritorna `true` se la cifra `c` compare nella scrittura decimale di `n`. Se `c` non è compresa tra 0 e 9, `e2` ritorna `false`. Per i numeri negativi si considera il valore assoluto. `e2` è un involucro e chiama la funzione ricorsiva `e2R`, che non contiene cicli.»

**In pratica chiede**: «esiste una cifra di `n` uguale a `c`». Un «esiste» ricorsivo, dove a ogni passo si stacca l'ultima cifra.

**Soluzione.**

1. L'ultima cifra di `n` è `n % 10`; il resto del numero è `n / 10`. È la riduzione.
2. Caso base: `n` ha una cifra sola, cioè `n < 10`. La risposta è `n == c`.
3. Passo: `(n % 10 == c) || e2R(n / 10, c)`.
4. L'involucro controlla `c`, toglie il segno e chiama `e2R`.

```c
bool e2R(int n, int c) {
    if (n < 10) {
        return n == c;                          // caso base: una cifra sola
    }
    return (n % 10 == c) || e2R(n / 10, c);     // "esiste": test locale OR resto
}

bool e2(int n, int c) {
    bool risposta = false;
    if (0 <= c && c <= 9) {
        if (n < 0) {
            n = -n;
        }
        risposta = e2R(n, c);
    }
    return risposta;
}
```

Provata: `e2(2026, 6)` e `e2(-303, 3)` danno `true`; `e2(2026, 5)` e `e2(7, 12)` danno `false`; `e2(0, 0)` dà `true`. Il caso base qui non è il numero «vuoto» ma il numero di una cifra: così lo 0 viene trattato come un numero con la cifra 0.

> [!METODO] Scrivere una funzione ricorsiva
> 1. Trova il parametro che misura il problema e come si riduce: `n - 1`, `n / 10`, `d - 1`.
> 2. Scrivi il caso base: il problema più piccolo, e il suo risultato.
> 3. Scrivi il passo: la porzione minima, la chiamata sul resto, l'operazione che combina (`+`, `*`, `&&`, `||`).
> 4. Decidi se il lavoro va nel prologo o nell'epilogo.
> 5. Controlli sugli argomenti e valori iniziali vanno in un involucro.
> 6. Prova a mano il caso base e un caso con due o tre chiamate, disegnando la catena.

### Errori da evitare

- Dimenticare il caso base, o scriverlo in modo che non venga mai raggiunto.
- Chiamare la funzione sullo stesso problema, senza ridurlo: `f(n)` dentro `f(n)`.
- Mettere un ciclo in una funzione ricorsiva: all'esame non è ammesso.
- Usare il valore sbagliato nel caso base: 0 per un prodotto azzera tutto.
- Scrivere `&` e `|` al posto di `&&` e `||`: senza cortocircuito la catena non si ferma.
- Fare i controlli sugli argomenti dentro la ricorsiva invece che nell'involucro.

## Quiz

```quiz
D: Che cosa restituisce una funzione ricorsiva nel caso base di una somma, come `somma(0)` per la somma dei primi `n` naturali?
+ 0, il valore che non cambia una somma
- 1, come nel fattoriale
- `n`
- niente: il caso base non ha un risultato
- il risultato della chiamata `somma(-1)`
= La combinazione è una somma, e sommare 0 non cambia niente. La più insidiosa è 1: è il valore giusto per un prodotto, e con la somma darebbe sempre un risultato più grande di uno.

D: Quante chiamate di `fattoriale` vengono fatte in tutto per calcolare `fattoriale(6)`?
N: 7
= Con 6, 5, 4, 3, 2, 1 e 0: una in più del numero, per il caso base.

D: Dove va la `printf` per stampare i numeri da 1 a `n` in ordine crescente con una ricorsione che riduce `n` di uno?
+ dopo la chiamata ricorsiva, nell'epilogo
- prima della chiamata ricorsiva, nel prologo
- nel caso base
- in un ciclo dentro la funzione
- non importa: l'ordine è lo stesso
= L'epilogo viene eseguito risalendo, quindi con gli argomenti in ordine crescente. La più insidiosa è «prima della chiamata ricorsiva, nel prologo»: lì la stampa uscirebbe da `n` a 1.

D: Che cosa stampa `multipliC(4, 3)`?
+ `3 6 9 12`
- `12 9 6 3`
- `0 3 6 9 12`
- `4 8 12`
- `3 6 9`
= I primi quattro multipli non nulli di 3, in ordine crescente perché la stampa è nell'epilogo. La più insidiosa è `4 8 12`: sono i multipli di 4, cioè i due parametri scambiati.

D: In `return (m % d != 0) && primoR(m, d - 1);` che cosa succede quando `m % d` vale 0?
+ la chiamata ricorsiva non viene fatta e la funzione restituisce `false`
- la chiamata ricorsiva viene fatta lo stesso e il risultato è `false`
- la funzione restituisce `true`
- la funzione continua fino a `d < 2` e poi restituisce `false`
- il programma si ferma con un errore
= `&&` valuta il secondo operando solo se il primo è vero: è il cortocircuito, che ferma la catena. La più insidiosa è «la chiamata ricorsiva viene fatta lo stesso e il risultato è `false`»: sarebbe così con `&`, e il risultato sarebbe uguale ma con tutte le chiamate fino in fondo.

D: Qual è il caso base giusto per una funzione ricorsiva che risponde a «esiste un divisore di `m` tra 2 e `d`»?
+ `if (d < 2) return false;`
- `if (d < 2) return true;`
- `if (d == m) return false;`
- `if (m % d == 0) return true;`
- non serve un caso base
= Quando non restano numeri da provare non c'è nessun testimone: «esiste» sul vuoto è falso. La più insidiosa è `if (d < 2) return true;`, che è il caso base del «per ogni».

D: Quante chiamate di `fib` vengono fatte in tutto per calcolare `fib(5)`?
N: 15
= Una per `fib(5)`, più le 9 dell'albero di `fib(4)` e le 5 di quello di `fib(3)`.

D: Perché il controllo `m <= 1` del test di primalità sta nella funzione involucro?
+ perché è un caso speciale da trattare una volta sola, prima di cominciare la ricorsione
- perché nelle funzioni ricorsive non si possono usare gli `if`
- perché la funzione ricorsiva non conosce il valore di `m`
- perché altrimenti lo stack andrebbe in overflow
- perché l'involucro è più veloce della funzione ricorsiva
= L'involucro prepara la chiamata e gestisce i casi non validi; la ricorsiva fa solo il lavoro ripetuto. La più insidiosa è «perché la funzione ricorsiva non conosce il valore di `m`»: lo conosce, è un suo parametro, ma controllarlo a ogni chiamata sarebbe lavoro ripetuto per niente.
```

## Esercizi

::: esercizio base Riscaldamento: la somma dei primi n naturali (slide 39)
Scrivi `int somma(int n)`, ricorsiva, che calcola $0 + 1 + 2 + \dots + n$. Di' qual è il caso base e qual è la combinazione.
::: soluzione
Caso base `n == 0`, con risultato 0. Combinazione: `n +` il risultato per `n - 1`.
```c
int somma(int n) {
    if (n == 0) {
        return 0;
    }
    else {
        return n + somma(n - 1);
    }
}
```
Provata: `somma(4)` dà 10, `somma(100)` dà 5050.
:::

::: esercizio base Riscaldamento: la potenza (slide 39)
Scrivi `int potenza(int a, int n)`, ricorsiva, che calcola $a^n$ per `n >= 0`. Quale parametro controlla la ricorsione e quale è di contesto?
::: soluzione
`n` controlla la ricorsione, `a` è di contesto. Caso base $a^0 = 1$; passo $a^n = a \cdot a^{n-1}$.
```c
int potenza(int a, int n) {
    if (n == 0) {
        return 1;
    }
    else {
        return a * potenza(a, n - 1);
    }
}
```
Provata: `potenza(2, 10)` dà 1024, `potenza(3, 4)` dà 81.
:::

::: esercizio medio Contare le cifre (slide 40)
Scrivi `int contaCifre(int n)`, ricorsiva, che ritorna quante cifre decimali ha `n`, per `n >= 0`. Attenzione: 0 ha una cifra.
::: soluzione
La riduzione toglie l'ultima cifra con `n / 10`. Il caso base è il numero di una cifra sola, non lo zero: così `contaCifre(0)` vale 1.
```c
int contaCifre(int n) {
    if (n < 10) {
        return 1;
    }
    else {
        return 1 + contaCifre(n / 10);
    }
}
```
Provata: 1 per 0 e per 7, 4 per 2026.
:::

::: esercizio medio Sommare le cifre (slide 40)
Scrivi `int sommaCifre(int n)`, ricorsiva, che ritorna la somma delle cifre decimali di `n`, per `n >= 0`.
::: soluzione
L'ultima cifra è `n % 10`, il resto del numero `n / 10`.
```c
int sommaCifre(int n) {
    if (n < 10) {
        return n;
    }
    else {
        return n % 10 + sommaCifre(n / 10);
    }
}
```
Provata: 10 per 2026, 27 per 999.
:::

::: esercizio medio Multipli in ordine decrescente
Scrivi `void multipliD(int n, const int m)` che stampa i primi `n` multipli non nulli di `m` dal più grande al più piccolo. Usa un solo `if`, senza `else`.
::: soluzione
La stampa va nel prologo. Con la condizione `n > 0` il caso base è il ramo che non c'è: quando `n` vale 0 la funzione non fa niente.
```c
void multipliD(int n, const int m) {
    if (n > 0) {
        printf("%d ", m * n);
        multipliD(n - 1, m);
    }
}
```
Provata: `multipliD(3, 4)` stampa `12 8 4`.
:::

::: esercizio esame Quante cifre pari, nello stile di `e2`
Scrivi una funzione `e2` che riceve un intero `n` e ritorna quante delle sue cifre decimali sono pari. Per i numeri negativi si considera il valore assoluto. `e2` è un involucro e chiama la ricorsiva `e2R`, senza cicli.
::: soluzione
È un conteggio: caso base il numero di una cifra, che vale 1 se la cifra è pari e 0 altrimenti; combinazione con la somma.
```c
int contaPariR(int n) {
    int questa = (n % 10) % 2 == 0 ? 1 : 0;
    if (n < 10) {
        return questa;
    }
    return questa + contaPariR(n / 10);
}

int contaPari(int n) {
    if (n < 0) {
        n = -n;
    }
    return contaPariR(n);
}
```
Qui le due funzioni si chiamano `contaPari` e `contaPariR` per non confonderle con quelle della sezione «Verso l'esame»: all'esame si chiamerebbero `e2` e `e2R`. Provata: 4 per 2026, dove le cifre sono tutte pari; 0 per 135; 1 per 0; 2 per −48.
:::

::: esercizio difficile Il massimo comun divisore con Euclide
L'algoritmo di Euclide dice che il massimo comun divisore di `a` e `b` è uguale a quello di `b` e del resto di `a` diviso `b`, e che con `b` uguale a 0 il risultato è `a`. Scrivi `int mcdR(int a, int b)` per `a >= 0` e `b >= 0`. Che cosa garantisce che la ricorsione termina?
::: soluzione
```c
int mcdR(int a, int b) {
    if (b == 0) {
        return a;
    }
    return mcdR(b, a % b);
}
```
Termina perché il secondo argomento diminuisce a ogni chiamata: `a % b` è sempre minore di `b`, e non può scendere sotto 0. Qui la combinazione non c'è: il risultato della chiamata ricorsiva viene restituito così com'è. Provata: `mcdR(84, 30)` dà 6, `mcdR(17, 5)` dà 1, `mcdR(0, 9)` dà 9.
:::

## Domande di ripasso

::: domanda Quali sono i due elementi di ogni funzione ricorsiva?
Il caso base, che ferma la catena e dà subito il risultato, e il passo induttivo, con la riduzione del problema e la combinazione dei risultati.
:::

::: domanda Che cosa succede nello stack durante una ricorsione?
Ogni chiamata crea un frame nuovo con i suoi parametri e le sue variabili locali. Lo stack cresce fino al caso base, poi i frame vengono tolti uno alla volta mentre i risultati risalgono.
:::

::: domanda Che differenza c'è tra prologo ed epilogo?
Il prologo è il codice prima della chiamata ricorsiva, eseguito scendendo; l'epilogo quello dopo, eseguito risalendo. La posizione del lavoro decide l'ordine in cui viene fatto.
:::

::: domanda Come si scrive un «per ogni» ricorsivo? E un «esiste»?
«Per ogni»: caso base `true`, e nel passo il test locale `&&` la chiamata. «Esiste»: caso base `false`, e nel passo il test locale `||` la chiamata.
:::

::: domanda A che cosa serve una funzione involucro?
A preparare la prima chiamata con gli indici giusti e a trattare i casi speciali una volta sola. Chi la usa vede un prototipo con i soli parametri che gli servono.
:::

::: domanda Quando una ricorsione è non lineare, e che cosa comporta?
Quando il passo fa più di una chiamata ricorsiva. Le chiamate formano un albero, e il loro numero può crescere molto in fretta, come per Fibonacci.
:::

## Glossario

```glossario
Funzione ricorsiva | Funzione che, per risolvere un problema, chiama sé stessa su un problema più piccolo.
Caso base | La condizione che ferma la catena delle chiamate; il risultato si calcola subito.
Passo induttivo | Il ramo che riduce il problema, fa la chiamata ricorsiva e combina i risultati.
Riduzione | La divisione del problema in una porzione minima e nel resto, affidato alla chiamata ricorsiva.
Combinazione | L'operazione che unisce il risultato locale con quello della chiamata ricorsiva.
Ricorsione lineare | Ricorsione in cui ogni chiamata ne genera al più un'altra: le chiamate formano una catena.
Ricorsione non lineare | Ricorsione in cui il passo fa più chiamate: le chiamate formano un albero.
Espansione, contrazione | Le due metà dell'esecuzione: le chiamate che scendono fino al caso base e i ritorni che risalgono.
Prologo, epilogo | Il codice prima e dopo la chiamata ricorsiva, eseguito scendendo e risalendo.
Profondità | Il numero di chiamate in corso nello stesso momento, al massimo.
Stack overflow | Errore durante l'esecuzione: lo stack ha superato la sua dimensione massima.
Funzione involucro | Funzione non ricorsiva che prepara la chiamata della ricorsiva e gestisce i casi speciali.
Parametro di contesto | Parametro che passa uguale da una chiamata all'altra e serve solo a calcolare il risultato.
```

## Checklist

```checklist
- So riconoscere caso base, riduzione e combinazione in una funzione ricorsiva.
- So scrivere il fattoriale ricorsivo e seguirne la catena di chiamate.
- So disegnare lo stack di una ricorsione in un istante dato.
- So dire che cosa stampa una funzione con la stampa nel prologo o nell'epilogo.
- So distinguere il parametro che controlla la ricorsione da quelli di contesto.
- So scrivere un «per ogni» e un «esiste» ricorsivi con && e ||.
- So spiegare a che cosa serve il cortocircuito in una ricorsione.
- So scrivere una funzione involucro per una funzione ricorsiva.
- So disegnare l'albero delle chiamate di fib e contare le chiamate.
- So scegliere il valore giusto per il caso base: 0, 1, true o false.
```

## Fonti

- Slide «Ricorsione. Risolvere problemi riducendo, affrontando un passo alla volta e delegando il resto» (10A_ricorsione), Programmazione I – Teoria, canale B, prof. Elvio Amparore, A.A. 2026/27: 58 pagine. Sul Moodle del corso sono nella settimana del 30 novembre.
- Tutti i programmi sono stati compilati con gcc 16.1 (`-Wall -Werror`) ed eseguiti; i messaggi di errore riportati sono quelli veri del compilatore. Il numero di chiamate di `fib` l'ho contato con un contatore. Le soluzioni degli esercizi delle slide 39 e 40, `esisteDivisoreR` e l'esercizio sul modello sono miei.
- [Raccolta di esercizi d'esame](https://github.com/DonFlammer/unito-informatica/blob/main/contesto_ai/PROG1/esercizi_esame.md): forma dell'esercizio ricorsivo, con involucro e funzione ricorsiva.
