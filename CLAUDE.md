# CLAUDE.md — FlowMind

Projectrichtlijnen voor Claude Code in deze repository. De algemene
configuratie staat in `C:\Users\Tarik\.codex\CLAUDE.md`; dit bestand gaat
alleen over FlowMind.

## Wat is dit project?

**FlowMind** (`nl.polatinos.flowmind`) — een Homey SDK v3 app die een
AI-assistent op de Homey Pro zelf draait. Chat-UI in de app-instellingen;
de AI leest het systeem uit, stuurt apparaten aan, bouwt/bewerkt (advanced)
flows, onthoudt feiten en leest Insights-historie. Twee flow-actionkaarten
(`ai_do`, `ai_ask`) laten flows zelf de AI aanroepen.

- **Repo:** https://github.com/polatinos/flowmind (default branch `main`)
- **Doel:** publicatie in de Homey App Store

## Commands

```bash
npm ci                                  # dependencies (lockfile!)
npx homey app validate --level publish  # ALTIJD draaien vóór commit
npx homey app run --remote              # tijdelijk op de Homey (logs in terminal)
npx homey app install                   # permanent installeren
```

`app run` **zonder** `--remote` draait de app in een Docker-container op deze
machine; zonder draaiende Docker faalt dat. Met `--remote` draait hij op de
Homey zelf — dat is ook eerlijker om te testen. Remote-mode doet **geen
hot-reload**: na elke codewijziging het proces stoppen en opnieuw starten.
Eerste keer: `npx homey select --name "Homey Pro van Tarik"` (de CLI vraagt
anders interactief, wat in een agent-sessie vastloopt).

Gebruik bij installeren een recente CLI: `npx -y homey@latest app install`.
Een kale `npx homey` pakte op 2026-12-13 een oude kopie uit de npx-cache
(4.4.0). Die liep op de Pro (firmware 13.6.0) vast op "× Missing File", een
melding van de Homey zelf. Direct daarna installeerde 4.6.4 hetzelfde pakket
zonder problemen. Dat is één keer geprobeerd, dus nog niet hard bewezen.

Er zijn geen unit tests; verifieer met `node --check <file>`, de validate
hierboven, en waar mogelijk een echte API-call. Zonder key werkt geen enkele
provider meer, dus voor een echte chat is een key nodig. Op kantoor staat
Tariks Anthropic-key.

Losse onderdelen kun je testen zonder de Homey-runtime: `HomeyContext` werkt
met een nep-`homey` (`{ settings: { get: () => null } }`) en een `api` van
`HomeyAPI.createLocalAPI` met de kantoor- of thuissleutel. `WebTerminal` draait
lokaal met een nep-app. `app.js` laadt als je `require('homey')` onderschept
via `Module._load`. Zo is v0.7.0 getest.

## Architectuur (kort)

```
app.json               Manifest: api-routes, flow-kaarten, permissions
app.js                 App-init, settings, chat-entrypoint, flow-card listeners
api.js                 Web-API handlers (/config, /chat, /memories)
settings/index.html    Chat-UI + instellingen (i18n via data-i18n + Homey.__)
locales/en.json, nl.json  Alle UI-teksten (EN = basis, NL = vertaling)
lib/
  webTerminal.js       LAN-webserver (poort 8737): fullscreen desktop-terminal + eigen page-HTML
  HomeyContext.js      Homey Web API wrapper + ALLE tool-uitvoering + memory/backups
  tools.js             Provider-neutrale tooldefinities (24 tools)
  flowNormalize.js     Leesbare card-keys → UUID's voor advanced flows
  http.js              Dependency-vrije http/https JSON-client
  llm/index.js         Providerkeuze + tool-use loop + memory-injectie in prompt
  llm/{anthropic,openai,gemini}.js  Per provider; openai.js dient ook Zen/compatible
  llm/systemPrompt.js  Systemprompt met exacte flow-structuren
```

## Kritieke lessen (NIET opnieuw ontdekken)

### OpenCode Zen (sinds v0.7.0 niet meer de default)
- Base URL `https://opencode.ai/zen/v1`. FlowMind praat alleen
  `/chat/completions`. Zen serveert GPT, Grok en Muse via `/responses`, Claude
  via `/messages` en Gemini via `/models`. Alleen modellen op
  `/chat/completions` (Kimi, GLM, Qwen, DeepSeek, MiniMax, Mistral) horen dus in
  de lijst.
- Model-ID's zijn **kaal**: `kimi-k3`. Het `opencode/`-prefix uit de docs
  wordt door de API geweigerd ("Model not supported").
- **Gratis zonder sleutel werkt NIET meer** (vastgesteld 2026-10-01). Elk gratis
  model geeft `403 FreeTierError: "free tier can only be used from within
  OpenCode"`. Buiten OpenCode's eigen client is alleen een betaalde Zen-sleutel
  nog mogelijk. Niet omzeilen door OpenCode na te bootsen (User-Agent e.d.):
  dat gaat tegen hun regels in.
- Daarom is de default sinds v0.7.0 **Anthropic**. Zen vraagt een sleutel, en
  de "gratis"-teksten zijn weg. Bestaande installaties met `provider: 'zen'`
  krijgen zonder key een duidelijke "No API key"-fout.
- Modellenlijst live checken: `GET https://opencode.ai/zen/v1/models`.

### Modellen veranderen sneller dan deze app (stand 2026-10-07)
- **OpenAI GPT-6 doet tool calls alleen nog via de Responses API.** 6.1 Sol
  weigert ze op Chat Completions, Sol en Luna alleen met
  `reasoning_effort: none`. `openai.js` spreekt Chat Completions, dus de
  default is `gpt-5.5`. Een Responses-pad bouwen is werk voor als iemand
  OpenAI echt gebruikt (nooit getest zonder key).
- **Gemini 2.5 stopt in oktober 2026.** De default is `gemini-3.8-flash`.
  Gemini 3 zet een `thoughtSignature` op functionCall-parts. `gemini.js` echoot
  de parts letterlijk terug; zonder die signature weigert de volgende request.
- Geen van beide is live getest: er is geen OpenAI- of Gemini-key. Controleer
  de lijsten in `lib/llm/index.js` bij elke release.

### Providers
- **Anthropic eist strikt alternerende user/assistant-rollen.** anthropic.js
  voegt opeenvolgende gelijke rollen samen — weghalen breekt de chat na één
  mislukte beurt.
- `http.js` ondersteunt bewust ook `http://` (Ollama op LAN). Niet
  "opschonen" naar https-only.
- `homey-api` staat via de lockfile op **3.17.3**; 3.19+ eist Node ≥ 24. De
  Homey Pro thuis draait sinds firmware 13.5.1 wél Node 24 (gezien 2026-10-03).
  Maar FlowMind belooft `compatibility >=8.1.4`, dus gebruikers op oudere
  firmware vallen dan om. Niet blind updaten.
- **Een Homey-sleutel mag nooit in een AI-sleutelveld belanden.** Die gaat bij
  elke chat mee naar de provider. Sinds v0.6.1 weigert `saveConfig` waarden met
  de vorm `uuid:uuid:hex`, en elk sleutelveld heeft een eigen wisknop, omdat een
  leeg veld "behouden" betekent. Geef een nieuw sleutelveld dezelfde check en
  dezelfde knop.

### Twee Homeys: thuis (Pro) en kantoor (Self-Hosted Server)
- Kantoor = Homey Self-Hosted Server op `home-kantoor` (192.168.68.106). De
  lokale API draait daar op poort **4859**, niet op 80. `getLocalAddress()`
  geeft het adres mét poort, dus de API-sleutel-route werkt ongewijzigd.
- Testen kan op kantoor rustiger: weinig apparaten en geen SOS-flow. Installeren
  met `npx homey select --name "Homey Self-Hosted Server"`. **Zet de CLI terug
  op "Homey Pro van Tarik"** voordat je thuis installeert.
- De Homey-koppeling in Claude (MCP) ziet alleen de Pro.
- **`homey app install` werkt alleen op hetzelfde LAN** ("seems to be offline.
  Are you sure you're in the same local network?"). Op afstand installeren kan
  niet via de CLI. Lezen via de cloud (MCP) kan wél.
- **Op afstand de API van thuis:** de thuis-API-sleutel werkt ook via de
  cloud-relay, met `address: 'https://<homeyId>.connect.athom.com'`. Gebruik
  het LAN-adres `192.168.68.130` nooit als Tarik niet thuis is: kantoor (en
  vakantieadressen) gebruiken hetzelfde 192.168.68.0/24-bereik. De MCP-koppeling
  kan flows lezen, maar krijgt "Missing Scopes" bij aanmaken.
- **Apps installeren via de cloud-relay kan niet.** `POST /api/manager/devkit/`
  (wat `homey app install` doet) geeft via `connect.athom.com` een 400. App
  Store-apps installeren met `apps.installFromAppStore` werkt wel.
- **Thuis krijgt de pc geen ARP-antwoord van de Homey Pro** (sinds ±oktober
  2026; in juli werkte het LAN nog).
  - Beide zitten op "PolatinosTP": een Deco M9 Plus-mesh, achter een tweede
    router (192.168.1.1).
  - De pc bereikt ±35 andere apparaten thuis. De Homey vindt hij ook niet via
    mDNS (`homey-<id>.local`).
  - Kent de pc het MAC-adres zelf, dan werkt alles wel: ping, HTTP en
    `homey app install`, bewezen op 2026-12-13.
  - Oplossing: een vaste ARP-regel, als administrator:
    `netsh interface ipv4 add neighbors interface=4 address=192.168.68.130 neighbor=90-13-da-ab-26-a2`.
    Interface 4 is de wifi van deze pc. De regel blijft na een herstart
    staan, maar klopt alleen zolang de Homey .130 houdt.
  - Waarom de ARP-vraag niet aankomt of niet beantwoord wordt, is niet
    bekend.
- **Cloud-apps nooit met Tariks hoofdaccount op een Homey** (2026-10-07). Dat
  account ziet thuis én kantoor. Op kantoor koppelde het daardoor de Eufy-camera
  "Entree" van thuis (twee camera's met dezelfde naam), en via SwitchBot zou
  het bij het voordeurslot thuis kunnen. Kantoor logt nu bij Eufy en SwitchBot
  in als `admin@nuvrachtwagen.nl`. **SwitchBot geeft via zijn API alleen scènes
  door die het ingelogde account zelf bezit**: wie lid is van een huis, ook als
  Admin, ziet ze niet. Scènes die een lid maakt, komen bij de eigenaar terecht.
  Daarom is kantoor een eigen huis van admin@ geworden.
- **Geheugen van een Homey diagnosticeren:** Insights heeft per app
  `homey:manager:apps:<appId>-mem` en voor de kern `homey:manager:system:memory`
  (7 dagen, per uur). `system.getMemoryInfo().types` geeft per proces het
  eigen geheugen. `app.usage.mem` is RSS en telt gedeeld geheugen dubbel. De
  Pro thuis (2 GB) loopt vol door het aantal apps, niet door één app.
- **Zigbee op kantoor loopt via een Homey Bridge.** Doen Zigbee-apparaten
  niets, kijk dan eerst naar `zigbee.getState().zigbee_ready`. De apparaten
  blijven ook bij een platte Zigbee "beschikbaar" heten. Na een herstart kan hij
  lang op `FLASH_FIRMWARE` blijven staan (2026-10-20: ±35 min): wacht dat af,
  en haal de Bridge niet nogmaals van de stroom. Nooit Zigbee resetten (dan
  moet alles opnieuw gekoppeld worden). `system.getInfo().uptime` is op SHS de
  uptime van de host, niet die van Homey.

### Homey App Store
- **"Homey" mag niet in de appnaam** (Athom-richtlijn). Vandaar FlowMind.
- **Het app-ID kan na publicatie nooit meer wijzigen.**
- `homey:manager:api` permissie ⇒ langere review (bekend, geaccepteerd).
- Versie bumpen in **app.json én package.json** (moeten gelijk lopen).

### Flow-kaarten
- Actionkaarten mét `tokens` (zoals `ai_ask`) zijn **alleen zichtbaar in
  Advanced Flows** — daarom bestaat `ai_do` (zonder token) apart.
- Flow-runlisteners hebben een krap tijdsbudget: flow-runs gaan door
  `_runFromFlow()` met `maxSteps: 6` en een `[flow]`-prefix zodat de
  systemprompt bevestigingsvragen overslaat.
- **Autocomplete-argumenten** (bv. `user` van `push_text`): sinds v0.3.1 lost
  de tool `search_flow_card_autocomplete` deze op via
  `api.flow.getFlowCardAutocomplete({ id, type, name, query })`; het gekozen
  resultaat-object gaat integraal als argumentwaarde de kaart in. Zonder deze
  tool koos het model verkeerde kaarten (les uit test 4/5).
- **Push ≠ tijdlijn:** een melding op de telefoon is
  `homey:manager:mobile:push_text`; `notifications:create_notification` is
  alleen de tijdlijn. Staat ook in de systemprompt.
- **Advanced flow handmatig startbaar** ⇒ een `start`-kaart (type `start`),
  niet `programmatic_trigger` — anders "Advanced Flow Is Not triggerable".

### Flows aanmaken kan NIET met het app-token (opgelost in v0.3.0)
- `createFlow` faalt met **"Missing Scopes"**. Lezen van flows en apparaten
  aansturen werkt wél. Dit is een bewuste beperking van Athom, geen bug:
  de scopes die een app (en elke OAuth-client) krijgt kennen alleen
  `homey.flow.readonly` en `homey.flow.start`.
- **Oplossing (gebouwd in v0.3.0):** een optionele "Homey API-sleutel"-setting
  (`homeyApiKey`). De gebruiker maakt de sleutel op de Homey Pro zelf
  (my.homey.app → Instellingen → Systeem → API-sleutels); die kent wél de
  ouder-scope `homey.flow`. Als de sleutel gezet is gebruikt `HomeyContext`
  `HomeyAPI.createLocalAPI({ address, token })` voor álles (adres komt van
  `homey.cloud.getLocalAddress()`); mislukt dat, dan valt hij terug op
  `createAppAPI` zodat chat en apparaatbediening blijven werken
  (`apiMode`: 'local' | 'app'). Bij Missing Scopes in app-modus verrijkt
  `executeTool` de fout met de sleutel-instructie; de systemprompt zegt er
  expliciet bij dat de sleutel de énige route is, zodat het model geen
  workarounds gaat verzinnen.
- Route op 2026-07-21 twee keer onafhankelijk live geverifieerd (connect →
  createFlow → delete slaagde met de sleutel).
- Niet opnieuw proberen op te lossen met permissies in `app.json`: de complete
  lijst kent maar dertien permissies en `homey:manager:api` is de enige
  relevante.
- Minimale scopes nog onbekend — getest met een full-access sleutel.
  Verwachting (nog verifiëren met een smallere sleutel): `homey.flow` +
  `homey.device` + `homey.zone` + `homey.insights` + `homey.mood`.

### Desktop: settings-modal is ~330px → eigen webterminal (v0.5.0)
- my.homey.app toont app-settings op desktop in een vaste smalle modal
  (±330px, cross-origin iframe) — daar is niets aan te doen vanuit de app.
  Op mobiel is dezelfde pagina fullscreen en prima.
- **Oplossing (het Magnus/HA-model, live getest):** de app draait zelf een
  http-server op poort **8737** (`lib/webTerminal.js`, Node `http`, bind
  0.0.0.0 — een Homey-app MAG een LAN-poort openen, bevestigd op de Homey
  Pro 2023). Fullscreen terminal op `http://<homey-ip>:8737/#token=…`.
- Beveiliging: random token (crypto, in settings `webTerminalToken`),
  timingSafeEqual-check, 403 zonder token; token wordt na laden uit de URL
  gepoetst (history.replaceState) en zit daarna in localStorage. Er gaan
  géén API-keys over deze poort — settings blijven in de Homey-modal. De rest
  van de beveiliging staat onder "Webterminal: het token is de huissleutel".
- Live stappen gaan hier via **polling**: `getChatJob` geeft bij `pending`
  ook `steps` terug (gebufferd op de job, cap 100). De settings-pagina
  gebruikt realtime `chatStep`-events; de webpagina kan dat niet.
- Toggle + kant-en-klare link staan in de settings-pagina
  (`webTerminalEnabled`); de pagina-HTML zit als template-string in
  webTerminal.js met eigen embedded EN/NL-strings (buiten de locales om).

### De instellingenpagina kapt requests af na 10 seconden
- Een `Homey.api()`-call vanuit de settings-pagina wordt door de Homey-app na
  ~10s geannuleerd ("Fetch request has been canceled"), terwijl de app gewoon
  doorwerkt. Een AI-beurt duurt 15-60s, dus dat haalt het nooit.
- Daarom is `/chat` een **wachtrij**: hij geeft direct een `jobId` terug en de
  pagina haalt het antwoord op via `GET /chat/:jobId`. Niet terugbouwen naar
  één synchrone request.

### homey-api: een methodenaam zegt niets over wat hij doet
- `api.apps.getAppStd()` leest géén logs. Het is
  `POST /app/:id/crashlog` en **verstuurt een diagnoserapport naar de
  app-ontwikkelaar** (2026-10-05 per ongeluk 5× gebeurd). App-logs op afstand
  uitlezen kan niet.
- Zoek vóór elke nieuwe methode `method`/`path` op in
  `node_modules/homey-api/assets/specifications/HomeyAPIV3Local.json`.
  POST/PUT/DELETE = geen leesactie.
- Om één flowkaart los te testen werken `api.flow.runFlowCardAction` en
  `runFlowCardCondition`. Die geven de echte fout of time-out van de app terug.
  Zo bleek een vastgelopen Govee-app (die nog "draaide") te herkennen.
- **`insights.getLogEntries` wil het volledige log-id** als `id`, zoals
  `homey:device:<id>:onoff`. Met het korte `ownerId` (`onoff`) geeft hij "Not
  Found: LogLocal with ID onoff", ook als de `uri` klopt. Bij alle 375 logs
  thuis gold id = `ownerUri:ownerId`.
- **Bij aan/uit-logs negeert Homey `resolution`.** Je krijgt de laatste 50
  wijzigingen, hoe oud ook, zelfs bij `lastHour`. Getal-logs respecteren hem
  wel. Een onbekende waarde geeft "Invalid Resolution".
- Sinds v0.7.1 geeft `list_insights_logs` het volledige id plus apparaat en
  zone. Een log-titel is alleen de meting ("Temperatuur"), dus zoeken op
  "woonkamer temperatuur" kon eerder nooit lukken. `get_insights_entries`
  zet de oude vorm (`uri` + kort id) om en geeft bij aan/uit-logs een `note`
  mee.

### Modellen sturen verkeerde typen mee
- `control_device.value` kan geen vast type hebben (boolean voor onoff, getal
  voor dim, string voor enums), dus modellen sturen `"false"` als tekst en
  Homey weigert dat. `coerceCapabilityValue()` in HomeyContext.js zet het om op
  basis van de echte capability-definitie. Elke nieuwe tool die vrije waarden
  aanneemt heeft dezelfde bescherming nodig.

### Geheugen & opslag (Homey Pro = beperkt)
- Limieten staan als constanten bovenin `HomeyContext.js`:
  `MEMORY_MAX_COUNT` 50 × max 500 tekens; prompt-injectie gebudgetteerd op
  `MEMORY_PROMPT_BUDGET` 4000 tekens (nieuwste eerst, rest via
  `list_memories`). Vol ⇒ `save_memory` geeft een error en het model moet
  eerst consolideren.
- Flow-backups: max 15 stuks én max ~300 KB totaal (`BACKUP_MAX_*`).
- Nieuwe opslag in settings? Altijd een count- én size-cap toevoegen.

### i18n
- Engels is de basistaal; alle UI-strings in `locales/en.json` + `nl.json`
  (keys moeten 1-op-1 gelijk zijn). Statische HTML via `data-i18n`,
  dynamische strings en placeholders via `Homey.__('settings.…')`.
- Geen hardcoded UI-teksten in settings/index.html zetten.

### Advanced flows
- Card-graph: keys mogen leesbaar zijn (`trigger1`); `flowNormalize.js`
  hermapt ze (incl. `input`-referenties `key::output`) naar UUID's.
- Device-card-ID's volgen `homey:device:<deviceId>:<cardId>` — altijd via
  `get_flow`/`list_flow_cards` opzoeken, nooit gokken (staat ook in de
  systemprompt).

### Verifieer tegen de API, niet tegen wat de assistent beweert

Elke testuitkomst is gecontroleerd **tegen de Homey API zelf**. Dat verschil
legde de stekker-bug bloot en had een vals succes ook opgemerkt. Twee lessen
die daaruit volgden:

- **Verzonnen device-UUID's.** Zonder echte ID's in de gesprekscontext verzint
  het model ze — en Homey slaat een advanced flow met onbekende device-kaarten
  gewoon op ("niet beschikbaar"), waarna hij stil niets doet en het model
  "Gedaan" meldt. Sinds v0.5.4 weigert `_assertDeviceCardsExist` onbekende
  device-ids bij elke flow create/update; de prompt eist ID's uit een
  tool-result van dít gesprek en verificatie vóór een succesclaim. De
  gesprekshistorie bevat alléén tekst, geen toolresultaten — dus dit kan in
  productie ook. Overweeg dezelfde bescherming voor andere id-parameters.
- **Capability-status bewijst geen fysieke verandering.** Bij optimistische
  cloud-drivers (getest met Govee, `com.govee.developer`) klapte de
  Homey-status netjes om terwijl de lamp niets deed. Insights liegen dan mee.
  De waarneming van de gebruiker wint altijd.
- Bij een vertraagde actie via een tijdelijke flow: meld expliciet "was 20s
  uit, staat nu weer aan", anders twijfelt de gebruiker.

**Openstaande tests:** 6 (`ai_do`/`ai_ask` flow-kaarten, risico: flow-timeout
bij `maxSteps: 6`), 7 (Insights via de chat; de tools zelf zijn in v0.7.1
tegen de thuis-API getest), 8 (Moods — `moods.setMood` nooit live
getest), `check_flows` via de chat thuis (de logica van v0.7.0 is wel tegen de
echte thuisdata gedraaid en vond verdwenen en onbereikbare apparaten; thuis
draait nog v0.5.4), de
flow-review thuis tegen `private/referentielijst-thuis-2026-10-01.md`, en de
minimale API-sleutel-scopes met een smallere sleutel. De chronologie van wat wél
getest is staat in `SESSIONS.md`.

### `run_script` is verwijderd in v0.5.5 — niet terugbouwen
- **Bewezen:** Node's `vm` is géén sandbox. Met exact de context-vorm uit
  `runScript` leverde zowel `homeyApi.constructor.constructor('return
  process')()` als `setTimeout.constructor('return process')()` het echte
  `process`; via `child_process` draaide een shell-commando. Wie de tool kan
  aanroepen heeft dus alles wat het app-proces heeft.
- **Bewezen:** de "10s timeout" deed niets. `Promise.race` kan synchrone code
  niet onderbreken — een busy loop van 3s liep gewoon af terwijl de timer van
  1s nooit vuurde. Een `while(true)` van het model bevriest het hele
  FlowMind-proces (chat, flow-kaarten, webterminal). `vm`'s eigen
  `{ timeout }` dóódt zoiets wél (getest: 1013ms) — maar lost de escape niet
  op, want `vm` is principieel geen beveiligingsgrens.
- Waarom dit zwaarder weegt dan "de toggle staat toch uit": de code wordt
  gekozen door een LLM, en diens invoer bevat strings die de gebruiker niet
  beheert (apparaat- en flownamen uit andere apps → prompt-injectie).
- De use-case die er écht was (vertraagde acties) is sinds v0.5.3 opgelost
  met een tijdelijke flow.

### Webterminal: het token is de huissleutel

Een token-houder op het LAN krijgt volledige huisbediening, álle memories en
flow-beheer, over plain HTTP. Ga daar bij elke wijziging aan die server van
uit. Sinds v0.7.0 (de vier punten uit de security-review zijn dicht):
- Het token gaat alleen in de header `X-FlowMind-Token`. De server weigert
  `?token=`. De link zet het token in de **#fragment**, en die stuurt een
  browser nooit mee. De pagina zelf bevat geen geheimen en komt zonder token.
- De `Host`-header moet een LAN-vorm hebben: een IP, een kale naam, of
  `.local`/`.lan`/`.home`/`.home.arpa`/`.internal`/`.ts.net`. Dat houdt DNS
  rebinding tegen. Komt er een nieuwe manier van openen bij, bijvoorbeeld een
  eigen domein, dan moet die in `LAN_HOST_SUFFIXES`.
- "Nieuwe link" in de instellingen roteert het token. Open terminals krijgen
  dan 403 en wissen hun oude token.
- `startChat` begrenst: maximaal 3 lopende beurten en 30 per 10 minuten
  (429). Flow-kaarten gaan via `chat()` en vallen daar buiten.
- `provider` van de client mag alleen een bekende provider zijn, en `model`
  alleen uit de lijst van die provider. Anders geldt het opgeslagen model,
  maar alleen bij de opgeslagen provider. Vroeger ging bij wisselen het model
  van de andere provider mee.

**Kwaliteitslat:** het niveau van Magnus' Home Assistant-werk, vóór er over de
App Store wordt nagedacht.

### `check_flows` vraagt apps naar hun eigen lijsten (v0.7.0)
- Naast verdwenen apparaten en apps meldt hij `device_unavailable` (bij een
  gecrashte app noemt hij de app) en `stale_argument`. Dat laatste gaat over
  een gekozen scène, gebruiker, variabele, speaker of flow die de app niet meer
  aanbiedt. Hij controleert dat met `getFlowCardAutocomplete`: eerst met een
  lege query, daarna met de naam.
- Begrensd: maximaal 40 lookups, 6 tegelijk, 5 s per stuk. Thuis (45 flows,
  36 kaart/argument-paren) duurde de hele check ~4-5 s via de cloud-relay.
- Lijsten die op ontdekking draaien (Cast-speakers) kunnen een apparaat missen
  dat even offline is. Daarom zegt de melding "offline" er eerlijk bij.
- Gevonden bij de eerste run thuis: "NestMini3262" in "Alarm activeren" wordt
  niet meer aangeboden, en de Tuya-app thuis kan zijn scènes niet ophalen
  ("Could not retrieve Tuya scenes").

### `check_flows` kijkt naar Zigbee (v0.7.1)
- **Homey noemt een Zigbee-apparaat "beschikbaar", hoe dood het ook is.** Dat
  geldt als het hele netwerk plat ligt (kantoor 2026-10-20) en als het
  apparaat al maanden niets stuurt. Thuis zaten twee deursensoren en een knop
  8 tot 15 maanden stil, in vijf actieve flows.
- De waarheid staat in `api.zigbee.getState()`: `zigbee_ready` voor het
  netwerk en `nodes[ieee].lastSeen` per apparaat. Een apparaat vind je via
  `settings.zb_ieee_address`. Subapparaten (een dubbele schakelaar) delen één
  IEEE-adres.
- **De ruwe state bevat `controllerState.networkKey`.** Geef hem nooit door aan
  het model. `_zigbeeHealth` haalt er alleen ready, de huidige stap en de fout
  uit.
- De grens voor `device_silent` is 24 uur. Thuis had elke levende node binnen
  2,4 uur iets gestuurd. Een apparaat dat net is weggevallen vangt hij dus
  niet: de eettafel-schakelaar (2026-12-13, knipperde rood) was pas een uur
  stil, en sommige eindapparaten zijn normaal ook zo lang stil.
- Ligt het netwerk plat, dan meldt hij dat één keer (`zigbee`, met de
  getroffen ingeschakelde flows) en slaat hij de stilte per apparaat over: de
  nodelijst is dan leeg.
- `getState` vraagt `homey.system.readonly`. Kan hij hem niet lezen, dan
  staat dat in `warning`, net als bij de app-check.

### `.homeyignore` houdt notities en privédata uit het app-pakket
- Sinds 2026-10-03 houdt `.homeyignore` `private/`, `docs/`, `CLAUDE.md`,
  `AGENTS.md`, `SESSIONS.md` en `README.md` buiten het pakket. Dotfiles slaat
  de CLI zelf al over.
- Daarvóór ging alles mee, ook `private/` met details over Tariks huis. Een
  `homey app publish` had dat openbaar gemaakt.
- Komt er een nieuwe map of notitie bij: zet hem erin, en kijk na een
  `homey app build` in `.homeybuild/` wat er echt meegaat.
- Codex leest deze CLAUDE.md, omdat er geen `AGENTS.md` in het project staat
  (globale regel). Maak geen losse kopie als AGENTS.md: die raakt uit de pas en
  krijgt bij Codex voorrang.

## Werkwijze

- Elke wijziging: `npx homey app validate --level publish` moet slagen.
- **Einde sessie: `SESSIONS.md` bijwerken** (chronologisch logboek, nieuwste
  onderaan). Blijvende lessen horen hier in CLAUDE.md, het verloop in
  SESSIONS.md — niet dupliceren, anders lopen ze uit elkaar.
- Nieuwe tool? Drie plekken: `tools.js` (definitie), `HomeyContext.js`
  (implementatie + `executeTool`-case), evt. systemprompt-uitleg.
- Commits in het Engels; lokaal committen mag, **pushen alleen na
  toestemming van Tarik** (zie algemene CLAUDE.md).
