---
corso: FDA
lezione: S10
tipo: riassunto
titolo: "Settimana 10: forme normali, NAND e NOR, sommatori e ALU"
data: 2026-12-04
docenti: Stefano Berardi
sopratitolo: Riassunto settimanale · Fondamenti dell'Informatica · Canale B · 30/11 – 04/12/2026
descrizione: >-
  Riassunto della settimana 10 di Fondamenti dell'Informatica (canale B): mintermini e forma normale disgiuntiva,
  maxtermini, insiemi completi di porte, NAND e NOR, semisommatore e sommatore completo, catena dei riporti,
  multiplexer, unità logico-aritmetica con sottrazione, NOR, confronto e overflow.
lede: >-
  Le tre lezioni della settimana in poche pagine: come si passa da una tabella di verità a una formula, perché basta
  un solo tipo di porta, e come con le porte si costruisce il circuito che fa somme, sottrazioni e confronti.
materiale: libro
simboli_logici: si
scheda:
  Lezioni: "[26](26_forme_normali_porte_complete.html) lun 30/11, §11.4–11.5 · [27](27_sommatori_alu.html) gio 03/12, §11.5 e ALU · [28](28_alu_sottrazione_confronto.html) ven 04/12, ALU"
  Tempo di ripasso: 40 minuti
fonte: >-
  Gli appunti delle lezioni 26, 27 e 28 di Fondamenti dell'Informatica; simulazione d'esame 2 del 2023/24, domande
  3 e 8, dalla copia svolta a mano di uno studente
appunti_html: appunti/FDA/riassunto_settimana_10.html
genera_html: true
---

## In breve

- Un **mintermine** è un AND di tutte le variabili, con o senza barra: vale 1 in una riga sola della tabella. L'OR dei mintermini delle righe a 1 è la **forma normale disgiuntiva**.
- Un **maxtermine** è un OR di tutte le variabili e vale 0 in una riga sola. L'AND dei maxtermini delle righe a 0 è la **forma normale congiuntiva**.
- AND, OR e NOT insieme bastano per ogni circuito: sono un insieme **funzionalmente completo**. AND e OR da sole no. La **NAND** da sola sì, e anche la **NOR**.
- Il **semisommatore** somma due bit: somma con XOR, riporto con AND. Il **sommatore completo** somma anche il riporto in ingresso.
- Per sommare numeri di più bit si mettono in fila i sommatori completi: è la **catena dei riporti**.
- L'**ALU** calcola insieme AND, OR e somma, e un multiplexer sceglie il risultato.
- Invertendo un ingresso e mettendo a 1 il primo riporto, la stessa ALU fa la **sottrazione**; con la sottrazione fa il **confronto**; con due ingressi invertiti fa la **NOR**.
- L'**overflow** si riconosce dai due riporti dell'ultima posizione: se sono diversi, il risultato con segno è sbagliato.

> [!NOTA] Le lezioni della settimana
> Lunedì 30/11 la lezione 26, giovedì 03/12 la 27, venerdì 04/12 la 28: per il docente sono la 27, la 28 e la 29. Per l'unità logico-aritmetica ho usato i lucidi del vecchio corso di Architetture che sono sul Moodle del canale A, non quelli usati in aula.

## 26 · Forme normali e porte complete (lun 30/11)

**Dalla tabella alla formula.** Presa una tabella di verità, per ogni riga in cui l'uscita vale 1 si scrive un AND di tutte le variabili: senza barra quelle che nella riga valgono 1, con la barra quelle che valgono 0. Poi si uniscono con OR.

| Riga $x\,y\,z$ | Mintermine (vale 1 solo lì) | Maxtermine (vale 0 solo lì) |
|---|---|---|
| 101 | $x \wedge \overline{y} \wedge z$ | $\overline{x} \vee y \vee \overline{z}$ |
| 110 | $x \wedge y \wedge \overline{z}$ | $\overline{x} \vee \overline{y} \vee z$ |
| 000 | $\overline{x} \wedge \overline{y} \wedge \overline{z}$ | $x \vee y \vee z$ |

Nei maxtermini le barre vanno al contrario: sulle variabili che nella riga valgono 1. La forma normale congiuntiva conviene quando gli zeri sono pochi.

**Insiemi completi.** Un insieme di porte è funzionalmente completo se con quelle sole porte si costruisce un circuito per ogni funzione booleana.

| Porte | Completo? | Perché |
|---|---|---|
| AND, OR, NOT | sì | forma normale disgiuntiva |
| AND, NOT oppure OR, NOT | sì | l'altra porta si ricava con De Morgan |
| AND, OR | no | con tutti gli ingressi a 0 l'uscita è 0: niente NOT |
| NAND da sola, NOR da sola | sì | con una sola si costruiscono NOT, AND e OR |

**Con la NAND**, che dà 0 solo con due 1:

| Si vuole | Con sole NAND | Porte |
|---|---|---|
| $\overline{x}$ | $x \uparrow x$ | 1 |
| $x \wedge y$ | $(x \uparrow y) \uparrow (x \uparrow y)$ | 2 |
| $x \vee y$ | $(x \uparrow x) \uparrow (y \uparrow y)$ | 3 |

Con la NOR, che dà 1 solo con due 0, AND e OR si scambiano: l'OR costa 2 porte e l'AND 3. Una NAND si fa con 4 NOR e una NOR con 4 NAND.

::: prova Una funzione di due variabili vale 0 solo nella riga $x = 0$, $y = 1$. Scrivi la sua forma normale congiuntiva.
Un solo maxtermine, con la barra sulla variabile che nella riga vale 1: $x \vee \overline{y}$.
:::

> [!RICORDA]
> - Mintermine: AND, 1 in una riga. Maxtermine: OR, 0 in una riga.
> - Righe a 1 unite da OR; righe a 0 unite da AND.
> - NAND da sola e NOR da sola sono complete; AND e OR insieme no.

## 27 · Sommatori e ALU a 1 bit (gio 03/12)

**Semisommatore.** Somma due bit e dà due uscite: il bit di somma, che è lo XOR, e il riporto, che è l'AND. Lette insieme sono la somma scritta con due cifre binarie.

```grafico
titolo: Il semisommatore. I due ingressi x e y vanno tutti e due sia nella porta XOR, che dà il bit di somma s, sia nella porta AND, che dà il riporto c
x: 0 10
y: 0.2 4.6
assi: no
griglia: no
testo: 0.8 3.5 | grigio | "x"
testo: 0.8 1.3 | grigio | "y"
segmento: 1.1 3.5 4.0 3.5 | grigio
segmento: 1.1 1.3 4.0 1.3 | grigio
segmento: 2.2 3.5 2.2 1.7 | grigio
segmento: 2.2 1.7 4.0 1.7 | grigio
segmento: 3.0 1.3 3.0 3.1 | grigio
segmento: 3.0 3.1 4.0 3.1 | grigio
poligono: 4.0 2.8 5.8 2.8 5.8 3.8 4.0 3.8 | blu | pieno
testo: 4.9 3.3 | blu | "XOR"
poligono: 4.0 1.0 5.8 1.0 5.8 2.0 4.0 2.0 | ambra | pieno
testo: 4.9 1.5 | ambra | "AND"
freccia: 5.8 3.3 7.4 3.3 | blu
testo: 8.5 3.3 | blu | "s, somma"
freccia: 5.8 1.5 7.4 1.5 | ambra
testo: 8.6 1.5 | ambra | "c, riporto"
```

**Sommatore completo.** Ha un terzo ingresso, il riporto che arriva dalla colonna a destra. Il bit di somma vale 1 quando gli ingressi a 1 sono in numero dispari; il riporto in uscita vale 1 quando almeno due ingressi valgono 1. Si costruisce con due semisommatori e una OR.

**Numeri di più bit.** Un sommatore completo per colonna; il riporto in uscita di ognuno entra nel successivo, e quello della prima colonna è 0. Per $0110 + 0111$ i riporti tra le colonne, da destra, sono 0, 1, 1, e il risultato è 1101.

**Multiplexer.** Un selettore: più ingressi, un'uscita, e delle linee di controllo che dicono quale ingresso passa. Con $n$ linee di controllo si sceglie tra $2^n$ ingressi.

**ALU a 1 bit.** Calcola insieme AND, OR e somma dei due ingressi; un multiplexer fa uscire quello richiesto dalle linee `Operation`: 00 per AND, 01 per OR, 10 per la somma. Per numeri di $n$ bit si mettono in fila $n$ ALU a 1 bit, con le stesse linee `Operation` e la catena dei riporti.

::: prova Un sommatore completo riceve 1, 1 e riporto in ingresso 0. Quanto valgono somma e riporto in uscita? E con riporto in ingresso 1?
Con 0: il totale è 2, cioè 10 in binario: somma 0, riporto 1. Con 1: il totale è 3, cioè 11: somma 1, riporto 1.
:::

> [!RICORDA]
> - Semisommatore: somma XOR, riporto AND.
> - Sommatore completo: somma «numero dispari di 1», riporto «almeno due 1».
> - ALU: tutte le operazioni insieme, il multiplexer sceglie. 00 AND, 01 OR, 10 somma.

## 28 · ALU: sottrazione e confronto (ven 04/12)

**Sottrazione.** In complemento a 2 l'opposto di un numero si ottiene invertendo i bit e sommando 1. Quindi `a − b` è `a` più `b` invertito più 1. L'ALU inverte `b` con la linea `Binvert`, e l'1 entra dal riporto in ingresso della prima posizione. Le due cose vanno sempre insieme: una linea sola, `Bnegate`.

Per $5 - 3$ su 4 bit: $0101 + 1100 + 1 = 0010$, con un riporto finale che si butta.

**NOR.** Per De Morgan è l'AND dei due ingressi negati. Serve una linea in più, `Ainvert`, per invertire anche `a`.

**Confronto.** `a` è minore di `b` quando `a − b` è negativo, cioè quando il bit più significativo della differenza vale 1. Quel bit, l'uscita `Set` dell'ultima posizione, viene portato all'ingresso `Less` della posizione 0; nelle altre posizioni `Less` vale 0. Si sceglie con `Operation` uguale a 11.

**Overflow.** Il risultato di una somma con segno non sta nei bit a disposizione. Due modi di vederlo: gli addendi hanno lo stesso segno e il risultato ha il segno opposto; oppure, nell'ultima posizione, il riporto in ingresso e quello in uscita sono diversi. Il riporto finale da solo non basta.

| `Ainvert` | `Bnegate` | `Operation` | Che cosa calcola |
|---|---|---|---|
| 0 | 0 | 00 | `a` AND `b` |
| 0 | 0 | 01 | `a` OR `b` |
| 0 | 0 | 10 | `a + b` |
| 0 | 1 | 10 | `a − b` |
| 0 | 1 | 11 | 1 se `a < b`, altrimenti 0 |
| 1 | 1 | 00 | `a` NOR `b` |

::: prova Su 4 bit in complemento a 2, la somma $0110 + 0011$ va in overflow? E $1110 + 0011$?
La prima sì: $6 + 3 = 9$ non sta tra −8 e 7, e infatti il risultato 1001 è negativo. La seconda no: sono $-2$ e $3$, di segno diverso, e con segni diversi l'overflow non c'è mai; il risultato è 0001.
:::

> [!RICORDA]
> - Sottrazione: inverti `b`, somma, aggiungi 1 dal primo riporto.
> - NOR: AND dei due ingressi negati.
> - Minore: il bit di segno di `a − b`.
> - Overflow: i due riporti dell'ultima posizione sono diversi.

## Verso l'esame

- **Dalla tabella alla formula** è un quiz vero delle simulazioni (simulazione 1 del 2023/24, domanda 5): si risolve con i mintermini, o scartando le formule che sbagliano una riga.
- **Un circuito con due NAND che si richiamano** è nella simulazione 2, domanda 3: per rispondere basta la tabella della NAND, applicata più volte finché i valori non cambiano più.
- **Il complemento a 2** è nella simulazione 2, domanda 8. Sottrazione e overflow nell'ALU sono lo stesso conto, fatto da un circuito.
- Su sommatori e ALU nelle simulazioni che ho non ci sono domande: quest'anno il docente ci ha dedicato due lezioni, quindi conviene saper seguire una somma colonna per colonna e leggere le linee di controllo.

## Domande di ripasso

::: domanda Come si scrive la forma normale disgiuntiva di una funzione?
Un mintermine per ogni riga in cui la funzione vale 1, uniti da OR. In un mintermine la barra va sulle variabili che nella riga valgono 0.
:::

::: domanda Perché AND e OR non sono un insieme completo?
Perché un circuito fatto solo di AND e di OR, con tutti gli ingressi a 0, dà 0: non può fare la NOT.
:::

::: domanda Che cosa calcolano le due uscite di un sommatore completo?
Il bit di somma vale 1 quando gli ingressi a 1 sono in numero dispari; il riporto in uscita vale 1 quando almeno due ingressi valgono 1.
:::

::: domanda Come fa l'ALU a sottrarre con un sommatore?
Inverte i bit del secondo operando e mette a 1 il riporto in ingresso della prima posizione: è la somma con l'opposto in complemento a 2.
:::

::: domanda Come si riconosce l'overflow nel circuito?
Nella posizione più significativa il riporto in ingresso e quello in uscita sono diversi.
:::

## Quiz d'esame

Le domande con la data sono vere: vengono dalla simulazione d'esame 2 del 2023/24, dove ogni voce ha un menù di risposte; qui sono riscritte come scelta tra cinque. Su porte complete, sommatori e ALU le simulazioni che ho non hanno domande: quelle sono sul modello delle lezioni. Tutte le risposte sono ricontrollate con un programma.

```quiz
D: Simulazione 2 del 2023/24, domanda 3. Due NAND si richiamano: quella in alto riceve l'ingresso in alto e l'uscita dell'altra; quella in basso riceve l'ingresso in basso e l'uscita della prima, che è $y$. Con l'ingresso in alto a 1 e quello in basso a 0, su che valore si stabilizza $y$?
+ 0
- 1
- dipende dal valore di prima
- non si stabilizza mai
- vale 1 per un istante e poi 0, all'infinito
= La NAND in basso riceve uno 0, quindi dà 1 qualunque sia $y$. La NAND in alto riceve allora due 1 e dà 0. La più insidiosa è «dipende dal valore di prima»: succede solo quando tutti e due gli ingressi valgono 1.

D: Simulazione 2 del 2023/24, domanda 8. Quanto vale 10000001 in complemento a 2 su 8 bit?
+ $-127$
- $-1$
- $129$
- $-128$
- $127$
= Il bit di sinistra vale $-128$, e $-128 + 1 = -127$. La più insidiosa è $-1$: legge il primo bit come un segno meno davanti a 0000001, che non è il complemento a 2.

D: Simulazione 2 del 2023/24, domanda 8. Quanto vale 11111111 in complemento a 2 su 8 bit?
+ $-1$
- $255$
- $-127$
- $-128$
- $-255$
= $-128 + 127 = -1$. Controllo con la regola dell'ALU: invertendo i bit viene 00000000, e sommando 1 viene 1, l'opposto. La più insidiosa è 255: è la lettura senza segno.

D: Sul modello della simulazione 1, domanda 5. Una tabella ha $y = 1$ solo nelle righe $x_1 x_2 x_3$ = 010, 011, 101 e 110. Quale di questi è uno dei maxtermini della sua forma normale congiuntiva?
+ $\overline{x_1} \vee \overline{x_2} \vee \overline{x_3}$
- $\overline{x_1} \vee x_2 \vee \overline{x_3}$
- $x_1 \wedge x_2 \wedge x_3$
- $x_1 \vee \overline{x_2} \vee x_3$
- $\overline{x_1} \wedge \overline{x_2} \wedge \overline{x_3}$
= Le righe a 0 sono 000, 001, 100 e 111; il maxtermine della riga 111 ha la barra su tutte e tre le variabili. La più insidiosa è $x_1 \vee \overline{x_2} \vee x_3$: è il maxtermine della riga 010, dove la funzione vale 1.

D: Quale espressione con sole NAND è uguale a $x \wedge y$?
+ $(x \uparrow y) \uparrow (x \uparrow y)$
- $(x \uparrow x) \uparrow (y \uparrow y)$
- $x \uparrow y$
- $(x \uparrow y) \uparrow x$
- $(x \uparrow x) \uparrow y$
= La NAND negata, e la negazione si fa mandando lo stesso segnale sui due ingressi di un'altra NAND. La più insidiosa è $(x \uparrow x) \uparrow (y \uparrow y)$: è la NAND delle due negazioni, cioè l'OR.

D: Sommando 1011 e 0110 con quattro sommatori completi in fila, che cosa esce sui quattro bit del risultato?
+ 0001
- 1101
- 1111
- 0010
- 10001
= Colonna per colonna da destra: 1, poi 0 con riporto 1, poi 0 con riporto 1, poi 0 con riporto 1. La più insidiosa è 10001: è la somma vera, 17, ma ha cinque bit; il quinto è il riporto in uscita, che nei quattro bit non c'è.

D: Un'ALU a 4 bit riceve `a = 0100` e `b = 0110`, con `Ainvert` a 0, `Bnegate` a 1 e `Operation` a 11. Che cosa esce da `Result`?
+ 0001
- 1110
- 0000
- 1010
- 0100
= Calcola `a − b`, che è 1110, e ne porta il bit di segno nelle unità: 4 è minore di 6. La più insidiosa è 1110: è la differenza, che uscirebbe con `Operation` a 10.

D: Su 4 bit in complemento a 2, quale di queste somme va in overflow?
+ 1000 + 1111
- 1011 + 0110
- 1111 + 0001
- 0110 + 0001
- 0011 + 1100
= $-8 + (-1) = -9$ non sta tra −8 e 7: il risultato 0111 è positivo. La più insidiosa è 1011 + 0110: il riporto finale vale 1, ma sono $-5$ e $6$, di segno diverso, e il risultato 0001 è giusto.

D: Con quali linee di controllo (`Ainvert`, `Bnegate`, `Operation`) l'ALU della lezione 28 calcola la NOR?
+ 1, 1, 00
- 0, 0, 11
- 1, 1, 01
- 0, 1, 00
- 1, 0, 01
= La NOR è l'AND dei due ingressi negati: tutti e due invertiti, e si sceglie l'AND. La più insidiosa è «1, 1, 01»: con gli ingressi negati e l'OR viene la NAND.
```

## Fonti

- Le lezioni complete: [26 · Mintermini, maxtermini e insiemi completi di porte](26_forme_normali_porte_complete.html), [27 · Semisommatore, sommatore completo e ALU a 1 bit](27_sommatori_alu.html), [28 · ALU: sottrazione, NOR, confronto e overflow](28_alu_sottrazione_confronto.html), con i disegni dei circuiti, gli esempi e gli esercizi.
- Simulazione d'esame 2 del 2023/24, domande 3 e 8, dalla copia svolta a mano di uno studente.
- I conti sono ricontrollati con un programma, su un modello dell'ALU a 4 bit.
