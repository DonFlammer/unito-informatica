---
corso: FDA
lezione: "27"
titolo: "Semisommatore, sommatore completo e ALU a 1 bit"
data: 2026-12-03
docenti: Stefano Berardi
sopratitolo: Canale B · Lezione 27 · Libro, parte 2, §11.5 (fine) e unità logico-aritmetica
simboli_logici: si
descrizione: >-
  Appunti della lezione 27 di Fondamenti dell'Informatica (canale B): il semisommatore, il sommatore completo, la
  somma di numeri di più bit con la catena dei riporti, il multiplexer, e la prima parte dell'unità logico-aritmetica:
  l'ALU a 1 bit con AND, OR e somma, e l'ALU a più bit.
lede: >-
  Con le porte della lezione scorsa si costruisce il primo circuito che fa un conto: la somma di due bit. Mettendone
  in fila tanti si sommano numeri interi. Aggiungendo un selettore si ottiene l'unità logico-aritmetica, il pezzo del
  processore che fa le operazioni.
materiale: libro
scheda:
  Libro: Johnsonbaugh, parte 2, §11.5 dal semisommatore alla fine
  Altro materiale: lucidi sull'unità logico-aritmetica del vecchio corso di Architettura
  Docente: Stefano Berardi · canale B · A.A. 2026/27
  Tempo di studio: 2 ore
fonte: >-
  Diario delle lezioni del canale B (lezione 28 del docente); risposte ufficiali alle domande di ripasso e agli
  esercizi del §11.5 (appendice pubblicata sul Moodle del canale A); lucidi «Logica digitale» del vecchio corso di
  Architetture, pubblicati sul Moodle del canale A
appunti_html: appunti/FDA/27_sommatori_alu.html
genera_html: true
---

## In breve

- Il **semisommatore** somma due bit: il bit di somma è lo XOR dei due ingressi, il riporto è il loro AND.
- Il **sommatore completo** somma tre bit, i due delle cifre e il riporto che arriva da destra. Dà un bit di somma e un riporto in uscita.
- Per sommare due numeri di $n$ bit si mettono **in fila** $n$ sommatori completi: il riporto in uscita di ognuno è il riporto in ingresso del successivo.
- Un **multiplexer** è un selettore: ha più ingressi, un'uscita, e delle linee di controllo che decidono quale ingresso passa.
- L'**ALU a 1 bit** calcola insieme AND, OR e somma dei suoi due ingressi, e un multiplexer sceglie quale risultato far uscire.
- Un'ALU per numeri di $n$ bit è fatta di $n$ ALU a 1 bit, una per posizione, collegate dalla catena dei riporti.

> [!CANALI]
> Nel canale B è la lezione di giovedì 03/12, dalle 9 alle 11. Per il docente è la lezione 28: qui è la 27. Il diario del canale B dice: «Sezione 11.5 Half-Adder, ovvero "somma con riporto di 2 bit". Da Full-Adder (ovvero l'Esempio 11.5.10) incluso, fino alla fine. Full Adder è l'argomento: "somma con input: due bit e un riporto, con output: 1 bit e un riporto". Lezione su Unità Logico Aritmetica del vecchio corso di Architettura usando i lucidi di uno studente del prof. Gaeta su ALU: prima parte».
>
> **Canali A e C.** Il libro e l'esame sono gli stessi. Se l'ALU sia in programma negli altri canali non lo so.
>
> **Che cosa non so.** Il libro Pearson non ce l'ho: per semisommatore e sommatore uso le risposte ufficiali del §11.5. I lucidi che il docente ha usato per l'ALU non li ho. Ho usato i lucidi «Logica digitale» del vecchio corso di Architetture, che sono sul Moodle del canale A e trattano gli stessi argomenti. Dove il docente abbia diviso la prima parte dalla seconda è una mia ipotesi: qui c'è l'ALU con AND, OR e somma; sottrazione, NOR, confronto e overflow sono nella [lezione 28](28_alu_sottrazione_confronto.html). Tabelle e circuiti li ho controllati con un programma, su tutte le coppie di numeri di 4 bit.

## Il semisommatore

Sommare due cifre binarie dà quattro casi: 0 + 0 = 0, 0 + 1 = 1, 1 + 0 = 1, e 1 + 1 = 10, cioè «0 e porto 1». Il risultato ha due cifre, quindi il circuito ha due uscite.

| $x$ | $y$ | riporto $c$ | somma $s$ |
|---|---|---|---|
| 1 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 |
| 0 | 1 | 0 | 1 |
| 0 | 0 | 0 | 0 |

Le due colonne sono funzioni già note. Il bit di somma vale 1 quando gli ingressi sono diversi: è lo **XOR** della [lezione 26](26_forme_normali_porte_complete.html). Il riporto vale 1 solo con due 1: è l'**AND**.

> [!DEF] Semisommatore (libro, §11.5, domanda di ripasso 8)
> Il **semisommatore** (*half adder*) è il circuito con due ingressi $x$ e $y$ e due uscite: il bit di somma $s = x \oplus y$ e il riporto $c = x \wedge y$.

**Come si legge.** Le due uscite, lette come numero binario di due cifre $cs$, sono la somma dei due ingressi: $x + y = 2c + s$. «Semi» perché fa metà del lavoro: non sa ricevere un riporto.

```grafico
titolo: Il semisommatore. I due ingressi x e y vanno tutti e due sia nella porta XOR, che dà il bit di somma s, sia nella porta AND, che dà il riporto c
x: 0 10
y: 0.2 4.6
assi: no
griglia: no
testo: 0.8 3.5 | grigio | "x"
testo: 0.8 1.3 | grigio | "y"
segmento: 1.1 3.5 4.0 3.5 | grigio
segmento: 1.1 1.3 4.0 1.3 | grigio
segmento: 2.2 3.5 2.2 1.7 | grigio
segmento: 2.2 1.7 4.0 1.7 | grigio
segmento: 3.0 1.3 3.0 3.1 | grigio
segmento: 3.0 3.1 4.0 3.1 | grigio
poligono: 4.0 2.8 5.8 2.8 5.8 3.8 4.0 3.8 | blu | pieno
testo: 4.9 3.3 | blu | "XOR"
poligono: 4.0 1.0 5.8 1.0 5.8 2.0 4.0 2.0 | ambra | pieno
testo: 4.9 1.5 | ambra | "AND"
freccia: 5.8 3.3 7.4 3.3 | blu
testo: 8.5 3.3 | blu | "s, somma"
freccia: 5.8 1.5 7.4 1.5 | ambra
testo: 8.6 1.5 | ambra | "c, riporto"
```

Lo XOR non è una porta di base, ma si costruisce con AND, OR e NOT: $x \oplus y = (x \vee y) \wedge \overline{x \wedge y}$, «almeno uno, ma non tutti e due».

::: prova Un semisommatore riceve $x = 1$ e $y = 1$. Quanto valgono $s$ e $c$? Che numero rappresentano insieme?
$s = 0$ e $c = 1$. Insieme sono 10 in binario, cioè 2: uno più uno.
:::

> [!RICORDA]
> - Somma: XOR. Riporto: AND.
> - $x + y = 2c + s$.

## Il sommatore completo

Nella somma in colonna di due numeri, da una colonna in poi arriva anche il riporto della colonna a destra. Le cifre da sommare sono tre.

> [!DEF] Sommatore completo (libro, §11.5, domanda di ripasso 9)
> Il **sommatore completo** (*full adder*) è il circuito con tre ingressi, i bit $x$ e $y$ e il riporto in ingresso $c_{in}$, e due uscite, il bit di somma $s$ e il riporto in uscita $c_{out}$, tali che $x + y + c_{in} = 2c_{out} + s$.

**Come si legge.** Somma tre bit e scrive il risultato, che va da 0 a 3, con due cifre binarie. Nei lucidi dell'ALU gli ingressi si chiamano `a`, `b` e `CarryIn`, le uscite `Sum` e `CarryOut`.

| $x$ | $y$ | $c_{in}$ | $c_{out}$ | $s$ | totale |
|---|---|---|---|---|---|
| 1 | 1 | 1 | 1 | 1 | 3 |
| 1 | 1 | 0 | 1 | 0 | 2 |
| 1 | 0 | 1 | 1 | 0 | 2 |
| 1 | 0 | 0 | 0 | 1 | 1 |
| 0 | 1 | 1 | 1 | 0 | 2 |
| 0 | 1 | 0 | 0 | 1 | 1 |
| 0 | 0 | 1 | 0 | 1 | 1 |
| 0 | 0 | 0 | 0 | 0 | 0 |

Le due uscite, a parole:

- $s$ vale 1 quando gli ingressi a 1 sono in numero **dispari**: $s = x \oplus y \oplus c_{in}$;
- $c_{out}$ vale 1 quando **almeno due** ingressi valgono 1: è la funzione «maggioranza» della lezione 26, $(x \wedge y) \vee (x \wedge c_{in}) \vee (y \wedge c_{in})$.

**Con due semisommatori.** Il primo somma $x$ e $y$; il secondo somma il risultato con $c_{in}$. Un riporto esce se lo produce il primo oppure il secondo: mai tutti e due insieme.

```grafico
titolo: Il sommatore completo fatto con due semisommatori e una OR. Il primo semisommatore somma x e y. Il secondo somma il risultato con il riporto in ingresso, e dà il bit di somma s. Il riporto in uscita vale 1 se uno dei due semisommatori ne ha prodotto uno
x: 0 10
y: 0 5.4
assi: no
griglia: no
testo: 0.6 4.5 | grigio | "x"
testo: 0.6 3.7 | grigio | "y"
segmento: 0.9 4.5 1.8 4.5 | grigio
segmento: 0.9 3.7 1.8 3.7 | grigio
poligono: 1.8 3.3 3.8 3.3 3.8 4.9 1.8 4.9 | blu | pieno
testo: 2.8 4.1 | blu | "semi 1"
testo: 0.7 2.3 | grigio | "c in"
segmento: 1.2 2.3 5.0 2.3 | grigio
segmento: 3.8 4.5 4.4 4.5 | blu
segmento: 4.4 4.5 4.4 3.1 | blu
segmento: 4.4 3.1 5.0 3.1 | blu
poligono: 5.0 1.9 7.0 1.9 7.0 3.5 5.0 3.5 | blu | pieno
testo: 6.0 2.7 | blu | "semi 2"
freccia: 7.0 3.1 8.4 3.1 | blu
testo: 9.0 3.1 | blu | "s"
segmento: 3.8 3.7 4.0 3.7 | ambra
segmento: 4.0 3.7 4.0 0.7 | ambra
segmento: 4.0 0.7 7.0 0.7 | ambra
segmento: 6.0 1.9 6.0 1.3 | ambra
segmento: 6.0 1.3 7.0 1.3 | ambra
poligono: 7.0 0.4 8.0 0.4 8.0 1.6 7.0 1.6 | ambra | pieno
testo: 7.5 1.0 | ambra | "OR"
freccia: 8.0 1.0 8.6 1.0 | ambra
testo: 9.3 1.0 | ambra | "c out"
```

::: prova Un sommatore completo riceve $x = 1$, $y = 0$, $c_{in} = 1$. Quanto valgono $s$ e $c_{out}$?
Il totale è 2, cioè 10 in binario: $s = 0$ e $c_{out} = 1$. Due ingressi su tre valgono 1: maggioranza sì, numero dispari no.
:::

> [!RICORDA]
> - Tre ingressi, due uscite: $x + y + c_{in} = 2c_{out} + s$.
> - $s$: numero dispari di 1. $c_{out}$: almeno due 1.
> - Due semisommatori e una OR.

## Sommare numeri di più bit

Un sommatore completo fa **una colonna** della somma. Per due numeri di 4 bit servono quattro colonne, e il riporto di ognuna passa a quella alla sua sinistra.

```grafico
titolo: La somma 0110 + 0111 con quattro sommatori completi in fila. Si parte da destra, dalla colonna delle unità, dove il riporto in ingresso è 0. Le frecce ambra sono i riporti che passano da una colonna alla successiva: 0, poi 1, poi 1. In basso il risultato, 1101
x: 0 10
y: 0 5.6
assi: no
griglia: no
poligono: 0.9 2.0 2.5 2.0 2.5 3.4 0.9 3.4 | blu | pieno
testo: 1.7 2.7 | blu | "+"
poligono: 3.3 2.0 4.9 2.0 4.9 3.4 3.3 3.4 | blu | pieno
testo: 4.1 2.7 | blu | "+"
poligono: 5.7 2.0 7.3 2.0 7.3 3.4 5.7 3.4 | blu | pieno
testo: 6.5 2.7 | blu | "+"
poligono: 8.1 2.0 9.7 2.0 9.7 3.4 8.1 3.4 | blu | pieno
testo: 8.9 2.7 | blu | "+"
testo: 1.7 4.9 | grigio | "0 0"
testo: 4.1 4.9 | grigio | "1 1"
testo: 6.5 4.9 | grigio | "1 1"
testo: 8.9 4.9 | grigio | "0 1"
freccia: 1.7 4.5 1.7 3.5 | grigio
freccia: 4.1 4.5 4.1 3.5 | grigio
freccia: 6.5 4.5 6.5 3.5 | grigio
freccia: 8.9 4.5 8.9 3.5 | grigio
freccia: 8.1 2.7 7.35 2.7 | ambra
testo: 7.7 3.1 | ambra | "0"
freccia: 5.7 2.7 4.95 2.7 | ambra
testo: 5.3 3.1 | ambra | "1"
freccia: 3.3 2.7 2.55 2.7 | ambra
testo: 2.9 3.1 | ambra | "1"
freccia: 1.7 2.0 1.7 1.1 | verde
freccia: 4.1 2.0 4.1 1.1 | verde
freccia: 6.5 2.0 6.5 1.1 | verde
freccia: 8.9 2.0 8.9 1.1 | verde
testo: 1.7 0.6 | verde | "1"
testo: 4.1 0.6 | verde | "1"
testo: 6.5 0.6 | verde | "0"
testo: 8.9 0.6 | verde | "1"
```

Colonna per colonna, da destra, per $0110 + 0111$, cioè $6 + 7$:

| Colonna | $x$ | $y$ | $c_{in}$ | $s$ | $c_{out}$ |
|---|---|---|---|---|---|
| unità | 0 | 1 | 0 | 1 | 0 |
| seconda | 1 | 1 | 0 | 0 | 1 |
| terza | 1 | 1 | 1 | 1 | 1 |
| quarta | 0 | 0 | 1 | 1 | 0 |

Il risultato è 1101, cioè 13. La prima colonna non ha nessuno alla sua destra: il suo riporto in ingresso è 0. L'ultimo riporto in uscita, se vale 1, dice che il risultato non sta in 4 bit.

È lo stesso conto del **sommatore seriale** della [lezione 29](29_circuiti_sequenziali_macchine_stati_finiti.html), fatto in un altro modo: lì c'è un solo sommatore completo, che fa una colonna per scatto e ricorda il riporto; qui ci sono tanti sommatori quante sono le colonne, e il riporto viaggia su un filo.

Il §11.5 si chiude con due osservazioni. Trovare il circuito con il minor numero di porte per una funzione data è un problema difficile, il **problema della minimizzazione**. E i circuiti si costruiscono a pezzi: componenti piccoli che sono a loro volta circuiti interi, i **circuiti integrati**. Il sommatore completo è uno di questi pezzi, e da qui in poi lo si disegna come una scatola.

::: prova Somma 0101 e 0011 colonna per colonna, scrivendo i riporti.
Unità: 1 + 1 = 0 con riporto 1. Seconda: 0 + 1 + 1 = 0 con riporto 1. Terza: 1 + 0 + 1 = 0 con riporto 1. Quarta: 0 + 0 + 1 = 1. Risultato 1000: 5 più 3 fa 8.
:::

> [!RICORDA]
> - Un sommatore completo per colonna.
> - Il riporto in uscita di una colonna è il riporto in ingresso della successiva.
> - Il riporto in ingresso della prima colonna è 0.

## Il multiplexer

Un circuito che fa più operazioni deve poterne scegliere una. Il pezzo che sceglie è il **multiplexer**, o selettore: un deviatoio, come quello dei binari.

> [!DEF] Multiplexer
> Un **multiplexer** con due ingressi $a$ e $b$ ha una linea di controllo $s$ e un'uscita: l'uscita è uguale ad $a$ se $s = 0$, a $b$ se $s = 1$.

**Come si legge.** La linea di controllo non è un dato: è il comando che decide quale dei due dati passa. Come formula: $(a \wedge \overline{s}) \vee (b \wedge s)$. Con $s = 0$ il secondo pezzo si spegne e resta $a$; con $s = 1$ si spegne il primo e resta $b$.

Con più linee di controllo si sceglie tra più ingressi: con 2 linee tra 4, con 3 tra 8, con $n$ tra $2^n$. Le linee di controllo, lette come numero binario, dicono il numero dell'ingresso scelto.

::: prova Un multiplexer con quattro ingressi $d_0$, $d_1$, $d_2$, $d_3$ ha le linee di controllo a 10. Quale ingresso passa? Quante linee di controllo servono per 16 ingressi?
10 in binario è 2: passa $d_2$. Per 16 ingressi servono 4 linee, perché $2^4 = 16$.
:::

> [!RICORDA]
> - Multiplexer: più ingressi, un'uscita, linee di controllo che scelgono.
> - $n$ linee di controllo scelgono tra $2^n$ ingressi.

## L'ALU a 1 bit

L'**unità logico-aritmetica**, in inglese *arithmetic logic unit* o **ALU**, è il circuito del processore che fa le operazioni: quelle logiche, come AND e OR, e quelle aritmetiche, come la somma. Si costruisce a partire da un pezzo che lavora su un bit solo.

L'idea è un po' sprecona: il circuito calcola **tutte** le operazioni insieme, e un multiplexer fa uscire solo quella richiesta.

```grafico
titolo: L'ALU a 1 bit. Gli ingressi a e b arrivano a una porta AND, a una porta OR e a un sommatore completo, che lavorano tutti e tre insieme. Il multiplexer a destra fa uscire uno dei tre risultati, scelto dalle due linee Operation. Il sommatore ha in più il riporto in ingresso e quello in uscita
x: 0 10
y: 0 6.4
assi: no
griglia: no
testo: 0.6 4.6 | grigio | "a"
testo: 0.6 3.2 | grigio | "b"
segmento: 0.9 4.6 1.6 4.6 | grigio
segmento: 0.9 3.2 2.1 3.2 | grigio
segmento: 1.6 5.2 1.6 1.9 | grigio
segmento: 2.1 4.8 2.1 1.5 | grigio
segmento: 1.6 5.2 3.2 5.2 | grigio
segmento: 2.1 4.8 3.2 4.8 | grigio
segmento: 1.6 3.6 3.2 3.6 | grigio
segmento: 2.1 3.2 3.2 3.2 | grigio
segmento: 1.6 1.9 3.2 1.9 | grigio
segmento: 2.1 1.5 3.2 1.5 | grigio
poligono: 3.2 4.6 4.8 4.6 4.8 5.4 3.2 5.4 | blu | pieno
testo: 4.0 5.0 | blu | "AND"
poligono: 3.2 3.0 4.8 3.0 4.8 3.8 3.2 3.8 | blu | pieno
testo: 4.0 3.4 | blu | "OR"
poligono: 3.2 1.2 4.8 1.2 4.8 2.2 3.2 2.2 | ambra | pieno
testo: 4.0 1.7 | ambra | "+"
freccia: 4.0 2.9 4.0 2.25 | ambra
testo: 5.3 2.6 | ambra | "CarryIn"
freccia: 4.0 1.2 4.0 0.5 | ambra
testo: 5.5 0.5 | ambra | "CarryOut"
poligono: 6.6 1.2 7.8 1.2 7.8 5.4 6.6 5.4 | verde | pieno
testo: 7.2 3.3 | verde | "mux"
segmento: 4.8 5.0 6.6 5.0 | grigio
segmento: 4.8 3.4 6.6 3.4 | grigio
segmento: 4.8 1.7 6.6 1.7 | grigio
freccia: 7.8 3.3 8.7 3.3 | verde
testo: 9.3 3.3 | verde | "Result"
freccia: 7.2 6.1 7.2 5.45 | accento
testo: 8.6 6.0 | accento | "Operation"
```

| `Operation` | Che cosa esce da `Result` |
|---|---|
| 00 | `a` AND `b` |
| 01 | `a` OR `b` |
| 10 | il bit di somma di `a`, `b` e `CarryIn` |

Le linee `Operation` sono due perché le scelte sono tre, e con una linea sola se ne distinguono due. La quarta combinazione, 11, resta libera: servirà nella [lezione 28](28_alu_sottrazione_confronto.html).

`CarryOut` non passa dal multiplexer: esce sempre, anche quando l'operazione scelta è AND o OR. In quei casi nessuno lo guarda.

::: prova Un'ALU a 1 bit riceve `a = 1`, `b = 1`, `CarryIn = 0`. Che cosa esce da `Result` con `Operation` uguale a 00, a 01 e a 10?
Con 00: 1 AND 1 = 1. Con 01: 1 OR 1 = 1. Con 10: il bit di somma di 1 + 1 + 0, che è 0, con `CarryOut` uguale a 1.
:::

> [!RICORDA]
> - L'ALU calcola tutto, il multiplexer sceglie.
> - `Operation`: 00 AND, 01 OR, 10 somma.
> - `CarryIn` e `CarryOut` riguardano solo il sommatore.

## L'ALU a più bit

Un'ALU per numeri di più bit si ottiene mettendo in fila tante ALU a 1 bit quanti sono i bit, una per posizione. Ognuna lavora sulla coppia di bit di `a` e di `b` che stanno nella stessa posizione.

- Le linee `Operation` sono **le stesse per tutte**: tutte le posizioni fanno la stessa operazione.
- Per AND e OR ogni posizione lavora per conto suo: sono operazioni **bit a bit**.
- Per la somma serve la catena dei riporti: il `CarryOut` della posizione $i$ è il `CarryIn` della posizione $i + 1$, come nel disegno dei quattro sommatori.
- Il `CarryIn` della posizione 0, quella delle unità, per una somma normale vale 0. Mettendolo a 1 si calcola `a + b + 1`: sembra inutile, ed è la chiave della sottrazione.

**Esempio svolto**, su 4 bit, con `a = 0101` e `b = 0011`:

| `Operation` | Operazione | `Result` |
|---|---|---|
| 00 | AND bit a bit | 0001 |
| 01 | OR bit a bit | 0111 |
| 10 | somma | 1000 |

I lucidi parlano di un'ALU a 64 bit, quella di un processore RISC-V: lo schema è identico, con 64 pezzi al posto di 4.

::: prova Con `a = 1100` e `b = 1010`, che cosa calcola un'ALU a 4 bit con `Operation` 00? E con 01?
AND bit a bit: 1000. OR bit a bit: 1110. In ogni posizione si guardano solo i due bit di quella posizione.
:::

> [!RICORDA]
> - $n$ ALU a 1 bit in fila, stesse linee `Operation`.
> - AND e OR: bit a bit. Somma: con la catena dei riporti.
> - `CarryIn` della posizione 0: 0 per la somma.

## I simboli di questa lezione

| Simbolo | Si legge | Vuol dire | Esempio |
|---|---|---|---|
| $s$ | «esse» | il bit di somma | $1 + 1$: $s = 0$ |
| $c$, $c_{out}$ | «ci», «ci out» | il riporto in uscita | $1 + 1$: $c = 1$ |
| $c_{in}$ | «ci in» | il riporto che arriva dalla colonna a destra | 0 nella colonna delle unità |
| $x \oplus y$ | «x xor y» | 1 se i due bit sono diversi | il bit di somma del semisommatore |
| `Operation` | «operation» | le linee di controllo del multiplexer dell'ALU | 10 = somma |
| `CarryIn`, `CarryOut` | «carry in», «carry out» | i riporti, nei lucidi dell'ALU | sono $c_{in}$ e $c_{out}$ |
| `Result` | «result» | l'uscita dell'ALU | il risultato scelto |

## Verso l'esame

Le regole dell'esame, uguali per i tre canali, sono nella [scheda del corso](https://github.com/DonFlammer/unito-informatica/blob/main/contesto_ai/FDA/corso.md): 9 quiz in 45 minuti al computer.

Nelle simulazioni del 2023/24 che ho, sommatori e ALU non compaiono: quelle simulazioni sono di un anno in cui questa parte, a quanto ne so, non si faceva così. Quest'anno il docente le ha dedicato due lezioni, quindi una domanda è possibile. Quello che conviene saper fare:

1. **la tabella** del semisommatore e del sommatore completo, e le formule delle due uscite;
2. **una somma in binario** colonna per colonna, con i riporti;
3. dire **che cosa esce** da un'ALU, dati gli ingressi e le linee `Operation`;
4. dire quante linee di controllo ha un multiplexer.

Le somme in binario e l'overflow c'erano già nella [lezione 03](03_interi_con_segno_virgola_mobile.html), e sono nelle simulazioni: qui cambia solo che il conto lo fa un circuito.

### Una domanda sul modello, letta insieme

«Un sommatore a 4 bit è fatto con quattro sommatori completi in fila. Riceve 1011 e 0110. Scrivi i quattro bit del risultato, i riporti tra una colonna e l'altra, e il riporto in uscita dell'ultima colonna.»

**In pratica chiede:** la somma in colonna, tenendo traccia dei riporti.

> [!ESEMPIO] · la soluzione
> | Colonna | $x$ | $y$ | $c_{in}$ | $s$ | $c_{out}$ |
> |---|---|---|---|---|---|
> | unità | 1 | 0 | 0 | 1 | 0 |
> | seconda | 1 | 1 | 0 | 0 | 1 |
> | terza | 0 | 1 | 1 | 0 | 1 |
> | quarta | 1 | 0 | 1 | 0 | 1 |
>
> Il risultato su 4 bit è **0001**, e l'ultimo riporto in uscita è **1**. Come numeri senza segno: $11 + 6 = 17$, che in binario è 10001. Il quinto bit non ci sta: è proprio il riporto in uscita.

> [!METODO] Seguire un sommatore
> 1. Scrivi i due numeri uno sopra l'altro, allineati a destra.
> 2. Parti dalla colonna di destra con riporto in ingresso 0.
> 3. In ogni colonna conta gli 1 tra $x$, $y$ e $c_{in}$: 0 o 2 danno $s = 0$, 1 o 3 danno $s = 1$; 2 o 3 danno $c_{out} = 1$.
> 4. Porta $c_{out}$ nella colonna a sinistra.
> 5. L'ultimo $c_{out}$ a 1 vuol dire che il risultato non sta nei bit a disposizione, se i numeri sono senza segno.

### Errori da evitare

- Partire da sinistra: i riporti viaggiano da destra a sinistra.
- Dimenticare il riporto in ingresso in una colonna.
- Dire che il riporto del sommatore completo è l'AND dei tre ingressi: è la maggioranza, basta che due valgano 1.
- Pensare che l'ALU calcoli solo l'operazione scelta: le calcola tutte, e il multiplexer ne fa uscire una.
- Confondere le linee di controllo con i dati.

## Quiz

```quiz
D: Nel semisommatore, quali funzioni dei due ingressi sono il bit di somma e il riporto?
+ somma: XOR; riporto: AND
- somma: OR; riporto: AND
- somma: AND; riporto: XOR
- somma: XOR; riporto: OR
- somma: OR; riporto: XOR
= La somma vale 1 quando gli ingressi sono diversi, il riporto solo con due 1. La più insidiosa è «somma: OR; riporto: AND»: l'OR sbaglia solo la riga 1 + 1, dove darebbe 1 invece di 0.

D: Un sommatore completo riceve $x = 1$, $y = 1$, $c_{in} = 1$. Quanto valgono $s$ e $c_{out}$?
+ $s = 1$, $c_{out} = 1$
- $s = 0$, $c_{out} = 1$
- $s = 1$, $c_{out} = 0$
- $s = 0$, $c_{out} = 0$
- non si può: il totale non sta in due bit
= Il totale è 3, che in binario è 11. La più insidiosa è «$s = 0$, $c_{out} = 1$»: è il risultato con due ingressi a 1, non tre.

D: In quante righe della tabella del sommatore completo il riporto in uscita vale 1?
N: 4
= Nelle righe con almeno due ingressi a 1: 111, 110, 101 e 011.

D: Quanti sommatori completi servono per sommare due numeri di 8 bit con la catena dei riporti?
N: 8
= Uno per colonna. Quello delle unità potrebbe essere un semisommatore, ma di solito si usa un sommatore completo con il riporto in ingresso a 0.

D: Sommando 0110 e 0111 con quattro sommatori completi in fila, quanto vale il riporto che passa dalla seconda colonna alla terza?
+ 1
- 0
- 2
- dipende dal riporto in ingresso della terza colonna
- non c'è nessun riporto tra quelle colonne
= Nella seconda colonna si sommano 1, 1 e il riporto 0 che arriva dalle unità: somma 0, riporto 1. La più insidiosa è 0: è il riporto che esce dalla colonna delle unità, dove si sommano 0 e 1.

D: Quante linee di controllo ha un multiplexer che sceglie tra 8 ingressi?
N: 3
= $2^3 = 8$: tre bit bastano per numerare otto ingressi.

D: Un'ALU a 4 bit riceve `a = 0101` e `b = 0011`, con `Operation` uguale a 01. Che cosa esce da `Result`?
+ 0111
- 0001
- 1000
- 0110
- 0101
= Con 01 l'operazione è OR, bit a bit. La più insidiosa è 0110: è lo XOR bit a bit, cioè la somma senza i riporti.

D: Nell'ALU a 1 bit della lezione, quando `Operation` vale 00, che cosa fa il sommatore?
+ calcola comunque la somma, ma il multiplexer non la fa uscire
- resta spento
- calcola l'AND
- dà sempre 0
- riceve i bit dall'AND
= Tutte e tre le parti lavorano sempre; `Operation` decide solo quale risultato passa. La più insidiosa è «resta spento»: in un circuito combinatorio non c'è niente che si accende e si spegne, ogni porta calcola sempre la sua uscita.
```

## Esercizi

::: esercizio base Riscaldamento: la tabella del semisommatore
Scrivi la tabella del semisommatore e controlla, riga per riga, che $x + y = 2c + s$.
::: soluzione
Riga 11: $c = 1$, $s = 0$, e $2 + 0 = 2$. Righe 10 e 01: $c = 0$, $s = 1$, e $0 + 1 = 1$. Riga 00: $c = 0$, $s = 0$, e 0.
:::

::: esercizio base Riscaldamento: una somma
Somma 0011 e 0001 colonna per colonna, con i riporti.
::: soluzione
Unità: 1 + 1 = 0, riporto 1. Seconda: 1 + 0 + 1 = 0, riporto 1. Terza: 0 + 0 + 1 = 1, riporto 0. Quarta: 0. Risultato 0100: 3 più 1 fa 4.
:::

::: esercizio medio Lo XOR con le porte di base
Controlla con la tabella che $(x \vee y) \wedge \overline{x \wedge y}$ è lo XOR, e di' quante porte AND, OR e NOT servono per un semisommatore costruito così.
::: soluzione
| $x$ | $y$ | $x \vee y$ | $\overline{x \wedge y}$ | risultato |
|---|---|---|---|---|
| 1 | 1 | 1 | 0 | 0 |
| 1 | 0 | 1 | 1 | 1 |
| 0 | 1 | 1 | 1 | 1 |
| 0 | 0 | 0 | 1 | 0 |

Per lo XOR: una OR, una AND, una NOT e un'altra AND. L'AND di $x$ e $y$ è già il riporto, quindi il semisommatore ha in tutto quattro porte: una OR, due AND, una NOT.
:::

::: esercizio medio Il sommatore completo con le formule
Calcola $s = x \oplus y \oplus c_{in}$ e $c_{out} = (x \wedge y) \vee (x \wedge c_{in}) \vee (y \wedge c_{in})$ per $x = 0$, $y = 1$, $c_{in} = 1$, e controlla con il totale.
::: soluzione
$s = 0 \oplus 1 \oplus 1 = 0$. $c_{out} = 0 \vee 0 \vee 1 = 1$. Il totale è 2, cioè 10 in binario: torna.
:::

::: esercizio esame Che cosa esce dall'ALU
«Un'ALU a 4 bit, con `Operation` 00 per AND, 01 per OR, 10 per la somma, riceve `a = 0110` e `b = 0011`. Scrivi `Result` nei tre casi, e il riporto in uscita dell'ultima posizione nel caso della somma.»
::: soluzione
AND: 0010. OR: 0111. Somma: 1001, cioè $6 + 3 = 9$, con riporto in uscita 0. I riporti tra le colonne, da destra: 0, 1, 1.
:::

::: esercizio difficile Mai due riporti insieme
Nel sommatore completo fatto con due semisommatori, spiega perché i due semisommatori non possono dare riporto 1 tutti e due nella stessa somma.
::: soluzione
Il primo dà riporto 1 solo se $x = y = 1$; in quel caso il suo bit di somma è 0. Il secondo riceve quel bit di somma e $c_{in}$, e dà riporto 1 solo se tutti e due valgono 1: ma il primo vale 0. Quindi, se il primo dà riporto, il secondo no. Per questo basta una OR per mettere insieme i due riporti, e il totale non supera mai 3.
:::

## Domande di ripasso

::: domanda Che cosa calcola un semisommatore?
La somma di due bit, scritta con due cifre: il bit di somma, che è lo XOR degli ingressi, e il riporto, che è il loro AND.
:::

::: domanda Che cosa ha in più un sommatore completo?
Un terzo ingresso, il riporto che arriva dalla colonna a destra. Le uscite sono il bit di somma e il riporto in uscita.
:::

::: domanda Come si sommano due numeri di n bit?
Con n sommatori completi in fila: il riporto in uscita di ogni colonna è il riporto in ingresso della colonna successiva, e quello della prima colonna è 0.
:::

::: domanda Che cos'è un multiplexer?
Un circuito con più ingressi, un'uscita e delle linee di controllo, che fa uscire l'ingresso scelto dalle linee di controllo.
:::

::: domanda Come fa un'ALU a 1 bit a fare operazioni diverse?
Calcola insieme AND, OR e somma dei suoi ingressi, e un multiplexer comandato dalle linee Operation fa uscire il risultato richiesto.
:::

## Glossario

```glossario
Semisommatore (half adder) | Circuito che somma due bit: dà il bit di somma e il riporto.
Sommatore completo (full adder) | Circuito che somma due bit e un riporto in ingresso: dà il bit di somma e il riporto in uscita.
Riporto | La cifra che si porta nella colonna a sinistra quando la somma di una colonna è 2 o 3.
Catena dei riporti | Collegamento in cui il riporto in uscita di ogni sommatore è il riporto in ingresso del successivo.
Multiplexer | Selettore: fa uscire uno dei suoi ingressi, scelto dalle linee di controllo.
ALU | Unità logico-aritmetica: il circuito che fa le operazioni logiche e aritmetiche del processore.
Operazione bit a bit | Operazione fatta separatamente su ogni coppia di bit nella stessa posizione.
Circuito integrato | Componente che contiene un intero circuito, usato come pezzo di circuiti più grandi.
```

## Checklist

```checklist
- So la tabella del semisommatore e le formule delle sue due uscite.
- So la tabella del sommatore completo e che cosa dicono, a parole, somma e riporto.
- So costruire un sommatore completo con due semisommatori e una OR.
- So sommare due numeri binari seguendo i riporti colonna per colonna.
- So che cosa fa un multiplexer e quante linee di controllo servono.
- So dire che cosa esce da un'ALU a 1 bit per ogni valore di Operation.
- So come si passa dall'ALU a 1 bit a quella a più bit.
```

## Fonti

- Diario delle lezioni del canale B (Berardi), lezione 28 del docente, 03/12/2026: semisommatore, sommatore completo fino alla fine del §11.5, e prima parte della lezione sull'unità logico-aritmetica del vecchio corso di Architettura.
- R. Johnsonbaugh, *Discrete Mathematics*, nella seconda parte del libro del corso (Pearson, 2026), §11.5. Il libro non l'ho: uso le risposte ufficiali alle domande di ripasso 6–9 e agli esercizi, nell'appendice pubblicata sul Moodle del canale A.
- «Logica digitale», lucidi del vecchio corso di Architetture, sul Moodle del canale A: addizionatori, multiplexer, ALU a 1 bit e a 64 bit. I lucidi usati dal docente del canale B non li ho.
