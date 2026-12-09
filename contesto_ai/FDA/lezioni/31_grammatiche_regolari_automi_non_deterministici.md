---
corso: FDA
lezione: "31"
titolo: "Grammatiche regolari e automi non deterministici"
docenti: Stefano Berardi
sopratitolo: Canale B · Lezione 31 · Libro, parte 2, §12.4
derivazioni: si
descrizione: >-
  Appunti della lezione 31 di Fondamenti dell'Informatica (canale B): come si ricava una grammatica regolare da un
  automa a stati finiti, perché il passaggio inverso porta agli automi non deterministici, la loro definizione, quando
  accettano una stringa, come si segue l'insieme degli stati possibili, e la costruzione dell'automa non
  deterministico a partire da una grammatica regolare.
lede: >-
  Un automa e una grammatica regolare sono lo stesso oggetto scritto in due modi: una freccia è una produzione, uno
  stato è un non terminale. Passando dalla grammatica all'automa, però, capita che da uno stato partano due frecce con
  la stessa etichetta. Per tenerne conto serve un automa che può scegliere.
materiale: libro
scheda:
  Libro: Johnsonbaugh, parte 2, §12.4
  Docente: Stefano Berardi · canale B · A.A. 2026/27
  Lezione: prevista per lunedì 14/12, 9–11
  Tempo di studio: 2 ore
fonte: >-
  Diario delle lezioni del canale B (lezione 32 del docente); risposte ufficiali alle domande di ripasso del §12.4 e
  all'esercizio 22 del §12.5 (appendice pubblicata sul Moodle del canale A); simulazione d'esame 2 del 2023/24, quiz
  sull'automa
appunti_html: appunti/FDA/31_grammatiche_regolari_automi_non_deterministici.html
genera_html: true
---

## In breve

- Da un automa a stati finiti si ricava una **grammatica regolare**: gli stati diventano non terminali, ogni freccia `x` da `S` a `S'` diventa la produzione $S \to xS'$, ogni stato accettante `S` dà $S \to \lambda$.
- La grammatica genera esattamente le stringhe che l'automa accetta: una derivazione ricalca un percorso.
- Nel verso opposto, da grammatica ad automa, da uno stato possono partire **più frecce con la stessa etichetta**, oppure nessuna.
- Un **automa non deterministico** lo permette: la funzione di stato successivo dà un **insieme** di stati, anche vuoto.
- Una stringa è accettata da un automa non deterministico se **esiste almeno un percorso** che la legge tutta e finisce in uno stato accettante.
- Da ogni grammatica regolare si costruisce un automa non deterministico che accetta proprio le stringhe generate: basta aggiungere uno stato finale `F`.

> [!CANALI]
> **Canale B.** È la lezione 32 del docente, la 31 di questi appunti, prevista per lunedì 14/12, dalle 9 alle 11. L'ho scritta **prima** della lezione, sul diario pubblicato in anticipo: «Sezione 12.4 Equivalenza tra Grammatiche Regolari e Automi non-deterministici a stati finiti». Servono gli automi e le grammatiche regolari della [lezione 30](30_automi_linguaggi_grammatiche.html).
>
> **Canali A e C.** Il libro e l'esame sono gli stessi.
>
> **Che cosa ho usato.** Il libro Pearson non ce l'ho. Le due costruzioni e le definizioni sono quelle delle risposte ufficiali alle domande di ripasso del §12.4, che le riportano per intero; i numeri dei teoremi del libro non li conosco. Gli esempi sono quelli della lezione 30, un automa scelto da me e la grammatica della risposta all'esercizio 22 del §12.5. Per ogni coppia automa-grammatica ho controllato con un programma che le stringhe accettate e quelle generate coincidano, fino a 8 o più simboli.

## Dall'automa alla grammatica

Nella [lezione 30](30_automi_linguaggi_grammatiche.html) c'erano un automa, quello delle stringhe con un numero dispari di `a`, e una grammatica regolare, e si somigliavano. A ogni passo l'automa legge un simbolo e cambia stato, la grammatica scrive un simbolo e cambia non terminale. Si può passare dall'uno all'altra con una regola meccanica.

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

La regola, per un automa qualsiasi:

> [!TEOREMA] Da un automa a una grammatica regolare (libro, §12.4, domanda di ripasso 1)
> Sia $A$ un automa a stati finiti con stato iniziale $\sigma$. Si prende come insieme dei terminali $T$ l'insieme dei simboli di ingresso, e come insieme dei non terminali $N$ l'insieme degli stati. Le produzioni sono:
>
> - $S \to xS'$ per ogni freccia con etichetta $x$ dallo stato $S$ allo stato $S'$;
> - $S \to \lambda$ per ogni stato accettante $S$.
>
> Allora la grammatica regolare $G = (N, T, P, \sigma)$ genera esattamente le stringhe accettate da $A$: $L(G) = Ac(A)$.

**Come si legge.** Ogni freccia diventa una produzione che scrive il simbolo della freccia e passa al non terminale dello stato di arrivo. Gli stati accettanti sono quelli in cui ci si può fermare: lì il non terminale si può cancellare. Il simbolo iniziale è lo stato iniziale.

Per l'automa del disegno, quattro frecce e uno stato accettante danno cinque produzioni:

| Nel diagramma | Produzione |
|---|---|
| da `P` con `b` si resta in `P` | $P \to bP$ |
| da `P` con `a` si va in `D` | $P \to aD$ |
| da `D` con `b` si resta in `D` | $D \to bD$ |
| da `D` con `a` si va in `P` | $D \to aP$ |
| `D` è accettante | $D \to \lambda$ |

La stringa `abb` è accettata con il percorso `P`, `D`, `D`, `D`. La derivazione fa gli stessi passi:

$$P \Rightarrow aD \Rightarrow abD \Rightarrow abbD \Rightarrow abb$$

A ogni passo la stringa è «quello che ho già letto» seguito da «lo stato in cui sono». L'ultimo passo, $D \to \lambda$, è possibile solo perché `D` è accettante. Una stringa che finisce in `P` non si riesce a chiudere: da $P$ non c'è nessuna produzione che toglie il non terminale.

Ho controllato che la grammatica generi tutte e sole le stringhe con un numero dispari di `a`, fino a 9 simboli.

::: prova Con la stessa grammatica, scrivi la derivazione di `bab`. Quale percorso dell'automa ricalca?
$P \Rightarrow bP \Rightarrow baD \Rightarrow babD \Rightarrow bab$. Il percorso è `P`, `P`, `D`, `D`.
:::

> [!RICORDA]
> - Stati → non terminali; simboli di ingresso → terminali; stato iniziale → simbolo iniziale.
> - Freccia `x` da `S` a `S'` → $S \to xS'$. Stato accettante `S` → $S \to \lambda$.
> - Una derivazione ricalca un percorso.

## Il viaggio inverso si inceppa

Proviamo il contrario con la grammatica regolare della lezione 30, quella dell'esercizio 1 del §12.3:

$$\sigma \to b\sigma \qquad \sigma \to aA \qquad \sigma \to b \qquad A \to a\sigma \qquad A \to bA \qquad A \to a$$

I non terminali $\sigma$ e $A$ diventano stati. La produzione $\sigma \to aA$ diventa una freccia `a` da $\sigma$ ad $A$, e fin qui va bene. I guai sono due.

1. La produzione $\sigma \to b$ scrive una `b` e **finisce**: a destra non c'è un non terminale, quindi non c'è uno stato in cui andare. Serve uno stato nuovo, che chiamo `F` come «finale», accettante: la produzione diventa una freccia `b` da $\sigma$ a `F`.
2. Ora da $\sigma$ partono **due frecce con l'etichetta `b`**: una verso $\sigma$, per $\sigma \to b\sigma$, e una verso `F`, per $\sigma \to b$. Leggendo una `b` nello stato $\sigma$, dove si va?

La funzione di stato successivo di un automa deve dare **uno** stato per ogni coppia. Qui ne darebbe due. Lo stesso succede da $A$ con `a`. E da `F` non parte nessuna freccia: la funzione non darebbe nessuno stato.

Quello che si ottiene non è un automa nel senso della lezione 30. È un oggetto più generale.

::: prova Nella grammatica qui sopra, da quali produzioni vengono le due frecce `a` che partono da $A$? Dove vanno?
Da $A \to a\sigma$, che va in $\sigma$, e da $A \to a$, che va nel nuovo stato `F`.
:::

> [!RICORDA]
> - Una produzione $S \to x$, senza non terminale a destra, vuole uno stato finale in più.
> - Due produzioni $S \to xS'$ e $S \to xS''$ danno due frecce uguali dallo stesso stato.

## L'automa non deterministico

Si cambia la definizione in un punto solo: la funzione di stato successivo non dà uno stato, ma un insieme di stati.

> [!DEF] Automa non deterministico a stati finiti (libro, §12.4, domanda di ripasso 2)
> Un **automa non deterministico a stati finiti** $A = (I, S, f, \mathcal{A}, \sigma)$ è fatto di un insieme finito $I$ di simboli di ingresso, un insieme finito $S$ di stati, una funzione di stato successivo $f$ da $S \times I$ in $\mathcal{P}(S)$, un sottoinsieme $\mathcal{A}$ di $S$ di stati accettanti e uno stato iniziale $\sigma$.

**Come si legge.** $\mathcal{P}(S)$ è l'insieme delle parti di $S$: i suoi elementi sono i sottoinsiemi di $S$. Quindi $f(S_1, x)$ non è uno stato, è un **insieme di stati**: quelli in cui si può andare da $S_1$ leggendo $x$. Può contenere uno stato, più stati, o nessuno. Nel diagramma: da uno stato possono partire più frecce con la stessa etichetta, oppure nessuna. Gli automi della lezione 30, per distinguerli, si chiamano **deterministici**: sono il caso particolare in cui ogni insieme ha esattamente un elemento.

Un esempio costruito apposta. Tre stati, `0`, `1` e `2`; stato iniziale `0`; accettante `2`.

```grafico
titolo: Un automa non deterministico. Dallo stato `0` partono due frecce con l'etichetta `a`: una torna in `0`, l'altra va in `1`. Dallo stato `1` non parte nessuna freccia `a`, e dallo stato `2` non parte niente
x: 0 10
y: 1.5 4.7
assi: no
griglia: no
cerchio: 1.9 2.6 0.55 | blu
testo: 1.9 2.6 | blu | "0"
cerchio: 5 2.6 0.55 | blu
testo: 5 2.6 | blu | "1"
cerchio: 8.1 2.6 0.55 | blu
cerchio: 8.1 2.6 0.42 | blu
testo: 8.1 2.6 | blu | "2"
freccia: 0.6 2.6 1.31 2.6 | accento
freccia: 2.45 2.6 4.41 2.6 | grigio
testo: 3.43 2.94 | grigio | "a"
freccia: 5.55 2.6 7.51 2.6 | grigio
testo: 6.53 2.94 | grigio | "b"
arco: 1.9 3.39 0.36 -1.1 4.24 | grigio
freccia: 1.6 3.19 1.74 3.07 | grigio
testo: 1.9 4.05 | grigio | "a, b"
```

| Stato | con `a` | con `b` |
|---|---|---|
| `0` | $\{0, 1\}$ | $\{0\}$ |
| `1` | $\emptyset$ | $\{2\}$ |
| `2` | $\emptyset$ | $\emptyset$ |

Dallo stato `0`, leggendo `a`, l'automa può restare in `0` oppure passare in `1`: è una scelta. Dallo stato `1`, leggendo `a`, non può andare da nessuna parte: quel tentativo si blocca.

::: prova Nella tabella, quanto vale $f(1, b)$? E $f(2, a)$? Che cosa vuol dire l'insieme vuoto in un diagramma?
$f(1, b) = \{2\}$ e $f(2, a) = \emptyset$. L'insieme vuoto vuol dire che da quello stato non parte nessuna freccia con quel simbolo.
:::

> [!RICORDA]
> - Non deterministico: $f$ dà un insieme di stati, anche vuoto.
> - Nel diagramma: più frecce uguali dallo stesso stato, o nessuna.
> - Deterministico = ogni insieme ha esattamente un elemento.

## Quando una stringa è accettata

Con un automa deterministico una stringa ha un solo percorso. Con uno non deterministico può averne molti, alcuni che finiscono bene, altri male, altri che si bloccano a metà. Bisogna decidere quale conta.

> [!DEF] Stringa accettata da un automa non deterministico (libro, §12.4, domanda di ripasso 3)
> Una stringa $\alpha$ è **accettata** da un automa non deterministico $A$ se nel diagramma di transizione di $A$ c'è **qualche** percorso che rappresenta $\alpha$, comincia dallo stato iniziale e finisce in uno stato accettante.

**Come si legge.** Basta un percorso buono. Non importa quanti altri falliscano. È un «esiste»: per mostrare che una stringa è accettata si esibisce un percorso; per mostrare che è rifiutata bisogna escluderli tutti. Due automi non deterministici sono **equivalenti**, come quelli deterministici, se accettano le stesse stringhe.

**Esempio svolto.** L'automa di prima legge `abab`. I tentativi possibili sono tre:

| Tentativo | Percorso | Esito |
|---|---|---|
| resta sempre in `0` | `0`, `0`, `0`, `0`, `0` | finisce in `0`: non accettante |
| passa in `1` alla prima `a` | `0`, `1`, `2`, e poi? | bloccato: da `2` con `a` non si va da nessuna parte |
| passa in `1` alla seconda `a` | `0`, `0`, `0`, `1`, `2` | finisce in `2`: accettante |

Il terzo percorso va bene: `abab` è **accettata**.

Provare i tentativi uno per uno diventa lungo. Il modo ordinato è tenere, dopo ogni simbolo, l'**insieme di tutti gli stati in cui l'automa potrebbe trovarsi**:

| Dopo aver letto | Stati possibili |
|---|---|
| niente | $\{0\}$ |
| `a` | $\{0, 1\}$ |
| `ab` | $\{0, 2\}$ |
| `aba` | $\{0, 1\}$ |
| `abab` | $\{0, 2\}$ |

A ogni passo, da ognuno degli stati possibili si seguono tutte le frecce con il simbolo letto, e si mettono insieme gli arrivi. La stringa è accettata se alla fine l'insieme **contiene almeno uno stato accettante**. Qui contiene `2`.

Che linguaggio è? Lo stato `1` vuol dire «scommetto che la `a` appena letta è la penultima lettera», e la scommessa è vinta se dopo viene una `b` e poi la stringa finisce. L'automa accetta le stringhe che **finiscono con `ab`**. Controllato fino a 9 simboli.

::: prova Con lo stesso automa, scrivi gli insiemi degli stati possibili leggendo `aba`. È accettata?
$\{0\}$, poi $\{0, 1\}$, poi $\{0, 2\}$, poi $\{0, 1\}$. L'ultimo insieme non contiene `2`: rifiutata. Infatti `aba` non finisce con `ab`.
:::

> [!RICORDA]
> - Accettata se esiste almeno un percorso completo che finisce in uno stato accettante.
> - Metodo: l'insieme degli stati possibili dopo ogni simbolo.
> - Alla fine basta che l'insieme contenga uno stato accettante.

## Dalla grammatica regolare all'automa

Con gli automi non deterministici il viaggio inverso non si inceppa più.

> [!TEOREMA] Da una grammatica regolare a un automa non deterministico (libro, §12.4, domanda di ripasso 5)
> Sia $G = (N, T, P, \sigma)$ una grammatica regolare. Si costruisce un automa non deterministico così:
>
> - i simboli di ingresso sono i terminali $T$;
> - gli stati sono i non terminali $N$, più uno stato nuovo $F$;
> - $f(S, x)$ contiene ogni $S'$ per cui $S \to xS'$ è una produzione, e contiene $F$ se $S \to x$ è una produzione;
> - gli stati accettanti sono $F$ e tutti gli $S$ per cui $S \to \lambda$ è una produzione;
> - lo stato iniziale è $\sigma$.
>
> Allora l'automa accetta esattamente le stringhe di $L(G)$.

**Come si legge.** È la regola di prima al contrario, con le due toppe: lo stato `F` per le produzioni che finiscono con un terminale, e gli insiemi per le produzioni che dallo stesso non terminale scrivono lo stesso simbolo in modi diversi.

Per la grammatica con $\sigma$ e $A$:

| Produzione | Freccia |
|---|---|
| $\sigma \to b\sigma$ | `b` da $\sigma$ a $\sigma$ |
| $\sigma \to aA$ | `a` da $\sigma$ ad $A$ |
| $\sigma \to b$ | `b` da $\sigma$ a `F` |
| $A \to a\sigma$ | `a` da $A$ a $\sigma$ |
| $A \to bA$ | `b` da $A$ ad $A$ |
| $A \to a$ | `a` da $A$ a `F` |

Nessuna produzione va nella stringa vuota: l'unico stato accettante è `F`.

```grafico
titolo: L'automa non deterministico della grammatica con $\sigma$ e $A$. Da $\sigma$ partono due frecce `b`, una verso $\sigma$ stessa e una verso `F`; da $A$ due frecce `a`, verso $\sigma$ e verso `F`. Lo stato `F`, aggiunto dalla costruzione, è l'unico accettante
x: 0 10
y: 0.4 6.3
assi: no
griglia: no
cerchio: 2.2 4.3 0.55 | blu
testo: 2.2 4.3 | blu | "σ"
cerchio: 7.8 4.3 0.55 | blu
testo: 7.8 4.3 | blu | "A"
cerchio: 5 1.3 0.55 | blu
cerchio: 5 1.3 0.42 | blu
testo: 5 1.3 | blu | "F"
freccia: 0.9 4.3 1.61 4.3 | accento
freccia: 2.7 4.52 7.26 4.52 | grigio
testo: 4.98 4.86 | grigio | "a"
freccia: 7.3 4.08 2.74 4.08 | grigio
testo: 5.02 3.74 | grigio | "a"
freccia: 2.57 3.89 4.59 1.72 | grigio
testo: 3.33 2.58 | grigio | "b"
freccia: 7.43 3.89 5.41 1.72 | grigio
testo: 6.67 2.58 | grigio | "a"
arco: 2.2 5.09 0.36 -1.1 4.24 | grigio
freccia: 1.9 4.89 2.04 4.77 | grigio
testo: 2.2 5.75 | grigio | "b"
arco: 7.8 5.09 0.36 -1.1 4.24 | grigio
freccia: 7.5 4.89 7.64 4.77 | grigio
testo: 7.8 5.75 | grigio | "b"
```

La tabella: $f(\sigma, a) = \{A\}$, $f(\sigma, b) = \{\sigma, F\}$, $f(A, a) = \{\sigma, F\}$, $f(A, b) = \{A\}$, e da `F` sempre l'insieme vuoto.

La stringa `bbabbab`, che nella lezione 30 aveva una derivazione in sette passi, letta dall'automa:

| Dopo aver letto | Stati possibili |
|---|---|
| niente | $\{\sigma\}$ |
| `b` | $\{\sigma, F\}$ |
| `bb` | $\{\sigma, F\}$ |
| `bba` | $\{A\}$ |
| `bbab` | $\{A\}$ |
| `bbabb` | $\{A\}$ |
| `bbabba` | $\{\sigma, F\}$ |
| `bbabbab` | $\{\sigma, F\}$ |

L'ultimo insieme contiene `F`: accettata. Il percorso buono è $\sigma$, $\sigma$, $\sigma$, $A$, $A$, $A$, $\sigma$, `F`: gli stessi non terminali della derivazione, nello stesso ordine. Andare in `F` è la scommessa «questo è l'ultimo simbolo»: se dopo ne arriva un altro, quel tentativo si blocca.

Automa e grammatica coincidono su tutte le stringhe fino a 8 simboli: sono le stringhe non vuote con un numero pari di `a`.

::: prova Costruisci l'automa non deterministico della grammatica $S \to aS$, $S \to bS$, $S \to aB$, $B \to b$. Lo riconosci?
Stati $S$, $B$ e `F`. Da $S$: con `a` in $\{S, B\}$, con `b` in $\{S\}$. Da $B$: con `b` in $\{F\}$. Accettante `F`. È l'automa che accetta le stringhe che finiscono con `ab`, con gli stati chiamati $S$, $B$, `F` al posto di `0`, `1`, `2`.
:::

> [!RICORDA]
> - Non terminali più `F` → stati.
> - $S \to xS'$ → freccia `x` verso $S'$; $S \to x$ → freccia `x` verso `F`; $S \to \lambda$ → $S$ accettante.
> - L'automa che si ottiene è, in generale, non deterministico.

## A che punto siamo

Le due costruzioni di questa lezione collegano tre modi di descrivere un linguaggio:

```grafico
titolo: Il giro delle equivalenze. Le due frecce piene sono le costruzioni di questa lezione. Quella tratteggiata, da un automa non deterministico a uno deterministico equivalente, è l'argomento della lezione 32: con quella il giro si chiude
x: 0 10
y: 0.3 6.4
assi: no
griglia: no
poligono: 2.1 4.9 7.9 4.9 7.9 6.0 2.1 6.0 | blu | pieno
testo: 5 5.45 | blu | "automa deterministico"
poligono: 0.1 1.0 4.75 1.0 4.75 2.1 0.1 2.1 | verde | pieno
testo: 2.42 1.55 | verde | "grammatica regolare"
poligono: 5.35 1.0 9.9 1.0 9.9 2.1 5.35 2.1 | ambra | pieno
testo: 7.62 1.55 | ambra | "non deterministico"
freccia: 3.9 4.85 2.6 2.15 | verde
testo: 1.7 3.5 | verde | "produzioni"
freccia: 4.8 1.55 5.3 1.55 | ambra
testo: 5 0.6 | ambra | "si aggiunge F"
freccia: 7.3 2.15 6.1 4.85 | grigio | tratteggio
testo: 8.3 3.5 | grigio | "lezione 32"
```

- Ogni automa deterministico dà una grammatica regolare con lo stesso linguaggio.
- Ogni grammatica regolare dà un automa non deterministico con lo stesso linguaggio.
- Un automa deterministico è anche un automa non deterministico, in cui ogni insieme ha un solo elemento.

Manca un pezzo: da un automa non deterministico tornare a uno deterministico. Senza quello, potrebbe esserci un linguaggio che ha una grammatica regolare ma nessun automa deterministico. La [lezione 32](32_automi_deterministici_non_deterministici.html) mostra che non succede.

::: prova L'automa della simulazione d'esame con gli stati da $q_0$ a $q_4$, in cui da $q_0$ e da $q_1$ manca la freccia per il simbolo 1, è un automa deterministico secondo la definizione della lezione 30? E secondo quella di questa lezione?
Secondo la definizione della lezione 30 no: la funzione di stato successivo non è definita per $(q_0, 1)$ e $(q_1, 1)$. È invece un automa non deterministico: basta porre $f(q_0, 1) = f(q_1, 1) = \emptyset$, e tutti gli altri valori sono insiemi con un solo stato.
:::

> [!RICORDA]
> - Automa deterministico → grammatica regolare → automa non deterministico.
> - Una freccia che manca = insieme vuoto: la lettura si blocca.

## I simboli di questa lezione

| Simbolo | Si legge | Vuol dire | Esempio |
|---|---|---|---|
| $S \to xS'$ | «esse si riscrive x esse primo» | la produzione di una freccia `x` da $S$ a $S'$ | $P \to aD$ |
| $S \to \lambda$ | «esse si riscrive lambda» | lo stato $S$ è accettante | $D \to \lambda$ |
| $\mathcal{P}(S)$ | «parti di esse» | l'insieme dei sottoinsiemi di $S$ | $\{0, 1\}$ è un suo elemento |
| $f(S, x)$ | «effe di esse, x» | l'insieme degli stati raggiungibili da $S$ leggendo $x$ | $f(0, a) = \{0, 1\}$ |
| $\emptyset$ | «insieme vuoto» | nessuna freccia: la lettura si blocca | $f(1, a) = \emptyset$ |
| $F$ | «effe» | lo stato finale aggiunto nella costruzione | freccia `b` da $\sigma$ a $F$ |
| $L(G) = Ac(A)$ | «elle di gi uguale a ci di a» | la grammatica genera le stringhe che l'automa accetta | il risultato delle due costruzioni |

## Verso l'esame

Nelle simulazioni del 2023/24 che ho, le due costruzioni non sono chieste direttamente: servono per rispondere alle domande sul **tipo di linguaggio** di un automa, che sono nella prossima lezione. Quello che conviene saper fare:

1. scrivere la **grammatica regolare** di un automa disegnato;
2. disegnare l'**automa non deterministico** di una grammatica regolare;
3. decidere se un automa non deterministico **accetta** una stringa, con gli insiemi di stati possibili;
4. riconoscere quando un diagramma **non è deterministico**: due frecce uguali da uno stato, o una freccia che manca.

### Una domanda sul modello, letta insieme

La simulazione d'esame 2 chiede, sull'automa con gli stati da $q_0$ a $q_4$: «Il linguaggio accettato dall'automa in Figura descrive un linguaggio regolare?». Per rispondere «sì» con una prova in mano basta scrivere una grammatica regolare che lo genera. La domanda, riformulata: **scrivi la grammatica regolare dell'automa**.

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

**Soluzione.** Una produzione per freccia, più una per lo stato accettante:

| Stato | Produzioni |
|---|---|
| $q_0$ | $q_0 \to 0q_1$ |
| $q_1$ | $q_1 \to 0q_2$ |
| $q_2$ | $q_2 \to 0q_2$, $q_2 \to 1q_3$ |
| $q_3$ | $q_3 \to 0q_2$, $q_3 \to 1q_4$ |
| $q_4$ | $q_4 \to 1q_4$, $q_4 \to 0q_2$, $q_4 \to \lambda$ |

Il simbolo iniziale è $q_0$. Le frecce che mancano non danno nessuna produzione: da $q_0$ non si può scrivere un 1.

La derivazione di 001011 ricalca il percorso della lezione 30:

$$q_0 \Rightarrow 0q_1 \Rightarrow 00q_2 \Rightarrow 001q_3 \Rightarrow 0010q_2 \Rightarrow 00101q_3 \Rightarrow 001011q_4 \Rightarrow 001011$$

Ho controllato che questa grammatica generi esattamente le stringhe che cominciano con 00 e finiscono con 11, fino a 11 simboli. Ogni produzione ha una delle forme ammesse: la grammatica è regolare, e quindi lo è il linguaggio.

> [!METODO] Le due traduzioni
> **Dal diagramma alla grammatica.**
> 1. Un non terminale per stato; il simbolo iniziale è lo stato iniziale.
> 2. Per ogni freccia `x` da `S` a `S'` scrivi $S \to xS'$.
> 3. Per ogni stato accettante `S` scrivi $S \to \lambda$.
>
> **Dalla grammatica al diagramma.**
> 1. Uno stato per non terminale, più lo stato `F`, accettante.
> 2. Per ogni $S \to xS'$ una freccia `x` da `S` a `S'`; per ogni $S \to x$ una freccia `x` da `S` a `F`.
> 3. Per ogni $S \to \lambda$ rendi accettante `S`.
> 4. Non stupirti se da uno stato partono due frecce uguali.

### Errori da evitare

- Dimenticare la produzione $S \to \lambda$ per gli stati accettanti: la grammatica non genererebbe niente.
- Mettere $S \to \lambda$ anche per gli stati non accettanti.
- Rifiutare una stringa perché **un** percorso dell'automa non deterministico fallisce: vanno esclusi tutti.
- Accettarla perché un percorso passa da uno stato accettante prima della fine.
- Confondere $f(S, x) = \emptyset$, che è un valore lecito, con una funzione «sbagliata».

## Quiz

```quiz
D: Nella grammatica ricavata da un automa a stati finiti, quale produzione corrisponde a uno stato accettante `S`?
+ $S \to \lambda$
- $S \to S$
- $S \to xS$ per ogni simbolo $x$
- $\sigma \to S$, dove $\sigma$ è lo stato iniziale
- nessuna: gli stati accettanti non danno produzioni
= In uno stato accettante la lettura può finire, quindi il non terminale si può cancellare. La più insidiosa è «nessuna: gli stati accettanti non danno produzioni»: senza quelle produzioni nessuna derivazione riuscirebbe a togliere l'ultimo non terminale.

D: Un automa a stati finiti ha 6 frecce e 2 stati accettanti. Quante produzioni ha la grammatica regolare che se ne ricava?
N: 8
= Una produzione per freccia e una per stato accettante.

D: Che cosa cambia nella definizione passando da un automa deterministico a uno non deterministico?
+ la funzione di stato successivo dà un insieme di stati invece di un solo stato
- gli stati accettanti possono essere più di uno
- gli stati possono essere infiniti
- lo stato iniziale non è più unico
- i simboli di ingresso possono avere più di un carattere
= È l'unica differenza: $f$ va da $S \times I$ in $\mathcal{P}(S)$. La più insidiosa è «gli stati accettanti possono essere più di uno»: possono esserlo anche in un automa deterministico.

D: Quando un automa non deterministico accetta una stringa?
+ quando esiste almeno un percorso che la legge tutta e finisce in uno stato accettante
- quando tutti i percorsi che la leggono finiscono in uno stato accettante
- quando almeno un percorso passa da uno stato accettante
- quando nessun percorso si blocca
- quando il numero di percorsi che finiscono bene supera quello dei percorsi che finiscono male
= Basta un percorso buono. La più insidiosa è «quando tutti i percorsi che la leggono finiscono in uno stato accettante»: è la condizione sbagliata più naturale, ma con quella l'automa che accetta le stringhe che finiscono con `ab` non accetterebbe nemmeno `ab`.

D: L'automa non deterministico con gli stati `0`, `1`, `2` di questa lezione legge `ab`. Qual è l'insieme degli stati possibili alla fine?
+ $\{0, 2\}$
- $\{2\}$
- $\{0, 1\}$
- $\{0, 1, 2\}$
- $\{0\}$
= Dopo `a` gli stati possibili sono 0 e 1; con `b` da 0 si resta in 0 e da 1 si va in 2. La più insidiosa è $\{2\}$: è lo stato in cui finisce il percorso buono, ma c'è anche il percorso che resta sempre in 0.

D: Nella costruzione dell'automa da una grammatica regolare, a che cosa serve lo stato `F`?
+ a dare una destinazione alle produzioni $S \to x$, che scrivono un terminale e finiscono
- a raccogliere le stringhe rifiutate
- a sostituire lo stato iniziale
- a rendere l'automa deterministico
- a rappresentare la stringa vuota
= Una produzione senza non terminale a destra non ha uno stato in cui andare: va in `F`, che è accettante. La più insidiosa è «a rappresentare la stringa vuota»: la stringa vuota entra in gioco con le produzioni $S \to \lambda$, che rendono accettante `S`.

D: La grammatica regolare ha le produzioni $S \to aS$, $S \to aB$, $B \to b$. Nell'automa che se ne costruisce, quanto vale $f(S, a)$?
+ $\{S, B\}$
- $\{S\}$
- $\{B\}$
- $\{S, B, F\}$
- $\emptyset$
= Due produzioni partono da $S$ scrivendo `a`: una va in $S$, l'altra in $B$. La più insidiosa è $\{S, B, F\}$: `F` ci sarebbe solo con una produzione $S \to a$.

D: (Sul modello della simulazione d'esame 2 del 2023/24.) Nella grammatica regolare dell'automa con gli stati da $q_0$ a $q_4$, quali sono le produzioni che hanno $q_4$ a sinistra?
+ $q_4 \to 1q_4$, $q_4 \to 0q_2$, $q_4 \to \lambda$
- $q_4 \to 1q_4$, $q_4 \to 0q_2$
- $q_4 \to \lambda$
- $q_3 \to 1q_4$, $q_4 \to 1q_4$
- $q_4 \to 1$, $q_4 \to 0$
= Da $q_4$ partono il cappio con 1 e la freccia con 0 verso $q_2$; in più $q_4$ è accettante. La più insidiosa è «$q_4 \to 1q_4$, $q_4 \to 0q_2$»: sono le due frecce, ma senza $q_4 \to \lambda$ la grammatica non genera nessuna stringa.
```

## Esercizi

::: esercizio base Riscaldamento: da automa a grammatica
Un automa su $\{a, b\}$ ha due stati: `no`, iniziale, e `sì`, accettante. Da tutti e due, con `b` si va in `sì` e con `a` si va in `no`. Scrivi la grammatica regolare e una derivazione di `ab`.
::: soluzione
Chiamo $N$ e $Y$ i non terminali di `no` e `sì`. Produzioni: $N \to aN$, $N \to bY$, $Y \to aN$, $Y \to bY$, $Y \to \lambda$. Simbolo iniziale $N$. Derivazione: $N \Rightarrow aN \Rightarrow abY \Rightarrow ab$.
:::

::: esercizio base Riscaldamento: insiemi di stati
Con l'automa non deterministico degli stati `0`, `1`, `2`, scrivi gli insiemi degli stati possibili leggendo `bab`. È accettata?
::: soluzione
$\{0\}$, poi con `b` $\{0\}$, poi con `a` $\{0, 1\}$, poi con `b` $\{0, 2\}$. Contiene `2`: accettata.
:::

::: esercizio medio Da grammatica ad automa
Costruisci l'automa non deterministico della grammatica con le produzioni $S \to aA$, $S \to a$, $A \to bS$. Quali stringhe accetta?
::: soluzione
Stati $S$, $A$, `F`; iniziale $S$; accettante `F`. $f(S, a) = \{A, F\}$, $f(A, b) = \{S\}$, tutti gli altri valori sono vuoti. Accetta `a`, `aba`, `ababa`…: una `a`, preceduta da un numero qualsiasi di coppie `ab`.
:::

::: esercizio medio L'esercizio 22 del §12.5
La risposta ufficiale all'esercizio 22 del §12.5 è una grammatica regolare: $\sigma_0 \to a\sigma_1$, $\sigma_0 \to b\sigma_2$, $\sigma_0 \to a$, $\sigma_1 \to a\sigma_0$, $\sigma_1 \to a\sigma_2$, $\sigma_1 \to b\sigma_1$, $\sigma_1 \to b$, $\sigma_2 \to b\sigma_0$. Scrivi la tabella dell'automa non deterministico corrispondente.
::: soluzione
Stati $\sigma_0$, $\sigma_1$, $\sigma_2$ e `F`; accettante `F`.

| Stato | con `a` | con `b` |
|---|---|---|
| $\sigma_0$ | $\{\sigma_1, F\}$ | $\{\sigma_2\}$ |
| $\sigma_1$ | $\{\sigma_0, \sigma_2\}$ | $\{\sigma_1, F\}$ |
| $\sigma_2$ | $\emptyset$ | $\{\sigma_0\}$ |
| `F` | $\emptyset$ | $\emptyset$ |

Le stringhe più corte accettate sono `a`, `ab`, `aaa`, `abb`, `bba`. Ho controllato con un programma che automa e grammatica coincidano fino a 8 simboli.
:::

::: esercizio esame Accettata o no
«Considera l'automa non deterministico con stati `0`, `1`, `2`, stato iniziale `0`, stato accettante `2`, e funzione: da `0` con `a` in $\{0, 1\}$, da `0` con `b` in $\{0\}$, da `1` con `b` in $\{2\}$, vuoto altrimenti. La stringa `abba` è accettata? La stringa `baab` è accettata?»
::: soluzione
`abba`: $\{0\}$, $\{0, 1\}$, $\{0, 2\}$, $\{0\}$, $\{0, 1\}$. Non contiene `2`: no. `baab`: $\{0\}$, $\{0\}$, $\{0, 1\}$, $\{0, 1\}$, $\{0, 2\}$. Contiene `2`: sì. Coerente con «finisce con `ab`».
:::

::: esercizio difficile Perché la costruzione funziona
Spiega perché, nell'automa costruito da una grammatica regolare, a ogni derivazione di una stringa corrisponde un percorso che la accetta.
::: soluzione
In una grammatica regolare ogni stringa di una derivazione ha la forma «terminali già scritti, poi un non terminale». Un passo che usa $S \to xS'$ aggiunge $x$ e cambia il non terminale da $S$ a $S'$: nell'automa c'è la freccia $x$ da $S$ a $S'$. L'ultimo passo usa $S \to x$, e nell'automa c'è la freccia $x$ da $S$ a `F`, che è accettante; oppure usa $S \to \lambda$, e allora $S$ è accettante e il percorso si ferma lì. Mettendo in fila le frecce si ottiene un percorso dallo stato iniziale a uno stato accettante che legge proprio i terminali scritti. Il ragionamento si rovescia: un percorso che accetta dà una derivazione.
:::

## Domande di ripasso

::: domanda Come si costruisce una grammatica regolare a partire da un automa a stati finiti?
I terminali sono i simboli di ingresso, i non terminali gli stati, il simbolo iniziale lo stato iniziale. C'è una produzione $S \to xS'$ per ogni freccia `x` da `S` a `S'`, e una produzione $S \to \lambda$ per ogni stato accettante.
:::

::: domanda Da che cosa è fatto un automa non deterministico a stati finiti?
Da simboli di ingresso, stati, una funzione di stato successivo che a ogni coppia stato-simbolo associa un insieme di stati, un insieme di stati accettanti e uno stato iniziale.
:::

::: domanda Quando una stringa è accettata da un automa non deterministico?
Quando nel diagramma esiste qualche percorso che rappresenta la stringa, parte dallo stato iniziale e finisce in uno stato accettante.
:::

::: domanda Come si costruisce un automa non deterministico a partire da una grammatica regolare?
Gli stati sono i non terminali più uno stato nuovo `F`. La funzione manda $(S, x)$ nell'insieme degli $S'$ con $S \to xS'$, più `F` se c'è $S \to x$. Sono accettanti `F` e gli $S$ con $S \to \lambda$.
:::

## Glossario

```glossario
Automa deterministico | Automa in cui per ogni stato e ogni simbolo c'è esattamente uno stato successivo.
Automa non deterministico | Automa in cui la funzione di stato successivo dà un insieme di stati, anche vuoto.
Insieme delle parti | L'insieme di tutti i sottoinsiemi di un insieme.
Percorso | Sequenza di stati collegati da frecce le cui etichette, lette in ordine, formano la stringa.
Stati possibili | L'insieme degli stati in cui un automa non deterministico può trovarsi dopo aver letto una parte della stringa.
Stato finale F | Lo stato accettante aggiunto quando si costruisce un automa da una grammatica regolare.
Automi equivalenti | Automi, deterministici o no, che accettano le stesse stringhe.
```

## Checklist

```checklist
- So scrivere la grammatica regolare di un automa disegnato.
- So far corrispondere una derivazione a un percorso dell'automa.
- So dire che cosa cambia tra automa deterministico e non deterministico.
- So leggere una tabella in cui i valori sono insiemi di stati.
- So decidere se un automa non deterministico accetta una stringa con gli insiemi di stati possibili.
- So costruire l'automa non deterministico di una grammatica regolare, con lo stato F.
- So riconoscere un diagramma non deterministico: frecce doppie o mancanti.
```

## Fonti

- Diario delle lezioni del canale B, lezione 32 del docente: «Sezione 12.4 Equivalenza tra Grammatiche Regolari e Automi non-deterministici a stati finiti».
- R. Johnsonbaugh, *Discrete Mathematics*, nella seconda parte del libro del corso (Pearson, 2026), §12.4. Il libro non l'ho: le due costruzioni e le definizioni sono quelle delle risposte ufficiali alle domande di ripasso 1–5 del §12.4; la grammatica dell'ultimo esercizio medio è la risposta all'esercizio 22 del §12.5. Appendice pubblicata sul Moodle del canale A.
- Simulazione d'esame 2 del 2023/24, dalla copia svolta a mano di uno studente: l'automa con cinque stati. La grammatica che ne ricavo è controllata con un programma.
