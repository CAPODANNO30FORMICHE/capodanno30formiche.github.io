# Capodanno 30 Formiche

Sito statico della festa: prezzi, dati per il bonifico, link al gruppo WhatsApp e contatore dei posti.
Niente database e niente login: **tutti i dati stanno in `dati.js`**.

## Aggiornare il sito (anche dal telefono)

1. Su github.com apri la repo, poi il file `dati.js`.
2. Tocca la matita (*Edit this file*).
3. Cambia quello che serve: di solito `inLista` (es. da `63` a `64`) quando arriva un bonifico.
   Lascia virgolette e virgole come sono.
4. *Commit changes*. Dopo circa un minuto il sito è aggiornato.

In `dati.js` ci sono: persone in lista, posti totali, i due prezzi, l'ultimo giorno a prezzo ridotto
(conta la data del bonifico, il sito cambia prezzo da solo il giorno dopo), intestatario, IBAN,
link del gruppo WhatsApp, orari e link a Google Maps.
Quando `inLista` arriva a `posti`, il sito nasconde l'IBAN e mostra "La lista è piena".
Finché IBAN o intestatario sono vuoti, in alto compare una striscia arancione di avviso.

## Pubblicarlo con GitHub Pages, senza il tuo nome nell'indirizzo

1. github.com → avatar → **Your organizations → New organization → Free**.
   Nome: `capodanno30formiche` (se è preso, una variante). Il tuo account e i siti che hai già non cambiano.
2. Se lavorate in due: organizzazione → **People → Invite member** → ruolo *Owner*.
3. Nell'organizzazione crea una repo **pubblica** chiamata esattamente `capodanno30formiche.github.io`
   (con il piano gratuito delle organizzazioni Pages funziona solo con repo pubbliche).
   Creala nuova, non trasferire una repo esistente.
4. **Add file → Upload files**: trascina il *contenuto* di questa cartella (`index.html` deve stare nella radice).
5. **Settings → Pages**: *Deploy from a branch*, branch `main`, cartella `/ (root)`.
6. Dopo un minuto il sito è su `https://capodanno30formiche.github.io/`.

Se l'organizzazione ha un altro nome, aggiorna in `index.html` l'indirizzo di `og:image`
(serve per l'anteprima del link su WhatsApp).

## Altri file

- `index.html`: pagina e testi (CSS e JavaScript sono dentro, divisi per sezione).
- `assets/glow/`: fotogrammi sfocati del locale usati come luce di sfondo; l'attributo `data-f` di ogni sezione dice quale usare.
- `assets/og.jpg`: immagine di anteprima del link.
