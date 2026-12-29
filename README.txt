JÍME SPOLU
==========

Obsah balíčku
-------------
- index.html             Hlavní aplikace.
- sw.js                  Service worker pro základní offline načítání.
- manifest.webmanifest   Nastavení instalace aplikace na plochu.
- README.txt             Tento návod.

Nahrání na GitHub
-----------------
1. Vytvoř na GitHubu veřejný repozitář (např. jime-spolu).
2. Rozbal ZIP.
3. Nahraj VŠECHNY 4 soubory přímo do kořene repozitáře.
   Důležité: index.html nesmí být schovaný v podsložce.
4. Otevři Settings -> Pages.
5. V části Build and deployment nastav:
   Source: Deploy from a branch
   Branch: main
   Folder: /(root)
6. Klikni Save a počkej na zveřejnění stránky.

Používání na iPhonu
-------------------
1. Otevři zveřejněnou GitHub Pages adresu v Safari.
2. Klepni na Sdílet -> Přidat na plochu.
3. Aplikace se pak bude otevírat jako samostatná ikona.

Upozornění k datům
------------------
Jídelníček, recepty, zásoby a nákupní seznam se ukládají lokálně
v úložišti prohlížeče na daném zařízení. Samotný GitHub je mezi
zařízeními nesynchronizuje. Před vymazáním dat Safari nebo změnou
zařízení si v aplikaci vytvoř zálohu a bezpečně ji ulož.

Offline režim
-------------
Service worker ukládá základní soubory aplikace do mezipaměti.
První otevření zveřejněné stránky vyžaduje internet. Aktualizace
aplikace se načte po zveřejnění nové verze a obnovení stránky.
