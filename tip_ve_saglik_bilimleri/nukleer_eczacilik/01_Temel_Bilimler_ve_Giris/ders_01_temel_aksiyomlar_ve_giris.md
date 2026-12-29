[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Nükleer Eczacılık: Temel Aksiyomlar ve Kuramsal Giriş
### *Nükleer Eczacılık · Kademe 01 Ders ve Uygulama Modülü*

> *“Yaşam, moleküler bilginin termodinamik ve evrimsel zaman içinde ustaca orkestrasyonudur.” — **Francis Crick***

Bu modül, **Nükleer Eczacılık** (*Radyofarmasi*) disiplinini ayakta tutan temel aksiyomları, radyoaktif bozunma ve etkin yarı ömür yasalarını, radyofarmasötik kalite kontrol ilkelerini ve radyasyon güvenliği kültürünü tanıtır. Nükleer eczacılık; tanısal görüntüleme (*SPECT*, *PET*) ve hedeflenmiş radyonüklid tedavide (*teranostik*) kullanılan radyofarmasötiklerin tasarımını, sentezini, işaretlenmesini, steril formülasyonunu, kalite güvencesini ve güvenli hasta dozajını kapsayan yüksek disiplinli bir sağlık bilimidir. Kademe 02–04 arasındaki siklotron üretimi, jeneratör sistemleri, PET/SPECT radyokimyası ve GMP uygulamaları bu temel üzerine inşa edilir.

---

## 1. Epistemik Çekirdek İlkeler

Radyofarmasötikler klasik ilaçlardan iki temel yönüyle ayrılır: **sürekli olarak bozunarak aktivitelerini kaybetmeleri** (zamanla sınırlı raf ömrü) ve çoğunlukla **eser (nanomolar/pikomolar) konsantrasyonlarda** uygulanarak farmakolojik etkiden ziyade fizyolojik/moleküler hedeflemeyi görünür kılmaları:

- **İki Bileşenli Tasarım (Radyonüklid + Vektör Molekül):** Tanısal görüntüleme için gama/pozitron yayıcı izotop ($^{99m}\mathrm{Tc}$, $^{18}\mathrm{F}$, $^{68}\mathrm{Ga}$), hedefleyici taşıyıcıya (glukoz analoğu, peptit, antikor, küçük molekül) kovalent ya da şelasyon bağıyla bağlanır. Teranostikte aynı hedefe $\beta^-$ veya $\alpha$ yayıcı tedavi izotopu ($^{177}\mathrm{Lu}$, $^{131}\mathrm{I}$, $^{225}\mathrm{Ac}$) bağlanarak “gördüğünü tedavi et” ilkesi uygulanır.
- **ALARA ve Radyasyon Güvenliği Aksiyomu:** Radyasyon maruziyeti **Makul Ölçüde Elde Edilebilir En Düşük** (*As Low As Reasonably Achievable*) düzeyde tutulur; üç fiziksel kalkan **Zaman** (süreyi kısalt), **Mesafe** (ters kare yasası $I \propto 1/d^2$) ve **Zırhlama** (kurşun/tungsten, $\beta^-$ için düşük $Z$'li pleksiglas) her işlemde uygulanır.
- **Çift Katmanlı Kalite Güvencesi (cGMP + Radyokimyasal Saflık):** Radyofarmasötik enjeksiyondan önce radyonüklidik saflık, radyokimyasal saflık (**%95+ hedeflenir**, kromatografi/iTLC veya HPLC), pH, sterilite ve bakteriyel endotoksin bakımından doğrulanmalıdır.

<!-- uaos:gorsel -->
![Pozitron emisyon tomografisi](../../../assets/lessons/positron_emission_tomography.webp)

> **🔎 Kavram Odağı · Pozitron emisyon tomografisi** — Pozitron emisyon tomografisi (İngilizce: positron emission tomography, kısaca PET) adı verilen ve damar yolu ile enjekte edilen metabolik radyoaktif ajanların biriktiği normal veya patolojik dokuları görüntüleyen bir sintigrafi ve tomografi tekniği. Genel anlamda metabolik veya fonksiyonel görüntüleme için kullanılır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Pozitron_emisyon_tomografisi)
>
> *Görsel: Spacecoastcreative · CC0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Positron_emission_tomography.png)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### 2.1 Üstel Radyoaktif Bozunma Yasası
Radyoaktif çekirdek sayısının ve aktivitesinin ($A$, birimi $\mathrm{Bq}$ veya $\mathrm{mCi}$; $1\,\mathrm{mCi} = 37\,\mathrm{MBq}$) zamana göre azalışı birinci derece kinetiğe uyar:

$$A(t) = A_0 \, e^{-\lambda t}, \qquad \lambda = \frac{\ln 2}{T_{1/2}} \approx \frac{0{,}693}{T_{1/2}}$$

Bu yasa, hastanın enjeksiyon saatinde doğru aktiviteyi alabilmesi için üretim anındaki aktivitenin (**pre-kalibrasyon**) geriye dönük hesaplanmasını zorunlu kılar.

### 2.2 Fiziksel, Biyolojik ve Etkin Yarı Ömür
Vücuttaki radyofarmasötik miktarı hem fiziksel bozunma ($\lambda_p$) hem de metabolik/renal atılım ($\lambda_b$) ile azalır. **Etkin bozunma sabiti** ve **etkin yarı ömür**:

$$\lambda_{\text{eff}} = \lambda_p + \lambda_b \implies \frac{1}{T_{\text{eff}}} = \frac{1}{T_p} + \frac{1}{T_b}$$

Farmakokinetik düzeyde ise ilaç-hedef etkileşiminde **Michaelis–Menten doygunluk kinetiği** ($v = V_{\max}[S]/(K_m + [S])$) ve taşıyıcı molekülün pH-bağımlı iyonizasyonunda **Henderson–Hasselbalch** dengesi ($\mathrm{pH} = \mathrm{p}K_a + \log([A^-]/[HA])$) kritik rol oynar.

### 2.3 Ters Kare Yasası (Mesafe Koruması)
Noktasal bir gama kaynağındaki doz hızı ($\dot{D}$), uzaklığın karesiyle ters orantılı olarak düşer:

$$\frac{\dot{D}_2}{\dot{D}_1} = \left(\frac{d_1}{d_2}\right)^2$$

Bu nedenle kısa bir maşa/pense kullanarak ele olan mesafeyi $1\,\mathrm{cm}$'den $10\,\mathrm{cm}$'ye çıkarmak el dozunu **100 kat** azaltır.

### 2.4 Başlıca Klinik Radyonüklidlerin Karşılaştırması

| Radyonüklid | Yarı Ömür ($T_{1/2}$) | Başlıca Emisyon | Enerji | Üretim Kaynağı | Tipik Klinik Kullanım |
| :--- | :---: | :---: | :---: | :--- | :--- |
| **$^{99m}\mathrm{Tc}$** | $6{,}02\,\text{saat}$ | $\gamma$ | $140\,\mathrm{keV}$ | $^{99}\mathrm{Mo}/^{99m}\mathrm{Tc}$ jeneratörü | SPECT (kemik, miyokard, böbrek) |
| **$^{18}\mathrm{F}$** | $109{,}8\,\text{dk}$ | $\beta^+$ (pozitron) | $511\,\mathrm{keV}$ anhilasyon | Siklotron | PET/BT ($^{18}\mathrm{F}$-FDG onkoloji/nöroloji) |
| **$^{68}\mathrm{Ga}$** | $67{,}7\,\text{dk}$ | $\beta^+$ | $511\,\mathrm{keV}$ anhilasyon | $^{68}\mathrm{Ge}/^{68}\mathrm{Ga}$ jeneratörü | PET (PSMA, DOTATATE) |
| **$^{177}\mathrm{Lu}$** | $6{,}65\,\text{gün}$ | $\beta^-$ ve $\gamma$ | $498\,\mathrm{keV}$ ($\beta_{\max}$) | Nükleer reaktör | Teranostik tedavi (PRRT, PSMA) |

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["Radyonüklid Üretimi\n(Siklotron / Jeneratör / Reaktör)"] --> B["Radyokimyasal Sentez & İşaretleme\n(Sıcak Hücre, Otomatik Modül)"]
    B --> C["Kalite Kontrol (QC)\n(iTLC/HPLC, pH, Sterilite, LAL)"]
    C --> D["Birim Doz Çekimi & Doz Kalibratörü\n(Pre-kalibrasyon + ALARA)"]
    D --> E["Klinik Uygulama\n(PET / SPECT / Teranostik)"]
    E -->|"Biyolojik İzlem & Atık Yönetimi"| A
```

---

## 4. Adım Adım Çözümlü Uygulama: $^{18}\mathrm{F}$-FDG Doz Planlaması ve Etkin Yarı Ömür

**Problem A (Pre-kalibrasyon):** Bir onkoloji hastasına saat $11{:}00$'de tam **$370\,\mathrm{MBq}$ ($10\,\mathrm{mCi}$)** $^{18}\mathrm{F}$-FDG enjekte edilecektir ($T_{1/2} = 109{,}8\,\text{dk} = 1{,}83\,\text{saat}$). Doz, saat $09{:}10$'da (enjeksiyondan $\Delta t = 110\,\text{dk}$ önce) doz kalibratöründe hazırlanacaktır. Hazırlanması gereken minimum başlangıç aktivitesi ($A_0$) nedir?

1. **Bozunma Sabiti ve Oran:** $\Delta t = 110\,\text{dk} \approx T_{1/2}$ olduğu için aktivite bu sürede tam olarak yarıya iner! Kesin hesapla:
   $$\lambda = \frac{\ln 2}{109{,}8} \approx 0{,}006313\,\mathrm{dk}^{-1}$$
2. **Geriye Dönük Hesap:**
   $$A_0 = A(t)\,e^{+\lambda t} = 370 \times e^{0{,}006313 \times 110} = 370 \times e^{0{,}6944} \approx 370 \times 2{,}0026 \approx 741\,\mathrm{MBq}\ (\approx 20{,}0\,\mathrm{mCi})$$

**Problem B (Etkin Yarı Ömür):** Bir radyofarmasötiğin fiziksel yarı ömrü $T_p = 6\,\text{saat}$ ve biyolojik yarı ömrü $T_b = 3\,\text{saat}$ ise hastada etkin yarı ömür:
$$\frac{1}{T_{\text{eff}}} = \frac{1}{6} + \frac{1}{3} = \frac{3}{6} = \frac{1}{2} \implies T_{\text{eff}} = 2\,\text{saat}$$

**Problem C (Mesafe Güvenliği):** Enjektöre $2\,\mathrm{cm}$ uzaklıkta el doz hızı $40\,\mathrm{mSv/sa}$ ise $20\,\mathrm{cm}$ uzunluğunda tungsten kalkanlı maşa kullanıldığında (yalnızca mesafe etkisiyle):
$$\dot{D}_2 = 40 \times \left(\frac{2}{20}\right)^2 = 40 \times 0{,}01 = 0{,}4\,\mathrm{mSv/sa}$$

**Yorum:** Kısa yarı ömürlü PET ajanlarında zamanlama hatası ya hastaya yetersiz görüntü kalitesi ya da gereksiz tekrar enjeksiyonu doğurur; maşa kullanımı ise zırhlamaya ek olarak personel el dozunu **100 kat** düşürür.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Radyofarmasötiklerin tamamında standart mikrobiyal sterilite testi enjeksiyondan önce bitmelidir.”**  
   *Eleştirel Analiz:* $^{18}\mathrm{F}$ ($110\,\text{dk}$) veya $^{68}\mathrm{Ga}$ ($68\,\text{dk}$) için 14 günlük sterilite inkübasyonunu beklemek fiziksel olarak imkânsızdır. Bu nedenle bu ürünler **parametrik serbest bırakma** / *release under validation* mantığıyla (0,22 µm filtre bütünlük testi, hızlı endotoksin, aseptik ortam doğrulaması) serbest bırakılır; sterilite testi geriye dönük tamamlanır.
2. **“Beta yayıcı ($^{177}\mathrm{Lu}$, $^{90}\mathrm{Y}$) kaynakları önce kalın kurşunla zırhlamak en doğrusudur.”**  
   *Eleştirel Analiz:* Yüksek enerjili $\beta^-$ parçacıkları kurşun gibi yüksek atom numaralı ($Z$) metallere çarptığında ikincil **frenleme X-ışını (*Bremsstrahlung*)** üretir. Bu nedenle önce düşük $Z$'li pleksiglas/akrilik, gerekiyorsa dışta ince kurşun katmanı kullanılır.
3. **“$^{18}\mathrm{F}$-FDG sadece kanser hücrelerinde tutulur.”**  
   *Eleştirel Analiz:* FDG glukoz metabolizmasını gösterir; beyin, kalp ve idrar yollarında fizyolojik olarak yoğun tutulur, ayrıca **enfeksiyon ve aktif inflamasyon** odakları da yüksek tutulum (yalancı pozitiflik) yaratabilir.

---

## 6. Öz Değerlendirme Soruları

1. **$^{99}\mathrm{Mo}/^{99m}\mathrm{Tc}$ jeneratöründe ‘geçici denge’ (*transient equilibrium*) kavramını neden klinik nükleer eczacılığın omurgası olarak görürüz?**  
   *İpucu: Ana izotopun ($66\,\text{saat}$) yavru izotoptan ($6\,\text{saat}$) yeterince uzun ömürlü olmasının günlük sağım kolaylığına katkısını açıklayın.*
2. **Bir radyofarmasötiğin radyokimyasal saflığı %88 çıkarsa bu doz hastaya uygulanabilir mi? Neden?**  
   *İpucu: Serbest radyonüklid safsızlığının hedef dışı organlarda (ör. tiroid/mide) gereksiz radyasyon dozu ve görüntü kalitesi kaybı yaratmasını vurgulayın.*
3. **Fiziksel yarı ömrü $T_p = 10\,\text{saat}$, biyolojik yarı ömrü $T_b = 10\,\text{saat}$ olan bir bileşiğin etkin yarı ömrü kaç saattir?**  
   *İpucu: $T_{\text{eff}} = (T_p \cdot T_b)/(T_p + T_b)$ formülünü uygulayın.*
4. **PET görüntülemede pozitronun doku içinde elektronla karşılaştığında ürettiği iki fotonun enerjisi ve birbirlerine göre açısı nedir?**  
   *İpucu: Anhilasyon olayı, $511\,\mathrm{keV}$ enerjili zıt yönlü ($180^\circ$) foton çifti ve koinsidans algılamayı yazın.*
5. **Nükleer eczacılık laboratuvarında ‘sıcak hücre’ (*hot cell*) içinde negatif basınç ve laminar hava akımının (*GMP Grade A*) aynı anda yönetilmesi hangi iki riski dengeler?**  
   *İpucu: Operatörü radyasyondan koruma (negatif basınç) ile ürünü mikrobiyal kontaminasyondan koruma (aseptik saflık) çelişkisini tartışın.*

---

## Kaynakça

- Saha, G. B. (2018). *Fundamentals of Nuclear Pharmacy* (7th ed.). Springer.
- Kowalsky, R. J., & Falen, S. W. (2020). *Radiopharmaceuticals in Nuclear Pharmacy and Nuclear Medicine* (4th ed.). American Pharmacists Association.
- Cherry, S. R., Sorenson, J. A., & Phelps, M. E. (2012). *Physics in Nuclear Medicine* (4th ed.). Elsevier.
- International Atomic Energy Agency (IAEA). (2021). *Operational Guidance on Hospital Radiopharmacy* (2nd ed.). IAEA Publications.
- Brunton, L. L. (2023). *Goodman & Gilman's: The Pharmacological Basis of Therapeutics* (14th ed.). McGraw Hill.
- EANM Radiopharmacy Committee. (2022). *Guidelines on Good Radiopharmacy Practice (cGRPP)*. European Journal of Nuclear Medicine and Molecular Imaging.
