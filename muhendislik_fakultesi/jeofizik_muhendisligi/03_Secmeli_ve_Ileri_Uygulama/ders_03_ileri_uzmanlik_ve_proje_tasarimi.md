[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Jeofizik Mühendisliği: İleri Uzmanlık ve Proje Tasarımı
### *Jeofizik Mühendisliği · Kademe 03 Ders ve Uygulama Modülü*

> *“İleri jeofizik tasarım, yeraltından tek bir ‘en güzel renkli’ kesit üretmek değil; belirsizliği nicelleştiren, kuyu ve jeolojiyle doğrulanan karar destek modeli kurmaktır.”*

Bu modül, **Kademe 00–02** kapsamında elastik dalga teorisi, sinyal işleme, potansiyel alanlar ve elektrik/elektromanyetik yöntemleri tamamlayan öğrencinin **Jeofizik Mühendisliği** alanında gerçek saha kısıtları, ters çözüm düzenlileştirmesi ve mevzuat standartları (ör. **TBDY-2018**) altında uçtan uca bir araştırma ve tasarım projesi yürütmesini sağlar.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Mühendislik Sismolojisi & Zemin Dinamiği** | MASW, mikrotremor (HVSR), $V_{s30}$ sınıflandırması, sismik tehlike (PSHA) ve zemin büyütmesi | TBDY-2018 uyumlu yerel zemin & spektrum raporu |
| **Uygulamalı Sismik & Rezervuar** | Çok kanallı sismik yansıma veri işleme (NMO, migrasyon), AVO ve tam dalga şekli ters çözümü (FWI) | Yeniden üretilebilir sismik işleme akışı ve yorum kesiti |
| **Elektrik, EM & Jeotermal Keşif** | 2B/3B ERT/IP tomografisi, Manyetotellürik (MT) ve geçici elektromanyetik (TEM) derinlik modellemesi | Çok yöntemli (joint) jeotermal/akifer modeli |
| **Potansiyel Alan & Aktif Tektonik** | Gravite/manyetik anomali ayrımı, analitik sinyal, Euler dekonvolüsyonu ve mikro-sismik izleme | Kuyu ve GPS destekli 3B yapısal yoğunluk/fay modeli |

---

## 2. Ters Çözüm (Inversion) ve Tasarım Doğrulama Çerçevesi

Jeofizik ters problemlerin çoğu Hadamard anlamında **kötü koşullu (ill-posed)** olduğundan, ham veriye mükemmel uyan ($\|\mathbf{d} - G\mathbf{m}\|_2 \to 0$) modeller genellikle gürültüyü büyüten fiziksel açıdan anlamsız salınımlar içerir. Bu nedenle **Tikhonov düzenlileştirmesi** uygulanarak veri uyumu ile model pürüzsüzlüğü dengelenir:

$$\Phi(\mathbf{m}) = \|\mathbf{W}_d (\mathbf{d}_{\text{göz}} - G\mathbf{m})\|_2^2 + \lambda \, \|\mathbf{W}_m (\mathbf{m} - \mathbf{m}_{\text{ref}})\|_2^2$$

Burada $\mathbf{W}_d$ ölçüm hata standart sapmalarına göre ağırlıklandırma matrisi, $G$ ileri modelleme operatörü, $\mathbf{W}_m$ pürüzsüzlük veya jeolojik referans kısıt matrisi ve $\lambda$ düzenlileştirme parametresidir (L-eğrisi veya Morozov uyuşmazlık ilkesi ile seçilir).

| Boyut | Temel Soru | Doğrulama Yöntemi |
| :--- | :--- | :--- |
| **Çözünürlük & Duyarlılık** | Hedef yapı arazi geometrisiyle gerçekten çözümlenebiliyor mu? | Checkerboard testi, duyarlılık matrisi, sentetik ileri model |
| **Belirsizlik & Risk** | Alternatif jeolojik modeller aynı veriyi açıklıyor mu? | Eşdeğerlik analizi, posterior kovaryans, MCMC örneklemesi |
| **Maliyet & Saha Lojistiği** | Hat uzunluğu, örnekleme aralığı ve ekipman bütçesi optimal mi? | Nyquist ($dx, dt$) kısıtı, penetrasyon derinliği vs. bütçe tablosu |
| **Standart & Etik** | Raporlama yönetmeliğe ve veri gizliliğine/arazi izinlerine uygun mu? | TBDY-2018, Eurocode 8, çevre/kültür varlığı izin kontrolü |

---

## 3. Uygulamalı Proje Geliştirme Aşamaları

```mermaid
flowchart LR
    A["1. Hedef & Ön Bilgi Sentezi"] --> B["2. Sentetik İleri Model & Serim Tasarımı"]
    B --> C["3. Saha Ölçümü & QC (SNR / Frekans)"]
    C --> D["4. Veri İşleme & Düzenlileştirilmiş Ters Çözüm"]
    D --> E["5. Entegrasyon, Belirsizlik & Final Rapor"]
```

1. **Kapsam ve Ön Model (Hafta 1–2):** Saha jeolojisi, önceki sondaj kayıtları ve yasal gereksinimler derlenir; hedeflenen derinlik ve çözünürlük tanımlanır.
2. **Arazi Serim Tasarımı (Hafta 3–4):** Alışkanlık yerine fiziksel hesaba dayalı tasarım yapılır: uzaysal örnekleme (aliasing önleme), minimum/maksimum ofset, kaynak enerjisi ve yığma (stack) sayısı belirlenir.
3. **Veri Toplama ve İşleme (Hafta 5–9):** Kalite kontrolü (QC) yapılmış veri üzerinde bant geçiren filtre, $f\text{–}k$ gürültü bastırma, statik düzeltme ve ilk varış veya dispersiyon analizi yürütülür.
4. **Ters Çözüm ve Duyarlılık (Hafta 10–12):** Tekil model yerine kabul edilebilir veri hatası (RMS) içindeki alternatif modeller ve kuyu kalibrasyonları test edilir.
5. **Final Teslim ve Savunma (Hafta 13–14):** Ham/işlenmiş veri, yeniden üretilebilir betikler (`Python/ObsPy`, `pyGIMLi`, `Seismic Unix`), yorum kesitleri ve yönetici özeti sunulur.

---

## 4. Adım Adım Vaka Çalıştayı: MASW ve $V_{s30}$ Yerel Zemin Sınıfı Tasarımı

**Senaryo:** Yeni bir hastane yerleşkesi için **TBDY-2018** kapsamında yerel zemin sınıfının belirlenmesi gerekmektedir. 24 kanallı sismik serimde jeofon aralığı $dx = 2\;\text{m}$ seçilmiştir. Yapılan çok kanallı yüzey dalgası analizi (MASW) ters çözümü sonucunda ilk $30\;\text{m}$ için aşağıdaki 1B kayma dalgası hızı ($V_s$) tabakalanması elde edilmiştir:

- 1. Tabaka (Alüvyon dolgu): $h_1 = 4\;\text{m}$, $V_{s1} = 170\;\text{m/s}$
- 2. Tabaka (Yumuşak–orta kil): $h_2 = 11\;\text{m}$, $V_{s2} = 260\;\text{m/s}$
- 3. Tabaka (Sıkı kum–çakıl): $h_3 = 9\;\text{m}$, $V_{s3} = 420\;\text{m/s}$
- 4. Tabaka (Ayrışmış kireçtaşı): $h_4 = 6\;\text{m}$ (30 m sınırına kadar), $V_{s4} = 680\;\text{m/s}$

**Görev:** (a) $dx = 2\;\text{m}$ serim için maksimum takma adlanmasız (alias-free) dalga sayısını ($k_{\text{Nyq}}$) ve minimum dalga boyunu ($\lambda_{\min}$) belirleyiniz; (b) Harmonik ortalama üzerinden **$V_{s30}$** değerini hesaplayıp TBDY-2018 yerel zemin sınıfını belirleyiniz; (c) Tek başına $V_{s30}$ kullanımının hangi durumda yetersiz kalacağını eleştirel biçimde değerlendiriniz.

**Çözüm:**

1. **Adım — Nyquist Uzaysal Örnekleme Kontrolü:**
   $$\lambda_{\min} = 2 \, dx = 2 \times 2 = 4\;\text{m}, \qquad k_{\text{Nyq}} = \frac{1}{2 \, dx} = 0{,}25\;\text{m}^{-1}$$
   *Tasarım Yorumu:* Serim toplam uzunluğu $L = (24 - 1) \times 2 = 46\;\text{m}$ olduğundan pratik olarak en fazla $\lambda_{\max} \approx 45\text{–}60\;\text{m}$ dalga boyları güvenilir kaydedilir. Yüzey dalgası penetrasyon derinliği kabaca $\lambda_{\max}/2 \text{ ila } \lambda_{\max}/3$ civarındadır ($\approx 15\text{–}30\;\text{m}$). Dolayısıyla 30 m derinliği güvenle çözmek için serimi uzatmak (ör. $dx = 3\;\text{m}$ veya 48 kanal) ya da pasif mikrotremor (ReMi/SPAC) verisiyle birleştirmek gerekir.

2. **Adım — $V_{s30}$ Hesabı (Toplam Seyahat Süresi Ortalaması):**
   $V_{s30}$ aritmetik değil, **düşey S-dalgası seyahat süresine dayalı harmonik ortalamadır**:
   $$V_{s30} = \frac{30}{\sum_{i=1}^{N} \dfrac{h_i}{V_{si}}}$$
   Her tabakanın düşey geçiş süresi:
   - $t_1 = 4 / 170 = 0{,}02353\;\text{s}$
   - $t_2 = 11 / 260 = 0{,}04231\;\text{s}$
   - $t_3 = 9 / 420 = 0{,}02143\;\text{s}$
   - $t_4 = 6 / 680 = 0{,}00882\;\text{s}$
   Toplam kalınlık kontrolü: $4 + 11 + 9 + 6 = 30\;\text{m}$.
   Toplam düşey S-dalgası seyahat süresi:
   $$T_{30} = 0{,}02353 + 0{,}04231 + 0{,}02143 + 0{,}00882 = 0{,}09609\;\text{s}$$
   $$V_{s30} = \frac{30}{0{,}09609} \approx 312{,}2\;\text{m/s}$$

3. **Adım — TBDY-2018 Zemin Sınıfı:**
   TBDY-2018 sınıflamasında $180 < V_{s30} \le 360\;\text{m/s}$ aralığı **ZD** (Orta sıkı–sıkı kum, çakıl veya çok katı kil) sınıfına karşılık gelir.

4. **Adım — Kritik Eleştiri:**
   Eğer 30 m'nin altında $50\;\text{m}$ kalınlığında çok yumuşak alüvyon devam ediyorsa veya ilk 15 m'de keskin bir empedans kontrastı varsa, tek başına $V_{s30}$ yerel zemin hâkim periyodunu ($T_0 = 4H/V_s$) ve rezonans riskini tam yakalayamaz. Bu nedenle HVSR ($H/V$) spektral oran ölçümü ve saha özelinde 1B dinamik zemin tepki analizi projeye eklenmelidir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Yanılgı:** *"Ters çözüm algoritmasında RMS hatası en düşük olan model her zaman gerçeğe en yakın modeldir."*
   **Gerçek:** Aşırı uyum (overfitting) durumunda algoritma jeolojik yapıyı değil, rastgele gürültüyü modeller. Doğru durdurma ölçütü RMS'yi sıfıra indirmek değil, tahmini veri gürültü düzeyine ($\chi^2 \approx N$) yaklaştırmaktır.

2. **Yanılgı:** *"$V_{s30}$ hesaplanırken tabaka hızlarının kalınlık ağırlıklı aritmetik ortalaması alınabilir."*
   **Gerçek:** Aritmetik ortalama yüksek hızlı ince tabakaya aşırı ağırlık verir ve sismik dalganın yumuşak tabakada harcadığı uzun süreyi gizler. Bu nedenle yönetmelikler zorunlu olarak harmonik ortalama ($30 / \sum (h_i/V_{si})$) kullanır.

3. **Yanılgı:** *"Sadece yüksek çözünürlüklü 2B ERT profili derin bir fayın aktif olup olmadığını kanıtlar."*
   **Gerçek:** ERT sadece kayaç kırıklılığı, kil veya su varlığıyla ilişkili özdirenç süreksizliğini gösterir. Bir fayın **aktif** olduğu yalnızca paleosismolojik hendek, güncel depremsellik (mikro-sismik/katalog) ve GPS/InSAR deformasyon verisiyle doğrulanabilir.

4. **Yanılgı:** *"Tek bir standart filtre ayarı tüm saha kayıtlarında aynı başarıyla çalışır."*
   **Gerçek:** Kaynak türü, gürültü spektrumu (trafik, elektrik şebekesi 50 Hz, rüzgâr) ve hedef derinlik her sahada farklıdır; körlemesine dar bant filtre gerçek sinyali bozabilir veya yapay çınlama (ringing) üretebilir.

---

## 6. Önerilen İleri Araç Yığını ve Öz Değerlendirme Soruları

- **Sismoloji & Dalga Analizi:** `ObsPy`, `Seismic Unix`, `Madagascar`, `Geopsy (MASW/HVSR)`
- **ERT / EM & Potansiyel Alan:** `pyGIMLi`, `SimPEG`, `RES2DINV`, `GMT (Generic Mapping Tools)`
- **CBS & Veri İşleme:** `QGIS`, `Python (NumPy/SciPy/Matplotlib)`, `Git`

**Öz Değerlendirme Soruları:**

1. **Soru:** Yukarıdaki MASW vaka analizinde $V_{s30}$ değeri harmonik değil de aritmetik ortalamayla hesaplanırsa yaklaşık kaç m/s çıkar ve hangi yanlış zemin sınıfına (ZC mi ZD mi) düşülmesine yol açardı?
   *İpucu:* $(4\cdot170 + 11\cdot260 + 9\cdot420 + 6\cdot680)/30$ değerini $360\;\text{m/s}$ eşiğiyle kıyaslayın.

2. **Soru:** Tikhonov düzenlileştirmesinde $\lambda$ parametresi aşırı büyük seçilirse elde edilen 2B ERT kesiti nasıl görünür?
   *İpucu:* Veri uyum terimiyle pürüzsüzlük teriminin dengesini düşünün.

3. **Soru:** Bir sismik kırılma/MASW profilinin ortasında 50 Hz şebeke gürültüsü baskınsa nasıl bir sayısal filtre uygularsınız ve faz kaymasını önlemek için neye dikkat edersiniz?
   *İpucu:* Notch filtre ve sıfır-fazlı (zero-phase) filtreleme kavramını açıklayın.

4. **Soru:** Ortak (joint) ters çözüm (ör. sismik + gravite veya ERT + sismik) neden tek yöntemli ters çözümden daha dar belirsizlik aralığı verir?
   *İpucu:* İki farklı fiziksel parametrenin yapısal sınır veya petrofiziksel ilişki üzerinden birbirini kısıtlamasını açıklayın.

5. **Soru:** Bir bölgede mikrotremor HVSR tepe frekansı $f_0 = 2{,}0\;\text{Hz}$ ve ortalama üst tabaka kayma dalgası hızı $V_s = 240\;\text{m/s}$ ise yaklaşık tortul kalınlığı ($H$) kaç metredir?
   *İpucu:* Çeyrek dalga boyu yaklaşımını ($f_0 \approx V_s / (4H)$) kullanın.

---

## Kaynakça

- **Richard C. Aster, Brian Borchers & Clifford H. Thurber** — *Parameter Estimation and Inverse Problems*, Academic Press.
- **Özdoğan Yılmaz** — *Seismic Data Analysis*, Society of Exploration Geophysicists (SEG).
- **Choon B. Park, Richard D. Miller & Jianghai Xia** — *Multichannel Analysis of Surface Waves (MASW)*, Geophysics.
- **T.C. AFAD** — *Türkiye Bina Deprem Yönetmeliği (TBDY-2018)*, Bölüm 16: Yerel Zemin Sınıfları ve Spektrumlar.
- **Douglas W. Oldenburg & Yaoguo Li** — *Inversion for Applied Geophysics: A Tutorial*, SEG.
