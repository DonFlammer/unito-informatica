---
corso: MDAG
modulo: AG
lezione: S11
tipo: riassunto
titolo: "Settimana 11 (AG): prodotti hermitiani e applicazioni autoaggiunte"
data: 2026-12-10
docenti: Reto Buzano e Marco Radeschi
sopratitolo: Riassunto settimanale · Algebra lineare e Geometria · Canali A, B e C · 07/12 – 11/12/2026
descrizione: >-
  Riassunto della settimana 11 di Algebra lineare e Geometria: prodotto hermitiano sui vettori complessi, norma e
  ortogonalità, matrici hermitiane, endomorfismi autoaggiunti e sottospazi invarianti, con cinque domande vere degli
  appelli.
lede: >-
  Una lezione sola, ma con tre domande tipiche del quiz: quale formula è un prodotto hermitiano, quale matrice è
  hermitiana, quale applicazione è autoaggiunta. Tutte e tre si risolvono guardando una matrice.
materiale: dispense
scheda:
  Lezioni: "[L25](L25_teorema_spettrale_1.html) gio 10/12"
  Dispense: Buzano e Radeschi, lezione 25, pp. 129–133
  Tempo di ripasso: 30 minuti
fonte: >-
  Gli appunti della lezione L25 di Algebra lineare e Geometria, scritti sulle dispense 2026 di Buzano e Radeschi;
  appelli del 24/01/2024, 08/02/2024, 10/07/2024, 16/01/2025 e 02/09/2025
appunti_html: appunti/MDAG/riassunto_settimana_11_AG.html
genera_html: true
---

## In breve

- Con i vettori complessi il prodotto scalare va corretto: nel **prodotto hermitiano** il secondo vettore entra **coniugato**. Così il prodotto di un vettore con sé stesso è reale e positivo, e se ne può fare la radice.
- Le regole cambiano in due punti: scambiando i vettori il risultato si coniuga, e un numero esce coniugato dal secondo posto.
- Una **matrice hermitiana** ha la diagonale reale e i numeri a specchio coniugati. Se è fatta di numeri reali, è simmetrica.
- Una formula è un prodotto hermitiano quando ha i coniugati sui numeri del secondo vettore e la sua matrice dei coefficienti è hermitiana.
- Un'applicazione è **autoaggiunta** quando passa da un lato all'altro del prodotto. In una base ortonormale: matrice simmetrica nel caso reale, hermitiana nel caso complesso.
- Per un'applicazione autoaggiunta, se un sottospazio è **invariante** lo è anche il suo perpendicolare.

> [!NOTA] Le lezioni della settimana
> Nel canale B c'è stata una sola ora di Algebra lineare, giovedì 10/12, con la L25 (dal calendario ufficiale; lunedì 07 e mercoledì 09 le ore erano di Matematica Discreta, martedì 08 era festa). Le dispense hanno una lezione per incontro; non ho controllato in aula che il ritmo sia rimasto quello.

## L25 · Prodotto hermitiano e matrici hermitiane (gio 10/12)

Con i vettori complessi il prodotto scalare di sempre non misura più le lunghezze, e va corretto.

**Perché serve un prodotto nuovo.** Con il conto di sempre il vettore $(2i, 1)$ avrebbe una «lunghezza al quadrato» negativa: $(2i)^2 + 1 = -3$. Coniugando il secondo fattore viene $2i \cdot (-2i) + 1 = 5$, e la lunghezza è $\sqrt 5$.

**Prodotto hermitiano euclideo** su $\C^2$:

$$\langle x, y \rangle = x_1 \bar y_1 + x_2 \bar y_2$$

Si coniugano i numeri del **secondo** vettore e si moltiplica posto per posto. Esempio: $\langle (1, i), (i, 1) \rangle = 1 \cdot (-i) + i \cdot 1 = 0$, quindi i due vettori sono ortogonali.

**Le regole** (definizione 25.1 delle dispense), confrontate con quelle del prodotto scalare:

| | Prodotto scalare reale | Prodotto hermitiano |
|---|---|---|
| Somma nel primo posto | si spezza | si spezza |
| Numero nel primo posto | esce | esce |
| Scambio dei due vettori | stesso risultato | risultato **coniugato** |
| Numero nel secondo posto | esce | esce **coniugato** |
| Vettore con sé stesso | reale | reale |

È **definito positivo** se il prodotto di ogni vettore non nullo con sé stesso è positivo. Allora norma, ortogonalità, basi ortonormali e Gram–Schmidt funzionano come nella [L21](L21_prodotti_scalari_3.html), con il prodotto nuovo.

**Matrici hermitiane.** Una matrice quadrata complessa è hermitiana quando la trasposta è uguale alla coniugata: ${}^t H = \bar H$.

```grafico
titolo: La diagonale fa da specchio. I numeri sulla diagonale sono reali; gli altri due sono uno il coniugato dell'altro
assi: no
griglia: no
x: 0 6
y: -0.5 4
poligono: 1 0.4 5 0.4 5 3.6 1 3.6 | grigio | tenue
segmento: 1 3.6 1.6 3.12 | ambra | tratteggio
segmento: 2.4 2.48 3.6 1.52 | ambra | tratteggio
segmento: 4.4 0.88 5 0.4 | ambra | tratteggio
testo: 2 2.8 | ambra | $2$
testo: 4 1.2 | ambra | $1$
testo: 4 2.8 | accento | $1 + i$
testo: 2 1.2 | viola | $1 - i$
testo: 4.3 0 | ambra | "diagonale"
```

Due controlli: la **diagonale** deve essere reale; ogni numero sotto la diagonale deve essere il **coniugato** del suo specchio. Coniugare cambia il segno davanti alla $i$, non quello della parte reale.

**Dalla formula alla matrice.** Una formula con i quattro prodotti $x_1 \bar y_1$, $x_1 \bar y_2$, $x_2 \bar y_1$, $x_2 \bar y_2$ ha una matrice dei coefficienti: la riga è l'indice di $x$, la colonna quello di $\bar y$. La formula è un prodotto hermitiano esattamente quando i coniugati ci sono e la matrice è hermitiana. Non è chiesto che sia definita positiva.

::: prova La matrice con righe $(4,\ 1 + 2i)$ e $(1 - 2i,\ i)$ è hermitiana? E la formula $x_1 \bar y_1 + 2 x_2 \bar y_2$ è un prodotto hermitiano?
La matrice no: sulla diagonale c'è $i$, che non è reale. La formula sì: i coniugati ci sono, e la matrice dei coefficienti ha 1 e 2 sulla diagonale e 0 fuori, quindi è hermitiana.
:::

> [!RICORDA]
> - Prodotto hermitiano: si coniuga il secondo vettore.
> - Hermitiana: diagonale reale, specchi coniugati.
> - Formula: coniugati sul secondo vettore e matrice dei coefficienti hermitiana.

## L25 · Applicazioni autoaggiunte e sottospazi invarianti

La seconda metà della lezione riguarda le applicazioni lineari che si possono spostare da un lato all'altro del prodotto.

**Applicazioni autoaggiunte.** $T$ è autoaggiunta se $\langle T(v), w \rangle = \langle v, T(w) \rangle$ per ogni coppia di vettori. Esempio con la matrice di righe $(2, 1)$ e $(1, 1)$ e i vettori $v = (1, 2)$ e $w = (3, 1)$. Il primo conto è $\langle (4, 3), (3, 1) \rangle = 15$. Il secondo è $\langle (1, 2), (7, 4) \rangle = 15$.

La proposizione 25.6: se la matrice di $T$ è scritta in una base **ortonormale**, $T$ è autoaggiunta esattamente quando la matrice è hermitiana (simmetrica, se i numeri sono reali). Per un'applicazione data con una formula nelle coordinate canoniche si scrive la matrice, una riga per ogni componente del risultato, e si guarda quella.

**Sottospazi invarianti.** Un sottospazio $U$ è invariante per $T$ se $T$ manda i vettori di $U$ in $U$; le rette degli autovettori lo sono sempre. Se $T$ è autoaggiunta e $U$ è invariante, anche $U^\perp$ è invariante (proposizione 25.10). È il passo su cui si regge il teorema spettrale della L26.

::: prova L'applicazione $T(x, y) = (x + 3y,\ 3x - 2y)$ di $\R^2$ è autoaggiunta rispetto al prodotto scalare euclideo?
Sì. La matrice nella base canonica ha righe $(1, 3)$ e $(3, -2)$: è simmetrica, e la base canonica è ortonormale.
:::

> [!RICORDA]
> - Autoaggiunta: l'applicazione passa da un lato all'altro del prodotto.
> - In una base ortonormale: matrice simmetrica (caso reale) o hermitiana (caso complesso).
> - Se un sottospazio è invariante, lo è anche il suo perpendicolare.

## Verso l'esame

- In **9 appelli su 15** dal 2024 al 2026 c'è una domanda del quiz su questa lezione, sempre di uno dei tre tipi: formula, matrice, applicazione.
- **Formula**: prima si scarta quella senza coniugati, poi si scrivono le matrici e si cerca quella hermitiana. Un $-1$ sulla diagonale non la esclude.
- **Matrice**: una $i$ sulla diagonale basta per dire no.
- **Applicazione**: attenzione a «è» e «non è» nel testo. Nel caso reale basta che la matrice sia simmetrica.
- Nei problemi lunghi questa lezione non compare da sola: serve per il teorema spettrale.

## Domande di ripasso

::: domanda In che cosa il prodotto hermitiano è diverso dal prodotto scalare?
Il secondo vettore entra coniugato. Quindi scambiando i due vettori il risultato si coniuga, e un numero esce coniugato dal secondo posto.
:::

::: domanda Perché serve il coniugato?
Perché senza, il prodotto di un vettore complesso con sé stesso può essere negativo o non reale, e non se ne può fare la radice per avere una lunghezza.
:::

::: domanda Come si riconosce una matrice hermitiana?
Diagonale reale, e ogni numero uguale al coniugato del suo specchio rispetto alla diagonale.
:::

::: domanda Quando una formula è un prodotto hermitiano?
Quando i numeri del secondo vettore sono coniugati e la matrice dei coefficienti è hermitiana.
:::

::: domanda Come si controlla se un'applicazione data con una formula è autoaggiunta?
Si scrive la sua matrice nella base canonica, che è ortonormale: deve essere simmetrica se i numeri sono reali, hermitiana se sono complessi.
:::

::: domanda Che cosa dice la proposizione sui sottospazi invarianti?
Che per un'applicazione autoaggiunta, se un sottospazio è invariante lo è anche il suo perpendicolare.
:::

## Quiz d'esame

Cinque domande vere degli appelli, con la data e il numero. Nei testi originali le risposte hanno una lettera; qui le risposte vengono mescolate. Le soluzioni sono quelle ufficiali, ricontrollate con un programma.

```quiz
D: Appello del 24/01/2024, domanda 4. Scriviamo $x = (x_1, x_2)$, $y = (y_1, y_2) \in \C^2$. Quale delle seguenti è un prodotto hermitiano?
+ $2 x_1 \bar y_1 + i x_1 \bar y_2 - i x_2 \bar y_1 - x_2 \bar y_2$
- $2i x_1 \bar y_1 + 2 x_1 \bar y_2 + 2 x_2 \bar y_1 + x_2 \bar y_2$
- $x_1 y_1 + 2i x_1 y_2 - 2i x_2 y_1 + 2 x_2 y_2$
- $x_1 \bar y_1 + 2 x_1 \bar y_2 - 2 x_2 \bar y_1 + 2 x_2 \bar y_2$
- $x_1 \bar y_1 + 2i x_1 \bar y_2 + 2i x_2 \bar y_1 + x_2 \bar y_2$
= La matrice dei coefficienti della formula giusta ha righe $(2, i)$ e $(-i, -1)$: diagonale reale e specchi coniugati. La risposta più insidiosa è la formula senza coniugati: i suoi coefficienti formerebbero una matrice hermitiana, ma senza le lineette non è un prodotto hermitiano. Quella che comincia con $2i$ ha un numero non reale sulla diagonale. Quella con $2$ e $-2$ fuori diagonale ha specchi opposti e non coniugati. Quella con due $2i$ ha specchi uguali, e il coniugato di $2i$ è $-2i$.

D: Appello del 16/01/2025, domanda 9. Quale dei seguenti è un prodotto hermitiano su $\C^2$? I due vettori sono $(x_1, y_1)$ e $(x_2, y_2)$.
+ $x_1 \bar x_2 + i x_1 \bar y_2 - i y_1 \bar x_2 + 3 y_1 \bar y_2$
- $x_1 \bar x_2 + x_1 \bar y_2 - i y_1 \bar x_2 + 3 y_1 \bar y_2$
- $i x_1 \bar x_2 + i x_1 \bar y_2 - i y_1 \bar x_2 + 3 y_1 \bar y_2$
- $x_1 \bar x_2 + x_1 \bar y_2 - y_1 \bar x_2 + 3 y_1 \bar y_2$
- $i x_1 \bar x_2 + x_1 \bar y_2 + y_1 \bar x_2 + 3 y_1 \bar y_2$
= Qui i vettori sono scritti in un altro modo: il primo è $(x_1, y_1)$, il secondo $(x_2, y_2)$. La matrice della formula giusta ha righe $(1, i)$ e $(-i, 3)$, hermitiana. La risposta più insidiosa è quella che comincia con $i x_1 \bar x_2$ e ha gli stessi numeri fuori diagonale: fuori diagonale va bene, ma sulla diagonale c'è $i$. Le formule con $1$ e $-i$, oppure $1$ e $-1$, fuori diagonale non hanno specchi coniugati. Quella con $1$ e $1$ fuori diagonale li ha, ma ha $i$ sulla diagonale.

D: Appello del 02/09/2025, domanda 7. Scriviamo $x = (x_1, x_2)$, $y = (y_1, y_2) \in \C^2$. Quale delle seguenti è un prodotto hermitiano?
+ $3 x_1 \bar y_1 + i x_1 \bar y_2 - i x_2 \bar y_1 - x_2 \bar y_2$
- $x_1 \bar y_1 + 3i x_1 \bar y_2 + 3i x_2 \bar y_1 + x_2 \bar y_2$
- $x_1 y_1 + 2i x_1 y_2 - 2i x_2 y_1 + 3 x_2 y_2$
- $2i x_1 \bar y_1 + 3 x_1 \bar y_2 + 3 x_2 \bar y_1 + x_2 \bar y_2$
- $x_1 \bar y_1 + 2 x_1 \bar y_2 - 2 x_2 \bar y_1 + 3 x_2 \bar y_2$
= La matrice della formula giusta ha righe $(3, i)$ e $(-i, -1)$, hermitiana. Il $-1$ sulla diagonale non conta: la domanda non chiede che il prodotto sia definito positivo, ed è questa la tentazione più insidiosa. La formula senza coniugati si scarta per prima. Quella con due $3i$ ha specchi uguali invece che coniugati. Quella che comincia con $2i$ ha la diagonale non reale. Quella con $2$ e $-2$ ha specchi opposti.

D: Appello del 10/07/2024, domanda 10. Quale delle seguenti matrici è hermitiana?
+ $\begin{pmatrix} 0 & 0 \\ 0 & \sqrt 7 \end{pmatrix}$
- $\begin{pmatrix} i & 0 \\ 0 & -2i \end{pmatrix}$
- $\begin{pmatrix} 2 & 1 - 2i \\ 2i - 1 & -2 \end{pmatrix}$
- $\begin{pmatrix} \sqrt 2 & -2i \\ 2i & 3 + i \end{pmatrix}$
- $\begin{pmatrix} 1 & 0 & i \\ 0 & -1 & i \\ i & i & 0 \end{pmatrix}$
= La matrice con $0$ e $\sqrt 7$ è reale e simmetrica, quindi hermitiana. La risposta più insidiosa è la matrice con $1 - 2i$ e $2i - 1$: il coniugato di $1 - 2i$ è $1 + 2i$, mentre $2i - 1$ ha cambiato anche il segno della parte reale. La matrice con $i$ e $-2i$ e quella con $3 + i$ hanno numeri non reali sulla diagonale. La matrice con tre righe è simmetrica, ma con $i$ a specchio di $i$: servirebbe $-i$.

D: Appello dell'08/02/2024, domanda 9. Quale delle seguenti applicazioni lineari $T : \C^2 \to \C^2$ NON è autoaggiunta rispetto al prodotto hermitiano euclideo?
+ $T(x, y) = (2i\,x - (1 + i)\,y,\ -(1 - i)\,x + 2y)$
- $T(x, y) = (2x - y,\ -x + 2\sqrt 2\, y)$
- $T(x, y) = (x - (i + 2)\,y,\ (i - 2)\,x + y)$
- $T(x, y) = (x + 2y,\ 2x)$
- $T(x, y) = (x - 2i\,y,\ 2i\,x + y)$
= Si scrive la matrice di ogni applicazione, una riga per componente, e si cerca quella non hermitiana. Quella con $2i\,x$ nella prima componente ha $2i$ sulla diagonale: non è hermitiana. La risposta più insidiosa è l'applicazione con $-(i + 2)$ e $(i - 2)$: sembrano scollegati, ma il coniugato di $-2 - i$ è proprio $-2 + i$, e la matrice è hermitiana. Le due applicazioni con soli numeri reali hanno matrice simmetrica. Quella con $-2i$ e $2i$ ha specchi coniugati e diagonale reale.
```

## Fonti

- Gli appunti della lezione [L25](L25_teorema_spettrale_1.html), scritti sulle dispense 2026 di Reto Buzano e Marco Radeschi (lezione 25, pp. 129–133).
- Appelli di Algebra lineare e Geometria con le soluzioni ufficiali: 24/01/2024 (domanda 4), 08/02/2024 (domanda 9), 10/07/2024 (domanda 10), 16/01/2025 (domanda 9), 02/09/2025 (domanda 7). Nei testi estratti dai PDF le lineette dei coniugati non si vedono: le ho rimesse seguendo le soluzioni ufficiali, che dicono quale risposta ne è priva e danno le matrici delle altre. Tutte le matrici sono state ricontrollate con un programma.
- La data della lezione viene dal calendario ufficiale del canale B.
