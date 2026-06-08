# Triki IMU – ESPHome Bridge

ESP32 (M5Stack Atom Echo) łączy się z kapslem **Triki** przez BLE, dekoduje strumień IMU i wykrywa gesty, które są dostępne jako encje w **Home Assistant** przez natywne API ESPHome.

---

## Pliki

| Plik | Opis |
|---|---|
| `triki_esphome.yaml` | Konfiguracja ESPHome dla ESP32 |
| `triki.yaml` | Pakiet HA – sensory MQTT (opcjonalne) |
| `triki_ha.yaml` | Przykładowe automatyzacje HA |
| `triki_reader.py` | Skrypt Python odczytujący Triki przez BLE na PC |
| `triki_sleep_test.py` | Skrypt mierzący czas uśpienia kapsla |
| `triki_data.csv` | Dane z ostatniego nagrania IMU |

---

## Wymagania

- **Sprzęt:** M5Stack Atom Echo (ESP32 PICO-D4) lub dowolny ESP32
- **Oprogramowanie:** [ESPHome](https://esphome.io) ≥ 2026.5

---

## Pierwsze uruchomienie

### 1. Znajdź MAC kapsla

Wgraj konfigurację z domyślnym placeholderem MAC, naciśnij przycisk na Triki i sprawdź logi:

```
Found device: Triki 2077004784  MAC: C6:EE:D1:E8:53:5B
```

### 2. Wpisz MAC do konfiguracji

```yaml
ble_client:
  - mac_address: "C6:EE:D1:E8:53:5B"   # ← Twój MAC
```

### 3. Utwórz `secrets.yaml`

```yaml
wifi_ssid: "NazwaSieci"
wifi_password: "HasloWifi"
```

### 4. Wgraj firmware przez USB

```bash
esphome run triki_esphome.yaml
```

Kolejne aktualizacje można wgrywać przez OTA.

---

## Encje w Home Assistant

| Encja | Typ | Opis |
|---|---|---|
| `text_sensor.triki_ostatni_gest` | Text | Ostatni wykryty gest |
| `binary_sensor.triki_polaczony` | Binary | Status połączenia BLE |
| `binary_sensor.triki_obrot_prawo` | Binary | Puls 1 s po obrocie w prawo |
| `binary_sensor.triki_obrot_lewo` | Binary | Puls 1 s po obrocie w lewo |
| `binary_sensor.triki_odwrocenie` | Binary | Puls 1 s po odwróceniu |
| `binary_sensor.triki_podrzucenie` | Binary | Puls 1 s po podrzuceniu |
| `sensor.triki_bateria` | Sensor | Poziom baterii (%) przez BLE Battery Service |
| `button.triki_reconnect` | Button | Ręczne rozłączenie / ponowne połączenie |

---

## Gesty

| Gest | Opis |
|---|---|
| `OBROT_PRAWO` | Obrót kapsla w prawo (min. 10°) |
| `OBROT_LEWO` | Obrót kapsla w lewo (min. 10°) |
| `ODWROCENIE` | Zmiana orientacji góra ↔ dół |
| `PODRZUCENIE` | Swobodny spadek ≥ 60 ms |

Binary sensory gestów włączają się na **1 sekundę** i automatycznie wracają do `off`. Można ich używać bezpośrednio jako wyzwalaczy w automatyzacjach HA.

---

## Zarządzanie połączeniem

- **Auto-rozłączenie:** po **3 minutach** braku jakiegokolwiek gestu ESP rozłącza BLE (oszczędność baterii kapsla)
- **Blokada reconnect:** po rozłączeniu ESP czeka **310 sekund** zanim zacznie ponownie szukać kapsla
- **Ręczne połączenie:** naciśnij przycisk na kapslu – po 310 s ESP automatycznie się połączy

> Czas 310 s jest celowo nieco dłuższy niż czas uśpienia kapsla (~5 min), żeby nie budzić go zaraz po zaśnięciu.

---

## Parametry detekcji gestów

Wszystkie wartości można zmodyfikować bezpośrednio w lambdzie `triki_raw_sensor`:

| Parametr | Wartość | Opis |
|---|---|---|
| `GYRO_ARM` | 18 °/s | Próg aktywacji pomiaru obrotu |
| `GYRO_IDLE` | 8 °/s | Poniżej tego – spoczynek |
| `ROT_DEG` | 10° | Minimalny kąt do wyzwolenia gestu |
| `IDLE_SMPL` | 5 | Próbek spokoju do zakończenia gestu |
| `FLIP_G` | 0.65 g | Próg stabilnej orientacji (odwrócenie) |
| `FF_G` | 0.35 g | Próg swobodnego spadku |
| `FF_MS` | 60 ms | Minimalna długość swobodnego spadku |
| `CD_ROT` | 500 ms | Cooldown między obrotami |
| `CD_FLIP` | 1500 ms | Cooldown między odwróceniami |
| `CD_TOSS` | 1000 ms | Cooldown między podrzuceniami |

---

## Narzędzia pomocnicze

### triki_reader.py – odczyt na PC

```bash
pip install bleak
python triki_reader.py              # zapis do triki_data.csv
python triki_reader.py --duration 30 --raw   # 30 s z podglądem surowych danych
```

### triki_sleep_test.py – pomiar czasu uśpienia

```bash
python triki_sleep_test.py
```

Naciśnij przycisk na kapslu, odłóż i nie ruszaj. Skrypt poinformuje po ilu sekundach kapsel przestał być wykrywalny.
