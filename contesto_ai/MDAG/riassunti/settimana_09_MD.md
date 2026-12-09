---
corso: MDAG
modulo: MD
lezione: S9
tipo: riassunto
titolo: "Settimana 9 (MD): operazioni, gruppi e sottogruppi"
data: 2026-11-25
docenti: Andrea Mori, Ignazio Longhi e Lea Terracini
sopratitolo: Riassunto settimanale · Matematica Discreta · Canali A, B e C · 23/11 – 27/11/2026
descrizione: >-
  Riassunto della settimana 9 di Matematica Discreta: operazioni e loro proprietà, elemento neutro e inversi,
  semigruppi, monoidi e gruppi, le prime proprietà dei gruppi, i sottogruppi con i tre controlli e il criterio,
  intersezione e unione di sottogruppi.
lede: >-
  Le due lezioni della settimana in poche pagine: che cosa serve a un insieme con un'operazione per essere un gruppo,
  e quando un suo pezzo è a sua volta un gruppo. Sono le parole dei problemi d'esame sulle permutazioni e sulle classi
  resto.
materiale: libro
scheda:
  Lezioni: "[D19](D19_operazioni_gruppi.html) lun 23/11 · [D20](D20_sottogruppi.html) mer 25/11"
  Libro: A. Mori, Lezioni di Matematica Discreta, cap. 2, pp. 29–34, e cap. 6, pp. 107–114
  Tempo di ripasso: 35 minuti
fonte: >-
  Gli appunti delle lezioni D19 e D20 di Matematica Discreta, scritti sul libro di A. Mori; appelli del 04/02/2025,
  del 13/01/2026 e del 01/07/2026
appunti_html: appunti/MDAG/riassunto_settimana_09_MD.html
genera_html: true
---

## In breve

- Un'**operazione** su un insieme prende due suoi elementi e ne restituisce uno **dello stesso insieme**. Può essere **associativa**, **commutativa**, avere un **elemento neutro**.
- Un elemento è **invertibile** se ce n'è un altro che, operato con lui, dà il neutro. Neutro e inverso, quando ci sono, sono unici.
- **Semigruppo**: operazione associativa. **Monoide**: in più il neutro. **Gruppo**: in più ogni elemento è invertibile.
- In un gruppo l'inverso di un prodotto è il prodotto degli inversi **in ordine rovesciato**, e vale la **legge di cancellazione**.
- Un **sottogruppo** è un sottoinsieme che con la stessa operazione è un gruppo. Tre controlli: **chiuso**, contiene il **neutro**, contiene gli **inversi**.
- Il **criterio**: un sottoinsieme non vuoto è un sottogruppo quando, presi due suoi elementi, il primo per l'inverso del secondo sta ancora dentro.
- L'**intersezione** di due sottogruppi è un sottogruppo. L'**unione**, di solito, no.

> [!NOTA] Le lezioni della settimana
> Lunedì 23/11 la D19, mercoledì 25/11 la D20. Gli argomenti sono ricostruiti dal libro e dal diario dell'anno scorso, come per le lezioni precedenti. La lezione successiva, sui sottogruppi degli interi, i laterali e il teorema di Lagrange, in questi appunti non c'è ancora.

## D19 · Operazioni e gruppi (lun 23/11)

**Operazione.** Una regola che a ogni coppia di elementi di un insieme fa corrispondere un elemento dello stesso insieme. La sottrazione sui naturali non è un'operazione: 2 meno 5 non è un naturale.

**Le proprietà**, per un'operazione $*$ su $X$:

| Proprietà | Che cosa chiede | Esempio che non ce l'ha |
|---|---|---|
| associativa | $(a * b) * c = a * (b * c)$ | la sottrazione sugli interi |
| commutativa | $a * b = b * a$ | la composizione di permutazioni |
| neutro $e$ | $e * a = a * e = a$ per ogni $a$ | i naturali positivi con la somma |
| inverso di $a$ | un $b$ con $a * b = b * a = e$ | il 2 negli interi con il prodotto |

**Le tre strutture**, una dentro l'altra:

- **semigruppo**: l'operazione è associativa;
- **monoide**: in più c'è il neutro. $(\mathbb{N}, +)$ e $(\mathbb{Z}, \cdot)$ sono monoidi;
- **gruppo**: in più ogni elemento ha l'inverso.

I gruppi da avere in testa: $(\mathbb{Z}, +)$; le classi resto $(\mathbb{Z}_N, +)$; le classi invertibili $(\mathbb{Z}_N^\times, \cdot)$; le permutazioni $(S_n, \circ)$. I primi tre sono **commutativi**, o abeliani; $S_n$, da $n = 3$ in su, no.

**Due modi di scrivere.** Con il prodotto: neutro 1, inverso $a^{-1}$, potenze $a^n$. Con la somma, solo per i gruppi commutativi: neutro 0, opposto $-a$, multipli $na$.

**Proprietà di ogni gruppo.**

- Il neutro è unico, e l'inverso di ogni elemento è unico.
- $(g * h)^{-1} = h^{-1} * g^{-1}$: **l'ordine si rovescia**, come quando ci si toglie scarpe e calze.
- Cancellazione: da $g * a = g * b$ viene $a = b$. Si moltiplicano i due membri, a sinistra, per l'inverso di $g$.

**Gruppo prodotto.** Con due gruppi se ne costruisce un terzo: le coppie fatte di un elemento del primo e uno del secondo, con l'operazione fatta componente per componente. Non ogni operazione su un insieme di coppie è di questo tipo: quella del problema del 04/02/2025, $(a, b) * (c, d) = (ac, ad + b)$, mescola le componenti, e il gruppo che ne esce non è commutativo.

::: prova I naturali con il prodotto sono un semigruppo, un monoide o un gruppo?
Un monoide: il prodotto è associativo e il neutro è 1. Non un gruppo: l'unico elemento invertibile è 1, perché l'inverso di 2 sarebbe un mezzo, che non è un naturale.
:::

> [!RICORDA]
> - Gruppo: associativa, neutro, inversi. La commutativa **non** è richiesta.
> - $(g * h)^{-1} = h^{-1} * g^{-1}$.
> - Per dire «non è un gruppo» basta la proprietà che manca, con un esempio.

## D20 · Sottogruppi (mer 25/11)

Un **sottogruppo** di un gruppo è un suo sottoinsieme che, con la stessa operazione, è a sua volta un gruppo. I controlli sono tre:

1. **chiuso**: operando due elementi del sottoinsieme si resta nel sottoinsieme;
2. **neutro**: il neutro del gruppo sta nel sottoinsieme;
3. **inversi**: l'inverso di ogni elemento del sottoinsieme sta nel sottoinsieme.

L'associativa non va ricontrollata: vale in tutto il gruppo, quindi anche nel sottoinsieme. In un gruppo **finito** basta il primo controllo, più il fatto che il sottoinsieme non sia vuoto: le potenze di un elemento prima o poi tornano al neutro e passano dall'inverso.

**Il controllo più veloce per un «no»**: il neutro. Un sottoinsieme che non contiene l'identità non è un sottogruppo, senza altri conti.

**Esempi.** I sottogruppi che ci sono sempre: quello fatto dal solo neutro, e tutto il gruppo. I multipli di $n$ in $(\mathbb{Z}, +)$, che si scrivono $n\mathbb{Z}$. Le permutazioni pari $A_n$ in $S_n$. Le potenze di una permutazione $\sigma$, cioè $\langle \sigma \rangle$, che sono tante quante il periodo di $\sigma$.

**Il criterio**: un sottoinsieme non vuoto $H$ è un sottogruppo esattamente quando, presi due suoi elementi, il primo per l'inverso del secondo sta ancora in $H$. In simboli: $h_1 * h_2^{-1} \in H$. Un controllo solo al posto di tre. In notazione additiva diventa: la differenza di due elementi di $H$ sta in $H$.

```grafico
titolo: Gli interi da 0 a 12. In blu i multipli di 2, in verde i multipli di 3; il 6 e il 12 sono di tutti e due. L'unione non è chiusa per la somma: 2 e 3 ci stanno, la loro somma 5, in rosa, no
x: -0.6 12.6
y: -0.2 4.0
assi: no
griglia: no
segmento: -0.3 2 12.3 2 | grigio
cerchio: 0 2 0.16 | ambra | spesso
cerchio: 2 2 0.16 | blu | spesso
cerchio: 3 2 0.16 | verde | spesso
cerchio: 4 2 0.16 | blu | spesso
cerchio: 5 2 0.16 | rosa | spesso
cerchio: 6 2 0.16 | ambra | spesso
cerchio: 8 2 0.16 | blu | spesso
cerchio: 9 2 0.16 | verde | spesso
cerchio: 10 2 0.16 | blu | spesso
cerchio: 12 2 0.16 | ambra | spesso
testo: 0 1.4 | ambra | "0"
testo: 2 1.4 | blu | "2"
testo: 3 1.4 | verde | "3"
testo: 4 1.4 | blu | "4"
testo: 5 1.4 | rosa | "5"
testo: 6 1.4 | ambra | "6"
testo: 8 1.4 | blu | "8"
testo: 9 1.4 | verde | "9"
testo: 10 1.4 | blu | "10"
testo: 12 1.4 | ambra | "12"
testo: 5 2.8 | rosa | "2 + 3 = 5: fuori"
```

**Intersezione e unione.** L'intersezione di due sottogruppi è un sottogruppo: i tre controlli passano perché passano in tutti e due. Negli interi, l'intersezione dei multipli di $a$ e dei multipli di $b$ è fatta dai multipli comuni, cioè dai multipli del minimo comune multiplo. L'unione dei multipli di 2 e dei multipli di 3 invece non è chiusa: contiene 2 e 3, non 5.

::: prova L'insieme dei numeri dispari è un sottogruppo degli interi con la somma? E l'insieme $\{0\}$?
I dispari no: non contengono lo 0, e la somma di due dispari è pari. $\{0\}$ sì: è il sottogruppo fatto dal solo neutro.
:::

> [!RICORDA]
> - Chiuso, neutro, inversi; oppure il criterio $h_1 * h_2^{-1} \in H$.
> - Niente identità, niente sottogruppo.
> - Intersezione sì; unione no, salvo quando uno dei due contiene l'altro.

## Verso l'esame

- **Nei problemi sulle permutazioni** l'ultimo punto chiede spesso se un certo insieme è un sottogruppo di $S_n$: si scrivono i suoi elementi e si fanno i controlli, cominciando dall'identità.
- **Il più piccolo sottogruppo che contiene un elemento** $\tau$ è l'insieme delle sue potenze, $\langle \tau \rangle$, che ha tanti elementi quanto il periodo di $\tau$.
- **Un'operazione nuova su un insieme di coppie** (04/02/2025): calcolare un prodotto, trovare neutro e inversi, dire se è commutativa, decidere quali sottoinsiemi sono sottogruppi.
- All'esame di Matematica Discreta si possono tenere libro e appunti: serve saper fare i conti in fretta, non ricordare le definizioni a memoria.

## Domande di ripasso

::: domanda Che differenza c'è tra un monoide e un gruppo?
In un monoide l'operazione è associativa e c'è il neutro; in un gruppo, in più, ogni elemento ha l'inverso.
:::

::: domanda Quanto vale l'inverso di un prodotto in un gruppo?
Il prodotto degli inversi in ordine rovesciato: $(g * h)^{-1} = h^{-1} * g^{-1}$.
:::

::: domanda Quali sono i tre controlli per un sottogruppo?
Il sottoinsieme è chiuso per l'operazione, contiene il neutro, e contiene l'inverso di ogni suo elemento.
:::

::: domanda Che cosa dice il criterio per i sottogruppi?
Un sottoinsieme non vuoto $H$ è un sottogruppo esattamente quando $h_1 * h_2^{-1}$ sta in $H$ per ogni $h_1$ e $h_2$ di $H$.
:::

::: domanda L'unione di due sottogruppi è un sottogruppo?
In generale no: $2\mathbb{Z} \cup 3\mathbb{Z}$ contiene 2 e 3 ma non 5. L'intersezione invece lo è sempre.
:::

## Quiz d'esame

Le domande con la data vengono dai problemi degli appelli, che sono a risposta aperta: qui sono riscritte come scelta tra cinque risposte. Ho preso versioni diverse da quelle svolte nelle lezioni. I conti sulle permutazioni li ho rifatti con un programma, dopo aver controllato sulla soluzione ufficiale di un altro appello che i cicli si compongono da destra a sinistra.

```quiz
D: Appello del 13/01/2026, problema 1, versione B, punto c). In $S_{10}$ la permutazione del problema è $\sigma = (1\ 2\ 3\ 4\ 5)(6\ 7\ 8)$, e $\sigma^{10} = (6\ 7\ 8)$. L'insieme $H = \{\mathrm{id}, \sigma^{10}\}$ è un sottogruppo di $S_{10}$?
+ no: contiene $(6\ 7\ 8)$ ma non il suo quadrato $(6\ 8\ 7)$
- sì: contiene l'identità
- sì: ha due elementi, e ogni insieme con l'identità e un altro elemento è un sottogruppo
- no: non contiene l'identità
- no: $\sigma^{10}$ è l'identità, quindi $H$ ha un elemento solo
= Un ciclo di lunghezza 3 composto con sé stesso dà il ciclo inverso, che in $H$ non c'è: $H$ non è chiuso. La più insidiosa è «sì: ha due elementi, e ogni insieme con l'identità e un altro elemento è un sottogruppo»: vale solo quando l'altro elemento ha periodo 2.

D: Dallo stesso punto. Quanti elementi ha il più piccolo sottogruppo di $S_{10}$ che contiene $H$?
N: 3
= È $\langle (6\ 7\ 8) \rangle = \{\mathrm{id}, (6\ 7\ 8), (6\ 8\ 7)\}$: le potenze di un ciclo di periodo 3.

D: Appello del 13/01/2026, problema 1, versione D, punto c). Qui $\sigma = (1\ 2\ 3\ 4\ 5)(6\ 7\ 8\ 9)$ e $\sigma^{15} = (6\ 9\ 8\ 7)$. Quanti elementi ha il più piccolo sottogruppo di $S_{10}$ che contiene $\{\mathrm{id}, \sigma^{15}\}$?
N: 4
= $\sigma^{15}$ è un ciclo di lunghezza 4, quindi ha periodo 4: le sue potenze sono l'identità, $(6\ 9\ 8\ 7)$, $(6\ 8)(7\ 9)$ e $(6\ 7\ 8\ 9)$.

D: Appello del 01/07/2026, problema 2, versione B, punto c). $\sigma = (1\ 3\ 5\ 4\ 6\ 2\ 7\ 8)$ è un ciclo di lunghezza 8 in $S_8$. L'insieme $H = \{\tau \in \langle \sigma \rangle : \tau^2(7) = 7\}$ è:
+ $\{\mathrm{id}, \sigma^4\}$, un sottogruppo ciclico con due elementi
- $\{\mathrm{id}\}$
- $\{\sigma^4\}$, che non è un sottogruppo
- tutto $\langle \sigma \rangle$
- $\{\mathrm{id}, \sigma^2, \sigma^4, \sigma^6\}$
= $\tau = \sigma^j$ e $\tau^2 = \sigma^{2j}$ fissa 7 solo quando $2j$ è multiplo di 8, cioè per $j = 0$ e $j = 4$. $\sigma^4$ ha periodo 2, quindi $H$ è chiuso. La più insidiosa è $\{\mathrm{id}, \sigma^2, \sigma^4, \sigma^6\}$: quelle sono le potenze pari di $\sigma$, ma la condizione riguarda il quadrato di $\tau$.

D: Dallo stesso punto. L'insieme $K = \{\tau \in \langle \sigma \rangle : \tau^2(7) = 1\}$ è un sottogruppo di $S_8$?
+ no: non contiene l'identità
- sì: è $\{\sigma, \sigma^5\}$, che è chiuso
- sì: è un sottoinsieme di $\langle \sigma \rangle$, che è un gruppo
- no: è vuoto
- sì: contiene l'inverso di ogni suo elemento
= L'identità manda 7 in 7, non in 1, quindi non sta in $K$. $K$ è $\{\sigma, \sigma^5\}$, ma non serve nemmeno calcolarlo. La più insidiosa è «sì: è un sottoinsieme di $\langle \sigma \rangle$, che è un gruppo»: un sottoinsieme di un gruppo non è per forza un sottogruppo.

D: Appello del 04/02/2025, problema 2, versione A. In $X = \mathbb{Z}_5^\times \times \mathbb{Z}_5$ con $(a, b) * (c, d) = (ac, ad + b)$, quanto vale $(1, 4) * (2, 3)$? Nella lezione D19 c'è il prodotto nell'altro ordine, $(2, 3) * (1, 4) = (2, 1)$.
+ $(2, 2)$: il gruppo non è commutativo
- $(2, 1)$: il gruppo è commutativo
- $(2, 7)$
- $(3, 2)$
- $(2, 4)$
= $ac = 1 \cdot 2 = 2$ e $ad + b = 1 \cdot 3 + 4 = 7$, che in $\mathbb{Z}_5$ è 2. I due prodotti sono diversi. La più insidiosa è $(2, 7)$: il conto è giusto, ma la seconda componente va ridotta modulo 5.

D: Sul modello degli esempi del libro. $6\mathbb{Z} \cap 15\mathbb{Z} = n\mathbb{Z}$. Quanto vale $n$, positivo?
N: 30
= I numeri multipli sia di 6 sia di 15 sono i multipli del loro minimo comune multiplo.

D: Sul modello degli esempi del libro. Quale di questi sottoinsiemi è un sottogruppo di $(\mathbb{Z}_{12}, +)$?
+ $\{\overline{0}, \overline{4}, \overline{8}\}$
- $\{\overline{0}, \overline{5}, \overline{10}\}$
- $\{\overline{1}, \overline{5}, \overline{7}, \overline{11}\}$
- $\{\overline{4}, \overline{8}\}$
- $\{\overline{0}, \overline{1}, \overline{2}, \overline{3}\}$
= Sommando due elementi di $\{\overline{0}, \overline{4}, \overline{8}\}$ si resta dentro: $\overline{4} + \overline{8} = \overline{0}$, $\overline{8} + \overline{8} = \overline{4}$. La più insidiosa è $\{\overline{1}, \overline{5}, \overline{7}, \overline{11}\}$: sono le classi invertibili, che formano un gruppo con il **prodotto**; con la somma non contengono nemmeno lo zero.
```

## Fonti

- Le lezioni complete: [D19 · Operazioni e gruppi](D19_operazioni_gruppi.html) e [D20 · Sottogruppi](D20_sottogruppi.html), con le dimostrazioni, gli esempi e gli esercizi.
- A. Mori, *Lezioni di Matematica Discreta*, cap. 2, pp. 29–34, e cap. 6, pp. 107–114.
- Appelli del 04/02/2025 (problema 2, versione A), del 13/01/2026 (problema 1, versioni B e D) e del 01/07/2026 (problema 2, versione B): testi dal Moodle del corso 2025/26. Delle versioni B e D non ho la soluzione ufficiale: i conti sono miei, fatti con un programma.
