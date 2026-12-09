---
corso: FDA
lezione: S9
tipo: riassunto
titolo: "Settimana 9: stringhe, relazioni, circuiti e algebre di Boole"
data: 2026-11-27
docenti: Stefano Berardi
sopratitolo: Riassunto settimanale · Fondamenti dell'Informatica · Canale B · 23/11 – 27/11/2026
descrizione: >-
  Riassunto della settimana 9 di Fondamenti dell'Informatica (canale B): concatenazione e sottostringhe, le proprietà
  riflessiva, simmetrica e antisimmetrica delle relazioni, i circuiti combinatori con le loro leggi, le algebre di
  Boole e le deduzioni equazionali.
lede: >-
  Le tre lezioni della settimana in poche pagine: la fine del capitolo sulle stringhe e l'inizio delle relazioni, poi
  il salto al capitolo 11, dove le porte della prima lezione diventano formule con le loro leggi, e le leggi
  diventano la definizione di algebra di Boole.
materiale: libro
simboli_logici: si
scheda:
  Lezioni: "[23](23_stringhe_concatenazione_relazioni.html) lun 23/11, §3.2 e §3.3 · [24](24_circuiti_combinatori_algebre_boole.html) gio 26/11, §11.1–11.3 · [25](25_algebre_boole_deduzioni_equazionali.html) ven 27/11, §11.3"
  Tempo di ripasso: 40 minuti
fonte: >-
  Gli appunti delle lezioni 23, 24 e 25 di Fondamenti dell'Informatica (canale B), scritti sul diario del docente e
  sulle risposte ufficiali alle domande del libro; simulazioni d'esame 1 e 2 del 2023/24
appunti_html: appunti/FDA/riassunto_settimana_09.html
genera_html: true
---

## In breve

- **Concatenare** due stringhe è scriverle una dopo l'altra: le lunghezze si sommano e l'ordine conta. Una **sottostringa** è un pezzo di simboli consecutivi.
- Rovesciare una stringa è una funzione **biiettiva**. La concatenazione, come funzione di una coppia di stringhe, è **suriettiva ma non iniettiva**.
- Una **relazione** su un insieme è un insieme di coppie. **Riflessiva**: tutti i cappi. **Simmetrica**: ogni freccia ha il ritorno. **Antisimmetrica**: mai andata e ritorno tra due punti diversi.
- Un **circuito combinatorio** non ha memoria: la sua uscita dipende solo dagli ingressi, e si descrive con una tabella logica o con un'**espressione booleana**.
- Cinque coppie di leggi: **associativa, commutativa, distributiva, identità, complemento**. Un insieme con operazioni che le rispettano è un'**algebra di Boole**.
- Dalle dieci leggi se ne **deducono** altre, un passo alla volta: idempotenza, assorbimento, De Morgan. Per dire che un'uguaglianza non vale basta un caso con i bit.

> [!NOTA] Le lezioni della settimana
> Lunedì 23/11 la lezione 23, che chiude il §3.2 e comincia il §3.3. Giovedì 26/11 la 24 e venerdì 27/11 la 25, sul capitolo 11. Il docente salta il resto del capitolo 3: le relazioni transitive e gli ordini tornano nella [lezione 34](34_ripasso_relazioni_ordine_equivalenza.html), a gennaio.

## 23 · Stringhe e relazioni (lun 23/11)

La lezione ha due parti: la fine del capitolo sulle stringhe, con due operazioni viste come funzioni, e le prime tre proprietà delle relazioni.

```grafico
titolo: La concatenazione di aab, in blu, e cabd, in ambra. I simboli della prima restano nel loro ordine, seguiti da quelli della seconda: la lunghezza è 3 + 4 = 7
x: 0 10
y: 0.3 3.7
assi: no
griglia: no
poligono: 1.2 1.6 2.3 1.6 2.3 2.5 1.2 2.5 | blu
testo: 1.75 2.05 | blu | "a"
poligono: 2.3 1.6 3.4 1.6 3.4 2.5 2.3 2.5 | blu
testo: 2.85 2.05 | blu | "a"
poligono: 3.4 1.6 4.5 1.6 4.5 2.5 3.4 2.5 | blu
testo: 3.95 2.05 | blu | "b"
poligono: 4.5 1.6 5.6 1.6 5.6 2.5 4.5 2.5 | ambra
testo: 5.05 2.05 | ambra | "c"
poligono: 5.6 1.6 6.7 1.6 6.7 2.5 5.6 2.5 | ambra
testo: 6.15 2.05 | ambra | "a"
poligono: 6.7 1.6 7.8 1.6 7.8 2.5 6.7 2.5 | ambra
testo: 7.25 2.05 | ambra | "b"
poligono: 7.8 1.6 8.9 1.6 8.9 2.5 7.8 2.5 | ambra
testo: 8.35 2.05 | ambra | "d"
testo: 2.85 3.0 | blu | "prima stringa"
testo: 6.7 3.0 | ambra | "seconda stringa"
testo: 5.05 1.0 | grigio | "7 simboli"
```

**Concatenazione.** $\alpha\beta$ è $\alpha$ seguita da $\beta$. La lunghezza è la somma delle lunghezze, la stringa vuota $\lambda$ non cambia niente, e in generale $\alpha\beta \ne \beta\alpha$.

**Sottostringa.** $\beta$ è una sottostringa di $\alpha$ se $\alpha = \gamma\beta\delta$ per due stringhe $\gamma$ e $\delta$, anche vuote: i simboli di $\beta$ compaiono in $\alpha$ tutti di seguito. «forma» è una sottostringa di «informatica», «forca» no.

**Due funzioni sulle stringhe.**

| Funzione | Iniettiva | Suriettiva | Perché |
|---|---|---|---|
| rovesciare, $\alpha \mapsto \alpha^R$ | sì | sì | rovesciando due volte si torna alla partenza |
| concatenare, $(\alpha, \beta) \mapsto \alpha\beta$ | no | sì | $\gamma = \gamma\lambda$; ma `abc` viene da 4 coppie diverse |

Una stringa lunga $n$ si ottiene da $n + 1$ coppie: una per ogni punto in cui si può tagliare.

**Relazioni.** Una relazione su $X$ è un insieme di coppie di elementi di $X$; si disegna con un punto per elemento e una freccia per coppia.

| Proprietà | Sul grafo | Per dire «no» basta |
|---|---|---|
| riflessiva | un cappio su **ogni** punto | un punto senza cappio |
| simmetrica | ogni freccia ha il ritorno | una freccia senza ritorno |
| antisimmetrica | nessuna andata e ritorno tra punti diversi | due punti diversi con andata e ritorno |

Simmetrica e antisimmetrica non sono opposte. La relazione fatta di soli cappi è tutte e due le cose; quella del quiz d'esame, qui sotto, nessuna delle due.

::: prova La relazione $\{(1,1), (2,2), (1,2)\}$ su $\{1, 2, 3\}$ è riflessiva? Simmetrica? Antisimmetrica?
Riflessiva no: manca $(3,3)$. Simmetrica no: c'è $(1,2)$ senza $(2,1)$. Antisimmetrica sì: nessuna andata e ritorno tra elementi diversi.
:::

> [!RICORDA]
> - $|\alpha\beta| = |\alpha| + |\beta|$. Sottostringa: simboli consecutivi.
> - Rovesciare: biiettiva. Concatenare: suriettiva, non iniettiva.
> - La riflessività guarda tutti gli elementi dell'insieme, anche quelli senza coppie.

## 24 · Circuiti combinatori e leggi (gio 26/11)

Un circuito è **combinatorio** quando l'uscita è decisa solo dagli ingressi di quel momento: nessun filo torna indietro. Si descrive tutto con la **tabella logica**, che ha $2^n$ righe per $n$ ingressi.

Un'**espressione booleana** è la formula del circuito, un'operazione per porta. La AND si fa prima della OR; la barra fa da parentesi per quello che copre.

Le leggi delle operazioni sui bit, in cinque coppie:

| Legge | Per la OR | Per la AND |
|---|---|---|
| associativa | $(a \vee b) \vee c = a \vee (b \vee c)$ | $(a \wedge b) \wedge c = a \wedge (b \wedge c)$ |
| commutativa | $a \vee b = b \vee a$ | $a \wedge b = b \wedge a$ |
| distributiva | $a \vee (b \wedge c) = (a \vee b) \wedge (a \vee c)$ | $a \wedge (b \vee c) = (a \wedge b) \vee (a \wedge c)$ |
| identità | $a \vee 0 = a$ | $a \wedge 1 = a$ |
| complemento | $a \vee \overline{a} = 1$ | $a \wedge \overline{a} = 0$ |

La distributiva della OR sulla AND è quella che con i numeri non vale: $2 + 3 \cdot 4$ non è $(2 + 3) \cdot (2 + 4)$.

Due espressioni sono **uguali** se hanno la stessa tabella; due circuiti sono **equivalenti** se a ingressi uguali danno uscite uguali. Per un «sì» serve la tabella intera o una catena di leggi; per un «no» basta una riga.

**Algebra di Boole.** Un insieme con due operazioni $+$ e $\cdot$, un complemento $'$, uno 0 e un 1 che rispettano le dieci leggi. I bit sono un esempio. I sottoinsiemi di un insieme, con unione, intersezione e complementare, sono un altro: per $\{a, b\}$ gli elementi sono quattro, quindi un'algebra di Boole **può avere più di due elementi**.

::: prova Le espressioni $x \wedge (y \vee z)$ e $(x \wedge y) \vee z$ sono uguali?
No: con i valori 0, 0, 1 la prima dà 0 e la seconda dà 1. Basta una riga.
:::

> [!RICORDA]
> - Dieci leggi: associativa, commutativa, distributiva, identità, complemento, ognuna in due versioni.
> - Le distributive sono due.
> - Nei bit $1 + 1 = 1$: il più è la OR.

## 25 · Deduzioni equazionali (ven 27/11)

Una **deduzione** è una catena di uguaglianze in cui ogni passo usa una delle dieci leggi, scritta accanto. Niente tabelle: così il risultato vale in ogni algebra di Boole.

La deduzione di $x + x = x$:

| Passo | Legge |
|---|---|
| $x + x = (x + x) \cdot 1$ | identità |
| $= (x + x)(x + x')$ | complemento |
| $= x + x x'$ | distributiva |
| $= x + 0$ | complemento |
| $= x$ | identità |

Il trucco che torna sempre: scrivere 1 come $x + x'$, o 0 come $x x'$, per far comparire quello che serve, e poi raccogliere.

**Le leggi che si ricavano.**

| Legge | Per $+$ | Per $\cdot$ |
|---|---|---|
| idempotenza | $x + x = x$ | $xx = x$ |
| limite | $x + 1 = 1$ | $x \cdot 0 = 0$ |
| assorbimento | $x + xy = x$ | $x(x + y) = x$ |
| De Morgan | $(x + y)' = x'y'$ | $(xy)' = x' + y'$ |
| complementi di 0 e 1 | $0' = 1$ | $1' = 0$ |

In più l'involuzione: il complemento del complemento di $x$ è $x$.

**Il complemento è unico**: se $x + y = 1$ e $xy = 0$, allora $y = x'$. Bastano quei due controlli.

**Dualità.** Scambiando $+$ con $\cdot$ e 0 con 1 in una legge vera se ne ottiene un'altra vera. Il duale di $x + x'y = x + y$ è $x(x' + y) = xy$.

::: prova In un'algebra di Boole si sa che $a + b = 1$ e $ab = 0$. Che cosa si può dire di $b$?
Che è il complemento di $a$: $b = a'$. Sono proprio i due controlli che lo riconoscono, e il complemento è unico.
:::

> [!RICORDA]
> - Un passo, una legge.
> - Complemento: due controlli, somma 1 e prodotto 0.
> - Duale: scambia $+$ con $\cdot$ e 0 con 1; lettere e apici restano.

## Verso l'esame

- **Il quiz sulle proprietà di una relazione**, in tutte e due le simulazioni del 2023/24: tre delle sue voci sono di questa settimana. Si disegna il grafo e a ogni «no» si abbina il suo testimone.
- **Formule e circuiti**: quali formule hanno una tabella data, e quali formule descrivono un circuito. Si confrontano le tabelle, o si cerca la riga che distingue.
- **Affermazioni sulle algebre booleane**: quali uguaglianze valgono in tutte, e se un'algebra può avere più di due elementi.
- **Stringhe**: lunghezza, concatenazione e sottostringhe sono il vocabolario dei quiz su automi e grammatiche del capitolo 12.

## Domande di ripasso

::: domanda Quante coppie di stringhe, concatenate, danno una stringa lunga 5?
Sei: una per ogni punto di taglio, compresi i due estremi, dove una delle due stringhe è vuota.
:::

::: domanda Quando una relazione è antisimmetrica? È il contrario di simmetrica?
Quando non ci sono due elementi diversi collegati nei due versi. Non è il contrario: una relazione può essere tutte e due le cose, o nessuna.
:::

::: domanda Quando due espressioni booleane sono uguali?
Quando danno lo stesso valore per ogni scelta dei valori delle variabili, cioè hanno la stessa tabella.
:::

::: domanda Che cos'è un'algebra di Boole?
Un insieme con due elementi distinti 0 e 1, due operazioni binarie e un complemento, per cui valgono le leggi associativa, commutativa, distributiva, di identità e del complemento.
:::

::: domanda Come si mostra che un'uguaglianza non vale in tutte le algebre di Boole?
Con un caso in cui fallisce, di solito scegliendo valori 0 e 1 per le variabili nell'algebra dei bit.
:::

::: domanda Come si ottiene il duale di un'uguaglianza?
Scambiando il più con il punto e lo 0 con l'1, e lasciando dove sono le lettere e i complementi.
:::

## Quiz d'esame

Le domande con la data sono vere: vengono dalle simulazioni d'esame 1 e 2 del 2023/24, dove ogni voce ha un menù sì/no; qui sono riscritte come scelta tra cinque risposte. Le altre sono sul modello. Tutte le risposte sono ricontrollate con un programma.

```quiz
D: Simulazioni 2023/24, quiz sulle proprietà di una relazione. La relazione $R = \{(1,1), (1,2), (1,3), (3,1), (3,3), (4,4), (5,5)\}$, con dominio e codominio $\{1, 2, 3, 4, 5\}$, è simmetrica?
+ no: c'è $(1,2)$ e manca $(2,1)$
- sì: ci sono $(1,3)$ e $(3,1)$
- no: manca $(2,2)$
- sì: ogni coppia con due elementi uguali è il ritorno di sé stessa
- no: ci sono $(1,3)$ e $(3,1)$
= Tutte le frecce devono avere il ritorno, e quella da 1 a 2 non ce l'ha. La più insidiosa è «sì: ci sono $(1,3)$ e $(3,1)$»: una coppia con il suo ritorno non basta.

D: Dallo stesso quiz. La relazione $R$ è antisimmetrica?
+ no: ci sono $(1,3)$ e $(3,1)$, con 1 diverso da 3
- sì: non è simmetrica
- sì: c'è $(1,2)$ e manca $(2,1)$
- no: manca $(2,2)$
- no: ci sono dei cappi
= Due elementi diversi collegati nei due versi bastano. La più insidiosa è «sì: non è simmetrica»: le due proprietà non sono opposte, e $R$ non ha né l'una né l'altra.

D: Dallo stesso quiz. La relazione $R$ è riflessiva?
+ no: manca $(2,2)$
- sì: ci sono quattro cappi
- sì: ogni elemento che compare in una coppia ha il suo cappio
- no: manca $(2,1)$
- no: c'è $(1,2)$
= Il 2 è un elemento dell'insieme e non ha il cappio. La più insidiosa è «sì: ogni elemento che compare in una coppia ha il suo cappio»: non è nemmeno vero, perché il 2 compare in $(1,2)$.

D: Simulazione 1 del 2023/24, domanda 6. Un circuito calcola (A AND NOT C) OR (NOT C AND B). Quale formula **non** descrive il circuito?
+ $(\neg C \vee A) \wedge (\neg C \vee B)$
- $(\neg C \wedge A) \vee (\neg C \wedge B)$
- $\neg((C \vee \neg A) \wedge (C \vee \neg B))$
- $\neg C \wedge (A \vee B)$
- $(A \wedge \neg C) \vee (B \wedge \neg C)$
= Con $A$, $B$ e $C$ tutti a 0 il circuito dà 0, mentre $(\neg C \vee A) \wedge (\neg C \vee B)$ dà 1. Le altre quattro hanno la stessa tabella del circuito. La più insidiosa è $\neg((C \vee \neg A) \wedge (C \vee \neg B))$: sembra un'altra cosa, ma con De Morgan torna alla formula del circuito.

D: Simulazione 1 del 2023/24, domanda 5. Una tabella di verità ha $y = 1$ solo nelle righe $x_1 x_2 x_3$ = 010, 011, 101 e 110. Quale formula è giusta?
+ $\overline{x_1}\,x_2\,\overline{x_3} + \overline{x_1}\,x_2\,x_3 + x_1\,\overline{x_2}\,x_3 + x_1\,x_2\,\overline{x_3}$
- $\overline{x_1}\,x_2 + x_1\,x_2\,x_3$
- $x_1\,x_2 + \overline{x_2}\,x_3$
- $x_1\,x_2\,x_3$
- $\overline{x_1}\,\overline{x_2}\,\overline{x_3} + x_1\,x_2\,x_3$
= Un prodotto per ogni riga con $y = 1$, con la barra sugli ingressi che in quella riga valgono 0. La più insidiosa è $\overline{x_1}\,x_2 + x_1\,x_2\,x_3$: il primo pezzo è giusto, perché copre le righe 010 e 011, ma il secondo vale 1 nella riga 111, dove $y$ è 0.

D: Simulazione 2 del 2023/24, domanda 2. «$x + (y \cdot z) = (x \cdot y) + (x \cdot z)$ è una proprietà valida per tutte le algebre booleane?»
+ no: con $x = 1$, $y = 0$, $z = 0$ il primo membro vale 1 e il secondo 0
- sì: è la legge distributiva
- sì: vale per i numeri, quindi vale per i bit
- no: nelle algebre booleane non c'è nessuna legge distributiva
- sì, ma solo nelle algebre con due elementi
= La distributiva del più sul punto è $x + (y \cdot z) = (x + y) \cdot (x + z)$. La più insidiosa è «sì: è la legge distributiva»: a destra ci sono i pezzi dell'altra distributiva, quella del punto sul più.

D: Simulazione 2 del 2023/24, domanda 2. «Le algebre booleane sono definite solo su insiemi che contengono esattamente due elementi (come vero e falso)?»
+ no: i sottoinsiemi di $\{a, b\}$, con unione, intersezione e complementare, sono un'algebra di Boole con quattro elementi
- sì: gli elementi sono 0 e 1
- sì: un bit ha due valori
- no: possono avere un elemento solo
- no: possono avere un numero qualsiasi di elementi, anche tre
= La definizione chiede due elementi distinti 0 e 1, non che siano gli unici. La più insidiosa è «no: possono avere un numero qualsiasi di elementi, anche tre»: la conclusione «no» è giusta, ma un elemento solo o tre non vanno bene; le algebre di Boole finite hanno 2, 4, 8… elementi.

D: Sul modello degli esercizi del §3.2. Quante sono le coppie di stringhe $(\alpha, \beta)$ con $\alpha\beta$ uguale a `abc`?
N: 4
= Una per ogni punto di taglio: $(\lambda, abc)$, $(a, bc)$, $(ab, c)$, $(abc, \lambda)$.

D: Sul modello degli esercizi del §11.3. Qual è il duale di $x + x'y = x + y$?
+ $x(x' + y) = xy$
- $x' + xy' = x' + y'$
- $x \cdot x'y = x \cdot y$
- $x(x' + y) = x + y$
- $x' (x + y') = x'y'$
= Si scambiano più e punto, e basta: lettere e apici restano dove sono. La più insidiosa è $x' + xy' = x' + y'$: lì sono stati scambiati i complementi, che è un'altra operazione.
```

## Fonti

- Le lezioni complete: [23 · Concatenazione, sottostringhe e proprietà delle relazioni](23_stringhe_concatenazione_relazioni.html), [24 · Circuiti combinatori, espressioni booleane e algebre di Boole](24_circuiti_combinatori_algebre_boole.html), [25 · Algebre di Boole: deduzioni equazionali](25_algebre_boole_deduzioni_equazionali.html).
- R. Johnsonbaugh, *Discrete Mathematics*, nella seconda parte del libro del corso (Pearson, 2026), §3.2, §3.3, §11.1–11.3, attraverso le risposte ufficiali pubblicate sul Moodle del canale A.
- Simulazioni d'esame 1 e 2 del 2023/24 della pagina d'esame comune, dalle copie svolte a mano di uno studente; le risposte sono ricontrollate con un programma.
