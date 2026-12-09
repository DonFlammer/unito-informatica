---
corso: MDAG
modulo: MD
lezione: D22
titolo: Conseguenze di Lagrange, Fermat, Eulero e omomorfismi
data: 2026-11-30
docenti: Andrea Mori, Ignazio Longhi e Lea Terracini
sopratitolo: Parte 1 (modA) · Matematica Discreta · Canali A, B e C · Lezione D22
descrizione: >-
  Appunti della lezione D22 di Matematica Discreta (MDAG, parte 1, canali A, B e C): potenze e periodo di un elemento
  di un gruppo, il periodo divide l'ordine, i teoremi di Eulero e di Fermat, il resto della divisione di una potenza
  con esponente enorme, e la definizione di omomorfismo di gruppi con i primi esempi.
lede: >-
  Elevando un elemento di un gruppo finito al numero di elementi del gruppo si torna sempre al neutro. Applicato
  alle classi resto invertibili, questo fatto diventa il teorema di Eulero, con cui si calcola in tre righe il resto
  di una potenza con un esponente di sei cifre. È un esercizio fisso dell'esame.
materiale: libro
scheda:
  Libro: A. Mori, Lezioni di Matematica Discreta, cap. 6, pp. 117–119 e 124–127; cap. 7, pp. 145 e 147–149
  Docenti: Andrea Mori (canale B), Ignazio Longhi e Lea Terracini (canali A e C) · A.A. 2026/27
  Tempo di studio: 2 ore
fonte: >-
  A. Mori, Lezioni di Matematica Discreta (testo del canale B), cap. 6, pp. 117–119 (definizione 6.17 ed esempi) e
  pp. 124–127 (sottogruppo generato da un elemento, definizione 6.24, proposizione 6.26); cap. 7, p. 145 (teoremi
  7.24 e 7.25) e pp. 147–149 (calcolo dei resti); diario delle lezioni del canale B 2025/26, lezione 22; prove
  scritte dei riepiloghi degli esami del 2017 e del 2018, appello del 03/02/2026
appunti_html: appunti/MDAG/D22_fermat_eulero_omomorfismi.html
genera_html: true
---

## In breve

- Le **potenze** di un elemento di un gruppo formano un sottogruppo. Il numero di potenze diverse è il **periodo** dell'elemento.
- Per Lagrange, in un gruppo finito il periodo di ogni elemento **divide** l'ordine del gruppo.
- Quindi un elemento elevato all'ordine del gruppo dà sempre il **neutro**.
- **Teorema di Eulero**: se un numero e il modulo $N$ non hanno divisori comuni, quel numero elevato a $\varphi(N)$ dà resto 1 nella divisione per il modulo.
- **Teorema di Fermat**: è il caso in cui il modulo è un primo $p$, e l'esponente è $p - 1$.
- Per il **resto di una potenza enorme** si divide l'esponente per la funzione di Eulero del modulo e si tiene solo il resto.
- Un **omomorfismo** è una funzione tra due gruppi che rispetta le operazioni: l'immagine di un prodotto è il prodotto delle immagini.

> [!CANALI]
> Matematica Discreta ha **lo stesso programma e la stessa prova d'esame** nei canali A, B e C: questi appunti valgono per tutti e tre. Nel canale B è la lezione di lunedì 30/11/2026, dalle 11 alle 13, con Andrea Mori. Gli argomenti di questa lezione non li ho: li ho ricostruiti dal diario dell'anno scorso, in cui la ventiduesima lezione era «Conseguenze del teorema di Lagrange: $g^n = e$ se $|G| = n$. Teoremi di Fermat ed Eulero. Il gruppo $A_5$ ha 60 elementi ma non possiede sottogruppi di ordine 30 (senza dimostrazione). Omomorfismi di gruppi. Esempi». Quando il docente pubblica gli argomenti, controllo e aggiorno.
>
> **Dove sta nel libro, e in che ordine.** Il libro mette prima gli omomorfismi (pp. 117–123) e poi le potenze di un elemento (pp. 124–127); Eulero e Fermat sono nel capitolo 7 (p. 145), con il calcolo dei resti (pp. 147–149). Qui seguo l'ordine del diario: prima le conseguenze di Lagrange, poi gli omomorfismi. Le proprietà degli omomorfismi e il nucleo sono nella [D23](D23_omomorfismi_nucleo.html).
>
> **Una svista del libro.** Nell'esempio delle ultime due cifre di $28^{203}$ (pp. 148–149) il risultato stampato è 48. Il resto giusto è **52**: lo dico nella sezione sui resti.

## Le potenze di un elemento

Nella [D12](D12_tipo_periodo_permutazioni.html) le potenze di una permutazione a un certo punto tornavano all'identità e poi si ripetevano: il numero di passi era il periodo. La stessa cosa succede in ogni gruppo finito.

Prendi il gruppo $\mathbb{Z}_7^\times$ delle classi resto invertibili modulo 7, con il prodotto ([D18](D18_invertibili_divisori_zero_eulero.html)): ha 6 elementi. Le potenze di $\bar 3$:

```grafico
titolo: Le potenze della classe di 3 modulo 7. Ogni freccia è una moltiplicazione per 3. Dopo sei passi si torna a 1, e da lì il giro ricomincia: il periodo di 3 è 6, e le sue potenze sono tutti gli elementi del gruppo
x: 0 10
y: 0 3.6
assi: no
griglia: no
poligono: 0.3 1.9 1.5 1.9 1.5 2.9 0.3 2.9 | verde | pieno
testo: 0.9 2.4 | verde | "1"
freccia: 1.5 2.4 1.95 2.4 | grigio
poligono: 2.0 1.9 3.2 1.9 3.2 2.9 2.0 2.9 | blu | pieno
testo: 2.6 2.4 | blu | "3"
freccia: 3.2 2.4 3.65 2.4 | grigio
poligono: 3.7 1.9 4.9 1.9 4.9 2.9 3.7 2.9 | blu | pieno
testo: 4.3 2.4 | blu | "2"
freccia: 4.9 2.4 5.35 2.4 | grigio
poligono: 5.4 1.9 6.6 1.9 6.6 2.9 5.4 2.9 | blu | pieno
testo: 6.0 2.4 | blu | "6"
freccia: 6.6 2.4 7.05 2.4 | grigio
poligono: 7.1 1.9 8.3 1.9 8.3 2.9 7.1 2.9 | blu | pieno
testo: 7.7 2.4 | blu | "4"
freccia: 8.3 2.4 8.75 2.4 | grigio
poligono: 8.8 1.9 9.9 1.9 9.9 2.9 8.8 2.9 | blu | pieno
testo: 9.35 2.4 | blu | "5"
segmento: 9.35 1.9 9.35 0.8 | ambra
segmento: 9.35 0.8 0.9 0.8 | ambra
freccia: 0.9 0.8 0.9 1.85 | ambra
testo: 5.0 0.4 | ambra | "per 3: 15 dà resto 1"
```

Le potenze della classe di 2 tornano a 1 prima: 2, 4, e poi 8, che dà resto 1. Tre passi.

> [!DEF] Sottogruppo generato da un elemento e periodo (libro, definizioni 6.23 e 6.24)
> Sia $G$ un gruppo e $g$ un suo elemento. L'insieme $\langle g \rangle = \{g^n : n \in \mathbb{Z}\}$ di tutte le potenze di $g$ è un sottogruppo di $G$: il **sottogruppo ciclico generato da $g$**. Il **periodo** di $g$ è l'ordine di $\langle g \rangle$.

**Come si legge.** $\langle g \rangle$ è la lista di tutto quello che si ottiene moltiplicando $g$ per sé stesso, compresi il neutro $g^0$ e gli inversi. Il periodo è quante cose diverse ci sono nella lista. Se la lista è finita, il periodo è anche il **più piccolo esponente positivo** $n$ per cui $g^n = e$, e le potenze diverse sono $e, g, g^2, \dots, g^{n-1}$.

Che sia un sottogruppo si vede con il criterio della [D20](D20_sottogruppi.html): $g^r \cdot (g^s)^{-1} = g^{r-s}$ è ancora una potenza di $g$ (libro, proposizione 6.22).

| Elemento di $\mathbb{Z}_7^\times$ | Potenze | Periodo |
|---|---|---|
| $\bar 1$ | $\bar 1$ | 1 |
| $\bar 2$ | $\bar 2, \bar 4, \bar 1$ | 3 |
| $\bar 3$ | $\bar 3, \bar 2, \bar 6, \bar 4, \bar 5, \bar 1$ | 6 |
| $\bar 4$ | $\bar 4, \bar 2, \bar 1$ | 3 |
| $\bar 5$ | $\bar 5, \bar 4, \bar 6, \bar 2, \bar 3, \bar 1$ | 6 |
| $\bar 6$ | $\bar 6, \bar 1$ | 2 |

Quando le potenze di un elemento sono **tutto** il gruppo, come per $\bar 3$ e $\bar 5$, il gruppo è **ciclico** e quell'elemento è un **generatore**. Con la somma al posto del prodotto le «potenze» sono i multipli: $(\mathbb{Z}, +)$ è ciclico, generato da 1, e così $(\mathbb{Z}_N, +)$, generato da $\bar 1$.

::: prova Nel gruppo $\mathbb{Z}_{10}^\times = \{\bar 1, \bar 3, \bar 7, \bar 9\}$ calcola il periodo di $\bar 3$ e quello di $\bar 9$. Il gruppo è ciclico?
$\bar 3, \bar 9, \bar{27} = \bar 7, \bar{21} = \bar 1$: periodo 4. $\bar 9, \bar{81} = \bar 1$: periodo 2. Le potenze di $\bar 3$ sono tutti e quattro gli elementi: il gruppo è ciclico, generato da $\bar 3$.
:::

> [!RICORDA]
> - $\langle g \rangle$: le potenze di $g$. È un sottogruppo.
> - Periodo: quante potenze diverse, cioè il primo esponente positivo che dà il neutro.
> - Gruppo ciclico: le potenze di un solo elemento lo riempiono tutto.

## Il periodo divide l'ordine del gruppo

Nella tabella i periodi sono 1, 2, 3 e 6: tutti divisori di 6, il numero di elementi del gruppo. È il teorema di Lagrange della [D21](D21_laterali_lagrange.html), applicato al sottogruppo delle potenze.

> [!PROP] Elevare all'ordine del gruppo (libro, proposizione 6.26)
> Sia $G$ un gruppo finito di ordine $n$ e sia $g$ un suo elemento. Allora il periodo di $g$ divide $n$, e $g^n = e$.

**Come si legge.** Qualunque elemento, moltiplicato per sé stesso tante volte quanti sono gli elementi del gruppo, dà il neutro. Non serve sapere quale sia il suo periodo.

> [!DIM] · Perché è vero
> Il periodo $d$ di $g$ è l'ordine del sottogruppo $\langle g \rangle$, quindi per Lagrange divide $n$: $n = dk$. Allora
>
> $$g^n = g^{dk} = (g^d)^k = e^k = e$$

**Tre conseguenze.**

- **Per trovare il periodo si provano solo i divisori.** In $\mathbb{Z}_{13}^\times$, che ha 12 elementi, il periodo di $\bar 2$ è uno tra 1, 2, 3, 4, 6, 12. Siccome 2 alla quarta, 16, dà resto 3 e 2 alla sesta, 64, dà resto 12, nessun divisore più piccolo di 12 funziona: il periodo è 12, e $\bar 2$ genera il gruppo. È il ragionamento della soluzione ufficiale dell'appello del 03/02/2026.
- **Un gruppo di ordine primo è ciclico.** Se $|G| = p$ è primo e $g$ non è il neutro, il periodo di $g$ divide $p$ e non è 1: è $p$. Le potenze di $g$ sono tutto $G$ (libro, p. 125).
- **Gli esponenti si riducono.** Se $g^n = e$, in una potenza di $g$ si possono togliere dall'esponente tutti i multipli di $n$: $g^{qn + r} = g^r$.

> [!NOTA] Ancora su Lagrange al contrario
> Il gruppo $A_5$ delle permutazioni pari di cinque elementi ha $5!/2 = 60$ elementi, e 30 divide 60. Eppure $A_5$ non ha sottogruppi di ordine 30. È nel diario del docente, senza dimostrazione: è un altro esempio, dopo $A_4$ nella D21, del fatto che un divisore dell'ordine non garantisce un sottogruppo.

::: prova In un gruppo con 15 elementi, quali periodi può avere un elemento? Quanto fa $g^{32}$, sapendo che $g^{15} = e$?
I divisori di 15: 1, 3, 5, 15. $32 = 15 \cdot 2 + 2$, quindi $g^{32} = g^2$.
:::

> [!RICORDA]
> - Il periodo di un elemento divide l'ordine del gruppo.
> - $g^{|G|} = e$, sempre.
> - Per cercare il periodo: solo i divisori dell'ordine.
> - Ordine primo: gruppo ciclico.

## I teoremi di Eulero e di Fermat

La proposizione di prima, letta nel gruppo delle classi resto invertibili, diventa un fatto sui numeri interi. Il gruppo $\mathbb{Z}_N^\times$ ha $\varphi(N)$ elementi, dove $\varphi$ è la funzione di Eulero della D18, e una classe $\bar a$ ci sta quando $\mathrm{MCD}(a, N) = 1$.

> [!TEOREMA] Teorema di Eulero (libro, teorema 7.24)
> Sia $a$ un intero con $\mathrm{MCD}(a, N) = 1$. Allora $a^{\varphi(N)} \equiv 1 \bmod N$.

**Come si legge.** Se $a$ e $N$ non hanno divisori comuni, la potenza di $a$ con esponente $\varphi(N)$ divisa per $N$ dà resto 1. Con il modulo 10 l'esponente è 4, e infatti 3 alla quarta fa 81, 7 alla quarta 2401, 9 alla quarta 6561: finiscono tutti con la cifra 1.

> [!DIM] · Perché è vero
> La classe $\bar a$ sta nel gruppo $\mathbb{Z}_N^\times$, che ha $\varphi(N)$ elementi. Per la proposizione 6.26, elevata all'ordine del gruppo dà il neutro: $\bar a^{\varphi(N)} = \bar 1$. Scritto con le congruenze è l'enunciato.

> [!TEOREMA] Teorema di Fermat (libro, teorema 7.25)
> Sia $p$ un numero primo e $a$ un intero che $p$ non divide. Allora $a^{p-1} \equiv 1 \bmod p$.

**Come si legge.** È Eulero con $N = p$: per un primo $\varphi(p) = p - 1$, e «$p$ non divide $a$» è lo stesso che $\mathrm{MCD}(a, p) = 1$. Con il primo 7: 2 alla sesta fa 64, cioè 63 più 1.

> [!TRAPPOLA] L'ipotesi sul massimo comun divisore
> Se $a$ e $N$ hanno un divisore comune, il teorema di Eulero non si applica, e la conclusione è falsa: nessuna potenza di 2 dà resto 1 modulo 10, perché sono tutte pari. Prima di usarlo si controlla sempre $\mathrm{MCD}(a, N) = 1$.

::: prova Quanto vale $\varphi(9)$? Controlla il teorema di Eulero per $a = 2$ e $N = 9$.
$\varphi(9) = 9 - 3 = 6$. $2^6 = 64 = 63 + 1$, e 63 è multiplo di 9: resto 1.
:::

> [!RICORDA]
> - Eulero: $\mathrm{MCD}(a, N) = 1$ dà $a^{\varphi(N)} \equiv 1 \bmod N$.
> - Fermat: $p$ primo che non divide $a$ dà $a^{p-1} \equiv 1 \bmod p$.
> - Sono $g^{|G|} = e$ nel gruppo $\mathbb{Z}_N^\times$.

## Il resto di una potenza enorme

Questo è l'uso da esame. Calcolare $5^{864735}$ è impossibile, ma il suo resto nella divisione per 42 si trova in tre righe: l'esponente si può ridurre.

> [!METODO] Resto di $a^e$ nella divisione per $N$
> 1. **Riduci la base**: sostituisci $a$ con il suo resto modulo $N$.
> 2. **Controlla** che $\mathrm{MCD}(a, N) = 1$.
> 3. **Calcola $\varphi(N)$** dalla fattorizzazione di $N$.
> 4. **Dividi l'esponente** per $\varphi(N)$: $e = \varphi(N) \cdot q + r$.
> 5. Allora $a^e \equiv a^r \bmod N$: calcola $a^r$, che ha un esponente piccolo, e riducilo.

**Esempio svolto (libro, p. 147).** Il resto di $5^{864735}$ nella divisione per 42.

1. $\mathrm{MCD}(5, 42) = 1$.
2. $42 = 2 \cdot 3 \cdot 7$, quindi $\varphi(42) = 1 \cdot 2 \cdot 6 = 12$.
3. $864735 = 12 \cdot 72061 + 3$.
4. $5^{864735} \equiv 5^3 = 125 = 2 \cdot 42 + 41$.

Il resto è **41**.

**Ultime cifre.** Chiedere le ultime due cifre di un numero è chiedere il suo resto nella divisione per 100; l'ultima cifra è il resto per 10. Per il modulo 100 la funzione di Eulero vale 40, per il modulo 10 vale 4.

**Somme di potenze.** Si trattano gli addendi uno alla volta e si sommano i resti. Dal libro: il resto di $7^{4106} + 11^{2171}$ nella divisione per 30. La funzione di Eulero di 30 vale 8. Il primo esponente diviso per 8 dà resto 2, il secondo dà resto 3. Quindi il primo addendo ha lo stesso resto di 7 al quadrato, 49, cioè 19; il secondo ha lo stesso resto di 11 al cubo, 1331, cioè 11. La somma dei due resti è 30, che dà resto **0**.

> [!APPROFONDIMENTO] Quando la base e il modulo hanno un divisore comune
> Eulero non si applica direttamente. Il libro (p. 148) spezza la base in fattori. Per $6^{755}$ modulo 62: $6 = 2 \cdot 3$. Per il fattore 3 vale Eulero, con $\varphi(62) = 30$: $3^{755} \equiv 3^5 = 243$, resto 57. Per il fattore 2 si cerca a mano una ripetizione: $2^6 = 64$ dà resto 2, quindi ogni sei fattori 2 ne valgono uno solo, e scendendo così si arriva a $2^{755} \equiv 2^5 = 32$. Il prodotto $57 \cdot 32 = 1824$ dà resto **26**.
>
> **La svista del libro.** L'esempio successivo, le ultime due cifre di $28^{203}$, parte da $4^5 \equiv 4 \cdot 3$ modulo 100, che è sbagliato: $4^5 = 1024$ dà resto 24, non 12. Il risultato stampato, 48, non è giusto. Il conto corretto: $28 = 4 \cdot 7$; $7^{203} \equiv 7^3 = 343$, resto 43; le potenze di 4 modulo 100 si ripetono ogni dieci passi a partire da $4^1$, e $4^{203} \equiv 4^3 = 64$; infine $64 \cdot 43 = 2752$, resto **52**. Controllato con un programma.

::: prova Qual è l'ultima cifra di $3^{2026}$?
Si lavora modulo 10. $\mathrm{MCD}(3, 10) = 1$ e $\varphi(10) = 4$. $2026 = 4 \cdot 506 + 2$, quindi $3^{2026} \equiv 3^2 = 9$. L'ultima cifra è 9.
:::

> [!RICORDA]
> - Riduci la base, controlla il massimo comun divisore, calcola $\varphi(N)$.
> - Dell'esponente conta solo il resto nella divisione per $\varphi(N)$.
> - Ultima cifra: modulo 10. Ultime due: modulo 100.

## Omomorfismi

Fin qui ogni gruppo è stato studiato da solo. Per confrontare due gruppi servono funzioni dall'uno all'altro, ma non funzioni qualsiasi: funzioni che vanno d'accordo con le operazioni.

L'esempio da tenere a mente è la regola delle potenze, $2^{h + k} = 2^h \cdot 2^k$. La funzione che manda $k$ in $2^k$ trasforma una **somma** di esponenti in un **prodotto** di risultati. Si può sommare prima e poi applicare la funzione, oppure applicarla e poi moltiplicare: viene lo stesso numero.

```grafico
titolo: La funzione che manda k in 2 alla k, sui numeri 3 e 4. Sopra: prima si somma, 3 più 4 fa 7, poi si applica la funzione e viene 128. Sotto: prima si applica la funzione, 8 e 16, poi si moltiplica, e viene ancora 128. È questo che vuol dire omomorfismo
x: 0 10
y: 0 4.6
assi: no
griglia: no
poligono: 0.3 1.7 2.3 1.7 2.3 2.9 0.3 2.9 | grigio | pieno
testo: 1.3 2.3 | grigio | "3 e 4"
freccia: 2.3 2.7 4.0 3.7 | blu
testo: 2.7 3.6 | blu | "somma"
poligono: 4.0 3.2 6.0 3.2 6.0 4.2 4.0 4.2 | blu | pieno
testo: 5.0 3.7 | blu | "7"
freccia: 6.0 3.7 7.7 2.7 | blu
testo: 7.4 3.6 | blu | "2 alla 7"
freccia: 2.3 1.9 4.0 0.9 | ambra
testo: 2.4 1.0 | ambra | "2 alla k"
poligono: 4.0 0.4 6.0 0.4 6.0 1.4 4.0 1.4 | ambra | pieno
testo: 5.0 0.9 | ambra | "8 e 16"
freccia: 6.0 0.9 7.7 1.9 | ambra
testo: 7.6 1.0 | ambra | "prodotto"
poligono: 7.7 1.7 9.7 1.7 9.7 2.9 7.7 2.9 | verde | pieno
testo: 8.7 2.3 | verde | "128"
```

> [!DEF] Omomorfismo (libro, definizione 6.17)
> Siano $(G, *)$ e $(H, \star)$ due gruppi. Un **omomorfismo** da $G$ ad $H$ è una funzione $\phi : G \to H$ per cui $\phi(g_1 * g_2) = \phi(g_1) \star \phi(g_2)$ per ogni $g_1$, $g_2$ in $G$.

**Come si legge.** A sinistra dell'uguale l'operazione è quella di $G$, fatta **prima** di applicare $\phi$. A destra è quella di $H$, fatta **dopo**. Le due operazioni possono essere diverse, come la somma e il prodotto dell'esempio.

**Sono omomorfismi** (libro, pp. 118–119):

| Funzione | Da … a … | Perché |
|---|---|---|
| $\phi(k) = nk$, con $n$ fissato | $(\mathbb{Z}, +) \to (\mathbb{Z}, +)$ | $n(h + k) = nh + nk$ |
| $\phi(k) = r^k$, con $r \ne 0$ fissato | $(\mathbb{Z}, +) \to (\mathbb{R}^\times, \cdot)$ | $r^{h+k} = r^h r^k$ |
| $\phi(x) = x^2$ | $(\mathbb{R}^\times, \cdot) \to (\mathbb{R}^\times, \cdot)$ | $(xy)^2 = x^2 y^2$ |
| il segno di una permutazione | $(S_n, \circ) \to (\{1, -1\}, \cdot)$ | la parità di un prodotto, [D13](D13_scambi_parita.html) |
| la funzione costante sul neutro | da qualsiasi gruppo a qualsiasi gruppo | $e = e \star e$ |

Qui $\mathbb{R}^\times$ sono i numeri reali diversi da 0, con il prodotto.

**Non sono omomorfismi:**

| Funzione | Da … a … | Dove fallisce |
|---|---|---|
| $\phi(x) = x^2$ | $(\mathbb{R}, +) \to (\mathbb{R}, +)$ | $(1 + 1)^2 = 4$, ma $1^2 + 1^2 = 2$ |
| $\phi(k) = k + 1$ | $(\mathbb{Z}, +) \to (\mathbb{Z}, +)$ | $\phi(1 + 1) = 3$, ma $\phi(1) + \phi(1) = 4$ |
| $\phi(g) = g^{-1}$ | da $S_3$ a $S_3$ | l'inverso di un prodotto scambia l'ordine dei fattori |

La stessa formula, $x^2$, è un omomorfismo con il prodotto e non lo è con la somma: conta l'operazione, non solo la formula.

> [!TRAPPOLA] Una svista di stampa nel libro
> A p. 119, tra gli esempi, la regola del logaritmo è stampata come «$\log(xy) = x + y$». È $\log(xy) = \log x + \log y$: il logaritmo è un omomorfismo dai reali positivi con il prodotto ai reali con la somma.

::: prova La funzione $\phi(k) = 3k$ da $(\mathbb{Z}, +)$ a $(\mathbb{Z}, +)$ è un omomorfismo? E $\phi(k) = k^2$?
La prima sì: $3(h + k) = 3h + 3k$. La seconda no: $\phi(1 + 1) = 4$, mentre $\phi(1) + \phi(1) = 2$.
:::

> [!RICORDA]
> - Omomorfismo: $\phi(g_1 * g_2) = \phi(g_1) \star \phi(g_2)$.
> - Operare e poi applicare, o applicare e poi operare: stesso risultato.
> - Per dire di no basta una coppia di elementi su cui fallisce.

## I simboli di questa lezione

| Simbolo | Si legge | Vuol dire | Esempio |
|---|---|---|---|
| $\langle g \rangle$ | «generato da gi» | il sottogruppo di tutte le potenze di $g$ | in $\mathbb{Z}_7^\times$, $\langle \bar 2 \rangle = \{\bar 1, \bar 2, \bar 4\}$ |
| $g^n = e$ | «gi alla enne uguale e» | la potenza $n$-esima di $g$ è il neutro | $\bar 2^3 = \bar 1$ in $\mathbb{Z}_7^\times$ |
| $\varphi(N)$ | «fi di enne» | quanti numeri tra 1 e $N$ non hanno divisori comuni con $N$ | $\varphi(10) = 4$ |
| $a \equiv b \bmod N$ | «a congruo a b modulo enne» | $a$ e $b$ hanno lo stesso resto nella divisione per $N$ | $81 \equiv 1 \bmod 10$ |
| $\phi : G \to H$ | «fi da gi ad acca» | una funzione dal gruppo $G$ al gruppo $H$ | $\phi(k) = 2^k$ |
| $\mathbb{R}^\times$ | «erre per» | i reali diversi da 0, con il prodotto | $-3 \in \mathbb{R}^\times$ |

## Verso l'esame

La prova di **Matematica Discreta**, la parte 1 di MDAG, è scritta ed è la stessa per i canali A, B e C. Le regole del 2025/26: 10 domande a risposta multipla da 1 punto, con sbarramento a 6, e 2 problemi; 2 ore; libro, appunti e calcolatrice non programmabile ammessi. Gli appelli 2026/27 sono il 19/01/2027 e il 03/02/2027 alle 14:00 ([scheda del corso](https://github.com/DonFlammer/unito-informatica/blob/main/contesto_ai/MDAG/corso.md)).

**Che cosa serve di questa lezione**

1. **Il resto di una potenza**, o le ultime cifre: è in quasi tutte le prove, nei quiz e nei problemi.
2. **«Verificare che $\mathbb{Z}_p^\times$ è ciclico e generato da…»**: si calcolano le potenze, provando solo i divisori dell'ordine. Appello del 03/02/2026.
3. **Il periodo di un elemento** di un gruppo di classi resto, e il fatto che divide l'ordine.
4. **Dimostrare che una funzione è un omomorfismo**: si scrive la definizione su due elementi generici. Le domande complete, con nucleo e immagine, sono nella D23 e nella [D24](D24_omomorfismi_classi_resto_rsa.html).

### Una domanda vera, letta insieme

**Riepilogo degli esami del 2017, esercizio 3, punto b).** Determinare le ultime due cifre decimali del numero $41803^{1003}$.

**In pratica chiede:** il resto di quella potenza nella divisione per 100.

> [!ESEMPIO] · la soluzione, passo per passo
> **1. Ridurre la base.** $41803$ diviso per 100 dà resto 3: basta calcolare $3^{1003}$ modulo 100.
>
> **2. Il massimo comun divisore.** $\mathrm{MCD}(3, 100) = 1$: Eulero si applica.
>
> **3. La funzione di Eulero.** $100 = 4 \cdot 25$, quindi $\varphi(100) = \varphi(4)\varphi(25) = 2 \cdot 20 = 40$. Allora $3^{40} \equiv 1 \bmod 100$.
>
> **4. Ridurre l'esponente.** $1003 = 40 \cdot 25 + 3$.
>
> **5. Il conto.** $3^{1003} \equiv 3^3 = 27$.
>
> Le ultime due cifre sono **27**. È la soluzione ufficiale, che chiama «teorema di Lagrange» il fatto che un elemento elevato all'ordine del gruppo dà il neutro.

> [!ESAME] Riepilogo degli esami del 2018, esercizio 3, punto b)
> «Calcolare il resto della divisione di $11^{95774}$ per 28.»
>
> $\mathrm{MCD}(11, 28) = 1$. $28 = 4 \cdot 7$, quindi $\varphi(28) = 2 \cdot 6 = 12$. $95774 = 12 \cdot 7981 + 2$. Allora $11^{95774} \equiv 11^2 = 121 = 4 \cdot 28 + 9$. Il resto è **9**. Controllato con un programma.

> [!ESAME] Appello del 03/02/2026, problema 2, versione A, punto b)
> «Verificare che il gruppo moltiplicativo $\mathbb{Z}_{11}^\times$ è ciclico e generato da $[2]_{11}$.»
>
> Il gruppo ha $\varphi(11) = 10$ elementi. Le potenze di 2 modulo 11: 2, 4, 8, 5, 10, 9, 7, 3, 6, 1. Sono dieci valori diversi prima di tornare a 1: il periodo di $[2]_{11}$ è 10, quindi le sue potenze sono tutto il gruppo. Più in fretta: il periodo divide 10, e $2^2 = 4$ e $2^5 = 32 \equiv 10$ non danno 1, quindi il periodo non è 1, 2 o 5: è 10.

### Errori da evitare

- Ridurre l'esponente modulo $N$ invece che modulo $\varphi(N)$.
- Applicare Eulero senza controllare che base e modulo non abbiano divisori comuni.
- Usare $p - 1$ come esponente quando il modulo non è primo: vale $\varphi(N)$, non $N - 1$.
- Dimenticare di ridurre la base prima di cominciare.
- Controllare che una funzione è un omomorfismo su un solo esempio numerico: per dire di sì serve il conto su elementi generici.

## Quiz

```quiz
D: (Riepilogo degli esami del 2017, esercizio 3.) Quali sono le ultime due cifre decimali di $41803^{1003}$?
+ 27
- 03
- 09
- 81
- 01
= La base si riduce a 3, $\varphi(100) = 40$ e $1003 = 40 \cdot 25 + 3$: resta $3^3 = 27$. La più insidiosa è 09: viene da $3^2$, cioè dall'aver ridotto male l'esponente.

D: (Riepilogo degli esami del 2018, esercizio 3.) Qual è il resto della divisione di $11^{95774}$ per 28?
+ 9
- 11
- 1
- 15
- 25
= $\varphi(28) = 12$ e $95774 = 12 \cdot 7981 + 2$: resta $11^2 = 121$, che dà resto 9. La più insidiosa è 1: sarebbe giusto se l'esponente fosse un multiplo di 12.

D: (Dal libro, p. 147.) Qual è il resto della divisione di $5^{864735}$ per 42?
+ 41
- 5
- 25
- 1
- 37
= $\varphi(42) = 12$ e $864735 = 12 \cdot 72061 + 3$: resta $5^3 = 125 = 84 + 41$. La più insidiosa è 1: sarebbe il resto se l'esponente fosse un multiplo di 12, ma avanza 3.

D: (Sul modello dell'appello del 03/02/2026.) Qual è il periodo di $\bar 2$ nel gruppo $\mathbb{Z}_{11}^\times$?
+ 10
- 5
- 11
- 2
- 1
= Il periodo divide 10; $2^2 = 4$ e $2^5 = 32$, che dà resto 10: né 2 né 5 funzionano, quindi è 10. La più insidiosa è 11: è il modulo, non l'ordine del gruppo, che è $\varphi(11) = 10$.

D: In un gruppo con 12 elementi, quale di questi **non** può essere il periodo di un elemento?
+ 8
- 1
- 4
- 6
- 12
= Il periodo divide l'ordine del gruppo, e 8 non divide 12. La più insidiosa è 1: è il periodo del neutro, che c'è sempre.

D: Quale ipotesi serve per dire che $a^{\varphi(N)} \equiv 1 \bmod N$?
+ $\mathrm{MCD}(a, N) = 1$
- $N$ primo
- $a$ primo
- $a < N$
- $a$ dispari
= È l'ipotesi del teorema di Eulero: la classe di $a$ deve stare nel gruppo degli invertibili. La più insidiosa è «$N$ primo»: è l'ipotesi del teorema di Fermat, che è un caso particolare; Eulero vale per ogni $N$.

D: Quale di queste funzioni è un omomorfismo da $(\mathbb{Z}, +)$ a $(\mathbb{Z}, +)$?
+ $\phi(k) = 5k$
- $\phi(k) = k + 5$
- $\phi(k) = k^2$
- $\phi(k) = 5$
- $\phi(k) = \lvert k \rvert$
= $5(h + k) = 5h + 5k$. La più insidiosa è $\phi(k) = k + 5$: è «quasi» lineare, ma $\phi(h + k)$ ha un solo $+5$ mentre $\phi(h) + \phi(k)$ ne ha due.

D: Qual è l'ultima cifra di $7^{222}$?
N: 9
= $\varphi(10) = 4$ e $222 = 4 \cdot 55 + 2$: resta $7^2 = 49$, che finisce con 9.
```

## Esercizi

::: esercizio base Riscaldamento: le potenze
Scrivi le potenze di $\bar 6$ in $\mathbb{Z}_7^\times$ e il suo periodo.
::: soluzione
$\bar 6$, $\bar{36} = \bar 1$. Periodo 2.
:::

::: esercizio base Riscaldamento: Fermat
Quanto vale il resto di $3^6$ nella divisione per 7, senza fare il conto?
::: soluzione
7 è primo e non divide 3: per Fermat $3^{6} \equiv 1$. Il resto è 1.
:::

::: esercizio base Riscaldamento: la funzione di Eulero
Calcola $\varphi(30)$ e $\varphi(100)$.
::: soluzione
$30 = 2 \cdot 3 \cdot 5$: $\varphi(30) = 1 \cdot 2 \cdot 4 = 8$. $100 = 4 \cdot 25$: $\varphi(100) = 2 \cdot 20 = 40$.
:::

::: esercizio base Riscaldamento: ridurre un esponente
Sapendo che $g^{12} = e$, a quale potenza con esponente tra 0 e 11 è uguale $g^{100}$?
::: soluzione
$100 = 12 \cdot 8 + 4$: $g^{100} = g^4$.
:::

::: esercizio medio Un resto con Fermat
Calcola il resto di $2^{50}$ nella divisione per 7.
::: soluzione
$\varphi(7) = 6$ e $50 = 6 \cdot 8 + 2$. $2^{50} \equiv 2^2 = 4$. Il resto è 4.
:::

::: esercizio medio I generatori
Nel gruppo $\mathbb{Z}_{13}^\times$ la classe di 2 ha periodo 12. Qual è il periodo di $\bar 3$? È un generatore?
::: soluzione
$3^2 = 9$, $3^3 = 27 = 26 + 1$: $\bar 3^3 = \bar 1$. Il periodo è 3, che divide 12. Non è un generatore: le sue potenze sono solo $\bar 1$, $\bar 3$, $\bar 9$.
:::

::: esercizio esame Una somma di potenze
«Calcolare il resto della divisione per 30 del numero $7^{4106} + 11^{2171}$.» (libro, p. 147)
::: soluzione
$\mathrm{MCD}(7, 30) = \mathrm{MCD}(11, 30) = 1$ e $\varphi(30) = 8$. $4106 = 8 \cdot 513 + 2$: $7^{4106} \equiv 49$, resto 19. $2171 = 8 \cdot 271 + 3$: $11^{2171} \equiv 1331$, resto 11. La somma $19 + 11 = 30$ dà resto 0: il numero è divisibile per 30.
:::

::: esercizio difficile Un omomorfismo con le classi resto
Dimostra che la funzione $\phi : (\mathbb{Z}, +) \to (\mathbb{Z}_7^\times, \cdot)$ data da $\phi(k) = \bar 3^k$ è un omomorfismo. Per quali $k$ vale $\phi(k) = \bar 1$?
::: soluzione
$\phi(h + k) = \bar 3^{h + k} = \bar 3^h \cdot \bar 3^k = \phi(h) \cdot \phi(k)$, per la regola delle potenze. $\bar 3$ ha periodo 6, quindi $\bar 3^k = \bar 1$ esattamente quando $k$ è multiplo di 6: sono gli elementi di $6\mathbb{Z}$. Nella D23 questo insieme si chiamerà nucleo.
:::

## Domande di ripasso

::: domanda Che cos'è il periodo di un elemento di un gruppo?
Il numero di potenze diverse dell'elemento, cioè l'ordine del sottogruppo che genera. Se è finito, è il più piccolo esponente positivo che dà il neutro.
:::

::: domanda Perché un elemento elevato all'ordine del gruppo dà il neutro?
Perché il suo periodo divide l'ordine del gruppo, per il teorema di Lagrange, e l'elemento elevato al periodo dà il neutro.
:::

::: domanda Che cosa dice il teorema di Eulero?
Se a e N non hanno divisori comuni, a elevato alla funzione di Eulero di N dà resto 1 nella divisione per N.
:::

::: domanda Come si calcola il resto di una potenza con esponente molto grande?
Si riduce la base modulo N, si controlla il massimo comun divisore, si divide l'esponente per la funzione di Eulero di N e si tiene il resto: la potenza con quell'esponente piccolo ha lo stesso resto.
:::

::: domanda Che cos'è un omomorfismo di gruppi?
Una funzione tra due gruppi per cui l'immagine del prodotto di due elementi è il prodotto delle loro immagini.
:::

## Glossario

```glossario
Sottogruppo generato da g | L'insieme di tutte le potenze di g: è il più piccolo sottogruppo che contiene g.
Periodo di un elemento | L'ordine del sottogruppo che genera; il più piccolo esponente positivo che dà il neutro.
Gruppo ciclico | Gruppo in cui le potenze di un solo elemento sono tutti gli elementi.
Generatore | Un elemento le cui potenze sono tutto il gruppo.
Teorema di Eulero | Se a e N non hanno divisori comuni, a elevato a fi di N è congruo a 1 modulo N.
Teorema di Fermat | Se p è primo e non divide a, a elevato a p meno 1 è congruo a 1 modulo p.
Omomorfismo | Funzione tra due gruppi che manda il prodotto di due elementi nel prodotto delle loro immagini.
```

## Checklist

```checklist
- So calcolare le potenze e il periodo di un elemento in un gruppo di classi resto.
- So perché il periodo divide l'ordine del gruppo.
- So enunciare i teoremi di Eulero e di Fermat, con le loro ipotesi.
- So calcolare il resto di una potenza con esponente enorme.
- So trovare le ultime cifre di una potenza.
- So verificare che un elemento genera un gruppo ciclico provando solo i divisori.
- So dire che cos'è un omomorfismo e controllare la definizione su una funzione.
- So mostrare con una coppia di elementi che una funzione non è un omomorfismo.
```

## Fonti

- A. Mori, *Lezioni di Matematica Discreta* (testo del canale B), cap. 6, pp. 117–119 (definizione 6.17 e gli esempi di omomorfismi) e pp. 124–127 (proposizione 6.22, definizioni 6.23 e 6.24, proposizione 6.26); cap. 7, p. 145 (teoremi 7.24 e 7.25) e pp. 147–149 (calcolo dei resti).
- Diario delle lezioni del canale B 2025/26, lezione 22.
- Riepilogo degli esami del 2017, esercizio 3; riepilogo degli esami del 2018, esercizio 3; appello di Matematica Discreta del 03/02/2026. Tutti con le soluzioni ufficiali.
- Tutti i resti e i periodi sono ricontrollati con un programma, compreso l'esempio del libro su $28^{203}$, il cui risultato stampato è sbagliato.
