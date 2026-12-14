---
corso: MDAG
modulo: MD
lezione: D26
titolo: Gruppi ciclici
data: 2026-12-11
docenti: Andrea Mori, Ignazio Longhi e Lea Terracini
sopratitolo: Parte 1 (modA) · Matematica Discreta · Canali A, B e C · Lezione D26
descrizione: >-
  Appunti della lezione D26 di Matematica Discreta (MDAG, parte 1, canali A, B e C): gruppi ciclici e generatori,
  come si decide se un gruppo è ciclico, perché un gruppo non commutativo non lo è mai, gruppi commutativi non
  ciclici, gruppi di ordine primo, i due soli modelli (gli interi e le classi resto), prodotti di gruppi ciclici,
  con le domande dei problemi d'esame.
lede: >-
  Un gruppo è ciclico quando un solo elemento, ripetuto, li produce tutti. I gruppi ciclici sono i più facili da
  descrivere: ce ne sono di due soli tipi, gli interi e le classi resto. Nei problemi d'esame la domanda è quasi
  sempre la stessa: questo gruppo è ciclico o no, e perché.
materiale: libro
scheda:
  Libro: A. Mori, Lezioni di Matematica Discreta, cap. 6, pp. 124–127, e cap. 7, pp. 134–135 e 142
  Docenti: Andrea Mori (canale B), Ignazio Longhi e Lea Terracini (canali A e C) · A.A. 2026/27
  Tempo di studio: 1 ora e mezza
fonte: >-
  A. Mori, Lezioni di Matematica Discreta (testo del canale B), cap. 6 «Gruppi», sezione «Gruppi e sottogruppi
  ciclici», pp. 124–127 (proposizione 6.22, definizioni 6.23 e 6.24), e cap. 7 «Aritmetica modulare», pp. 134–135
  e 142 (proposizioni 7.6 e 7.7, nota 7.19); appelli di Matematica Discreta dell'08/09/2025 e del 01/07/2026,
  riepilogo degli esami del 2018
appunti_html: appunti/MDAG/D26_gruppi_ciclici.html
genera_html: true
---

## In breve

- Un gruppo è **ciclico** quando esiste un elemento, il **generatore**, le cui potenze (o i cui multipli, se l'operazione è la somma) sono **tutti** gli elementi del gruppo.
- Per un gruppo finito la domanda «è ciclico?» diventa: **c'è un elemento che ha per periodo l'ordine del gruppo?**
- Un gruppo ciclico è sempre commutativo. Quindi un gruppo **non commutativo non è mai ciclico**. Il contrario non vale: ci sono gruppi commutativi che non sono ciclici.
- Un gruppo con un numero **primo** di elementi è sempre ciclico.
- I gruppi ciclici sono di due soli tipi: quelli infiniti sono copie degli interi, quelli finiti sono copie delle classi resto $\mathbb{Z}_N$.
- Un prodotto di due gruppi di classi resto è ciclico **esattamente quando** i due moduli non hanno divisori comuni.

> [!CANALI]
> Matematica Discreta ha **lo stesso programma e la stessa prova d'esame** nei canali A, B e C: questi appunti valgono per tutti e tre. Nel canale B è la lezione di venerdì 11/12/2026, dalle 9 alle 11, con Andrea Mori.
>
> **Che cosa non so.** Gli argomenti di questa lezione non li ho: il diario dell'anno scorso finisce alla lezione 24. L'argomento l'ho scelto io. Dopo la [D25](D25_congruenze_lineari_criteri_divisibilita.html), del libro mancava in questi appunti una sola sezione: «Gruppi e sottogruppi ciclici», che negli appelli è chiesta quasi sempre. L'ho divisa in due lezioni: qui che cos'è un gruppo ciclico e come si riconosce, nella [D27](D27_generatori_sottogruppi_ciclici.html) i generatori e i sottogruppi. Se in aula si è fatto altro, aggiorno.
>
> **Dove sta nel libro.** Capitolo 6, pp. 124–127: la definizione di $\langle g \rangle$ e di periodo, già usata nella [D22](D22_fermat_eulero_omomorfismi.html), le osservazioni sui gruppi ciclici e i due casi (potenze tutte diverse, potenze che si ripetono). Capitolo 7: $\mathbb{Z}_N$ è ciclico (proposizione 7.6, p. 134), ogni gruppo ciclico di ordine $N$ è una copia di $\mathbb{Z}_N$ (proposizione 7.7, pp. 134–135), i prodotti $\mathbb{Z}_a \times \mathbb{Z}_b$ (nota 7.19, p. 142).

## Un elemento che fa tutto il gruppo

In certi gruppi basta un elemento solo per ottenere tutti gli altri. Prendo le classi resto modulo 6 con la somma, parto dalla classe di 0 e aggiungo la classe di 1 più volte: ottengo $\bar 1, \bar 2, \bar 3, \bar 4, \bar 5$, e poi di nuovo la classe di 0. Ho toccato tutti e sei gli elementi usando un elemento solo.

```grafico
titolo: Il gruppo delle classi resto modulo 6 come un orologio con sei tacche. Aggiungere la classe di 1 vuol dire fare un passo in senso orario: in sei passi si toccano tutte le tacche e si torna a zero. Per questo la classe di 1 è un generatore
x: -3.4 3.4
y: -3 3
assi: no
griglia: no
cerchio: 0 0 2 | grigio
punto: 0 2 | verde
punto: 1.73 1 | blu
punto: 1.73 -1 | blu
punto: 0 -2 | blu
punto: -1.73 -1 | blu
punto: -1.73 1 | blu
testo: 0 2.5 | verde | "0"
testo: 2.2 1.25 | blu | "1"
testo: 2.2 -1.25 | blu | "2"
testo: 0 -2.5 | blu | "3"
testo: -2.2 -1.25 | blu | "4"
testo: -2.2 1.25 | blu | "5"
arco: 0 0 1.45 0.65 1.45 | ambra
testo: 0 0 | ambra | "+1 a ogni passo"
```

Non tutti gli elementi ci riescono. Aggiungendo ogni volta la classe di 2 si ottiene $\bar 2, \bar 4, \bar 0$, e poi si ricomincia: tre elementi su sei. Con la classe di 3 solo due: $\bar 3, \bar 0$.

Nella [D22](D22_fermat_eulero_omomorfismi.html) l'insieme di tutte le potenze di un elemento si è chiamato **sottogruppo ciclico generato** da quell'elemento, scritto $\langle g \rangle$, e il numero dei suoi elementi **periodo**. Quando l'operazione è la somma, al posto delle potenze ci sono i multipli. Con queste parole: il sottogruppo generato dalla classe di 1 è tutto $\mathbb{Z}_6$, quelli generati dalle classi di 2 e di 3 ne sono solo una parte.

> [!DEF] Gruppo ciclico e generatore (libro, definizione 6.23 e p. 124)
> Un gruppo $G$ è **ciclico** se esiste un elemento $g$ di $G$ con $G = \langle g \rangle$. Un elemento così si chiama **generatore** di $G$.

**Come si legge.** «Ciclico» vuol dire: c'è almeno un elemento le cui potenze, con esponenti positivi, negativi e zero, sono tutto il gruppo. Di generatori può essercene più di uno. Basta trovarne uno per dire che il gruppo è ciclico; per dire che **non** lo è bisogna escluderli tutti.

Tre gruppi ciclici che servono sempre:

| Gruppo | Un generatore | Perché |
|---|---|---|
| $(\mathbb{Z}, +)$ | 1 | ogni intero è un multiplo di 1 |
| $(\mathbb{Z}_N, +)$ | $\bar 1$ | ogni classe $\bar r$ è $\bar 1$ sommato $r$ volte (libro, proposizione 7.6) |
| $(\mathbb{Z}_7^\times, \cdot)$ | $\bar 3$ | le potenze di $\bar 3$ sono $\bar 3, \bar 2, \bar 6, \bar 4, \bar 5, \bar 1$: tutte e sei le classi invertibili |

Anche $-1$ genera $\mathbb{Z}$: ogni intero è un multiplo di $-1$. Nessun altro intero ci riesce: tra i multipli di 2, o di 5, il numero 1 non c'è.

Per un gruppo **finito** c'è un modo comodo di dirlo. Le potenze di un elemento sono tante quante il suo periodo. Quindi riempiono il gruppo esattamente quando il periodo è uguale al numero degli elementi del gruppo.

> [!METODO] Un gruppo finito è ciclico?
> Un gruppo con $n$ elementi è ciclico esattamente quando ha **un elemento di periodo $n$**.
>
> - Per dire **sì**: trova un elemento e mostra che il suo periodo è $n$.
> - Per dire **no**: mostra che tutti gli elementi hanno periodo più piccolo di $n$.

::: prova Il gruppo $\mathbb{Z}_5^\times = \{\bar 1, \bar 2, \bar 3, \bar 4\}$ è ciclico?
Sì. Le potenze di $\bar 2$ sono $\bar 2, \bar 4, \bar 8 = \bar 3, \bar 6 = \bar 1$: quattro elementi diversi, cioè tutto il gruppo. $\bar 2$ ha periodo 4 ed è un generatore.
:::

> [!RICORDA]
> - Ciclico: le potenze (o i multipli) di un solo elemento sono tutto il gruppo.
> - $\mathbb{Z}$ e $\mathbb{Z}_N$ sono ciclici, generati da 1.
> - Gruppo finito di ordine $n$: ciclico se e solo se ha un elemento di periodo $n$.

## Un gruppo non commutativo non è mai ciclico

Due potenze dello stesso elemento commutano sempre. Il quadrato per la quinta potenza e la quinta potenza per il quadrato danno tutte e due $g^7$: gli esponenti si sommano, e la somma di interi è commutativa.

In un gruppo ciclico **tutti** gli elementi sono potenze del generatore. Quindi due elementi qualsiasi commutano: un gruppo ciclico è sempre commutativo (libro, p. 125, osservazione 1).

Letta al contrario, è il modo più veloce per escludere un gruppo: se nel gruppo ci sono due elementi che non commutano, il gruppo **non è ciclico**.

L'esempio del libro è il gruppo $S_n$ delle permutazioni, con $n$ maggiore di 2. In $S_3$ due scambi diversi, come $(1\,2)$ e $(1\,3)$, non commutano: si è visto nella [D10](D10_binomio_newton_permutazioni.html). Quindi $S_3$ non è ciclico: nessuna permutazione, ripetuta, le dà tutte e sei. Lo si vede anche dai periodi: i sei elementi di $S_3$ hanno periodo 1, 2 o 3, mai 6.

Attenzione a non confondere il gruppo con i suoi sottogruppi. Dentro $S_3$ il sottogruppo $\langle (1\,2\,3) \rangle$ è ciclico, con tre elementi. Ogni $\langle g \rangle$ è ciclico per costruzione, anche dentro un gruppo che non lo è.

::: prova Il gruppo $S_4$ è ciclico? E il suo sottogruppo $\langle (1\,2\,3\,4) \rangle$?
$S_4$ no: non è commutativo. Il sottogruppo sì: è fatto delle potenze di un solo elemento, e ha 4 elementi perché un ciclo di lunghezza 4 ha periodo 4.
:::

> [!RICORDA]
> - Ciclico implica commutativo.
> - Due elementi che non commutano: il gruppo non è ciclico.
> - Ogni sottogruppo $\langle g \rangle$ è ciclico, anche in un gruppo che non lo è.

## Commutativo non basta

Il contrario è falso: ci sono gruppi commutativi che non sono ciclici. Due esempi piccoli e uno infinito.

**Le classi invertibili modulo 8.** Il gruppo $\mathbb{Z}_8^\times$ ha quattro elementi: $\bar 1, \bar 3, \bar 5, \bar 7$. È commutativo, come ogni gruppo di classi resto. I quadrati:

| Elemento | Quadrato | Periodo |
|---|---|---|
| $\bar 1$ | $\bar 1$ | 1 |
| $\bar 3$ | $\bar 9 = \bar 1$ | 2 |
| $\bar 5$ | $\overline{25} = \bar 1$ | 2 |
| $\bar 7$ | $\overline{49} = \bar 1$ | 2 |

Nessun elemento ha periodo 4. Per il metodo di prima, $\mathbb{Z}_8^\times$ **non è ciclico**.

**Il prodotto $\mathbb{Z}_2 \times \mathbb{Z}_2$.** Ha quattro elementi, le coppie fatte con le classi di 0 e di 1, e si somma componente per componente, come nel gruppo prodotto della [D19](D19_operazioni_gruppi.html). Ogni coppia sommata a sé stessa dà la coppia nulla: periodo 1 o 2, mai 4. Non è ciclico.

**Il prodotto $\mathbb{Z} \times \mathbb{Z}$** (libro, p. 125, osservazione 3). È commutativo e infinito. Provo con la coppia $(2, 3)$. Tra i suoi multipli ci sono $(4, 6)$, $(6, 9)$ e la coppia opposta. In tutti la seconda componente è una volta e mezza la prima. La coppia $(1, 1)$ non ha questa forma, quindi non è un multiplo di $(2, 3)$.

Il ragionamento vale per qualunque coppia $(a, b)$: i suoi multipli $(na, nb)$ hanno tutti lo stesso rapporto tra le componenti, oppure una componente sempre nulla. Ma in $\mathbb{Z} \times \mathbb{Z}$ ci sono coppie con rapporti diversi. Nessuna coppia genera tutto: $\mathbb{Z} \times \mathbb{Z}$ non è ciclico.

```grafico
titolo: I multipli della coppia (2, 3) nel piano delle coppie di interi, in verde: stanno tutti su una stessa retta per l'origine. La coppia (1, 1), in ambra, è fuori dalla retta: non è un multiplo di (2, 3). Con un'altra coppia cambia la retta, ma resta una retta sola
x: -5 5
y: -7 7
proporzioni: libere
segmento: -4.4 -6.6 4.4 6.6 | grigio | tratteggio
punto: 0 0 | verde
punto: 2 3 | verde | $(2, 3)$ | e
punto: 4 6 | verde | $(4, 6)$ | o
punto: -2 -3 | verde | $(-2, -3)$ | e
punto: -4 -6 | verde
punto: 1 1 | ambra | $(1, 1)$ | e
```

::: prova Il gruppo $\mathbb{Z}_{12}^\times = \{\bar 1, \bar 5, \bar 7, \overline{11}\}$ è ciclico?
No. I quadrati di 5, 7 e 11 sono 25, 49 e 121, e danno tutti resto 1 nella divisione per 12. Tutti gli elementi hanno periodo 1 o 2, e ne servirebbe uno di periodo 4.
:::

> [!RICORDA]
> - Commutativo non implica ciclico.
> - $\mathbb{Z}_8^\times$, $\mathbb{Z}_2 \times \mathbb{Z}_2$ e $\mathbb{Z} \times \mathbb{Z}$ sono commutativi e non ciclici.
> - Per il «no» in un gruppo finito: nessun elemento ha per periodo l'ordine del gruppo.

## I gruppi di ordine primo

C'è un caso in cui non serve nessun conto. Prendo un gruppo $G$ con 7 elementi e un suo elemento $g$ diverso dal neutro.

1. Il periodo di $g$ è l'ordine del sottogruppo $\langle g \rangle$.
2. Per il teorema di Lagrange della [D21](D21_laterali_lagrange.html), l'ordine di un sottogruppo divide l'ordine del gruppo: il periodo di $g$ divide 7.
3. I divisori di 7 sono 1 e 7. Periodo 1 ce l'ha solo il neutro, e $g$ non è il neutro.
4. Quindi $g$ ha periodo 7, e le sue potenze sono tutto il gruppo.

Lo stesso vale per ogni numero primo al posto di 7.

> [!PROP] Gruppi di ordine primo (libro, p. 125, osservazione 4)
> Se l'ordine di un gruppo $G$ è un numero primo, allora $G$ è ciclico, e **ogni** suo elemento diverso dal neutro è un generatore. In particolare $G$ è commutativo.

**Come si legge.** Un gruppo con 2, 3, 5, 7, 11… elementi non può essere fatto in modo strano: è per forza ciclico, senza bisogno di conoscerne l'operazione.

::: prova Un gruppo ha 13 elementi. Quanti generatori ha?
12: tutti gli elementi tranne il neutro, perché 13 è primo.
:::

> [!RICORDA]
> - Ordine primo: il gruppo è ciclico.
> - Ogni elemento diverso dal neutro lo genera.

## Due soli modelli: gli interi e le classi resto

I gruppi ciclici visti finora sembrano diversi tra loro: interi, classi resto con la somma, classi invertibili con il prodotto. In realtà sono tutti copie di due modelli.

Prendo $\mathbb{Z}_7^\times$ con il generatore $\bar 3$ e scrivo accanto a ogni esponente la potenza corrispondente:

| Esponente $k$ | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| $\bar 3^k$ | $\bar 1$ | $\bar 3$ | $\bar 2$ | $\bar 6$ | $\bar 4$ | $\bar 5$ |

L'esponente 6 ridà $\bar 1$, il 7 ridà $\bar 3$, e così via: conta solo il resto dell'esponente nella divisione per 6. La riga sopra, allora, è $\mathbb{Z}_6$. E moltiplicare due potenze vuol dire sommare gli esponenti. Nella riga sopra gli esponenti 2 e 5 hanno somma 7, che conta come 1. Nella riga sotto le potenze corrispondenti sono le classi di 2 e di 5, e il loro prodotto è la classe di 10, cioè di 3: proprio la potenza con esponente 1.

La tabella è una funzione biiettiva da $\mathbb{Z}_6$ a $\mathbb{Z}_7^\times$ che trasforma la somma in prodotto: un **isomorfismo**, nel senso della [D23](D23_omomorfismi_nucleo.html). I due gruppi sono lo stesso gruppo con i nomi degli elementi cambiati.

Il libro fa questo ragionamento per un gruppo ciclico qualsiasi, guardando la funzione che manda ogni intero $k$ nella potenza $g^k$ del generatore (pp. 125–126). I casi sono due.

- **Le potenze sono tutte diverse.** Allora a ogni intero corrisponde una potenza diversa, e il gruppo è una copia di $\mathbb{Z}$.
- **Due potenze coincidono.** Allora, come per le permutazioni della [D12](D12_tipo_periodo_permutazioni.html), c'è un primo esponente positivo $N$ che dà il neutro. Le potenze diverse sono $N$, quelle con esponente da 0 a $N - 1$, e il gruppo è una copia di $\mathbb{Z}_N$.

> [!TEOREMA] I gruppi ciclici sono copie di $\mathbb{Z}$ o di $\mathbb{Z}_N$ (libro, pp. 125–126 e proposizione 7.7)
> Sia $G = \langle g \rangle$ un gruppo ciclico.
>
> - Se $G$ è infinito, allora $G \simeq (\mathbb{Z}, +)$.
> - Se $G$ ha $N$ elementi, allora $G \simeq (\mathbb{Z}_N, +)$, con l'isomorfismo $\bar k \mapsto g^k$.

**Come si legge.** Il simbolo $\simeq$ si legge «è isomorfo a». Il teorema dice che un gruppo ciclico è determinato dal numero dei suoi elementi: due gruppi ciclici con lo stesso ordine sono lo stesso gruppo scritto in due modi.

> [!DIM]- Perché la funzione $\bar k \mapsto g^k$ è ben definita
> Una classe $\bar k$ ha tanti rappresentanti, e la funzione deve dare lo stesso risultato per tutti. Se $\bar k = \bar k'$, allora $k' = k + Nq$ per un intero $q$, e
>
> $$g^{k'} = g^{k + Nq} = g^k \cdot (g^N)^q = g^k \cdot e = g^k$$
>
> perché $g$ ha periodo $N$. Che sia un omomorfismo viene dalla regola delle potenze. È biiettiva perché le classi sono $\bar 0, \dots, \overline{N-1}$ e le potenze diverse sono $e, g, \dots, g^{N-1}$. Il controllo della buona definizione è quello della [D24](D24_omomorfismi_classi_resto_rsa.html).

Il teorema dà un secondo modo per dire «non è ciclico», utile con i gruppi infiniti. In $\mathbb{Z}$ ogni elemento diverso da 0 ha periodo infinito: i suoi multipli non tornano mai a 0. Quindi:

> [!METODO] Un gruppo infinito è ciclico?
> Un gruppo ciclico infinito è una copia di $\mathbb{Z}$: l'unico suo elemento di periodo finito è il neutro. Se un gruppo infinito ha un elemento **diverso dal neutro con periodo finito**, non è ciclico.

Esempio: $\mathbb{Z} \times \mathbb{Z}_4$. È infinito. La coppia $(0, \bar 1)$ non è il neutro, e sommata a sé stessa 4 volte dà $(0, \bar 0)$: ha periodo 4. Il gruppo non è ciclico. È la risposta ufficiale a una domanda del riepilogo degli esami del 2018.

::: prova Il gruppo $\mathbb{Z} \times \mathbb{Z}_2$ è ciclico?
No. È infinito, e $(0, \bar 1)$ è diverso dal neutro e ha periodo 2. In un gruppo ciclico infinito un elemento così non c'è.
:::

> [!RICORDA]
> - Ciclico infinito: copia di $\mathbb{Z}$. Ciclico con $N$ elementi: copia di $\mathbb{Z}_N$.
> - Due gruppi ciclici con lo stesso ordine sono isomorfi.
> - Gruppo infinito con un elemento di periodo finito, diverso dal neutro: non ciclico.

## I prodotti di gruppi ciclici

Resta il caso dei prodotti di due gruppi di classi resto, che nei problemi d'esame compare spesso. Il numero degli elementi è il prodotto dei due moduli: il gruppo è ciclico se c'è una coppia con quel periodo.

Provo in due prodotti con la coppia delle due classi di 1, che scrivo $(\bar 1, \bar 1)$.

**In $\mathbb{Z}_3 \times \mathbb{Z}_5$.** Sommando la coppia a sé stessa $n$ volte si ottiene $(\bar n, \bar n)$. Per tornare alla coppia nulla serve che $n$ sia multiplo di 3 e di 5: il primo che va bene è 15. Il periodo è 15, come l'ordine del gruppo: **è ciclico**.

**In $\mathbb{Z}_3 \times \mathbb{Z}_6$.** Ora serve $n$ multiplo di 3 e di 6, e basta 6. Il periodo di $(\bar 1, \bar 1)$ è 6, non 18. E nessun'altra coppia fa meglio: moltiplicando per 6 una coppia qualsiasi tutte e due le componenti si annullano, quindi ogni periodo è al massimo 6. **Non è ciclico.**

La differenza è nel minimo comune multiplo. Tra 3 e 5 è 15, il prodotto. Tra 3 e 6 è 6, meno del prodotto, perché 3 e 6 hanno un divisore comune.

> [!PROP] Quando $\mathbb{Z}_a \times \mathbb{Z}_b$ è ciclico (libro, nota 7.19)
> - Se $\mathrm{MCD}(a, b) = 1$, il gruppo $\mathbb{Z}_a \times \mathbb{Z}_b$ è ciclico, generato dalla coppia $([1]_a, [1]_b)$.
> - Se $\mathrm{MCD}(a, b) > 1$, il gruppo $\mathbb{Z}_a \times \mathbb{Z}_b$ non è ciclico.

**Come si legge.** Il primo punto è l'isomorfismo tra $\mathbb{Z}_{ab}$ e il prodotto, visto nella [D24](D24_omomorfismi_classi_resto_rsa.html): vale quando i due moduli non hanno divisori comuni. Il secondo punto si spiega con il minimo comune multiplo dei due moduli. Ogni coppia, sommata a sé stessa tante volte quante dice il minimo comune multiplo, dà il neutro. E quando c'è un divisore comune il minimo comune multiplo è più piccolo del prodotto: nessuna coppia ha per periodo l'ordine del gruppo.

Per i periodi nelle coppie vale una regola che conviene ricordare a parte.

> [!NOTA] Il periodo di una coppia
> In un gruppo prodotto il periodo di una coppia è il **minimo comune multiplo** dei periodi delle due componenti. La coppia torna al neutro quando ci tornano tutte e due le componenti insieme.

::: prova $\mathbb{Z}_4 \times \mathbb{Z}_9$ è ciclico? E $\mathbb{Z}_4 \times \mathbb{Z}_6$?
Il primo sì: 4 e 9 non hanno divisori comuni, e $(\bar 1, \bar 1)$ ha periodo 36. Il secondo no: il massimo comun divisore è 2, e ogni coppia sommata 12 volte dà il neutro, mentre il gruppo ha 24 elementi.
:::

> [!RICORDA]
> - $\mathbb{Z}_a \times \mathbb{Z}_b$ è ciclico esattamente quando $\mathrm{MCD}(a, b) = 1$.
> - In quel caso un generatore è $(\bar 1, \bar 1)$.
> - Periodo di una coppia: minimo comune multiplo dei periodi delle componenti.

## I simboli di questa lezione

| Simbolo | Si legge | Vuol dire | Esempio |
|---|---|---|---|
| $\langle g \rangle$ | «il sottogruppo generato da g» | tutte le potenze di $g$, o tutti i multipli se l'operazione è la somma | $\langle \bar 2 \rangle = \{\bar 0, \bar 2, \bar 4\}$ in $\mathbb{Z}_6$ |
| $G = \langle g \rangle$ | «G è generato da g» | $G$ è ciclico e $g$ è un generatore | $\mathbb{Z} = \langle 1 \rangle$ |
| $\simeq$ | «è isomorfo a» | stesso gruppo, con altri nomi per gli elementi | $\mathbb{Z}_7^\times \simeq \mathbb{Z}_6$ |
| $G \times H$ | «G per H» | gruppo prodotto: coppie, operazione componente per componente | $\mathbb{Z}_3 \times \mathbb{Z}_5$ |
| $\mathbb{Z}_N^\times$ | «zeta enne per» | classi invertibili modulo $N$, con il prodotto | $\mathbb{Z}_8^\times = \{\bar 1, \bar 3, \bar 5, \bar 7\}$ |

## Verso l'esame

Nei **problemi** la domanda «dire se è ciclico» compare in tre forme:

1. **un elenco di gruppi**, per ognuno «è ciclico? se sì, un generatore» (08/09/2025, problema 1, punto c);
2. **un sottogruppo di permutazioni** costruito nel problema: «dire se è un sottogruppo e, in caso affermativo, se è ciclico» (01/07/2026, problema 1, punto c);
3. **«verificare che $\mathbb{Z}_p^\times$ è ciclico e generato da…»**, che è il conto dei periodi della [D22](D22_fermat_eulero_omomorfismi.html) e continua nella [D27](D27_generatori_sottogruppi_ciclici.html) con la ricerca di tutti i generatori.

I **quiz** chiedono i generatori di $\mathbb{Z}_N$: sono nella D27.

### Una domanda vera, letta insieme

*Appello dell'08/09/2025, problema 1, punto c) (4 punti).* «Per ognuno dei seguenti gruppi, dire se è un gruppo ciclico e in caso affermativo determinarne un generatore: $\mathbb{Z} \times \mathbb{Z}_2$, $\mathbb{Z}_3 \times \mathbb{Z}_5$, $\mathbb{Z}_3 \times \mathbb{Z}_6$, $\mathbb{Z}_{27}^\times$.»

**In pratica chiede** quattro risposte sì/no, ognuna con il suo motivo, e un generatore per i sì.

1. $\mathbb{Z} \times \mathbb{Z}_2$: **no**. È infinito, e $(0, \bar 1)$ ha periodo 2 senza essere il neutro. Un gruppo ciclico infinito è una copia di $\mathbb{Z}$, dove un elemento così non esiste.
2. $\mathbb{Z}_3 \times \mathbb{Z}_5$: **sì**. I due ordini non hanno divisori comuni. Un generatore è $(\bar 1, \bar 1)$, che ha periodo 15.
3. $\mathbb{Z}_3 \times \mathbb{Z}_6$: **no**. Il massimo comun divisore di 3 e 6 è 3: ogni coppia sommata 6 volte dà il neutro, e il gruppo ha 18 elementi.
4. $\mathbb{Z}_{27}^\times$: **sì**. Ha $\varphi(27) = 27 - 9 = 18$ elementi. Provo $\bar 2$: il suo periodo divide 18, quindi può essere solo 1, 2, 3, 6, 9 o 18. Le potenze con quegli esponenti: $2^2 = 4$, $2^3 = 8$, $2^6 = 64$ che dà resto 10, $2^9 = 512$ che dà resto 26. Nessuna dà 1, quindi il periodo è 18 e $\bar 2$ è un generatore.

La soluzione ufficiale dà le stesse quattro risposte. Per il primo gruppo dice la stessa cosa con altre parole: il gruppo contiene un sottogruppo finito diverso da quello del solo neutro, mentre in $\mathbb{Z}$ i sottogruppi diversi da quello di 0 sono tutti infiniti.

> [!METODO] Dire se un gruppo è ciclico
> 1. **Non è commutativo?** Non è ciclico. Basta una coppia di elementi che non commutano.
> 2. **Ha un numero primo di elementi?** È ciclico, e ogni elemento diverso dal neutro lo genera.
> 3. **È un prodotto $\mathbb{Z}_a \times \mathbb{Z}_b$?** Ciclico se e solo se $\mathrm{MCD}(a, b) = 1$; generatore $(\bar 1, \bar 1)$.
> 4. **È infinito?** Se ha un elemento diverso dal neutro con periodo finito, non è ciclico.
> 5. **È finito con $n$ elementi?** Cerca un elemento di periodo $n$, provando solo gli esponenti che dividono $n$. Se tutti i periodi sono più piccoli, non è ciclico.

> [!ESAME] Appello del 01/07/2026, problema 1, punto c)
> In $S_8$, con $\sigma$ un ciclo di lunghezza 8, il testo definisce $H = \{\tau \in \langle \sigma \rangle : \tau^2(6) = 6\}$ e chiede se è un sottogruppo e se è ciclico. La soluzione ufficiale trova $H = \{(1), \sigma^4\}$ e conclude: è un sottogruppo perché $H = \langle \sigma^4 \rangle$, e per lo stesso motivo è ciclico. Un insieme scritto come $\langle \text{qualcosa} \rangle$ è sempre un sottogruppo ciclico: non c'è altro da controllare.

### Errori da evitare

- Dire «è commutativo, quindi è ciclico»: $\mathbb{Z}_2 \times \mathbb{Z}_2$ e $\mathbb{Z}_8^\times$ sono commutativi e non ciclici.
- Dire «non è ciclico» perché **un** elemento provato non genera: bisogna escluderli tutti, o usare un motivo generale.
- Pensare che $\mathbb{Z}_N^\times$ sia sempre ciclico come $\mathbb{Z}_N$: per $N$ uguale a 8, 12, 15 o 16 non lo è.
- Nei prodotti, confrontare gli ordini invece del massimo comun divisore: $\mathbb{Z}_4 \times \mathbb{Z}_6$ non è ciclico anche se 4 non divide 6.
- Dimenticare il generatore quando la risposta è sì.

## Quiz

Negli appelli le domande a scelta su questi argomenti riguardano i generatori, e sono nella D27. Le domande qui sotto sono mie, costruite sui gruppi dei problemi d'esame citati; le prime quattro riprendono i quattro gruppi dell'appello dell'08/09/2025.

```quiz
D: Appello dell'08/09/2025, problema 1 c). Il gruppo $\mathbb{Z} \times \mathbb{Z}_2$ è ciclico?
+ No: è infinito e ha un elemento di periodo 2 diverso dal neutro
- Sì, generato da $(1, \bar 1)$
- Sì, perché è il prodotto di due gruppi ciclici
- No, perché non è commutativo
- Sì, generato da $(1, \bar 0)$
= Un gruppo ciclico infinito è una copia di $\mathbb{Z}$, dove solo il neutro ha periodo finito; qui $(0, \bar 1)$ ha periodo 2. La più insidiosa è «generato da $(1, \bar 1)$»: i suoi multipli sono $(n, \bar n)$, e la coppia $(0, \bar 1)$ non è tra loro, perché con $n = 0$ la seconda componente è $\bar 0$. Il prodotto di due gruppi ciclici non è sempre ciclico. Il gruppo è commutativo. I multipli di $(1, \bar 0)$ hanno sempre $\bar 0$ al secondo posto.

D: Appello dell'08/09/2025, problema 1 c). Il gruppo $\mathbb{Z}_3 \times \mathbb{Z}_5$ è ciclico?
+ Sì: 3 e 5 non hanno divisori comuni, e $(\bar 1, \bar 1)$ ha periodo 15
- No, perché ha 15 elementi e 15 non è primo
- Sì, ma solo perché 3 e 5 sono primi
- No: $(\bar 1, \bar 1)$ ha periodo 5
- Sì, generato da $(\bar 1, \bar 0)$
= Conta che il massimo comun divisore di 3 e 5 sia 1: il periodo di $(\bar 1, \bar 1)$ è il minimo comune multiplo, 15. La più insidiosa è «solo perché 3 e 5 sono primi»: $\mathbb{Z}_3 \times \mathbb{Z}_3$ è un prodotto di ordini primi e non è ciclico, mentre $\mathbb{Z}_4 \times \mathbb{Z}_9$ lo è senza ordini primi. Un ordine non primo non esclude niente. $(\bar 1, \bar 0)$ ha periodo 3.

D: Appello dell'08/09/2025, problema 1 c). Il gruppo $\mathbb{Z}_3 \times \mathbb{Z}_6$ è ciclico?
+ No: ogni coppia sommata 6 volte dà il neutro, e il gruppo ha 18 elementi
- Sì, generato da $(\bar 1, \bar 1)$
- Sì, perché $\mathbb{Z}_3$ e $\mathbb{Z}_6$ sono ciclici
- No, perché 18 non è primo
- Sì, generato da $(\bar 1, \bar 5)$
= Il massimo comun divisore di 3 e 6 è 3, quindi il minimo comune multiplo è 6, meno di 18: nessuna coppia ha periodo 18. $(\bar 1, \bar 1)$ e $(\bar 1, \bar 5)$ hanno periodo 6. Che i due fattori siano ciclici non basta. «18 non è primo» non è un motivo: $\mathbb{Z}_{18}$ è ciclico.

D: Appello dell'08/09/2025, problema 1 c). Il gruppo $\mathbb{Z}_{27}^\times$ ha 18 elementi. Per mostrare che $\bar 2$ lo genera, quali potenze di 2 basta controllare che non diano resto 1?
+ Quelle con esponente 2, 3, 6 e 9
- Tutte, dall'esponente 1 al 17
- Solo quella con esponente 9
- Quelle con esponente 2, 4, 8 e 16
- Solo quella con esponente 18
= Il periodo divide 18, quindi può essere 1, 2, 3, 6, 9 o 18: esclusi i divisori più piccoli di 18, resta 18. Controllarle tutte funziona ma non serve. Solo l'esponente 9 non esclude il periodo 6. Gli esponenti 4, 8 e 16 non dividono 18. La potenza con esponente 18 dà 1 per qualunque elemento del gruppo.

D: Quale di questi gruppi NON è ciclico?
+ $\mathbb{Z}_8^\times$
- $\mathbb{Z}_7^\times$
- $\mathbb{Z}_8$
- $\mathbb{Z}_5^\times$
- $\mathbb{Z}_2 \times \mathbb{Z}_3$
= In $\mathbb{Z}_8^\times$ i quadrati di 3, 5 e 7 danno tutti resto 1 nella divisione per 8: nessun elemento ha periodo 4. $\mathbb{Z}_7^\times$ è generato dalla classe di 3, $\mathbb{Z}_5^\times$ da quella di 2, $\mathbb{Z}_8$ dalla classe di 1, e $\mathbb{Z}_2 \times \mathbb{Z}_3$ è ciclico perché 2 e 3 non hanno divisori comuni.

D: Un gruppo $G$ ha 11 elementi. Che cosa si può dire?
+ È ciclico, e ogni elemento diverso dal neutro lo genera
- È ciclico, con un solo generatore
- Può essere non commutativo
- È ciclico solo se è $\mathbb{Z}_{11}$
- Non si può dire niente senza conoscere l'operazione
= 11 è primo: per Lagrange ogni elemento diverso dal neutro ha periodo 11. I generatori sono quindi 10, non uno. Un gruppo ciclico è commutativo. Ogni gruppo con 11 elementi è una copia di $\mathbb{Z}_{11}$, comunque sia scritto.

D: Perché il gruppo $S_3$ non è ciclico?
+ Perché non è commutativo
- Perché ha 6 elementi e 6 non è primo
- Perché contiene elementi di periodo 2
- Perché non ha sottogruppi ciclici
- Perché le permutazioni non sono numeri
= Un gruppo ciclico è commutativo, e in $S_3$ due scambi diversi non commutano. $\mathbb{Z}_6$ ha 6 elementi, ha un elemento di periodo 2, ed è ciclico: quei due motivi non escludono niente. Di sottogruppi ciclici $S_3$ ne ha, uno per ogni suo elemento.

D: Riepilogo degli esami del 2018. Il gruppo $\mathbb{Z} \times \mathbb{Z}_4$ è ciclico?
+ No: $(0, \bar 1)$ ha periodo 4, e in un gruppo ciclico infinito solo il neutro ha periodo finito
- Sì, generato da $(1, \bar 1)$
- No, perché 4 non è primo
- Sì, perché $\mathbb{Z}$ e $\mathbb{Z}_4$ sono ciclici
- No, perché non è commutativo
= È la soluzione ufficiale. I multipli di $(1, \bar 1)$ sono $(n, \bar n)$: per avere 0 al primo posto serve $n = 0$, quindi $(0, \bar 1)$ non si ottiene. Che 4 non sia primo non c'entra: anche $\mathbb{Z} \times \mathbb{Z}_2$ non è ciclico. Il gruppo è commutativo.

D: Qual è il periodo della coppia $(\bar 2, \bar 3)$ nel gruppo $\mathbb{Z}_4 \times \mathbb{Z}_6$?
+ 2
- 6
- 12
- 4
- 24
= $\bar 2$ ha periodo 2 in $\mathbb{Z}_4$ e $\bar 3$ ha periodo 2 in $\mathbb{Z}_6$: il minimo comune multiplo è 2. Infatti la coppia sommata a sé stessa dà $(\bar 4, \bar 6)$, che è il neutro. 12 è il periodo più grande possibile nel gruppo, 24 è il numero degli elementi.

D: $G$ è un gruppo ciclico con 6 elementi. A quale gruppo è isomorfo?
+ A $\mathbb{Z}_6$, e quindi anche a $\mathbb{Z}_7^\times$
- A $S_3$
- A $\mathbb{Z}_2 \times \mathbb{Z}_2 \times \mathbb{Z}_2$
- A $\mathbb{Z}_6^\times$
- Dipende dall'operazione di $G$
= Ogni gruppo ciclico con 6 elementi è una copia di $\mathbb{Z}_6$; $\mathbb{Z}_7^\times$ è ciclico con 6 elementi, quindi è un'altra copia. $S_3$ ha 6 elementi ma non è commutativo. Il prodotto di tre copie di $\mathbb{Z}_2$ ha 8 elementi. $\mathbb{Z}_6^\times$ ne ha 2.
```

## Esercizi

::: esercizio base Riscaldamento: le potenze
Nel gruppo $\mathbb{Z}_9^\times = \{\bar 1, \bar 2, \bar 4, \bar 5, \bar 7, \bar 8\}$ scrivi le potenze di $\bar 2$ e di $\bar 4$. Quale dei due è un generatore?
::: soluzione
Potenze di $\bar 2$: $\bar 2, \bar 4, \bar 8, \overline{16} = \bar 7, \overline{14} = \bar 5, \overline{10} = \bar 1$. Sono sei: $\bar 2$ è un generatore. Potenze di $\bar 4$: $\bar 4, \overline{16} = \bar 7, \overline{28} = \bar 1$. Sono tre: $\bar 4$ non lo è.
:::

::: esercizio base Riscaldamento: sì o no
Di' se sono ciclici, con il motivo: $\mathbb{Z}_{10}$; un gruppo con 5 elementi; $S_5$; $\mathbb{Z}_2 \times \mathbb{Z}_4$.
::: soluzione
$\mathbb{Z}_{10}$ sì, generato da $\bar 1$. Il gruppo con 5 elementi sì, perché 5 è primo. $S_5$ no, perché non è commutativo. $\mathbb{Z}_2 \times \mathbb{Z}_4$ no: il massimo comun divisore è 2, e ogni coppia sommata 4 volte dà il neutro, mentre gli elementi sono 8.
:::

::: esercizio medio Classi invertibili
Di' se $\mathbb{Z}_{10}^\times$ e $\mathbb{Z}_{15}^\times$ sono ciclici.
::: soluzione
$\mathbb{Z}_{10}^\times = \{\bar 1, \bar 3, \bar 7, \bar 9\}$: le potenze di $\bar 3$ sono $\bar 3, \bar 9, \bar 7, \bar 1$. Periodo 4: è ciclico.

$\mathbb{Z}_{15}^\times$ ha $\varphi(15) = 8$ elementi: $\bar 1, \bar 2, \bar 4, \bar 7, \bar 8, \overline{11}, \overline{13}, \overline{14}$. Le quarte potenze: $2^4 = 16$, $4^2 = 16$, $7^2 = 49$ e $49^2 = 2401$, $8^2 = 64$ e $64^2 = 4096$, $11^2 = 121$, $13^2 = 169$ e $169^2 = 28561$, $14^2 = 196$. Tutti questi numeri danno resto 1 nella divisione per 15, o lo dà già il quadrato. Ogni elemento ha periodo 1, 2 o 4, mai 8: non è ciclico.
:::

::: esercizio medio Un isomorfismo scritto per esteso
Scrivi la tabella dell'isomorfismo $\bar k \mapsto \bar 2^k$ da $\mathbb{Z}_4$ a $\mathbb{Z}_5^\times$. Controlla su un esempio che la somma diventa prodotto.
::: soluzione
| $\bar k$ in $\mathbb{Z}_4$ | $\bar 0$ | $\bar 1$ | $\bar 2$ | $\bar 3$ |
|---|---|---|---|---|
| $\bar 2^k$ in $\mathbb{Z}_5^\times$ | $\bar 1$ | $\bar 2$ | $\bar 4$ | $\bar 3$ |

Esempio: $\bar 2 + \bar 3 = \bar 1$ in $\mathbb{Z}_4$. Le immagini sono $\bar 4$ e $\bar 3$, con prodotto $\overline{12} = \bar 2$, che è l'immagine di $\bar 1$.
:::

::: esercizio esame Quattro gruppi
Sul modello dell'appello dell'08/09/2025: per ognuno dei gruppi $\mathbb{Z} \times \mathbb{Z}_3$, $\mathbb{Z}_4 \times \mathbb{Z}_5$, $\mathbb{Z}_6 \times \mathbb{Z}_4$, $\mathbb{Z}_{11}^\times$, di' se è ciclico e in caso affermativo dai un generatore.
::: soluzione
- $\mathbb{Z} \times \mathbb{Z}_3$: no. È infinito e $(0, \bar 1)$ ha periodo 3.
- $\mathbb{Z}_4 \times \mathbb{Z}_5$: sì, perché 4 e 5 non hanno divisori comuni. Generatore $(\bar 1, \bar 1)$, di periodo 20.
- $\mathbb{Z}_6 \times \mathbb{Z}_4$: no. Il massimo comun divisore è 2; ogni coppia sommata 12 volte dà il neutro, e gli elementi sono 24.
- $\mathbb{Z}_{11}^\times$: sì. Ha 10 elementi, e il periodo di $\bar 2$ divide 10. $2^2 = 4$ e $2^5 = 32$, che dà resto 10: nessuno dei due è 1, quindi il periodo è 10. Generatore $\bar 2$. È il conto dell'appello del 03/02/2026.
:::

::: esercizio difficile Un gruppo con quattro elementi
Mostra che un gruppo con 4 elementi che non è ciclico ha tutti gli elementi di periodo 1 o 2.
::: soluzione
Per Lagrange il periodo di ogni elemento divide 4: può essere 1, 2 o 4. Se un elemento avesse periodo 4, le sue potenze sarebbero 4 elementi diversi, cioè tutto il gruppo, e il gruppo sarebbe ciclico. Siccome non lo è, restano solo i periodi 1 e 2. È il caso di $\mathbb{Z}_2 \times \mathbb{Z}_2$ e di $\mathbb{Z}_8^\times$.
:::

## Domande di ripasso

::: domanda Che cosa vuol dire che un gruppo è ciclico?
Che ha un elemento, il generatore, le cui potenze sono tutti gli elementi del gruppo. Con la somma, i suoi multipli.
:::

::: domanda Come si decide se un gruppo finito è ciclico?
Si cerca un elemento che abbia per periodo l'ordine del gruppo. Se c'è, è un generatore; se tutti hanno periodo più piccolo, il gruppo non è ciclico.
:::

::: domanda Perché un gruppo non commutativo non può essere ciclico?
Perché in un gruppo ciclico tutti gli elementi sono potenze dello stesso elemento, e due potenze dello stesso elemento commutano sempre.
:::

::: domanda Un gruppo commutativo è sempre ciclico?
No. $\mathbb{Z}_2 \times \mathbb{Z}_2$, $\mathbb{Z}_8^\times$ e $\mathbb{Z} \times \mathbb{Z}$ sono commutativi e non ciclici.
:::

::: domanda Che cosa si sa di un gruppo con un numero primo di elementi?
Che è ciclico, e che ogni elemento diverso dal neutro lo genera: per Lagrange il periodo divide un numero primo, quindi è 1 oppure quel numero.
:::

::: domanda Quali sono, a meno di isomorfismo, i gruppi ciclici?
$\mathbb{Z}$, se il gruppo è infinito, e $\mathbb{Z}_N$, se ha $N$ elementi.
:::

::: domanda Quando $\mathbb{Z}_a \times \mathbb{Z}_b$ è ciclico?
Esattamente quando il massimo comun divisore di $a$ e $b$ è 1. In quel caso lo genera la coppia delle due classi di 1.
:::

## Glossario

```glossario
Gruppo ciclico | Gruppo in cui le potenze (o i multipli) di un solo elemento sono tutti gli elementi.
Generatore | Un elemento le cui potenze sono tutto il gruppo.
Sottogruppo ciclico generato da g | L'insieme di tutte le potenze di g.
Periodo | Il numero di potenze diverse di un elemento: il primo esponente positivo che dà il neutro, se c'è.
Periodo infinito | Quello di un elemento le cui potenze sono tutte diverse.
Isomorfismo | Omomorfismo biiettivo: i due gruppi sono lo stesso gruppo con altri nomi.
Gruppo prodotto | Le coppie di elementi di due gruppi, con l'operazione componente per componente.
Ordine di un gruppo | Il numero dei suoi elementi.
```

## Checklist

```checklist
- So dire che cosa sono un gruppo ciclico e un generatore.
- So decidere se un gruppo finito è ciclico cercando un elemento con il periodo giusto.
- So perché un gruppo non commutativo non è ciclico.
- So fare tre esempi di gruppi commutativi non ciclici.
- So perché un gruppo di ordine primo è ciclico.
- So che i gruppi ciclici sono copie degli interi o delle classi resto.
- So escludere che un gruppo infinito sia ciclico con un elemento di periodo finito.
- So dire quando un prodotto di due gruppi di classi resto è ciclico, e trovare il periodo di una coppia.
```

## Fonti

- A. Mori, *Lezioni di Matematica Discreta* (testo del canale B): cap. 6 «Gruppi», sezione «Gruppi e sottogruppi ciclici», pp. 124–127 (proposizione 6.22, definizioni 6.23 e 6.24, osservazioni sui gruppi ciclici, i due casi per le potenze); cap. 7 «Aritmetica modulare», pp. 134–135 (proposizioni 7.6 e 7.7) e p. 142 (nota 7.19).
- Appelli di Matematica Discreta: 08/09/2025 (problema 1, punto c, con la soluzione ufficiale), 01/07/2026 (problema 1, punto c, con la soluzione ufficiale), riepilogo degli esami del 2018 (esercizio 3, punto c), 03/02/2026 (problema 2, punto b).
- Gli esempi con $\mathbb{Z}_8^\times$, $\mathbb{Z}_{12}^\times$, $\mathbb{Z}_{15}^\times$, $\mathbb{Z}_2 \times \mathbb{Z}_2$, la tabella dell'isomorfismo tra $\mathbb{Z}_6$ e $\mathbb{Z}_7^\times$ e le domande del quiz sono miei. Periodi, generatori e potenze sono stati ricontrollati con un programma.
- L'argomento della lezione l'ho scelto io dal libro: gli argomenti svolti in aula non li ho.
