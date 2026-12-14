---
corso: MDAG
modulo: MD
lezione: S11
tipo: riassunto
titolo: "Settimana 11 (MD): classi resto, congruenze lineari, gruppi ciclici"
data: 2026-12-11
docenti: Andrea Mori, Ignazio Longhi e Lea Terracini
sopratitolo: Riassunto settimanale · Matematica Discreta · Canali A, B e C · 07/12 – 11/12/2026
descrizione: >-
  Riassunto della settimana 11 di Matematica Discreta: funzioni ben definite tra classi resto, la funzione di Eulero
  di un prodotto e RSA, congruenze lineari e criteri di divisibilità, gruppi ciclici, con otto domande dei quiz e
  dei problemi d'esame.
lede: >-
  Tre lezioni che chiudono l'aritmetica modulare e i gruppi: quando una formula sulle classi resto ha senso, come si
  risolve un'equazione di primo grado con le classi, e come si riconosce un gruppo fatto dalle potenze di un solo
  elemento. Sono tutte domande fisse degli appelli.
materiale: libro
scheda:
  Lezioni: "[D24](D24_omomorfismi_classi_resto_rsa.html) lun 07/12 · [D25](D25_congruenze_lineari_criteri_divisibilita.html) mer 09/12 · [D26](D26_gruppi_ciclici.html) ven 11/12"
  Libro: A. Mori, Lezioni di Matematica Discreta, cap. 6, pp. 124–127, e cap. 7, pp. 134–150
  Tempo di ripasso: 45 minuti
fonte: >-
  Gli appunti delle lezioni D24, D25 e D26 di Matematica Discreta, scritti sul libro di A. Mori; appello del
  03/02/2026 (quiz e problema 2), appello dell'08/09/2025
appunti_html: appunti/MDAG/riassunto_settimana_11_MD.html
genera_html: true
---

## In breve

- Una formula sulle classi resto è **ben definita** quando non dipende dal rappresentante scelto: si controlla aggiungendo al rappresentante il modulo di partenza.
- Tra due gruppi di classi resto con la somma, «moltiplica per un numero fisso» è un omomorfismo ben definito solo se il modulo di partenza, per quel numero, è un multiplo del modulo di arrivo.
- Quando due moduli non hanno divisori comuni, una classe modulo il loro prodotto equivale a una coppia di classi. Ne viene che la funzione di Eulero di quel prodotto è il prodotto delle due funzioni di Eulero, e su questo si regge **RSA**.
- Una **congruenza lineare** ha soluzioni esattamente quando il massimo comun divisore tra coefficiente e modulo divide il termine noto. Si risolve dividendo tutto per quel divisore, modulo compreso.
- Le soluzioni, contate con il modulo di partenza, sono tante quante quel massimo comun divisore.
- Un gruppo è **ciclico** quando le potenze di un solo elemento sono tutto il gruppo. Non commutativo: mai ciclico. Ordine primo: sempre ciclico.

> [!NOTA] Le lezioni della settimana
> Nel canale B: lunedì 07/12 la D24, mercoledì 09/12 la D25, venerdì 11/12 la D26, dal calendario ufficiale; martedì 08/12 era festa. Gli argomenti della D24 vengono dal diario dell'anno scorso, quelli della D25 e della D26 li ho scelti io dal libro, perché quel diario finisce alla lezione 24: quello che è stato fatto davvero in aula non lo so.

## D24 · Funzioni tra classi resto e RSA (lun 07/12)

Una classe resto ha tanti rappresentanti, e una formula che usa il rappresentante deve dare lo stesso risultato per tutti.

**Buona definizione.** La regola «manda la classe di $n$ modulo 8 nella classe di $n$ modulo 5» non è una funzione: 3 e 11 sono la stessa classe modulo 8, ma classi diverse modulo 5. Funziona solo quando il modulo nuovo **divide** quello vecchio (proposizione 7.8): da modulo 12 a modulo 4 sì, da modulo 8 a modulo 5 no.

**Omomorfismi tra classi resto.** Una funzione da $\mathbb{Z}_N$ a $\mathbb{Z}_M$ del tipo $\bar x \mapsto \overline{ax}$ è ben definita, ed è un omomorfismo, esattamente quando $N \cdot a$ è un multiplo di $M$. Con un termine in più, come $ax + b$, non è un omomorfismo: non manda la classe di 0 in quella di 0.

**Verso un gruppo qualsiasi.** La funzione che manda la classe di $k$ modulo $N$ nella potenza $g^{ak}$ è ben definita esattamente quando il periodo di $g$ divide $a \cdot N$.

**Due moduli senza divisori comuni.** Una classe modulo 15 è la stessa cosa di una coppia: la sua classe modulo 3 e la sua classe modulo 5 (proposizione 7.16). Le classi invertibili corrispondono alle coppie di invertibili, quindi

$$\varphi(15) = \varphi(3) \cdot \varphi(5) = 2 \cdot 4 = 8$$

La regola vale solo senza divisori comuni: $\varphi(4)$ è 2, non $\varphi(2) \cdot \varphi(2) = 1$.

**RSA.** Si scelgono due primi, per esempio 3 e 11, e si pubblica il prodotto 33 con un esponente, 3. L'esponente segreto è l'inverso di 3 modulo $\varphi(33) = 20$, cioè 7. Il messaggio 2 si cifra con $2^3 = 8$ e si decifra con $8^7$, che modulo 33 ridà 2: funziona per il teorema di Eulero.

::: prova La formula $f(\bar x) = \overline{4x}$ definisce un omomorfismo da $\mathbb{Z}_6$ a $\mathbb{Z}_8$? E $f(\bar x) = \overline{3x}$?
Con 4: $6 \cdot 4 = 24$ è un multiplo di 8, quindi sì. Con 3: $6 \cdot 3 = 18$ non lo è, quindi no. Infatti le classi di 0 e di 6 modulo 6 coincidono, ma 0 e 18 modulo 8 no.
:::

> [!RICORDA]
> - Ben definita: stesso risultato per tutti i rappresentanti.
> - Da $\mathbb{Z}_N$ a $\mathbb{Z}_M$, $\bar x \mapsto \overline{ax}$: serve $N \cdot a$ multiplo di $M$.
> - $\varphi$ di un prodotto è il prodotto delle $\varphi$ solo senza divisori comuni.

## D25 · Congruenze lineari (mer 09/12)

Una congruenza lineare è un'equazione di primo grado con le classi resto: si cercano gli interi $X$ che la rendono vera.

**Coefficiente invertibile.** In $5X \equiv 4 \bmod 22$ il 5 non ha divisori comuni con 22: si moltiplica per il suo inverso, che è 9, e si ottiene $X \equiv 36 \equiv 14$. Una sola classe.

**Caso generale** (teorema 7.22). Sia $d$ il massimo comun divisore tra coefficiente e modulo.

| | Che cosa succede |
|---|---|
| $d$ non divide il termine noto | nessuna soluzione |
| $d$ divide il termine noto | si divide tutto per $d$, modulo compreso, e si risolve come prima |

**Esempio.** $9X \equiv 12 \bmod 51$.

1. Il massimo comun divisore di 9 e 51 è 3, e 3 divide 12: ci sono soluzioni.
2. Divido per 3: $3X \equiv 4 \bmod 17$.
3. L'inverso di 3 modulo 17 è 6, perché $18 = 17 + 1$. Quindi $X \equiv 24 \equiv 7 \bmod 17$.
4. Modulo 51 le soluzioni sono tre, a distanza 17: 7, 24, 41.

**Quante soluzioni.** Una sola classe con il modulo ridotto; $d$ classi con il modulo di partenza.

**Criteri di divisibilità** (proposizione 7.26). Vengono dal resto delle potenze di 10. Modulo 9 e modulo 3 ogni potenza di 10 dà resto 1: conta la **somma delle cifre**. Modulo 11 le potenze di 10 danno 1 e $-1$ alternati: conta la **somma a segni alterni**. Per 2, 5 e 10 basta l'ultima cifra.

::: prova La congruenza $12X \equiv 22 \bmod 28$ ha soluzioni? E $12X \equiv 20 \bmod 28$?
Il massimo comun divisore di 12 e 28 è 4. Non divide 22: la prima non ha soluzioni. Divide 20: la seconda ne ha, e modulo 28 sono quattro.
:::

> [!RICORDA]
> - Soluzioni esattamente quando il massimo comun divisore tra coefficiente e modulo divide il termine noto.
> - Si divide tutto, anche il modulo, e poi si usa l'inverso.
> - Le soluzioni modulo il numero di partenza sono tante quante quel divisore.

## D26 · Gruppi ciclici (ven 11/12)

In certi gruppi un elemento solo, ripetuto, produce tutti gli altri: sono i gruppi ciclici, e quell'elemento è un generatore.

```grafico
titolo: Il gruppo delle classi resto modulo 6 come un orologio con sei tacche. Aggiungere la classe di 1 vuol dire fare un passo in senso orario: in sei passi si toccano tutte le tacche. Con passi di 2 se ne toccano solo tre
x: -3.4 3.4
y: -3 3
assi: no
griglia: no
cerchio: 0 0 2 | grigio
punto: 0 2 | verde
punto: 1.73 1 | blu
punto: 1.73 -1 | verde
punto: 0 -2 | blu
punto: -1.73 -1 | verde
punto: -1.73 1 | blu
testo: 0 2.5 | verde | "0"
testo: 2.2 1.25 | blu | "1"
testo: 2.2 -1.25 | verde | "2"
testo: 0 -2.5 | blu | "3"
testo: -2.2 -1.25 | verde | "4"
testo: -2.2 1.25 | blu | "5"
```

**Come si decide se un gruppo è ciclico**, nell'ordine:

1. **non è commutativo?** Non è ciclico: le potenze di uno stesso elemento commutano sempre. Per questo $S_3$ non lo è;
2. **ha un numero primo di elementi?** È ciclico, e ogni elemento diverso dal neutro lo genera (da Lagrange);
3. **è un prodotto $\mathbb{Z}_a \times \mathbb{Z}_b$?** È ciclico esattamente quando $a$ e $b$ non hanno divisori comuni (nota 7.19);
4. **è infinito?** Se ha un elemento diverso dal neutro con periodo finito, non è ciclico;
5. **è finito?** Si cerca un elemento che abbia per periodo l'ordine del gruppo.

**Commutativo non basta.** Le classi invertibili modulo 8 sono quattro e commutano, ma i quadrati di 3, 5 e 7 danno tutti resto 1: nessun elemento ha periodo 4.

**Due soli modelli.** Un gruppo ciclico infinito è una copia di $\mathbb{Z}$; uno con $N$ elementi è una copia di $\mathbb{Z}_N$ (proposizione 7.7). Due gruppi ciclici con lo stesso numero di elementi sono lo stesso gruppo con i nomi cambiati.

::: prova Sono ciclici $\mathbb{Z}_4 \times \mathbb{Z}_9$, $\mathbb{Z}_4 \times \mathbb{Z}_6$ e un gruppo con 13 elementi?
Il primo sì: 4 e 9 non hanno divisori comuni. Il secondo no: hanno in comune il 2. Il terzo sì, perché 13 è primo.
:::

> [!RICORDA]
> - Ciclico: le potenze di un solo elemento sono tutto il gruppo.
> - Non commutativo: non ciclico. Ordine primo: ciclico.
> - Prodotto di due gruppi di classi resto: ciclico se i moduli non hanno divisori comuni.

## Verso l'esame

- **Quiz**: «quale congruenza non ammette soluzioni» e «quale formula definisce un omomorfismo» sono due domande del quiz del 03/02/2026; la prima ricorre in molti appelli. Tutte e due si decidono con un massimo comun divisore o un multiplo, senza risolvere niente.
- **Problemi**: il primo punto del problema 2 è spesso «determinare tutte le soluzioni» di una congruenza lineare. Vanno scritte **tutte** le classi, con il modulo di partenza.
- «Dire se è ciclico e, in caso affermativo, determinarne un generatore» vale 4 punti nell'appello dell'08/09/2025. Ogni risposta va motivata.
- Alla prova di Matematica Discreta sono ammessi libro e appunti: conviene avere sottomano lo schema dei cinque controlli.

## Domande di ripasso

::: domanda Che cosa vuol dire che una funzione sulle classi resto è ben definita?
Che dà lo stesso risultato per tutti i rappresentanti della stessa classe.
:::

::: domanda Quando la formula «moltiplica per $a$» è un omomorfismo da $\mathbb{Z}_N$ a $\mathbb{Z}_M$?
Quando $N \cdot a$ è un multiplo di $M$.
:::

::: domanda Quando una congruenza lineare ha soluzioni?
Quando il massimo comun divisore tra il coefficiente e il modulo divide il termine noto.
:::

::: domanda Come si risolve, e quante soluzioni ha?
Si divide tutto per quel massimo comun divisore, modulo compreso, e si moltiplica per l'inverso del coefficiente. Con il modulo di partenza le soluzioni sono tante quante il divisore.
:::

::: domanda Perché un gruppo non commutativo non è ciclico?
Perché in un gruppo ciclico tutti gli elementi sono potenze dello stesso elemento, e quelle commutano.
:::

::: domanda Quando un prodotto di due gruppi di classi resto è ciclico?
Quando i due moduli non hanno divisori comuni. Lo genera la coppia delle due classi di 1.
:::

## Quiz d'esame

Le prime sei domande sono vere: quiz e problemi dell'appello del 03/02/2026, in versioni diverse da quelle usate nelle lezioni. Le ultime due sono costruite sui problemi indicati, che nell'appello chiedono una risposta scritta. Le risposte sono ricontrollate con un programma.

```quiz
D: Quiz del 03/02/2026, domanda 10, versione 2. Quale delle seguenti formule è una buona definizione per un omomorfismo $f : \mathbb{Z}_{18} \to \mathbb{Z}_{42}$?
+ $f(x) = 7x$
- $f(x) = 2x$
- $f(x) = 3x$
- $f(x) = 7x + 7$
- $f(x) = 3x + 3$
= Serve che 18 per il coefficiente sia un multiplo di 42: $18 \cdot 7 = 126 = 42 \cdot 3$. Con 2 viene 36 e con 3 viene 54, che non lo sono. La più insidiosa è $7x + 7$: ha il coefficiente giusto, ma manda la classe di 0 in quella di 7, e un omomorfismo manda il neutro nel neutro.

D: Quiz del 03/02/2026, domanda 10, versione 4. Quale delle seguenti formule è una buona definizione per un omomorfismo $f : \mathbb{Z}_{24} \to \mathbb{Z}_{66}$?
+ $f(x) = 11x$
- $f(x) = 6x$
- $f(x) = 3x + 3$
- $f(x) = 11x + 1$
- $f(x) = 6x + 3$
= $24 \cdot 11 = 264 = 66 \cdot 4$. La più insidiosa è $6x$: 6 divide sia 24 sia 66, ma $24 \cdot 6 = 144$ non è un multiplo di 66, perché $66 \cdot 2 = 132$ e $66 \cdot 3 = 198$. Le tre formule con un termine in più non mandano la classe di 0 in sé stessa.

D: Quiz del 03/02/2026, domanda 9, versione 2. Quale delle seguenti congruenze NON ammette soluzioni?
+ $10X \equiv 21 \bmod 34$
- $30X \equiv 21 \bmod 33$
- $18X \equiv 24 \bmod 66$
- $13X \equiv 7 \bmod 50$
- $18X \equiv 45 \bmod 63$
= Il massimo comun divisore di 10 e 34 è 2, e 2 non divide 21. La più insidiosa è $18X \equiv 45 \bmod 63$: il divisore comune è 9, grande, ma divide 45. Per 30 e 33 è 3, che divide 21. Per 18 e 66 è 6, che divide 24. 13 e 50 non hanno divisori comuni, quindi la soluzione c'è sempre.

D: Quiz del 03/02/2026, domanda 9, versione 4. Quale delle seguenti congruenze NON ammette soluzioni?
+ $12X \equiv 22 \bmod 28$
- $14X \equiv 26 \bmod 54$
- $15X \equiv 18 \bmod 48$
- $20X \equiv 10 \bmod 35$
- $32X \equiv 27 \bmod 55$
= Il massimo comun divisore di 12 e 28 è 4, e 4 non divide 22. La più insidiosa è $14X \equiv 26 \bmod 54$: tutti numeri pari come nella risposta giusta, ma lì il divisore comune è 2, che divide 26. Per 15 e 48 è 3, che divide 18. Per 20 e 35 è 5, che divide 10. 32 e 55 non hanno divisori comuni.

D: Appello del 03/02/2026, problema 2 a), versione C. In $\mathbb{Z}_{39}$, quali sono tutte le soluzioni della congruenza $12X \equiv 9 \bmod 39$?
+ Le classi di 4, 17 e 30
- Solo la classe di 4
- Le classi di 4, 13 e 26
- Le classi di 10, 23 e 36
- Nessuna
= Il massimo comun divisore di 12 e 39 è 3, che divide 9. Dividendo: $4X \equiv 3 \bmod 13$; l'inverso di 4 modulo 13 è 10, quindi $X \equiv 30 \equiv 4 \bmod 13$. Modulo 39 le soluzioni sono tre, a distanza 13: 4, 17, 30, come nella soluzione ufficiale. La più insidiosa è «solo la classe di 4»: è la soluzione con il modulo ridotto, ma il testo chiede le classi di $\mathbb{Z}_{39}$. Le classi di 10, 23 e 36 vengono fermandosi all'inverso senza moltiplicare per 3.

D: Appello del 03/02/2026, problema 2 a), versione D. Quante soluzioni ha in $\mathbb{Z}_{65}$ la congruenza $25X \equiv 15 \bmod 65$?
+ 5
- 1
- 13
- 0
- 25
= Il massimo comun divisore di 25 e 65 è 5, che divide 15: le soluzioni modulo 65 sono 5. La soluzione ufficiale le elenca: 11, 24, 37, 50, 63. La più insidiosa è 13, che è il modulo ridotto e la distanza tra una soluzione e la successiva, non il loro numero. Una sola è la soluzione modulo 13.

D: Dal problema 2 b) dell'appello del 03/02/2026, versione C: «verificare che il gruppo moltiplicativo $\mathbb{Z}_7^\times$ è ciclico e generato da $[3]_7$». Il gruppo ha 6 elementi. Quali potenze di 3 basta controllare che non diano resto 1?
+ Quelle con esponente 2 e 3
- Tutte, dall'esponente 1 al 5
- Solo quella con esponente 3
- Quelle con esponente 2 e 4
- Solo quella con esponente 6
= Il periodo divide 6: può essere 1, 2, 3 o 6. Esclusi 2 e 3, resta 6. Infatti $3^2 = 9$ dà resto 2 e $3^3 = 27$ dà resto 6. Controllarle tutte funziona ma non serve. Solo l'esponente 3 non esclude il periodo 2. L'esponente 4 non divide 6. La sesta potenza dà 1 per ogni elemento del gruppo.

D: Sul modello del problema 1 c) dell'appello dell'08/09/2025. Quale di questi gruppi è ciclico?
+ $\mathbb{Z}_5 \times \mathbb{Z}_6$
- $\mathbb{Z} \times \mathbb{Z}_5$
- $\mathbb{Z}_5 \times \mathbb{Z}_{10}$
- $\mathbb{Z}_8^\times$
- $S_3$
= 5 e 6 non hanno divisori comuni, e la coppia delle due classi di 1 ha periodo 30. La più insidiosa è $\mathbb{Z} \times \mathbb{Z}_5$: sembra generato dalla coppia di 1 e della classe di 1, ma è infinito e ha un elemento di periodo 5 diverso dal neutro. In $\mathbb{Z}_5 \times \mathbb{Z}_{10}$ i moduli hanno in comune il 5. In $\mathbb{Z}_8^\times$ tutti i quadrati danno 1. $S_3$ non è commutativo.
```

## Fonti

- Gli appunti delle lezioni [D24](D24_omomorfismi_classi_resto_rsa.html), [D25](D25_congruenze_lineari_criteri_divisibilita.html) e [D26](D26_gruppi_ciclici.html), scritti sul libro di A. Mori, *Lezioni di Matematica Discreta*, cap. 6 (pp. 124–127) e cap. 7 (pp. 134–150).
- Appello di Matematica Discreta del 03/02/2026: quiz, domande 9 (versioni 2 e 4) e 10 (versioni 2 e 4); problema 2, punto a), versioni C e D, con le soluzioni ufficiali; punto b), versione C. Appello dell'08/09/2025, problema 1, punto c).
- Le date delle lezioni vengono dal calendario ufficiale del canale B. Gli argomenti della D25 e della D26 li ho scelti io dal libro.
