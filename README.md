# Jarvis per iPad

Assistente vocale personale che gira in Safari e si installa nella Home dell'iPad come app. Dici "Jarvis", poi un comando: apre app, lancia i tuoi Comandi Rapidi, cerca sul web, avvia timer, salva appunti. I comandi li crei e modifichi tu dall'interfaccia, senza toccare il codice.

## 1. Metti l'app online (una volta sola)

Il microfono funziona solo su HTTPS, quindi i file vanno ospitati. Il modo gratuito più semplice è GitHub Pages, anche da iPad:

1. Estrai lo zip dall'app File.
2. Su github.com crea un repository pubblico (per esempio `jarvis`).
3. Tocca **Add file → Upload files** e carica tutti i file della cartella (`index.html`, `sw.js`, `manifest.webmanifest` e le tre icone).
4. Vai in **Settings → Pages**, scegli il branch `main` e la cartella `/ (root)`, salva.
5. Dopo un minuto l'app è su `https://TUO-NOME.github.io/jarvis/`.

Alternative equivalenti: Netlify Drop, Cloudflare Pages, Vercel. Se vuoi tenerla privata, usa un repository privato con un servizio che lo supporti.

## 2. Installala sull'iPad

1. Apri l'indirizzo in **Safari**.
2. Tocca Condividi → **Aggiungi alla schermata Home**.
3. La prima volta consenti il microfono e il riconoscimento vocale quando Safari lo chiede.

Se il riconoscimento vocale non parte dall'icona in Home, apri Jarvis direttamente in una scheda di Safari: lì funziona con più affidabilità. In ogni caso il campo di testo in basso accetta anche la dettatura della tastiera di iPadOS.

## 3. Come si usa

- **Attiva ascolto**: Jarvis resta in ascolto finché la pagina è aperta e lo schermo acceso. Dici "Jarvis", risponde "Sì, signore?" e poi pronunci il comando. Funziona anche tutto in una frase: "Jarvis, apri mappe".
- **Parla ora**: un comando solo, senza parola di attivazione.
- Comandi già inclusi: ora, data, timer ("timer di 5 minuti", "ferma i timer"), appunti ("prendi nota comprare il latte"), "elenco comandi", "stop".
- Comandi di esempio modificabili: apri Mappe, Musica, Note, Calendario, Promemoria, Messaggi; "cerca su Google …"; "modalità lavoro".

## 4. Crea i tuoi comandi

Tocca **Nuovo comando** e scegli cosa deve fare:

| Azione | Cosa inserire | Esempio |
| --- | --- | --- |
| Comando Rapido | Nome esatto del comando in Comandi Rapidi | `Buongiorno` |
| App (schema URL) | Lo schema dell'app | `spotify://`, `whatsapp://`, `tel:+39…` |
| Sito web | Un indirizzo, con `{testo}` per la ricerca | `https://www.youtube.com/results?search_query={testo}` |
| Solo risposta | Niente, risponde a voce | "Come stai?" |

`{testo}` contiene ciò che dici dopo la frase di attivazione. Con la frase "cerca su YouTube" e il detto "cerca su YouTube lofi", `{testo}` diventa "lofi". Funziona anche nella risposta vocale e nel testo passato a un Comando Rapido.

**Il vero potere sta nei Comandi Rapidi.** Jarvis fa da voce e regia, i Comandi Rapidi fanno il lavoro: luci HomeKit, Focus, luminosità, playlist, messaggi, automazioni a più passi. Crea il comando nell'app Comandi Rapidi, poi aggiungi in Jarvis un comando con lo stesso identico nome. Il comando "Modalità lavoro" incluso è un esempio: funziona dopo che crei un Comando Rapido con quel nome.

## 5. Limiti da conoscere

- iPadOS non permette a nessuna app web di ascoltare in background: la parola "Jarvis" funziona solo con Jarvis in primo piano e schermo acceso. Per questo l'app chiede di tenere lo schermo attivo mentre ascolta.
- Aprire un'altra app da una voce non sempre è consentito da Safari, perché non c'è un tocco dell'utente. Se non si apre da sola, compare un pulsante arancione "Tocca per aprire".
- I timer si fermano se l'iPad si blocca o Jarvis va in secondo piano. Per timer affidabili a schermo spento usa un Comando Rapido con l'azione Timer.
- Il riconoscimento vocale di Apple richiede Internet.
- Comandi, appunti e impostazioni stanno nella memoria di Safari su quel dispositivo. Usa **Impostazioni → Esporta** per fare una copia.

## 6. Personalizzare il codice

Tutta l'app è in `index.html`, senza dipendenze. Colori e caratteri sono variabili CSS in cima al file. I comandi predefiniti sono nell'elenco `SEED`, le azioni integrate (ora, data, timer, appunti) nella funzione `runText`. Dopo ogni modifica cambia `VERSION` in `sw.js` (per esempio `jarvis-v2`) e ricarica l'app due volte, così l'iPad scarica i file aggiornati.
