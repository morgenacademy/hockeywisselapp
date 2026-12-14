# Landingspagina hockeywisselapp.nl

Een wachtlijstpagina voor de Hockeywisselapp: wat de app doet, en een formulier
om je aan te melden. Gewone HTML en CSS, zonder build.

| Bestand | Wat |
| --- | --- |
| `index.html` | De pagina zelf, met het aanmeldformulier |
| `bedankt.html` | Waar je na het aanmelden op landt |
| `stijl.css` | De opmaak van beide pagina's |
| `netlify.toml` | Instellingen voor de Netlify-site van deze map |

## Waarom een aparte map en een aparte site

De app draait op de root van zijn eigen Netlify-site, en coaches hebben hem als
app op hun telefoon gezet. Zet je de landingspagina in dezelfde site, dan moet de
app naar een ander pad en raken die installaties hun startadres kwijt. Als losse
site blijven de twee volledig gescheiden: een merge die alleen `landing/` raakt,
verandert niets aan de app.

## Eenmalig instellen in Netlify

1. **Add new site → Import an existing project**, kies deze repo.
2. Zet **Base directory** op `landing`. Netlify leest dan `landing/netlify.toml`.
3. **Branch to deploy**: `main`.
4. Onder **Domain management** voeg je `hockeywisselapp.nl` toe, en
   `www.hockeywisselapp.nl` als alias.
5. Bij Hostnet (waar het domein staat) zet je de DNS om naar wat Netlify bij
   stap 4 opgeeft. Voor het kale domein is dat een A-record, voor `www` een CNAME
   naar de `.netlify.app`-naam van de site.

## Waar de aanmeldingen heen gaan

Het formulier gebruikt nu **Netlify Forms** (`data-netlify="true"`). Netlify
vangt elke inzending op; je vindt ze in de site onder **Forms → wachtlijst**.
Daar kun je ook een mail per aanmelding instellen of alles als CSV exporteren.

Velden: `email` (verplicht), `naam`, `rol`, `speelvorm`, `club`. Het verborgen
veld `bot-veld` is een honeypot: een inzending waarin dat gevuld is, gooit
Netlify weg als spam.
