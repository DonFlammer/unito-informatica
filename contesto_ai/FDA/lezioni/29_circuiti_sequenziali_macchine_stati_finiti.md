---
corso: FDA
lezione: "29"
titolo: "Circuiti sequenziali e macchine a stati finiti"
docenti: Stefano Berardi
sopratitolo: Canale B · Lezione 29 · Libro, parte 2, §12.1
descrizione: >-
  Appunti della lezione 29 di Fondamenti dell'Informatica (canale B): circuiti combinatori e sequenziali, il ritardo
  unitario, il sommatore seriale, la definizione di macchina a stati finiti con funzione di transizione e funzione di
  uscita, il diagramma di transizione, stringhe di ingresso e di uscita, il sommatore seriale e il flip-flop SR come
  macchine a stati finiti, e il quiz delle simulazioni d'esame sulla macchina con quattro stati.
lede: >-
  Un circuito combinatorio risponde solo a quello che riceve adesso. Un circuito sequenziale ricorda: la sua risposta
  dipende anche da quello che è successo prima. La macchina a stati finiti è il modo di descrivere questo ricordo con
  un numero finito di situazioni, gli stati, e una tabella che dice come si passa dall'una all'altra.
materiale: libro
scheda:
  Libro: Johnsonbaugh, parte 2, §12.1
  Docente: Stefano Berardi · canale B · A.A. 2026/27
  Lezione: prevista per giovedì 10/12, 9–11
  Tempo di studio: 2 ore
fonte: >-
  Diario delle lezioni del canale B (lezione 30 del docente); risposte ufficiali alle domande di ripasso e agli
  esercizi del §12.1 e all'autoverifica del capitolo 12 (appendice pubblicata sul Moodle del canale A); simulazioni
  d'esame 1 e 2 del 2023/24, quiz sulla macchina a stati finiti e sul flip-flop
appunti_html: appunti/FDA/29_circuiti_sequenziali_macchine_stati_finiti.html
genera_html: true
---

## In breve

- Un circuito è **combinatorio** se l'uscita dipende solo dagli ingressi di adesso, **sequenziale** se dipende anche dalla storia passata. Il ricordo della storia è lo **stato**.
- Il **ritardo unitario** restituisce al tempo $t$ il bit ricevuto al tempo $t - 1$. Con un sommatore completo e un ritardo per il riporto si costruisce il **sommatore seriale**.
- Una **macchina a stati finiti** è fatta di sei cose: simboli di ingresso, simboli di uscita, stati, una funzione che dà lo stato successivo, una funzione che dà l'uscita, uno stato iniziale.
- Il **diagramma di transizione** ha un cerchio per stato e una freccia per ogni coppia stato-ingresso, con l'etichetta `ingresso/uscita`.
- Con una **stringa di ingresso** la macchina produce una stringa di uscita della stessa lunghezza: si segue una freccia per simbolo.
- Il **flip-flop SR** è la macchina a stati finiti che ricorda un bit: due stati, e tre ingressi che dicono «metti a 1», «metti a 0», «tieni».

> [!CANALI]
> **Canale B.** È la lezione 30 del docente, la 29 di questi appunti, prevista per giovedì 10/12, dalle 9 alle 11. L'ho scritta **prima** della lezione, sul diario che il docente ha pubblicato in anticipo: «Sezione 12.1 Circuiti sequenziali e macchine a stati finiti. Flip-Flop come implementazione della macchina a stati finiti per la memoria di 1 bit». Se in aula va diversamente, la aggiorno. Servono i circuiti combinatori della [lezione 24](24_circuiti_combinatori_algebre_boole.html), le stringhe della [lezione 22](22_funzioni_sequenze_stringhe.html) e il flip-flop della [lezione 01](01_bit_porte_esadecimale.html), dove era costruito con le porte logiche.
>
> **Le lezioni prima di questa.** Il semisommatore e il sommatore completo, che qui servono per il sommatore seriale, sono nella [lezione 27](27_sommatori_alu.html); le porte NAND e NOR nella [lezione 26](26_forme_normali_porte_complete.html).
>
> **Canali A e C.** Il libro e l'esame sono gli stessi. Il canale A (Cardone) segue le proprie note; l'ordine degli argomenti può essere diverso.
>
> **Che cosa ho usato.** Il libro Pearson non ce l'ho. Le definizioni vengono dalle risposte ufficiali alle domande di ripasso del §12.1, che le riportano per intero; i numeri degli esempi del libro non li conosco, e gli esempi di questa lezione sono un esercizio del libro di cui l'appendice dà la soluzione e altri scelti da me. Tutte le tabelle e le stringhe di uscita sono controllate con un programma.

## Circuiti che ricordano

Premi il tasto di una calcolatrice e sul visore compare una cifra: quello che vedi dipende dal tasto premuto adesso **e** dai tasti premuti prima. Un distributore accetta un'altra moneta oppure consegna il caffè a seconda di quanto è già stato inserito. Sono sistemi con una memoria.

I circuiti della [lezione 24](24_circuiti_combinatori_algebre_boole.html) non ne hanno: sono **combinatori**. L'uscita è una funzione degli ingressi di quel momento, e con gli stessi ingressi danno sempre la stessa uscita.

> [!DEF] Circuito combinatorio e circuito sequenziale
> Un circuito è **combinatorio** se la sua uscita dipende solo dai valori degli ingressi in quel momento. È **sequenziale** se l'uscita dipende dagli ingressi e dallo **stato** del circuito, cioè da quello che è successo prima.

**Come si legge.** In uno schema la differenza si vede: in un circuito sequenziale c'è almeno un filo che torna indietro, dall'uscita di una porta all'ingresso di una porta precedente. È quel filo che tiene il ricordo. Le simulazioni d'esame lo chiedono così: «Il circuito considerato è combinatorio? È sequenziale?». Il flip-flop della [lezione 01](01_bit_porte_esadecimale.html), con le due uscite incrociate, è sequenziale.

Nei circuiti sequenziali il tempo va a scatti, scanditi da un orologio: $t = 0, 1, 2, \dots$ A ogni scatto il circuito legge gli ingressi, produce un'uscita e, se serve, cambia stato.

Il componente più piccolo con memoria:

> [!DEF] Ritardo unitario (libro, §12.1, domanda di ripasso 1)
> Un **ritardo unitario** riceve in ingresso al tempo $t$ un bit $x_t$ e dà in uscita $x_{t-1}$, il bit che aveva ricevuto al tempo $t - 1$.

**Come si legge.** È una scatola che tiene un bit per uno scatto: quello che entra adesso esce al prossimo giro. Con la sequenza di ingressi 1, 0, 1, 1 le uscite sono, dal secondo scatto, 1, 0, 1.

::: prova Un circuito ha due ingressi, una porta AND e una porta NOT, e nessun filo torna indietro. È combinatorio o sequenziale?
Combinatorio: senza fili che tornano indietro l'uscita dipende solo dagli ingressi di quel momento.
:::

> [!RICORDA]
> - Combinatorio: uscita = funzione degli ingressi di adesso.
> - Sequenziale: uscita = funzione degli ingressi e dello stato.
> - Ritardo unitario: esce al tempo $t$ quello che è entrato al tempo $t - 1$.

## Il sommatore seriale

Due numeri binari si sommano come in colonna: una coppia di cifre alla volta, da destra, portandosi dietro il riporto. Il **sommatore seriale** fa proprio questo. Riceve i due numeri un bit alla volta, a partire dai bit meno significativi, e a ogni scatto emette un bit della somma.

Dentro ci sono due pezzi: un sommatore completo, che è combinatorio e somma tre bit dando una cifra e un riporto, e un ritardo unitario, che tiene il riporto fino allo scatto dopo.

```grafico
titolo: Lo schema del sommatore seriale. Il sommatore completo riceve i due bit di questo scatto e il riporto dello scatto prima; dà il bit della somma e un riporto nuovo, che passa nel ritardo e torna in ingresso al prossimo scatto. Il filo che torna indietro è quello che rende il circuito sequenziale
x: 0 10
y: 0.4 6.2
assi: no
griglia: no
poligono: 3.2 2.6 6.8 2.6 6.8 5.0 3.2 5.0 | blu | pieno
testo: 5 4.15 | blu | "sommatore"
testo: 5 3.45 | blu | "completo"
freccia: 1.4 4.5 3.15 4.5 | grigio
testo: 0.8 4.5 | grigio | "x"
freccia: 1.4 3.8 3.15 3.8 | grigio
testo: 0.8 3.8 | grigio | "y"
freccia: 6.8 4.3 8.6 4.3 | verde
testo: 9.2 4.3 | verde | "s"
poligono: 3.9 0.8 6.1 0.8 6.1 1.7 3.9 1.7 | ambra | pieno
testo: 5 1.25 | ambra | "ritardo"
segmento: 6.8 3.2 7.8 3.2 | ambra
segmento: 7.8 3.2 7.8 1.25 | ambra
freccia: 7.8 1.25 6.15 1.25 | ambra
segmento: 3.9 1.25 2.2 1.25 | ambra
segmento: 2.2 1.25 2.2 3.1 | ambra
freccia: 2.2 3.1 3.15 3.1 | ambra
testo: 8.9 2.2 | ambra | "riporto"
testo: 5 5.65 | grigio | "un bit di x e uno di y per scatto"
```

Un esempio: $0110 + 0111$, cioè 6 più 7. I bit entrano da destra.

| Scatto | bit di $x$ | bit di $y$ | riporto in ingresso | bit della somma | riporto in uscita |
|---|---|---|---|---|---|
| 0 | 0 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 0 | 0 | 1 |
| 2 | 1 | 1 | 1 | 1 | 1 |
| 3 | 0 | 0 | 1 | 1 | 0 |

I bit della somma escono nell'ordine 1, 0, 1, 1, dal meno significativo: il numero è $1101$, cioè 13.

Allo scatto 1 e allo scatto 2 il circuito riceve **gli stessi ingressi**, 1 e 1, e risponde in modo diverso: prima 0 e poi 1. La differenza la fa il riporto che ha in memoria. Un circuito combinatorio non potrebbe.

::: prova Fai la tabella del sommatore seriale per $011 + 011$. Quali bit escono, e in che ordine?
Scatto 0: 1 e 1, riporto 0: somma 0, riporto 1. Scatto 1: 1 e 1, riporto 1: somma 1, riporto 1. Scatto 2: 0 e 0, riporto 1: somma 1, riporto 0. Escono 0, 1, 1: il numero è $110$, cioè 6.
:::

> [!RICORDA]
> - Sommatore seriale: un sommatore completo più un ritardo per il riporto.
> - Stessi ingressi, uscite diverse: dipende dal riporto ricordato.

## La macchina a stati finiti

Per descrivere il sommatore seriale non servono i fili. Basta sapere tre cose: in quali situazioni può trovarsi, qui «ho un riporto» e «non ho un riporto»; che cosa emette in ogni situazione per ogni ingresso; in quale situazione passa. È questo il modello.

> [!DEF] Macchina a stati finiti (libro, §12.1, domanda di ripasso 3)
> Una **macchina a stati finiti** $M = (I, O, S, f, g, \sigma)$ è fatta di:
>
> - un insieme finito $I$ di **simboli di ingresso**;
> - un insieme finito $O$ di **simboli di uscita**;
> - un insieme finito $S$ di **stati**;
> - una **funzione di stato successivo** $f$ da $S \times I$ in $S$;
> - una **funzione di uscita** $g$ da $S \times I$ in $O$;
> - uno **stato iniziale** $\sigma$, che è un elemento di $S$.

**Come si legge.** La macchina è sempre in uno stato. Quando arriva un simbolo di ingresso guarda la coppia (stato in cui si trova, simbolo arrivato): la funzione $g$ dice che cosa emettere, la funzione $f$ dice in quale stato andare. Tutte e due sono funzioni su $S \times I$: per **ogni** stato e **ogni** simbolo c'è una risposta, e una sola. «Finiti» si riferisce al numero di stati: la memoria della macchina è limitata.

Un esempio, che è l'esercizio 6 del §12.1: $I = \{a, b\}$, $O = \{0, 1\}$, $S = \{\sigma_0, \sigma_1\}$, stato iniziale $\sigma_0$. Le due funzioni si scrivono in una tabella, con una riga per stato:

| Stato | $f$ con `a` | $f$ con `b` | $g$ con `a` | $g$ con `b` |
|---|---|---|---|---|
| $\sigma_0$ | $\sigma_1$ | $\sigma_0$ | 0 | 1 |
| $\sigma_1$ | $\sigma_1$ | $\sigma_1$ | 1 | 1 |

La prima riga si legge: «nello stato $\sigma_0$, se arriva `a` vado in $\sigma_1$ ed emetto 0; se arriva `b` resto in $\sigma_0$ ed emetto 1».

::: prova Nella macchina della tabella, quanto valgono $f(\sigma_1, b)$ e $g(\sigma_0, a)$? Da quante caselle è fatta la tabella di una macchina con 4 stati e 3 simboli di ingresso?
$f(\sigma_1, b) = \sigma_1$ e $g(\sigma_0, a) = 0$. Con 4 stati e 3 simboli le coppie sono 12: dodici caselle per $f$ e dodici per $g$.
:::

> [!RICORDA]
> - Sei componenti: $I$, $O$, $S$, $f$, $g$, $\sigma$.
> - $f$ dà lo stato successivo, $g$ l'uscita; tutte e due dipendono da stato e ingresso.
> - Per ogni coppia stato-ingresso c'è esattamente una riga di risposta.

## Il diagramma di transizione

La stessa macchina si disegna, e disegnata si legge meglio.

> [!DEF] Diagramma di transizione (libro, §12.1, domanda di ripasso 4)
> Il **diagramma di transizione** di una macchina a stati finiti è un grafo orientato che ha per vertici gli stati. Una freccia senza partenza indica lo stato iniziale. C'è una freccia da $\sigma_1$ a $\sigma_2$ se esiste un ingresso $i$ con $f(\sigma_1, i) = \sigma_2$; se $g(\sigma_1, i) = o$, la freccia ha l'etichetta $i/o$.

**Come si legge.** Un cerchio per stato. Da ogni cerchio parte una freccia per ogni simbolo di ingresso: l'etichetta `a/0` vuol dire «se arriva `a`, emetto 0 e seguo questa freccia». Una freccia che torna sullo stesso cerchio, un cappio, vuol dire che lo stato non cambia. Due frecce con la stessa partenza e lo stesso arrivo si possono disegnare come una sola con due etichette.

```grafico
titolo: Il diagramma della macchina dell'esempio. La freccia rossa indica lo stato iniziale $\sigma_0$. Su ogni freccia c'è `ingresso/uscita`: da $\sigma_0$ con `a` si emette 0 e si passa in $\sigma_1$; con `b` si emette 1 e si resta dove si è. Da $\sigma_1$ non si esce più
x: 0 10
y: 0.6 4.6
assi: no
griglia: no
cerchio: 2.8 2.6 0.55 | blu
testo: 2.8 2.6 | blu | "σ0"
cerchio: 7.2 2.6 0.55 | blu
testo: 7.2 2.6 | blu | "σ1"
freccia: 1.5 2.6 2.21 2.6 | accento
freccia: 3.35 2.6 6.61 2.6 | grigio
testo: 4.98 2.94 | grigio | "a/0"
arco: 2.8 3.39 0.36 -1.1 4.24 | grigio
freccia: 2.5 3.19 2.64 3.07 | grigio
testo: 2.8 4.05 | grigio | "b/1"
arco: 7.2 3.39 0.36 -1.1 4.24 | grigio
freccia: 6.9 3.19 7.04 3.07 | grigio
testo: 7.2 4.05 | grigio | "a/1"
arco: 7.2 1.81 0.36 2.04 7.38 | grigio
freccia: 6.9 2.01 7.04 2.13 | grigio
testo: 7.2 1.15 | grigio | "b/1"
```

Per controllare un diagramma: da **ogni** stato deve partire **una e una sola** freccia per ogni simbolo di ingresso. Qui i simboli sono due, e da ogni cerchio partono due frecce.

::: prova Dal diagramma, ricostruisci la riga di $\sigma_1$ della tabella.
I due cappi di $\sigma_1$ hanno le etichette `a/1` e `b/1`: con `a` resta in $\sigma_1$ ed emette 1, con `b` resta in $\sigma_1$ ed emette 1.
:::

> [!RICORDA]
> - Cerchi = stati; freccia entrante senza partenza = stato iniziale.
> - Etichetta `ingresso/uscita`.
> - Da ogni stato, una freccia per ogni simbolo di ingresso.

## Stringhe di ingresso e di uscita

Una macchina non riceve un simbolo solo: ne riceve una fila, una **stringa di ingresso**. A ogni simbolo emette un simbolo di uscita, e alla fine ha prodotto una **stringa di uscita** lunga quanto quella di ingresso.

Si procede così: si parte dallo stato iniziale; per ogni simbolo, nell'ordine, si scrive l'uscita e ci si sposta nello stato successivo.

**Esempio svolto.** La macchina di prima riceve `bbab`.

| Passo | Stato | Ingresso | Uscita | Stato successivo |
|---|---|---|---|---|
| 1 | $\sigma_0$ | `b` | 1 | $\sigma_0$ |
| 2 | $\sigma_0$ | `b` | 1 | $\sigma_0$ |
| 3 | $\sigma_0$ | `a` | 0 | $\sigma_1$ |
| 4 | $\sigma_1$ | `b` | 1 | $\sigma_1$ |

La stringa di uscita è `1101`.

Che cosa fa questa macchina? Emette 1 a ogni simbolo, tranne una volta: alla **prima** `a` emette 0. Lo stato $\sigma_0$ vuol dire «non ho ancora visto una `a`», lo stato $\sigma_1$ «ne ho già vista una». Dare un significato a parole a ogni stato è il modo per capire una macchina, e anche per progettarne una.

Altre prove: con `abba` l'uscita è `0111`; con `bbbb` è `1111`, perché la `a` non arriva mai.

::: prova Che cosa emette la macchina con la stringa `bab`? In quale stato si trova alla fine?
`101`. Parte da $\sigma_0$: con `b` emette 1 e resta; con `a` emette 0 e va in $\sigma_1$; con `b` emette 1 e resta in $\sigma_1$.
:::

> [!RICORDA]
> - Una stringa di ingresso di $n$ simboli dà una stringa di uscita di $n$ simboli.
> - Per ogni simbolo: prima l'uscita, poi il cambio di stato.
> - Ogni stato ha un significato: «che cosa ricordo di quello che ho visto».

## Il sommatore seriale come macchina

Il sommatore seriale deve ricordare una cosa sola, il riporto. Due stati bastano:

- `NC`: non c'è riporto (dall'inglese *no carry*). È lo stato iniziale;
- `C`: c'è un riporto.

I simboli di ingresso sono le coppie di bit che arrivano a ogni scatto: `00`, `01`, `10`, `11`. I simboli di uscita sono 0 e 1.

| Stato | con `00` | con `01` | con `10` | con `11` |
|---|---|---|---|---|
| `NC` | resta in `NC`, emette 0 | resta in `NC`, emette 1 | resta in `NC`, emette 1 | va in `C`, emette 0 |
| `C` | va in `NC`, emette 1 | resta in `C`, emette 0 | resta in `C`, emette 0 | resta in `C`, emette 1 |

Ogni casella è una somma di tre bit: i due dell'ingresso più il riporto, che vale 0 in `NC` e 1 in `C`. La cifra delle unità è l'uscita; se il totale è 2 o 3, lo stato successivo è `C`.

```grafico
titolo: Il sommatore seriale come macchina a stati finiti. `NC` è «nessun riporto», `C` è «c'è un riporto». Le etichette sono `coppia di bit/bit della somma`: si cambia stato solo con `11` partendo da `NC` e con `00` partendo da `C`
x: 0 10
y: 0.6 5.4
assi: no
griglia: no
cerchio: 2.8 3 0.55 | blu
testo: 2.8 3 | blu | "NC"
cerchio: 7.2 3 0.55 | blu
testo: 7.2 3 | blu | "C"
freccia: 1.5 3 2.21 3 | accento
freccia: 3.3 3.22 6.66 3.22 | grigio
testo: 4.98 3.56 | grigio | "11/0"
freccia: 6.7 2.78 3.34 2.78 | grigio
testo: 5.02 2.44 | grigio | "00/1"
arco: 2.8 3.79 0.36 -1.1 4.24 | grigio
freccia: 2.5 3.59 2.64 3.47 | grigio
testo: 2.8 4.45 | grigio | "00/0"
arco: 2.8 2.21 0.36 2.04 7.38 | grigio
freccia: 2.5 2.41 2.64 2.53 | grigio
testo: 2.8 1.55 | grigio | "01/1, 10/1"
arco: 7.2 3.79 0.36 -1.1 4.24 | grigio
freccia: 6.9 3.59 7.04 3.47 | grigio
testo: 7.2 4.45 | grigio | "11/1"
arco: 7.2 2.21 0.36 2.04 7.38 | grigio
freccia: 6.9 2.41 7.04 2.53 | grigio
testo: 7.2 1.55 | grigio | "01/0, 10/0"
```

Con $0110 + 0111$ le coppie, lette da destra, sono `01`, `11`, `11`, `00`. La macchina emette 1, 0, 1, 1 e passa per gli stati `NC`, `NC`, `C`, `C`, `NC`: sono i numeri della tabella del sommatore.

::: prova La macchina è nello stato `C` e riceve `00`. Che cosa emette, e perché cambia stato?
Emette 1 e va in `NC`: la somma è $0 + 0 + 1 = 1$, la cifra è 1 e non c'è un riporto nuovo.
:::

> [!RICORDA]
> - Sommatore seriale: stati `NC` e `C`, ingressi le coppie di bit, uscita un bit.
> - Lo stato è il riporto.

## Il flip-flop SR: un bit di memoria

Il flip-flop è il circuito che tiene un bit. Ha due ingressi, $S$ (*set*, «metti a 1») e $R$ (*reset*, «metti a 0»), e un'uscita $Q$.

> [!DEF] Flip-flop SR (libro, §12.1, domanda di ripasso 5)
> Il **flip-flop SR** è definito dalla tabella:
>
> | $S$ | $R$ | $Q$ |
> |---|---|---|
> | 1 | 1 | non ammesso |
> | 1 | 0 | 1 |
> | 0 | 1 | 0 |
> | 0 | 0 | 1 se l'ultimo a valere 1 è stato $S$; 0 se è stato $R$ |

**Come si legge.** Con $S = 1$ l'uscita diventa 1; con $R = 1$ diventa 0; con tutti e due a 0 l'uscita **resta com'era**. È l'ultima riga a fare la memoria: per sapere l'uscita non bastano gli ingressi di adesso, serve sapere quale dei due è stato messo a 1 per ultimo. Tutti e due a 1 insieme non si usa.

L'ultima riga dice già quali sono gli stati: «l'ultimo a valere 1 è stato $S$», cioè $Q = 1$, e «l'ultimo a valere 1 è stato $R$», cioè $Q = 0$. Il flip-flop è una macchina a stati finiti:

- simboli di ingresso: le coppie $SR$ ammesse, `10`, `01` e `00`;
- simboli di uscita: 0 e 1;
- stati: `Q=0` e `Q=1`;
- uscita: il valore di $Q$ dopo l'ingresso.

| Stato | con `10` (set) | con `01` (reset) | con `00` (tieni) |
|---|---|---|---|
| `Q=0` | va in `Q=1`, emette 1 | resta in `Q=0`, emette 0 | resta in `Q=0`, emette 0 |
| `Q=1` | resta in `Q=1`, emette 1 | va in `Q=0`, emette 0 | resta in `Q=1`, emette 1 |

```grafico
titolo: Il flip-flop SR come macchina a stati finiti. Le etichette sono `SR/Q`. Il set `10` porta nello stato di destra, il reset `01` in quello di sinistra; con `00` si resta dove si è, e l'uscita è il bit ricordato
x: 0 10
y: 0.6 5.4
assi: no
griglia: no
cerchio: 2.8 3 0.62 | blu
testo: 2.8 3 | blu | "Q=0"
cerchio: 7.2 3 0.62 | blu
testo: 7.2 3 | blu | "Q=1"
freccia: 1.43 3 2.14 3 | accento
freccia: 3.38 3.22 6.58 3.22 | grigio
testo: 4.98 3.56 | grigio | "10/1"
freccia: 6.62 2.78 3.42 2.78 | grigio
testo: 5.02 2.44 | grigio | "01/0"
arco: 2.8 3.86 0.36 -1.1 4.24 | grigio
freccia: 2.5 3.66 2.64 3.54 | grigio
testo: 2.8 4.52 | grigio | "00/0"
arco: 2.8 2.14 0.36 2.04 7.38 | grigio
freccia: 2.5 2.34 2.64 2.46 | grigio
testo: 2.8 1.48 | grigio | "01/0"
arco: 7.2 3.86 0.36 -1.1 4.24 | grigio
freccia: 6.9 3.66 7.04 3.54 | grigio
testo: 7.2 4.52 | grigio | "00/1"
arco: 7.2 2.14 0.36 2.04 7.38 | grigio
freccia: 6.9 2.34 7.04 2.46 | grigio
testo: 7.2 1.48 | grigio | "10/1"
```

È la frase del diario: il flip-flop come implementazione della macchina a stati finiti per la memoria di 1 bit. La macchina, cioè la tabella, dice **che cosa** deve fare una memoria di un bit. Il flip-flop della [lezione 01](01_bit_porte_esadecimale.html), con le sue porte e i due fili incrociati, è un circuito che lo fa.

Un esempio: partendo da `Q=0`, la sequenza di ingressi `00`, `10`, `00`, `00`, `01`, `00`, `10` dà le uscite 0, 1, 1, 1, 0, 0, 1. Dopo il set l'uscita resta 1 per due scatti di «tieni»; dopo il reset resta 0.

Nelle simulazioni d'esame il flip-flop compare come circuito: «Se nell'ingresso alto mettiamo 1 e in quello basso zero, su quale valore si stabilizzerà l'output?». Lì la risposta dipende da come è disegnato, cioè da quale dei due ingressi fa da set; quella domanda è svolta nella [lezione 05](05_esercizi_circuiti_rappresentazioni.html). Le due risposte che non dipendono dal disegno: il circuito **non** è combinatorio, **è** sequenziale.

::: prova Un flip-flop SR è nello stato `Q=1` e riceve `01`, poi `00`, poi `00`. Quali sono le uscite e lo stato finale?
0, 0, 0, e lo stato finale è `Q=0`: il reset porta a 0, e i due «tieni» lo lasciano lì.
:::

> [!RICORDA]
> - Flip-flop SR: `10` mette a 1, `01` mette a 0, `00` tiene, `11` non ammesso.
> - Come macchina: due stati, `Q=0` e `Q=1`.
> - È un circuito sequenziale: l'uscita dipende dall'ultimo set o reset.

## I simboli di questa lezione

| Simbolo | Si legge | Vuol dire | Esempio |
|---|---|---|---|
| $x_t$ | «x con t» | il bit in ingresso al tempo $t$ | il ritardo dà $x_{t-1}$ |
| $M = (I, O, S, f, g, \sigma)$ | «emme» | una macchina a stati finiti con le sue sei componenti | la macchina dell'esercizio 6 |
| $I$, $O$, $S$ | «i», «o», «esse» | simboli di ingresso, simboli di uscita, stati | $\{a, b\}$, $\{0, 1\}$, $\{\sigma_0, \sigma_1\}$ |
| $f(\sigma, i)$ | «effe di sigma, i» | lo stato successivo | $f(\sigma_0, a) = \sigma_1$ |
| $g(\sigma, i)$ | «gi di sigma, i» | il simbolo emesso | $g(\sigma_0, a) = 0$ |
| $\sigma$ | «sigma» | lo stato iniziale; con un indice, uno stato | $\sigma_0$ |
| `a/0` | «a barra zero» | etichetta di una freccia: ingresso `a`, uscita 0 | nel diagramma |
| $S$, $R$, $Q$ | «esse», «erre», «cu» | set, reset e uscita del flip-flop | `10` porta $Q$ a 1 |

## Verso l'esame

L'esame è un quiz su Moodle con nove domande a risposta chiusa. Nelle simulazioni del 2023/24 su questi argomenti ce ne sono due: una sulla macchina a stati finiti disegnata, che è qui sotto, e una sul flip-flop come circuito. Quello che viene chiesto:

1. **eseguire una macchina** su una stringa di ingresso e dare la stringa di uscita;
2. dire se una certa stringa di uscita **può essere prodotta**, cercando un percorso nel diagramma;
3. riconoscere un circuito **combinatorio** da uno **sequenziale**;
4. dire se una macchina **è un automa**, che è l'argomento della [lezione 30](30_automi_linguaggi_grammatiche.html).

### Una domanda d'esame, letta insieme

*Simulazione d'esame 1 del 2023/24.* «Rispondere alle domande sulla macchina a stati finiti M disegnata in Figura. La macchina in Figura può generare l'output 0001? Selezionare l'output generato dalla macchina quando in input gli viene sottoposto `aabbcca`. La macchina in Figura può generare l'output 0101? La macchina in Figura è un automa a stati finiti?»

```grafico
titolo: La macchina M della simulazione d'esame, ridisegnata. Lo stato iniziale è `B`. I simboli di ingresso sono `a`, `b` e `c`; quelli di uscita 0, 1 e 2. Da `B` le frecce `b/0` e `c/0` vanno tutte e due in `D`
x: 0 10
y: 0.2 7.3
assi: no
griglia: no
cerchio: 2.3 5.6 0.55 | blu
testo: 2.3 5.6 | blu | "A"
cerchio: 7.7 5.6 0.55 | blu
testo: 7.7 5.6 | blu | "B"
cerchio: 2.3 1.9 0.55 | blu
testo: 2.3 1.9 | blu | "C"
cerchio: 7.7 1.9 0.55 | blu
testo: 7.7 1.9 | blu | "D"
freccia: 9 5.6 8.29 5.6 | accento
freccia: 2.8 5.82 7.16 5.82 | grigio
testo: 4.98 6.16 | grigio | "a/1"
freccia: 7.2 5.38 2.84 5.38 | grigio
testo: 5.02 5.04 | grigio | "a/2"
freccia: 2.52 5.1 2.52 2.44 | grigio
testo: 2.86 3.77 | grigio | "c/2"
freccia: 2.08 2.4 2.08 5.06 | grigio
testo: 1.74 3.73 | grigio | "a/0"
freccia: 7.69 5.05 7.69 2.49 | grigio
testo: 7.69 3.77 | grigio | "b/0, c/0"
freccia: 2.8 2.12 7.16 2.12 | grigio
testo: 4.98 2.46 | grigio | "c/2"
freccia: 7.2 1.68 2.84 1.68 | grigio
testo: 5.02 1.34 | grigio | "b/2"
freccia: 7.24 2.2 2.78 5.26 | grigio
testo: 4.78 3.4 | grigio | "c/0"
arco: 2.3 6.39 0.36 -1.1 4.24 | grigio
freccia: 2 6.19 2.14 6.07 | grigio
testo: 2.3 7.05 | grigio | "b/0"
arco: 2.3 1.11 0.36 2.04 7.38 | grigio
freccia: 2 1.31 2.14 1.43 | grigio
testo: 2.3 0.45 | grigio | "b/1"
arco: 7.7 1.11 0.36 2.04 7.38 | grigio
freccia: 7.4 1.31 7.54 1.43 | grigio
testo: 7.7 0.45 | grigio | "a/2"
```

La tabella, letta dal diagramma. Lo stato iniziale è `B`.

| Stato | con `a` | con `b` | con `c` |
|---|---|---|---|
| `A` | va in `B`, emette 1 | resta in `A`, emette 0 | va in `C`, emette 2 |
| `B` | va in `A`, emette 2 | va in `D`, emette 0 | va in `D`, emette 0 |
| `C` | va in `A`, emette 0 | resta in `C`, emette 1 | va in `D`, emette 2 |
| `D` | resta in `D`, emette 2 | va in `C`, emette 2 | va in `A`, emette 0 |

**L'output con `aabbcca`.** Si parte da `B` e si segue una freccia per simbolo:

| Passo | Stato | Ingresso | Uscita | Stato successivo |
|---|---|---|---|---|
| 1 | `B` | `a` | 2 | `A` |
| 2 | `A` | `a` | 1 | `B` |
| 3 | `B` | `b` | 0 | `D` |
| 4 | `D` | `b` | 2 | `C` |
| 5 | `C` | `c` | 2 | `D` |
| 6 | `D` | `c` | 0 | `A` |
| 7 | `A` | `a` | 1 | `B` |

L'output è `2102201`.

**Può generare 0001?** Qui l'ingresso non è dato: va cercato un percorso che parte da `B` ed emette 0, 0, 0, 1. Da `B` emettono 0 le frecce `b` e `c`, tutte e due verso `D`. Da `D` emette 0 solo `c`, verso `A`. Da `A` emette 0 il cappio `b`. Da `A` emette 1 la freccia `a`. Quindi **sì**: con l'ingresso `bcba`.

**Può generare 0101?** Il primo 0 porta per forza in `D`. Da `D` le uscite possibili sono 2, 2 e 0: un 1 non esce mai. Quindi **no**.

**È un automa a stati finiti?** **No.** Un automa è una macchina con uscite solo 0 e 1, in cui l'uscita dipende solo dallo stato in cui si arriva. Qui i simboli di uscita sono tre, 0, 1 e 2; e in `A`, per esempio, arrivano frecce con uscite diverse.

Le tre risposte coincidono con quelle segnate nella copia svolta che ho; le ho ricontrollate con un programma che prova tutte le stringhe di ingresso di quattro simboli.

> [!METODO] Eseguire una macchina a stati finiti
> 1. Trova lo stato iniziale: la freccia che entra senza partire da un cerchio.
> 2. Se il diagramma è intricato, ricopialo in una tabella: una riga per stato, una colonna per simbolo.
> 3. Per ogni simbolo dell'ingresso scrivi una riga: stato, ingresso, uscita, stato successivo.
> 4. La stringa di uscita è la colonna delle uscite, letta dall'alto.
> 5. Per «può generare questo output?»: parti dallo stato iniziale e, per ogni simbolo di uscita, guarda quali frecce lo emettono. Se a un certo punto non ce n'è nessuna in nessuno dei percorsi aperti, la risposta è no.

### Errori da evitare

- Partire dallo stato disegnato per primo, o da quello con la lettera `A`, invece che dallo stato iniziale.
- Leggere l'etichetta al contrario: in `a/1` l'ingresso è `a` e l'uscita è 1.
- Emettere l'uscita dello stato di arrivo invece di quella della freccia che si percorre.
- Confondere la direzione di due frecce parallele tra gli stessi due stati.
- Rispondere «combinatorio» per un circuito con un filo che torna indietro.

## Quiz

```quiz
D: Quale di queste descrizioni è quella di un circuito sequenziale?
+ l'uscita dipende dagli ingressi e da quello che è successo prima
- l'uscita dipende solo dagli ingressi di quel momento
- il circuito ha più di una porta logica
- il circuito ha più di un'uscita
- il circuito contiene almeno una porta NOT
= Sequenziale vuol dire con memoria: conta anche la storia. La più insidiosa è «l'uscita dipende solo dagli ingressi di quel momento», che è la definizione di circuito combinatorio.

D: Una macchina a stati finiti ha 3 stati e 2 simboli di ingresso. Quante frecce ha il suo diagramma di transizione, contando separatamente quelle con etichette diverse?
N: 6
= Una per ogni coppia stato-ingresso: 3 per 2.

D: La macchina con stati $\sigma_0$ e $\sigma_1$ di questa lezione riceve la stringa `abba`. Qual è la stringa di uscita?
+ `0111`
- `1101`
- `0110`
- `1111`
- `0000`
= La prima `a` fa emettere 0 e porta in $\sigma_1$, da dove ogni simbolo fa emettere 1. La più insidiosa è `0110`: tratta la seconda `a` come la prima, ma dopo la prima `a` la macchina non torna più in $\sigma_0$.

D: Nel sommatore seriale visto come macchina, in quale stato si va e che cosa si emette dallo stato `C` con l'ingresso `01`?
+ si resta in `C` e si emette 0
- si va in `NC` e si emette 1
- si resta in `C` e si emette 1
- si va in `NC` e si emette 0
- si resta in `C` e non si emette niente
= $0 + 1 + 1$ di riporto fa 2: cifra 0, riporto 1. La più insidiosa è «si va in `NC` e si emette 1»: è quello che succede se ci si dimentica il riporto in memoria.

D: Un flip-flop SR riceve, nell'ordine, `10`, `00`, `00`. Quanto vale l'uscita $Q$ alla fine?
N: 1
= Il set porta $Q$ a 1, e con `00` l'uscita resta com'era.

D: (Simulazione d'esame 1 del 2023/24.) Nella macchina con gli stati `A`, `B`, `C`, `D` della sezione «Verso l'esame», qual è l'output con l'ingresso `aabbcca`?
+ `2102201`
- `1200222`
- `2100221`
- `2102210`
- `0102201`
= Si parte da `B`: `a` emette 2 e porta in `A`, `a` emette 1 e riporta in `B`, e così via. La più insidiosa è `1200222`: è quello che si ottiene partendo da `A` invece che dallo stato iniziale `B`.

D: (Simulazione d'esame 1 del 2023/24.) La stessa macchina può generare l'output `0101`?
+ no: dopo il primo 0 si è nello stato `D`, da cui non esce mai un 1
- sì, con l'ingresso `baba`
- sì, con l'ingresso `bcba`
- no, perché la macchina non emette mai il simbolo 1
- no, perché le stringhe di uscita hanno sempre almeno un 2
= Da `B` le due frecce che emettono 0 vanno in `D`, e da `D` escono solo 2, 2 e 0. La più insidiosa è «sì, con l'ingresso `bcba`»: quell'ingresso esiste, ma genera `0001`.

D: (Simulazione d'esame 1 del 2023/24.) La stessa macchina è un automa a stati finiti?
+ no: ha tre simboli di uscita, e un automa emette solo 0 e 1 in base allo stato di arrivo
- sì, perché ha un numero finito di stati
- sì, perché ha uno stato iniziale
- no, perché ha più di due stati
- no, perché ha dei cappi
= Ogni automa è una macchina a stati finiti, ma non viceversa. La più insidiosa è «sì, perché ha un numero finito di stati»: quello la rende una macchina a stati finiti, non un automa.
```

## Esercizi

::: esercizio base Riscaldamento: leggere una tabella
Una macchina ha $I = \{a, b\}$, $O = \{0, 1\}$, stati $\sigma_0$ e $\sigma_1$, stato iniziale $\sigma_0$. Con `a` da $\sigma_0$ va in $\sigma_1$ ed emette 0; con `b` da $\sigma_0$ resta ed emette 1; da $\sigma_1$ con `a` e con `b` resta ed emette 1. Qual è l'uscita con `aaaa`? E con `bbab`?
::: soluzione
È la macchina della lezione. Con `aaaa`: `0111`. Con `bbab`: `1101`.
:::

::: esercizio base Riscaldamento: dal diagramma alla tabella
Scrivi la tabella della macchina del flip-flop a partire dal suo diagramma, e controlla che da ogni stato parta una freccia per ognuno dei tre ingressi.
::: soluzione
Da `Q=0`: con `10` va in `Q=1` ed emette 1; con `01` e con `00` resta ed emette 0. Da `Q=1`: con `10` e con `00` resta ed emette 1; con `01` va in `Q=0` ed emette 0. Tre frecce per stato, sei in tutto.
:::

::: esercizio medio Il sommatore in azione
Usa la macchina del sommatore seriale per calcolare $0101 + 0011$. Scrivi le coppie di ingresso nell'ordine giusto, gli stati attraversati e l'uscita.
::: soluzione
I bit entrano da destra: le coppie sono `11`, `01`, `10`, `00`. Da `NC` con `11`: emette 0, va in `C`. Da `C` con `01`: emette 0, resta in `C`. Da `C` con `10`: emette 0, resta in `C`. Da `C` con `00`: emette 1, va in `NC`. Uscita 0, 0, 0, 1, dal bit meno significativo: il numero è $1000$, cioè 8. Infatti $5 + 3 = 8$.
:::

::: esercizio medio Progettare una macchina
Disegna una macchina a stati finiti con $I = \{0, 1\}$ e $O = \{0, 1\}$ che emette 1 quando il simbolo appena letto è uguale al precedente, e 0 altrimenti. Al primo simbolo emette 0.
::: soluzione
Deve ricordare l'ultimo simbolo letto. Tre stati: `inizio`, `ultimo 0`, `ultimo 1`. Da `inizio`: con 0 va in `ultimo 0` ed emette 0; con 1 va in `ultimo 1` ed emette 0. Da `ultimo 0`: con 0 resta ed emette 1; con 1 va in `ultimo 1` ed emette 0. Da `ultimo 1`: con 1 resta ed emette 1; con 0 va in `ultimo 0` ed emette 0. Con l'ingresso `00110` l'uscita è `01010`.
:::

::: esercizio esame Un altro output
Nella macchina della simulazione d'esame, con gli stati `A`, `B`, `C`, `D` e stato iniziale `B`: qual è l'output con l'ingresso `cab`? La macchina può generare l'output `0000`?
::: soluzione
Con `cab`: da `B` con `c` emette 0 e va in `D`; da `D` con `a` emette 2 e resta; da `D` con `b` emette 2 e va in `C`. Output `022`. Per `0000`: da `B` il primo 0 porta in `D`; da `D` lo 0 esce solo con `c`, verso `A`; da `A` lo 0 esce con il cappio `b`, quante volte si vuole. Sì: con l'ingresso `bcbb`.
:::

::: esercizio difficile Stessi ingressi, uscite diverse
Spiega perché nessun circuito combinatorio può fare il lavoro del sommatore seriale, usando la tabella di $0110 + 0111$.
::: soluzione
Agli scatti 1 e 2 gli ingressi sono gli stessi, 1 e 1, ma le uscite sono diverse: 0 allo scatto 1, 1 allo scatto 2. In un circuito combinatorio l'uscita è una funzione degli ingressi di quel momento: a ingressi uguali corrisponde la stessa uscita. Quindi il sommatore seriale deve avere uno stato.
:::

## Domande di ripasso

::: domanda Che cos'è un ritardo unitario?
Un componente che riceve al tempo $t$ un bit e dà in uscita il bit ricevuto al tempo $t - 1$.
:::

::: domanda Che cosa fa un sommatore seriale?
Riceve due numeri binari, un bit alla volta dal meno significativo, e ne emette la somma, un bit alla volta.
:::

::: domanda Da che cosa è fatta una macchina a stati finiti?
Da un insieme finito di simboli di ingresso, uno di simboli di uscita, uno di stati, una funzione di stato successivo e una di uscita definite su stato e ingresso, e uno stato iniziale.
:::

::: domanda Come si disegna il diagramma di transizione?
Un vertice per stato, una freccia entrante per lo stato iniziale, e per ogni stato e ogni ingresso una freccia verso lo stato successivo, con l'etichetta ingresso/uscita.
:::

::: domanda Come è definito il flip-flop SR?
Con $S = 1$ e $R = 0$ l'uscita è 1; con $S = 0$ e $R = 1$ è 0; con tutti e due a 0 l'uscita è 1 se l'ultimo a valere 1 è stato $S$, 0 se è stato $R$; tutti e due a 1 non è ammesso.
:::

## Glossario

```glossario
Circuito combinatorio | Circuito la cui uscita dipende solo dagli ingressi di quel momento.
Circuito sequenziale | Circuito la cui uscita dipende dagli ingressi e dallo stato, cioè dalla storia passata.
Stato | Quello che il circuito, o la macchina, ricorda di ciò che è successo prima.
Ritardo unitario | Componente che dà in uscita al tempo t il bit ricevuto al tempo t − 1.
Sommatore seriale | Circuito sequenziale che somma due numeri binari un bit alla volta.
Macchina a stati finiti | Modello con simboli di ingresso e di uscita, stati, funzione di stato successivo, funzione di uscita e stato iniziale.
Funzione di stato successivo | La funzione f che, dati stato e ingresso, dà il nuovo stato.
Funzione di uscita | La funzione g che, dati stato e ingresso, dà il simbolo emesso.
Diagramma di transizione | Disegno della macchina: cerchi per gli stati, frecce con etichetta ingresso/uscita.
Flip-flop SR | Circuito sequenziale che ricorda un bit, con un ingresso per metterlo a 1 e uno per metterlo a 0.
```

## Checklist

```checklist
- So distinguere un circuito combinatorio da uno sequenziale.
- So dire che cosa fa un ritardo unitario.
- So fare la tabella del sommatore seriale per due numeri dati.
- So elencare le sei componenti di una macchina a stati finiti.
- So passare dalla tabella al diagramma di transizione e viceversa.
- So calcolare la stringa di uscita per una stringa di ingresso.
- So dire se una macchina può generare una certa stringa di uscita.
- So descrivere il sommatore seriale come macchina con due stati.
- So scrivere la tabella del flip-flop SR e la sua macchina a stati.
```

## Fonti

- Diario delle lezioni del canale B, lezione 30 del docente: «Sezione 12.1 Circuiti sequenziali e macchine a stati finiti. Flip-Flop come implementazione della macchina a stati finiti per la memoria di 1 bit».
- R. Johnsonbaugh, *Discrete Mathematics*, nella seconda parte del libro del corso (Pearson, 2026), §12.1. Il libro non l'ho: le definizioni sono quelle delle risposte ufficiali alle domande di ripasso 1–5 e la macchina d'esempio è quella della risposta all'esercizio 6, nell'appendice pubblicata sul Moodle del canale A.
- Simulazioni d'esame 1 e 2 del 2023/24, dalle copie svolte a mano di uno studente: domanda sulla macchina a stati finiti con quattro stati (testo e figura) e domanda sul flip-flop. Le risposte sono ricontrollate con un programma.
