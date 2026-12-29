[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Biyoinformatik: Temel Aksiyomlar ve Kuramsal Giriş
### *Biyoinformatik · Kademe 01 Ders ve Uygulama Modülü*

> *“Yaşam, moleküler bilginin termodinamik ve evrimsel zaman içinde ustaca orkestrasyonudur.” — **Francis Crick***

Bu modül, **Biyoinformatik** disiplinini ayakta tutan moleküler bilgi aksiyomlarını, dizi hizalama algoritmalarını, olasılıksal skorlama yasalarını ve biyokimyasal-hesaplamalı bütünlük ilkelerini tanıtır. Modern biyoloji, mikroskop altında gözlenen tekil hücrelerden petabaytlarca genom, transkriptom ve protein yapısı verisine dönüşmüştür. Biyoinformatik bu dev veri okyanusundan evrimsel anlam, hastalık mekanizması ve terapötik hedef çıkaran nicel dildir. Kademe 02–04 arasındaki tüm genomik boru hattı, yapısal modelleme ve sistem biyolojisi dersleri bu aksiyomatik zemin üzerine inşa edilir.

---

## 1. Tarihsel Bağlam ve Epistemolojik Çerçeve

Biyoinformatiğin kurucu fikri, 1960'larda Margaret Dayhoff'un protein dizilerini bir araya getirerek ilk dijital biyolojik veri tabanını (*Atlas of Protein Sequence and Structure*) ve evrimsel yerine koyma matrisini (PAM) oluşturmasıyla doğdu. 1970'lerde Saul Needleman ve Christian Wunsch dinamik programlama ile küresel dizi hizalamayı biçimselleştirdi; 1981'de Temple Smith ve Michael Waterman bunu yerel hizalamaya genelledi. 1990'da Stephen Altschul ve arkadaşlarının geliştirdiği BLAST sezgisel arama algoritması ile 1990–2003 arasında yürütülen **İnsan Genom Projesi**, disiplinin ölçeğini kökten değiştirdi. Günümüzde yüksek verimli yeni nesil dizileme (NGS), tek hücreli RNA dizileme (scRNA-seq) ve AlphaFold gibi derin öğrenme tabanlı protein katlanma modelleri sayesinde biyoloji tam anlamıyla bir bilgi bilimi haline gelmiştir.

Epistemolojik açıdan biyoinformatik, moleküler biyoloji, bilgisayar bilimi ve istatistiğin kesişiminde üç çekirdek ilkeye yaslanır:

- **Merkezi Doğma ve Çoklu-Omik Bütünlük:** Genomik diziyi tek başına mutlak bir kader olarak görmek yerine transkriptom (gen ifadesi), proteom (işlevsel proteinler) ve metabolom (kimyasal akış) katmanları arasındaki nedensel etkileşimi ve geri bildirimleri birlikte çözümlemek.
- **İstatistiksel Anlamlılık ve Evrimsel Sinyal:** Büyük veri tabanlarında rastgele dizi benzerlikleri kaçınılmaz olarak ortaya çıkar; bu nedenle her hizalamayı, varyant çağrısını ve diferansiyel ifade bulgusunu null modeller, çoklu test düzeltmesi (FDR) ve biyokimyasal bağlamla (örneğin enzim kinetiği) doğrulamak.
- **Biyoetik, Veri Gizliliği ve Tekrarlanabilirlik:** İnsan genomik verileri kişinin kimliğine kalıcı olarak bağlıdır; bu nedenle veri bütünlüğü, FAIR ilkeleri (Findable, Accessible, Interoperable, Reusable), konteynerize iş akışları ve etik yönetişimi en baştan tasarımın parçası kılmak.

<!-- uaos:gorsel -->
![DNA dizileme](../../../assets/lessons/dna_sequencing.webp)

> **🔎 Kavram Odağı · DNA dizileme** — DNA dizilemesi, bir DNA molekülündeki nükleotit bazlarının (adenin, guanin, sitozin ve timin) sırasının belirlenmesidir. DNA dizilerinin bilinmesi temel biyoloji, biyoteknoloji, adli bilim, viroloji ve tıbbi tanı koyma gibi pek çok sahada vazgeçilmez hâle gelmiştir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/DNA_dizileme)
>
> *Görsel: Original: Darekk2, SVG: Palosirkka · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Hybridogenesis_in_water_frogs_gametes.svg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### Dizileme Kalite Skoru (Phred)

Yeni nesil dizileme cihazları her bir baz okumasının yanında o bazın yanlış okunma olasılığını ($p_{\mathrm{err}}$) logaritmik **Phred kalite skoru** ($Q$) olarak raporlar:

$$Q = -10 \log_{10}(p_{\mathrm{err}}) \iff p_{\mathrm{err}} = 10^{-Q/10}$$

$Q = 20$ skoru $\%99$ doğruluğa ($p_{\mathrm{err}} = 0.01$), $Q = 30$ skoru ise $\%99.9$ doğruluğa ($p_{\mathrm{err}} = 0.001$) karşılık gelir. Milyarlarca bazın okunduğu bir insan genomunda $Q = 20$ bile on milyonlarca olası okuma hatası anlamına geleceği için varyant çağrısından önce kalite filtreleme vazgeçilmezdir.

### Dinamik Programlama ile Dizi Hizalama ve BLAST İstatistiği

İki biyolojik dizi arasındaki evrimsel homolojiyi (ortak atadan gelme) ölçmenin kesin matematiksel yolu dinamik programlamadır. $x$ ve $y$ dizilerinin ilk $i$ ve $j$ konumları için **Needleman–Wunsch** küresel hizalama özyineleme bağıntısı şöyledir:

$$F(i, j) = \max\!\begin{cases} F(i-1, j-1) + s(x_i, y_j) & \text{(eşleşme / yanlış eşleşme)} \\ F(i-1, j) + g & \text{(boşluk / gap)} \\ F(i, j-1) + g & \text{(boşluk / gap)} \end{cases}$$

Burada $s(x_i, y_j)$ yerine koyma matrisi skorunu (DNA için basit eşleşme/uyumsuzluk, proteinler için `BLOSUM62` veya `PAM`), $g < 0$ ise boşluk cezasını belirtir. Zaman karmaşıklığı $O(mn)$ olduğundan milyonlarca diziyi içeren veri tabanlarında BLAST gibi tohum-ve-genişlet (seed-and-extend) sezgisel algoritmaları kullanılır. Bir hizalamanın rastgele şansla elde edilme beklentisi **Karlin–Altschul E-değeri** ile ölçülür:

$$E = K \cdot m \cdot n \cdot e^{-\lambda S}$$

Burada $m$ sorgu uzunluğu, $n$ veri tabanı toplam uzunluğu, $S$ ham hizalama skoru, $K$ ve $\lambda$ ise puanlama matrisine bağlı istatistiksel parametrelerdir. $E \ll 10^{-5}$ genellikle güçlü evrimsel benzerlik kanıtı olarak kabul edilir.

### Bilgi İçeriği ve Biyokimyasal Kinetik Bağlantısı

Bir DNA bağlanma bölgesinde (motif) dört olası baz bulunduğundan maksimum belirsizlik $\log_2 4 = 2\,\mathrm{bit}$'tir. $i$. sütundaki Shannon entropisi $H_i = -\sum_{b \in \{A,C,G,T\}} p_{i,b} \log_2 p_{i,b}$ olduğunda, o konumun **evrimsel korunmuşluk (bilgi içeriği)** $R_i = 2 - H_i$ olarak ölçülür. Hesaplamalı analiz çıktılarının işlevsel biyolojiye tercüme edilmesi ise enzimatik hız yasası olan **Michaelis–Menten kinetiği** gibi klasik biyofiziksel modellerle tamamlanır:

$$v = \frac{V_{\max}[S]}{K_m + [S]}$$

Bu denklem, örneğin bir nokta mutasyonun enzim bağlanma afinitesini ($K_m$) veya katalitik hızını ($V_{\max}$) değiştirdiğinde hücresel metabolik akışın nasıl etkileneceğini nicel olarak modellemeye imkân verir.

### Temel Biyoinformatik Yöntemleri Karşılaştırması

| Yöntem / Model | Problem Sınıfı | Zaman Karmaşıklığı | Garanti / Doğruluk | Tipik Kullanım Alanı |
| :--- | :--- | :--- | :--- | :--- |
| **Needleman–Wunsch** | Küresel ikili hizalama | $O(mn)$ | Kesin (global optimum) | Kısa ve tam boy benzer diziler |
| **Smith–Waterman** | Yerel ikili hizalama | $O(mn)$ | Kesin (lokal optimum) | Korunmuş domain/motif tespiti |
| **BLAST / DIAMOND** | Büyük veri tabanı araması | Alt-doğrusal (sezgisel) | Yaklaşık (E-değeri kontrollü) | Gen fonksiyon tahmini, metagenomik |
| **BWA-MEM / Minimap2** | Kısa/uzun okuma eşleştirme | $O(n)$ (BWT / FM-index) | Yüksek hassasiyet | NGS genom ve varyant boru hatları |
| **PWM / HMM (HMMER)** | Profil ve motif tarama | $O(m \cdot L_{\mathrm{model}})$ | Olasılıksal profil | Protein ailesi ve transkripsiyon faktörü arama |

---

## 3. Kavramsal Biyoinformatik Boru Hattı Akışı

```mermaid
flowchart LR
    A["Ham Dizileme (FASTQ) & QC"] --> B["Referans Hizalama (BAM/CRAM)"]
    B --> C["Varyant / İfade Analizi (VCF / Matris)"]
    C --> D["İstatistiksel Doğrulama & FDR"]
    D --> E["Yapısal / Yolak & Kinetik Yorum"]
    E -->|"Klinik & Biyolojik Doğrulama"| A
```

---

## 4. Adım Adım Çözümlü Örnek: Needleman–Wunsch Hizalaması ve Phred/E-Değeri Değerlendirmesi

**Problem:** İki kısa DNA dizisi $x = \text{GCA}$ (uzunluk $3$) ve $y = \text{GTA}$ (uzunluk $3$) için eşleşme skoru $+1$, uyumsuzluk skoru $-1$ ve doğrusal boşluk cezası $g = -2$ kullanılarak Needleman–Wunsch matrisi doldurulacak ve en iyi küresel hizalama bulunacaktır. Ardından okuma kalite skoru $Q = 30$ olan bir bazın yanlış olma olasılığı hesaplanacaktır.

**Adım 1 — Başlangıç Koşulları (Satır 0 ve Sütun 0):**
Boş diziye hizalama yalnızca boşluk eklemekle mümkün olduğundan:
$F(0,0) = 0$, $F(i,0) = -2i$ ve $F(0,j) = -2j$ değerleri atanır.

**Adım 2 — Özyinelemeli Matris Doldurma:**
| | $\varepsilon$ | `G` | `T` | `A` |
| :--- | :---: | :---: | :---: | :---: |
| $\varepsilon$ | $0$ | $-2$ | $-4$ | $-6$ |
| `G` | $-2$ | $1$ | $-1$ | $-3$ |
| `C` | $-4$ | $-1$ | $0$ | $-2$ |
| `A` | $-6$ | $-3$ | $-2$ | $1$ |

Örnek hücre hesapları:
- $F(1,1)$ (`G` vs `G`): $\max(0+1,\ -2-2,\ -2-2) = 1$ (çaprazdan gelir).
- $F(2,2)$ (`C` vs `T`): $\max(F(1,1)-1,\ F(1,2)-2,\ F(2,1)-2) = \max(1-1,\ -1-2,\ -1-2) = 0$ (çaprazdan gelir).
- $F(3,3)$ (`A` vs `A`): $\max(F(2,2)+1,\ F(2,3)-2,\ F(3,2)-2) = \max(0+1,\ -2-2,\ -2-2) = 1$ (çaprazdan gelir).

**Adım 3 — Geri İzleme (Traceback) ve En İyi Hizalama:**
Sağ alt hücreden ($F(3,3) = 1$) sol üst hücreye çapraz yol izlendiğinde en yüksek skorlu küresel hizalama elde edilir:
```text
x: G C A
   | . |
y: G T A   (Toplam skor = +1 - 1 + 1 = +1)
```
Eğer ortadaki uyumsuzluğu iki boşlukla (`G C - A` vs `G - T A`) açsaydık skor $+1 - 2 - 2 + 1 = -2$ olurdu; bu nedenle tek bir nükleotit yer değişimi (substitüsyon) evrimsel ve matematiksel olarak daha olasıdır.

**Adım 4 — Phred Kalite Skoru ve Hata Olasılığı:**
Orta konumdaki `C → T` farkının bir cihaz hatası mı yoksa gerçek bir varyant mı olduğunu anlamak için Phred skoruna bakılır: $Q = 30 \implies p_{\mathrm{err}} = 10^{-30/10} = 10^{-3} = \%0.1$. Tek bir okumada binde bir hata olasılığı düşük görünse de bir genomda milyarlarca baz okunduğu için klinik kararlarda bu pozisyonun en az 20–30 bağımsız okumada (read depth) aynı yönde desteklenmesi aranır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

### Yanılgı 1: "Yüksek dizi özdeşliği (%) her zaman aynı biyolojik işlevi gösterir"
Kısa dizilerde (örneğin 15 amino asitlik bir parçada) $\%60$ özdeşlik tamamen şans eseri oluşabilir; öte yandan uzun proteinlerde $\%25$–$30$ civarındaki **"alacakaranlık bölgesi" (twilight zone)** özdeşliği bazen neredeyse özdeş üç boyutlu katlanmaya ve aynı enzimatik göreve işaret edebilir. Bu yüzden ham yüzde özdeşlik yerine hizalama uzunluğu ve veri tabanı boyutunu hesaba katan **E-değeri** veya profil modelleri (HMM) kullanılmalıdır.

### Yanılgı 2: "Ham E-değeri iki farklı veri tabanı boyutunda doğrudan karşılaştırılabilir"
$E = Kmn e^{-\lambda S}$ denkleminden görüleceği üzere veri tabanı ($n$) 10 kat büyüdüğünde aynı skorlu bir eşleşmenin E-değeri de 10 kat büyür (daha az anlamlı görünür). Bu nedenle zaman içinde büyüyen veri tabanları arasında adil kıyaslama için normalleştirilmiş bit skoru ($S'$) raporlanmalıdır.

### Yanılgı 3: "Korelasyon gösteren genler birbirini doğrudan düzenler"
RNA-seq verilerinde birlikte artıp azalan iki gen çoğu zaman birbirine doğrudan bağlı değildir; ortak bir transkripsiyon faktörü, hücre döngüsü fazı veya deneysel parti etkisi (**batch effect**) nedeniyle birlikte hareket ederler. İstatistiksel eş-ifade ağı (co-expression) tek başına nedensellik kanıtlamaz; ChIP-seq, pertürbasyon (CRISPR) veya kinetik doğrulama gerektirir.

### Yanılgı 4: "p < 0.05 eşiği 20.000 gen test edildiğinde geçerlidir"
İnsan genomundaki $20\,000$ geni tek seferde test edip ham $p < 0.05$ eşiğini kullanırsanız, gerçekte hiçbir fark olmasa bile yalnızca şans eseri yaklaşık $1\,000$ yanlış pozitif gen bulursunuz. Bu nedenle genom ölçekli çalışmalarda Benjamini–Hochberg gibi **Yanlış Keşif Oranı (FDR / $q$-değeri)** veya Bonferroni düzeltmesi zorunludur.

---

## 6. Kademe 01 Uygulama ve Kendini Sınama Görevleri

1. **Kavram Haritası:** *Biyoinformatik* için merkezi doğma, Phred skoru, FASTQ/BAM/VCF, Needleman–Wunsch, BLAST, E-değeri, BLOSUM, Shannon entropisi, motif bilgisi, FDR, parti etkisi ve Michaelis–Menten kinetiği kavramlarını neden-sonuç oklarıyla görselleştirin.
2. **İlk İlkeler Çözümlemesi:** Doğrusal boşluk cezası ($g$) ile afin boşluk cezasının (açma + uzatma) biyolojik anlamını karşılaştırın; neden evrimde tek bir 3 bazlık delesyon, ayrı üç 1 bazlık delesyondan daha olasıdır?
3. **Başlangıç Problemi:** Bir DNA motifinin belirli bir sütununda baz frekansları $p_A = 0.85, p_C = 0.05, p_G = 0.05, p_T = 0.05$ olarak gözlenmiştir. Shannon entropisini ($H_i$) ve bilgi içeriğini ($R_i = 2 - H_i$) bit cinsinden hesaplayın.
4. **Literatür Özeti:** Altschul et al. (1990) BLAST makalesinin yöntem ve istatistik bölümünü inceleyerek 300 kelimelik eleştirel bir özet çıkarın.

---

## 7. Öz Değerlendirme Soruları

1. **Phred kalite skoru $Q = 10$ ile $Q = 40$ arasındaki hata olasılığı oranı kaç kattır?**  
   *İpucu:* $p_{\mathrm{err}} = 10^{-Q/10}$ bağıntısından $10^{-1}$ ile $10^{-4}$ arasındaki farkı ($1000$ kat) hesaplayın.
2. **Tamamen korunmuş (tek bir bazın %100 olasılıkla görüldüğü) bir DNA motif pozisyonunda $H_i$ ve $R_i$ değerleri kaçtır?**  
   *İpucu:* Belirsizlik sıfır ($H_i = 0$) olduğunda bilgi içeriği maksimum ($R_i = 2\,\mathrm{bit}$) olur.
3. **Needleman–Wunsch (küresel) ve Smith–Waterman (yerel) algoritmaları arasındaki temel matris kuralı farkı nedir?**  
   *İpucu:* Smith–Waterman özyinelemesinde alt sınır olarak $0$ eklenir ve negatif skorlara izin verilmez.
4. **20.000 genin ifade farkı analizinde ham p-değeri yerine neden FDR (q-değeri) raporlanır?**  
   *İpucu:* Çoklu hipotez testi probleminde beklenen yanlış pozitif keşif oranını kontrol altına almak için.
5. **Bir enzimde oluşan missense mutasyonu $K_m$ değerini 5 kat artırıp $V_{\max}$'ı sabit bırakırsa, düşük substrat derişiminde ($[S] \ll K_m$) tepkime hızı yaklaşık nasıl değişir?**  
   *İpucu:* Michaelis–Menten denkleminde $[S] \ll K_m$ iken $v \approx (V_{\max}/K_m)[S]$ doğrusal bölgesine inilir.

---

## Kaynakça

- **R. Durbin, S. R. Eddy, A. Krogh & G. Mitchison** — *Biological Sequence Analysis* (Cambridge University Press, 1998): Dizi hizalama, HMM ve olasılıksal modellerin başyapıtı.
- **J. Pevsner** — *Bioinformatics and Functional Genomics* (3. Baskı, Wiley-Blackwell, 2015): Uygulamalı genomik, BLAST ve fonksiyonel analiz kanonu.
- **S. F. Altschul et al.** — *Basic Local Alignment Search Tool* (Journal of Molecular Biology, 1990): Sezgisel dizi araması ve Karlin–Altschul istatistik temeli.
- **D. L. Nelson & M. M. Cox** — *Lehninger Principles of Biochemistry*: Enzim kinetiği ve metabolizma temelleri.
- **B. Alberts et al.** — *Molecular Biology of the Cell*: Hücre, kromatin ve moleküler genetik başyapıtı.
