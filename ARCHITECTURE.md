# Karnova — Mimari

Bu doküman, platformun katmanlarını, veri modelini ve arkasındaki mühendislik kararlarını açıklar. Kaynak kod özel bir depoda tutulur; buradaki anlatım kodun yapısını birebir yansıtır.

## İçindekiler

- [Genel Yapı](#genel-yapı)
- [Veri Modeli](#veri-modeli)
- [Çok Kiracılı İzolasyon](#çok-kiracılı-izolasyon)
- [İstek Yaşam Döngüsü](#istek-yaşam-döngüsü)
- [Projeksiyon Motoru](#projeksiyon-motoru)
- [AI Katmanı](#ai-katmanı)
- [RAG Boru Hattı](#rag-boru-hattı)
- [Test Stratejisi](#test-stratejisi)
- [Dağıtım](#dağıtım)
- [AI Destekli Geliştirme Süreci](#ai-destekli-geliştirme-süreci)
- [Bilinçli Ödünler](#bilinçli-ödünler)

---

## Genel Yapı

Tek bir Django uygulaması (`egitim_modulu`) tüm iş mantığını barındırır; proje paketi yapılandırma ve yönlendirmeden sorumludur. Bu, "her özelliğe bir app" yaklaşımına göre bilinçli bir tercihtir: modeller arası ilişki yoğunluğu çok yüksek (öğrenci → sınıf → kurum → deneme → kazanım zinciri neredeyse her sorguda birlikte geçiyor), app sınırı koymak `ForeignKey` yönlerini ve migration sırasını gereksiz karmaşıklaştırırdı.

```mermaid
flowchart TB
    subgraph client["İstemci"]
        B["Tarayıcı — Django Template + Bootstrap"]
        M["Mobil kabuk — Android TWA / Capacitor"]
    end

    subgraph web["Django Uygulama Katmanı"]
        R["Yönlendirme — 185 route"]
        V["View katmanı — rol kontrolü + iş mantığı"]
        SVC["Servisler — sınav, içerik, e-posta, depolama"]
    end

    subgraph domain["Alan Mantığı"]
        K["Projeksiyon motoru — deterministik, AI'sız"]
        AI["AI yönlendirici + ajanlar"]
        T["Function-calling araç katmanı"]
    end

    subgraph ext["Dış Servisler"]
        G["Gemini API"]
        S["S3 uyumlu dosya depolama"]
        O["Google OAuth"]
    end

    DB[("PostgreSQL — 60 model")]

    B --> R
    M --> R
    R --> V
    V --> SVC
    V --> K
    V --> AI
    AI --> T
    T --> DB
    K --> DB
    V --> DB
    SVC --> S
    AI --> G
    R --> O
```

İki nokta bu şemada bilinçli:

1. **Projeksiyon motoru AI'ya bağlı değil.** En sık görüntülenen özellik, en pahalı ve en kırılgan bağımlılıktan (harici LLM API'si) yalıtılmıştır.
2. **AI araç katmanı veritabanına doğrudan erişir, ama view katmanının yetki bağlamıyla.** Araçlar serbest parametre almaz; kimin adına çalıştıkları çağrı anında sabitlenir.

---

## Veri Modeli

60 model, yedi alan kümesinde:

| Küme | Modeller (örnek) | Sorumluluk |
|---|---|---|
| **Kurum ve kimlik** | `Company`, `Classroom`, `Instructor`, `ClassScheduleLesson`, `AttendanceSession`, `AttendanceRecord` | Kurum → şube → kullanıcı hiyerarşisi, rol çözümleme, yoklama |
| **Müfredat ve içerik** | `Kazanim`, `Course`, `CourseMaterial`, `SlideSet`, `SlideContent`, `Question`, `Choice`, `Enrollment`, `LessonVideo` | Ders, materyal, soru bankası, kazanım ağacı |
| **Ölçme ve analiz** | `MockExam`, `MockExamResult`, `SubjectScore`, `QuizAttempt`, `TopicProgress`, `StudentGoal`, `StudyDNA` | Deneme sonuçları, branş netleri, konu/kazanım bazlı ilerleme |
| **AI ve RAG** | `ChatSession`, `ChatMessage`, `CourseResource`, `ResourceChunk`, `ContentGenerationSession`, `DailyAIUsage` | Sohbet geçmişi, kaynak parçaları ve vektörleri, kullanım kotası |
| **Çalışma ve oyunlaştırma** | `StudySchedule`, `DailyQuest`, `Flashcard`, `Skill`, `StudentSkill`, `DailyStudyLog`, `Achievement`, `StudentAction` | Program, tekrar, seri, rozet, yetenek ağacı, aksiyon günlüğü |
| **Etkileşim** | `ClassroomPost`, `DiscussionThread`, `SubjectPost`, `LiveSession`, `LiveQuestion`, `Notification` | Forum, şube duvarı, canlı oturum soruları, bildirim |
| **Rehberlik** | `GuidanceNote`, `StudentNote`, `StudyNote` | Rehberlik kaydı, öğrenci ve materyal notları |

**Kazanım ağacı ayrı bir model olarak tutulur** (`Kazanim`: sınav türü / ders / ünite / kod / ad) ve hem sorulara hem materyallere hem de ilerleme kayıtlarına isteğe bağlı yabancı anahtarla bağlanır. Bu, "öğrenci matematikte zayıf" gibi kaba bir çıktı yerine "ikinci dereceden denklemlerin kökleri kazanımında zayıf, ve bu kazanımı çalışacağı şu materyal var" zincirini kurar. Nullable tutulması, mevcut içeriğin etiketlenmesini geriye dönük ve kademeli yapabilmek içindir.

**Branş şişmesinden kaçınma.** Deneme sonuçlarında sınav türüne göre 6 ile 11 arasında değişen branş neti var. Her branş için ayrı kolon açmak yerine tür bazlı JSON alanları (`ayt_nets`, `lgs_nets`) kullanıldı: şema sabit kaldı, yeni sınav türü eklemek migration gerektirmiyor.

---

## Çok Kiracılı İzolasyon

Aynı veritabanında birden çok kurum barınır. Bir kurumun kullanıcısı, başka bir kurumun öğrencisini, sınıfını veya deneme sonucunu **hiçbir yoldan** görmemelidir. Bu, ürünün en kritik güvenlik sınırı: ihlal, ticari olarak onarılamaz.

Üç katmanlı savunma:

1. **Sorgu düzeyi.** Öğrenci, sınıf, deneme ve sonuç sorgularının hepsi kullanıcının kurumuyla filtrelenir. Yetki, nesneye erişildikten sonra kontrol edilmez — sorgu kapsamı baştan daraltılır.
2. **AI araç düzeyi.** Asistanın veritabanı araçları serbest kimlik parametresi kabul etmez. Öğrenci araçları closure ile o kullanıcıya sabitlenir; öğretmen araçları kurum bağlamıyla üretilir. Model bir başkasının kimliğini isteyecek bir çağrı üretse bile araç katmanı böyle bir parametre tanımıyor. Bu, prompt injection denemeleriyle sınandı.
3. **Commit düzeyi otomasyon.** Kod diff'inde izolasyon filtresi eksik sorgu arayan bir kontrol git hook'una bağlıdır ve ihlalde commit'i durdurur. Güvenlik sınırı, kod inceleyen insanın dikkatine bırakılmamıştır.

Ayrıca izolasyon davranışı, kendi test dosyasında regresyon testleriyle sabitlenmiştir; sınır bir kez kazanıldıktan sonra sessizce kaybedilemez.

---

## İstek Yaşam Döngüsü

Tipik bir öğrenci gösterge paneli isteği:

```mermaid
sequenceDiagram
    participant U as Öğrenci
    participant V as View
    participant P as Profil / rol çözümleme
    participant K as Projeksiyon motoru
    participant DB as Veritabanı

    U->>V: GET /dashboard
    V->>P: Kullanıcı profili ve rolü
    P-->>V: rol=öğrenci, kurum, sınıf düzeyi
    V->>DB: Bu öğrencinin deneme sonuçları (kurum filtreli)
    DB-->>V: Sonuç kümesi
    V->>K: compute(sonuçlar, sınıf düzeyi, hedef)
    K-->>V: Net/puan/sıralama bandı + en zayıf ders
    V->>DB: Zayıf kazanımlar → ustalaşılmamış materyaller
    DB-->>V: Öneri listesi
    V-->>U: Panel (projeksiyon kartı + kişisel öneriler)
```

Sınıf düzeyi, hangi sınav rejiminin (ortaokul → LGS, lise → YKS) uygulanacağını belirler ve motorun dallanma anahtarıdır. Sınıfı belirsiz bir öğrenciye tahmin üretmek yerine, veri eksikliği açıkça arayüzde bildirilir — yanlış bir tahmin, tahmin yokluğundan daha zararlıdır.

---

## Projeksiyon Motoru

Bağımsız, saf bir modül: girdi olarak geçmiş deneme sonuçlarını alır, çıktı olarak tahmin bandı üretir. Harici çağrı yapmaz, rastgelelik içermez, aynı girdi için her zaman aynı çıktıyı verir.

**Yöntem.** Branş netleri ağırlıklandırılıp sınav türüne göre toplam gösterge üretilir; geçmiş denemelerin eğimi en küçük kareler ile hesaplanır ve dar bir belirsizlik payı eklenir. Tek veri noktası varsa trend üretmek yerine yalnızca mevcut durum ve en zayıf ders raporlanır.

**Kalibrasyon.** Net → puan → sıralama dönüşümü, uydurulmuş katsayılarla değil, resmî 2025 verilerinden türetilmiş arama tablolarıyla yapılır. Bu noktaya bir araştırma sonucu varıldı: gerçek sınav puanı o yılki tüm aday dağılımına göre standardize edildiği için "net × katsayı" biçimindeki basit formüller sistematik olarak şişiyor (denenen bir yaklaşım tam netlerde %30'un üzerinde sapma verdi). Bunun yerine gerçek veri noktaları hasat edilip tablolara gömüldü ve doğrulama, bilinen girdi/çıktı çiftleriyle yapıldı. Tahmin niteliği taşıyan tablolar arayüzde açıkça "tahmini" olarak etiketlenir.

**Neden AI değil.** Bu hesabın belirsiz olması kabul edilebilir değil: bir öğrenciye "bu gidişle şu sıralamayı alırsın" demek güven gerektirir. Deterministik bir motor test edilebilir, açıklanabilir ve ücretsizdir. LLM'e devredilse üç özellik de kaybedilirdi.

---

## AI Katmanı

**Yönlendirme.** Kullanıcı mesajı önce maliyetsiz bir anahtar kelime yönlendiricisinden geçer ve uygun ajana (ders anlatımı, rehberlik, sınav yorumu, program, yönetim, navigasyon, dil, oyunlaştırma) atanır. Yönlendirme için model çağrısı yapılmaz — niyet tespiti gibi basit bir işi bir LLM turuna ödemek gereksizdir.

**Kimlik kararı.** Asistan bilinçli olarak "her şeyi anlatan öğretmen" değil, **kişisel akademik yönetici** olarak konumlandırıldı: "neye çalışayım", "programımı kur", "nerede geriyim". Gerekçe iki yönlü: genel amaçlı sohbet modelleriyle konu anlatımında yarışmak savunulabilir bir üstünlük değil, ve yönetici kullanım kalıbı öğrenci başına mesaj sayısını düşürerek birim maliyeti öngörülebilir kılıyor.

**Function calling ve manuel döngü kontrolü.** Araç katmanı, asistanın canlı veri okumasını sağlar (netler, zayıf kazanımlar, program, sınıf ortalaması). SDK'nın otomatik fonksiyon çağırma modu **kapatıldı** ve çağrı döngüsü elle yönetiliyor. Sebebi somut: otomatik mod, tanımlı olmayan fonksiyon adları üretebiliyor ve bu, sohbet akışını çalışma zamanı hatasıyla düşürüyordu. Döngü elde tutulduğunda tanımsız çağrı sessizce reddedilip modele geri bildirim veriliyor.

**Kota ve maliyet.** Günlük kullanım sayacı rol bazlıdır ve yalnızca gerçek model çağrılarını sayar; deterministik kısayollar sayaca girmez. Model zinciri, kota veya hız sınırı hatasında daha hafif modele düşer.

**Süreklilik.** Ayrı bir "hafıza" modeli eklemek yerine, mevcut çözüm denemesi kayıtlarından son iki haftanın karşılaştırması türetilip bağlama eklenir. Böylece asistan "geçen haftaya göre bu konuda düzelmişsin" diyebilir; yeni şema ve senkronizasyon yükü olmadan.

---

## RAG Boru Hattı

```mermaid
flowchart LR
    F["Yüklenen dosya — PDF / DOCX / PPTX / TXT"] --> E["Metin çıkarma"]
    E --> C["Parçalama → ResourceChunk"]
    C --> V["Embedding vektörü"]
    V --> DB[("Saklanan vektörler")]
    Q["Kullanıcı sorusu"] --> QV["Soru vektörü"]
    QV --> SIM["Cosine benzerlik + güven eşiği"]
    DB --> SIM
    SIM --> A["Yanıt: yalnızca kaynaklara dayalı"]
```

Güven eşiği altında kalan sorularda model serbest cevap üretmek yerine kaynakta bilgi bulunmadığını bildirir. Eğitim bağlamında yanlış ama kendinden emin bir cevabın maliyeti, cevapsızlıktan yüksektir.

---

## Test Stratejisi

20 dosyada 339 test. Dosyalar özellik değil **risk sınırı** bazında ayrılmıştır:

| Dosya teması | Neyi koruyor |
|---|---|
| Güvenlik regresyonları | Bir kez kapatılan açığın geri gelmemesi |
| Kurumlar arası izolasyon | En kritik sınır: kiracı sızıntısı |
| Kurum yönetimi (öğrenci/öğretmen/sınıf) | Rol bazlı CRUD yetkileri |
| Projeksiyon motoru | Matematiksel doğruluk, bilinen girdi/çıktı çiftleri |
| AI asistan | Araç sözleşmeleri, kota, yanıt işleme |
| Deneme yönetimi | Toplu içe aktarma, branş eşleme |
| Dosya depolama | Yükleme/erişim yolları |
| Demo hazırlık ve kapalı döngü | Uçtan uca senaryonun bütünlüğü |

Testler için ayrı bir yapılandırma kullanılır; test koşusu harici servislere ve üretim veritabanına bağlanmaz. Kritik hata düzeltmeleri, düzeltmeden önce başarısız olan bir testle sabitlenir.

---

## Dağıtım

- Yapılandırma tamamen ortam değişkenlerinden okunur; gizli anahtarlar depoya girmez.
- Statik dosyalar toplanır ve üretimde ayrı servis edilir; yüklenen dosyalar S3 uyumlu depolamaya yönlendirilebilir.
- Veritabanı motoru yapılandırmayla değiştirilebilir (PostgreSQL üretim, SQLite yerel/test).
- PaaS dağıtımı için süreç tanımı ve platform yapılandırması depoda tutulur.
- Mobil erişim, ayrı bir mobil uygulama yazmak yerine Android TWA / Capacitor kabuğuyla sağlanır — tek kod tabanı korunur.
- Ekip ortak bir geliştirme veritabanı kullandığından migration üretme yetkisi tek kişide tutulur; diğerleri yalnızca uygular. Bu, aynı numarayı alan çakışan migration'ları önlemek için konulmuş bir süreç kuralıdır.

---

## AI Destekli Geliştirme Süreci

Projede AI araçları geliştirme akışının parçası; ancak "üret ve yapıştır" biçiminde değil. Uygulanan düzen:

1. **Spec önce.** Yeni bir özellik, tasarım dokümanı olarak yazılır: problem, şema değişikliği, kabul kriterleri.
2. **Plan sonra.** Spec, sıralı ve test edilebilir görevlere bölünür.
3. **Test-önce uygulama.** Görev başına önce başarısız test, sonra kod.
4. **Karar kaydı.** Mimari tercihler ve gerekçeleri yazılı tutulur, böylece "neden böyle yapılmış" sorusu üç ay sonra da cevaplanabilir.
5. **Otomatik gate'ler.** Güvenlik taraması commit'i durduran sert bir kapı; kod inceleme ve test kontrolü yumuşak uyarı olarak çalışır.

Bu düzenin gerekçesi deneyimle oluştu: AI'ın ürettiği kodun *çalışması* ile *doğru olması* farklı şeyler. Somut bir örnek, asistanın sistem talimatında vaat edilen bir aksiyonun kod tarafında hiç işlenmediğinin fark edilmesiydi — arayüz sessizce hiçbir şey yapmıyordu, hata da vermiyordu. Bu tür sessiz uyuşmazlıklar ancak çıktıyı satır satır okuyup davranışı test ederek yakalanıyor.

---

## Bilinçli Ödünler

| Karar | Ödün | Gerekçe |
|---|---|---|
| Tek Django app'i | Modül sınırları zayıf | Modeller arası ilişki yoğunluğu çok yüksek; yapay app sınırı migration ve ilişki yönetimini zorlaştırırdı |
| Sunucu taraflı render (SPA değil) | Daha az akıcı etkileşim | Küçük ekip, hızlı iterasyon, SEO ve ilk yükleme; ayrı API + istemci maliyeti bu aşamada karşılanamazdı |
| Senkron AI çağrıları (streaming yok) | Uzun yanıtta bekleme | Karmaşıklığı düşük tutmak; asistan uzun makaleler değil kısa yönlendirmeler üretiyor |
| Branş netlerinde JSON alanı | Alan içinde sorgulama zayıf | 11 branş için kolon açmadan yeni sınav türü eklenebiliyor |
| Vektör benzerliği uygulama katmanında | Büyük külliyatta ölçeklenmez | Mevcut kaynak hacmi için yeterli; vektör veritabanı erken bir bağımlılık olurdu |
| Kazanım bağlarının nullable olması | Veri bütünlüğü daha gevşek | Mevcut içeriğin kademeli etiketlenmesine izin veriyor |

Bu tablo bilinçli olarak dokümanın sonunda: ödünleri gizlemek yerine yazmak, ürünü ileride devralacak kişinin en çok ihtiyaç duyacağı bilgidir.
