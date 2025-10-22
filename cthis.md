# 📚 Guida al Linguaggio C - Per Principianti

> Una guida completa e colorata per imparare le basi del C

---

## 🎯 Indice
1. [Top-Down e la funzione main()](#top-down)
2. [Variabili e Tipi di Dato](#variabili)
3. [Input e Output: scanf() e printf()](#io)
4. [Variabili Booleane e Operatori](#booleane)
5. [Strutture di Controllo: if, else if, else](#if)
6. [Ciclo while](#while)
7. [Ciclo for](#for)
8. [Tabella Riassuntiva](#tabella)

---

<a name="top-down"></a>
## 🔵 1. Top-Down e la funzione main()

### Cos'è l'approccio Top-Down?

Il **top-down** è un modo di pensare ai programmi: parti dall'obiettivo generale (in alto) e lo dividi in compiti più piccoli (verso il basso).

**Esempio pratico:** Immagina di voler preparare una torta
- **Obiettivo generale:** Fare una torta
- **Sotto-compiti:** 
  - Preparare gli ingredienti
  - Mescolare l'impasto
  - Infornare
  - Decorare

In C, il programma parte sempre dalla funzione **main()** e da lì si "scende" nelle varie operazioni.

### La funzione main()

Il **main()** è il cuore di ogni programma C: **è la prima funzione che viene eseguita**.

```c
#include <stdio.h>  // Include le funzioni per input/output

int main() {
    // Il tuo codice va qui dentro
    printf("Ciao! Questo è il mio primo programma!\n");
    
    return 0;  // Dice al sistema operativo che è andato tutto bene
}
```

**Spiegazione riga per riga:**
- `#include <stdio.h>` → Importa le funzioni base (come printf e scanf)
- `int main()` → Inizia il programma principale (restituisce un numero intero)
- `{ }` → Tutto il codice va tra queste parentesi graffe
- `return 0;` → Termina il programma e dice che non ci sono stati errori

💡 **Nota:** Il programma C si legge dall'alto verso il basso, riga dopo riga!

---

<a name="variabili"></a>
## 🟢 2. Variabili e Tipi di Dato

### Cos'è una variabile?

Una **variabile** è come una scatola con un'etichetta dove puoi mettere un valore. L'etichetta è il nome, il contenuto è il valore.

### I quattro tipi principali

| Tipo | Cosa contiene | Esempio |
|------|---------------|---------|
| **int** | Numeri interi | 5, -12, 0, 1000 |
| **float** | Numeri decimali | 3.14, -0.5, 2.0 |
| **char** | Un singolo carattere | 'a', 'Z', '3', '!' |
| **double** | Numeri decimali (più precisi) | 3.141592653589 |

### Come si dichiarano e usano

```c
#include <stdio.h>

int main() {
    // DICHIARAZIONE: creo le variabili
    int eta;              // Una scatola per numeri interi
    float altezza;        // Una scatola per numeri decimali
    char iniziale;        // Una scatola per un carattere
    double pi_greco;      // Una scatola per decimali precisi
    
    // ASSEGNAZIONE: metto dentro i valori
    eta = 17;
    altezza = 1.65;
    iniziale = 'M';
    pi_greco = 3.141592653589793;
    
    // DICHIARAZIONE + ASSEGNAZIONE insieme
    int voto = 8;
    float temperatura = 22.5;
    
    // Uso le variabili
    printf("Età: %d anni\n", eta);
    printf("Altezza: %.2f metri\n", altezza);
    printf("Iniziale: %c\n", iniziale);
    printf("Pi greco: %.10f\n", pi_greco);
    printf("Voto: %d\n", voto);
    
    return 0;
}
```

**Output del programma:**
```
Età: 17 anni
Altezza: 1.65 metri
Iniziale: M
Pi greco: 3.1415926536
Voto: 8
```

💡 **Regole per i nomi delle variabili:**
- Usa lettere, numeri e underscore (_)
- **NON** iniziare con un numero
- **NON** usare spazi
- Esempi GIUSTI: `eta`, `numero_studenti`, `voto2`
- Esempi SBAGLIATI: `2voto`, `il mio voto`, `età` (no accenti!)

---

<a name="io"></a>
## 🟡 3. Input e Output: scanf() e printf()

### printf() - Stampare a schermo

La funzione **printf()** serve per **mostrare informazioni** all'utente sullo schermo.

#### Segnaposto (placeholders)

| Segnaposto | Per quale tipo | Esempio |
|------------|----------------|---------|
| **%d** | int | `printf("%d", 42);` |
| **%f** | float/double | `printf("%f", 3.14);` |
| **%c** | char | `printf("%c", 'A');` |
| **%.2f** | float con 2 decimali | `printf("%.2f", 3.14159);` → 3.14 |

```c
#include <stdio.h>

int main() {
    int mele = 5;
    float prezzo = 1.50;
    char categoria = 'A';
    
    // Stampa semplice
    printf("Ciao!\n");  // \n va a capo
    
    // Stampa con variabili
    printf("Ho comprato %d mele\n", mele);
    printf("Ogni mela costa %.2f euro\n", prezzo);
    printf("Categoria: %c\n", categoria);
    
    // Stampa più variabili insieme
    printf("Ho %d mele di categoria %c a %.2f euro l'una\n", 
           mele, categoria, prezzo);
    
    return 0;
}
```

**Output:**
```
Ciao!
Ho comprato 5 mele
Ogni mela costa 1.50 euro
Categoria: A
Ho 5 mele di categoria A a 1.50 euro l'una
```

### scanf() - Leggere dati da tastiera

La funzione **scanf()** serve per **chiedere informazioni** all'utente.

⚠️ **IMPORTANTE:** Con scanf() si usa il simbolo **&** prima del nome della variabile.

```c
#include <stdio.h>

int main() {
    int anni;
    float peso;
    char lettera;
    
    // Chiedi l'età
    printf("Quanti anni hai? ");
    scanf("%d", &anni);  // & = "scrivi all'indirizzo di anni"
    
    // Chiedi il peso
    printf("Quanto pesi (in kg)? ");
    scanf("%f", &peso);  // & = "scrivi all'indirizzo di peso"
    
    // Chiedi una lettera
    printf("Inserisci una lettera: ");
    scanf(" %c", &lettera);  // NOTA: lo spazio prima di %c serve per ignorare il carattere "invio" precedente
    
    // Mostra i risultati
    printf("\n--- I tuoi dati ---\n");
    printf("Anni: %d\n", anni);
    printf("Peso: %.1f kg\n", peso);
    printf("Lettera scelta: %c\n", lettera);
    
    return 0;
}
```

**Esempio di esecuzione:**
```
Quanti anni hai? 17
Quanto pesi (in kg)? 58.5
Inserisci una lettera: G

--- I tuoi dati ---
Anni: 17
Peso: 58.5 kg
Lettera scelta: G
```

💡 **Riepilogo scanf() e printf():**
- `printf()` → Mostra sullo schermo (OUT) - usa il **valore** della variabile
- `scanf()` → Legge dalla tastiera (IN) - usa l'**indirizzo** della variabile (&)
- **&variabile** = indirizzo in memoria (dove si trova)
- **variabile** = valore contenuto (cosa c'è dentro)

#### 🔑 Approfondimento: Valore vs Indirizzo di una variabile

Prima abbiamo visto che `scanf()` usa `&`. Ma perché? Capiamo la differenza tra **valore** e **indirizzo**:

- **Valore** (`esempio`): È il **contenuto** della variabile, quello che ci hai messo dentro
- **Indirizzo** (`&esempio`): È la **posizione in memoria** dove si trova la variabile

**Esempio pratico:** Immagina una casa
- L'**indirizzo** (`&casa`) è "Via Roma, 15" → dove si trova la casa
- Il **valore** (`casa`) è ciò che c'è dentro la casa → le persone che ci abitano

```c
int eta = 17;

// eta → il VALORE (17)
// &eta → l'INDIRIZZO in memoria dove è salvato quel 17
```

**Perché scanf() ha bisogno dell'indirizzo?**

`scanf()` deve **modificare** il valore della variabile, quindi ha bisogno di sapere **dove** trovarla in memoria. Per questo usiamo `&` (simbolo di "indirizzo di").

```c
int numero;

scanf("%d", &numero);   // ✅ GIUSTO: do l'indirizzo, così scanf sa dove scrivere
scanf("%d", numero);    // ❌ SBAGLIATO: do solo il valore (che è ancora vuoto!)
```

Con `printf()` invece passiamo solo il valore, perché dobbiamo solo **leggere**, non modificare:

```c
int numero = 42;

printf("%d", numero);   // ✅ GIUSTO: voglio solo vedere il valore
printf("%d", &numero);  // ❌ SBAGLIATO: mostrerebbe l'indirizzo, non il valore!
```

⚠️ **RICORDA:** 
- `printf()` → usa la variabile **senza &** (legge il valore)
- `scanf()` → usa la variabile **con &** (scrive all'indirizzo)

---

<a name="booleane"></a>
## 🟣 4. Variabili Booleane e Operatori

### Cosa sono i valori booleani?

I valori **booleani** sono come interruttori: possono essere solo VERO o FALSO.

In C:
- **0** = FALSO
- **Qualsiasi altro numero** (1, -5, 42...) = VERO

```c
#include <stdio.h>

int main() {
    int vero = 1;
    int falso = 0;
    
    printf("Vero: %d\n", vero);   // Stampa 1
    printf("Falso: %d\n", falso); // Stampa 0
    
    return 0;
}
```

### Operatori di Confronto

Servono per **confrontare** due valori. Il risultato è sempre VERO (1) o FALSO (0).

| Operatore | Significato | Esempio | Risultato |
|-----------|-------------|---------|-----------|
| **==** | Uguale a | `5 == 5` | VERO (1) |
| **!=** | Diverso da | `5 != 3` | VERO (1) |
| **>** | Maggiore di | `7 > 3` | VERO (1) |
| **<** | Minore di | `2 < 9` | VERO (1) |
| **>=** | Maggiore o uguale | `5 >= 5` | VERO (1) |
| **<=** | Minore o uguale | `4 <= 3` | FALSO (0) |

```c
#include <stdio.h>

int main() {
    int a = 10;
    int b = 5;
    
    printf("a = %d, b = %d\n\n", a, b);
    
    printf("a == b? %d\n", a == b);  // 10 == 5? → 0 (FALSO)
    printf("a != b? %d\n", a != b);  // 10 != 5? → 1 (VERO)
    printf("a > b? %d\n", a > b);    // 10 > 5? → 1 (VERO)
    printf("a < b? %d\n", a < b);    // 10 < 5? → 0 (FALSO)
    printf("a >= 10? %d\n", a >= 10); // 10 >= 10? → 1 (VERO)
    printf("b <= 3? %d\n", b <= 3);  // 5 <= 3? → 0 (FALSO)
    
    return 0;
}
```

### Operatori Logici

Servono per **combinare** più condizioni.

| Operatore | Significato | Esempio | Quando è VERO? |
|-----------|-------------|---------|----------------|
| **&&** | AND (E) | `(a > 5) && (b < 10)` | Entrambe le condizioni VERE |
| **\|\|** | OR (O) | `(a > 5) \|\| (b < 3)` | Almeno una condizione VERA |
| **!** | NOT (NON) | `!(a == 5)` | Inverte il valore |

```c
#include <stdio.h>

int main() {
    int eta = 17;
    int voto = 7;
    
    // AND (&&): VERO solo se ENTRAMBE le condizioni sono vere
    printf("Età >= 16 E voto >= 6? %d\n", (eta >= 16) && (voto >= 6));  // 1 (VERO)
    printf("Età >= 18 E voto >= 6? %d\n", (eta >= 18) && (voto >= 6));  // 0 (FALSO)
    
    // OR (||): VERO se ALMENO UNA condizione è vera
    printf("Età >= 18 O voto >= 8? %d\n", (eta >= 18) || (voto >= 8));  // 0 (FALSO)
    printf("Età >= 16 O voto >= 8? %d\n", (eta >= 16) || (voto >= 8));  // 1 (VERO)
    
    // NOT (!): inverte VERO in FALSO e viceversa
    printf("NON (età < 18)? %d\n", !(eta < 18));  // 0 (FALSO, perché eta < 18 è vero)
    
    return 0;
}
```

### Operatore Resto (%)

L'operatore **%** (modulo) restituisce il **resto della divisione** tra due numeri interi.

```c
#include <stdio.h>

int main() {
    int numero1 = 10;
    int numero2 = 3;
    
    printf("%d diviso %d fa %d con resto %d\n", 
           numero1, numero2, numero1/numero2, numero1%numero2);
    // 10 diviso 3 fa 3 con resto 1
    
    // Uso pratico: capire se un numero è pari o dispari
    int num = 17;
    printf("\n%d è dispari? %d\n", num, num % 2);  
    // 17 % 2 = 1 (resto 1, quindi dispari)
    
    num = 20;
    printf("%d è pari? %d\n", num, (num % 2) == 0);  
    // 20 % 2 = 0 (resto 0, quindi pari)
    
    return 0;
}
```

💡 **Esempio pratico:** Verifichiamo se un numero è divisibile per 5
```c
int numero = 25;
if (numero % 5 == 0) {
    printf("%d è divisibile per 5!\n", numero);
}
```

---

<a name="if"></a>
## 🔴 5. Strutture di Controllo: if, else if, else

Le strutture **if** permettono al programma di **prendere decisioni** e fare cose diverse in base alle condizioni.

### if semplice

```c
if (condizione) {
    // Codice eseguito SOLO se la condizione è VERA
}
```

**Esempio:**
```c
#include <stdio.h>

int main() {
    int temperatura = 30;
    
    printf("Temperatura: %d°C\n", temperatura);
    
    if (temperatura > 25) {
        printf("Fa caldo! Metti i pantaloncini.\n");
    }
    
    printf("Buona giornata!\n");
    
    return 0;
}
```

**Output:**
```
Temperatura: 30°C
Fa caldo! Metti i pantaloncini.
Buona giornata!
```

### if-else

```c
if (condizione) {
    // Codice se la condizione è VERA
} else {
    // Codice se la condizione è FALSA
}
```

**Esempio:**
```c
#include <stdio.h>

int main() {
    int voto;
    
    printf("Inserisci il tuo voto: ");
    scanf("%d", &voto);
    
    if (voto >= 6) {
        printf("Promosso! Complimenti! 🎉\n");
    } else {
        printf("Non sufficiente. Devi studiare di più! 📚\n");
    }
    
    return 0;
}
```

### if-else if-else

Per **multiple scelte** possiamo usare `else if`:

```c
if (condizione1) {
    // Eseguito se condizione1 è vera
} else if (condizione2) {
    // Eseguito se condizione1 è falsa E condizione2 è vera
} else if (condizione3) {
    // Eseguito se condizione1 e 2 sono false E condizione3 è vera
} else {
    // Eseguito se TUTTE le condizioni precedenti sono false
}
```

**Esempio completo - Sistema di valutazione:**
```c
#include <stdio.h>

int main() {
    float voto;
    
    printf("Inserisci il tuo voto (0-10): ");
    scanf("%f", &voto);
    
    printf("\nVoto: %.1f → ", voto);
    
    if (voto >= 9) {
        printf("ECCELLENTE! Sei bravissima! 🌟\n");
    } else if (voto >= 8) {
        printf("OTTIMO! Continua così! 👏\n");
    } else if (voto >= 7) {
        printf("BUONO! Bravo! 👍\n");
    } else if (voto >= 6) {
        printf("SUFFICIENTE. Puoi fare meglio! 💪\n");
    } else {
        printf("INSUFFICIENTE. Devi impegnarti di più! 📚\n");
    }
    
    return 0;
}
```

**Esempio di esecuzione:**
```
Inserisci il tuo voto (0-10): 8.5

Voto: 8.5 → OTTIMO! Continua così! 👏
```

### Esempio pratico - Calcolatrice di età

```c
#include <stdio.h>

int main() {
    int eta;
    
    printf("Quanti anni hai? ");
    scanf("%d", &eta);
    
    if (eta < 0) {
        printf("Errore! L'età non può essere negativa!\n");
    } else if (eta < 3) {
        printf("Sei un bebè! 👶\n");
    } else if (eta < 12) {
        printf("Sei un bambino! 🧒\n");
    } else if (eta < 18) {
        printf("Sei un adolescente! 🎓\n");
    } else if (eta < 65) {
        printf("Sei un adulto! 👔\n");
    } else {
        printf("Sei un anziano! 👴\n");
    }
    
    return 0;
}
```

💡 **Importante:** Le condizioni vengono controllate **dall'alto verso il basso**. Quando ne trova una VERA, esegue quel blocco e **salta tutte le altre**.

---

<a name="while"></a>
## 🟠 6. Ciclo while

Il ciclo **while** ripete un blocco di codice **finché** una condizione rimane VERA.

### Sintassi

```c
while (condizione) {
    // Codice che viene ripetuto
    // ATTENZIONE: la condizione deve diventare FALSA prima o poi!
}
```

📌 **Come funziona:**
1. Controlla se la condizione è VERA
2. Se sì → esegue il codice dentro le graffe
3. Torna al punto 1
4. Se no → esce dal ciclo e continua

### Esempio 1 - Contare fino a 5

```c
#include <stdio.h>

int main() {
    int numero = 1;
    
    printf("Conto fino a 5:\n");
    
    while (numero <= 5) {
        printf("%d\n", numero);
        numero = numero + 1;  // IMPORTANTE: aumenta il contatore!
    }
    
    printf("Fine!\n");
    
    return 0;
}
```

**Output:**
```
Conto fino a 5:
1
2
3
4
5
Fine!
```

⚠️ **Attenzione:** Se dimentichi di modificare la variabile della condizione, il ciclo diventa **infinito**!

```c
// ❌ SBAGLIATO - Ciclo infinito!
int numero = 1;
while (numero <= 5) {
    printf("%d\n", numero);
    // Manca: numero = numero + 1;
    // numero rimane sempre 1, quindi la condizione è sempre vera!
}
```

### Esempio 2 - Sommare numeri inseriti dall'utente

```c
#include <stdio.h>

int main() {
    int numero;
    int somma = 0;
    
    printf("Inserisci numeri positivi (0 per terminare):\n");
    
    // Chiedi il primo numero
    printf("Numero: ");
    scanf("%d", &numero);
    
    // Continua finché l'utente non inserisce 0
    while (numero != 0) {
        somma = somma + numero;  // Aggiungi alla somma
        printf("Somma attuale: %d\n", somma);
        
        printf("Numero: ");
        scanf("%d", &numero);  // Chiedi il prossimo numero
    }
    
    printf("\nSomma totale: %d\n", somma);
    
    return 0;
}
```

**Esempio di esecuzione:**
```
Inserisci numeri positivi (0 per terminare):
Numero: 10
Somma attuale: 10
Numero: 5
Somma attuale: 15
Numero: 8
Somma attuale: 23
Numero: 0

Somma totale: 23
```

### Esempio 3 - Indovinare un numero

```c
#include <stdio.h>

int main() {
    int numero_segreto = 42;
    int tentativo;
    
    printf("Indovina il numero da 1 a 100!\n");
    
    printf("Il tuo tentativo: ");
    scanf("%d", &tentativo);
    
    while (tentativo != numero_segreto) {
        if (tentativo < numero_segreto) {
            printf("Troppo basso! Riprova: ");
        } else {
            printf("Troppo alto! Riprova: ");
        }
        scanf("%d", &tentativo);
    }
    
    printf("\n🎉 BRAVO! Hai indovinato il numero %d!\n", numero_segreto);
    
    return 0;
}
```

### Esempio 4 - Tabellina

```c
#include <stdio.h>

int main() {
    int numero, i;
    
    printf("Di quale numero vuoi la tabellina? ");
    scanf("%d", &numero);
    
    printf("\nTabellina del %d:\n", numero);
    
    i = 1;
    while (i <= 10) {
        printf("%d x %d = %d\n", numero, i, numero * i);
        i = i + 1;
    }
    
    return 0;
}
```

**Output (esempio con 7):**
```
Di quale numero vuoi la tabellina? 7

Tabellina del 7:
7 x 1 = 7
7 x 2 = 14
7 x 3 = 21
7 x 4 = 28
7 x 5 = 35
7 x 6 = 42
7 x 7 = 49
7 x 8 = 56
7 x 9 = 63
7 x 10 = 70
```

💡 **Quando usare while:**
- Quando **NON sai** quante volte devi ripetere
- Quando la ripetizione dipende da un input dell'utente
- Quando devi aspettare che succeda qualcosa

---

<a name="for"></a>
## 🟤 7. Ciclo for

Il ciclo **for** è perfetto quando sai **esattamente quante volte** vuoi ripetere qualcosa.

### Sintassi

```c
for (inizializzazione; condizione; aggiornamento) {
    // Codice da ripetere
}
```

📌 **Le tre parti:**
1. **Inizializzazione:** Si esegue UNA SOLA VOLTA all'inizio (es: `i = 1`)
2. **Condizione:** Controllata PRIMA di ogni ripetizione (es: `i <= 10`)
3. **Aggiornamento:** Eseguito DOPO ogni ripetizione (es: `i = i + 1` o `i++`)

### Confronto while vs for

Queste due scritture sono **equivalenti**:

**Con while:**
```c
int i = 1;              // Inizializzazione
while (i <= 5) {        // Condizione
    printf("%d\n", i);
    i = i + 1;          // Aggiornamento
}
```

**Con for:**
```c
for (int i = 1; i <= 5; i = i + 1) {
    printf("%d\n", i);
}
```

Il **for** è più compatto e tutto è sulla stessa riga! 

💡 **Nota:** `i++` è la forma abbreviata di `i = i + 1`

### Esempio 1 - Contare da 1 a 10

```c
#include <stdio.h>

int main() {
    printf("Conto da 1 a 10:\n");
    
    for (int i = 1; i <= 10; i++) {
        printf("%d ", i);
    }
    printf("\n");
    
    return 0;
}
```

**Output:**
```
Conto da 1 a 10:
1 2 3 4 5 6 7 8 9 10
```

### Esempio 2 - Contare all'indietro

```c
#include <stdio.h>

int main() {
    printf("Countdown:\n");
    
    for (int i = 10; i >= 1; i--) {  // i-- significa i = i - 1
        printf("%d... ", i);
    }
    printf("BUUUM! 💥\n");
    
    return 0;
}
```

**Output:**
```
Countdown:
10... 9... 8... 7... 6... 5... 4... 3... 2... 1... BUUUM! 💥
```

### Esempio 3 - Sommare numeri da 1 a N

```c
#include <stdio.h>

int main() {
    int n;
    int somma = 0;
    
    printf("Fino a che numero vuoi sommare? ");
    scanf("%d", &n);
    
    for (int i = 1; i <= n; i++) {
        somma = somma + i;
        printf("Somma fino a %d: %d\n", i, somma);
    }
    
    printf("\nRisultato finale: %d\n", somma);
    
    return 0;
}
```

**Esempio di esecuzione (con n=5):**
```
Fino a che numero vuoi sommare? 5
Somma fino a 1: 1
Somma fino a 2: 3
Somma fino a 3: 6
Somma fino a 4: 10
Somma fino a 5: 15

Risultato finale: 15
```

### Esempio 4 - Calcolare il fattoriale

Il **fattoriale** di un numero N (scritto N!) è: N × (N-1) × (N-2) × ... × 1

Esempio: 5! = 5 × 4 × 3 × 2 × 1 = 120

```c
#include <stdio.h>

int main() {
    int numero;
    int fattoriale = 1;  // Inizia da 1 (non da 0!)
    
    printf("Calcolo il fattoriale di: ");
    scanf("%d", &numero);
    
    printf("\n%d! = ", numero);
    
    for (int i = numero; i >= 1; i--) {
        fattoriale = fattoriale * i;
        
        printf("%d", i);
        if (i > 1) {
            printf(" x ");
        }
    }
    
    printf(" = %d\n", fattoriale);
    
    return 0;
}
```

**Output (esempio con 5):**
```
Calcolo il fattoriale di: 5

5! = 5 x 4 x 3 x 2 x 1 = 120
```

### Esempio 5 - Stampare un pattern

```c
#include <stdio.h>

int main() {
    int righe = 5;
    
    printf("Triangolo di asterischi:\n");
    
    for (int i = 1; i <= righe; i++) {
        // Per ogni riga, stampa i asterischi
        for (int j = 1; j <= i; j++) {
            printf("* ");
        }
        printf("\n");  // Va a capo dopo ogni riga
    }
    
    return 0;
}
```

**Output:**
```
Triangolo di asterischi:
* 
* * 
* * * 
* * * * 
* * * * * 
```

### Esempio 6 - Numeri pari e dispari

```c
#include <stdio.h>

int main() {
    int limite = 20;
    
    printf("Numeri pari da 1 a %d:\n", limite);
    for (int i = 2; i <= limite; i = i + 2) {  // Parte da 2, aumenta di 2
        printf("%d ", i);
    }
    printf("\n\n");
    
    printf("Numeri dispari da 1 a %d:\n", limite);
    for (int i = 1; i <= limite; i = i + 2) {  // Parte da 1, aumenta di 2
        printf("%d ", i);
    }
    printf("\n");
    
    return 0;
}
```

**Output:**
```
Numeri pari da 1 a 20:
2 4 6 8 10 12 14 16 18 20 

Numeri dispari da 1 a 20:
1 3 5 7 9 11 13 15 17 19 
```

💡 **Quando usare for:**
- Quando SAI quante ripetizioni servono
- Per contare o iterare su un intervallo
- Quando hai un contatore che va da A a B

### for vs while - Quale usare?

| Situazione | Usa |
|------------|-----|
| Sai il numero esatto di ripetizioni | **for** |
| Non sai quante ripetizioni servono | **while** |
| Devi ripetere N volte | **for** |
| Aspetti un input specifico dall'utente | **while** |
| Hai un contatore (1 a 10, 0 a 100...) | **for** |

---

<a name="tabella"></a>
## 📋 Tabella Riassuntiva

### 🎨 Tipi di Dato

| Tipo | Descrizione | Esempio | Segnaposto |
|------|-------------|---------|------------|
| `int` | Numero intero | `42`, `-5`, `0` | `%d` |
| `float` | Numero decimale | `3.14`, `-0.5` | `%f` o `%.2f` |
| `char` | Singolo carattere | `'A'`, `'z'`, `'!'` | `%c` |
| `double` | Decimale preciso | `3.14159265359` | `%f` o `%.10f` |

### 🔧 Operatori

#### Operatori di Confronto
| Operatore | Significato | Esempio | Risultato |
|-----------|-------------|---------|-----------|
| `==` | Uguale | `5 == 5` | 1 (vero) |
| `!=` | Diverso | `5 != 3` | 1 (vero) |
| `>` | Maggiore | `7 > 3` | 1 (vero) |
| `<` | Minore | `2 < 9` | 1 (vero) |
| `>=` | Maggiore o uguale | `5 >= 5` | 1 (vero) |
| `<=` | Minore o uguale | `4 <= 3` | 0 (falso) |

#### Operatori Logici
| Operatore | Nome | Vero quando | Esempio |
|-----------|------|-------------|---------|
| `&&` | AND | Entrambe le condizioni vere | `(a > 5) && (b < 10)` |
| `\|\|` | OR | Almeno una condizione vera | `(a > 5) \|\| (b < 3)` |
| `!` | NOT | Inverte vero/falso | `!(a == 5)` |

#### Altri Operatori
| Operatore | Significato | Esempio |
|-----------|-------------|---------|
| `%` | Resto della divisione | `10 % 3` → `1` |
| `++` | Incrementa di 1 | `i++` → `i = i + 1` |
| `--` | Decrementa di 1 | `i--` → `i = i - 1` |

### 📥📤 Input/Output

| Funzione | Scopo | Sintassi | Esempio |
|----------|-------|----------|---------|
| `printf()` | Stampa a schermo | `printf("testo", variabili);` | `printf("Ciao %s, hai %d anni\n", nome, eta);` |
| `scanf()` | Legge da tastiera | `scanf("segnaposto", &variabile);` | `scanf("%d", &eta);` |

⚠️ **Ricorda:** Con `scanf()` serve sempre `&` prima della variabile!

### 🔀 Strutture di Controllo

#### if-else
```c
if (condizione) {
    // Se vero
} else if (altra_condizione) {
    // Se seconda condizione vera
} else {
    // Altrimenti
}
```

#### while
```c
while (condizione) {
    // Ripeti finché vero
    // Ricorda di modificare la condizione!
}
```

#### for
```c
for (inizio; condizione; aggiornamento) {
    // Ripeti per N volte
}

// Esempio
for (int i = 1; i <= 10; i++) {
    printf("%d\n", i);
}
```

### 🎯 Quando usare cosa?

| Vuoi | Usa |
|------|-----|
| Prendere una decisione | `if`, `else if`, `else` |
| Ripetere un numero preciso di volte | `for` |
| Ripetere finché si verifica una condizione | `while` |
| Mostrare qualcosa all'utente | `printf()` |
| Chiedere input all'utente | `scanf()` |
| Controllare se un numero è pari | `numero % 2 == 0` |
| Controllare se un numero è divisibile per N | `numero % N == 0` |

### 🌟 Consigli Pratici

1. **Indentazione:** Usa sempre gli spazi/tab per rendere il codice leggibile
2. **Commenti:** Scrivi `//` per aggiungere note nel codice
3. **Nomi variabili:** Usa nomi significativi (`eta` meglio di `x`)
4. **Punto e virgola:** Ogni istruzione termina con `;`
5. **Graffe:** Apri `{` e chiudi `}` sempre accoppiate
6. **Compila spesso:** Controlla errori di sintassi subito
7. **Testa il codice:** Prova con valori diversi per verificare che funzioni

### 🚀 Primo Programma Completo - Esempio

```c
#include <stdio.h>

int main() {
    // Dichiarazione variabili
    int numero;
    int somma = 0;
    
    // Input
    printf("Quanti numeri vuoi sommare? ");
    scanf("%d", &numero);
    
    // Ciclo for per sommare
    for (int i = 1; i <= numero; i++) {
        somma = somma + i;
    }
    
    // Output
    printf("La somma dei numeri da 1 a %d è: %d\n", numero, somma);
    
    // Controllo se è pari o dispari
    if (somma % 2 == 0) {
        printf("Il risultato è PARI!\n");
    } else {
        printf("Il risultato è DISPARI!\n");
    }
    
    return 0;
}
```

---

## ✅ Fine della Guida

Questa guida copre tutti i concetti fondamentali del C di cui hai bisogno per iniziare! 🎉

**Ricorda:** La programmazione si impara **facendo pratica**. Scrivi codice, fai errori, correggi e ripeti!

**Buono studio!** 💪📚

---

*Ultima modifica: 23 ottobre 2025*