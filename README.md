<div align="center">

# Emo

**Sakin, hızlı ve tamamen çevrimdışı çalışan Windows ofis asistanı.**

Görevlerini, toplantılarını, notlarını ve hatırlatıcılarını tek bir modern pencerede topla — verilerin kendi bilgisayarında şifreli kalsın.

<p align="center">
  <img src="https://img.shields.io/badge/S%C3%BCr%C3%BCm-v15.0.0-2563eb?style=flat-square" alt="Sürüm" />
  <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20%2864--bit%29-0ea5e9?style=flat-square" alt="Platform" />
  <img src="https://img.shields.io/badge/Mimari-Offline--First%20%26%20AES--256--GCM-10b981?style=flat-square" alt="Gizlilik" />
  <img src="https://img.shields.io/badge/Dil-T%C3%BCrk%C3%A7e-6366f1?style=flat-square" alt="Dil" />
</p>


---

## ✨ Neden Emo?

Emo, günlük iş akışını yormadan düzenlemek için tasarlanmış yerli bir masaüstü uygulamasıdır. Tarayıcı sekmesi kalabalığı, abonelik veya zorunlu bulut hesabı yoktur; açıldığı anda hazırdır ve tamamen senin bilgisayarında çalışır.

- **🔒 Önce Gizlilik (Offline-First):** Görevlerin, toplantıların ve notların diskte yalnızca **AES-256-GCM** ve **Windows DPAPI** korumasıyla şifreli tutulur. Düz metin veritabanı, gereksiz arka plan bağlantısı veya açık port bırakılmaz.
- **🔔 6 Ofis Dostu Bildirim Sesi:** Klasik, Lo-Fi Piyano, Net Ofis (Masa Çanı), Bambu Zen, Akustik Gitar ve Minimal Saat profilleri; arka plan ses kısma (ducking) ve gece yumuşatma (`22:00–08:00`) desteğiyle.
- **🗂️ Tek Ekranda Tüm İşler:** Görevler, toplantılar, evrak ve finans kayıtları, çalışma & mola takibi, takvim, hızlı notlar, yapışkan notlar, şablonlar ve iş raporları tek çatı altında.
- **📌 Kalıcı Masaüstü Widget'ı:** Aktif görevlerini masaüstünden takip et, tek tıkla detayını aç veya tamamla.
- **🌙 Akıcı Açık / Koyu / Sistem Teması:** Hafif ve dengeli renk geçişleriyle gözü yormayan Liquid Glass arayüz.
- **💬 Yerleşik Geri Bildirim:** Sol menüdeki **Geri Bildirim** ekranından öneri veya hata bildirimi gönder; yanıt geldiğinde hem sağ sütunda hem masaüstü bildirimi olarak gör. *(İnternet yalnızca gönderim ve yanıt kontrolü sırasında kullanılır.)*
- **⚡ Otomatik Güncelleme:** Yeni sürümleri sessizce kontrol eder ve istersen tek tıkla kurar.

---

## 🚀 Kurulum

1. **Releases** sayfasından en güncel **`Emo_Setup_v15.0.0.exe`** dosyasını indir.
2. Kurulum dosyasını çalıştır *(yönetici izni gerektirmez, kullanıcı profiline kurulur)*.
3. Başlat menüsü veya masaüstü kısayolundan **Emo**'yu aç.

> Güncelleme sırasında mevcut verilerin ve şifreli yedeklerin (`%LOCALAPPDATA%\Emo`) otomatik olarak korunur.

---

## 🧩 v15.0.0 ile Gelenler

- **2. açılış düzeltmesi:** Arka planda/tepside çalışırken kısayola tekrar tıklandığında uyarı vermek yerine açık pencere otomatik öne gelir.
- **Yeni Türkçe silme onay penceresi:** Çöp kutusundaki sistem onay penceresi kaldırıldı; açık ve koyu temaya uyumlu özel onay penceresi eklendi.
- **Yumuşak tema geçişi:** Açık, koyu ve sistem temaları arasında hafif ve dengeli renk geçiş animasyonu eklendi.
- **Geri Bildirim ekranı:** 2 sütunlu ferah düzen (`Gönderdiğim Geri Bildirimler` sağda), sabit boyutlu mesaj kutusu, karanlık temaya tam uyumlu kartlar ve masaüstüne düşen geliştirici yanıtları.

---

## 🛠️ Teknoloji

| Katman | Kullanılan Teknoloji |
| :--- | :--- |
| **Arayüz** | PySide6 · Qt WebEngine · QWebChannel · Liquid Glass CSS |
| **Veri & Güvenlik** | SQLite (in-memory) · AES-256-GCM · Windows DPAPI |
| **Masaüstü & Bildirim** | Windows Toast (WinRT / `winotify`) · Sistem Tepsisi · Yerel Widget |
| **Paketleme** | PyInstaller · Inno Setup 7 |

---

