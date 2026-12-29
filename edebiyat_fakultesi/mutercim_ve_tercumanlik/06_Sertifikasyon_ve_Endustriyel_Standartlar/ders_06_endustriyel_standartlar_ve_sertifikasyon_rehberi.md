[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Mütercim ve Tercümanlık: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Mütercim ve Tercümanlık · Kademe 06 Ders ve Uygulama Modülü*

> *“Çevirmenler medeniyetlerin arasındaki canlı köprülerdir.” — **Jorge Luis Borges***

---

## 1. Kavramsal Çerçeve: Çeviribilim Kuramından Küresel Dil Endüstrisi Standartlarına

**Mütercim ve Tercümanlık** disiplini, yazılı çeviri (mütercimlik) ile sözlü çeviriyi (tercümanlık) kuramsal eşdeğerlik modellerinden (*Skopos* kuramı, işlevselcilik, söylem çözümlemesi) gerçek dünya kalite ve güvenlik protokollerine taşıyan uygulamalı bir uzmanlık alanıdır. Küresel dil hizmetleri sektörü (LSP), yalnızca “iki dili iyi bilen” bireylerle değil; süreçleri izlenebilir, veri güvenliği belgelenmiş, terminoloji yönetimini makinece okunabilir standartlarda yürüten ve hukuki/tıbbi sorumluluk sınırlarını bilen sertifikalı profesyonellerle çalışır.

Bu modül; yazılı çeviri (**ISO 17100**), makine çevirisi sonrası düzeltme (**ISO 18587**), hukuki çeviri (**ISO 20771**), toplum çevirmenliği (**ISO 13611**), konferans/andaş çeviri kabin ve ses standartları (**ISO 20108 / 20109**), **AIIC** meslek ilkeleri ve Türkiye'deki **MYK Ulusal Yeterlilik Çerçevesi** ile yeminli tercümanlık mevzuatını tek bir başvuru kılavuzunda sentezler.

---

## 2. Küresel Standartlar, Akreditasyon ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Yazılı Çeviri Hizmeti** | **ISO 17100:2015** | ISO | Çevirmen yetkinliği, bağımsız revizör (4-göz ilkesi), proje yönetimi ve kayıt saklama standardı. |
| **MTPE (Post-Editing)** | **ISO 18587:2017** | ISO | Hafif (*light*) ve tam (*full*) makine çevirisi sonrası düzeltme süreç ve uzmanlık ölçütleri. |
| **Hukuk Çevirisi** | **ISO 20771:2020** | ISO | Hukuki metinlerde yetkinlik, gizlilik, bilgi güvenliği ve iki aşamalı uzman denetimi. |
| **Toplum Çevirmenliği** | **ISO 13611:2014** | ISO | Sağlık, göç, adliye ve sosyal hizmet ortamlarında tarafsız sözlü çeviri ilkeleri. |
| **Konferans / Andaş Çeviri** | **ISO 20108 / ISO 20109** | ISO | Eşzamanlı çeviri ses/görüntü kalitesi (20108) ve sabit/mobil kabin teknik şartnamesi (20109). |
| **Ulusal Yeterlilik** | **MYK Çevirmen (Seviye 6)** | Mesleki Yeterlilik Kurumu | Türkiye Ulusal Yeterlilik Çerçevesi'ne (TYÇ) göre ölçülebilir yazılı/sözlü çeviri belgesi. |
| **Yasal Yetkilendirme** | **Noter Yeminli Tercümanlık** | T.C. Noterlik Kanunu | Resmî evrakların hukuki geçerliliği için noter huzurunda yemin zaptı ve imza yetkisi. |
| **Uluslararası Dernek/Sınav** | **AIIC / ATA / CIOL (DipTrans)** | AIIC / ATA / CIOL | Konferans tercümanlığında altın standart (AIIC); yazılı çeviride küresel akreditasyon (ATA, DipTrans). |
| **Veri Değişimi & CAT** | **XLIFF / TMX / TBX / SRX** | OASIS / ISO 30042 | Çeviri bellekleri (`TMX`), segmentasyon (`SRX`), terimce (`TBX`) ve iş paketi (`XLIFF`) birlikte çalışabilirliği. |
| **Kalite Metrikleri** | **MQM** (*Multidimensional Quality Metrics*) | DFKI / W3C | Doğruluk, akıcılık, terminoloji, biçem ve yerelleştirme hatalarının ağırlıklı puanlanması. |

**Kişisel Sertifikasyon vs. Kurumsal Standart Ayrımı:** ISO 17100 ve ISO 20771 esasen çeviri hizmet sağlayıcılarının (kurum veya serbest uzman) denetlenen süreç belgeleridir; **ATA**, **DipTrans**, **MYK Seviye 6** ve **AIIC** üyeliği ise doğrudan bireysel çevirmenin/tercümanın uygulamalı sınav ve mesleki referansla kazandığı yeterliliklerdir.

---

## 3. Uçtan Uca Çeviri ve Kalite Güvence İş Akışı (ISO 17100 + CAT)

```mermaid
flowchart LR
    A["Kaynak Dosya & Kapsam\n(Skopos, XLIFF Hazırlığı)"] --> B["Ön Hazırlık & Terimce\n(TMX Eşleşmesi, TBX Kurulumu)"]
    B --> C["Çeviri (T) / MTPE\n(ISO 17100 / ISO 18587)"]
    C --> D["Bağımsız Revizyon (R)\n(4-Göz İlkesi & MQM Denetimi)"]
    D --> E["Son Okuma & Teknik QA\n(Etiket, Sayı, Format Doğrulama)"]
    E --> F["Teslim, Arşiv & Geri Bildirim\n(TMX Güncelleme & Gizlilik İmhası)"]
```

---

## 4. Örnek Sertifikasyon ve Sınav Hazırlık Planı (MYK Seviye 6 / DipTrans Odaklı)

1. **Dilbilgisi, Metin Türü ve Yapısal Analiz (%25):** Kaynak metnin işlevini (*bilgilendirici, anlatımsal, çağrısallık*), kayıt düzeyini (*register*) ve hedef kitle beklentisini saptayarak *Skopos* stratejisi oluşturma.
2. **Araştırma, Terminoloji ve CAT Yönetimi (%25):** Paralel metin (*parallel text*) tarama, kavram sistemini **ISO 704**'e göre kurma, **TBX/TMX** verilerini düzenli temizleme ve düzenli ifadeler (*regex*) ile QA kontrolleri çalıştırma.
3. **Çeviri, Eşdeğerlik ve Sözlü Aktarım (%25):** Yazılı çeviride alan uzmanlığı (hukuk, tıp, teknik, finans), sözlü çeviride ardıl not alma tekniği (Rozan sembolleri) ve eşzamanlı çeviride *décalage* (zaman aralığı) yönetimi.
4. **Etik, Bilgi Güvenliği ve Akademik Yazım (%25):** **KVKK/GDPR** uyarınca müşteri belgelerinin anonimleştirilmesi, genel yapay zekâ araçlarına gizli veri yüklememe (NDA uyumu), tarafsızlık ve **AIIC** gizlilik ilkeleri.

---

## 5. Çözümlü Uygulama Atölyesi: MQM Hata Matrisiyle Hukuki-Teknik LQA Değerlendirmesi

**Senaryo:** Bir tıbbi cihaz yazılım sözleşmesindeki madde Türkçeye çevrilmiş ve bağımsız revizör tarafından **MQM** (Çok Boyutlu Kalite Metrikleri) ile denetlenmektedir.

> **Kaynak (EN):** *“The Licensee shall not reverse engineer, decompile, or disassemble the Software except to the extent expressly permitted by mandatory applicable law.”*

> **İncelenen Çeviri (TR — Taslak):** *“Lisans Sahibi, yürürlükteki yasaların izin vermesi dışında Yazılımı tersine mühendislik yapmamalı, derlememeli veya sökmemelidir.”*

**Adım 1 — MQM Hata Tespiti ve Ağırlıklandırma:**

| Segment / İfade | Hata Kategorisi (MQM) | Önem Derecesi | Ceza Puanı | Açıklama ve Düzeltme |
| :--- | :--- | :--- | :---: | :--- |
| *“tersine mühendislik yapmamalı”* | Doğruluk / Hukuki Kip (*Mistranslation*) | **Kritik** | -10 | İngilizce sözleşmelerde `shall not` bir öneri (*-mamalı*) değil **kesin yasak** (*yapamaz / yapmayacaktır*) bildirir. |
| *“derlememeli”* | Doğruluk / Teknik Terim (*Terminology*) | **Majör** | -5 | `decompile` = “derlememek” değil **kaynak koda dönüştürmemek / tersine derlememek** anlamına gelir; `compile` ile zıt anlam yaratılmıştır! |
| *“sökmemelidir”* | Terminoloji | **Minör** | -1 | Yazılım bağlamında `disassemble` için yerleşik karşılık **ayrıştırmamak / parçalara ayırmamak** (*disassembly*) terimidir. |
| *“izin vermesi dışında”* | Doğruluk / Eksiltme (*Omission*) | **Majör** | -5 | `expressly permitted by mandatory applicable law` içindeki **emredici** (*mandatory*) ve **açıkça** (*expressly*) vurgusu düşmüştür. |

**Adım 2 — Toplam Kalite Skoru (1000 kelime üzerinden normalize edilmiş örnek):** 18 kelimelik tek bir maddede **-21** ceza puanı alınması (Kritik hata varlığı nedeniyle) belgenin **otomatik ret (Fail)** almasına yol açar.

**Adım 3 — ISO 20771 ve ISO 17100 Uyumlu Düzeltilmiş Metin:**
*“Lisans Sahibi, yürürlükteki emredici hukuk kurallarının açıkça izin verdiği ölçünün dışında, Yazılım üzerinde tersine mühendislik yapamaz, Yazılımı tersine derleyemez veya parçalarına ayıramaz.”*

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Çeviri belleği (TM) olan bir projede insan çevirmen yalnızca boş segmentleri doldurur.”** — *Eleştiri:* %100 veya bağlam içi (*context match*) eşleşmelerde bile terimce güncellemeleri, hedef kitle değişikliği veya zamir uyuşmazlıkları gözden kaçabilir. Uzman revizörü tüm metin bütünlüğünden sorumludur.
2. **“Simültane çeviride iyi olmak için kelimesi kelimesine hızlı konuşmak gerekir.”** — *Eleştiri:* Konferans tercümanlığında esas olan sözdizimsel kopyalama değil, *anlamı yapıbozuma uğratıp yeniden ifade etmedir* (**deverbalizasyon** — Seleskovitch & Lederer). Aşırı kelimesi kelimesine aktarım hedef dilde bilişsel yük ve anlam bozulması yaratır.
3. **“Gizlilik sözleşmesi (NDA) altındaki metinleri ücretsiz çevrimiçi yapay zekâ araçlarına yapıştırmak güvenlidir.”** — *Eleştiri:* Kamuya açık bulut çeviri/LLM servisleri gönderilen metinleri model eğitimi veya günlük kayıtları için saklayabilir. **ISO 20771**, **KVKK** ve **GDPR** uyarınca bu durum ağır sözleşme ihlali ve veri sızıntısı doğurur.
4. **“Yeminli tercüman, belgedeki hukuki veya bilimsel iddiaların doğruluğundan sorumludur.”** — *Eleştiri:* Yeminli tercüman yalnızca kaynak metnin içeriğini eksiksiz ve sadakatle aktardığını onaylar; orijinal belgenin sahteliği veya içeriğin hukuki geçerliliği tasdik makamına aittir.

---

## 7. Kariyer Merdiveni ve Profesyonel Portfolyo Kontrol Listesi

| Seviye | Unvan Örnekleri | Önerilen Sertifikasyon | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- | :--- |
| **Giriş (L3–L4)** | Çevirmen / MTPE Uzmanı / Junior PM | MYK Seviye 6 / Noter Yemin | Teknik/kurumsal çeviri, alt yazı, temel CAT ve QA işlemleri. |
| **Kıdemli (L5)** | Kıdemli Uzman Çevirmen / Terminolog / Konferans Tercümanı | ATA / DipTrans / AIIC Adaylığı | Hukuk/tıp/finans çevirisi, ardıl-eşzamanlı çeviri, TBX ve MQM denetimi. |
| **Lider (L6)** | Dil Hizmetleri Müdürü / Baştercüman / LQA Lideri | ISO 17100 / ISO 20771 Denetim | Çok dilli program yönetimi, tedarikçi kalitesi, veri güvenliği ve stil kılavuzu. |
| **Akademik (L7+)** | Çeviribilimci / Öğretim Üyesi / Standart Komite Üyesi | Doktora + Uluslararası Kurul | Çeviri kuramı, nöral çeviri değerlendirmesi ve ulusal/uluslararası standart yazımı. |

**Portfolyo Doğrulama Kontrol Listesi:**
- [ ] **Açıklamalı Çeviri Dosyası:** Kaynak–erek paralel metin, *Skopos* analizi ve MQM revizyon günlüğü.
- [ ] **TBX / TMX Örnek Paketi:** En az 100 kavramlık, tanımlı ve yasaklı terimleri işaretlenmiş alan sözlüğü + temizlenmiş çeviri belleği.
- [ ] **Sözlü Çeviri Simülasyon Kaydı:** 5–10 dakikalık ardıl (not kâğıdı fotoğrafıyla birlikte) veya eşzamanlı çeviri öz değerlendirme dosyası.
- [ ] **Veri Güvenliği ve Etik Beyanı:** NDA, KVKK/GDPR ve yapay zekâ kullanım sınırlarına dair kişisel mesleki politika belgesi.

---

## 8. Öz Değerlendirme Soruları

1. **Soru:** ISO 17100'deki “4-göz ilkesi” (çevirmen + bağımsız revizör) ile ISO 18587'deki tam/hafif MTPE arasındaki iş bölümü ve risk farkı nedir?
   *İpucu:* İnsan üretimi sıfırdan aktarım ile makine çıktısını düzeltmenin hata profillerini (ör. akıcı ama yanlış çeviri) kıyaslayın.
2. **Soru:** `XLIFF`, `TMX`, `TBX` ve `SRX` standartlarının her biri bir CAT iş akışında hangi sorunu çözer?
   *İpucu:* Belge değişimi, geçmiş çeviri yeniden kullanımı, terim tutarlılığı ve cümle bölme kurallarını eşleştirin.
3. **Soru:** Yukarıdaki hukuki-teknik LQA örneğinde `shall not` ifadesinin *-mamalı* şeklinde çevrilmesi neden “minör” değil “kritik” hata olarak puanlanır?
   *İpucu:* Hukuki yükümlülük/yasak bağlayıcılığı ile etik tavsiye arasındaki farkı açıklayın.
4. **Soru:** Bir konferans tercümanının AIIC ve ISO 20108/20109 standartlarını neden sadece teknik konfor değil **bilişsel performans** meselesi olarak görmesi gerekir?
   *İpucu:* Kabin havalandırması, ses frekans bandı ve görsel hat erişiminin anlık anlama ile *décalage* üzerindeki etkisini analiz edin.
5. **Soru:** Bir serbest çevirmen, gizlilik sözleşmesi bulunan müşteri verisinde nöral makine çevirisi kullanmak isterse hangi yasal ve teknik önlemleri almak zorundadır?
   *İpucu:* Yazılı müşteri onayı, kurum içi/sıfır saklama (*zero-retention*) API kullanımı ve KVKK/GDPR veri işleme ilkelerini değerlendirin.

---

## Kaynakça

- **ISO 17100:2015.** *Translation services — Requirements for translation services.* ISO.
- **ISO 18587:2017.** *Translation services — Post-editing of machine translation output — Requirements.* ISO.
- **ISO 20771:2020.** *Legal translation — Requirements.* ISO.
- **ISO 13611:2014 & ISO 20108/20109.** *Interpreting standards (Community & Simultaneous).* ISO.
- **ISO 30042:2019 (TBX) & OASIS XLIFF 2.1.** *Terminology & Translation data exchange standards.*
- **Mesleki Yeterlilik Kurumu (MYK).** *Ulusal Yeterlilik: Çevirmen (Seviye 6).* Ankara.
- **Lommel, A., Uszkoreit, H., & Burchardt, A.** *Multidimensional Quality Metrics (MQM): A Framework for Declaring and Describing Translation Quality Metrics.* DFKI, 2014.
- **AIIC (International Association of Conference Interpreters).** *Professional Standards & Code of Professional Ethics.* Cenevre.
