# Instalacja Fali na Macu

[← Fala](README.pl.md) · [English](INSTALL.md) · [Poradnik](PORADNIK.md)

## 1. Sprawdź swojego Maca

Otwórz menu ** → Ten Mac** w lewym górnym rogu ekranu. Sprawdź dwa pola.

- **Czip** powinien należeć do rodziny Apple M, np. M1, M2, M3 lub nowszej.
- **macOS** powinien mieć wersję **26 lub nowszą**. Kliknij numer wersji, jeśli potrzebujesz więcej informacji.

Wydanie 1.2.0 jest przeznaczone dla Maców z Apple Silicon. Na Macu z procesorem Intel, w systemie Windows oraz na iPhonie ta wersja nie zadziała. Sonorę możesz doinstalować później, jeśli korzystasz ze słuchawek Sony WH-1000XM6.

## 2. Pobierz właściwy plik

1. [Pobierz Falę 1.2.0 na Maca](https://github.com/donrafau/Fala/releases/download/v1.2.0/Fala-1.2.0-arm64.dmg) (5,2 MiB). Jeśli przeglądarka zapyta o miejsce, wybierz **Pobrane**.
2. Jeśli korzystasz ze [strony wydania](https://github.com/donrafau/Fala/releases/tag/v1.2.0), rozwiń **Assets** i kliknij **Fala-1.2.0-arm64.dmg**. Archiwa **Source code** zawierają dokumentację i zrzuty ekranu. Plik **SHA256SUMS.txt** służy do sprawdzenia pobranego obrazu.
3. Kliknij uśmiechniętą ikonę **Finder** w Docku. Na pasku bocznym wybierz **Pobrane**. Możesz też nacisnąć **⌥⌘L** w Finderze.

### Jak sprawdzić plik przed otwarciem

Pobierz plik z repozytorium **donrafau/Fala**. Otwórz Terminal za pomocą Spotlight (naciśnij **⌘Spacja**, wpisz **Terminal** i naciśnij Return). Jeśli plik ma oryginalną nazwę i leży w Pobranych, skopiuj poniższe polecenie, wklej je do Terminala i naciśnij Return. Polecenie tylko odczytuje plik.

```sh
shasum -a 256 "$HOME/Downloads/Fala-1.2.0-arm64.dmg"
```

Porównaj pierwsze 64 znaki wyniku z [sumą wydania](https://github.com/donrafau/Fala/releases/download/v1.2.0/SHA256SUMS.txt).

```text
cf8cd9d6aa8075cbacc959f0fea86ef9839accceb0a54b209ab8c35c227ee144
```

Jeśli pobrany plik ma inną nazwę, wpisz w Terminalu `shasum -a 256`, dodaj spację i przeciągnij plik DMG z Findera do okna Terminala. Naciśnij Return. **Jeśli suma się różni, przerwij instalację.** Zgodność potwierdza, że plik odpowiada temu wydaniu. Samą decyzję o zaufaniu do wydawcy podejmujesz osobno.

## 3. Skopiuj aplikację

1. Kliknij dwukrotnie **Fala-1.2.0-arm64.dmg**. Jeżeli okno nie pojawi się samo, w Finderze wybierz dysk **Fala** w sekcji **Miejsca**.
2. W otwartym oknie przeciągnij ikonę **Fala** na skrót **Aplikacje**. Zaczekaj na zakończenie kopiowania. Jeśli instalujesz nowszą wersję, najpierw zamknij dotychczasową Falę z paska menu. Potwierdź zastąpienie tylko wtedy, gdy chcesz ją zaktualizować.
3. W Finderze kliknij przycisk wysuwania ⏏ obok dysku **Fala**. Plik DMG możesz zachować jako kopię instalatora.
4. W Finderze naciśnij **⇧⌘A**, żeby otworzyć **Aplikacje**. Kliknij dwukrotnie **Fala**. Jeśli system zapyta, czy otworzyć aplikację pobraną z internetu, sprawdź nazwę i źródło.

## 4. Gdy macOS nie może zweryfikować dewelopera

Wersja 1.2.0 ma podpis lokalny ad hoc. Brakuje jej podpisu Developer ID i notaryzacji Apple. Jeśli Fala już się uruchomiła, przejdź do punktu 5.

> **Zatrzymaj się**, jeśli macOS zgłasza złośliwe oprogramowanie, uszkodzony plik lub zagrożenie dla komputera. Również w razie wątpliwości co do pochodzenia pliku zrezygnuj z otwierania.

Jeżeli problem dotyczy wyłącznie weryfikacji dewelopera, ufasz źródłu i suma się zgadza, możesz zezwolić na otwarcie tej kopii Fali zgodnie z [instrukcją Apple](https://support.apple.com/pl-pl/102445).

1. Zamknij komunikat po próbie uruchomienia Fali z folderu **Aplikacje**.
2. Otwórz ** → Ustawienia systemowe → Prywatność i ochrona**.
3. Przewiń w dół do sekcji ochrony. Odszukaj komunikat dotyczący **Fali** i wybierz **Otwórz mimo to**.
4. Jeśli macOS o to poprosi, potwierdź Touch ID lub hasłem i wybierz **Otwórz** w kolejnym oknie.
5. [Według Apple](https://support.apple.com/pl-pl/guide/mac-help/mh40616/mac) przycisk jest dostępny przez około godzinę po próbie uruchomienia. Jeśli go brakuje, spróbuj ponownie otworzyć Falę z folderu Aplikacje. Na służbowym Macu zapytaj administratora.

Pozostaw włączone zabezpieczenia macOS. Żadne polecenie w Terminalu nie jest potrzebne do nadania wyjątku.

## 5. Wybierz język i urządzenia

Po uruchomieniu poszukaj **ikony fali** obok zegara. Fala działa na pasku menu i nie ma stałej ikony w Docku. Jeśli panel jest schowany, ponownie otwórz Falę z folderu Aplikacje.

1. Kliknij ikonę fali, potem koło zębate → **Ogólne** (General). W wierszu **Język / Language** wybierz **Polski** lub **English**. Zmiana działa od razu. Po aktualizacji z wersji jednojęzycznej Fala zachowuje język polski. [Zobacz to ustawienie](media/general-light.png)
2. Włącz **Uruchamiaj po zalogowaniu**, jeśli Fala ma startować razem z Makiem. Przy pierwszej instalacji skrót globalny, komunikaty i autostart są wyłączone.
3. Wróć do panelu na pasku menu. W **Wyjściu** kliknij nazwę słuchawek lub głośników. O wyborze informuje znacznik ✓.
4. W **Wejściu** wybierz mikrofon. Przykładowo możesz połączyć słuchawki Bluetooth z mikrofonem MacBooka.

## 6. Przyznaj dostęp tylko do potrzebnych funkcji

Do samego wybrania wejścia i wyjścia nie trzeba włączać odsłuchu ani pomiarów. W **Ogólne → Pomiary i prywatność** skorzystaj z przycisku **Uprawnienia…** przy wybranej funkcji.

| Funkcja | O co może poprosić macOS |
| --- | --- |
| Wykres wejścia, odsłuch przez mikrofon MacBooka | Mikrofon |
| Wykres wyjścia i przyciszanie w Click to Chat | Dźwięk systemowy. Opcja może znajdować się w sekcji nagrywania ekranu i dźwięku systemowego. |
| Bezpośrednie sterowanie trybem otoczenia Sony | Bluetooth dla aplikacji sterującej słuchawkami. Gdy obie działają razem, jest nią Sonora. |

Język systemowych pytań o uprawnienia zależy od macOS. Jeśli macOS poprosi o ponowne otwarcie programu, zamknij go z paska menu i uruchom z Aplikacji. [Więcej o prywatności](SECURITY.md#polski)

**Następny krok** · [Ustaw kolejność urządzeń i przetestuj Click to Chat](PORADNIK.md) · [Zobacz panel](media/README.md) · [Zgłoś problem](https://github.com/donrafau/Fala/issues/new/choose)
