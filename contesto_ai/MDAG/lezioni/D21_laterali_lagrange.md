---
corso: MDAG
modulo: MD
lezione: D21
titolo: Sottogruppi degli interi, laterali e teorema di Lagrange
data: 2026-11-27
docenti: Andrea Mori, Ignazio Longhi e Lea Terracini
sopratitolo: Parte 1 (modA) · Matematica Discreta · Canali A, B e C · Lezione D21
descrizione: >-
  Appunti della lezione D21 di Matematica Discreta (MDAG, parte 1, canali A, B e C): tutti i sottogruppi degli interi
  sono fatti dai multipli di un numero, laterali sinistri e destri di un sottogruppo, i laterali come partizione del
  gruppo, teorema di Lagrange e che cosa non dice, con il problema d'esame del 10/09/2026.
lede: >-
  Un sottogruppo taglia il gruppo in fette tutte della stessa grandezza. Da qui viene il teorema di Lagrange: il
  numero di elementi di un sottogruppo divide quello del gruppo. All'esame serve per escludere in una riga che un
  sottogruppo di un certo ordine esista.
materiale: libro
scheda:
  Libro: A. Mori, Lezioni di Matematica Discreta, cap. 6, pp. 113–117
  Docenti: Andrea Mori (canale B), Ignazio Longhi e Lea Terracini (canali A e C) · A.A. 2026/27
  Tempo di studio: 1 ora e mezza
fonte: >-
  A. Mori, Lezioni di Matematica Discreta (testo del canale B), cap. 6 «Gruppi», pp. 113–117 (teorema 6.11,
  definizione 6.13, proposizione 6.14, teorema 6.15, nota 6.16); diario delle lezioni del canale B 2025/26,
  lezione 21; appello di Matematica Discreta del 10/09/2026, problema 1, versione A
appunti_html: appunti/MDAG/D21_laterali_lagrange.html
genera_html: true
---

## In breve

- I sottogruppi degli interi con la somma sono **solo** gli insiemi dei multipli di un numero: $n\mathbb{Z}$, e nient'altro.
- Preso un sottogruppo e un elemento del gruppo, il **laterale sinistro** è l'insieme dei prodotti di quell'elemento per gli elementi del sottogruppo: il sottogruppo «spostato».
- Ogni laterale ha **tanti elementi quanti ne ha il sottogruppo**.
- Due laterali o sono lo stesso insieme o non hanno elementi in comune: i laterali sono una **partizione** del gruppo.
- **Teorema di Lagrange**: in un gruppo finito, il numero di elementi di un sottogruppo divide il numero di elementi del gruppo.
- Lagrange dice quali ordini sono **impossibili**. Non dice che per ogni divisore c'è un sottogruppo.

> [!CANALI]
> Matematica Discreta ha **lo stesso programma e la stessa prova d'esame** nei canali A, B e C: questi appunti valgono per tutti e tre. Nel canale B è la lezione di venerdì 27/11/2026, dalle 9 alle 11, con Andrea Mori. Gli argomenti di questa lezione non li ho: li ho ricostruiti dal diario dell'anno scorso, in cui la ventunesima lezione era «Classificazione dei sottogruppi di $(\mathbb{Z}, +)$. Laterali destri e sinistri di un sottogruppo. I laterali (sinistri) costituiscono una partizione di un gruppo. Teorema di Lagrange». Quando il docente pubblica gli argomenti, controllo e aggiorno.
>
> **Dove sta nel libro.** Capitolo 6, pp. 113–117: il teorema 6.11 chiude la sezione «Sottogruppi», poi viene la sezione «Il teorema di Lagrange».
>
> **Rispetto al libro.** Tra gli esempi uso anche le classi resto invertibili della [D18](D18_invertibili_divisori_zero_eulero.html), che il libro a questo punto non ha ancora.

## Tutti i sottogruppi degli interi

Nella [D20](D20_sottogruppi.html) i multipli di un intero erano un esempio di sottogruppo degli interi con la somma: i pari, i multipli di 3, e così via. La domanda adesso è se ce ne sono altri, fatti in modo diverso.

Proviamo a costruirne uno. Vogliamo un sottogruppo $H$ che contenga 12 e 18. Allora deve contenere anche $18 - 12 = 6$, perché un sottogruppo è chiuso per la differenza. E se contiene 6 contiene tutti i multipli di 6, tra cui 12 e 18. Il più piccolo sottogruppo con dentro 12 e 18 è $6\mathbb{Z}$: ancora un insieme di multipli.

Non è un caso.

> [!TEOREMA] I sottogruppi degli interi (libro, teorema 6.11)
> I sottogruppi di $(\mathbb{Z}, +)$ sono tutti e soli quelli della forma $n\mathbb{Z}$, con $n$ un numero naturale.

**Come si legge.** Ogni sottogruppo degli interi è l'insieme dei multipli di un numero, e quel numero è il più piccolo intero positivo che sta nel sottogruppo. Con $n = 0$ viene il sottogruppo $\{0\}$, con $n = 1$ tutto $\mathbb{Z}$.

> [!DIM] · Perché è vero
> Sia $H$ un sottogruppo di $\mathbb{Z}$. Se $H = \{0\}$, è $0\mathbb{Z}$. Altrimenti $H$ contiene un intero $h$ diverso da 0, e con lui il suo opposto $-h$: uno dei due è positivo. Chiamiamo $n$ il **più piccolo** intero positivo di $H$.
>
> **Tutti i multipli di $n$ stanno in $H$**: sommando $n$ con sé stesso, e prendendo gli opposti, non si esce da $H$.
>
> **In $H$ non c'è altro.** Prendi un elemento $m$ di $H$ e dividilo per $n$ con la divisione euclidea della [D14](D14_interi_divisibilita_divisione_euclidea.html): $m = qn + r$, con il resto $r$ tra 0 e $n - 1$. Allora $r = m - qn$ è la differenza di due elementi di $H$, quindi sta in $H$. Ma $r$ è più piccolo di $n$, e $n$ era il più piccolo positivo di $H$: l'unica possibilità è $r = 0$. Quindi $m = qn$ è un multiplo di $n$.

Il teorema dà subito due conti utili. L'intersezione di due sottogruppi è un sottogruppo (D20), quindi anche $12\mathbb{Z} \cap 18\mathbb{Z}$ è della forma $n\mathbb{Z}$: sono i numeri multipli sia di 12 sia di 18, cioè i multipli del minimo comune multiplo, $36\mathbb{Z}$.

::: prova Qual è il più piccolo sottogruppo di $\mathbb{Z}$ che contiene 10 e 15? E che cos'è $10\mathbb{Z} \cap 15\mathbb{Z}$?
Deve contenere $15 - 10 = 5$, e $5\mathbb{Z}$ contiene sia 10 sia 15: è $5\mathbb{Z}$, i multipli del massimo comun divisore. L'intersezione è $30\mathbb{Z}$, i multipli del minimo comune multiplo.
:::

> [!RICORDA]
> - I sottogruppi di $(\mathbb{Z}, +)$ sono gli $n\mathbb{Z}$, e basta.
> - $n$ è il più piccolo positivo del sottogruppo.
> - $a\mathbb{Z} \cap b\mathbb{Z}$: i multipli del minimo comune multiplo.

## I laterali

I multipli di 3 sono un sottogruppo degli interi, ma non li riempiono tutti. Che cosa resta fuori? I numeri che divisi per 3 danno resto 1, e quelli che danno resto 2. Tutti e due questi insiemi si ottengono **spostando** i multipli di 3: aggiungendo 1 a ognuno, oppure 2.

```grafico
titolo: Gli interi divisi in tre righe dal sottogruppo dei multipli di 3. La prima riga è il sottogruppo. Le altre due sono lo stesso sottogruppo spostato di 1 e di 2: sono i suoi laterali. Ogni intero sta in una riga sola
x: 0 10
y: 0 4.4
assi: no
griglia: no
poligono: 0.3 3.0 9.7 3.0 9.7 4.0 0.3 4.0 | verde | pieno
testo: 1.3 3.5 | verde | "3Z"
testo: 5.9 3.5 | verde | "… −6  −3  0  3  6 …"
poligono: 0.3 1.7 9.7 1.7 9.7 2.7 0.3 2.7 | blu | pieno
testo: 1.3 2.2 | blu | "3Z + 1"
testo: 5.9 2.2 | blu | "… −5  −2  1  4  7 …"
poligono: 0.3 0.4 9.7 0.4 9.7 1.4 0.3 1.4 | ambra | pieno
testo: 1.3 0.9 | ambra | "3Z + 2"
testo: 5.9 0.9 | ambra | "… −4  −1  2  5  8 …"
```

Questi insiemi spostati si chiamano **laterali**. Solo il primo è un sottogruppo: gli altri due non contengono lo 0.

In un gruppo qualsiasi, scritto con il prodotto, «spostare» vuol dire moltiplicare tutti gli elementi di $H$ per uno stesso elemento $g$.

> [!DEF] Laterali (libro, definizione 6.13)
> Sia $G$ un gruppo, $H$ un suo sottogruppo e $g$ un elemento di $G$. Il **laterale sinistro** di $H$ definito da $g$ è l'insieme $gH = \{gh : h \in H\}$. Il **laterale destro** è $Hg = \{hg : h \in H\}$. L'elemento $g$ è un **rappresentante** del laterale.

**Come si legge.** Si prende $g$ e lo si moltiplica per ogni elemento di $H$, uno alla volta: i risultati formano $gH$. «Sinistro» perché $g$ sta a sinistra. Con la somma si scrive $g + H$: per esempio $1 + 3\mathbb{Z}$, che il libro scrive $3\mathbb{Z} + 1$.

Tre osservazioni, tutte del libro.

- **$H$ è un laterale di sé stesso**: $H = eH$, con $e$ il neutro.
- **Lo stesso laterale ha tanti rappresentanti.** $3\mathbb{Z} + 1$, $3\mathbb{Z} + 4$ e $3\mathbb{Z} - 2$ sono lo stesso insieme. Per i multipli di $n$ si può sempre scegliere un rappresentante tra 0 e $n - 1$: i laterali di $n\mathbb{Z}$ sono le **classi resto** modulo $n$ della [D17](D17_congruenze_classi_resto.html).
- **In un gruppo commutativo** sinistro e destro coincidono, perché $gh = hg$. In un gruppo non commutativo di solito no.

**Esempio svolto, non commutativo.** Nel gruppo $S_3$ delle permutazioni di tre elementi, prendi il sottogruppo $H = \{\mathrm{id}, (1\,2)\}$ e la permutazione $\sigma = (1\,2\,3)$. Le composizioni si leggono da destra a sinistra, come nella [D11](D11_cicli_disgiunti.html).

| | per $\mathrm{id}$ | per $(1\,2)$ | laterale |
|---|---|---|---|
| $\sigma$ a sinistra | $\sigma$ | $(1\,2\,3)(1\,2) = (1\,3)$ | $\sigma H = \{\sigma, (1\,3)\}$ |
| $\sigma$ a destra | $\sigma$ | $(1\,2)(1\,2\,3) = (2\,3)$ | $H\sigma = \{\sigma, (2\,3)\}$ |

I due laterali sono diversi. Da qui in poi parlo solo dei laterali sinistri: per i destri vale tutto allo stesso modo.

::: prova Nel gruppo $\mathbb{Z}_{10}^\times = \{\bar 1, \bar 3, \bar 7, \bar 9\}$ con il prodotto, $H = \{\bar 1, \bar 9\}$ è un sottogruppo. Calcola il laterale $\bar 3 H$ e il laterale $\bar 7 H$.
$\bar 3 H = \{\bar 3 \cdot \bar 1, \bar 3 \cdot \bar 9\} = \{\bar 3, \bar 7\}$, perché $27$ dà resto 7. $\bar 7 H = \{\bar 7, \bar 3\}$, perché $63$ dà resto 3. Sono lo stesso laterale, con due rappresentanti diversi.
:::

> [!RICORDA]
> - $gH$: tutti i prodotti di $g$ per gli elementi di $H$.
> - Con la somma: $g + H$. I laterali di $n\mathbb{Z}$ sono le classi resto.
> - $H$ è un laterale; gli altri laterali non sono sottogruppi.
> - Sinistro e destro coincidono nei gruppi commutativi.

## I laterali dividono il gruppo in parti uguali

Nel disegno delle tre righe si vedono due cose: ogni intero sta in una riga sola, e le righe sono «grandi uguali». Vale per ogni sottogruppo di ogni gruppo.

> [!PROP] Proprietà dei laterali (libro, proposizione 6.14)
> Sia $G$ un gruppo e $H$ un suo sottogruppo.
>
> 1. Per ogni $g$ c'è una biiezione tra $H$ e $gH$.
> 2. $g_1 H = g_2 H$ esattamente quando $g_1^{-1} g_2$ sta in $H$.
> 3. I laterali sinistri formano una partizione di $G$.

**Come si legge.**

1. Ogni laterale ha lo stesso numero di elementi di $H$: moltiplicando per $g$ due elementi diversi di $H$ si ottengono due risultati diversi, per la legge di cancellazione della [D19](D19_operazioni_gruppi.html).
2. È il modo per sapere se due elementi danno lo stesso laterale senza calcolarlo. Con la somma diventa: $g_1 + H = g_2 + H$ quando $g_2 - g_1$ sta in $H$. Per $3\mathbb{Z}$: 1 e 7 danno lo stesso laterale perché $7 - 1 = 6$ è multiplo di 3.
3. «Partizione» è quella della [D02](D02_complementare_induzione_partizioni.html): ogni elemento di $G$ sta in uno e un solo laterale.

> [!DIM] · Perché i laterali sono una partizione
> **Ogni elemento sta in un laterale.** $g = ge$ sta in $gH$, perché il neutro $e$ sta in $H$.
>
> **Due laterali con un elemento in comune sono uguali.** Se $\gamma$ sta sia in $g_1 H$ sia in $g_2 H$, allora $\gamma = g_1 h_1 = g_2 h_2$ per due elementi $h_1$, $h_2$ di $H$. Moltiplicando a sinistra per $g_1^{-1}$ e a destra per $h_2^{-1}$ viene $g_1^{-1} g_2 = h_1 h_2^{-1}$, che sta in $H$. Per il punto 2 i due laterali coincidono.

**Esempio svolto.** I laterali sinistri di $H = \{\mathrm{id}, (1\,2)\}$ in $S_3$. Gli elementi di $S_3$ sono sei.

| Rappresentante | Laterale |
|---|---|
| $\mathrm{id}$, oppure $(1\,2)$ | $\{\mathrm{id}, (1\,2)\}$ |
| $(1\,2\,3)$, oppure $(1\,3)$ | $\{(1\,2\,3), (1\,3)\}$ |
| $(1\,3\,2)$, oppure $(2\,3)$ | $\{(1\,3\,2), (2\,3)\}$ |

Tre laterali da due elementi: $3 \cdot 2 = 6$, e ci sono tutti.

```grafico
titolo: I sei elementi di S3 divisi nei tre laterali sinistri del sottogruppo H, che è la casella verde. Le caselle hanno tutte due elementi e non si sovrappongono: per questo 6 è 3 volte 2
x: 0 10
y: 0 3.4
assi: no
griglia: no
poligono: 0.3 0.6 3.3 0.6 3.3 2.8 0.3 2.8 | verde | pieno
testo: 1.8 2.2 | verde | "id"
testo: 1.8 1.2 | verde | "(1 2)"
testo: 1.8 3.1 | verde | "H"
poligono: 3.5 0.6 6.5 0.6 6.5 2.8 3.5 2.8 | blu | pieno
testo: 5.0 2.2 | blu | "(1 2 3)"
testo: 5.0 1.2 | blu | "(1 3)"
testo: 5.0 3.1 | blu | "(1 2 3)H"
poligono: 6.7 0.6 9.7 0.6 9.7 2.8 6.7 2.8 | ambra | pieno
testo: 8.2 2.2 | ambra | "(1 3 2)"
testo: 8.2 1.2 | ambra | "(2 3)"
testo: 8.2 3.1 | ambra | "(1 3 2)H"
```

::: prova In $(\mathbb{Z}_{12}, +)$ prendi il sottogruppo $H = \{\bar 0, \bar 4, \bar 8\}$. Quanti laterali ha? Scrivili.
Ogni laterale ha 3 elementi e gli elementi sono 12: i laterali sono 4. $H = \{\bar 0, \bar 4, \bar 8\}$, $\bar 1 + H = \{\bar 1, \bar 5, \bar 9\}$, $\bar 2 + H = \{\bar 2, \bar 6, \bar{10}\}$, $\bar 3 + H = \{\bar 3, \bar 7, \bar{11}\}$.
:::

> [!RICORDA]
> - Ogni laterale ha tanti elementi quanti $H$.
> - $g_1 H = g_2 H$ quando $g_1^{-1} g_2$ sta in $H$.
> - Due laterali diversi non hanno elementi in comune, e insieme coprono tutto il gruppo.

## Il teorema di Lagrange

Il numero di elementi di un gruppo finito si chiama **ordine** del gruppo. Per un gruppo $G$ si scrive $|G|$. Il conto dell'esempio, tre caselle da due, funziona sempre.

> [!TEOREMA] Teorema di Lagrange (libro, teorema 6.15)
> Sia $G$ un gruppo finito di ordine $n$ e sia $H$ un sottogruppo di $G$ di ordine $d$. Allora $d$ divide $n$.

**Come si legge.** Un sottogruppo non può avere un numero qualsiasi di elementi: solo un divisore dell'ordine del gruppo. Un gruppo con 12 elementi può avere sottogruppi con 1, 2, 3, 4, 6 o 12 elementi, mai con 5 o con 8.

> [!DIM] · Perché è vero
> I laterali sinistri di $H$ sono una partizione di $G$, e sono in numero finito: chiamiamolo $t$. Ognuno ha $d$ elementi, come $H$. Contando gli elementi di $G$ laterale per laterale:
>
> $$n = \underbrace{d + d + \dots + d}_{t \text{ volte}} = t \cdot d$$
>
> Quindi $d$ divide $n$, e il quoziente $t$ è il numero dei laterali.

**Due usi immediati, dal libro.**

- $S_4$ ha $4! = 24$ elementi. I suoi sottogruppi possono avere solo 1, 2, 3, 4, 6, 8, 12 o 24 elementi. Un sottogruppo con 7 o con 10 elementi non esiste.
- Se l'ordine di $G$ è un **numero primo** $p$, i divisori sono solo 1 e $p$: gli unici sottogruppi sono $\{e\}$ e $G$.

> [!TRAPPOLA] Lagrange non funziona al contrario
> Il teorema dice: se c'è un sottogruppo di ordine $d$, allora $d$ divide $n$. **Non** dice che per ogni divisore $d$ di $n$ c'è un sottogruppo di ordine $d$ (libro, nota 6.16). Il controesempio più piccolo è il gruppo $A_4$ delle permutazioni pari di quattro elementi: ha 12 elementi, 6 divide 12, ma un sottogruppo con 6 elementi non c'è. L'ho controllato con un programma, provando tutti i sottoinsiemi. Dividere l'ordine è una condizione necessaria, non sufficiente.

In $(\mathbb{Z}_{12}, +)$ invece c'è un sottogruppo per ogni divisore, e uno solo:

| Ordine | Sottogruppo di $\mathbb{Z}_{12}$ |
|---|---|
| 1 | $\{\bar 0\}$ |
| 2 | $\{\bar 0, \bar 6\}$ |
| 3 | $\{\bar 0, \bar 4, \bar 8\}$ |
| 4 | $\{\bar 0, \bar 3, \bar 6, \bar 9\}$ |
| 6 | $\{\bar 0, \bar 2, \bar 4, \bar 6, \bar 8, \bar{10}\}$ |
| 12 | tutto $\mathbb{Z}_{12}$ |

**Un uso che torna all'esame: l'intersezione di due sottogruppi.** Se $H$ ha 12 elementi e $K$ ne ha 5, la loro intersezione è un sottogruppo sia di $H$ sia di $K$ (D20). Per Lagrange il suo ordine divide 12 e divide 5: può essere solo 1. Quindi $H \cap K = \{e\}$, senza calcolare niente. Funziona ogni volta che i due ordini non hanno divisori comuni.

::: prova Un gruppo $G$ ha 35 elementi. Può avere un sottogruppo con 10 elementi? Due suoi sottogruppi hanno 5 e 7 elementi: quanti elementi ha la loro intersezione?
No: 10 non divide 35. L'intersezione ha un ordine che divide sia 5 sia 7, quindi 1: contiene solo il neutro.
:::

> [!RICORDA]
> - $|H|$ divide $|G|$. Il quoziente è il numero dei laterali.
> - Serve per dire «non esiste».
> - Ordine primo: solo i due sottogruppi che ci sono sempre.
> - Non vale al contrario: $A_4$ non ha sottogruppi di ordine 6.
> - Ordini senza divisori comuni: l'intersezione è $\{e\}$.

## I simboli di questa lezione

| Simbolo | Si legge | Vuol dire | Esempio |
|---|---|---|---|
| $n\mathbb{Z}$ | «enne zeta» | i multipli di $n$ | $3\mathbb{Z} = \{\dots, -3, 0, 3, 6, \dots\}$ |
| $gH$ | «gi acca» | laterale sinistro: i prodotti $gh$ con $h$ in $H$ | $(1\,2\,3)H = \{(1\,2\,3), (1\,3)\}$ |
| $Hg$ | «acca gi» | laterale destro: i prodotti $hg$ | $H(1\,2\,3) = \{(1\,2\,3), (2\,3)\}$ |
| $g + H$ | «gi più acca» | il laterale, quando l'operazione è la somma | $1 + 3\mathbb{Z}$ |
| $\lvert G \rvert$ | «ordine di gi» | il numero di elementi del gruppo | $\lvert S_4 \rvert = 24$ |
| $d \mid n$ | «di divide enne» | $n$ è multiplo di $d$ | $4 \mid 12$ |

## Verso l'esame

La prova di **Matematica Discreta**, la parte 1 di MDAG, è scritta ed è la stessa per i canali A, B e C. Le regole del 2025/26: 10 domande a risposta multipla da 1 punto, con sbarramento a 6, e 2 problemi; 2 ore; libro, appunti e calcolatrice non programmabile ammessi. Gli appelli 2026/27 sono il 19/01/2027 e il 03/02/2027 alle 14:00 ([scheda del corso](https://github.com/DonFlammer/unito-informatica/blob/main/contesto_ai/MDAG/corso.md)).

**Che cosa serve di questa lezione**

1. **Lagrange per escludere**: «può esistere un sottogruppo di ordine…?», «quanti elementi ha l'intersezione?». È una riga in un punto di un problema, come nell'appello del 10/09/2026.
2. **L'ordine di un sottogruppo generato da una permutazione** è il suo periodo ([D12](D12_tipo_periodo_permutazioni.html)): si usa insieme a Lagrange.
3. **I sottogruppi di $\mathbb{Z}$**: sapere che sono gli $n\mathbb{Z}$, e che intersezione vuol dire minimo comune multiplo.
4. Scrivere i laterali di un sottogruppo non è un esercizio tipico dei problemi, ma serve per capire le classi resto e la dimostrazione di Lagrange.

### Una domanda vera, letta insieme

**Appello del 10/09/2026, problema 1, versione A, punto c).** In $S_8$ si considera $\sigma = (2\,4\,6\,7)(2\,3)(4\,7\,1\,8)$. Sia $\tau = (1\,2\,3\,4\,5)$ e sia $H = \langle \sigma \rangle$ il sottogruppo di $S_8$ generato da $\sigma$. Determinare il minimo intero $k > 0$ per cui $\tau^k \in H$.

**In pratica chiede:** quali potenze di $\tau$ sono anche potenze di $\sigma$. Il sottogruppo generato da $\sigma$ è l'insieme di tutte le sue potenze.

> [!ESEMPIO] · la soluzione, passo per passo
> **1. Il periodo di $\sigma$.** In cicli disgiunti, leggendo da destra: $\sigma = (1\,8\,6\,7)(2\,3\,4)$. Il tipo è $(4, 3)$ e il periodo è il minimo comune multiplo, 12. Le potenze diverse di $\sigma$ sono 12: $H$ ha ordine 12.
>
> **2. Il periodo di $\tau$.** È un ciclo di lunghezza 5: periodo 5. Le potenze di $\tau$ formano un sottogruppo $K$ di ordine 5.
>
> **3. Lagrange.** $H \cap K$ è un sottogruppo di $H$ e di $K$: il suo ordine divide 12 e divide 5. L'unico divisore comune è 1, quindi $H \cap K = \{\mathrm{id}\}$.
>
> **4. La conclusione.** Una potenza $\tau^k$ sta in $H$ solo se è l'identità, cioè quando 5 divide $k$. Il minimo $k$ positivo è **5**.
>
> È la soluzione ufficiale. Ho ricontrollato con un programma: nessuna tra $\tau$, $\tau^2$, $\tau^3$, $\tau^4$ è una potenza di $\sigma$.

> [!METODO] Usare Lagrange in un problema
> 1. Trova l'ordine dei sottogruppi in gioco. Per il sottogruppo generato da una permutazione è il periodo.
> 2. Un sottogruppo di un sottogruppo ha un ordine che divide quello del più grande.
> 3. Se un sottogruppo sta dentro due sottogruppi, il suo ordine divide tutti e due gli ordini: divide il loro massimo comun divisore.
> 4. Se il massimo comun divisore è 1, il sottogruppo è $\{e\}$.

### Errori da evitare

- Usare Lagrange al contrario: «6 divide 12, quindi c'è un sottogruppo di ordine 6».
- Dire che un laterale è un sottogruppo: lo è solo $H$ stesso.
- Confondere $3\mathbb{Z}$, che è un sottogruppo, con $3\mathbb{Z} + 1$, che è un laterale.
- In un gruppo non commutativo, scrivere $gH = Hg$ senza controllare.
- Dimenticare che il teorema di Lagrange parla di gruppi **finiti**.

## Quiz

```quiz
D: (Sul modello dell'appello del 10/09/2026, problema 1.) In un gruppo, $H$ è un sottogruppo di ordine 12 e $K$ un sottogruppo di ordine 5. Quanti elementi ha $H \cap K$?
+ 1
- 5
- 12
- 60
- non si può sapere senza conoscere il gruppo
= L'ordine dell'intersezione divide sia 12 sia 5, quindi è 1: c'è solo il neutro. La più insidiosa è «non si può sapere senza conoscere il gruppo»: Lagrange basta, proprio perché 12 e 5 non hanno divisori comuni.

D: Un gruppo ha 20 elementi. Quale di questi **non** può essere l'ordine di un suo sottogruppo?
+ 8
- 4
- 5
- 10
- 20
= 8 non divide 20. La più insidiosa è 20: tutto il gruppo è un sottogruppo di sé stesso, quindi 20 è possibile.

D: Qual è il più piccolo sottogruppo di $(\mathbb{Z}, +)$ che contiene 8 e 12?
+ $4\mathbb{Z}$
- $2\mathbb{Z}$
- $24\mathbb{Z}$
- $8\mathbb{Z}$
- $20\mathbb{Z}$
= Contiene $12 - 8 = 4$, e $4\mathbb{Z}$ contiene 8 e 12: sono i multipli del massimo comun divisore. La più insidiosa è $24\mathbb{Z}$: i multipli del minimo comune multiplo sono l'intersezione $8\mathbb{Z} \cap 12\mathbb{Z}$, che non contiene né 8 né 12.

D: In $(\mathbb{Z}, +)$, quale di questi insiemi è lo stesso laterale di $5\mathbb{Z} + 2$?
+ $5\mathbb{Z} + 17$
- $5\mathbb{Z} + 5$
- $5\mathbb{Z} - 2$
- $5\mathbb{Z} + 10$
- $2\mathbb{Z} + 5$
= $17 - 2 = 15$ è multiplo di 5, quindi 17 e 2 danno lo stesso laterale. La più insidiosa è $5\mathbb{Z} - 2$: $-2$ e $2$ differiscono di 4, che non è multiplo di 5; $-2$ sta nel laterale di 3.

D: Quanti laterali sinistri ha un sottogruppo di ordine 4 in un gruppo di ordine 24?
N: 6
= I laterali hanno tutti 4 elementi e coprono il gruppo senza sovrapporsi: $24 / 4$.

D: Nel gruppo $S_3$, con $H = \{\mathrm{id}, (1\,2)\}$ e le composizioni lette da destra a sinistra, qual è il laterale sinistro $(1\,2\,3)H$?
+ $\{(1\,2\,3), (1\,3)\}$
- $\{(1\,2\,3), (2\,3)\}$
- $\{(1\,2\,3), (1\,2)\}$
- $\{(1\,2\,3), (1\,3\,2)\}$
- $\{\mathrm{id}, (1\,2)\}$
= $(1\,2\,3)(1\,2)$: prima $(1\,2)$, poi $(1\,2\,3)$; 1 va in 2 e poi in 3, 3 va in 1, 2 resta fermo. La più insidiosa è $\{(1\,2\,3), (2\,3)\}$: è il laterale destro $H(1\,2\,3)$.

D: Quale affermazione sul teorema di Lagrange è **falsa**?
+ Se $d$ divide l'ordine di $G$, allora $G$ ha un sottogruppo di ordine $d$
- L'ordine di un sottogruppo divide l'ordine del gruppo
- Un gruppo di ordine primo ha solo due sottogruppi
- Il numero dei laterali di $H$ è $\lvert G \rvert$ diviso $\lvert H \rvert$
- $S_4$ non ha sottogruppi di ordine 10
= È il teorema letto al contrario, e non vale: $A_4$ ha 12 elementi e nessun sottogruppo di ordine 6. La più insidiosa è «Un gruppo di ordine primo ha solo due sottogruppi»: è vera, perché un primo ha solo i divisori 1 e sé stesso.

D: In $(\mathbb{Z}_{12}, +)$, quanti elementi ha il laterale $\bar 5 + H$ con $H = \{\bar 0, \bar 3, \bar 6, \bar 9\}$?
N: 4
= Ogni laterale ha tanti elementi quanti $H$. È $\{\bar 5, \bar 8, \bar{11}, \bar 2\}$.
```

## Esercizi

::: esercizio base Riscaldamento: multipli
Scrivi cinque elementi di $7\mathbb{Z}$ e di' se $-21$ e $15$ ci stanno.
::: soluzione
Per esempio $-14, -7, 0, 7, 14$. $-21 = 7 \cdot (-3)$ ci sta; 15 no, perché diviso per 7 dà resto 1.
:::

::: esercizio base Riscaldamento: divisori
Quali ordini può avere un sottogruppo di un gruppo con 18 elementi?
::: soluzione
I divisori di 18: 1, 2, 3, 6, 9, 18.
:::

::: esercizio base Riscaldamento: un laterale con la somma
In $(\mathbb{Z}_{10}, +)$ con $H = \{\bar 0, \bar 5\}$, scrivi il laterale $\bar 3 + H$.
::: soluzione
$\{\bar 3, \bar 8\}$.
:::

::: esercizio base Riscaldamento: stesso laterale?
In $(\mathbb{Z}, +)$ con $H = 6\mathbb{Z}$, i numeri 4 e 22 danno lo stesso laterale? E 4 e 9?
::: soluzione
$22 - 4 = 18$ è multiplo di 6: sì. $9 - 4 = 5$ non lo è: no.
:::

::: esercizio medio Intersezione e somma di multipli
Scrivi nella forma $n\mathbb{Z}$ l'intersezione $6\mathbb{Z} \cap 8\mathbb{Z}$ e il più piccolo sottogruppo di $\mathbb{Z}$ che contiene 6 e 8.
::: soluzione
L'intersezione è $24\mathbb{Z}$: il minimo comune multiplo di 6 e 8 è 24. Il più piccolo sottogruppo con 6 e 8 contiene $8 - 6 = 2$, e $2\mathbb{Z}$ li contiene tutti e due: è $2\mathbb{Z}$.
:::

::: esercizio medio Tutti i laterali
Nel gruppo $\mathbb{Z}_{7}^\times = \{\bar 1, \bar 2, \bar 3, \bar 4, \bar 5, \bar 6\}$ con il prodotto, $H = \{\bar 1, \bar 6\}$ è un sottogruppo. Scrivi tutti i suoi laterali.
::: soluzione
$H = \{\bar 1, \bar 6\}$. $\bar 2 H = \{\bar 2, \bar{12}\} = \{\bar 2, \bar 5\}$. $\bar 3 H = \{\bar 3, \bar{18}\} = \{\bar 3, \bar 4\}$. Sono tre laterali da due elementi: $3 \cdot 2 = 6$.
:::

::: esercizio esame Lagrange su due sottogruppi
«In $S_9$ siano $\alpha$ una permutazione di tipo $(4, 2)$ e $\beta$ un ciclo di lunghezza 7. Dimostrare che l'unica permutazione che è sia una potenza di $\alpha$ sia una potenza di $\beta$ è l'identità.»
::: soluzione
$\alpha$ ha periodo $\mathrm{mcm}(4, 2) = 4$: il sottogruppo delle sue potenze ha ordine 4. $\beta$ ha periodo 7: il sottogruppo delle sue potenze ha ordine 7. L'intersezione è un sottogruppo di tutti e due, quindi per Lagrange il suo ordine divide 4 e divide 7: è 1. Contiene solo l'identità.
:::

::: esercizio difficile Ordine primo
Un gruppo $G$ ha 7 elementi e $g$ è un suo elemento diverso dal neutro. Spiega perché le potenze di $g$ sono tutti gli elementi di $G$.
::: soluzione
Le potenze di $g$ formano un sottogruppo $H$ (è chiuso, contiene $g^0 = e$ e gli inversi). $H$ contiene almeno $e$ e $g$, quindi ha più di un elemento. Per Lagrange il suo ordine divide 7, che è primo: può essere solo 7. Quindi $H = G$. È il fatto, ripreso nella prossima lezione, che un gruppo di ordine primo è generato da un qualsiasi elemento diverso dal neutro.
:::

## Domande di ripasso

::: domanda Come sono fatti i sottogruppi di (Z, +)?
Sono gli insiemi dei multipli di un numero naturale n, e non ce ne sono altri. Il numero n è il più piccolo intero positivo del sottogruppo.
:::

::: domanda Che cos'è un laterale sinistro?
Presi un sottogruppo H e un elemento g, è l'insieme dei prodotti di g per gli elementi di H. Con la somma è l'insieme delle somme di g con gli elementi di H.
:::

::: domanda Quando due elementi danno lo stesso laterale sinistro?
Quando l'inverso del primo per il secondo sta in H. Con la somma: quando la loro differenza sta in H.
:::

::: domanda Che cosa dice il teorema di Lagrange?
In un gruppo finito, l'ordine di ogni sottogruppo divide l'ordine del gruppo.
:::

::: domanda Perché Lagrange non vale al contrario?
Perché un divisore dell'ordine può non essere l'ordine di nessun sottogruppo: il gruppo delle permutazioni pari di quattro elementi ha 12 elementi e nessun sottogruppo con 6.
:::

## Glossario

```glossario
Multipli di n | L'insieme degli interi della forma n per k: è un sottogruppo degli interi con la somma.
Laterale sinistro | L'insieme dei prodotti di un elemento fissato g per tutti gli elementi di un sottogruppo H.
Laterale destro | L'insieme dei prodotti degli elementi di H per un elemento fissato g, con g a destra.
Rappresentante | Un elemento che definisce un laterale; ogni elemento del laterale lo è.
Ordine di un gruppo | Il numero dei suoi elementi.
Teorema di Lagrange | In un gruppo finito l'ordine di un sottogruppo divide l'ordine del gruppo.
Condizione necessaria | Una condizione che deve valere, ma che da sola non garantisce la conclusione.
```

## Checklist

```checklist
- So che i sottogruppi degli interi sono i multipli di un numero, e perché.
- So calcolare l'intersezione di due sottogruppi degli interi.
- So scrivere un laterale sinistro e uno destro.
- So decidere se due elementi danno lo stesso laterale.
- So perché i laterali hanno tutti lo stesso numero di elementi e sono una partizione.
- So enunciare il teorema di Lagrange e ripeterne la dimostrazione.
- So usare Lagrange per escludere un ordine e per l'intersezione di due sottogruppi.
- So che Lagrange non vale al contrario, con il controesempio.
```

## Fonti

- A. Mori, *Lezioni di Matematica Discreta* (testo del canale B), cap. 6 «Gruppi», pp. 113–117: teorema 6.11 con la dimostrazione, definizione 6.13 e osservazioni, proposizione 6.14, teorema 6.15, esempi su $S_4$ e sugli ordini primi, nota 6.16.
- Diario delle lezioni del canale B 2025/26, lezione 21: sottogruppi di $(\mathbb{Z}, +)$, laterali, partizione, teorema di Lagrange.
- Appello di Matematica Discreta del 10/09/2026, problema 1, versione A, con la soluzione ufficiale.
- I conti degli esempi e degli esercizi, e il controesempio di $A_4$, sono ricontrollati con un programma.
