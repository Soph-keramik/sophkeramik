# Soph.Keramik – hjemmeside

Vi har lavet en prototype på en hjemmeside til Soph.Keramik. Det er et hjemmedrevet keramikværksted, hvor alle produkterne er håndlavede og unikke.

Projektet er udarbejdet til vores eksamen på 2. semester på Multimediedesign, EK Guldbergsgade.

## Om vores projekt

Soph.Keramik sælger kun via Instagram og Facebook. Derfor forsvinder produkterne hurtigt i stories og feedet, og kunderne skal skrive privat for at købe.

Vi har lavet en hjemmeside, der giver produkterne et fast sted at være og gør dem nemmere at finde for kunderne via filtrering.

Til hendes sociale medier, Instagram og Facebook, har vi også lavet en content- og SoMe-strategi.

Siden bygger på værdiordene **keramik**, **unik** og **håndlavet**, som vi er kommet frem til i samarbejde med Soph.Keramik og gennem vores user research.

**Vi har tilføjet en kurv i navigationsmenuen for at visualisere en webshop, men man kan ikke købe noget på hjemmesiden. Der er heller ikke lavet en side til kurven.**

## Hjemmesidens funktioner

- Forside med hero-video (optaget i skolens fotostudie)
- Topbanner med praktisk information
- Produktoversigt (listview og bestseller) med filtrering på kopper, skåle og tallerkener
-
- Produktside (detailview) med billeder og produktinformation
- Hover-effekt på produktkortene
- Pop-up med medlemskab og 10 % rabat på første køb ved tilmelding til nyhedsbrevet
- "Om Soph.Keramik" og sektion om workshops
- Responsivt design til mobil og desktop

## Teknologier

- **Astro** med genbrugelige komponenter og props
- **HTML og CSS** med media queries til responsivt design
- **JavaScript** med fetch, map og filter
- **Supabase** som database, hvor produktinformationer som navn, farve, pris, materiale, beskrivelse og billeder ligger
- **Netlify** til at hoste hjemmesiden. Den opdateres automatisk, når vi pusher til GitHub via vores deployment branch

## Tilgængelighed

- Semantisk HTML
- Alt-tekster på billeder
- Tydelige kontraster og læsbar tekststørrelse
- Klar navigation og visuelt hierarki

## Mappestruktur

Vi startede projektet med kommandoen `npm create astro`, som laver en grundstruktur med de vigtigste mapper og filer. Fra starten var der en public-mappe og en src-mappe med en pages-mappe indeni.

Den struktur har vi bygget videre på. I pages ligger vores sider: forside, listview, detailview, bestsellers og om_Sophkeramik. Listview viser alle produkterne, og man kan filtrere dem med knapper på skåle, kopper og tallerkener. Bestseller viser produkter der sælger bedst og de kan også filtreres på. Detailview viser det enkelte produkt. Begge henter deres indhold fra vores database i Supabase.

I src har vi selv oprettet en assets-mappe til vores billeder, som vi har delt op i forside, omsophkeramik og svg-filer, så det er nemt at finde billederne til hver side. Derudover har vi lavet en components-mappe til de dele, vi genbruger på flere sider, en layout-mappe til det fælles layout og en styles-mappe til vores CSS.

Når vi bygger projektet, samler Astro filerne fra src og laver dem om til den færdige hjemmeside.

Sådan ser vores mappestruktur ud:

```text
/
|-- public/                     filer der bruges direkte, fx favicon
|-- src/
|   |-- assets/                 billeder og ikoner
|   |   |-- forside/            billeder til forsiden
|   |   |-- omsophkeramik/      billeder til "Om Soph.Keramik"
|   |   `-- svg-filer/          ikoner og logo
|   |-- components/             genbrugelige komponenter
|   |   |-- Footer.astro
|   |   |-- Header.astro
|   |   |-- Produktkort.astro
|   |-- layout/
|   |   |-- pagelayout.astro    fælles layout til alle sider
|   |-- pages/                  hver fil her bliver en side
|   |   |-- index.astro
|   |   |-- listview.astro
|   |   |-- detailview.astro
|   |   |-- bestsellers.astro
|   |   `-- om_sophkeramik.astro
|   `-- styles/                 Global CSS fil
|-- astro.config.mjs            Astros indstillinger
|-- package.json                Projektets pakker og kommandoer
`-- README.md
```

## Sådan kører du projektet

Kør kommandoerne i terminalen:

| Kommando          | Hvad den gør                                |
| :---------------- | :------------------------------------------ |
| `npm install`     | Installerer de pakker, projektet skal bruge |
| `npm run dev`     | Starter sitet lokalt på `localhost:4321`    |
| `npm run build`   | Bygger den færdige version til `./dist/`    |
| `npm run preview` | Viser den byggede version, før den går live |

## Lavet af

- Josephine Lykke Dollerup
- Mathilda Charlotte Jenny Leidersdorff-Menzel
- Sandra Møller Gregersen
