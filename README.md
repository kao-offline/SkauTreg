<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="public/Logo-light.svg">
    <img src="public/logo_skautreg.svg" alt="Logo SkauTreg" width="270">
  </picture>
</p>

<h1 align="center">SkauTreg</h1>

<p align="center">
  <strong>Správa skautského oddílu na jednom místě.</strong><br>
  Členové, docházka, výpravy, jízdenky, zápisy z rad i peníze za výpravu.
</p>

<p align="center">
  <a href="#co-aplikace-umí">Co aplikace umí</a> ·
  <a href="#plán-rozvoje">Plán rozvoje</a> ·
  <a href="#jak-aplikaci-spustit">Jak ji spustit</a> ·
  <a href="#jak-přispět">Jak přispět</a> ·
  <a href="docs/README.md">Dokumentace</a>
</p>

## Co aplikace umí

SkauTreg pomáhá vedoucím s běžnou správou oddílu i s přípravou výprav. Vedoucí například založí výpravu, vybere základnu, uloží spoj z IDOSu a rozešle přihlášky. Rodič potvrdí nebo odmítne účast z osobního odkazu bez vytváření účtu. Vedoucí pak vidí, kdo jede, kdo se omluvil a od koho ještě chybí odpověď.

| Oblast | Co v ní uděláte |
| --- | --- |
| **Oddíly a členové** | Spravujete oddíly, role vedoucích, členy a kontakty na rodiče. Členskou evidenci můžete importovat z CSV. |
| **Docházka** | Podle data zaznamenáte přítomnost, nepřítomnost a omluvení. |
| **Výpravy a kalendář** | Zakládáte výpravy, přidáváte tým, upravujete informace a vidíte termíny v měsíčním kalendáři. |
| **Přihlášky (RSVP)** | Rozešlete osobní odkazy, přidáte otázky do přihlášky a zkontrolujete odpovědi. |
| **Základny a doprava** | Najdete skautskou základnu, prohlédnete si vybavení a okolní zastávky a uložíte spoj z IDOSu k výpravě. |
| **E-maily** | Propojíte Gmail pomocí hesla aplikace, připravíte zprávu s osobními odkazy a pošlete ji třeba jen těm, kteří ještě neodpověděli. |
| **Rady a dokumenty** | Vedete zápisy z rad a vytváříte pracovní dokumenty k výpravám. |
| **Finance výpravy · beta** | Sestavíte rozpočet, nastavíte částky pro účastníky a ručně zaznamenáte plné i částečné úhrady. |

[První kroky pro vedoucí](docs/user/getting-started.md)

## Stav funkcí

### Hotovo v aplikaci

- [x] Přihlášení a registrace přes Clerk, hlavní přehled a nastavení.
- [x] Správa oddílů, členů a kontaktů, import z CSV a evidence docházky.
- [x] Plánování výprav, kalendář a osobní odkazy na přihlášky.
- [x] Vyhledávač základen, ukládání spojů z IDOSu a odesílání e-mailů přes Gmail.
- [x] Zápisy z oddílových rad a pracovní dokumenty k výpravám.

### Beta

- [x] Rozpočet výpravy a ruční evidence úhrad. U účastníka lze uložit očekávanou částku, zaplacenou částku, datum, stav a poznámku.
- [x] Nahrávání a sdílení jízdenek.
- [x] Živé rady, přehled přítomnosti a přehrání ukončené relace.
- [x] Centrum zpětné vazby k aplikaci.

Dostupnost beta funkcí se nastavuje proměnnými `NEXT_PUBLIC_FEATURE_*` v [příkladu konfigurace](.env.example). Hodnoty `off`, `beta` a `stable` určují, zda je funkce vypnutá, dostupná jako beta nebo označená jako stabilní.

### Co je ještě v plánu

- [ ] Výpočet, jak rozpočet výpravy vychází po započtení dotace.
- [ ] Přikládání účtenek a dalších dokladů přímo k výdajům výpravy.
- [ ] Sdílení odkazu na fotky nebo alba po výpravě přes odkaz na přihlášku.
- [ ] Samostatný údaj o tom, komu účastník peníze předal. V současné evidenci lze příjemce uvést do poznámky.

### Plán rozvoje

- [ ] **Středisko a oprávnění.** Středisko založí vlastní akci a přiřadí organizátory z oddílů. Vedoucí střediska a jeho zástupci mohou nahlížet do všech oddílů střediska a kontrolovat jejich agendu. Externisté mají přístup podle přidělených oprávnění.
- [ ] **Členská evidence a docházka.** V evidenci půjde filtrovat podle všech evidovaných údajů a vyexportovat kompletní data. Údaje ze skautISu se budou načítat přes projekt `SkautisWrapper`. Profil dítěte zahrne odborky, kvalifikace a body. Zaznamenávání pozdních příchodů si oddíl zapne nebo vypne v globálním nastavení. Grafy pro jednotlivé děti už existují. Další přehledy docházky mají nižší prioritu.
- [ ] **Komunikace s rodiči a členy.** Na nástěnku přispívají vedoucí. Rodič může poslat soukromý dotaz a vedoucí z něj může zveřejnit otázku s odpovědí. Vedoucí vybírají adresáty podle družiny, oddílu nebo akce a svých oprávnění. Organizátor střediskové akce může poslat zprávu v rozsahu střediska. V registru budou šablony e-mailů s možností naplánovat odeslání. Pro SMS se předávají vybrané kontakty do telefonu.
- [ ] **Kalendář a přihlášky.** Kalendář automaticky zobrazí pravidelné schůzky, výpravy a střediskové akce s označením zapojených oddílů. Náhradníci se evidují bez pořadí. Rodič může dítě odhlásit až do odjezdu a volitelně uvést důvod omluvení. Přehled připravenosti ukáže hotové a chybějící kroky. Připomínky se doručují přes prohlížeč a Discord bota.
- [ ] **Vybavení a sraz.** Vedoucí přiřadí k výpravě uložený seznam věcí z registru a přidá položky navíc. U srazu vidí přihlášené, označí skutečně přítomné, zaznamená pozdní příchody a zkontroluje úhrady.
- [ ] **Výběr peněz a finance oddílu.** Režim výběru na srazu umožní zobrazit QR kód a zaznamenat hotovost nebo převod. Vedoucí může nahrát vlastní QR kód nebo vygenerovat českou QR platbu s částkou a variabilním symbolem účastníka. Převod lze potvrdit ručně nebo ověřit podle příchozí platby v bance. Výchozí cenu výpravy lze upravit jednotlivci, třeba odečíst jízdné při vlastní dopravě. Stejný postup s QR platí pro členské příspěvky, u nichž je termín volitelný. Doplní se e-mailové připomínky neuhrazených plateb, potvrzení pro rodiče, export plateb a provozní rozpočet oddílu.
- [ ] **Dotační podmínky podle kraje v SRADM.** V rozhraní SRADM se budou spravovat podmínky jednotlivých krajů. Oprávnění správci navrhnou, zkontrolují a schválí změny. SkauTreg použije schválenou verzi podmínek při výpočtu rozpočtu výpravy po započtení dotace.
- [ ] **Rodičovský portál.** Rodiče si nastaví vlastní přihlášení z e-mailové pozvánky. Ke stejnému profilu dítěte může mít přístup více rodičů. V portálu najdou docházku, zprávy, odkazy na fotky a historii úhrad. Mohou dítě přihlásit na výpravu nebo přidat akci do osobního kalendáře. Dítě je členem jednoho oddílu a jiný oddíl ho může pozvat. Počet přihlášených se zobrazuje podle nastavení oddílu a jména ostatních účastníků zůstávají interní. Další zařízení lze připojit jednorázovým odkazem a jeho přístup později zrušit.
- [ ] **Program schůzek a výprav.** Knihovna her obsahuje délku a další parametry aktivit a propojí se s Hranostajem. Vedoucí sestaví program ze šablon bloků s vlastním obsahem, pořadím a délkou. Šablona schůzky se čtyřmi rotacemi může zahrnovat nástup, přesun, rozehřívací hru, čtyři rotace a zakončení. Program pravidelných schůzek je interní pro vedení.
- [ ] **Rady a úkoly.** Detail rady dostane levý panel se záložkami jako u výprav, lepší práci se zápisem a přehled starších rad. Téma půjde odložit nebo přesunout na další radu. U úkolů z rady se eviduje odpovědná osoba, účastníci a stav. Samostatný blok úkolů u výprav se odstraní.

### Pořadí zavádění funkcí

| Etapa | Co přidat | Kdy je hotová |
| --- | --- | --- |
| **1. Středisko, oprávnění a evidence** | Role vedení střediska, zástupců a externistů. Organizátoři střediskových akcí z více oddílů. Filtry a export členů, načítání přes `SkautisWrapper` a volitelná evidence pozdních příchodů. | Středisko založí akci a přiřadí organizátory. Vedoucí spravuje evidenci svého oddílu a externista má přístup podle přidělených oprávnění. |
| **2. Výpravy od přípravy po sraz** | Společný kalendář s automaticky zakládanými pravidelnými schůzkami a označením zapojených oddílů u střediskových akcí. Přehled připravenosti, náhradníci bez pořadí, volitelný důvod omluvenky, odhlášení až do odjezdu a přiřaditelné seznamy věcí. | Vedoucí připraví výpravu a na srazu označí, kdo skutečně dorazil nebo přišel pozdě. |
| **3. Rady a komunikace** | Záložky, historie rad, lepší zápisy, přesouvání témat a úkoly. Nástěnka se soukromými dotazy, šablony e-mailů, výběr adresátů, plánování odeslání a předávání kontaktů do SMS aplikace. Notifikace v prohlížeči a přes Discord bota. | Vedoucí přesune téma na další radu, přiřadí úkol a dostane připomínku. Rodič položí soukromý dotaz a vedoucí může zveřejnit otázku s odpovědí. |
| **4. Platby a rozpočet** | Výběr na srazu v hotovosti nebo přes QR, individuální úpravy ceny, členské příspěvky, ověření převodu z bankovních údajů, připomínky, potvrzení, export a rozpočet oddílu. Odhad dotace využije schválené krajské podmínky ze SRADM. | Vedoucí zaznamená úhradu na srazu a převod ověří podle částky a variabilního symbolu. |
| **5. Rodičovský portál** | Pozvánky e-mailem, vlastní účty více rodičů u jednoho dítěte a správa přihlášených zařízení. Docházka, výpravy, omluvenky, zprávy, fotky, platby a přidání akce do kalendáře. | Dva rodiče se vlastními účty dostanou ke stejnému profilu dítěte a vyřídí přihlášku i platbu. Program schůzek je dostupný jen vedení. |
| **6. Program a rozvoj členů** | Knihovna her s parametry a odkazy na Hranostaj, šablony programových bloků a schůzek, katalog odborek a evidence splnění a bodů v oddílu. | Vedoucí sestaví schůzku ze společné šablony a zaznamená dítěti splnění odborky. |

**Souběžná práce v SRADM.** Přidat schvalování a verzování katalogů her a programů, odborek a krajských dotačních podmínek. SkauTreg použije schválený katalog v příslušné etapě.

**První milník.** Po prvních dvou etapách půjde projít střediskovou výpravu od založení přes přiřazení organizátorů a přihlášky až po evidenci skutečné účasti na srazu.

## Jak to funguje

SkauTreg využívá spravované služby. Při běžném nasazení tak není potřeba provozovat vlastní aplikační ani databázový server.

| Technologie | K čemu slouží |
| --- | --- |
| **Next.js a React** | Zobrazují stránky, formuláře, kalendář a další části aplikace. Kód je v adresáři [`src/`](src/). |
| **Convex** | Ukládá data a spouští serverovou logiku. Když se například změní stav přihlášky, přehled účasti se může aktualizovat bez obnovení stránky. Kód je v [`convex/`](convex/). |
| **Clerk** | Zajišťuje přihlášení, registraci a uživatelské relace. |
| **Vercel** | Hostuje produkční aplikaci a náhledy změn. |

### SRADM

SRADM (SkautReg Authoritative Data Model) je samostatná část projektu pro správu a zveřejňování ověřených dat. Jeho vývojová verze má katalog základen, zastávek a spojení mezi nimi a umožňuje kontrolovat a schvalovat změny. Nasazení pro jednotlivá střediska si mohou schválená data stáhnout. Členská evidence a údaje o výpravách zůstávají v jejich vlastním nasazení.

Stejný postup schvalování se využije pro další sdílená data:

- **Krajské dotační podmínky.** Schválené podmínky použije SkauTreg při výpočtu dotace na výpravu.
- **Hry a programy.** Společná knihovna her s délkou, pomůckami a dalšími parametry, odkazy na Hranostaj a šablony programových bloků i celých schůzek.
- **Odborky.** Společný katalog odborek a jejich požadavků. Splnění konkrétní odborky eviduje oddíl u dítěte ve své instalaci.

## Jak aplikaci spustit

Budete potřebovat Node.js v LTS verzi, npm a přístup k vývojovým projektům v Clerku a Convexu.

1. **Nainstalujte závislosti** v kořeni repozitáře.

   ```bash
   npm install
   ```

2. **Připravte nastavení**. Zkopírujte [`.env.example`](.env.example) do `.env.local` a doplňte vývojové hodnoty. Pro přihlášení potřebujete `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` a `CLERK_SECRET_KEY`. Při prvním nastavení doplní Convex CLI údaje pro vybrané nasazení, včetně `NEXT_PUBLIC_CONVEX_URL`. V rozhraní Clerk nastavte JWT šablonu `convex` a v prostředí Convexu nastavte `CLERK_ISSUER_URL` na adresu vystavitele tokenu z této šablony.

3. **Spusťte backend** v prvním terminálu a nechte ho běžet.

   ```bash
   npx convex dev
   ```

4. **Spusťte webovou aplikaci** ve druhém terminálu.

   ```bash
   npm run dev
   ```

5. Otevřete [localhost:3000](http://localhost:3000).

[Podrobnosti k vývojovému prostředí](docs/developer/setup.md) · [Nastavení Gmailu přes SMTP](#odesílání-přes-gmail)

## Odesílání přes Gmail

V nastavení oddílu zadejte adresu Gmailu a heslo aplikace vytvořené v nastavení účtu Google. Podrobnosti ke staršímu připojení přes OAuth jsou v [provozní dokumentaci](docs/google-oauth-verification.md).

## Jak přispět

Máte nápad nebo jste narazili na chybu? Založte [Issue na GitHubu](https://github.com/kao-offline/SkauTreg/issues). U chyby pomohou kroky, jak ji zopakovat, a popis toho, co jste čekali.

Chcete poslat úpravu? Vytvořte si fork a vlastní větev. Pak otevřete pull request s krátkým popisem změny a uveďte, jak jste ji ověřili.

Základní kontroly před odesláním změny

```bash
npm run typecheck
npm run lint -- --quiet
npm test
```

Před vydáním navíc spusťte `npm run test:e2e`, `npm run audit:prod` a `npm run build`. Produkční build vyžaduje úplné právní, bezpečnostní a provozní nastavení popsané v [`.env.example`](.env.example).

## Nasazení

Produkce, staging a náhledy používají oddělené prostředí Clerk a Convex. Proměnná `APP_ORIGIN` určuje základní adresu přihlašovacích odkazů v e-mailech.

Před změnou produkčních dat vytvořte export, ověřte počet tabulek i kontrolní součet a změnu nejprve vyzkoušejte ve stagingu. Migrace `003_secure_capabilities` a `004_encrypt_credentials` spouští operátor ručně po záloze a kontrole počtů. Příkaz `npm run deploy:convex` slouží k výslovnému nasazení. Build a CI jej samy nespouštějí. Při návratu ke staršímu kódu se přidaná pole schématu nemažou.

Před produkčním vydáním musí odpovědná osoba nebo právník schválit texty na stránkách `/privacy` a `/tos`.

## Další dokumentace

- [Rozcestník dokumentace](docs/README.md)
- [Návod pro vedoucí](docs/user/getting-started.md)
- [Přehled serverových funkcí a integrací](docs/developer/features.md)
- [Testování](docs/testing/testing-guide.md)
- [Nasazení a přenos dat](docs/developer/deployment.md)

## Licence

Projekt je dostupný pod [licencí MIT](LICENSE).
