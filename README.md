# Karnova: Öğrenci Çalışma ve Takip Platformu

> LGS ve YKS'ye hazırlanan öğrenci ile öğretmenini, rehberini, velisini ve kurumunu aynı veride buluşturan web uygulaması.
> Çalışma planı, deneme analizi, kazanım takibi, yoklama ve veli bilgilendirmesi tek yerdedir.

**Bu depo, projenin mimarisini ve mühendislik yaklaşımını belgeler.** Kaynak kod özel bir depoda tutulur.

**Durum (30 Aralık 2026):** Uygulama canlı ortamda çalışıyor, herkese açık kayıt kapalı. Pilot uygulama henüz başlamadı; bu belgede gerçek kullanıcıya dayanan bir sonuç yoktur.

---

## Problem

Sınava hazırlanan bir öğrencinin bilgisi dağınıktır: deneme netleri bir dosyada, yoklama defterde, ödev mesaj grubunda, çalışma planı kâğıtta. "Bu öğrenci hangi konuda geride ve sırada ne yapmalı?" sorusu, her seferinde elle veri toplanarak cevaplanır.

Karnova bu kayıtları tek yerde toplar ve bir sonraki adıma bağlar:

| Kayıt tutan sistem | Karnova |
|---|---|
| Deneme netini saklar | Net değişimini, zayıf dersleri ve konuları gösterir |
| Öğrenci yalnızca görüntüler | Öğrenci "Bugün" ekranında sıradaki işini görür ve tamamlar |
| Öğretmen rapor çeker | Öğretmen test sonucundan doğrudan görev verebilir |
| Konu adı serbest metindir | Soru, test ve ilerleme kayıtları ortak kazanım listesine bağlanabilir |

---

## Roller

Kurum tarafında beş rol vardır; her birinin arayüzü ve yetkisi ayrıdır.

| Rol | Yapabildikleri |
|---|---|
| **Öğrenci** | Günlük plan, takvim, konu çalışma, deneme ve hedef takibi, süreli test, tekrar kartları, notlar |
| **Öğretmen** | Süreli test hazırlama, test sonucundan görev verme, sınıf ve kazanım görünümü, yoklama, içerik |
| **Rehber öğretmen** | Görüşme kaydı, öğrenci planı, haftalık rapor, eksik konu takibi |
| **Veli** | Bağlı olduğu çocuğun gelişimi, planı, raporları ve izinleri |
| **Kurum yöneticisi** | Sınıf, öğretmen, öğrenci ve program yönetimi, deneme tanımlama, toplu içe aktarma |

Platformun kendi yönetimi ayrı bir uygulamadadır (`platform_admin`); kurum rolleri bu panele giremez.

Kurumların verisi birbirinden ayrıdır. Ayrıntı: [ARCHITECTURE.md](ARCHITECTURE.md#kurumlar-arası-izolasyon).

---

## Ana Modüller

**Çalışma ve plan.** "Bugün" ekranı, haftalık takvim, konu bazlı çalışma alanı, odak sayacı, tekrar kartları, defter ve soru takibi.

**Deneme analizi.** TYT, AYT ve LGS ayrı ele alınır. Sonuçlar tek tek ya da Excel ile girilir; ders ve konu kırılımı, denemeler arası karşılaştırma ve hedefe uzaklık gösterilir. Yeterli deneme varsa hesap motoru bir net ve sıralama tahmini üretir. Motor yapay zekâ kullanmaz, aynı veriye her zaman aynı sonucu verir ve sonucu arayüzde "tahmin" olarak etiketler.

**Süreli test ve görev.** Öğretmen testi elle ya da Word dosyasından kurar, soruya kazanım bağlar. Sonuç ekranından zorlanan öğrencilere görev açılabilir.

**Sınıf ve kurum.** Sınıf, öğretmen ve öğrenci ataması, ders programı, günlük yoklama, duyuru ve bildirim.

**Veli.** Çocuğun deneme gelişimi, planı ve haftalık raporu; öğretmenle mesajlaşma; izin yönetimi.

**Yapay zekâ asistanı.** Öğrencinin ya da personelin kendi yetkisi içindeki kayıtlara bakarak soru cevaplayan yardımcı bir bileşendir. Öğrencide açılması için rıza gerekir. Uygulamanın öbür bölümleri asistan olmadan da çalışır.

---

## Teknoloji Yığını

| Katman | Teknoloji |
|---|---|
| Backend | Python 3.12, Django 6.0 |
| Veritabanı | Canlıda yönetilen PostgreSQL; testte ve yerelde SQLite |
| Arayüz | Django Templates, Bootstrap 5, sunucu taraflı render; bazı işlemler JSON uçlarıyla |
| Kimlik doğrulama | Django oturumu, django-allauth ile Google girişi |
| Yapay zekâ | Google Gemini API (`google-genai`), yedek model sırası ve kullanım kotası |
| Dosya işleme | PDF, Word ve PowerPoint'ten metin çıkarma; Excel içe ve dışa aktarma |
| Dosya depolama | S3 uyumlu nesne depolama |
| Dağıtım | Yönetilen uygulama platformu (PaaS), `Procfile`, gunicorn, WhiteNoise |
| Sürekli entegrasyon | GitHub Actions: test, PostgreSQL ile test, bağımlılık taraması |
| Mobil | Android TWA ve Capacitor kabuk projeleri (deneme aşamasında) |

---

## Ölçek

Sayım tarihi: **30 Aralık 2026**. Sayılar özel depodaki güncel ana daldan alınmıştır.

| Ölçü | Değer |
|---|---|
| Veri modeli | 106 (`egitim_modulu` 94, `platform_admin` 12) |
| Adres (route) | 337, Django yönetim paneli ve üçüncü taraf paketler hariç |
| Göç dosyası (migration) | 155 |
| Test fonksiyonu | 338 dosyada 5.237 |
| Görünüm katmanı | 76 dosya, yaklaşık 17.500 satır |
| Servis katmanı | 152 dosya, yaklaşık 23.000 satır |
| Şablon | 247 |

Son tam test koşusu: 26 Aralık 2026, 5.311 test, 0 hata, 24 atlanan. Koşulan test sayısı fonksiyon sayısından fazladır, çünkü ortak test sınıfları birden çok rol için yeniden çalışır.

---

## Mühendislik Yaklaşımı

**Yetki, matrisle sınanır.** Bir test takımı bütün adresleri gezer ve her rol için kimin neyi açabildiğini denetler. Yeni eklenen bir ekranın yetkisi unutulursa test kırılır.

**Mimari kurallar koda yazılıdır.** "Servis katmanı HTTP bilmez", "bir görünüm başka görünümü içe aktarmaz" gibi kurallar bekçi testleriyle korunur. Eski borç sayılıdır ve artmasına izin verilmez.

**Hesap ile yapay zekâ ayrıdır.** Net, sıralama ve ilerleme hesapları deterministik koddadır. Asistan bu sonuçları okur, üretmez.

**Kişisel veri azaltılır.** Öğrencide asistan rıza kapısının arkasındadır; asistan yazışmaları süre dolunca silinir; hesap silme talebi akışı vardır.

**Yapay zekâ destekli geliştirme.** Kod yazımında yapay zekâ araçları kullanılır. Özellikler önce belge ve plan olarak yazılır, çıktı test ve inceleme olmadan ana dala alınmaz. Ayrıntı: [ARCHITECTURE.md](ARCHITECTURE.md#yapay-zekâ-destekli-geliştirme).

---

## Ekran Görüntüleri

Görüntüler yerel ortamda, tamamı uydurma demo verisiyle alınmıştır.

**Öğrenci, Bugün.** Sıradaki iş, nedeni ve haftalık çalışma ritmi.

![Öğrencinin Bugün ekranı: sıradaki görev, haftalık çalışma süresi ve günlük ilerleme](screenshots/01-ogrenci-bugun.png)

**Öğrenci, deneme analizi.** Net eğrisi ve ders kırılımı.

![Deneme analizi ekranı: beş TYT denemesinin net eğrisi ve ders kırılımı](screenshots/02-deneme-analizi.png)

**Öğretmen, test sonuçları.** Hangi soruda zorlanıldığı; öğrenci sıralaması yapılmaz.

![Test sonuçları ekranı: soru bazında doğru sayısı ve en çok yanlış yapılan soru](screenshots/03-test-sonuclari.png)

**Veli.** Çocuğun haftası, son deneme ve öneri.

![Veli ekranı: çalışılan gün, son deneme neti ve hedefe kalan net](screenshots/04-veli-paneli.png)

---

## Geliştirme

Proje Mayıs 2026'da üç kişilik bir ekiple başladı. Ağustos 2026'dan beri tek geliştirici tarafından sürdürülüyor.

---

## Ayrıntılı Mimari

Katmanlar, veri modeli, izolasyon, hesap motoru, asistan ve test stratejisi: **[ARCHITECTURE.md](ARCHITECTURE.md)**
