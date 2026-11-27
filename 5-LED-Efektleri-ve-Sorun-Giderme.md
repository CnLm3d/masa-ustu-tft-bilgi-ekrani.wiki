# 💡 5× WS2812B LED Efektleri, 3D Kasa & Sorun Giderme

![5-LED Durum Haritası](https://raw.githubusercontent.com/CnLm3d/masa-ustu-tft-bilgi-ekrani/main/docs/media/v5_wiring_and_led_map.png)

---

## 5-LED Otomatik Durum Efektleri (Öncelik Sırasıyla)

| Durum / Ekran | LED Efekti | Açıklama |
|---|---|---|
| **Gökkuşağı Testi** | 2.6 sn akan gökkuşağı | Web UI üzerinden **`Gökkuşağı Testi`** butonuna basıldığında |
| **Alarm Çalıyor** | ⚡ **Şimşek Efekti** | Çift beyaz yıldırım çakması, kırmızı/buz-mavi çatırtı ve gök gürültüsü sönümlemesi |
| **Gece Modu** | 🌙 **Tüm LED'lerde Amber Nefes** | Göz yormamak için 5 LED aynı anda 4 sn periyotta kısık sıcak kehribar nefes alır |
| **Odak (Pomodoro)** | 5→1 Kademeli Geri Sayım | `%100→%50` Yeşil, `%50→%20` Amber, `<%20` Kırmızı (son 10 sn flaş); Molada nefes alan Mavi |
| **İnternet Radyosu** | Canlı 5 LED VU Metre | `PCM5102A` ses seviyesine göre gerçek zamanlı Yeşil → Amber → Kırmızı çubuk |
| **Wi-Fi Kopuk / OTA** | Sarı Tarama / Mavi İlerleme | Wi-Fi yoksa sarı tarama; Wi-Fi OTA yüklenirken 0→5 LED mavi ilerleme barı |
| **Hava Durumu Sayfası** | Havanın Durumuna Göre | Güneşli (sıcak sarı ışıltı), Bulutlu (buz mavi dalga), Yağmur (cyan damlalar), Kar (beyaz ışıltı), Fırtına (mor + şimşek) |
| **Piyasa Sayfası** | Satır Bazlı Artış / Düşüş | 2.5 sn'de bir vurgulanan satıra göre **artışta sağa akan Yeşil**, **düşüşte sola akan Kırmızı**, sabitte altın vurgu |
| **Saat Ekranı** | ⏱️ **Saniyede 1 Nefes** | Seçili LED rengiyle `1000 ms` periyotta yumuşak nefes alma efekti |

---

## 3D Baskı Kasa & LED Difüzör Kapağı

![3D Baskı Kutu Önizlemesi](https://raw.githubusercontent.com/CnLm3d/masa-ustu-tft-bilgi-ekrani/main/enclosure/enclosure_preview.png)

- **[`deskhub_front_shell.stl`](https://github.com/CnLm3d/masa-ustu-tft-bilgi-ekrani/blob/main/enclosure/stl/deskhub_front_shell.stl):** Üstte 5× WS2812B LED penceresi açılmış 15° eğimli ön kasa (`0.20 mm`, `%18` dolgu, desteksiz).
- **[`wsled cap.stl`](https://github.com/CnLm3d/masa-ustu-tft-bilgi-ekrani/blob/main/enclosure/stl/wsled%20cap.stl):** Üst LED ışık difüzör kapağı (beyaz veya şeffaf PLA/PETG ile önerilir).
- **[`deskhub_back_cover.stl`](https://github.com/CnLm3d/masa-ustu-tft-bilgi-ekrani/blob/main/enclosure/stl/deskhub_back_cover.stl):** Arka kapak.

---

## Sorun Giderme (SSS)

1. **PCM5102A'dan ses gelmiyor:**
   - `SCK` pininin **`GND`**'ye bağlı olduğundan emin olun.
   - Mor `GY-PCM5102` kartlarda `XSMT` pinini hemen solundaki `A3V3` (3.3V) deliğine köprüleyin (veya arkadaki `H3L` pad'ini `H` tarafına lehimleyin).
   - Yalnızca **MP3 (`audio/mpeg`)** yayınları desteklenir (AAC yayınlarda ekranda uyarı gösterilir).
2. **Web Flasher USB portunu açmıyor:**
   - Masaüstü Google Chrome veya Microsoft Edge kullanın, veri kablolu bağlantı yapın; gerekiyorsa yükleme başlarken `BOOT` tuşunu basılı tutun.
3. **5× WS2812B LED yanmıyor veya karışık renk veriyor:**
   - Şeridin ok işaretinin (`DIN → DOUT`) doğru yönde olduğunu ve `GPIO 4` (ESP32-C3'te `GPIO 1`) hattına bağlandığını doğrulayın; adaptörünüzün en az `5V 2A` olduğundan ve ortak `GND` bağlantısından emin olun.
4. **Wi-Fi / Şehir sıfırlama:**
   - Açılışta ekrana basılı tutun veya Web UI → **Wi-Fi Kurulum Portalı**'na basın (`ESP32-DeskHub` AP → `http://192.168.4.1`).
