---
corso: MDAG
modulo: AG
lezione: S10
tipo: riassunto
titolo: "Settimana 10 (AG): isometrie, prodotto vettoriale, rette, piani, angoli e distanze"
data: 2026-12-03
docenti: Reto Buzano e Marco Radeschi
sopratitolo: Riassunto settimanale · Algebra lineare e Geometria · Canale B · 30/11 – 04/12/2026
descrizione: >-
  Riassunto della settimana 10 di Algebra lineare e Geometria: isometrie del piano e dello spazio, matrici
  ortogonali, prodotto vettoriale e area del parallelogramma, forma cartesiana e parametrica, rette e piani nello
  spazio, intersezioni, angoli e distanze.
lede: >-
  Le tre lezioni sullo spazio euclideo in poche pagine: i movimenti che non deformano, il prodotto vettoriale, e le
  formule per angoli e distanze tra rette e piani. Sono le formule dell'ultimo quiz e dell'ultimo problema di quasi
  ogni appello.
materiale: dispense
scheda:
  Lezioni: "[L22](L22_spazio_euclideo_1.html) mar 01/12 · [L23](L23_spazio_euclideo_2.html) mer 02/12 · [L24](L24_spazio_euclideo_3.html) gio 03/12, nel canale B"
  Dispense: Buzano e Radeschi 2026, pp. 111–128
  Tempo di ripasso: 40 minuti
fonte: >-
  Gli appunti delle lezioni L22, L23 e L24 di Algebra lineare e Geometria, scritti sulle dispense 2026 di Buzano e
  Radeschi; appelli dell'08/02/2024, del 10/07/2024, del 16/01/2025, del 10/07/2025, del 05/02/2026 e del 03/06/2026
appunti_html: appunti/MDAG/riassunto_settimana_10_AG.html
genera_html: true
---

## In breve

- Un'**isometria** è un movimento che non deforma: conserva lunghezze, distanze e angoli. Nel piano, quelle che tengono ferma l'origine sono le **rotazioni** e le **riflessioni**.
- La matrice di un'isometria è una **matrice ortogonale**: le sue colonne sono lunghe 1 e perpendicolari tra loro. Il suo determinante vale 1 o −1.
- Il **prodotto vettoriale** di due vettori dello spazio è un vettore perpendicolare a tutti e due. La sua lunghezza è l'**area del parallelogramma** che i due vettori hanno per lati.
- Una retta o un piano si scrive in **forma parametrica** (un punto più i multipli di certi vettori) o in **forma cartesiana** (con equazioni).
- Il vettore dei coefficienti dell'equazione di un piano è il suo **vettore normale**, perpendicolare al piano. Dalla forma parametrica lo si trova con il prodotto vettoriale.
- Se due oggetti si incontrano se ne misura l'**angolo**; altrimenti la **distanza**, che è sempre la lunghezza del segmento perpendicolare.
- Angolo tra retta e piano: un angolo retto **meno** l'angolo tra la retta e il vettore normale.

> [!NOTA] Le lezioni della settimana
> Nel canale B: martedì 01/12 la L22, mercoledì 02/12 la L23, giovedì 03/12 la L24, dal calendario ufficiale. Le dispense hanno una lezione per incontro; non ho controllato in aula che il ritmo sia rimasto quello.

## L22 · Isometrie e matrici ortogonali (mar 01/12)

**Isometrie del piano.** Un movimento rigido del piano che tiene ferma l'origine è una rotazione oppure una riflessione rispetto a una retta per l'origine. Tutte e due sono applicazioni lineari, e si scrivono con una matrice.

| Movimento | Matrice | Determinante |
|---|---|---|
| rotazione antioraria di angolo $\theta$ | $\begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix}$ | $1$ |
| riflessione | $\begin{pmatrix} \cos\theta & \sin\theta \\ \sin\theta & -\cos\theta \end{pmatrix}$ | $-1$ |

**Matrici ortogonali.** Una matrice quadrata $A$ è ortogonale quando $A^T A = I$: la trasposta è l'inversa. Detto con le colonne: sono lunghe 1 e a due a due perpendicolari, cioè sono una base ortonormale ([L21](L21_prodotti_scalari_3.html)). Il determinante di una matrice ortogonale è 1 oppure −1.

Le matrici ortogonali non sono un sottospazio vettoriale delle matrici: la matrice nulla non è ortogonale, e la somma di due ortogonali di solito non lo è.

**Nello spazio** le isometrie che tengono ferma l'origine sono di due tipi. Le rotazioni intorno a una retta hanno determinante 1. Le antirotazioni, cioè una rotazione seguita da una riflessione, hanno determinante −1.

**Prodotto vettoriale.** Per due vettori dello spazio:

$$(v_1, v_2, v_3) \times (w_1, w_2, w_3) = (v_2 w_3 - v_3 w_2,\; v_3 w_1 - v_1 w_3,\; v_1 w_2 - v_2 w_1)$$

Il risultato è perpendicolare a tutti e due i vettori, ed è il vettore nullo esattamente quando i due vettori sono uno multiplo dell'altro.

::: prova Calcola $(1, 2, 0) \times (2, 3, 4)$ e controlla che il risultato sia perpendicolare al primo vettore.
$(2 \cdot 4 - 0 \cdot 3,\; 0 \cdot 2 - 1 \cdot 4,\; 1 \cdot 3 - 2 \cdot 2) = (8, -4, -1)$. Il prodotto scalare con $(1, 2, 0)$ è $8 - 8 + 0 = 0$.
:::

> [!RICORDA]
> - Ortogonale: $A^T A = I$; colonne ortonormali; determinante 1 o −1.
> - Rotazione: determinante 1. Riflessione: determinante −1.
> - Il prodotto vettoriale è perpendicolare ai due fattori.

## L23 · Prodotto vettoriale, rette e piani (mer 02/12)

**La lunghezza è un'area.** La lunghezza del prodotto vettoriale di due vettori è l'area del parallelogramma che hanno per lati. Viene dall'identità di Lagrange: il quadrato di quella lunghezza è il prodotto dei quadrati delle due lunghezze, meno il quadrato del prodotto scalare.

```grafico
titolo: Il parallelogramma con lati v e w. La sua area è la lunghezza del prodotto vettoriale di v e w, che è un vettore perpendicolare al foglio. Se v e w sono paralleli il parallelogramma si schiaccia, l'area è zero e il prodotto vettoriale è il vettore nullo
x: 0 10
y: 0 4.4
assi: no
griglia: no
poligono: 1.0 0.6 6.0 0.6 8.0 3.4 3.0 3.4 | blu | pieno
freccia: 1.0 0.6 6.0 0.6 | ambra
freccia: 1.0 0.6 3.0 3.4 | verde
testo: 3.5 1.0 | ambra | "v"
testo: 1.5 2.2 | verde | "w"
testo: 4.6 2.0 | blu | "area"
```

**Le regole.** Scambiando i fattori il prodotto vettoriale cambia segno. Si distribuisce sulle somme e porta fuori i numeri. Non è associativo: le parentesi contano.

**Due modi di scrivere una retta o un piano.**

| | Forma parametrica | Forma cartesiana |
|---|---|---|
| Che cosa dà | come sono fatti i punti | la condizione per starci |
| Retta nello spazio | un punto più i multipli di un vettore di direzione | due equazioni |
| Piano nello spazio | un punto più le combinazioni di due vettori | una equazione $ax + by + cz = d$ |

Un sottospazio affine è un sottospazio vettoriale spostato: il sottospazio di partenza è la sua **giacitura**.

**Dal piano parametrico all'equazione.** Il vettore $(a, b, c)$ dei coefficienti è perpendicolare al piano: è il **vettore normale**. Si ottiene come prodotto vettoriale dei due vettori della forma parametrica; il numero $d$ si trova sostituendo un punto del piano.

**Intersezioni.** Tre tipi di conto: due forme cartesiane si mettono a sistema; una parametrica si sostituisce dentro una cartesiana; due parametriche si uguagliano.

::: prova Scrivi in forma cartesiana il piano che passa per $(0, 1, 1)$ e ha come vettori $(1, 0, 0)$ e $(0, 1, 2)$.
Il vettore normale: $(1, 0, 0) \times (0, 1, 2) = (0, -2, 1)$. L'equazione è $-2y + z = d$, e con il punto $(0, 1, 1)$ viene $d = -1$. Cambiando i segni: $2y - z = 1$.
:::

> [!RICORDA]
> - Lunghezza di $v \times w$: area del parallelogramma.
> - Scambiare i fattori cambia il segno.
> - Vettore normale di un piano: i coefficienti dell'equazione, oppure il prodotto vettoriale dei due vettori del piano.

## L24 · Angoli e distanze (gio 03/12)

**Angoli.** Si calcolano tutti con il coseno dell'angolo tra due vettori, cioè il prodotto scalare diviso per il prodotto delle lunghezze, preso in valore assoluto per avere l'angolo acuto.

| Tra | Quali vettori | Attenzione |
|---|---|---|
| due rette che si incontrano | le due direzioni | si prende l'angolo acuto |
| una retta e un piano | la direzione e il vettore normale | il risultato va **tolto** da un angolo retto |
| due piani | i due vettori normali | si prende l'angolo acuto |

```grafico
titolo: Un piano visto di taglio, con il suo vettore normale n, e una retta di direzione v che lo attraversa. L'angolo tra la retta e il piano è alfa. Quello che si calcola con il prodotto scalare è beta, l'angolo tra v e n. Insieme fanno un angolo retto
x: 0 10
y: 0 4.6
assi: no
griglia: no
segmento: 0.6 0.8 9.4 0.8 | blu
testo: 8.6 0.4 | blu | "piano"
freccia: 4.0 0.8 4.0 4.2 | verde
testo: 3.6 4.0 | verde | "n"
freccia: 4.0 0.8 8.0 3.2 | ambra
testo: 8.3 3.4 | ambra | "v"
testo: 6.2 1.3 | accento | "alfa"
testo: 4.7 2.7 | accento | "beta"
```

**Distanze.** Tre formule, tutte «quanto è lungo il segmento perpendicolare».

| Distanza tra | Formula |
|---|---|
| il punto $P$ e la retta per $Q$ con direzione $v$ | $\dfrac{\lVert (P - Q) \times v \rVert}{\lVert v \rVert}$ |
| due rette sghembe, per $P$ e $Q$, con direzioni $v$ e $w$ | $\dfrac{\lvert \det(Q - P,\, v,\, w) \rvert}{\lVert v \times w \rVert}$ |
| il punto $(x_0, y_0, z_0)$ e il piano $ax + by + cz = d$ | $\dfrac{\lvert a x_0 + b y_0 + c z_0 - d \rvert}{\sqrt{a^2 + b^2 + c^2}}$ |

Nella prima è un'area divisa per una base; nella seconda un volume diviso per un'area di base. Se nella seconda viene 0 e le direzioni non sono parallele, le due rette si incontrano.

All'esame non c'è la calcolatrice: gli angoli si riconoscono dal coseno, e le distanze si lasciano con le radici.

::: prova Calcola la distanza del punto $(1, 2, 3)$ dal piano $2x - y + 2z = 1$.
Al numeratore $\lvert 2 - 2 + 6 - 1 \rvert = 5$; al denominatore $\sqrt{4 + 1 + 4} = 3$. La distanza è $\frac{5}{3}$.
:::

> [!RICORDA]
> - Retta e piano: angolo retto meno l'angolo tra direzione e normale.
> - Punto e piano: l'equazione calcolata nel punto, in valore assoluto, divisa per la lunghezza del normale.
> - Rette sghembe: determinante diviso per la lunghezza del prodotto vettoriale.

## Verso l'esame

- **L'ultimo quiz** di molti appelli è una distanza tra due rette o un angolo tra retta e piano: una formula e un conto con numeri piccoli.
- **Riconoscere una matrice ortogonale**: si controlla che le colonne siano lunghe 1 e perpendicolari. Il determinante uguale a 1 o −1 da solo non basta.
- **Nei problemi** una retta è data spesso come intersezione di due piani: la sua direzione è il prodotto vettoriale dei due vettori normali.
- Se la formula per le rette sghembe dà 0, non è un errore: le rette si incontrano, e il problema chiede allora il punto e l'angolo.

## Domande di ripasso

::: domanda Quando una matrice è ortogonale?
Quando la sua trasposta è la sua inversa. Le colonne sono lunghe 1 e a due a due perpendicolari.
:::

::: domanda Che cosa dicono direzione e lunghezza del prodotto vettoriale?
La direzione è perpendicolare ai due vettori; la lunghezza è l'area del parallelogramma che hanno per lati.
:::

::: domanda Come si trova l'equazione di un piano dato in forma parametrica?
Il prodotto vettoriale dei due vettori dà il vettore normale, cioè i coefficienti; il termine noto si trova sostituendo un punto del piano.
:::

::: domanda Come si calcola l'angolo tra una retta e un piano?
Si calcola l'angolo acuto tra la direzione della retta e il vettore normale del piano, e lo si toglie da un angolo retto.
:::

::: domanda Qual è la formula della distanza tra due rette sghembe?
Il valore assoluto del determinante della matrice con colonne la differenza dei due punti e le due direzioni, diviso per la lunghezza del prodotto vettoriale delle direzioni.
:::

## Quiz d'esame

Tutte le domande con la data sono vere, e sono a risposta chiusa anche nell'appello: le cinque risposte sono quelle del foglio. Ho ricontrollato tutti i risultati con sympy.

```quiz
D: Appello del 10/07/2024, domanda 2. Sia $V = M(2, \mathbb{R})$ lo spazio delle matrici reali $2 \times 2$ e $O(2)$ il sottoinsieme delle matrici ortogonali. La dimensione di $O(2)$ è:
+ $O(2)$ non ha una dimensione perché non è un sottospazio vettoriale
- due
- quattro
- tre
- uno
= La matrice nulla non è ortogonale, quindi $O(2)$ non contiene il vettore nullo di $V$ e non è un sottospazio. La più insidiosa è «uno»: le rotazioni dipendono da un solo angolo, ma «dimensione» qui vuol dire dimensione di un sottospazio vettoriale.

D: Appello del 16/01/2025, domanda 4. La distanza tra il piano $\pi = \{x + 2y + 2z = -1\}$ e il punto $P = (0, 4, 3)$ è:
+ $5$
- $14$
- $\frac{13}{3}$
- $\sqrt{-2}$
- $\sqrt{6}$
= $\lvert 0 + 8 + 6 - (-1) \rvert = 15$, diviso per $\sqrt{1 + 4 + 4} = 3$. La più insidiosa è $\frac{13}{3}$: viene da $8 + 6 - 1$, cioè dal segno sbagliato sul termine noto.

D: Appello del 10/07/2025, domanda 8. L'angolo tra il piano $\Pi = \{x + z = 3\}$ e la retta $r = (1, 0, 1) + s\,(2, 2, 0)$ è:
+ $\frac{\pi}{6}$
- $\frac{\pi}{3}$
- $\frac{1}{2}$
- $0$
- $\frac{\pi}{2} - \frac{1}{2}$
= Il vettore normale è $(1, 0, 1)$; con la direzione $(2, 2, 0)$ il coseno è $\frac{2}{\sqrt 2 \cdot \sqrt 8} = \frac 12$, quindi l'angolo con il normale è $\frac{\pi}{3}$. L'angolo con il piano è $\frac{\pi}{2} - \frac{\pi}{3}$. La più insidiosa è $\frac{\pi}{3}$: è l'angolo con il vettore normale, a un passo dalla fine.

D: Appello dell'08/02/2024, domanda 10. La distanza tra le rette $r_1 = (2, 0, 0) + \mathrm{Span}(1, 1, 1)$ e $r_2 = (1, 2, 0) + \mathrm{Span}(-1, 1, -1)$ è:
+ $\frac{1}{\sqrt 2}$
- $2\sqrt 2$
- $2$
- $4\sqrt 2$
- $8$
= $(1, 1, 1) \times (-1, 1, -1) = (-2, 0, 2)$, di lunghezza $2\sqrt 2$; il determinante vale $-2$. La distanza è $\frac{2}{2\sqrt 2}$. La più insidiosa è $2\sqrt 2$: è il denominatore, non la distanza.

D: Appello del 03/06/2026, domanda 10. La distanza tra le due rette $r_1 = (2, 1, 1) + \mathrm{Span}(1, 2, 0)$ e $r_2 = (1, 1, 1) + \mathrm{Span}(2, 3, 4)$ è:
+ $\frac{8}{9}$
- $0$
- $\frac{2}{3}$
- $-\frac{2}{3}$
- $1$
= $(1, 2, 0) \times (2, 3, 4) = (8, -4, -1)$, di lunghezza 9; la differenza dei punti è $(-1, 0, 0)$, e il suo prodotto scalare con quel vettore vale $-8$. La più insidiosa è $-\frac{2}{3}$: una distanza non è mai negativa, e si scarta senza fare conti.

D: Appello del 05/02/2026, domanda 10. La distanza tra le due rette $r_1 = (1, 1, 1) + \mathrm{Span}(0, 1, 2)$ e $r_2 = (2, 3, 4) + \mathrm{Span}(2, 2, 2)$ è:
+ $0$
- $4$
- $\sqrt 2$
- $2\sqrt 3$
- $(1, 4, 3)$
= Il determinante con colonne $(1, 2, 3)$, $(0, 1, 2)$ e $(2, 2, 2)$ vale 0: le rette si incontrano, nel punto $(1, 2, 3)$. La più insidiosa è $(1, 4, 3)$: è un vettore, e una distanza è un numero.

D: Sul modello dei quiz. Quale di queste matrici è ortogonale?
+ $\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$
- $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$
- $\begin{pmatrix} 2 & 0 \\ 0 & \frac12 \end{pmatrix}$
- $\begin{pmatrix} 1 & 1 \\ 1 & -1 \end{pmatrix}$
- $\begin{pmatrix} 0 & 0 \\ 0 & 0 \end{pmatrix}$
= È la rotazione di un angolo retto: colonne lunghe 1 e perpendicolari. La più insidiosa è quella con le righe $(2, 0)$ e $(0, \frac12)$: ha determinante 1, ma le colonne non sono lunghe 1.

D: Sul modello dei quiz. Quanto vale l'area del parallelogramma con lati $(1, 1, 0)$ e $(0, 1, 1)$?
+ $\sqrt 3$
- $1$
- $3$
- $\sqrt 2$
- $2$
= Il prodotto vettoriale è $(1, -1, 1)$, di lunghezza $\sqrt 3$. La più insidiosa è 3: è il quadrato della lunghezza, dimenticando la radice.
```

## Fonti

- Le lezioni complete: [L22 · Lo spazio euclideo I](L22_spazio_euclideo_1.html), [L23 · Lo spazio euclideo II](L23_spazio_euclideo_2.html), [L24 · Lo spazio euclideo III](L24_spazio_euclideo_3.html), con i disegni, gli esempi e gli esercizi.
- R. Buzano e M. Radeschi, dispense di Algebra lineare e Geometria 2026, pp. 111–128.
- Appelli di Algebra lineare e Geometria dell'08/02/2024 (domanda 10), del 10/07/2024 (domanda 2), del 16/01/2025 (domanda 4), del 10/07/2025 (domanda 8), del 05/02/2026 (domanda 10) e del 03/06/2026 (domanda 10), con le soluzioni ufficiali.
