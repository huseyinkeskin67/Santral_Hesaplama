# 🌬️ Klima Santrali (AHU) Psikrometrik Hesaplama Programı

Klima santrallerinin (AHU) yaz ve kış tasarım şartlarına göre psikrometrik analizini yapan, ısı geri kazanım (HRV) hesaplayan, canlı psikrometrik diyagram çizen ve **Excel / PDF** mühendislik raporu oluşturan Windows masaüstü uygulamasıdır.

---

## 📥 İndirme ve Çalıştırma (Kurulum Gerektirmez)

1. Sağ taraftaki **[Releases](../../releases)** bölümünden en güncel `.zip` paketini indirin.
2. İndirdiğiniz `.zip` dosyasını bilgisayarınızda bir klasöre çıkartın.
3. Klasörün içindeki **`Santral Hesaplama.exe`** dosyasına çift tıklayarak programı doğrudan çalıştırın.

> **⚠️ Önemli Not:** Programın santral şemalarını gösterebilmesi için **`Santral_normal.jpg`** ve **`Santral_hrv.jpg`** dosyalarının `.exe` dosyası ile **aynı klasörde** bulunması gerekir.

---

## ✨ Neler Yapabilir?

* **81 İl İklim Veritabanı:** Şehir seçildiğinde rakım, yaz kuru/yaş termometre ve kış dış ortam sıcaklıklarını otomatik yükler (tüm değerler istenildiğinde elle değiştirilebilir).
* **Dinamik Santral Akış Şeması:** Yaz/Kış moduna ve **Isı Geri Kazanım (HRV)** seçimine göre santral şemasını ve hücre yüklerini günceller.
* **Detaylı Psikrometrik Hesaplama:** Dış hava, karışım noktası, üfleme havası (**Tüf**, **Tüfçiy**, **Tüf%95**) ve mahal noktaları için entalpi (`kJ/kg`), özgül nem (`kg/kg`), özgül hacim (`m³/kg`), yaş termometre ve çiy noktası değerlerini hesaplar.
* **Batarya ve Nem Yükleri:** Soğutma bataryası (`kW`), ısıtma bataryası (`kW`), HRV enerji kazancı (`kW`) ve nemlendirme/yoğuşma miktarını (`kg/h`) belirler.
* **Canlı Psikrometrik Diyagram:** Seçili rakıma göre çizilen ASHRAE psikrometrik diyagramı üzerinde santral proses çevrimini gösterir.
* **Tek Tıkla Raporlama:**
  * **EXCEL AKTAR:** Hesap tablosunu `.csv` formatında Excel'e aktarır.
  * **PDF RAPOR:** 1. sayfada santral şeması ve hesap tablosunu, 2. sayfada psikrometrik diyagramı içeren 2 sayfalık yatay A4 PDF raporu oluşturur.

---

## 💻 Sistem Gereksinimleri

* **İşletim Sistemi:** Windows 10 veya Windows 11 (64-bit)
* **Gereksinim:** .NET 8.0 Desktop Runtime *(Self-contained / Tek dosya olarak yayınlanan sürümde ek kurulum gerekmez)*

---


## Lisans ve Güvenlik Sistemi
Santral Hesaplama, yazılımın lisanslı kullanımını ve yetkisiz kullanımın önlenmesini amaçlayan bir lisanslama altyapısına sahiptir.

**Lisans sisteminin temel özellikleri:**
* **Donanım Bazlı Lisans:** Lisans, bilgisayarın donanım kimliği (Hardware ID) ile ilişkilendirilir.
* **RSA Dijital İmza:** Lisans dosyalarının doğrulanmasında RSA tabanlı dijital imza mekanizması kullanılır.
* **Yetkisiz Kullanım Koruması:** Geçersiz veya uygun olmayan lisansların kullanımını engellemeye yönelik kontroller bulunur.
* **15 Günlük Deneme Sürümü:** Program, deneme süresi boyunca kullanılabilir.
* **Aktivasyon Sistemi:** Tam sürüm kullanımı için lisans aktivasyonu gereklidir.
* Deneme süresinin tamamlanmasının ardından tam sürüm kullanımı için lisans aktivasyonu gereklidir.

---

## İletişim ve Destek

Program hakkında bilgi almak, lisans talebinde bulunmak, teknik destek veya geliştirme önerilerinizi iletmek için:

- **Web sitesi:** https://mekaniktesisat.store/
- **E-posta:** huseyin.keskin@outlook.com
- **YouTube:** https://www.youtube.com/@MekanikTesisatHesapları
- **WhatsApp:** [Mekanik Tesisat Mühendislik Kanalı](https://wa.me/905424150746?text=Mekanik%20Tesisat%20M%C3%BChendislik%20Kanal%C4%B1)

---

## 📸 Ekran Görüntüleri

<img width="1076" height="625" alt="Resim1" src="https://github.com/user-attachments/assets/bd8628ad-3389-426d-817d-537231b904d2" />
<img width="1076" height="625" alt="Resim2" src="https://github.com/user-attachments/assets/1c592fd6-31d6-4577-b097-122a947735fd" />
<img width="952" height="652" alt="Resim3" src="https://github.com/user-attachments/assets/24680c06-a12b-4ad9-95f6-5275e6043a6b" />

---

## Santral Hesaplama – Mekanik Tesisat Hesaplarında Dijital Çözümler

**Mekanik tesisat mühendisliği hesaplamalarını daha pratik ve erişilebilir hale getirmek amacıyla geliştirilmiştir.**

© 2026 Mekanik Tesisat Hesapları. Tüm hakları saklıdır.
