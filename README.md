# 🦐 CAMBRIAN APEX 2.5D

Gra 2,5D w jednym pliku HTML5 Canvas. Jesteś Anomalocarisem – największym drapieżnikiem oceanu kambryjskiego. Pływasz po dnie morskim, polujesz na kambryjskie zwierzęta (13 gatunków, w tym boss), rośniesz i na końcu pokonujesz bossa. Bez bibliotek i zewnętrznych plików, działa też na telefonie.

**https://nonahex-4.github.io/cambrian-apex/** – otwiera się od razu w przeglądarce, nic nie instalujesz.

<img width="1919" height="904" alt="image" src="https://github.com/user-attachments/assets/c3048923-e21c-40e9-be55-16167b9d58a4" />

## Cel gry

1. Zjedz 12 gatunków i uzupełniaj Kodeks (klawisz `C`).
2. Urośnij do mmaksymalnej masy.
3. Złap i zjedz Amplectobeluę – finałowego bossa i 13. gatunek w Kodeksie.

Każda zjedzona ofiara daje energię i masę. Z masą rośnie ciało, zasięg chwytu i prędkość. Energia nie spada do zera, więc nie da się przegrać – liczy się eksploracja i polowanie.

## Świat

- Zapętlone dno morskie z osią głębokości Z (od dna do powierzchni).
- Roślinność i budowle z kambru: maty mikrobiologiczne (stromatolity), gąbki, ramienionogi i Siphusauctum.
- Teksturowane dno, kaustyki, promienie światła, poświata i cienie pod każdym obiektem.
- Model Anomalocarisa: 14 segmentów, 5 warstw w osi Z, 11 par falujących płetw, oczy na słupkach. Płetwy wzbijają piasek przy dnie.
- Dźwięk generowany w Web Audio API: szum głębi zależny od Z, fala przy zrywie, chrupnięcie pancerza.

## Stworzenia

| Gatunek | Gdzie | Zachowanie |
|---|---|---|
| **Pikaia** | Toń (Z 40–80) | Pływa w ławicach, szybka i zwinna – lekka zdobycz na start |
| **Trylobit** | Dno | Pełza, ucieka albo zwija się w kulkę |
| **Opabinia** | Toń (Z 30–60) | 5 oczu i trąba, ucieka szybkim zygzakiem |
| **Hallucigenia** | Dno | Kolce na grzbiecie, atak z góry rani – łap z boku |
| **Meduza** | Całe Z | Dryfuje w pionie, lekko parzy |
| **Wiwaksja** | Dno | Łuski i długie kolce, wolna. Pancerz jest za twardy, dopóki nie urośniesz |
| **Marrella** | Dno / nisko nad dnem | Chodzi w stadach, po zjedzeniu jednej reszta się rozpierzcha |
| **Ottoia** | Dno (w norach) | Drapieżny robak, wystawia trąbę i chwyta, gdy podpłyniesz blisko |
| **Canadaspis** | Dno | Skorupiak z dwuklapowym pancerzem, ucieka skokami |
| **Nectocaris** | Toń (Z 20–70) | Pływa odrzutem, w ucieczce wypuszcza chmurę atramentu |
| **Sanctacaris** | Dno | Poluje na Pikaie i Marrelle, małego gracza gryzie, przed dużym ucieka |
| **Hurdia** | Dno | Rywal – poluje na trylobity i gryzie małego gracza. Zjesz ją od masy 1,5 |
| **Amplectobelua** | Toń | **Boss.** Do masy 3,0 ściga i gryzie gracza, od 3,0 ucieka i można ją zjeść |

Po pierwszym zjedzeniu gatunku Kodeks zapisuje jego łacińską nazwę i krótki opis.

## Tryby obrazu

Przełączanie w locie (przyciski w prawym górnym rogu, klawisze `1`–`5` albo `M`):

| # | Tryb | Opis |
|---|---|---|
| 1 | **Normalny** | Pełny kolor |
| 2 | **ASCII** | Scena zamieniona na kolorowe znaki |
| 3 | **Pixel** | Niska rozdzielczość, ograniczona paleta |
| 4 | **Termo** | Mapa ciepła – drapieżniki i ofiary świecą |
| 5 | **Sonar** | Zielony fosfor ze skanlinią |

## Sterowanie

| Akcja | Klawiatura / mysz | Ekran dotykowy |
|---|---|---|
| Płynięcie | Ruch myszy | Przeciągnięcie palcem |
| Zryw | `LPM` | Przycisk **ZRYW** |
| Chwyt odnóżami | `PPM` lub `Spacja` | Przycisk **CHWYT** |
| Nurkowanie / wynurzanie | Kółko myszy lub `W` / `S` | — |
| Tryb obrazu | `1`–`5` lub `M` | Przyciski w rogu |
| Kodeks gatunków | `C` | Przycisk **Kodeks** |

## Wskazówki

- Trylobity, Pikaie, Opabinie, Marrelle i inne drobne zwierzęta w zasięgu łapią się automatycznie. Hurdię, Hallucigenię i bossa łapiesz ręcznie.
- Hallucigenię łap z boku, nie z góry.
- Ottoię złapiesz, gdy jest wysunięta z nory – pływaj nisko (Z < 35).
- Wiwaksja i Sanctacaris wymagają większej masy – wróć do nich po kilku posiłkach.
- Gdy masa przekroczy 3,0, boss zaczyna uciekać. Użyj zrywu, żeby go dogonić.

## Uruchomienie

Pobierz `index.html` i otwórz w dowolnej przeglądarce.

## Licencja

MIT. Szczegóły w pliku `LICENSE`.
