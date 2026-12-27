# Selecta Art — Vercel preview

Responzivní portfolio v češtině a angličtině. Úvodní stránka představuje autora, tři ukázky a kontakt. Samostatné stránky `services.html`, `gallery.html`, `choice.html` a `story.html` obsahují služby, galerii, připravovaný výběr děl a celý příběh. Přepínač CZ/EN si pamatuje zvolený jazyk; anglickou verzi lze sdílet pomocí `?lang=en`. Statický HTML/CSS/JS frontend se sestaví do `public/`; kontaktní formulář používá Vercel Function v `api/contact.js`. Projekt nemá externí balíčky.

## Lokálně

```bash
npm run build
npm test
```

Vercel používá `vercel.json` (`outputDirectory: public`). Při sestavení nahradí SEO adresy doménou z `VERCEL_PROJECT_PRODUCTION_URL` a vloží CSP pro lokální skripty a JSON-LD.
Dočasný náhled na Vercelu se sestavuje s `noindex`; zdrojový HTML zůstává připravený pro finální doménu.

## Základní zabezpečení

- Vercel pro `*.vercel.app` zajišťuje HTTPS, přesměrování z HTTP a HSTS. Při přesunu na vlastní hosting znovu ověřte TLS certifikát, přesměrování a HSTS.
- `vercel.json` nastavuje ochranu proti vložení do cizí stránky, MIME sniffingu, nechtěnému sdílení zdrojů a přístupu ke kameře, mikrofonu a poloze. Sestavení přidává CSP, která povoluje jen vlastní skripty, styly, obrázky, písma a spojení.
- Kontaktní endpoint přijímá pouze JSON ze stejného původu, čte nejvýše 8 KiB dat, kontroluje pole a používá honeypot. Odpovědi se neukládají do cache a odeslání na Resend má osmivteřinový limit.
- Počítadlo pokusů v paměti funkce je jen doplňková ochrana: různé instance Vercelu ho nesdílejí. Pokud se formulář aktivuje, nastavte pro `/api/contact` také limit požadavků ve Vercel Firewallu a sledujte doručování a provoz.

## Před ostrým spuštěním

- `artist-portrait.jpg` je skutečný portrét dodaný autorem. Tři ukázky na úvodu a obsah galerie zatím zůstávají **ilustrační**; nahraďte je vlastní tvorbou a aktualizujte popisky. Stránka Selecta's Choice neuvádí žádné konkrétní dílo jako dostupné k prodeji.
- Písma Bodoni Moda a Source Serif 4 v `src/assets/fonts/` pocházejí z Google Fonts a jsou šířena s licencí OFL 1.1. Každé má v adresáři vlastní licenční soubor.
- Pro doručování formuláře nastavte v prostředí Vercelu `RESEND_API_KEY` a ověřenou odesílací adresu `RESEND_FROM_EMAIL`. Bez nich endpoint vrací 503 a stránka nabídne přímý e-mail.
- Po přesunu na finální doménu znovu sestavte web s odpovídajícím `VERCEL_PROJECT_PRODUCTION_URL`, aby souhlasily canonical, Open Graph a sitemap.
