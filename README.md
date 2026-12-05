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

## Jak to funguje

SkauTreg využívá spravované služby. Při běžném nasazení tak není potřeba provozovat vlastní aplikační ani databázový server.

| Technologie | K čemu slouží |
| --- | --- |
| **Next.js a React** | Zobrazují stránky, formuláře, kalendář a další části aplikace. Kód je v adresáři [`src/`](src/). |
| **Convex** | Ukládá data a spouští serverovou logiku. Když se například změní stav přihlášky, přehled účasti se může aktualizovat bez obnovení stránky. Kód je v [`convex/`](convex/). |
| **Clerk** | Zajišťuje přihlášení, registraci a uživatelské relace. |
| **Vercel** | Hostuje produkční aplikaci a náhledy změn. |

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
