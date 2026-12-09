---
corso: MDAG
modulo: MD
lezione: D25
titolo: Congruenze lineari e criteri di divisibilità
data: 2026-12-09
docenti: Andrea Mori, Ignazio Longhi e Lea Terracini
sopratitolo: Parte 1 (modA) · Matematica Discreta · Canali A, B e C · Lezione D25
descrizione: >-
  Appunti della lezione D25 di Matematica Discreta (MDAG, parte 1, canali A, B e C): congruenze lineari, quando hanno
  soluzioni, come si risolvono dividendo per il massimo comun divisore, quante soluzioni hanno, un cenno alle
  congruenze di secondo grado, e i criteri di divisibilità per 2, 3, 5, 9, 10 e 11, con le domande dei quiz e dei
  problemi d'esame.
lede: >-
  Un'equazione di primo grado con le classi resto si chiama congruenza lineare. Per sapere se ha soluzioni basta un
  massimo comun divisore, e per trovarle un inverso. È una domanda fissa dei quiz e il primo punto di molti problemi.
materiale: libro
scheda:
  Libro: A. Mori, Lezioni di Matematica Discreta, cap. 7, pp. 143–147
  Docenti: Andrea Mori (canale B), Ignazio Longhi e Lea Terracini (canali A e C) · A.A. 2026/27
  Tempo di studio: 1 ora e mezza
fonte: >-
  A. Mori, Lezioni di Matematica Discreta (testo del canale B), cap. 7 «Aritmetica modulare», pp. 143–147
  (congruenze lineari, teorema 7.22, nota 7.23, proposizione 7.26); appelli di Matematica Discreta del 03/02/2026
  e del 10/09/2026, quiz del 2021–25
appunti_html: appunti/MDAG/D25_congruenze_lineari_criteri_divisibilita.html
genera_html: true
---

## In breve

- Una **congruenza lineare** è un'equazione $aX \equiv c \bmod N$: si cercano gli interi $X$ che la rendono vera.
- Se il coefficiente $a$ e il modulo non hanno divisori comuni, la soluzione è **una sola** classe: si moltiplica per l'inverso di $a$.
- In generale la congruenza ha soluzioni **esattamente quando** il massimo comun divisore di $a$ e del modulo divide il termine noto $c$.
- Per risolverla si **divide tutto** per quel massimo comun divisore, modulo compreso, e si torna al primo caso.
- Le soluzioni, contate con il modulo di partenza, sono **tante quante dice quel massimo comun divisore**, tutte alla stessa distanza l'una dall'altra.
- I **criteri di divisibilità** vengono dalle classi resto di 10: per 3 e 9 conta la somma delle cifre, per 11 la somma a segni alterni.

> [!CANALI]
> Matematica Discreta ha **lo stesso programma e la stessa prova d'esame** nei canali A, B e C: questi appunti valgono per tutti e tre. Nel canale B è la lezione di mercoledì 09/12/2026, dalle 11 alle 13, con Andrea Mori.
>
> **Che cosa non so.** Gli argomenti di questa lezione non li ho, e qui nemmeno il diario dell'anno scorso aiuta: finisce alla lezione 24, quella su RSA. L'argomento l'ho scelto io, tra quello che del libro non era ancora in questi appunti: le congruenze lineari e i criteri di divisibilità, che nel capitolo 7 stanno tra le congruenze della [D17](D17_congruenze_classi_resto.html) e il calcolo dei resti della [D22](D22_fermat_eulero_omomorfismi.html). Le congruenze lineari sono in tutti gli appelli, quindi vanno sapute comunque. Se in aula si è fatto altro, per esempio esercizi o i gruppi ciclici, aggiorno.
>
> **Dove sta nel libro.** Capitolo 7, pp. 143–145 per le congruenze lineari (teorema 7.22 e nota 7.23), pp. 145–147 per i criteri di divisibilità (proposizione 7.26).

## Un'equazione con le classi resto

Nella [D18](D18_invertibili_divisori_zero_eulero.html) la domanda era: quali classi hanno un inverso? Cercare l'inverso di 5 modulo 22 vuol dire risolvere $5X \equiv 1 \bmod 22$. Adesso al posto dell'1 può esserci un numero qualsiasi.

> [!DEF] Congruenza lineare (libro, p. 143)
> Una **congruenza lineare** è una congruenza della forma $aX \equiv c \bmod N$, dove $a$ e $c$ sono interi dati e $X$ è un'incognita.

**Come si legge.** Si cercano gli interi $X$ per cui $aX$ e $c$ hanno lo stesso resto nella divisione per $N$. «Lineare» perché l'incognita compare al primo grado. Se un intero è soluzione lo sono tutti quelli della sua classe resto: le soluzioni si contano **a classi**, modulo $N$.

Con un modulo piccolo si può provare con tutte le classi. Modulo 9, i multipli di 6 sono questi:

```grafico
titolo: I valori di 6X modulo 9, per X da 0 a 8. Escono solo 0, 3 e 6, cioè i multipli di 3, che è il massimo comun divisore di 6 e 9. Ognuno esce tre volte. Per questo 6X ≡ 3 ha tre soluzioni, in verde, e 6X ≡ 4 non ne ha nessuna
x: 0 10
y: 0 3.4
assi: no
griglia: no
testo: 0.55 2.5 | grigio | "X"
testo: 0.55 1.1 | grigio | "6X"
poligono: 1.0 2.0 1.9 2.0 1.9 3.0 1.0 3.0 | grigio | pieno
testo: 1.45 2.5 | grigio | "0"
poligono: 2.0 2.0 2.9 2.0 2.9 3.0 2.0 3.0 | grigio | pieno
testo: 2.45 2.5 | grigio | "1"
poligono: 3.0 2.0 3.9 2.0 3.9 3.0 3.0 3.0 | verde | pieno
testo: 3.45 2.5 | verde | "2"
poligono: 4.0 2.0 4.9 2.0 4.9 3.0 4.0 3.0 | grigio | pieno
testo: 4.45 2.5 | grigio | "3"
poligono: 5.0 2.0 5.9 2.0 5.9 3.0 5.0 3.0 | grigio | pieno
testo: 5.45 2.5 | grigio | "4"
poligono: 6.0 2.0 6.9 2.0 6.9 3.0 6.0 3.0 | verde | pieno
testo: 6.45 2.5 | verde | "5"
poligono: 7.0 2.0 7.9 2.0 7.9 3.0 7.0 3.0 | grigio | pieno
testo: 7.45 2.5 | grigio | "6"
poligono: 8.0 2.0 8.9 2.0 8.9 3.0 8.0 3.0 | grigio | pieno
testo: 8.45 2.5 | grigio | "7"
poligono: 9.0 2.0 9.9 2.0 9.9 3.0 9.0 3.0 | verde | pieno
testo: 9.45 2.5 | verde | "8"
testo: 1.45 1.1 | blu | "0"
testo: 2.45 1.1 | blu | "6"
testo: 3.45 1.1 | verde | "3"
testo: 4.45 1.1 | blu | "0"
testo: 5.45 1.1 | blu | "6"
testo: 6.45 1.1 | verde | "3"
testo: 7.45 1.1 | blu | "0"
testo: 8.45 1.1 | blu | "6"
testo: 9.45 1.1 | verde | "3"
```

Il disegno contiene già tutta la lezione:

- $6X \equiv 3 \bmod 9$ ha **tre** soluzioni: 2, 5 e 8;
- $6X \equiv 4 \bmod 9$ **non ne ha**, perché 4 non compare mai;
- i valori che compaiono sono i multipli di 3, e 3 è $\mathrm{MCD}(6, 9)$.

::: prova Prova con tutte le classi: quali $X$ tra 0 e 3 risolvono $2X \equiv 2 \bmod 4$? E $2X \equiv 1 \bmod 4$?
I valori di $2X$ modulo 4 sono 0, 2, 0, 2. La prima ha le soluzioni 1 e 3. La seconda non ne ha: 1 non compare.
:::

> [!RICORDA]
> - Congruenza lineare: $aX \equiv c \bmod N$.
> - Le soluzioni sono classi resto modulo $N$.
> - Possono essere una, più di una, o nessuna.

## Quando il coefficiente è invertibile

Il caso facile è quello in cui il coefficiente e il modulo non hanno divisori comuni. Allora la classe di $a$ ha un inverso (D18), e si fa come con le equazioni di sempre: si «divide» per $a$, cioè si moltiplica per il suo inverso.

**Esempio svolto (libro, p. 144).** $5X \equiv 4 \bmod 22$.

1. $\mathrm{MCD}(5, 22) = 1$: l'inverso di 5 modulo 22 c'è.
2. L'inverso è 9, perché $5 \cdot 9 = 45 = 2 \cdot 22 + 1$.
3. Moltiplicando i due membri per 9: $X \equiv 4 \cdot 9 = 36 \equiv 14 \bmod 22$.

La soluzione è la classe di **14**, ed è l'unica. Controllo: $5 \cdot 14 = 70 = 66 + 4$.

Quando l'inverso non si vede a occhio, si trova con l'algoritmo di Euclide e l'identità di Bézout della [D15](D15_algoritmo_euclide_bezout.html), come nella D18.

> [!TRAPPOLA] Non si divide come tra i numeri
> Da $5X \equiv 4$ non segue $X \equiv \frac45$: le frazioni tra le classi resto non ci sono. E non si può nemmeno «semplificare» un fattore comune ai due membri lasciando fermo il modulo, se quel fattore ha divisori comuni con il modulo: $2 \cdot 1 \equiv 2 \cdot 3 \bmod 4$, ma 1 e 3 non sono congrui modulo 4.

::: prova Risolvi $3X \equiv 9 \bmod 20$.
$\mathrm{MCD}(3, 20) = 1$. L'inverso di 3 modulo 20 è 7, perché $21 = 20 + 1$. $X \equiv 9 \cdot 7 = 63 \equiv 3 \bmod 20$. Qui si vedeva anche a occhio: $3 \cdot 3 = 9$.
:::

> [!RICORDA]
> - $\mathrm{MCD}(a, N) = 1$: una sola soluzione modulo $N$.
> - $X \equiv b \cdot c$, con $b$ l'inverso di $a$ modulo $N$.

## Il caso generale

Se il coefficiente e il modulo hanno un divisore comune, l'inverso non c'è. Che cosa succede lo dice il disegno: escono solo i multipli del massimo comun divisore.

> [!TEOREMA] Risolubilità di una congruenza lineare (libro, teorema 7.22)
> La congruenza lineare $aX \equiv c \bmod N$ è risolubile se e soltanto se $\mathrm{MCD}(a, N)$ divide $c$.

**Come si legge.** Si calcola il massimo comun divisore del coefficiente e del modulo, e si guarda se divide il termine noto. Se sì, ci sono soluzioni; se no, nessuna. Non serve fare altro per rispondere a «ammette soluzioni?».

> [!DIM] · Perché è vero
> Dire che $aX \equiv c \bmod N$ vuol dire che $N$ divide $aX - c$, cioè che $aX + NY = c$ per qualche intero $Y$. È l'equazione della D15: ha soluzioni intere esattamente quando $\mathrm{MCD}(a, N)$ divide $c$. Infatti il massimo comun divisore $d$ divide sempre il primo membro; e se divide anche $c$, si parte dall'identità di Bézout per $d$ e la si moltiplica per $c/d$.

> [!METODO] Risolvere $aX \equiv c \bmod N$
> 1. Calcola $d = \mathrm{MCD}(a, N)$.
> 2. Se $d$ non divide $c$: **nessuna soluzione**. Fine.
> 3. Se $d$ divide $c$: dividi per $d$ **tutti e tre** i numeri, $a$, $c$ e il modulo $N$.
> 4. La congruenza nuova ha coefficiente e modulo senza divisori comuni: risolvila con l'inverso.
> 5. La soluzione trovata vale modulo $N/d$. Per scriverla modulo $N$ aggiungi $N/d$ più volte, finché non torni al punto di partenza: vengono $d$ classi.

**Esempi svolti (libro, p. 144).**

- $6X \equiv 15 \bmod 26$. $\mathrm{MCD}(6, 26) = 2$, e 2 non divide 15: **non ha soluzioni**. Si vede anche così: $6X$ è sempre pari, e un pari non può differire da 15 di un multiplo di 26.
- $9X \equiv 12 \bmod 51$. $\mathrm{MCD}(9, 51) = 3$, e 3 divide 12. Dividendo tutto per 3: $3X \equiv 4 \bmod 17$. L'inverso di 3 modulo 17 è 6, perché $18 = 17 + 1$. Quindi $X \equiv 4 \cdot 6 = 24 \equiv 7 \bmod 17$. Modulo 51 le soluzioni sono 7, $7 + 17 = 24$ e $24 + 17 = 41$.

::: prova La congruenza $4X \equiv 6 \bmod 10$ ha soluzioni? Se sì, trovale tutte modulo 10.
$\mathrm{MCD}(4, 10) = 2$ divide 6: sì. Dividendo per 2: $2X \equiv 3 \bmod 5$. L'inverso di 2 modulo 5 è 3, quindi $X \equiv 9 \equiv 4 \bmod 5$. Modulo 10: 4 e 9.
:::

> [!RICORDA]
> - Ha soluzioni esattamente quando $\mathrm{MCD}(a, N)$ divide $c$.
> - Si divide per il massimo comun divisore anche il modulo.
> - Poi si usa l'inverso, come nel caso facile.

## Quante soluzioni

Nell'ultimo esempio la congruenza divisa ha **una** soluzione modulo 17, ma la domanda era modulo 51. Le classi modulo 51 che diventano la classe di 7 modulo 17 sono tre: 7, 24 e 41.

In generale, con $d = \mathrm{MCD}(a, N)$ che divide $c$:

- modulo $N/d$ la soluzione è **una sola** classe;
- modulo $N$ le soluzioni sono **$d$ classi**: una di loro, e poi le altre aggiungendo ogni volta $N/d$.

| Congruenza | $d$ | Divisa per $d$ | Soluzioni modulo $N$ |
|---|---|---|---|
| $5X \equiv 4 \bmod 22$ | 1 | la stessa | 14 |
| $6X \equiv 3 \bmod 9$ | 3 | $2X \equiv 1 \bmod 3$ | 2, 5, 8 |
| $9X \equiv 12 \bmod 51$ | 3 | $3X \equiv 4 \bmod 17$ | 7, 24, 41 |
| $6X \equiv 15 \bmod 26$ | 2 | non si può: 2 non divide 15 | nessuna |

Nei quiz la domanda è spesso proprio questa: «ha esattamente quante soluzioni, e modulo che cosa?». Bisogna leggere con attenzione il modulo della risposta.

> [!APPROFONDIMENTO] Congruenze di grado più alto
> Il libro (nota 7.23) avverte che già con $X^2$ non c'è una regola altrettanto comoda: il numero delle soluzioni dipende dal caso. Modulo un numero piccolo si provano tutte le classi. $X^2 \equiv 2 \bmod 7$ ha due soluzioni, 3 e 4. $X^2 \equiv 3 \bmod 4$ non ne ha. $X^2 \equiv 1 \bmod 8$ ne ha quattro: 1, 3, 5 e 7. All'esame non sono un argomento a sé.

::: prova Quante soluzioni ha modulo 30 la congruenza $12X \equiv 18 \bmod 30$? Scrivile.
$\mathrm{MCD}(12, 30) = 6$ divide 18: sono 6. Dividendo per 6: $2X \equiv 3 \bmod 5$, cioè $X \equiv 4 \bmod 5$. Modulo 30: 4, 9, 14, 19, 24, 29.
:::

> [!RICORDA]
> - Una soluzione modulo $N/d$.
> - $d$ soluzioni modulo $N$, a distanza $N/d$.
> - Nei quiz, guardare bene «modulo che cosa».

## I criteri di divisibilità

Per sapere se un numero è divisibile per 3 si sommano le cifre: lo si impara a scuola senza il perché. Il perché sta nelle classi resto.

Un numero scritto in base 10 con le cifre $c_n \dots c_1 c_0$ vale $c_0 + c_1 \cdot 10 + c_2 \cdot 10^2 + \dots$ ([D14](D14_interi_divisibilita_divisione_euclidea.html)). Modulo 3 il 10 è congruo a 1, e così tutte le sue potenze: restano le cifre da sole, sommate. Quindi **un numero e la somma delle sue cifre hanno lo stesso resto nella divisione per 3**. Lo stesso vale modulo 9.

> [!PROP] Criteri di divisibilità (libro, proposizione 7.26)
> Sia $k$ un intero positivo con cifre decimali $c_n \dots c_1 c_0$. Allora $k$ è divisibile:
>
> - per 2 quando $c_0$ è pari;
> - per 3 quando la somma delle cifre è divisibile per 3;
> - per 5 quando $c_0$ è 0 o 5;
> - per 9 quando la somma delle cifre è divisibile per 9;
> - per 10 quando $c_0$ è 0;
> - per 11 quando $c_0 - c_1 + c_2 - \dots$ è divisibile per 11.

**Come si legge.** Tutto dipende da che cosa diventa il 10 con quel modulo.

| Modulo | La classe di 10 | Che cosa resta del numero |
|---|---|---|
| 2, 5, 10 | 0 | solo l'ultima cifra |
| 3, 9 | 1 | la somma delle cifre |
| 11 | $-1$ | la somma a segni alterni, partendo dalle unità con il più |

Per l'11: le potenze di $-1$ sono $1, -1, 1, -1, \dots$, e per questo i segni si alternano.

**Esempio svolto.** Il numero 71643.

- Somma delle cifre: $7 + 1 + 6 + 4 + 3 = 21$. È divisibile per 3 e non per 9: così anche 71643.
- Somma a segni alterni, dalle unità: $3 - 4 + 6 - 1 + 7 = 11$. È divisibile per 11: così anche 71643. Infatti $71643 = 11 \cdot 6513$.

Per un numero lungo il criterio si può ripetere: se la somma delle cifre è ancora grande, se ne sommano di nuovo le cifre.

::: prova Il numero 123456789 è divisibile per 9? E per 11?
La somma delle cifre è 45, e $4 + 5 = 9$: sì. La somma a segni alterni dalle unità è $9 - 8 + 7 - 6 + 5 - 4 + 3 - 2 + 1 = 5$: no.
:::

> [!RICORDA]
> - Per 3 e 9: la somma delle cifre ha lo stesso resto del numero.
> - Per 11: somma a segni alterni, partendo dalle unità.
> - Per 2, 5, 10: basta l'ultima cifra.

## I simboli di questa lezione

| Simbolo | Si legge | Vuol dire | Esempio |
|---|---|---|---|
| $aX \equiv c \bmod N$ | «a ics congruo a ci modulo enne» | $aX$ e $c$ hanno lo stesso resto nella divisione per $N$ | $5X \equiv 4 \bmod 22$ |
| $X$ | «ics» | l'incognita: un intero, o la sua classe resto | $X \equiv 14 \bmod 22$ |
| $\mathrm{MCD}(a, N)$ | «massimo comun divisore di a ed enne» | il più grande intero che divide tutti e due | $\mathrm{MCD}(9, 51) = 3$ |
| $d \mid c$ | «di divide ci» | $c$ è multiplo di $d$ | $3 \mid 12$ |
| $N/d$ | «enne diviso di» | il modulo della congruenza divisa | $51/3 = 17$ |
| $c_n \dots c_1 c_0$ | «le cifre da ci enne a ci zero» | le cifre decimali di un numero; $c_0$ sono le unità | per 71643, $c_0 = 3$ |

## Verso l'esame

La prova di **Matematica Discreta**, la parte 1 di MDAG, è scritta ed è la stessa per i canali A, B e C. Le regole del 2025/26: 10 domande a risposta multipla da 1 punto, con sbarramento a 6, e 2 problemi; 2 ore; libro, appunti e calcolatrice non programmabile ammessi. Gli appelli 2026/27 sono il 19/01/2027 e il 03/02/2027 alle 14:00 ([scheda del corso](https://github.com/DonFlammer/unito-informatica/blob/main/contesto_ai/MDAG/corso.md)).

**Che cosa serve di questa lezione**

1. **«Quale congruenza non ammette soluzioni?»**: è una delle ultime due domande del quiz in quasi ogni appello. Si calcolano cinque massimi comun divisori.
2. **«Ha esattamente quante soluzioni?»**: quiz del 2021–25, in più versioni.
3. **«Determinare tutte le soluzioni»**: primo punto del problema sulle classi resto negli appelli del 03/02/2026 e del 10/09/2026.
4. I criteri di divisibilità non li ho trovati come domanda a sé: servono per fare in fretta i conti.

### Una domanda vera, letta insieme

**Appello del 03/02/2026, problema 2, versione A, punto a).** In $\mathbb{Z}_{33}$, determinare tutte le soluzioni della congruenza $18X \equiv 6 \pmod{33}$.

**In pratica chiede:** le classi modulo 33 che la risolvono, tutte.

> [!ESEMPIO] · la soluzione, passo per passo
> **1. Il massimo comun divisore.** $\mathrm{MCD}(18, 33) = 3$.
>
> **2. Ha soluzioni?** 3 divide 6: sì.
>
> **3. Dividere tutto per 3.** $6X \equiv 2 \bmod 11$.
>
> **4. L'inverso.** In $\mathbb{Z}_{11}$ l'inverso di 6 è 2, perché $6 \cdot 2 = 12 = 11 + 1$.
>
> **5. La soluzione modulo 11.** $X \equiv 2 \cdot 2 = 4 \bmod 11$.
>
> **6. Tornare al modulo 33.** Le classi modulo 33 che modulo 11 danno 4: $4$, $15$, $26$.
>
> È la soluzione ufficiale: $X \equiv 4 + 11k \bmod 33$ con $k = 0, 1, 2$. Controllo di una: $18 \cdot 15 = 270 = 8 \cdot 33 + 6$.

> [!ESAME] Appello del 10/09/2026, problema 2, versione A, punto b)
> La congruenza è $16X \equiv 8 \bmod 86$.
>
> $\mathrm{MCD}(16, 86) = 2$ divide 8: ci sono esattamente due soluzioni modulo 86. Dividendo per 2: $8X \equiv 4 \bmod 43$. L'inverso di 8 modulo 43 è 27, e $27 \cdot 4 = 108 \equiv 22 \bmod 43$. Modulo 86: **22** e **65**, cioè 22 più 43. È la soluzione ufficiale; l'inverso 27 lì è dato senza conti, e si trova con Euclide.

> [!ESAME] Appello del 03/02/2026, problema 2, versione B, punto a)
> «In $\mathbb{Z}_{35}$, determinare tutte le soluzioni della congruenza $15X \equiv 10 \pmod{35}$.»
>
> $\mathrm{MCD}(15, 35) = 5$ divide 10. Dividendo per 5: $3X \equiv 2 \bmod 7$. L'inverso di 3 modulo 7 è 5, e $5 \cdot 2 = 10 \equiv 3$. Modulo 35 le soluzioni sono cinque: 3, 10, 17, 24, 31. È la soluzione ufficiale.

### Errori da evitare

- Dividere coefficiente e termine noto per il massimo comun divisore e dimenticare di dividere il modulo.
- Fermarsi alla soluzione modulo $N/d$ quando la domanda chiede le soluzioni modulo $N$.
- Dire «non ha soluzioni» solo perché il coefficiente non è invertibile: bisogna guardare se il massimo comun divisore divide il termine noto.
- Calcolare il massimo comun divisore tra coefficiente e termine noto, invece che tra coefficiente e **modulo**.
- Nel criterio per 11, partire con il segno più dalla cifra di sinistra: si parte dalle unità. Per decidere solo se è divisibile non cambia, per il resto sì.

## Quiz

```quiz
D: (Quiz del 03/02/2026, domanda 9, versione 1.) Quale delle seguenti congruenze **non** ammette soluzioni?
+ $24X \equiv 22 \bmod 40$
- $12X \equiv 5 \bmod 25$
- $33X \equiv 27 \bmod 39$
- $10X \equiv 25 \bmod 35$
- $8X \equiv 35 \bmod 55$
= $\mathrm{MCD}(24, 40) = 8$, e 8 non divide 22. La più insidiosa è $33X \equiv 27 \bmod 39$: il coefficiente non è invertibile, ma $\mathrm{MCD}(33, 39) = 3$ divide 27, quindi le soluzioni ci sono.

D: (Quiz del 03/02/2026, domanda 9, versione 3.) Quale delle seguenti congruenze **non** ammette soluzioni?
+ $20X \equiv 34 \bmod 52$
- $14X \equiv 7 \bmod 49$
- $15X \equiv 18 \bmod 51$
- $16X \equiv 26 \bmod 50$
- $27X \equiv 21 \bmod 70$
= $\mathrm{MCD}(20, 52) = 4$, e 4 non divide 34. La più insidiosa è $16X \equiv 26 \bmod 50$: anche qui tutto è pari, ma il massimo comun divisore è 2, che divide 26.

D: (Quiz del 10/09/2026, domanda 10.) Quale delle seguenti congruenze non ha soluzioni modulo 24?
+ $10X \equiv 21 \bmod 24$
- $14X \equiv 8 \bmod 24$
- $9X \equiv 15 \bmod 24$
- $16X \equiv 8 \bmod 24$
- $7X \equiv 15 \bmod 24$
= $\mathrm{MCD}(10, 24) = 2$ non divide 21: un numero pari non può avere resto dispari con un modulo pari. La più insidiosa è $16X \equiv 8 \bmod 24$: il massimo comun divisore è 8, grande, ma divide 8, e le soluzioni sono addirittura otto.

D: (Quiz del 2021–25.) La congruenza $6X \equiv 15 \bmod 33$
+ ha esattamente 3 soluzioni modulo 33
- non ha soluzioni
- ha esattamente 1 soluzione modulo 33
- ha esattamente 3 soluzioni modulo 11
- ha esattamente 6 soluzioni modulo 33
= $\mathrm{MCD}(6, 33) = 3$ divide 15: tre soluzioni modulo 33, che sono 8, 19 e 30. La più insidiosa è «ha esattamente 3 soluzioni modulo 11»: modulo 11 la soluzione è una sola, 8; il tre viene fuori tornando al modulo 33.

D: (Quiz del 2021–25.) Si consideri la congruenza $8X \equiv 6 \bmod 38$. Allora:
+ 15 è l'unica soluzione modulo 19
- 15 è l'unica soluzione modulo 38
- non ci sono soluzioni
- 5 è l'unica soluzione modulo 19
- ci sono 4 soluzioni modulo 38
= Dividendo per 2: $4X \equiv 3 \bmod 19$; l'inverso di 4 è 5, e $15 \equiv 3 \cdot 5$. La più insidiosa è «15 è l'unica soluzione modulo 38»: modulo 38 le soluzioni sono due, 15 e 34.

D: (Quiz del 2021–25.) La congruenza $20X \equiv 12 \bmod 44$ ha esattamente
+ 4 soluzioni modulo 44
- 2 soluzioni modulo 44
- nessuna soluzione
- 4 soluzioni modulo 11
- 1 soluzione modulo 22
= $\mathrm{MCD}(20, 44) = 4$ divide 12: quattro soluzioni modulo 44, cioè 5, 16, 27, 38. La più insidiosa è «4 soluzioni modulo 11»: modulo 11 la soluzione è una sola, 5.

D: (Appello del 03/02/2026, problema 2, versione A.) Quale di questi numeri è una soluzione di $18X \equiv 6 \bmod 33$?
+ 15
- 2
- 11
- 6
- 22
= Le soluzioni sono 4, 15 e 26; $18 \cdot 15 = 270 = 264 + 6$. La più insidiosa è 2: è l'inverso di 6 modulo 11, un passaggio del conto e non la soluzione.

D: Qual è il resto di 2026 nella divisione per 9?
N: 1
= La somma delle cifre è 10, e $1 + 0 = 1$: un numero e la somma delle sue cifre hanno lo stesso resto modulo 9.
```

## Esercizi

::: esercizio base Riscaldamento: un inverso
Trova l'inverso di 7 modulo 12.
::: soluzione
$7 \cdot 7 = 49 = 48 + 1$: è 7.
:::

::: esercizio base Riscaldamento: ha soluzioni?
Senza risolverle, di' se hanno soluzioni: $6X \equiv 4 \bmod 9$; $6X \equiv 3 \bmod 9$; $7X \equiv 3 \bmod 12$.
::: soluzione
La prima no: $\mathrm{MCD}(6, 9) = 3$ non divide 4. La seconda sì: 3 divide 3. La terza sì: $\mathrm{MCD}(7, 12) = 1$.
:::

::: esercizio base Riscaldamento: il caso facile
Risolvi $7X \equiv 3 \bmod 12$.
::: soluzione
L'inverso di 7 è 7. $X \equiv 21 \equiv 9 \bmod 12$. Controllo: $63 = 60 + 3$.
:::

::: esercizio base Riscaldamento: somma delle cifre
Il numero 918273 è divisibile per 3? E per 9?
::: soluzione
La somma delle cifre è 30: divisibile per 3, non per 9. Il resto nella divisione per 9 è 3.
:::

::: esercizio medio Dividere per il massimo comun divisore
Risolvi $14X \equiv 21 \bmod 35$ e scrivi tutte le soluzioni modulo 35.
::: soluzione
$\mathrm{MCD}(14, 35) = 7$ divide 21. Dividendo per 7: $2X \equiv 3 \bmod 5$. L'inverso di 2 modulo 5 è 3: $X \equiv 9 \equiv 4 \bmod 5$. Modulo 35 sono sette: 4, 9, 14, 19, 24, 29, 34.
:::

::: esercizio medio Un'equazione tra classi resto
In $\mathbb{Z}_{14}$ trova tutte le classi $\bar x$ per cui $\bar 6 \cdot \bar x = \overline{10}$.
::: soluzione
È la congruenza $6X \equiv 10 \bmod 14$. $\mathrm{MCD}(6, 14) = 2$ divide 10. Dividendo per 2: $3X \equiv 5 \bmod 7$. L'inverso di 3 modulo 7 è 5, e $25 \equiv 4$. Modulo 14 le classi sono due: $\bar 4$ e $\overline{11}$.
:::

::: esercizio esame Tutte le soluzioni
«In $\mathbb{Z}_{25}$, determinare tutte le soluzioni della congruenza $10X \equiv 15 \pmod{25}$.» (sul modello dell'appello del 03/02/2026)
::: soluzione
$\mathrm{MCD}(10, 25) = 5$ divide 15. Dividendo per 5: $2X \equiv 3 \bmod 5$, quindi $X \equiv 4 \bmod 5$. Modulo 25 le soluzioni sono cinque: 4, 9, 14, 19, 24. Controllo di una: $10 \cdot 9 = 90 = 75 + 15$.
:::

::: esercizio difficile Perché le soluzioni sono proprio d
Spiega perché, se $x_0$ è una soluzione di $aX \equiv c \bmod N$ e $d = \mathrm{MCD}(a, N)$, anche $x_0 + N/d$ è una soluzione.
::: soluzione
$a(x_0 + N/d) = ax_0 + (a/d) \cdot N$. Siccome $d$ divide $a$, il numero $a/d$ è intero, quindi il secondo pezzo è un multiplo di $N$ e modulo $N$ sparisce: resta $ax_0 \equiv c$. Ripetendo, dopo $d$ passi si è aggiunto $N$ e si torna alla classe di partenza: le classi diverse sono $d$.
:::

## Domande di ripasso

::: domanda Che cos'è una congruenza lineare?
Un'equazione della forma a per X congruo a c modulo N, con l'incognita X al primo grado.
:::

::: domanda Quando una congruenza lineare ha soluzioni?
Quando il massimo comun divisore del coefficiente e del modulo divide il termine noto.
:::

::: domanda Come si risolve quando il coefficiente e il modulo hanno un divisore comune?
Si controlla che il massimo comun divisore divida il termine noto, e si dividono per lui coefficiente, termine noto e modulo. La congruenza nuova si risolve moltiplicando per l'inverso del coefficiente.
:::

::: domanda Quante soluzioni ha una congruenza lineare risolubile?
Una modulo N diviso d, e d modulo N, dove d è il massimo comun divisore del coefficiente e del modulo.
:::

::: domanda Perché un numero è divisibile per 9 quando lo è la somma delle sue cifre?
Perché 10 è congruo a 1 modulo 9, e così tutte le sue potenze: il numero e la somma delle sue cifre hanno lo stesso resto.
:::

## Glossario

```glossario
Congruenza lineare | Equazione della forma a per X congruo a c modulo N, con X incognita.
Coefficiente | Il numero a che moltiplica l'incognita.
Termine noto | Il numero c a destra del segno di congruenza.
Risolubile | Detto di una congruenza che ha almeno una soluzione.
Inverso modulo N | Il numero che moltiplicato per a dà resto 1 nella divisione per N; c'è quando a e N non hanno divisori comuni.
Criterio di divisibilità | Regola per decidere dalle cifre se un numero è divisibile per un altro.
Somma a segni alterni | La somma delle cifre prese con i segni più e meno alternati, partendo dalle unità.
```

## Checklist

```checklist
- So dire se una congruenza lineare ha soluzioni calcolando un massimo comun divisore.
- So risolverla quando il coefficiente è invertibile, trovando l'inverso.
- So risolverla nel caso generale, dividendo anche il modulo.
- So scrivere tutte le soluzioni modulo N e dire quante sono.
- So leggere nelle risposte dei quiz «modulo che cosa» sono contate le soluzioni.
- So i criteri di divisibilità per 3, 9 e 11 e perché funzionano.
```

## Fonti

- A. Mori, *Lezioni di Matematica Discreta* (testo del canale B), cap. 7 «Aritmetica modulare», pp. 143–145: congruenze lineari, i due casi, teorema 7.22 e i tre esempi, nota 7.23; pp. 145–147: proposizione 7.26 con la dimostrazione. Gli esempi numerici dei criteri sono miei.
- Appello di Matematica Discreta del 03/02/2026, problema 2, versioni A e B, e quiz, domanda 9; appello del 10/09/2026, problema 2, versione A, e quiz, domanda 10; quiz del 2021–25. Con le soluzioni ufficiali.
- L'argomento della lezione è una mia scelta: il diario dell'anno scorso finisce alla lezione 24. Tutti i conti sono ricontrollati con un programma.
