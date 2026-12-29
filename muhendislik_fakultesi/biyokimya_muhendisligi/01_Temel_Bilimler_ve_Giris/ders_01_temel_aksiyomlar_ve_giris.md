[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Biyokimya Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Biyokimya Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Doğada hiçbir şey yoktan var olmaz, var olan da yok olmaz; yalnızca biçim değiştirir.” — **Antoine Lavoisier***

Bu modül, **Biyokimya Mühendisliği** disiplinini ayakta tutan temel aksiyomları, kütle-enerji korunumunu, enzim ve mikrobiyal büyüme kinetiğini ve biyoreaktör ölçek büyütme (scale-up) ilkelerini tanıtmaktadır. Biyokimya mühendisliği; biyoteknoloji laboratuvarında mililitre ölçeğinde keşfedilen bir enzimatik dönüşümü, antibiyotiği, aşıyı, biyopolimeri veya enzim katkısını binlerce litrelik endüstriyel biyoreaktörlerde güvenli, kararlı ve ekonomik biçimde üretme bilimidir. Kademe 02–04 arasındaki biyoproses kinetiği, taşınım olayları, alt akım (downstream) ayırma işlemleri ve metabolik mühendislik dersleri bu aksiyomatik zemin üzerine kuruludur.

---

## 1. Disiplinin Epistemolojisi ve Çekirdek İlkeler

Biyokimya mühendisliğinin epistemolojisi, **canlı katalizörün hassas biyolojik sınırları ile endüstriyel mühendisliğin kütle/ısı aktarım yasalarının uzlaştırılması** esasına dayanır. Klasik kimya mühendisliğinde yüksek sıcaklık ve basınçla tepkime hızlandırılabilirken, canlı hücreler ve enzimler $40\text{–}60\,^\circ\text{C}$ üzerinde veya dar pH penceresi dışında geri dönüşümsüz olarak denatüre olur. Bu kısıt üç çekirdek epistemik ilkeyi doğurur.

Birinci ilke **kütle, atom ve enerji denkliğinin kesin kapatılmasıdır**. Bir biyoreaktörde substrat, oksijen, hücre biyokütlesi ($X$), ürün ($P$) ve metabolik ısı arasındaki tüm giriş–çıkış–birikim dengeleri stokiyometrik olarak hesaplanmadan ne verim öngörülebilir ne de soğutma yükü tasarlanabilir.

İkinci ilke **yapı–kinetik–taşınım eşleşmesidir**. Enzim aktif merkezinin üç boyutlu yapısı substrat özgüllüğünü ve aktivasyon enerjisini belirler; ancak büyük ölçekli bir fermentörde tepkime hızı çoğu kez kimyasal kinetikle değil, oksijenin gaz fazından sıvıya geçiş hızı ($k_L a$) veya substratın hücreye difüzyonuyla sınırlanır.

Üçüncü ilke **sterilite, biyogüvenlik (BSL), HAZOP ve yeşil kimya disiplinidir**. Tek bir istenmeyen bakteri kontaminasyonu yüz tonluk bir fermantasyon partisini tamamen çöp hâline getirebilir. Bu nedenle CIP/SIP (yerinde temizlik ve sterilizasyon), atom ekonomisi, düşük atıklı alt akım ayırma ve proses güvenliği (HAZOP) tasarımın en başından entegre edilir.

<!-- uaos:gorsel -->
![Enzim](../../../assets/lessons/enzyme.webp)

> **🔎 Kavram Odağı · Enzim** — Enzimler, kataliz yapan (yani kimyasal tepkimelerin hızını artıran) biyomoleküllerdir. Neredeyse tüm enzimler protein yapılıdır. Enzim tepkimelerinde, bu sürece giren moleküllere substrat denir ve enzim bunları farklı moleküllere, ürünlere dönüştürür. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Enzim)
>
> *Görsel: Thomas Shafee · CC BY 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Glucosidase_enzyme.png)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Matematiksel Modeller ve Aksiyomatik Çerçeve

Biyokimya mühendisliği problemleri korunum denklemleri, moleküler taşınım yasaları ve katalitik hız modelleriyle biçimlendirilir.

### 2.1. Genel Kütle Denkliği ve Mikrobiyal Büyüme (Monod)

Herhangi bir kontrol hacminde (kesikli, yarı-kesikli veya sürekli biyoreaktör) zamanla kütle korunumu şu kanonik biçimi alır:

$$\text{Giriş} - \text{Çıkış} + \text{Üretim} - \text{Tüketim} = \text{Birikim}$$

Hücre büyümesi ve enzim katalizinde ise substrat derişimi $[S]$ ile özgül büyüme hızı ($\mu$) arasındaki doygunluk ilişkisi **Monod** (enzimlerde **Michaelis–Menten**) denklemiyle tanımlanır:

$$\mu = \mu_{\max} \frac{[S]}{K_s + [S]}, \qquad v = \frac{V_{\max}[S]}{K_m + [S]}$$

Düşük substrat derişiminde ($[S] \ll K_m$) hız birinci dereceye yaklaşırken, yüksek derişimde ($[S] \gg K_m$) enzim aktif merkezleri doygunluğa ulaşır ve hız sıfırıncı dereceye ($\approx V_{\max}$) sabitlenir.

### 2.2. Arrhenius Hız Yasası ve Termodinamik Sınır

Tepkime hız sabitinin sıcaklığa üstel bağımlılığı **Arrhenius Yasası** ile verilir:

$$k(T) = A \, e^{-E_a / (RT)}$$

Biyokimyasal sistemlerde sıcaklık artışı belirli bir optimuma kadar hızı yükseltir; ancak optimumun üzerinde protein/enzim **termal denatürasyonu** baskın hâle gelerek hızın aniden çökmesine yol açar.

### 2.3. Fick Birinci Yasası ve Oksijen Aktarım Hızı (OTR)

İmmobilize enzim tanecikleri veya biyofilmler içinde konsantrasyon gradyanına bağlı moleküler difüzyon akısı **Fick Birinci Yasası** ile modellenir:

$$J = -D \frac{dC}{dx}$$

Havalandırmalı biyoreaktörlerde ise sıvı faza geçen oksijen hızı $\text{OTR} = k_L a \cdot (C^* - C_L)$ olup kararlı işletimde hücrelerin oksijen tüketim hızına ($\text{OUR} = q_{O_2} \cdot X$) en az eşit olmalıdır.

| Model / Yasa | Matematiksel İfade | Anahtar Parametreler | Geçerlilik / Bozulma Koşulu |
| :--- | :--- | :--- | :--- |
| Genel Kütle Denkliği | Giriş − Çıkış + Üretim − Tüketim = Birikim | $\dot{m}$, $V$, $dC/dt$ | Her zaman geçerli (korunum) |
| Monod / Michaelis–Menten | $v = V_{\max}[S]/(K_m + [S])$ | $K_m$, $V_{\max}$, $[S]$ | Substrat/ürün inhibisyonu yokken |
| Arrhenius Yasası | $k(T) = A e^{-E_a/(RT)}$ | $E_a$ ($\text{J/mol}$), $T$ ($\text{K}$) | Enzim denatürasyon eşiğini aşınca bozulur |
| Fick Birinci Yasası | $J = -D \, (dC/dx)$ | $D$ ($\text{m}^2/\text{s}$), gradyan | Seyreltik, izotermal, konveksiyonsuz ortam |
| Oksijen Aktarımı (OTR) | $k_L a (C^* - C_L)$ | $k_L a$ ($\text{s}^{-1}$), doygunluk $C^*$ | Viskoz/Newtonian olmayan et suyunda düşer |

---

## 3. Kavramsal ve Operasyonel İş Akışı

Endüstriyel bir biyoproses; üst akım (upstream) hammadde ve sterilizasyon hazırlığından biyoreaktör üretimine, ardından alt akım (downstream) hücre ayırma, saflaştırma ve formülasyona kadar bütüncül bir akış şemasıyla yönetilir.

```mermaid
flowchart LR
    A["Hammadde, Su & Besiyeri Hazırlığı"] --> B["CIP/SIP Sterilizasyon & İnokülasyon"]
    B --> C["Biyoreaktör Üretimi (pH / T / DO / kLa)"]
    C --> D["Alt Akım: Santrifüj / Filtrasyon / Kromatografi"]
    D --> E["Kalite Kontrol, Aktivite & Saflık Testi"]
    E --> F["HAZOP Güvenlik, Atık Arıtma & Ürün"]
    C -->|"DO / Köpük / Kontaminasyon"| G["Karıştırma / Havalandırma Müdahalesi"]
```

---

## 4. Adım Adım Çözümlü Örnek: Biyoreaktörde Michaelis–Menten Kinetiği ve Oksijen Kütle Dengesi

**Vaka Tanımı:** Bir gıda-biyoteknoloji tesisinde çalışan enzim katalizörlü sürekli reaktörde $V_{\max} = 120\;\mu\text{mol}\cdot\text{L}^{-1}\cdot\text{dk}^{-1}$ ve $K_m = 4{,}0\;\text{mM}$ olarak ölçülmüştür. (a) Substrat derişimi $[S] = 1{,}0\;\text{mM}$ ve $[S] = 20{,}0\;\text{mM}$ olduğunda başlangıç tepkime hızlarını ($v$) ve doygunluk yüzdelerini karşılaştırınız. (b) Aynı tesisin $10\;\text{m}^3$ ($10\,000\;\text{L}$) çalışma hacimli aerobik fermentöründe hücre yoğunluğu $X = 12\;\text{g/L}$, özgül oksijen tüketimi $q_{O_2} = 0{,}08\;\text{g O}_2\cdot(\text{g hücre})^{-1}\cdot\text{saat}^{-1}$, sıvı fazdaki doygun oksijen derişimi $C^* = 7{,}5\;\text{mg/L}$ ve izin verilen minimum çözünmüş oksijen $C_L = 2{,}5\;\text{mg/L}$ ise gereken minimum hacimsel oksijen transfer katsayısı ($k_L a$) kaç $\text{saat}^{-1}$ olmalıdır?

**Adım 1 — Michaelis–Menten Hız Karşılaştırması:**
- $[S] = 1{,}0\;\text{mM}$ için:
  $$v_1 = \frac{120 \times 1{,}0}{4{,}0 + 1{,}0} = \frac{120}{5{,}0} = 24{,}0\;\mu\text{mol}\cdot\text{L}^{-1}\cdot\text{dk}^{-1} \; (\%20{,}0\;V_{\max})$$
- $[S] = 20{,}0\;\text{mM}$ için:
  $$v_2 = \frac{120 \times 20{,}0}{4{,}0 + 20{,}0} = \frac{2\,400}{24{,}0} = 100{,}0\;\mu\text{mol}\cdot\text{L}^{-1}\cdot\text{dk}^{-1} \; (\%83{,}3\;V_{\max})$$
Substrat derişimini $20$ kat artırmak hızı yalnızca $4{,}17$ kat artırmıştır; çünkü enzim doygunluk bölgesine yaklaşmıştır.

**Adım 2 — Oksijen Tüketim Hızı (OUR) Hesabı:**
$$\text{OUR} = q_{O_2} \cdot X = 0{,}08\;\frac{\text{g O}_2}{\text{g}\cdot\text{saat}} \times 12\;\frac{\text{g}}{\text{L}} = 0{,}96\;\text{g O}_2\cdot\text{L}^{-1}\cdot\text{saat}^{-1} = 960\;\text{mg O}_2\cdot\text{L}^{-1}\cdot\text{saat}^{-1}$$

**Adım 3 — Gerekli Minimum $k_L a$ Değerinin Bulunması:** Kararlı durumda $\text{OTR} \ge \text{OUR}$ koşulundan:
$$k_L a \cdot (C^* - C_L) \ge \text{OUR}$$
$$k_L a \ge \frac{960}{7{,}5 - 2{,}5} = \frac{960}{5{,}0} = 192\;\text{saat}^{-1} \; (\approx 0{,}053\;\text{s}^{-1})$$

**Yorum:** $192\;\text{saat}^{-1}$ değeri endüstriyel standart Rushton türbinli ve hava dağıtıcılı (sparger) bir tankta yüksek karıştırma gücü gerektirir; hücreler kesme gerilmesine (shear stress) duyarlıysa ya hücre yoğunluğu düşürülmeli ya da saf oksijen zenginleştirmesi uygulanmalıdır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

Biyokimya mühendisliğinde sık karşılaşılan yanılgı, **"laboratuvar balonunda elde edilen verimin doğrudan geometrik büyütmeyle 10.000 litrelik tanka taşınabileceğini"** sanmaktır. Oysa hacim $L^3$ ile büyürken yüzey alanı (ısı transferi) $L^2$ ile büyür; bu nedenle büyük tankta soğutma yüzeyi yetersiz kalır, karıştırma süresi uzar ve oksijen/pH gradyanları oluşur.

İkinci yanılgı, **enzimlerin Arrhenius yasası gereği her sıcaklık artışında daha hızlı çalışmaya devam edeceği** düşüncesidir; tersine protein yapısı bozulduğunda hız kalıcı olarak sıfırlanır. Üçüncü yanılgı ise "üretim maliyetinin tamamının biyoreaktör aşamasında oluştuğunu" varsaymaktır; gerçekte rekombinant protein ve farmasötik üretiminde toplam maliyetin $\%60\text{–}80$'i **alt akım (downstream) ayırma ve saflaştırma** adımlarına gider.

---

## 6. Öz Değerlendirme Soruları

1. Michaelis–Menten denkleminde $[S] = K_m$ olduğunda tepkime hızı $V_{\max}$'ın yüzde kaçına eşittir?  
   *İpucu:* $v = V_{\max} K_m / (K_m + K_m)$ sadeleştirmesini yapın.
2. Büyük ölçekli ($50\;\text{m}^3$) bir biyoreaktörde ısı uzaklaştırma probleminin neden laboratuvar ölçeğinden ($1\;\text{L}$) çok daha zor olduğunu geometriyle açıklayınız.  
   *İpucu:* Silindirin yüzey alanı/hacim ($A/V \propto 1/L$) oranının ölçekle nasıl küçüldüğünü inceleyin.
3. Sıvı fazdaki çözünmüş oksijen ($C_L$) kritik eşiğin altına düşerse fakültatif anaerob mikroorganizmalarda ürün profili nasıl değişebilir?  
   *İpucu:* Aerobik solunum yerine etanol/laktat fermantasyonuna geçişi tartışın.
4. Sabit bir enzim katalizörünün $K_m$ değerinin küçük olması substrata olan ilgisi (afinitesi) hakkında ne söyler?  
   *İpucu:* Yarı maksimum hıza ulaşmak için ne kadar düşük substrat derişimi gerektiğini yorumlayın.
5. CIP/SIP sistemlerinin gıda ve ilaç biyoreaktörlerinde manuel temizliğe kıyasla sağladığı iki temel mühendislik avantajı nedir?  
   *İpucu:* Validasyon/tekrarlanabilirlik ve kontaminasyon/operatör güvenliğini belirtin.

---

## Kaynakça

1. Shuler, M. L., Kargi, F., & DeLisa, M. (2017). *Bioprocess Engineering: Basic Concepts* (3rd ed.). Pearson.
2. Doran, P. M. (2013). *Bioprocess Engineering Principles* (2nd ed.). Academic Press.
3. Bird, R. B., Stewart, W. E., & Lightfoot, E. N. (2007). *Transport Phenomena* (2nd ed.). Wiley.
4. Fogler, H. S. (2016). *Elements of Chemical Reaction Engineering* (5th ed.). Prentice Hall.
5. Sinnott, R., & Towler, G. (2020). *Chemical Engineering Design* (6th ed.). Butterworth-Heinemann.
