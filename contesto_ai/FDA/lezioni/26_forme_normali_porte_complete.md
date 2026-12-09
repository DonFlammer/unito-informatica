---
corso: FDA
lezione: "26"
titolo: "Mintermini, maxtermini e insiemi completi di porte"
data: 2026-11-30
docenti: Stefano Berardi
sopratitolo: Canale B · Lezione 26 · Libro, parte 2, §11.4–11.5
simboli_logici: si
descrizione: >-
  Appunti della lezione 26 di Fondamenti dell'Informatica (canale B): funzioni booleane, mintermini e forma normale
  disgiuntiva, maxtermini e forma normale congiuntiva, insiemi di porte funzionalmente completi, le porte NAND e NOR
  e come con una sola di esse si costruiscono NOT, AND e OR.
lede: >-
  Data una tabella di verità qualsiasi, c'è un modo meccanico per scrivere una formula che la realizza: un pezzo per
  ogni riga in cui l'uscita vale 1. Da qui viene che tre tipi di porte bastano per ogni circuito. E ne basta anche
  uno solo, la NAND.
materiale: libro
scheda:
  Libro: Johnsonbaugh, parte 2, §11.4 e §11.5 (fino al semisommatore escluso)
  Docente: Stefano Berardi · canale B · A.A. 2026/27
  Tempo di studio: 2 ore
fonte: >-
  Diario delle lezioni del canale B (lezione 27 del docente); risposte ufficiali alle domande di ripasso e agli
  esercizi dei §11.4 e §11.5 (appendice pubblicata sul Moodle del canale A); simulazione d'esame 1 del 2023/24,
  domanda 5
appunti_html: appunti/FDA/26_forme_normali_porte_complete.html
genera_html: true
---

## In breve

- Una **funzione booleana** prende $n$ bit e ne restituisce uno. È descritta per intero dalla sua tabella, che ha $2^n$ righe.
- Un **mintermine** è un AND di tutte le variabili, ognuna con o senza la barra: vale 1 in **una sola riga** della tabella.
- **Forma normale disgiuntiva**: l'OR dei mintermini delle righe in cui la funzione vale 1. Esiste per ogni funzione che non sia sempre 0.
- Un **maxtermine** è un OR di tutte le variabili, e vale 0 in una sola riga. **Forma normale congiuntiva**: l'AND dei maxtermini delle righe in cui la funzione vale 0.
- Un insieme di porte è **funzionalmente completo** se con quelle sole porte si costruisce un circuito per ogni funzione booleana. AND, OR e NOT insieme lo sono; AND e OR senza la NOT no.
- La porta **NAND** da sola è completa, e così la **NOR**: con una sola di esse si costruiscono NOT, AND e OR.

> [!CANALI]
> Nel canale B è la lezione di lunedì 30/11, dalle 9 alle 11. Per il docente è la lezione 27: qui è la 26. Il diario del canale B dice: «Sezione 11.4: minterm, maxterm. Sezione 11.5: basi di gate per circuiti e completezza. Escluso Half e Full Adder 11.5.10. Definibilità di and, or, not in termini di NOR, NAND e di NOR in termini di NAND e viceversa». Continua la [lezione 24](24_circuiti_combinatori_algebre_boole.html); semisommatore e sommatore sono nella [lezione 27](27_sommatori_alu.html).
>
> **Canali A e C.** Il libro e l'esame sono gli stessi.
>
> **Che cosa non so.** Il libro Pearson non ce l'ho. Definizioni ed enunciati sono quelli delle risposte ufficiali alle domande di ripasso dei §11.4 e §11.5, tradotti; le costruzioni con la NOR sono la risposta ufficiale all'esercizio 17 del §11.5. Gli esempi sono miei. Tutte le uguaglianze di questa lezione le ho controllate con un programma su tutte le combinazioni dei bit.

## Funzioni booleane

Nella [lezione 24](24_circuiti_combinatori_algebre_boole.html) si partiva da un circuito e se ne scriveva la tabella. Qui si fa il viaggio inverso: qualcuno dà la tabella, cioè dice che cosa deve uscire per ogni combinazione degli ingressi, e bisogna trovare la formula e il circuito.

> [!DEF] Funzione booleana (libro, §11.4, domanda di ripasso 2)
> Una **funzione booleana** è una funzione $f(x_1, \dots, x_n) = X(x_1, \dots, x_n)$, dove $X$ è un'espressione booleana.

**Come si legge.** Gli ingressi sono $n$ bit, l'uscita è un bit, e la regola è data da una formula con AND, OR e NOT. La domanda della lezione è se **ogni** tabella con $n$ ingressi viene da una formula. La risposta è sì, e la dimostrazione è un metodo per scriverla.

Le tabelle possibili sono tante. Con $n$ ingressi le righe sono $2^n$, e in ogni riga l'uscita si può scegliere in due modi: le funzioni sono $2^{2^n}$. Con due ingressi sono 16, con tre sono 256.

Un esempio che torna spesso è l'**OR esclusivo**, o XOR: vale 1 quando i due ingressi sono **diversi**.

| $x_1$ | $x_2$ | $x_1 \oplus x_2$ |
|---|---|---|
| 1 | 1 | 0 |
| 1 | 0 | 1 |
| 0 | 1 | 1 |
| 0 | 0 | 0 |

È il connettivo $\oplus$ della [lezione 06](06_proposizioni_connettivi_tavole.html). Non è una delle tre porte di base: va costruito.

::: prova Quante righe ha la tabella di una funzione booleana di 4 variabili? Quante sono le funzioni booleane di una sola variabile, e quali?
16 righe. Le funzioni di una variabile sono $2^2 = 4$: sempre 0, sempre 1, $x$ e $\overline{x}$.
:::

> [!RICORDA]
> - $n$ ingressi: $2^n$ righe, $2^{2^n}$ funzioni.
> - XOR: 1 quando gli ingressi sono diversi.

## Mintermini e forma normale disgiuntiva

L'idea è costruire una formula che «accende» una riga alla volta. Prendiamo la riga in cui $x_1 = 1$, $x_2 = 0$, $x_3 = 1$. La formula $x_1 \wedge \overline{x_2} \wedge x_3$ vale 1 proprio lì: un AND vale 1 solo se tutti i suoi pezzi valgono 1, e i pezzi sono scelti apposta. In ogni altra riga almeno un pezzo vale 0.

> [!DEF] Mintermine (libro, §11.4, domanda di ripasso 3)
> Un **mintermine** nelle variabili $x_1, \dots, x_n$ è un'espressione booleana della forma $y_1 \wedge y_2 \wedge \dots \wedge y_n$, dove ogni $y_i$ è $x_i$ oppure $\overline{x_i}$.

**Come si legge.** Un AND in cui compaiono **tutte** le variabili, una volta ciascuna, con la barra o senza. Ogni mintermine vale 1 in una sola riga: quella in cui le variabili senza barra valgono 1 e quelle con la barra valgono 0.

Per avere una funzione che vale 1 in più righe, si uniscono con OR i mintermini di quelle righe.

> [!TEOREMA] Forma normale disgiuntiva (libro, §11.4, domande di ripasso 4 e 5)
> Ogni funzione booleana $f$ che non vale sempre 0 si scrive come $f(x_1, \dots, x_n) = m_1 \vee m_2 \vee \dots \vee m_k$, dove gli $m_i$ sono i mintermini delle righe in cui $f$ vale 1.

**Come si legge.** Per ogni riga con uscita 1 si scrive il suo mintermine: variabile senza barra dove nella riga c'è 1, con la barra dove c'è 0. Poi si mette un OR tra tutti. La scrittura che si ottiene si chiama **forma normale disgiuntiva**.

**Esempio svolto.** La funzione «maggioranza» di tre bit: vale 1 quando almeno due ingressi valgono 1.

| $x$ | $y$ | $z$ | $f$ | Mintermine |
|---|---|---|---|---|
| 1 | 1 | 1 | 1 | $x \wedge y \wedge z$ |
| 1 | 1 | 0 | 1 | $x \wedge y \wedge \overline{z}$ |
| 1 | 0 | 1 | 1 | $x \wedge \overline{y} \wedge z$ |
| 1 | 0 | 0 | 0 | |
| 0 | 1 | 1 | 1 | $\overline{x} \wedge y \wedge z$ |
| 0 | 1 | 0 | 0 | |
| 0 | 0 | 1 | 0 | |
| 0 | 0 | 0 | 0 | |

$$f = (x \wedge y \wedge z) \vee (x \wedge y \wedge \overline{z}) \vee (x \wedge \overline{y} \wedge z) \vee (\overline{x} \wedge y \wedge z)$$

La forma normale è sicura, non corta. Questa funzione si scrive anche $(x \wedge y) \vee (x \wedge z) \vee (y \wedge z)$, con meno porte: ho controllato che le due formule abbiano la stessa tabella. Trovare la formula più corta è un altro problema, più difficile; la forma normale garantisce che una formula **c'è**.

Per lo XOR le righe con uscita 1 sono due: $x_1 \oplus x_2 = (x_1 \wedge \overline{x_2}) \vee (\overline{x_1} \wedge x_2)$.

::: prova Scrivi la forma normale disgiuntiva della funzione di due variabili che vale 1 solo quando $x$ e $y$ sono uguali.
Le righe con uscita 1 sono 11 e 00: $(x \wedge y) \vee (\overline{x} \wedge \overline{y})$.
:::

> [!RICORDA]
> - Mintermine: AND di tutte le variabili; vale 1 in una riga sola.
> - Forma normale disgiuntiva: un mintermine per ogni riga con uscita 1, uniti da OR.
> - 1 nella riga → variabile senza barra; 0 → con la barra.

## Maxtermini e forma normale congiuntiva

Lo stesso gioco si può fare al contrario, guardando le righe in cui l'uscita vale 0. Invece di accendere una riga alla volta, se ne **spegne** una alla volta.

> [!DEF] Maxtermine e forma normale congiuntiva (libro, §11.4, domande di ripasso 6 e 7)
> Un **maxtermine** è un'espressione della forma $y_1 \vee y_2 \vee \dots \vee y_n$, dove ogni $y_i$ è $x_i$ oppure $\overline{x_i}$. Ogni funzione booleana che non vale sempre 1 si scrive come AND di maxtermini: è la sua **forma normale congiuntiva**.

**Come si legge.** Un maxtermine è un OR di tutte le variabili, e un OR vale 0 solo se tutti i suoi pezzi valgono 0: quindi vale 0 in **una sola riga**. Per spegnere la riga in cui $x = 1$, $y = 0$, $z = 0$ serve $\overline{x} \vee y \vee z$: la barra va, stavolta, sulle variabili che nella riga valgono **1**. L'AND di tutti i maxtermini delle righe a 0 vale 0 in quelle righe e 1 in tutte le altre.

Per la maggioranza le righe a 0 sono quattro:

$$f = (\overline{x} \vee y \vee z) \wedge (x \vee \overline{y} \vee z) \wedge (x \vee y \vee \overline{z}) \wedge (x \vee y \vee z)$$

| | Forma normale disgiuntiva | Forma normale congiuntiva |
|---|---|---|
| Si guardano le righe con uscita | 1 | 0 |
| Ogni riga dà un | mintermine, AND di tutte le variabili | maxtermine, OR di tutte le variabili |
| La barra va sulle variabili che nella riga valgono | 0 | 1 |
| I pezzi si uniscono con | OR | AND |
| Conviene quando | gli 1 sono pochi | gli 0 sono pochi |

::: prova Scrivi la forma normale congiuntiva dello XOR di due variabili.
Le righe a 0 sono 11 e 00. La riga 11 dà $\overline{x_1} \vee \overline{x_2}$, la riga 00 dà $x_1 \vee x_2$. Quindi $x_1 \oplus x_2 = (x_1 \vee x_2) \wedge (\overline{x_1} \vee \overline{x_2})$.
:::

> [!RICORDA]
> - Maxtermine: OR di tutte le variabili; vale 0 in una riga sola.
> - Forma normale congiuntiva: un maxtermine per ogni riga con uscita 0, uniti da AND.
> - Qui la barra va dove nella riga c'è 1.

## Insiemi completi di porte

Una fabbrica di circuiti vorrebbe produrre pochi tipi di porte. Quanti ne servono, come minimo, per costruire qualunque circuito?

> [!DEF] Porta e insieme funzionalmente completo (libro, §11.5, domande di ripasso 1 e 2)
> Una **porta** è una funzione da $n$ bit a un bit. Un insieme di porte $G$ è **funzionalmente completo** se, per ogni $n$ e per ogni funzione $f$ da $n$ bit a un bit, si può costruire un circuito combinatorio che calcola $f$ usando solo porte di $G$.

**Come si legge.** «Completo» vuol dire che non manca niente: qualunque tabella si voglia, con quelle porte si riesce a farla.

**AND, OR e NOT insieme sono un insieme completo.** È quello che dice la forma normale disgiuntiva: ogni funzione è un OR di AND di variabili, con o senza barra. Per la funzione che vale sempre 0, che non ha mintermini, basta $x \wedge \overline{x}$.

**Ne bastano due.** Per De Morgan l'AND si ricava da OR e NOT, e l'OR da AND e NOT:

$$x \wedge y = \overline{\overline{x} \vee \overline{y}} \qquad\qquad x \vee y = \overline{\overline{x} \wedge \overline{y}}$$

Quindi anche OR con NOT, e AND con NOT, sono insiemi completi. La prima uguaglianza è la risposta ufficiale all'esercizio 1 del §11.5.

**AND e OR da sole non bastano.** Un circuito fatto solo di AND e di OR, quando tutti gli ingressi valgono 0, dà 0: un AND di zeri è 0, un OR di zeri è 0, e così per ogni porta fino all'uscita. La NOT, che con ingresso 0 dà 1, non si può costruire. È l'argomento della risposta ufficiale all'esercizio 2.

| Insieme di porte | Completo? | Perché |
|---|---|---|
| AND, OR, NOT | sì | forma normale disgiuntiva |
| AND, NOT | sì | l'OR si ricava con De Morgan |
| OR, NOT | sì | l'AND si ricava con De Morgan |
| AND, OR | no | con tutti gli ingressi a 0 l'uscita è 0: niente NOT |
| NOT | no | una porta con un solo ingresso non combina due bit |

::: prova Scrivi $x \vee y \vee z$ usando solo AND e NOT.
$\overline{\overline{x} \wedge \overline{y} \wedge \overline{z}}$: è De Morgan con tre variabili. Vale 0 solo quando tutte e tre le negazioni valgono 1, cioè quando $x$, $y$ e $z$ valgono 0.
:::

> [!RICORDA]
> - Completo: con quelle porte si costruisce ogni funzione booleana.
> - Per mostrare che un insieme è completo: costruire con le sue porte quelle di un insieme già noto come completo.
> - Per mostrare che non lo è: trovare qualcosa che tutti i suoi circuiti hanno in comune, e una funzione che non ce l'ha.

## NAND e NOR: una porta sola

Si può scendere a **un solo** tipo di porta. Le porte che ci riescono sono due.

> [!DEF] Porte NAND e NOR (libro, §11.5, domanda di ripasso 4)
> La porta **NAND** riceve due bit $x_1$ e $x_2$ e dà 0 se tutti e due valgono 1, e 1 altrimenti: è la negazione dell'AND. Si scrive $x_1 \uparrow x_2$. La porta **NOR** dà 1 se tutti e due valgono 0, e 0 altrimenti: è la negazione dell'OR. Si scrive $x_1 \downarrow x_2$.

**Come si legge.** NAND sta per «not AND», NOR per «not OR». Le due frecce sono solo nomi per le operazioni.

| $x$ | $y$ | $x \uparrow y$ (NAND) | $x \downarrow y$ (NOR) |
|---|---|---|---|
| 1 | 1 | 0 | 0 |
| 1 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 |
| 0 | 0 | 1 | 1 |

**Con la sola NAND.** Il trucco è mandare lo stesso segnale su tutti e due gli ingressi: $x \uparrow x$ è la negazione di $x \wedge x$, cioè di $x$.

| Si vuole | Con sole NAND | Porte |
|---|---|---|
| $\overline{x}$ | $x \uparrow x$ | 1 |
| $x \wedge y$ | $(x \uparrow y) \uparrow (x \uparrow y)$ | 2 |
| $x \vee y$ | $(x \uparrow x) \uparrow (y \uparrow y)$ | 3 |

- L'AND è una NAND seguita da una NOT, e la NOT è un'altra NAND.
- L'OR viene da De Morgan: $x \vee y = \overline{\overline{x} \wedge \overline{y}}$, cioè la NAND delle due negazioni.

```grafico
titolo: NOT, AND e OR costruite con sole porte NAND. In alto: lo stesso ingresso su tutti e due i fili di una NAND dà la negazione. Al centro: una NAND seguita da una NAND usata come negazione dà l'AND. In basso: due negazioni seguite da una NAND danno l'OR
x: 0 10
y: 0 6.6
assi: no
griglia: no
testo: 0.7 5.6 | accento | "NOT"
testo: 1.9 5.6 | grigio | "x"
segmento: 2.2 5.6 3.3 5.6 | grigio
segmento: 3.3 5.35 3.3 5.85 | grigio
segmento: 3.3 5.85 4.0 5.85 | grigio
segmento: 3.3 5.35 4.0 5.35 | grigio
poligono: 4.0 5.1 5.6 5.1 5.6 6.1 4.0 6.1 | blu | pieno
testo: 4.8 5.6 | blu | "NAND"
freccia: 5.6 5.6 7.0 5.6 | grigio
testo: 8.2 5.6 | verde | "non x"
testo: 0.7 3.5 | accento | "AND"
testo: 1.9 3.75 | grigio | "x"
testo: 1.9 3.25 | grigio | "y"
segmento: 2.2 3.75 3.0 3.75 | grigio
segmento: 2.2 3.25 3.0 3.25 | grigio
poligono: 3.0 3.0 4.6 3.0 4.6 4.0 3.0 4.0 | blu | pieno
testo: 3.8 3.5 | blu | "NAND"
segmento: 4.6 3.5 5.3 3.5 | grigio
segmento: 5.3 3.25 5.3 3.75 | grigio
segmento: 5.3 3.75 6.0 3.75 | grigio
segmento: 5.3 3.25 6.0 3.25 | grigio
poligono: 6.0 3.0 7.6 3.0 7.6 4.0 6.0 4.0 | blu | pieno
testo: 6.8 3.5 | blu | "NAND"
freccia: 7.6 3.5 8.4 3.5 | grigio
testo: 9.2 3.5 | verde | "x e y"
testo: 0.7 1.3 | accento | "OR"
testo: 1.9 2.0 | grigio | "x"
testo: 1.9 0.6 | grigio | "y"
segmento: 2.2 2.0 2.6 2.0 | grigio
segmento: 2.6 1.8 2.6 2.2 | grigio
segmento: 2.6 2.2 3.0 2.2 | grigio
segmento: 2.6 1.8 3.0 1.8 | grigio
poligono: 3.0 1.55 4.6 1.55 4.6 2.45 3.0 2.45 | blu | pieno
testo: 3.8 2.0 | blu | "NAND"
segmento: 2.2 0.6 2.6 0.6 | grigio
segmento: 2.6 0.4 2.6 0.8 | grigio
segmento: 2.6 0.8 3.0 0.8 | grigio
segmento: 2.6 0.4 3.0 0.4 | grigio
poligono: 3.0 0.15 4.6 0.15 4.6 1.05 3.0 1.05 | blu | pieno
testo: 3.8 0.6 | blu | "NAND"
segmento: 4.6 2.0 5.3 2.0 | grigio
segmento: 5.3 2.0 5.3 1.55 | grigio
segmento: 5.3 1.55 6.0 1.55 | grigio
segmento: 4.6 0.6 5.3 0.6 | grigio
segmento: 5.3 0.6 5.3 1.05 | grigio
segmento: 5.3 1.05 6.0 1.05 | grigio
poligono: 6.0 0.8 7.6 0.8 7.6 1.8 6.0 1.8 | blu | pieno
testo: 6.8 1.3 | blu | "NAND"
freccia: 7.6 1.3 8.4 1.3 | grigio
testo: 9.2 1.3 | verde | "x o y"
```

Siccome NOT, AND e OR formano un insieme completo, e tutte e tre si costruiscono con la NAND, **la NAND da sola è un insieme completo**. È la domanda di ripasso 5 del §11.5.

**Con la sola NOR** è tutto scambiato. Sono le formule della risposta ufficiale all'esercizio 17:

| Si vuole | Con sole NOR | Porte |
|---|---|---|
| $\overline{x}$ | $x \downarrow x$ | 1 |
| $x \vee y$ | $(x \downarrow y) \downarrow (x \downarrow y)$ | 2 |
| $x \wedge y$ | $(x \downarrow x) \downarrow (y \downarrow y)$ | 3 |

**L'una con l'altra.** Con le tabelle qui sopra si traduce anche una porta nell'altra. La NAND è la negazione dell'AND: si costruisce l'AND con tre NOR e lo si nega con una quarta.

$$x \uparrow y = \big[(x \downarrow x) \downarrow (y \downarrow y)\big] \downarrow \big[(x \downarrow x) \downarrow (y \downarrow y)\big]$$

Allo stesso modo la NOR è l'OR, fatto con tre NAND, negato con una quarta:

$$x \downarrow y = \big[(x \uparrow x) \uparrow (y \uparrow y)\big] \uparrow \big[(x \uparrow x) \uparrow (y \uparrow y)\big]$$

Nel disegno di un circuito il pezzo tra parentesi quadre si costruisce una volta sola e si collega ai due ingressi dell'ultima porta: per questo le porte sono quattro e non sei.

Le fabbriche usano davvero quasi solo NAND: è la porta che con i transistor costa meno.

::: prova Costruisci lo XOR con sole NAND, partendo da $x \oplus y = (x \wedge \overline{y}) \vee (\overline{x} \wedge y)$. Non importa usare poche porte.
$\overline{x} = x \uparrow x$ e $\overline{y} = y \uparrow y$. Un OR di due AND è una NAND di due NAND: $(a \wedge b) \vee (c \wedge d) = (a \uparrow b) \uparrow (c \uparrow d)$, per De Morgan. Quindi $x \oplus y = \big(x \uparrow (y \uparrow y)\big) \uparrow \big((x \uparrow x) \uparrow y\big)$: cinque porte.
:::

> [!RICORDA]
> - NAND: 0 solo con due 1. NOR: 1 solo con due 0.
> - Stesso segnale sui due ingressi: la porta diventa una NOT.
> - Con la NAND: AND in 2 porte, OR in 3. Con la NOR il contrario.
> - NAND da sola, e NOR da sola, sono insiemi completi.

## I simboli di questa lezione

| Simbolo | Si legge | Vuol dire | Esempio |
|---|---|---|---|
| $x \oplus y$ | «x xor y» | 1 quando i due bit sono diversi | $1 \oplus 1 = 0$ |
| $x \wedge \overline{y} \wedge z$ | «x e non y e zeta» | un mintermine: vale 1 solo nella riga 101 | forma normale disgiuntiva |
| $\overline{x} \vee y \vee z$ | «non x o y o zeta» | un maxtermine: vale 0 solo nella riga 100 | forma normale congiuntiva |
| $x \uparrow y$ | «x nand y» | la negazione di $x \wedge y$ | $1 \uparrow 1 = 0$ |
| $x \downarrow y$ | «x nor y» | la negazione di $x \vee y$ | $0 \downarrow 0 = 1$ |
| $2^{2^n}$ | «due alla due alla enne» | quante sono le funzioni booleane di $n$ variabili | 16 per $n = 2$ |

## Verso l'esame

Le regole dell'esame, uguali per i tre canali, sono nella [scheda del corso](https://github.com/DonFlammer/unito-informatica/blob/main/contesto_ai/FDA/corso.md): 9 quiz in 45 minuti al computer.

**Che cosa serve di questa lezione**

1. **Dalla tabella alla formula**: è un quiz delle simulazioni del 2023/24, e si risolve con i mintermini.
2. **Riconoscere quali formule hanno la stessa tabella di un circuito**: si confrontano riga per riga, o si usa De Morgan.
3. **Domande sì/no sulla completezza**: la NAND da sola basta? AND e OR bastano?
4. **Costruire NOT, AND e OR con NAND o con NOR.**

### Una domanda d'esame, letta insieme

**Simulazione d'esame 1 del 2023/24, domanda 5.** Una tabella di verità con ingressi $x_1$, $x_2$, $x_3$ e uscita $y$, in cui $y$ vale 1 solo nelle righe 010, 011, 101 e 110. Si chiede quale formula la realizza.

**In pratica chiede:** la forma normale disgiuntiva, oppure di scartare le formule che sbagliano almeno una riga.

> [!ESEMPIO] · la soluzione
> **Con i mintermini.** Un mintermine per ogni riga con uscita 1:
>
> | Riga | Mintermine |
> |---|---|
> | 010 | $\overline{x_1} \wedge x_2 \wedge \overline{x_3}$ |
> | 011 | $\overline{x_1} \wedge x_2 \wedge x_3$ |
> | 101 | $x_1 \wedge \overline{x_2} \wedge x_3$ |
> | 110 | $x_1 \wedge x_2 \wedge \overline{x_3}$ |
>
> La formula è l'OR dei quattro. Nel quiz è scritta con la notazione dell'algebra di Boole, il prodotto al posto dell'AND e il più al posto dell'OR: $\overline{x_1}\,x_2\,\overline{x_3} + \overline{x_1}\,x_2\,x_3 + x_1\,\overline{x_2}\,x_3 + x_1\,x_2\,\overline{x_3}$.
>
> **Scartando.** Una risposta come $\overline{x_1}\,x_2 + x_1\,x_2\,x_3$ si elimina con una riga: in 111 vale 1, mentre $y$ vale 0. Una formula corta non è sbagliata per forza: i primi due mintermini insieme fanno $\overline{x_1}\,x_2$. Bisogna controllare le righe.
>
> **Con i maxtermini** si arriverebbe a una formula diversa e altrettanto giusta: le righe a 0 sono 000, 001, 100 e 111, e la forma normale congiuntiva è $(x_1 \vee x_2 \vee x_3)(x_1 \vee x_2 \vee \overline{x_3})(\overline{x_1} \vee x_2 \vee x_3)(\overline{x_1} \vee \overline{x_2} \vee \overline{x_3})$. Controllata con un programma.

> [!METODO] Dalla tabella alla formula
> 1. Segna le righe in cui l'uscita vale 1.
> 2. Per ogni riga scrivi un AND di tutte le variabili: senza barra dove c'è 1, con la barra dove c'è 0.
> 3. Unisci gli AND con OR.
> 4. Se le righe a 1 sono molte e quelle a 0 poche, fai il contrario: un OR per ogni riga a 0, con la barra dove c'è 1, e un AND tra tutti.
> 5. Per controllare una formula proposta, cerca una riga in cui sbaglia: ne basta una.

### Errori da evitare

- Nei maxtermini, mettere la barra dove nella riga c'è 0, come nei mintermini: è il contrario.
- Dimenticare una variabile in un mintermine: quel pezzo varrebbe 1 in due righe.
- Pensare che la forma normale sia l'unica formula giusta, o la più corta.
- Dire che AND e OR formano un insieme completo perché «sono le porte principali».
- Confondere NAND e NOR con AND e OR con gli ingressi negati: $x \uparrow y$ è $\overline{x \wedge y}$, non $\overline{x} \wedge \overline{y}$.

## Quiz

```quiz
D: In quante righe della tabella vale 1 il mintermine $x \wedge \overline{y} \wedge z$?
N: 1
= Solo nella riga con $x = 1$, $y = 0$, $z = 1$: in ogni altra riga almeno uno dei tre pezzi vale 0.

D: Quante sono le funzioni booleane di 2 variabili?
N: 16
= La tabella ha 4 righe, e in ognuna l'uscita si sceglie in 2 modi: $2^4$.

D: (Simulazione d'esame 1 del 2023/24, domanda 5.) Una tabella ha $y = 1$ solo nelle righe $x_1 x_2 x_3$ = 010, 011, 101 e 110. Qual è il mintermine della riga 101?
+ $x_1 \wedge \overline{x_2} \wedge x_3$
- $\overline{x_1} \wedge x_2 \wedge \overline{x_3}$
- $x_1 \vee \overline{x_2} \vee x_3$
- $x_1 \wedge x_3$
- $\overline{x_1} \vee x_2 \vee \overline{x_3}$
= Senza barra le variabili che nella riga valgono 1, con la barra quella che vale 0, tutte unite da AND. La più insidiosa è $x_1 \wedge x_3$: vale 1 nella riga 101, ma anche nella 111, perché manca $x_2$.

D: Qual è il maxtermine che vale 0 solo nella riga $x = 1$, $y = 0$, $z = 0$?
+ $\overline{x} \vee y \vee z$
- $x \vee \overline{y} \vee \overline{z}$
- $x \wedge \overline{y} \wedge \overline{z}$
- $\overline{x} \wedge y \wedge z$
- $\overline{x} \vee \overline{y} \vee \overline{z}$
= Un OR vale 0 solo se tutti i pezzi valgono 0: la barra va sulla variabile che nella riga vale 1. La più insidiosa è $x \vee \overline{y} \vee \overline{z}$: è la regola dei mintermini applicata a un OR, e in quella riga vale 1.

D: Quale di questi insiemi di porte **non** è funzionalmente completo?
+ AND e OR
- AND e NOT
- OR e NOT
- la sola NAND
- la sola NOR
= Con tutti gli ingressi a 0, un circuito di sole AND e OR dà 0: non può fare la NOT. La più insidiosa è «la sola NAND»: sembra troppo poco, e invece con la NAND si costruiscono NOT, AND e OR.

D: Quanto vale $x \uparrow x$, dove $\uparrow$ è la NAND?
+ $\overline{x}$
- $x$
- sempre 1
- sempre 0
- $x \wedge x$
= La NAND è la negazione dell'AND, e $x \wedge x = x$. La più insidiosa è «sempre 1»: con $x = 1$ la NAND riceve due 1 e dà 0.

D: Quale espressione con sole NAND è uguale a $x \vee y$?
+ $(x \uparrow x) \uparrow (y \uparrow y)$
- $(x \uparrow y) \uparrow (x \uparrow y)$
- $x \uparrow y$
- $(x \uparrow x) \uparrow y$
- $(x \uparrow y) \uparrow y$
= È De Morgan: la NAND delle due negazioni. La più insidiosa è $(x \uparrow y) \uparrow (x \uparrow y)$: è la NAND negata, cioè l'AND.

D: Quante porte NOR servono, con la costruzione della lezione, per ottenere una NAND?
N: 4
= Tre per l'AND, cioè $(x \downarrow x) \downarrow (y \downarrow y)$, e una per negarlo, collegando la sua uscita ai due ingressi dell'ultima porta.
```

## Esercizi

::: esercizio base Riscaldamento: un mintermine
Scrivi il mintermine nelle variabili $x$, $y$, $z$ che vale 1 solo nella riga 001, e quello che vale 1 solo nella riga 110.
::: soluzione
$\overline{x} \wedge \overline{y} \wedge z$ e $x \wedge y \wedge \overline{z}$.
:::

::: esercizio base Riscaldamento: tabelle di NAND e NOR
Calcola $1 \uparrow 0$, $1 \uparrow 1$, $0 \downarrow 0$, $1 \downarrow 0$.
::: soluzione
$1 \uparrow 0 = 1$, $1 \uparrow 1 = 0$, $0 \downarrow 0 = 1$, $1 \downarrow 0 = 0$.
:::

::: esercizio medio Le due forme normali
La funzione $f(x, y)$ vale 1 nelle righe 11, 10 e 00, e 0 nella riga 01. Scrivi la forma normale disgiuntiva e quella congiuntiva. Riconosci la funzione?
::: soluzione
Disgiuntiva: $(x \wedge y) \vee (x \wedge \overline{y}) \vee (\overline{x} \wedge \overline{y})$. Congiuntiva: un solo maxtermine, per la riga 01: $x \vee \overline{y}$. È il condizionale «se $y$ allora $x$». Con uno zero solo la forma congiuntiva è molto più corta.
:::

::: esercizio medio AND con sole NOR
Controlla con la tabella che $(x \downarrow x) \downarrow (y \downarrow y)$ è uguale a $x \wedge y$.
::: soluzione
| $x$ | $y$ | $x \downarrow x$ | $y \downarrow y$ | risultato |
|---|---|---|---|---|
| 1 | 1 | 0 | 0 | 1 |
| 1 | 0 | 0 | 1 | 0 |
| 0 | 1 | 1 | 0 | 0 |
| 0 | 0 | 1 | 1 | 0 |

L'ultima colonna è la NOR delle due precedenti: vale 1 solo quando sono tutte e due 0. È la tabella dell'AND.
:::

::: esercizio esame Dalla tabella alla formula
«Una funzione di tre variabili vale 1 esattamente quando un numero dispari di ingressi vale 1. Scrivi la sua forma normale disgiuntiva.»
::: soluzione
Le righe con un numero dispari di 1 sono 100, 010, 001 e 111: $(x \wedge \overline{y} \wedge \overline{z}) \vee (\overline{x} \wedge y \wedge \overline{z}) \vee (\overline{x} \wedge \overline{y} \wedge z) \vee (x \wedge y \wedge z)$. È $x \oplus y \oplus z$: tornerà nella lezione 27 come bit di somma del sommatore.
:::

::: esercizio difficile La sola NOT, e la sola AND
Spiega perché la sola porta AND non è un insieme completo, senza usare il risultato su AND e OR.
::: soluzione
In un circuito di sole AND, se tutti gli ingressi valgono 1 ogni porta riceve degli 1 e dà 1, fino all'uscita. Quindi nessun circuito di sole AND calcola la NOT, che con ingresso 1 deve dare 0. Vale anche l'argomento con gli zeri: con tutti gli ingressi a 0 l'uscita è 0.
:::

## Domande di ripasso

::: domanda Che cos'è un mintermine, e in quante righe vale 1?
Un AND in cui compaiono tutte le variabili, ognuna con o senza la barra. Vale 1 in una sola riga della tabella.
:::

::: domanda Come si scrive la forma normale disgiuntiva di una funzione?
Si prende il mintermine di ogni riga in cui la funzione vale 1 e si uniscono con OR.
:::

::: domanda Che differenza c'è tra mintermini e maxtermini nel mettere le barre?
Nei mintermini la barra va sulle variabili che nella riga valgono 0; nei maxtermini su quelle che valgono 1.
:::

::: domanda Quando un insieme di porte è funzionalmente completo?
Quando, per ogni funzione booleana, si può costruire un circuito combinatorio che la calcola usando solo quelle porte.
:::

::: domanda Perché la NAND da sola è un insieme completo?
Perché con la NAND si costruiscono la NOT, l'AND e l'OR, che insieme sono un insieme completo.
:::

## Glossario

```glossario
Funzione booleana | Funzione da n bit a un bit data da un'espressione booleana.
OR esclusivo (XOR) | Operazione che vale 1 quando i due ingressi sono diversi.
Mintermine | AND di tutte le variabili, ognuna con o senza barra; vale 1 in una sola riga.
Forma normale disgiuntiva | OR dei mintermini delle righe in cui la funzione vale 1.
Maxtermine | OR di tutte le variabili, ognuna con o senza barra; vale 0 in una sola riga.
Forma normale congiuntiva | AND dei maxtermini delle righe in cui la funzione vale 0.
Insieme funzionalmente completo | Insieme di porte con cui si costruisce un circuito per ogni funzione booleana.
NAND | Porta che dà 0 solo quando tutti e due gli ingressi valgono 1.
NOR | Porta che dà 1 solo quando tutti e due gli ingressi valgono 0.
```

## Checklist

```checklist
- So scrivere il mintermine di una riga della tabella.
- So scrivere la forma normale disgiuntiva di una funzione data con la tabella.
- So scrivere un maxtermine e la forma normale congiuntiva.
- So dire quali insiemi di porte sono completi e perché AND e OR non bastano.
- So le tabelle di NAND e NOR.
- So costruire NOT, AND e OR con sole NAND, e con sole NOR.
- So costruire la NAND con le NOR e la NOR con le NAND.
```

## Fonti

- Diario delle lezioni del canale B (Berardi), lezione 27 del docente, 30/11/2026: «Sezione 11.4: minterm, maxterm. Sezione 11.5: basi di gate per circuiti e completezza. Escluso Half e Full Adder 11.5.10. Definibilità di and, or, not in termini di NOR, NAND e di NOR in termini di NAND e viceversa».
- R. Johnsonbaugh, *Discrete Mathematics*, nella seconda parte del libro del corso (Pearson, 2026), §11.4 e §11.5. Il libro non l'ho: definizioni ed enunciati vengono dalle risposte ufficiali alle domande di ripasso, e le formule con la NOR dalla risposta all'esercizio 17 del §11.5, nell'appendice pubblicata sul Moodle del canale A.
- Simulazione d'esame 1 del 2023/24, domanda 5, dalla copia svolta a mano di uno studente.
