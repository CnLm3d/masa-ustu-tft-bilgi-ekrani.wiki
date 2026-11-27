# ⚡ Donanım Kurulumu & Pin Bağlantı Şeması

> **İnteraktif sürüm:** Her adımı tıklayarak kabloların canlı akışını izlemek için **[İnteraktif Devre Animasyonu](https://cnlm3d.github.io/masa-ustu-tft-bilgi-ekrani/#devre)** sayfasını ziyaret edebilirsiniz.

![Adım Adım Devre Kurulum Animasyonu](https://raw.githubusercontent.com/CnLm3d/masa-ustu-tft-bilgi-ekrani/main/docs/media/circuit_assembly_anim.gif)

![Donanım Bağlantı Şeması](https://raw.githubusercontent.com/CnLm3d/masa-ustu-tft-bilgi-ekrani/main/docs/media/v5_wiring_and_led_map.png)

---

## 1. 2.4" `TJCTM24024-SPI` ILI9341 + XPT2046 Dokunmatik

| Ekran Pini | ESP32 DevKit (`esp32dev`) | ESP32-C3 Mini (`esp32c3`) | Açıklama |
|---|---|---|---|
| `VCC` | **5V (VIN)** | **5V (VBUS)** | Kart arkasındaki `U1` 3.3V regülatörü için |
| `GND` | `GND` | `GND` | Ortak şase |
| `CS` | `GPIO 5` | `GPIO 7` | TFT Chip Select |
| `RESET` | `GPIO 17` | `GPIO 3` | TFT Reset |
| `DC` | `GPIO 16` | `GPIO 2` | Data / Command |
| `SDI (MOSI)` | `GPIO 23` | `GPIO 6` | SPI MOSI |
| `SCK` | `GPIO 18` | `GPIO 4` | SPI SCLK |
| `LED` | **3.3V** | **3.3V** | Arka ışık (`3.3V`) |
| `SDO (MISO)` | `GPIO 19` | `GPIO 5` | SPI MISO |
| `T_CLK / T_DIN / T_DO` | `GPIO 18 / 23 / 19` | `GPIO 4 / 6 / 5` | SPI hattıyla paralel paylaşılır |
| `T_CS` | `GPIO 27` | `GPIO 10` | Dokunmatik Chip Select (`T_IRQ` boş) |

---

## 2. Waveshare 4" RPi LCD (A) `480×320 ILI9486` (`esp32dev_4inch`)

| Waveshare 26-Pin | Sinyal | ESP32 DevKit (`esp32dev_4inch`) |
|---|---|---|
| Pin `1 / 17` (`3.3V`) / Pin `2 / 4` (`5V`) | Besleme | `3.3V` / `5V` |
| Pin `6 / 9 / 14 / 20 / 25` | `GND` | `GND` |
| Pin `18` | `LCD_RS / DC` | `GPIO 16` |
| Pin `19 / 21 / 23` | `MOSI / MISO / SCK` | `GPIO 23 / 19 / 18` |
| Pin `22 / 24 / 26` | `RST / LCD_CS / TP_CS` | `GPIO 17 / 5 / 27` |

![Waveshare 4" Arka 26-Pin Yerleşimi](https://raw.githubusercontent.com/CnLm3d/masa-ustu-tft-bilgi-ekrani/main/docs/media/waveshare_4inch_back_pinout.png)

![Gerçek Kart Fotoğrafı Üzerinde 26-Pin Haritası](https://raw.githubusercontent.com/CnLm3d/masa-ustu-tft-bilgi-ekrani/main/docs/media/waveshare_4inch_real_photo_pinout.png)

---

## 3. PCM5102A I2S Stereo DAC & 5× WS2812B LED Şerit

| Modül Pini | ESP32 DevKit (`esp32dev`) | ESP32-C3 (`esp32c3`) | Kritik Kurulum Notu |
|---|---|---|---|
| `PCM5102A VIN / GND` | `5V` / `GND` | `5V` / `GND` | Ortak güç ve şase |
| `PCM5102A SCK` | **`GND`** | **`GND`** | **Mutlaka GND'ye bağlanmalıdır** (dahili PLL saat üretir) |
| `PCM5102A BCK / LRCK / DIN` | `GPIO 26 / 25 / 22` | `GPIO 8 / 9 / 20` | I2S Saat, Sol/Sağ seçici, Veri |
| `PCM5102A XSMT` | **`A3V3` / `3.3V`** | **`3.3V`** | Mor `GY-PCM5102` kartlarda üst sıradaki `XSMT` deliğini 2 solundaki `A3V3` deliğine köprüleyin (veya `H3L → H` lehimleyin) |
| `5× WS2812B DIN` | **`GPIO 4`** (`330Ω` direnç) | **`GPIO 1`** (`330Ω` direnç) | `+5V` ve `GND` ortak; tüm sistem için en az `5V 2A` adaptör önerilir |
