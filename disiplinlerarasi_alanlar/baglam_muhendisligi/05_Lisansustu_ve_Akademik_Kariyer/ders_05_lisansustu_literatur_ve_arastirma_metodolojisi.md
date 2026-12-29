[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🎓 Bağlam Mühendisliği (Context Engineering): Lisansüstü Literatür ve Araştırma Metodolojisi
### *Bağlam Mühendisliği (Context Engineering) · Kademe 05 Ders ve Uygulama Modülü*

> *“Geleceği tahmin etmenin en güvenilir yolu, onu ilk ilkelerden başlayarak inşa etmektir.” — **Alan Kay***

Bu modül, **Bağlam Mühendisliği (Context Engineering)** alanında yüksek lisans, doktora veya bağımsız ileri araştırma yürütmek isteyen araştırmacıların birincil hakemli literatürü sistematik biçimde taramasını, yöntem kusurlarını (veri sızıntısı, ölçüt şişirmesi, kontrol eksikliği) teşhis etmesini ve tekrarlanabilir, fonlanabilir araştırma önerileri geliştirmesini hedefler. Bu alandaki literatür haftalık ön baskılarla olağanüstü hızlı büyüdüğü için yalnızca son çıkan makale skorlarını izlemek yeterli değildir; sağlam bir araştırmacı, iddia edilen kazancın model ağırlıklarından mı, bağlam bütçesinden mi, yoksa kıyaslama (benchmark) artefaktlarından mı kaynaklandığını deneysel olarak ayırt edebilmelidir.

---

## 1. Tarihsel Evrim ve Amiral Hakemli Yayın Platformları

Bağlam mühendisliği literatürü tek bir konferansın sınırlarına sığmaz; bilgi erişimi (IR), doğal dil işleme (NLP), makine öğrenmesi sistemleri (MLSys) ve yapay zeka güvenliği topluluklarının kesişiminde gelişmektedir. Erken dönem çalışmalar (2020–2022) çoğunlukla istem şablonu ve az örnekli (few-shot) öğrenmenin duyarlılığını incelerken, güncel dalga (2023–2026) bağlamsal bellek sıkıştırma, çok ajanlı çalışma zamanı bağlam paylaşımı, KV-Cache optimizasyonu, uzun bağlam stres testleri ve güvenilirlik/güvenlik garantilerine odaklanmıştır. Bir lisansüstü öğrencisi, bu akışı izlerken hakemli ana yayınlarla henüz doğrulanmamış ön baskılar arasındaki epistemik ağırlık farkını gözetmelidir:

| Yayın / Konferans | Odak ve Bilimsel Konum | Bağlam Mühendisliği Açısından Tipik Katkılar |
| :--- | :--- | :--- |
| **NeurIPS / ICML / ICLR** | Makine öğrenmesi ve temel modeller zirvesi | Uzun bağlam dikkat algoritmaları, bellek kuramı, ölçekleme yasaları |
| **ACL / EMNLP / NAACL** | Hesaplamalı dilbilim ve NLP | RAG değerlendirmesi, bağlamsal sadakat, çok turlu diyalog ve sıkıştırma |
| **SIGIR / CIKM / WSDM** | Bilgi erişimi ve arama sistemleri | Hibrit indeksleme, reranking, parçalama ve ölçeklenebilir erişim |
| **MLSys / OSDI / SOSP** | Sistem ve çıkarım altyapısı | Prefix caching, KV-Cache kuantizasyonu, çok kiracılı bellek yönetimi |
| **IEEE S&P / USENIX Security** | Güvenlik ve gizlilik | Dolaylı prompt enjeksiyonu, bağlam zehirlenmesi, veri sızdırma savunmaları |
| **arXiv (`cs.CL`, `cs.LG`, `cs.IR`)** | En güncel ön baskı akışı | Hakemlik öncesi erken sinyaller; mutlaka bağımsız çoğaltma gerektirir |

---

## 2. Sistematik Literatür Taraması ve İleri Araştırma Yöntemleri

Klasik tıp ve sosyal bilimlerdeki PRISMA protokolünün hesaplamalı araştırmalara uyarlanmış bir versiyonu, bağlam mühendisliği literatüründe seçici okuma (cherry-picking) yanlılığını önler. Araştırma sorusu netleştirildikten sonra veri tabanları (`Semantic Scholar`, `ACL Anthology`, `arXiv`) üzerinden açık sorgu dizgileri tanımlanır; dâhil etme ve hariç tutma ölçütleri (örneğin yalnızca kapalı API skoru raporlayan veya jeton bütçesini eşitlemeyen çalışmaların işaretlenmesi) önceden yazılır. Deneysel doğrulama safhasında ise şu üç ileri metodolojik araç birlikte uygulanmalıdır:

- **Sistematik Ablasyon Deneyleri (Faktöriyel Tasarım):** Bir RAG veya ajan hattı genellikle beş-altı hareketli bileşenden (parçalama boyutu, gömme modeli, yeniden sıralayıcı, sıkıştırıcı, konumsal yerleşim, sistem istemi) oluşur. İki bileşeni aynı anda değiştirip iyileşmeyi tek bir yeniliğe atfetmek klasik metodolojik hatadır. Her bileşen tek tek kapatılarak veya sabit bir baz çizgisi (baseline) ile değiştirilerek marjinal katkı ölçülmelidir.
- **Kırmızı Takım (Red-Teaming) ve Dağıtım Dışı Stres Testleri:** Ortalama doğruluk skorları, bağlam mühendisliğinde güvenlik ve kırılganlık sorunlarını gizler. Çelişkili belgeler, tarih dışı (eski) sürümler, yüksek benzerlikli çeldiriciler ve gizli komut içeren dolaylı enjeksiyon verileriyle başarısızlık modları sistematik olarak keşfedilmelidir.
- **Çoğaltma Çalışması (Replication) ve İstatistiksel Güç:** Öne çıkan makalelerin iddialarını sabit tohumlar (seeds), açık modeller ve eşdeğer jeton/hesaplama bütçeleriyle bağımsız olarak yeniden çalıştırmak gerekir. İki yöntem arasındaki $\%1$–$2$'lik puan farkını anlamlı kabul etmeden önce eşleştirilmiş bootstrap testi veya McNemar testi uygulanmalı, güven aralıkları raporlanmalıdır.

### Biçimsel İstatistiksel ve Maliyet Karşılaştırma Çerçevesi

Bağlam mühendisliğinde adil bir deneysel kıyaslama **bütçe-eşitlemeli** olmalıdır. İki yaklaşım ($A$ ve $B$) karşılaştırılırken, soru başına harcanan toplam girdi+çıktı jetonu ($T_i$) ve doğruluk göstergesi ($y_i \in \{0,1\}$) birlikte değerlendirilir. Eşleştirilmiş fark dağılımı $\Delta_i = y_i^{(A)} - y_i^{(B)}$ için ortalama kazanç ve standart hata şu şekilde verilir:

$$\bar{\Delta} = \frac{1}{N}\sum_{i=1}^{N}\Delta_i, \qquad \mathrm{SE}(\bar{\Delta}) = \sqrt{\frac{\sum_{i=1}^{N}(\Delta_i - \bar{\Delta})^2}{N(N-1)}}$$

Eğer $\%95$ güven aralığı $\bar{\Delta} \pm 1.96 \cdot \mathrm{SE}(\bar{\Delta})$ sıfırı içeriyorsa, deneysel sonuç istatistiksel olarak ayırt edilemez kabul edilir. Ayrıca maliyet-etkinlik sınırı (Pareto cephesi) için **jeton başına doğruluk kazancı** ve gecikme dağılımı ($p_{50}, p_{95}, p_{99}$ TTFT) mutlaka raporlanmalıdır. Bir başka kritik ölçüt ise **veri sızıntısı (contamination) kontrolüdür**: halka açık sınav soruları modelin ön eğitim verisinde yer alıyorsa, bağlam stratejisinin başarısı olduğundan yüksek görünür; bu nedenle zaman damgası yeni veya sentetik olarak değiştirilmiş test kümeleri tercih edilmelidir.

```mermaid
flowchart TD
    A["Araştırma Sorusu & Hipotez"] --> B["Sistematik Tarama (PRISMA-CS)"]
    B --> C["Veri Kirliliği & Baz Çizgisi Denetimi"]
    C --> D["Bütçe-Eşit Ablasyon Deneyleri"]
    D --> E["Kırmızı Takım & Stres Testleri"]
    E --> F["İstatistiksel Güç & Tekrarlanabilir Yayın"]
    F -->|"Açık Kod / Benchmark Katkısı"| A
```

---

## 3. Açık Problemler ve Doktora Araştırma Gündemi

Bu alandaki yüksek etkili doktora tezleri genellikle mevcut "kıyaslama skorunu yarım puan artırma" çabasının ötesine geçip yapısal darboğazlara odaklanmaktadır:

1. **Düşük Bellek ve Enerjiyle Yüksek Sadakatli Bağlam Sıkıştırma:** Soft-token (gizli vektör) veya doğal dil özetleme tabanlı sıkıştırmada, nadir sayısal/hukuki ayrıntıların (örneğin tarih, istisna, birim) kaybolmadan korunmasını garanti eden yöntemler hâlâ açıktır.
2. **Çok Ajanlı Sistemlerde Bağlam Kayması ve Hata Birikimi:** Bir ajanın kendi ürettiği yarı doğru ara çıktıyı diğer ajanlara bağlam olarak aktarması, uzun ufuklu görevlerde üstel hata büyümesine yol açar; doğrulanabilir durum belleği ve nedensel izleme (provenance tracking) önemli bir araştırma hattıdır.
3. **Biçimsel Güvenlik Sınırları ve Veri/Komut Ayrımı:** Transformer düzeyinde güvenilir sistem talimatlarıyla güvenilmeyen erişilmiş verileri mimari olarak ayıran (instruction hierarchy veya kriptografik/yapısal yalıtımlı) mekanizmaların genelleme başarımı henüz çözülmemiştir.
4. **Çelişki Çözümleme ve Zamansal Epistemoloji:** Birbirini güncelleyen yüzlerce belge arasından hangi bilginin güncel, hangisinin yürürlükten kalkmış olduğunu belirleyen dinamik bilgi grafiği + bağlam sentez modelleri kritik bir ihtiyaçtır.

---

## 4. Vaka Analizi: Lisansüstü Tez Önerisi ve İstatistiksel Örneklem Planı

**Senaryo:** Bir yüksek lisans öğrencisi, *"Hibrit RAG + Yeniden Sıralama ve Bağlamsal Sıkıştırma (Yöntem B), aynı $16\mathrm{k}$ jeton tavanındaki Doğrudan Uzun Bağlam (Yöntem A) yaklaşımına kıyasla hukuksal çelişki sorularında daha yüksek doğruluk ve daha düşük $p_{95}$ gecikme sağlar"* hipotezini test etmek üzere bir tez önerisi hazırlamaktadır.

**Adım 1 — Örneklem Büyüklüğü (İstatistiksel Güç) Hesabı:**
Öğrenci, pratikte anlamlı en küçük doğruluk farkını $\delta = 0.05$ ($\%5$ puan) olarak belirler. Pilot $50$ soruluk denemede iki yöntemin uyuşmazlık oranı yaklaşık $p_{\mathrm{disc}} = 0.25$ (yani soruların dörtte birinde biri doğru, diğeri yanlış yapıyor) gözlenmiştir. İki kuyruklu $\alpha = 0.05$ ($z_{\alpha/2} = 1.96$) ve $\%80$ güç ($z_\beta = 0.84$) için eşleştirilmiş deneyde gerekli yaklaşık soru sayısı:
$$N \approx \frac{(z_{\alpha/2} + z_\beta)^2 \cdot p_{\mathrm{disc}}}{\delta^2} = \frac{(1.96 + 0.84)^2 \times 0.25}{0.05^2} = \frac{7.84 \times 0.25}{0.0025} = 784$$
Bu hesap, yalnızca $100$ soruluk küçük bir değerlendirme kümesinin $\%5$'lik gerçek bir farkı güvenle yakalayamayacağını matematiksel olarak kanıtlar. Öğrenci en az $N = 800$ soruluk (bunun en az $200$'ü sentetik/güncel sızıntısız) bir test seti planlamalıdır.

**Adım 2 — Faktöriyel İş Paketleri (WP) ve Hesaplama Bütçesi:**
- **WP1 (Ay 1–2):** $800$ soruluk hukuksal değerlendirme setinin (zamansal güncellik + çelişkili madde alt kümeleri) oluşturulması ve uzman uyuşmasının (Cohen's $\kappa \ge 0.80$) doğrulanması.
- **WP2 (Ay 3–4):** Bütçe-eşit baz çizgilerinin (A: Doğrudan Uzun Bağlam, B1: Salt BM25, B2: Hibrit, B3: Hibrit+Rerank, B4: Hibrit+Rerank+Sıkıştırma) aynı açık model ağırlıkları üzerinde çalıştırılması. $800$ soru $\times 5$ koşul $\times 3$ istem varyantı $= 12\,000$ çıkarım çağrısı; ortalama $10\mathrm{k}$ jeton ile yaklaşık $120\,\mathrm{M}$ girdi jetonu maliyeti önceden bütçelenir.
- **WP3 (Ay 5):** $150$ dolaylı istem enjeksiyonu ve çeldirici belge enjeksiyonu içeren kırmızı takım stres testi.
- **WP4 (Ay 6):** İstatistiksel analiz, açık kaynak tekrarlanabilirlik deposu (`Docker` + sabit seed + `eval` betikleri) ve hakemli konferans gönderimi.

**Adım 3 — Risk-B Planı:** Eğer önerilen sıkıştırma modülü hukuksal istisna ifadelerinde doğruluğu düşürürse, bu negatif bulgu gizlenmeyecek; hangi sözdizimsel kalıplarda (örneğin "aksi belirtilmedikçe", sayısal tarih aralıkları) sıkıştırmanın kırıldığına dair analitik bir **hata taksonomisi** yayınlanacaktır.

---

## 5. Sık Yapılan Araştırma Yanılgıları ve Eleştirel Analiz

### Yanılgı 1: "LLM-as-a-Judge puanı tek başına yeterli ve tarafsızdır"
Otomatik hakem olarak başka bir dil modelini kullanmak ölçeklenebilirlik sağlar; ancak bu yöntem konum önyargısı (ilk yanıtı tercih etme), uzunluk önyargısı (daha uzun açıklamayı daha doğru sanma) ve kendi ailesinden çıkan yanıtları kayırma eğilimi taşır. Hakemli yayında LLM hakem skorları mutlaka rastgele örneklenmiş insan değerlendirmesiyle (örneğin $N=150$ çiftte Cohen's $\kappa$ veya Spearman korelasyonu) kalibre edilmeli ve yanıt sırası yer değiştirilerek test edilmelidir.

### Yanılgı 2: "Sadece ortalama doğruluk bildirmek sistemi anlamak için yeterlidir"
İki bağlam stratejisi aynı $\%78$ ortalamayı üretse de biri çok uzun bağlamda $p_{95}$ gecikmeyi üçe katlıyor, diğeri ise yalnızca güncel olmayan belgelerde $\%15$'e çöküyor olabilir. Agregasyon hatalarını önlemek için sonuçlar zorluk sınıfına, belge uzunluğuna ve zamansal çatışma durumuna göre alt kırılımlarla sunulmalıdır.

### Yanılgı 3: "Eşit olmayan jeton bütçesinde yapılan kıyaslama adildir"
Yeni bir bağlam mimarisini $12\mathrm{k}$ jeton ve üç ek model çağrısıyla çalıştırıp klasik RAG baz çizgisini $2\mathrm{k}$ jeton ve tek çağrıyla kıyaslamak bilimsel olarak geçersizdir. Kıyaslama ya sabit jeton/hesaplama bütçesi altında doğruluk karşılaştırması ya da sabit doğruluk altında maliyet/gecikme karşılaştırması biçiminde Pareto eğrisi olarak yapılmalıdır.

---

## 6. Hakemli Makale Değerlendirme ve Lisansüstü Yol Haritası

Bir lisansüstü adayı, her okuduğu makaleyi aşağıdaki dört eksende sorgulayarak yapılandırılmış bir özet kartı oluşturmalıdır:

1. **Özgünlük ve Katkı:** Önerilen çalışma mevcut bilgi sınırını tam olarak hangi eksende genişletiyor?
2. **Yöntemsel Geçerlilik:** Kontrol grupları, örneklem büyüklüğü, veri sızıntısı önlemleri ve istatistiksel testler yeterli mi?
3. **Tekrarlanabilirlik:** Ek veri, kod, hiperparametre ve istem şablonları bağımsız bir ekipçe yeniden yürütülebilir mi?
4. **Proje / Hibe Planı:** İş paketleri (WP), kilometre taşları, Risk-B planı ve hesaplama/etik onay takvimi gerçekçi mi?

- [ ] **Araştırma Portfolyosu:** Öne çıkan en az 2 derin rapor, açık kod/benchmark deposu veya çalıştay makalesi taslağı.
- [ ] **Referans ve Niyet Mektubu (SoP):** Belirli bir laboratuvar/danışman araştırma hattıyla eşleşen somut ve ölçülebilir problem tanımı.
- [ ] **Dil ve Standart Sınavlar:** Hedef program için güncel yabancı dil ve akademik yeterlilik belgeleri.
- [ ] **Haftalık Literatür Rutini:** Her hafta en az 1 güncel makalenin yapılandırılmış özet kartının (`Zotero`/`Obsidian`) ve bir mini ablasyon notunun oluşturulması.

---

## 7. Öz Değerlendirme Soruları

1. **Eşleştirilmiş bir bağlam mühendisliği deneyinde iki yöntem arasındaki %3'lük puan farkını raporlamadan önce neden uyuşmazlık oranı ($p_{\mathrm{disc}}$) ve güven aralığı hesaplanmalıdır?**  
   *İpucu:* Küçük örneklemde rastgele gürültü, gerçekte eşit olan iki sistem arasında yanıltıcı farklar üretebilir.
2. **Veri sızıntısı (benchmark contamination), özellikle bağlam içi öğrenme ve RAG makalelerinin dış geçerliliğini nasıl bozar?**  
   *İpucu:* Model yanıtı bağlamdan değil parametrik hafızadan hatırladığında bağlam stratejisinin gerçek katkısı maskelenir.
3. **Faktöriyel ablasyon ile "hepsini birden değiştirme" yaklaşımı arasındaki epistemik fark nedir?**  
   *İpucu:* Değişkenleri izole etmeden hangi bileşenin gerçek nedensel kazanç yarattığı belirlenemez.
4. **LLM-as-a-Judge değerlendirme protokolünde uzunluk ve konum önyargısı nasıl azaltılır?**  
   *İpucu:* Sıra değiştirme (position swapping), rubrik tabanlı ikili puanlama ve insan etiketli alt küme kalibrasyonu kullanın.
5. **Negatif deneysel sonuçlar (örneğin bir sıkıştırma yönteminin belirli hukuki kalıplarda başarısız olması) neden bilimsel açıdan değerlidir?**  
   *İpucu:* Literatürdeki yayın yanlılığını azaltır ve yöntemin gerçek geçerlilik sınırlarını haritalar.

---

## Kaynakça

- **N. F. Liu et al.** — *Lost in the Middle: How Language Models Use Long Contexts* (TACL 2024): Uzun bağlam deney tasarımında referans çalışma.
- **S. Es et al.** — *RAGAS: Automated Evaluation of Retrieval Augmented Generation* (EACL 2024 Demo / arXiv): Referanssız ve bileşen ayrıştırıcı RAG değerlendirme ölçütleri.
- **L. Zheng et al.** — *Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena* (NeurIPS 2023): Otomatik yargıç önyargıları ve insan uyumu analizi.
- **K. Greshake et al.** — *Not What You've Signed Up For: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection* (AISec 2023): Bağlam güvenliği ve kırmızı takım temeli.
- **J. Dodge et al.** — *Show Your Work: Improved Reporting of Experimental Results* (EMNLP 2019): Doğal dil işleme araştırmalarında hesaplama bütçesi ve tekrarlanabilirlik raporlaması.
