[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Adalet: İleri Uzmanlık ve Proje Tasarımı
### *Adalet · Kademe 03 Ders ve Uygulama Modülü*

> *“Düzen, doğru kayıt ve adil uygulama; kurumların güvenilirliğini inşa eden sessiz güçtür.” — **Ahi Evran***

Bu modül, temel hukuk bilgisi, anayasa/idare/medeni usul çekirdeğini (**Kademe 00–02**) tamamlayan **Adalet** ön lisans öğrencisinin yargı bürokrasisi, **UYAP** dijital dosya ekosistemi, tebligat ve hak düşürücü süre disiplini, icra takibi ve veri güvenliği kısıtları altında uçtan uca bir uygulama dosyası tasarlamasını hedefler. Adalet hizmetlerinde tek bir gün geciken süre veya eksik bir evrak, telafisi imkânsız hak kaybına yol açabilir; bu nedenle sistemli kayıt ve kontrol kültürü mesleğin temel taşıdır.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **UYAP, Kalem & Dosya Yönetimi** | Elektronik tebligat, süre takibi, safahat, arşiv ve gizlilik | Standartlaştırılmış dava/kalem takip seti |
| **İcra ve İflas İşlemleri (İİK)** | İlamsız/ilamlı takip, ödeme emri, itiraz, haciz ve satış süreleri | Uçtan uca örnek icra dosyası simülasyonu |
| **Hukuki Yazışma & Dilekçe Tekniği** | Olay özeti, hukuki sebep, delil listesi ve netice-i talep | HMK md. 119 uyumlu örnek dilekçe paketi |
| **DGS & Hukuk Lisans Tamamlama** | Dikey geçiş çalışma mimarisi, temel mantık/sayısal/sözel plan | Ölçülebilir 36 haftalık DGS yol haritası |

<!-- uaos:gorsel -->
![Gavel](../../../assets/lessons/gavel.webp)

> **🔎 Kavram Odağı · Gavel** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Gavel)
>
> *Görsel: Jonathunder · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:CourtGavel.JPG)*
<!-- /uaos:gorsel -->

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Adalet** uygulama projelerinde hız kadar usule uygunluk ve kişisel veri güvenliği dengelenir:

| Boyut | Temel Soru | Doğrulama Yöntemi |
| :--- | :--- | :--- |
| **Usul & Süre Doğruluğu** | Tebligat, itiraz ve adli tatil süreleri hatasız hesaplandı mı? | Çift kontrol (*maker-checker*) süre çizelgesi |
| **Güvenilirlik / Veri Bütünlüğü** | Dosya sürümleri, delil numaraları ve yedekleme eksiksiz mi? | Standart adlandırma ve hash/yedek kontrolü |
| **Maliyet / Verimlilik** | Harç, avans, tebligat ve zaman maliyeti optimize edildi mi? | Masraf/avans tablosu ve iş akış zaman ölçümü |
| **Etik / KVKK & Gizlilik** | Özel nitelikli veriler ve gizlilik kararları korundu mu? | Erişim yetkisi kontrolü ve anonimleştirme denetimi |

### Usul Hukukunda Temel Süre ve Kavram Ayrımı

| Kavram | Hukuki Niteliği | Hâkim Re'sen Dikkate Alır mı? | Kesilme / Durma |
| :--- | :--- | :---: | :--- |
| **Hak Düşürücü Süre** | Hakkın özünü sona erdirir | **Evet** | Kural olarak kesilmez/durmaz |
| **Zamanaşımı** | Dava/talep edilebilirliği (*def'i*) sınırlar | Hayır (ileri sürülmeli) | Kanuni sebeplerle kesilebilir/durabilir |
| **Adli Tatil Uzaması** | 20 Temmuz–31 Ağustos arası (HMK/İYUK) | Evet (kapsamdaki işlerde) | Tatil bitiminden itibaren kanuni ek süre |

*(Önemli kural: **7201 sayılı Tebligat Kanunu md. 7/a** uyarınca elektronik tebligat, muhatabın elektronik adresine ulaştığı tarihi izleyen **beşinci günün sonunda** yapılmış sayılır.)*

---

## 3. Uygulamalı Proje Geliştirme Aşamaları

```mermaid
flowchart LR
    A["Olay / Evrak Girişi"] --> B["Süre & Yetki Kontrolü (HMK/İİK)"]
    B --> C["Dilekçe / Örnek Dosya Dizini"]
    C --> D["Çift Kontrol (Süre, Harç, KVKK)"]
    D --> E["UYAP Uyumlu Arşiv & Savunma"]
    E -->|"Denetim Geri Bildirimi"| A
```

1. **Kapsam ve Dosya Türü Seçimi (Hafta 1–2):** Bir dava, icra veya idari başvuru senaryosu belirlenir; geçerli mevzuat maddeleri ve süre riskleri çıkarılır.
2. **Alternatif Akış İncelemesi (Hafta 3–5):** Fiziki dosya düzeni ile dijital **UYAP/UDF** uyumlu dosyalama karşılaştırılır; hata olasılığını düşüren adlandırma standardı (`YYYY-AA-GG_DosyaNo_Tur_v01`) seçilir.
3. **Uygulama ve Çift Kontrol (Hafta 6–11):** Örnek dilekçeler, delil dizini, harç/masraf hesap çizelgesi ve süre alarm takvimi doldurularak üç farklı hata senaryosuna karşı (*eksik imza, tatil günü bitişi, yanlış görevli mahkeme*) test edilir.
4. **Final Teslim ve Savunma (Hafta 12–14):** Anonimleştirilmiş tam örnek dosya, risk listesi ve kontrol raporu değerlendirme jürisine sunulur.

---

## 4. Adım Adım Çalışılmış Vaka: Elektronik Tebligat ve İtiraz Süresi Hesabı

Kurgusal bir ilamsız icra takibinde (genel haciz yolu) ödeme emrinin borçlunun UETS (Ulusal Elektronik Tebligat Sistemi) kutusuna **10 Nisan** günü düştüğünü varsayalım (10 Nisan ile başlayan süreçte resmi tatil ve adli tatil çakışması bulunmamaktadır; 23 Nisan resmî tatildir fakat ara gündür, son gün değildir).

1. **E-Tebligatın Yapılmış Sayıldığı Tarih (5 Gün Kuralı):** Tebligatın kutuya ulaştığı günü (*10 Nisan*) izleyen **beşinci günün sonu** = `10 + 5 =` **15 Nisan** (tebligat tarihi).
2. **Süre Başlangıcı ve Uzunluğu:** Genel haciz yoluyla ilamsız takipte borca/imzaya itiraz süresi (İİK md. 62) tebliği izleyen günden itibaren **7 gündür**. Süre **16 Nisan**'da başlar.
3. **7 Günlük Hesap:** `16 (1)`, `17 (2)`, `18 (3)`, `19 (4)`, `20 (5)`, `21 (6)`, `22 (7)` → Son gün **22 Nisan** mesai sonu (UYAP üzerinden elektronik işlemde gün sonu `23:59` esas alınır).
4. **Resmî Tatil Kontrolü:** Son gün hafta sonuna veya resmî tatile rastlasaydı süre takip eden ilk iş gününün sonuna uzardı; `22 Nisan` iş günü olduğundan uzama olmaz.
5. **Kalem Güvenlik Önlemi:** Büro içi erken uyarı takvimine son gün yerine **19 Nisan** (`T-3 gün`) iç kontrol alarmı kurulur ve delil/vekaletname ekleri önceden doğrulanır.

---

## 5. Önerilen İleri Araç Yığını

- **Ofis & Tablo:** `LibreOffice Writer / Calc`, `Excel / Sheets`, `PDF Araçları`, `UYAP UDF Editörü`
- **Takip & Arşiv:** `Notion`, `Google Calendar`, şifreli yerel yedekleme ve sürümleme
- **Mevzuat & Sınav:** `mevzuat.gov.tr`, `Resmi Gazete`, `Yargıtay/Danıştay Karar Arama`, `Anki`

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **"Elektronik tebligat okunduğu gün tebliğ edilmiş sayılır":** Yanlıştır. Tebligat Kanunu md. 7/a uyarınca alıcının mesajı ne zaman açtığından bağımsız olarak elektronik adrese ulaştığı tarihi izleyen **beşinci günün sonunda** yapılmış sayılır.
- **"Her dava süresi adli tatilde kendiliğinden durur":** Hayır. İcra dairelerindeki işlemler, nafaka, iş davaları, ihtiyati tedbir ve tutuklu ceza işleri gibi kanunda açıkça sayılan işler adli tatilden etkilenmez.
- **"Kâğıt evrakı tarayıp rastgele isimle kaydetmek dijital arşivdir":** Standart adlandırma, indeks ve OCR metin aranabilirliği olmadan binlerce PDF'ten oluşan klasör arşivi değil, bilgi yığınıdır.
- **"Stajyer veya kâtip kişisel e-posta/mesajlaşma uygulamasıyla dava evrakı paylaşabilir":** Ciddi KVKK ihlali ve mesleki sır saklama riski taşır; tüm paylaşımlar yetkili ve şifreli kurumsal kanallar üzerinden yapılmalıdır.

---

## 7. Öz Değerlendirme Soruları

1. **Bir e-tebligat `1` Mart'ta UETS kutusuna ulaştıysa ve alıcı bunu `2` Mart'ta açtıysa tebliğ tarihi hangi gündür?** *(İpucu: Beş gün kuralının "açılma" tarihine değil "ulaşma" tarihine bağlı olduğunu hatırlayın.)*
2. **HMK md. 119'a göre bir dava dilekçesinde bulunması gereken temel zorunlu unsurlardan dördünü sıralayın.** *(İpucu: Mahkeme adı, tarafların kimlik/adres bilgileri, vakıalar ve açık talep sonucunu düşünün.)*
3. **Hak düşürücü süre ile zamanaşımı def'i arasındaki fark yargılama sırasında unutulduğunda ne sonuç doğurur?** *(İpucu: Hâkimin re'sen gözetip gözetemediği ayrımına odaklanın.)*
4. **Dava dosyalarındaki kimlik/sağlık bilgilerinin bir sunumda örnek olarak gösterilmesi öncesinde hangi işlem zorunludur?** *(İpucu: Kişiyi belirlenebilir kılan verilerin geri döndürülemez biçimde anonimleştirilmesi kuralını açıklayın.)*
5. **Adalet ön lisans mezunlarının DGS ile dikey geçiş sürecinde sayısal-sözel dengesini koruması neden belirleyicidir?** *(İpucu: Eşit ağırlık puan hesaplama katsayılarını ve boş bırakmama/zaman yönetimini tartışın.)*

---

## Kaynakça

- **T.C. Mevzuatı** — *6100 Sayılı HMK, 2004 Sayılı İİK, 7201 Sayılı Tebligat Kanunu ve 6698 Sayılı KVKK*.
- **T.C. Adalet Bakanlığı** — *UYAP Eğitim ve Kullanım Kılavuzları*: Elektronik yargı iş akışları.
- **B. Kuru** — *Medeni Usul Hukuku El Kitabı* (Yetkin): Dava, tebligat ve süre sistematiği.
- **E. Özkan / M. Karslı** — *İcra ve İflas Hukuku Temel Uygulama*: Takip yolları ve kalem işlemleri.
- **C. Gürpınar** — *Hukuki Yazışma ve Adalet Kalem Yönetimi*: Dilekçe ve arşivleme standartları.
