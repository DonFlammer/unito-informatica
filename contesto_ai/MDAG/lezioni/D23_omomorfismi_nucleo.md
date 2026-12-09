---
corso: MDAG
modulo: MD
lezione: D23
titolo: Proprietà degli omomorfismi e nucleo
data: 2026-12-04
docenti: Andrea Mori, Ignazio Longhi e Lea Terracini
sopratitolo: Parte 1 (modA) · Matematica Discreta · Canali A, B e C · Lezione D23
descrizione: >-
  Appunti della lezione D23 di Matematica Discreta (MDAG, parte 1, canali A, B e C): che cosa conserva un omomorfismo
  (neutro, inversi, potenze, sottogruppi), come si usa per dire che una funzione non è un omomorfismo, i nomi
  monomorfismo, epimorfismo, isomorfismo, il nucleo, e il criterio «iniettivo esattamente quando il nucleo contiene
  solo il neutro», con il problema d'esame del 14/01/2025.
lede: >-
  Per sapere se un omomorfismo è iniettivo non serve confrontare tutte le coppie di elementi: basta guardare che cosa
  finisce sul neutro. Quell'insieme è il nucleo, ed è la cosa che i problemi d'esame chiedono di calcolare.
materiale: libro
scheda:
  Libro: A. Mori, Lezioni di Matematica Discreta, cap. 6, pp. 120–126
  Docenti: Andrea Mori (canale B), Ignazio Longhi e Lea Terracini (canali A e C) · A.A. 2026/27
  Tempo di studio: 1 ora e mezza
fonte: >-
  A. Mori, Lezioni di Matematica Discreta (testo del canale B), cap. 6 «Gruppi», pp. 120–126 (proposizione 6.18,
  definizioni 6.19 e 6.20, teorema 6.21, l'omomorfismo delle potenze); esercizi 6.14 e 6.15; diario delle lezioni del
  canale B 2025/26, lezione 23; appello di Matematica Discreta del 14/01/2025, problema 1
appunti_html: appunti/MDAG/D23_omomorfismi_nucleo.html
genera_html: true
---

## In breve

- Un omomorfismo manda il **neutro nel neutro**, l'**inverso nell'inverso** e le **potenze nelle potenze**.
- Queste proprietà servono anche al contrario: una funzione che non manda il neutro nel neutro **non** è un omomorfismo.
- L'**immagine** di un omomorfismo è un sottogruppo del gruppo di arrivo.
- Un omomorfismo biiettivo si chiama **isomorfismo**: due gruppi isomorfi sono lo stesso gruppo con i nomi degli elementi cambiati.
- Il **nucleo** è l'insieme degli elementi che finiscono sul neutro. È un sottogruppo del gruppo di partenza.
- Un omomorfismo è **iniettivo esattamente quando il nucleo contiene solo il neutro**.
- Per la funzione che manda un intero nella potenza di un elemento fissato con quell'esponente: il nucleo sono i multipli del periodo dell'elemento, l'immagine sono le sue potenze.

> [!CANALI]
> Matematica Discreta ha **lo stesso programma e la stessa prova d'esame** nei canali A, B e C: questi appunti valgono per tutti e tre. Nel canale B è la lezione di venerdì 04/12/2026, dalle 9 alle 11, con Andrea Mori. Gli argomenti di questa lezione non li ho: li ho ricostruiti dal diario dell'anno scorso, in cui la ventitreesima lezione era «Proprietà generali degli omomorfismi di gruppi. Nucleo di un omomorfismo. Un omomorfismo è iniettivo se e soltanto [se] il nucleo è banale». Quando il docente pubblica gli argomenti, controllo e aggiorno.
>
> **Dove sta nel libro.** Capitolo 6, pp. 120–124, più l'omomorfismo delle potenze alle pp. 125–126. Continua la [D22](D22_fermat_eulero_omomorfismi.html), dove c'è la definizione di omomorfismo.
>
> **Una parola.** Il libro dice «nucleo banale» per il nucleo fatto dal solo neutro, e «sottogruppo banale» per $\{e\}$: all'esame si può scrivere così.

## Che cosa conserva un omomorfismo

La definizione di omomorfismo parla solo del prodotto di due elementi. Da quella sola richiesta ne seguono altre: un omomorfismo rispetta tutto quello che in un gruppo si costruisce con l'operazione.

> [!PROP] Proprietà degli omomorfismi (libro, proposizione 6.18, punti 1–3)
> Sia $\phi : G \to H$ un omomorfismo di gruppi. Allora:
>
> 1. $\phi(e_G) = e_H$;
> 2. $\phi(g^{-1}) = \phi(g)^{-1}$ per ogni $g$;
> 3. $\phi(g^n) = \phi(g)^n$ per ogni $g$ e ogni intero $n$.

**Come si legge.** Il neutro di $G$ va nel neutro di $H$. L'immagine dell'inverso è l'inverso dell'immagine. L'immagine di una potenza è la potenza dell'immagine. Con la somma al posto del prodotto: $\phi(0) = 0$, $\phi(-g) = -\phi(g)$, $\phi(ng) = n\phi(g)$.

> [!DIM] · Perché valgono
> **1.** $e_G * e_G = e_G$. Applicando $\phi$: $\phi(e_G) \star \phi(e_G) = \phi(e_G)$. Per la legge di cancellazione in $H$ ([D19](D19_operazioni_gruppi.html)) resta $\phi(e_G) = e_H$.
>
> **2.** $g * g^{-1} = e_G$. Applicando $\phi$ e usando il punto 1: $\phi(g) \star \phi(g^{-1}) = e_H$. Quindi $\phi(g^{-1})$ è l'inverso di $\phi(g)$.
>
> **3.** Per $n$ positivo si applica la definizione $n - 1$ volte; per $n$ negativo si usa il punto 2.

**L'uso al contrario.** Se una di queste tre cose fallisce, la funzione non è un omomorfismo. È il modo più rapido per dire di no (libro, p. 121).

| Funzione | Gruppi | Che cosa fallisce |
|---|---|---|
| $f(n) = an + b$ con $b \ne 0$ | $(\mathbb{Z}, +) \to (\mathbb{Z}, +)$ | $f(0) = b$, non 0: il neutro non va nel neutro |
| $f(x) = \lvert x \rvert$ | $(\mathbb{R}, +) \to (\mathbb{R}, +)$ | $f(-1) = 1$, mentre $-f(1) = -1$: l'opposto non va nell'opposto |

Attenzione al verso: mandare il neutro nel neutro è **necessario**, non sufficiente. Il valore assoluto manda 0 in 0 e non è un omomorfismo lo stesso.

::: prova La funzione $f(n) = 2n + 1$ da $(\mathbb{Z}, +)$ a $(\mathbb{Z}, +)$ è un omomorfismo? Rispondi in una riga.
No: $f(0) = 1$, e un omomorfismo manda il neutro, che qui è 0, nel neutro.
:::

> [!RICORDA]
> - $\phi(e) = e$, $\phi(g^{-1}) = \phi(g)^{-1}$, $\phi(g^n) = \phi(g)^n$.
> - Se il neutro non va nel neutro: non è un omomorfismo.
> - Se ci va: bisogna ancora controllare la definizione.

## Immagine e controimmagine di un sottogruppo

Un omomorfismo non rispetta solo i singoli elementi, ma anche i sottogruppi: ne manda uno in uno, e ne riporta indietro uno in uno.

> [!PROP] Sottogruppi e omomorfismi (libro, proposizione 6.18, punti 4 e 5)
> Sia $\phi : G \to H$ un omomorfismo.
>
> 4. Se $G_1$ è un sottogruppo di $G$, la sua immagine $\phi(G_1)$ è un sottogruppo di $H$.
> 5. Se $H_1$ è un sottogruppo di $H$, la sua controimmagine $\phi^{-1}(H_1)$ è un sottogruppo di $G$.

**Come si legge.** Immagine e controimmagine sono quelle della [D04](D04_funzioni_immagini_controimmagini.html): l'immagine di $G_1$ è l'insieme dei valori che $\phi$ prende sugli elementi di $G_1$; la controimmagine di $H_1$ è l'insieme degli elementi di $G$ che $\phi$ manda dentro $H_1$. Tutte e due si dimostrano con il criterio della [D20](D20_sottogruppi.html).

I due casi che servono sempre:

- prendendo come $G_1$ **tutto** $G$: l'**immagine** di $\phi$, cioè l'insieme di tutti i valori che prende, è un sottogruppo di $H$;
- prendendo come $H_1$ il sottogruppo $\{e_H\}$: la sua controimmagine è un sottogruppo di $G$. È il nucleo, due sezioni più sotto.

**Esempio.** La funzione $\phi(k) = 3k$ da $(\mathbb{Z}, +)$ in sé. La sua immagine è l'insieme dei multipli di 3: il sottogruppo $3\mathbb{Z}$. L'immagine del sottogruppo $2\mathbb{Z}$ dei pari è $6\mathbb{Z}$.

::: prova L'omomorfismo $\phi(x) = x^2$ va dai reali non nulli con il prodotto in sé. Qual è la sua immagine? È un sottogruppo?
I quadrati dei reali non nulli sono i reali positivi. Sono un sottogruppo: il prodotto di due positivi è positivo, 1 è positivo, l'inverso di un positivo è positivo.
:::

> [!RICORDA]
> - L'immagine di un sottogruppo è un sottogruppo.
> - La controimmagine di un sottogruppo è un sottogruppo.
> - In particolare l'immagine di $\phi$ è un sottogruppo di $H$.

## I nomi: iniettivo, suriettivo, isomorfismo

Un omomorfismo è prima di tutto una funzione, quindi può essere iniettivo, suriettivo, biiettivo. Per gli omomorfismi questi casi hanno un nome.

> [!DEF] I tipi di omomorfismo (libro, definizione 6.19)
> Sia $\phi : G \to H$ un omomorfismo. Se $\phi$ è iniettivo è un **monomorfismo**; se è suriettivo, un **epimorfismo**; se è biiettivo, un **isomorfismo**. Se $G = H$ è un **endomorfismo**, e un endomorfismo biiettivo è un **automorfismo**. Se esiste un isomorfismo tra $G$ e $H$ i due gruppi sono **isomorfi**, e si scrive $G \simeq H$.

**Come si legge.** Il nome che conta è **isomorfismo**. Due gruppi isomorfi hanno gli stessi elementi a meno del nome e la stessa tabella dell'operazione: tutto quello che vale in uno vale nell'altro.

| Omomorfismo | Iniettivo? | Suriettivo? |
|---|---|---|
| $k \mapsto nk$ su $(\mathbb{Z}, +)$, con $n \ne 0$ | sì | solo per $n = 1$ e $n = -1$ |
| $x \mapsto x^2$ sui reali non nulli | no: $x$ e $-x$ hanno lo stesso quadrato | no: i negativi non sono quadrati |
| il segno, da $S_n$ a $\{1, -1\}$, con $n > 2$ | no | sì |
| l'esponenziale, da $(\mathbb{R}, +)$ ai reali positivi con il prodotto | sì | sì |

L'ultima riga è un isomorfismo: i reali con la somma e i reali positivi con il prodotto sono lo stesso gruppo. Il dizionario per passare dall'uno all'altro è l'esponenziale, e il logaritmo riporta indietro.

Una conseguenza pratica: due gruppi finiti con un numero diverso di elementi non sono mai isomorfi, perché un isomorfismo è una biiezione.

::: prova I gruppi $(\mathbb{Z}_4, +)$ e $(\mathbb{Z}_{10}^\times, \cdot)$ hanno tutti e due 4 elementi. La funzione che manda $\bar k$ in $\bar 3^k$ li mette in corrispondenza: scrivi i quattro valori.
$\bar 0 \mapsto \bar 1$, $\bar 1 \mapsto \bar 3$, $\bar 2 \mapsto \bar 9$, $\bar 3 \mapsto \bar 7$. Sono quattro valori diversi: è una biiezione. Che sia ben definita e sia un omomorfismo si vede con gli strumenti della [D24](D24_omomorfismi_classi_resto_rsa.html).
:::

> [!RICORDA]
> - Monomorfismo: iniettivo. Epimorfismo: suriettivo. Isomorfismo: biiettivo.
> - Gruppi isomorfi: stessa struttura, nomi diversi.
> - Numero di elementi diverso: non isomorfi.

## Il nucleo

Il segno manda ogni permutazione pari in 1 e ogni dispari in meno 1. Le pari, quelle che finiscono sul neutro del gruppo di arrivo, sono un sottogruppo: il gruppo alterno della [D13](D13_scambi_parita.html). Non è un caso.

```grafico
titolo: L'omomorfismo segno sul gruppo S3. Le tre permutazioni pari, in verde, vanno tutte in 1, che è il neutro del gruppo di arrivo: sono il nucleo. Le tre dispari vanno in −1. Due elementi vanno nello stesso posto: il segno non è iniettivo, e infatti il nucleo ha più di un elemento
x: 0 10
y: 0 4.4
assi: no
griglia: no
poligono: 0.3 2.4 5.6 2.4 5.6 4.0 0.3 4.0 | verde | pieno
testo: 2.95 3.55 | verde | "id   (1 2 3)   (1 3 2)"
testo: 2.95 2.85 | verde | "il nucleo"
poligono: 0.3 0.4 5.6 0.4 5.6 2.0 0.3 2.0 | grigio | pieno
testo: 2.95 1.2 | grigio | "(1 2)   (1 3)   (2 3)"
freccia: 5.6 3.2 7.6 3.2 | verde
freccia: 5.6 1.2 7.6 1.2 | grigio
poligono: 7.7 2.6 9.5 2.6 9.5 3.8 7.7 3.8 | verde | pieno
testo: 8.6 3.2 | verde | "1"
poligono: 7.7 0.6 9.5 0.6 9.5 1.8 7.7 1.8 | grigio | pieno
testo: 8.6 1.2 | grigio | "−1"
```

> [!DEF] Nucleo (libro, definizione 6.20)
> Sia $\phi : G \to H$ un omomorfismo di gruppi. Il **nucleo** di $\phi$ è il sottoinsieme $\ker(\phi) = \{g \in G : \phi(g) = e_H\}$.

**Come si legge.** Sono gli elementi del gruppo di **partenza** che $\phi$ manda sul neutro del gruppo di **arrivo**. «ker» viene dall'inglese *kernel*. Il nucleo è un sottogruppo di $G$, perché è la controimmagine del sottogruppo $\{e_H\}$. Contiene sempre almeno $e_G$.

**Come si calcola**: si scrive l'equazione $\phi(g) = e_H$ e la si risolve.

| Omomorfismo | L'equazione | Nucleo |
|---|---|---|
| $k \mapsto nk$ su $(\mathbb{Z}, +)$, $n \ne 0$ | $nk = 0$ | $\{0\}$ |
| $x \mapsto x^2$ sui reali non nulli | $x^2 = 1$ | $\{1, -1\}$ |
| il segno su $S_n$ | la permutazione è pari | $A_n$ |
| $(m, n) \mapsto 2m - 3n$, da $\mathbb{Z} \times \mathbb{Z}$ a $\mathbb{Z}$ | $2m = 3n$ | le coppie $(3k, 2k)$ |

Nella prima riga il neutro è lo 0, perché l'operazione è la somma. Nella seconda è 1, perché è il prodotto. Sbagliare neutro è l'errore più comune.

::: prova Calcola il nucleo dell'omomorfismo $\phi(x) = x^3$ dai reali non nulli con il prodotto in sé.
L'equazione è $x^3 = 1$, che tra i numeri reali ha la sola soluzione $x = 1$. Il nucleo è $\{1\}$.
:::

> [!RICORDA]
> - Nucleo: gli elementi di $G$ che vanno sul neutro di $H$.
> - È un sottogruppo di $G$.
> - Si calcola risolvendo $\phi(g) = e_H$, con il neutro giusto.

## Iniettivo quando il nucleo è il solo neutro

Nel disegno il segno non è iniettivo, e il suo nucleo ha tre elementi. Nella tabella, $k \mapsto nk$ è iniettivo e il suo nucleo è $\{0\}$. Le due cose vanno sempre insieme.

> [!TEOREMA] Criterio di iniettività (libro, teorema 6.21)
> Sia $\phi : G \to H$ un omomorfismo. Allora $\phi$ è iniettivo se e soltanto se $\ker(\phi) = \{e_G\}$.

**Come si legge.** Per una funzione qualsiasi, controllare l'iniettività vuol dire guardare tutte le coppie di elementi. Per un omomorfismo basta guardare **un solo valore**: chi va sul neutro. Se ci va solo il neutro, nessun'altra coppia di elementi può avere la stessa immagine.

> [!DIM] · Perché è vero
> **Se $\phi$ è iniettivo**: il neutro $e_G$ va in $e_H$. Un altro elemento del nucleo andrebbe anche lui in $e_H$, contro l'iniettività. Quindi nel nucleo c'è solo $e_G$.
>
> **Se il nucleo è $\{e_G\}$**: prendi $x$ e $y$ con $\phi(x) = \phi(y)$. Moltiplicando a destra per $\phi(y)^{-1}$ e usando le proprietà della prima sezione:
>
> $$\phi(x y^{-1}) = \phi(x) \star \phi(y)^{-1} = \phi(y) \star \phi(y)^{-1} = e_H$$
>
> Quindi $x y^{-1}$ sta nel nucleo, cioè $x y^{-1} = e_G$, cioè $x = y$.

La dimostrazione dice anche di più: due elementi hanno la stessa immagine esattamente quando $x y^{-1}$ sta nel nucleo. Per la [D21](D21_laterali_lagrange.html) vuol dire che stanno nello stesso laterale del nucleo. Nel disegno del segno i due laterali sono le due caselle.

**Esempi.**

- Il quadrato sui reali non nulli ha nucleo $\{1, -1\}$: non è iniettivo.
- Il cubo, dal «Prova tu» di prima, ha nucleo $\{1\}$: è iniettivo.
- L'omomorfismo $(m, n) \mapsto 2m - 3n$ ha nel nucleo la coppia $(3, 2)$: non è iniettivo.

::: prova L'omomorfismo $f(n) = (2n, -n)$ da $\mathbb{Z}$ a $\mathbb{Z} \times \mathbb{Z}$ è iniettivo? Usa il nucleo.
Il neutro di arrivo è $(0, 0)$. $(2n, -n) = (0, 0)$ solo per $n = 0$: il nucleo è $\{0\}$, quindi è iniettivo.
:::

> [!RICORDA]
> - Iniettivo esattamente quando $\ker(\phi) = \{e\}$.
> - Per dire «non è iniettivo»: un elemento diverso dal neutro nel nucleo.
> - Stessa immagine: stesso laterale del nucleo.

## L'omomorfismo delle potenze

L'omomorfismo che gli appelli chiedono più spesso è quello che conta le potenze di un elemento. Fissato un elemento $g$ di un gruppo $G$, è la funzione

$$f : (\mathbb{Z}, +) \to G, \qquad f(k) = g^k$$

- **È un omomorfismo** per la regola delle potenze: $g^{h + k} = g^h g^k$.
- **L'immagine** è l'insieme di tutte le potenze di $g$: il sottogruppo $\langle g \rangle$ della D22.
- **Il nucleo** è l'insieme degli esponenti $k$ con $g^k = e$. Se $g$ ha periodo $n$, sono i multipli di $n$: $\ker(f) = n\mathbb{Z}$ (libro, p. 126).

```grafico
titolo: L'omomorfismo che manda l'intero k nella potenza k-esima di una permutazione di periodo 6. Gli interi sono raggruppati per resto nella divisione per 6: ogni riga va in una sola potenza: la seconda in σ, la terza nel suo quadrato. La prima riga, i multipli di 6, va nell'identità: è il nucleo
x: 0 10
y: 0 4.4
assi: no
griglia: no
poligono: 0.3 3.0 6.2 3.0 6.2 4.0 0.3 4.0 | verde | pieno
testo: 3.25 3.5 | verde | "… −6   0   6   12 …"
freccia: 6.2 3.5 7.6 3.5 | verde
testo: 8.7 3.5 | verde | "identità"
poligono: 0.3 1.7 6.2 1.7 6.2 2.7 0.3 2.7 | blu | pieno
testo: 3.25 2.2 | blu | "… −5   1   7   13 …"
freccia: 6.2 2.2 7.6 2.2 | blu
testo: 8.7 2.2 | blu | "σ"
poligono: 0.3 0.4 6.2 0.4 6.2 1.4 0.3 1.4 | ambra | pieno
testo: 3.25 0.9 | ambra | "… −4   2   8   14 …"
freccia: 6.2 0.9 7.6 0.9 | ambra
testo: 8.7 0.9 | ambra | "σ²"
```

Il disegno mostra tre delle sei righe. Sono i laterali di $6\mathbb{Z}$, cioè le classi resto modulo 6: è l'idea da cui parte la prossima lezione.

::: prova In $S_5$ sia $\alpha = (1\,2\,3)(4\,5)$ e sia $f(k) = \alpha^k$, da $(\mathbb{Z}, +)$ a $S_5$. Qual è il nucleo? Quanti elementi ha l'immagine?
$\alpha$ ha periodo $\mathrm{mcm}(3, 2) = 6$. Il nucleo è $6\mathbb{Z}$. L'immagine sono le sei potenze diverse di $\alpha$.
:::

> [!RICORDA]
> - $f(k) = g^k$ è un omomorfismo da $(\mathbb{Z}, +)$ a $G$.
> - Nucleo: i multipli del periodo di $g$.
> - Immagine: le potenze di $g$, tante quante il periodo.

## I simboli di questa lezione

| Simbolo | Si legge | Vuol dire | Esempio |
|---|---|---|---|
| $e_G$, $e_H$ | «e di gi», «e di acca» | il neutro del gruppo di partenza e quello del gruppo di arrivo | 0 per la somma, 1 per il prodotto |
| $\phi(G_1)$ | «fi di gi uno» | l'immagine del sottogruppo $G_1$ | con $\phi(k) = 3k$: $\phi(2\mathbb{Z}) = 6\mathbb{Z}$ |
| $\phi^{-1}(H_1)$ | «controimmagine di acca uno» | gli elementi che $\phi$ manda dentro $H_1$ | il nucleo è $\phi^{-1}(\{e_H\})$ |
| $\ker(\phi)$ | «nucleo di fi» | gli elementi che vanno sul neutro | per il segno: $A_n$ |
| $G \simeq H$ | «gi isomorfo ad acca» | esiste un isomorfismo tra i due gruppi | i reali con la somma e i reali positivi con il prodotto |
| $k \mapsto g^k$ | «cappa va in gi alla cappa» | la funzione che manda $k$ in $g^k$ | l'omomorfismo delle potenze |

## Verso l'esame

La prova di **Matematica Discreta**, la parte 1 di MDAG, è scritta ed è la stessa per i canali A, B e C. Le regole del 2025/26: 10 domande a risposta multipla da 1 punto, con sbarramento a 6, e 2 problemi; 2 ore; libro, appunti e calcolatrice non programmabile ammessi. Gli appelli 2026/27 sono il 19/01/2027 e il 03/02/2027 alle 14:00 ([scheda del corso](https://github.com/DonFlammer/unito-informatica/blob/main/contesto_ai/MDAG/corso.md)).

**Che cosa serve di questa lezione**

1. **«Dimostrare che $f$ è un omomorfismo e calcolarne nucleo e immagine»**: è l'ultimo punto del problema sulle permutazioni in molti appelli. Quello del 14/01/2025 lo ha in tutte e quattro le versioni.
2. **«Dire se $f$ è iniettiva»**: si risponde con il nucleo. Appello del 03/02/2026, nella D24.
3. **Dire che una funzione non è un omomorfismo** con il neutro: una riga.
4. I nomi monomorfismo, epimorfismo, isomorfismo: basta riconoscerli.

### Una domanda vera, letta insieme

**Appello del 14/01/2025, problema 1, versione A, punto c).** In $S_6$ si considera $\sigma = (1\,2\,4)(3\,5)$. Dimostrare che la funzione $f : \mathbb{Z} \to S_6$, $n \mapsto \sigma^n$, è un omomorfismo, e calcolarne nucleo e immagine.

**In pratica chiede:** tre cose, nell'ordine: la definizione di omomorfismo, gli esponenti che danno l'identità, l'elenco delle potenze di $\sigma$.

> [!ESEMPIO] · la soluzione, passo per passo
> **1. Omomorfismo.** L'operazione di partenza è la somma, quella di arrivo la composizione. $f(n + m) = \sigma^{n + m} = \sigma^n \circ \sigma^m = f(n) \circ f(m)$.
>
> **2. Il periodo.** $\sigma$ è già in cicli disgiunti, di lunghezze 3 e 2: il periodo è $\mathrm{mcm}(3, 2) = 6$.
>
> **3. Il nucleo.** $\sigma^n = \mathrm{id}$ esattamente quando $n$ è multiplo del periodo: $\ker f = 6\mathbb{Z}$.
>
> **4. L'immagine.** Le potenze di $\sigma$, che sono sei:
>
> | $n$ | 0 | 1 | 2 | 3 | 4 | 5 |
> |---|---|---|---|---|---|---|
> | $\sigma^n$ | $\mathrm{id}$ | $(1\,2\,4)(3\,5)$ | $(1\,4\,2)$ | $(3\,5)$ | $(1\,2\,4)$ | $(1\,4\,2)(3\,5)$ |
>
> È la soluzione ufficiale. Il nucleo non è $\{0\}$, quindi $f$ non è iniettiva; l'immagine ha 6 elementi su 720, quindi non è suriettiva.

> [!METODO] Omomorfismo, nucleo, immagine
> 1. Scrivi quali sono le due operazioni e i due neutri.
> 2. **Omomorfismo**: calcola $f$ su $g_1 * g_2$ generici e arriva a $f(g_1) \star f(g_2)$.
> 3. **Nucleo**: risolvi $f(g) = e_H$. Per $n \mapsto \sigma^n$ sono i multipli del periodo di $\sigma$.
> 4. **Immagine**: elenca i valori. Per $n \mapsto \sigma^n$ sono le potenze di $\sigma$, da $\sigma^0$ a $\sigma^{\text{periodo} - 1}$.
> 5. **Iniettiva?** Solo se il nucleo contiene il solo neutro.

> [!ESAME] Appello del 14/01/2025, problema 1, versione D, punto c)
> La stessa domanda con $\sigma = (2\,4)(3\,5\,4)(1\,2\,4)$.
>
> Prima i cicli disgiunti, leggendo da destra: $\sigma = (1\,4)(2\,3\,5)$, tipo $(3, 2)$, periodo 6. Il nucleo è ancora $6\mathbb{Z}$. L'immagine: $\mathrm{id}$, $(1\,4)(2\,3\,5)$, $(2\,5\,3)$, $(1\,4)$, $(2\,3\,5)$, $(1\,4)(2\,5\,3)$. La soluzione ufficiale della versione D non c'è: ho fatto i conti con un programma.

### Errori da evitare

- Usare il neutro sbagliato nel nucleo: 0 se l'operazione di arrivo è la somma, 1 o l'identità se è il prodotto o la composizione.
- Cercare il nucleo nel gruppo di arrivo: il nucleo sta nel gruppo di **partenza**.
- Scrivere che il nucleo di $n \mapsto \sigma^n$ è $\{0, 6, 12, \dots\}$ dimenticando i negativi: è $6\mathbb{Z}$.
- Dire «manda il neutro nel neutro, quindi è un omomorfismo».
- Calcolare il periodo di una permutazione scritta con cicli non disgiunti senza prima riscriverla.

## Quiz

```quiz
D: (Appello del 14/01/2025, problema 1, versione A.) In $S_6$ sia $\sigma = (1\,2\,4)(3\,5)$ e $f : \mathbb{Z} \to S_6$, $f(n) = \sigma^n$. Qual è il nucleo di $f$?
+ $6\mathbb{Z}$
- $\{0\}$
- $5\mathbb{Z}$
- $3\mathbb{Z}$
- $\{\mathrm{id}\}$
= Il periodo di $\sigma$ è $\mathrm{mcm}(3, 2) = 6$, e $\sigma^n$ è l'identità per i multipli di 6. La più insidiosa è $\{\mathrm{id}\}$: l'identità sta nel gruppo di arrivo, mentre il nucleo è un insieme di interi, nel gruppo di partenza.

D: (Appello del 14/01/2025, problema 1, versione A.) Con la stessa $f$, quanti elementi ha l'immagine?
N: 6
= L'immagine sono le potenze diverse di $\sigma$, tante quante il periodo.

D: (Appello del 14/01/2025, problema 1, versione B.) In $S_6$ sia $\sigma = (1\,3)(2\,5\,3)(3\,6\,1)$, con i cicli letti da destra a sinistra. Qual è $\sigma^3$, che sta nell'immagine di $n \mapsto \sigma^n$?
+ $(3\,6)$
- $(1\,2\,5)$
- $(1\,5\,2)$
- $\mathrm{id}$
- $(1\,2\,5)(3\,6)$
= In cicli disgiunti $\sigma = (1\,2\,5)(3\,6)$: al cubo il ciclo di lunghezza 3 sparisce e lo scambio resta. La più insidiosa è $\mathrm{id}$: il periodo è 6, non 3, perché c'è anche il ciclo di lunghezza 2.

D: Quale di queste funzioni da $(\mathbb{Z}, +)$ a $(\mathbb{Z}, +)$ **non** è un omomorfismo?
+ $f(n) = 3n + 2$
- $f(n) = 3n$
- $f(n) = -n$
- $f(n) = 0$
- $f(n) = n$
= $f(0) = 2$: il neutro non va nel neutro. La più insidiosa è $f(n) = 0$: sembra «troppo poco», ma è l'omomorfismo costante sul neutro.

D: Qual è il nucleo dell'omomorfismo $x \mapsto x^2$ dai reali non nulli con il prodotto in sé?
+ $\{1, -1\}$
- $\{0\}$
- $\{1\}$
- i reali positivi
- $\{-1\}$
= L'equazione è $x^2 = 1$, perché il neutro del prodotto è 1. La più insidiosa è $\{0\}$: 0 è il neutro della somma, e qui non sta nemmeno nel gruppo.

D: Un omomorfismo $\phi : G \to H$ ha nucleo con 3 elementi. Che cosa si può dire?
+ $\phi$ non è iniettivo
- $\phi$ è iniettivo
- $\phi$ non è suriettivo
- $\phi$ è un isomorfismo
- $G$ ha 3 elementi
= È iniettivo solo se nel nucleo c'è il solo neutro. La più insidiosa è «$\phi$ non è suriettivo»: il nucleo non dice niente sulla suriettività; il segno ha un nucleo grande ed è suriettivo.

D: Sia $\phi : G \to H$ un omomorfismo. Quale di questi insiemi è un sottogruppo di $G$?
+ il nucleo di $\phi$
- l'immagine di $\phi$
- $\{e_H\}$
- $H$
- l'insieme dei $g$ con $\phi(g) \ne e_H$
= Il nucleo è la controimmagine di $\{e_H\}$, quindi un sottogruppo del gruppo di partenza. La più insidiosa è «l'immagine di $\phi$»: è un sottogruppo, ma di $H$.

D: L'omomorfismo $f(m, n) = 2m - 3n$ da $\mathbb{Z} \times \mathbb{Z}$ a $\mathbb{Z}$ (libro, esercizio 6.14) è iniettivo?
+ no: $(3, 2)$ sta nel nucleo
- sì: il nucleo è $\{(0, 0)\}$
- no: non è nemmeno un omomorfismo
- sì: perché è suriettivo
- no: perché $f(0, 0) = 0$
= $2 \cdot 3 - 3 \cdot 2 = 0$, quindi una coppia diversa da $(0, 0)$ va sul neutro. La più insidiosa è «no: perché $f(0, 0) = 0$»: quello succede a ogni omomorfismo, e non dice niente sull'iniettività.
```

## Esercizi

::: esercizio base Riscaldamento: il neutro
Qual è il neutro di $(\mathbb{Z}_{12}, +)$? E quello di $\mathbb{Z}_{11}^\times$ con il prodotto? E quello di $S_5$?
::: soluzione
$\bar 0$, $\bar 1$, l'identità.
:::

::: esercizio base Riscaldamento: un no in una riga
Spiega perché $f(n) = n - 4$ da $(\mathbb{Z}, +)$ in sé non è un omomorfismo.
::: soluzione
$f(0) = -4$, mentre un omomorfismo manda 0 in 0.
:::

::: esercizio base Riscaldamento: un nucleo
Calcola il nucleo di $\phi(k) = 7k$ da $(\mathbb{Z}, +)$ in sé.
::: soluzione
$7k = 0$ solo per $k = 0$: il nucleo è $\{0\}$, e $\phi$ è iniettivo.
:::

::: esercizio base Riscaldamento: l'immagine
Qual è l'immagine di $\phi(k) = 7k$? È suriettivo?
::: soluzione
$7\mathbb{Z}$, i multipli di 7. Non è suriettivo: 1 non è un multiplo di 7.
:::

::: esercizio medio Da $\mathbb{Z}$ a $\mathbb{Z} \times \mathbb{Z}$ (libro, esercizio 6.15)
Quali di queste funzioni $f : \mathbb{Z} \to \mathbb{Z} \times \mathbb{Z}$ sono omomorfismi? $f(n) = (n - 1, n + 1)$; $f(n) = (3n, 0)$; $f(n) = (1, 5n)$; $f(n) = (2n, -n)$. Per quelle che lo sono, di' se sono iniettive e suriettive.
::: soluzione
La prima no: $f(0) = (-1, 1)$. La terza no: $f(0) = (1, 0)$. La seconda sì: $(3(n + m), 0) = (3n, 0) + (3m, 0)$; nucleo $\{0\}$, quindi iniettiva; non suriettiva, perché $(1, 0)$ non è un valore. La quarta sì, per lo stesso conto; nucleo $\{0\}$, iniettiva; non suriettiva, perché $(1, 0)$ non è della forma $(2n, -n)$.
:::

::: esercizio medio Da $\mathbb{Z} \times \mathbb{Z}$ a $\mathbb{Z}$ (libro, esercizio 6.14)
Quali di queste funzioni $f : \mathbb{Z} \times \mathbb{Z} \to \mathbb{Z}$ sono omomorfismi? $f(m, n) = m + n - 1$; $f(m, n) = m^2 - n^2$; $f(m, n) = 2m - 3n$.
::: soluzione
La prima no: $f(0, 0) = -1$. La seconda no: $f(1, 0) + f(1, 0) = 2$, mentre $f(2, 0) = 4$. La terza sì: $2(m + m') - 3(n + n') = (2m - 3n) + (2m' - 3n')$. È suriettiva, perché $f(2, 1) = 1$ e quindi $f(2k, k) = k$ per ogni $k$; non è iniettiva, perché $f(3, 2) = 0$.
:::

::: esercizio esame Omomorfismo, nucleo e immagine
«In $S_6$ sia $\sigma = (2\,3)(1\,4\,3)(3\,5\,2)$. Dimostrare che $f : \mathbb{Z} \to S_6$, $n \mapsto \sigma^n$, è un omomorfismo di gruppi, e calcolarne nucleo e immagine.» (appello del 14/01/2025, problema 1, versione C)
::: soluzione
$f(n + m) = \sigma^{n+m} = \sigma^n \circ \sigma^m$: è un omomorfismo. In cicli disgiunti, leggendo da destra, $\sigma = (1\,4\,2)(3\,5)$: periodo 6. Nucleo: $6\mathbb{Z}$. Immagine: $\mathrm{id}$, $(1\,4\,2)(3\,5)$, $(1\,2\,4)$, $(3\,5)$, $(1\,4\,2)$, $(1\,2\,4)(3\,5)$. Conti fatti con un programma.
:::

::: esercizio difficile Il nucleo è un sottogruppo, a mano
Senza usare la proposizione sulle controimmagini, dimostra con il criterio della D20 che il nucleo di un omomorfismo $\phi : G \to H$ è un sottogruppo di $G$.
::: soluzione
Il nucleo non è vuoto, perché contiene $e_G$. Presi $x$ e $y$ nel nucleo: $\phi(x y^{-1}) = \phi(x) \star \phi(y)^{-1} = e_H \star e_H^{-1} = e_H$. Quindi $x y^{-1}$ sta nel nucleo. Per il criterio, il nucleo è un sottogruppo.
:::

## Domande di ripasso

::: domanda Quali tre cose conserva sempre un omomorfismo?
Il neutro, gli inversi e le potenze: il neutro va nel neutro, l'inverso di un elemento nell'inverso della sua immagine, la potenza di un elemento nella potenza della sua immagine.
:::

::: domanda Che cos'è un isomorfismo?
Un omomorfismo biiettivo. Due gruppi tra cui ce n'è uno hanno la stessa struttura.
:::

::: domanda Che cos'è il nucleo di un omomorfismo?
L'insieme degli elementi del gruppo di partenza che vanno sul neutro del gruppo di arrivo. È un sottogruppo del gruppo di partenza.
:::

::: domanda Come si riconosce un omomorfismo iniettivo?
Dal nucleo: è iniettivo esattamente quando il nucleo contiene solo il neutro.
:::

::: domanda Qual è il nucleo della funzione che manda k nella potenza k-esima di un elemento di periodo n?
L'insieme dei multipli di n.
:::

## Glossario

```glossario
Monomorfismo | Omomorfismo iniettivo.
Epimorfismo | Omomorfismo suriettivo.
Isomorfismo | Omomorfismo biiettivo.
Gruppi isomorfi | Due gruppi tra cui esiste un isomorfismo: hanno la stessa struttura.
Endomorfismo | Omomorfismo da un gruppo in sé stesso.
Automorfismo | Endomorfismo biiettivo.
Nucleo | L'insieme degli elementi che un omomorfismo manda sul neutro; è un sottogruppo del gruppo di partenza.
Immagine | L'insieme dei valori di un omomorfismo; è un sottogruppo del gruppo di arrivo.
```

## Checklist

```checklist
- So le tre proprietà: neutro, inversi, potenze.
- So usare il neutro per dire in una riga che una funzione non è un omomorfismo.
- So che immagine e controimmagine di un sottogruppo sono sottogruppi.
- So i nomi monomorfismo, epimorfismo, isomorfismo.
- So calcolare il nucleo risolvendo un'equazione, con il neutro giusto.
- So enunciare e dimostrare il criterio di iniettività.
- So trattare l'omomorfismo delle potenze: nucleo e immagine.
```

## Fonti

- A. Mori, *Lezioni di Matematica Discreta* (testo del canale B), cap. 6 «Gruppi», pp. 120–124: proposizione 6.18 con le dimostrazioni, i due esempi «in negativo», definizione 6.19 con gli esempi, definizione 6.20, teorema 6.21 con gli esempi; pp. 125–126 per l'omomorfismo delle potenze; esercizi 6.14 e 6.15 (soluzioni mie).
- Diario delle lezioni del canale B 2025/26, lezione 23.
- Appello di Matematica Discreta del 14/01/2025, problema 1, versioni A, B, C e D; la soluzione ufficiale c'è solo per la versione A.
- I conti sulle permutazioni sono ricontrollati con un programma.
