---
corso: FDA
lezione: "30"
titolo: "Automi a stati finiti, linguaggi e grammatiche"
docenti: Stefano Berardi
sopratitolo: Canale B · Lezione 30 · Libro, parte 2, §12.2–12.3
derivazioni: si
descrizione: >-
  Appunti della lezione 30 di Fondamenti dell'Informatica (canale B): dalla macchina a stati finiti all'automa, stati
  accettanti, stringhe accettate e linguaggio riconosciuto, automi equivalenti, linguaggi formali, grammatiche a
  struttura di frase, produzioni e derivazioni, linguaggio generato, forma di Backus, grammatiche dipendenti dal
  contesto, libere dal contesto e regolari, con i quiz delle simulazioni d'esame su automi e grammatiche.
lede: >-
  Un automa a stati finiti legge una stringa e alla fine dice sì oppure no. Una grammatica fa il lavoro opposto: parte
  da un simbolo e, riscrivendo, produce stringhe. Sono due modi di descrivere un insieme di stringhe, cioè un
  linguaggio, e le prossime due lezioni mostrano quando descrivono gli stessi.
materiale: libro
scheda:
  Libro: Johnsonbaugh, parte 2, §12.2 e §12.3 (fino alla definizione 12.3.16)
  Docente: Stefano Berardi · canale B · A.A. 2026/27
  Lezione: prevista per venerdì 11/12, 11–13
  Tempo di studio: 2 ore e mezza
fonte: >-
  Diario delle lezioni del canale B (lezione 31 del docente); risposte ufficiali alle domande di ripasso e agli
  esercizi dei §12.2 e §12.3 (appendice pubblicata sul Moodle del canale A); simulazioni d'esame 1 e 2 del 2023/24,
  quiz sull'automa e sulle grammatiche
appunti_html: appunti/FDA/30_automi_linguaggi_grammatiche.html
genera_html: true
---

## In breve

- Un **automa a stati finiti** è una macchina a stati finiti che non emette simboli: ha degli **stati accettanti**, e una stringa è **accettata** se, dopo averla letta tutta, l'automa si trova in uno di quelli.
- L'insieme delle stringhe accettate è il linguaggio **riconosciuto** dall'automa. Due automi sono **equivalenti** se accettano le stesse stringhe.
- Un **linguaggio** su un alfabeto è un insieme di stringhe.
- Una **grammatica** ha simboli non terminali, simboli terminali, **produzioni** e un simbolo iniziale. Una produzione dice che un pezzo di stringa si può riscrivere in un altro.
- Una **derivazione** è una catena di riscritture. Il **linguaggio generato** è l'insieme delle stringhe di soli terminali che si derivano dal simbolo iniziale.
- Tre tipi, dal più libero al più vincolato: **dipendente dal contesto**, **libera dal contesto**, **regolare**. In una grammatica regolare ogni produzione scrive un terminale, seguito al più da un non terminale, oppure la stringa vuota.

> [!CANALI]
> **Canale B.** È la lezione 31 del docente, la 30 di questi appunti, prevista per venerdì 11/12, dalle 11 alle 13. L'ho scritta **prima** della lezione, sul diario pubblicato in anticipo: «Sezione 12.2: Automi a stati finiti. Sezione 12.3 Linguaggi e Grammatiche, con particolare riferimento alle grammatiche regolari. Omessi: Example 12.3.9 e Lindenmayer grammar (quindi omesso da Definition 12.3.17 in poi)». Serve la [lezione 29](29_circuiti_sequenziali_macchine_stati_finiti.html) sulle macchine a stati finiti, e le stringhe delle lezioni [22](22_funzioni_sequenze_stringhe.html) e [23](23_stringhe_concatenazione_relazioni.html).
>
> **Che cosa è omesso.** Le grammatiche di Lindenmayer, con il fiocco di neve di von Koch e le curve frattali, non sono in programma: qui non ci sono. L'esempio 12.3.9 non so quale sia, perché il libro non ce l'ho; gli esempi di questa lezione vengono dagli esercizi di cui l'appendice dà la soluzione e dalle simulazioni d'esame.
>
> **Canali A e C.** Il libro e l'esame sono gli stessi.
>
> **Che cosa ho usato.** Le definizioni sono quelle delle risposte ufficiali alle domande di ripasso dei §12.2 e §12.3. Che gli automi e le grammatiche di questa lezione accettino e generino proprio le stringhe che dico l'ho controllato con un programma, su tutte le stringhe fino a una certa lunghezza.

## Dalla macchina all'automa (§12.2)

Una macchina a stati finiti traduce: per ogni simbolo che entra ne emette uno. Spesso però a una stringa non si chiede una traduzione, ma un giudizio: «questa è una data scritta bene?», «questo numero binario è pari?», «questa riga è un indirizzo valido?». Serve una macchina che alla fine dica sì oppure no.

Si ottiene da una macchina a stati finiti di tipo particolare: i simboli di uscita sono solo 0 e 1, e l'uscita dipende solo dallo stato **in cui si arriva**. Tutte le frecce che entrano in uno stato emettono lo stesso simbolo. Allora l'uscita si può togliere dalle frecce e mettere sullo stato: gli stati in cui si arriva emettendo 1 si chiamano **accettanti**.

```grafico
titolo: Una macchina a stati finiti con uscite 0 e 1. Tutte le frecce che entrano in `D` emettono 1, tutte quelle che entrano in `P` emettono 0: l'uscita dipende solo dallo stato in cui si arriva
x: 0 10
y: 1.5 4.8
assi: no
griglia: no
cerchio: 2.8 2.8 0.55 | blu
testo: 2.8 2.8 | blu | "P"
cerchio: 7.2 2.8 0.55 | blu
testo: 7.2 2.8 | blu | "D"
freccia: 1.5 2.8 2.21 2.8 | accento
freccia: 3.3 3.02 6.66 3.02 | grigio
testo: 4.98 3.36 | grigio | "a/1"
freccia: 6.7 2.58 3.34 2.58 | grigio
testo: 5.02 2.24 | grigio | "a/0"
arco: 2.8 3.59 0.36 -1.1 4.24 | grigio
freccia: 2.5 3.39 2.64 3.27 | grigio
testo: 2.8 4.25 | grigio | "b/0"
arco: 7.2 3.59 0.36 -1.1 4.24 | grigio
freccia: 6.9 3.39 7.04 3.27 | grigio
testo: 7.2 4.25 | grigio | "b/1"
```

Nella macchina del disegno le frecce che entrano in `D` emettono tutte 1, e quelle che entrano in `P` tutte 0. L'ultimo simbolo emesso dice in quale stato si è finiti. Tolte le uscite, resta questo:

```grafico
titolo: La stessa macchina vista come automa. Le uscite sono sparite dalle frecce; lo stato `D`, in cui si arrivava emettendo 1, è diventato accettante e ha il doppio cerchio. Ogni `a` fa cambiare stato, le `b` no
x: 0 10
y: 1.5 4.8
assi: no
griglia: no
cerchio: 2.8 2.8 0.55 | blu
testo: 2.8 2.8 | blu | "P"
cerchio: 7.2 2.8 0.55 | blu
cerchio: 7.2 2.8 0.42 | blu
testo: 7.2 2.8 | blu | "D"
freccia: 1.5 2.8 2.21 2.8 | accento
freccia: 3.3 3.02 6.66 3.02 | grigio
testo: 4.98 3.36 | grigio | "a"
freccia: 6.7 2.58 3.34 2.58 | grigio
testo: 5.02 2.24 | grigio | "a"
arco: 2.8 3.59 0.36 -1.1 4.24 | grigio
freccia: 2.5 3.39 2.64 3.27 | grigio
testo: 2.8 4.25 | grigio | "b"
arco: 7.2 3.59 0.36 -1.1 4.24 | grigio
freccia: 6.9 3.39 7.04 3.27 | grigio
testo: 7.2 4.25 | grigio | "b"
```

> [!DEF] Automa a stati finiti (libro, §12.2, domanda di ripasso 1)
> Un **automa a stati finiti** $A = (I, S, f, \mathcal{A}, \sigma)$ è fatto di:
>
> - un insieme finito $I$ di simboli di ingresso;
> - un insieme finito $S$ di stati;
> - una funzione di stato successivo $f$ da $S \times I$ in $S$;
> - un sottoinsieme $\mathcal{A}$ di $S$, gli **stati accettanti**;
> - uno stato iniziale $\sigma$.

**Come si legge.** È una macchina a stati finiti senza i simboli di uscita e senza la funzione $g$: al loro posto c'è l'elenco degli stati accettanti. Nel diagramma le frecce hanno solo il simbolo di ingresso, e gli stati accettanti hanno il **doppio cerchio**. Gli stati accettanti possono essere uno, molti, tutti o nessuno; lo stato iniziale può essere accettante.

Il verso opposto è quello delle simulazioni d'esame: hai davanti una macchina a stati finiti e devi dire se è un automa. Lo è quando le uscite sono solo 0 e 1 e, stato per stato, le frecce entranti portano tutte la stessa uscita. La macchina con quattro stati della [lezione 29](29_circuiti_sequenziali_macchine_stati_finiti.html) non lo è: emette anche 2.

::: prova In una macchina a stati finiti con uscite 0 e 1, nello stato `X` entrano tre frecce: `a/1`, `b/1` e `a/0`. La macchina può essere un automa?
No: in `X` si arriva a volte emettendo 1 e a volte emettendo 0. L'uscita non dipende solo dallo stato di arrivo.
:::

> [!RICORDA]
> - Automa: stati, simboli di ingresso, funzione di stato successivo, stati accettanti, stato iniziale.
> - Niente uscite sulle frecce; doppio cerchio per gli stati accettanti.
> - Una macchina è un automa se emette solo 0 e 1 e l'uscita dipende solo dallo stato di arrivo.

## Stringhe accettate

Un automa legge una stringa un simbolo alla volta, partendo dallo stato iniziale e seguendo le frecce. Conta solo dove si trova alla fine.

> [!DEF] Stringa accettata (libro, §12.2, domanda di ripasso 2)
> Una stringa è **accettata** da un automa a stati finiti $A$ se, quando viene data in ingresso ad $A$, l'ultimo stato raggiunto è uno stato accettante. L'insieme delle stringhe accettate da $A$ si scrive $Ac(A)$.

**Come si legge.** Gli stati attraversati durante la lettura non contano: si può passare da uno stato accettante e poi uscirne. La **stringa vuota** $\lambda$ non fa muovere l'automa: è accettata quando lo stato iniziale è accettante. $Ac(A)$ è un insieme di stringhe, cioè un linguaggio: l'automa lo **riconosce**.

**Esempio svolto.** L'automa con gli stati `P` e `D` del disegno legge `abb`.

| Passo | Stato | Simbolo letto | Stato successivo |
|---|---|---|---|
| 1 | `P` | `a` | `D` |
| 2 | `D` | `b` | `D` |
| 3 | `D` | `b` | `D` |

Finisce in `D`, che è accettante: `abb` è accettata. Con `abab` il percorso è `P`, `D`, `D`, `P`, `P`: finisce in `P`, ed è rifiutata.

Che cosa riconosce? La `b` non fa mai cambiare stato; ogni `a` fa passare dall'uno all'altro. Lo stato `P` vuol dire «finora ho letto un numero **pari** di `a`», lo stato `D` «un numero **dispari**». L'automa accetta le stringhe su $\{a, b\}$ con un numero dispari di `a`. L'ho controllato su tutte le stringhe fino a 8 simboli.

::: prova Lo stesso automa accetta `bab`? E la stringa vuota? E se anche `P` fosse accettante, quali stringhe accetterebbe?
`bab` sì: una sola `a`. La stringa vuota no: lo stato iniziale `P` non è accettante. Con tutti e due gli stati accettanti l'automa accetterebbe ogni stringa.
:::

> [!RICORDA]
> - Accettata: letta tutta la stringa, lo stato raggiunto è accettante.
> - $Ac(A)$: l'insieme delle stringhe accettate.
> - La stringa vuota è accettata se lo stato iniziale è accettante.

## Automi equivalenti

Lo stesso linguaggio si può riconoscere con automi diversi, per esempio con stati in più che non servono.

> [!DEF] Automi equivalenti (libro, §12.2, domanda di ripasso 3)
> Due automi a stati finiti sono **equivalenti** se accettano esattamente le stesse stringhe.

**Come si legge.** Conta solo il risultato: $Ac(A) = Ac(A')$. I due automi possono avere un numero diverso di stati e diagrammi che non si somigliano.

Un uso che torna negli esercizi del libro: se un automa riconosce un linguaggio, quello che si ottiene scambiando stati accettanti e non accettanti riconosce il **complemento**, cioè le stringhe che il primo rifiuta. Nell'automa di prima, rendendo accettante `P` al posto di `D` si riconoscono le stringhe con un numero pari di `a`.

::: prova Un automa ha un terzo stato, che nessuna freccia raggiunge. Togliendolo si ottiene un automa equivalente?
Sì: nessuna stringa porta in quello stato, quindi le stringhe accettate restano le stesse.
:::

> [!RICORDA]
> - Equivalenti: stesse stringhe accettate.
> - Scambiando accettanti e non accettanti si riconosce il complemento.

## Linguaggi (§12.3)

Le parole dell'italiano si scrivono con 26 lettere, ma non tutte le file di lettere sono parole. Le righe di un programma in C si scrivono con i caratteri della tastiera, ma non tutte le file di caratteri sono un programma. In tutti e due i casi c'è un alfabeto e un insieme di stringhe «giuste».

> [!DEF] Linguaggio
> Un **linguaggio** su un alfabeto $T$ è un insieme di stringhe su $T$, cioè un sottoinsieme di $T^*$.

**Come si legge.** $T^*$ è l'insieme di tutte le stringhe che si possono scrivere con i simboli di $T$, compresa quella vuota: è la notazione della [lezione 22](22_funzioni_sequenze_stringhe.html). Un linguaggio ne sceglie alcune. Può essere finito, come $\{ab, ba\}$, o infinito, come l'insieme delle stringhe con un numero dispari di `a`.

Le lingue che si parlano sono **linguaggi naturali**. Quelli di questa lezione sono **linguaggi formali**: insiemi di stringhe definiti con una regola precisa, che servono a comunicare con un calcolatore e come modello di quelli naturali.

Un linguaggio infinito non si può elencare. Servono descrizioni finite, e ce ne sono due famiglie: una macchina che **riconosce** le stringhe, come l'automa, e un insieme di regole che le **genera**, la grammatica.

::: prova Sull'alfabeto $\{0, 1\}$, il linguaggio «stringhe di lunghezza 2» quante stringhe contiene? E il linguaggio «stringhe che cominciano con 1»?
Il primo quattro: `00`, `01`, `10`, `11`. Il secondo infinite.
:::

> [!RICORDA]
> - Linguaggio su $T$: un insieme di stringhe su $T$.
> - Due modi di descriverlo: riconoscerlo con una macchina, generarlo con una grammatica.

## Grammatiche e derivazioni

Una grammatica è un gioco di riscrittura. Si parte da un simbolo, e a ogni mossa si sostituisce un pezzo della stringa con un altro, secondo un elenco di regole permesse. Si finisce quando restano solo simboli dell'alfabeto.

Un esempio con due regole: $S \to aSb$ e $S \to ab$. La prima dice «una $S$ si può riscrivere come `a`, poi $S$, poi `b`». Partendo da $S$:

$$S \Rightarrow aSb \Rightarrow aaSbb \Rightarrow aaabbb$$

Le prime due mosse usano la prima regola, l'ultima la seconda. La stringa `aaabbb` non contiene più $S$: è finita.

> [!DEF] Grammatica a struttura di frase (libro, §12.3, domanda di ripasso 2)
> Una **grammatica a struttura di frase** $G = (N, T, P, \sigma)$ è fatta di:
>
> - un insieme finito $N$ di simboli **non terminali**;
> - un insieme finito $T$ di simboli **terminali**, senza elementi in comune con $N$;
> - un insieme finito $P$ di **produzioni** $\alpha \to \beta$, dove $\alpha$ e $\beta$ sono stringhe di terminali e non terminali, e $\alpha$ contiene almeno un non terminale;
> - un **simbolo iniziale** $\sigma$, che è un non terminale.

**Come si legge.** I terminali sono l'alfabeto del linguaggio: le lettere che restano nella stringa finita. I non terminali sono simboli di servizio, che vanno riscritti: di solito lettere maiuscole. Una produzione $\alpha \to \beta$ si legge «$\alpha$ si può riscrivere come $\beta$». Il lato sinistro deve contenere un non terminale: una stringa di soli terminali non si riscrive più.

> [!DEF] Derivazione e linguaggio generato (libro, §12.3, domande di ripasso 3–6)
> Se $\alpha \to \beta$ è una produzione, la stringa $x\beta y$ è **direttamente derivabile** da $x\alpha y$. Una catena $\alpha_1 \Rightarrow \alpha_2 \Rightarrow \dots \Rightarrow \alpha_n$, in cui ogni stringa è direttamente derivabile dalla precedente, è una **derivazione** di $\alpha_n$ da $\alpha_1$. Il **linguaggio generato** da $G$, scritto $L(G)$, è l'insieme delle stringhe di soli terminali derivabili dal simbolo iniziale.

**Come si legge.** A ogni passo si sceglie un pezzo della stringa uguale al lato sinistro di una produzione e lo si sostituisce con il lato destro; il resto, $x$ e $y$, resta com'è. La freccia semplice $\to$ sta nelle produzioni, quella doppia $\Rightarrow$ nei passi di una derivazione. Una stringa sta in $L(G)$ se **esiste** una derivazione che la produce: basta trovarne una.

**Esempio svolto.** È l'esercizio 1 del §12.3: non terminali $\sigma$ e $A$, terminali `a` e `b`, simbolo iniziale $\sigma$, produzioni

$$\sigma \to b\sigma \qquad \sigma \to aA \qquad \sigma \to b \qquad A \to a\sigma \qquad A \to bA \qquad A \to a$$

Una derivazione di `bbabbab`, che è la risposta ufficiale all'esercizio 7:

| Passo | Stringa | Produzione usata |
|---|---|---|
| 0 | $\sigma$ | simbolo iniziale |
| 1 | $b\sigma$ | $\sigma \to b\sigma$ |
| 2 | $bb\sigma$ | $\sigma \to b\sigma$ |
| 3 | $bbaA$ | $\sigma \to aA$ |
| 4 | $bbabA$ | $A \to bA$ |
| 5 | $bbabbA$ | $A \to bA$ |
| 6 | $bbabba\sigma$ | $A \to a\sigma$ |
| 7 | $bbabbab$ | $\sigma \to b$ |

In ogni stringa c'è un solo non terminale, sempre in fondo: la stringa cresce da sinistra a destra, un terminale per passo.

Che linguaggio genera? Il non terminale in fondo fa da promemoria. Finché è $\sigma$, le `a` scritte finora sono in numero pari; ogni `a` lo fa diventare $A$, e la `a` successiva lo riporta a $\sigma$. Si può chiudere solo con $\sigma \to b$ o con $A \to a$: in tutti e due i casi il totale delle `a` è pari. La grammatica genera le stringhe non vuote su $\{a, b\}$ con un numero **pari** di `a`. L'ho controllato confrontando tutte le stringhe fino a 8 simboli: sono 255, e coincidono.

Somiglia molto all'automa di prima, con i non terminali al posto degli stati. Non è un caso: è l'argomento della [lezione 31](31_grammatiche_regolari_automi_non_deterministici.html).

::: prova Con la stessa grammatica, scrivi una derivazione di `aab`. Perché `ab` non si può derivare?
$\sigma \Rightarrow aA \Rightarrow aa\sigma \Rightarrow aab$. Per `ab`: dopo $\sigma \Rightarrow aA$ serve una `b` finale, ma da $A$ la `b` si ottiene solo con $A \to bA$, che lascia ancora un non terminale. Con una sola `a` non si può chiudere.
:::

> [!RICORDA]
> - Grammatica: non terminali, terminali, produzioni, simbolo iniziale.
> - $\to$ nelle produzioni, $\Rightarrow$ nei passi della derivazione.
> - $L(G)$: le stringhe di soli terminali derivabili dal simbolo iniziale.

## La forma di Backus

Per le grammatiche dei linguaggi di programmazione si usa una scrittura più compatta, la **forma normale di Backus**, o BNF.

- I non terminali si scrivono tra parentesi angolate: `<intero>`.
- Al posto della freccia c'è `::=`.
- Le produzioni con lo stesso lato sinistro si riuniscono, separate da una barra `|`, che si legge «oppure».

La grammatica di prima, in BNF, è la risposta ufficiale all'esercizio 12:

```text
<σ> ::= b<σ> | a<A> | b
<A> ::= a<σ> | b<A> | a
```

E l'esempio delle risposte di ripasso, un intero con il segno:

```text
<intero con segno> ::= +<intero senza segno> | -<intero senza segno>
```

Le simulazioni d'esame usano una via di mezzo: la freccia normale e la barra. La scrittura $S \to \lambda \mid aSb \mid SS$ riunisce tre produzioni: $S \to \lambda$, $S \to aSb$ e $S \to SS$.

::: prova Scrivi per esteso le produzioni di $S \to \lambda \mid a \mid aSa$.
Sono tre: $S \to \lambda$, $S \to a$, $S \to aSa$.
:::

> [!RICORDA]
> - BNF: `<non terminale>`, `::=`, e `|` per «oppure».
> - Una riga con le barre vale tante produzioni quante sono le alternative.

## Tre tipi di grammatiche

Le grammatiche si classificano guardando la forma delle produzioni. Più la forma è vincolata, più il linguaggio è facile da riconoscere con una macchina.

> [!DEF] Tipi di grammatiche (libro, §12.3, domande di ripasso 8–10)
> Con $A$ e $B$ non terminali, $a$ terminale, e $\alpha$, $\beta$, $\delta$ stringhe di terminali e non terminali:
>
> - **dipendente dal contesto** (*context-sensitive*): ogni produzione ha la forma $\alpha A \beta \to \alpha \delta \beta$, con $\delta$ non vuota;
> - **libera dal contesto** (*context-free*): ogni produzione ha la forma $A \to \delta$;
> - **regolare**: ogni produzione ha la forma $A \to a$, oppure $A \to aB$, oppure $A \to \lambda$.

**Come si legge.**

- *Libera dal contesto*: a sinistra c'è **un solo** non terminale, e si può riscrivere dovunque si trovi, senza guardare che cosa ha intorno.
- *Dipendente dal contesto*: il non terminale $A$ si riscrive in $\delta$ solo quando ha $\alpha$ a sinistra e $\beta$ a destra, che restano dove sono.
- *Regolare*: a sinistra un solo non terminale, a destra **un terminale seguito al più da un non terminale**, oppure la stringa vuota. È la forma più povera: la stringa cresce da sinistra a destra, un terminale per passo, come nell'esempio svolto.

Un linguaggio prende il nome dalla grammatica più vincolata che lo genera: è **regolare** se esiste una grammatica regolare che lo genera, **libero dal contesto** se ne esiste una libera dal contesto, **dipendente dal contesto** se ne esiste una dipendente dal contesto.

```grafico
titolo: I tre tipi, uno dentro l'altro. Una grammatica regolare è anche libera dal contesto, e una libera dal contesto senza produzioni verso la stringa vuota è anche dipendente dal contesto. Per i linguaggi: ogni linguaggio regolare è libero dal contesto
x: 0 10
y: 0.3 6.9
assi: no
griglia: no
poligono: 0.4 0.8 9.6 0.8 9.6 6.5 0.4 6.5 | viola
testo: 5 5.95 | viola | "dipendenti dal contesto"
poligono: 1.2 1.2 8.8 1.2 8.8 5.3 1.2 5.3 | ambra
testo: 5 4.75 | ambra | "libere dal contesto"
testo: 5 4.1 | ambra | "A → δ"
poligono: 2.2 1.6 7.8 1.6 7.8 3.5 2.2 3.5 | verde | pieno
testo: 5 2.95 | verde | "regolari"
testo: 5 2.25 | verde | "A → a, A → aB, A → λ"
```

Tre esempi.

- La grammatica con $\sigma$ e $A$ dell'esempio svolto è **regolare**: ogni produzione è un terminale, o un terminale seguito da un non terminale. Per questo è anche libera dal contesto e dipendente dal contesto, ed è la risposta ufficiale all'esercizio 1: «regolare, libera dal contesto, dipendente dal contesto».
- La grammatica $S \to aSb$, $S \to ab$ è **libera dal contesto** ma non regolare: in $aSb$ dopo il non terminale c'è ancora un terminale. Genera `ab`, `aabb`, `aaabbb`…, cioè $a^n b^n$: tante `a` seguite da altrettante `b`.
- Una produzione come $AB \to BA$ ha due simboli a sinistra: la grammatica che la contiene non è libera dal contesto.

Attenzione alla differenza tra grammatica e linguaggio. Una grammatica non regolare può generare un linguaggio regolare: basta che **un'altra** grammatica, regolare, generi le stesse stringhe.

::: prova Di che tipo è la grammatica con le produzioni $S \to aA$, $A \to bS$, $A \to b$? E quella con $S \to aSa$, $S \to b$?
La prima è regolare. La seconda è libera dal contesto e non regolare: in $aSa$ il non terminale non è l'ultimo simbolo.
:::

> [!RICORDA]
> - Regolare: $A \to a$, $A \to aB$, $A \to \lambda$.
> - Libera dal contesto: a sinistra un solo non terminale.
> - Ogni grammatica regolare è libera dal contesto. Il tipo di un linguaggio è quello della grammatica più vincolata che lo genera.

## I simboli di questa lezione

| Simbolo | Si legge | Vuol dire | Esempio |
|---|---|---|---|
| $A = (I, S, f, \mathcal{A}, \sigma)$ | «a» | un automa a stati finiti | l'automa con `P` e `D` |
| $\mathcal{A}$ | «a corsivo» | l'insieme degli stati accettanti | $\{D\}$ |
| $Ac(A)$ | «a ci di a» | le stringhe accettate da $A$ | le stringhe con un numero dispari di `a` |
| $\lambda$ | «lambda» | la stringa vuota | $S \to \lambda$ |
| $T^*$ | «ti star» | tutte le stringhe sui simboli di $T$ | $\{a, b\}^*$ |
| $G = (N, T, P, \sigma)$ | «gi» | una grammatica | non terminali, terminali, produzioni, simbolo iniziale |
| $\alpha \to \beta$ | «alfa si riscrive beta» | una produzione | $S \to aSb$ |
| $\Rightarrow$ | «deriva» | un passo di derivazione | $S \Rightarrow aSb$ |
| $L(G)$ | «elle di gi» | il linguaggio generato da $G$ | $\{ab, aabb, \dots\}$ |
| $\mid$ | «oppure» | separa le alternative di una produzione | $S \to a \mid b$ |
| $a^n b^n$ | «a alla enne, b alla enne» | $n$ volte `a` seguite da $n$ volte `b` | `aaabbb` per $n = 3$ |

## Verso l'esame

Nelle simulazioni del 2023/24 ci sono tre domande su questa lezione: una sull'automa, in cui si chiede se alcune stringhe sono accettate, e due sulle grammatiche, in cui si chiede quali stringhe si possono generare. Quello che serve:

1. **eseguire un automa** su una stringa e guardare lo stato finale;
2. **costruire una derivazione**, o spiegare perché non esiste;
3. riconoscere il **tipo** di una grammatica dalla forma delle produzioni;
4. capire **che linguaggio** descrive un automa o una grammatica, dandogli un nome a parole.

### Una domanda d'esame, letta insieme

*Simulazione d'esame 2 del 2023/24.* «Considera l'automa in Figura. La stringa 001011 è accettata dall'automa? La stringa 001101 è accettata dall'automa?» La domanda continua con tre voci sul tipo di linguaggio, che sono nella [lezione 32](32_automi_deterministici_non_deterministici.html).

```grafico
titolo: L'automa della simulazione d'esame, ridisegnato. Lo stato iniziale è $q_0$, l'unico stato accettante è $q_4$. Da $q_4$ lo 0 riporta in $q_2$, con la freccia che passa sotto. Da $q_0$ e da $q_1$ non parte nessuna freccia con l'etichetta 1
x: 0 10
y: 0.3 4.5
assi: no
griglia: no
cerchio: 1.35 2.6 0.5 | blu
testo: 1.35 2.6 | blu | "q0"
cerchio: 3.25 2.6 0.5 | blu
testo: 3.25 2.6 | blu | "q1"
cerchio: 5.15 2.6 0.5 | blu
testo: 5.15 2.6 | blu | "q2"
cerchio: 7.05 2.6 0.5 | blu
testo: 7.05 2.6 | blu | "q3"
cerchio: 8.95 2.6 0.5 | blu
cerchio: 8.95 2.6 0.37 | blu
testo: 8.95 2.6 | blu | "q4"
freccia: 0.1 2.6 0.81 2.6 | accento
freccia: 1.85 2.6 2.71 2.6 | grigio
testo: 2.28 3.06 | grigio | "0"
freccia: 3.75 2.6 4.61 2.6 | grigio
testo: 4.18 3.06 | grigio | "0"
freccia: 5.61 2.8 6.55 2.8 | grigio
testo: 6.08 3.2 | grigio | "1"
freccia: 6.59 2.4 5.65 2.4 | grigio
testo: 6.12 2 | grigio | "0"
freccia: 7.55 2.6 8.41 2.6 | grigio
testo: 7.98 3.06 | grigio | "1"
arco: 5.15 3.34 0.36 -1.1 4.24 | grigio
freccia: 4.85 3.14 4.99 3.02 | grigio
testo: 5.15 4 | grigio | "0"
arco: 8.95 3.34 0.36 -1.1 4.24 | grigio
freccia: 8.65 3.14 8.79 3.02 | grigio
testo: 8.95 4 | grigio | "1"
segmento: 8.95 2.1 8.95 1.1 | grigio
segmento: 8.95 1.1 5.15 1.1 | grigio
freccia: 5.15 1.1 5.15 2.06 | grigio
testo: 7.05 0.75 | grigio | "0"
```

**La stringa 001011.**

| Passo | Stato | Simbolo | Stato successivo |
|---|---|---|---|
| 1 | $q_0$ | 0 | $q_1$ |
| 2 | $q_1$ | 0 | $q_2$ |
| 3 | $q_2$ | 1 | $q_3$ |
| 4 | $q_3$ | 0 | $q_2$ |
| 5 | $q_2$ | 1 | $q_3$ |
| 6 | $q_3$ | 1 | $q_4$ |

Finisce in $q_4$, lo stato accettante: **sì**.

**La stringa 001101.** Il percorso è $q_0$, $q_1$, $q_2$, $q_3$, $q_4$, $q_2$, $q_3$. A metà passa da $q_4$, ma poi ne esce, e finisce in $q_3$: **no**.

**Che linguaggio è.** I primi due simboli devono essere due 0, altrimenti non c'è una freccia da seguire. Poi si arriva in $q_4$ solo leggendo due 1 di fila, e ci si resta solo con altri 1. L'automa accetta le stringhe che **cominciano con 00 e finiscono con 11**. Controllato su tutte le stringhe fino a 12 simboli.

Un dettaglio: da $q_0$ e da $q_1$ non parte nessuna freccia con l'etichetta 1. Per la definizione di questa lezione dovrebbe essercene una per ogni simbolo. Quando una freccia manca, la lettura si blocca e la stringa è rifiutata: `011` e `1100` non sono accettate. Come si sistema la cosa, in due modi, è nelle lezioni [31](31_grammatiche_regolari_automi_non_deterministici.html) e [32](32_automi_deterministici_non_deterministici.html).

### Due domande sulle grammatiche

*Simulazione d'esame 1 del 2023/24.* «Data la grammatica G: $S \to \lambda \mid a \mid d \mid n \mid r \mid aSa \mid nSn \mid rSr$, determinare quali delle seguenti stringhe permette di generare: radar, narra, anna, naran, rara, nanna, arna.»

Le tre produzioni lunghe mettono **la stessa lettera** a sinistra e a destra di $S$. Le altre chiudono, con la stringa vuota o con una lettera sola al centro. Le stringhe generate si leggono quindi uguali nei due versi: sono le palindrome fatte con `a`, `n` e `r`, con al centro eventualmente una `d`.

- `radar`: $S \Rightarrow rSr \Rightarrow raSar \Rightarrow radar$. **Sì.**
- `anna`: $S \Rightarrow aSa \Rightarrow anSna \Rightarrow anna$, con $S \to \lambda$ all'ultimo passo. **Sì.**
- `naran`: $S \Rightarrow nSn \Rightarrow naSan \Rightarrow naran$. **Sì.**
- `narra`, `rara`, `nanna`, `arna`: non sono palindrome. **No.**

*Simulazione d'esame 2 del 2023/24.* «Data la grammatica G: $S \to \lambda \mid aSb \mid SS$, determinare quale delle seguenti stringhe permette di generare: aabb, abab, baba, abba, aaaa.»

- `aabb`: $S \Rightarrow aSb \Rightarrow aaSbb \Rightarrow aabb$. **Sì.**
- `abab`: $S \Rightarrow SS \Rightarrow aSbS \Rightarrow abS \Rightarrow abaSb \Rightarrow abab$. **Sì.**
- `baba` e `abba`: ogni `b` nasce dalla produzione $aSb$, insieme a una `a` che le sta **prima**. Una stringa generata comincia quindi con `a` e finisce con `b`. **No**, tutte e due.
- `aaaa`: ogni produzione che aggiunge una `a` aggiunge anche una `b`. **No.**

È la grammatica delle parentesi ben accoppiate, con `a` al posto della parentesi aperta e `b` al posto di quella chiusa.

Le risposte coincidono con quelle segnate nelle copie svolte che ho, e le ho ricontrollate generando con un programma tutte le stringhe dei due linguaggi fino a 10 simboli. Le due grammatiche sono libere dal contesto e non regolari.

> [!METODO] «Questa stringa si può generare?»
> 1. Guarda le produzioni e cerca di dire a parole che forma hanno le stringhe generate: palindrome, tante `a` quante `b`, un numero pari di qualcosa.
> 2. Se la stringa ha quella forma, scrivi una derivazione: parti dal simbolo iniziale e scegli le produzioni che fanno comparire i simboli giusti, dall'esterno verso l'interno.
> 3. Se non ce l'ha, trova una proprietà che **tutte** le stringhe generate hanno e la tua no: comincia con `a`, ha tante `a` quante `b`, si legge uguale nei due versi.
> 4. Ricorda la stringa vuota: se c'è la produzione $S \to \lambda$, serve per chiudere senza aggiungere simboli.

### Errori da evitare

- Dichiarare accettata una stringa perché a metà lettura si passa da uno stato accettante.
- Dimenticare che la stringa vuota è accettata solo se lo stato iniziale è accettante.
- Confondere $\to$, che sta in una produzione, con $\Rightarrow$, che è un passo di derivazione.
- Lasciare un non terminale nella stringa finale: quella non è una stringa del linguaggio.
- Chiamare regolare una grammatica con una produzione come $S \to aSb$.
- Concludere che un linguaggio non è regolare perché la grammatica data non lo è.

## Quiz

```quiz
D: Quando una macchina a stati finiti con simboli di uscita 0 e 1 è un automa a stati finiti?
+ quando, per ogni stato, tutte le frecce che vi entrano emettono lo stesso simbolo
- sempre: basta che le uscite siano 0 e 1
- quando ha esattamente uno stato accettante
- quando non ha cappi
- quando da ogni stato parte una sola freccia
= L'uscita deve dipendere solo dallo stato in cui si arriva, così la si può spostare dalle frecce agli stati. La più insidiosa è «sempre: basta che le uscite siano 0 e 1»: è una condizione necessaria, ma se in uno stato si arriva a volte con 0 e a volte con 1 non si sa se dichiararlo accettante.

D: L'automa con gli stati `P` e `D` di questa lezione, che cambia stato a ogni `a`, parte da `P` e ha `D` accettante. Quale di queste stringhe accetta?
+ `babbb`
- `abab`
- `bbbb`
- `aa`
- la stringa vuota
= Accetta le stringhe con un numero dispari di `a`: `babbb` ne ha una. La più insidiosa è `abab`: passa due volte dallo stato accettante, ma ha due `a` e finisce in `P`.

D: (Simulazione d'esame 2 del 2023/24.) L'automa con gli stati da $q_0$ a $q_4$ della sezione «Verso l'esame» accetta la stringa 001011?
+ sì: la lettura finisce nello stato accettante $q_4$
- no: la lettura finisce in $q_3$
- no: la lettura finisce in $q_2$
- sì, perché la stringa contiene due zeri iniziali
- no, perché la stringa non finisce con 0
= Il percorso è $q_0$, $q_1$, $q_2$, $q_3$, $q_2$, $q_3$, $q_4$. La più insidiosa è «sì, perché la stringa contiene due zeri iniziali»: la risposta è sì, ma i due zeri non bastano, serve anche finire con due 1.

D: (Simulazione d'esame 2 del 2023/24.) Lo stesso automa accetta la stringa 001101?
+ no: passa da $q_4$ ma finisce in $q_3$
- sì: a un certo punto raggiunge $q_4$
- sì: finisce in $q_4$
- no: si blocca al terzo simbolo
- no: finisce in $q_0$
= Dopo `0011` l'automa è in $q_4$, ma lo 0 lo riporta in $q_2$ e l'ultimo 1 in $q_3$. La più insidiosa è «sì: a un certo punto raggiunge $q_4$»: conta solo lo stato alla fine della lettura.

D: La grammatica con le produzioni $\sigma \to b\sigma$, $\sigma \to aA$, $\sigma \to b$, $A \to a\sigma$, $A \to bA$, $A \to a$ genera una di queste stringhe. Quale?
+ `aab`
- `ab`
- `a`
- `bba`
- `aaab`
= Genera le stringhe non vuote con un numero pari di `a`: `aab` ne ha due. La più insidiosa è `ab`: comincia come una derivazione valida, $\sigma \Rightarrow aA$, ma da $A$ non si può chiudere con una `b`.

D: (Simulazione d'esame 1 del 2023/24.) La grammatica $S \to \lambda \mid a \mid d \mid n \mid r \mid aSa \mid nSn \mid rSr$ genera una di queste stringhe. Quale?
+ `radar`
- `narra`
- `rara`
- `nanna`
- `arna`
= Genera palindrome: $S \Rightarrow rSr \Rightarrow raSar \Rightarrow radar$. La più insidiosa è `nanna`: sembra simmetrica, ma letta al contrario è `annan`.

D: (Simulazione d'esame 2 del 2023/24.) La grammatica $S \to \lambda \mid aSb \mid SS$ genera una di queste stringhe. Quale?
+ `abab`
- `baba`
- `abba`
- `aaaa`
- `bbaa`
= $S \Rightarrow SS \Rightarrow aSbS \Rightarrow abS \Rightarrow abaSb \Rightarrow abab$. La più insidiosa è `abba`: ha tante `a` quante `b`, ma finisce con `a`, e ogni stringa generata non vuota finisce con `b`.

D: Di che tipo è la grammatica con le sole produzioni $S \to aSb$ e $S \to ab$?
+ libera dal contesto, ma non regolare
- regolare
- dipendente dal contesto, ma non libera dal contesto
- né regolare né libera dal contesto né dipendente dal contesto
- non è una grammatica, perché ha un solo non terminale
= A sinistra c'è un solo non terminale, quindi è libera dal contesto; in $aSb$ dopo il non terminale c'è un terminale, quindi non è regolare. La più insidiosa è «regolare»: le produzioni regolari hanno il non terminale, se c'è, in ultima posizione.
```

## Esercizi

::: esercizio base Riscaldamento: eseguire un automa
L'automa con gli stati `P` e `D` legge `bbaba`. Scrivi il percorso e di' se la stringa è accettata.
::: soluzione
`P`, `P`, `P`, `D`, `D`, `P`. Finisce in `P`: non è accettata. La stringa ha due `a`.
:::

::: esercizio base Riscaldamento: una derivazione
Con la grammatica $S \to aSb$, $S \to ab$ scrivi una derivazione di `aaaabbbb`. Quante volte si usa ogni produzione?
::: soluzione
$S \Rightarrow aSb \Rightarrow aaSbb \Rightarrow aaaSbbb \Rightarrow aaaabbbb$. La prima produzione tre volte, la seconda una, all'ultimo passo.
:::

::: esercizio medio Dal linguaggio all'automa
Disegna un automa a stati finiti su $\{a, b\}$ che accetta le stringhe che finiscono con `b`.
::: soluzione
Due stati: `no`, iniziale, per «l'ultimo simbolo letto non è `b`, o non ho letto niente»; `sì`, accettante, per «l'ultimo simbolo letto è `b`». Da tutti e due gli stati: con `b` si va in `sì`, con `a` si va in `no`. È la risposta ufficiale all'esercizio 18 del §12.2, scritta al contrario: lì dopo una `a` si va in uno stato accettante e dopo una `b` in uno non accettante, qualunque sia lo stato di partenza.
:::

::: esercizio medio Una grammatica regolare
Scrivi una grammatica regolare che genera le stringhe su $\{a, b\}$ che finiscono con `b`.
::: soluzione
Un solo non terminale basta: $S \to aS$, $S \to bS$, $S \to b$. Le prime due aggiungono un simbolo qualsiasi e lasciano $S$ in fondo; l'ultima chiude con una `b`. Esempio: $S \Rightarrow aS \Rightarrow abS \Rightarrow abb$.
:::

::: esercizio esame Come nelle simulazioni
«Data la grammatica G: $S \to \lambda \mid aSb \mid SS$, determinare quali delle seguenti stringhe permette di generare: ab, aababb, abb, ba, la stringa vuota.»
::: soluzione
`ab`: sì, $S \Rightarrow aSb \Rightarrow ab$. `aababb`: sì, $S \Rightarrow aSb \Rightarrow aSSb \Rightarrow aaSbSb \Rightarrow aabSb \Rightarrow aabaSbb \Rightarrow aababb$. `abb`: no, ha più `b` che `a`. `ba`: no, comincia con `b`. La stringa vuota: sì, con $S \to \lambda$.
:::

::: esercizio difficile Perché abba non si può generare
Dimostra che la grammatica con le produzioni $S \to aSb$, $S \to bSa$, $S \to \lambda$ non genera la stringa `abba`. È il ragionamento della risposta ufficiale all'esercizio 25 del §12.3.
::: soluzione
Una derivazione comincia con una delle tre produzioni. Con $S \to \lambda$ si ottiene la stringa vuota. Se comincia con $S \Rightarrow aSb$, la stringa finale comincia con `a` e finisce con `b`. Se comincia con $S \Rightarrow bSa$, comincia con `b` e finisce con `a`. La stringa `abba` comincia e finisce con `a`: nessuno dei tre casi la produce.
:::

## Domande di ripasso

::: domanda Da che cosa è fatto un automa a stati finiti?
Da un insieme finito di simboli di ingresso, un insieme finito di stati, una funzione di stato successivo, un sottoinsieme di stati accettanti e uno stato iniziale.
:::

::: domanda Quando una stringa è accettata, e quando due automi sono equivalenti?
Una stringa è accettata se, data in ingresso all'automa, l'ultimo stato raggiunto è accettante. Due automi sono equivalenti se accettano esattamente le stesse stringhe.
:::

::: domanda Da che cosa è fatta una grammatica a struttura di frase?
Da un insieme finito di non terminali, uno di terminali, un insieme finito di produzioni e un simbolo iniziale, che è un non terminale. Il lato sinistro di ogni produzione contiene almeno un non terminale.
:::

::: domanda Che cos'è il linguaggio generato da una grammatica?
L'insieme di tutte le stringhe di soli terminali che si possono derivare dal simbolo iniziale.
:::

::: domanda Che forma hanno le produzioni di una grammatica regolare? E di una libera dal contesto?
Regolare: $A \to a$, $A \to aB$ oppure $A \to \lambda$. Libera dal contesto: $A \to \delta$, con un solo non terminale a sinistra e una stringa qualsiasi a destra.
:::

::: domanda Quando un linguaggio è regolare?
Quando esiste una grammatica regolare che lo genera.
:::

## Glossario

```glossario
Automa a stati finiti | Macchina con stati, simboli di ingresso, funzione di stato successivo, stati accettanti e stato iniziale, che accetta o rifiuta le stringhe.
Stato accettante | Stato in cui la lettura deve finire perché la stringa sia accettata; nel diagramma ha il doppio cerchio.
Stringa accettata | Stringa che porta l'automa dallo stato iniziale a uno stato accettante.
Automi equivalenti | Automi che accettano esattamente le stesse stringhe.
Linguaggio | Insieme di stringhe su un alfabeto.
Grammatica | Insieme di regole di riscrittura, con non terminali, terminali, produzioni e simbolo iniziale.
Terminale | Simbolo dell'alfabeto del linguaggio: resta nella stringa finale.
Non terminale | Simbolo di servizio, che va riscritto.
Produzione | Regola α → β: la stringa α si può riscrivere come β.
Derivazione | Catena di riscritture, ognuna con una produzione.
Linguaggio generato | Le stringhe di soli terminali derivabili dal simbolo iniziale.
BNF | Forma normale di Backus: scrittura delle produzioni con ::= e la barra per le alternative.
Grammatica regolare | Grammatica con produzioni solo della forma A → a, A → aB, A → λ.
Grammatica libera dal contesto | Grammatica in cui ogni produzione ha a sinistra un solo non terminale.
Grammatica dipendente dal contesto | Grammatica in cui un non terminale si riscrive in base ai simboli che ha intorno.
```

## Checklist

```checklist
- So dire quando una macchina a stati finiti è un automa.
- So eseguire un automa su una stringa e dire se è accettata.
- So descrivere a parole il linguaggio riconosciuto da un automa con pochi stati.
- So dire quando due automi sono equivalenti.
- So elencare le quattro componenti di una grammatica.
- So scrivere una derivazione passo per passo, con la produzione usata.
- So spiegare perché una stringa non si può generare.
- So leggere e scrivere produzioni con la barra e in BNF.
- So riconoscere una grammatica regolare e una libera dal contesto.
```

## Fonti

- Diario delle lezioni del canale B, lezione 31 del docente: «Sezione 12.2: Automi a stati finiti. Sezione 12.3 Linguaggi e Grammatiche, con particolare riferimento alle grammatiche regolari. Omessi: Example 12.3.9 e Lindenmayer grammar (quindi omesso da Definition 12.3.17 in poi)».
- R. Johnsonbaugh, *Discrete Mathematics*, nella seconda parte del libro del corso (Pearson, 2026), §12.2 e §12.3. Il libro non l'ho: le definizioni sono quelle delle risposte ufficiali alle domande di ripasso; la grammatica d'esempio, la sua derivazione e la sua forma di Backus sono le risposte agli esercizi 1, 7 e 12 del §12.3, nell'appendice pubblicata sul Moodle del canale A.
- Simulazioni d'esame 1 e 2 del 2023/24, dalle copie svolte a mano di uno studente: domanda sull'automa con cinque stati e le due domande sulle grammatiche. Le risposte sono ricontrollate con un programma.
