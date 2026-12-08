# BankerDetailRelatedApplication - UI

## Layout

- **Card nested useCardBody**
    - Vnořená karta.
    - Padding: 15 px vodorovně, 10 px svisle.

- **CardRow**
    - Responzivní flex layout.
    - Na malých displejích jsou položky pod sebou, od breakpointu `md` vedle sebe.
    - Čtyři přímí potomci mají stejný flexibilní podíl šířky.

- **3× ProductInfo horizontal**
    - Číslo žádosti, produkt a stav.
    - `type`: popisek.
    - `alias`: hlavní hodnota zobrazená tučně.

- **Button**
    - Čtvrtá položka, malé terciární tlačítko.

Rozložení i odsazení řeší GDS, bez vlastního CSS a bez tabulky.

## Behavior

- Po kliknutí tlačítko nastaví lokální `isLoading` na `true` a předá `application.id` rodiči.
- Spinner řídí `isLoading`.
- Blokování řídí `isActionPending || isLoading`.
