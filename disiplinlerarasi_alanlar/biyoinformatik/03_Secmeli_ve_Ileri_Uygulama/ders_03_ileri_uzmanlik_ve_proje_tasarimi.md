[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Biyoinformatik: İleri Uzmanlık ve Proje Tasarımı
### *Biyoinformatik · Kademe 03 Ders ve Uygulama Modülü*

> *“Yaşam, moleküler bilginin termodinamik ve evrimsel zaman içinde ustaca orkestrasyonudur.” — **Francis Crick***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Biyoinformatik** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya biyolojik, istatistiksel ve düzenleyici kısıtlar altında uçtan uca bir araştırma veya mühendislik projesi tasarlamasını sağlar. İleri düzey biyoinformatik projeleri artık yalnızca tek seferlik komut satırı betikleriyle yürütülmemektedir; modern standart, sürüm kontrollü, konteynerize, başka bir laboratuvar tarafından tek komutla yeniden üretilebilir ve klinik/deneysel karar destek niteliği taşıyan veri boru hatları (pipelines) kurmaktır.

---

## 1. Tarihsel Dönüşüm ve İleri Uzmanlaşma Hatları

Biyoinformatik proje mimarisi son on yılda üç büyük kırılmadan geçmiştir: tekil Perl/Python betiklerinden **bildirimsel iş akışı yöneticilerine** (`Nextflow`, `Snakemake`), toplu (bulk) doku ortalamalarından **tek hücreli ve uzamsal omik** çözünürlüğe ve yalnızca istatistiksel bağlanma skorlarından **derin öğrenme destekli yapısal tasarım + moleküler dinamik** birleşimine. Kademe 03 öğrencisi aşağıdaki dört uzmanlaşma hattından birini seçerek başyapıt projesini şekillendirir:

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı | Temel Doğrulama Standardı |
| :--- | :--- | :--- | :--- |
| **İlaç Keşfi ve PK/PD** | Hesaplamalı bağlanma (docking), QSAR, moleküler dinamik ve farmakokinetik | ADME/PK simülasyon ve aday sıralama raporu | Çapraz doğrulama, decoy testleri (AUC-ROC) |
| **Genomik ve Hesaplamalı Biyoloji** | NGS varyant analizi, tek hücre transkriptomik (scRNA-seq), çoklu-omik entegrasyon | Tekrarlanabilir omik boru hattı (`Nextflow`/`Docker`) | Altın standart benchmark (GIAB vb.), FDR |
| **Formülasyon ve Biyofarmasötikler** | Lipid nanopartikül (LNP), mRNA sekonder yapı optimizasyonu, biyobenzer stabilite | Steril/hedefli taşıyıcı hesaplamalı tasarım dosyası | Termodinamik kararlılık ve immünojenisite kontrolü |
| **Ruhsatlandırma ve Kalite Güvence** | GLP/GMP denetim izi, ICH/FDA biyoinformatik doğrulama kılavuzları | CTD modül özeti ve doğrulama protokolü | İzlenebilirlik, sürüm kilidi, veri bütünlüğü |

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Biyoinformatik** projelerinde tek bir istatistiksel ölçütü (örneğin yalnızca ham duyarlılık veya docking skorunu) maksimize etmek neredeyse her zaman hatalı biyolojik yorumlara yol açar. Gerçekçi bir sistem tasarımında aşağıdaki dört kısıt aynı anda dengelenir:

| Boyut | Temel Soru | Doğrulama Yöntemi | Tipik Hata Modu |
| :--- | :--- | :--- | :--- |
| **Performans / Etki** | Hedeflenen biyolojik veya tanısal ölçüt güvenilir biçimde karşılanıyor mu? | Kıyaslama, dış kohort validasyonu veya ıslak laboratuvar pilotu | Parti etkisini (batch effect) biyolojik sinyal sanmak |
| **Güvenilirlik / Risk** | Kenar durumlar (düşük okuma derinliği, kirli numune, mutasyon) yönetiliyor mu? | Stres testi, FMEA, negatif/pozitif kontrol ve duyarlılık analizi | Kalite kapısı (QC gate) olmadan boru hattını sürdürmek |
| **Maliyet / Kaynak** | Bulut/HPC süresi, disk alanı, bellek ve ekip iş gücü sınırı korunuyor mu? | Profilleme raporu (`cpu-hour`, `GB/sample`) ve alternatif analizi | Gereksiz yüksek derinlik veya optimize edilmemiş bellek kullanımı |
| **Etik / Sürdürülebilirlik** | Genomik mahremiyet (KVKK/GDPR), biyogüvenlik ve açık bilim ilkeleri sağlanıyor mu? | Anonimleştirme, erişim kontrolü ve yaşam döngüsü denetimi | Hassas hasta verisini herkese açık depolara sızdırmak |

### Biçimsel Karar Modelleri: Bağlanma Serbest Enerjisi ve Sınıflandırma Performansı

İlaç keşfi hattında sanal tarama skorları genellikle termodinamik ayrışma sabiti ($K_d$) ile **Gibbs serbest enerjisi** üzerinden ilişkilendirilir:

$$\Delta G = R T \ln K_d$$

Burada $R = 1.987 \times 10^{-3}\,\mathrm{kcal/(mol\cdot K)}$ evrensel gaz sabiti, $T$ mutlak sıcaklık (fizyolojik olarak $310\,\mathrm{K}$) ve $K_d$ molar ($\mathrm{M}$) birimindedir. $\Delta G$ değeri ne kadar negatifse ligandın hedef proteine bağlanma eğilimi teorik olarak o kadar güçlüdür. Ancak hesaplamalı bir docking skorunun yüksek çıkması gerçek yaşamda ilaç adayı olacağı anlamına gelmez; çözünürlük, membran geçirgenliği, off-target toksisite ve metabolik klirens birlikte değerlendirilmelidir.

Genomik ve biyobelirteç keşfi hattında ise dengesiz sınıflar (örneğin nadir patojenik varyantlar veya küçük hasta kohortları) sık görüldüğünden tek başına doğruluk (accuracy) yanıltıcıdır. Proje tasarımında **Duyarlılık (Recall)**, **Kesinlik (Precision)** ve **Matthews Korelasyon Katsayısı (MCC)** birlikte raporlanmalıdır:

$$\mathrm{MCC} = \frac{TP\cdot TN - FP\cdot FN}{\sqrt{(TP+FP)(TP+FN)(TN+FP)(TN+FN)}}$$

---

## 3. Uçtan Uca Tekrarlanabilir Proje Mimarisi

```mermaid
flowchart LR
    A["Kapsam & Veri Sözleşmesi"] --> B["Konteynerize QC & Ön İşleme"]
    B --> C["Çekirdek Analiz (Omik / Docking / PK)"]
    C --> D["Dış Validasyon & Duyarlılık Testi"]
    D --> E["Rapor, FAIR Arşiv & Savunma"]
    E -->|"Akran Geri Bildirimi & Sürümleme"| A
```

---

## 4. Uygulamalı Proje Geliştirme Aşamaları

1. **Kapsam ve Kısıt Belgesi (Hafta 1–2):** Biyolojik hipotez, hedef veri kaynağı (örneğin `TCGA`, `GEO`, `PDB`, `ChEMBL`), ölçülebilir başarı kriterleri (örneğin hedef $\mathrm{F1} \ge 0.85$ veya `RMSD < 2.0 Å`), etik onay durumu ve kapsam dışı maddeler yazılı olarak sabitlenir.
2. **Alternatif Tasarım İncelemesi (Hafta 3–5):** En az iki yöntemsel yaklaşım (örneğin toplu RNA-seq diferansiyel analizinde `DESeq2` vs `edgeR`, veya yapı tahmininde deneysel kristal vs `AlphaFold` modeli) avantaj/dezavantaj ve hesaplama maliyeti matrisiyle karşılaştırılarak gerekçeli seçim yapılır.
3. **Prototip, Otomasyon ve Doğrulama (Hafta 6–11):** Seçilen iş akışı `Nextflow` veya `Snakemake` ile modülerleştirilir; tüm yazılım sürümleri `Docker`/`Singularity` veya sabit `Conda` kilidiyle dondurulur. Alt-örnekleme, pozitif/negatif kontrol ve bağımsız test kohortu ile doğrulama çalıştırılır.
4. **Final Teslim ve Savunma (Hafta 12–14):** Teknik yöntem raporu, yeniden üretilebilir kod/yapılandırma deposu, veri sözlüğü, QC özeti ve klinik/biyolojik sınırları açıkça belirten yönetici özeti akran/jüri değerlendirmesine sunulur.

---

## 5. Vaka Analizi: Hedefli Kanser İlacı Adayı Önceliklendirme Projesi

**Senaryo:** Küçük bir araştırma ekibi, belirli bir kinaz hedefindeki direnç mutasyonuna ($T\to M$) karşı yeni küçük molekül inhibitörleri önceliklendirmek için 12 haftalık bir **Biyoinformatik** bitirme projesi yürütmektedir. Ekibin hedefi, $50\,000$ bileşik içeren açık bir kütüphaneden deneysel (ıslak laboratuvar) teste gönderilecek en umut verici $20$ adayı seçmektir.

**Adım 1 — Veri ve Kalite Filtreleme Kapısı:**
Öncelikle kütüphanedeki tüm bileşikler `RDKit` ile standartlaştırılır (tuz giderme, fizyolojik pH $7.4$'te protonasyon, kiralite kontrolü). Ağızdan emilim ve ilaç benzerliği için temel fizikokimyasal filtreler (molekül ağırlığı $\le 500\,\mathrm{Da}$, $\log P \le 5$, PAINS reaktif yapı elemesi) uygulanarak havuz $18\,000$ kaliteli adaya indirilir.

**Adım 2 — Bağlanma Enerjisi Hesabı ve Seçicilik Değerlendirmesi:**
Bilinen referans bir inhibitörün deneysel ayrışma sabiti $K_d = 10\,\mathrm{nM} = 10^{-8}\,\mathrm{M}$ olarak ölçülmüştür. Fizyolojik sıcaklıkta ($T = 310\,\mathrm{K}$) bu bağlanmanın karşılık geldiği serbest enerji:
$$\Delta G_{\mathrm{ref}} = (1.987 \times 10^{-3}) \times 310 \times \ln(10^{-8}) \approx 0.616 \times (-18.42) \approx -11.35\,\mathrm{kcal/mol}$$
Yeni bir aday bileşik $K_d = 100\,\mathrm{nM}$ değerine sahipse $\Delta G \approx -9.93\,\mathrm{kcal/mol}$ çıkar. İki enerji arasındaki fark yalnızca yaklaşık $1.42\,\mathrm{kcal/mol}$ olmasına karşın afinite **10 kat** değişir! Bu hesap, docking yazılımlarındaki $\pm 1.5$–$2.0\,\mathrm{kcal/mol}$ tipik hata payının tek başına aday sıralamada ne kadar dikkatli yorumlanması gerektiğini açıkça gösterir.

**Adım 3 — Hesaplamalı Maliyet ve Çok Aşamalı Huni (Funnel):**
- **Aşama 1:** $18\,000$ bileşik hızlı sert docking (`AutoDock Vina`) ile taranır; en iyi $\%10$ ($1\,800$ bileşik) seçilir (tahmini süre: $32$ çekirdekte $\sim 4$ saat).
- **Aşama 2:** Seçilen $1\,800$ aday, hem yabani tip (wild-type) hem de mutant hedefe karşı çapraz docking ile test edilerek seçicilik farkı ($\Delta\Delta G$) hesaplanır; ayrıca ADME/toksisite öngörücüleriyle ilk $100$ aday elenir.
- **Aşama 3:** En iyi $100$ kompleks için kısa moleküler dinamik (MD) kararlılık simülasyonu yapılarak ligandın bağlanma cebinde kalma süresi (RMSD kararlılığı) doğrulanır ve yapısal çeşitlilik kümelemesiyle ıslak laboratuvara gidecek nihai $20$ farklı iskelet (scaffold) seçilir.

**Adım 4 — Doğrulama ve Başarı Kriteri:**
Projenin hesaplamalı boru hattı, bilinen $30$ aktif inhibitör ve özellikçe eşleştirilmiş $300$ decoy (sahte aktif) molekül üzerinde sınanır. İlk $\%1$'lik dilimde aktiflerin yakalanma oranı (**Enrichment Factor**, $\mathrm{EF}_{1\%}$) ve `ROC-AUC` raporlanır; ayrıca tüm parametreler, PDB kimlikleri ve rastgele sayı tohumları depoda sabitlenir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

### Yanılgı 1: "Tek bir 'en iyi docking skoru' en iyi ilaç adayıdır"
Skorlama fonksiyonları entropi kaybını, çözücü etkisini ve protein esnekliğini kabaca yaklaştırır. Ayrıca büyük ve hidrofobik moleküller daha fazla yüzey teması kurarak yapay olarak yüksek skor alma eğilimindedir (**molecular weight bias**). Bu nedenle ligand etkinliği ($\mathrm{LE} = -\Delta G / N_{\mathrm{ağır\ atom}}$) ve kimyasal çeşitlilik birlikte incelenmelidir.

### Yanılgı 2: "Boru hattı benim bilgisayarımda çalıştığına göre proje tamamlanmıştır"
Bir biyoinformatik sonucun bilimsel değeri yeniden üretilebilirliğine bağlıdır. Sabitlenmemiş paket sürümleri, elle düzenlenmiş ara Excel dosyaları ve belgelendirilmemiş filtre eşikleri, altı ay sonra bile aynı sonucun alınmasını imkânsız kılar. Konteynerizasyon ve otomatik test verisi zorunlu mühendislik standardıdır.

### Yanılgı 3: "Derin öğrenme modelleri veri kalitesi ve parti etkisi sorununu kendiliğinden çözer"
Yüksek kapasiteli modeller biyolojik sinyali olduğu kadar laboratuvarlar arası teknik farkları da (örneğin vaka örneklerinin A cihazında, kontrollerin B cihazında dizilenmesi) kusursuzca öğrenir. Deney tasarımı dengelenmemişse en karmaşık model bile yalnızca cihaz kimliğini tahmin ederek yüksek ama tamamen geçersiz bir skor üretir.

---

## 7. Önerilen İleri Araç Yığını

- **Biyoinformatik ve İş Akışı:** `Biopython`, `Bioconductor (R)`, `BLAST`, `Scanpy`, `Nextflow`, `Snakemake`
- **Yapısal Biyoloji ve Kimya:** `PyMOL`, `ChimeraX`, `RDKit`, `AutoDock Vina`, `AlphaFold DB`, `GROMACS`/`OpenMM`
- **Yeniden Üretilebilirlik ve İstatistik:** `Docker`/`Singularity`, `Git`, `GraphPad`/`R`, `Zotero`, `Benchling`

---

## 8. Öz Değerlendirme Soruları

1. **Tıbbi olarak $K_d$ değerinde 10 katlık bir iyileşme ($310\,\mathrm{K}$'de) $\Delta G$ bağlanma enerjisinde yaklaşık kaç $\mathrm{kcal/mol}$ değişim yaratır?**  
   *İpucu:* $RT \ln(10) \approx 0.616 \times 2.303 \approx 1.42\,\mathrm{kcal/mol}$ sonucunu docking hata payıyla karşılaştırın.
2. **Nadir patojenik varyantların (%0.5 sıklık) sınıflandırıldığı bir projede doğruluk (accuracy) yerine neden MCC ve Precision-Recall eğrisi tercih edilir?**  
   *İpucu:* Her şeye "negatif" diyen işe yaramaz bir modelin bile %99.5 doğruluk alacağını gösterin.
3. **Çok aşamalı bir sanal tarama hunisinde neden tüm $50\,000$ bileşiğe doğrudan moleküler dinamik uygulanmaz?**  
   *İpucu:* Hesaplama maliyeti–doğruluk Pareto dengesi ve aşamalı filtreleme (tiered funnel) mantığını açıklayın.
4. **Bir RNA-seq projesinde tüm hasta numuneleri Pazartesi, tüm sağlıklı kontroller Salı günü hazırlanmışsa hangi epistemik sorun ortaya çıkar?**  
   *İpucu:* Biyolojik grup ile teknik parti etkisinin tamamen çakışması (confounding) nedeniyle nedensel ayrım yapılamaz.
5. **Bir `Nextflow` + `Docker` boru hattının klasik bash betiği yığınına göre ruhsatlandırma (GLP/GMP) açısından başlıca avantajı nedir?**  
   *İpucu:* Sürüm kilidi, denetim izi (audit trail), otomatik yeniden başlatma ve ortam bağımsızlığı.

---

## Kaynakça

- **G. Schneider (Ed.)** — *De novo Molecular Design* / **A. R. Leach** — *Molecular Modelling: Principles and Applications*: Hesaplamalı ilaç keşfi ve bağlanma enerjisi kuramı.
- **P. Di Tommaso et al.** — *Nextflow enables reproducible computational workflows* (Nature Biotechnology, 2017): Modern bildirimsel biyoinformatik iş akışı standardı.
- **S. Mangul et al.** — *Systematic benchmarking of omics computational tools* (Nature Communications, 2019): Adil kıyaslama ve tekrarlanabilirlik metodolojisi.
- **D. Chicco & G. Jurman** — *The advantages of the Matthews correlation coefficient (MCC) over F1 score and accuracy in binary classification evaluation* (BMC Genomics, 2020).
- **FDA / ICH Guidance** — *Computer Software Assurance & Principles for Good Machine Learning Practice*: Klinik ve düzenleyici biyoinformatik doğrulama ilkeleri.
