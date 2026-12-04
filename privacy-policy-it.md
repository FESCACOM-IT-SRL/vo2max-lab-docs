---
layout: page
title: Privacy Policy (Italiano)
permalink: /privacy-policy-it/
---

**App:** VO2max Lab (`com.fescacomit.vo2maxlab`)
**Editore / Titolare del trattamento:** FESCACOM IT SRL, società a responsabilità limitata di diritto belga
**Sede legale:** Rue du Président 71, 1000 Brussels, Belgium
**Iscrizione BCE (Banque-Carrefour des Entreprises):** 0699.769.480
**Partita IVA:** BE 0699.769.480
**Legale rappresentante:** Federico Scanu
**Contatto:** [scanufe@fescacomit.com](mailto:scanufe@fescacomit.com)
**Ultimo aggiornamento:** 04/12/2026
**Data di efficacia:** 08/05/2026

# Informativa sulla Privacy

> Versione italiana. La versione di riferimento legale e' quella inglese, disponibile su [/privacy-policy/](../privacy-policy/). In caso di discrepanze prevale il testo inglese.

## In breve

VO2max Lab e' un'app Android local-first. Non gestiamo alcun server. Non riceviamo mai i tuoi dati personali e non li vendiamo. Tutto quello che registri (frequenza cardiaca, tracce GPS, velocita' del tapis roulant, storico degli allenamenti, dati del profilo) resta sul tuo dispositivo. Il backup Android e il trasferimento fra dispositivi sono disattivati per l'app, quindi nessuna copia finisce su Google Drive o su un nuovo telefono. L'unico dato che esce dal telefono sono le richieste a OpenFreeMap per le tile della mappa che vedi durante gli allenamenti outdoor: contengono il tuo indirizzo IP e la zona mostrata sulla mappa, ed e' per questo che la sezione Sicurezza dei dati del Play Store indica la posizione come raccolta e condivisa (sezione 4). Disinstallando l'app cancelli ogni dato che ti riguarda, perche' non ne abbiamo mai conservato uno.

Se leggi una sola sezione, leggi questa.

---

## 1. Chi siamo

VO2max Lab e' pubblicata da **FESCACOM IT SRL**, società a responsabilità limitata di diritto belga (Société à Responsabilité Limitée / Besloten Vennootschap), con sede legale in Rue du Président 71, 1000 Brussels, Belgium. La società e' iscritta presso la Banque-Carrefour des Entreprises (BCE) belga al numero 0699.769.480 (Partita IVA BE 0699.769.480). Federico Scanu e' il legale rappresentante. Non c'e' una capogruppo, non c'e' un editore terzo, non c'e' un team esterno che gestisce i dati degli utenti. Domande, reclami, richieste in materia di dati: **scanufe@fescacomit.com**.

Ai fini del GDPR (Regolamento (UE) 2016/679), FESCACOM IT SRL e' il **Titolare del trattamento** per i dati personali elaborati da questa app. L'autorità di controllo competente e' l'**Autorité de protection des données / Gegevensbeschermingsautoriteit (APD/GBA)** belga, https://www.autoriteprotectiondonnees.be. Gli utenti residenti in Italia possono in alternativa rivolgersi al Garante per la protezione dei dati personali, https://www.garanteprivacy.it (cooperazione "one-stop-shop" GDPR art. 56).

Il nome del pacchetto sul Google Play Store e' `com.fescacomit.vo2maxlab`. Se vedi un'altra app che si dichiara VO2max Lab con un nome di pacchetto diverso, non e' nostra.

---

## 2. Ambito dell'informativa

La presente informativa si applica:

- All'app Android **VO2max Lab** distribuita tramite Google Play e tramite eventuali canali APK diretti che controlliamo;
- Al sito statico GitHub Pages all'indirizzo `https://fescacom-it-srl.github.io/vo2max-lab-docs/` che ospita questa informativa.

**Non** copre:

- Altre app che usi insieme a VO2max Lab (Health Connect, l'app del produttore del tuo tapis roulant Bluetooth, app di mappe);
- Servizi a cui rimandiamo con link (la pagina del repository GitHub, le impostazioni di sistema del tuo dispositivo, la pagina Google Play).

Per il trattamento dei dati su tali servizi consulta le rispettive informative.

---

## 3. Dati trattati

VO2max Lab tratta le seguenti categorie di dati **esclusivamente sul tuo dispositivo**.

Trattiamo come dati sulla salute la frequenza cardiaca, il V̇O2max (misurato o stimato), gli allenamenti e le risposte sulla salute del profilo: circonferenza vita, frequenza cardiaca a riposo e le tre risposte sull'attivita' fisica. Li gestiamo tutti allo stesso modo: restano sul tuo dispositivo.

### 3.1 Dati di profilo

Inserisci nome del profilo, eta' e sesso biologico. In modo facoltativo inserisci anche circonferenza vita, frequenza cardiaca a riposo e tre risposte sulla tua attivita' fisica: quanto spesso ti alleni, con che intensita' e quanto dura ogni sessione. La frequenza cardiaca massima non si inserisce mai: l'app la calcola dall'eta' (formula di Tanaka). L'app supporta piu' profili sullo stesso dispositivo per famiglie o coach.

Peso e altezza non vengono piu' chiesti. Se una versione precedente dell'app li ha salvati, l'aggiornamento a questa versione li cancella da ogni profilo.

- **Memorizzazione:** database Room locale (SQLite) nello storage privato dell'app. Le altre app non possono leggerlo senza root.
- **Uso:** calcolo del V̇O2max (formula di Cooper dalla distanza del test; prima del primo test, stima non-exercise Nes 2011 da eta', circonferenza vita, frequenza cardiaca a riposo e risposte sull'attivita'), frequenza cardiaca massima (Tanaka) per le zone di allenamento, fitness age (confronto del tuo V̇O2max con i valori di riferimento HUNT3 del tuo sesso).
- **Dati sulla salute:** circonferenza vita, frequenza cardiaca a riposo e risposte sull'attivita' sono dati sulla salute, come la frequenza cardiaca e il V̇O2max (sezioni 3.2 e 3.3). Non vengono mai scritti in Health Connect.
- **Trasmissione fuori dal dispositivo:** nessuna.
- **Conservazione:** finche' non elimini il profilo dall'app o disinstalli l'app.

### 3.2 Frequenza cardiaca

Durante l'allenamento la frequenza cardiaca in tempo reale arriva da una di due sorgenti:

- **Health Connect** (permesso `android.permission.health.READ_HEART_RATE`), per esempio da un orologio. Si usa solo per il profilo con "Questo profilo sono io: usa Health Connect" acceso (sezione 3.3), perche' Health Connect custodisce i dati del proprietario del telefono.
- **Un cardiofrequenzimetro Bluetooth**, per esempio una fascia toracica, abbinato nell'app. Funziona per ogni profilo. Cosa conserva l'app del dispositivo e' descritto nella sezione 3.6.

L'app non legge i sensori corporei del telefono e non dichiara il permesso `BODY_SENSORS`.

- **Memorizzazione:** database Room locale, associata a ciascun allenamento Cooper o 4x4 completato.
- **Uso:** visualizzazione FC in tempo reale durante l'allenamento, calcolo media e picco nel riepilogo, analisi delle zone di allenamento.
- **Trasmissione fuori dal dispositivo:** nessuna.
- **Health Connect:** leggiamo soltanto la frequenza cardiaca. Health Connect resta la fonte autoritativa e puoi revocare il nostro accesso in qualsiasi momento dalle impostazioni di Health Connect.

### 3.3 Letture V̇O2max (lettura e scrittura)

Dichiariamo due permessi Health Connect per il V̇O2max: `READ_VO2_MAX` per mostrare i risultati storici e `WRITE_VO2_MAX` per scrivere il risultato di un test Cooper di corsa in Health Connect, **sul tuo dispositivo**, in modo che altre app per la salute che usi possano vederlo; viene scritto solo un risultato fra 10 e 100 ml/kg/min. Un Cooper registrato con un'altra attivita' (bici, nuoto, voga) e' sperimentale: resta nello storico dell'app, senza aggiornare la baseline del profilo ne' la fitness age e senza essere scritto in Health Connect. Un Cooper di corsa con un V̇O2max fuori da 10-100 ml/kg/min, per esempio perche' il GPS ha misurato una distanza sbagliata, viene trattato allo stesso modo: resta nello storico con una nota, senza fitness age, senza aggiornare la baseline e senza essere scritto in Health Connect. Le stime non vengono mai scritte in Health Connect: ne' il V̇O2max stimato dal profilo prima di qualsiasi test, ne' quello ricavato da una corsa passata.

- **Una persona per telefono:** Health Connect custodisce i dati di una sola persona, il proprietario del telefono. Nella schermata Profilo, l'interruttore "Questo profilo sono io: usa Health Connect" indica qual e' quel profilo. E' acceso di default solo per il primo profilo creato sul dispositivo, e al massimo un profilo puo' averlo acceso. Per ogni profilo con l'interruttore spento, i risultati Cooper non vengono scritti in Health Connect, l'import delle corse (sezione 3.4) non e' disponibile e le letture V̇O2max di Health Connect non vengono usate; durante i suoi allenamenti non si usa nemmeno la frequenza cardiaca in tempo reale di Health Connect, mentre un cardiofrequenzimetro Bluetooth funziona comunque (sezione 3.2).
- **Memorizzazione:** Health Connect (gestita dall'app Health Connect di Google, in locale) e database Room nostro per il riepilogo dell'allenamento.
- **Trasmissione fuori dal dispositivo:** nessuna. Health Connect e' una piattaforma di scambio dati on-device; i dati non lasciano il telefono salvo che **tu** autorizzi un'app terza dentro Health Connect a sincronizzarli.

### 3.4 Sessioni di esercizio e distanza (lettura Health Connect)

I permessi `READ_EXERCISE` e `READ_DISTANCE` consentono all'app di mostrare allenamenti esterni (per esempio una corsa outdoor registrata da un'altra app fitness) quando scegli di associarli a un ricalcolo dell'eta' di fitness. Non scriviamo mai sessioni di esercizio.

- **Uso:** la schermata di import elenca le tue corse degli ultimi 30 giorni da Health Connect. Quando ne scegli una, l'app la converte in un V̇O2max e lo salva come baseline del profilo, solo nell'app: non viene scritto in Health Connect. L'import e' disponibile solo per il profilo con "Questo profilo sono io: usa Health Connect" acceso (sezione 3.3).
- **Trasmissione fuori dal dispositivo:** nessuna.

### 3.5 Posizione GPS

Il GPS viene usato **solo** durante due attivita' specifiche:

- **Test di Cooper, modalita' outdoor** (`Fase D WS4`): il FusedLocationProvider campiona la posizione ogni ~3 secondi per 12 minuti per calcolare la distanza percorsa.
- **Test 4x4 norvegese, modalita' outdoor** (`Fase H WS-H3`): lo stesso provider campiona durante i quattro intervalli ad alta intensita' e i tre recuperi attivi (~43 minuti totali).

Permessi coinvolti: `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`, `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_LOCATION`.

- **Accesso in background:** **nessuno.** Il campionamento si interrompe quando l'allenamento termina, premi Stop o il foreground service viene chiuso.
- **Geofencing:** **nessuno.**
- **Riconoscimento attivita':** **nessuno.** L'app ha `ACTIVITY_RECOGNITION` solo perche' Android lo richiede per tenere attivo il timer dell'allenamento a schermo spento (sezione 6); non legge dati di attivita'.
- **Memorizzazione:** il percorso e' salvato come elenco di punti `(latitudine, longitudine, accuratezza)` con timestamp nel database Room locale, allegato al singolo allenamento.
- **Trasmissione fuori dal dispositivo:** il percorso registrato non lascia mai il dispositivo. Non eseguiamo reverse-geocoding e non interroghiamo POI; l'unica eccezione sono le tile della mappa, qui sotto.
- **Tile della mappa:** il rendering del percorso richiede di scaricare le tile da OpenFreeMap (vedi sezione 4). L'URL della tile contiene le coordinate della tile, non le tue coordinate GPS esatte, ma rivela comunque alla CDN di OpenFreeMap l'area approssimativa che stai consultando.

### 3.6 Bluetooth (tapis roulant BT FTMS, cardiofrequenzimetro)

Permessi `BLUETOOTH_SCAN` (con flag `neverForLocation`), `BLUETOOTH_CONNECT` e, su Android 11 e precedenti, i legacy `BLUETOOTH` e `BLUETOOTH_ADMIN`.

- **Uso:** scoprire e connettersi a un tapis roulant compatibile Fitness Machine Service (FTMS, service UUID standard `0x1826`). Durante l'allenamento leggiamo la distanza totale e la velocita' istantanea riportate dal tapis e, soltanto per il test 4x4 (`Fase M WS-M1`), inviamo comandi di scrittura della velocita' target affinche' il tapis si regoli automaticamente fra intervalli e recuperi.
- **Cardiofrequenzimetro:** gli stessi permessi servono a scoprire e connettere un cardiofrequenzimetro Bluetooth (servizio standard Heart Rate, UUID `0x180D`). L'app riceve solo le misure di frequenza cardiaca. Per riconnettersi in fretta ricorda sul dispositivo l'ultimo cardiofrequenzimetro abbinato (indirizzo Bluetooth, nome e ora dell'ultimo uso); questi dati non lasciano mai il telefono.
- **Memorizzazione:** le letture del tapis restano nel database Room locale solo come parte dell'allenamento, per esempio la distanza del test Cooper; l'app non conserva un log della velocita' del tapis. Per riconnettersi in fretta ricorda sul dispositivo l'ultimo tapis abbinato (indirizzo Bluetooth, nome e ora dell'ultimo uso), come fa per il cardiofrequenzimetro. Indirizzo e nome dei due dispositivi non lasciano mai il telefono e l'app non li scrive nei suoi log.
- **Trasmissione fuori dal dispositivo:** nessuna.
- **Flag `neverForLocation`:** dichiarato affinche' Android non deduca la posizione dagli scan BLE. Non usiamo davvero il BLE per la localizzazione.

### 3.7 Notifiche del foreground service

Il permesso `POST_NOTIFICATIONS` e' richiesto da Android 13 (API 33) in poi per mostrare la notifica persistente che mantiene attivo il foreground service del timer di allenamento mentre lo schermo e' spento.

- **Uso:** mostrare il countdown dell'allenamento perche' il sistema operativo non termini il servizio a meta' test.
- **Dati personali nelle notifiche:** soltanto tipo di allenamento e tempo residuo.

### 3.8 Vibrazione

Il permesso `VIBRATE` fornisce feedback aptico ai cambi di fase (inizio intervallo, inizio recupero, fine test). Nessuna implicazione sui dati.

### 3.9 Stato della rete

Il permesso `ACCESS_NETWORK_STATE` viene letto dalla libreria di rendering MapLibre per rilevare il passaggio Wi-Fi vs dati mobili e regolare il caching delle tile. Non trasmette nulla.

---

## 4. Traffico di rete generato dall'app

VO2max Lab effettua richieste HTTPS in uscita **solo** verso:

- **`tiles.openfreemap.org`**: tile vettoriali, descrittore di stile (`style.json`) e i glifi e le icone delle etichette a cui lo stile rimanda, usati dalla MapLibre map view durante Cooper outdoor e 4x4 outdoor. Le richieste partono solo quando la mappa e' a schermo durante un allenamento tracciato.

E' l'intera lista. Non c'e' alcun endpoint di analytics, alcun endpoint di crash reporting, alcun endpoint pubblicitario, alcun endpoint di remote configuration, alcun endpoint di autenticazione.

OpenFreeMap e' gestita da un soggetto terzo. Le informazioni che riceve in una richiesta tile sono: il tuo indirizzo IP, le coordinate della tile (z, x, y) e lo User-Agent. Le coordinate della tile rivelano l'area mostrata sulla mappa; durante un allenamento outdoor la mappa ti segue, quindi rivelano piu' o meno dove sei: le tile piu' dettagliate coprono circa 1,5 km di lato alle latitudini europee. Non controlliamo OpenFreeMap. La loro privacy policy e' documentata su [`https://openfreemap.org`](https://openfreemap.org).

Se non usi mai la mappa outdoor (cioe' esegui Cooper o 4x4 solo in modalita' indoor o con tapis roulant), l'app effettua **zero** richieste di rete dopo l'installazione.

---

## 5. Servizi terzi

**Non** integriamo:

- Google Analytics, Firebase Analytics o altri SDK di analytics;
- Firebase Crashlytics, Sentry, Bugsnag o altri SDK di crash reporting;
- AdMob o altri network pubblicitari;
- Facebook SDK, TikTok SDK o altri SDK di social platform;
- Servizi di push notification (FCM, OneSignal);
- Servizi di A/B testing o remote configuration;
- Provider di Single Sign-On o di identita'.

Gli unici SDK terzi presenti nell'app sono librerie che operano interamente sul dispositivo (Room, Hilt, MapLibre, Nordic BLE, Health Connect Jetpack, Google Play Services Location). Tra queste, solo Google Play Services Location e MapLibre hanno capacita' di rete e le configuriamo come descritto sopra (location: locale; MapLibre: solo tile OpenFreeMap).

L'app contiene anche due font, Inter e Space Grotesk, con licenza SIL Open Font License 1.1, insieme alle loro licenze. Fanno parte del pacchetto dell'app, quindi l'app non scarica mai font da Google; le etichette della mappa usano i glifi che OpenFreeMap fornisce con le tile (sezione 4).

---

## 6. Riepilogo permessi

Ogni permesso dichiarato nel manifest Android, in linguaggio chiaro:

| Permesso | Perche' lo chiediamo | Opzionale? |
|---|---|---|
| `health.READ_HEART_RATE` | Leggere la FC durante l'allenamento, solo per il profilo segnato come te | Si' (concesso via Health Connect) |
| `health.READ_VO2_MAX` | Mostrare il V̇O2max storico da Health Connect, solo per il profilo segnato come te | Si' |
| `health.WRITE_VO2_MAX` | Salvare il risultato di un test Cooper di corsa in Health Connect, sul dispositivo, solo se e' fra 10 e 100 ml/kg/min e solo per il profilo segnato come te; le stime non vengono mai scritte | Si' |
| `health.READ_EXERCISE` | Elencare le tue corse recenti per l'import, solo per il profilo segnato come te | Si' |
| `health.READ_DISTANCE` | Leggere la distanza di quelle corse per convertirle in V̇O2max | Si' |
| `ACCESS_FINE_LOCATION` | Distanza GPS durante Cooper outdoor / 4x4 outdoor | Si' (solo se usi outdoor) |
| `ACCESS_COARSE_LOCATION` | Fallback GPS coarse durante outdoor | Si' |
| `BLUETOOTH_SCAN` (`neverForLocation`) | Scoprire tapis roulant FTMS e cardiofrequenzimetri Bluetooth | Si' (solo per modalita' tapis o cardiofrequenzimetro) |
| `BLUETOOTH_CONNECT` | Connessione al tapis FTMS o al cardiofrequenzimetro | Si' |
| `BLUETOOTH` / `BLUETOOTH_ADMIN` (`maxSdkVersion=30`) | Idem su Android 11 e precedenti | Si' |
| `INTERNET` | Scaricare tile OpenFreeMap quando la mappa outdoor e' a schermo | Si' (no mappa = no traffico) |
| `ACCESS_NETWORK_STATE` | Comportamento cache tile MapLibre | Si' |
| `ACCESS_WIFI_STATE` | Dichiarato dalla libreria della mappa MapLibre, non dall'app: l'app non legge mai informazioni sul Wi-Fi. Concesso all'installazione, senza dialogo | No (Android lo concede con l'app) |
| `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_HEALTH`, `FOREGROUND_SERVICE_LOCATION`, `FOREGROUND_SERVICE_CONNECTED_DEVICE` | Mantenere vivo il timer mentre lo schermo e' spento | No (requisito Android) |
| `ACTIVITY_RECOGNITION` (Attività fisica) | Chiesto prima di un 4x4 o di un Cooper manuale, da Android 14 in poi: Android lo richiede per tenere attivo il timer come servizio di tipo salute a schermo spento. L'app non legge dati di attivita' con questo permesso | Si' (senza, quegli allenamenti non partono; il Cooper GPS e quello su tapis non lo usano) |
| `POST_NOTIFICATIONS` | Mostrare la notifica del foreground service (Android 13+) | Si' (concessione di sistema) |
| `VIBRATE` | Feedback aptico ai cambi di fase | No (concesso all'install, nessuna implicazione dati) |

La libreria androidx.core aggiunge anche `com.fescacomit.vo2maxlab.DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`, un permesso interno dell'app (livello di protezione `signature`): solo le app firmate con la stessa chiave possono averlo, non da' accesso a nessun dato e Android lo concede senza chiedere. La build dell'app legge questa tabella e ci confronta il manifest finale, librerie comprese: se un permesso e' in piu' o manca, la build si ferma. Cosi' `BODY_SENSORS` e `HIGH_SAMPLING_RATE_SENSORS` non possono arrivare inosservati nell'app pubblicata.

Puoi revocare ogni permesso runtime in qualsiasi momento da Impostazioni Android, App, VO2max Lab, Permessi oppure, per Health Connect, dall'app Health Connect. La funzionalita' corrispondente degrada in modo controllato (per esempio, revocando il GPS si disabilita la modalita' outdoor ma l'app continua a funzionare).

---

## 7. Privacy dei minori

VO2max Lab **non e' rivolta ai minori di 13 anni**. Non raccogliamo consapevolmente dati da minori di 13 anni perche' non raccogliamo dati da nessuno, ma i contenuti dell'app (test cardiovascolari di fitness, V̇O2max stimato, zone di allenamento) sono pensati per adulti che si allenano sotto la propria responsabilita'. Se hai meno di 13 anni, chiedi a un genitore o tutore prima di usare l'app e consulta un medico prima di qualsiasi test a sforzo massimale.

---

## 8. Conservazione e cancellazione dei dati

Poiche' tutti i dati sono locali:

- **Cancellazione singola:** elimina un allenamento dalla schermata storico nell'app.
- **Cancellazione per profilo:** elimina un profilo dalla schermata profili; cancella in cascata i suoi allenamenti.
- **Disinstallazione completa:** disinstalla l'app da Impostazioni Android, App, VO2max Lab, Disinstalla. Cosi' azzeri il database Room e tutte le preferenze DataStore. Il backup Android e il trasferimento fra dispositivi sono disattivati per l'app, quindi non ne resta una copia in un backup Google Drive o su un altro telefono.
- **Dati in Health Connect:** quanto eventualmente scritto in Health Connect (il V̇O2max dei test Cooper di corsa del profilo segnato come te) resta in Health Connect dopo la disinstallazione, perche' Health Connect e' un'app separata. Gestiscili dall'app Health Connect.

Non abbiamo server, ne' backup, ne' log, ne' ticket di supporto contenenti i tuoi dati. Non c'e' nulla a cui inoltrare una richiesta di cancellazione.

---

## 9. I tuoi diritti (GDPR e Codice Privacy)

Anche se non trattiamo dati personali su nessun server, conservi i diritti garantiti dal Regolamento UE 2016/679 (GDPR) e dal Codice in materia di protezione dei dati personali (D.Lgs. 196/2003 e successive modifiche):

- **Diritto di accesso:** esercitabile tramite lo storico in-app e le funzioni di esportazione (pianificate per una versione futura; nel frattempo, contattaci).
- **Diritto di rettifica:** modifica il profilo nell'app.
- **Diritto alla cancellazione:** elimina il profilo o disinstalla l'app.
- **Diritto alla portabilita':** funzione di export pianificata; nel frattempo, scrivici via email.
- **Diritto di opposizione e limitazione:** non c'e' alcun trattamento off-device a cui opporsi; il trattamento on-device e' interamente sotto il tuo controllo.
- **Diritto di reclamo:** al Garante per la protezione dei dati personali (`https://www.garanteprivacy.it`) o all'autorita' di protezione dati competente.

Per esercitare uno di questi diritti scrivi a **scanufe@fescacomit.com**. Rispondiamo entro 30 giorni come previsto dall'articolo 12 GDPR.

---

## 10. Sicurezza

I dati risiedono nello storage privato dell'app sul tuo telefono, isolato da Android dalle altre app. Ci appoggiamo alla cifratura full-disk del dispositivo (default da Android 10) per la protezione at-rest. Non implementiamo un passcode in-app o un blocco biometrico; se condividi il dispositivo, valuta le funzioni di blocco per app del launcher o l'App Lock di Android 14+.

Se scopri un problema di sicurezza che riguarda l'app, scrivi a **scanufe@fescacomit.com** con `[security]` nell'oggetto. Puntiamo a una prima risposta entro 5 giorni lavorativi.

---

## 11. Modifiche alla presente informativa

Aggiorniamo questa Privacy Policy quando l'app introduce una funzionalita' che cambia in modo sostanziale il trattamento dei dati (per esempio, una sincronizzazione cloud opt-in che oggi non esiste). Quando lo facciamo:

- La data `Ultimo aggiornamento` in alto cambia.
- Per modifiche non banali mostriamo un avviso in-app al primo lancio successivo e chiediamo di prenderne atto prima di proseguire.
- Le versioni precedenti restano disponibili nello storico commit del repository GitHub all'indirizzo `https://github.com/FESCACOM-IT-SRL/vo2max-lab-docs`.

Se una modifica futura peggiorasse la tua privacy rispetto alla versione che hai accettato in origine, richiederemo un consenso esplicito.

---

## 12. Disclaimer (medico)

VO2max Lab e' uno strumento di autovalutazione del fitness. Non e' un dispositivo medico e non diagnostica, non cura, non previene alcuna patologia. I test a sforzo massimale come Cooper e il 4x4 norvegese comportano rischi cardiovascolari; consulta un medico prima di eseguirli, soprattutto se hai piu' di 35 anni, sei sedentario o hai una patologia cardiaca, polmonare o metabolica nota.

Questo disclaimer non incide sui tuoi diritti previsti dalla presente informativa; e' incluso per completezza.

---

## 13. Contatti

**Email:** [scanufe@fescacomit.com](mailto:scanufe@fescacomit.com)
**Indirizzo postale:** FESCACOM IT SRL, Rue du Président 71, 1000 Brussels, Belgium

Per richieste relative alla privacy, includi `[privacy]` nell'oggetto cosi' la indirizziamo correttamente.
