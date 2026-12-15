# L'Horloger Orologeria — sito PWA + Area Admin

Sito del laboratorio di orologeria L'Horloger (Via Entella 117, Chiavari).

- `index.html` — sito pubblico installabile: orologio che si smonta allo scorrimento, servizi animati, stato della riparazione con codice, modulo richieste, orari e avvisi dal pannello
- `admin/` — Area Admin installabile: richieste in tempo reale, clienti, lavori con stato e ricevuta, incassi e acconti, agenda con 4 promemoria e allegati (foto, video, audio), notifiche push, Face ID
- `sw.js` — service worker (cache + notifiche)
- Backend: Supabase progetto "Siti" (tabelle `hl_*`, bucket `hl-media`, funzione `hl-api`, cron `hl-ogni-minuto`)

Accesso Admin: dall'icona dell'orologio in fondo a destra del sito, oppure `/admin/`.
