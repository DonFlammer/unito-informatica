---
corso: MDAG
modulo: MD
lezione: D24
titolo: Omomorfismi tra classi resto, funzione di Eulero di un prodotto e RSA
data: 2026-12-07
docenti: Andrea Mori, Ignazio Longhi e Lea Terracini
sopratitolo: Parte 1 (modA) · Matematica Discreta · Canali A, B e C · Lezione D24
descrizione: >-
  Appunti della lezione D24 di Matematica Discreta (MDAG, parte 1, canali A, B e C): quando una funzione definita
  sulle classi resto è ben definita, gli omomorfismi da un gruppo di classi resto a un altro gruppo, l'isomorfismo
  tra le classi modulo ab e le coppie di classi modulo a e modulo b, la funzione di Eulero di un prodotto e un cenno
  all'algoritmo RSA, con i problemi d'esame del 2021/22 e del 03/02/2026.
lede: >-
  Una funzione definita sulle classi resto si scrive usando un rappresentante: prima di tutto bisogna controllare
  che il risultato non dipenda da quale si sceglie. È la prima cosa che i problemi d'esame chiedono, con le parole
  «verificare che f è ben definita».
materiale: libro
scheda:
  Libro: A. Mori, Lezioni di Matematica Discreta, cap. 7, pp. 134–135, 139–142 e 149–150
  Docenti: Andrea Mori (canale B), Ignazio Longhi e Lea Terracini (canali A e C) · A.A. 2026/27
  Tempo di studio: 2 ore
fonte: >-
  A. Mori, Lezioni di Matematica Discreta (testo del canale B), cap. 7 «Aritmetica modulare», pp. 134–135
  (proposizioni 7.6, 7.7, 7.8), pp. 139–142 (proposizioni 7.16 e 7.17, nota 7.19), pp. 149–150 (nota 7.27),
  esercizi 7.1 e 7.2; diario delle lezioni del canale B 2025/26, lezione 24; prova scritta del 2021/22, appello
  del 03/02/2026, riepiloghi degli esami del 2017 e del 2018
appunti_html: appunti/MDAG/D24_omomorfismi_classi_resto_rsa.html
genera_html: true
---

## In breve

- Una funzione sulle classi resto è **ben definita** quando due rappresentanti della stessa classe danno lo stesso risultato.
- Per controllarlo basta aggiungere al rappresentante il modulo di partenza e vedere che il risultato non cambia.
- «Leggere una classe con un altro modulo» è ben definito solo se il modulo nuovo **divide** quello vecchio.
- La funzione che manda la classe di un intero nella potenza di un elemento con quell'esponente è ben definita solo se il periodo dell'elemento divide il modulo.
- Se due moduli non hanno divisori comuni, una classe modulo il loro prodotto è la stessa cosa di una **coppia** di classi, una per ciascun modulo.
- Da qui viene la regola $\varphi(ab) = \varphi(a)\varphi(b)$, valida solo quando i due fattori non hanno divisori comuni.
- L'algoritmo **RSA** usa il teorema di Eulero per cifrare: chi conosce solo il prodotto di due primi grandi non riesce a decifrare.

> [!CANALI]
> Matematica Discreta ha **lo stesso programma e la stessa prova d'esame** nei canali A, B e C: questi appunti valgono per tutti e tre. Nel canale B è la lezione di lunedì 07/12/2026, dalle 11 alle 13, con Andrea Mori. Gli argomenti di questa lezione non li ho: li ho ricostruiti dal diario dell'anno scorso, in cui la ventiquattresima lezione, l'ultima del diario, era «Omomorfismi tra gruppi di classi resto (problema della buona definizione). Studio dell'omomorfismo $\mathbb{Z}_N \to \mathbb{Z}_A \times \mathbb{Z}_B$ quando $N = AB$. Moltiplicatività della funzione $\varphi$ di Eulero. L'algoritmo RSA a chiave pubblica (cenni)». Quando il docente pubblica gli argomenti, controllo e aggiorno.
>
> **Dove sta nel libro.** Capitolo 7: pp. 134–135 per gli omomorfismi tra classi resto, pp. 139–142 per il prodotto e la funzione di Eulero, pp. 149–150 per RSA. Sono le parti del capitolo 7 che nella [D17](D17_congruenze_classi_resto.html) e nella [D18](D18_invertibili_divisori_zero_eulero.html) avevo lasciato fuori perché usano i gruppi.
>
> **Che cosa serve all'esame.** Le prime tre sezioni e la regola sulla funzione di Eulero. RSA è un cenno: basta sapere come funziona.

## Il problema della buona definizione

Una classe resto ha tanti nomi: modulo 8, il 3 e l'11 stanno nella stessa classe, che si può scrivere con l'uno o con l'altro. Una funzione sulle classi si scrive quasi sempre con una formula sul **rappresentante**, e allora c'è un rischio: che la formula dia risultati diversi per due nomi della stessa classe. In quel caso non è una funzione.

**Un esempio che non funziona (libro, p. 135).** «Manda la classe di $n$ modulo 8 nella classe di $n$ modulo 5».

- Scritta con il 3, la classe va nella classe di 3 modulo 5.
- Scritta con l'11, va nella classe di 11 modulo 5, che è la classe di 1.

Un solo elemento di partenza, due risultati diversi: la regola non definisce una funzione.

**Un esempio che funziona.** «Manda la classe di $n$ modulo 8 nella classe di $n$ modulo 4». Ora il 3 dà la classe di 3 modulo 4, e l'11, che diviso per 4 dà resto 3, dà la stessa classe.

```grafico
titolo: I numeri 3 e 11 sono due nomi della stessa classe modulo 8. A sinistra, letti modulo 5, finiscono in due classi diverse: la regola non è una funzione. A destra, letti modulo 4, finiscono nella stessa classe: la funzione è ben definita. La differenza è che 4 divide 8, mentre 5 no
x: 0 10
y: 0 4.6
assi: no
griglia: no
poligono: 0.4 3.2 2.0 3.2 2.0 4.2 0.4 4.2 | grigio | pieno
testo: 1.2 3.7 | grigio | "3"
poligono: 2.6 3.2 4.2 3.2 4.2 4.2 2.6 4.2 | grigio | pieno
testo: 3.4 3.7 | grigio | "11"
freccia: 1.2 3.2 1.2 1.5 | rosa
freccia: 3.4 3.2 3.4 1.5 | rosa
poligono: 0.4 0.4 2.0 0.4 2.0 1.4 0.4 1.4 | rosa | pieno
testo: 1.2 0.9 | rosa | "resto 3"
poligono: 2.6 0.4 4.2 0.4 4.2 1.4 2.6 1.4 | rosa | pieno
testo: 3.4 0.9 | rosa | "resto 1"
testo: 2.3 2.4 | rosa | "mod 5"
poligono: 5.8 3.2 7.4 3.2 7.4 4.2 5.8 4.2 | grigio | pieno
testo: 6.6 3.7 | grigio | "3"
poligono: 8.0 3.2 9.6 3.2 9.6 4.2 8.0 4.2 | grigio | pieno
testo: 8.8 3.7 | grigio | "11"
freccia: 6.6 3.2 7.4 1.5 | verde
freccia: 8.8 3.2 8.0 1.5 | verde
poligono: 6.6 0.4 8.8 0.4 8.8 1.4 6.6 1.4 | verde | pieno
testo: 7.7 0.9 | verde | "resto 3"
testo: 9.3 2.3 | verde | "mod 4"
```

> [!METODO] Verificare che una funzione su $\mathbb{Z}_N$ è ben definita
> 1. Prendi due rappresentanti della stessa classe: $k$ e $k' = k + Nt$, con $t$ intero.
> 2. Applica la formula a $k'$.
> 3. Mostra che il risultato è lo stesso che per $k$: il pezzo in più, quello con $Nt$, deve sparire nel gruppo di arrivo.
>
> Per dire che **non** è ben definita basta un esempio: due numeri che differiscono di $N$ con risultati diversi. Di solito funziona già con 0 e $N$.

::: prova La regola «manda $[k]_6$ in $[k]_4$» è ben definita? Prova con 0 e 6.
No. $[0]_6 = [6]_6$, ma $[0]_4$ e $[6]_4 = [2]_4$ sono classi diverse.
:::

> [!RICORDA]
> - Ben definita: il risultato non dipende dal rappresentante.
> - Controllo: sostituisci $k$ con $k + Nt$.
> - Per dire di no: un esempio, spesso 0 e $N$.

## Da un modulo a un altro

Il caso dell'esempio ha una risposta generale.

> [!PROP] Ridurre il modulo (libro, proposizione 7.8)
> Siano $M$ e $N$ due interi con $M$ che divide $N$. Allora la funzione $\phi_{N,M} : \mathbb{Z}_N \to \mathbb{Z}_M$ data da $\phi_{N,M}([n]_N) = [n]_M$ è un omomorfismo suriettivo.

**Come si legge.** Se il modulo di arrivo divide quello di partenza, una classe si può leggere con il modulo più piccolo: due numeri che differiscono di un multiplo di 12 differiscono anche di un multiplo di 4. I gruppi sono quelli con la somma. Senza questa ipotesi la funzione non è nemmeno definita, come si è visto con 8 e 5.

> [!DIM] · Perché è vero
> **Ben definita.** Se $[n]_N = [n']_N$ allora $N$ divide $n - n'$. Siccome $M$ divide $N$, anche $M$ divide $n - n'$: $[n]_M = [n']_M$.
>
> **Omomorfismo.** $\phi([n]_N + [n']_N) = [n + n']_M = [n]_M + [n']_M$.
>
> **Suriettivo.** La classe $[n]_M$ è l'immagine di $[n]_N$.

Il nucleo sono le classi dei multipli del modulo di arrivo. Dalle classi modulo 12 a quelle modulo 4: le classi di 0, di 4 e di 8.

**Con un coefficiente.** Gli esercizi 7.1 e 7.2 del libro hanno funzioni in cui il rappresentante viene moltiplicato per un numero fisso $a$ prima di cambiare modulo. Il metodo è lo stesso: aggiungendo al rappresentante il modulo di partenza $N$, il risultato cresce di $aN$. Questo pezzo sparisce nel gruppo di arrivo solo se è un multiplo del modulo di arrivo.

| Funzione | $aN$ | Ben definita? | Nucleo |
|---|---|---|---|
| $\mathbb{Z}_8 \to \mathbb{Z}_{12}$, $[k] \mapsto [3k]$ | 24 | sì: 12 divide 24 | $\{\bar 0, \bar 4\}$ |
| $\mathbb{Z}_{14} \to \mathbb{Z}_{15}$, $[k] \mapsto [5k]$ | 70 | no: 15 non divide 70 | |
| $\mathbb{Z}_{12} \to \mathbb{Z}_{16}$, $[k] \mapsto [4k]$ | 48 | sì: 16 divide 48 | $\{\bar 0, \bar 4, \bar 8\}$ |
| $\mathbb{Z}_{10} \to \mathbb{Z}_6$, $[k] \mapsto [3k]$ | 30 | sì: 6 divide 30 | $\{\bar 0, \bar 2, \bar 4, \bar 6, \bar 8\}$ |

Quando è ben definita, è anche un omomorfismo, per la proprietà distributiva. Il nucleo si trova cercando i rappresentanti che, moltiplicati per il coefficiente, danno un multiplo del modulo di arrivo. Nella prima riga: il triplo di un numero è multiplo di 12 quando il numero è multiplo di 4.

> [!TRAPPOLA] Ben definita non vuol dire omomorfismo
> La funzione $\mathbb{Z}_{21} \to \mathbb{Z}_{42}$, $[k] \mapsto [2k + 3]$ (libro, esercizio 7.1) è ben definita: $2(k + 21) + 3 = 2k + 3 + 42$. Ma manda $\bar 0$ in $\bar 3$, quindi non è un omomorfismo. Sono due controlli diversi, e vanno fatti tutti e due, in quest'ordine.

::: prova La funzione $\mathbb{Z}_9 \to \mathbb{Z}_6$, $[k] \mapsto [2k]$ è ben definita? Se sì, calcola il nucleo.
$2 \cdot 9 = 18$ è multiplo di 6: sì. Il nucleo: $2k$ multiplo di 6, cioè $k$ multiplo di 3: $\{\bar 0, \bar 3, \bar 6\}$.
:::

> [!RICORDA]
> - $[n]_N \mapsto [n]_M$: ben definita quando $M$ divide $N$.
> - $[k]_N \mapsto [ak]_M$: ben definita quando $M$ divide $aN$.
> - Poi si controlla a parte che sia un omomorfismo.

## Da un gruppo di classi resto a un gruppo qualsiasi

Nella [D23](D23_omomorfismi_nucleo.html) l'omomorfismo delle potenze partiva dagli interi. All'esame parte spesso da un gruppo di classi resto, e manda la classe di $k$ nella potenza $g^k$. Qui la buona definizione non è gratis.

Cambiando rappresentante, $g^{k + Nt} = g^k \cdot (g^N)^t$. Il pezzo in più sparisce quando $g^N = e$, cioè quando $N$ è un multiplo del periodo di $g$.

> [!PROP] L'omomorfismo delle potenze sulle classi resto
> Sia $g$ un elemento di periodo $d$ in un gruppo $G$. La funzione $f : \mathbb{Z}_N \to G$, $f([k]_N) = g^k$, è ben definita esattamente quando $d$ divide $N$. In quel caso è un omomorfismo, il suo nucleo sono le classi dei multipli di $d$ e la sua immagine sono le potenze di $g$.

**Come si legge.** Il giro delle potenze è lungo quanto il periodo. Perché contare con un certo modulo abbia senso, in quel numero di passi il giro deve chiudersi un numero intero di volte. L'enunciato è scritto da me, mettendo insieme la dimostrazione della proposizione 7.7 del libro e le soluzioni ufficiali degli appelli.

**Con un coefficiente nell'esponente**, cioè con $ak$ al posto di $k$, la condizione diventa: il periodo divide $aN$. Il nucleo sono le classi per cui l'esponente è un multiplo del periodo.

**Un caso particolare (libro, proposizione 7.7).** Se il periodo dell'elemento è proprio il modulo, e le sue potenze sono tutto il gruppo, la funzione è un isomorfismo: ogni gruppo ciclico con $N$ elementi è isomorfo alle classi resto modulo $N$ con la somma. Il «Prova tu» della D23 sulle classi modulo 4 e sugli invertibili modulo 10 era questo.

::: prova In $S_5$ sia $\alpha = (1\,2\,3)$. La funzione $\mathbb{Z}_{10} \to S_5$, $[k] \mapsto \alpha^k$ è ben definita? E $\mathbb{Z}_{12} \to S_5$?
$\alpha$ ha periodo 3. 3 non divide 10: la prima non è ben definita ($\alpha^0 = \mathrm{id}$, ma $\alpha^{10} = \alpha$). 3 divide 12: la seconda sì, con nucleo $\{\bar 0, \bar 3, \bar 6, \bar 9\}$.
:::

> [!RICORDA]
> - $[k]_N \mapsto g^k$: ben definita quando il periodo di $g$ divide $N$.
> - $[k]_N \mapsto g^{ak}$: quando il periodo divide $aN$.
> - Nucleo: le classi dei $k$ per cui l'esponente è multiplo del periodo.

## Una classe modulo ab come coppia di classi

Un numero tra 0 e 5 si riconosce da due informazioni: se è pari o dispari, e quanto dà di resto nella divisione per 3. Per esempio l'unico numero dispari con resto 2 è 5.

```grafico
titolo: I sei numeri da 0 a 5 messi in una griglia: la riga dice il resto nella divisione per 2, la colonna il resto nella divisione per 3. Ogni casella contiene un numero e uno solo: conoscere i due resti è lo stesso che conoscere il numero modulo 6
x: 0 10
y: 0 4.4
assi: no
griglia: no
testo: 4.0 4.0 | grigio | "resto 0"
testo: 6.2 4.0 | grigio | "resto 1"
testo: 8.4 4.0 | grigio | "resto 2"
testo: 6.2 0.3 | grigio | "nella divisione per 3"
testo: 1.5 2.9 | grigio | "pari"
testo: 1.5 1.5 | grigio | "dispari"
poligono: 3.0 2.3 5.0 2.3 5.0 3.5 3.0 3.5 | blu | pieno
testo: 4.0 2.9 | blu | "0"
poligono: 5.2 2.3 7.2 2.3 7.2 3.5 5.2 3.5 | blu | pieno
testo: 6.2 2.9 | blu | "4"
poligono: 7.4 2.3 9.4 2.3 9.4 3.5 7.4 3.5 | blu | pieno
testo: 8.4 2.9 | blu | "2"
poligono: 3.0 0.9 5.0 0.9 5.0 2.1 3.0 2.1 | ambra | pieno
testo: 4.0 1.5 | ambra | "3"
poligono: 5.2 0.9 7.2 0.9 7.2 2.1 5.2 2.1 | ambra | pieno
testo: 6.2 1.5 | ambra | "1"
poligono: 7.4 0.9 9.4 0.9 9.4 2.1 7.4 2.1 | ambra | pieno
testo: 8.4 1.5 | ambra | "5"
```

> [!PROP] Il prodotto di due moduli (libro, proposizione 7.16)
> Sia $N = ab$ con $\mathrm{MCD}(a, b) = 1$. Allora la funzione $\phi : \mathbb{Z}_N \to \mathbb{Z}_a \times \mathbb{Z}_b$, $\phi([n]_N) = ([n]_a, [n]_b)$, è un isomorfismo: $(\mathbb{Z}_N, +) \simeq (\mathbb{Z}_a, +) \times (\mathbb{Z}_b, +)$.

**Come si legge.** A una classe si associa la coppia dei suoi due resti. Se i due moduli non hanno divisori comuni, coppie e classi si corrispondono una a una, e sommare le classi è lo stesso che sommare le coppie componente per componente. Il gruppo a destra è il gruppo prodotto della [D19](D19_operazioni_gruppi.html).

> [!DIM] · Perché è vero
> **Ben definita e omomorfismo.** Ognuna delle due componenti è una riduzione del modulo, e $a$ e $b$ dividono $N$: si applica la proposizione 7.8.
>
> **Iniettiva.** Il nucleo: le classi $[n]_N$ con $n$ multiplo di $a$ e di $b$, cioè del loro minimo comune multiplo. Siccome $\mathrm{MCD}(a, b) = 1$, il minimo comune multiplo è $ab = N$. Quindi nel nucleo c'è solo $[0]_N$, e per il criterio della D23 $\phi$ è iniettiva.
>
> **Suriettiva.** I due insiemi hanno lo stesso numero di elementi, $N = a \cdot b$. Una funzione iniettiva tra due insiemi finiti con lo stesso numero di elementi è anche suriettiva ([D06](D06_insiemi_finiti_inclusione_esclusione.html)).

**Se i due moduli hanno un divisore comune, non funziona.** Con 4 scritto come 2 per 2: i numeri 0 e 2 hanno tutti e due la coppia di resti zero e zero. La funzione non è iniettiva. I due gruppi non sono nemmeno isomorfi: le classi modulo 4 sono un gruppo ciclico, le coppie di classi modulo 2 no (libro, nota 7.19).

> [!NOTA] Il nome
> Letto al contrario, il risultato dice che un sistema di due congruenze, $n \equiv r \bmod a$ e $n \equiv s \bmod b$, con $a$ e $b$ senza divisori comuni, ha una soluzione e una sola modulo $ab$. È il **teorema cinese del resto**. Il libro non usa questo nome.

::: prova Trova il numero tra 0 e 11 che dà resto 2 nella divisione per 3 e resto 3 nella divisione per 4.
I numeri con resto 3 modulo 4 sono 3, 7, 11. Di questi, solo 11 dà resto 2 modulo 3. È 11, e per la proposizione non ce ne sono altri.
:::

> [!RICORDA]
> - $n \mapsto ([n]_a, [n]_b)$ è un isomorfismo quando $\mathrm{MCD}(a, b) = 1$ e $N = ab$.
> - Iniettiva per il nucleo, suriettiva per il conto degli elementi.
> - Con un divisore comune non è iniettiva.

## La funzione di Eulero di un prodotto

L'isomorfismo della sezione precedente rispetta anche il **prodotto**: la coppia dei resti di un prodotto è il prodotto, componente per componente, delle coppie dei due fattori. Quindi una classe è invertibile esattamente quando i suoi due resti sono invertibili, ciascuno con il suo modulo.

Con 12, scritto come 3 per 4:

| Invertibile modulo 12 | Coppia di resti (modulo 3, modulo 4) |
|---|---|
| 1 | $(1, 1)$ |
| 5 | $(2, 1)$ |
| 7 | $(1, 3)$ |
| 11 | $(2, 3)$ |

Gli invertibili modulo 3 sono 1 e 2, quelli modulo 4 sono 1 e 3: le coppie possibili sono 2 per 2, cioè 4, e sono proprio quelle della tabella.

> [!PROP] Moltiplicatività della funzione di Eulero (libro, proposizione 7.17)
> Siano $a$ e $b$ interi positivi con $\mathrm{MCD}(a, b) = 1$. Allora $\varphi(ab) = \varphi(a)\varphi(b)$.

**Come si legge.** Gli invertibili modulo il prodotto sono tanti quante le coppie fatte da un invertibile per ciascuno dei due moduli. È la regola usata nella D18 per calcolare la funzione di Eulero dalla fattorizzazione; là era senza dimostrazione, qui c'è il motivo.

Insieme alla formula per le potenze di un primo, $\varphi(p^e) = p^{e-1}(p - 1)$, basta per ogni numero:

$$\varphi(100) = \varphi(4)\,\varphi(25) = 2 \cdot 20 = 40 \qquad\qquad \varphi(72) = \varphi(8)\,\varphi(9) = 4 \cdot 6 = 24$$

> [!TRAPPOLA] Solo senza divisori comuni
> $24 = 4 \cdot 6$, ma $\varphi(24) = 8$ mentre $\varphi(4)\varphi(6) = 2 \cdot 2 = 4$ (libro, p. 140). Prima di spezzare un numero in due fattori bisogna che i fattori non abbiano divisori comuni: $24 = 3 \cdot 8$ va bene, e dà $2 \cdot 4 = 8$.

> [!NOTA] Una svista di stampa nel libro
> A p. 141 il primo esempio è stampato «$59825 = 3^2 \cdot 5 \cdot 11^3$». Quel prodotto fa 59895, e per 59895 il risultato $\varphi = 29040$ è giusto. L'avevo già segnalato nella D18.

::: prova Quanti elementi ha il gruppo degli invertibili di $\mathbb{Z}_{35}$? E quello delle coppie invertibili in $\mathbb{Z}_8 \times \mathbb{Z}_{15}$?
$\varphi(35) = \varphi(5)\varphi(7) = 4 \cdot 6 = 24$. Nel prodotto una coppia è invertibile quando lo sono le due componenti: $\varphi(8)\varphi(15) = 4 \cdot 8 = 32$. Il secondo è un punto del riepilogo degli esami del 2017.
:::

> [!RICORDA]
> - $\varphi(ab) = \varphi(a)\varphi(b)$ quando $\mathrm{MCD}(a, b) = 1$.
> - Viene dall'isomorfismo: invertibile modulo $ab$ vuol dire invertibile modulo $a$ e modulo $b$.
> - Con un divisore comune la regola è falsa.

## L'algoritmo RSA, in breve

Il teorema di Eulero della [D22](D22_fermat_eulero_omomorfismi.html) è alla base del modo più diffuso di cifrare i dati che viaggiano in rete. Il libro lo racconta nella nota 7.27, con due personaggi: Anna deve ricevere un messaggio segreto da Bruno.

| Passo | Chi | Che cosa fa |
|---|---|---|
| 1 | Anna | sceglie due primi grandi $p$ e $q$; calcola $n = pq$ e $\varphi(n) = (p - 1)(q - 1)$ |
| 2 | Anna | sceglie $e$ e $d$ con $de \equiv 1 \bmod \varphi(n)$ |
| 3 | Anna | pubblica $n$ ed $e$; tiene segreti $p$, $q$ e $d$ |
| 4 | Bruno | ha un messaggio $m$, un numero più piccolo di $p$ e di $q$; calcola $h = m^e \bmod n$ e lo spedisce |
| 5 | Anna | calcola $h^d \bmod n$ e ritrova $m$ |

La coppia pubblicata al passo 3 è la **chiave pubblica**. Al passo 2, $d$ è l'inverso di $e$ modulo la funzione di Eulero di $n$: si trova con l'algoritmo di Euclide, come nella D18.

```grafico
titolo: Lo schema di RSA. Bruno conosce solo la chiave pubblica, n ed e, e con quella cifra il messaggio m. Sul canale viaggia h, che chiunque può leggere. Solo Anna ha l'esponente segreto d, che riporta h al messaggio di partenza
x: 0 10
y: 0 4.2
assi: no
griglia: no
poligono: 0.3 1.3 2.5 1.3 2.5 3.1 0.3 3.1 | blu | pieno
testo: 1.4 2.6 | blu | "Bruno"
testo: 1.4 1.8 | blu | "ha m"
freccia: 2.5 2.2 7.5 2.2 | ambra
testo: 5.0 2.7 | ambra | "h = m alla e, mod n"
testo: 5.0 1.7 | grigio | "tutti vedono h"
poligono: 7.5 1.3 9.7 1.3 9.7 3.1 7.5 3.1 | verde | pieno
testo: 8.6 2.6 | verde | "Anna"
testo: 8.6 1.8 | verde | "h alla d"
segmento: 8.6 3.1 8.6 3.5 | verde
segmento: 8.6 3.5 1.4 3.5 | verde
freccia: 1.4 3.5 1.4 3.15 | verde
testo: 5.0 3.9 | verde | "pubblica n ed e"
testo: 8.6 0.7 | verde | "ritrova m"
```

**Perché torna il messaggio.** Il prodotto $de$ è 1 più un multiplo di $\varphi(n)$: chiamiamo $t$ quante volte. Allora, modulo $n$:

$$h^d \equiv (m^e)^d = m^{de}$$

$$m^{de} = m \cdot \left(m^{\varphi(n)}\right)^t \equiv m \cdot 1 = m$$

L'ultimo passaggio è il teorema di Eulero, che si può usare perché il messaggio, più piccolo dei due primi, non ha divisori comuni con il loro prodotto.

**Un esempio con numeri piccoli**, mio, controllato con un programma.

| Passo | Conto |
|---|---|
| i primi | $p = 3$, $q = 11$: $n = 33$ e $\varphi(n) = 2 \cdot 10 = 20$ |
| gli esponenti | $e = 3$ e $d = 7$, perché $3 \cdot 7 = 21 \equiv 1 \bmod 20$ |
| Bruno cifra $m = 4$ | $h = 4^3 = 64 \equiv 31 \bmod 33$ |
| Anna decifra | $31 \equiv -2$, quindi $31^7 \equiv (-2)^7 = -128 \equiv 4 \bmod 33$ |

Torna 4, il messaggio di partenza.

**Perché è sicuro.** Chi intercetta il messaggio cifrato conosce anche la chiave pubblica. Per trovare l'esponente segreto gli servirebbe la funzione di Eulero di $n$, cioè i due primi: dovrebbe fattorizzare $n$. Con primi di centinaia di cifre nessuno sa farlo in tempi ragionevoli.

::: prova Con $p = 5$ e $q = 7$: quanto valgono $n$ e $\varphi(n)$? Se $e = 5$, quale $d$ tra 1 e 23 funziona?
$n = 35$, $\varphi(n) = 4 \cdot 6 = 24$. Serve $5d \equiv 1 \bmod 24$: $5 \cdot 5 = 25$, quindi $d = 5$.
:::

> [!RICORDA]
> - Chiave pubblica: $n = pq$ ed $e$. Segreto: $d$, l'inverso di $e$ modulo $\varphi(n)$.
> - Si cifra elevando a $e$, si decifra elevando a $d$.
> - Funziona per il teorema di Eulero; è sicuro perché fattorizzare $n$ è difficile.

## I simboli di questa lezione

| Simbolo | Si legge | Vuol dire | Esempio |
|---|---|---|---|
| $[n]_N$ | «classe di enne modulo enne grande» | la classe resto di $n$ modulo $N$ | $[11]_8 = [3]_8$ |
| $[k]_N \mapsto [ak]_M$ | «la classe di cappa va nella classe di a cappa» | una funzione tra classi resto data sul rappresentante | $[k]_8 \mapsto [3k]_{12}$ |
| $\mathbb{Z}_a \times \mathbb{Z}_b$ | «zeta a per zeta bi» | le coppie fatte da una classe modulo $a$ e una modulo $b$ | $(\bar 1, \bar 2)$ in $\mathbb{Z}_2 \times \mathbb{Z}_3$ |
| $\simeq$ | «isomorfo a» | c'è un isomorfismo tra i due gruppi | $\mathbb{Z}_6 \simeq \mathbb{Z}_2 \times \mathbb{Z}_3$ |
| $\varphi(ab)$ | «fi di a bi» | la funzione di Eulero di un prodotto | $\varphi(35) = 24$ |
| $m^e \bmod n$ | «emme alla e modulo enne» | il resto di $m^e$ nella divisione per $n$ | $4^3 \bmod 33 = 31$ |

## Verso l'esame

La prova di **Matematica Discreta**, la parte 1 di MDAG, è scritta ed è la stessa per i canali A, B e C. Le regole del 2025/26: 10 domande a risposta multipla da 1 punto, con sbarramento a 6, e 2 problemi; 2 ore; libro, appunti e calcolatrice non programmabile ammessi. Gli appelli 2026/27 sono il 19/01/2027 e il 03/02/2027 alle 14:00 ([scheda del corso](https://github.com/DonFlammer/unito-informatica/blob/main/contesto_ai/MDAG/corso.md)).

**Che cosa serve di questa lezione**

1. **«Verificare che $f$ è ben definita ed è un omomorfismo. Determinarne il nucleo»**, con $f$ che parte da un gruppo di classi resto: prova del 2021/22, riepilogo del 2018, appello del 03/02/2026.
2. **Decidere se una funzione tra classi resto è ben definita**: esercizi 7.1 e 7.2 del libro.
3. **$\varphi$ di un prodotto** e il numero degli invertibili di un prodotto di gruppi: riepilogo del 2017.
4. RSA: non l'ho trovato in nessuna prova. Basta saperlo raccontare.

### Una domanda vera, letta insieme

**Prova scritta del 2021/22, problema 1, punto 3.** In $S_9$ si considera $\pi = (2\,9\,1\,3\,5\,6)(4\,8\,7)(1\,4\,3\,8\,6)$. Verificare che la funzione $f : \mathbb{Z}_8 \to S_9$, $f(\bar k) = \pi^{5k}$, è ben definita ed è un omomorfismo. Determinarne poi il nucleo.

**In pratica chiede:** il periodo di $\pi$, poi i tre controlli nell'ordine: ben definita, omomorfismo, nucleo.

> [!ESEMPIO] · la soluzione, passo per passo
> **1. Il periodo.** In cicli disgiunti, leggendo da destra: $\pi = (1\,8\,2\,9)(3\,7\,4\,5\,6)$. Tipo $(5, 4)$, periodo $\mathrm{mcm}(5, 4) = 20$.
>
> **2. Ben definita.** Cambiando rappresentante, $k$ diventa $k + 8t$ e l'esponente $5k$ diventa $5k + 40t$. Siccome 40 è multiplo del periodo 20, $\pi^{40t} = \mathrm{id}$ e $\pi^{5k + 40t} = \pi^{5k}$.
>
> **3. Omomorfismo.** $f(\bar m + \bar n) = \pi^{5(m + n)} = \pi^{5m} \circ \pi^{5n} = f(\bar m) \circ f(\bar n)$.
>
> **4. Il nucleo.** $\pi^{5k} = \mathrm{id}$ quando $5k$ è multiplo di 20, cioè quando $k$ è multiplo di 4. Tra le classi modulo 8: $\ker(f) = \{\bar 0, \bar 4\}$.
>
> È la soluzione ufficiale. Il nucleo ha due elementi: $f$ non è iniettiva.

> [!ESAME] Appello del 03/02/2026, problema 2, versione A, punto c)
> «Dimostrare che la funzione $f : \mathbb{Z}_{20} \to \mathbb{Z}_{11}^\times$, $[n]_{20} \mapsto [2]_{11}^n$, è ben definita ed è un omomorfismo. Dire se $f$ è iniettiva.»
>
> Dal punto precedente dello stesso problema, $[2]_{11}$ ha periodo 10 (è nella D22). **Ben definita**: l'esponente $n$ diventa $n + 20t$, e $2^{20} = (2^{10})^2 \equiv 1$ modulo 11, quindi il risultato non cambia. **Omomorfismo**: $f([n] + [m]) = [2]^{n + m} = [2]^n [2]^m$; si va dalla somma al prodotto. **Nucleo**: $2^n \equiv 1$ quando 10 divide $n$; in $\mathbb{Z}_{20}$ sono $[0]$ e $[10]$. Il nucleo ha due elementi: $f$ **non è iniettiva**. È la soluzione ufficiale.

> [!ESAME] Riepilogo degli esami del 2018, esercizio 2, punto c)
> «Sia $\sigma = (1\,4)(2\,5\,3) \in S_5$. Dimostrare che $f([k]) = \sigma^{2k}$ definisce un omomorfismo $f : \mathbb{Z}_{18} \to S_5$ e se ne calcolino nucleo e immagine.»
>
> $\sigma$ ha periodo 6. **Ben definita**: $2(k + 18t) = 2k + 36t$, e 36 è multiplo di 6. **Omomorfismo**: $\sigma^{2k}\sigma^{2l} = \sigma^{2(k + l)}$. **Immagine**: le potenze di $\sigma$ con esponente pari, $\{\mathrm{id}, \sigma^2, \sigma^4\}$. **Nucleo**: $2k$ multiplo di 6, cioè $k$ multiplo di 3: $\{[0], [3], [6], [9], [12], [15]\}$. È la soluzione ufficiale.

### Errori da evitare

- Saltare la buona definizione e partire dall'omomorfismo: è il primo punto, e vale punti.
- Controllare la buona definizione con il modulo di arrivo invece che con quello di partenza: il rappresentante cambia di multipli del modulo di **partenza**.
- Scrivere il nucleo come insieme di interi quando il dominio è $\mathbb{Z}_N$: sono classi, e sono in numero finito.
- Usare $\varphi(ab) = \varphi(a)\varphi(b)$ con due fattori che hanno un divisore comune.
- In RSA, calcolare $d$ come inverso di $e$ modulo $n$: è modulo $\varphi(n)$.

## Quiz

```quiz
D: (Prova scritta del 2021/22, problema 1.) In $S_9$ la permutazione $\pi$ ha periodo 20, e $f : \mathbb{Z}_8 \to S_9$ è data da $f(\bar k) = \pi^{5k}$. Qual è il nucleo di $f$?
+ $\{\bar 0, \bar 4\}$
- $\{\bar 0\}$
- $\{\bar 0, \bar 2, \bar 4, \bar 6\}$
- $4\mathbb{Z}$
- $\{\bar 0, \bar 5\}$
= $5k$ dev'essere multiplo di 20, cioè $k$ multiplo di 4: nelle classi modulo 8 sono $\bar 0$ e $\bar 4$. La più insidiosa è $4\mathbb{Z}$: l'idea è giusta, ma il dominio è $\mathbb{Z}_8$ e il nucleo è fatto di classi, non di interi.

D: (Appello del 03/02/2026, problema 2, versione A.) La funzione $f : \mathbb{Z}_{20} \to \mathbb{Z}_{11}^\times$, $[n]_{20} \mapsto [2]_{11}^n$, è un omomorfismo ben definito. Sapendo che $[2]_{11}$ ha periodo 10, $f$ è iniettiva?
+ no: il nucleo è $\{[0], [10]\}$
- sì: il nucleo è $\{[0]\}$
- no: il nucleo è $\{[0], [5], [10], [15]\}$
- sì: perché 2 genera $\mathbb{Z}_{11}^\times$
- no: perché $f$ non è suriettiva
= $2^n \equiv 1$ modulo 11 quando 10 divide $n$, e in $\mathbb{Z}_{20}$ succede per 0 e per 10. La più insidiosa è «sì: perché 2 genera $\mathbb{Z}_{11}^\times$»: quello rende $f$ suriettiva, non iniettiva; il dominio ha 20 elementi e il gruppo di arrivo 10.

D: (Riepilogo degli esami del 2018, esercizio 2.) Con $\sigma = (1\,4)(2\,5\,3)$ e $f : \mathbb{Z}_{18} \to S_5$, $f([k]) = \sigma^{2k}$, quanti elementi ha l'immagine di $f$?
N: 3
= $\sigma$ ha periodo 6, e le potenze con esponente pari sono tre: l'identità, $\sigma^2$ e $\sigma^4$.

D: (Libro, esercizio 7.1.) Quale di queste regole **non** definisce una funzione?
+ $\mathbb{Z}_{14} \to \mathbb{Z}_{15}$, $[k] \mapsto [5k]$
- $\mathbb{Z}_8 \to \mathbb{Z}_{12}$, $[k] \mapsto [3k]$
- $\mathbb{Z}_{12} \to \mathbb{Z}_{16}$, $[k] \mapsto [4k]$
- $\mathbb{Z}_{21} \to \mathbb{Z}_{42}$, $[k] \mapsto [2k + 3]$
- $\mathbb{Z}_{10} \to \mathbb{Z}_6$, $[k] \mapsto [3k]$
= Cambiando $k$ in $k + 14$ il risultato cambia di 70, che non è multiplo di 15. La più insidiosa è $[k] \mapsto [2k + 3]$ da $\mathbb{Z}_{21}$ a $\mathbb{Z}_{42}$: non è un omomorfismo, ma è ben definita, perché il risultato cambia di 42.

D: La funzione $\mathbb{Z}_N \to \mathbb{Z}_M$ che manda $[n]_N$ in $[n]_M$ è ben definita esattamente quando:
+ $M$ divide $N$
- $N$ divide $M$
- $\mathrm{MCD}(M, N) = 1$
- $M$ è più piccolo di $N$
- $M$ e $N$ sono primi
= Due numeri che differiscono di un multiplo di $N$ devono differire di un multiplo di $M$. La più insidiosa è «$M$ è più piccolo di $N$»: non basta, da $\mathbb{Z}_8$ a $\mathbb{Z}_5$ la regola non funziona.

D: (Riepilogo degli esami del 2017, esercizio 3.) Quanti sono gli elementi invertibili di $\mathbb{Z}_{12} \times \mathbb{Z}_{10}$, cioè le coppie con tutte e due le componenti invertibili?
+ 16
- 8
- 120
- 32
- 40
= $\varphi(12)\varphi(10) = 4 \cdot 4$. La più insidiosa è 32: è il numero per l'altro prodotto dello stesso esercizio, $\mathbb{Z}_8 \times \mathbb{Z}_{15}$, dove $\varphi(8)\varphi(15) = 4 \cdot 8$.

D: Quanto vale $\varphi(24)$?
+ 8
- 4
- 12
- 6
- 23
= $24 = 3 \cdot 8$ con fattori senza divisori comuni: $\varphi(3)\varphi(8) = 2 \cdot 4$. La più insidiosa è 4: viene da $\varphi(4)\varphi(6)$, ma 4 e 6 hanno il divisore comune 2 e la regola non si applica.

D: In RSA con $p = 3$, $q = 11$ ed $e = 3$, qual è l'esponente segreto $d$?
N: 7
= $\varphi(33) = 2 \cdot 10 = 20$, e $3 \cdot 7 = 21$ dà resto 1 nella divisione per 20.
```

## Esercizi

::: esercizio base Riscaldamento: due nomi
Scrivi tre rappresentanti diversi della classe $[5]_{12}$.
::: soluzione
Per esempio 5, 17, $-7$: differiscono di multipli di 12.
:::

::: esercizio base Riscaldamento: ridurre il modulo
In quale classe modulo 4 va la classe $[10]_{12}$ con la riduzione del modulo? E $[7]_{12}$?
::: soluzione
$[10]_4 = [2]_4$ e $[7]_4 = [3]_4$.
:::

::: esercizio base Riscaldamento: la coppia dei resti
Quale coppia in $\mathbb{Z}_3 \times \mathbb{Z}_5$ corrisponde alla classe $[13]_{15}$?
::: soluzione
$13$ dà resto 1 modulo 3 e resto 3 modulo 5: $(\bar 1, \bar 3)$.
:::

::: esercizio base Riscaldamento: Eulero di un prodotto
Calcola $\varphi(77)$ e $\varphi(60)$.
::: soluzione
$\varphi(77) = \varphi(7)\varphi(11) = 6 \cdot 10 = 60$. $60 = 4 \cdot 3 \cdot 5$: $\varphi(60) = 2 \cdot 2 \cdot 4 = 16$.
:::

::: esercizio medio Ben definite o no (libro, esercizio 7.2)
Verifica che le funzioni $\mathbb{Z}_{10} \to \mathbb{Z}_6$, $[k] \mapsto [3k]$ e $\mathbb{Z}_{42} \to \mathbb{Z}_{36}$, $[k] \mapsto [6k]$ sono omomorfismi ben definiti e calcolane il nucleo.
::: soluzione
Prima: $3 \cdot 10 = 30$ è multiplo di 6, quindi è ben definita; $3(h + k) = 3h + 3k$; nucleo: $3k$ multiplo di 6, cioè $k$ pari: $\{\bar 0, \bar 2, \bar 4, \bar 6, \bar 8\}$. Seconda: $6 \cdot 42 = 252 = 36 \cdot 7$, ben definita; nucleo: $6k$ multiplo di 36, cioè $k$ multiplo di 6: $\{\bar 0, \bar 6, \bar{12}, \bar{18}, \bar{24}, \bar{30}, \bar{36}\}$.
:::

::: esercizio medio Un sistema di due congruenze
Trova il numero tra 0 e 34 che dà resto 3 nella divisione per 5 e resto 2 nella divisione per 7.
::: soluzione
I numeri con resto 2 modulo 7: 2, 9, 16, 23, 30. I loro resti modulo 5: 2, 4, 1, 3, 0. È 23. Per la proposizione 7.16 è l'unico, perché 5 e 7 non hanno divisori comuni.
:::

::: esercizio esame Ben definita, omomorfismo, nucleo
«In $S_7$ sia $\alpha = (1\,2\,3\,4)(5\,6\,7)$. Verificare che $f : \mathbb{Z}_{24} \to S_7$, $f(\bar k) = \alpha^{3k}$, è ben definita ed è un omomorfismo. Determinarne nucleo e immagine.»
::: soluzione
$\alpha$ ha periodo $\mathrm{mcm}(4, 3) = 12$. **Ben definita**: $3(k + 24t) = 3k + 72t$, e 72 è multiplo di 12. **Omomorfismo**: $\alpha^{3(h + k)} = \alpha^{3h} \circ \alpha^{3k}$. **Nucleo**: $3k$ multiplo di 12, cioè $k$ multiplo di 4: $\{\bar 0, \bar 4, \bar 8, \bar{12}, \bar{16}, \bar{20}\}$. **Immagine**: le potenze di $\alpha$ con esponente multiplo di 3: $\mathrm{id}$, $\alpha^3$, $\alpha^6$, $\alpha^9$. Sono 4 elementi, e $6 \cdot 4 = 24$: il numero di elementi del nucleo per quello dell'immagine dà l'ordine del dominio.
:::

::: esercizio difficile Perché non isomorfi
Spiega perché $\mathbb{Z}_4$ e $\mathbb{Z}_2 \times \mathbb{Z}_2$, tutti e due con la somma e con 4 elementi, non sono isomorfi.
::: soluzione
In $\mathbb{Z}_2 \times \mathbb{Z}_2$ ogni elemento sommato con sé stesso dà $(\bar 0, \bar 0)$: tutti gli elementi diversi dal neutro hanno periodo 2. In $\mathbb{Z}_4$ la classe $\bar 1$ ha periodo 4. Un isomorfismo conserva le potenze, e quindi il periodo: un elemento di periodo 4 dovrebbe andare in un elemento di periodo 4, che dall'altra parte non c'è.
:::

## Domande di ripasso

::: domanda Che cosa vuol dire che una funzione sulle classi resto è ben definita?
Che il risultato non dipende dal rappresentante scelto: due numeri della stessa classe danno lo stesso valore.
:::

::: domanda Quando la riduzione da Z_N a Z_M è ben definita?
Quando M divide N.
:::

::: domanda Quando la funzione che manda la classe di k modulo N in g alla k è ben definita?
Quando il periodo di g divide N, cioè quando g alla N è il neutro.
:::

::: domanda Che cosa dice la proposizione sul prodotto di due moduli?
Se a e b non hanno divisori comuni, la funzione che manda una classe modulo ab nella coppia dei suoi resti modulo a e modulo b è un isomorfismo.
:::

::: domanda Come funziona RSA, in due frasi?
Chi riceve pubblica il prodotto n di due primi e un esponente e, e tiene segreto l'inverso d di e modulo la funzione di Eulero di n. Chi spedisce eleva il messaggio a e modulo n; chi riceve eleva a d e ritrova il messaggio, per il teorema di Eulero.
:::

## Glossario

```glossario
Ben definita | Detto di una funzione sulle classi resto il cui valore non dipende dal rappresentante scelto.
Rappresentante | Un numero qualsiasi della classe resto, usato per scriverla.
Riduzione del modulo | La funzione che legge una classe modulo N come classe modulo un divisore M di N.
Gruppo prodotto | Le coppie fatte da un elemento di un gruppo e uno di un altro, con l'operazione componente per componente.
Teorema cinese del resto | Un sistema di due congruenze con moduli senza divisori comuni ha una sola soluzione modulo il prodotto dei moduli.
Moltiplicatività | La proprietà della funzione di Eulero: il valore su un prodotto di fattori senza divisori comuni è il prodotto dei valori.
RSA | Algoritmo di cifratura a chiave pubblica basato sul teorema di Eulero e sulla difficoltà di fattorizzare.
Chiave pubblica | In RSA, la coppia fatta dal prodotto dei due primi e dall'esponente per cifrare.
```

## Checklist

```checklist
- So spiegare che cosa vuol dire «ben definita» e controllarlo cambiando rappresentante.
- So quando la riduzione del modulo è ben definita.
- So decidere se una funzione del tipo k va in a per k tra classi resto è ben definita, e calcolarne il nucleo.
- So trattare una funzione dalle classi resto alle potenze di una permutazione: ben definita, omomorfismo, nucleo, immagine.
- So perché le classi modulo ab corrispondono alle coppie di classi quando a e b non hanno divisori comuni.
- So calcolare la funzione di Eulero di un prodotto, e quando la regola non vale.
- So raccontare come funziona RSA e perché torna il messaggio.
```

## Fonti

- A. Mori, *Lezioni di Matematica Discreta* (testo del canale B), cap. 7 «Aritmetica modulare»: pp. 134–135 (proposizioni 7.6, 7.7 e 7.8, l'esempio di 8 e 5), pp. 139–142 (proposizioni 7.16 e 7.17 con le dimostrazioni, l'esempio di 24, nota 7.19), pp. 149–150 (nota 7.27 su RSA), esercizi 7.1 e 7.2 (soluzioni mie).
- Diario delle lezioni del canale B 2025/26, lezione 24.
- Prova scritta del 2021/22, problema 1; appello di Matematica Discreta del 03/02/2026; riepilogo degli esami del 2018, esercizio 2; riepilogo degli esami del 2017, esercizio 3. Tutti con le soluzioni ufficiali.
- L'esempio di RSA con $n = 33$ è mio. Tutti i conti sono ricontrollati con un programma.
