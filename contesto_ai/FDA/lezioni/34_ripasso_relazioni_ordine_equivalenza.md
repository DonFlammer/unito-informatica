---
corso: FDA
lezione: "34"
titolo: "Relazioni transitive, ordini parziali e totali, equivalenze"
docenti: Stefano Berardi
sopratitolo: Canale B · Lezione 34 · Libro, parte 2, §3.3 dalla 3.3.15
descrizione: >-
  Appunti della lezione 34 di Fondamenti dell'Informatica (canale B): ripasso delle relazioni riflessive, simmetriche e
  antisimmetriche, le relazioni transitive, gli ordini parziali e totali, l'intersezione e l'unione di relazioni
  transitive, le relazioni di equivalenza, e il quiz sulle proprietà di una relazione delle simulazioni d'esame,
  svolto in tutte le sue voci.
lede: >-
  Alle tre proprietà delle relazioni della lezione 23 se ne aggiunge una quarta, la transitiva. Con quattro proprietà
  si definiscono i due tipi di relazione che contano: gli ordini e le equivalenze. All'esame è un quiz fisso: una
  lista di coppie e una serie di domande sì/no.
materiale: libro
scheda:
  Libro: Johnsonbaugh, parte 2, §3.3 dalla 3.3.15 alla fine
  Docente: Stefano Berardi · canale B · A.A. 2026/27
  Lezione: recupero previsto per venerdì 08/01/2027, 11–13
  Tempo di studio: 2 ore
fonte: >-
  Diario delle lezioni del canale B (lezione 35 del docente); risposte ufficiali alle domande di ripasso dei §3.3 e
  §3.4 e ad alcuni esercizi del §3.3 (appendice pubblicata sul Moodle del canale A); simulazioni d'esame 1 e 2 del
  2023/24, quiz sulle proprietà di una relazione
appunti_html: appunti/FDA/34_ripasso_relazioni_ordine_equivalenza.html
genera_html: true
---

## In breve

- Una relazione è **transitiva** se, ogni volta che due frecce sono in fila, c'è anche la freccia diretta dal primo punto all'ultimo.
- **Ordine parziale**: riflessiva, antisimmetrica e transitiva. Esempi: «minore o uguale», «divide», «è sottoinsieme di».
- **Ordine totale**: un ordine parziale in cui due elementi qualsiasi sono sempre confrontabili. «Minore o uguale» lo è, «divide» no.
- L'**intersezione** di due relazioni transitive è transitiva. L'**unione**, in generale, no.
- **Relazione di equivalenza**: riflessiva, simmetrica e transitiva. Divide l'insieme in gruppi di elementi «uguali sotto un certo aspetto».
- Per dire «no» a una proprietà basta un **testimone**: l'elemento o le coppie che la violano.

> [!CANALI]
> **Canale B.** È la lezione 35 del docente, la 34 di questi appunti: un recupero previsto per venerdì 08/01/2027, dalle 11 alle 13. L'ho scritta **prima** della lezione, sul diario pubblicato in anticipo: «Ripasso sul capitolo 3.3 da 3.3.15 fino alla fine: relazioni transitive, di ordine parziale e di ordine totale. Esempio 3.3.27 sull'intersezione e unione di relazioni transitive. Relazioni di equivalenza. Due Quiz sulle proprietà delle relazioni. Omesse sezioni 3.4, 3.5, 3.6 e il capitolo 5». Riprende la [lezione 23](23_stringhe_concatenazione_relazioni.html), che si era fermata all'esempio 3.3.15.
>
> **Canali A e C.** Il libro e l'esame sono gli stessi.
>
> **Che cosa ho usato.** Il libro Pearson non ce l'ho. Le definizioni sono quelle delle risposte ufficiali alle domande di ripasso dei §3.3 e §3.4, tradotte; gli esempi sono miei, salvo dove dico il contrario. L'esempio 3.3.27 lo conosco solo dalla descrizione del diario. I due quiz del docente sono sul Moodle degli esami, che chiede il login: al loro posto c'è il quiz delle simulazioni del 2023/24, che è dello stesso tipo. Delle relazioni di equivalenza il diario nomina solo la definizione, e omette il §3.4: classi e partizioni sono in un riquadro chiuso. Tutte le risposte sulle relazioni di questa lezione sono controllate con un programma.

## Tre proprietà già viste

Una relazione su un insieme è un insieme di coppie di suoi elementi; si disegna con un punto per elemento e una freccia per coppia. La [lezione 23](23_stringhe_concatenazione_relazioni.html) aveva tre proprietà:

| Proprietà | Che cosa chiede | Sul grafo | Basta per dire «no» |
|---|---|---|---|
| Riflessiva | $(x, x)$ c'è per ogni $x$ di $X$ | un cappio su **ogni** punto | un punto senza cappio |
| Simmetrica | se c'è $(x, y)$, c'è anche $(y, x)$ | ogni freccia ha il ritorno | una freccia senza ritorno |
| Antisimmetrica | se ci sono $(x, y)$ e $(y, x)$, allora $x = y$ | mai andata e ritorno tra due punti diversi | due punti diversi con andata e ritorno |

Due cose da tenere a mente. La riflessività dipende dall'insieme dichiarato: bisogna guardare **tutti** i suoi elementi, anche quelli che non compaiono in nessuna coppia. E simmetrica e antisimmetrica non sono opposte: una relazione può essere tutte e due le cose, o nessuna delle due.

::: prova La relazione $\{(1,1), (2,2), (1,2)\}$ sull'insieme $\{1, 2, 3\}$ è riflessiva? È simmetrica? È antisimmetrica?
Riflessiva no: manca $(3, 3)$. Simmetrica no: c'è $(1, 2)$ e manca $(2, 1)$. Antisimmetrica sì: non ci sono due elementi diversi con andata e ritorno.
:::

> [!RICORDA]
> - Riflessiva: tutti i cappi. Simmetrica: tutti i ritorni. Antisimmetrica: nessun ritorno tra punti diversi.
> - Un «no» si prova con un testimone.

## Transitiva: la scorciatoia c'è sempre

«È più alto di» ha una proprietà che usiamo senza pensarci: se Anna è più alta di Bruno e Bruno è più alto di Carla, Anna è più alta di Carla. Non tutte le relazioni ce l'hanno: «è amico di» no, perché l'amico di un amico può essere uno sconosciuto.

```grafico
titolo: La proprietà transitiva sul grafo. Ogni volta che ci sono due frecce in fila, da x a y e da y a z, deve esserci anche la freccia diretta da x a z, in ambra. Se per una sola coppia di frecce in fila la scorciatoia manca, la relazione non è transitiva
x: 0 10
y: 0.2 4.6
assi: no
griglia: no
cerchio: 1.5 1.2 0.38 | blu | spesso
testo: 1.5 1.2 | blu | "x"
cerchio: 5 3.7 0.38 | blu | spesso
testo: 5 3.7 | blu | "y"
cerchio: 8.5 1.2 0.38 | blu | spesso
testo: 8.5 1.2 | blu | "z"
freccia: 1.85 1.45 4.65 3.45 | blu
freccia: 5.35 3.45 8.15 1.45 | blu
freccia: 1.95 1.2 8.05 1.2 | ambra
testo: 5 0.65 | ambra | "la scorciatoia deve esserci"
```

> [!DEF] Relazione transitiva (libro, §3.3, domanda di ripasso 6)
> Una relazione $R$ su un insieme $X$ è **transitiva** se per ogni $x$, $y$, $z$ in $X$: se $(x, y)$ e $(y, z)$ sono in $R$, allora $(x, z)$ è in $R$.

**Come si legge.** Si cercano due coppie «in fila»: la seconda comincia dove finisce la prima. Per ognuna di queste file deve esserci la coppia che va dal primo all'ultimo elemento. Gli esempi della risposta ufficiale:

- $\{(1,2), (2,3), (1,3)\}$ è transitiva: l'unica fila è $(1,2)$, $(2,3)$, e la scorciatoia $(1,3)$ c'è;
- $\{(1,2), (2,1)\}$ **non** è transitiva: da $(1,2)$ e $(2,1)$ dovrebbe venire $(1,1)$, che manca.

Il secondo esempio mostra il punto in cui si sbaglia più spesso: $x$, $y$ e $z$ **non devono essere diversi**. Andata e ritorno tra due punti formano una fila che torna al punto di partenza, e chiedono il cappio.

Altri due casi limite. Una relazione senza nessuna fila di due coppie, come $\{(1,2)\}$ o la relazione vuota, è transitiva: non c'è niente da controllare, quindi niente che possa fallire. E una fila con un cappio, come $(1,1)$ seguita da $(1,2)$, chiede $(1,2)$, che c'è già: i cappi non creano mai obblighi nuovi.

> [!METODO] Controllare la transitività
> 1. Per ogni coppia $(x, y)$ con $x$ diverso da $y$, cerca tutte le coppie che cominciano con $y$.
> 2. Per ognuna, $(y, z)$, controlla che ci sia $(x, z)$.
> 3. Alla prima che manca, fermati: la relazione non è transitiva, e hai il testimone.
> 4. Non dimenticare le file che tornano indietro: $(x, y)$ e $(y, x)$ chiedono $(x, x)$ e $(y, y)$.

::: prova La relazione $\{(1,1), (2,2), (3,3), (1,2), (2,1), (2,3), (3,2)\}$ su $\{1, 2, 3\}$ è transitiva?
No. Da $(1,2)$ e $(2,3)$ dovrebbe venire $(1,3)$, che manca. È riflessiva e simmetrica, ma non transitiva.
:::

> [!RICORDA]
> - Transitiva: per ogni fila $(x, y)$, $(y, z)$ c'è la scorciatoia $(x, z)$.
> - $x$, $y$, $z$ possono coincidere: andata e ritorno chiedono i cappi.
> - Nessuna fila, nessun obbligo: la relazione è transitiva.

## Ordini parziali

Mettere in ordine vuol dire poter dire «questo viene prima di quello». Le relazioni che lo permettono hanno tre proprietà insieme.

> [!DEF] Ordine parziale (libro, §3.3, domanda di ripasso 7)
> Una relazione $R$ su un insieme $X$ è un **ordine parziale** se è riflessiva, antisimmetrica e transitiva.

**Come si legge.** Riflessiva: ogni elemento è «minore o uguale» a sé stesso. Antisimmetrica: due elementi diversi non possono stare ognuno prima dell'altro. Transitiva: se $x$ viene prima di $y$ e $y$ prima di $z$, allora $x$ viene prima di $z$. L'esempio della risposta ufficiale è $\{(1,1), (2,2), (3,3), (1,2), (2,3), (1,3)\}$ su $\{1, 2, 3\}$: è «minore o uguale».

Tre ordini parziali da conoscere:

- «minore o uguale» sui numeri;
- «divide» sugli interi positivi;
- «è sottoinsieme di» sugli insiemi.

**Esempio svolto.** «Divide» sull'insieme $\{1, 2, 3, 4, 6, 12\}$: la coppia $(a, b)$ c'è quando $b$ è un multiplo di $a$. Sono 18 coppie.

- *Riflessiva*: ogni numero divide sé stesso.
- *Antisimmetrica*: se $a$ divide $b$ e $b$ divide $a$, sono lo stesso numero.
- *Transitiva*: se $a$ divide $b$ e $b$ divide $c$, allora $a$ divide $c$. Per esempio 2 divide 6 e 6 divide 12, e 2 divide 12.

```grafico
titolo: L'ordine «divide» su 1, 2, 3, 4, 6, 12. Sono disegnate solo le frecce dirette: i cappi e le scorciatoie, come quella da 1 a 12, ci sono ma si sottintendono. Chi sta più in basso divide chi sta più in alto lungo le frecce. Tra 4 e 6, in ambra, non c'è nessun percorso: non sono confrontabili
x: 0 10
y: 0 5.2
assi: no
griglia: no
cerchio: 5 0.6 0.36 | blu | spesso
testo: 5 0.6 | blu | "1"
cerchio: 3.2 1.9 0.36 | blu | spesso
testo: 3.2 1.9 | blu | "2"
cerchio: 6.8 1.9 0.36 | blu | spesso
testo: 6.8 1.9 | blu | "3"
cerchio: 3.2 3.3 0.36 | ambra | spesso
testo: 3.2 3.3 | ambra | "4"
cerchio: 6.8 3.3 0.36 | ambra | spesso
testo: 6.8 3.3 | ambra | "6"
cerchio: 5 4.6 0.36 | blu | spesso
testo: 5 4.6 | blu | "12"
freccia: 4.7 0.82 3.5 1.68 | grigio
freccia: 5.3 0.82 6.5 1.68 | grigio
freccia: 3.2 2.28 3.2 2.92 | grigio
freccia: 3.52 2.03 6.48 3.17 | grigio
freccia: 6.8 2.28 6.8 2.92 | grigio
freccia: 3.5 3.52 4.7 4.38 | grigio
freccia: 6.5 3.52 5.3 4.38 | grigio
```

Un ordine è «parziale» perché può lasciare delle coppie senza risposta: 4 non divide 6 e 6 non divide 4. Lo stesso vale per 2 e 3, e per 3 e 4.

> [!TRAPPOLA] «Minore» senza l'uguale non è un ordine parziale
> La relazione «minore stretto» su $\{1, 2, 3, 4\}$ è antisimmetrica e transitiva, ma **non è riflessiva**: nessun numero è minore di sé stesso. Secondo la definizione del libro non è un ordine parziale. «Minore o uguale» sì.

::: prova «È sottoinsieme di», sull'insieme dei quattro sottoinsiemi di $\{a, b\}$, è un ordine parziale? Ci sono due elementi non confrontabili?
Sì: ogni insieme è sottoinsieme di sé stesso; due insiemi contenuti l'uno nell'altro sono uguali; l'inclusione è transitiva. Non confrontabili: $\{a\}$ e $\{b\}$, nessuno dei due contiene l'altro.
:::

> [!RICORDA]
> - Ordine parziale = riflessiva + antisimmetrica + transitiva.
> - «Minore o uguale», «divide», «è sottoinsieme di».
> - Parziale: possono esserci elementi non confrontabili.

## Ordini totali

In una classifica senza pari merito due concorrenti qualsiasi si confrontano sempre: uno dei due sta davanti. È la proprietà in più degli ordini totali.

> [!DEF] Elementi confrontabili e ordine totale (libro, §3.3)
> Sia $R$ un ordine parziale su $X$. Due elementi $x$ e $y$ sono **confrontabili** se $(x, y)$ è in $R$ oppure $(y, x)$ è in $R$. Se due elementi qualsiasi di $X$ sono confrontabili, $R$ è un **ordine totale**.

**Come si legge.** Un ordine totale mette tutti gli elementi in fila, uno dopo l'altro. Un ordine parziale che non è totale ha delle diramazioni, come il disegno di «divide».

| Relazione | Ordine parziale | Ordine totale | Perché |
|---|---|---|---|
| «minore o uguale» su $\{1, 2, 3, 4\}$ | sì | sì | dati due numeri, uno è minore o uguale all'altro |
| «divide» su $\{1, 2, 3, 4, 6, 12\}$ | sì | no | 4 e 6 non sono confrontabili |
| «divide» su $\{1, 2, 4, 8\}$ | sì | sì | ognuno divide i successivi |
| «è sottoinsieme di» sui sottoinsiemi di $\{a, b\}$ | sì | no | $\{a\}$ e $\{b\}$ non sono confrontabili |

La terza riga dice che «totale» dipende dall'insieme, non solo dalla regola: la stessa relazione «divide» è totale su un insieme e non su un altro.

> [!NOTA] Due usi della parola «totale»
> Nel quiz d'esame «la relazione è **totale**?» vuol dire un'altra cosa: da ogni elemento parte almeno una coppia. È la proprietà della [lezione 22](22_funzioni_sequenze_stringhe.html), che serve per le funzioni. «Ordine totale» è la proprietà di questa sezione. La relazione del quiz non è totale in nessuno dei due sensi, ma sono due domande diverse.

::: prova «Divide» sull'insieme $\{2, 3, 6\}$ è un ordine totale?
No. È un ordine parziale, ma 2 e 3 non sono confrontabili: nessuno dei due divide l'altro.
:::

> [!RICORDA]
> - Confrontabili: $(x, y)$ oppure $(y, x)$ sta nella relazione.
> - Ordine totale: ordine parziale in cui tutti sono confrontabili.
> - Per dire «non è totale» basta una coppia di elementi non confrontabili.

## Intersezione e unione di relazioni transitive

Due relazioni sullo stesso insieme sono due insiemi di coppie, e come tutti gli insiemi si possono intersecare e unire. La domanda dell'esempio 3.3.27 del diario: se tutte e due sono transitive, lo sono anche l'intersezione e l'unione?

**L'intersezione sì.**

> [!PROP] L'intersezione di due relazioni transitive è transitiva
> Se $R$ e $S$ sono relazioni transitive su $X$, anche $R \cap S$ è transitiva.

**Come si legge.** $R \cap S$ contiene le coppie che stanno in tutte e due. La dimostrazione è una dimostrazione diretta, come quelle della [lezione 13](13_dimostrazioni_dirette_controesempi.html):

1. prendo due coppie in fila di $R \cap S$: $(x, y)$ e $(y, z)$;
2. tutte e due stanno in $R$, che è transitiva: quindi $(x, z)$ sta in $R$;
3. tutte e due stanno in $S$, che è transitiva: quindi $(x, z)$ sta in $S$;
4. allora $(x, z)$ sta in $R \cap S$.

**L'unione no.** Basta un controesempio. Su $\{1, 2, 3\}$:

- $R$ ha la sola coppia $(1, 2)$;
- $S$ ha la sola coppia $(2, 3)$;
- l'unione $R \cup S$ le ha tutte e due: $(1, 2)$ e $(2, 3)$.

$R$ e $S$ sono transitive, perché nessuna delle due ha due coppie in fila. Nell'unione la fila c'è, $(1,2)$ e $(2,3)$, e la scorciatoia $(1,3)$ manca. Unendo, si creano file nuove fatte di una coppia dell'una e una dell'altra, e niente garantisce la scorciatoia.

```grafico
titolo: Due relazioni transitive la cui unione non lo è. A sinistra R ha una sola freccia, in blu; al centro S ne ha una sola, in verde. A destra l'unione ha le due frecce in fila, e la scorciatoia da 1 a 3, tratteggiata in rosa, manca
x: 0 12
y: 0.2 4.2
assi: no
griglia: no
testo: 1.6 3.7 | blu | "R"
cerchio: 0.7 1.2 0.3 | blu | spesso
testo: 0.7 1.2 | blu | "1"
cerchio: 1.9 2.7 0.3 | blu | spesso
testo: 1.9 2.7 | blu | "2"
cerchio: 3.1 1.2 0.3 | blu | spesso
testo: 3.1 1.2 | blu | "3"
freccia: 0.9 1.45 1.7 2.45 | blu
testo: 5.8 3.7 | verde | "S"
cerchio: 4.9 1.2 0.3 | verde | spesso
testo: 4.9 1.2 | verde | "1"
cerchio: 6.1 2.7 0.3 | verde | spesso
testo: 6.1 2.7 | verde | "2"
cerchio: 7.3 1.2 0.3 | verde | spesso
testo: 7.3 1.2 | verde | "3"
freccia: 6.3 2.45 7.1 1.45 | verde
testo: 10.2 3.7 | ambra | "R ∪ S"
cerchio: 9.1 1.2 0.3 | ambra | spesso
testo: 9.1 1.2 | ambra | "1"
cerchio: 10.3 2.7 0.3 | ambra | spesso
testo: 10.3 2.7 | ambra | "2"
cerchio: 11.5 1.2 0.3 | ambra | spesso
testo: 11.5 1.2 | ambra | "3"
freccia: 9.3 1.45 10.1 2.45 | blu
freccia: 10.5 2.45 11.3 1.45 | verde
freccia: 9.45 1.2 11.15 1.2 | rosa | tratteggio
testo: 10.3 0.65 | rosa | "manca"
```

Ho controllato con un programma tutte le relazioni su un insieme di tre elementi: sono 512, di cui 171 transitive. L'intersezione di due transitive è transitiva in tutti i 29 241 casi; l'unione non lo è in 10 596.

È lo schema di tutte le domande di questo tipo: per un «sì» serve una dimostrazione che valga per tutte le relazioni, per un «no» basta un controesempio piccolo.

::: prova Le relazioni $R = \{(1,2)\}$ e $S = \{(2,1)\}$ sono transitive? Lo è la loro unione?
Tutte e due sì: nessuna ha due coppie in fila. L'unione $\{(1,2), (2,1)\}$ no: mancano $(1,1)$ e $(2,2)$.
:::

> [!RICORDA]
> - $R$ e $S$ transitive: $R \cap S$ è transitiva, sempre.
> - $R \cup S$ può non esserlo: $\{(1,2)\}$ e $\{(2,3)\}$.
> - «Sì» vuole una dimostrazione, «no» un controesempio.

## Relazioni di equivalenza

«Ha lo stesso resto nella divisione per 3», «è nato nello stesso anno di», «ha la stessa lunghezza di»: sono relazioni che dicono «uguale sotto un certo aspetto». Hanno tutte le stesse tre proprietà.

> [!DEF] Relazione di equivalenza (libro, §3.4, domanda di ripasso 1)
> Una **relazione di equivalenza** è una relazione riflessiva, simmetrica e transitiva.

**Come si legge.** Sono le tre proprietà dell'uguaglianza: ogni cosa è uguale a sé stessa; se $x$ è uguale a $y$, $y$ è uguale a $x$; due cose uguali a una terza sono uguali tra loro. Gli esempi della risposta ufficiale, su $\{1, 2, 3\}$:

- $\{(1,1), (2,2), (3,3), (1,2), (2,1)\}$ è una relazione di equivalenza;
- $\{(1,1), (3,3), (1,2), (2,1)\}$ non lo è: manca $(2,2)$, quindi non è riflessiva. Per lo stesso motivo non è nemmeno transitiva: $(2,1)$ e $(1,2)$ chiedono $(2,2)$.

Ordine parziale ed equivalenza differiscono per una parola:

| | Riflessiva | Simmetrica | Antisimmetrica | Transitiva |
|---|---|---|---|---|
| Ordine parziale | sì | | sì | sì |
| Relazione di equivalenza | sì | sì | | sì |

L'uguaglianza, cioè la relazione fatta dei soli cappi, è tutte e due le cose.

> [!APPROFONDIMENTO] Classi di equivalenza e partizioni (libro, §3.4: omesso dal docente)
> Una relazione di equivalenza divide l'insieme in gruppi: in ogni gruppo ci sono elementi tutti in relazione tra loro, e nessuna coppia collega due gruppi diversi. I gruppi si chiamano **classi di equivalenza**, e insieme formano una **partizione** dell'insieme: ogni elemento sta in una classe e in una sola.
>
> Per «stesso resto nella divisione per 3» sui numeri da 0 a 8 le classi sono tre: $\{0, 3, 6\}$, $\{1, 4, 7\}$, $\{2, 5, 8\}$. Per il primo esempio qui sopra sono $\{1, 2\}$ e $\{3\}$.
>
> Vale anche il contrario: ogni modo di dividere un insieme in gruppi dà una relazione di equivalenza, «stare nello stesso gruppo». Il diario omette il §3.4, quindi all'esame non dovrebbe essere chiesto; le classi sono trattate per esteso in Matematica Discreta.

::: prova La relazione «ha lo stesso numero di lettere» sull'insieme delle parole *casa*, *sole*, *re*, *tu*, *mare* è una relazione di equivalenza? È un ordine parziale?
È una relazione di equivalenza: ogni parola ha tante lettere quante sé stessa; se una ne ha quante un'altra vale anche il contrario; e la proprietà passa da una coppia all'altra. Non è un ordine parziale: *casa* e *sole* sono in relazione nei due versi e sono diverse, quindi non è antisimmetrica.
:::

> [!RICORDA]
> - Equivalenza = riflessiva + simmetrica + transitiva.
> - Ordine parziale = riflessiva + antisimmetrica + transitiva.
> - Cambia una proprietà sola: simmetrica al posto di antisimmetrica.

## I simboli di questa lezione

| Simbolo | Si legge | Vuol dire | Esempio |
|---|---|---|---|
| $(x, y) \in R$ | «la coppia x, y sta in erre» | $x$ è in relazione con $y$: c'è la freccia da $x$ a $y$ | $(2, 6)$ sta in «divide» |
| $x\,R\,y$ | «x erre y» | un altro modo di scrivere la stessa cosa | $2 \mid 6$ |
| $R \cap S$ | «erre intersecato esse» | le coppie che stanno in tutte e due le relazioni | transitiva se lo sono $R$ e $S$ |
| $R \cup S$ | «erre unito esse» | le coppie che stanno in almeno una delle due | può non essere transitiva |
| $a \mid b$ | «a divide b» | $b$ è un multiplo di $a$ | $3 \mid 12$ |

## Verso l'esame

Il quiz sulle proprietà di una relazione c'era in tutte e due le simulazioni del 2023/24, con la stessa relazione, e il docente dedica a questo tipo di domanda due quiz di ripasso. Si risponde voce per voce, ognuna con un menù sì/no.

### Una domanda d'esame, letta insieme

*Simulazioni d'esame 1 e 2 del 2023/24.* «Considera la relazione R con dominio e codominio {1,2,3,4,5} definita come segue: R = {(1,1), (1,2), (1,3), (3,1), (3,3), (4,4), (5,5)}.» Le sette voci: è totale? È riflessiva? È una biiezione? Individua una funzione? È simmetrica? È antisimmetrica? È suriettiva?

Le lezioni [22](22_funzioni_sequenze_stringhe.html) e [23](23_stringhe_concatenazione_relazioni.html) ne avevano svolte tre ciascuna. Qui ci sono tutte, più la transitività, che è l'argomento di oggi.

```grafico
titolo: Il grafo della relazione del quiz. In ambra le due frecce in fila, da 3 a 1 e da 1 a 2. La scorciatoia da 3 a 2, tratteggiata in rosa, manca: la relazione non è transitiva. Il punto 2 non ha il cappio e non ha frecce in uscita
x: 0 12
y: 0 4.4
assi: no
griglia: no
cerchio: 1.6 3.2 0.1 | blu | spesso
cerchio: 6 3.2 0.1 | blu | spesso
cerchio: 3.8 1.3 0.1 | rosa | spesso
cerchio: 8.9 2.4 0.1 | blu | spesso
cerchio: 10.9 2.4 0.1 | blu | spesso
testo: 1.6 3.85 | blu | "1"
testo: 6.0 3.85 | blu | "3"
testo: 3.3 1.3 | rosa | "2"
testo: 8.9 1.8 | blu | "4"
testo: 10.9 1.8 | blu | "5"
arco: 1.100 3.200 0.5 6.946 11.903 | blu
freccia: 1.494 2.892 1.558 3.077 | blu
arco: 6.500 3.200 0.5 3.805 8.762 | blu
freccia: 6.106 3.508 6.042 3.323 | blu
arco: 8.900 2.900 0.5 5.376 10.332 | blu
freccia: 8.592 2.506 8.777 2.442 | blu
arco: 10.900 2.900 0.5 5.376 10.332 | blu
freccia: 10.592 2.506 10.777 2.442 | blu
freccia: 1.75 3.07 3.65 1.43 | ambra
freccia: 1.80 3.37 5.80 3.37 | blu
freccia: 5.80 3.03 1.80 3.03 | ambra
freccia: 5.85 3.07 3.95 1.43 | rosa | tratteggio
testo: 6.2 1.9 | rosa | "manca (3,2)"
```

| Voce | Risposta | Testimone |
|---|---|---|
| È totale? | **no** | dal 2 non parte nessuna coppia |
| È riflessiva? | **no** | manca $(2, 2)$ |
| Individua una funzione? | **no** | il 2 non ha immagine, e l'1 ne ha tre |
| È una biiezione? | **no** | non è nemmeno una funzione |
| È simmetrica? | **no** | c'è $(1, 2)$ e manca $(2, 1)$ |
| È antisimmetrica? | **no** | ci sono $(1, 3)$ e $(3, 1)$, con 1 diverso da 3 |
| È suriettiva? | **sì**, come relazione | ogni numero da 1 a 5 compare come secondo elemento di qualche coppia |

Sulle prime sei voci le due copie svolte che ho sono d'accordo, e le risposte tornano con le definizioni. Sull'ultima no: in una c'è scritto «sì», nell'altra «non è una funzione». Con la definizione della lezione 22, «in ogni elemento del codominio arriva almeno una freccia», la risposta è sì: in 1 arrivano frecce da 1 e da 3, in 2 da 1, in 3 da 1 e da 3, in 4 da 4, in 5 da 5. Chi ha risposto no ha letto «suriettiva» come proprietà delle sole funzioni. Quale delle due il sistema considerasse giusta non lo so: se il docente fa questo quiz in aula, è la voce da chiedergli.

**E la transitività?** Nel quiz del 2023/24 non c'era, ma è la domanda naturale dopo questa lezione. Si cercano le file:

- $(1,1)$ seguita da $(1,2)$ o $(1,3)$: i cappi non creano obblighi;
- $(1,3)$ e $(3,1)$: chiedono $(1,1)$, che c'è;
- $(3,1)$ e $(1,3)$: chiedono $(3,3)$, che c'è;
- $(3,1)$ e $(1,2)$: chiedono $(3,2)$, che **manca**.

**Non è transitiva.** Di conseguenza non è un ordine parziale e non è una relazione di equivalenza; lo si vedeva già dalla riflessività.

> [!METODO] Il quiz sulle proprietà, voce per voce
> 1. Disegna il grafo, con un punto per **ogni** elemento dell'insieme dichiarato.
> 2. **Riflessiva**: un cappio su ogni punto?
> 3. **Simmetrica**: ogni freccia tra punti diversi ha il ritorno?
> 4. **Antisimmetrica**: nessuna andata e ritorno tra punti diversi?
> 5. **Transitiva**: per ogni fila di due frecce c'è la scorciatoia? Ricorda le file che tornano indietro.
> 6. **Totale** e **funzione**: conta le frecce che partono da ogni punto. **Suriettiva**: conta quelle che arrivano.
> 7. **Ordine parziale**: voci 2, 4 e 5. **Equivalenza**: voci 2, 3 e 5. **Ordine totale**: ordine parziale, e in più tutti confrontabili.
> 8. A ogni «no» abbina il suo testimone.

### Errori da evitare

- Controllare la transitività solo su tre elementi diversi, dimenticando che andata e ritorno chiedono i cappi.
- Dire che una relazione senza file di due coppie «non è transitiva»: lo è.
- Dimenticare gli elementi dell'insieme che non compaiono in nessuna coppia, quando si controlla la riflessività.
- Considerare «minore stretto» un ordine parziale.
- Confondere «relazione totale» con «ordine totale».
- Credere che l'unione di due relazioni transitive sia transitiva.
- Pensare che «non simmetrica» voglia dire «antisimmetrica».

## Quiz

```quiz
D: Quando una relazione $R$ su un insieme $X$ è transitiva?
+ quando per ogni $x$, $y$, $z$: se $(x, y)$ e $(y, z)$ sono in $R$, allora $(x, z)$ è in $R$
- quando per ogni $x$, $y$: se $(x, y)$ è in $R$, allora $(y, x)$ è in $R$
- quando per ogni $x$, $y$, $z$ ci sono in $R$ le coppie $(x, y)$, $(y, z)$ e $(x, z)$
- quando per ogni $x$ la coppia $(x, x)$ è in $R$
- quando per ogni $x$, $y$, $z$ diversi tra loro: se $(x, y)$ e $(y, z)$ sono in $R$, allora $(x, z)$ è in $R$
= È la definizione. La più insidiosa è quella con «diversi tra loro»: i tre elementi possono coincidere, ed è per questo che $\{(1,2), (2,1)\}$ non è transitiva.

D: (Sul modello delle simulazioni d'esame del 2023/24.) La relazione $R = \{(1,1), (1,2), (1,3), (3,1), (3,3), (4,4), (5,5)\}$ su $\{1, 2, 3, 4, 5\}$ è transitiva?
+ no: ci sono $(3,1)$ e $(1,2)$, ma manca $(3,2)$
- sì: tutte le file di due coppie hanno la scorciatoia
- no: ci sono $(1,3)$ e $(3,1)$, ma manca $(1,1)$
- no: manca $(2,2)$
- sì: è riflessiva
= La fila $(3,1)$, $(1,2)$ chiede $(3,2)$, che non c'è. La più insidiosa è «no: manca $(2,2)$»: è vero che manca, ma quello prova che non è riflessiva; nessuna fila di due coppie chiede $(2,2)$.

D: Quali proprietà deve avere una relazione per essere un ordine parziale?
+ riflessiva, antisimmetrica e transitiva
- riflessiva, simmetrica e transitiva
- antisimmetrica e transitiva
- riflessiva e transitiva
- simmetrica, antisimmetrica e transitiva
= È la definizione del libro. La più insidiosa è «riflessiva, simmetrica e transitiva»: cambia una parola sola, ed è la definizione di relazione di equivalenza.

D: Quale di queste relazioni è un ordine parziale ma non un ordine totale?
+ «divide» su $\{1, 2, 3, 4, 6, 12\}$
- «minore o uguale» su $\{1, 2, 3, 4\}$
- «minore» su $\{1, 2, 3, 4\}$
- «divide» su $\{1, 2, 4, 8\}$
- «ha lo stesso resto nella divisione per 3» su $\{0, 1, 2, 3, 4, 5\}$
= Con «divide» su quell'insieme 4 e 6 non sono confrontabili. La più insidiosa è «divide» su $\{1, 2, 4, 8\}$: è la stessa regola, ma lì ogni numero divide i successivi, e l'ordine è totale.

D: Siano $R$ e $S$ due relazioni transitive sullo stesso insieme. Quale affermazione è vera?
+ $R \cap S$ è sempre transitiva; $R \cup S$ può non esserlo
- $R \cup S$ è sempre transitiva; $R \cap S$ può non esserlo
- sono sempre transitive tutte e due
- nessuna delle due è mai transitiva
- $R \cup S$ è transitiva solo se $R$ e $S$ non hanno coppie in comune
= Per l'intersezione c'è la dimostrazione; per l'unione il controesempio $\{(1,2)\}$ e $\{(2,3)\}$. La più insidiosa è «sono sempre transitive tutte e due»: unendo si creano file nuove, fatte di una coppia per relazione.

D: La relazione $\{(1,1), (2,2), (3,3), (4,4), (1,2), (2,3), (1,3)\}$ sull'insieme $\{1, 2, 3, 4\}$ è:
+ un ordine parziale ma non totale
- un ordine totale
- una relazione di equivalenza
- riflessiva ma non transitiva
- né un ordine parziale né una relazione di equivalenza
= È riflessiva, antisimmetrica e transitiva; ma 4 non è confrontabile con 1, 2 e 3. La più insidiosa è «un ordine totale»: su 1, 2 e 3 è proprio «minore o uguale», ma l'insieme dichiarato contiene anche 4.

D: Quante coppie bisogna aggiungere, come minimo, a $\{(1,1), (3,3), (1,2), (2,1)\}$ perché diventi una relazione di equivalenza su $\{1, 2, 3\}$?
N: 1
= Manca solo $(2, 2)$: con quella la relazione è riflessiva, simmetrica e transitiva.

D: (Simulazioni d'esame del 2023/24.) La relazione $R = \{(1,1), (1,2), (1,3), (3,1), (3,3), (4,4), (5,5)\}$ su $\{1, 2, 3, 4, 5\}$ è antisimmetrica?
+ no: ci sono $(1,3)$ e $(3,1)$, e 1 è diverso da 3
- sì: non è simmetrica
- sì: c'è $(1,2)$ e manca $(2,1)$
- no: ci sono i cappi $(1,1)$ e $(3,3)$
- no: manca $(2,2)$
= Due elementi diversi con andata e ritorno bastano. La più insidiosa è «sì: non è simmetrica»: le due proprietà non sono opposte, e questa relazione non ha né l'una né l'altra.
```

## Esercizi

::: esercizio base Riscaldamento: cercare le file
Per la relazione $\{(1,2), (2,3), (1,3), (3,3)\}$ su $\{1, 2, 3\}$ elenca le file di due coppie e di' se è transitiva.
::: soluzione
$(1,2)$, $(2,3)$ chiede $(1,3)$: c'è. $(2,3)$, $(3,3)$ chiede $(2,3)$: c'è. $(1,3)$, $(3,3)$ chiede $(1,3)$: c'è. $(3,3)$, $(3,3)$ chiede $(3,3)$: c'è. È transitiva.
:::

::: esercizio base Riscaldamento: confrontabili o no
In «divide» sull'insieme $\{1, 2, 3, 4, 6, 12\}$, quali coppie di numeri diversi non sono confrontabili?
::: soluzione
Tre: 2 e 3, 3 e 4, 4 e 6. Tutte le altre coppie sono confrontabili: 1 divide tutti, tutti dividono 12, 2 divide 4 e 6, 3 divide 6.
:::

::: esercizio medio Tutte le proprietà
Per la relazione $\{(1,1), (2,2), (3,3), (4,4), (1,3), (3,1), (2,4), (4,2)\}$ su $\{1, 2, 3, 4\}$ di' se è riflessiva, simmetrica, antisimmetrica, transitiva, un ordine parziale, una relazione di equivalenza.
::: soluzione
Riflessiva: sì, quattro cappi. Simmetrica: sì, $(1,3)$ con $(3,1)$ e $(2,4)$ con $(4,2)$. Antisimmetrica: no, per $(1,3)$ e $(3,1)$. Transitiva: sì; le file che tornano indietro chiedono i cappi, che ci sono. Ordine parziale: no. Relazione di equivalenza: sì. Mette insieme 1 con 3 e 2 con 4: è «avere la stessa parità».
:::

::: esercizio medio Vero o falso, con prova
«Se $R$ è transitiva, anche la relazione inversa, ottenuta scambiando i due elementi di ogni coppia, è transitiva.» Vero o falso?
::: soluzione
Vero; è la risposta ufficiale all'esercizio 45 del §3.3. Prendo due coppie in fila dell'inversa, $(x, y)$ e $(y, z)$. Allora $(z, y)$ e $(y, x)$ stanno in $R$, e sono in fila. $R$ è transitiva, quindi $(z, x)$ sta in $R$, cioè $(x, z)$ sta nell'inversa.
:::

::: esercizio esame Come nel quiz
«Considera la relazione S con dominio e codominio {1,2,3,4} definita come segue: S = {(1,1), (2,2), (3,3), (4,4), (1,2), (2,1), (3,4)}. È riflessiva? È simmetrica? È antisimmetrica? È transitiva? È totale? Individua una funzione?»
::: soluzione
Riflessiva: sì. Simmetrica: no, c'è $(3,4)$ e manca $(4,3)$. Antisimmetrica: no, per $(1,2)$ e $(2,1)$. Transitiva: sì; le file $(1,2)$, $(2,1)$ e $(2,1)$, $(1,2)$ chiedono i cappi, $(3,4)$ con $(4,4)$ e $(3,3)$ con $(3,4)$ chiedono $(3,4)$. Totale: sì, da ogni elemento parte almeno una coppia. Funzione: no, da 1 ne partono due.
:::

::: esercizio difficile Unione di equivalenze
Trova due relazioni di equivalenza su $\{1, 2, 3\}$ la cui unione non è una relazione di equivalenza. E l'intersezione?
::: soluzione
$R$: i tre cappi più $(1,2)$ e $(2,1)$. $S$: i tre cappi più $(2,3)$ e $(3,2)$. L'unione è riflessiva e simmetrica ma non transitiva: da $(1,2)$ e $(2,3)$ dovrebbe venire $(1,3)$. L'intersezione di due relazioni di equivalenza è sempre una relazione di equivalenza: le tre proprietà passano all'intersezione con lo stesso ragionamento fatto per la transitiva. Qui l'intersezione è fatta dei soli cappi.
:::

## Domande di ripasso

::: domanda Quando una relazione è transitiva? Dai un esempio di relazione non transitiva.
Quando per ogni fila di due coppie $(x, y)$, $(y, z)$ c'è anche $(x, z)$. Non è transitiva $\{(1,2), (2,1)\}$: mancano $(1,1)$ e $(2,2)$.
:::

::: domanda Che cos'è un ordine parziale? E un ordine totale?
Un ordine parziale è una relazione riflessiva, antisimmetrica e transitiva. È totale se due elementi qualsiasi sono confrontabili, cioè uno dei due è in relazione con l'altro.
:::

::: domanda L'intersezione e l'unione di due relazioni transitive sono transitive?
L'intersezione sì, sempre. L'unione no in generale: $\{(1,2)\}$ e $\{(2,3)\}$ sono transitive, la loro unione no.
:::

::: domanda Che cos'è una relazione di equivalenza?
Una relazione riflessiva, simmetrica e transitiva.
:::

::: domanda Che differenza c'è tra «relazione totale» e «ordine totale»?
Una relazione è totale se da ogni elemento parte almeno una coppia. Un ordine è totale se è un ordine parziale e due elementi qualsiasi sono confrontabili.
:::

## Glossario

```glossario
Relazione transitiva | Relazione in cui, se ci sono (x, y) e (y, z), c'è anche (x, z).
Ordine parziale | Relazione riflessiva, antisimmetrica e transitiva.
Elementi confrontabili | Due elementi x e y di un ordine parziale per cui vale (x, y) oppure (y, x).
Ordine totale | Ordine parziale in cui due elementi qualsiasi sono confrontabili.
Relazione di equivalenza | Relazione riflessiva, simmetrica e transitiva.
Classe di equivalenza | L'insieme degli elementi in relazione con un elemento dato, in una relazione di equivalenza.
Testimone | L'elemento o le coppie che provano che una proprietà non vale.
Relazione totale | Relazione in cui da ogni elemento dell'insieme parte almeno una coppia.
```

## Checklist

```checklist
- So controllare se una relazione è riflessiva, simmetrica, antisimmetrica.
- So controllare la transitività cercando le file di due coppie, comprese quelle che tornano indietro.
- So dire quando una relazione è un ordine parziale e dare tre esempi.
- So distinguere un ordine parziale da un ordine totale con una coppia non confrontabile.
- So dimostrare che l'intersezione di due relazioni transitive è transitiva.
- So dare un controesempio per l'unione.
- So dire quando una relazione è di equivalenza.
- So rispondere a tutte le voci del quiz d'esame, con il testimone per ogni «no».
```

## Fonti

- Diario delle lezioni del canale B, lezione 35 del docente (recupero): «Ripasso sul capitolo 3.3 da 3.3.15 fino alla fine: relazioni transitive, di ordine parziale e di ordine totale. Esempio 3.3.27 sull'intersezione e unione di relazioni transitive. Relazioni di equivalenza. Due Quiz sulle proprietà delle relazioni. Omesse sezioni 3.4, 3.5, 3.6 e il capitolo 5».
- R. Johnsonbaugh, *Discrete Mathematics*, nella seconda parte del libro del corso (Pearson, 2026), §3.3 e §3.4. Il libro non l'ho: le definizioni sono le risposte ufficiali alle domande di ripasso 6 e 7 del §3.3 e 1–3 del §3.4, e la dimostrazione sull'inversa è la risposta all'esercizio 45 del §3.3, nell'appendice pubblicata sul Moodle del canale A.
- Simulazioni d'esame 1 e 2 del 2023/24, dalle copie svolte a mano di uno studente: il quiz sulle proprietà di una relazione, con le risposte segnate. La voce sulla transitività è aggiunta da me.
