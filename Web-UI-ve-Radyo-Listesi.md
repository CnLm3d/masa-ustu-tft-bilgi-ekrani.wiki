# 📻 Web UI & Özel MP3 İnternet Radyosu Listesi

![Web Kontrol Paneli](https://raw.githubusercontent.com/CnLm3d/masa-ustu-tft-bilgi-ekrani/main/docs/media/v5_webui_radio_led.png)

![TFT Radyo Karanlık & Aydınlık Ekranlar](https://raw.githubusercontent.com/CnLm3d/masa-ustu-tft-bilgi-ekrani/main/docs/media/v5_tft_radio_screens.png)

---

## Varsayılan 8 MP3 Radyo Kanalı

Cihaz ilk açılışta canlı test edilmiş 8 kanalı otomatik olarak NVS kalıcı hafızaya kaydeder:

| # | Kanal | Akış Adresi |
|---|---|---|
| 1 | **JoyTürk** | `http://playerservices.streamtheworld.com/api/livestream-redirect/JOY_TURK_SC` |
| 2 | **Süper FM** | `http://playerservices.streamtheworld.com/api/livestream-redirect/SUPER_FM_SC` |
| 3 | **Metro FM** | `http://playerservices.streamtheworld.com/api/livestream-redirect/METRO_FM_SC` |
| 4 | **JoyTürk Akustik** | `http://playerservices.streamtheworld.com/api/livestream-redirect/JOYTURK_AKUSTIK_SC` |
| 5 | **Virgin Radio TR** | `http://playerservices.streamtheworld.com/api/livestream-redirect/VIRGIN_RADIO_SC` |
| 6 | **Power Love** | `http://listen.powerapp.com.tr/powerlove/mpeg/icecast.audio` |
| 7 | **SomaFM Groove Salad** | `http://ice1.somafm.com/groovesalad-128-mp3` |
| 8 | **Radio Paradise** | `http://stream.radioparadise.com/mp3-128` |

---

## Kendi Listenizi Oluşturma (16 Kanala Kadar)

1. `http://deskhub.local` (veya cihaz IP'si) sayfasını açın.
2. **İnternet Radyosu (PCM5102A)** kartının altındaki forma kanal adı ve doğrudan `http://` veya `https://` **MP3 (`audio/mpeg`)** yayın URL'sini yazıp **`+ Listeye Ekle`** butonuna basın.
3. İstemezseniz kanalları tek tıkla silebilir veya **`Varsayılan 8 Kanal`** butonuyla fabrika listesine dönebilirsiniz.
4. Radyo çalarken ses takılmaması için arka plan HTTPS güncellemeleri geçici olarak duraklatılır.

---

## REST API Uç Noktaları

| Uç Nokta | Metot | Açıklama |
|---|---|---|
| `/` | `GET` | Tek sayfalık Aydınlık/Karanlık uyumlu Web Kontrol Paneli |
| `/api/state` | `GET` | Tema, radyo, LED, alarmlar, piyasa ve telemetri JSON çıktısı |
| `/api/radio?act=...` | `POST` | `play&idx=`, `stop`, `toggle`, `next`, `prev`, `vol&v=`, `add`, `del&idx=`, `reset` |
| `/api/led` | `POST` | `?test=1` (Gökkuşağı testi) veya `{en, mode, bri, col}` JSON ayarı |
| `/api/theme?id=0..6` | `POST` | 7 saat temasını değiştirir |
| `/api/page?id=0..10` | `POST` | Aktif TFT sayfasını değiştirir |
| `/api/ui?light=0\|1&cyc=0\|1` | `POST` | Aydınlık/Karanlık tema ve 45 sn döngü kontrolü |
| `/api/ota` | `POST` | Multipart `.bin` dosyasıyla kablosuz OTA güncelleme |
| `/api/config` | `POST` | Şehir, koordinat, haber, alarm ve dünya saatlerini kaydeder |
| `/api/action?cmd=...` | `POST` | `refresh`, `calibrate`, `portal`, `restart` |
