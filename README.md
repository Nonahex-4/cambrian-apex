# 🦐 CAMBRIAN APEX 2.5D

Gra 2,5D w jednym pliku HTML5 Canvas. Jesteś Anomalocarisem – największym drapieżnikiem oceanu kambryjskiego. Pływasz, polujesz na trylobity i rośniesz. Bez bibliotek, bez zewnętrznych plików, działa też na telefonie.

**https://nonahex-4.github.io/cambrian-apex/** – otwiera się od razu w przeglądarce, nic nie instalujesz.

<img width="1209" height="849" alt="image" src="https://github.com/user-attachments/assets/443b651d-a745-4879-ae12-b3f902975987" />

## O co chodzi

Świat to zapętlone dno morskie z osią głębokości Z (od dna do powierzchni). Płyniesz za kursorem, nurkujesz i wynurzasz się, łapiesz ofiary odnóżami i przyciągasz do pyska. Każda zjedzona ofiara przywraca energię i zwiększa masę, więc rosną też ciało i odnóża. Licznik w rogu pokazuje głębokość, masę i zjedzone gatunki (0–5).

Gra jest nastawiona na luźne pływanie: trylobity, Opabinie i meduzy w zasięgu łapią się automatycznie (Hurdię i Hallucigenię łapiesz ręcznie), a energia nie spada do zera, więc nie da się przegrać.

Model Anomalocarisa składa się z 14 segmentów i 5 warstw w osi Z: spód z aparatem gębowym i odnóżami, 11 par falujących płetw, korpus, pancerz grzbietowy i warstwa górna z oczami na słupkach oraz wachlarzem ogonowym. Przy skręcie wyższe warstwy przesuwają się mocniej niż dolne. Każdy obiekt rzuca cień na dno. Przy dnie (Z < 15) płetwy wzbijają piasek, najmocniej podczas zrywu.

Dźwięk jest generowany w Web Audio API: szum głębinowy (im głębiej, tym niższe pasmo), fala przy zrywie i chrupnięcie pancerza.

## Tryby obrazu

Przełączanie w locie (przyciski w prawym górnym rogu, klawisze `1`–`5` albo `M`):

| # | Tryb | Opis |
|---|---|---|
| 1 | **Normalny** | Pełny kolor |
| 2 | **ASCII** | Scena zamieniona na kolorowe znaki |
| 3 | **Pixel** | Niska rozdzielczość, ograniczona paleta |
| 4 | **Termo** | Mapa ciepła – drapieżniki i ofiary świecą |
| 5 | **Sonar** | Zielony fosfor ze skanlinią |

## Stworzenia

| Gatunek | Gdzie | Zachowanie |
|---|---|---|
| **Trylobit** | Dno | Pełza, ucieka albo zwija się w kulkę |
| **Opabinia** | Toń (Z 30–60) | 5 oczu i trąba, ucieka szybkim zygzakiem |
| **Hallucigenia** | Dno | Dwa rzędy kolców na grzbiecie, atak z góry rani – łap z boku |
| **Meduza** | Całe Z | Pulsuje, dryfuje w pionie, lekko parzy |
| **Hurdia** | Dno | Rywal – poluje na trylobity i gryzie małego gracza. Zjesz ją dopiero po urośnięciu do masy 1,5 |

## Kilka wskazówek

- Z masą rośnie zasięg chwytu.
- Hallucigenię łap tylko z boku, nie nad nią.
- Hurdia ucieka przed Tobą, gdy masa przekroczy 1,5.
- Pływaj nisko (Z < 15), żeby wzbijać piasek.

## Sterowanie

| Akcja | Klawiatura / mysz | Ekran (mobile) |
|---|---|---|
| Płynięcie | Ruch myszy | Przeciągnięcie palcem |
| Zryw | `LPM` | Dotknięcie |
| Chwyt odnóżami | `PPM` lub `Spacja` | Dotknięcie dwoma palcami |
| Nurkowanie / wynurzanie | Kółko myszy lub `W` / `S` | — |
| Tryb obrazu | `1`–`5` lub `M` | Przyciski w rogu |

## Uruchomienie

Pobierz `index.html` i otwórz w dowolnej przeglądarce.

## Licencja

MIT. Szczegóły w pliku `LICENSE`.
