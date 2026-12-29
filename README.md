# Monitor prezzi

App web per seguire i prezzi di prodotti su CardTrader, Cardmarket, Vinted ed eBay, con grafici e notifiche su telefono e PC.

## Cosa fa

- Cerca un prodotto sui siti e calcola il prezzo medio
- Mostra l'andamento nel tempo e gli annunci attivi
- Avvisa quando un prezzo cambia o compare un nuovo annuncio
- Si installa come un'app su telefono e PC

## Come funziona

1. Un programma in Python gira su un computer, raccoglie i prezzi e li salva in un repository privato.
2. Questa app legge quei dati tramite le API di GitHub e li mostra.

In questo repository c'è solo l'app. Il programma e i dati sono privati, quindi per usarla serve una chiave di accesso personale: aprendola senza, si vede solo la schermata di accesso.

**Tecnologie:** HTML, CSS e JavaScript senza framework, service worker per installazione e notifiche, GitHub Pages. La raccolta dei prezzi è in Python.

## Come è stato realizzato

Ho definito l'idea, le funzionalità e i requisiti. Il codice è stato generato da un assistente AI (Claude).
