# Karnova — AI Destekli Öğrenci Bilgi ve Takip Sistemi

> Dershaneler ve özel öğretim kurumları için geliştirilen, yapay zeka destekli bütünleşik bir Öğrenci Bilgi Sistemi (OBS).
> Öğrenci takibi, deneme sınavı analizi, yoklama, rehberlik ve veli iletişimini tek çatı altında toplar; üzerine her öğrenciye özel bir AI mentor katmanı ekler.

**Bu depo, projenin genel mimarisini ve mühendislik yaklaşımını belgeler.** Kaynak kod, ticari bir ürün olduğu için özel bir depoda tutulmaktadır — teknik değerlendirme amacıyla erişim veya kod üzerinden gezinti sağlanabilir.

---

## Problem

Üniversitelerin ve okulların bir öğrenci bilgi sistemi vardır: notlar, devamsızlık, ders programı, danışmanlık tek yerdedir. Dershaneler ise hâlâ büyük ölçüde kâğıt, WhatsApp grupları ve dağınık Excel dosyalarıyla yönetiliyor. Deneme netleri bir dosyada, yoklama defterde, veli iletişimi mesaj grubunda. Sonuç: "bu öğrenci nerede geride?" sorusu elle veri karıştırarak cevaplanıyor.

Karnova bu operasyonu dijitalleştirir, ama klasik bir kayıt sisteminden farklı olarak verinin üstüne bir yorumlama katmanı koyar:

| Klasik OBS | Karnova |
|---|---|
| Veriyi saklar | Veriyi saklar **ve yorumlar** ("son 3 denemede matematikte düşüş trendi") |
| Öğrenci sadece görüntüler | Öğrenciye özel AI mentor: çalışma programı, konu önerisi, soru çözümü |
| Yönetici rapor çeker | Sınıf/şube bazlı zayıflık analizi ve öneri |
| Statik | **Projeksiyon**: mevcut gidişle öğrencinin gireceği puan/sıralama bandı |

---

## Roller ve Yetkilendirme

Sistem beş rolü ayrı arayüz ve yetki setiyle destekler. Her kullanıcıya bağlı bir profil kaydı vardır; rol bu profildeki alan üzerinden çözümlenir.

| Rol | Yetki alanı |
|---|---|
| **Öğrenci** | AI mentor, deneme analizi ve projeksiyon, quiz, çalışma programı, hedef takibi |
| **Öğretmen** | Kurs ve materyal yönetimi, sınıf analitiği, risk altındaki öğrenci tespiti, yoklama |
| **Kurum Yöneticisi** | Şube/sınıf tanımı, deneme sınavı oluşturma, Excel ile toplu sonuç yükleme, kurum geneli istatistik |
| **Rehber Öğretmen** | Rehberlik notu, sınıf/öğrenci analizi, eksik konu takibi |
| **Veli** | Kendi çocuğunun gelişim grafikleri, devamsızlık ve bildirimleri |

Her kurum izole bir veri alanıdır: şubeleri, öğretmenleri, öğrencileri ve deneme sonuçları yalnızca kendisine aittir. Bu izolasyon uygulama katmanında zorunlu tutulur ve regresyon testleriyle korunur — ayrıntı için [ARCHITECTURE.md](ARCHITECTURE.md#çok-kiracılı-izolasyon).

---

## Ana Modüller

**Kurumsal yönetim** — Kurum → şube/sınıf → öğrenci/öğretmen ataması hiyerarşisi. Katılım kodu ile sınıfa dahil olma. Günlük yoklama (var/yok/geç/izinli), devam yüzdesi, olumsuz durumda öğrenciye ve velisine otomatik bildirim.

**Deneme sınavı ve projeksiyon motoru** — LGS, TYT ve AYT sınav türleri ayrı ayrı desteklenir; net, puan ve sıralama her tür için hesaplanır. Sonuçlar tek tek veya Excel ile toplu girilebilir (konu bazlı yanlış analizi dahil). Projeksiyon motoru, öğrencinin geçmiş denemelerinden en küçük kareler yöntemiyle eğim çıkarıp bir tahmin bandı üretir. Motor **tamamen deterministiktir** — AI çağrısı yapmaz, dolayısıyla hızlı, ücretsiz ve tekrar üretilebilirdir. Puan ve sıralama tabloları uydurma değil, resmî 2025 verilerinden türetilmiştir.

**AI mentor** — Kullanıcının mesajı, maliyetsiz bir anahtar kelime yönlendiricisiyle uygun ajana iletilir (ders anlatımı, rehberlik, sınav yorumu, çalışma programı, yönetim, navigasyon, dil pratiği, oyunlaştırma). Ajanlar veritabanından gerçek zamanlı veri çekmek için function-calling araçları kullanır; öğrenci araçları o kullanıcıya sabitlenmiştir, başka bir öğrencinin verisine erişemez.

**Kaynak bazlı öğrenme (RAG)** — Kullanıcı kendi PDF/Word/PowerPoint/TXT dosyalarını yükler; içerik parçalara bölünür, vektörleştirilir ve AI yalnızca o kaynaklardan, benzerlik ve güven skoruna dayanarak cevap üretir.

**Kurs ve içerik** — Kurs/materyal (metin, görsel, video, quiz, doküman), ilerleme takibi, tartışma forumu, şube duvarı. Anti-kopya amaçlı Sokratik mod: AI cevabı doğrudan vermez, öğrenciyi yönlendirir.

**Oyunlaştırma** — Puan, rozet, çalışma serisi, günlük görev, yetenek ağacı, liderlik tablosu.

**Veli paneli** — Çocuğun sınav türüne göre ayrılmış net gelişim grafikleri, devamsızlık ve bildirimler.

---

## Teknoloji Yığını

| Katman | Teknoloji |
|---|---|
| Backend | Python 3.14, Django 6 |
| Veritabanı | PostgreSQL (serverless); yapılandırmayla SQLite/MySQL'e düşülebilir |
| Yapay zeka | Google Gemini API (`google-genai`), model zinciri ve kota düşüşünde otomatik fallback |
| Kimlik doğrulama | django-allauth + Google OAuth |
| Frontend | Django Templates + Bootstrap 5 (sunucu taraflı render), AJAX uçları JSON döner |
| Dosya işleme | PDF/DOCX/PPTX/TXT metin çıkarma, Excel içe/dışa aktarma |
| RAG | Gemini embedding + cosine benzerlik |
| Mobil kabuk | Android TWA ve Capacitor paketleri |
| Dağıtım | Docker uyumlu, `Procfile` / platform yapılandırması ile PaaS dağıtımı, S3 uyumlu dosya depolama |

---

## Ölçek (mevcut durum)

| Metrik | Değer |
|---|---|
| Veri modeli | 60 model |
| Route | 185 |
| Migration | 59 |
| Otomatik test | 20 dosyada 339 test |
| İş mantığı | ~11.500 satır view katmanı, ~1.800 satır AI araç katmanı |

---

## Mühendislik Yaklaşımı

**Test disiplini.** Test dosyaları özellik değil **risk** bazlı ayrılmıştır: güvenlik regresyonları, kurumlar arası izolasyon, kurum-öğrenci/öğretmen/sınıf yönetimi, projeksiyon motoru, AI asistan, dosya depolama, demo hazırlık akışı ayrı dosyalarda. Amaç, bir özellik bozulduğunda hangi sınırın ihlal edildiğini test adından okuyabilmek.

**Kritik akışlar için otomatik gate.** Kurumlar arası veri izolasyonu ihlallerini tarayan kontrol bir git hook'una bağlıdır; ihlal commit'i durdurur. Güvenlik sınırı, insan dikkatine değil otomasyona bırakılmıştır.

**AI destekli geliştirme — kod üretimi değil, süreç.** Geliştirme akışında AI ajanları kullanılır; ancak özellikler önce spec ve plan dokümanı olarak yazılır, test-önce ilerlenir, mimari kararlar karar kayıtlarına düşülür. Üretilen çıktı doğrulanmadan projeye girmez. Bu yaklaşımın somut karşılığı için [ARCHITECTURE.md](ARCHITECTURE.md#ai-destekli-geliştirme-süreci) bölümüne bakılabilir.

**Maliyet bilinci.** AI çağrıları günlük kullanım sayacıyla sınırlandırılır ve yalnızca gerçek model çağrıları sayılır; deterministik kısayollar (navigasyon, istatistik, projeksiyon) sayaca dahil edilmez. Projeksiyon motorunun AI'dan bağımsız tutulması bilinçli bir mimari karardır: en çok kullanılan özellik, en pahalı bağımlılığa bağlanmamıştır.

---

## Ekran Görüntüleri

<!-- TODO: 3-4 ekran görüntüsü ekle: (1) öğrenci dashboard + projeksiyon kartı,
     (2) deneme analizi grafikleri, (3) AI mentor sohbeti, (4) kurum/sınıf analitiği.
     Dosyaları screenshots/ klasörüne koy ve buradan ![...](screenshots/ad.png) ile göster. -->

_Eklenecek._

---

## Geliştirme Ekibi

Üç kişilik bir ekiple geliştirilmektedir. Bu depodaki mimari ve dokümantasyon, projenin **backend ve AI** tarafının sorumlusu tarafından hazırlanmıştır: veri modeli, rol/kurum yetkilendirme mimarisi, projeksiyon motoru ve AI katmanı.

---

## Ayrıntılı Mimari

Katman katman mimari, veri modeli grupları, istek yaşam döngüsü, izolasyon stratejisi ve AI tasarım kararları için: **[ARCHITECTURE.md](ARCHITECTURE.md)**
