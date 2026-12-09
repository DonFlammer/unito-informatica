---
corso: MDAG
modulo: MD
lezione: S10
tipo: riassunto
titolo: "Settimana 10 (MD): Lagrange, Eulero, omomorfismi e nucleo"
data: 2026-12-04
docenti: Andrea Mori, Ignazio Longhi e Lea Terracini
sopratitolo: Riassunto settimanale · Matematica Discreta · Canali A, B e C · 27/11 – 04/12/2026
descrizione: >-
  Riassunto della settimana 10 di Matematica Discreta: sottogruppi degli interi, laterali e teorema di Lagrange,
  periodo di un elemento, teoremi di Eulero e di Fermat, resto di una potenza, omomorfismi, nucleo e criterio di
  iniettività.
lede: >-
  Tre lezioni in poche pagine: un sottogruppo divide il gruppo in parti uguali, e da qui vengono il teorema di
  Lagrange e il modo di calcolare il resto di una potenza enorme; poi le funzioni che rispettano l'operazione, e
  l'insieme che dice se sono iniettive.
materiale: libro
scheda:
  Lezioni: "[D21](D21_laterali_lagrange.html) ven 27/11 · [D22](D22_fermat_eulero_omomorfismi.html) lun 30/11 · [D23](D23_omomorfismi_nucleo.html) ven 04/12"
  Libro: A. Mori, Lezioni di Matematica Discreta, cap. 6, pp. 113–127, e cap. 7, pp. 145–149
  Tempo di ripasso: 45 minuti
fonte: >-
  Gli appunti delle lezioni D21, D22 e D23 di Matematica Discreta, scritti sul libro di A. Mori; appello del
  10/09/2026, appello del 14/01/2025, quiz del 2021–25
appunti_html: appunti/MDAG/riassunto_settimana_10_MD.html
genera_html: true
---

## In breve

- I sottogruppi degli interi con la somma sono **solo** gli insiemi dei multipli di un numero.
- Un **laterale** di un sottogruppo è il sottogruppo «spostato» da un elemento. I laterali hanno tutti lo stesso numero di elementi e dividono il gruppo in parti che non si sovrappongono.
- **Teorema di Lagrange**: in un gruppo finito l'ordine di un sottogruppo divide l'ordine del gruppo. Non vale al contrario.
- Il **periodo** di un elemento è il numero delle sue potenze diverse. Divide l'ordine del gruppo, quindi un elemento elevato all'ordine del gruppo dà il neutro.
- **Eulero**: se un numero e il modulo non hanno divisori comuni, il numero elevato alla funzione di Eulero del modulo dà resto 1. **Fermat** è il caso del modulo primo.
- Per il **resto di una potenza** si divide l'esponente per la funzione di Eulero del modulo e si tiene il resto.
- Un **omomorfismo** è una funzione tra gruppi che manda un prodotto nel prodotto delle immagini. Manda il neutro nel neutro e gli inversi negli inversi.
- Il **nucleo** è l'insieme degli elementi che vanno sul neutro. L'omomorfismo è iniettivo esattamente quando nel nucleo c'è solo il neutro.

> [!NOTA] Le lezioni della settimana
> Qui ci sono tre lezioni. La D21 è di venerdì 27/11: l'ho scritta dopo aver pubblicato il riassunto della settimana 9, quindi la metto qui. Le altre due sono della settimana dal 30/11 al 04/12: la D22 di lunedì e la D23 di venerdì. Mercoledì 02/12 nel canale B l'ora era di Algebra lineare. Gli argomenti sono ricostruiti dal libro e dal diario dell'anno scorso.

## D21 · Laterali e teorema di Lagrange (ven 27/11)

**I sottogruppi degli interi.** Ogni sottogruppo degli interi con la somma è fatto dai multipli di un numero. Si scrive $n\mathbb{Z}$, e $n$ è il più piccolo positivo del sottogruppo. L'intersezione di due di questi sono i multipli del minimo comune multiplo; il più piccolo sottogruppo che ne contiene due sono i multipli del massimo comun divisore.

**Laterali.** Preso un sottogruppo $H$ e un elemento $g$, il laterale sinistro $gH$ è l'insieme dei prodotti di $g$ per gli elementi di $H$. Con la somma si scrive $g + H$.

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

Tre fatti sui laterali:

- ogni laterale ha tanti elementi quanti $H$;
- due elementi danno lo stesso laterale quando l'inverso del primo per il secondo sta in $H$; con la somma, quando la loro differenza sta in $H$;
- due laterali diversi non hanno elementi in comune, e insieme coprono il gruppo.

**Lagrange.** Contando gli elementi del gruppo laterale per laterale: l'ordine del gruppo è il numero dei laterali per l'ordine di $H$. Quindi l'ordine di $H$ divide quello del gruppo.

| Che cosa dice | Esempio |
|---|---|
| quali ordini sono impossibili | $S_4$, con 24 elementi, non ha sottogruppi di ordine 7 o 10 |
| ordine primo: solo i due sottogruppi che ci sono sempre | un gruppo con 7 elementi |
| ordini senza divisori comuni: l'intersezione è il solo neutro | sottogruppi di ordine 12 e 5 |
| **non** dice che per ogni divisore c'è un sottogruppo | $A_4$ ha 12 elementi e nessun sottogruppo di ordine 6 |

::: prova Un gruppo ha 30 elementi. Può avere un sottogruppo di ordine 12? Due suoi sottogruppi hanno ordine 6 e 5: quanti elementi ha la loro intersezione?
No: 12 non divide 30. L'ordine dell'intersezione divide 6 e 5, quindi è 1.
:::

> [!RICORDA]
> - Sottogruppi di $\mathbb{Z}$: gli $n\mathbb{Z}$.
> - I laterali sono una partizione in parti uguali.
> - $\lvert H \rvert$ divide $\lvert G \rvert$; non vale al contrario.

## D22 · Periodo, Eulero e omomorfismi (lun 30/11)

**Potenze e periodo.** Le potenze di un elemento formano un sottogruppo. Per un elemento $g$ si scrive $\langle g \rangle$, e il suo ordine è il periodo di $g$: il più piccolo esponente positivo che dà il neutro. Se le potenze di un elemento sono tutto il gruppo, il gruppo è **ciclico**.

**Conseguenze di Lagrange.** Il periodo divide l'ordine del gruppo, quindi $g^{\lvert G \rvert} = e$ per ogni elemento. Per cercare il periodo basta provare i divisori dell'ordine. Un gruppo di ordine primo è ciclico.

**Nel gruppo delle classi invertibili**, che ha $\varphi(N)$ elementi, questo diventa:

| Teorema | Ipotesi | Conclusione |
|---|---|---|
| Eulero | $\mathrm{MCD}(a, N) = 1$ | $a^{\varphi(N)} \equiv 1 \bmod N$ |
| Fermat | $p$ primo che non divide $a$ | $a^{p-1} \equiv 1 \bmod p$ |

> [!METODO] Il resto di $a^e$ nella divisione per $N$
> 1. Riduci la base modulo $N$ e controlla che non abbia divisori comuni con $N$.
> 2. Calcola $\varphi(N)$ dalla fattorizzazione.
> 3. Dividi l'esponente per $\varphi(N)$ e tieni il resto $r$.
> 4. Calcola $a^r$ e riducilo.
>
> Ultima cifra: modulo 10, con $\varphi(10) = 4$. Ultime due: modulo 100, con $\varphi(100) = 40$.

Per $5^{864735}$ modulo 42: $\varphi(42) = 12$, l'esponente diviso per 12 dà resto 3, e $5^3 = 125$ dà resto 41.

**Omomorfismi.** Una funzione $\phi$ da un gruppo a un altro è un omomorfismo quando $\phi(g_1 * g_2) = \phi(g_1) \star \phi(g_2)$: operare e poi applicare, o applicare e poi operare, dà lo stesso risultato.

| È un omomorfismo | Non lo è |
|---|---|
| $k \mapsto nk$ sugli interi con la somma | $k \mapsto k + 1$ |
| $k \mapsto r^k$, dalla somma al prodotto | $x \mapsto x^2$ sui reali con la somma |
| $x \mapsto x^2$ sui reali non nulli con il prodotto | $g \mapsto g^{-1}$ in un gruppo non commutativo |
| il segno di una permutazione | |

::: prova Qual è l'ultima cifra di $7^{2026}$?
Modulo 10, con $\varphi(10) = 4$: 2026 diviso per 4 dà resto 2, e $7^2 = 49$. L'ultima cifra è 9.
:::

> [!RICORDA]
> - Periodo: divide l'ordine del gruppo. $g^{\lvert G \rvert} = e$.
> - Eulero e Fermat: sempre controllare il massimo comun divisore.
> - Dell'esponente conta il resto modulo $\varphi(N)$.
> - Omomorfismo: l'immagine del prodotto è il prodotto delle immagini.

## D23 · Omomorfismi e nucleo (ven 04/12)

**Che cosa conserva.** Un omomorfismo manda il neutro nel neutro, l'inverso nell'inverso, la potenza nella potenza. Al contrario: se $f(e)$ non è il neutro, $f$ non è un omomorfismo. Per questo $f(n) = an + b$ con $b$ diverso da 0 non lo è.

**Sottogruppi.** L'immagine di un sottogruppo è un sottogruppo, e la controimmagine pure. In particolare l'immagine di $\phi$ è un sottogruppo del gruppo di arrivo.

**I nomi.** Monomorfismo: iniettivo. Epimorfismo: suriettivo. **Isomorfismo**: biiettivo; due gruppi isomorfi hanno la stessa struttura.

**Il nucleo.** $\ker(\phi)$ è l'insieme degli elementi del gruppo di partenza che vanno sul neutro del gruppo di arrivo. È un sottogruppo. Si calcola risolvendo $\phi(g) = e$, con il neutro giusto: 0 per la somma, 1 o l'identità per il prodotto e la composizione.

| Omomorfismo | Nucleo | Iniettivo? |
|---|---|---|
| $k \mapsto nk$, con $n \ne 0$ | $\{0\}$ | sì |
| $x \mapsto x^2$ sui reali non nulli | $\{1, -1\}$ | no |
| il segno su $S_n$ | le permutazioni pari | no, per $n > 2$ |
| $k \mapsto g^k$, con $g$ di periodo $n$ | $n\mathbb{Z}$ | no |

**Il criterio.** Un omomorfismo è iniettivo esattamente quando il nucleo contiene solo il neutro. Due elementi hanno la stessa immagine quando stanno nello stesso laterale del nucleo.

**L'omomorfismo delle potenze**, quello degli appelli: $f(k) = \sigma^k$, dagli interi a un gruppo di permutazioni. Il nucleo sono i multipli del periodo di $\sigma$; l'immagine sono le potenze di $\sigma$, tante quante il periodo.

::: prova In $S_7$ sia $\sigma = (1\,2\,3\,4)(5\,6)$ e $f(k) = \sigma^k$, dagli interi a $S_7$. Qual è il nucleo? Quanti elementi ha l'immagine?
$\sigma$ ha periodo $\mathrm{mcm}(4, 2) = 4$. Il nucleo è $4\mathbb{Z}$, l'immagine ha 4 elementi.
:::

> [!RICORDA]
> - Il neutro va nel neutro: se non succede, non è un omomorfismo.
> - Nucleo: chi va sul neutro. È un sottogruppo del gruppo di partenza.
> - Iniettivo esattamente quando il nucleo è il solo neutro.
> - $k \mapsto \sigma^k$: nucleo i multipli del periodo, immagine le potenze.

## Verso l'esame

- **Il resto di una potenza** è una domanda fissa dei quiz: quattro versioni nello stesso quiz del 2021–25, con moduli 40, 52, 44 e 36. Si risolve in tre righe con Eulero.
- **Lagrange** entra nei problemi sulle permutazioni come una riga: due sottogruppi con ordini senza divisori comuni si intersecano nel solo neutro (10/09/2026).
- **«Dimostrare che $f$ è un omomorfismo e calcolarne nucleo e immagine»** è l'ultimo punto del problema sulle permutazioni in molti appelli (14/01/2025, tutte le versioni).
- Prima di calcolare un periodo, la permutazione va scritta in cicli disgiunti, leggendo i cicli da destra a sinistra.

## Domande di ripasso

::: domanda Come sono fatti i sottogruppi degli interi con la somma?
Sono gli insiemi dei multipli di un numero naturale, e non ce ne sono altri.
:::

::: domanda Che cosa dice il teorema di Lagrange, e che cosa non dice?
L'ordine di un sottogruppo divide l'ordine del gruppo. Non dice che per ogni divisore dell'ordine ci sia un sottogruppo con quell'ordine.
:::

::: domanda Perché un elemento elevato all'ordine del gruppo dà il neutro?
Perché il suo periodo divide l'ordine del gruppo, e l'elemento elevato al periodo dà il neutro.
:::

::: domanda Come si calcola il resto di una potenza con esponente enorme?
Si controlla che base e modulo non abbiano divisori comuni, si divide l'esponente per la funzione di Eulero del modulo, e si calcola la potenza con il resto come esponente.
:::

::: domanda Come si riconosce un omomorfismo iniettivo?
Dal nucleo: è iniettivo esattamente quando il nucleo contiene solo il neutro.
:::

## Quiz d'esame

Le domande con «quiz del 2021–25» sono a risposta chiusa anche nella prova, e le risposte sono quelle del foglio. Le altre vengono dai problemi degli appelli, che sono a risposta aperta: qui sono riscritte come scelta tra cinque risposte, e ho preso versioni diverse da quelle svolte nelle lezioni. Dove non c'è la soluzione ufficiale i conti sono miei, fatti con un programma.

```quiz
D: Quiz del 2021–25, domanda 9. Il resto della divisione di $7^{34}$ per 40 è
+ 9
- 1
- 23
- 11
- 7
= $\mathrm{MCD}(7, 40) = 1$ e $\varphi(40) = \varphi(8)\varphi(5) = 16$. $34 = 16 \cdot 2 + 2$, quindi resta $7^2 = 49$, che dà resto 9. La più insidiosa è 1: sarebbe giusto con un esponente multiplo di 16.

D: Quiz del 2021–25, domanda 9, altra versione. Il resto della divisione di $5^{50}$ per 52 è
+ 25
- 15
- 5
- 23
- 31
= $\varphi(52) = \varphi(4)\varphi(13) = 24$ e $50 = 24 \cdot 2 + 2$: resta $5^2 = 25$. La più insidiosa è 5: è la base, cioè il risultato se dell'esponente restasse 1.

D: Quiz del 2021–25, domanda 9, altra versione. Il resto della divisione di $5^{63}$ per 36 è
+ 17
- 5
- 15
- 25
- 7
= $\varphi(36) = \varphi(4)\varphi(9) = 12$ e $63 = 12 \cdot 5 + 3$: resta $5^3 = 125 = 108 + 17$. La più insidiosa è 25: viene da $5^2$, cioè da un resto dell'esponente sbagliato di uno.

D: Appello del 10/09/2026, problema 1, versione B, punto c). In $S_8$ sia $\sigma = (5\,1\,3\,6)(5\,7)(1\,6\,2\,4)$, con i cicli letti da destra a sinistra, e $H = \langle \sigma \rangle$. Sia $\tau = (2\,5\,7\,1\,8)$. Qual è il minimo intero $k > 0$ per cui $\tau^k$ sta in $H$?
+ 5
- 1
- 12
- 60
- non esiste
= In cicli disgiunti $\sigma = (1\,5\,7)(2\,4\,3\,6)$, di periodo 12: $H$ ha ordine 12. Le potenze di $\tau$ sono un sottogruppo di ordine 5. Per Lagrange l'intersezione ha un ordine che divide 12 e 5, cioè 1: $\tau^k$ sta in $H$ solo se è l'identità, e il primo $k$ è 5. La più insidiosa è 60: è il minimo comune multiplo dei due periodi, ma non serve arrivare fin lì.

D: Appello del 10/09/2026, problema 1, versione C. In $S_8$ sia $\sigma = (1\,8\,4\,2)(1\,6)(8\,2\,7\,5)$, con i cicli letti da destra a sinistra. Quanti elementi ha il sottogruppo $\langle \sigma \rangle$?
+ 12
- 7
- 4
- 8
- 24
= In cicli disgiunti $\sigma = (1\,6\,8)(2\,7\,5\,4)$: tipo $(4, 3)$, periodo 12, e il sottogruppo generato ha tanti elementi quanto il periodo. La più insidiosa è 7: è la somma delle lunghezze dei cicli, non il loro minimo comune multiplo.

D: Appello del 14/01/2025, problema 1, versione B, punto c). In $S_6$ sia $\sigma = (1\,2\,5)(3\,6)$ e $f : \mathbb{Z} \to S_6$, $f(n) = \sigma^n$. Quale affermazione è giusta?
+ $f$ non è né iniettiva né suriettiva
- $f$ è iniettiva ma non suriettiva
- $f$ è suriettiva ma non iniettiva
- $f$ è un isomorfismo
- $f$ non è un omomorfismo
= Il nucleo è $6\mathbb{Z}$, che non è il solo 0: non è iniettiva. L'immagine ha 6 elementi su 720: non è suriettiva. La più insidiosa è «$f$ è iniettiva ma non suriettiva»: gli interi sono infiniti, ma interi diversi, come 0 e 6, danno la stessa potenza.

D: Sul modello di un quiz del 2021–25 («Sia $G$ un gruppo di ordine 24. Una sola delle seguenti affermazioni è vera»; nel file alcune risposte non si leggono). Quale affermazione è vera per ogni gruppo $G$ di ordine 24?
+ non esistono sottogruppi di ordine 10
- $G$ è ciclico
- esiste un elemento di periodo 24
- $G$ è commutativo
- esiste un elemento di periodo 5
= 10 non divide 24, e per Lagrange basta. La più insidiosa è «esiste un elemento di periodo 24»: vorrebbe dire che il gruppo è ciclico, e $S_4$, che ha 24 elementi, non lo è.

D: Sul modello dei problemi sulle classi resto. Qual è il periodo di $\bar 3$ nel gruppo $\mathbb{Z}_{13}^\times$?
+ 3
- 12
- 4
- 6
- 13
= $3^3 = 27 = 26 + 1$. Il periodo divide 12, e 3 è il primo divisore che funziona. La più insidiosa è 12: è l'ordine del gruppo, e $\bar 3^{12} = \bar 1$ è vero, ma il periodo è il più piccolo esponente.
```

## Fonti

- Le lezioni complete: [D21 · Sottogruppi degli interi, laterali e teorema di Lagrange](D21_laterali_lagrange.html), [D22 · Conseguenze di Lagrange, Fermat, Eulero e omomorfismi](D22_fermat_eulero_omomorfismi.html), [D23 · Proprietà degli omomorfismi e nucleo](D23_omomorfismi_nucleo.html), con le dimostrazioni, gli esempi e gli esercizi.
- A. Mori, *Lezioni di Matematica Discreta*, cap. 6, pp. 113–127, e cap. 7, pp. 145–149.
- Quiz del 2021–25 (domanda 9 nelle sue versioni, e la domanda sul gruppo di ordine 24); appello del 10/09/2026 (problema 1, versioni B e C); appello del 14/01/2025 (problema 1, versione B): testi dal Moodle del corso 2025/26. Delle versioni B e C non ho la soluzione ufficiale: i conti sono miei, fatti con un programma.
