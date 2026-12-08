---
title: Yazıver / Jotslot Gizlilik Politikası
lang: tr
---

# Yazıver / Jotslot Gizlilik Politikası

Son güncelleme: 8 Aralık 2026


## Türkçe

Yazıver bir planlayıcı ve ajandadır. Hesap açtırmaz, sunucusu yoktur. Yazdığın görevler, planlar ve ayarlar yalnız telefonunda saklanır. Geliştirici bu verileri görmez, toplamaz, satmaz ve kimseyle paylaşmaz.

**Cihazında saklananlar:** görevler, hedefler, planlar, hatırlatma ayarları, müsait saatler ve uygulama ayarları. Bunları Ayarlar > Veri > Tüm verileri sil ile ya da uygulamayı kaldırarak silebilirsin.

**İzinler ve nedenleri:**
- **Takvim (okuma/yazma):** Seçtiğin takvimlerdeki etkinlikleri dolu saat olarak göstermek ve istersen planını cihaz takvimine yazmak için. Takvim verisi cihazdan çıkmaz.
- **Bildirimler ve tam zamanlı alarm:** Görev hatırlatmalarını zamanında göstermek için. Telefon yeniden başladığında hatırlatmalar yeniden kurulur.
- **Mikrofon:** Yalnız sesle yazma için, sen mikrofon düğmesine bastığında. Konuşman telefonun kendi ses tanımasıyla cihazda yazıya çevrilir; ses kaydedilmez, saklanmaz ve internete gönderilmez. Mikrofon izni vermezsen uygulamanın geri kalanı aynen çalışır.
- **İnternet ve ağ durumu:** Yalnız isteğe bağlı yerel yapay zekâ modelini (Qwen3 veya Gemma) indirmek için. Seçtiğin modele göre dosya Hugging Face'ten (huggingface.co) ya da GitHub'dan (github.com) indirilir; indirme sırasında bu hizmetler bağlantı bilgilerini (IP adresi gibi) kendi politikalarına göre görebilir. Yazdıkların modele telefonda verilir, internete gönderilmez.

**Metin tanıma (OCR):** Taranmış PDF'den görev çıkarırken Google ML Kit metin tanıma telefonda çalışır; sayfa görüntüsü cihazdan çıkmaz. ML Kit, hizmeti izlemek için Google'a teknik ölçümler gönderir: cihaz bilgisi (üretici, model, Android sürümü), kuruluma özel bir kimlik ve teşhis verileri (gecikme, hata kodları gibi). Yazdıkların ve sayfa içerikleri gönderilmez; Google bu verileri üçüncü taraflarla paylaşmaz (Google ML Kit koşulları geçerlidir).

**Yedekleme:** Planların Android'in kendi yedeklemesine (Google hesabındaki cihaz yedeği) dahildir; bu yedek senin Google hesabında, Google'ın koşullarıyla saklanır. Kapatmak için telefonun yedekleme ayarlarını kullanabilirsin.

**Satın alma:** Uygulama içi satın alma açıldığında ödemeler Google Play üzerinden yapılır. Ödeme bilgilerin geliştiriciye ulaşmaz.

**Reklam ve takip:** Yok. Geliştiricinin eklediği bir analitik, reklam ya da çökme raporlama aracı yoktur; tek istisna yukarıdaki ML Kit ölçümleridir.

**Çocuklar:** Uygulama 16 yaş ve üstü için tasarlandı ve çocuklardan bilerek veri toplamaz. Geliştirici hiçbir kullanıcıdan kişisel veri toplamaz.

**Değişiklikler:** Bu politika değişirse bu sayfa ve tarih güncellenir.

**İletişim:** GitHub üzerinden: https://github.com/Yarasarda/yaziver-privacy/issues

## English

Jotslot (Yazıver in Turkish) is a planner and agenda. It has no accounts and no server. Your tasks, plans and settings are stored only on your phone. The developer does not see, collect, sell or share them.

**Stored on your device:** tasks, goals, plans, reminder settings, free time and app settings. Delete them with Settings > Data > Delete all data, or by uninstalling the app.

**Permissions and why:**
- **Calendar (read/write):** to show events from calendars you choose as busy time and, if you turn it on, to write your plan to the device calendar. Calendar data stays on the device.
- **Notifications and exact alarms:** to deliver task reminders on time. Reminders are restored after a reboot.
- **Microphone:** only for voice input, when you tap the mic button. Your speech is turned into text on the device by the phone's own speech recognition; audio is not recorded, stored or sent over the internet. If you don't grant it, the rest of the app works as before.
- **Internet and network state:** only to download the optional on-device AI model (Qwen3 or Gemma). Depending on the model you choose, the file comes from Hugging Face (huggingface.co) or GitHub (github.com); these services may see connection details such as your IP address under their own policies. What you type is processed on the phone and never sent over the internet.

**Text recognition (OCR):** when importing tasks from a scanned PDF, Google ML Kit text recognition runs on the device; page images do not leave it. ML Kit sends technical metrics to Google to monitor the service: device information (manufacturer, model, Android version), a per-installation identifier and diagnostics (such as latency and error codes). What you type and page contents are not sent; Google does not share this data with third parties (Google ML Kit terms apply).

**Backup:** your plans are included in Android's own backup (device backup in your Google account), stored under Google's terms. You can turn it off in your phone's backup settings.

**Purchases:** when in-app purchases are enabled, payments go through Google Play. Payment details never reach the developer.

**Ads and tracking:** none. The developer adds no analytics, advertising or crash-reporting SDKs; the only exception is the ML Kit metrics above.

**Children:** the app is designed for ages 16 and up and does not knowingly collect data from children. The developer collects no personal data from anyone.

**Changes:** if this policy changes, this page and its date are updated.

**Contact:** via GitHub: https://github.com/Yarasarda/yaziver-privacy/issues
