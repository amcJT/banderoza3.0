# Scalona lista zakupów materiałowych

Data opracowania: 2026-03-26

## 1. Status dokumentu

To jest `aktualna, scalona wersja` dokumentów materiałowych z folderu `planowanie`.

Zastępuje jako dokument nadrzędny:

- `wstepna-lista-zakupow-materialowych-poziom-zero-fundament.md`
- `lista-materialow-stan-0.md`
- `lista-zakupow-materialowych-konstrukcja-etapami.md`

Stare pliki zostają w folderze jako wersje robocze i historia pracy, ale do zakupów i rozmów z wykonawcami należy odwoływać się przede wszystkim do tego dokumentu.

## 2. Na jakiej podstawie przygotowano listę

Lista została scalona na podstawie:

- `1 - Architektura/00 - Opis.pdf`
- `1 - Architektura/01 - SAD - PZT.pdf`
- `1 - Architektura/02 - ARCH - PT - Dom - Sadowie - 2025_12_18-Zestaw warstw 1-50.pdf`
- `1 - Architektura/03 - ARCH - PT - Dom - Sadowie - 2025_12_18-Rzut parteru 1-50.pdf`
- `2 - Konstrukcja/Opis techniczny_Sadowie.pdf`
- `2 - Konstrukcja/PTK-01.pdf`
- `2 - Konstrukcja/PTK-05.pdf`
- `2 - Konstrukcja/PL250303700 RB - Parter (v0r3)_ZEST.pdf`
- `2 - Konstrukcja/Zestawienie drewna konstrukcyjnego.pdf`
- `3 - Instalacje sanitarne/Sadowie opis SANIT druk.pdf`
- `3 - Instalacje sanitarne/Charakterystyka enegetyczna.pdf`
- `4 - Instalacje elektryczne/02_Opis techniczny_Sadowie.pdf`

Zasada opisu w tym pliku:

- `Źródło` = informacja wprost odczytana z projektu
- `Obliczenie` = ilość policzona z geometrii / wzoru na podstawie projektu
- `Założenie przedmiarowe` = robocze założenie do zakupów, którego projekt nie podaje wprost

## 3. Najważniejsze parametry potwierdzone z projektu

### Fundamenty

- posadowienie bezpośrednie na `ławach i stopach fundamentowych`
- beton fundamentów `C25/30 W8`
- stal zbrojeniowa `AIIIN-B500B`
- chudy beton pod fundamenty `gr. 10 cm`
- ściany fundamentowe z `pustaków szalunkowych zalewowych`
- ława `Łf1.1 = 650 x 300 mm`, łączna długość `90,50 mb`
- ława `Łf1.2 = 800 x 300 mm`, łączna długość `1,91 mb`
- stopa `sf1.1 = 2500 x 2500 x 300 mm`
- stopa `sf1.2 = 1600 x 1600 x 300 mm`

Źródło:

- `2 - Konstrukcja/Opis techniczny_Sadowie.pdf`
- `2 - Konstrukcja/PTK-01.pdf`
- `2 - Konstrukcja/PTK-05.pdf`

### Termoizolacja fundamentu

Z zestawu warstw architektury dla ściany fundamentowej wynika:

- `termoizolacja XPS = 20 cm`

To jest parametr, o który pytałeś: `styropian / XPS na fundament ma mieć 20 cm`.

Uwaga wykonawcza:

- w projekcie warstw zapis występuje jako `XPS`, więc nie chodzi o zwykły styropian elewacyjny EPS, tylko o `XPS`.

Źródło:

- `1 - Architektura/02 - ARCH - PT - Dom - Sadowie - 2025_12_18-Zestaw warstw 1-50.pdf`
- odczyt z warstw `SZ3 / SZ4`: `20 TERMOIZOLACJA`
- odczyt z opisu warstw ściany fundamentowej: `TERMOIZOLACJA - XPS`

### Podłoga na gruncie

- termoizolacja podłogi na gruncie: `EPS 037`, `15 cm`

Źródło:

- `3 - Instalacje sanitarne/Charakterystyka enegetyczna.pdf`

### Strop

- strop `Rectobeton 20+4`
- powierzchnia stropu `209,73 m2`

Źródło:

- `2 - Konstrukcja/PL250303700 RB - Parter (v0r3)_ZEST.pdf`

### Dach

- `obliczenie`: rzut poziomy dachu z geometrii więźby `PTK-04` = `ok. 211,55 m2`
- `obliczenie`: kąt połaci z przekrojów `wd-1`, `wd-2` i `krokwi skrajnych` = `30°`
- `obliczenie`: powierzchnia połaci dachu = `211,55 / cos 30° = ok. 244,3 m2`

Źródło:

- `2 - Konstrukcja/PTK-04.pdf`
- rozbicie rzutu:
- lewa część dachu: `9,09 x 13,70 = 124,53 m2`
- prawa część dachu: `19,15 x 4,545 = 87,02 m2`

Uwaga:

- to jest powierzchnia połaci liczona po spadku
- nie odejmowałem komina ani drobnych przebić dachowych

### Drewno konstrukcyjne

- drewno klasy `C24`
- objętość łączna z zestawienia: `11,42 m3`

Źródło:

- `2 - Konstrukcja/Zestawienie drewna konstrukcyjnego.pdf`

## 4. Fundamenty – ilości policzone

## 4.1. Beton konstrukcyjny fundamentów

### Ława Łf1.1

Podstawa:

- długość `90,50 m`
- szerokość `0,65 m`
- wysokość `0,30 m`

Źródło:

- `2 - Konstrukcja/PTK-01.pdf` - długość całkowita `Lcałk. ~= 90,50 mb`
- `2 - Konstrukcja/PTK-05.pdf` - przekrój `650 x 300 mm`

Obliczenie:

- `90,50 x 0,65 x 0,30 = 17,65 m3`

### Ława Łf1.2

Podstawa:

- długość `1,91 m`
- szerokość `0,80 m`
- wysokość `0,30 m`

Źródło:

- `2 - Konstrukcja/PTK-01.pdf` - długość całkowita `Lcałk. ~= 1,91 mb`
- `2 - Konstrukcja/PTK-05.pdf` - przekrój `800 x 300 mm`

Obliczenie:

- `1,91 x 0,80 x 0,30 = 0,46 m3`

### Stopa sf1.1

Obliczenie:

- `2,50 x 2,50 x 0,30 = 1,88 m3`

Źródło:

- `2 - Konstrukcja/PTK-01.pdf`
- `2 - Konstrukcja/PTK-05.pdf`

### Stopa sf1.2

Obliczenie:

- `1,60 x 1,60 x 0,30 = 0,77 m3`

Źródło:

- `2 - Konstrukcja/PTK-01.pdf`
- `2 - Konstrukcja/PTK-05.pdf`

### Suma betonu konstrukcyjnego fundamentów

- `20,75 m3`

### Ilość zakupowa z zapasem 5%

- `21,8 m3`

## 4.2. Chudy beton pod fundamenty

Obliczenie z rzutów ław i stóp przy grubości `10 cm`:

- pod ławami i stopami łącznie: `6,92 m3`

Ilość zakupowa z zapasem 5%:

- `7,3 m3`

Źródło:

- `2 - Konstrukcja/Opis techniczny_Sadowie.pdf` - `chudy beton C8/10 gr. 10 cm`
- `2 - Konstrukcja/PTK-01.pdf`
- `2 - Konstrukcja/PTK-05.pdf`

## 4.3. Zbrojenie fundamentów

Podstawa:

- `PTK-05.pdf`

### Masa stali odczytana z `PTK-05`

- ławy `łf1.1 + łf1.2` - `1987,7 kg`
- stopy `sf1.1 + sf1.2` - `170,2 kg`
- słupy `s1.1` - `108,5 kg` (`6 szt.`)
- słupy `s1.2` - `48,9 kg` (`3 szt.`)
- słupy `s1.3 + s1.4 + s1.5` - `136,5 kg`

### Suma stali fundamentów i słupów

- `2451,8 kg`
- do zamówienia z zapasem 5%: `ok. 2,58 t`

### Rozbicie orientacyjne wg średnic

- `fi 8` - `ok. 503,3 kg`
- `fi 10` - `ok. 766,4 kg`
- `fi 12` - `ok. 1182,2 kg`

Do zamówienia:

- stal `B500B` - `ok. 2,58 t` z zapasem
- drut wiązałkowy
- dystanse pod zbrojenie

Źródło:

- `2 - Konstrukcja/PTK-05.pdf`
- wartości odczytane z tabel: `łf1.1, łf1.2`, `sf1.1, sf1.2`, `s1.1`, `s1.2`, `s1.3, s1.4, s1.5`

Uwaga:

- masa stali jest już policzona z tabel zbrojeniowych; nie jest to przeliczenie „na oko”
- zapas 5% to `założenie przedmiarowe` do zakupu

## 4.4. Ściany fundamentowe

### Co wynika bezpośrednio z projektu

- ściana fundamentowa ma grubość `24 cm`
- ściany fundamentowe są z `pustaków szalunkowych zalewowych`
- występują trzy poziomy posadowienia ław: `-1,05`, `-1,30`, `-1,55`
- z przekrojów `PTK-05` wynika odpowiadająca im wysokość ściany nad ławą:
- dla ławy na `-1,05` - ściana `75 cm`
- dla ławy na `-1,30` - ściana `100 cm`
- dla ławy na `-1,55` - ściana `125 cm`

Źródło:

- `2 - Konstrukcja/PTK-01.pdf` - rzędne posadowienia na planie fundamentów
- `2 - Konstrukcja/PTK-05.pdf` - przekroje schodków i wysokości ścian fundamentowych
- `1 - Architektura/02 - ARCH - PT - Dom - Sadowie - 2025_12_18-Zestaw warstw 1-50.pdf` - warstwa `24`

### Przedmiar roboczy ścian fundamentowych

- łączna długość ław `łf1.1`, a więc bazowa długość ścian fundamentowych: `90,50 mb`
- `obliczenie`: średnia wysokość robocza ścian z rozkładu rzędnych na `PTK-01` i przekrojów z `PTK-05` = `ok. 0,95 m`
- `obliczenie`: powierzchnia jednej strony wszystkich ścian fundamentowych `ok. 86 m2`
- `obliczenie`: geometryczna objętość całego pasa ścian `90,50 x 0,24 x 0,95 = ok. 20,6 m3`

### Pustaki szalunkowe

- `założenie przedmiarowe`: moduł handlowy pustaka `50 x 24 x 25 cm`
- przy takim module wychodzi `ok. 8 szt./m2`
- `obliczenie`: `86 m2 x 8 szt./m2 = ok. 688 szt.`
- do zakupu roboczo: `ok. 720 - 760 szt.` z zapasem docinek i uszkodzeń

### Beton do zalania pustaków

- projekt potwierdza technologię `pustak zalewowy`, ale nie podaje producenta i zużycia mieszanki na `1 m2`
- `obliczenie`: geometryczne maksimum ściany to `ok. 20,6 m3`
- realne zamówienie betonu do zalania pustaków trzeba przyjąć `z karty wybranego systemu pustaka`, bo od tego zależy objętość komór

### Hydroizolacja pionowa i XPS 20 cm po zewnętrznej stronie

- `obliczenie`: zewnętrzny obrys fundamentu z geometrii `PTK-01` to `ok. 67,4 mb`
- `obliczenie`: średnia wysokość robocza zewnętrznej ściany fundamentowej `ok. 0,96 m`
- `obliczenie`: powierzchnia pionowej hydroizolacji i `XPS 20 cm` po zewnętrznej stronie = `ok. 65 m2`
- do zakupu roboczo: `72 m2` `XPS 20 cm`
- do zakupu roboczo: `72 m2` hydroizolacji pionowej

### Hydroizolacja pozioma

- trzeba przewidzieć ją pod ścianami konstrukcyjnymi na wierzchu ścian fundamentowych
- ilość do zamówienia najlepiej liczyć z finalnego rozwinięcia wszystkich osi ścian nośnych na etapie murowania

Uwaga:

- liczba pustaków i powierzchnia izolacji są już rozpisane `roboczo`
- beton do zalania pustaków nadal wymaga `wyboru konkretnego systemu pustaka`, bo tego projekt nie podaje

## 5. Stan zero – warstwy i materiały

## 5.1. Podłoga na gruncie

Przyjęta powierzchnia robocza:

- `245,98 m2` powierzchni zabudowy

### Folia / warstwa rozdzielająca

Obliczenie:

- `245,98 x 1,10 = 270,58 m2`

Do zakupu:

- `271 m2`

Źródło:

- `1 - Architektura/00 - Opis.pdf`
- `1 - Architektura/03 - ARCH - PT - Dom - Sadowie - 2025_12_18-Rzut parteru 1-50.pdf`
- powierzchnia bazowa: `powierzchnia zabudowy 245,98 m2`
- zapas 10% = `założenie przedmiarowe`

### EPS 037 15 cm

Obliczenie:

- `245,98 x 0,15 = 36,90 m3`
- z zapasem 5%: `38,74 m3`

Do zakupu:

- `38,7 - 39,0 m3`

Źródło:

- `3 - Instalacje sanitarne/Charakterystyka enegetyczna.pdf` - `EPS 037 gr. 15 cm`
- powierzchnia bazowa z architektury: `245,98 m2`
- zapas 5% = `założenie przedmiarowe`

### Wylewka 5 cm

Obliczenie:

- `245,98 x 0,05 = 12,30 m3`
- z zapasem 5%: `12,91 m3`

Do zakupu:

- `12,9 m3`

Źródło:

- `1 - Architektura/02 - ARCH - PT - Dom - Sadowie - 2025_12_18-Zestaw warstw 1-50.pdf`
- powierzchnia bazowa z architektury: `245,98 m2`
- zapas 5% = `założenie przedmiarowe`

### Podsypka / podbudowa 20 cm

Obliczenie:

- `245,98 x 0,20 = 49,20 m3`
- z zapasem 10%: `54,12 m3`

Do zakupu:

- `ok. 54 m3`

Źródło:

- `1 - Architektura/02 - ARCH - PT - Dom - Sadowie - 2025_12_18-Zestaw warstw 1-50.pdf`
- powierzchnia bazowa z architektury: `245,98 m2`
- zapas 10% = `założenie przedmiarowe`

## 5.2. Kanał samochodowy

Z rzutu parteru:

- prefabrykowany kanał samochodowy `450 x 125 x 170 cm`

Do zakupu:

- `1 szt.`

Źródło:

- `1 - Architektura/03 - ARCH - PT - Dom - Sadowie - 2025_12_18-Rzut parteru 1-50.pdf`

## 5.3. Przepusty i instalacje w stanie zero

### Rozpisanie branżowe

| Branża | Element / medium | Średnica / przekrój potwierdzone w projekcie | Długość potwierdzona w projekcie | Źródło | Uwaga |
|---|---|---|---|---|---|
| wod.-kan. | doprowadzenie wody do budynku | `PE40` na zewnątrz, `PP-R 32` do budynku | brak długości wprost na rysunku | `3 - Instalacje sanitarne/SANIT - PT - Dom - Sadowie - sanit druk_ 0.pdf`, `..._1.pdf` | do wykonania min. `1 przepust` przez fundament |
| kanalizacja sanitarna | odpływ z budynku do oczyszczalni / zbiornika | `PVC 160x4,9 mm SN-8` | `10,40 m + 3,00 m + 19,00 m = 32,40 m` | `3 - Instalacje sanitarne/SANIT - PT - Dom - Sadowie - sanit druk_8.pdf` | średnica wyjścia z budynku pod przepust przyjąć pod `PVC160` |
| kanalizacja wewnętrzna podposadzkowa | podejścia podposadzkowe | `PVC 110`, `PVC 50` | wg rzutu, bez sumy liniowej w tekście | `3 - Instalacje sanitarne/SANIT - PT - Dom - Sadowie - sanit druk_ 1.pdf` | układać przed podłogą na gruncie |
| deszczówka | wyjście / zbiorczy przewód deszczowy | `PVC160x4,7 SN-8` | brak sumy liniowej w tekście | `3 - Instalacje sanitarne/SANIT - PT - Dom - Sadowie - sanit druk_6.pdf` | główny przepust pod deszczówkę |
| deszczówka | gałęzie od rur spustowych | `PVC110x3,2 SN-8` | brak sumy liniowej w tekście | `3 - Instalacje sanitarne/SANIT - PT - Dom - Sadowie - sanit druk_6.pdf` | kilka odcinków prowadzonych w posadzce |
| gaz | przyłącze gazu do budynku | `gPE40` w ziemi, dalej `Ø25 stal` | `25 m` dla odcinka `gPE40` | `3 - Instalacje sanitarne/SANIT - PT - Dom - Sadowie - sanit druk_5.pdf` | do wykonania `1 przepust` przez fundament |
| elektryka | WLZ do rozdzielnicy | kabel `YKY 4x10 mm2` w `Arot DVK 50` | brak długości wprost w opisie | `4 - Instalacje elektryczne/02_Opis techniczny_Sadowie.pdf` | w PZT branżowym i arch. pojawia się też zapis `N2XY-0 4x10 mm2` |
| elektryka | przyłącze operatora do ZK | `NA2XY-J 4x35 mm2` | po stronie operatora, nie do Twojego zakupu na stan zero | `4 - Instalacje elektryczne/04_WT_Tauron.PDF` | ważne tylko jako komentarz koordynacyjny |
| kominek / HVAC | kanał nawiewny do kominka | `Ø100 mm` | brak długości wprost | `3 - Instalacje sanitarne/SANIT - PT - Dom - Sadowie - sanit druk_ 2.pdf` | prowadzony pod posadzką |

### Co przewidzieć przed zasypaniem i przed posadzką

- przepust pod wodę
- przepust pod kanalizację sanitarną `PVC160`
- przepust / przepusty pod deszczówkę `PVC160` i ewentualne gałęzie `PVC110`
- przepust pod gaz `gPE40`
- przepust pod prąd / WLZ w rurze osłonowej `DVK 50`
- przepust pod kanał nawiewny kominka `Ø100`
- rezerwy pod przyszłe instalacje
- rury kanalizacji podposadzkowej
- kształtki kanalizacyjne
- rewizje
- podsypka i obsypka piaskowa pod rury

## 6. Strop Rectobeton – ilości z zestawienia

Podstawa:

- `PL250303700 RB - Parter (v0r3)_ZEST.pdf`

### Beton do stropu

Z zestawienia:

- powierzchnia `209,73 m2`
- zużycie `0,078 m3/m2`

Obliczenie:

- `209,73 x 0,078 = 16,36 m3`

Ilość zakupowa z zapasem 3%:

- `16,9 m3`

Źródło:

- `2 - Konstrukcja/PL250303700 RB - Parter (v0r3)_ZEST.pdf`
- zapas 3% = `założenie przedmiarowe`

### Belki

- `85 szt.`
- `487,90 mb`

Źródło:

- `2 - Konstrukcja/PL250303700 RB - Parter (v0r3)_ZEST.pdf`

### Pustaki

- `Rectobeton 12` – `49 szt.`
- `Rectobeton 20` – `1559 szt.`

Źródło:

- `2 - Konstrukcja/PL250303700 RB - Parter (v0r3)_ZEST.pdf`

### Kształtki wieńcowe

- wewnętrzne `6 szt.`
- zewnętrzne `125 szt.`

Źródło:

- `2 - Konstrukcja/PL250303700 RB - Parter (v0r3)_ZEST.pdf`

### Zbrojenie przypodporowe i siatka

- stal przypodporowa `0,140 t`
- siatka stalowa `292,39 m2`

Źródło:

- `2 - Konstrukcja/PL250303700 RB - Parter (v0r3)_ZEST.pdf`

## 7. Drewno konstrukcyjne

Podstawa:

- `Zestawienie drewna konstrukcyjnego.pdf`

Do zakupu:

- drewno `C24` – `11,42 m3`

Dodatkowo osobno:

- łączniki ciesielskie
- blachy i kątowniki
- śruby / wkręty / gwoździe systemowe
- kotwy `M12`
- impregnat

Źródło:

- `2 - Konstrukcja/Zestawienie drewna konstrukcyjnego.pdf`
- łączniki, kotwy i impregnat = `założenie zakupowe`, nie osobne pozycje ilościowe z projektu

## 8. Co jest policzone dokładnie, a co jeszcze wymaga doprecyzowania

### Policzone dokładnie lub z małym, kontrolowanym zapasem

- beton fundamentów
- chudy beton
- masa stali fundamentów i słupów z `PTK-05`
- zewnętrzna powierzchnia `XPS 20 cm` i hydroizolacji - jako `przedmiar roboczy`
- strop Rectobeton
- drewno konstrukcyjne
- EPS podłogi
- folia
- wylewka
- podsypka
- kanał samochodowy

### Wymaga jeszcze rozpisania przed ostatecznym zamówieniem

- ostateczny producent i moduł pustaka szalunkowego
- zużycie betonu do zalania pustaków wg karty wybranego systemu
- końcowe ilości hydroizolacji poziomej po rozrysowaniu wszystkich osi ścian nośnych
- brakujące długości liniowe części tras branżowych, których PDF nie podaje wprost tekstowo

## 9. Lista zakupowa w skrócie

### Fundamenty

- [ ] beton `C25/30 W8` – `21,8 m3`
- [ ] chudy beton – `7,3 m3`
- [ ] stal `B500B` – `ok. 2,58 t` z zapasem
- [ ] drut wiązałkowy
- [ ] dystanse
- [ ] pustaki szalunkowe zalewowe `24 cm` – `roboczo 720 - 760 szt.`
- [ ] beton do zalania pustaków – po wyborze systemu pustaka
- [ ] hydroizolacja pozioma
- [ ] hydroizolacja pionowa – `roboczo 72 m2`
- [ ] `XPS 20 cm` – `roboczo 72 m2`

### Stan zero

- [ ] folia – `271 m2`
- [ ] `EPS 037` – `38,7 - 39,0 m3`
- [ ] wylewka – `12,9 m3`
- [ ] podsypka / podbudowa – `ok. 54 m3`
- [ ] kanał samochodowy prefabrykowany – `1 szt.`
- [ ] przepusty i rury osłonowe

### Strop

- [ ] beton do stropu – `16,9 m3`
- [ ] belki Rectobeton – `85 szt.`
- [ ] pustaki Rectobeton 12 – `49 szt.`
- [ ] pustaki Rectobeton 20 – `1559 szt.`
- [ ] kształtki wieńcowe wewnętrzne – `6 szt.`
- [ ] kształtki wieńcowe zewnętrzne – `125 szt.`
- [ ] zbrojenie przypodporowe – `0,14 t`
- [ ] siatka stalowa – `292,39 m2`

### Dach / drewno

- [ ] drewno `C24` – `11,42 m3`
- [ ] łączniki ciesielskie
- [ ] kątowniki / blachy
- [ ] kotwy `M12`
- [ ] impregnat

## 10. Wniosek

Najważniejsza odpowiedź na Twoje pytanie:

- `termoizolacja fundamentu = XPS 20 cm`

Najbezpieczniejszy model pracy teraz:

- do betonu, stali, stropu i drewna możesz już pracować na ilościach z tego dokumentu,
- dla ścian fundamentowych masz już `przedmiar roboczy` pustaków, hydroizolacji i `XPS`,
- jedyna rzecz, której nie wolno jeszcze zamówić „na sztywno”, to beton do zalania pustaków bez wyboru konkretnego systemu,
- ten plik jest od teraz główną bazą zakupową w folderze `planowanie`.
