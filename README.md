# GraphLab — Officina Creativa delle Funzioni

App web interattiva e creativa per esplorare le trasformazioni dei grafici delle funzioni matematiche come un gioco.

## Funzionalità principali

- **10 funzioni di partenza**: `sin(x)`, `cos(x)`, `x²`, `x`, `x³ − x`, `eˣ`, `ln(x)`, `1/x`, `√x`, `tri(x)`
- **12 blocchi di trasformazione componibili** (con ordine modificabile e anteprima passo-passo):
  - **Verticali (`y`)**: valore assoluto `|f(x)|`, amplificazione `a·f(x)`, traslazione `f(x) + c`, riflessione `−f(x)`
  - **Argomento (`x`)**: frequenza/scala `f(k·x)`, sfasamento animabile `f(x + h)`, simmetria a farfalla `f(|x|)`, riflessione `f(−x)`
  - **Combina & FX**: moltiplicazione per altra funzione `f(x)·h(x)` (gaussiana, coseno, decadimento, retta…), somma `f(x)+h(x)`, potenze `(f(x))ⁿ` e quantizzazione a gradini `⌊f(x)⌋`
- **Morphing animato a 60fps** tra una trasformazione e l'altra, curva fantasma `f₀(x)`, griglia numerica o in multipli di `π`, pan/zoom e sonda interattiva sui punti
- **Effetti creativi**: pallina **Surfer** lungo la curva, onde animate nel tempo, **sonificazione Web Audio** della curva e **7 ricette creative** pronte da esplorare
- **Modalità Sfide (8 livelli)**: ricrea la curva obiettivo con indicatore di precisione in tempo reale, suggerimenti e coriandoli alla vittoria
- **Tema chiaro/scuro** integrato e layout responsive per desktop e mobile

## Avvio rapido

Nessuna dipendenza o build richiesta:

1. Apri direttamente [`index.html`](index.html) nel browser, oppure
2. Pubblica il repository con **GitHub Pages** (`Settings → Pages → Deploy from a branch → main / root`).
