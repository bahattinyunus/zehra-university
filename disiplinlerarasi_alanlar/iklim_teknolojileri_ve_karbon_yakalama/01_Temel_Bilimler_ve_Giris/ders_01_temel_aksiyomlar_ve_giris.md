[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 İklim Teknolojileri ve Karbon Yakalama: Temel Aksiyomlar ve Kuramsal Giriş
### *İklim Teknolojileri ve Karbon Yakalama · Kademe 01 Ders ve Uygulama Modülü*

> *“Toprağın sağlığı, toplumun sağlığının ve medeniyetin sürekliliğinin ilk koşuludur.” — **Norman Borlaug***

Bu modül, **İklim Teknolojileri ve Karbon Yakalama** disiplinini yöneten ışınımsal enerji dengesi yasalarını, gaz ayırma termodinamiğini, arazi/tarım temelli karbon yutaklarının izleme ilkelerini ve net yaşam döngüsü muhasebesini tanıtır. İklim krizini durdurmak için temel öncelik emisyonları hızla sıfırlamak olsa da, havacılık, çimento ve demir-çelik gibi azaltımı zor sektörlerden kalan artık emisyonları dengelemek ve tarihsel birikimi geri çekmek amacıyla **karbon yakalama, kullanım ve depolama (CCUS)** ile **doğrudan hava yakalama (DAC)** teknolojileri vazgeçilmez bir araç seti oluşturmaktadır. Kademe 02–04 arasındaki proses mühendisliği, jeolojik depolama ve iklim politikası dersleri bu aksiyomatik zemin üzerine inşa edilir.

---

## 1. Tarihsel Bağlam ve Epistemolojik Çerçeve

Atmosferik $\mathrm{CO_2}$'nin gezegenin ısı dengesini yönettiğini ilk nicel biçimde hesaplayan isim 1896'da İsveçli kimyager Svante Arrhenius olmuştur. 1958'de Charles David Keeling'in Mauna Loa gözlemevinde başlattığı kesintisiz ölçümler (**Keeling Eğrisi**), atmosferik derişimin sanayi öncesi $\sim 280\,\mathrm{ppm}$ düzeyinden $420\,\mathrm{ppm}$'nin üzerine çıktığını tartışmasız biçimde belgeledi. Kimyasal $\mathrm{CO_2}$ yakalama (amin bazlı yıkama) 1930'lardan beri doğal gaz saflaştırmada kullanılmakla birlikte, 1999'da Klaus Lackner'ın atmosfer havasından doğrudan $\mathrm{CO_2}$ çekmeyi (DAC) önermesiyle iklim mühendisliğinde yeni bir sayfa açıldı. Bugün alan, endüstriyel nokta kaynak yakalama, katı sorbentli ve sıvı çözücülü DAC tesisleri, gelişmiş kaya aşınması (ERW), biyokömür (biochar) ve uydu destekli tarımsal/ormansal yutak izlemesini kapsayan bütüncül bir ekosisteme dönüşmüştür.

Epistemolojik açıdan iklim teknolojisi değerlendirmesi iyimser sunumlara değil, sert fiziksel ve muhasebesel sınırlara yaslanmalıdır:

- **Termodinamik Gerçekçilik:** Atmosferde binde birden bile az ($0.042\%$) bulunan $\mathrm{CO_2}$'yi ayırmak, entropi yasaları gereği zorunlu bir minimum enerji bedeline sahiptir; hiçbir "sihirli" katalizör bu termodinamik alt sınırı aşamaz.
- **Yaşam Döngüsü ve Net Negatiflik Disiplini:** Yakalama tesisinin tükettiği elektrik/ısı, sorbent üretimi, sıkıştırma ve taşıma emisyonları düşüldükten sonra hâlâ **net pozitif giderim** elde edilmelidir.
- **Toprak, Su, Gıda ve Biyoçeşitlilik Dengesi:** Büyük ölçekli iklim teknolojileri ve biyoenerji-karbon yakalama (BECCS) sistemleri, verimli tarım arazilerini, içme suyunu ve doğal ekosistemleri tüketmeyecek biçimde tasarlanmalıdır.

<!-- uaos:gorsel -->
![Direct air capture](../../../assets/lessons/direct_air_capture.webp)

> **🔎 Kavram Odağı · Direct air capture** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Direct_air_capture)
>
> *Görsel: StevenGandhi · CC BY 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Direct_Air_Capture.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### Işınımsal Zorlama (Radiative Forcing)

Atmosferik $\mathrm{CO_2}$ derişimi $C_0$ referans değerinden $C$ değerine çıktığında gezegenin enerji bütçesindeki ek ısınma zorlaması ($\mathrm{W/m^2}$) logaritmik olarak büyür (Myhre et al. yaklaşımı):

$$\Delta F \approx 5.35 \ln\!\left(\frac{C}{C_0}\right)$$

Bu bağıntıya göre $\mathrm{CO_2}$'nin iki katına çıkması ($C/C_0 = 2$) yaklaşık $+3.71\,\mathrm{W/m^2}$ ek ışınımsal zorlama yaratır.

### Gaz Ayırmanın Termodinamik Minimum İşi (Gibbs Karışım Enerjisi)

Yukarıdaki görselde örneği görülen bir doğrudan hava yakalama (DAC) tesisinde temel fiziksel zorluk **seyreltikliktir**. Mol kesri $x_i$ olan bir gaz karışımından $\mathrm{CO_2}$'yi izotermal ve tersinir olarak ayırmanın gerektirdiği mutlak **minimum iş** (Gibbs serbest enerjisi değişimi):

$$W_{\min} = -R T \left[ x \ln x + (1 - x)\ln(1 - x) \right] \quad \text{(mol hava başına)}$$

Burada $1\,\mathrm{mol}$ saf $\mathrm{CO_2}$ elde etmek için yaklaşık $1/x$ mol hava işleneceğinden, yakalanan **$1\,\mathrm{mol\ CO_2}$ başına minimum ayırma işi** şöyle sadeleşir (seyreltik sınırda $x \ll 1$):

$$w_{\min,\mathrm{CO_2}} \approx -R T \left( \ln x + \frac{1-x}{x}\ln(1-x) \right) \approx R T \left(1 - \ln x\right)$$

Bu denklem, derişim $x$ küçüldükçe enerji bedelinin logaritmik olarak arttığını kanıtlar. Gerçek endüstriyel sistemler kütle transfer direnci, basınç düşüşü ve ısıl kayıplar nedeniyle bu termodinamik alt sınırın genellikle $3$–$10$ katı kadar enerji tüketir.

### Net Karbon Giderimi (MRV Denklemi) ve Arazi İzleme (NDVI)

Bir karbon yakalama projesinin gerçekten iklim dostu olup olmadığı **Ölçüm, Raporlama ve Doğrulama (MRV)** muhasebesiyle belirlenir:

$$\mathrm{CDR}_{\mathrm{net}} = G_{\mathrm{yakalanan}} - E_{\mathrm{proses}} - E_{\mathrm{tedarik/inşaat}} - L_{\mathrm{sızıntı}}$$

Doğa temelli ve tarımsal karbon yutaklarında (toprak sağlığı, rejenere tarım, biyokütle izleme) ise **Liebig Minimum Yasası** (verimi ve karbon tutumunu en kıt besin/su girdisi sınırlar) ile uydu tabanlı bitki sağlığı göstergesi **NDVI** ve bitki su ihtiyacı ($ET_c = K_c \cdot ET_0$) temel izleme araçlarıdır:

$$\mathrm{NDVI} = \frac{\mathrm{NIR} - \mathrm{RED}}{\mathrm{NIR} + \mathrm{RED}}$$

### Karbon Giderim ve Yakalama Yöntemleri Karşılaştırması

| Teknoloji / Yol | $\mathrm{CO_2}$ Derişimi | Kalıcılık (Süre) | Tipik Maliyet Aralığı | Başlıca Kısıt / Risk |
| :--- | :--- | :--- | :--- | :--- |
| **Endüstriyel Nokta Yakalama** | $\%5$–$30$ (baca gazı) | $1\,000+$ yıl (jeolojik) | $\$40$–$\$120/\mathrm{tCO_2}$ | Boru hattı, yakalama oranı ($<100\%$) |
| **DAC (Sıvı / Katı Sorbent)** | $\sim 0.042\%$ ($420\,\mathrm{ppm}$) | $1\,000+$ yıl (jeolojik) | $\$250$–$\$600+/\mathrm{tCO_2}$ | Çok yüksek enerji ve sermaye maliyeti |
| **Biyokömür (Biochar)** | Biyokütleden piroliz | $100$–$1\,000$ yıl | $\$80$–$\$200/\mathrm{tCO_2}$ | Sürdürülebilir atık hammadde sınırı |
| **Gelişmiş Kaya Aşınması (ERW)** | Doğal/bazalt tozu | $1\,000+$ yıl (bikarbonat) | $\$100$–$\$250/\mathrm{tCO_2}$ | MRV (ölçüm) zorluğu, öğütme enerjisi |
| **Yeniden Ağaçlandırma / Toprak** | Fotosentetik | $10$–$100$ yıl (kırılgan) | $\$15$–$\$60/\mathrm{tCO_2}$ | Yangın, kuraklık, geri salım (reversal) |

---

## 3. Kavramsal Karbon Yakalama ve Depolama (CCS/DAC) Akışı

```mermaid
flowchart LR
    A["Kaynak (Atmosfer / Baca Gazı)"] --> B["Seçici Tutma (Sorbent / Çözücü)"]
    B --> C["Isıl / Basınçlı Rejenerasyon"]
    C --> D["Sıkıştırma & Taşıma (Süperkritik)"]
    D --> E["Kalıcı Depolama (Jeolojik / Mineral)"]
    E -->|"Sürekli MRV & Sızıntı Denetimi"| A
```

---

## 4. Adım Adım Çözümlü Örnek: DAC ve Çimento Baca Gazı Enerji Maliyeti Karşılaştırması

**Problem:** $T = 298\,\mathrm{K}$ ($25\,^\circ\mathrm{C}$) ortam sıcaklığında iki farklı gaz kaynağından $1\,\mathrm{ton\ CO_2}$ ($M = 44\,\mathrm{g/mol}$) ayırmanın **teorik termodinamik minimum enerjisi** karşılaştırılacak ve gerçek bir DAC tesisinin elektrik şebekesine bağlı net giderim oranı hesaplanacaktır:
- **Kaynak 1 (Ortam Havası — DAC):** $x_1 = 420\,\mathrm{ppm} = 4.2 \times 10^{-4}$
- **Kaynak 2 (Çimento Baca Gazı):** $x_2 = 15\% = 0.15$

**Adım 1 — Mol Başına Minimum Ayırma İşi ($R = 8.314\,\mathrm{J/(mol\cdot K)}$):**
$R T = 8.314 \times 298 \approx 2\,478\,\mathrm{J/mol}$.

Ortam havası (DAC, $x_1 = 4.2 \times 10^{-4}$) için:
$$w_{\min,1} \approx 2\,478 \times \left(1 - \ln(4.2 \times 10^{-4})\right) = 2\,478 \times (1 + 7.775) \approx 21\,745\,\mathrm{J/mol} \approx 21.7\,\mathrm{kJ/mol}$$

Çimento baca gazı ($x_2 = 0.15$) için kesin formülü kullanalım:
$$w_{\min,2} = -2\,478 \left[\ln(0.15) + \frac{0.85}{0.15}\ln(0.85)\right] = -2\,478 \left[-1.897 + 5.667(-0.1625)\right] \approx 6\,983\,\mathrm{J/mol} \approx 7.0\,\mathrm{kJ/mol}$$

(Görüldüğü üzere atmosferik $\mathrm{CO_2}$'yi ayırmak teorik olarak bile çimento baca gazına göre yaklaşık **$3.1$ kat** daha fazla minimum iş gerektirir.)

**Adım 2 — Ton $\mathrm{CO_2}$ Başına $\mathrm{kWh}$ Dönüşümü:**
$1\,\mathrm{ton\ CO_2} = 10^6\,\mathrm{g} / (44\,\mathrm{g/mol}) \approx 22\,727\,\mathrm{mol}$. Ayrıca $1\,\mathrm{kWh} = 3\,600\,\mathrm{kJ}$ olduğundan:
- **DAC teorik minimumu:** $\frac{22\,727 \times 21.745}{3\,600} \approx 137\,\mathrm{kWh/tCO_2}$
- **Çimento bacası teorik minimumu:** $\frac{22\,727 \times 6.983}{3\,600} \approx 44\,\mathrm{kWh/tCO_2}$

**Adım 3 — Şebeke Karbon Yoğunluğu ve Net Giderim Analizi:**
Gerçek bir katı sorbentli DAC tesisinin toplam enerji tüketiminin (ısıl + elektrik) $1\,800\,\mathrm{kWh_{eq}/tCO_2}$ olduğunu varsayalım.
- Eğer tesis **kömür ağırlıklı** bir şebekeye ($0.85\,\mathrm{kgCO_2/kWh}$) bağlanırsa süreç emisyonu $1\,800 \times 0.85 = 1\,530\,\mathrm{kgCO_2} = 1.53\,\mathrm{tCO_2}$ olur. Yani $\mathrm{CDR}_{\mathrm{net}} = 1.00 - 1.53 = -0.53\,\mathrm{tCO_2}$: **tesis atmosferden karbon çekmek yerine net karbon salar!**
- Buna karşılık tesis **güneş/jeotermal/rüzgâr** kaynaklı ($0.03\,\mathrm{kgCO_2/kWh}$) düşük karbonlu enerjiyle çalıştırılırsa süreç emisyonu yalnızca $0.054\,\mathrm{tCO_2}$ olur ve $\mathrm{CDR}_{\mathrm{net}} \approx 0.946\,\mathrm{tCO_2}$ (yaklaşık $\%95$ net verimlilik) elde edilir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

### Yanılgı 1: "Karbon yakalama emisyon azaltımının yerine geçer"
Termodinamik ve maliyet hesabı açıktır: bir bacada veya atmosferde seyreltilmiş gazı geri toplamak, baştan fosil yakıt yakmamaktan neredeyse her zaman çok daha pahalı ve enerji yoğundur. Karbon giderimi (CDR), **azaltımın alternatifi değil**, sıfırlanamayan artık emisyonları kapatmaya yarayan pahalı bir tamamlayıcıdır.

### Yanılgı 2: "Yakaladığımız tüm $\mathrm{CO_2}$ kalıcı olarak yok edilmiştir"
Yakalanan $\mathrm{CO_2}$ sentetik yakıta (e-yakıt) veya seracılığa gönderilirse birkaç gün–ay içinde yeniden atmosfere salınır; bu bir **karbon giderimi (CDR)** değil, en iyi ihtimalle kısa döngülü karbon kullanımıdır (CCU). Gerçek net giderim için jeolojik tuzlu akifer, bazalt mineralizasyonu gibi yüzyıllar–binyıllar ölçeğinde güvenli depolama şarttır.

### Yanılgı 3: "Sürekli ek enerji eklemek bir tesisin net verimliliğini bozmaz"
Yukarıdaki örnekte gösterildiği gibi, yüksek karbon yoğunluklu şebekeyle çalışan bir DAC tesisi iklim felaketini yavaşlatmak yerine hızlandırır. Bu yüzden her CDR projesi **marjinal** enerji kaynağına göre değerlendirilmelidir.

### Yanılgı 4: "Her karbon kredisi birbirine denktir"
Ormanda 20 yıllığına tutulan ve yangında yanma riski olan $1\,\mathrm{tCO_2}$ ile derin bazalt kayasında taşlaşan $1\,\mathrm{tCO_2}$ atmosferik eşdeğerlilik (kalıcılık, eklenebilirlik/additionality, sızıntı) açısından aynı kalitede değildir.

---

## 6. Kademe 01 Uygulama ve Kendini Sınama Görevleri

1. **Kavram Haritası:** *İklim Teknolojileri ve Karbon Yakalama* için ışınımsal zorlama, Gibbs karışım işi, DAC, nokta kaynak yakalama, jeolojik mineralizasyon, CCU vs CDR, MRV, kalıcılık, eklenebilirlik, NDVI, Liebig yasası ve yaşam döngüsü analizi kavramlarını neden-sonuç oklarıyla görselleştirin.
2. **İlk İlkeler Çözümlemesi:** $\mathrm{CO_2}$ derişimi $280\,\mathrm{ppm}$'den $420\,\mathrm{ppm}$'ye ve $560\,\mathrm{ppm}$'ye çıktığında ışınımsal zorlama ($\Delta F$) değişimini hesaplayarak logaritmik davranışın neden "daha yüksek konsantrasyon güvenli" anlamına gelmediğini açıklayın.
3. **Başlangıç Problemi:** Doğal gaz santrali baca gazındaki ($x = 0.04$, $\%4$) $\mathrm{CO_2}$ için $298\,\mathrm{K}$'de minimum ayırma işini ($\mathrm{kJ/mol}$ ve $\mathrm{kWh/tCO_2}$) hesaplayıp çimento bacası ($15\%$) ve DAC ($420\,\mathrm{ppm}$) ile kıyaslayın.
4. **Literatür Özeti:** IPCC AR6 WGIII veya Keith et al. (2018) *A Process for Capturing CO₂ from the Atmosphere* çalışmasının özet ve enerji dengesi bölümlerini okuyup 300 kelimelik eleştirel değerlendirme yazın.

---

## 7. Öz Değerlendirme Soruları

1. **Atmosferden ($420\,\mathrm{ppm}$) $\mathrm{CO_2}$ yakalamanın minimum termodinamik işi neden baca gazından ($15\%$) yakalamaya göre yaklaşık 3 kat daha yüksektir?**  
   *İpucu:* Karışım entropisi $\ln x$ terimiyle seyreltikliğe logaritmik bağımlıdır.
2. **Bir DAC tesisinin net karbon negatif olması için kullandığı enerjinin karbon yoğunluğunda hangi eşik aşılmamalıdır?**  
   *İpucu:* Bir ton yakalanan $\mathrm{CO_2}$ başına harcanan enerji ($\mathrm{kWh}$) $\times$ karbon yoğunluğu ($\mathrm{kgCO_2/kWh}$) $< 1\,000\,\mathrm{kgCO_2}$ olmalıdır.
3. **$\mathrm{CCU}$ (kullanım) ile $\mathrm{CDR}$ (giderim) arasındaki temel iklim muhasebesi farkı nedir?**  
   *İpucu:* Karbonun atmosferden uzak tutulma süresi (kalıcılık) ve yeniden salım mekanizması.
4. **Tarım ve ormancılık yutaklarında uydu tabanlı NDVI ölçümü neden tek başına toprak karbonunu doğrulamak için yetersizdir?**  
   *İpucu:* NDVI yaprak yeşilliğini/fotosentetik aktiviteyi gösterir; toprak altı karbon stokunu ve kalıcılığını doğrudan ölçmez.
5. **"Eklenebilirlik" (additionality) ilkesi karbon piyasalarında neden kritiktir?**  
   *İpucu:* Finansal destek olmasa bile zaten gerçekleşecek bir eyleme kredi verilmesi toplam küresel emisyonu azaltmaz.

---

## Kaynakça

- **J. Wilcox** — *Carbon Capture* (Springer, 2012): Gaz ayırma termodinamiği, sorbent kimyası ve mühendislik temelleri.
- **D. W. Keith, G. Holmes, D. St. Angelo & K. Heidel** — *A Process for Capturing CO₂ from the Atmosphere* (Joule, 2018): Endüstriyel sıvı sorbentli DAC enerji ve maliyet analizi.
- **IPCC** — *Sixth Assessment Report (AR6), Working Group III: Mitigation of Climate Change* (2022): CDR potansiyeli ve maliyet aralıkları.
- **K. S. Lackner** — *Capture of carbon dioxide from ambient air* (The European Physical Journal Special Topics, 2009): Doğrudan hava yakalamanın kurucu yaklaşımı.
- **R. R. Weil & N. C. Brady** — *The Nature and Properties of Soils* (15. Baskı, Pearson): Toprak karbonu ve tarımsal ekosistem dinamikleri.
