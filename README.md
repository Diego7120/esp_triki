# triki_esphome.yaml

Konfiguracja ESPHome dla **M5Stack Atom Echo** (ESP32), która łączy się z kapslem **Triki** przez BLE, dekoduje strumień IMU i wykrywa gesty dostępne jako encje w **Home Assistant**.

---

## Wymagania

- M5Stack Atom Echo (ESP32 PICO-D4) lub dowolny ESP32
- [ESPHome](https://esphome.io) ≥ 2026.5

---

## Pierwsze uruchomienie

### 1. Znajdź MAC kapsla

Wgraj plik z domyślnym placeholderem MAC, naciśnij przycisk na Triki i sprawdź logi:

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

### 4. Wgraj przez USB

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
| `sensor.triki_bateria` | Sensor | Poziom baterii (%) z BLE Battery Service |
| `button.triki_reconnect` | Button | Ręczne rozłączenie / ponowne połączenie |

---

## Gesty

| Gest | Opis |
|---|---|
| `OBROT_PRAWO` | Obrót kapsla w prawo (min. 10°) |
| `OBROT_LEWO` | Obrót kapsla w lewo (min. 10°) |
| `ODWROCENIE` | Zmiana orientacji góra ↔ dół |
| `PODRZUCENIE` | Swobodny spadek ≥ 60 ms |

Binary sensory gestów włączają się na **1 sekundę** i automatycznie wracają do `off`.

---

## Zarządzanie połączeniem

- **Auto-rozłączenie:** po **3 minutach** braku gestu ESP rozłącza BLE
- **Blokada reconnect:** po rozłączeniu ESP czeka **310 s** zanim zacznie ponownie szukać kapsla
- **Ręczne połączenie:** naciśnij przycisk na kapslu – po 310 s ESP automatycznie się połączy

> 310 s > ~5 min uśpienia kapsla, żeby nie budzić go zaraz po zaśnięciu.

---

## Parametry detekcji gestów

Edytuj w lambdzie sensora `triki_raw_sensor`:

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

