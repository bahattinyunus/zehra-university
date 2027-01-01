[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# ⚙️ Nükleer Eczacılık: Çekirdek Kuram ve Uygulama
### *Nükleer Eczacılık · Kademe 02 Ders ve Uygulama Modülü*

> *“Yaşam, moleküler bilginin termodinamik ve evrimsel zaman içinde ustaca orkestrasyonudur.” — **Francis Crick***

Moleküler genetik, analitik kimya, farmakokinetik, biyoinformatik ve kalite-düzenleme standartlarını bütünleştirir. Bu modül, **Nükleer Eczacılık** bölümünün zorunlu alan omurgasını 14 haftalık yapılandırılmış ders ve teslimat planıyla sunar.

### Tarihsel ve Kavramsal Çerçeve

Nükleer eczacılık, klasik farmakokinetik ilkelerini radyoaktif bozunum kinetiğiyle aynı anda yönetmek zorunda olan yüksek hassasiyetli bir uygulamalı bilim dalıdır. Bir radyofarmasötiğin hasta dokusundaki etkin konsantrasyonu, hem hedef organdan biyolojik temizlenme (klirens) hızına hem de radyonüklidin fiziksel yarı ömrüne bağlıdır. Bu nedenle ilaç hazırlama, kalite kontrol ve enjeksiyon zamanlaması tek bir kapalı denklemler sistemi içinde ele alınır.

Çekirdek uygulama düzeyinde öğrenci, radyokimyasal saflık testleri ile doz kalibratörü ölçümlerini tek bölmeli farmakokinetik modellerle ilişkilendirir. Fiziksel ve biyolojik süreçlerin birlikte modellenmesi, hem tanısal görüntü kalitesinin (sinyal/arka plan oranı) optimize edilmesini hem de hastanın ve personelin ALARA ilkesi uyarınca gereksiz radyasyon dozundan korunmasını sağlar.

---

## 1. 14 Haftalık Çekirdek Müfredat Planı

| Hafta | Ana Konu Başlığı | Biçimsel Kavramlar ve Yöntemler | Uygulama / Laboratuvar Çıktısı |
| :---: | :--- | :--- | :--- |
| 1–2 | Biyomoleküller ve Biyogüvenlik | Proteinler, nükleik asitler, pipetleme, çözelti hazırlama | Tampon ve molarite hesabı |
| 3–4 | Hücre Biyolojisi ve Genetik | Gen ekspresyonu, sinyal iletimi, hücre döngüsü ve mutasyon | PCR / jel elektroforez planı |
| 5–6 | Analitik Yöntemler ve Enstrümantasyon | HPLC, UV-Vis, kütle spektrometrisi, ELISA | Kalibrasyon ve validasyon raporu |
| 7–8 | Farmakoloji / Moleküler Mekanizmalar | Reseptörler, ADME, ilaç-ilaç etkileşimleri, enzim kinetiği | Doz-yanıt eğrisi analizi |
| 9–10 | Genomik, Biyoinformatik ve Çoklu-Omik | Hizalama, diferansiyel ekspresyon, yapısal modelleme | RNA-seq / hizalama boru hattı |
| 11–12 | Formülasyon, Biyoproses ve Nanotaşıyıcılar | Salım sistemleri, stabilite testi, steril üretim | Preformülasyon tasarım dosyası |
| 13–14 | Düzenleyici Bilim, GLP/GMP ve Biyoetik | Klinik fazlar (I–IV), ruhsatlandırma ve patent | Kalite ve ruhsat yol haritası |

<!-- uaos:gorsel -->
![Technetium-99m](../../../assets/lessons/technetium_99m.webp)

> **🔎 Kavram Odağı · Technetium-99m** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Technetium-99m)
>
> *Görsel: Brookhaven National Laboratory. · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:First_technetium-99m_generator_-_1958.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Çekirdek Süreç ve Sistem Mimarisi

```mermaid
flowchart LR
    A["Hedef Keşfi & Omik Analiz"] --> B["Moleküler Tasarım / Tarama"]
    B --> C["In-Vitro / Analitik Validasyon"]
    C --> D["Formülasyon & PK/PD Modeli"]
    D --> E["Preklinik & Klinik Fazlar"]
    E -->|"Ruhsat & Farmakovijilans"| A
```

---

## 3. Çalıştırılabilir Python Laboratuvarı: Michaelis–Menten ve Tek Bölmeli PK Simülasyonu

```python
import math

def mm_velocity(s: float, vmax: float, km: float) -> float:
    return (vmax * s) / (km + s)

def pk_conc(dose_mg: float, vd_l: float, ke_per_h: float, t_h: float) -> float:
    return (dose_mg / vd_l) * math.exp(-ke_per_h * t_h)

if __name__ == "__main__":
    print(f"V([S]=Km): {mm_velocity(5.0, 100.0, 5.0):.1f} µmol/min")
    t_half = math.log(2) / 0.12
    print(f"Yarı ömür t1/2: {t_half:.2f} saat | t=6s derişim: {pk_conc(500, 40, 0.12, 6):.2f} mg/L")
```

---

## 4. Çekirdek Değerlendirme Ağırlıkları

| Bileşen | Ağırlık | Beklenen Kanıt |
| :--- | :---: | :--- |
| **Biyokimya ve Moleküler Temeller (%30)** | — | Biyomoleküller, gen ifadesi ve enzim kinetiği. |
| **Analitik ve Formülasyon (%25)** | — | HPLC/MS, validasyon ve taşıyıcı sistemler. |
| **PK/PD ve Farmakoloji (%25)** | — | ADME, yarı ömür, doz ve güvenlik. |
| **Kalite, Biyoetik ve Düzenleme (%20)** | — | GLP/GMP, ICH ve klinik faz süreçleri. |

---

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Teknesyum-99m Doz Kalibrasyonu ve Etkin Yarı Ömür Hesabı

Bir nükleer tıp laboratuvarında $^{99m}\mathrm{Tc}$ işaretli radyofarmasötik ($t_{1/2,f} = 6{,}0\ \mathrm{sa}$) saat $08{:}00$'de $A_0 = 1000\ \mathrm{MBq}$ olarak hazırlanıyor. Enjeksiyon saat $11{:}00$'de ($t = 3{,}0\ \mathrm{sa}$) yapılacak ve hastanın hedef organında ajanın biyolojik yarı ömrü $t_{1/2,b} = 3{,}0\ \mathrm{sa}$ kabul edilecektir.

1. Fiziksel bozunum sabiti ve enjeksiyon anındaki aktivite: $\lambda_f = \ln 2 / 6{,}0 = 0{,}1155\ \mathrm{sa^{-1}}$.

$$A(3) = 1000 \cdot e^{-0{,}1155 \times 3{,}0} = 1000 \cdot 2^{-0{,}5} = 707{,}1\ \mathrm{MBq}$$

2. Organ içindeki etkin yarı ömür:

$$\frac{1}{t_{1/2,e}} = \frac{1}{t_{1/2,f}} + \frac{1}{t_{1/2,b}} = \frac{1}{6{,}0} + \frac{1}{3{,}0} = \frac{3}{6{,}0} = 0{,}5\ \mathrm{sa^{-1}} \implies t_{1/2,e} = 2{,}0\ \mathrm{sa}$$

Dolayısıyla enjeksiyon öncesi $3$ saatlik bekleme aktiviteyi $\%29{,}3$ azaltmıştır; hedef doz tam $740\ \mathrm{MBq}$ ise $08{:}00$'de yaklaşık $740 / 0{,}7071 = 1047\ \mathrm{MBq}$ çekilmelidir. Enjeksiyon sonrasında ise $2{,}0\ \mathrm{sa}$'lık etkin yarı ömür, $6$ saat içinde aktivitenin $(1/2)^3 = 1/8$'ine düşeceğini gösterir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Yarı Ömürleri Doğrudan Toplamak:** Etkin yarı ömrün $t_{1/2,f} + t_{1/2,b}$ olduğu sanılır; oysa paralel kayıp hızları (sabitler) toplanır, dolayısıyla $t_{1/2,e}$ her ikisinden de küçüktür.
2. **Kimyasal ve Radyokimyasal Saflığı Karıştırmak:** Radyokimyasal saflık radyonüklidin doğru moleküler formda bulunma oranıdır; yanlış kimyasal form doğru izotop olsa da yanlış organa gider.
3. **Kalibrasyon Zamanını İhmal Etmek:** Enjeksiyon geciktiğinde yalnız hacim kontrolü yapmak, hastaya öngörülenden çok daha düşük tanısal aktivite verilmesine yol açar.

---

## 7. Öz Değerlendirme Soruları

1. Biyolojik yarı ömür çok uzunsa ($t_{1/2,b} \gg t_{1/2,f}$) etkin yarı ömür hangi değere yaklaşır?
   *İpucu: $1/t_{1/2,b} \to 0$ olacağından $t_{1/2,e} \to t_{1/2,f}$ fiziksel yarı ömrüne yaklaşır.*
2. Sabah $08{:}00$'de $1000\ \mathrm{MBq}$ çekilen doz $14{:}00$'e kadar beklerse ($6\ \mathrm{sa}$) ne kadar aktivite kalır?
   *İpucu: Tam bir fiziksel yarı ömür geçtiğinden $A(6) = 500\ \mathrm{MBq}$ kalır.*
3. Görüntüleme protokolünde neden kısa fiziksel yarı ömürlü izotoplar tanı için tercih edilir?
   *İpucu: Yüksek foton akısıyla kısa sürede net görüntü sağlarken hastanın uzun süreli iç ışınlanma dozunu sınırlarlar.*

---

## 8. Kanonik Ders Kitapları

- **D. L. Nelson & M. M. Cox** — *Lehninger Principles of Biochemistry*: Biyokimya ve metabolizma kanonu.
- **B. Alberts et al.** — *Molecular Biology of the Cell*: Hücre ve moleküler genetik başyapıtı.
- **M. E. Aulton & K. M. G. Taylor** — *Aulton's Pharmaceutics*: İlaç şekilleri ve formülasyon bilimi.
- **L. L. Brunton** — *Goodman & Gilman's Pharmacology*: Farmakokinetik ve farmakodinamik standardı.
