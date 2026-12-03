# Przydatne toxy

Gotowe komponenty do przeciągnięcia do sieci. W środku są po angielsku, każdy ma w sobie
notatkę `README` z opisem parametrów i wyjść.

Najwygodniej wrzucić je do Palette: skopiuj pliki do `Dokumenty\Derivative\Palette`,
potem w Palette kliknij prawym na **My Components → Refresh Folder**.

| Plik | Do czego |
|---|---|
| [`data_reader.tox`](data_reader.tox) | Wczytuje dane z API, pliku albo Arkusza Google. Wklejasz adres w **Source** i dostajesz tabelę oraz kanały CHOP. Czyta JSON, CSV, Excel (.xlsx i stary .xls), LibreOffice (.ods), XML/RSS i ZIP-y z danymi. Radzi sobie z tabelami z GUS-u czy Eurostatu: tytułami nad tabelą, scalonymi komórkami, polskimi przecinkami. |
| [`data_player.tox`](data_player.tox) | Wybiera z listy rekordów jedną wartość na kanał, żeby dało się nią sterować parametrem. Tryb **Play** przechodzi przez dane w czasie (np. tydzień pogody w minutę), tryb **Live** pokazuje zawsze najnowszy rekord. |
| [`data_reader_example.tox`](data_reader_example.tox) | Przykład z instancjami: trzęsienia ziemi z ostatniego tygodnia zapalają się na mapie w kolejności, w jakiej się wydarzyły. |
| [`autosave.tox`](autosave.tox) | Zapisuje projekt co kilka minut, ale tylko wtedy, gdy coś zmieniłeś. Poprzednie wersje lądują w folderze `Backup`, tak jak przy Ctrl+S. |

## Jak używać danych

```
data_reader  ->  data_player  ->  null  ->  select  ->  math (Range)  ->  parametr
```

1. **data_reader** – w Source wklej adres, np.
   `https://api.open-meteo.com/v1/forecast?latitude=52.23&longitude=21.01&hourly=temperature_2m&past_days=7`
   Status pokaże, ile rekordów przyszło. Wyjście `columns` mówi, jakie kanały powstały i w jakim zakresie są wartości.
2. **data_player** – podłącz do wyjścia `raw` czytnika. W **Time Channel** wybierz kolumnę z datą.
   Bez odtwarzacza parametr dostaje całą listę naraz i wartości skaczą.
3. **select** – wybierz jeden kanał, np. `temperature_2m`.
4. **math** – na stronie Range przelicz zakres danych na zakres parametru, np. -5…25 °C na 0…1.
5. Na końcu daj null i wpisz jego wartość w parametr, np. w Radius: `op('null1')[0]`.

Dane bez klucza do poćwiczenia: Open-Meteo (pogoda), USGS (trzęsienia ziemi), NBP (kursy walut),
IMGW (pomiary ze stacji), GUS BDL, Eurostat, World Bank, Arkusze Google udostępnione „każdy, kto ma link”.
