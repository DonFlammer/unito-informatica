---
corso: MDAG
modulo: MD
lezione: D27
titolo: Generatori e sottogruppi dei gruppi ciclici
data: 2026-12-14
docenti: Andrea Mori, Ignazio Longhi e Lea Terracini
sopratitolo: Parte 1 (modA) · Matematica Discreta · Canali A, B e C · Lezione D27
descrizione: >-
  Appunti della lezione D27 di Matematica Discreta (MDAG, parte 1, canali A, B e C): quali classi generano il gruppo
  delle classi resto e quante sono, il periodo di un multiplo e di una potenza, tutti i generatori di un gruppo
  ciclico, i sottogruppi di un gruppo ciclico, gli omomorfismi che partono da un gruppo ciclico, con le domande vere
  dei quiz e dei problemi d'esame.
lede: >-
  Di un gruppo ciclico si sa tutto con un solo conto, un massimo comun divisore: quali elementi lo generano, quanti
  sono, che periodo ha ogni elemento, quali sottogruppi ci sono. Nei quiz d'esame c'è quasi sempre una domanda sui
  generatori delle classi resto.
materiale: libro
scheda:
  Libro: A. Mori, Lezioni di Matematica Discreta, cap. 6, pp. 124–127, e cap. 7, pp. 134–135
  Docenti: Andrea Mori (canale B), Ignazio Longhi e Lea Terracini (canali A e C) · A.A. 2026/27
  Tempo di studio: 1 ora e mezza
fonte: >-
  A. Mori, Lezioni di Matematica Discreta (testo del canale B), cap. 6 «Gruppi», sezione «Gruppi e sottogruppi
  ciclici», pp. 124–127 (osservazioni sui generatori, proposizione 6.25), e cap. 7 «Aritmetica modulare», pp. 134–135
  (proposizioni 7.6 e 7.7); quiz degli appelli di Matematica Discreta dal 14/01/2025 al 10/09/2026, problema 2
  dell'appello del 03/02/2026
appunti_html: appunti/MDAG/D27_generatori_sottogruppi_ciclici.html
genera_html: true
---

## In breve

- Una classe genera il gruppo additivo $\mathbb{Z}_N$ **esattamente quando** il suo rappresentante non ha divisori comuni con $N$. I generatori sono quindi tanti quanti dice la funzione di Eulero.
- Il **periodo** di una classe si trova dividendo il modulo per il massimo comun divisore tra il modulo e il rappresentante.
- In un gruppo ciclico qualsiasi vale la stessa regola con gli esponenti: trovato un generatore, gli altri sono le sue potenze con esponente senza divisori comuni con l'ordine del gruppo.
- Un gruppo ciclico con $n$ elementi ha **un solo sottogruppo per ogni divisore** di $n$, ed è ciclico anche lui.
- Un omomorfismo che parte da un gruppo ciclico è deciso dall'immagine del generatore, ma non tutte le immagini sono permesse.

> [!CANALI]
> Matematica Discreta ha **lo stesso programma e la stessa prova d'esame** nei canali A, B e C: questi appunti valgono per tutti e tre. Nel canale B è la lezione di lunedì 14/12/2026, dalle 11 alle 13, con Andrea Mori.
>
> **Che cosa non so.** Gli argomenti di questa lezione non li ho: il diario dell'anno scorso finisce alla lezione 24. È la seconda metà della sezione del libro sui gruppi ciclici, che ho diviso in due: nella [D26](D26_gruppi_ciclici.html) come si riconosce un gruppo ciclico, qui i generatori, i periodi e i sottogruppi. Sono le cose che i quiz chiedono in ogni appello. Se in aula si è fatto altro, per esempio esercizi di ripasso, aggiorno.
>
> **Che cosa non è nel libro.** Il libro dà i generatori di $\mathbb{Z}$, dimostra che $\mathbb{Z}_N$ è ciclico e che ogni gruppo ciclico finito ne è una copia (proposizioni 7.6 e 7.7), e la proposizione 6.25 sugli omomorfismi. La regola del periodo con il massimo comun divisore e l'elenco dei sottogruppi non li enuncia: li ricavo qui dalle congruenze lineari della [D25](D25_congruenze_lineari_criteri_divisibilita.html), perché le soluzioni ufficiali degli appelli li usano. I conti sono ricontrollati con un programma.

## Quali classi generano le classi resto

Nella D26 si è visto che nelle classi resto modulo 6 la classe di 1 genera tutto il gruppo, quelle di 2 e di 3 no. Per capire la regola guardo un gruppo un po' più grande, $\mathbb{Z}_{12}$ con la somma, e per ogni classe conto i suoi multipli.

| Classe | I suoi multipli | Quanti |
|---|---|---|
| $\bar 1$ | tutte le classi | 12 |
| $\bar 2$ | $\bar 2, \bar 4, \bar 6, \bar 8, \overline{10}, \bar 0$ | 6 |
| $\bar 3$ | $\bar 3, \bar 6, \bar 9, \bar 0$ | 4 |
| $\bar 4$ | $\bar 4, \bar 8, \bar 0$ | 3 |
| $\bar 5$ | $\bar 5, \overline{10}, \bar 3, \bar 8, \bar 1, \bar 6, \overline{11}, \bar 4, \bar 9, \bar 2, \bar 7, \bar 0$ | 12 |
| $\bar 6$ | $\bar 6, \bar 0$ | 2 |

Generano tutto il gruppo le classi di 1 e di 5. Continuando la tabella si trovano anche quelle di 7 e di 11, e nessun'altra. Sono i numeri che **non hanno divisori comuni con 12**. Le classi di 2, 3, 4 e 6, che con 12 un divisore comune ce l'hanno, si fermano prima.

Il motivo è questo. Una classe genera tutto il gruppo esattamente quando tra i suoi multipli c'è la classe di 1: da lì, sommandola, si arriva dappertutto. E «un multiplo di $k$ dà resto 1» è la congruenza $kX \equiv 1 \bmod N$. Per il teorema sulle classi invertibili della [D18](D18_invertibili_divisori_zero_eulero.html), ha soluzione esattamente quando il rappresentante e il modulo non hanno divisori comuni.

> [!PROP] I generatori di $\mathbb{Z}_N$
> La classe $[k]_N$ è un generatore del gruppo additivo $(\mathbb{Z}_N, +)$ se e solo se $\mathrm{MCD}(k, N) = 1$. I generatori sono quindi $\varphi(N)$.

**Come si legge.** I generatori del gruppo **additivo** sono le stesse classi che formano il gruppo **moltiplicativo** $\mathbb{Z}_N^\times$: quelle invertibili. Per contarli si usa la funzione di Eulero della D18: per $N = 12 = 4 \cdot 3$ viene $\varphi(12) = 2 \cdot 2 = 4$, e infatti i generatori sono quattro.

I quiz chiedono questo in due modi.

**«Il numero dei generatori del gruppo additivo $\mathbb{Z}_{24}$ è…»** (quiz del 01/07/2026, domanda 7). Si calcola $\varphi(24)$: $24 = 8 \cdot 3$, quindi $\varphi(24) = 4 \cdot 2 = 8$.

**«Quale dei seguenti NON è un generatore del gruppo additivo $\mathbb{Z}_{69}$?»** (quiz del 10/09/2026, domanda 8), con le risposte 22, 17, 28, 40, 51. Si fattorizza il modulo, $69 = 3 \cdot 23$, e si cerca la risposta divisibile per 3 o per 23. Con la somma delle cifre: 51 dà 6, è multiplo di 3. Le altre non sono multipli né di 3 né di 23. La risposta è 51.

> [!TRAPPOLA] Generatore non vuol dire «numero primo»
> In $\mathbb{Z}_{69}$ la classe di 22 è un generatore anche se 22 non è primo, e quella di 3 non lo è anche se 3 è primo. Conta solo se il numero ha un divisore in comune **con il modulo**.

Per gli interi il conto è immediato: i generatori di $(\mathbb{Z}, +)$ sono soltanto 1 e $-1$ (libro, p. 125). Tra i multipli di un altro intero il numero 1 non c'è.

::: prova Quanti generatori ha il gruppo additivo $\mathbb{Z}_{60}$? La classe di 49 è uno di loro?
$60 = 4 \cdot 3 \cdot 5$, quindi $\varphi(60) = 2 \cdot 2 \cdot 4 = 16$: è la domanda 8 del quiz del 07/07/2025. La classe di 49 è un generatore: $49 = 7 \cdot 7$ non ha divisori comuni con 60.
:::

> [!RICORDA]
> - $[k]_N$ genera $\mathbb{Z}_N$ esattamente quando $\mathrm{MCD}(k, N) = 1$.
> - I generatori sono $\varphi(N)$.
> - Per trovare chi **non** genera: fattorizza il modulo e cerca un divisore comune.

## Il periodo di una classe

La tabella di prima dice anche il periodo di ogni classe: è il numero dei suoi multipli. Lo confronto con il massimo comun divisore tra il rappresentante e 12.

| Classe in $\mathbb{Z}_{12}$ | $\bar 1$ | $\bar 2$ | $\bar 3$ | $\bar 4$ | $\bar 5$ | $\bar 6$ | $\bar 8$ | $\bar 9$ | $\overline{10}$ |
|---|---|---|---|---|---|---|---|---|---|
| Massimo comun divisore con 12 | 1 | 2 | 3 | 4 | 1 | 6 | 4 | 3 | 2 |
| Periodo | 12 | 6 | 4 | 3 | 12 | 2 | 3 | 4 | 6 |

In ogni colonna il periodo è 12 diviso per il massimo comun divisore.

> [!PROP] Il periodo di una classe in $\mathbb{Z}_N$
> Nel gruppo additivo $(\mathbb{Z}_N, +)$ il periodo della classe $[k]_N$ è
>
> $$\frac{N}{\mathrm{MCD}(k, N)}$$

**Come si legge.** Più divisori il rappresentante ha in comune con il modulo, prima i suoi multipli tornano a zero. Se non ne ha, il periodo è tutto $N$: è il caso dei generatori, e la proposizione di prima ne è un caso particolare.

> [!DIM]- Perché vale
> Il periodo è il più piccolo $n$ positivo con $nk \equiv 0 \bmod N$. Chiamo $d$ il massimo comun divisore di $k$ e $N$ e divido tutto per $d$, modulo compreso, come nella [D25](D25_congruenze_lineari_criteri_divisibilita.html): la condizione diventa $n \cdot \frac{k}{d} \equiv 0$ modulo $\frac{N}{d}$. Ora $\frac{k}{d}$ non ha divisori comuni con $\frac{N}{d}$, quindi è invertibile e si può cancellare: resta $n \equiv 0$ modulo $\frac{N}{d}$. Il più piccolo $n$ positivo è $\frac{N}{d}$.

Esempio: in $\mathbb{Z}_{97}$ la classe di 35. Il numero 97 è primo e non divide 35, quindi il massimo comun divisore è 1 e il periodo è 97. È il punto b) del problema 2 dell'appello del 13/01/2026, versione A, e la soluzione ufficiale dice proprio: «35 è un generatore di $\mathbb{Z}_{97}$, quindi il suo periodo è 97».

::: prova Qual è il periodo della classe di 15 in $\mathbb{Z}_{40}$?
Il massimo comun divisore di 15 e 40 è 5. Il periodo è $40 : 5 = 8$.
:::

> [!RICORDA]
> - Periodo di $[k]_N$: $N$ diviso per $\mathrm{MCD}(k, N)$.
> - Il periodo divide sempre $N$, come vuole Lagrange.

## Tutti i generatori di un gruppo ciclico

Le due regole valgono per le classi resto con la somma. Ma per la D26 ogni gruppo ciclico finito è una copia di un gruppo di classi resto: scelto un generatore $g$, alla classe di $k$ corrisponde la potenza $g^k$. Quello che vale per le classi vale allora per le potenze, con gli **esponenti** al posto dei rappresentanti.

> [!PROP] Periodo e generatori in un gruppo ciclico
> Sia $G = \langle g \rangle$ un gruppo ciclico con $n$ elementi.
>
> - Il periodo di $g^k$ è $\dfrac{n}{\mathrm{MCD}(k, n)}$.
> - $g^k$ è un generatore di $G$ se e solo se $\mathrm{MCD}(k, n) = 1$. I generatori sono $\varphi(n)$.

**Come si legge.** Trovato **un** generatore, gli altri non vanno cercati a tentativi: sono le sue potenze con esponente senza divisori comuni con l'ordine del gruppo. È la stessa regola trovata per le potenze di un ciclo nella [D12](D12_tipo_periodo_permutazioni.html).

L'esempio è un problema d'esame vero: appello del 03/02/2026, problema 2, punto b), versione A. «Verificare che il gruppo moltiplicativo $\mathbb{Z}_{11}^\times$ è ciclico e generato da $[2]_{11}$. Determinare tutti gli altri generatori.»

1. Il gruppo ha 10 elementi, perché 11 è primo.
2. Le potenze di 2, ridotte modulo 11: 2, 4, 8, 5, 10, 9, 7, 3, 6, 1. Sono dieci classi diverse: il periodo è 10, e la classe di 2 genera il gruppo.
3. Gli esponenti da 1 a 10 senza divisori comuni con 10 sono 1, 3, 7 e 9.
4. I generatori sono le potenze con quegli esponenti. Dalla lista del passo 2: la prima è 2, la terza è 8, la settima è 7, la nona è 6.

Gli altri generatori, oltre alla classe di 2, sono le classi di 8, 7 e 6. È la soluzione ufficiale. Sono quattro, come $\varphi(10)$.

> [!TRAPPOLA] Ordine del gruppo, non modulo
> In $\mathbb{Z}_{11}^\times$ gli esponenti si confrontano con **10**, il numero degli elementi del gruppo, non con 11. Il modulo serve solo per ridurre le potenze.

> [!NOTA] Le classi invertibili modulo un primo
> Per $p$ primo il gruppo $\mathbb{Z}_p^\times$ è sempre ciclico. È un teorema che in queste pagine del libro non c'è, e all'esame non va dimostrato: il testo chiede di **verificare** con i conti che una certa classe è un generatore. Per i moduli non primi dipende: $\mathbb{Z}_9^\times$ e $\mathbb{Z}_{27}^\times$ sono ciclici, $\mathbb{Z}_8^\times$ e $\mathbb{Z}_{15}^\times$ no (D26).

::: prova Il gruppo $\mathbb{Z}_7^\times$ è generato dalla classe di 3, le cui potenze sono 3, 2, 6, 4, 5, 1. Quali sono tutti i generatori?
Il gruppo ha 6 elementi. Gli esponenti senza divisori comuni con 6 sono 1 e 5: i generatori sono la prima e la quinta potenza, cioè le classi di 3 e di 5. È la versione C dello stesso problema d'esame.
:::

> [!RICORDA]
> - Periodo di $g^k$ in un gruppo ciclico di ordine $n$: $n$ diviso per $\mathrm{MCD}(k, n)$.
> - Generatori: le potenze $g^k$ con $\mathrm{MCD}(k, n) = 1$. Sono $\varphi(n)$.
> - Gli esponenti si confrontano con l'ordine del gruppo.

## I sottogruppi di un gruppo ciclico

I multipli di una classe formano un sottogruppo, e nella prima tabella alcuni di questi sottogruppi coincidono. I multipli della classe di 8, per esempio, sono le classi di 8, di 4 e di 0: gli stessi della classe di 4. Mettendo insieme quelli uguali, in $\mathbb{Z}_{12}$ ne restano sei:

| Sottogruppo | Elementi | Quanti | Chi lo genera |
|---|---|---|---|
| $\langle \bar 0 \rangle$ | $\bar 0$ | 1 | $\bar 0$ |
| $\langle \bar 6 \rangle$ | $\bar 0, \bar 6$ | 2 | $\bar 6$ |
| $\langle \bar 4 \rangle$ | $\bar 0, \bar 4, \bar 8$ | 3 | $\bar 4, \bar 8$ |
| $\langle \bar 3 \rangle$ | $\bar 0, \bar 3, \bar 6, \bar 9$ | 4 | $\bar 3, \bar 9$ |
| $\langle \bar 2 \rangle$ | $\bar 0, \bar 2, \bar 4, \bar 6, \bar 8, \overline{10}$ | 6 | $\bar 2, \overline{10}$ |
| $\langle \bar 1 \rangle$ | tutto $\mathbb{Z}_{12}$ | 12 | $\bar 1, \bar 5, \bar 7, \overline{11}$ |

Gli ordini sono 1, 2, 3, 4, 6 e 12: i divisori di 12, ognuno una volta sola.

```grafico
titolo: Le dodici classi resto modulo 12 come tacche di un orologio. In verde il sottogruppo con tre elementi, fatto dalle classi di 0, 4 e 8: sono le tacche che si toccano facendo passi di 4. Passi di 8 toccano le stesse tre tacche, in un altro ordine
x: -3.6 3.6
y: -3.2 3.2
assi: no
griglia: no
cerchio: 0 0 2 | grigio
poligono: 0 2 1.73 -1 -1.73 -1 | verde
punto: 0 2 | verde
punto: 1 1.73 | grigio
punto: 1.73 1 | grigio
punto: 2 0 | grigio
punto: 1.73 -1 | verde
punto: 1 -1.73 | grigio
punto: 0 -2 | grigio
punto: -1 -1.73 | grigio
punto: -1.73 -1 | verde
punto: -2 0 | grigio
punto: -1.73 1 | grigio
punto: -1 1.73 | grigio
testo: 0 2.5 | verde | "0"
testo: 1.25 2.15 | grigio | "1"
testo: 2.15 1.25 | grigio | "2"
testo: 2.5 0 | grigio | "3"
testo: 2.2 -1.3 | verde | "4"
testo: 1.25 -2.15 | grigio | "5"
testo: 0 -2.5 | grigio | "6"
testo: -1.25 -2.15 | grigio | "7"
testo: -2.2 -1.3 | verde | "8"
testo: -2.5 0 | grigio | "9"
testo: -2.15 1.25 | grigio | "10"
testo: -1.25 2.15 | grigio | "11"
```

Succede in ogni gruppo ciclico.

> [!TEOREMA] I sottogruppi di un gruppo ciclico
> Sia $G = \langle g \rangle$ un gruppo ciclico con $n$ elementi.
>
> - Ogni sottogruppo di $G$ è ciclico.
> - Per ogni divisore $d$ di $n$ c'è **un solo** sottogruppo con $d$ elementi. Lo generano gli elementi di periodo $d$, per esempio $g^{n/d}$.

**Come si legge.** I sottogruppi di un gruppo ciclico si contano contando i divisori del suo ordine. E per sapere quale sottogruppo genera un elemento basta il suo periodo: due elementi con lo stesso periodo generano lo stesso sottogruppo. Per gli interi il fatto analogo è il teorema della [D21](D21_laterali_lagrange.html): i sottogruppi di $\mathbb{Z}$ sono tutti del tipo $n\mathbb{Z}$, cioè generati da un solo numero.

> [!DIM]- Un cenno al perché
> Scrivo il ragionamento per $\mathbb{Z}_N$. Dato un sottogruppo $H$ diverso da quello del solo zero, prendo il più piccolo rappresentante positivo $m$ di una sua classe. Con la divisione euclidea, come per i sottogruppi di $\mathbb{Z}$ nella D21, si vede che ogni altro elemento di $H$ è un multiplo di $\bar m$, e che $m$ divide $N$. Quindi $H = \langle \bar m \rangle$, con $N/m$ elementi: c'è un sottogruppo per ogni divisore $m$ di $N$, e sono tutti diversi perché hanno ordini diversi.

Il quiz del 06/06/2025 lo chiede così (domanda 10, versione 1): «Sia $G = \langle g \rangle$ un gruppo ciclico con 24 elementi. Dire quale dei seguenti elementi genera il sottogruppo con 8 elementi», con le risposte $g^9$, $g^{10}$, $g^6$, $g^{11}$, $g^2$.

Si cerca l'elemento di **periodo 8**. Per ogni esponente, 24 diviso per il massimo comun divisore con 24:

| Esponente | 9 | 10 | 6 | 11 | 2 |
|---|---|---|---|---|---|
| Massimo comun divisore con 24 | 3 | 2 | 6 | 1 | 2 |
| Periodo | 8 | 12 | 4 | 24 | 12 |

La risposta è $g^9$.

::: prova In un gruppo ciclico $\langle g \rangle$ con 20 elementi, quale tra $g^2$, $g^7$, $g^8$, $g^{10}$, $g^{14}$ genera il sottogruppo con 5 elementi?
Serve periodo 5, cioè massimo comun divisore 4 tra l'esponente e 20. Lo ha solo 8: la risposta è $g^8$. È la versione 2 della stessa domanda d'esame.
:::

> [!RICORDA]
> - I sottogruppi di un gruppo ciclico sono ciclici.
> - Uno solo per ogni divisore dell'ordine.
> - «Genera il sottogruppo con $d$ elementi» vuol dire «ha periodo $d$».

## Gli omomorfismi che partono da un gruppo ciclico

In un gruppo ciclico ogni elemento è una potenza del generatore. Questo rende molto rigidi gli omomorfismi che partono da lì: un omomorfismo rispetta le potenze (proposizione 6.18 della [D23](D23_omomorfismi_nucleo.html)), quindi una volta deciso dove va il generatore è deciso tutto il resto.

> [!PROP] Libro, proposizione 6.25
> Sia $G = \langle g \rangle$ un gruppo ciclico e $H$ un gruppo qualunque. Un omomorfismo $\phi : G \to H$ è completamente determinato dal valore $\phi(g)$.

**Come si legge.** Se $\phi(g) = h$, allora per forza $\phi(g^k) = h^k$ per ogni $k$. Per descrivere un omomorfismo che parte da un gruppo ciclico basta un dato solo.

Ma **non ogni** elemento di $H$ può essere scelto come immagine del generatore. Se $g$ ha periodo $n$, allora $g^n$ è il neutro, e la sua immagine $h^n$ deve essere il neutro di $H$.

L'esempio del libro (p. 127): gli omomorfismi da un gruppo ciclico con $n$ elementi verso $(\mathbb{Z}, +)$. L'immagine del generatore è un intero $h$ che sommato $n$ volte deve dare 0. L'unico intero così è 0: l'unico omomorfismo è quello che manda tutto in 0.

Per le classi resto la condizione è una congruenza. Un omomorfismo da $\mathbb{Z}_N$ a $\mathbb{Z}_M$ manda la classe di 1 in una classe $\bar a$, e quindi la classe di $x$ in quella di $ax$. La condizione «sommata $N$ volte dà zero» è

$$N \cdot a \equiv 0 \bmod M$$

È la stessa condizione di buona definizione trovata nella [D24](D24_omomorfismi_classi_resto_rsa.html) per le funzioni $[x] \mapsto [ax]$.

Il quiz del 03/02/2026 (domanda 10, versione 1) chiede: «Quale delle seguenti formule è una buona definizione per un omomorfismo $f : \mathbb{Z}_{24} \to \mathbb{Z}_{60}$?». Le cinque risposte:

- $f(x) = 4x$
- $f(x) = 5x$
- $f(x) = 3x$
- $f(x) = 5x + 5$
- $f(x) = 3x + 3$

1. Le formule con un termine in più si scartano subito: un omomorfismo manda il neutro nel neutro, e $5x + 5$ manda la classe di 0 in quella di 5.
2. Per le altre serve che 24 per il coefficiente sia un multiplo di 60. Con 4 viene 96, con 3 viene 72, con 5 viene 120.
3. Solo 120 è un multiplo di 60.

La risposta è $f(x) = 5x$.

::: prova Quali classi $\bar a$ danno un omomorfismo $\bar x \mapsto \overline{ax}$ da $\mathbb{Z}_6$ a $\mathbb{Z}_4$?
Serve $6a$ multiplo di 4, cioè $a$ pari: le classi di 0 e di 2. Gli omomorfismi sono due.
:::

> [!RICORDA]
> - Un omomorfismo da un gruppo ciclico è deciso dall'immagine del generatore.
> - L'immagine, elevata all'ordine del gruppo di partenza, deve dare il neutro.
> - Da $\mathbb{Z}_N$ a $\mathbb{Z}_M$: $\bar x \mapsto \overline{ax}$ con $N \cdot a$ multiplo di $M$.

## I simboli di questa lezione

| Simbolo | Si legge | Vuol dire | Esempio |
|---|---|---|---|
| $[k]_N$ oppure $\bar k$ | «la classe di k modulo N» | tutti gli interi con lo stesso resto di $k$ nella divisione per $N$ | $[5]_{12}$ |
| $\langle g \rangle$ | «il sottogruppo generato da g» | tutte le potenze, o tutti i multipli, di $g$ | $\langle \bar 4 \rangle = \{\bar 0, \bar 4, \bar 8\}$ |
| $\mathrm{MCD}(k, N)$ | «massimo comun divisore di k e N» | il più grande intero che divide tutti e due | $\mathrm{MCD}(9, 24) = 3$ |
| $\varphi(N)$ | «fi di N» | quanti numeri da 1 a $N$ non hanno divisori comuni con $N$ | $\varphi(12) = 4$ |
| $\phi : G \to H$ | «fi da G ad H» | una funzione, qui un omomorfismo | $\bar x \mapsto \overline{5x}$ |

## Verso l'esame

Questa lezione serve soprattutto per i **quiz**. Negli appelli dal 2025 al 2026 c'è quasi sempre una di queste domande:

1. **quanti generatori** ha il gruppo additivo $\mathbb{Z}_N$ (14/01/2025, 04/02/2025, 07/07/2025, 01/07/2026);
2. **quale classe non è un generatore** di $\mathbb{Z}_N$, oppure per quale modulo una classe data non lo è (13/01/2026, 08/06/2026, 10/09/2026);
3. **quale potenza genera il sottogruppo** con un certo numero di elementi (06/06/2025);
4. **quale formula definisce un omomorfismo** tra due gruppi di classi resto (03/02/2026).

Nei **problemi** compare come «determinare tutti i generatori» di un gruppo $\mathbb{Z}_p^\times$ (03/02/2026) e come periodo di una classe (13/01/2026).

### Una domanda vera, letta insieme

*Appello del 03/02/2026, problema 2, punto b), versione B.* «Verificare che il gruppo moltiplicativo $\mathbb{Z}_{13}^\times$ delle classi invertibili modulo 13 è ciclico e generato da $[2]_{13}$. Determinare tutti gli altri generatori.»

**In pratica chiede** due cose: mostrare che la classe di 2 ha periodo 12, e poi elencare le altre classi con lo stesso periodo.

1. Il gruppo ha 12 elementi. Il periodo della classe di 2 divide 12: basta escludere i divisori più piccoli, cioè gli esponenti 1, 2, 3, 4 e 6.
2. $2^2 = 4$, $2^3 = 8$, $2^4 = 16$ che dà resto 3, $2^6 = 64$ che dà resto 12. Nessuna di queste potenze dà resto 1: il periodo è 12, e il gruppo è ciclico, generato dalla classe di 2.
3. Gli esponenti da 1 a 12 senza divisori comuni con 12 sono 1, 5, 7 e 11.
4. Calcolo le potenze: $2^5 = 32$, resto 6. $2^7 = 2^5 \cdot 4$, cioè $6 \cdot 4 = 24$, resto 11. $2^{11} = 2^7 \cdot 2^4$, cioè $11 \cdot 3 = 33$, resto 7.

Gli altri generatori sono le classi di 6, 11 e 7: è la soluzione ufficiale.

> [!METODO] Tutti i generatori di un gruppo ciclico
> 1. Conta gli elementi del gruppo: $n$. Per $\mathbb{Z}_N$ è $N$, per $\mathbb{Z}_N^\times$ è $\varphi(N)$.
> 2. Se il generatore non è dato, cercalo: un elemento di periodo $n$, provando solo gli esponenti che dividono $n$.
> 3. Elenca gli esponenti $k$ da 1 a $n$ con $\mathrm{MCD}(k, n) = 1$.
> 4. I generatori sono le potenze (o i multipli) con quegli esponenti. Devono venire $\varphi(n)$.

> [!ESAME] Quiz del 13/01/2026, domanda 7
> «Per quale dei seguenti valori del modulo $N$ la classe $[6]_N$ NON è un generatore del gruppo additivo $(\mathbb{Z}_N, +)$?», con le risposte 25, 11, 49, 27, 55. Qui il rappresentante è fisso e cambia il modulo: si cerca il modulo che ha un divisore in comune con 6, cioè un multiplo di 2 o di 3. Solo 27 lo è. Nelle altre versioni: per $[10]_N$ la risposta è 25, per $[14]_N$ è 22, per $[9]_N$ è 33.

### Errori da evitare

- Contare i generatori di $\mathbb{Z}_N$ con $N - 1$: sono $\varphi(N)$. Sono $N - 1$ solo quando $N$ è primo.
- Confondere i generatori del gruppo additivo $\mathbb{Z}_N$ con quelli del gruppo moltiplicativo $\mathbb{Z}_N^\times$: sono due gruppi diversi, con ordini diversi.
- In $\mathbb{Z}_p^\times$, confrontare gli esponenti con $p$ invece che con $p - 1$.
- Cercare «il sottogruppo con 8 elementi» con l'esponente 8: serve il **periodo** 8.
- Accettare come omomorfismo una formula con un termine noto, come $5x + 5$.
- Dimenticare di ridurre le potenze modulo $N$ a ogni passo: i numeri diventano ingestibili.

## Quiz

Tutte le domande sono vere, prese dai quiz degli appelli, con la data e la versione. Le risposte sono quelle ufficiali, ricontrollate con un programma.

```quiz
D: Quiz del 01/07/2026, domanda 7. Il numero dei generatori del gruppo additivo $\mathbb{Z}_{24}$ è
+ 8
- 23
- 12
- 1
- 6
= I generatori sono le classi senza divisori comuni con 24, e sono $\varphi(24) = \varphi(8) \cdot \varphi(3) = 4 \cdot 2 = 8$. La più insidiosa è 23: sarebbe giusta se 24 fosse primo, perché allora genererebbero tutte le classi tranne quella di 0. 12 è la metà degli elementi, e conta i dispari: ma tra i dispari 3, 9, 15 e 21 sono multipli di 3.

D: Quiz del 14/01/2025, domanda 7. Il numero dei generatori del gruppo additivo $\mathbb{Z}_{50}$ è
+ 20
- 10
- 40
- 2
- 16
= $50 = 2 \cdot 25$, quindi $\varphi(50) = \varphi(2) \cdot \varphi(25) = 1 \cdot 20 = 20$. La più insidiosa è 40, che viene togliendo solo i multipli di 5; vanno tolti anche i numeri pari. 10 è il numero dei multipli di 5 tra 1 e 50.

D: Quiz del 04/02/2025, domanda 9. Quanti sono i generatori del gruppo $(\mathbb{Z}_{117}, +)$?
+ 72
- 54
- 66
- 70
- 82
= $117 = 9 \cdot 13$, quindi $\varphi(117) = \varphi(9) \cdot \varphi(13) = 6 \cdot 12 = 72$. Chi fattorizza male il modulo, per esempio come 3 per 39 trattando 39 come primo, ottiene un altro numero: 39 è 3 per 13.

D: Quiz del 10/09/2026, domanda 8. Quale dei seguenti NON è un generatore del gruppo additivo $\mathbb{Z}_{69}$?
+ 51
- 22
- 17
- 28
- 40
= $69 = 3 \cdot 23$: non genera chi è multiplo di 3 o di 23. $51 = 3 \cdot 17$ è multiplo di 3. La più insidiosa è 22, che non è primo e somiglia a 23: ma è $2 \cdot 11$, senza divisori comuni con 69. Anche 28 e 40 non sono primi e generano lo stesso.

D: Quiz dell'08/06/2026, domanda 8. Quale delle seguenti classi NON è un generatore del gruppo additivo $\mathbb{Z}_{102}$?
+ 85
- 49
- 55
- 91
- 71
= $102 = 2 \cdot 3 \cdot 17$, e $85 = 5 \cdot 17$ ha in comune il 17. La più insidiosa è 91, che è $7 \cdot 13$: non è primo, ma con 102 non ha divisori comuni. $49 = 7 \cdot 7$ e $55 = 5 \cdot 11$ nemmeno; 71 è primo.

D: Quiz del 13/01/2026, domanda 7. Per quale dei seguenti valori del modulo $N$ la classe $[6]_N$ NON è un generatore del gruppo additivo $(\mathbb{Z}_N, +)$?
+ $N = 27$
- $N = 25$
- $N = 11$
- $N = 49$
- $N = 55$
= Serve un modulo con un divisore in comune con 6: 27 è multiplo di 3. Gli altri moduli, $25 = 5 \cdot 5$, 11, $49 = 7 \cdot 7$ e $55 = 5 \cdot 11$, non sono multipli né di 2 né di 3. La più insidiosa è 55: è il modulo più grande e non è primo, ma con 6 non ha niente in comune.

D: Quiz del 06/06/2025, domanda 10, versione 1. Sia $G = \langle g \rangle$ un gruppo ciclico con 24 elementi. Quale dei seguenti elementi genera il sottogruppo con 8 elementi?
+ $g^9$
- $g^{10}$
- $g^6$
- $g^{11}$
- $g^2$
= Serve periodo 8, cioè 24 diviso per il massimo comun divisore tra l'esponente e 24: con 9 il divisore è 3 e il periodo è 8. $g^{10}$ e $g^2$ hanno periodo 12, $g^6$ ha periodo 4, $g^{11}$ ha periodo 24 e genera tutto il gruppo. La più insidiosa è $g^6$, per chi divide 24 per 6 e si ferma a 4 pensando al numero dei laterali.

D: Quiz del 06/06/2025, domanda 10, versione 3. Sia $G = \langle g \rangle$ un gruppo ciclico con 18 elementi. Quale dei seguenti elementi genera il sottogruppo con 6 elementi?
+ $g^{15}$
- $g^7$
- $g^4$
- $g^5$
- $g^6$
= Serve periodo 6: il massimo comun divisore tra l'esponente e 18 deve essere 3. Con 15 lo è. La più insidiosa è $g^6$: il massimo comun divisore è 6 e il periodo è 3, quindi genera il sottogruppo con 3 elementi. $g^7$ e $g^5$ generano tutto il gruppo, $g^4$ ha periodo 9.

D: Quiz del 03/02/2026, domanda 10, versione 1. Quale delle seguenti formule è una buona definizione per un omomorfismo $f : \mathbb{Z}_{24} \to \mathbb{Z}_{60}$?
+ $f(x) = 5x$
- $f(x) = 4x$
- $f(x) = 3x$
- $f(x) = 5x + 5$
- $f(x) = 3x + 3$
= Serve che 24 per il coefficiente sia un multiplo di 60: $24 \cdot 5 = 120$ lo è, mentre 96 e 72 no. La più insidiosa è $5x + 5$: ha il coefficiente giusto, ma manda la classe di 0 in quella di 5, e un omomorfismo manda il neutro nel neutro.

D: Quiz del 03/02/2026, domanda 10, versione 3. Quale delle seguenti formule è una buona definizione per un omomorfismo $f : \mathbb{Z}_{42} \to \mathbb{Z}_{63}$?
+ $f(x) = 3x$
- $f(x) = 7x$
- $f(x) = 2x$
- $f(x) = 3x + 3$
- $f(x) = 2x + 2$
= $42 \cdot 3 = 126$ è un multiplo di 63. La più insidiosa è $7x$: 7 divide sia 42 sia 63, ma $42 \cdot 7 = 294$ non è un multiplo di 63, perché $63 \cdot 4 = 252$ e $63 \cdot 5 = 315$. Con 2 viene 84. Le formule con il termine noto non mandano la classe di 0 in sé stessa.

D: Appello del 03/02/2026, problema 2 b), versione D. Il gruppo $\mathbb{Z}_{17}^\times$ è ciclico, generato da $[3]_{17}$. Quanti generatori ha in tutto?
+ 8
- 16
- 4
- 2
- 15
= Il gruppo ha 16 elementi e i generatori sono le potenze della classe di 3 con esponente senza divisori comuni con 16, cioè dispari: sono $\varphi(16) = 8$. La soluzione ufficiale li elenca. La più insidiosa è 16, che conta tutti gli elementi: quelli con esponente pari, come la classe di 9, non generano. Il testo dell'appello chiede l'elenco; qui la domanda è sul loro numero.
```

## Esercizi

::: esercizio base Riscaldamento: contare i generatori
Quanti generatori hanno i gruppi additivi $\mathbb{Z}_{40}$, $\mathbb{Z}_{36}$ e $\mathbb{Z}_{96}$?
::: soluzione
$\varphi(40) = \varphi(8) \cdot \varphi(5) = 4 \cdot 4 = 16$. $\varphi(36) = \varphi(4) \cdot \varphi(9) = 2 \cdot 6 = 12$. $\varphi(96) = \varphi(32) \cdot \varphi(3) = 16 \cdot 2 = 32$. Sono le risposte dei quiz del 01/07/2026 (le prime due) e del 14/01/2025.
:::

::: esercizio base Riscaldamento: i periodi
In $\mathbb{Z}_{18}$ calcola il periodo delle classi di 4, 6, 9 e 15. Quali generano lo stesso sottogruppo?
::: soluzione
I massimi comuni divisori con 18 sono 2, 6, 9 e 3: i periodi sono 9, 3, 2 e 6. Hanno periodi tutti diversi, quindi generano quattro sottogruppi diversi.
:::

::: esercizio medio I sottogruppi
Elenca tutti i sottogruppi di $\mathbb{Z}_{10}$, con i loro elementi e i loro generatori.
::: soluzione
I divisori di 10 sono 1, 2, 5 e 10: quattro sottogruppi.

- Ordine 1: $\{\bar 0\}$.
- Ordine 2: $\{\bar 0, \bar 5\}$, generato da $\bar 5$.
- Ordine 5: $\{\bar 0, \bar 2, \bar 4, \bar 6, \bar 8\}$, generato da ognuna delle classi di 2, 4, 6 e 8.
- Ordine 10: tutto il gruppo, generato dalle classi di 1, 3, 7 e 9.
:::

::: esercizio medio Chi non genera
Sul modello del quiz dell'08/06/2026: quale tra le classi di 17, 88, 64, 46 e 39 non è un generatore del gruppo additivo $\mathbb{Z}_{105}$?
::: soluzione
$105 = 3 \cdot 5 \cdot 7$. Somma delle cifre: 17 dà 8, 88 dà 16, 64 dà 10, 46 dà 10, 39 dà 12. Solo 39 è multiplo di 3. Nessuno finisce per 0 o per 5, e nessuno è multiplo di 7. La risposta è 39: è la versione 2 della domanda vera.
:::

::: esercizio esame Tutti i generatori
Sul modello dell'appello del 03/02/2026: verifica che $\mathbb{Z}_{17}^\times$ è generato dalla classe di 3 e trova tutti i generatori.
::: soluzione
Il gruppo ha 16 elementi; i divisori di 16 più piccoli di 16 sono 1, 2, 4 e 8. $3^2 = 9$. $3^4 = 81$, resto 13. $3^8$ è $13^2 = 169$, resto 16. Nessuno è 1: il periodo è 16.

Gli esponenti senza divisori comuni con 16 sono i dispari da 1 a 15. Ogni potenza si ottiene dalla precedente moltiplicando per 9 e riducendo modulo 17:

| Esponente | 1 | 3 | 5 | 7 | 9 | 11 | 13 | 15 |
|---|---|---|---|---|---|---|---|---|
| Precedente per 9 | | 27 | 90 | 45 | 99 | 126 | 63 | 108 |
| Resto | 3 | 10 | 5 | 11 | 14 | 7 | 12 | 6 |

I generatori sono le classi di 3, 10, 5, 11, 14, 7, 12 e 6: otto, come $\varphi(16)$. È l'elenco della soluzione ufficiale.
:::

::: esercizio difficile Quanti omomorfismi
Quanti omomorfismi ci sono da $\mathbb{Z}_{12}$ a $\mathbb{Z}_{18}$? Scrivili tutti.
::: soluzione
Un omomorfismo è $\bar x \mapsto \overline{ax}$ con $12a$ multiplo di 18, cioè $2a$ multiplo di 3, cioè $a$ multiplo di 3. Le classi di $\mathbb{Z}_{18}$ con rappresentante multiplo di 3 sono quelle di 0, 3, 6, 9, 12 e 15: sei omomorfismi. Sei è anche il massimo comun divisore di 12 e 18.
:::

## Domande di ripasso

::: domanda Quali classi generano il gruppo additivo $\mathbb{Z}_N$?
Quelle il cui rappresentante non ha divisori comuni con $N$. Sono $\varphi(N)$.
:::

::: domanda Perché la condizione è proprio quella?
Una classe genera tutto esattamente quando tra i suoi multipli c'è la classe di 1, cioè quando la congruenza $kX \equiv 1$ ha soluzione: succede quando $k$ è invertibile modulo $N$.
:::

::: domanda Come si calcola il periodo di una classe in $\mathbb{Z}_N$?
Si divide $N$ per il massimo comun divisore tra $N$ e il rappresentante.
:::

::: domanda Conosci un generatore di un gruppo ciclico: come trovi gli altri?
Sono le sue potenze con esponente senza divisori comuni con l'ordine del gruppo.
:::

::: domanda Quanti sottogruppi ha un gruppo ciclico con $n$ elementi?
Uno per ogni divisore di $n$, e sono tutti ciclici.
:::

::: domanda Che cosa dice la proposizione 6.25, e quale condizione va aggiunta?
Che un omomorfismo da un gruppo ciclico è determinato dall'immagine del generatore. L'immagine però non è libera: elevata all'ordine del gruppo di partenza deve dare il neutro.
:::

## Glossario

```glossario
Generatore | Un elemento le cui potenze (o i cui multipli) sono tutto il gruppo.
Gruppo additivo delle classi resto | Le classi resto modulo N con la somma; è ciclico, generato dalla classe di 1.
Gruppo moltiplicativo delle classi invertibili | Le classi resto modulo N senza divisori comuni con N, con il prodotto.
Periodo | Il numero delle potenze diverse di un elemento: il primo esponente positivo che dà il neutro.
Funzione di Eulero | Per ogni N, il numero degli interi da 1 a N senza divisori comuni con N.
Sottogruppo ciclico | Sottogruppo fatto dalle potenze di un solo elemento.
Omomorfismo | Funzione tra due gruppi che rispetta le operazioni.
Buona definizione | Una formula sulle classi è ben definita se dà lo stesso risultato per tutti i rappresentanti della stessa classe.
```

## Checklist

```checklist
- So dire quali classi generano il gruppo additivo delle classi resto e contarle con la funzione di Eulero.
- So trovare tra cinque numeri quello che non genera, fattorizzando il modulo.
- So calcolare il periodo di una classe con il massimo comun divisore.
- So trovare tutti i generatori di un gruppo ciclico a partire da uno.
- So elencare i sottogruppi di un gruppo ciclico dai divisori del suo ordine.
- So dire quale potenza genera il sottogruppo con un dato numero di elementi.
- So decidere se una formula definisce un omomorfismo tra due gruppi di classi resto.
```

## Fonti

- A. Mori, *Lezioni di Matematica Discreta* (testo del canale B): cap. 6 «Gruppi», sezione «Gruppi e sottogruppi ciclici», pp. 124–127 (generatori di $\mathbb{Z}$, proposizione 6.25 e l'esempio che la segue); cap. 7 «Aritmetica modulare», pp. 134–135 (proposizioni 7.6 e 7.7).
- Quiz degli appelli di Matematica Discreta: 14/01/2025 (domanda 7), 04/02/2025 (domanda 9), 06/06/2025 (domanda 10, versioni 1, 2 e 3), 07/07/2025 (domanda 8), 13/01/2026 (domanda 7, quattro versioni), 03/02/2026 (domanda 10, versioni 1 e 3), 08/06/2026 (domanda 8, versioni 1 e 2), 01/07/2026 (domanda 7), 10/09/2026 (domanda 8). Problemi: 13/01/2026 (problema 2, punto b, versione A), 03/02/2026 (problema 2, punto b, versioni A, B, C e D, con le soluzioni ufficiali).
- La regola del periodo con il massimo comun divisore, il teorema sui sottogruppi di un gruppo ciclico e la condizione sull'immagine del generatore non sono enunciati nel libro in questa forma: li ho ricavati dalle congruenze lineari e dal teorema sui sottogruppi di $\mathbb{Z}$, e li ho ricontrollati con un programma su tutti i gruppi usati negli esempi.
- L'argomento della lezione l'ho scelto io dal libro: gli argomenti svolti in aula non li ho.
