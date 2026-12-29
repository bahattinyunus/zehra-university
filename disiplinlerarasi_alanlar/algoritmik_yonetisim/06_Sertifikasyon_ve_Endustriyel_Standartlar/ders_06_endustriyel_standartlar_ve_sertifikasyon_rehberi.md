[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Algoritmik Yönetişim: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Algoritmik Yönetişim · Kademe 06 Ders ve Uygulama Modülü*

> *“Adalet ve stratejik öngörü, devletlerin ve medeniyetlerin kalıcılığını belirleyen iki temel sütundur.” — **İbn-i Haldun***

Bu modül, **Algoritmik Yönetişim** akademik birikimini küresel ölçekte geçerli standartlara, akreditasyonlara, mesleki sertifikasyonlara ve doğrulanabilir bir kariyer portfolyosuna dönüştürmek için hazırlanmıştır.

### Tarihsel ve Kurumsal Çerçeve

Yirminci yüzyılın ikinci yarısında uluslararası hukuk, istihbarat analiz standartları ve veri koruma rejimleri ayrı silolar halinde gelişmiştir. Ancak 2020'li yıllarda algoritmik karar sistemlerinin kamu idaresi, finans, sağlık, güvenlik ve sınır yönetimi gibi yüksek riskli alanlara hızla yayılması; hukuk devleti ilkeleriyle yazılım mühendisliği ve yönetişim standartlarını aynı uyumluluk çatısında birleştirme zorunluluğu doğurmuştur. Günümüzde AB Yapay Zeka Tüzüğü (EU AI Act), ISO/IEC 42001 (Yapay Zeka Yönetim Sistemi), NIST AI Risk Management Framework (AI RMF), GDPR/KVKK ve klasik uluslararası sözleşmeler birbiriyle kesişen **çok katmanlı bir denetim mimarisi** oluşturmaktadır.

Bu kademede amaç yalnızca sınav geçmek değil; bir kurumun algoritmik sistemini baştan sona denetleyebilecek, risk seviyesini sınıflandırabilecek, yasal dayanakla teknik dokümantasyonu eşleştirebilecek ve karar vericiye savunulabilir bir uyum yol haritası sunabilecek mesleki olgunluğa ulaşmaktır.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **İnsancıl & Savaş Hukuku** | **Cenevre Sözleşmeleri** | ICRC | Silahlı çatışma hukuku, otonom sistemlerde ayrım/orantılılık ilkeleri ve sivillerin korunması. |
| **Deniz Hukuku** | **UNCLOS (1982)** | BM | Deniz yetki alanları, geçiş ve kaynak haklarının dijital/uydu tabanlı izlenmesi. |
| **İnsan Hakları** | **AİHS / BM Sözleşmeleri** | AK / BM | Temel hak ve özgürlüklerin algoritmik kararlara karşı uluslararası koruması. |
| **Analitik Standart** | **ICD 203 (Analytic Tradecraft)** | ODNI | İstihbarat ve politika analizinde nesnellik, kaynak güvenilirliği ve belirsizlik ifadesi ölçütleri. |
| **İyi Düzenleme** | **OECD Regulatory Policy & AI Principles** | OECD | Kamu politikası, şeffaflık, hesap verebilirlik ve düzenleyici etki değerlendirmesi. |
| **YZ Yönetim & Risk** | **ISO/IEC 42001 & NIST AI RMF** | ISO / NIST | Kurumsal YZ yönetişim sistemi, risk değerlendirme (Govern-Map-Measure-Manage) ve iç denetim. |
| **Veri & Siber Uyum** | **KVKK / GDPR / Tallinn Manual** | AB / NATO CCDCOE | Kişisel veri koruma, otomatik karar itiraz hakkı ve siber alanda uluslararası hukuk. |
| **Mesleki Sertifikasyon** | **CIPP/E · AIGP · CISA** | IAPP / ISACA | Veri mahremiyeti, yapay zeka yönetişimi ve bilgi sistemleri denetiminde küresel yetkinlik belgesi. |

---

## 2. Biçimsel Risk Sınıflandırma ve Uyum Hesabı

Endüstriyel uyum denetimlerinde bir algoritmik sistemin risk skoru genellikle **olasılık ($P$)**, **etki şiddeti ($S$)** ve **kontrol etkinliği ($C \in [0,1]$)** bileşenleriyle modellenir:

$$R_{\text{artık}} = (P \times S) \times (1 - C)$$

Burada $P \in \{1,\dots,5\}$ ihlal veya sistematik hata olasılığını, $S \in \{1,\dots,5\}$ temel hak, güvenlik veya mali etki şiddetini ve $C$ uygulanan teknik/hukuki kontrollerin (insan gözetimi, alt grup doğrulama, kayıt tutma, itiraz mekanizması) risk azaltma katsayısını gösterir. Kurumsal yönetişimde $R_{\text{artık}}$ değeri eşik sınırını ($\tau_{\text{kabul}}$) aştığında sistem üretime alınamaz; **düzenleyici durdurma (regulatory gate)** devreye girer.

---

## 3. Adım Adım Denetim ve Sertifikasyon Vaka Atölyesi

**Senaryo:** Bir kamu bankası, kredi tahsis kararlarını hızlandırmak amacıyla harici bir tedarikçiden satın aldığı makine öğrenmesi modelini devreye alacaktır. Kurum içi uyum ekibi olarak sizden ISO/IEC 42001, GDPR Madde 22 / KVKK Madde 11 ve ICD 203 analitik standartları çerçevesinde yayına çıkış (go/no-go) değerlendirmesi istenmektedir.

**Adım 1 — Kapsam ve Yasal Sınıf Tespiti:**
Kredi değerliliği skorlaması bireylerin ekonomik haklarına doğrudan etki ettiğinden **yüksek riskli** kategoride sınıflandırılır. Tamamen otomatik ret kararı verilmesi durumunda veri sahibine itiraz, insan müdahalesi talep etme ve mantık hakkında bilgi alma haklarının tanınması zorunludur.

**Adım 2 — İçsel Risk ve Kontrol Değerlendirmesi:**
- Önyargı/ayrımcılık riski: $P = 4$, $S = 5 \Rightarrow R_{\text{içsel}} = 20$.
- Uygulanan ilk kontroller: Sadece teknik test doğruluğu raporlanmış, ancak yaş/cinsiyet/bölge vekil değişkenleri denetlenmemiş ve insan itiraz süreci kurulmamış ($C = 0.25$).
- İlk artık risk: $R_{\text{artık}}^{(1)} = 20 \times (1 - 0.25) = 15.0$. (Kabul eşiği $\tau_{\text{kabul}} = 8.0$ olduğundan **RED / Koşullu Durdurma**.)

**Adım 3 — Düzeltici Önlem Planı ve Yeniden Skorlama:**
1. Tedarikçiden eğitim verisi özeti, alt grup performans kırılımı ve model kartı talep edilir.
2. Vekil değişken temizliği ve eşik kalibrasyonu yapılır; yüksek belirsizlikli tüm red kararları zorunlu insan komitesine yönlendirilir.
3. Bağımsız iç denetim, aylık sapma (*drift*) izleme ve kayıt saklama (audit trail) devreye alınır.
- Güncellenmiş kontrol etkinliği $C = 0.65 \Rightarrow R_{\text{artık}}^{(2)} = 20 \times (1 - 0.65) = 7.0 \le 8.0$.

**Adım 4 — Nihai Denetim Notu:**
Sistem yalnızca yukarıdaki üç kontrolün canlı ortamda kanıtlanması, kayıt defterine işlenmesi ve periyodik gözden geçirme takvimine bağlanması koşuluyla **koşullu onay** alabilir.

---

## 4. Örnek Sertifikasyon ve Sınav Hazırlık Planı

1. **Kuram ve Normatif Temeller (%25):** Hukuk kaynakları, temel haklar hiyerarşisi, devlet kuramları ve ilkeler (1.–3. haftalar).
2. **Strateji ve Uluslararası Sistem (%25):** Aktör analizi, oyun teorisi, dijital egemenlik ve kriz yönetimi (4.–6. haftalar).
3. **Analiz Metodolojisi, Standartlar ve OSINT (%25):** ISO/IEC 42001, NIST AI RMF, ACH, kaynak doğrulama ve önyargı kontrolü (7.–9. haftalar).
4. **Politika, Denetim ve Müzakere (%25):** Uyum vaka çözümü, artık risk hesabı, hukuki görüş yazımı ve yönetici iletişimi (10.–12. haftalar).

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Sertifika Aldıysak Hukuki Risk Sıfırdır” Yanılgısı:** ISO/IEC 42001 veya benzeri yönetim sistemi sertifikaları süreç olgunluğunu belgeler; ancak modelin somut bir olayda ayrımcılık veya hak ihlali üretmesi halinde idari ve cezai sorumluluğu ortadan kaldırmaz.
2. **Kutu İşaretleme (Checkbox Compliance) Tuzağı:** Gerçek risk analizi yapılmadan şablon doküman doldurulması, denetim anında hızla çöker. İyi standart uygulaması canlı log, izlenebilir karar zinciri ve tekrarlanabilir test sonuçları gerektirir.
3. **Uluslararası Mevzuatın Tek Tip Olduğunu Sanmak:** AB, ABD, Çin ve Türkiye düzenleyici yaklaşımları (risk-temelli tüzük, sektörel çerçeve, merkezi sicil vb.) önemli ölçüde ayrışır; çok ülkeli operasyonlarda en katı normun ortak taban alınması yaygın bir mühendislik stratejisidir.
4. **Hukuk ve Mühendisliğin Ayrı Dil Konuşması:** Uyum uzmanları teknik metrikleri (TPR, FPR, drift, SHAP), mühendisler ise hukuki ölçütleri (ölçülülük, meşru amaç, hesap verebilirlik) tercüme edemediğinde sistemsel denetim körlüğü oluşur.

---

## 6. Öz Değerlendirme Soruları

1. ISO/IEC 42001 yönetim sistemi standardı ile NIST AI RMF arasındaki temel yapısal fark nedir?
   *İpucu: Sertifikalandırılabilir denetim standardı ile gönüllü risk yönetimi çerçevesi ayrımını yapınız.*
2. Yukarıdaki kamu bankası vakasında artık risk $R_{\text{artık}}$ kabul eşiğinin altına inmesine rağmen hangi kurumsal süreçlerin canlıda sürekli izlenmesi gerekir?
   *İpucu: Veri dağılımı kayması (*drift*) ve müşteri itiraz oranlarının trendini düşününüz.*
3. ICD 203 analitik standardı kapsamında “olasılık dili” (ör. *yüksek ihtimalle*) ile “güven düzeyi” (*orta güven*) neden birbirinden ayrı raporlanır?
   *İpucu: Bir olayın gerçekleşme ihtimali ile eldeki kanıtların kalitesini ayırt ediniz.*
4. Bir modelde “kişisel veri (ad, kimlik no, cinsiyet) çıkarıldı” iddiası neden tek başına ayrımcılık riskini ortadan kaldırmaz?
   *İpucu: Posta kodu, harcama alışkanlığı veya cihaz tipi gibi vekil değişkenleri (*proxy*) inceleyiniz.*
5. Uluslararası bir teknoloji firmasının hem GDPR hem de KVKK kapsamında veri işlerken kurması gereken asgari üç teknik-idari güvenceyi sıralayınız.
   *İpucu: Hukuki dayanak, aydınlatma/itiraz mekanizması ve veri minimizasyonu ilkelerine odaklanınız.*

---

## 7. Profesyonel Portfolyo Kontrol Listesi

- [ ] **Politika Brifingi (Policy Brief):** 1–2 sayfalık karar verici özeti ve seçenek analizi.
- [ ] **Algoritmik Etki Değerlendirmesi (AIA / FRIA):** Temel haklar, alt grup performansı ve azaltım kontrollerini içeren örnek rapor.
- [ ] **ACH Analiz Matrisi:** Hipotezler, kanıt ağırlıkları ve erken uyarı göstergeleri.
- [ ] **Hukuki / Antlaşma İncelemesi:** İçtihat ve normlar hiyerarşisi ışığında gerekçeli görüş.
- [ ] **Kriz Senaryosu Tatbikat Notu:** Çok aktörlü risk, iletişim ve diplomasi stratejisi.

---

## 8. Algoritmik Yönetişim Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Araştırmacı / Politika Analisti / Uyum Uzman Yrd. | Mevzuat taraması, veri/belge doğrulama, model envanteri ve brifing hazırlığı. |
| **Kıdemli (L5)** | YZ Yönetişimi / İstihbarat / Hukuk Uzmanı | Bağımsız dosya yönetimi, etki değerlendirmesi, denetim ve risk raporlama. |
| **Lider (L6)** | Daire / Program / Uyum Direktörü | Kurumlar arası müzakere, yönetişim mimarisi, strateji ve kriz yönetimi. |
| **Üst Düzey (L7+)** | Büyükelçi / Baş Denetçi / Stratejik Danışman | Ulusal ve uluslararası düzenleyici süreçlere ve standart yapımına liderlik. |

---

## Kaynakça

- **ISO/IEC 42001:2023** — *Information technology — Artificial intelligence — Management system*.
- **NIST** — *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*, 2023.
- **OECD** — *OECD Principles on Artificial Intelligence*, OECD Publishing.
- **ODNI** — *Intelligence Community Directive (ICD) 203: Analytic Standards*.
- **M. N. Schmitt (ed.)** — *Tallinn Manual 2.0 on the International Law Applicable to Cyber Operations*, Cambridge University Press.
- **R. J. Heuer Jr.** — *Psychology of Intelligence Analysis*, CSI.
