<details open>
<summary><b>EN English</b></summary>

<p align="center">
  <img src="readme-images/icon.png" width="128" height="128" alt="Volume Boost App icon">
</p>

<h1 align="center">Volume Boost App</h1>

<p align="center">
  Android app that amplifies media volume beyond 100% using <code>LoudnessEnhancer</code>.
</p>

## Screenshots

<div align="center">

| | |
|---|---|
| [<img src="readme-images/main.png" width="320" alt="Main screen">](readme-images/main.png) | [<img src="readme-images/boost-enabled.png" width="320" alt="Boost enabled">](readme-images/boost-enabled.png) |
| Main screen (boost off) | Boost enabled (+14 dB) |
| [<img src="readme-images/settings.png" width="320" alt="Settings">](readme-images/settings.png) | [<img src="readme-images/notification.png" width="320" alt="Notification">](readme-images/notification.png) |
| Settings: theme, language, maximum boost, notifications | Notification with classic controls |

</div>

## How the boost works

An `AudioEffect` such as `LoudnessEnhancer` is created against an **audio session id**. The boost level is chosen in **decibel** (slider from 0 up to a user-configurable maximum, default **20 dB**, up to **75 dB**). Gain is applied as millibels (`dB × 100`) via `LoudnessEnhancer.setTargetGain`.

While boost is on, the foreground service attaches a `LoudnessEnhancer` from up to **three sources** and combines them so that every player is boosted **exactly once**. `VolumeBoostManager` keeps a `session id → LoudnessEnhancer` map and re-applies the slider level to every attached session.

In **Settings** you can choose which shade notifications to show (either, both, or neither):

- **Classic controls** (default **on**) — RemoteViews with enable checkbox, progress bar, and −1 / +1 dB buttons (`notification_boost.xml`). Android RemoteViews cannot host an interactive SeekBar.
- **Media seek bar** (default **off**) — MediaStyle scrubber like YouTube/Spotify; position maps to boost dB.

If boost is on and both are off, Android still requires a minimal ongoing foreground notification.

### The three sources

#### 1. Global session `0` — immediate

Session id `0` historically meant “the global output mix”. As soon as boost is turned on, a `LoudnessEnhancer` is attached to it, so on builds that still honour it **any audio that starts later is already boosted**, with no delay. The API is deprecated and support varies:

- **MIUI 14** honours it: the audio policy moves global effects to the output that is playing music (`moveEffects session 0` in the log), so YouTube is boosted at once. Players on another output (VLC) are not reached.
- **LineageOS 20** ignores it on its own: measured **0 dB**.

That is why session 0 is only the first layer: sources 2 and 3 find the players it misses.

#### 2. Player broadcasts — players that announce themselves

Compliant players (VLC, some music players) announce the session they are about to use with `AudioEffect.ACTION_OPEN_AUDIO_EFFECT_CONTROL_SESSION` and release it with `ACTION_CLOSE_AUDIO_EFFECT_CONTROL_SESSION`. `VolumeBoostService` listens with an exported runtime `BroadcastReceiver` (`RECEIVER_EXPORTED`, required on Android 13+) and attaches an enhancer to `EXTRA_AUDIO_SESSION`. No root and no permission needed.

#### 3. Session discovery — every other player

YouTube, Deezer, browsers and many others never send that broadcast, and Android hides other apps' session ids (`AudioPlaybackConfiguration` reports `0`). But any app can attach an effect to another app's session if it knows the id, so the app only has to find the ids. **Settings → Session detection** shows which method is active:

1. **Root.** `AudioSessionDiscovery` runs `dumpsys media.audio_flinger` in a single long-lived `su` shell (no Magisk toast every few seconds) and keeps output tracks with usage **MEDIA**. It rescans when playback starts/stops and every 2 s. Exact: it knows which tracks are media.
2. **Audio detection — no root, one tap.** Needs the `RECORD_AUDIO` runtime permission; the app explains why and recommends **“While using the app”** (an “Only this time” grant is revoked when the app closes). The microphone is never opened and Android shows no privacy indicator. `VisualizerSessionScanner`:
   - knows where to look: AudioFlinger allocates session ids from one sequential counter (9, 17, 25, … step 8) and `AudioManager.generateAudioSessionId()` returns the next one, so every existing session is below it;
   - meters candidates with a `Visualizer` each, in batches of up to 64 for 250 ms: only sessions with audio flowing report a peak level. Order: sessions already attached, the 128 newest ids (a player that just started), then the next 384 ids of a deep pass over older ids (a player created long ago, e.g. resumed), continued by the following scans;
   - runs when playback changes (300 ms after), not on a timer, and retries with backoff (1.5 s … 30 s) while a media player is still not found. It waits while a ringtone, alarm or notification plays, so they are not boosted by mistake;
   - copes with builds that refuse to enable some meters (MIUI): they are retried once in smaller batches, and no metering error can stop the service.

   Silent sessions stay attached (they may only be paused); the 8 most recently heard are kept.

### Combining them: one boost per player

A player must not get both the global enhancer and its own: measured on LineageOS, once a track goes through a session effect chain its audio also passes the session 0 chain, so **+10 dB became +20 dB**. With a maximum of 75 dB that would be dangerous for ears and speakers. How session 0 is combined with real sessions depends on what the app can measure (`VolumeBoostManager.GlobalMode`):

| Session detection | Session 0 | Each real session |
|---|---|---|
| Root | Off | Full boost (root finds every media track) |
| Audio detection | **Always on** | **Measured:** 0 dB if session 0 already boosts it, full boost if not |
| None (no root, no permission) | Only while no real session is attached | Full boost |

The measurement uses the same scan. With each batch the scanner also meters the **output mix** (a `Visualizer` on session 0, created after the global enhancer, so it reads the boosted mix) and compares it with each session it hears:

- mix louder than the session by **at least half the boost** (capped at 3 dB, so a limiter squeezing loud audio still counts) → session 0 already boosts it → its own enhancer stays at **0 dB**;
- otherwise (same level, or far quieter because the player is on another output) → full boost;
- mix not measurable → treated as already boosted. A missing boost is safer than a doubled one.

A covered session keeps an **enabled enhancer at 0 dB** rather than none: on LineageOS session 0 reaches a track only while that track has a session effect chain. A session announced by broadcast also starts at 0 dB and gets its gain at the next scan, a fraction of a second after it starts playing. Every scan measures attached sessions again, because coverage can change: MIUI moves the global effect to whichever output is playing music.

### What happens when you press play

| Phone | Player | Result |
|---|---|---|
| MIUI 14 | YouTube (deep-buffer output) | Boosted **immediately** by session 0; the scan then measures it as covered and leaves its enhancer at 0 dB |
| MIUI 14 | VLC (another output) | Session 0 does not reach it; the scan measures it as not covered and gives it the full boost ~0.5 s after it starts |
| LineageOS 20 | Any | Session 0 alone does nothing; the player is found in ~1 s (also with the screen off) and boosted once |
| Rooted | Any | Found by the AudioFlinger dump within ~2 s; session 0 not used |

> Measured on MIUI 14 (Xiaomi Redmi Note 12, boost +33 dB): YouTube sessions read **+3.8 … +17.7 dB** louder in the mix than in the session → covered; a session on another output read **−41 dB** → full boost. On LineageOS 20 (Redmi Note 9 Pro): a +10 dB setting measured exactly **+10.0 dB**, and a player whose session was ~1200 ids old was found by the third scan, ~25 s after it resumed.

## Features
- Boost slider in dB (0 … max), max configurable 20–75 dB (default 20)
- Display as `+15 dB` (not percent)
- Attach strategies: global session 0 (immediate where honoured), player broadcasts, session discovery via root or audio detection (works without root and without a computer); each player is boosted once
- Boost can be enabled before or during playback
- Notifications (Settings): classic controls and/or media seek bar — defaults **classic on**, **media off**
- Theme (Settings): light / dark — default **dark**
- Language (Settings): English / Italian — default **English**
- Foreground service keeps boost active in background

## Build
```bash
./gradlew :app:assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```


---

## License

Copyright (C) 2026 Luigi De Paola

Volume Boost App is free software: you can redistribute it and/or modify it under the terms of the GNU General Public License v3.0 (GPL-3.0).

</details>

<details>
<summary><b>IT Italiano</b></summary>

<p align="center">
  <img src="readme-images/icon.png" width="128" height="128" alt="Icona Volume Boost App">
</p>

<h1 align="center">Volume Boost App</h1>

<p align="center">
  App Android che amplifica il volume multimediale oltre il 100% utilizzando <code>LoudnessEnhancer</code>.
</p>

## Schermate

<div align="center">

| | |
|---|---|
| [<img src="readme-images/main.png" width="320" alt="Schermata principale">](readme-images/main.png) | [<img src="readme-images/boost-enabled.png" width="320" alt="Boost attivo">](readme-images/boost-enabled.png) |
| Schermata principale (boost disattivato) | Boost attivo (+14 dB) |
| [<img src="readme-images/settings.png" width="320" alt="Impostazioni">](readme-images/settings.png) | [<img src="readme-images/notification.png" width="320" alt="Notifica">](readme-images/notification.png) |
| Impostazioni: tema, lingua, boost massimo, notifiche | Notifica con i controlli classici |

</div>

## Come funziona l'amplificazione

Un `AudioEffect` come `LoudnessEnhancer` viene creato su un **audio session id**. Il livello di boost è espresso in **decibel** (slider da 0 fino a un massimo configurabile dall'utente, predefinito **20 dB**, fino a **75 dB**). Il guadagno viene applicato in millibel (`dB × 100`) tramite `LoudnessEnhancer.setTargetGain`.

Mentre il boost è attivo, il servizio in foreground collega un `LoudnessEnhancer` da un massimo di **tre fonti** e le combina in modo che ogni player venga amplificato **una sola volta**. `VolumeBoostManager` mantiene una mappa `session id → LoudnessEnhancer` e riapplica il livello dello slider a ogni sessione collegata.

In **Impostazioni** puoi scegliere quali tipi di notifica ombreggiata mostrare (una, entrambe o nessuna):

- **Controlli classici** (predefinito **attivo**) — RemoteViews con casella di abilitazione, barra di avanzamento e pulsanti −1 / +1 dB (`notification_boost.xml`). Le RemoteViews di Android non possono ospitare una SeekBar interattiva.
- **Barra di avanzamento multimediale** (predefinito **disattivata**) — Cursore in stile MediaStyle come YouTube/Spotify; la posizione corrisponde ai dB di boost.

Se il boost è attivo ed entrambe sono disattivate, Android richiede comunque una notifica foreground minima.

### Le tre fonti

#### 1. Sessione globale `0` — immediata

L'id di sessione `0` storicamente indicava "il mix di output globale". Appena si attiva il boost, le viene collegato un `LoudnessEnhancer`: sulle build che la rispettano ancora, **qualunque audio parta dopo è già amplificato**, senza ritardo. L'API è deprecata e il supporto varia:

- **MIUI 14** la rispetta: l'audio policy sposta gli effetti globali sull'uscita che sta riproducendo musica (`moveEffects session 0` nel log), quindi YouTube viene amplificato subito. I player su un'altra uscita (VLC) non vengono raggiunti.
- **LineageOS 20** da sola la ignora: misurati **0 dB**.

Per questo la sessione 0 è solo il primo livello: le fonti 2 e 3 trovano i player che non raggiunge.

#### 2. Broadcast dei player — i player che si annunciano

I player conformi (VLC, alcuni lettori musicali) annunciano la sessione che stanno per usare con `AudioEffect.ACTION_OPEN_AUDIO_EFFECT_CONTROL_SESSION` e la rilasciano con `ACTION_CLOSE_AUDIO_EFFECT_CONTROL_SESSION`. `VolumeBoostService` li ascolta con un `BroadcastReceiver` registrato a runtime ed esportato (`RECEIVER_EXPORTED`, richiesto da Android 13+) e collega un enhancer a `EXTRA_AUDIO_SESSION`. Non servono root né permessi.

#### 3. Individuazione delle sessioni — tutti gli altri player

YouTube, Deezer, i browser e molte altre app non inviano mai quel broadcast, e Android nasconde gli id di sessione delle altre app (`AudioPlaybackConfiguration` riporta `0`). Però qualunque app può collegare un effetto alla sessione di un'altra app se ne conosce l'id, quindi all'app basta trovare gli id. **Impostazioni → Rilevamento sessioni** mostra quale metodo è attivo:

1. **Root.** `AudioSessionDiscovery` esegue `dumpsys media.audio_flinger` in un'unica shell `su` persistente (niente toast di Magisk ogni pochi secondi) e tiene le tracce di output con uso **MEDIA**. Riesegue la scansione all'avvio/arresto della riproduzione e ogni 2 s. È esatto: sa quali tracce sono multimediali.
2. **Rilevamento audio — senza root, con un tocco.** Richiede il permesso runtime `RECORD_AUDIO`; l'app spiega il perché e consiglia **"Mentre usi l'app"** ("Solo questa volta" viene revocato quando l'app si chiude). Il microfono non viene mai aperto e Android non mostra l'indicatore della privacy. `VisualizerSessionScanner`:
   - sa dove cercare: AudioFlinger assegna gli id di sessione da un unico contatore sequenziale (9, 17, 25, … passo 8) e `AudioManager.generateAudioSessionId()` restituisce il successivo, quindi tutte le sessioni esistenti sono sotto quel valore;
   - misura i candidati con un `Visualizer` ciascuno, a lotti di massimo 64 per 250 ms: solo le sessioni in cui passa audio riportano un livello di picco. Ordine: sessioni già collegate, i 128 id più recenti (un player appena avviato), poi i successivi 384 id di una ricerca profonda sugli id più vecchi (un player creato molto tempo prima, ad es. ripreso dalla pausa), proseguita dalle scansioni seguenti;
   - parte quando cambia la riproduzione (dopo 300 ms), non a intervalli fissi, e ritenta con attese crescenti (1,5 s … 30 s) finché un player multimediale non viene trovato. Aspetta mentre suonano suoneria, sveglia o notifiche, per non amplificarle per errore;
   - regge le build che rifiutano di attivare alcuni misuratori (MIUI): vengono ritentati una volta in lotti più piccoli, e nessun errore di misura può fermare il servizio.

   Le sessioni silenziose restano collegate (potrebbero essere solo in pausa); vengono tenute le 8 sentite più di recente.

### Come si combinano: un solo boost per player

Un player non deve ricevere sia l'enhancer globale sia il proprio: misurato su LineageOS, quando una traccia passa per una catena di effetti di sessione il suo audio attraversa anche la catena della sessione 0, e **+10 dB diventavano +20 dB**. Con un massimo di 75 dB sarebbe pericoloso per l'udito e per gli altoparlanti. Il modo in cui la sessione 0 si combina con le sessioni reali dipende da cosa l'app può misurare (`VolumeBoostManager.GlobalMode`):

| Rilevamento sessioni | Sessione 0 | Ogni sessione reale |
|---|---|---|
| Root | Spenta | Boost pieno (il root trova ogni traccia multimediale) |
| Rilevamento audio | **Sempre attiva** | **Misurata:** 0 dB se la sessione 0 la amplifica già, boost pieno se no |
| Nessuno (niente root, nessun permesso) | Solo finché non è collegata nessuna sessione reale | Boost pieno |

La misura sfrutta la stessa scansione. A ogni lotto lo scanner misura anche il **mix in uscita** (un `Visualizer` sulla sessione 0, creato dopo l'enhancer globale, quindi legge il mix già amplificato) e lo confronta con ogni sessione che sente:

- mix più forte della sessione di **almeno metà del boost** (al massimo 3 dB, così conta anche quando un limitatore comprime l'audio forte) → la sessione 0 la amplifica già → il suo enhancer resta a **0 dB**;
- altrimenti (stesso livello, o molto più basso perché il player è su un'altra uscita) → boost pieno;
- mix non misurabile → considerata già amplificata. Meglio un boost mancante che uno doppio.

Una sessione coperta mantiene un **enhancer attivo a 0 dB** invece di nessuno: su LineageOS la sessione 0 raggiunge una traccia solo finché quella traccia ha una catena di effetti di sessione. Anche una sessione annunciata via broadcast parte a 0 dB e riceve il suo guadagno alla scansione successiva, una frazione di secondo dopo l'avvio della riproduzione. Ogni scansione rimisura le sessioni collegate, perché la copertura può cambiare: MIUI sposta l'effetto globale sull'uscita che sta riproducendo musica.

### Cosa succede quando premi play

| Telefono | Player | Risultato |
|---|---|---|
| MIUI 14 | YouTube (uscita deep buffer) | Amplificato **subito** dalla sessione 0; la scansione lo misura poi come coperto e lascia il suo enhancer a 0 dB |
| MIUI 14 | VLC (un'altra uscita) | La sessione 0 non lo raggiunge; la scansione lo misura come non coperto e gli dà il boost pieno ~0,5 s dopo l'avvio |
| LineageOS 20 | Qualsiasi | La sessione 0 da sola non fa nulla; il player viene trovato in ~1 s (anche a schermo spento) e amplificato una volta |
| Con root | Qualsiasi | Trovato dal dump di AudioFlinger entro ~2 s; la sessione 0 non viene usata |

> Misurato su MIUI 14 (Xiaomi Redmi Note 12, boost +33 dB): le sessioni di YouTube risultavano **+3,8 … +17,7 dB** più forti nel mix che nella sessione → coperte; una sessione su un'altra uscita risultava a **−41 dB** → boost pieno. Su LineageOS 20 (Redmi Note 9 Pro): un'impostazione di +10 dB misurava esattamente **+10,0 dB**, e un player con una sessione vecchia di ~1200 id è stato trovato alla terza scansione, ~25 s dopo la ripresa.

## Funzionalità
- Slider del boost in dB (0 … max), max configurabile 20–75 dB (predefinito 20)
- Visualizzazione come `+15 dB` (non in percentuale)
- Strategie di collegamento: sessione globale 0 (immediata dove rispettata), broadcast dei player, individuazione delle sessioni tramite root o rilevamento audio (funziona senza root e senza computer); ogni player viene amplificato una sola volta
- Il boost può essere attivato prima o durante la riproduzione
- Notifiche (Impostazioni): controlli classici e/o barra multimediale — predefiniti **classici attivi**, **multimediale disattivata**
- Tema (Impostazioni): chiaro / scuro — predefinito **scuro**
- Lingua (Impostazioni): inglese / italiano — predefinito **inglese**
- Servizio in foreground che mantiene il boost attivo in background

## Build
```bash
./gradlew :app:assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```


---

## Licenza

Copyright (C) 2026 Luigi De Paola

Volume Boost App è software libero: puoi redistribuirlo e/o modificarlo secondo i termini della GNU General Public License v3.0 (GPL-3.0).

</details>
