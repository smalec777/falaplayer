<p align="center"><img src="logo.png" width="112" alt="Logo FalaPlayer"></p>
<h1 align="center">FalaPlayer</h1>
<p align="center">Radio internetowe i własna muzyka w jednym odtwarzaczu, na Windows, Linuksa i Androida.</p>
<p align="center"><b><a href="../../releases/latest">Pobierz najnowszą wersję</a></b> · <a href="#english">English</a></p>

## Co potrafi

- **Radio:** wyszukiwanie stacji w czterech katalogach naraz, własna lista z logo i flagami, historia utworów, import i eksport list M3U i PLS.
- **Muzyka z dysku lub telefonu:** całe foldery, także z sieci domowej (NAS, inny komputer). Albumy grają bez przerw między utworami.
- **Okładki albumów** z plików, z folderu albo dobrane automatycznie.
- **Korektor** z gotowymi i własnymi ustawieniami, także osobnymi dla wybranego albumu.
- **Playlisty** układane jednym naciśnięciem + przy utworach, kolejka, wyłącznik czasowy, a na telefonie budzik, widżet i Android Auto.
- **Wizualizacje w rytm muzyki**, także jako wygaszacz: fale wokół okładki oraz Kropla i Kryształ, które rysują wzory z granych nut. Do tego skórki; wszystko po polsku i po angielsku.

## Jak wygląda

<p align="center"><img src="zrzuty/pc-stacje.jpg" width="100%" alt="Windows: lista stacji, a obok odtwarzacz z falami wokół okładki"></p>
<p align="center"><img src="zrzuty/pc-muzyka.jpg" width="32%" alt="Windows: albumy z folderu z muzyką"> <img src="zrzuty/pc-playlista.jpg" width="32%" alt="Windows: układanie playlisty, przy każdym utworze przycisk +"> <img src="zrzuty/pc-korektor.jpg" width="32%" alt="Windows: korektor dźwięku"></p>
<p align="center"><img src="zrzuty/pc-kropla.jpg" width="49%" alt="Wygaszacz Kropla: wzory z granych nut wokół okładki"> <img src="zrzuty/pc-krysztal.jpg" width="49%" alt="Wygaszacz Kryształ: mozaika z granych nut wokół okładki"></p>
<p align="center"><img src="zrzuty/telefon-stacje.jpg" width="16%" alt="Android: stacje"> <img src="zrzuty/telefon-muzyka.jpg" width="16%" alt="Android: albumy"> <img src="zrzuty/telefon-playlista.jpg" width="16%" alt="Android: układanie playlisty"> <img src="zrzuty/telefon-fale.jpg" width="16%" alt="Android: odtwarzacz z falami wokół okładki"> <img src="zrzuty/telefon-kropla.jpg" width="16%" alt="Android: odtwarzacz z Kroplą"> <img src="zrzuty/telefon-korektor.jpg" width="16%" alt="Android: korektor dźwięku"></p>

<p align="center"><sub>Stacje, wykonawcy i okładki na zrzutach są zmyślone. / The stations, artists and covers shown are made up.</sub></p>

## Który plik wybrać

| System | Plik | Jak zainstalować |
|---|---|---|
| Windows 10 i 11 | `FalaPlayer-…-setup.exe` | uruchom i przejdź przez instalator |
| Windows, bez instalacji | `FalaPlayer-…-portable.exe` | uruchom, gdzie chcesz |
| Android 8.0 lub nowszy | `FalaPlayer-….apk` | otwórz na telefonie i pozwól na instalowanie z tego źródła |
| Ubuntu, Debian, Mint, Pop!_OS | `fala_…_amd64.deb` | `sudo apt install ./fala_…_amd64.deb` |
| Inny Linux (x64) | `FalaPlayer-…-x86_64.AppImage` | nadaj prawo uruchamiania i otwórz |

**Windows może pokazać ostrzeżenie „nieznany wydawca”**, bo program nie ma płatnego certyfikatu. Kliknij „Więcej informacji”, a potem „Uruchom mimo to”.

**Telefon może zaproponować skanowanie**, bo aplikacja nie pochodzi ze Sklepu Play.

## Aktualizacje

Od wersji 1.18.0 program raz dziennie sprawdza, czy jest tu nowsza wersja, i pokazuje dyskretny pasek. Pobieranie zaczyna się dopiero po kliknięciu. Nową wersję instaluje się na starą: stacje, muzyka i ustawienia zostają. Sprawdzanie można wyłączyć w Ustawieniach.

Sumy SHA-256 plików są przy każdym wydaniu, a program sam je sprawdza. APK jest zawsze podpisany tym samym kluczem, odcisk certyfikatu SHA-256:

```
62b9b02e475a485b1f2d258fdb73da8e90678690b86d67661a7145ffe01a85c4
```

## Prywatność

Nie ma kont, reklam ani statystyk. Lista stacji, muzyka i ustawienia zostają na Twoim urządzeniu. Program łączy się ze stacjami, których słuchasz, z katalogami stacji i serwerami ich logo, z GitHubem po informację o nowej wersji oraz ze stronami z okładkami, które otworzysz w programie. Gdy brakuje okładki, pyta o nią iTunes, podając wykonawcę i tytuł albo album; można to wyłączyć w Ustawieniach.

## To repozytorium

Są tu tylko gotowe pliki do pobrania; kod źródłowy nie jest publiczny. Biblioteki użyte w programie i ich licencje: [LICENCJE.md](LICENCJE.md). Błąd albo pomysł możesz zgłosić w zakładce [Issues](../../issues).

---

<a name="english"></a>
## English

FalaPlayer plays internet radio and your own music on Windows, Linux and Android. It searches four station directories at once, plays albums without gaps, finds album covers, reads folders from your home network, and has an equalizer with optional settings for each album. The interface is in Polish and English.

**[Download the latest version](../../releases/latest)** and pick the file for your system from the table above. Windows may warn about an unknown publisher because the program has no paid certificate: choose “More info”, then “Run anyway”.

From version 1.18.0 the app checks here once a day for a newer version. Nothing is downloaded until you click, and you can turn the check off in Settings. There are no accounts, ads or tracking. This repository holds ready builds only; the source code is not public.
