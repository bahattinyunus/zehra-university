[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Bilgi ve Belge Yönetimi: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Bilgi ve Belge Yönetimi · Kademe 06 Ders ve Uygulama Modülü*

> *“Kendini tanımak ve toplumu anlamak, geçmişin hafızasıyla geleceğin muhakemesini birleştirir.” — **İbn-i Haldun***

Bu modül, **Bilgi ve Belge Yönetimi** akademik birikimini küresel ölçekte geçerli belge, arşiv, kataloglama ve dijital koruma standartlarına, uluslararası akreditasyonlara, mesleki sertifikasyonlara ve doğrulanabilir bir kariyer portfolyosuna dönüştürmek için hazırlanmıştır. Kurumsal bilginin patlaması, yapay zekâ destekli kurumsal arama (*RAG / Enterprise Search*), e-devlet sistemleri ve **KVKK/GDPR** yaptırımları; bilgi ve belge yöneticisini yalnızca kitap rafı düzenleyen bir görevli olmaktan çıkarıp **bilgi mimarisi, veri yönetişimi, dijital süreklilik ve yasal uyumluluk lideri** konumuna taşımıştır.

---

## 1. Tarihsel ve Kurumsal Çerçeve: Kütüphanecilikten Dijital Bilgi Yönetişimine

Mezopotamya kil tablet arşivlerinden İskenderiye Kütüphanesi'ne, Osmanlı *Defterhâne-i Âmire* geleneğinden modern ulusal arşivlere kadar belge yönetimi, devletlerin ve bilim topluluklarının kurumsal belleğini ayakta tutan temel işlev olmuştur. 20. yüzyıl sonunda elektronik belgelerin hızla yaygınlaşmasıyla birlikte fiziksel koruma ilkeleri (**saygı ilkesi / *respect des fonds***, özgün düzenin korunması) yerini biçimsel uluslararası standartlara bırakmıştır.

Bugün sektör iki büyük omurgaya dayanır:
- **Kütüphane ve Bilgi Erişim Standardizasyonu:** **RDA** (*Resource Description and Access*), **MARC21** ve bağlı veri (*Linked Data*) tabanlı **BIBFRAME** ile küresel kataloglama ve keşif.
- **Kurumsal Belge Yönetimi ve Uzun Süreli Dijital Koruma:** **ISO 15489** (Belge Yönetimi), **TS 13298** (Elektronik Belge Yönetim Sistemi — EBYS), **OAIS / ISO 14721** (Açık Arşiv Bilgi Sistemi) ve **ISO 16363** (Güvenilir Dijital Arşivler).

---

## 2. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Belge Yönetimi** | **ISO 15489 / TS 13298 (EBYS)** | ISO / TSE | Belge üretimi, saklama, tasfiye, güvenlik ve hukuki kanıt değeri. |
| **Dijital Koruma** | **OAIS (ISO 14721) / ISO 16363 / PREMIS** | ISO / CCSDS / LOC | SIP–AIP–DIP yaşam döngüsü, bit-düzeyinde koruma ve denetlenebilir dijital arşiv. |
| **Arşiv Tanımlama** | **ISAD(G) / ISAAR(CPF) / RiC** | ICA | Hiyerarşik arşiv tanımlama, otorite kayıtları ve ilişkisel arşiv ontolojisi (*Records in Contexts*). |
| **Kütüphane Kataloglama** | **RDA / MARC21 / BIBFRAME / Dublin Core** | IFLA / LOC / DCMI | Bibliyografik metaveri, FRBR/LRM modeli ve semantik web birlikte çalışabilirliği. |
| **Mesleki Sertifikasyon** | **CRM / CIP / CDMP / CDIA+** | ICRM / AIIM / DAMA | Uluslararası belge, bilgi ve kurumsal veri yönetimi uzmanlık belgeleri. |
| **Açık Veri & Hukuk** | **FAIR / KVKK / GDPR / ISO 27001** | GO FAIR / KVKK / ISO | Kişisel veri koruma, unutulma hakkı, erişim kontrolü ve bilgi güvenliği. |

### Temel Metaveri ve Paket Standartlarının Karşılaştırması

| Standart | Katman | Temel İşlev | Tipik Kullanım Alanı |
| :--- | :--- | :--- | :--- |
| **Dublin Core** | Tanımlayıcı (*Descriptive*) | 15 temel alanla hızlı ve evrensel kaynak betimleme | Kurumsal akademik arşivler (`DSpace`, `OAI-PMH`) |
| **MARC21 / BIBFRAME** | Bibliyografik & Bağlı Veri | Ayrıntılı kütüphane kaydı ve RDF ontoloji dönüşümü | Üniversite ve ulusal kütüphaneler (`Koha`, `Alma`) |
| **METS / MODS** | Yapısal & Tanımlayıcı | Çok sayfalı dijital nesnelerin (yazma, gazete) paketlenmesi | Dijital kütüphane ve yazma eser portalları |
| **PREMIS** | Koruma (*Preservation*) | Sağlama toplamı (`SHA-256`), format göçü ve olay günlüğü | Ulusal dijital arşivler (`Archivematica`) |

---

## 3. Adım Adım Standart Uyum ve Dijital Arşiv Yol Haritası (6–10 Ay)

Bir kurumun veya üniversite arşivinin **ISO 15489 + OAIS uyumlu dijital belge ve kurumsal hafıza sistemine** geçişini portfolyosunda göstermek isteyen bir adayın 4 aşamalı yol haritası:

1. **Aşama 1 — Envanter, Fon Analizi ve Saklama Planı (Ay 1–2):** Kurumsal belgeler birim ve iş süreçlerine göre sınıflandırılır; **ISO 15489** doğrultusunda *Saklama ve İmha Planı* (*Retention Schedule*) ile **TS 13298** uyumlu dosya planı oluşturulur. KVKK kapsamındaki kişisel veriler işaretlenir.
2. **Aşama 2 — Metaveri Şeması ve Kontrollü Sözlük (Ay 3–4):** Koleksiyon türüne göre **ISAD(G)** (fon–seri–dosya–belge) veya **Dublin Core** eşlemesi yapılır. Türkçe otorite kayıtları (kişi, kurum, konu başlığı) standartlaştırılır; serbest metin etiketleme hataları önlenir.
3. **Aşama 3 — OAIS Paketleme ve Bit Güvenliği (Ay 5–7):** Açık kaynaklı `Archivematica` veya `DSpace` ile örnek 50 dijital nesne **SIP** (*Submission Information Package*) olarak alınır; format doğrulaması (`PDF/A`, `TIFF`, `XML`), `SHA-256` sağlama toplamı üretimi ve **PREMIS** koruma olay kaydıyla **AIP** (*Archival Information Package*) oluşturulur. Kullanıcıya ise düşük boyutlu **DIP** sunulur.
4. **Aşama 4 — Erişim, Bilgi Güvenliği ve Sertifikasyon Başvurusu (Ay 8–10):** **ISO 27001** ve **KVKK** uyarınca rol tabanlı erişim (RBAC), şifreleme ve imha denetim izi belgelenir; **AIIM CIP** veya **DAMA CDMP** (Fundamentals) sertifikasyon hazırlığıyla portfolyo tamamlanır.

```mermaid
flowchart LR
    A["Üretici / Kurum (SIP)"] --> B["Doğrulama, PDF/A & Virüs Taraması"]
    B --> C["SHA-256 & PREMIS Metaveri"]
    C --> D["Uzun Süreli Depo (AIP)"]
    D --> E["Format Göçü & İzleme (Fixity Check)"]
    D --> F["Kullanıcı Erişim Paketi (DIP)"]
```

---

## 4. Örnek Sertifikasyon ve Sınav Hazırlık Planı

1. **Kuramsal İlkeler ve Bilgi Mimarisi (%30):** Provenans/saygı ilkesi, sınıflama kuramları, FRBR/LRM, taksonomi ve ontoloji.
2. **Belge, Arşiv ve Kataloglama Standartları (%25):** ISO 15489, TS 13298, ISAD(G)/RiC, RDA, MARC21 ve Dublin Core.
3. **Dijital Koruma ve Teknoloji (%25):** OAIS, PREMIS, format göçü, OAI-PMH, bağlı veri ve arama sistemleri.
4. **Hukuk, Etik ve Bilgi Yönetişimi (%20):** KVKK/GDPR, Bilgi Edinme Hakkı, telif, açık erişim ve ISO 27001.

---

## 5. Profesyonel Portfolyo Kontrol Listesi

- [ ] **Açıklamalı Bibliyografya:** En az 15 uluslararası standart, arşiv ve bilgi erişim kaynağının sentezi.
- [ ] **Örnek Saklama ve İmha Planı:** ISO 15489 / TS 13298 ve KVKK gerekçeli tablo.
- [ ] **ISAD(G) veya Dublin Core Katalog Seti:** En az 50 kaydın otorite kontrollü CSV/XML/MARC çıktısı.
- [ ] **OAIS & Fixity Uygulama Raporu:** `SHA-256` sağlama toplamı, `PDF/A` dönüşümü ve PREMIS günlüğü.
- [ ] **Açık Erişim veya Bilgi Politikası Taslağı:** FAIR uyumlu kurumsal veri yönetimi planı (DMP).

---

## 6. Bilgi ve Belge Yönetimi Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Kütüphaneci / Arşivci / Belge Yönetimi Uzman Yrd. | Kataloglama, sınıflama, dijitalleştirme, EBYS kayıt ve kullanıcı desteği. |
| **Kıdemli (L5)** | Kıdemli Bilgi Mimarı / Veri Yönetişim Uzmanı / Dijital Küratör | Metaveri modelleme, saklama planı, OAIS koruma ve KVKK uyumu. |
| **Lider (L6)** | Arşiv Müdürü / Kütüphane Daire Başkanı / Bilgi Güvenliği Yöneticisi | Kurumsal strateji, ISO 15489/16363 denetimi, bütçe ve ekip liderliği. |
| **Akademik (L7+)** | Öğretim Üyesi / Ulusal Bilgi Politikası Danışmanı | Bilgi erişim kuramı, dijital beşeri bilimler ve standart komitesi üyeliği. |

---

## 7. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **Yanılgı 1 — “Belgeyi tarayıp buluta veya harici diske yüklemek dijital koruma sağlar.”** Tarama yalnızca erişimi kolaylaştırır; dosya formatı eskimesi, bit çürümesi (*bit rot*), sağlama toplamı eksikliği ve metaveri kaybı çözülmeden dijital kopya 10 yıl içinde okunamaz hale gelebilir.
- **Yanılgı 2 — “KVKK/GDPR gereği tüm kurumsal belgeler süresiz saklanmalı veya hemen silinmelidir.”** Doğru yaklaşım ikisinin ortasıdır: yasal saklama süresi dolmamış belgeler korunurken, süresi dolan ve tarihsel/arşivsel değeri bulunmayan kişisel veriler **belgelendirilmiş imha tutanağıyla** düzenli tasfiye edilir.
- **Yanılgı 3 — “Kurumsal yapay zekâ (RAG/LLM) sistemleri iyi metaveri olmadan da belgeleri kusursuz bulur.”** Sürüm bilgisi, geçerlilik tarihi, yetki düzeyi ve otorite kontrollü konu başlığı içermeyen belge yığınları, yapay zekânın güncel olmayan veya gizli belgeleri kaynak göstererek **yanlış/tehlikeli yanıt üretmesine** yol açar.
- **Yanılgı 4 — “Excel'de dosya listesi tutmak arşiv envanteri için yeterlidir.”** Hiyerarşik ilişkileri (fon–seri–dosya–belge), otorite denetimini ve değişmezlik (*audit trail*) kaydını desteklemeyen düz tablolar, büyüyen koleksiyonlarda sürüm çakışması ve veri kaybı üretir.

---

## 8. Öz Değerlendirme Soruları

1. **OAIS Paket Ayrımı:** Dijital bir arşivde aynı içeriğin neden **SIP**, **AIP** ve **DIP** olarak üç ayrı paket türünde yönetildiğini ve her birinin hedef kitlesini açıklayınız. *(İpucu: Koruma formatı ile kullanıcıya sunulan erişim formatı arasındaki farkı vurgulayın.)*
2. **Bit Çürümesi ve Fixity:** Bir kurum arşivinde 50 terabaytlık `TIFF` görsel koleksiyonunda sessiz veri bozulmasını (*silent corruption*) erken tespit etmek için hangi teknik protokol kurulmalıdır? *(İpucu: `SHA-256` sağlama toplamı, periyodik doğrulama ve 3-2-1 yedekleme kuralını açıklayın.)*
3. **TS 13298 ve Hukuki Kanıt:** Bir elektronik yazışmanın mahkemede güvenilir kanıt sayılabilmesi için belge yönetim sisteminde hangi unsurların (zaman damgası, değiştirilemezlik, yetki) sağlanması gerekir? *(İpucu: ISO 15489 güvenilirlik, bütünlük ve kullanılabilirlik ölçütlerini kullanın.)*
4. **ISAD(G)'den RiC'e Geçiş:** Klasik ağaç/hiyerarşi tabanlı tanımlamadan grafik/ilişkisel (*Records in Contexts*) modele geçişin çoklu kuruma bağlı belgelerdeki avantajı nedir? *(İpucu: Birden fazla üretici veya tarihî kurum değişikliği senaryosunu düşünün.)*
5. **Kurumsal AI ve Metaveri:** Bir şirketin RAG tabanlı bilgi asistanı güncel olmayan yönetmeliği kullanıcıya sunduğunda hangi belge yönetimi standart eksiği sorumlu tutulabilir? *(İpucu: Yaşam döngüsü durumu, yürürlük tarihi ve sürüm/superseded etiketlerini tartışın.)*

---

## Kaynakça

- International Organization for Standardization (ISO). *ISO 15489-1:2016 Information and Documentation — Records Management*; *ISO 14721 (OAIS)*; *ISO 16363 (Audit and Certification of Trustworthy Digital Repositories)*.
- TSE (Türk Standardları Enstitüsü). *TS 13298: Elektronik Belge ve Arşiv Yönetimi*.
- International Council on Archives (ICA). *ISAD(G)* & *Records in Contexts — Conceptual Model (RiC-CM)*.
- IFLA Library Reference Model (LRM) & RDA Toolkit (Resource Description and Access).
- Library of Congress. *PREMIS Data Dictionary for Preservation Metadata* (v3.0) & *BIBFRAME 2.0*.
- 6698 Sayılı Kişisel Verilerin Korunması Kanunu (KVKK).
