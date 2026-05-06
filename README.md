# 🏠 RentPL Calc

Kalkulator opłacalności inwestycji w mieszkanie pod wynajem w Polsce. Wszystko w jednym pliku HTML — działa offline, bez backendu.

**Live demo:** https://mrpawelcz.github.io/rent-pl-calc/

![PL](https://img.shields.io/badge/market-Poland-dc143c) ![License](https://img.shields.io/badge/license-MIT-blue) ![No build](https://img.shields.io/badge/build-vanilla%20HTML-green)

## Co liczy?

### 1. Zakup
- Cena, m², cena/m²
- Rynek wtórny → **PCC 2%** (auto), pierwotny → bez PCC (VAT już w cenie)
- **Taksa notarialna** liczona automatycznie wg [rozporządzenia MS](https://isap.sejm.gov.pl/) + 23% VAT + wypisy
- **Wpis do KW** (200 zł własność + 200 zł hipoteka)
- **Pośrednik** (% z VAT), inne (wypisy, prawnik, zaświadczenia)
- **Remont** (zł/m²), **meble + AGD** (ryczałt)

### 2. Kredyt hipoteczny
- LTV (max ~80% pod wynajem)
- Oprocentowanie (WIBOR/WIRON + marża)
- Okres, **rata równa (annuitetowa)** lub **malejąca**
- **Prowizja banku** (jednorazowo), **ubezpieczenie pomostowe**, ubezpieczenie nieruchomości (cesja)

### 3. Operacja (wynajem)
- Czynsz najmu, **pustostany %**
- Czynsz administracyjny (wspólnota/spółdzielnia), fundusz remontowy
- Property Manager %, bieżące utrzymanie %
- Podatek od nieruchomości, ubezpieczenie, inne

### 4. Podatek dochodowy
- **Ryczałt 8.5%** do 100 000 zł rocznego przychodu
- **Ryczałt 12.5%** powyżej tego progu
- Opcja: czynsz administracyjny refundowany przez najemcę → odliczalny od podstawy

### 5. KPI
| Metryka | Wzór |
|---|---|
| **Yield brutto** | (czynsz × 12) / cena |
| **Yield netto** | NOI / TIC |
| **Cap rate** | NOI / TIC |
| **Cash-on-Cash / ROE** | CF roczny / wkład własny |
| **Payback** | wkład własny / CF roczny |
| **NOI** | przychód − OPEX (bez kredytu i podatku) |
| **Cashflow** | NOI − rata × 12 − podatek |

### 6. Wrażliwość (scenariusze)
- Tabela ROE / CF dla różnych **stóp procentowych** (4–10%)
- Tabela ROE / CF dla różnych poziomów **pustostanów** (0–20%)

## Przykład wbudowany

Warszawa-okolice, 2-pok., 55 m², rynek wtórny:

| | |
|---|---|
| Cena | 750 000 zł |
| Czynsz najmu | 3 500 zł/m |
| Czynsz adm. | 650 zł/m |
| LTV | 70% (kredyt 525 000 zł) |
| Oprocentowanie | 7.5% |
| Okres | 25 lat |
| Pustostany | 5% |

→ Wkład własny ~330 tys., yield brutto 5.6%, scenariusz cashflow pokazuje czy się broni przy obecnych stopach.

Kliknij **„Załaduj przykład"** w UI.

## Funkcje techniczne
- ✅ Auto-zapis w localStorage
- ✅ Udostępnianie przez link (dane zakodowane w URL fragment)
- ✅ Eksport / import JSON
- ✅ Działa offline, jeden plik HTML
- ✅ Responsywny (mobile/desktop)
- ✅ Werdykt automatyczny (good/warn/bad) na podstawie wyników

## Uruchomienie lokalne

```bash
python3 -m http.server 8765
# otwórz http://localhost:8765/
```

Albo po prostu otwórz `index.html` w przeglądarce — działa.

## Założenia i ograniczenia

- Stawki podatkowe i opłaty wg stanu na **2026 r.**
- Taksa notarialna liczona wg progów rozporządzenia (maksymalne stawki) — w praktyce notariusze często stosują pełne stawki dla cen powyżej kilkudziesięciu tysięcy.
- **Rata kredytu** annuitetowa: bierzemy pierwszą ratę (a w obliczeniach średnią). Przy ratach malejących pierwsza jest najwyższa — kalkulator pokazuje pesymistyczny scenariusz.
- **Ryczałt** to obecnie jedyna opcja dla najmu prywatnego (poza JDG). Skala podatkowa nie jest tu modelowana.
- Nie uwzględnia inflacji, wzrostu czynszów, ani wzrostu wartości nieruchomości — to **kalkulator cashflow**, nie DCF.
- Nie jest poradą prawną/podatkową. Skonsultuj z księgową.

## Stack

- Vanilla HTML / CSS / JS
- Zero zależności
- Hostowane na GitHub Pages

## Licencja

MIT
