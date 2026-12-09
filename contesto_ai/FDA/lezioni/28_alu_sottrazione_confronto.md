---
corso: FDA
lezione: "28"
titolo: "ALU: sottrazione, NOR, confronto e overflow"
data: 2026-12-04
docenti: Stefano Berardi
sopratitolo: Canale B · Lezione 28 · Unità logico-aritmetica, seconda parte
simboli_logici: si
descrizione: >-
  Appunti della lezione 28 di Fondamenti dell'Informatica (canale B): la seconda parte dell'unità logico-aritmetica.
  Come si fa la sottrazione con un sommatore, la NOR con una AND, il confronto «minore di» con una sottrazione, come
  si riconosce l'overflow, e le quattro linee di controllo dell'ALU.
lede: >-
  L'ALU della lezione scorsa sa fare AND, OR e somma. Con due invertitori e un ingresso in più, lo stesso circuito
  fa anche la sottrazione, la NOR e il confronto tra due numeri. Non si aggiungono operazioni: si riusano quelle che
  ci sono.
materiale: slide
scheda:
  Materiale: lucidi sull'unità logico-aritmetica del vecchio corso di Architettura
  Docente: Stefano Berardi · canale B · A.A. 2026/27
  Tempo di studio: 2 ore
fonte: >-
  Diario delle lezioni del canale B (lezione 29 del docente); lucidi «Logica digitale» del vecchio corso di
  Architetture, pubblicati sul Moodle del canale A
appunti_html: appunti/FDA/28_alu_sottrazione_confronto.html
genera_html: true
---

## In breve

- **Sottrazione**: `a − b` è `a` più l'opposto di `b`, e in complemento a 2 l'opposto si ottiene **invertendo i bit e sommando 1**. L'ALU inverte `b` con la linea `Binvert` e somma 1 mettendo a 1 il riporto in ingresso della prima posizione.
- Le due cose si fanno sempre insieme, quindi le comanda una linea sola: `Bnegate`.
- **NOR**: per De Morgan è l'AND dei due ingressi negati. Basta poter invertire anche `a`, con la linea `Ainvert`.
- **Confronto** (*set on less than*): `a` è minore di `b` quando `a − b` è negativo, cioè quando il bit più significativo della differenza vale 1.
- **Overflow**: il risultato di una somma con segno non sta nei bit a disposizione. Succede quando, nell'ultima posizione, il riporto in ingresso e quello in uscita sono diversi.
- L'ALU completa ha **quattro linee di controllo**: `Ainvert`, `Bnegate` e le due di `Operation`.

> [!CANALI]
> Nel canale B è la lezione di venerdì 04/12, dalle 11 alle 13. Per il docente è la lezione 29: qui è la 28. Il diario del canale B dice: «Lezione su Unità Logico Aritmetica del vecchio corso di Architettura usando i lucidi di uno studente del prof. Gaeta su ALU: seconda parte». Continua la [lezione 27](27_sommatori_alu.html).
>
> **Canali A e C.** Se l'ALU sia in programma negli altri canali non lo so. L'esame è comune.
>
> **Che cosa non so.** I lucidi usati dal docente non li ho: ho seguito i lucidi «Logica digitale» del vecchio corso di Architetture, sul Moodle del canale A, che costruiscono la stessa ALU, quella di un processore RISC-V. Che cosa il docente abbia messo nella prima parte e che cosa nella seconda è una mia ipotesi. Ho costruito un modello dell'ALU a 4 bit in un programma e ho controllato tutte le operazioni su tutte le 256 coppie di ingressi.

## La sottrazione con un sommatore

Nella [lezione 03](03_interi_con_segno_virgola_mobile.html) i numeri negativi si scrivevano in complemento a 2, e per cambiare segno a un numero la ricetta era: **invertire tutti i bit e sommare 1**. Su 4 bit, da 0011, che è 3, si passa a 1100 e poi a 1101, che è −3.

Sottrarre è sommare l'opposto:

$$a - b = a + (-b) = a + \overline{b} + 1$$

dove $\overline{b}$ è `b` con tutti i bit invertiti. Nell'ALU ci sono già quasi tutti i pezzi.

- **Invertire `b`**: prima del sommatore si mette una NOT e un multiplexer, che sceglie tra `b` e la sua negazione. La linea che comanda si chiama `Binvert`.
- **Sommare 1**: il riporto in ingresso della posizione 0, quella delle unità, era fermo a 0. Mettendolo a 1 il sommatore calcola `a + b + 1` senza nessuna porta in più.

```grafico
titolo: Il pezzo che si aggiunge all'ALU a 1 bit, davanti all'ingresso b. Il filo di b si divide: un ramo va dritto al multiplexer, l'altro passa da una NOT. La linea Binvert sceglie quale dei due far proseguire verso la AND, la OR e il sommatore della lezione 27
x: 0 10
y: 0 4.6
assi: no
griglia: no
testo: 0.8 2.6 | grigio | "b"
segmento: 1.1 2.6 2.0 2.6 | grigio
segmento: 2.0 3.3 2.0 1.9 | grigio
segmento: 2.0 3.3 5.6 3.3 | grigio
segmento: 2.0 1.9 3.0 1.9 | grigio
poligono: 3.0 1.5 4.4 1.5 4.4 2.3 3.0 2.3 | rosa | pieno
testo: 3.7 1.9 | rosa | "NOT"
segmento: 4.4 1.9 5.6 1.9 | grigio
poligono: 5.6 1.3 6.8 1.3 6.8 3.9 5.6 3.9 | verde | pieno
testo: 6.2 2.6 | verde | "mux"
freccia: 6.2 0.4 6.2 1.25 | rosa
testo: 7.7 0.6 | rosa | "Binvert"
freccia: 6.8 2.6 8.2 2.6 | verde
testo: 8.4 3.2 | verde | "b o non b"
testo: 3.8 3.7 | grigio | "b"
testo: 4.7 1.25 | grigio | "non b"
```

Tutto il resto dell'ALU resta com'era: quello che prima riceveva `b` ora riceve l'uscita di questo multiplexer.

**Esempio svolto.** $5 - 3$ su 4 bit: `a = 0101`, `b = 0011`. Con `Binvert` a 1 il sommatore riceve 0101 e 1100, e il riporto in ingresso della posizione 0 vale 1.

| Posizione | bit di `a` | bit di `b` invertito | `CarryIn` | somma | `CarryOut` |
|---|---|---|---|---|---|
| 0 | 1 | 0 | 1 | 0 | 1 |
| 1 | 0 | 0 | 1 | 1 | 0 |
| 2 | 1 | 1 | 0 | 0 | 1 |
| 3 | 0 | 1 | 1 | 0 | 1 |

Il risultato è 0010, cioè 2. L'ultimo riporto in uscita, 1, si butta via: in complemento a 2 è normale, e non vuol dire overflow.

**Una linea sola.** `Binvert` e il riporto in ingresso della posizione 0 valgono sempre la stessa cosa: tutti e due 0 per la somma, tutti e due 1 per la sottrazione. Si collegano insieme e si comandano con una sola linea, `Bnegate`: «prendi l'opposto di `b`».

::: prova Calcola $3 - 5$ su 4 bit come fa l'ALU: `a = 0011`, `b = 0101`. Che numero è il risultato, letto in complemento a 2?
`b` invertito è 1010. $0011 + 1010 + 1 = 1110$. In complemento a 2 è $-8 + 4 + 2 = -2$.
:::

> [!RICORDA]
> - $a - b = a + \overline{b} + 1$.
> - `Binvert` inverte `b`; il `CarryIn` della posizione 0 a 1 aggiunge l'1.
> - Insieme sono `Bnegate`.

## La NOR con una AND

Manca un'operazione logica che i processori usano: la NOR. Invece di aggiungere una porta, si usa De Morgan, come nella [lezione 26](26_forme_normali_porte_complete.html):

$$\overline{a \vee b} = \overline{a} \wedge \overline{b}$$

La NOR è l'**AND dei due ingressi negati**. `b` si può già invertire. Basta mettere lo stesso meccanismo anche su `a`: una NOT e un multiplexer, comandati da una linea nuova, `Ainvert`. Con `Ainvert` e `Binvert` a 1 e `Operation` a 00, dalla porta AND esce la NOR.

Su 4 bit, con `a = 0101` e `b = 0011`: i due invertiti sono 1010 e 1100, e il loro AND è 1000. Controllo: l'OR è 0111, e la sua negazione è 1000.

Con le stesse linee e `Operation` a 01 uscirebbe $\overline{a} \vee \overline{b}$, che per De Morgan è la NAND: gratis.

::: prova Che cosa esce dall'ALU a 4 bit con `a = 1100`, `b = 1010`, `Ainvert` e `Binvert` a 1 e `Operation` 00?
Gli invertiti sono 0011 e 0101; il loro AND è 0001. È la NOR: l'OR di 1100 e 1010 è 1110, negato 0001.
:::

> [!RICORDA]
> - NOR = AND degli ingressi negati.
> - Serve `Ainvert`, oltre a `Binvert`.

## Il confronto: minore di

L'ultima operazione risponde a una domanda: `a` è minore di `b`? Il risultato vale 1 se sì, 0 se no. Nei lucidi è l'istruzione *set on less than*, `slt`. Scritto su $n$ bit, il risultato ha tutti i bit a 0 tranne, al più, quello delle unità.

L'idea è riusare la sottrazione:

$$a < b \quad\text{esattamente quando}\quad a - b < 0$$

e un numero in complemento a 2 è negativo quando il suo **bit più significativo** vale 1. Quindi: si calcola `a − b`, si guarda il bit di segno del risultato, e lo si porta nel bit delle unità.

Nel circuito servono due aggiunte.

- Il multiplexer di ogni posizione ha un quarto ingresso, `Less`, scelto con `Operation` uguale a 11. È la combinazione rimasta libera nella lezione 27.
- `Less` vale 0 in tutte le posizioni tranne la 0. Nella posizione 0 è collegato a un'uscita nuova dell'ultima posizione, `Set`: il bit di somma del suo sommatore, cioè il segno di `a − b`.

```grafico
titolo: Il confronto su 4 bit. Le quattro ALU a 1 bit calcolano a − b. Il bit di somma dell'ultima posizione, che è il segno della differenza, esce da Set e torna indietro fino all'ingresso Less della posizione 0. Gli ingressi Less delle altre posizioni sono fissi a 0. Il risultato è 000 seguito da quel bit
x: 0 10
y: 0 5.2
assi: no
griglia: no
poligono: 0.8 2.0 2.4 2.0 2.4 3.4 0.8 3.4 | blu | pieno
testo: 1.6 2.7 | blu | "ALU 3"
poligono: 3.2 2.0 4.8 2.0 4.8 3.4 3.2 3.4 | blu | pieno
testo: 4.0 2.7 | blu | "ALU 2"
poligono: 5.6 2.0 7.2 2.0 7.2 3.4 5.6 3.4 | blu | pieno
testo: 6.4 2.7 | blu | "ALU 1"
poligono: 8.0 2.0 9.6 2.0 9.6 3.4 8.0 3.4 | blu | pieno
testo: 8.8 2.7 | blu | "ALU 0"
segmento: 1.2 3.4 1.2 4.5 | rosa
segmento: 1.2 4.5 9.2 4.5 | rosa
freccia: 9.2 4.5 9.2 3.45 | rosa
testo: 2.1 4.85 | rosa | "Set"
testo: 8.5 4.85 | rosa | "Less"
freccia: 1.6 2.0 1.6 1.1 | verde
freccia: 4.0 2.0 4.0 1.1 | verde
freccia: 6.4 2.0 6.4 1.1 | verde
freccia: 8.8 2.0 8.8 1.1 | verde
testo: 1.6 0.6 | verde | "0"
testo: 4.0 0.6 | verde | "0"
testo: 6.4 0.6 | verde | "0"
testo: 8.8 0.6 | rosa | "segno"
```

**Esempio svolto**, su 4 bit.

| `a` | `b` | `a − b` | bit di segno | risultato |
|---|---|---|---|---|
| 0011 (3) | 0101 (5) | 1110 (−2) | 1 | 0001: sì, 3 è minore di 5 |
| 0101 (5) | 0011 (3) | 0010 (2) | 0 | 0000: no |

Per il confronto le linee sono quelle della sottrazione, `Bnegate` a 1, con `Operation` a 11 al posto di 10.

> [!APPROFONDIMENTO] Quando il segno mente
> Se la sottrazione va in overflow, il bit di segno del risultato è sbagliato, e il confronto fatto così dà la risposta sbagliata. Su 4 bit, con `a = 0001` e `b = 1000`, cioè 1 e −8: la differenza vera è 9, che non sta in 4 bit; il circuito ottiene 1001, con il bit di segno a 1, e direbbe che 1 è minore di −8. Con il mio modello a 4 bit succede in 64 coppie su 256, tutte e sole quelle in cui la sottrazione va in overflow. Un'ALU vera corregge il bit `Set` usando il segnale di overflow della prossima sezione. Nei lucidi che ho questo dettaglio non c'è, e all'esame non dovrebbe servire.

::: prova Su 4 bit, che cosa dà il confronto per `a = 0010` e `b = 0010`? Perché?
`a − b` è 0000: bit di segno 0, risultato 0000. Due numeri uguali non sono uno minore dell'altro.
:::

> [!RICORDA]
> - $a < b$ quando $a - b$ è negativo: si guarda il bit più significativo della differenza.
> - `Set` dell'ultima posizione va nel `Less` della posizione 0.
> - `Operation` 11, con `Bnegate` a 1.

## L'overflow

Su 4 bit in complemento a 2 si rappresentano i numeri da −8 a 7. La somma $5 + 4$ fa 9, che non ci sta: il circuito calcola 0101 + 0100 = 1001, che letto con il segno è −7. Due numeri positivi hanno dato un risultato negativo. È l'**overflow** della [lezione 03](03_interi_con_segno_virgola_mobile.html).

> [!DEF] Overflow nell'ALU
> In una somma o in una sottrazione di interi con segno in complemento a 2 c'è **overflow** quando il risultato non è rappresentabile con i bit a disposizione. Si riconosce dal fatto che, nella posizione più significativa, il riporto in ingresso e il riporto in uscita sono **diversi**.

**Come si legge.** Ci sono due modi di accorgersene, e dicono la stessa cosa.

- **Dai segni**: in una somma, i due addendi hanno lo stesso segno e il risultato ha il segno opposto. Con addendi di segno diverso l'overflow non può esserci.
- **Dai riporti**: nell'ultima colonna, `CarryIn` e `CarryOut` sono uno 0 e l'altro 1. Il circuito usa questo: basta uno XOR tra i due riporti.

| Somma su 4 bit | `CarryIn` ultima | `CarryOut` ultima | Overflow |
|---|---|---|---|
| 0101 + 0100 = 1001 ($5 + 4$) | 1 | 0 | **sì** |
| 0110 + 0001 = 0111 ($6 + 1$) | 0 | 0 | no |
| 1011 + 0110 = 0001 ($-5 + 6$) | 1 | 1 | no |
| 1000 + 1111 = 0111 ($-8 + (-1)$) | 0 | 1 | **sì** |

> [!TRAPPOLA] Il riporto finale non è l'overflow
> Nella terza riga l'ultimo riporto in uscita vale 1 e il risultato è giusto: $-5 + 6 = 1$. Nella prima vale 0 e il risultato è sbagliato. Per i numeri **con segno** conta il confronto tra i due riporti dell'ultima colonna, non il riporto in uscita da solo. Il riporto in uscita da solo segnala che il risultato non ci sta solo per i numeri **senza segno**.

::: prova Su 4 bit, $0111 + 0001$ va in overflow? Rispondi con i segni e con i riporti.
Sì. Con i segni: due positivi, 7 e 1, danno 1000, che è negativo. Con i riporti: i riporti passano per tutte le colonne, quindi nell'ultima `CarryIn` vale 1; lì si sommano 0, 0 e 1, e `CarryOut` vale 0. Sono diversi.
:::

> [!RICORDA]
> - Overflow: stesso segno gli addendi, segno opposto il risultato.
> - Nel circuito: `CarryIn` diverso da `CarryOut` nell'ultima posizione.
> - Il solo `CarryOut` finale non basta.

## Le linee di controllo

Messa insieme, l'ALU ha due ingressi di dati, `a` e `b`, un'uscita `Result`, il segnale di overflow, e **quattro linee di controllo**: `Ainvert`, `Bnegate` e le due di `Operation`.

| `Ainvert` | `Bnegate` | `Operation` | Che cosa calcola |
|---|---|---|---|
| 0 | 0 | 00 | `a` AND `b` |
| 0 | 0 | 01 | `a` OR `b` |
| 0 | 0 | 10 | `a + b` |
| 0 | 1 | 10 | `a − b` |
| 0 | 1 | 11 | 1 se `a < b`, altrimenti 0 |
| 1 | 1 | 00 | `a` NOR `b` |

Sei operazioni con quattro linee. Il processore non «sceglie un circuito»: mette quattro bit sulle linee di controllo, e lo stesso circuito fa una cosa o l'altra.

Nell'ultima riga `Bnegate` a 1 mette a 1 anche il riporto in ingresso della posizione 0, che per la NOR non serve: non dà fastidio, perché con `Operation` 00 il sommatore non viene guardato.

Negli schemi l'ALU si disegna come un trapezio con una tacca, con `a` e `b` che entrano da un lato, `Result` che esce dall'altro e le linee di controllo dall'alto. Lo stesso simbolo si usa anche per un addizionatore: per questo si scrive sempre dentro quale dei due è.

::: prova Quali valori vanno sulle quattro linee per calcolare `a − b`? E per sapere se `a` è minore di `b`?
Sottrazione: `Ainvert` 0, `Bnegate` 1, `Operation` 10. Confronto: `Ainvert` 0, `Bnegate` 1, `Operation` 11. Cambia solo quale risultato esce dal multiplexer.
:::

> [!RICORDA]
> - Quattro linee: `Ainvert`, `Bnegate`, due di `Operation`.
> - 0000 AND, 0001 OR, 0010 somma, 0110 sottrazione, 0111 confronto, 1100 NOR.
> - Stesso circuito, comandi diversi.

## I simboli di questa lezione

| Simbolo | Si legge | Vuol dire | Esempio |
|---|---|---|---|
| $\overline{b}$ | «b negato» | `b` con tutti i bit invertiti | $\overline{0011} = 1100$ |
| $a + \overline{b} + 1$ | «a più b negato più uno» | il modo in cui l'ALU calcola $a - b$ | $0101 + 1100 + 1 = 0010$ |
| `Binvert`, `Ainvert` | «b invert», «a invert» | linee che fanno entrare l'ingresso negato | NOR: tutte e due a 1 |
| `Bnegate` | «b negate» | `Binvert` e il primo `CarryIn` insieme | 1 per la sottrazione |
| `Less`, `Set` | «less», «set» | l'ingresso e l'uscita in più per il confronto | `Set` è il segno di $a - b$ |
| `slt` | «set on less than» | l'operazione di confronto | 1 se $a < b$ |

## Verso l'esame

Le regole dell'esame, uguali per i tre canali, sono nella [scheda del corso](https://github.com/DonFlammer/unito-informatica/blob/main/contesto_ai/FDA/corso.md): 9 quiz in 45 minuti al computer.

Nelle simulazioni del 2023/24 che ho l'ALU non c'è. Ci sono però, in tutte e due, il **complemento a 2** e, nella lezione 03, l'**overflow**: questa lezione mostra come il circuito fa quei conti. Quello che conviene saper fare:

1. calcolare una **sottrazione** in complemento a 2 come somma: invertire, sommare, aggiungere 1;
2. dire se una somma con segno va in **overflow**, dai segni o dai riporti;
3. dire **quale operazione** fa l'ALU, conoscendo i valori delle linee di controllo;
4. spiegare perché il confronto si fa con una sottrazione.

### Una domanda sul modello, letta insieme

«Un'ALU a 4 bit lavora su interi in complemento a 2. Riceve `a = 0111` e `b = 0011`, con `Bnegate` a 1 e `Operation` a 10. Che cosa esce da `Result`? C'è overflow?»

**In pratica chiede:** una sottrazione, $7 - 3$, fatta come la fa il circuito.

> [!ESEMPIO] · la soluzione
> `b` invertito è 1100. Il riporto in ingresso della posizione 0 vale 1.
>
> | Posizione | bit di `a` | bit di `b` invertito | `CarryIn` | somma | `CarryOut` |
> |---|---|---|---|---|---|
> | 0 | 1 | 0 | 1 | 0 | 1 |
> | 1 | 1 | 0 | 1 | 0 | 1 |
> | 2 | 1 | 1 | 1 | 1 | 1 |
> | 3 | 0 | 1 | 1 | 0 | 1 |
>
> `Result` è **0100**, cioè 4. Nell'ultima posizione `CarryIn` e `CarryOut` valgono tutti e due 1: **niente overflow**. Il riporto finale a 1 si butta.

> [!METODO] Che cosa fa l'ALU
> 1. Leggi le linee: `Ainvert`, `Bnegate`, `Operation`.
> 2. Se `Ainvert` vale 1, inverti i bit di `a`. Se `Bnegate` vale 1, inverti i bit di `b` e metti a 1 il primo riporto.
> 3. `Operation` 00: AND bit a bit. 01: OR bit a bit. 10: somma con i riporti. 11: fai la somma, prendi il bit più significativo e mettilo nelle unità, con zeri davanti.
> 4. Per l'overflow guarda i due riporti dell'ultima posizione: diversi, overflow.

### Errori da evitare

- Invertire `b` e dimenticare il +1: si ottiene $a - b - 1$.
- Prendere il riporto in uscita finale per overflow.
- Cercare l'overflow in una somma di un positivo e un negativo: non può esserci.
- Pensare che per la NOR serva una porta in più.
- Nel confronto, leggere tutto `a − b` come risultato: il risultato è solo il suo bit di segno, spostato nelle unità.

## Quiz

```quiz
D: Come calcola l'ALU la sottrazione `a − b`?
+ somma `a`, `b` con i bit invertiti e 1
- somma `a` e `b` con i bit invertiti
- sottrae bit a bit, con un circuito di prestiti
- somma `a` invertito e `b`
- fa l'AND di `a` con `b` invertito
= In complemento a 2 l'opposto di `b` è `b` invertito più 1. La più insidiosa è «somma `a` e `b` con i bit invertiti»: manca il +1, e il risultato viene più piccolo di uno.

D: Su 4 bit, quanto fa $0110 - 0010$ calcolato dall'ALU?
+ 0100
- 0011
- 1000
- 0101
- 1100
= $0110 + 1101 + 1 = 0100$, con un riporto finale che si butta: 6 meno 2 fa 4. La più insidiosa è 0011: è il risultato senza il +1.

D: Da dove arriva l'1 che si somma nella sottrazione?
+ dal riporto in ingresso della posizione delle unità
- da un sommatore in più, messo dopo l'ALU
- dal riporto in uscita dell'ultima posizione
- dalla linea `Ainvert`
- dal multiplexer del risultato
= Quel riporto in ingresso è libero, perché la prima colonna non ha nessuno alla sua destra. La più insidiosa è «da un sommatore in più, messo dopo l'ALU»: funzionerebbe, ma costerebbe un secondo sommatore, mentre così non serve nessuna porta.

D: Quale uguaglianza permette all'ALU di calcolare la NOR con la porta AND?
+ $\overline{a \vee b} = \overline{a} \wedge \overline{b}$
- $\overline{a \vee b} = \overline{a} \vee \overline{b}$
- $\overline{a \wedge b} = \overline{a} \wedge \overline{b}$
- $a \vee b = \overline{a} \wedge \overline{b}$
- $\overline{a \vee b} = a \wedge b$
= È De Morgan: negando un OR si ottiene l'AND delle negazioni. La più insidiosa è $\overline{a \vee b} = \overline{a} \vee \overline{b}$: «distribuisce» la barra senza cambiare l'operazione.

D: Per il confronto «`a` minore di `b`», quale bit decide il risultato?
+ il bit più significativo di `a − b`
- il bit meno significativo di `a − b`
- il riporto in uscita di `a + b`
- il bit più significativo di `b`
- l'AND di tutti i bit di `a − b`
= `a − b` è negativo quando il suo bit di segno vale 1. La più insidiosa è «il bit meno significativo di `a − b`»: è lì che il risultato viene **scritto**, ma il valore arriva dal bit più significativo.

D: Su 4 bit in complemento a 2, quale di queste somme va in overflow?
+ 0101 + 0100
- 0110 + 0001
- 1011 + 0110
- 1111 + 0001
- 0011 + 1100
= $5 + 4 = 9$ non sta tra −8 e 7: il risultato 1001 è negativo. La più insidiosa è 1111 + 0001: il riporto finale vale 1, ma è $-1 + 1 = 0$, giusto; con addendi di segno diverso l'overflow non c'è mai.

D: Come riconosce l'overflow il circuito?
+ il riporto in ingresso e il riporto in uscita dell'ultima posizione sono diversi
- il riporto in uscita dell'ultima posizione vale 1
- il riporto in ingresso della prima posizione vale 1
- il risultato ha tutti i bit a 1
- i due ingressi sono uguali
= Uno XOR tra i due riporti dell'ultima colonna. La più insidiosa è «il riporto in uscita dell'ultima posizione vale 1»: è il criterio per i numeri senza segno, e con il segno sbaglia in tutti e due i versi.

D: Quante linee di controllo ha l'ALU completa della lezione?
N: 4
= `Ainvert`, `Bnegate` e le due linee di `Operation`.
```

## Esercizi

::: esercizio base Riscaldamento: l'opposto
Su 4 bit, scrivi l'opposto di 0110 con la regola «inverti e somma 1», e controlla il valore.
::: soluzione
Invertito: 1001. Più 1: 1010. In complemento a 2 vale $-8 + 2 = -6$: è l'opposto di 6.
:::

::: esercizio base Riscaldamento: le linee
Quali valori di `Ainvert`, `Bnegate` e `Operation` servono per l'OR? E per la NOR?
::: soluzione
OR: 0, 0, 01. NOR: 1, 1, 00.
:::

::: esercizio medio Una sottrazione con risultato negativo
Calcola $2 - 6$ su 4 bit come fa l'ALU, con la tabella dei riporti, e di' se c'è overflow.
::: soluzione
`a = 0010`, `b = 0110`, invertito 1001, primo riporto 1. Posizione 0: 0 + 1 + 1 = 0, riporto 1. Posizione 1: 1 + 0 + 1 = 0, riporto 1. Posizione 2: 0 + 0 + 1 = 1, riporto 0. Posizione 3: 0 + 1 + 0 = 1, riporto 0. Risultato 1100, cioè −4. Nell'ultima posizione i due riporti sono 0 e 0: niente overflow.
:::

::: esercizio medio Overflow sì o no
Su 4 bit in complemento a 2, per ognuna di queste somme di' se c'è overflow: $0100 + 0100$, $1100 + 1100$, $1000 + 1000$.
::: soluzione
$4 + 4 = 8$: overflow, il risultato 1000 è negativo. $-4 + (-4) = -8$: niente overflow, 1000 è proprio −8. $-8 + (-8) = -16$: overflow, il risultato 0000 non è negativo.
:::

::: esercizio esame Dalle linee al risultato
«Un'ALU a 4 bit riceve `a = 0100` e `b = 0110`. Scrivi `Result` per le linee (`Ainvert`, `Bnegate`, `Operation`) uguali a 0, 0, 10; a 0, 1, 10; a 0, 1, 11.»
::: soluzione
Somma: $0100 + 0110 = 1010$; come numeri con segno $4 + 6 = 10$ non ci sta, e infatti c'è overflow. Sottrazione: $0100 + 1001 + 1 = 1110$, cioè −2. Confronto: il bit di segno di 1110 è 1, quindi `Result` è 0001: 4 è minore di 6.
:::

::: esercizio difficile La NAND gratis
Con quali linee di controllo l'ALU della lezione calcola la NAND di `a` e `b`? Controlla su `a = 0101`, `b = 0011`.
::: soluzione
`Ainvert` 1, `Bnegate` 1, `Operation` 01: esce l'OR dei due ingressi negati, che per De Morgan è la negazione dell'AND. Gli invertiti sono 1010 e 1100, il loro OR è 1110. L'AND di 0101 e 0011 è 0001, e negato fa 1110.
:::

## Domande di ripasso

::: domanda Perché un sommatore basta per fare la sottrazione?
Perché in complemento a 2 sottrarre `b` è sommare il suo opposto, che si ottiene invertendo i bit di `b` e sommando 1; l'1 entra dal riporto in ingresso della prima posizione.
:::

::: domanda Che cosa comanda la linea Bnegate?
Due cose insieme: l'inversione dei bit di `b` e il riporto in ingresso della posizione delle unità, messo a 1.
:::

::: domanda Come si calcola la NOR nell'ALU?
Invertendo tutti e due gli ingressi e usando la porta AND, per la legge di De Morgan.
:::

::: domanda Come si decide se a è minore di b?
Si calcola `a − b` e si guarda il bit più significativo del risultato: se vale 1 la differenza è negativa, quindi `a` è minore di `b`.
:::

::: domanda Come si riconosce l'overflow in una somma con segno?
Gli addendi hanno lo stesso segno e il risultato ha il segno opposto; nel circuito, il riporto in ingresso e quello in uscita dell'ultima posizione sono diversi.
:::

## Glossario

```glossario
Complemento a 2 | Il modo di scrivere gli interi con segno in cui l'opposto si ottiene invertendo i bit e sommando 1.
Binvert | Linea di controllo che fa entrare nel circuito l'ingresso b negato.
Bnegate | Linea unica che comanda insieme Binvert e il riporto in ingresso della prima posizione.
Ainvert | Linea di controllo che fa entrare l'ingresso a negato.
Set on less than | Operazione che dà 1 se il primo numero è minore del secondo, 0 altrimenti.
Bit di segno | Il bit più significativo di un numero in complemento a 2: vale 1 per i negativi.
Overflow | Il risultato di un'operazione con segno non è rappresentabile con i bit a disposizione.
Linee di controllo | Gli ingressi che non portano dati ma decidono quale operazione fa il circuito.
```

## Checklist

```checklist
- So calcolare una sottrazione come somma: inverto, sommo, aggiungo 1.
- So che cosa comandano Binvert, Bnegate e Ainvert.
- So perché la NOR si ottiene dalla porta AND.
- So spiegare come si fa il confronto con una sottrazione.
- So riconoscere l'overflow dai segni e dai due riporti dell'ultima posizione.
- So distinguere il riporto finale dall'overflow.
- So la tabella delle linee di controllo per le sei operazioni.
```

## Fonti

- Diario delle lezioni del canale B (Berardi), lezione 29 del docente, 04/12/2026: «Lezione su Unità Logico Aritmetica del vecchio corso di Architettura usando i lucidi di uno studente del prof. Gaeta su ALU: seconda parte».
- «Logica digitale», lucidi del vecchio corso di Architetture, sul Moodle del canale A: ALU a 1 bit con sottrazione e NOR, ALU per `slt`, overflow, controllo delle operazioni. I lucidi usati dal docente del canale B non li ho.
- Il modello dell'ALU a 4 bit con cui ho controllato tutte le operazioni è un mio programma.
