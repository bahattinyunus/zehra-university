[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Enerji Sistemleri Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Enerji Sistemleri Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Enerji ne yaratılabilir ne de yok edilebilir; ancak her dönüşüm adımı entropi vergisini tahsil eder. Mühendisin görevi bu kaybı fiziksel sınıra en yakın noktaya indirmektir.” — **Termodinamik İlkesi***

Bu modül, **Enerji Sistemleri Mühendisliği** disiplinini ayakta tutan temel aksiyomları, termodinamiğin 1. ve 2. yasalarını (Carnot ve ekserji verimi), yenilenebilir enerji kaynak denklemlerini (güneş PV ve rüzgâr Betz limiti), elektrik şebekesi güç kalitesi/güç faktörü ilkelerini ve tekno-ekonomik karşılaştırma ölçütünü (**LCOE**) bütüncül olarak tanıtır. Kademe 02–04 arasındaki ısı transferi, güç sistemleri, güneş/rüzgâr santralleri, enerji depolama ve hidrojen/akıllı şebeke dersleri bu aksiyomatik zemin üzerine inşa edilir.

---

## 1. Epistemik Çekirdek İlkeler ve Enerji Üçlemi

Modern enerji sistemleri mühendisliği tek bir hedefe değil, **Enerji Üçlemi (Energy Trilemma)** olarak bilinen üç eşzamanlı kısıta yanıt üretir: **Arz Güvenliği**, **Ekonomik Erişilebilirlik** ve **Çevresel Sürdürülebilirlik**. Disiplinin üç temel aksiyomu şunlardır:

1. **Enerji Korunumu ve Kalitesi (Ekserji) Aksiyomu:** Enerji miktarı toplamda korunur (1. yasa), ancak iş yapma yeteneği (*ekserji*) her tersinmez süreçte azalır (2. yasa). 600 °C'lik buhar ile 60 °C'lik ılık su aynı enerjiyi (kJ) taşısa bile termodinamik değerleri çok farklıdır.
2. **Anlık Üretim–Tüketim Dengesi Aksiyomu:** Elektrik enerjisi büyük ölçekte doğası gereği doğrudan depolanamadığından şebekede anlık üretim, tüketime eşit olmak zorundadır (50 Hz şebeke frekansı dengesi). Kesintili yenilenebilir kaynaklar (güneş/rüzgâr) arttıkça depolama ve talep yönetimi kritik hâle gelir.
3. **Yaşam Döngüsü ve Seviyelendirilmiş Maliyet (LCOE) Aksiyomu:** Bir santral yalnızca ilk yatırım bedeliyle (CAPEX) değil; ömrü boyunca üreteceği toplam MWh başına düşen indirimlenmiş tüm maliyetlerle (CAPEX + OPEX + yakıt + karbon) kıyaslanır.

<!-- uaos:gorsel -->
![Güneş paneli](../../../assets/lessons/solar_panel.webp)

> **🔎 Kavram Odağı · Güneş paneli** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Solar_panel)
>
> *Görsel: Wikipedeon · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Dji_fly_20230602_13826_PM_27_1719032149374_photo_optimized.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Termodinamik Yasalar, Yenilenebilir Güç Denklemleri ve LCOE

### Termodinamiğin 1. ve 2. Yasaları ile Carnot Üst Sınırı
Açık bir kararlı akış sisteminde (türbin, kazan, ısı değiştirici) enerji denkliği ve bir ısı makinesinin ulaşabileceği kuramsal maksimum **Carnot verimi**:

$$\dot{Q} - \dot{W} = \sum \dot{m}_e h_e - \sum \dot{m}_i h_i, \qquad \eta_{\text{Carnot}} = 1 - \frac{T_C}{T_H}$$

Burada $T_C$ ve $T_H$ mutlaka mutlak sıcaklık (**Kelvin, K**) birimindedir!

### Rüzgâr Türbini Güç Denklemi ve Betz Limiti
$A$ süpürme alanından $v$ hızıyla geçen hava akımından elde edilebilecek mekanik güç:

$$P = \frac{1}{2} \rho A v^3 C_p$$

Gücün hızın **küpüyle ($v^3$)** arttığına dikkat edin! **Betz Yasası** gereği hiçbir rüzgâr türbini akışkanın tüm kinetik enerjisini alamaz; ideal maksimum güç katsayısı $C_{p,\max} = \frac{16}{27} \approx \mathbf{0,593}$ (%59,3)'tür.

### Güneş Fotovoltaik (PV) Sistem ve Kapasite Faktörü (CF)
Bir enerji üretim tesisinin yıllık performansını ve şebeke değerini özetleyen iki temel metrik:

$$\mathrm{CF} = \frac{E_{\text{yıllık}}\ (\text{MWh})}{P_{\text{kurulu}}\ (\text{MW}) \times 8.760\ (\text{saat})}$$

$$\mathrm{LCOE} = \frac{\sum_{t=0}^{n} \frac{I_t + M_t + F_t}{(1+r)^t}}{\sum_{t=1}^{n} \frac{E_t}{(1+r)^t}}$$

Burada $I_t$ yatırım, $M_t$ işletme-bakım, $F_t$ yakıt, $E_t$ üretilen elektrik (MWh) ve $r$ iskonto oranıdır.

### Başlıca Enerji Üretim Teknolojilerinin Karşılaştırma Tablosu

| Teknoloji | Tipik Kapasite Faktörü (CF) | Tipik Verim (%) | Şebeke Esnekliği | Temel Mühendislik Kısıtı |
| :--- | :--- | :--- | :--- | :--- |
| **Güneş PV (GES)** | %15 – 24 | %19 – 24 (modül) | Kesintili (gündüz) | Sıcaklık artışı (≈ -0,35%/°C), gece depolama |
| **Kara Tipi Rüzgâr (RES)** | %30 – 45 | %35 – 48 ($C_p$) | Değişken | Saha rüzgâr rejimi, yüksek $v^3$ duyarlılığı |
| **Doğal Gaz Kombine Çevrim** | %50 – 85 (talep bazlı) | %58 – 64 (LHV) | **Yüksek** (hızlı rampa) | Fosil yakıt/karbon maliyeti, ithalat bağımlılığı |
| **Nükleer (PWR/SMR)** | %85 – 93 | %32 – 37 | Baz yük (sabit) | Yüksek CAPEX, atık ve lisanslama güvenliği |
| **Pompaj Depolamalı HES** | Depolama modlu | %70 – 82 (gidiş-dönüş) | **Çok Yüksek** | Coğrafi topoğrafya ve izin süreçleri |

### AC Güç Kalitesi: Güç Faktörü ($\cos\varphi$)
Üç fazlı dengeli bir AC sistemde aktif güç $P = \sqrt{3}\,V_L I_L \cos\varphi$ şeklindedir. Düşük güç faktörü (ör. endüktif motor yükleri yüzünden $\cos\varphi = 0,75$), aynı aktif gücü taşımak için daha yüksek akım çekilmesine ve $I^2 R$ hat kayıplarının patlamasına yol açar; bu nedenle kompanzasyon panolarıyla $\cos\varphi \ge 0,95$ hedeflenir.

---

## 3. Kavramsal Enerji Sistemi Tasarım ve Entegrasyon Akışı

```mermaid
flowchart LR
    A["Kaynak & Yük Profili Analizi"] --> B["Termodinamik / Elektrik Modelleme"]
    B --> C["Teknoloji Seçimi, Depolama & Şebeke"]
    C --> D["Tekno-Ekonomik Analiz (LCOE / NPV)"]
    D --> E["Kurulum, SCADA & Güç Kalitesi Testi"]
    E -->|"Bakım, Karbon & Frekans Optimizasyonu"| A
```

---

## 4. Adım Adım Uygulamalı Mühendislik Hesabı: Çatı Tipi GES Performans ve Geri Ödeme

**Senaryo:** Bir fabrikanın çatısına **$P_{\text{kurulu}} = 100\text{ kWp}$** gücünde güneş PV santrali kurulacaktır. Bölgenin yıllık eğik yüzey ışınımı $H = 1.750\text{ kWh/m}^2\cdot\text{yıl}$, sistemin toplam kayıp faktörü (**Performance Ratio — PR**; kablo, inverter, sıcaklık, kirlenme dâhil) **%80** ($0,80$) olarak modellenmiştir. Toplam anahtar teslim yatırım **75.000 USD** ve fabrikanın birim elektrik fiyatı **0,12 USD/kWh**'tir (yıllık bakım 1.000 USD/yıl; basitleştirilmiş hesap).

1. **Adım 1 — Yıllık Beklenen Elektrik Üretimi ($E_{\text{yıllık}}$):**
   Standart test koşullarında ($1\text{ kW/m}^2$) yıllık eşdeğer güneşlenme süresi $1.750\text{ saat/yıl}$ olur:
   $$E_{\text{yıllık}} = P_{\text{kurulu}} \times H_{\text{eq}} \times \mathrm{PR} = 100\text{ kW} \times 1.750\text{ saat} \times 0,80 = \mathbf{140.000\text{ kWh/yıl}\ (140\text{ MWh})}$$
2. **Adım 2 — Kapasite Faktörü (CF) Kontrolü:**
   $$\mathrm{CF} = \frac{140.000\text{ kWh}}{100\text{ kW} \times 8.760\text{ saat}} \approx 0,1598\ (\mathbf{\%16,0})$$
   Türkiye'nin pek çok bölgesi için %16–20 kapasite faktörü gerçekçi ve sağlam bir tasarım doğrulamasıdır.
3. **Adım 3 — Yıllık Net Tasarruf ve Basit Geri Ödeme Süresi (SPP):**
   - Brüt elektrik tasarrufu: $140.000 \times 0,12 = 16.800\text{ USD/yıl}$.
   - Bakım sonrası net nakit akışı: $16.800 - 1.000 = \mathbf{15.800\text{ USD/yıl}}$.
   - Basit geri ödeme süresi:
     $$\mathrm{SPP} = \frac{75.000}{15.800} \approx \mathbf{4,75\text{ yıl}}$$
   *Not:* Kesin fizibilite için panel yaşlanması (~%0,5/yıl), iskonto oranı ($r$) ile **Net Bugünkü Değer (NPV)** ve fabrikanın hafta sonu öz tüketim profili ayrıca incelenmelidir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **Yanılgı 1: “Bir ısı pompasının COP değerinin 4,0 olması termodinamiğin 1. yasasını çiğner.”** *Eleştiri:* Isı pompası elektriği ısıya çevirmez; elektrik enerjisini dış ortamdaki (hava/toprak/su) ücretsiz düşük sıcaklıklı ısıyı içeri **taşımak** için kullanır. Çıkan toplam ısı, giren elektrik + alınan ortam ısısına tam eşittir.
- **Yanılgı 2: “Güneş paneli en sıcak çöl öğlesinde en yüksek gücü üretir.”** *Eleştiri:* Fotovoltaik hücrelerin verimi sıcaklık arttıkça **düşer** (tipik kristal silisyumda -0,35 ila -0,45 %/°C). En yüksek anlık güç, parlak güneşli ama **serin ve rüzgârlı** ilkbahar günlerinde alınır.
- **Yanılgı 3: “Enerji verimliliği ve kW ile kWh birbirinin yerine kullanılabilir.”** *Eleştiri:* **kW** anlık *güç* (hız gibi), **kWh** ise zamanla biriken *enerji* (mesafe gibi) birimidir. Bu ayrımı karıştırmak boyutlandırma hatalarının en sık nedenidir.
- **Yanılgı 4: “Şebekede %100 güneş/rüzgâr kurulu gücüne ulaşmak enerji dönüşümünü otomatik tamamlar.”** *Eleştiri:* Kurulu güç ($\text{MW}$) değil, zaman eşleşmeli üretim ve şebeke kararlılığı (atalet, depolama, iletim hattı, talep tarafı katılımı) belirleyicidir.

---

## 6. Öz Değerlendirme Soruları

1. **Carnot verim denkleminde ($1 - T_C/T_H$) sıcaklıkların mutlaka Kelvin cinsinden yazılma zorunluluğunu $T_C = 27\text{ °C}$ ve $T_H = 327\text{ °C}$ için sayısal olarak doğrulayın.** *(İpucu: 300 K ve 600 K kullanarak verimi bulun.)*
2. **Bir rüzgâr türbininin bulunduğu sahada ortalama rüzgâr hızı 6 m/s yerine 9 m/s olsaydı (hava yoğunluğu ve $C_p$ sabitken) elde edilecek teorik güç kaç katına çıkardı?** *(İpucu: $(9/6)^3$.)*
3. **1 MW kurulu güce sahip bir RES yılda 3.066 MWh elektrik üretiyorsa kapasite faktörü (CF) yüzde kaçtır?** *(İpucu: $3.066 / (1 \times 8.760) \times 100$.)*
4. **Endüstriyel bir tesiste düşük güç faktörünün ($\cos\varphi = 0,70$) hat kayıplarına ve trafo kapasitesine etkisini açıklayın.** *(İpucu: Aynı $P$ için artan akım $I$ ve $I^2R$ kaybı.)*
5. **Bir enerji santralinde “ilk yatırım maliyeti düşük” seçeneğin neden mutlaka en düşük LCOE'ye sahip olmayabileceğini tartışın.** *(İpucu: Yakıt fiyatı, karbon vergisi, ömür ve kapasite faktörü.)*

---

## Kaynakça

- **Y. A. Çengel & M. A. Boles** — *Thermodynamics: An Engineering Approach*: 1. ve 2. yasa ile güç çevrimleri kanonu.
- **J. F. Manwell, J. G. McGowan & A. L. Rogers** — *Wind Energy Explained*: Aerodinamik, Betz limiti ve türbin tasarımı.
- **J. A. Duffie & W. A. Beckman** — *Solar Engineering of Thermal Processes, Photovoltaics and Wind*.
- **G. Masters** — *Renewable and Efficient Electric Power Systems*: Şebeke, PV, rüzgâr ve tekno-ekonomi (LCOE).
- **IEA (International Energy Agency)** — *World Energy Outlook & Net Zero Roadmap*: Küresel enerji üçlemi ve dönüşüm senaryoları.
