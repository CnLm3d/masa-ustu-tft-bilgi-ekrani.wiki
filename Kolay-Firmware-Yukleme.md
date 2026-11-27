# 🚀 Kolay Firmware Yükleme (Tek Tıkla USB & Wi-Fi OTA)

## Yöntem 1: Tarayıcıdan Tek Tıkla USB Yükleme (En Kolay — Önerilen)

Hiçbir program (VS Code, PlatformIO, Arduino IDE) kurmadan cihazınıza doğrudan yazılım yüklemek için aşağıdaki sayfayı **Google Chrome** veya **Microsoft Edge** ile açın:

👉 **[ESP32 DeskHub v5.0.1 WebSerial Yükleyici (`cnlm3d.github.io/masa-ustu-tft-bilgi-ekrani/#flasher`)](https://cnlm3d.github.io/masa-ustu-tft-bilgi-ekrani/#flasher)**

1. Kartınızı seçin (`ESP32 DevKit 2.4"`, `ESP32 DevKit Waveshare 4"` veya `ESP32-C3 Mini 2.4"`).
2. ESP32'yi **veri destekli USB kablosu** ile bilgisayara bağlayın.
3. **`🚀 USB ile Tarayıcıdan Yükle`** butonuna basıp COM portunu seçin.
4. Bağlantı başlamazsa kart üzerindeki `BOOT` tuşuna basılı tutarken `EN/RST` tuşuna basıp bırakın.

---

## Yöntem 2: Kablosuz Wi-Fi OTA Güncelleme (`v4.0+` Kurulu Cihazlar)

Cihazınızda zaten `v4.0` veya üstü (`ota_nofs_4MB.csv`) yüklüyse kablo bağlamadan güncelleme yapabilirsiniz:

1. Tarayıcıdan `http://deskhub.local` (veya cihazın yerel IP adresi, ör. `http://192.168.1.51`) sayfasını açın.
2. En alttaki **Wi-Fi ile Güncelleme (OTA)** kartından aşağıdaki **`*_OTA.bin`** dosyasını seçip yükleyin.

---

## Hazır v5.0.1 Firmware Dosyaları ([Releases](https://github.com/CnLm3d/masa-ustu-tft-bilgi-ekrani/releases/tag/v5.0.1))

| Hedef Kart | Web UI / Wi-Fi OTA Dosyası | Sıfırdan USB `0x0` Tam İmaj |
|---|---|---|
| **ESP32 DevKit + 2.4" ILI9341** | [`esp32_deskhub_v5.0.1_esp32dev_2.4inch_OTA.bin`](https://github.com/CnLm3d/masa-ustu-tft-bilgi-ekrani/releases/download/v5.0.1/esp32_deskhub_v5.0.1_esp32dev_2.4inch_OTA.bin) | [`esp32_deskhub_v5.0.1_esp32dev_2.4inch_FULL_USB_0x0.bin`](https://github.com/CnLm3d/masa-ustu-tft-bilgi-ekrani/releases/download/v5.0.1/esp32_deskhub_v5.0.1_esp32dev_2.4inch_FULL_USB_0x0.bin) |
| **ESP32 DevKit + Waveshare 4"** | [`esp32_deskhub_v5.0.1_esp32dev_4inch_OTA.bin`](https://github.com/CnLm3d/masa-ustu-tft-bilgi-ekrani/releases/download/v5.0.1/esp32_deskhub_v5.0.1_esp32dev_4inch_OTA.bin) | [`esp32_deskhub_v5.0.1_esp32dev_4inch_FULL_USB_0x0.bin`](https://github.com/CnLm3d/masa-ustu-tft-bilgi-ekrani/releases/download/v5.0.1/esp32_deskhub_v5.0.1_esp32dev_4inch_FULL_USB_0x0.bin) |
| **ESP32-C3 Mini + 2.4" ILI9341** | [`esp32_deskhub_v5.0.1_esp32c3_2.4inch_OTA.bin`](https://github.com/CnLm3d/masa-ustu-tft-bilgi-ekrani/releases/download/v5.0.1/esp32_deskhub_v5.0.1_esp32c3_2.4inch_OTA.bin) | [`esp32_deskhub_v5.0.1_esp32c3_2.4inch_FULL_USB_0x0.bin`](https://github.com/CnLm3d/masa-ustu-tft-bilgi-ekrani/releases/download/v5.0.1/esp32_deskhub_v5.0.1_esp32c3_2.4inch_FULL_USB_0x0.bin) |

---

## Yöntem 3: PlatformIO CLI (Geliştiriciler İçin)

```powershell
# USB ile derle ve yükle (esp32dev | esp32dev_4inch | esp32c3):
pio run -e esp32dev -t upload

# Kablosuz ArduinoOTA ile güncelle:
pio run -e esp32dev -t upload --upload-port deskhub.local
```
