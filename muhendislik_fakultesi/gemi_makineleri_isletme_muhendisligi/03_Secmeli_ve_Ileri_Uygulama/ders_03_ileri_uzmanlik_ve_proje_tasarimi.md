[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Gemi Makineleri İşletme Mühendisliği: İleri Uzmanlık ve Proje Tasarımı
### *Gemi Makineleri İşletme Mühendisliği · Kademe 03 Ders ve Uygulama Modülü*

> *“İleri denizcilik mühendisliği, tek bir makinenin katalog verisini büyütmek değil; enerji, emisyon, emniyet ve yaşam döngüsü maliyetini okyanus koşullarında aynı anda dengelemektir.”*

Bu modül, **Kademe 00–02** kapsamında termodinamik, sevk sistemleri, yardımcı makineler ve vardiya emniyeti temellerini tamamlayan öğrencinin **Gemi Makineleri İşletme Mühendisliği** alanında gerçekçi klas kuruluşu, bayrak devleti ve **IMO** kısıtları altında uçtan uca bir mühendislik dönüşüm (retrofit) veya yeni inşa tasarım projesi yürütmesini sağlar. Proje odağı yalnızca teorik performans artışı değil; güvenlik vakası (safety case), bakım erişilebilirliği, yedeklilik ve teknik-ekonomik fizibilitedir.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

Kademe 03 capstone projesi aşağıdaki dört ana uzmanlaşma hattından birinde tanımlanır:

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Alternatif Yakıtlı Sevk & Güç** | LNG, metanol, amonyak veya hidrojen çift yakıtlı (dual-fuel) makineler, yakıt hazırlama ve gaz tehlike bölgeleri | Çift yakıt retrofit ön tasarım paketi + P&ID ve HAZID raporu |
| **Atık Isı Geri Kazanım & Enerji (WHRS)** | Egzoz ekonomizeri, organik Rankine çevrimi (ORC), güç türbini (PT), şaft jeneratörü ve pil hibrit mimarisi | Termodinamik kütle-enerji bilançosu + EEXI/CII uyum dosyası |
| **Emisyon Arıtma & Çevre Sistemleri** | SCR ($\text{NO}_x$), EGCS/scrubber ($\text{SO}_x$), balast suyu arıtma (BWTS) ve karbon yakalama (OCCS) | Arıtma proses akış şeması + kimyasal/atık yönetim planı |
| **Durum Bazlı Bakım & Arıza Teşhisi** | Şaft burulma titreşimi, silindir basınç izleme, yağ tribolojisi, dijital ikiz ve kestirimci bakım (CBM) | Sensör mimarisi, FMECA tablosu ve arıza tespit modeli |

---

## 2. Kuramsal ve Teknik Ödünleşim Çerçevesi

Modern gemi makineleri tasarım projelerinde tek amaçlı optimizasyon (örneğin yalnızca yakıt maliyetini en aza indirmek) tehlikeli ve mevzuata aykırı sonuçlar üretir. Tasarım kararları aşağıdaki çok ölçütlü denklem ve doğrulama matrisiyle değerlendirilir:

### 2.1. Karbon Yoğunluğu Göstergesi (CII) ve Net Bugünkü Değer (NPV)

Bir retrofit yatırımının regülatör uyumluluğu **EEXI** (tasarım verimliliği) ve yıllık operasyonel **CII** göstergesi üzerinden doğrulanır:

$$\text{CII}_{\text{attained}} = \frac{\sum_j M_j \cdot C_{F,j}}{\text{Capacity} \cdot D_{\text{total}}}$$

Burada $M_j$, $j$ tipi yakıtın yıllık tüketimini (ton), $C_{F,j}$ yakıtın karbon emisyon faktörünü (t $\text{CO}_2$ / t yakıt), $\text{Capacity}$ geminin DWT veya GT değerini ve $D_{\text{total}}$ kat edilen yıllık deniz mili mesafesini temsil eder. Yatırımın ekonomik sürdürülebilirliği ise enerji tasarrufu, karbon vergisi/EU ETS avantajı ve sermaye gideri ($\text{CAPEX}$) birlikte alınarak hesaplanır:

$$\text{NPV} = -\text{CAPEX} + \sum_{t=1}^{N} \frac{\Delta C_{\text{yakıt},t} + \Delta C_{\text{ETS},t} - \Delta C_{\text{OPEX},t}}{(1 + r)^t}$$

### 2.2. Çok Boyutlu Doğrulama Matrisi

| Boyut | Temel Mühendislik Sorusu | Doğrulama Yöntemi ve Standart |
| :--- | :--- | :--- |
| **Termodinamik & Sevk Performansı** | Öngörülen güç/verim artışı kısmi yüklerde de korunuyor mu? | Isı-kütle denkliği simülasyonu, deniz deneyi (sea trial) korelasyonu |
| **Emniyet & Yedeklilik** | Tek nokta arızasında gemi güvenli limana dönebiliyor mu? | HAZID/HAZOP çalıştayı, FMEA, SOLAS II-1 ve IGF/IGC Code kontrolü |
| **Klas & Çevre Mevzuatı** | Tasarım tüm bayrak/klas ve MARPOL sınırlarını sağlıyor mu? | EEXI teknik dosyası, $\text{NO}_x$ Teknik Kodu, DNV/BV/TL klas kuralları |
| **Bakım & Operasyonellik** | Makine dairesinde yerleşim, erişim ve yedek parça lojistiği uygun mu? | 3B CAD yerleşim kontrolü, MTBF/MTTR ve vardiya iş yükü analizi |

---

## 3. Uygulamalı Tasarım Süreci ve Aşamalar

```mermaid
flowchart LR
    A["1. Görev Profili & Veri Analizi"] --> B["2. P&ID ve Enerji-Kütle Denkliği"]
    B --> C["3. HAZID / FMECA Risk Değerlendirmesi"]
    C --> D["4. Teknik-Ekonomik Karşılaştırma (NPV/CII)"]
    D --> E["5. Klas Onay Dosyası & Savunma"]
```

1. **Kapsam ve Baz Çizgisi (Hafta 1–2):** Referans gemi (ör. Handymax dökme yük gemisi, MR tanker veya 4.500 TEU konteyner gemisi) seçilir; öğle raporları (noon reports) üzerinden hız-güç-tüketim profili çıkarılır.
2. **Alternatif Mimari Karşılaştırması (Hafta 3–5):** En az iki teknik çözüm (ör. EGCS + yüksek kükürtlü yakıt vs. düşük kükürtlü yakıt + şaft jeneratörü veya ORC atık ısı sistemi) ortak performans ölçütleriyle kıyaslanır.
3. **Ayrıntılı Sistem Tasarımı ve Simülasyon (Hafta 6–10):** Boru devreleri (P&ID), ısı değiştirici yüzey alanları, pompa basma yükseklikleri, elektrik yük dengesi (load balance) ve kontrol mantığı tamamlanır.
4. **Emniyet Analizi ve Doğrulama (Hafta 11–12):** Acil duruş senaryoları, yangın/gaz algılama mantığı ve FMEA kritik arıza listesi oluşturulur.
5. **Final Teslim ve Jüri Savunması (Hafta 13–14):** Hesap defteri, simülasyon dosyaları, çizimler ve yönetici özeti (CII + NPV + geri ödeme süresi) sunulur.

---

## 4. Adım Adım Vaka Çalıştayı: Egzoz Atık Isı Geri Kazanımlı (WHRS) Retrofit Tasarımı

**Problem Tanımı:** Ana makine sürekli seyir yükünde $P_B = 12.000\;\text{kW}$ üreten bir MR tankerin egzoz gazı ekonomizer çıkışında (turboşarj sonrası) kütlesel debisi $\dot{m}_g = 26\;\text{kg/s}$, sıcaklığı $T_{g,1} = 265^\circ\text{C}$ ve ortalama özgül ısısı $c_{p,g} = 1{,}09\;\text{kJ/(kg}\cdot\text{K)}$ değerindedir. Düşük sıcaklık asit korozyonunu (sülfürik asit çiğlenme noktası) önlemek için egzoz gazının minimum $T_{g,2} = 155^\circ\text{C}$ düzeyine kadar soğutulmasına izin verilmektedir. Isı değiştiriciden kazanılan termal enerjinin yüzde 18 net elektriksel verimle bir **Organik Rankine Çevrimi (ORC)** ünitesine aktarılması planlanmaktadır. Gemi yılda $t = 6.000\;\text{saat}$ bu seyir koşulunda çalışmakta, yardımcı dizel jeneratörler $\text{SFOC}_{\text{AE}} = 210\;\text{g/kWh}$ ile çalışmakta ve yakıt maliyeti $C_f = 620\;\text{USD/ton}$ düzeyindedir. Sistemin yatırım maliyetinin $\text{CAPEX} = 950.000\;\text{USD}$ olduğu varsayılırsa, geri kazanılabilir gücü, yıllık yakıt/$\text{CO}_2$ tasarrufunu ve basit geri ödeme süresini hesaplayınız ($C_F = 3{,}114\;\text{t CO}_2/\text{t yakıt}$, ek yıllık bakım gideri $35.000\;\text{USD}$).

**Çözüm:**

1. **Geri Kazanılabilir Termal Güç:**
   $$\dot{Q}_{\text{ekz}} = \dot{m}_g \cdot c_{p,g} \cdot (T_{g,1} - T_{g,2}) = 26 \times 1{,}09 \times (265 - 155) = 3.117{,}4\;\text{kW}_{\text{th}}$$

2. **Net Elektrik Gücü (ORC Çıkışı):**
   $$P_{\text{el,net}} = \eta_{\text{ORC}} \cdot \dot{Q}_{\text{ekz}} = 0{,}18 \times 3.117{,}4 \approx 561{,}1\;\text{kW}_{\text{e}}$$
   *Not:* Bu üretim geminin tipik denizde elektrik yükünün (ör. 650–850 kW) önemli bölümünü karşılar; yardımcı jeneratör yükü düşürülür veya tek jeneratör minimum güvenli yükte tutularak paralel çalıştırılır.

3. **Yıllık Üretilen Elektrik ve Tasarruf Edilen Yakıt:**
   $$E_{\text{yıllık}} = 561{,}1\;\text{kW} \times 6.000\;\text{h} = 3.366.600\;\text{kWh} = 3{,}367\;\text{GWh}$$
   $$\Delta m_{f} = 3.366.600 \times 210 \times 10^{-6} \approx 707{,}0\;\text{ton/yıl}$$

4. **Yıllık Emisyon Azaltımı ve Net Nakit Akışı:**
   $$\Delta \text{CO}_2 = 707{,}0 \times 3{,}114 \approx 2.201{,}6\;\text{t CO}_2/\text{yıl}$$
   $$\text{Brüt Tasarruf} = 707{,}0 \times 620 = 438.340\;\text{USD/yıl}$$
   $$\text{Net Yıllık Nakit Akışı} = 438.340 - 35.000 = 403.340\;\text{USD/yıl}$$

5. **Basit Geri Ödeme Süresi (Simple Payback):**
   $$\text{SPP} = \frac{950.000}{403.340} \approx 2{,}36\;\text{yıl}$$
   *Mühendislik Yorumu:* 2,4 yıllık geri ödeme süresi denizcilik retrofit projeleri için oldukça caziptir; ancak tasarım ekibi yüksek kükürtlü yakıt kullanımında asit çiğlenme noktası marjını, kısmi yüklerde (liman yaklaşımı, slow steaming) ORC performans düşüşünü ve organik çalışma akışkanının makine dairesi yangın/toksisite riskini (kapalı ikincil ısı transfer devresi ile) doğrulamalıdır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Yanılgı:** *"Egzoz gazını ortam sıcaklığına ne kadar yaklaştırırsak sistem verimi o kadar artar."*
   **Gerçek:** Kükürt içeren yakıtlarda egzoz sıcaklığı asit çiğlenme noktasının ($\approx 135\text{–}150^\circ\text{C}$) altına inerse sülfürik asit yoğuşması ekonomizer borularını hızla delinmeye götürür. Gerçek tasarım her zaman minimum metal yüzey sıcaklığı kısıtıyla yapılır.

2. **Yanılgı:** *"Alternatif yakıtların (ör. metanol veya amonyak) tank hacmi dizel yakıtla aynıdır."*
   **Gerçek:** Düşük hacimsel enerji yoğunlukları nedeniyle aynı seyir menzili için metanol yaklaşık 2–2,5 kat, sıvı amonyak ise yaklaşık 3 kat daha büyük tank hacmi gerektirir; bu da doğrudan kargo kapasitesinden ödün verilmesi anlamına gelir.

3. **Yanılgı:** *"CII sınıfı yalnızca ana makine teknolojisiyle belirlenir."*
   **Gerçek:** CII operasyonel bir metriktir; aynı gemide balast seyir oranının yüksek olması, bekleme (port congestion) süreleri ve kötü rota planlaması, yüksek verimli bir ana makineye sahip gemiyi dahi `D` veya `E` sınıfına düşürebilir.

4. **Yanılgı:** *"Durum bazlı bakım (CBM), periyodik bakım planlarını (PMS) tamamen ortadan kaldırır."*
   **Gerçek:** Klas ve ISM kuralları kapsamındaki güvenlik kritik bileşenlerde yasal periyodik kontroller devam eder. CBM, gereksiz sökmeleri (overhaul-induced defects) azaltıp risk bazlı önceliklendirmeyi güçlendiren tamamlayıcı bir katmandır.

---

## 6. Önerilen İleri Araç Yığını ve Öz Değerlendirme Soruları

- **Termodinamik & Proses:** `Python (CoolProp/Cantera)`, `EES`, `Aspen HYSYS`, `MATLAB/Simulink`
- **Mekanik & Yerleşim:** `FreeCAD/AutoCAD`, `Blender/Navisworks`, `ANSYS (FEA/CFD)`
- **Güvenilirlik & Veri:** `OpenFMEA`, `SQL/InfluxDB`, `Grafana`, `Python (scikit-learn/scipy)`

**Öz Değerlendirme Soruları:**

1. **Soru:** Bir SCR ($\text{NO}_x$ azaltma) ünitesini turboşarj öncesine (high-pressure SCR) mi yoksa sonrasına (low-pressure SCR) mi yerleştirmek daha avantajlıdır?
   *İpucu:* Reaksiyon sıcaklık penceresini ($300\text{–}400^\circ\text{C}$) ve düşük yükteki egzoz gazı sıcaklığını karşılaştırın.

2. **Soru:** Yukarıdaki ORC vaka analizinde gemi hızının slow steaming ile düşürülmesi ve egzoz sıcaklığının $210^\circ\text{C}$'ye inmesi geri ödeme süresini nasıl etkiler?
   *İpucu:* Sıcaklık farkının $(210 - 155)$ değerine inmesiyle azalan termal gücü yeniden hesaplayın.

3. **Soru:** Amonyak yakıtlı bir makine dairesinde çift cidarlı (double-walled) yakıt borularının ve mekanik havalandırmanın temel amacı nedir?
   *İpucu:* Amonyağın toksisite, yanıcılık ve kaçak anında tahliye gereksinimlerini **IGF Code** ilkeleriyle ilişkilendirin.

4. **Soru:** Şaft jeneratörü (PTO/PTI) kullanımı ana makine ve yardımcı jeneratör yük profillerini nasıl değiştirir?
   *İpucu:* Özgül yakıt tüketimi farkını ($\text{SFOC}_{\text{ME}}$ vs. $\text{SFOC}_{\text{AE}}$) ve jeneratör çalışma saatlerini değerlendirin.

5. **Soru:** Bir durum bazlı bakım (CBM) projesinde sensör verisinde yanlış pozitif (false alarm) oranını düşürmek neden hayatidir?
   *İpucu:* Vardiya personelinin alarm yorgunluğu (alarm fatigue) ve gereksiz duruş maliyetini tartışın.

---

## Kaynakça

- **DNV** — *Rules for Classification of Ships* (Part 4: Systems and Components & Alternative Fuels Guidelines).
- **IMO** — *MEPC Guidelines on EEXI, CII and SEEMP Part III* & *International Code of Safety for Ships Using Gases or Other Low-Flashpoint Fuels (IGF Code)*.
- **MAN Energy Solutions / Wärtsilä** — *Marine Waste Heat Recovery & Dual-Fuel Engine Project Manuals*.
- **H. W. Woodyard** — *Pounder's Marine Diesel Engines and Gas Turbines*, Butterworth-Heinemann.
- **Douglas A. Taylor** — *Introduction to Marine Engineering*, Butterworth-Heinemann.
