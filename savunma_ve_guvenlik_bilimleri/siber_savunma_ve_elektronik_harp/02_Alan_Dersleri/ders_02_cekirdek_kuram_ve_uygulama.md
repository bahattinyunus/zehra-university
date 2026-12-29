[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📡 Sinyal İşleme, Bilişsel EW ve Taktik Siber Savunma Sistemleri

### *Siber Savunma ve Elektronik Harp · Kademe 02 Ders ve Uygulama Modülü*

> *“Modern radar ve siber savunma mühendisliği, gürültünün içinden mikro-saniyelik örüntüleri gerçek zamanlı çıkarabilme sanatıdır.”* — **Mark A. Richards**

Bu modül, **Elektronik Harp (EW)**, **Sayısal Radar Sinyal İşleme** ve **Taktik Siber Savunma** alanlarını tek bir elektromanyetik-siber harekât (*CEMA — Cyber Electromagnetic Activities*) mimarisi altında birleştirir. Kademe 01'de öğrenilen temel olasılık, sinyal-sistem ve ağ güvenliği aksiyomları burada yüksek hızlı sayısal alıcılar (SDR/FPGA), darbe sıkıştırma, pasif yayıcı sınıflandırma (ESM), elektronik korunma (EP) ve taktik endüstriyel kontrol sistemlerinin (ICS) savunmasına uygulanır.

Çağdaş savunma ortamında spektrum ve siber uzay birbirinden kopuk iki alan değildir: Bir radarın görev kontrol yazılımı Ethernet/IP tabanlı ağlarda çalışır, bir insansız hava aracının komuta bağı RF katmanında aldatma/karıştırmaya maruz kalırken yer kontrol istasyonu siber saldırı riski taşır. Bu nedenle mühendislik yaklaşımı, anten ucundan (LNA) uygulama katmanı anomali tespitine (Zeek/Suricata/SIEM) kadar uçtan uca savunma ve farkındalık sağlamalıdır.

---

## 1. Haftalık Çekirdek Müfredat Planı (14 Hafta)

| Hafta | Ana Konu | Çekirdek Teknik İçerik | Laboratuvar / Çıktı |
| :---: | :--- | :--- | :--- |
| **1–2** | Sayısal Alıcı Mimarisi | I/Q örnekleme, Nyquist-Shannon, ADC dinamik aralığı (SFDR/ENOB), kanalizasyon | SDR ile I/Q spektrum yakalama ve SNR ölçümü |
| **3–4** | Radar Darbe Sıkıştırma | LFM Chirp, matched filter, Barker/Frank kodları, belirsizlik fonksiyonu | Python/NumPy ile Chirp sıkıştırma ve yan lob analizi |
| **5–6** | Pasif ESM & Yön Bulma | TDOA, FDOA, AoA interferometri, PDW (Pulse Descriptor Word) kümeleme | Çoklu yayıcı PDW ayrıştırma ve sınıflandırma |
| **7–8** | Elektronik Taarruz Modellemesi | RGPO/VGPO menzil-hız kapısı çekme kuramı, DRFM faz nicemleme etkileri | Savunma testi amaçlı DRFM sahte yankı simülasyonu |
| **9–10** | Elektronik Korunma (EP) | Uyarlamalı hüzmeleme (MVDR), yan lob söndürme (SLC), CA/OS-CFAR tespiti | CA-CFAR eşikleme ve sahte alarm ($P_{fa}$) ayarı |
| **11–12** | Taktik Ağ & ICS Savunması | Zero-Trust taktik ağlar, RF-to-Cyber arayüz güvenliği, firmware bütünlüğü | Zeek/Suricata ile protokol anomali tespiti |
| **13–14** | Çoklu Sensör Füzyonu | Kalman/IMM hedef takibi, elektronik muharebe düzeni (EOB) güncellemesi | Birleşik savunmacı CEMA senaryo tatbikatı |

<!-- uaos:gorsel -->
![Siber savaş](../../../assets/lessons/cyberwarfare.webp)

> **🔎 Kavram Odağı · Siber savaş** — Siber savaş, bir devletin, başka bir devletin bilgisayar sistemlerine veya ağlarına hasar vermek ya da kesinti yaratmak üzere gerçekleştirilen sızma faaliyetleridir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Siber_sava%C5%9F)
>
> *Görsel: U.S. Army Cyber Command · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Cyber_support_to_1st_Cavalry_Division_at_National_Training_Center_(47019434371).jpg)*
<!-- /uaos:gorsel -->

---

## 2. Kuramsal İlişkiler ve Sistem Mimarisi

### 2.1 Doğrusal Frekans Modülasyonlu (LFM) Darbe Sıkıştırma

Klasik darbeli radarlarda uzun menzil (yüksek ortalama enerji $\propto \tau$) ile ince menzil çözünürlüğü ($\Delta R = c / 2B$) birbiriyle çelişir. LFM (*chirp*) darbe sıkıştırma bu ikilemi, darbe süresi $\tau$ içinde frekansı $B$ bant genişliğinde doğrusal tarayarak çözer:

$$s(t) = \operatorname{rect}\left(\frac{t}{\tau}\right) \exp\left(j\pi \frac{B}{\tau} t^2\right), \qquad G_{pc} = B \cdot \tau, \qquad \Delta R = \frac{c}{2B}$$

Örneğin $\tau = 4\ \mu\text{s}$ ve $B = 20\text{ MHz}$ seçildiğinde zaman-bant çarpımı (işleme kazancı) $G_{pc} = 80$ ($\approx 19\text{ dB}$) olur ve teorik menzil çözünürlüğü $\Delta R = 3 \times 10^8 / (2 \times 20 \times 10^6) = 7{,}5\text{ m}$ değerine iner.

### 2.2 Sayısal Alıcı Dinamik Aralığı ve CFAR Eşikleme

Geniş bantlı EW alıcılarında çok güçlü bir yakın dost/düşman yayıcı ile çok zayıf uzak bir sinyalin aynı anda yakalanabilmesi ADC'nin etkin bit sayısına ($ENOB$) bağlıdır:

$$SNR_{\text{ideal}} \approx 6{,}02 \cdot ENOB + 1{,}76\text{ dB}$$

Sabit eşikli tespit gürültü seviyesi değiştiğinde ya körleşir ya da sahte alarma boğulur. **Hücre Ortalamalı Sabit Sahte Alarm Oranı (CA-CFAR)** algoritması, incelenen hücrenin sağ ve solundaki $N$ referans hücresinin gücünü ortalayarak dinamik eşik üretir:

$$T = \alpha \cdot \hat{P}_n, \qquad \alpha = N \left(P_{fa}^{-1/N} - 1\right)$$

### 2.3 EW–Siber Savunma Sinyal İşleme Zinciri

```mermaid
flowchart LR
    RF["RF Giriş\n(X-Bant Anten)"] --> LNA["Düşük Gürültülü\nYükselteç (LNA)"]
    LNA --> MIX["I/Q Karıştırıcı &\nYüksek Hızlı ADC"]
    MIX --> FPGA["FPGA Kanalizer &\nPDW Çıkarıcı"]
    FPGA --> ESM["Bilişsel Sınıflandırıcı\n(ELINT Kütüphanesi)"]
    ESM --> EP["Elektronik Korunma (EP)\n(CA-CFAR, MVDR, Anomali)"]
    EP --> SOC["Taktik SOC / CEMA\n(Zeek, Suricata, Zero-Trust)"]
```

---

## 3. Sayısal EW Teknikleri ve Karşı Önlemler Karşılaştırması

| Tehdit / Etki Türü | Fiziksel / Dijital Mekanizma | Tespit İpucu (ESM / EP) | Savunmacı Karşı Önlem |
| :--- | :--- | :--- | :--- |
| **Gürültü Karıştırma (Noise Jamming)** | Alıcı taban gürültüsünü geniş veya dar bantta yükseltme | Ani gürültü tabanı sıçraması, düşen SNR | Frekans atlama (FHSS), uyarlamalı hüzme sıfırlama (MVDR), yan lob söndürme |
| **Menzil Kapısı Çekme (RGPO)** | Gecikmeli ve yüksek kazançlı DRFM yankısıyla takip kapısını kaydırma | Fiziksel olmayan ivme, J/S oranında ani değişim, öncü/artçı çift darbe | Lider kenar takibi (leading-edge), kinematik Kalman filtresi kontrolü |
| **Bozulmuş GPS / GNSS (Spoofing)** | Gerçek uydudan güçlü sahte zaman/konum yayını | Taşıyıcı/gürültü ($C/N_0$) sıçraması, saat kayması, çoklu anten AoA uyuşmazlığı | INS/ataletsel seyir füzyonu, çok bantlı CRPA anten, kriptolu sinyaller |
| **Taktik Ağ / Firmware Sızması** | Bakım portu, RF köprüsü veya tedarik zinciri üzerinden zararlı kod | Olağandışı doğu-batı ağ trafiği, hash uyuşmazlığı | Zero-Trust segmentasyon, güvenli önyükleme (Secure Boot), pasif IDS |

---

## 4. Sayısal Laboratuvar: LFM Chirp Darbe Sıkıştırma ve DRFM Sahte Hedef Doğrulaması

Aşağıdaki Python betiği; gerçek bir hedef yankısı ile yüksek kazançlı, 45 örnek geciktirilmiş bir sahte hedef (RGPO modeli) sinyalinin eşleşmiş süzgeç (*matched filter*) çıktısını ve teorik işleme kazancını doğrular:

```python
import numpy as np

np.random.seed(42)
fs = 100e6
tau = 4e-6
B = 20e6
t = np.arange(-tau / 2, tau / 2, 1 / fs)
chirp = np.exp(1j * np.pi * (B / tau) * t**2)

rx = 0.08 * (np.random.randn(600) + 1j * np.random.randn(600))
rx[120:120 + len(chirp)] += 1.0 * chirp
rx[165:165 + len(chirp)] += 1.3 * chirp * np.exp(1j * 0.4)

mf_out = np.abs(np.correlate(rx, chirp, mode="valid"))
peak_indices = np.argsort(mf_out)[-2:][::-1]

c = 3e8
range_res = c / (2 * B)
sample_dist = c / (2 * fs)
delta_r = abs(int(peak_indices[0]) - int(peak_indices[1])) * sample_dist

print(f"Darbe sıkıştırma kazancı (B*tau): {B * tau:.1f} ({10 * np.log10(B * tau):.1f} dB)")
print(f"Teorik menzil çözünürlüğü (c/2B): {range_res:.2f} m")
print(f"Tespit edilen iki baskın örnek indisi: {sorted(int(i) for i in peak_indices)}")
print(f"İki yankı arası menzil farkı: {delta_r:.2f} m")
```

**Çıktının Mühendislik Yorumu:**
- $B \cdot \tau = 80$ ile yaklaşık **19,0 dB** sinyal kazancı elde edilir; ham sinyalde gürültüye yakın zayıf yankılar belirgin sivri tepelere dönüşür.
- $f_s = 100\text{ MHz}$ örneklemede bir örneğin temsil ettiği çift yönlü menzil adımı $c / (2f_s) = 1{,}5\text{ m}$'dir; 45 örneklik gecikme **$67{,}5\text{ m}$** mesafe farkı üretir.
- Savunmacı **EP katmanı**, 120. indisteki gerçek hedefi 165. indisteki yüksek genlikli sahte yankıdan ayırt etmek için *lider kenar tespiti*, faz tutarlılığı kontrolü ve çoklu darbe (Doppler) tutarlılık süzgecini birlikte çalıştırır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **"Sadece yüksek ADC bit sayısı tüm güçlü karıştırmayı önler" yanılgısı:** Analog ön katta (LNA/karıştırıcı) güçlü bir engelleyici sinyal doygunluk (*saturation / compression*) yaratırsa ADC ne kadar yüksek bitli olursa olsun bilgi geri döndürülemez biçimde bozulur. RF filtreleme ve otomatik kazanç kontrolü (AGC) şarttır.
2. **"CFAR eşikleme her zaman hedefi güvenilir tespit eder" hatası:** Çok yakın aralıklı iki hedefin veya darbe sıkıştırma yan loblarının referans penceresine girmesi (*masking effect*) eşiği yapay olarak yükseltir ve zayıf gerçek hedefin kaçırılmasına yol açar. Bu durumda **OS-CFAR** (*Ordered Statistic*) tercih edilir.
3. **"Hava boşluklu (air-gapped) taktik sistemler siber saldırıya tamamen kapalıdır" yanılgısı:** Bakım dizüstü bilgisayarları, USB bellekler, yazılım güncellemeleri ve hatta RF/GPS arayüzleri taktik ağlara dolaylı siber köprüler oluşturabilir.
4. **Tepe gücü ile ortalama gücü karıştırmak:** LFM darbe sıkıştırma radarın algılama performansını ortalama enerjiye ($P_{\text{tepe}} \cdot \tau$) taşır; düşük tepe güçlü (LPI) radarlar bu sayede pasif ESM alıcılarına yakalanmadan çalışabilir.

---

## 6. Öz Değerlendirme Soruları

1. $\tau = 10\ \mu\text{s}$ ve $B = 50\text{ MHz}$ olan bir LFM chirp darbesinin teorik işleme kazancını (dB) ve menzil çözünürlüğünü (m) hesaplayın.
   - *İpucu:* $G_{pc} = B \cdot \tau$ ve $\Delta R = c / (2B)$ bağıntılarını doğrudan uygulayın.
2. 12 bitlik ideal bir ADC'nin teorik maksimum SNR değeri yaklaşık kaç dB'dir? Gerçek dünyada *ENOB* değerinin neden 12'den küçük olduğunu açıklayın.
   - *İpucu:* $6{,}02N + 1{,}76$ formülünü kullanın; termal gürültü, saat titreşimi (jitter) ve harmonik bozulmayı belirtin.
3. Yakın menzilde iki hedef aynı anda bulunduğunda CA-CFAR'ın neden zayıf olanı gizleyebildiğini (*masking*) ve OS-CFAR'ın bu sorunu nasıl çözdüğünü açıklayın.
   - *İpucu:* Aritmetik ortalama ile sıralı medyan/yüzdelik kestiriminin aykırı değerlere (outlier) hassasiyetini karşılaştırın.
4. Bir DRFM sahte yankısı gerçek hedefe kıyasla hangi fiziksel veya istatistiksel ipuçlarını (EP açısından) açığa çıkarabilir?
   - *İpucu:* Faz nicemleme yan lobları, minimum gecikme sınırı ve gerçekçi olmayan kinematik ivmeyi değerlendirin.
5. RF katmanından gelen bir anomali bilgisinin taktik SOC/SIEM platformuyla (ör. Zeek/Suricata) korele edilmesi neden tekil izlemeye göre üstündür?
   - *İpucu:* Eş zamanlı karıştırma + ağ sızma gibi karma (*CEMA*) olaylarda kök neden tespiti ve yanlış alarm azaltımını düşünün.

---

## Kaynakça

- **Mark A. Richards** (2022). *Fundamentals of Radar Signal Processing* (3. baskı). McGraw-Hill.
- **Andrea De Martino** (2018). *Introduction to Modern EW Systems* (2. baskı). Artech House.
- **Phillip E. Pace** (2009). *Detecting and Classifying Low Probability of Intercept Radar* (2. baskı). Artech House.
- **Merrill I. Skolnik** (2008). *Radar Handbook* (3. baskı). McGraw-Hill.
- **NIST** (2023). *SP 800-82 Rev. 3: Guide to Operational Technology (OT) Security*. National Institute of Standards and Technology.
- **U.S. Army** (2021). *FM 3-12: Cyberspace Operations and Electromagnetic Warfare*.
