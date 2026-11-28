# ✅ Pinos do ESP32-S3 (38 pinos) - CONFIRMADOS

**Fonte:** Xiaozhi firmware - `bread-compact-wifi-lcd/config.h`

---

## 🎤 MICROFONE INMP441 (I2S Input)
```
WS  → GPIO 4   (Word Select)
SCK → GPIO 5   (Clock)
DIN → GPIO 6   (Data In)
```

## 🔊 AMPLIFICADOR HW-104 (Classe D Simples)
```
VCC → 5V  ou 12V (alimentação)
GND → GND (terra)
IN  → GPIO 7 (entrada de áudio)
```

**Nota:** HW-104 é analógico simples. O ESP32 precisa conversor DAC ou PWM para áudio.

## 📺 DISPLAY ST7735 84x84 (SPI)
```
DIN   → GPIO 47  (MOSI - dados)
CLK   → GPIO 21  (clock)
DC    → GPIO 40  (Data/Command)
CE    → GPIO 41  (Chip Enable)
RST   → GPIO 45  (Reset)
LIGHT → GPIO 42  (Backlight)
```

## 🔘 BOTÃO
```
GPIO 0 → BOOT (Pressiona para falar)
```

## 🔌 POWER
```
3V3 → Microfone, Display, Amplificador (VDD/VCC)
5V  → Amplificador (VIN)
GND → Todos os componentes
```

## 🔋 CAPACITORES
```
470µF 16V + (3V3) - (GND)
100nF (104) + (5V) - (GND)
```

---

## ⚠️ IMPORTANTE
- Estes pinos foram confirmados no repositório oficial do Xiaozhi
- **NÃO use GPIO 48** (reservado para LED)
- **NÃO use GPIO 18** (reservado para teste lamp)
- Todos os outros GPIOs estão disponíveis

---

## 📍 Referência
- Repositório: https://github.com/78/xiaozhi-esp32
- Arquivo: `main/boards/bread-compact-wifi-lcd/config.h`
- Placa: ESP32-S3-DevKitC-1 (38 pinos)
- Firmware: Xiaozhi

**Data de verificação:** 2026-11-28
**Status:** ✅ CONFIRMADO
