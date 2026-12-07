# 🦐 CAMBRIAN APEX 2.5D

Gra 2,5D w jednym pliku HTML5 Canvas. Jesteś Anomalocarisem – największym drapieżnikiem oceanu kambryjskiego. Pływasz po dnie morskim, polujesz na kambryjskie zwierzęta (13 gatunków, w tym boss), rośniesz i na końcu pokonujesz bossa. Bez bibliotek i zewnętrznych plików, działa też na telefonie.

**https://nonahex-4.github.io/cambrian-apex/** – otwiera się od razu w przeglądarce, nic nie instalujesz.

<img width="1919" height="904" alt="image" src="https://github.com/user-attachments/assets/c3048923-e21c-40e9-be55-16167b9d58a4" />

## Cel gry

1. Zjedz jak najwięcej gatunków i uzupełniaj Kodeks (klawisz `C`).
2. Urośnij do masy 3,0.
3. Pokonaj Amplectobeluę – finałowego bossa i 13. gatunek w Kodeksie. Potrzebne są 3 ugryzienia.

Każda zjedzona ofiara daje energię i masę. Z masą rośnie ciało, zasięg chwytu i prędkość, a kamera lekko się oddala.

Energię zabierają ataki drapieżników i zryw. Poniżej 25 energii Anomalocaris zwalnia. Przy zerze mdleje: traci 30% masy zdobytej ponad startową i dostaje 2,5 s nietykalności. 3 omdlenia kończą grę.

## Świat

- Zapętlone dno morskie z osią głębokości Z (od dna do powierzchni).
- Roślinność i budowle z kambru: maty mikrobiologiczne (stromatolity), gąbki, ramienionogi i Siphusauctum.
- Teksturowane dno, kaustyki, promienie światła, poświata i cienie pod każdym obiektem.
- Model Anomalocarisa: 14 segmentów, 5 warstw w osi Z, 11 par falujących płetw, oczy na słupkach. Płetwy wzbijają piasek przy dnie.
- Dźwięk generowany w Web Audio API: szum głębi zależny od Z, muzyka w tle, fala przy zrywie, chrupnięcie pancerza, puls przy niskiej energii i w pobliżu bossa.
- Na telefonie wibracje przy ugryzieniu, jedzeniu i omdleniu.

## Stworzenia

| Gatunek | Gdzie | Zachowanie |
|---|---|---|
| **Pikaia** | Toń (Z 40–80) | Pływa w ławicach, szybka i zwinna – lekka zdobycz na start |
| **Trylobit** | Dno | Pełza, ucieka albo zwija się w kulkę |
| **Opabinia** | Toń (Z 30–60) | 5 oczu i trąba, ucieka szybkim zygzakiem |
| **Hallucigenia** | Dno | Kolce na grzbiecie, atak z góry rani – łap z boku |
| **Meduza** | Całe Z | Dryfuje w pionie, parzy przy kontakcie |
| **Wiwaksja** | Dno | Łuski i długie kolce, wolna. Pancerz jest za twardy, dopóki nie urośniesz |
| **Marrella** | Dno / nisko nad dnem | Chodzi w stadach, po zjedzeniu jednej reszta się rozpierzcha |
| **Ottoia** | Dno (w norach) | Drapieżny robak, wystawia trąbę i chwyta, gdy podpłyniesz blisko |
| **Canadaspis** | Dno | Skorupiak z dwuklapowym pancerzem, ucieka skokami |
| **Nectocaris** | Toń (Z 20–70) | Pływa odrzutem, w ucieczce wypuszcza chmurę atramentu |
| **Sanctacaris** | Dno | Poluje na Pikaie i Marrelle, małego gracza gryzie, przed dużym ucieka |
| **Hurdia** | Dno | Rywal – poluje na trylobity i gryzie małego gracza. Zjesz ją od masy 1,5 |
| **Amplectobelua** | Toń | **Boss.** Do masy 3,0 ściga i gryzie gracza. Od 3,0 walka w 3 fazach: ucieka, po pierwszym ugryzieniu szarżuje, w ostatniej fazie dodatkowo zmienia głębokość |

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

Tryby 2–5 są liczone na karcie graficznej (WebGL). Bez sprzętowego WebGL gra przełącza się na wersję CPU.

## Sterowanie

| Akcja | Klawiatura / mysz | Ekran dotykowy |
|---|---|---|
| Płynięcie | Ruch myszy | Przytrzymanie palca (puszczenie – hamowanie) |
| Zryw (kosztuje energię) | `LPM` | Przycisk **ZRYW** |
| Chwyt odnóżami (jedzenie) | `PPM` lub `Spacja` | Przycisk **CHWYT** |
| Nurkowanie / wynurzanie | Kółko myszy lub `W` / `S` | Przyciski **▲** / **▼** |
| Tryb obrazu | `1`–`5` lub `M` | Przycisk **Obraz** |
| Kodeks gatunków (pauza) | `C`, zamknięcie `Esc` | Przycisk **Kodeks** |
| Pauza | `P` | Otwarcie Kodeksu |
| Dźwięk | `N` | Przycisk **🔊** |
| Jakość grafiki | `Q` | Automatycznie |

## Interfejs

- Przerywany pierścień wskazuje najbliższą ofiarę, którą możesz zjeść przy obecnej masie. Zielony z napisem „NOWY” – gatunek jeszcze niezjedzony w tej grze.
- Strzałka ▲ / ▼ nad pierścieniem – ofiara jest wyżej lub niżej niż ty.
- Pierścień ciągły z napisem „CHWYT!” – ofiara jest w zasięgu odnóży.
- Od masy 3,0 czerwona strzałka na krawędzi ekranu wskazuje bossa.
- Pasek u góry: masa, liczba gatunków, życia (♥), czas gry i życie bossa.

## Postęp

Kodeks, rekord czasu, liczba gier i zwycięstw oraz ustawienie dźwięku zapisują się w przeglądarce (localStorage).

## Wydajność

- Grafika dobiera jakość automatycznie (3 poziomy). Na telefonie gra startuje bez poświaty, a przy spadku płynności obniża rozdzielczość.
- Małe i odległe stworzenia rysowane są w uproszczonej formie.
- Na telefonie widoczny wycinek świata jest taki sam w pionie i w poziomie.

## Wskazówki

- Każdą ofiarę łapiesz ręcznie: `PPM` / `Spacja` albo przycisk **CHWYT**. Odnóża sięgają przed siebie, na podobnej głębokości.
- Hallucigenię łap z boku, nie z góry.
- Ottoię złapiesz, gdy jest wysunięta z nory – pływaj nisko (Z < 35).
- Wiwaksja i Sanctacaris wymagają większej masy – wróć do nich po kilku posiłkach.
- Pilnuj energii: nie używaj zrywu bez potrzeby i omijaj drapieżniki, dopóki jesteś mały.
- Przed szarżą bossa pojawia się migający czerwony pierścień – wtedy uskocz w bok.
- Po każdym ugryzieniu boss na chwilę się wyrywa. Dogonisz go zrywem, jeśli masz zapas energii.

## Parametry gry

Wszystkie liczby rozgrywki (obrażenia, koszty, progi masy, liczebność i pancerz gatunków, parametry bossa) są w obiekcie `CFG` na początku skryptu.

## Uruchomienie

Pobierz `index.html` i otwórz w dowolnej przeglądarce.

## Historia zmian

- 2026-12-07: optymalizacja wersji mobilnej, energia i omdlenia, walka z bossem w 3 fazach, ręczny chwyt, znacznik ofiary, zapis postępu, muzyka, tryby obrazu na WebGL.

## Licencja

MIT. Szczegóły w pliku `LICENSE`.
