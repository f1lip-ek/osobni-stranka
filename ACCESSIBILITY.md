# Zpráva o přístupnosti

Příklady řádků nahraďte vlastními výsledky. Zapište alespoň tři skutečné nálezy
a u každého hash commitu, který ho opravil (najdete ho v `git log --oneline`).

## Výsledky nástrojů

| Nástroj | Před opravami | Po opravách |
| --- | --- | --- |
| Lighthouse (Accessibility) | 19/19 | Neni treba nic opravovat |
| WAVE (Errors a Contrast Errors) | 0 | Neni treba nic opravovat |
| Test klávesnicí | Stranku lze projit pouze klavesnici| Neni treba nic opravovat|

## Nalezené problémy a jejich opravy

| Problém | Jak jsem ho našel | Oprava (commit) | Kritérium WCAG |
| --- | --- | --- | --- |
| odebrani sticky headeru | kontrola zadani | `59128bf` | -|
| nefunkcni :focus zamenen za :focus-visible | nefungujici kod, proto kontrola s gemini | `4548308` | -|
| uvodni text presunut do vlastniho <section> a po postupu se zadanim jsem zjistil ze ma zustat v headeru  | dalsi postup v zadani | `cda0d77` | -|

## Test media rules

| Nastavení | Co jsem při emulaci viděl | V pořádku |
| --- | --- | --- |
| prefers-color-scheme: dark | Stránka se přepne do tmavého režimu (tmavé pozadí, světlý text, upravené barvy sekcí/tabulky/odkazů); obrázky jsou mírně ztlumené a při hoveru se zesvětlí. | Ano |
| prefers-contrast: more | Zvýší se kontrast: černobílé schéma, silnější rámečky sekcí a tabulky, odkazy jsou podtržené, odstraněné stíny/dekorativní efekty. | Ano, pro dark mode i pro light mode |
| prefers-reduced-motion: reduce | Vypne se plynulé scrollování, přechody/animace i posun projektové karty při hoveru. | Ano |
| prefers-reduced-transparency: reduce | Karty projektů použijí plné neprůhledné pozadí a vypne se `backdrop-filter` (blur). | Ano |
| forced-colors: active | Stín karet zmizí, doplní se outline a prvky (rámečky/focus) použijí systémové barvy (`CanvasText`/`ButtonBorder`/`Highlight`). | Ano |

## Kritéria WCAG 2.2 úrovně A a AA

Specifikace: https://www.w3.org/TR/WCAG22/ (kritérium najdete podle čísla).
Úrovně A a AA mají dohromady 55 kritérií (31 úrovně A a 24 úrovně AA). Kritérium
4.1.1 Parsing bylo ve verzi 2.2 odstraněno, proto v tabulce není.

### 1 Perceivable (vnímatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 1.1.1 | Non-text Content | A | Splněno | Obrázky v sekcích „O mně“ a „Projekty“ mají smysluplný `alt` (`index.html`). |
| 1.2.1 | Audio-only and Video-only (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje přednahrané audio ani video. |
| 1.2.2 | Captions (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje přednahrané video. |
| 1.2.3 | Audio Description or Media Alternative (Prerecorded) | A | Nevztahuje se | Stránka neobsahuje přednahrané video. |
| 1.2.4 | Captions (Live) | AA | Nevztahuje se | Stránka neobsahuje živé audio/video. |
| 1.2.5 | Audio Description (Prerecorded) | AA | Nevztahuje se | Stránka neobsahuje přednahrané video. |
| 1.3.1 | Info and Relationships | A | Splněno | Použity sémantické prvky (`header/nav/main/section/footer`, nadpisy, seznam navigace, `table` s `caption` a `th scope`, `address`). |
| 1.3.2 | Meaningful Sequence | A | Splněno | Pořadí v DOM odpovídá vizuálnímu/čtenému pořadí (skip link, header, obsah, footer). |
| 1.3.3 | Sensory Characteristics | A | Splněno | Žádné instrukce nezávisí jen na tvaru, barvě, poloze nebo zvuku. |
| 1.3.4 | Orientation | AA | Nevztahuje se | Stránka neomezuje orientaci; responzivní layout funguje na šířku i výšku. |
| 1.3.5 | Identify Input Purpose | AA | Nevztahuje se | Stránka neobsahuje formulářová pole pro údaje uživatele. |
| 1.4.1 | Use of Color | A | Splněno | Informace nejsou sdělovány pouze barvou; odkazy/navigace mají text, rámeček nebo podtržení a focus styly. |
| 1.4.2 | Audio Control | A | Nevztahuje se | Stránka nepřehrává audio automaticky. |
| 1.4.3 | Contrast (Minimum) | AA | Splněno | Text a UI prvky používají kontrastní paletu (light/dark/high-contrast varianty v `css/style.css`); dle Lighthouse bez chyb. |
| 1.4.4 | Resize Text | AA | Splněno | Text je v `rem`/bez pevného omezení, stránka je použitelná při zvětšení textu na 200 %. |
| 1.4.5 | Images of Text | AA | Splněno | Text je vykreslen jako HTML text, ne jako obrázky textu. |
| 1.4.10 | Reflow | AA | Splněno | Responzivní layout (media queries, flex, `max-width`) bez horizontálního scrollu na 320 px. |
| 1.4.11 | Non-text Contrast | AA | Splněno | Rámečky, odkazy, tabulka a focus/hover stavy mají viditelné ohraničení/kontrast (včetně `prefers-contrast: more`). |
| 1.4.12 | Text Spacing | AA | Splněno | Layout nepoužívá pevné výšky blokující text; obsah zůstává čitelný při zvětšení řádkování/rozestupů. |
| 1.4.13 | Content on Hover or Focus | AA | Nevztahuje se | Při hover/focus se neotevírá žádný dodatečný překryvný obsah. |

### 2 Operable (ovladatelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 2.1.1 | Keyboard | A | Splněno | Všechny interaktivní prvky jsou odkazy dostupné z klávesnice (Tab/Enter), včetně skip linku a navigace. |
| 2.1.2 | No Keyboard Trap | A | Splněno | Na stránce není žádná klávesnicová past; focus lze přesunout tam i zpět. |
| 2.1.4 | Character Key Shortcuts | A | Nevztahuje se | Stránka nedefinuje žádné jednoklávesové zkratky. |
| 2.2.1 | Timing Adjustable | A | Nevztahuje se | Stránka neobsahuje časové limity. |
| 2.2.2 | Pause, Stop, Hide | A | Nevztahuje se | Stránka neobsahuje automaticky se pohybující/blikající obsah. |
| 2.3.1 | Three Flashes or Below Threshold | A | Nevztahuje se | Stránka neobsahuje blikající obsah. |
| 2.4.1 | Bypass Blocks | A | Splněno | Na začátku stránky je skip link „Přejít na obsah“ (`href="#obsah"`). |
| 2.4.2 | Page Titled | A | Splněno | Stránka má výstižný `<title>Filip Zitek – osobní stránka</title>`. |
| 2.4.3 | Focus Order | A | Splněno | Pořadí fokusu odpovídá přirozenému pořadí DOM bez vlastního `tabindex`. |
| 2.4.4 | Link Purpose (In Context) | A | Splněno | Texty odkazů jsou srozumitelné (sekce navigace, e-mail, LinkedIn, GitHub). |
| 2.4.5 | Multiple Ways | AA | Nevztahuje se | Web je tvořen jednou stránkou (není sada více webových stránek). |
| 2.4.6 | Headings and Labels | AA | Splněno | Nadpisy a popisky popisují obsah (`O mně`, `Projekty`, `Dovednosti`, `Kontakt`, caption tabulky). |
| 2.4.7 | Focus Visible | AA | Splněno | Odkazy mají viditelný focus (`:focus-visible`/hover styly, systémový highlight ve forced-colors). |
| 2.4.11 | Focus Not Obscured (Minimum) (nové) | AA | Splněno | Stránka nepoužívá sticky/fixed překryvy, fokusované prvky nejsou zakryté. |
| 2.5.1 | Pointer Gestures | A | Nevztahuje se | Stránka nevyžaduje vícedotyková ani gestová ovládání. |
| 2.5.2 | Pointer Cancellation | A | Nevztahuje se | Nejsou zde vlastní pointer akce; interakce jsou standardní odkazy. |
| 2.5.3 | Label in Name | A | Splněno | Viditelný text odkazů odpovídá jejich přístupnému názvu (nativní odkazy bez aria-label). |
| 2.5.4 | Motion Actuation | A | Nevztahuje se | Ovládání nezávisí na pohybu zařízení. |
| 2.5.7 | Dragging Movements (nové) | AA | Nevztahuje se | Stránka nevyžaduje přetahování. |
| 2.5.8 | Target Size (Minimum) (nové) | AA | Splněno | Odkazy v navigaci/kontaktu mají padding a samostatné řádky, cíle jsou dostatečně velké. |

### 3 Understandable (srozumitelnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 3.1.1 | Language of Page | A | Splněno | Kořenový prvek má `lang="cs"`. |
| 3.1.2 | Language of Parts | AA | Nevztahuje se | Obsah je jednojazyčný (čeština), bez cizojazyčných pasáží vyžadujících označení. |
| 3.2.1 | On Focus | A | Splněno | Pouhé přijetí fokusu nevyvolává změnu kontextu. |
| 3.2.2 | On Input | A | Nevztahuje se | Stránka neobsahuje formulářové vstupy. |
| 3.2.3 | Consistent Navigation | AA | Nevztahuje se | Jedná se o jednu stránku; opakovaná navigace napříč stránkami se nevyskytuje. |
| 3.2.4 | Consistent Identification | AA | Splněno | Stejné prvky jsou pojmenované a chovají se konzistentně (navigační/kontaktní odkazy). |
| 3.2.6 | Consistent Help (nové) | A | Nevztahuje se | Stránka neposkytuje mechanismy nápovědy/kontaktu opakované napříč více stránkami. |
| 3.3.1 | Error Identification | A | Nevztahuje se | Nejsou zde formuláře ani uživatelský vstup, který by mohl vyvolat chybu. |
| 3.3.2 | Labels or Instructions | A | Nevztahuje se | Stránka neobsahuje formulářové vstupy. |
| 3.3.3 | Error Suggestion | AA | Nevztahuje se | Nevznikají chyby vstupu (žádný formulář). |
| 3.3.4 | Error Prevention (Legal, Financial, Data) | AA | Nevztahuje se | Stránka neodesílá právní/finanční/data transakce. |
| 3.3.7 | Redundant Entry (nové) | A | Nevztahuje se | Uživatel nevyplňuje žádné vícekrokové/formulářové údaje. |
| 3.3.8 | Accessible Authentication (Minimum) (nové) | AA | Nevztahuje se | Stránka neobsahuje autentizaci. |

### 4 Robust (robustnost)

| Kritérium | Název | Úroveň | Stav | Kde a jak / proč ne |
| --- | --- | --- | --- | --- |
| 4.1.2 | Name, Role, Value | A | Splněno | Použity nativní HTML prvky (odkazy, tabulka, landmarky), které předávají jméno/roli/hodnotu asistivním technologiím. |
| 4.1.3 | Status Messages | AA | Nevztahuje se | Stránka nezobrazuje stavové zprávy bez změny fokusu (žádný JS/dynamický obsah). |
