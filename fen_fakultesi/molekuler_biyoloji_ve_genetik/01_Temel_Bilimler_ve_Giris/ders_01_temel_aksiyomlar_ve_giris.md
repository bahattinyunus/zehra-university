[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Moleküler Biyoloji ve Genetik: Temel Aksiyomlar ve Kuramsal Giriş
### *Moleküler Biyoloji ve Genetik · Kademe 01 Ders ve Uygulama Modülü*

> *“Yaşam, moleküler bilginin termodinamik ve evrimsel zaman içinde ustaca orkestrasyonudur.” — **Francis Crick***

Bu modül, **Moleküler Biyoloji ve Genetik** disiplinini ayakta tutan bilgi akışı, enzim kinetiği, asit-baz/tampon dengesi, farmakokinetik yarı ömür ve biyogüvenlik aksiyomlarını tanıtır. Kademe 02–04 arasındaki tüm rekombinant DNA, genomik, biyoinformatik, hücre sinyalizasyonu ve biyoteknoloji/ilaç geliştirme dersleri bu matematiksel ve deneysel zemin üzerine inşa edilir.

---

## 1. Epistemik Çekirdek İlkeler

- **Merkezi Doğma ve Çoklu-Omik Bütünlük:** Genetik bilgi kural olarak `DNA → RNA → Protein` yönünde akar; ancak ters transkripsiyon (retrovirüsler, telomeraz), alternatif uçbirleştirme (*splicing*), epigenetik modifikasyonlar ve kodlamayan düzenleyici RNA'lar (*miRNA, lncRNA*) tek yönlü şemayı zenginleştirir. Bu nedenle çağdaş biyoloji; **genom**, **transkriptom**, **proteom** ve **metabolom** katmanlarını birlikte çözümler.
- **Doz, Hedef ve Seçicilik:** İster bir CRISPR kılavuz RNA'sı ister küçük moleküllü bir ilaç tasarlansın; etkinlik **terapötik pencere** içinde hedefe yüksek özgüllük (*specificity*) ve düşük hedef-dışı etki (*off-target*) ile sağlanır.
- **Biyoetik, Biyogüvenlik ve Tekrarlanabilirlik:** Tüm deneyler veri bütünlüğü (ALCOA+), uygun biyogüvenlik düzeyi (**BSL-1'den BSL-4'e**), iyi laboratuvar uygulamaları (**GLP**) ve etik kurul onaylarıyla yürütülür; ham jel/sekans verileri ve negatif kontroller eksiksiz arşivlenir.

<!-- uaos:gorsel -->
![Polimeraz zincir reaksiyonu](../../../assets/lessons/polymerase_chain_reaction.webp)

> **🔎 Kavram Odağı · Polimeraz zincir reaksiyonu** — Polimeraz zincirleme tepkimesi (polymerase chain reaction - PCR), DNA içerisinde yer alan, dizisi bilinen iki segment arasındaki özgün bir bölgeyi enzimatik olarak çoğaltmak için uygulanan tepkimelere verilen ortak bir isimdir. Metot basitçe tüp içerisinde nükleik asitlerin uygun koşullarda çoğaltılması esasına dayanır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Polimeraz_zincir_reaksiyonu)
>
> *Görsel: explorebiology · CC BY 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:XBio_illustration_%E2%80%93_Polymerase_Chain_Reaction.png)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### Michaelis–Menten Kinetiği (Enzimatik Hız Yasası)
Tek substratlı ve doygunluk gösteren enzimatik tepkimelerde (ör. DNA polimeraz, kinazlar, metabolik enzimler) başlangıç hızı $v$ ile substrat derişimi $[S]$ arasındaki hiperbolik ilişki:

$$v = \frac{V_{\max}[S]}{K_m + [S]}$$

- $V_{\max} = k_{\text{cat}}[E]_T$: Tüm aktif bölgeler doyduğunda ulaşılan maksimum tepkime hızı.
- $K_m$: Tepkime hızının $V_{\max}/2$ değerine ulaştığı substrat derişimi; substrat bağlanma kararlılığının (düşük $K_m$ → yüksek göreceli afinite, belirli koşullar altında) önemli bir göstergesidir.
- Düşük substratta ($[S] \ll K_m$) hız **birinci derece** doğrusal artar ($v \approx \frac{V_{\max}}{K_m}[S]$); yüksek substratta ($[S] \gg K_m$) **sıfırıncı derece** plato yapar ($v \approx V_{\max}$).

### Henderson–Hasselbalch Denklemi (Tampon ve İyonizasyon Dengesi)
Moleküler biyoloji laboratuvarındaki PCR/elektroforez tamponlarının pH kontrolü ve zayıf asit ilaçların zar geçişi (iyonlaşmamış form lipofilik olup zarı kolay geçer) bu denklemle yönetilir:

$$\mathrm{pH} = \mathrm{p}K_a + \log\left(\frac{[A^-]}{[HA]}\right)$$

$\mathrm{pH} = \mathrm{p}K_a$ olduğunda asit ve eşlenik baz derişimleri tam olarak eşittir (`%50 / %50`) ve tampon kapasitesi **maksimumdur**.

### Yarı Ömür ve Birinci Derece Eliminasyon
mRNA yıkımı, protein devir hızı veya bir terapötik molekülün plazmadan temizlenmesi birinci derece kinetik izlediğinde yarı ömür ($t_{1/2}$), dağılım hacmi ($V_d$) ve klerens ($CL$) ile ilişkilidir:

$$t_{1/2} = \frac{0.693 \cdot V_d}{CL}$$

*(Benzer şekilde PCR tepkimesinde ise bozunma değil ideal koşullarda **üstel çoğalma** görülür: $N_n = N_0 \cdot 2^n$, burada $n$ döngü sayısıdır.)*

### Çoklu-Omik Katmanlar ve Temel Teknikler

| Omik Katman | İncelenen Molekül | Tipik Yöntem | Temel Biyolojik Soru |
| :--- | :--- | :--- | :--- |
| **Genomik** | DNA | WGS / WES, PCR, CRISPR | Hangi mutasyon veya varyant mevcut? |
| **Transkriptomik** | mRNA / ncRNA | RNA-Seq, RT-qPCR | Hangi genler hangi koşulda ifade ediliyor? |
| **Proteomik** | Proteinler & PTM | Kütle spektrometrisi, Western Blot | Hücredeki aktif makine ve modifikasyonlar neler? |
| **Metabolomik** | Küçük moleküller | LC-MS / NMR | Hücresel enerji ve yolak akışı hangi yönde? |

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["Hedef Keşfi & Omik Analiz\n(Genom / Transkriptom)"] --> B["Moleküler Tasarım / Tarama\n(Primer / CRISPR / Ligand)"]
    B --> C["In-Vitro / Analitik Validasyon\n(PCR, Kinetik, Tampon/pH)"]
    C --> D["Formülasyon & PK/PD Modeli\n(t₁/₂, Kₘ, IC₅₀)"]
    D --> E["Preklinik & Klinik Fazlar\n(BSL, GLP, Etik Onay)"]
    E -->|"Ruhsat & Farmakovijilans"| A
```

---

## 4. Çözümlü Uygulama Atölyesi: PCR Çoğalma, Enzim Kinetiği ve Tampon Hesapları

**Problem A — İdeal PCR Döngü Verimi:**
Başlangıçta $N_0 = 10$ kopya hedef DNA bulunan bir tüpte 30 döngü (denatürasyon ~95 °C, bağlanma ~55–65 °C, uzama ~72 °C *Taq* polimeraz ile) ideal verimle ($E = 100\%$) çalıştırılırsa teorik ürün sayısı:
$$N_{30} = 10 \times 2^{30} \approx 10 \times 1.074 \times 10^9 \approx 1.07 \times 10^{10}\ \text{kopya}$$
*Gerçek laboratuvar notu:* Son döngülerde primer, dNTP tükenmesi ve enzim aktivite kaybı nedeniyle eğri **plato fazına** girer; kantitatif ölçüm (qPCR) bu nedenle daima **üstel fazda** ($C_t / C_q$ eşiğiyle) yapılır.

**Problem B — Michaelis–Menten Hız Doğrulaması:**
Bir enzimin $V_{\max} = 120\ \mu\text{M/dk}$ ve $K_m = 2.0\ \text{mM}$ ise:
- $[S] = 2.0\ \text{mM}$ (`= K_m`) iken: $v = \frac{120 \times 2.0}{2.0 + 2.0} = 60\ \mu\text{M/dk}$ (`%50 V_max`).
- $[S] = 8.0\ \text{mM}$ (`= 4 K_m`) iken: $v = \frac{120 \times 8.0}{2.0 + 8.0} = 96\ \mu\text{M/dk}$ (`%80 V_max`).
*Klinik/deneysel çıkarım:* Substratı 4 kat artırmak hızı 4 kat değil yalnızca 1.6 kat artırır; enzim doygunluğa yaklaşmaktadır.

**Problem C — Henderson–Hasselbalch ve Yarı Ömür:**
1. Zayıf bir asit ilaç için $\mathrm{p}K_a = 4.4$ olsun; mide ortamında ($\mathrm{pH} = 2.4$):
   $$\log\left(\frac{[A^-]}{[HA]}\right) = 2.4 - 4.4 = -2 \implies \frac{[A^-]}{[HA]} = 10^{-2} = 0.01$$
   Yani ilacın yaklaşık **%99'u iyonlaşmamış ($HA$)** formdadır ve mide zarından pasif difüzyonla hızla emilebilir.
2. Plazma dağılım hacmi $V_d = 40\ \text{L}$ ve klerens $CL = 5\ \text{L/saat}$ ise:
   $$t_{1/2} = \frac{0.693 \times 40}{5} \approx 5.54\ \text{saat}$$

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Merkezi Doğma asla istisnası olmayan tek yönlü bir yasadır.”** — *Eleştiri:* Crick'in özgün ifadesi aslında *“bilgi proteinden nükleik aside geri yazılamaz”* anlamındaydı. `RNA → DNA` (ters transkriptaz) ve `RNA → RNA` replikasyonu (RNA virüsleri) doğal olarak gerçekleşir.
2. **“qPCR'da en yüksek son nokta (plato) floresanı en fazla başlangıç DNA'sını gösterir.”** — *Eleştiri:* Reaktifler tükendiğinde farklı başlangıç miktarları benzer plato yüksekliğine ulaşır. Kantifikasyon yalnızca üstel fazdaki **eşik döngüsü ($C_q$)** ile yapılabilir; düşük $C_q$ yüksek başlangıç kopyasına işaret eder.
3. **“Bir enzimin $K_m$ değeri her zaman substrat ayrışma sabiti $K_d$'ye eşittir.”** — *Eleştiri:* $K_m = \frac{k_{-1} + k_{\text{cat}}}{k_1}$ olup yalnızca $k_{\text{cat}} \ll k_{-1}$ olduğunda $K_d$'ye yaklaşır; yüksek dönüşümlü enzimlerde bu eşitlik bozulur.
4. **“PCR'da şablon olmayan negatif kontrol (*NTC*) yalnızca yeni başlayanların yaptığı gereksiz bir tüptür.”** — *Eleştiri:* PCR milyarlarca kat çoğaltma yaptığı için tek bir aerosol damlası bile yanlış pozitif sonuç üretir. `NTC` olmadan elde edilen pozitif bant bilimsel olarak geçersizdir.

---

## 6. Öz Değerlendirme Soruları ve Kademe 01 Görevleri

1. **Soru:** Michaelis–Menten denkleminde $[S] = 9 K_m$ olduğunda tepkime hızı $V_{\max}$'ın yüzde kaçına ulaşır?
   *İpucu:* $\frac{9}{1+9} = 0.90$ (%90) değerini ve doygunluk kavramını açıklayın.
2. **Soru:** Bir PCR primer tasarımında neden `NTC` (su/şablon yok) kontrolü zorunludur ve *primer-dimer* oluşumu hangi aşamada sorun yaratır?
   *İpucu:* Kontaminasyon doğrulaması ve özgül olmayan bağlanma/floresan sinyali arasındaki farkı belirtin.
3. **Soru:** $\mathrm{p}K_a = 4.4$ olan aynı zayıf asit ilaç ince bağırsakta ($\mathrm{pH} = 6.4$) hangi oranda iyonlaşmış ($A^-$) hâldedir?
   *İpucu:* $\log([A^-]/[HA]) = +2 \implies$ oran 100:1 (~%99 iyonlaşmış).
4. **Soru:** Bir ilacın dağılım hacmi ($V_d$) sabit kalırken böbrek yetmezliği nedeniyle klerensi ($CL$) yarıya düşerse yarı ömrü ($t_{1/2}$) nasıl değişir ve dozaj ne yönde ayarlanmalıdır?
   *İpucu:* $t_{1/2} \propto 1/CL$ ters orantısını ve toksik birikme riskini açıklayın.
5. **Soru:** DNA'nın neden hücrelerde geçici bir bilgi taşıyıcısı değil de kalıcı arşiv olarak kullanıldığını kimyasal kararlılık (`2'-OH` eksikliği ve timin/urasil) üzerinden açıklayın.
   *İpucu:* RNA'nın alkali/enzimatik hidrolize yatkınlığı ve sitozin deaminasyonu onarım mekanizmasını tartışın.

**Kademe 01 Uygulama Görevi:** *Moleküler Biyoloji ve Genetik* için en az 12 kavramlık (DNA, mRNA, PCR, $K_m$, $V_{\max}$, $\mathrm{p}K_a$, $t_{1/2}$, CRISPR, BSL, GLP vb.) kavram haritası çizin; *Lehninger* veya *Alberts*'ın giriş bölümlerinden birini 300 kelimeyle eleştirel özetleyin.

---

## Kaynakça

- **Nelson, D. L. & Cox, M. M.** *Lehninger Principles of Biochemistry.* W. H. Freeman.
- **Alberts, B. et al.** *Molecular Biology of the Cell* (7th ed.). W. W. Norton.
- **Aulton, M. E. & Taylor, K. M. G.** *Aulton's Pharmaceutics.* Elsevier.
- **Brunton, L. L. et al.** *Goodman & Gilman's: The Pharmacological Basis of Therapeutics.* McGraw-Hill.
- **Lodish, H. et al.** *Molecular Cell Biology.* W. H. Freeman.
