---
corso: FDA
lezione: S11
tipo: riassunto
titolo: "Settimana 11: macchine a stati finiti, automi e grammatiche"
data: 2026-12-11
docenti: Stefano Berardi
derivazioni: si
sopratitolo: Riassunto settimanale · Fondamenti dell'Informatica · Canale B · 07/12 – 11/12/2026
descrizione: >-
  Riassunto della settimana 11 di Fondamenti dell'Informatica: circuiti sequenziali, macchine a stati finiti e
  diagrammi di transizione, flip-flop SR, automi a stati finiti e stringhe accettate, linguaggi, grammatiche,
  derivazioni e i tre tipi di grammatiche, con le domande delle simulazioni d'esame.
lede: >-
  Due lezioni sull'ultimo capitolo del programma. Una macchina a stati finiti legge simboli e ne emette altri,
  ricordando solo lo stato in cui si trova; un automa è una macchina che alla fine dice sì o no; una grammatica
  genera stringhe riscrivendo simboli. Nelle simulazioni d'esame ci sono due domande su questi argomenti.
materiale: libro
scheda:
  Lezioni: "[29](29_circuiti_sequenziali_macchine_stati_finiti.html) gio 10/12 · [30](30_automi_linguaggi_grammatiche.html) ven 11/12"
  Libro: Johnsonbaugh, Brookshear, Brylow, parte 2, §12.1–12.3
  Tempo di ripasso: 40 minuti
fonte: >-
  Gli appunti delle lezioni 29 e 30 di Fondamenti dell'Informatica, scritti sul diario del docente e sulle risposte
  ufficiali alle domande di ripasso del libro; simulazioni d'esame 1 e 2 del 2023/24
appunti_html: appunti/FDA/riassunto_settimana_11.html
genera_html: true
---

## In breve

- Un circuito **sequenziale** ha un'uscita che dipende anche dalla storia passata. Quello che ricorda della storia è lo **stato**.
- Una **macchina a stati finiti** ha simboli di ingresso, simboli di uscita, stati, uno stato iniziale e due regole: da ogni stato, con ogni simbolo, in che stato si va e che cosa si emette.
- Si disegna con il **diagramma di transizione**: un cerchio per stato, una freccia `ingresso/uscita` per ogni coppia stato-simbolo. Per eseguirla si segue una freccia per simbolo.
- Un **automa a stati finiti** non emette simboli: ha degli stati **accettanti**, e accetta una stringa se, dopo averla letta tutta, si trova in uno di quelli.
- Una **grammatica** genera stringhe a partire da un simbolo iniziale, riscrivendo i simboli non terminali con le **produzioni**. Il suo linguaggio è l'insieme delle stringhe di soli terminali che si possono derivare.
- Le grammatiche sono di tre tipi, dal più libero al più vincolato: dipendenti dal contesto, libere dal contesto, **regolari**.

> [!NOTA] Le lezioni della settimana
> Nel canale B: giovedì 10/12 la lezione 29 e venerdì 11/12 la lezione 30. Le ho scritte prima delle lezioni, sul diario che il docente ha pubblicato in anticipo: se in aula è andata diversamente, le aggiorno. Il libro Pearson non ce l'ho: le definizioni vengono dalle risposte ufficiali alle domande di ripasso.

## 29 · Macchine a stati finiti (gio 10/12)

I circuiti delle settimane scorse erano combinatori: l'uscita dipende solo dagli ingressi di quel momento. Un circuito **sequenziale** ha in più una memoria, e la sua uscita dipende anche da quello che è successo prima.

**Il ritardo unitario** restituisce al tempo $t$ il bit ricevuto al tempo $t - 1$. Con un sommatore completo e un ritardo che conserva il riporto si costruisce il **sommatore seriale**, che somma due numeri una coppia di bit alla volta, partendo da destra: gli basta ricordare se c'è un riporto oppure no. Due stati.

**La macchina a stati finiti** è il modello di questi circuiti. Come esempio, la macchina M della simulazione d'esame 1, con stato iniziale `B`:

| Stato | con `a` | con `b` | con `c` |
|---|---|---|---|
| `A` | va in `B`, emette 1 | resta in `A`, emette 0 | va in `C`, emette 2 |
| `B` | va in `A`, emette 2 | va in `D`, emette 0 | va in `D`, emette 0 |
| `C` | va in `A`, emette 0 | resta in `C`, emette 1 | va in `D`, emette 2 |
| `D` | resta in `D`, emette 2 | va in `C`, emette 2 | va in `A`, emette 0 |

Ogni casella è una freccia del diagramma di transizione: con 4 stati e 3 simboli le frecce sono 12.

**Eseguirla.** Con l'ingresso `aabbcca` si parte da `B` e si segue una freccia per simbolo:

| Stato | `B` | `A` | `B` | `D` | `C` | `D` | `A` |
|---|---|---|---|---|---|---|---|
| Ingresso | `a` | `a` | `b` | `b` | `c` | `c` | `a` |
| Uscita | 2 | 1 | 0 | 2 | 2 | 0 | 1 |

L'uscita è `2102201`: lunga quanto l'ingresso.

**«Può generare questo output?»** Qui l'ingresso non è dato: si cerca un percorso dallo stato iniziale le cui frecce emettono, in ordine, i simboli voluti. Se a un certo punto nessuna freccia emette il simbolo che serve, la risposta è no.

**Il flip-flop SR** della [lezione 01](01_bit_porte_esadecimale.html) è una macchina con due stati, il bit ricordato. Gli ingressi sono coppie: `10` lo mette a 1, `01` lo mette a 0, `00` lo lascia com'è.

::: prova Nella macchina M, qual è l'uscita con l'ingresso `cab`? In che stato finisce?
Da `B` con `c`: emette 0 e va in `D`. Da `D` con `a`: emette 2 e resta in `D`. Da `D` con `b`: emette 2 e va in `C`. Uscita `022`, stato finale `C`.
:::

> [!RICORDA]
> - Sequenziale: l'uscita dipende anche dallo stato, cioè dalla storia.
> - Una freccia per ogni coppia stato-simbolo, con l'etichetta `ingresso/uscita`.
> - L'uscita è lunga quanto l'ingresso. Si parte sempre dallo stato iniziale.

## 30 · Automi, linguaggi e grammatiche (ven 11/12)

Un automa a stati finiti è una macchina a stati finiti a cui interessa una cosa sola: dire sì o no a una stringa.

**Automa.** Non ha simboli di uscita sulle frecce. Alcuni stati sono **accettanti**, disegnati con un doppio cerchio. Una stringa è **accettata** se, letta tutta dallo stato iniziale, porta in uno stato accettante. Conta solo lo stato **finale**: passare da uno stato accettante a metà strada non basta.

L'automa della simulazione d'esame 2 ha stato iniziale $q_0$ e un solo stato accettante, $q_4$:

| Stato | con 0 | con 1 |
|---|---|---|
| $q_0$ | $q_1$ | nessuna freccia |
| $q_1$ | $q_2$ | nessuna freccia |
| $q_2$ | $q_2$ | $q_3$ |
| $q_3$ | $q_2$ | $q_4$ |
| $q_4$ | $q_2$ | $q_4$ |

Con `001011` il percorso è $q_0, q_1, q_2, q_3, q_2, q_3, q_4$: accettata. Con `001101` passa da $q_4$ al quarto simbolo, ma finisce in $q_3$: rifiutata. Dove manca la freccia la lettura si blocca e la stringa è rifiutata. Le stringhe accettate sono quelle che cominciano con `00` e finiscono con `11`.

**Linguaggio.** Un linguaggio su un alfabeto è un insieme di stringhe. Quello delle stringhe accettate da un automa è il linguaggio **riconosciuto** dall'automa. Due automi sono **equivalenti** se riconoscono lo stesso linguaggio.

**Grammatica.** Un altro modo di descrivere un linguaggio: invece di controllare le stringhe, le si genera. Servono simboli **non terminali** (da riscrivere), simboli **terminali** (quelli delle stringhe finali), un simbolo iniziale e le **produzioni**, cioè le regole di riscrittura. Una **derivazione** è una catena di riscritture. Con la grammatica $S \to \lambda \mid aSb \mid SS$, dove $\lambda$ è la stringa vuota:

$$S \Rightarrow aSb \Rightarrow aaSbb \Rightarrow aabb$$

Ogni produzione che aggiunge una `a` aggiunge anche una `b` più a destra: le stringhe generate hanno tante `a` quante `b`, cominciano con `a` e finiscono con `b`.

**I tre tipi**, guardando la forma delle produzioni:

| Tipo | Forma delle produzioni | Esempio |
|---|---|---|
| dipendente dal contesto | un non terminale si riscrive, ma solo se ha accanto certi simboli | $aAb \to acb$ |
| libera dal contesto | a sinistra c'è un solo non terminale | $S \to aSb$ |
| **regolare** | a destra un terminale, seguito al più da un non terminale; oppure la stringa vuota | $A \to bA$, $A \to a$ |

Ogni grammatica regolare è anche libera dal contesto, e ogni libera dal contesto è anche dipendente dal contesto.

::: prova La grammatica con le produzioni $S \to aS$ e $S \to b$ di che tipo è? Che stringhe genera?
È regolare: a destra c'è un terminale, seguito al più da un non terminale. Genera `b`, `ab`, `aab`…: un numero qualsiasi di `a` seguito da una `b`.
:::

> [!RICORDA]
> - Automa: accetta se lo stato **finale** è accettante.
> - Grammatica: produzioni, derivazioni, linguaggio generato.
> - Regolare: un terminale, poi al più un non terminale.

## Verso l'esame

- Nelle due simulazioni del 2023/24 c'è **una domanda sulla macchina o sull'automa** e **una sulla grammatica**, ognuna con più voci sì/no.
- **Macchina**: scrivi la tabella dal disegno prima di rispondere, e controlla qual è lo stato iniziale. Partire dallo stato sbagliato è l'errore più comune.
- **«Può generare l'output…»**: l'ingresso non c'è, va cercato. Per il no basta uno stato da cui il simbolo voluto non esce mai.
- **Grammatica**: prima di provare le derivazioni, cerca di dire a parole che forma hanno le stringhe generate. Poi le voci si decidono in pochi secondi.
- **«È un automa?»**: una macchina con tre simboli di uscita non lo è.

## Domande di ripasso

::: domanda Che differenza c'è tra un circuito combinatorio e uno sequenziale?
Nel combinatorio l'uscita dipende solo dagli ingressi del momento; nel sequenziale anche dallo stato, cioè da quello che è successo prima.
:::

::: domanda Di che cosa è fatta una macchina a stati finiti?
Simboli di ingresso, simboli di uscita, stati, uno stato iniziale, e per ogni coppia stato-simbolo lo stato successivo e il simbolo emesso.
:::

::: domanda Quando un automa accetta una stringa?
Quando, letta tutta la stringa partendo dallo stato iniziale, si trova in uno stato accettante.
:::

::: domanda Che cos'è il linguaggio generato da una grammatica?
L'insieme delle stringhe fatte di soli terminali che si derivano dal simbolo iniziale.
:::

::: domanda Come si riconosce una grammatica regolare?
Ogni produzione ha a sinistra un solo non terminale, e a destra un terminale seguito al più da un non terminale, oppure la stringa vuota.
:::

## Quiz d'esame

Le prime tre domande usano voci e stringhe vere delle simulazioni d'esame del 2023/24, diverse da quelle già usate nei quiz delle lezioni dove era possibile. Le altre quattro sono sul modello, con le stesse macchine: nelle simulazioni su questi argomenti non ci sono altre domande. Le risposte sono ricontrollate con un programma.

```quiz
D: Simulazione d'esame 1 del 2023/24. La macchina M della tabella qui sopra (stato iniziale `B`) può generare l'output `0001`?
+ Sì, con l'ingresso `bcba`
- Sì, con l'ingresso `bbba`
- No, perché da `B` non esce mai uno 0
- No, perché dopo tre 0 non può uscire un 1
- Sì, ma solo partendo dallo stato `A`
= Da `B` con `b` si emette 0 e si va in `D`; da `D` con `c` si emette 0 e si va in `A`; da `A` con `b` si emette 0 e si resta in `A`; da `A` con `a` si emette 1. La più insidiosa è l'ingresso `bbba`: comincia bene, ma da `D` con `b` si emette 2. Da `B` escono due frecce con lo 0. Lo stato iniziale è `B` e non si sceglie.

D: Simulazione d'esame 1 del 2023/24. Quale di queste stringhe, tutte dell'elenco della simulazione, è generata dalla grammatica $S \to \lambda \mid a \mid d \mid n \mid r \mid aSa \mid nSn \mid rSr$?
+ `naran`
- `narra`
- `rara`
- `nanna`
- `arna`
= Le produzioni lunghe mettono la stessa lettera ai due lati: le stringhe generate si leggono uguali nei due versi. `naran` lo fa, con la derivazione $S \Rightarrow nSn \Rightarrow naSan \Rightarrow naran$. La più insidiosa è `nanna`: è fatta delle lettere giuste e sembra simmetrica, ma al contrario si legge `annan`. Le altre tre non sono palindrome.

D: Simulazione d'esame 2 del 2023/24. Quale di queste stringhe è generata dalla grammatica $S \to \lambda \mid aSb \mid SS$? Le prime quattro sono dell'elenco della simulazione.
+ `abab`
- `baba`
- `abba`
- `aaaa`
- `aab`
= $S \Rightarrow SS \Rightarrow aSbS \Rightarrow abS \Rightarrow abaSb \Rightarrow abab$. Le stringhe generate hanno tante `a` quante `b`, e ogni `b` ha una `a` che la precede. La più insidiosa è `abba`: ha due `a` e due `b`, ma finisce con `a`, e l'ultima `b` che si chiude deve stare in fondo. `baba` comincia con `b`. `aaaa` e `aab` non hanno lo stesso numero di `a` e di `b`.

D: Sul modello della simulazione 1. Nella macchina M, qual è l'uscita con l'ingresso `cab`?
+ `022`
- `020`
- `200`
- `0222`
- `002`
= Da `B` con `c`: 0, e si va in `D`. Da `D` con `a`: 2, e si resta in `D`. Da `D` con `b`: 2, e si va in `C`. La più insidiosa è `200`, che si ottiene partendo da `A` invece che dallo stato iniziale `B`. `0222` ha quattro simboli: l'uscita è sempre lunga quanto l'ingresso.

D: Sul modello della simulazione 2. Quale di queste stringhe è accettata dall'automa della tabella qui sopra?
+ `0011`
- `00110`
- `0111`
- `1100`
- `00101`
= `0011` porta in $q_1$, $q_2$, $q_3$, $q_4$, che è accettante. La più insidiosa è `00110`: passa da $q_4$, ma l'ultimo 0 la porta in $q_2$. `0111` si blocca al secondo simbolo, perché da $q_1$ non c'è la freccia con 1. `1100` si blocca subito. `00101` finisce in $q_3$.

D: Sul modello delle simulazioni. Di che tipo è la grammatica con le produzioni $\sigma \to b\sigma$, $\sigma \to aA$, $\sigma \to b$, $A \to a\sigma$, $A \to bA$, $A \to a$?
+ Regolare
- Libera dal contesto ma non regolare
- Dipendente dal contesto ma non libera dal contesto
- Non è una grammatica, perché ha due non terminali
- Regolare, ma non libera dal contesto
= In ogni produzione a sinistra c'è un solo non terminale e a destra un terminale, seguito al più da un non terminale: è regolare. La più insidiosa è «libera dal contesto ma non regolare»: libera dal contesto lo è, ma è anche regolare. Una grammatica regolare è sempre anche libera dal contesto.

D: Sul modello della simulazione 1. Una macchina a stati finiti ha i simboli di uscita 0, 1 e 2. È un automa a stati finiti?
+ No: un automa dice solo sì o no, in base allo stato in cui arriva
- Sì, se ha un solo stato iniziale
- Sì, perché ogni macchina a stati finiti è un automa
- No, perché un automa non ha stati
- Sì, se il numero degli stati è finito
= Un automa è una macchina di tipo particolare: l'unica informazione che dà è se lo stato di arrivo è accettante. La più insidiosa è «ogni macchina a stati finiti è un automa»: vale il contrario, ogni automa è una macchina a stati finiti. Avere uno stato iniziale e un numero finito di stati vale per tutte le macchine.
```

## Fonti

- Gli appunti delle lezioni [29](29_circuiti_sequenziali_macchine_stati_finiti.html) e [30](30_automi_linguaggi_grammatiche.html), scritti sul diario del docente e sulle risposte ufficiali alle domande di ripasso dei §12.1–12.3 del libro (Johnsonbaugh, Brookshear, Brylow).
- Simulazioni d'esame 1 e 2 del 2023/24, da copie svolte a mano: la macchina M e la grammatica delle palindrome sono della simulazione 1, l'automa e la grammatica $S \to \lambda \mid aSb \mid SS$ della simulazione 2. Le simulazioni 2026/27 non le ho.
- Le risposte sono state ricontrollate con un programma che esegue la macchina e l'automa e genera le stringhe delle due grammatiche.
