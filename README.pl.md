<p align="center">
  <img src="media/fala.png" width="104" alt="Ikona Fali">
</p>

<h1 align="center">Fala na Maca</h1>

<p align="center">
  <strong>Przełączaj słuchawki, głośniki i mikrofony z paska menu.</strong><br>
  Ustal, co Mac ma wybrać po odłączeniu urządzenia.
</p>

<p align="center">
  <a href="https://github.com/donrafau/Fala/releases/download/v1.1.0/Fala-1.1.0-arm64.dmg"><strong>Pobierz Falę 1.1.0 na Maca ↓</strong></a> ·
  <a href="INSTALACJA.md">Instalacja krok po kroku</a> · <a href="README.md"><strong>English</strong></a>
</p>

<p align="center">macOS 26+ · Apple silicon · Polski interfejs · 5,1 MiB</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="media/panel-dark.png">
    <img src="media/panel-light.png" alt="Wyjście na Sony WH-1000XM6 i mikrofon MacBooka w panelu Fali" width="294">
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="media/chat-dark.png">
    <img src="media/chat-light.png" alt="Click to Chat z Sonorą i wybór źródła odsłuchu" width="419">
  </picture>
</p>

**Fala** pozwala niezależnie wybrać wyjście dźwięku i mikrofon na Macu. Możesz słuchać przez słuchawki Bluetooth i mówić do mikrofonu MacBooka. Gdy podepniesz mikrofon USB, Fala może od razu go wybrać. Aplikacja działa lokalnie, bez konta i dodatkowych sterowników audio.

## Pierwsze kroki

1. [Pobierz plik DMG](https://github.com/donrafau/Fala/releases/download/v1.1.0/Fala-1.1.0-arm64.dmg) i przeciągnij **Falę** na skrót **Aplikacje**. Wysuń obraz dysku, a potem uruchom Falę z folderu Aplikacje.
2. Kliknij falę na pasku menu. W sekcji **Wyjście** wybierz słuchawki albo głośniki, a w sekcji **Wejście** wybierz mikrofon.
3. Kliknij koło zębate → **Priorytety**. Przenieś słuchawki nad głośniki. Tryb **Po odłączeniu** wybierze głośniki po utracie słuchawek. Tryb **Priorytety** dodatkowo wróci do słuchawek po ich podłączeniu.

> [!IMPORTANT]
> To wydanie ma podpis ad hoc i nie przeszło notaryzacji Apple. macOS może zablokować pierwsze uruchomienie. Sprawdź [sumę SHA-256](https://github.com/donrafau/Fala/releases/download/v1.1.0/SHA256SUMS.txt). Jeśli ufasz pobranemu plikowi, skorzystaj z [instrukcji krok po kroku](INSTALACJA.md).

## Co potrafi Fala

| Funkcja | Jak działa |
| --- | --- |
| Wybór urządzeń audio | Zmieniasz systemowe wejście i wyjście osobno. Regulujesz głośność i wyciszasz urządzenia, które to obsługują. |
| Automatyczne przełączanie | Dla każdej listy wybierasz zachowanie po odłączeniu, stałą kolejność, ostatnio podłączone urządzenie lub wybór ręczny. |
| Poziom sygnału | Mała fala przy suwaku pokazuje wykres szczytów sygnału. Pomiar kończy się po zamknięciu panelu. |
| Baterie słuchawek | Widzisz poziom naładowania, gdy macOS udostępnia dane. Najedź kursorem, aby zobaczyć szczegóły. |
| Komunikaty głosowe | Do wyboru masz 28 polskich nagrań. Własne nazwy odczyta polski głos macOS. |
| Wygląd i start | Możesz wybrać motyw systemowy, jasny lub ciemny oraz uruchamianie po zalogowaniu. |

## Click to Chat

Naciśnij skrót, żeby przyciszyć dźwięk aplikacji w słuchawkach stereo. Przytrzymaj go, jeśli chcesz słuchać otoczenia tylko do puszczenia klawiszy. Wybierz **Tylko przycisz** lub **Mikrofon MacBooka**. W drugim trybie przy połączeniu Bluetooth możesz słyszeć własny głos z opóźnieniem.

Masz **Sony WH-1000XM6**? Wybierz **Otoczenie Sony**. Dźwięki wokół Ciebie zbiorą mikrofony słuchawek. Fala obniży amplitudę dźwięku aplikacji do 20% i po zakończeniu odsłuchu przywróci poprzedni tryb. Mikrofon MacBooka pozostanie poza tym odsłuchem.

[Sonora](https://github.com/donrafau/Sonora/blob/main/README.pl.md) jest opcjonalna. Gdy obie aplikacje pracują razem, Sonora steruje słuchawkami, a Fala obsługuje skrót i przyciszanie. [Jak połączyć obie aplikacje](PORADNIK.md#sonora)

## Pomoc i pobieranie

- [Instalacja i pierwsze uruchomienie](INSTALACJA.md) · [Poradnik](PORADNIK.md) · [Galeria](media/README.md)
- [Fala 1.1.0 · kompilacja 2](https://github.com/donrafau/Fala/releases/tag/v1.1.0) · [Weryfikacja pliku i prywatność](SECURITY.md#polski) · [Zgłoś problem](https://github.com/donrafau/Fala/issues/new/choose)
- W repozytorium znajdują się instrukcje i zrzuty ekranu. Gotową aplikację pobierzesz z **Releases → Assets → Fala-1.1.0-arm64.dmg**. Automatyczne archiwa GitHuba **Source code** zawierają tylko pliki z repozytorium.

Fala jest niezależna od Apple i Sony. [Autorstwo i materiały](SECURITY.md#credits)
