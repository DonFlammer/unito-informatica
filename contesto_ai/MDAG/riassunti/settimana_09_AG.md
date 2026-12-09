---
corso: MDAG
modulo: AG
lezione: S9
tipo: riassunto
titolo: "Settimana 9: norme, angoli, ortogonalità e proiezioni"
data: 2026-11-26
docenti: Reto Buzano e Marco Radeschi
sopratitolo: Riassunto settimanale · Algebra lineare e Geometria · Canale B · 23/11 – 27/11/2026
descrizione: >-
  Riassunto della settimana 9 di Algebra lineare e Geometria (canale B): cambiamento di base per un prodotto scalare,
  forme quadratiche, norma, Cauchy–Schwarz, distanza e angolo, poi vettori ortogonali, complemento ortogonale,
  proiezione, basi ortogonali, Gram–Schmidt e minimi quadrati.
lede: >-
  Le due lezioni della settimana in poche pagine: con un prodotto scalare si misurano lunghezze e angoli, e con
  l'ortogonalità si spezza un vettore in un pezzo dentro un sottospazio e uno perpendicolare. È il problema 12 di
  quasi tutti gli appelli.
materiale: dispense
scheda:
  Lezioni: "[L20](L20_prodotti_scalari_2.html) mar 24/11 · [L21](L21_prodotti_scalari_3.html) gio 26/11, nel canale B"
  Dispense: Buzano e Radeschi 2026, pp. 100–110
  Tempo di ripasso: 40 minuti
fonte: >-
  Gli appunti delle lezioni L20 e L21 di Algebra lineare e Geometria, scritti sulle dispense 2026 di Buzano e
  Radeschi; appelli dell'08/02/2024, del 10/06/2024, del 07/02/2025 e del 07/09/2026
appunti_html: appunti/MDAG/riassunto_settimana_09_AG.html
genera_html: true
---

## In breve

- Cambiando base, la matrice di un prodotto scalare si moltiplica a destra per la matrice di cambiamento di base e a sinistra per la sua **trasposta**, non per l'inversa.
- Una **forma quadratica** viene da una sola matrice simmetrica: sulla diagonale i numeri dei quadrati, fuori **metà** dei numeri dei prodotti misti.
- Con un prodotto scalare definito positivo si misurano la **norma** di un vettore, che è la radice del prodotto con sé stesso, la **distanza** tra due punti e l'**angolo** tra due vettori.
- **Cauchy–Schwarz**: il prodotto scalare di due vettori non supera, in valore assoluto, il prodotto delle loro norme. È quello che garantisce che il coseno stia tra −1 e 1.
- Due vettori sono **ortogonali** se il loro prodotto scalare è zero. Il **complemento ortogonale** di un sottospazio si trova con un sistema: basta essere ortogonali ai generatori.
- La **proiezione** di un vettore su una retta è la sua ombra sulla retta. Su un sottospazio con una **base ortogonale** è la somma delle proiezioni sui vettori della base.
- **Gram–Schmidt** rende ortogonale una base: a ogni vettore si tolgono le proiezioni su quelli già sistemati.

> [!NOTA] Le lezioni della settimana
> Martedì 24/11 la L20 e giovedì 26/11 la L21, una lezione delle dispense per incontro, dal calendario del canale B. Non ho controllato in aula che il ritmo sia rimasto quello.

## L20 · Norme, distanze, angoli (mar 24/11)

La lezione comincia con due cose lasciate in sospeso dalla L19, il cambiamento di base e le forme quadratiche, e poi usa il prodotto scalare per misurare.

**Cambiamento di base.** Se $S$ è la matrice del prodotto scalare in una base e $M$ è la matrice di cambiamento di base, nella base nuova la matrice è ${}^t\!M\,S\,M$. Per le applicazioni lineari era $M^{-1}AM$: qui c'è la trasposta, perché i due vettori del prodotto vanno trasformati tutti e due allo stesso modo.

**Forme quadratiche.** $q(x) = {}^t\!x\,S\,x$ è un polinomio in cui ogni pezzo ha grado 2. Per risalire alla matrice simmetrica:

- il numero davanti a $x_i^2$ va sulla diagonale, al posto $(i, i)$;
- il numero davanti a $x_i x_j$ si **divide per due** e va nei due posti $(i, j)$ e $(j, i)$.

Per $q(x) = 2x_1^2 + 2x_1x_2 + 2x_3^2$: sulla diagonale 2, 0, 2, e al posto del prodotto misto $x_1 x_2$ va 1, da tutte e due le parti.

**Norma, distanza, angolo.** Da qui in poi il prodotto scalare è definito positivo.

| Che cosa | Formula | Con il prodotto standard |
|---|---|---|
| norma | $\|v\| = \sqrt{\langle v, v \rangle}$ | $\|(3, 4)\| = 5$ |
| distanza | $d(P, Q) = \|Q - P\|$ | da $(1, 2)$ a $(4, 6)$: 5 |
| angolo | $\cos\vartheta = \dfrac{\langle v, w \rangle}{\|v\|\,\|w\|}$ | tra $(1, 1)$ e $(1, 0)$: $\dfrac{\pi}{4}$ |

Il segno del prodotto scalare dice subito il tipo di angolo: positivo acuto, zero retto, negativo ottuso.

**Con un prodotto scalare diverso** le formule sono le stesse, ma i prodotti si calcolano con la sua matrice, o con la sua definizione. Su $\R_2[x]$ con $\langle p, q \rangle = p(0)q(0) + p(1)q(1) + p(-1)q(-1)$:

- $\langle x, x \rangle = 0 + 1 + 1 = 2$, quindi $\|x\| = \sqrt 2$;
- $\langle x, x^2 \rangle = 0 + 1 \cdot 1 + (-1) \cdot 1 = 0$, quindi $x$ e $x^2$ sono ortogonali.

**Due disuguaglianze.** Cauchy–Schwarz: $|\langle v, w \rangle| \le \|v\|\,\|w\|$, con l'uguale solo quando i due vettori sono uno multiplo dell'altro. Triangolare: $\|v + w\| \le \|v\| + \|w\|$.

::: prova Con il prodotto standard di $\R^3$, calcola la norma di $(1, 2, 2)$ e di' che angolo forma con $(2, 1, -2)$.
$\|(1, 2, 2)\| = \sqrt{1 + 4 + 4} = 3$. Il prodotto scalare con $(2, 1, -2)$ è $2 + 2 - 4 = 0$: l'angolo è retto.
:::

> [!TRAPPOLA] La radice si dimentica
> $\langle v, v \rangle$ è il **quadrato** della norma. In una domanda a risposta chiusa c'è quasi sempre, tra le risposte sbagliate, il valore senza la radice.

> [!RICORDA]
> - Base nuova: ${}^t\!M\,S\,M$.
> - Forma quadratica: i prodotti misti si dividono per due.
> - Prodotto scalare zero vuol dire angolo retto.

## L21 · Ortogonalità e proiezioni (gio 26/11)

Con gli angoli si può dire quando due vettori sono perpendicolari, e spezzare un vettore in un pezzo lungo una direzione e un pezzo perpendicolare a quella.

```grafico
titolo: La proiezione di v = (1, 3) sulla retta di w = (2, 1). L'ombra di v sulla retta è il vettore (2, 1), in verde. Quello che resta, in ambra, è (−1, 2), perpendicolare alla retta. I due pezzi, sommati, ridanno v
x: -1.6 3.4
y: -0.4 3.6
assi: si
griglia: si
segmento: -0.8 -0.4 3.4 1.7 | grigio | tratteggio
freccia: 0 0 1 3 | blu
freccia: 0 0 2 1 | verde
freccia: 2 1 1 3 | ambra
testo: 0.3 2.6 | blu | "v"
testo: 1.3 0.35 | verde | "proiezione"
testo: 2.15 2.3 | ambra | "(−1, 2)"
```

**Ortogonali.** $v \perp w$ quando $\langle v, w \rangle = 0$. Il **complemento ortogonale** $W^\perp$ raccoglie i vettori ortogonali a tutti quelli di $W$: è un sottospazio, e per trovarlo basta imporre l'ortogonalità ai generatori di $W$. In $\R^3$ con il prodotto standard, per $W = \Span((1, 1, 0), (0, 1, 1))$ il sistema $x + y = 0$, $y + z = 0$ dà $W^\perp = \Span((1, -1, 1))$. Le dimensioni si sommano: $\dim W + \dim W^\perp = \dim V$.

**Proiezione su una retta.**

$$p_w(v) = \frac{\langle v, w \rangle}{\langle w, w \rangle}\,w$$

Per $v = (1, 3)$ e $w = (2, 1)$: $\langle v, w \rangle = 5$ e $\langle w, w \rangle = 5$, quindi $p_w(v) = (2, 1)$. Il resto $v - p_w(v) = (-1, 2)$ è ortogonale a $w$.

**Base ortogonale.** Se $w_1, \dots, w_k$ sono a due a due ortogonali, la proiezione su $W = \Span(w_1, \dots, w_k)$ è la somma delle proiezioni sui singoli vettori. Con una base qualsiasi **non** vale: prima si rende ortogonale.

**Gram–Schmidt**, per due vettori $v_1$, $v_2$:

1. $w_1 = v_1$;
2. $w_2 = v_2 - \dfrac{\langle v_2, w_1 \rangle}{\langle w_1, w_1 \rangle}\,w_1$;
3. per una base **ortonormale**, si divide ogni vettore per la sua norma.

Con un terzo vettore si tolgono due proiezioni, su $w_1$ e su $w_2$.

**Il punto più vicino.** La proiezione di $v$ su $W$ è il vettore di $W$ a distanza minima da $v$. Da qui i **minimi quadrati**: quando $Ax = b$ non ha soluzioni, si risolve ${}^t\!A A\,x = {}^t\!A\,b$, e si ottiene la scelta che sbaglia meno.

::: prova Rendi ortogonale la base $v_1 = (1, 1, 0)$, $v_2 = (1, 0, 1)$ di un piano di $\R^3$.
$w_1 = v_1$. $\langle v_2, w_1 \rangle = 1$ e $\langle w_1, w_1 \rangle = 2$, quindi $w_2 = v_2 - \frac12 w_1 = \left(\frac12, -\frac12, 1\right)$. Controllo: $\frac12 - \frac12 + 0 = 0$.
:::

> [!RICORDA]
> - $W^\perp$: un sistema con i generatori di $W$.
> - Proiezione su un sottospazio: serve una base **ortogonale**.
> - Gram–Schmidt: al vettore nuovo si tolgono le proiezioni su quelli già fatti.

## Verso l'esame

- **Il problema 12** di molti appelli: base ortogonale o ortonormale di un piano, poi proiezione di un vettore sul piano. Si fa con Gram–Schmidt e la formula della proiezione, controllando alla fine che il resto sia ortogonale ai due generatori.
- **Domande a risposta chiusa**: la norma o l'angolo rispetto a un prodotto scalare dato da una matrice o da una formula; la matrice di una forma quadratica.
- Senza calcolatrice: servono i coseni degli angoli notevoli, e le radici vanno lasciate indicate.
- All'esame sono ammesse quattro facciate scritte a mano: le formule di proiezione e Gram–Schmidt ci stanno.

## Domande di ripasso

::: domanda Come cambia la matrice di un prodotto scalare quando si cambia base?
Diventa ${}^t\!M\,S\,M$, dove $M$ è la matrice di cambiamento di base: a sinistra c'è la trasposta, non l'inversa.
:::

::: domanda Come si scrive la matrice simmetrica di una forma quadratica?
Sulla diagonale i coefficienti dei quadrati; fuori dalla diagonale, in tutti e due i posti, metà del coefficiente del prodotto misto.
:::

::: domanda Come si calcola l'angolo tra due vettori?
Dal coseno: il prodotto scalare diviso per il prodotto delle due norme.
:::

::: domanda Come si trova il complemento ortogonale di un sottospazio?
Imponendo che il vettore incognito abbia prodotto scalare zero con ognuno dei generatori: è un sistema lineare omogeneo.
:::

::: domanda Perché per proiettare su un piano serve una base ortogonale?
Perché solo con vettori ortogonali la proiezione sul piano è la somma delle proiezioni sui due vettori; altrimenti le due proiezioni contano due volte la parte in comune.
:::

## Quiz d'esame

Tutte le domande con la data sono vere. Quelle «domanda N» sono a risposta chiusa anche nell'appello; quelle «problema 12» sono a risposta aperta, e qui sono riscritte come scelta tra cinque risposte. Dove il foglio d'esame non si legge per intero, le risposte sbagliate sono mie. Ho ricontrollato tutti i risultati con sympy.

```quiz
D: Appello dell'08/02/2024, domanda 7. La forma quadratica $q(x) = 2x_1^2 + 2x_1x_2 + 2x_3^2$ si può scrivere come $q_S(x)$ con matrice simmetrica $S$ uguale a:
+ $\begin{pmatrix} 2 & 1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 2 \end{pmatrix}$
- $\begin{pmatrix} 2 & 2 & 0 \\ 2 & 0 & 0 \\ 0 & 0 & 2 \end{pmatrix}$
- $\begin{pmatrix} 2 & 2 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 2 \end{pmatrix}$
- $\begin{pmatrix} 2 & 1 & 0 \\ 1 & 2 & 0 \\ 0 & 0 & 0 \end{pmatrix}$
- $\begin{pmatrix} 2 & 0 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 2 \end{pmatrix}$
= Il coefficiente 2 del prodotto misto si divide per due e va nei posti $(1,2)$ e $(2,1)$; non c'è $x_2^2$, quindi al posto $(2,2)$ va 0. La più insidiosa è quella con il 2 al posto $(1,2)$ e lo 0 al posto $(2,1)$: dà lo stesso polinomio, ma non è simmetrica.

D: Appello dell'08/02/2024, domanda 8. In $\R_2[x]$ sia dato il prodotto $\langle p(x), q(x) \rangle = p(0)q(0) + p(1)q(1) + p(-1)q(-1)$. Rispetto a questo prodotto, l'angolo tra $p(x) = x$ e $q(x) = x^2$ è:
+ $\dfrac{\pi}{2}$
- $\dfrac{\pi}{4}$
- $0$
- $1$
- $\dfrac{\pi}{3}$
= $\langle x, x^2 \rangle = 0 \cdot 0 + 1 \cdot 1 + (-1) \cdot 1 = 0$: i due polinomi sono ortogonali, e non serve calcolare le norme. La più insidiosa è 0: è il valore del prodotto scalare, non dell'angolo.

D: Appello del 07/02/2025, problema 12, punto (2). Su $\R_2[x]$ con $g(p, q) = p(1)q(1) + p(-1)q(-1) + p(1)q(0) + p(0)q(1) + 2p(0)q(0)$, quanto vale la norma $\|x\|$?
+ $\sqrt 2$
- $2$
- $1$
- $\sqrt 6$
- $0$
= $g(x, x) = 1 \cdot 1 + (-1)(-1) + 0 + 0 + 0 = 2$, e la norma è la radice. La più insidiosa è 2: è $g(x, x)$, cioè il quadrato della norma.

D: Appello del 10/06/2024, problema 12, punto (1). Siano $v_1 = (1, 0, -1)$ e $v_2 = (5, 3, 1)$ in $\R^3$. Applicando Gram–Schmidt, qual è il secondo vettore della base ortogonale di $V = \Span(v_1, v_2)$?
+ $(3, 3, 3)$
- $(5, 3, 1)$
- $(4, 3, 2)$
- $(7, 3, -1)$
- $(1, 0, -1)$
= $\langle v_2, v_1 \rangle = 4$ e $\langle v_1, v_1 \rangle = 2$, quindi $v_2 - 2v_1 = (3, 3, 3)$. Normalizzando si ottiene $\frac{1}{\sqrt 3}(1, 1, 1)$, come nella soluzione ufficiale. La più insidiosa è $(4, 3, 2)$: è $v_2 - v_1$, cioè la proiezione tolta senza dividere per $\langle v_1, v_1 \rangle$.

D: Appello del 10/06/2024, problema 12, punto (2). Con gli stessi vettori, qual è la proiezione ortogonale di $w = (2, 4, 0)$ su $V$?
+ $(3, 2, 1)$
- $(2, 4, 0)$
- $(-1, 2, -1)$
- $(1, 0, -1)$
- $(6, 3, 0)$
= Con la base ortonormale $w_1 = \frac{1}{\sqrt 2}(1, 0, -1)$, $w_2 = \frac{1}{\sqrt 3}(1, 1, 1)$: $\langle w, w_1 \rangle w_1 + \langle w, w_2 \rangle w_2 = (1, 0, -1) + 2\,(1, 1, 1)$. La più insidiosa è $(-1, 2, -1)$: è il resto $w - (3, 2, 1)$, la parte di $w$ ortogonale al piano.

D: Appello del 07/09/2026, problema 12, punto (1). Siano $u = (1, 0, 1)$ e $v = (3, 2, 1)$ in $\R^3$. Una base ortogonale di $\pi = \Span(u, v)$ è:
+ $(1, 0, 1)$ e $(1, 2, -1)$
- $(1, 0, 1)$ e $(3, 2, 1)$
- $(1, 0, 1)$ e $(2, 2, 0)$
- $(1, 0, 1)$ e $(-1, 2, 1)$
- $(1, 0, 1)$ e $(1, 2, 1)$
= $\langle v, u \rangle = 4$ e $\langle u, u \rangle = 2$: $v - 2u = (1, 2, -1)$, e infatti $1 + 0 - 1 = 0$. La più insidiosa è $(1, 0, 1)$ con $(2, 2, 0)$: è $v - u$, senza la divisione per $\langle u, u \rangle$, e il prodotto scalare con $u$ fa 2.

D: Appello del 07/09/2026, problema 12, punto (2). Con la base ortogonale della domanda precedente, qual è la proiezione ortogonale di $w = (2, 5, 0)$ su $\pi$?
+ $(3, 4, -1)$
- $(2, 5, 0)$
- $(-1, 1, 1)$
- $(14, 24, -10)$
- $(1, 0, 1)$
= $\frac{\langle w, u \rangle}{2}\,u + \frac{\langle w, (1, 2, -1) \rangle}{6}\,(1, 2, -1) = 1 \cdot (1, 0, 1) + 2 \cdot (1, 2, -1)$. Il resto $(-1, 1, 1)$ è ortogonale a $u$ e a $v$. La più insidiosa è $(14, 24, -10)$: è $2 \cdot u + 12 \cdot (1, 2, -1)$, cioè i due prodotti scalari usati senza dividerli per $\langle u, u \rangle = 2$ e per 6.

D: Sul modello delle domande a risposta chiusa. Con il prodotto scalare standard di $\R^2$, l'angolo tra $(1, 1)$ e $(1, 0)$ è:
+ $\dfrac{\pi}{4}$
- $\dfrac{\pi}{2}$
- $\dfrac{\pi}{3}$
- $\dfrac{\pi}{6}$
- $0$
= $\cos\vartheta = \dfrac{1}{\sqrt 2 \cdot 1} = \dfrac{\sqrt 2}{2}$. La più insidiosa è $\dfrac{\pi}{3}$: ha coseno $\dfrac12$, che è quello che si ottiene dimenticando la radice nella norma di $(1, 1)$.
```

## Fonti

- Le lezioni complete: [L20 · Prodotti scalari II](L20_prodotti_scalari_2.html) e [L21 · Prodotti scalari III](L21_prodotti_scalari_3.html), con gli esempi svolti, i disegni e gli esercizi.
- Dispense 2026 del corso (R. Buzano, M. Radeschi), lezioni 20 e 21, pp. 100–110.
- Appelli dell'08/02/2024 (domande 7 e 8), del 10/06/2024 (problema 12, con la soluzione ufficiale), del 07/02/2025 (problema 12, con la soluzione ufficiale) e del 07/09/2026 (problema 12).
