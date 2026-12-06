# Osobní stránka – Filip Zítek

Vlasní osobní webová stránka v HTML a CSS. Podle pravidel WCAG 2.2 úrovně A a AA.

## Pages

[https://f1lip-ek.github.io/osobni-stranka](https://f1lip-ek.github.io/osobni-stranka)

## Media rules

| Pravidlo | Co se mění | Proč |
| --- | --- | --- |
| `@media (prefers-color-scheme: dark)` | Přepíná barvy do tmavé palety, mírně ztmavuje obrázky a přidává poloprůhledné pozadí karet. | Web v tmavém prostředí nebo v noci neoslňuje. |
| `@media (prefers-contrast: more)` | Nastavuje barvy na úroveň WCAG AAA, zesiluje rámečky, podtrhuje odkazy a ruší pozadí s přechody. | Zajišťuje maximální čitelnost pro uživatele se slabším zrakem. |
| `@media (prefers-color-scheme: dark) and (prefers-contrast: more)` | Přepíná vysoký kontrast (WCAG AAA) do čistě černého pozadí s bílým textem a výrazným žlutým/fialovým zvýrazněním. | Zachovává maximální čitelnost i při současně zapnutém tmavém režimu a vysokém kontrastu. |
| `@media (prefers-reduced-motion: reduce)` | Vypíná plynulé rolování, všechny animace, přechody i posuny karet. | Pohyb na stránce by mohl citlivým uživatelům způsobovat nevolnost nebo závratě. |
| `@media (prefers-reduced-transparency: reduce)` | Nahrazuje poloprůhledné pozadí karet plnou barvou a vypíná `backdrop-filter`. | Průhlednost a rozostření za textem snižují čitelnost. |
| `@media (prefers-reduced-transparency: reduce) and (prefers-color-scheme: dark)` | Přepíná poloprůhledné pozadí karet v tmavém režimu na plnou tmavě modrou a vypíná `backdrop-filter`. | Zabraňuje přepsání tmavého režimu světlou barvou při zapnutém omezení průhlednosti. |
| `@media (forced-colors: active)` | Ruší stíny karet a nastavuje okraje karet, tlačítek i viditelný fokus systémovými barvami (`CanvasText`, `ButtonBorder`, `Highlight`). | Web zůstává plně čitelný a ovladatelný v režimu vysokého kontrastu systému Windows. |
