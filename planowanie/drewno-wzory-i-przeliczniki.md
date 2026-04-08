# Drewno na budowę - wzory, przeliczniki i odniesienie do tego projektu

Data opracowania: 2026-03-31

## 1. Po co jest ten plik

Ten plik ma Ci dać dwa poziomy pracy:

- `poziom 1` - co już wiemy z tego konkretnego projektu,
- `poziom 2` - proste wzory, żeby potem podmieniać metraże i szybko liczyć drewno dla innej długości fundamentów albo innej powierzchni dachu.

Zasada opisu:

- `Źródło` = dane wprost z projektu,
- `Obliczenie` = ilość policzona z geometrii lub wzoru,
- `Założenie` = parametr roboczy, który możesz później zmienić.

## 2. Co już wiemy z tego projektu

### 2.1. Drewno konstrukcyjne dachu

- całkowita objętość drewna konstrukcyjnego dachu: `11,42 m3`
- klasa drewna: `C24`

Źródło:

- `2 - Konstrukcja/Zestawienie drewna konstrukcyjnego.pdf`

### 2.2. Powierzchnia dachu

- powierzchnia połaci dachu: `ok. 244,3 m2`
- rzut poziomy dachu: `ok. 211,55 m2`
- kąt połaci przyjęty z przekrojów: `30°`

Źródło:

- `2 - Konstrukcja/PTK-04.pdf`

Obliczenie:

- lewa część rzutu dachu: `9,09 x 13,70 = 124,53 m2`
- prawa część rzutu dachu: `19,15 x 4,545 = 87,02 m2`
- razem rzut: `211,55 m2`
- po połaci: `211,55 / cos 30° = 244,3 m2`

### 2.3. Fundamenty - długości do przeliczeń szalunków

- ława `łf1.1`: `90,50 mb`
- ława `łf1.2`: `1,91 mb`
- razem ławy: `92,41 mb`
- stopa `sf1.1`: `2,50 x 2,50 x 0,30 m`
- stopa `sf1.2`: `1,60 x 1,60 x 0,30 m`

Źródło:

- `2 - Konstrukcja/PTK-01.pdf`
- `2 - Konstrukcja/PTK-05.pdf`

Uwaga:

- drewno na fundamenty nie jest w projekcie jako element stały,
- tu liczymy je jako `drewno tymczasowe do szalunków`, a nie jako drewno konstrukcyjne budynku.

## 3. Najważniejsze przeliczniki z tego projektu

### 3.1. Drewno konstrukcyjne dachu na 1 m2 połaci

Obliczenie:

- `11,42 m3 / 244,3 m2 = 0,0467 m3/m2`

Wniosek roboczy:

- na `100 m2` połaci dachu wychodzi w tym projekcie około `4,67 m3` drewna konstrukcyjnego `C24`

Uwaga:

- to jest `współczynnik z tego konkretnego dachu`,
- przy innym kącie, innym rozstawie wiązarów, lukarnach, innym obrysie albo pełnym deskowaniu ten współczynnik będzie inny.

### 3.2. Drewno szalunkowe na ławy fundamentowe

Jeżeli robisz pełne deskowanie boków ław, to:

- powierzchnia desek na ławy = `2 x długość ław x wysokość szalunku`
- objętość desek = `powierzchnia desek x grubość deski`

Wzór ogólny:

```text
A_desek_lawy [m2] = 2 x L_law [m] x h [m]
V_desek_lawy [m3] = A_desek_lawy x t_deski [m]
```

Przelicznik na `100 mb` ław:

```text
A_desek_lawy_100 = 2 x 100 x h = 200h
V_desek_lawy_100 = 200h x t_deski
```

Przykład dla wysokości szalunku `30 cm`:

- powierzchnia desek: `2 x 100 x 0,30 = 60 m2`
- dla deski `25 mm`: `60 x 0,025 = 1,50 m3`
- dla deski `32 mm`: `60 x 0,032 = 1,92 m3`

Wniosek roboczy:

- dla ław `30 cm` wysokości przy pełnym deskowaniu boków potrzeba około:
- `1,50 m3` desek `25 mm` na każde `100 mb` ław,
- `1,92 m3` desek `32 mm` na każde `100 mb` ław.

Uwaga:

- jeżeli wykop jest w gruncie zwartym i betonujesz „w grunt”, realne zużycie drewna będzie dużo mniejsze,
- przy schodkach, narożach i poprawkach dolicz zwykle `5-15%`.

### 3.3. Drewno szalunkowe na stopy fundamentowe

Wzór ogólny dla stopy prostokątnej:

```text
A_desek_stopa [m2] = obwód_stopy [m] x h [m]
V_desek_stopa [m3] = A_desek_stopa x t_deski [m]
```

Dla stopy kwadratowej `a x a`:

```text
A_desek_stopa = 4a x h
V_desek_stopa = 4a x h x t_deski
```

Przykład z tego projektu:

- `sf1.1`: `4 x 2,50 x 0,30 = 3,00 m2`
- `sf1.2`: `4 x 1,60 x 0,30 = 1,92 m2`
- razem powierzchnia desek na stopy: `4,92 m2`
- razem dla deski `25 mm`: `4,92 x 0,025 = 0,123 m3`
- razem dla deski `32 mm`: `4,92 x 0,032 = 0,157 m3`

## 4. Dach - wzory do późniejszej podmiany metrażu

W tej części zakładam, że masz już znaną powierzchnię połaci dachu `A_dachu`.

### 4.1. Drewno konstrukcyjne więźby - szybki współczynnik

Wzór roboczy z tego projektu:

```text
V_wiezby [m3] = A_dachu [m2] x 0,0467
```

Na `100 m2` połaci:

```text
V_wiezby_100 = 100 x 0,0467 = 4,67 m3
```

To jest dobry wzór do szybkiego sprawdzenia rzędu wielkości, ale nie zastępuje prawdziwego zestawienia więźby.

### 4.2. Pełne deskowanie dachu z desek

Jeżeli robisz pełne deskowanie, to najprościej:

- powierzchnia desek = powierzchnia dachu x zapas,
- objętość desek = powierzchnia desek x grubość.

Wzór ogólny:

```text
A_deskowania [m2] = A_dachu x (1 + zapas)
V_deskowania [m3] = A_deskowania x t_deski [m]
```

Przelicznik na `100 m2` dachu:

- dla zapasu `10%`: `110 m2` deskowania,
- dla deski `25 mm`: `110 x 0,025 = 2,75 m3`,
- dla deski `32 mm`: `110 x 0,032 = 3,52 m3`.

### 4.3. Łaty dachowe

Łaty liczy się z modułu pokrycia, czyli rozstawu łat `m`.

Wzór ogólny:

```text
mb_lat = A_dachu [m2] / m [m]
V_lat = mb_lat x b [m] x h [m]
```

Gdzie:

- `m` = rozstaw łat wynikający z pokrycia,
- `b x h` = przekrój łaty.

Przelicznik na `100 m2` dachu:

```text
mb_lat_100 = 100 / m
V_lat_100 = (100 / m) x b x h
```

Przykład roboczy:

Założenie:

- moduł łaty `m = 0,35 m`
- łata `40 x 60 mm`

Obliczenie dla `100 m2`:

- `mb_lat = 100 / 0,35 = 285,7 mb`
- `V_lat = 285,7 x 0,04 x 0,06 = 0,686 m3`

Wniosek roboczy:

- przy łacie `40 x 60` i module `35 cm` potrzeba około `286 mb` łat na `100 m2` dachu,
- objętościowo to około `0,69 m3` drewna.

### 4.4. Kontrłaty

Kontrłaty liczy się z rozstawu krokwi / wiązarów `r`.

Wzór ogólny:

```text
mb_kontrlat = A_dachu [m2] / r [m]
V_kontrlat = mb_kontrlat x b [m] x h [m]
```

Przelicznik na `100 m2` dachu:

```text
mb_kontrlat_100 = 100 / r
V_kontrlat_100 = (100 / r) x b x h
```

Przykład roboczy:

Założenie:

- rozstaw krokwi / wiązarów `r = 0,90 m`
- kontrłata `25 x 50 mm`

Obliczenie dla `100 m2`:

- `mb_kontrlat = 100 / 0,90 = 111,1 mb`
- `V_kontrlat = 111,1 x 0,025 x 0,05 = 0,139 m3`

Wniosek roboczy:

- przy kontrłacie `25 x 50` i rozstawie `90 cm` potrzeba około `111 mb` kontrłat na `100 m2` dachu,
- objętościowo to około `0,14 m3` drewna.

## 5. Przykłady podstawione pod ten projekt

### 5.1. Więźba konstrukcyjna

- powierzchnia dachu: `244,3 m2`
- współczynnik z projektu: `0,0467 m3/m2`
- drewno konstrukcyjne więźby: `244,3 x 0,0467 = ok. 11,42 m3`

### 5.2. Pełne deskowanie tego dachu

Dla deski `25 mm` i zapasu `10%`:

- `A_deskowania = 244,3 x 1,10 = 268,73 m2`
- `V_deskowania = 268,73 x 0,025 = 6,72 m3`

Dla deski `32 mm` i zapasu `10%`:

- `V_deskowania = 268,73 x 0,032 = 8,60 m3`

### 5.3. Łaty tego dachu

Założenie robocze:

- moduł łaty `0,35 m`
- przekrój `40 x 60 mm`

Obliczenie:

- `mb_lat = 244,3 / 0,35 = 698 mb`
- `V_lat = 698 x 0,04 x 0,06 = 1,68 m3`

### 5.4. Kontrłaty tego dachu

Założenie robocze:

- rozstaw krokwi / wiązarów `0,90 m`
- przekrój `25 x 50 mm`

Obliczenie:

- `mb_kontrlat = 244,3 / 0,90 = 271,4 mb`
- `V_kontrlat = 271,4 x 0,025 x 0,05 = 0,34 m3`

### 5.5. Szalunki ław w tym projekcie

Dla ław `92,41 mb` i wysokości szalunku `30 cm`:

- `A_desek_lawy = 2 x 92,41 x 0,30 = 55,45 m2`
- dla deski `25 mm`: `55,45 x 0,025 = 1,39 m3`
- dla deski `32 mm`: `55,45 x 0,032 = 1,77 m3`

### 5.6. Szalunki stóp w tym projekcie

- powierzchnia desek na stopy: `4,92 m2`
- dla deski `25 mm`: `0,12 m3`
- dla deski `32 mm`: `0,16 m3`

## 6. Co warto zapamiętać praktycznie

- `11,42 m3` drewna z projektu dotyczy `więźby`, nie fundamentów.
- Na fundamenty licz osobno `drewno tymczasowe do szalunków`.
- Najprostszy skrót dla tego projektu to:
- `ok. 4,67 m3` drewna konstrukcyjnego więźby na każde `100 m2` połaci dachu,
- `ok. 1,50-1,92 m3` desek na każde `100 mb` ław o wysokości `30 cm`, zależnie od grubości deski `25-32 mm`.
- Łaty i kontrłaty licz z wzoru od `powierzchni dachu`, a nie „na oko”.
- Moduł łat zawsze trzeba dopiąć do konkretnego pokrycia.

## 7. Ograniczenia tego pliku

- nie liczyłem tu sklejki / OSB pod szalunki,
- nie liczyłem stempli montażowych do stropu jako stałej pozycji zakupowej,
- nie liczyłem impregnatów, łączników i zapasu montażowego do więźby,
- wzory na łaty, kontrłaty i deskowanie są poprawne jako narzędzie do szybkiego przeliczania, ale finalny zakup zawsze trzeba sprawdzić pod konkretne pokrycie i technologię wykonawcy.
