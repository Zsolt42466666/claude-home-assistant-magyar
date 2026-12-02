# Claude + Home Assistant (MCP) – magyar útmutató

Ez a leírás megmutatja, hogyan kösd össze a Claude-ot (claude.ai, Claude Desktop, mobil app) a Home Assistanteddel, hogy a Claude lássa és vezérelje az otthonodat, és akár automatizációkat, dashboardokat is írjon helyetted.

Gyakorlatból írtam, nem fordítás. Ezekbe a hibákba mind belefutottam, hogy neked már ne kelljen.

> **Nálam így fut (2026. december 2.):** Home Assistant OS, Core 2026.11.3, HA-MCP add-on 9.3.0 + Webhook Proxy 3.0.6, Nabu Casa.
> A **2/A** az, amit én csináltam és használok. Az **1. út**, a **2/B** és a **2/C** a hivatalos leírásokból és külföldi útmutatókból van összeszedve és ellenőrizve, de nálam nem így fut.

---

## Tartalom

- [Előtte olvasd el](#előtte-olvasd-el)
- [Melyik utat válaszd?](#melyik-utat-válaszd)
- [1. út – Hivatalos MCP Server integráció](#1-út--hivatalos-mcp-server-integráció)
- [2. út – HA-MCP (teljes hozzáférés)](#2-út--ha-mcp-teljes-hozzáférés)
  - [2/A – Add-on + Webhook Proxy (így csináltam én)](#2a--add-on--webhook-proxy-így-csináltam-én)
  - [2/B – HA-MCP komponens a Közösségi tárból](#2b--ha-mcp-komponens-a-közösségi-tárból-add-on-nélkül)
  - [2/C – Docker / uvx](#2c--docker--uvx-haladóknak)
- [Kipróbálás](#kipróbálás)
- [Hibaelhárítás](#hibaelhárítás)
- [Biztonság](#biztonság)
- [Források](#források)

---

## Előtte olvasd el

**1. A Claude a felhőből éri el a HA-dat, nem a gépedről.**
Ez akkor is így van, ha a Claude Desktopot használod. Vagyis a Home Assistantednek **kívülről elérhetőnek kell lennie** HTTPS-en:

- **Nabu Casa (Home Assistant Cloud)** – a legegyszerűbb, a legkevesebb gond vele
- saját domain + reverse proxy (Nginx Proxy Manager, Caddy, Cloudflare Tunnel stb.)

Ha a HA-d csak a helyi hálón érhető el (`192.168.x.x:8123`), **a Claude nem fogja elérni.** Ezt oldd meg először.

**2. Ne nyúlj a `claude_desktop_config.json`-hoz.**
Régi leírások még ezt a fájlt szerkesztetik (`curl`, `npx mcp-remote` stb.). Erre ma már nincs szükség. A **Connector** (csatlakozó) a Claude-fiókodhoz tartozik, és magától megjelenik a weben, a Desktop appban és a telefonon is.

**3. Claude-csomag**
Ingyenes fiókkal is működik, de abban csak **egy** egyéni connector lehet (ezt az Anthropic súgója írja).

**4. Az URL-ben ne legyen port.**
A Claude nem csatlakozik olyan címre, amiben port van (például `https://valami.hu:8123/...`). Nabu Casánál ez nem gond.

---

## Melyik utat válaszd?

| | 1. Hivatalos MCP Server | 2. HA-MCP (közösségi) |
|---|---|---|
| Telepítés | beépített integráció | add-on + Webhook Proxy, vagy komponens a Közösségi tárból |
| Eszközök vezérlése | ✔ | ✔ |
| Mit lát? | a kitett (exposed) entitásokat, vagy adminnal mindet | mindent |
| Automatizáció / script írása, javítása | ✘ | ✔ |
| Dashboard szerkesztése | ✘ | ✔ |
| Logok, előzmények, HACS, backup | korlátozott | ✔ |
| Kinek ajánlott | aki csak beszélgetve akar kapcsolgatni | aki a Claude-dal akarja építeni a rendszerét |

Én a **2. utat** használom, add-onnal (2/A).

---

## 1. út – Hivatalos MCP Server integráció

> Ezt nem én csináltam. A lépések a Home Assistant hivatalos leírásából vannak.

### 1. Integráció hozzáadása

1. **Beállítások → Eszközök és szolgáltatások** (Settings → Devices & services)
2. Jobb lent: **Integráció hozzáadása** (Add integration)
3. Keresd meg: **Model Context Protocol Server**, és kövesd a képernyőn megjelenő lépéseket.

### 2. URL kimásolása

1. **Beállítások → Rendszer → AI** (Settings → System → AI)
2. Ha a **Model Context Protocol** kártyán **Enable** gombot látsz, nyomd meg.
3. A **Main URL** mellett: **Copy URL**. Az URL vége `/api/mcp`, például:
   ```
   https://xxxxxxxx.ui.nabu.casa/api/mcp
   ```

### 3. Mit lásson a Claude?

Ugyanott, a **Main URL** melletti **Configure** gombbal:

- **Expose all AI tools** – alapból be van kapcsolva, minden eszközkészletet kiad.
- Ha kikapcsolod, választhatsz:
  - **Device control** – csak a **kitett** entitásokat látja (ezeket a Hangsegédek / Voice assistants → **Expose** oldalon pipálod be)
  - **Home Assistant** – az összes entitást látja, de **admin fiók kell hozzá**
- **Read-only** – ha bekapcsolod, a Claude csak olvasni tud, kapcsolni nem.

### 4. Connector hozzáadása a Claude-ban

Claude → **Customize → Connectors** (régebbi felületen: Settings → Connectors) → **„+”** → **Add custom connector**

Töltsd ki:

- **Name:** `Home Assistant`
- **MCP Server URL:** amit a 2. lépésben kimásoltál
- **Continue**

A hitelesítésnél:

- **Authentication:** **Sign in now**
- **OAuth client:** **Use Claude's published identity**
- **Add**, aztán a connector sorában **Connect**
- Átdob a Home Assistant bejelentkezésre → jelentkezz be → engedélyezd.

> **Ha nálad régebbi a felület**, és nincs „Use Claude's published identity” opció, akkor az **Advanced settings** alatt:
> - **OAuth Client ID:** `https://claude.ai`
> - **OAuth Client Secret:** üres
>
> Ha ezt kihagyod, ezt a hibát kapod: *„Dynamic client registration isn't supported by Home Assistant. Edit the connector and add an OAuth Client ID.”*
>
> Fontos: a Client ID **`https://claude.ai`**, és **nem** a saját HA-címed!

Kész. Ugorj a [Kipróbálás](#kipróbálás) részre.

---

## 2. út – HA-MCP (teljes hozzáférés)

A [HA-MCP](https://github.com/homeassistant-ai/ha-mcp) közösségi projekt, 90 körüli eszközzel (tool). Ezzel a Claude entitásokat, eszközöket, automatizációkat, scripteket, jeleneteket, dashboardokat, segédeket, logokat, előzményeket és backupot is kezel.

Háromféleképpen lehet felrakni. **Én a 2/A módszerrel csináltam**, nálam ez fut.

| | Mi kell hozzá | Melyik HA-n megy |
|---|---|---|
| **2/A – Add-on + Webhook Proxy** (így csináltam én) | Nabu Casa vagy reverse proxy | csak Home Assistant OS / Supervised (ahol vannak Alkalmazások) |
| **2/B – HA-MCP komponens a Közösségi tárból** | HA 2026.8+, admin token, Nabu Casa vagy reverse proxy | bármelyik (OS, Supervised, Container, Core) |
| **2/C – Docker / uvx a saját gépen** | parancssor | bármelyik, haladóknak |

> ⚠ **Csak EGY HA-MCP szerver fusson!** Az add-on (2/A) és a komponens „HA-MCP Server” bejegyzése (2/B) **nem futhat egyszerre**: duplikált eszközök és kapcsolati hibák lesznek belőle. Ha váltasz, a régit töröld.

---

### 2/A – Add-on + Webhook Proxy (így csináltam én)

Két alkalmazást (add-ont) raksz fel: magát az **MCP szervert**, és mellé egy **Webhook Proxy**-t, ami a Nabu Casán keresztül kiviszi a netre. Port nyitás és külön tunnel nem kell.

> A HA 2026.2 óta az **Add-onok** neve **Alkalmazások** (angolul: Apps). Régebbi HA-n ugyanez: **Beállítások → Kiegészítők → Kiegészítő-bolt**.
> A gombneveket a saját magyar nyelvű HA-mon (2026.11.3) néztem meg.

#### 1. A repó hozzáadása

1. **Beállítások → Alkalmazások** → jobb lent a kék **Alkalmazás telepítése** gomb. Megnyílik az **Alkalmazásbolt**.
2. Jobb fent: **⋮** (három pont) → **Tárolók**
3. Másold be ezt, és add hozzá:
   ```
   https://github.com/homeassistant-ai/ha-mcp
   ```
4. Zárd be az ablakot, és frissítsd az oldalt (F5).

#### 2. Az MCP szerver telepítése

1. Az Alkalmazásboltban görgess le az új szekcióhoz, és nyisd meg: **Home Assistant MCP Server**
2. **Telepítés** → várd meg, míg végez
3. **Indítás**

Az alkalmazás oldalán négy fül van: **Információ, Dokumentáció, Konfiguráció, Napló**. A **Napló** fülön megjelenik egy `http://<HA-IP>:9583/private_...` cím. **Ez csak a helyi hálón működik**, ezt a Claude nem éri el, ezért kell a következő lépés.

#### 3. A Webhook Proxy telepítése

1. Ugyanabban a boltban, ugyanabban a szekcióban: **Webhook Proxy for HA MCP** (a nevében benne van a „Nabu Casa”, nálam így látszik: *Nabu Casa - Webhook Proxy for HA MCP*)
2. **Telepítés** → **Indítás**
3. **Indítsd újra az egész Home Assistantot**: **Beállítások** → jobb fent **⋮** → **Home Assistant újraindítása**. Teljes újraindítás kell, nem csak gyors újratöltés.
   **Ezt ne hagyd ki!** Újraindítás nélkül a webhook nem él, és a Claude nem találja a szervert.

A proxy beállításaihoz **nem kell nyúlni**: Nabu Casánál magától felismeri a külső címet, és magától megtalálja az MCP szerver add-ont. Nálam is minden alapon van.
Ha **nem Nabu Casát** használsz, a proxy beállításainál add meg a HA publikus címét (External URL). **Port nem lehet benne** (például `:8123`), különben a Claude nem éri el.

#### 4. A távoli URL kimásolása

**Beállítások → Alkalmazások → Nabu Casa - Webhook Proxy for HA MCP → Napló fül**

Keresd a **MCP Server URL (remote)** sort. Valahogy így néz ki:

```
https://xxxxxxxx.ui.nabu.casa/api/webhook/mcp_xxxxxxxxxxxxxxxx
```

Ezt másold ki, **egészben**. Újraindítás után sem változik.

> ⚠ **Ez az URL maga a kulcs.** Alapbeállításon nincs mögötte jelszó: aki ismeri, hozzáfér a HA-dhoz. Ne tedd ki képernyőképen, Facebookon, sehol.

#### 5. Connector hozzáadása a Claude-ban

1. Claude → **Customize → Connectors** (régebbi felületen: Settings → Connectors)
2. A **„+”** gomb → **Add custom connector**
3. **Name:** `Home Assistant`, **URL:** a webhook URL a 4. lépésből → **Continue**
4. A Claude kiírja, milyen hitelesítést észlelt. **Hagyd úgy.** Alapbeállítású proxynál nincs bejelentkezés, Client ID-t, Secretet **nem** kell beírni.
5. **Add**. Ha megjelenik a **Connect** gomb, nyomd meg.

Kész. Ugorj a [Kipróbálás](#kipróbálás) részre.

#### Opcionális: bejelentkezés a webhook elé (OAuth, béta)

Ha nem akarod, hogy maga az URL legyen a kulcs:

1. **Webhook Proxy → Konfiguráció fül** → kapcsold be: **Show unused optional configuration options**
2. **Enable OAuth (Beta)**: be
3. **OAuth Mode**: hagyd üresen, vagy `ha_auth`
4. Mentés, majd indítsd újra a proxyt.
5. A Claude-ban **töröld és add hozzá újra** a connectort. Ilyenkor bejelentkezést kér: **Sign in now** (vagy Sign in when needed) → **Use Claude's published identity** → a saját HA-fiókoddal lépsz be.

Én ezt nem használom.

#### Opcionális: HA-MCP komponens az add-on mellé (fájl- és YAML-eszközök)

Nálam az add-on mellett a HA-MCP komponens is fent van. Az add-on mellett ennek **csak egy szerepe van**: a **HA-MCP File & YAML Tools** bejegyzés olyan szolgáltatásokat ad, amikkel a Claude fájlokat és YAML-t is szerkeszthet. Ezek az eszközök **alapból ki vannak kapcsolva**, úgyhogy **a legtöbb embernek nem kell**.

Ha mégis felrakod, **soha ne add hozzá mellé a „HA-MCP Server” bejegyzést**, mert akkor két szerver fut.

---

### 2/B – HA-MCP komponens a Közösségi tárból (add-on nélkül)

A HA-MCP projekt ma ezt ajánlja elsőnek. Olyan HA-n is megy, ahol nincsenek Alkalmazások (Container, Core). A szerver a Home Assistanton belül fut, és saját webhookja van, ezért **Webhook Proxy nem kell hozzá**.

> Ezt nem én csináltam. A lépések a HA-MCP hivatalos leírásából vannak (9.0-s és újabb verzió).

**Kell hozzá:** Home Assistant 2026.8 vagy újabb (a Közösségi tárhoz 2026.11), és egy admin token vagy egy külön admin fiók a HA-MCP-nek.

#### 1. Telepítés

**HA 2026.11 vagy újabb:** a HACS beépült a Home Assistantba, a neve **Közösségi tár** (angolul: Marketplace).
1. **Beállítások → Közösségi tár**
2. Első megnyitáskor fogadd el a figyelmeztetést.
3. Keresd meg: **HA-MCP** → **Telepítés**. Egyéni repót nem kell hozzáadni, benne van az alap katalógusban.

**HA 2026.8 – 2026.10:** a HACS-ban keresd meg a **HA-MCP**-t, vagy add hozzá egyéni repóként: HACS → **⋮** → **Custom repositories** → `https://github.com/homeassistant-ai/ha-mcp`, típus: **Integration** → **Download**.

Utána **indítsd újra a Home Assistantot**.

#### 2. Integráció hozzáadása

1. **Beállítások → Eszközök és szolgáltatások → Integráció hozzáadása**
2. Keresd meg: **HA-MCP**, és válaszd: **HA-MCP Server**
3. **Admin hozzáférés:** vagy beillesztesz egy **hosszú élettartamú tokent** (Profil → Biztonság → Hosszú élettartamú hozzáférési tokenek), vagy megadod egy **külön erre létrehozott admin fiók** adatait. **A saját belépési adataidat ide soha ne írd be.**
4. Kapcsold be: **Remote access through Home Assistant**. **Ez alapból KI van kapcsolva**, enélkül a Claude nem éri el.
5. **Küldés / Submit**. A szerver elindul.

#### 3. URL kimásolása

Kapsz egy **HA-MCP Server** értesítést, hogy fut, de **abban nincs benne az URL**. Az URL itt van:

**Beállítások → Eszközök és szolgáltatások → HA-MCP → HA-MCP Server → Beállítás / Configure**

```
https://xxxxxxxx.ui.nabu.casa/api/webhook/xxxxxxxxxxxxxxxx
```

Ugyanitt van egy **csak olvasható** (`/readonly`) változat is. Ha azt adod meg, a Claude nem tud semmit módosítani.

#### 4. Connector hozzáadása a Claude-ban

Ugyanúgy, mint a 2/A 5. lépésében: **Add custom connector** → név + URL → **Continue** → a felismert hitelesítést hagyd úgy → **Add** → **Connect**.
Ha a komponensben **ha_auth** hitelesítést választottál (internetre kitett HA-hoz ezt ajánlják), a Claude bejelentkezést kér, és a HA admin fiókoddal lépsz be. Client ID és Secret itt sem kell.

> **Ne** a HA beépített `/api/mcp` címét add meg a HA-MCP-hez. Az az 1. út címe.

---

### 2/C – Docker / uvx (haladóknak)

Ha a HA-d nem HA OS, és komponenst sem akarsz, a HA-MCP futhat Dockerben vagy `uvx`-szel külön gépen is. Ezt nem csináltam meg, ezért nem írom le lépésenként. A projekt varázslója az adott klienshez legenerálja a beállítást: https://homeassistant-ai.github.io/ha-mcp/setup/

---

## Kipróbálás

1. Nyiss egy **új** chatet a Claude-ban.
2. A beviteli mező melletti **+** (vagy eszközök) menüben nézd meg, hogy a **Home Assistant** be van-e kapcsolva.
3. Kérdezd meg:
   - *„Látod a Home Assistantomat? Hány entitásom van?”*
   - *„Kapcsold fel a nappali lámpát.”*
   - *„Melyik automatizációm nem futott le az elmúlt héten?”* (csak a 2. úttal)

Az első eszközhasználatnál a Claude engedélyt kér, ezt jóvá kell hagynod.

---

## Hibaelhárítás

### „Dynamic client registration isn't supported by Home Assistant”
Csak az 1. útnál fordul elő. Töröld a connectort, és add hozzá újra úgy, hogy a **Use Claude's published identity** opciót választod, vagy az Advanced settings alatt megadod az **OAuth Client ID**-t: `https://claude.ai`.
Ha a meglévő connectornál nincs Edit gomb: **⋮ → Remove**, aztán add hozzá újra.

### Újra és újra elbukik az OAuth-bejelentkezés
- A Client ID `https://claude.ai` legyen, **ne** a saját HA-címed.
- **Beállítások → Rendszer → Hálózat**: az **External URL** pontosan egyezzen azzal a címmel, amit a connectorba írtál (`https://`, ugyanaz a host).
- Ha be van kapcsolva az IP-tiltás (`ip_bans`), és egy rossz bejelentkezés kitiltott: töröld az IP-det a config mappában lévő `ip_bans.yaml`-ból, és indítsd újra a HA-t.
- Reverse proxynál/tunnelnél: a HA-ban állítsd be a `trusted_proxies` és a `use_x_forwarded_for` opciót (`http:` szekció). Nabu Casával ilyen gond nincs.

### A connector nem találja a szervert, rögtön telepítés után (2/A)
A Webhook Proxy telepítése után **nem indítottad újra a teljes Home Assistantot**. Újraindítás nélkül a webhook nem él. Beállítások → ⋮ → Home Assistant újraindítása, aztán próbáld újra.

### Böngészőből megy, a Claude-ból nem (Cloudflare, reverse proxy)
Nabu Casánál ilyen nincs. Saját domainnél gyakori okok:
- **A Cloudflare bot-védelme blokkolja az AI-forgalmat.** A Cloudflare-ben engedélyezd az AI ügynököket (Security → Settings → Bot traffic → AI Crawler and Agent access).
- **Országtiltó tűzfalszabály.** A Claude az Anthropic szervereiről jön, nem Magyarországról. Az Anthropic IP-tartományait engedd át.
- **Kliens-tanúsítvány (mTLS / Cloudflare Access).** A felhős connector nem tud tanúsítványt felmutatni, ezért a `/api/webhook/` útvonalat vedd ki alóla.

### 502 Bad Gateway, „connector disconnected”, HA-újraindítás után
A HA fut, de a Claude nem éri el. Megoldás:
1. Claude → Settings → Connectors → Home Assistant → **⋮ → Remove**
2. Ellenőrizd az URL-t (2/A: a Webhook Proxy **Napló** fülén, 2/B: a Configure képernyőn). Ha eltér attól, ami a connectorban van, az újat használd.
3. Add hozzá újra a connectort → **Connect**.

### „Unknown tool” hiba, vagy nem látszanak az új funkciók
A Claude megjegyzi az eszközlistát, a HA vagy az add-on újraindítása ezt nem frissíti. Bontsd a kapcsolatot, és csatlakoztasd újra a connectort (Disconnect → Connect), zárd be teljesen a Claude-ot, aztán nyiss új chatet.

### Telefonon működik, gépen nem
- A connector a **fiókodhoz** tartozik, nem a géphez. Ha a weben vagy telefonon megvan, a Desktopon is meg kell jelennie.
- Nézd meg a chatben a **+** menüt, hogy be van-e kapcsolva.
- Lépj ki teljesen a Claude Desktopból (tálca ikon → Quit), aztán indítsd újra.
- Ha valaha kézzel írtál a `claude_desktop_config.json`-ba Home Assistant bejegyzést, **töröld ki**, mert ütközhet a connectorral.

### A Claude nem látja az összes eszközt (1. út)
Alapból a **Device control** csak a kitett entitásokat látja. Vagy tedd ki őket (Hangsegédek → Expose), vagy kapcsold be a **Home Assistant** eszközkészletet (admin kell), vagy válts a 2. útra.

### A Claude nem éri el a HA-t, pedig itthonról megy
Próbáld ki mobilneten (Wi-Fi kikapcsolva), hogy megnyílik-e a böngészőben a `https://...` címed. Ha mobilneten nem nyílik meg, a Claude sem éri el.

---

## Biztonság

- **Előtte csinálj backupot.** A 2. út admin szintű hozzáférést ad: a Claude automatizációt ír át, entitást töröl, ha erre kéred, vagy ha rosszul érti.
- **Olvasd el, mit akar csinálni**, mielőtt jóváhagyod a műveletet. A „mindig engedélyez” kényelmes, de figyelj vele.
- **A webhook URL titkos.** Alapbeállításon ez az egyetlen kulcs. Kezeld úgy, mint egy jelszót. Ha szigorúbb védelmet akarsz, kapcsold be a Webhook Proxyban az OAuth-ot (lásd 2/A, opcionális rész).
- **Írási és törlési eszközöknél ne állítsd be a „mindig engedélyez” opciót.** Olvasó eszközöknél nyugodtan.
- Ha csak nézelődni akarsz: 1. útnál **Read-only**, 2/B-nél a `/readonly` URL.

---

## Források

- Home Assistant – Model Context Protocol Server: https://www.home-assistant.io/integrations/mcp_server/
- HA-MCP (közösségi MCP szerver): https://github.com/homeassistant-ai/ha-mcp
- HA-MCP add-on leírás (Webhook Proxy-val): https://github.com/homeassistant-ai/ha-mcp/blob/master/homeassistant-addon/DOCS.md
- HA-MCP a Home Assistanton belül (2/B): https://github.com/homeassistant-ai/ha-mcp/blob/master/docs/in-process-server.md
- Anthropic súgó – egyéni connectorok: https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp
- raspberry.tips – Home Assistant + MCP útmutató (2026. november): https://raspberry.tips/en/?p=11213
- HA-MCP GYIK / hibaelhárítás: https://homeassistant-ai.github.io/ha-mcp/faq

---

Hibát találtál, vagy változott a felület? Nyiss egy **Issue**-t vagy küldj **Pull Requestet**.
Ha segített, nyomj rá egy ⭐-ot.
