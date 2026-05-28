# Carusely IG — @liborklapec

Standalone prohlížeč Instagram carousel sad pro [@liborklapec](https://instagram.com/liborklapec).

## Co to je

Jeden HTML soubor (`index.html`), který funguje offline i online. Obsahuje:

- Přehled všech IG carousel sad (1080×1080, 8 slidů)
- Listování slidy (klávesy `←` `→`, mezi sadami `↑` `↓`, skok `1`–`8`)
- Caption ke každé sadě ve 3 variantách (krátká / střední / dlouhá) + kopírování
- Stažení jednotlivého slidu (PNG) i celé sady (ZIP s PNG + CAPTION.md)

## Deploy

Repo je propojené s Netlify. Každý push do větve `main` se automaticky nasadí na živou URL.

Nová sada → commit `index.html` → během chvíle živá na webu.

## Technické

- Žádné externí závislosti (JSZip inline, PNG jako base64)
- PNG kvantizované na 64 barev kvůli velikosti (náhled); originály v plné kvalitě jsou mimo repo
- Branding: Poppins, akcent `#0E8FE5`, pozadí `#000000`
