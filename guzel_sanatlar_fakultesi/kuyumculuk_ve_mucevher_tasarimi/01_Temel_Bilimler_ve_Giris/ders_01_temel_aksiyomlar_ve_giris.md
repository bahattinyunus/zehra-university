[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Kuyumculuk ve Mücevher Tasarımı: Temel Aksiyomlar ve Kuramsal Giriş
### *Kuyumculuk ve Mücevher Tasarımı · Kademe 01 Ders ve Uygulama Modülü*

> *“İyi tasarım olabildiğince az tasarımdır; biçim, işlev ve duygunun dürüst dengesidir.” — **Dieter Rams***

**Kuyumculuk ve Mücevher Tasarımı**; değerli metallerin (altın, gümüş, platin), değerli ve yarı değerli taşların metalürji, gemoloji, ergonomi ve çağdaş sanat/tasarım ilkeleriyle insan bedenine yönelik mikro-mimari nesnelere dönüştürüldüğü disiplindir. Bir yüzük veya kolye yalnızca parlak bir yatırım nesnesi ya da statü simgesi değildir; milimetrenin onda biri toleransla çözülmüş yapısal bir kilit mekanizması, insan derisiyle temas eden biyouyumlu bir yüzey ve ışığın kırılmasını yöneten optik bir heykeldir. Bu modül, Kademe 02–04 arasındaki sadekarlık, mıhlama, mum modelleme, CAD/CAM mücevher tasarımı ve gemoloji derslerinin aksiyomatik temelini oluşturur.

---

## 1. Epistemik Çekirdek İlkeler

Kuyumculuk ve mücevher tasarımının birinci çekirdek ilkesi **işlev, estetik ve tektonik bütünlüktür**. Bir takı parçasının tasarım kararı; taşın güvenle tutulmasını (*tırnak/kasa dayanımı*), kullanıcının cildini çizmemesini, ağırlık merkezinin dönmemesini (ergonomi) ve değerli metalin optik-mekanik özelliklerinin dürüstçe kullanılmasını birlikte çözer. İkinci ilke **iteratif eskiz, maket ve stüdyo kritiği döngüsüdür**: pahalı bir altın alaşımını kesmeden veya döküme göndermeden önce fikir; 2B teknik çizimde, balmumu/reçine modelde veya pirinç/bakır prototipte denenerek jüri kritiğinden geçirilir. Üçüncü ilke **sürdürülebilirlik, etik tedarik ve insan ölçeğidir**: geri dönüştürülmüş metal kullanımı, çatışmasız (*conflict-free*) taş izlenebilirliği, nikel/kadmiyum gibi alerjen ve toksik alaşımlardan kaçınma ve parmak/bilek/boyun ergonomisi tasarımın başlangıcına yerleştirilir.

<!-- uaos:gorsel -->
![Kuyumculuk](../../../assets/lessons/goldsmith.webp)

> **🔎 Kavram Odağı · Kuyumculuk** — Kuyumculuk, altın başta olmak üzere değerli metal ve taşların işlenerek takı ve yatırım aracı olarak kullanılan (devlet altınları gibi) eserlere (kuyum) dönüştürülmesi sanatıdır. Bu eserlerin ticareti de kuyumculuk olarak adlandırılır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Kuyumculuk)
>
> *Görsel: Kamal-ol-molk · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Goldworker_in_Baghdad.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### Altın Oran, Vitruvius Üçlüsü ve Mikron/Milimetre Disiplini

Küçük ölçekli bir mücevher parçasında 0.2 mm'lik bir oran sapması bile görsel dengeyi ve mekanik güvenliği bozar. Tasarımda taş-taşıyıcı oranları **altın oran ve modüler ölçek** ile kurgulanabilir:

$$\varphi = \frac{1 + \sqrt{5}}{2} \approx 1.618$$

**Vitruvius üçlüsü** mücevheratın üç temel denetim kapısıdır: *sağlamlık* (**firmitas** — taş yuvasının darbelere direnci, lehim sağlamlığı, menteşe ömrü), *işlevsellik* (**utilitas** — kolay takıp çıkarma, kıyafete takılmama, dengeli ağırlık dağılımı) ve *estetik* (**venustas** — ışık yansıması, yüzey bitimi, kültürel anlam). Dijital kataloglar, müze etiketleri ve sunum paftalarında ise **WCAG 4.5:1 kontrast ilkesi** görsel okunabilirlik standardını belirler.

### Metalurjik Saflık (Ayar / Milyem) ve Taş Optiği (Snell Yasası)

Saf altın (24 ayar / 999 milyem) günlük takı için fazla yumuşaktır; bu nedenle gümüş, bakır, paladyum veya çinko ile alaşımlanarak hem mekanik sertlik hem de renk (sarı, pembe, beyaz) ayarlanır. Kütlece altın oranı:

$$\text{Ayar (K)} = 24 \times \frac{m_{\text{Au}}}{m_{\text{top}}}, \qquad \text{Milyem} = 1000 \times \frac{m_{\text{Au}}}{m_{\text{top}}}$$

Değerli taşların “ateş” ve parlaklık etkisi ise **Snell kırılma yasası** ve **tam iç yansıma kritik açısına** dayanır: bir taşın kırılma indisi ($n$) ne kadar yüksekse kritik açısı ($\theta_c$) o kadar küçülür ve taş içine giren ışık dışarı kaçmadan geri yansır.

$$\sin(\theta_c) = \frac{1}{n}$$

| Değerli Taş | Mohs Sertliği | Kırılma İndisi ($n$) | Kritik Açı ($\theta_c$) | Günlük Takı / Mıhlama Notu |
| :--- | :--- | :--- | :--- | :--- |
| **Elmas** | 10 | 2.418 | $24.4^\circ$ | En yüksek parlaklık ve aşınma direnci; tırnak/pavé uygun |
| **Korindon (Yakut/Safir)** | 9 | 1.762–1.770 | $\approx 34.4^\circ$ | Günlük yüzük için ideal sertlik ve yüksek dayanım |
| **Zümrüt (Beril)** | 7.5–8 | 1.57–1.59 | $\approx 39.2^\circ$ | Doğal iç çatlakları nedeniyle koruyucu sıvamalı (*bezel*) yuva önerilir |
| **Kuvars (Ametist/Sitrin)** | 7 | 1.544–1.553 | $\approx 40.3^\circ$ | Geniş tasarım özgürlüğü; sert darbelere karşı kenar koruması gerekir |

### Özgül Ağırlık ile Mumdan Metale Döküm Dönüşümü

Kayıp mum (*lost-wax*) döküm tekniğinde, hazırlanan mum modelin tartılmasıyla dökümde gerekecek metal kütlesi önceden hesaplanır (yolluk/besleyici payı eklenecek şekilde):

$$m_{\text{metal}} = m_{\text{mum}} \times \frac{\rho_{\text{metal}}}{\rho_{\text{mum}}}$$

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["Araştırma, Trend &\nTaş/Metal Seçimi"] --> B["Eskiz, Teknik Çizim\n& Ayar/Ağırlık Hesabı"]
    B --> C["Mum / CAD Prototip &\nErgonomi Testi"]
    C --> D["Stüdyo Kritiği\n(Vitruvius & Jüri)"]
    D --> E["Döküm, Lehim, Mıhlama\n& Yüzey Bitimi"]
    E -->|"Sergi, Sertifika & Portfolyo"| A
```

---

## 4. Adım Adım Çözümlü Örnek: 14 Ayar Altın Tektaş Yüzük İçin Döküm Kütlesi ve Ayar Doğrulaması

**Senaryo:** Tasarım öğrencisi, CAD/mum modelleme yöntemiyle ürettiği bir tektaş yüzük gövdesinin mum ağırlığını **$m_{\text{mum}} = 0.38\ \mathrm{g}$** olarak ölçmüştür (mum yoğunluğu $\rho_{\text{mum}} = 0.96\ \mathrm{g/cm^3}$). Yüzük **14 ayar (585 milyem) sarı altın** alaşımından ($\rho_{14\mathrm{K}} \approx 13.07\ \mathrm{g/cm^3}$) dökülecektir. Ayrıca atölye elinde 24 ayar has altın bulunduğuna göre tam olarak 14 ayar alaşım elde etmek için gerekli has altın ve katkı (gümüş+bakır) miktarları da doğrulanacaktır.

**Adım 1 — Yüzük Gövdesinin Net Metal Kütlesinin Hesabı:**

$$m_{14\mathrm{K}} = 0.38 \times \frac{13.07}{0.96} \approx 0.38 \times 13.615 \approx 5.17\ \mathrm{g}$$

Döküm ağacındaki yolluk (*sprue*) ve basınç besleyici için yaklaşık %40–50 ek metal (yaklaşık $2.5\ \mathrm{g}$) hesaplandığında potaya en az **$7.7\ \mathrm{g}$** 14 ayar alaşım konması gerekir.

**Adım 2 — 14 Ayar Alaşım Reçetesinin Hazırlanması (Toplam 8.0 g için):**
14 ayar, $14 / 24 = 0.5833$ (ticari standartta 585 milyem) altın demektir:
- Gerekli has altın (999 milyem): $8.0 \times 0.585 = \mathbf{4.68\ \mathrm{g}}$
- Gerekli katkı alaşımı (gümüş/bakır karışımı): $8.0 - 4.68 = \mathbf{3.32\ \mathrm{g}}$

**Adım 3 — Birim ve Mekanik Doğrulama:**
Yoğunluklar aynı birimde ($\mathrm{g/cm^3}$) olduğundan oran birimsizdir ve sonuç doğrudan **gram** verir. Dökümden sonra tesviye ve cila aşamasında ortalama %6–10 yüzey fire kaybı beklenir; dolayısıyla bitmiş yüzüğün yaklaşık $4.7\text{–}4.9\ \mathrm{g}$ bandında olması öngörülür. Ayrıca merkeze yerleştirilecek taşın yüksekliği, eldiven/kumaşa takılmaması için konforlu bir profil içinde ve en az 4 dengeli tırnakla (*prong*) sabitlenerek jüri kontrolüne sunulur.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **Yanılgı 1: “24 ayar (saf) altın en değerli olduğu için her takıda kullanılması en doğrusudur.”** Saf altın Mohs ve Vickers sertliği açısından çok yumuşaktır; taş tırnakları hızla esner, taşın düşme riski artar. Bu yüzden taşlı takılarda genellikle 14K veya 18K alaşımlar (veya platin) tercih edilir.
- **Yanılgı 2: “CAD/3B yazıcı kullanmak geleneksel kuyumculuk ustalığını gereksiz kılar.”** Dijital tasarım karmaşık simetrileri ve hızlı iterasyonu mümkün kılar; ancak döküm sonrası temizleme, tesviye, kaynak/lehim, hassas mıhlama ve yüzey parlatma hâlâ derin el becerisi ve malzeme bilgisi ister.
- **Yanılgı 3: “Bir taşın yüksekliği ve büyüklüğü her zaman maksimum parlaklık sağlar.”** Kesim açıları kritik açı ($\theta_c$) geometrisine uymuyorsa (aşırı sığ veya aşırı derin külah) ışık taşın altından kaçar (*windowing / extinction*) ve büyük taş bile sönük görünür.
- **Yanılgı 4: “Takının maliyeti yalnızca gramajıdır.”** Özgün tasarım değeri, işçilik, taş kalitesi, sertifikasyon ve etik tedarik zinciri, metalin ham hurda ağırlığının çok üzerinde bir kültürel ve ekonomik değer üretir.

---

## 6. Uygulama Görevleri ve Öz Değerlendirme Soruları

### Kademe 01 Uygulama Görevleri

1. **Kavram Haritası:** *Kuyumculuk ve Mücevher Tasarımı* için en az 12 temel kavramı (ayar/milyem, Snell yasası, kritik açı, Mohs sertliği, kayıp mum dökümü, tırnak/sıvama mıhlama, ergonomi, geri dönüştürülmüş metal, Vitruvius üçlüsü, vb.) neden-sonuç oklarıyla görselleştirin.
2. **Döküm Problemi:** Mum ağırlığı $0.55\ \mathrm{g}$ ($\rho_{\text{mum}} = 0.96\ \mathrm{g/cm^3}$) olan bir kolye ucunun 925 ayar gümüş ($\rho \approx 10.36\ \mathrm{g/cm^3}$) döküm ağırlığını hesaplayın ve yolluk payı ekleyin.
3. **Gemoloji ve Yuva Eşleştirmesi:** Zümrüt ve safir için neden farklı mıhlama yuvası (*bezel* vs. *prong*) tercih edildiğini sertlik ve inklüzyon özellikleriyle açıklayın.
4. **Literatür Özeti:** Aşağıdaki kanonik kaynaklardan seçtiğiniz bir bölümü okuyup 300 kelimelik eleştirel özet hazırlayın.

### Öz Değerlendirme Soruları

1. Elmasın kırılma indisinin ($n = 2.418$) kuvarsa ($n = 1.544$) kıyasla yüksek olması kritik açıyı ve taş parlaklığını nasıl değiştirir? *(İpucu: $\sin\theta_c = 1/n$ bağıntısında $n$ arttıkça $\theta_c$'nin küçülmesini ve tam iç yansımayı açıklayın.)*
2. 10 gramlık **18 ayar (750 milyem)** sarı altın alaşımı hazırlamak için kaç gram has altın ve kaç gram katkı metali gerekir? *(İpucu: $10 \times 0.750$ hesabını kullanın.)*
3. Günlük kullanım için tasarlanan bir yüzükte Vitruvius'un *utilitas* (işlevsellik) ilkesini ihlal eden üç somut tasarım hatası sayın. *(İpucu: Keskin kenar, kıyafete takılan yüksek tırnak, dengesiz üst ağırlık nedeniyle parmakta dönme.)*
4. Kuyumculukta sürdürülebilirlik ve insan sağlığı açısından *nikel/kadmiyum kontrolü* ile *izlenebilir taş tedariki* neden zorunludur? *(İpucu: Alerjik kontakt dermatit, toksisite ve etik/çevresel madencilik etkileri.)*
5. Kayıp mum dökümünde mumdan metale geçişte yolluk (*sprue*) payını hesaba katmamak döküm sırasında hangi fiziksel kusura yol açar? *(İpucu: Katılaşma büzülmesi nedeniyle eksik dolum ve gözeneklilik.)*

---

## Kaynakça

- Albers, J. (2013). *Interaction of Color* (50th anniversary ed.). Yale University Press.
- Ching, F. D. K. (2014). *Architecture: Form, Space, and Order* (4th ed.). Wiley.
- Gombrich, E. H. (1995). *The Story of Art* (16th ed.). Phaidon Press.
- Norman, D. A. (2013). *The Design of Everyday Things* (Revised ed.). Basic Books.
- Untracht, O. (2011). *Jewelry Concepts & Technology*. Hale / Doubleday.
- Schumann, W. (2013). *Gemstones of the World* (5th ed.). Sterling Publishing.
