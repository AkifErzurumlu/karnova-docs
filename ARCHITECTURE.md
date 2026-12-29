# Karnova: Mimari

Bu belge platformun katmanlarını, veri modelini ve arkasındaki mühendislik kararlarını açıklar. Kaynak kod özel bir depoda tutulur. Sayılar **30 Aralık 2026** tarihinde güncel ana daldan alınmıştır.

## İçindekiler

- [Genel Yapı](#genel-yapı)
- [Katmanlar](#katmanlar)
- [Veri Modeli](#veri-modeli)
- [Kurumlar arası izolasyon](#kurumlar-arası-izolasyon)
- [Bir isteğin yolu](#bir-isteğin-yolu)
- [Net ve Sıralama Tahmini](#net-ve-sıralama-tahmini)
- [Asistan](#asistan)
- [Test Stratejisi](#test-stratejisi)
- [Dağıtım](#dağıtım)
- [Yapay Zekâ Destekli Geliştirme](#yapay-zekâ-destekli-geliştirme)
- [Bilinçli Ödünler](#bilinçli-ödünler)

---

## Genel Yapı

Karnova tek parça (monolit) bir Django projesidir ve iki uygulamadan oluşur:

- **`egitim_modulu`**: öğrenci, öğretmen, rehber, veli ve kurum yöneticisinin kullandığı her şey.
- **`platform_admin`**: platformun kendi yönetimi. Kurumlar, üyeler, denetim kaydı ve sistem durumu buradadır.

Monolit bilinçli bir tercihtir. Öğrenci, sınıf, kurum, deneme ve kazanım kayıtları neredeyse her sorguda birlikte geçer; bunları ayrı servislere bölmek tek geliştiricili bir projeye karşılıksız yük getirirdi.

```mermaid
flowchart TB
    subgraph client["İstemci"]
        B["Tarayıcı: Django şablonları ve Bootstrap"]
        M["Mobil kabuk projeleri: Android TWA, Capacitor"]
    end

    subgraph web["Django"]
        R["Yönlendirme: 337 adres"]
        V["Görünüm katmanı: yetki, istek, yanıt"]
        SVC["Servis katmanı: iş kuralları"]
        K["Hesap motoru: deterministik tahmin"]
        AI["Asistan: hazır cevaplar, araçlar, kota"]
    end

    DB[("PostgreSQL: 106 model")]

    subgraph ext["Dış servisler"]
        G["Gemini API"]
        S["S3 uyumlu depolama"]
        O["Google ile giriş"]
        E["E-posta"]
    end

    B --> R
    M --> R
    R --> V
    V --> SVC
    V --> K
    V --> AI
    SVC --> DB
    K --> DB
    AI --> DB
    V --> DB
    AI --> G
    SVC --> S
    SVC --> E
    R --> O
```

---

## Katmanlar

| Katman | Sorumluluk | Boyut |
|---|---|---|
| Görünüm | Yetkiyi denetler, isteği okur, sayfa ya da JSON döner | 76 dosya, yaklaşık 17.500 satır |
| Servis | İş kuralını uygular; istek ve yanıt nesnelerini bilmez | 152 dosya, yaklaşık 23.000 satır |
| Model | Veriyi ve kısıtlarını tanımlar | 106 model, 155 göç dosyası |
| Şablon | Arayüz | 247 dosya |

Bağımlılık tek yönlüdür: görünüm servisi çağırır, servis görünümü çağırmaz. Geçiş tamamlanmış değildir; bazı görünümler veritabanına hâlâ doğrudan erişir. Bu borç bir taban dosyasında sayılıdır ve test, sayının artmasına izin vermez.

---

## Veri Modeli

106 modelin 94'ü `egitim_modulu`, 12'si `platform_admin` uygulamasındadır. Başlıca kümeler:

| Küme | Örnek modeller | Sorumluluk |
|---|---|---|
| **Kurum ve kimlik** | `Company`, `Classroom`, `Instructor`, `ClassScheduleLesson`, `AttendanceSession`, `AttendanceRecord` | Kurum, sınıf ve kullanıcı ilişkisi, program, yoklama |
| **Müfredat ve içerik** | `Kazanim`, `Course`, `CourseMaterial`, `CuratedVideo`, `UnitBook`, `TopicSummary` | Kazanım listesi, ders, materyal, konu kaynakları |
| **Ölçme** | `MockExam`, `MockExamResult`, `PersonalExamResult`, `QuizTest`, `QuizTestRun`, `QuizAttempt` | Deneme sonuçları, süreli testler, cevaplar |
| **Çalışma** | `StudentAction`, `StudySchedule`, `StudySession`, `DailyStudyLog`, `KazanimDurum`, `FlashcardDeck`, `NotebookPage` | Görev, plan, çalışma kaydı, kazanım durumu, tekrar |
| **Rehberlik ve veli** | `GuidanceNote`, `CoachingMeeting`, `GoalContract`, `VeliMesajKonusu`, `AIConsent` | Görüşme, hedef, veli iletişimi, rıza |
| **Etkileşim** | `DiscussionThread`, `SubjectPost`, `LiveSession`, `PeerSession`, `Notification` | Forum, canlı soru-cevap, akran çalışması, bildirim |
| **Asistan** | `ChatSession`, `ChatMessage`, `AssistantDraft`, `DailyAIUsage` | Yazışma, onay bekleyen taslak, kullanım sayacı |
| **Platform** | `CompanyLifecycle`, `PlatformAuditLog`, `HesapSilmeTalebi`, `SistemHatasi` | Kurum yaşam döngüsü, denetim kaydı, silme talebi, hata izleme |

**Kazanım ayrı bir modeldir** (`Kazanim`: sınav türü, ders, ünite, kod, ad). Sorular, testler ve ilerleme kayıtları ona isteğe bağlı bir yabancı anahtarla bağlanır. Böylece "matematikte zayıf" yerine hangi kazanımda zorlanıldığı söylenebilir. Bağın boş kalabilmesi, eski içeriğin kademeli etiketlenmesine izin verir.

**Branş netleri.** AYT ve LGS branşları sınav türüne göre değiştiği için ayrı kolonlar yerine JSON alanlarında tutulur (`ayt_nets`, `lgs_nets`).

---

## Kurumlar arası izolasyon

Aynı veritabanında birden çok kurum bulunur. Bir kurumun kullanıcısı başka bir kurumun öğrencisini, sınıfını ya da sonucunu görmemelidir. Savunma üç katmanlıdır:

1. **Sorgu.** Kayıt önce bulunup sonra denetlenmez; sorgunun kendisi kullanıcının kurumu ve ilişkisiyle daraltılır. Ortak yardımcılar bir servis modülünde toplanmıştır.
2. **Asistan araçları.** Öğrenci araçları o kullanıcıya sabitlenir ve başka bir kullanıcı adı kabul etmez. Personel araçları kurum ve sınıf kapsamıyla üretilir.
3. **Otomatik denetim.** Bir test takımı bütün adresleri her rol için dener ve başka kurumun kaydına erişilemediğini doğrular. Kurumlar arası erişim için ayrıca kendi regresyon testleri vardır.

Bu denetimler her gönderimde sürekli entegrasyonda çalışır.

---

## Bir isteğin yolu

Öğrencinin deneme analizi sayfası:

```mermaid
sequenceDiagram
    participant U as Öğrenci
    participant V as Görünüm
    participant K as Hesap motoru
    participant DB as Veritabanı

    U->>V: Deneme analizi sayfasını açar
    V->>V: Oturum ve rol denetimi
    V->>DB: Bu öğrencinin deneme sonuçları
    DB-->>V: Sonuçlar
    V->>K: Tahmin iste
    K->>DB: Denemeler, hedef, okul düzeyi
    DB-->>K: Kayıtlar
    alt Yeterli deneme var
        K-->>V: Net aralığı ve sıralama tahmini
    else Yeterli deneme yok
        K-->>V: Yetersiz veri
    end
    V->>DB: Yanlış yapılan kazanımlar ve uygun alıştırmalar
    DB-->>V: Öneriler
    V-->>U: Net eğrisi, ders kırılımı, öneriler
```

Öğrencinin okul düzeyi hangi sınavın uygulanacağını belirler: ortaokulda LGS, lisede YKS (TYT ve AYT).

---

## Net ve Sıralama Tahmini

Bağımsız bir hesap modülüdür. Dış servis çağırmaz, rastgelelik içermez, aynı kayıtlar için aynı sonucu verir.

**Yöntem.** Denemelerin toplam netine en küçük kareler yöntemiyle bir eğim uydurulur. Son net, bu eğimin yarısı kadar ileri taşınır ve bir belirsizlik payı eklenir. Pay, deneme sayısı arttıkça daralır. TYT için en az iki deneme gerekir; yoksa tahmin yerine verinin yetersiz olduğu söylenir.

**Dönüşüm tabloları.** Netten puana ve sıralamaya geçiş, çevrim içi bir puan hesaplama sitesinden derlenen 2025 örnek noktaları arasında doğrusal ara değer bulunarak yapılır. Tablolar resmî bir kurumun yayını değildir. Farklı yılların zorluk ve aday dağılımı değiştiği için sonuç kesin değildir ve arayüzde "tahmin" olarak gösterilir. Tahminin gerçek sınav sonuçlarına göre doğruluğu henüz ölçülmemiştir.

**Neden yapay zekâ değil?** Öğrencinin gördüğü bir sayı açıklanabilir ve test edilebilir olmalıdır. Aynı veriye farklı sonuç veren bir yöntem bunu sağlayamaz.

---

## Asistan

Asistan yardımcı bir bileşendir; plan, görev, deneme ve kazanım ekranları onsuz çalışır.

**Sıra.** Bir mesaj önce maliyetsiz yollardan geçer:

```mermaid
flowchart LR
    M["Mesaj"] --> H{"Hazır cevap var mı?"}
    H -- Evet --> C1["Kayıttan cevap: gezinme, istatistik, sınıf özeti"]
    H -- Hayır --> R{"Rıza ve kota uygun mu?"}
    R -- Hayır --> C2["Neden kapalı olduğu söylenir"]
    R -- Evet --> G["Gemini ve yetkili araçlar"]
    G --> C3["Cevap"]
```

**Araçlar.** Model veritabanına doğrudan erişmez; tanımlı araçları çağırır. Araç listesi role göre kurulur.

**Elle yönetilen araç döngüsü.** SDK'nın otomatik fonksiyon çağırma özelliği kapalıdır. Model bazen var olmayan bir fonksiyon adı üretebiliyor ve otomatik kip bu durumda isteği hataya düşürüyordu. Döngü uygulamada olduğunda tanınmayan çağrı çalıştırılmaz, modele bildirilir ve akış sürer. Tur sayısı, toplam süre ve bir mesajda yazılabilecek kayıt sayısı sınırlıdır.

**Kota.** Günlük ve haftalık sınır role göre değişir. Hazır cevaplar kotadan düşmez. Model yoğunluk hatası verirse istek kısa aralıkla yinelenir, sonra yedek modele geçilir.

**Kaynak bağlamı.** Asistan, soruyla metin benzerliği en yüksek olan ders belgesi parçalarını ve öğrencinin kendi notlarını isteğe ekler. Vektör ve kosinüs benzerliğiyle çalışan ikinci bir yol kodda vardır, ancak genel kullanıma açılmış bir ekranı yoktur.

---

## Test Stratejisi

338 dosyada 5.237 test fonksiyonu vardır. Son tam koşuda (26 Aralık 2026) 5.311 test çalıştı; hata çıkmadı, 24 test atlandı.

| Takım | Neyi koruyor |
|---|---|
| Erişim matrisi | Her rolün hangi adresi açabildiği |
| Kurumlar arası izolasyon | Başka kurumun kaydına erişilememesi |
| Güvenlik regresyonları | Kapatılmış bir açığın geri gelmemesi |
| Mimari bekçiler | Katman ve yetki kurallarının bozulmaması |
| Hesap motoru | Bilinen girdiye beklenen çıktı |
| Asistan | Araç kapsamı, kota, rıza kapısı, hata yolu |
| Özellik testleri | Deneme, test, plan, yoklama, veli ve kurum akışları |

Testler bellek içi SQLite ile çalışır; dış servislere ve canlı veritabanına bağlanmaz. Göç uyumu için aynı paket ayrıca PostgreSQL üzerinde de koşulur. Bağımlılıklar bilinen açıklara karşı taranır.

Yük testi ve bağımsız sızma testi henüz yapılmamıştır.

---

## Dağıtım

- Uygulama yönetilen bir platformda (PaaS) çalışır. Süreç tanımı `Procfile` dosyasındadır; konteyner imajı kullanılmaz.
- Veritabanı yönetilen PostgreSQL'dir. Yüklenen dosyalar S3 uyumlu depolamada, statik dosyalar uygulamanın içinden (WhiteNoise) sunulur.
- Ayarlar ortam değişkenlerinden okunur; gizli anahtarlar depoya girmez.
- Canlıya çıkış elle onaylanır. Şema değişikliği içeren sürümden önce veritabanı kopyası alınır.
- Günlük şifreli yedek ve zamanlanmış bakım görevleri vardır.
- Mobil için ayrı bir uygulama yazılmamıştır; Android TWA ve Capacitor kabuk projeleri deneme aşamasındadır.

---

## Yapay Zekâ Destekli Geliştirme

Kod yazımında ve incelemede yapay zekâ araçları kullanılır. Uygulanan düzen:

1. **Önce belge.** Gereksinim, use case, veri modeli ve mimari kararlar yazılı tutulur.
2. **Sonra plan.** İş, tek tek doğrulanabilir adımlara bölünür.
3. **Testle birlikte kod.** Hata düzeltmeleri, hatayı gösteren bir testle sabitlenir.
4. **Otomatik denetim.** Test, yetki matrisi ve mimari bekçiler yeşil olmadan iş ana dala alınmaz.
5. **İnsan kararı.** Kapsam, canlıya çıkış ve veri değişikliği geliştiricinin onayına bağlıdır.

Gerekçe deneyimden gelir: üretilen kodun *çalışması* ile *doğru olması* aynı şey değildir. Örneğin asistanın talimatında vaat edilen bir işlemin kodda karşılığı olmadığı bir incelemede fark edildi; arayüz hata vermeden hiçbir şey yapmıyordu.

---

## Bilinçli Ödünler

| Karar | Ödün | Gerekçe |
|---|---|---|
| Monolit | Modül sınırları kendiliğinden korunmaz | Kayıtlar çok bağlantılı, geliştirici tek; sınırları bekçi testleri korur |
| Sunucu taraflı render | Etkileşim tek sayfa uygulaması kadar akıcı değil | Ayrı istemci ve API bakımı gerekmez |
| Akışsız asistan yanıtı | Uzun yanıtta bekleme | Yanıtlar kısa tutulur, akış daha basit kalır |
| Branş netlerinde JSON | Alan içinde sorgulama zayıf | Yeni sınav türü şema değişikliği istemez |
| Benzerlik hesabı uygulamada | Büyük belge yığınında ölçeklenmez | Bugünkü hacim için ayrı vektör veritabanı gereksiz |
| Boş kalabilen kazanım bağı | Etiketsiz içerik analize girmez | Var olan içerik kademeli etiketlenebilir |
| Tahminde örnek nokta tablosu | Yıl değişince güncellenmesi gerekir | Hesap açıklanabilir ve test edilebilir kalır |
