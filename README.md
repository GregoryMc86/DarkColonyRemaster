# Dark Colony Remaster

An independent fan project: a native macOS engine (C++20 + Metal, Apple Silicon) for the 1997 RTS _Dark Colony_, with two
editions in one app: **ORIGINAL** (faithful look and behaviour of the 1997 game) and **REMASTER** (same gameplay, modern presentation:
wider view and zoom, smooth camera, dynamic lighting, HD terrain on campaign missions 1–2, 4x HD interface, F12 original/HD toggle).

Website: https://gregorymc86.github.io/DarkColonyRemaster/

## Download: 0.1.1 Beta (macOS)

**[⬇ Download Dark Colony Remaster 0.1.1 Beta for Mac (zip, 208 MB)](https://github.com/GregoryMc86/DarkColonyRemaster/releases/download/v0.1.1-beta/DarkColonyRemaster-0.1.1-beta-macOS-arm64.zip)** · [release notes](https://github.com/GregoryMc86/DarkColonyRemaster/releases)

Requirements:

- Mac with Apple Silicon, macOS 14 or newer.
- The original _Dark Colony_ PC game files (not included). On first launch the app offers two choices:
  - **I have the game → Select My Game Folder…**: your installation folder, a mounted ISO, or the game ZIP (or its folder). Required:
    `dc16.exe` (Classic January 1998 build), `ANIMATE`, `GAMESTAT`, `INTRFACE`, `SCENARIO`, `SPRITES`, `ANIM.DAT`,
    `PALETTE.GIF`; optional: `SOUND`, `MUSIC`, `AVI`, `ENCYCLO`, `MISSION`, `CURSOR`. Other `dc16.exe` builds may be rejected.
  - **I don't have the game → Get the Game…**: starts the ZIP download from
    [github.com/endotermic/Dark-Colony](https://github.com/endotermic/Dark-Colony), a community repository that hosts the
    original game files (Code → Download ZIP, about 500 MB); then choose the ZIP or its folder in the app.

  The data the game needs is copied once. 0.1.1 Beta is signed with a Developer ID but not notarized: on first open use
  System Settings → Privacy & Security → Open Anyway (once).

It is a beta: bugs are expected. Please report them in [Issues](https://github.com/GregoryMc86/DarkColonyRemaster/issues).

## What's new in 0.1.1 Beta

- Security: saved games are fully validated when loaded; safer reading of game files (GIF, AVI, text tables, HD packs).
- Fixed: napalm burn sound that kept playing after leaving a mission; a broken HD image no longer leaves a hole in the interface; a game folder dropped on the menu is imported properly; disc read errors during import show a message instead of closing the app; start camera on small maps.
- Faster map loading with HD terrain.

## Roadmap

Done so far (0.1.1 Beta): campaigns, training, skirmish, ORIGINAL + REMASTER editions, smooth camera and zoom, dynamic lighting, HD terrain for missions 1–2 with animated water, 4K HD interface and text, F12 original/HD toggle.

Next, in this order: HD desert campaign maps (12) → HD animated portraits → HD jungle maps (10) → HD Atlantis maps (5 + ALIEN05) → remastered building models → remastered unit models → HD skirmish and training maps. Plans, not release dates.

## Support

Dark Colony Remaster is free and made in my spare time. If you enjoy it and would like to see more remastered maps, buildings and units, you can support further development with a coffee: ☕ [buymeacoffee.com/gmac](https://buymeacoffee.com/gmac). Thank you!

## Disclaimer

Non-commercial fan project, not affiliated with or endorsed by the original developers, publishers or rights holders of
_Dark Colony_. No original game files, executables or assets are distributed in this repository or in the releases. _Dark Colony_
and related trademarks belong to their respective owners. The HD terrain and interface artwork was newly created for this project.
Screenshots and comparisons on the website are rendered by the project's engine; ORIGINAL is the classic mode of the new engine,
not footage of the original executable.

We would welcome contact from the original creators or former team members. Please open an issue.

---

## Po polsku

Niezależny projekt fanowski: natywny silnik macOS (C++20 + Metal, Apple Silicon) dla strategii _Dark Colony_ z 1997 roku. Dwie
wersje w jednej aplikacji: **ORIGINAL** (wierny wygląd i zachowanie gry z 1997 roku) i **REMASTER** (ta sama rozgrywka, nowoczesna
prezentacja: szerszy widok i zoom, płynna kamera, dynamiczne światło, teren HD w misjach 1–2, interfejs HD 4x, F12 oryginał/HD).

**[⬇ Pobierz Dark Colony Remaster 0.1.1 Beta na Maca (zip, 208 MB)](https://github.com/GregoryMc86/DarkColonyRemaster/releases/download/v0.1.1-beta/DarkColonyRemaster-0.1.1-beta-macOS-arm64.zip)** · [opis wydania](https://github.com/GregoryMc86/DarkColonyRemaster/releases). Wymagania: Mac z Apple Silicon,
macOS 14 lub nowszy oraz pliki oryginalnej gry na PC. Przy pierwszym uruchomieniu: **Mam grę → Wskaż folder mojej gry…**
(własna instalacja, ISO albo ZIP z grą lub jego folder; wymagane `dc16.exe` z wersji Classic ze stycznia 1998 r., `ANIMATE`, `GAMESTAT`,
`INTRFACE`, `SCENARIO`, `SPRITES`, `ANIM.DAT`, `PALETTE.GIF`; opcjonalne `SOUND`, `MUSIC`, `AVI`, `ENCYCLO`, `MISSION`,
`CURSOR`) albo **Nie mam gry → Pobierz grę…** (pobieranie ZIP z
[github.com/endotermic/Dark-Colony](https://github.com/endotermic/Dark-Colony), repozytorium społeczności z oryginalnymi
plikami gry, Code → Download ZIP, ok. 500 MB; potem wskaż ZIP albo jego folder). Potrzebne dane kopiują się raz. 0.1.1 Beta jest podpisana Developer ID, ale nie notaryzowana: przy pierwszym otwarciu
Ustawienia systemowe → Prywatność i ochrona → Otwórz mimo to (raz). To wersja beta: błędy zgłaszaj w
[Issues](https://github.com/GregoryMc86/DarkColonyRemaster/issues).

Projekt fanowski, bez powiązań z twórcami, wydawcami i właścicielami praw do _Dark Colony_. Nie rozpowszechniamy plików ani zasobów
oryginalnej gry. Znaki towarowe należą do ich właścicieli. Grafika HD terenu i interfejsu powstała od nowa na potrzeby projektu.

### Co nowego w 0.1.1 Beta

- Bezpieczeństwo: zapisy gry są w pełni sprawdzane przy wczytaniu; bezpieczniejsze czytanie plików gry (GIF, AVI, tabele tekstowe, paczki HD).
- Naprawione: dźwięk palenia napalmu grający po wyjściu z misji; uszkodzony obraz HD nie zostawia dziury w interfejsie; folder gry przeciągnięty na menu jest poprawnie importowany; błąd odczytu płyty przy imporcie pokazuje komunikat zamiast zamykać aplikację; kamera startowa na małych mapach.
- Szybsze wczytywanie map z terenem HD.

### Plany

Zrobione do tej pory (0.1.1 Beta): kampanie, trening, potyczki, wersje ORIGINAL i REMASTER, płynna kamera i przybliżenie, dynamiczne światło, teren HD w misjach 1–2 z animowaną wodą, interfejs i tekst HD 4K, przełącznik F12.

Dalej, w tej kolejności: mapy pustynne kampanii w HD (12) → animowane portrety w HD → mapy dżungli w HD (10) → mapy Atlantydy w HD (5 + ALIEN05) → modele budynków → modele jednostek → mapy potyczek i treningu w HD. To plany, nie terminy.

### Wsparcie

Dark Colony Remaster jest darmowy i powstaje po godzinach. Jeśli chcesz zobaczyć kolejne zremasterowane mapy, budynki i jednostki, możesz wesprzeć dalszy rozwój, stawiając mi kawę: ☕ [buymeacoffee.com/gmac](https://buymeacoffee.com/gmac). Dziękuję!
