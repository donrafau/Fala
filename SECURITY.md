# Download verification and privacy

[← Fala](README.md) · [Polski](#polski) · [Credits](#credits)

## Check the download

[Fala 1.2.0, build 3](https://github.com/donrafau/Fala/releases/tag/v1.2.0) for macOS 26 or later on Apple silicon is distributed as [Fala-1.2.0-arm64.dmg](https://github.com/donrafau/Fala/releases/download/v1.2.0/Fala-1.2.0-arm64.dmg) (5,404,877 bytes). Its signature is ad hoc, without Developer ID or Apple notarization. See the [installation guide](INSTALL.md) and [Apple’s explanation](https://support.apple.com/en-us/102445).

Download the DMG and [SHA256SUMS.txt](https://github.com/donrafau/Fala/releases/download/v1.2.0/SHA256SUMS.txt) to the same folder. If both are in Downloads and still have their original names, use Terminal to run the following check.

```sh
cd "$HOME/Downloads" && shasum -a 256 -c SHA256SUMS.txt
```

Look for **Fala-1.2.0-arm64.dmg: OK**. The expected SHA-256 for the DMG is

```text
cf8cd9d6aa8075cbacc959f0fea86ef9839accceb0a54b209ab8c35c227ee144
```

A matching checksum shows that the file matches the release. It cannot establish the publisher’s identity. If the check fails, or macOS reports damage or malware, stop. Keep macOS security protections enabled.

## What stays on the Mac

- Fala uses macOS audio devices. Device names, identifiers, preferences, shortcut settings and any pending Sony restoration state are stored locally. No account is required.
- The input graph and built-in mic monitoring use microphone access. The output graph and Click to Chat volume reduction use system audio access. Samples are processed in memory. Fala does not save these streams to disk or send them over the network.
- **Otoczenie Sony** uses microphones on the WH-1000XM6. The app controlling the headphones needs Bluetooth access. When paired with Sonora, that app is Sonora.
- The global shortcut is optional. Fala does not keep a key history. Spoken announcements use bundled prompts and the Polish voices installed on the Mac. Fala stores the interface language locally, separately from your audio preferences.

## Reporting problems

[GitHub issues](https://github.com/donrafau/Fala/issues/new/choose) are public. Use the template for reproducible app problems. Leave out personal device names, hardware addresses, recordings and complete logs. If a concern is sensitive, use **Security → Report a vulnerability** if available. Otherwise request a private contact channel without posting sensitive details.

## Polski

[← Fala po polsku](README.pl.md) · [Instrukcja instalacji](INSTALACJA.md) · [Informacje Apple](https://support.apple.com/pl-pl/102445)

[Fala 1.2.0, kompilacja 3](https://github.com/donrafau/Fala/releases/tag/v1.2.0) jest przeznaczona dla komputerów Mac z Apple Silicon i macOS 26 lub nowszym. Plik [Fala-1.2.0-arm64.dmg](https://github.com/donrafau/Fala/releases/download/v1.2.0/Fala-1.2.0-arm64.dmg) ma 5 404 877 bajtów. Aplikacja ma podpis ad hoc, bez podpisu Developer ID i notaryzacji Apple.

Pobierz DMG i [SHA256SUMS.txt](https://github.com/donrafau/Fala/releases/download/v1.2.0/SHA256SUMS.txt) do tego samego folderu. Jeśli oba pliki są w Pobranych pod oryginalnymi nazwami, uruchom w Terminalu poniższe polecenie.

```sh
cd "$HOME/Downloads" && shasum -a 256 -c SHA256SUMS.txt
```

Oczekiwany wynik to **Fala-1.2.0-arm64.dmg: OK**. Pełna suma SHA-256 obrazu dysku wynosi

```text
cf8cd9d6aa8075cbacc959f0fea86ef9839accceb0a54b209ab8c35c227ee144
```

Zgodna suma oznacza, że plik odpowiada wydaniu. Sama suma nie potwierdza tożsamości wydawcy. Jeśli wynik się różni lub macOS ostrzega o uszkodzeniu albo złośliwym oprogramowaniu, przerwij instalację. Pozostaw włączone zabezpieczenia systemu.

### Co zostaje na Macu

- Fala zapamiętuje lokalnie nazwy i identyfikatory urządzeń, preferencje, skrót i ewentualny stan potrzebny do przywrócenia ustawień Sony. Nie wymaga konta.
- Wykres wejścia i odsłuch z mikrofonu MacBooka wymagają dostępu do mikrofonu. Wykres wyjścia i przyciszanie wymagają dostępu do dźwięku systemowego. Aplikacja przetwarza próbki w pamięci, bez zapisywania ich na dysku i bez wysyłania przez sieć.
- **Otoczenie Sony** korzysta z mikrofonów słuchawek WH-1000XM6. Dostęp do Bluetooth jest potrzebny aplikacji sterującej słuchawkami. Gdy programy współpracują, jest nią Sonora.
- Skrót globalny jest opcjonalny. Fala nie prowadzi historii naciskanych klawiszy. Komunikaty korzystają z dołączonych nagrań oraz polskich głosów zainstalowanych na Macu. Fala przechowuje wybór języka interfejsu lokalnie, osobno od ustawień dźwięku.

### Zgłoszenia

[Zgłoszenia na GitHubie](https://github.com/donrafau/Fala/issues/new/choose) są publiczne. W formularzu opisz, jak odtworzyć problem. Pomiń prywatne nazwy, adresy urządzeń, nagrania i pełne logi. Wrażliwe informacje przekaż przez **Security → Report a vulnerability**, jeśli ta opcja jest dostępna. W przeciwnym razie poproś o prywatny kanał kontaktu bez ujawniania szczegółów.

## Credits

Fala by [donrafau](https://github.com/donrafau). The 28 Polish prompts were generated with Sound using a fictional synthetic voice. The screenshots use demonstration devices and sample readings. [Sonora](https://github.com/donrafau/Sonora) is an optional companion. Fala is independent of Apple and Sony. Product names and trademarks belong to their respective owners.

Autorem Fali jest [donrafau](https://github.com/donrafau). Do przygotowania 28 polskich komunikatów użyto fikcyjnego głosu syntetycznego w Sound. Zrzuty przedstawiają przykładowe urządzenia i odczyty. [Sonora](https://github.com/donrafau/Sonora/blob/main/README.pl.md) jest opcjonalna. Fala jest niezależna od Apple i Sony. Nazwy produktów i znaki towarowe należą do ich właścicieli.
