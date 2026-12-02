# Claude + Home Assistant (MCP) – magyar útmutató

Ez a leírás megmutatja, hogyan kösd össze a Claude-ot (claude.ai, Claude Desktop, mobil app) a Home Assistanteddel, hogy a Claude lássa és vezérelje az otthonodat, és akár automatizációkat, dashboardokat is írjon helyetted.

Gyakorlatból írtam, nem fordítás. Ezekbe a hibákba mind belefutottam, hogy neked már ne kelljen.

---

## Tartalom

- [Előtte olvasd el](#előtte-olvasd-el)
- [Melyik utat válaszd?](#melyik-utat-válaszd)
- [1. út – Hivatalos MCP Server integráció](#1-út--hivatalos-mcp-server-integráció)
- [2. út – HA-MCP (teljes hozzáférés)](#2-út--ha-mcp-teljes-hozzáférés)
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
Ingyenes fiókkal is működik, de abban csak **egy** egyéni connector lehet.

---

## Melyik utat válaszd?

| | 1. Hivatalos MCP Server | 2. HA-MCP (közösségi) |
|---|---|---|
| Telepítés | beépített integráció | HACS custom component |
| Eszközök vezérlése | ✔ | ✔ |
| Mit lát? | a kitett (exposed) entitásokat, vagy adminnal mindet | mindent |
| Automatizáció / script írása, javítása | ✘ | ✔ |
| Dashboard szerkesztése | ✘ | ✔ |
| Logok, előzmények, HACS, backup | korlátozott | ✔ |
| Kinek ajánlott | aki csak beszélgetve akar kapcsolgatni | aki a Claude-dal akarja építeni a rendszerét |

Én a **2. utat** használom.

---

## 1. út – Hivatalos MCP Server integráció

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

**claude.ai (böngésző):** Settings → Connectors → jobb fent **Add → Add custom connector**
**Claude Desktop:** Settings → Connectors → **Add → Add custom connector**

Töltsd ki:

- **Name:** `Home Assistant`
- **MCP Server URL:** amit a 2. lépésben kimásoltál
- **Add**

A felugró ablakban:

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

A [HA-MCP](https://github.com/homeassistant-ai/ha-mcp) közösségi projekt, több mint 90 eszközzel (tool). Ezzel a Claude entitásokat, eszközöket, automatizációkat, scripteket, jeleneteket, dashboardokat, segédeket, logokat, előzményeket, HACS-t és backupot is kezel.

### Mi kell hozzá?

- **HACS** telepítve
- kívülről elérhető HA (Nabu Casa vagy reverse proxy)
- admin fiók

### 1. Telepítés HACS-ból

1. Nyisd meg a **HACS**-t.
2. Jobb fent: **⋮** (három pont) → **Custom repositories**
3. **Repository:**
   ```
   https://github.com/homeassistant-ai/ha-mcp-integration
   ```
   **Type / Category:** `Integration` → **Add**
4. Keresd meg a listában: **HA-MCP**, és nyomd meg: **Download**.
5. **Indítsd újra a Home Assistantot** (Beállítások → jobb fent ⋮ → Újraindítás).

### 2. Integráció hozzáadása

1. **Beállítások → Eszközök és szolgáltatások → Integráció hozzáadása**
2. Keresd meg: **HA-MCP Custom Component**
3. Válaszd: **HA-MCP Server** → **Submit**. Ezzel el is indul a szerver.

### 3. URL kimásolása

**Beállítások → Eszközök és szolgáltatások → HA-MCP Custom Component → HA-MCP Server → Configure**

Itt találod a távoli URL-t:

```
https://xxxxxxxx.ui.nabu.casa/api/webhook/xxxxxxxxxxxxxxxx
```

(Ugyanez kiíródik a HA logba is, és értesítést is kapsz róla.)

> ⚠ **Ez az URL maga a kulcs.** Aki ismeri, hozzáfér a HA-dhoz. Ne tedd ki képernyőképen, Facebookon, sehol.

### 4. Connector hozzáadása a Claude-ban

Settings → Connectors → **Add → Add custom connector**

- **Name:** `Home Assistant`
- **MCP Server URL:** a webhook URL a 3. lépésből
- Az OAuth mezőket itt **hagyd üresen**.
- **Add** → **Connect**

### Csak olvasási mód

Ha azt akarod, hogy a Claude csak nézelődni tudjon, és ne módosíthasson semmit, tedd a webhook URL végére ezt: `/readonly`.

### Add-onos változat (régebbi módszer)

Ha HA OS-t használsz, add-onként is mehet: **Home Assistant MCP Server** add-on + **Webhook Proxy** add-on (repó: `https://github.com/homeassistant-ai/ha-mcp`). Ilyenkor a URL a Webhook Proxy **Napló** (Log) fülén van.
Ez is működik, én is így kezdtem, de a custom component egyszerűbb, mert ahhoz nem kell proxy.

**Csak egyféleképpen telepítsd!** Ha add-on és custom component is fut, vagy két connector mutat ugyanarra, a kapcsolat beakadhat.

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

### 502 Bad Gateway, „connector disconnected”, HA-újraindítás után
A HA fut, de a Claude nem éri el. Megoldás:
1. Claude → Settings → Connectors → Home Assistant → **⋮ → Remove**
2. Másold ki újra a **friss** URL-t (2. út: Configure képernyő, add-onnál a Webhook Proxy logja).
3. Add hozzá újra a connectort → **Connect**.

### „Unknown tool” hiba, vagy nem látszanak az új funkciók
A Claude megjegyzi az eszközlistát, a HA-újraindítás ezt nem frissíti. Bontsd a kapcsolatot, és csatlakoztasd újra a connectort (Disconnect → Connect), aztán nyiss új chatet.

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
- **A webhook URL titkos.** Ha kiszivárgott: töröld és add hozzá újra az integrációt, így új URL-t kapsz.
- Ha csak nézelődni akarsz: 1. útnál **Read-only**, 2. útnál `/readonly` az URL végén.

---

## Források

- Home Assistant – Model Context Protocol Server: https://www.home-assistant.io/integrations/mcp_server/
- HA-MCP (közösségi MCP szerver): https://github.com/homeassistant-ai/ha-mcp
- HA-MCP Custom Component (HACS): https://github.com/homeassistant-ai/ha-mcp-integration
- HA-MCP GYIK / hibaelhárítás: https://homeassistant-ai.github.io/ha-mcp/faq

---

Hibát találtál, vagy változott a felület? Nyiss egy **Issue**-t vagy küldj **Pull Requestet**.
Ha segített, nyomj rá egy ⭐-ot.
