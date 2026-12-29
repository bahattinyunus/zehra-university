[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Perfüzyon: Temel Aksiyomlar ve Kuramsal Giriş
### *Perfüzyon · Kademe 01 Ders ve Uygulama Modülü*

> *“İyi uygulayıcı hastalığı tedavi eder; büyük uygulayıcı ise hastayı bütünüyle anlar ve korur.” — **William Osler***

Bu modül, **Perfüzyon** (*Ekstrakorporeal Dolaşım Teknolojisi*) disiplinini ayakta tutan temel aksiyomları, hemodinamik ve oksijen taşınım yasalarını, antikoagülasyon güvenliğini ve ekip içi kapalı-döngü iletişim ilkelerini tanıtır. Perfüzyonist; açık kalp cerrahisinde (*kardiyopulmoner baypas — KPB*), ekstrakorporeal membran oksijenasyonunda (*ECMO*) ve organ destek sistemlerinde hastanın kalp ve akciğer işlevlerini yapay devrelerle güvenli biçimde devralan klinik teknoloji uzmanıdır. Kademe 02–04 arasındaki kanülasyon, miyokard koruma (*kardiyopleji*), hipotermi ve ECMO yönetimi dersleri bu fizyolojik ve mühendislik temeli üzerine kurulur.

---

## 1. Epistemik Çekirdek İlkeler

Perfüzyon bilimi, sıfır hata toleransı olan bir canlı sistem kontrol problemidir; saniyeler içinde gelişen basınç, hava veya pıhtı hataları geri dönüşsüz beyin veya miyokard hasarı yaratır:

- **End-Organ Perfüzyonu ve Oksijen Sunumu–Tüketimi Dengesi:** Amaç yalnızca monitörde belirli bir pompa debisi görmek değil; beyin, böbrek, karaciğer ve miyokardın yeterli oksijen sunumu ($\mathrm{DO}_2$) almasını, laktatın yükselmemesini ve karışık venöz oksijen satürasyonunun ($\mathrm{SvO}_2 \ge \%70$–$75$) korunmasını sağlamaktır.
- **Hemokompatibilite ve Kontrollü Antikoagülasyon:** Kan yabancı yüzeylerle (PVC tüp seti, oksijenatör membranı) temas ettiğinde koagülasyon ve inflamasyon kaskadı hızla tetiklenir. Bu nedenle yeterli heparinizasyon ve yatak başı **ACT** (*Activated Clotting Time*) doğrulaması vazgeçilmezdir.
- **Kanıta Dayalı Uygulama, Kontrol Listesi ve Güvenlik Kültürü:** KPB öncesi standart kontrol listeleri (*checklist*), seviye/kabarcık/basınç alarmları, acil durum tatbikatları (hava embolisi, oksijenatör arızası) ve kalp-damar cerrahı, kardiyak anestezist ile ameliyathane hemşiresi arasında **kapalı-döngü sözlü iletişim** (*closed-loop communication*) temel aksiyomlardır.

<!-- uaos:gorsel -->
![Kalp](../../../assets/lessons/heart.webp)

> **🔎 Kavram Odağı · Kalp** — Kalp ya da yürek, pek çok hayvanda bulunan kaslı bir organdır. Bu organ dolaşım sisteminin kan damarları yoluyla kan pompalar. Pompalanan kan besin ve oksijeni vücudun gerekli yerlerine taşırken, karbondioksit gibi metabolik atıkları da gaz alışverişinin gerçekleştiği organlara (örneğin akciğerlere veya solungaçlara) taşır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Kalp)
>
> *Görsel: Jerm · CC BY 2.5 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Heart_anterior_exterior_view.png)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### 2.1 Hedef Pompa Debisi (Vücut Yüzey Alanı — BSA Kuralı)
Normotermik koşullarda KPB sırasında temel kan akımı, hastanın vücut yüzey alanı (**BSA**, Mosteller formülü) ve kardiyak indeks (**CI**, yetişkinde tipik olarak $2{,}2$–$2{,}5\,\mathrm{L/dk/m^2}$) üzerinden hesaplanır:

$$\mathrm{BSA}\,(\mathrm{m^2}) = \sqrt{\frac{\text{Boy (cm)} \times \text{Kilo (kg)}}{3600}}, \qquad Q = \mathrm{BSA} \times \mathrm{CI}$$

### 2.2 Oksijen Sunumu ($\mathrm{DO}_2$) ve Hedefe Yönelik Perfüzyon (GDP)
Modern perfüzyonda akım hızı kadar kandaki hemoglobin düzeyi ($\mathrm{Hb}$, $\mathrm{g/dL}$) ve arteriyel satürasyon ($\mathrm{SaO}_2$) birlikte izlenir. **Oksijen sunumu indeksi** ($\mathrm{DO}_2i$, hedef genellikle $\ge 270$–$280\,\mathrm{mL/dk/m^2}$):

$$\mathrm{DO}_2 = Q\,(\mathrm{L/dk}) \times \left[1{,}34 \times \mathrm{Hb} \times \mathrm{SaO}_2 + 0{,}0031 \times \mathrm{PaO}_2\right] \times 10$$

$$\mathrm{DO}_2i = \frac{\mathrm{DO}_2}{\mathrm{BSA}}$$

Hemodilüsyon nedeniyle $\mathrm{Hb}$ aşırı düştüğünde doku hipoksisi ve akut böbrek hasarı (*AKI*) riski yükselir; bu nedenle $\mathrm{DO}_2i$ eşiğini korumak için akım artırma, aşırı sıvıdan kaçınma veya gerektiğinde kan ürünü kararı verilir.

### 2.3 Poiseuille Yasası ve Heparin/İlaç Klirensi
Kanül çapı seçimi ve hat basıncı düşüşünde **Hagen–Poiseuille Yasası** belirleyicidir: $Q = \frac{\pi \Delta P r^4}{8 \eta L}$. Yarıçaptaki ($r$) küçük bir daralma bile direnci $r^4$ oranında büyütüp yüksek hat basıncı ve **hemoliz** doğurur. İlaç ve infüzyon yönetiminde ise kararlı durum plazma derişimi $C_{ss} = R_0 / CL$ ve tanısal test değerlendirmesinde Bayesyen güncelleme $P(D\mid T^+) = \frac{P(T^+\mid D)P(D)}{P(T^+)}$ geçerlidir.

### 2.4 Başlıca Pompa ve Destek Sistemlerinin Karşılaştırması

| Sistem | Temel Mekanizma | Hemoliz / Basınç Riski | Tipik Klinik Kullanım |
| :--- | :--- | :--- | :--- |
| **Roller (Peristaltik) Pompa** | Esnek tüpü silindirlerle ezerek ilerletir | Aşırı oklüzyonda hemoliz; hat tıkanınca basınç hızla artar | Standart KPB, aspirasyon (*suction*), kardiyopleji |
| **Santrifügal Pompa** | Pervane (*impeller*) ile kinetik enerji verir | Ön yük/art yük bağımlı; tıkanmada yüksek basınç patlaması azdır | Uzun süreli KPB, VA/VV-ECMO |
| **VA-ECMO** | Venöz kanı alır, oksijenler, artere geri verir | Hem kalp hem akciğer desteği; sol ventrikül yüklenme riski | Refrakter kardiyojenik şok, kardiyak arrest |
| **VV-ECMO** | Venöz kanı alır, oksijenler, tekrar vene verir | Yalnızca gaz değişimi desteği (kalp çalışır olmalıdır) | Ağır solunum yetmezliği (*ARDS*) |

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart TD
    A["Preoperatif Hazırlık\n(BSA, Hb, Böbrek, Alerji, Devre Kontrolü)"] --> B["Heparinizasyon & ACT Doğrulaması\n(Tipik Hedef: ACT > 480 sn)"]
    B --> C{"Güvenlik / Acil Kırmızı Bayrak?\n(Hava, Yüksek Hat Basıncı, Düşük DO2i)"}
    C -->|"Evet"| D["Acil Protokol & Kapalı-Döngü Uyarı\n(Pompa Duruşu / Klamp / Düzeltme)"]
    C -->|"Hayır"| E["KPB Yönetimi (GDP)\n(Q, MAP, DO2i, Sıcaklık, Kan Gazı)"]
    E --> F["Kademeli Isıtma & KPB'den Ayrılma\n(Weaning, Hemodinamik Stabilite)"]
    F --> G["Protamin Reversiyonu, Kayıt\nve Yoğun Bakım Devri"]
```

---

## 4. Adım Adım Çözümlü Uygulama: KPB Pompa Debisi, $\mathrm{DO}_2i$ ve Prime Hemodilüsyonu

**Olgu:** $175\,\mathrm{cm}$ boyunda, $82\,\mathrm{kg}$ ağırlığında yetişkin bir hastaya koroner baypas cerrahisi yapılacaktır. Preoperatif hematokrit `Hct = %40`, hemoglobin $\mathrm{Hb} = 13{,}3\,\mathrm{g/dL}$'dir. Devre başlangıç hacmi (*prime*) $V_{\text{prime}} = 1{,}4\,\mathrm{L}$ kristaloid olup hastanın tahmini kan hacmi $V_{\text{kan}} \approx 70\,\mathrm{mL/kg} \times 82 = 5{,}74\,\mathrm{L}$'dir.

**Adım 1 — Vücut Yüzey Alanı (BSA):**
$$\mathrm{BSA} = \sqrt{\frac{175 \times 82}{3600}} = \sqrt{\frac{14350}{3600}} = \sqrt{3{,}986} \approx \mathbf{2{,}00\,\mathrm{m^2}}$$

**Adım 2 — Hedef Pompa Debisi ($Q$, $\mathrm{CI} = 2{,}4\,\mathrm{L/dk/m^2}$):**
$$Q = 2{,}00 \times 2{,}4 = \mathbf{4{,}80\,\mathrm{L/dk}}$$

**Adım 3 — Hemodilüsyon Sonrası Tahmini Hematokrit ve Hemoglobin:**
$$\mathrm{Hct}_{\text{yeni}} = \frac{V_{\text{kan}} \times \mathrm{Hct}_{\text{bazal}}}{V_{\text{kan}} + V_{\text{prime}}} = \frac{5{,}74 \times 40}{5{,}74 + 1{,}40} = \frac{229{,}6}{7{,}14} \approx \mathbf{\%32{,}2}$$

Buna karşılık tahmini hemoglobin $\mathrm{Hb}_{\text{yeni}} \approx 32{,}2 / 3 \approx 10{,}7\,\mathrm{g/dL}$ bulunur.

**Adım 4 — Oksijen Sunumu İndeksi ($\mathrm{SaO}_2 = 0{,}99$, $\mathrm{PaO}_2 = 180\,\mathrm{mmHg}$):**
$$\mathrm{CaO}_2 = (1{,}34 \times 10{,}7 \times 0{,}99) + (0{,}0031 \times 180) \approx 14{,}20 + 0{,}56 = 14{,}76\,\mathrm{mL\ O_2/dL}$$
$$\mathrm{DO}_2 = 4{,}80 \times 14{,}76 \times 10 \approx 708{,}5\,\mathrm{mL/dk} \implies \mathrm{DO}_2i = \frac{708{,}5}{2{,}00} \approx \mathbf{354\,\mathrm{mL/dk/m^2}}$$

**Klinik Yorum:** $\mathrm{DO}_2i \approx 354\,\mathrm{mL/dk/m^2}$ değeri kritik eşik olan **$270$–$280\,\mathrm{mL/dk/m^2}$** sınırının oldukça üzerinde ve güvenlidir. Eğer hastanın bazal hemoglobin düzeyi çok düşük olsaydı (*anemi*), *retrograd otolog priming* (**RAP**) ile prime hacmi azaltılabilir veya kan transfüzyonu ekip kararıyla değerlendirilebilirdi.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“KPB sırasında sadece yüksek ortalama arter basıncı (MAP) yeterlidir, akım hızı ikincildir.”**  
   *Eleştirel Analiz:* Vazopressörle yükseltilen MAP tek başına doku perfüzyonunu garanti etmez; aşırı vazokonstriksiyon düşük akımla birleşirse böbrek ve splanknik iskemi gelişir. Hedef **yeterli $\mathrm{DO}_2i$ + uygun MAP** dengesidir.
2. **“Hiperoksi ($\mathrm{PaO}_2 > 400\,\mathrm{mmHg}$) her zaman hasta için daha güvenlidir.”**  
   *Eleştirel Analiz:* Hemoglobine bağlı satürasyon %100'e ulaştıktan sonra yüksek $\mathrm{PaO}_2$ oksijen içeriğine çok az katkı sağlar (her $100\,\mathrm{mmHg}$ sadece $0{,}31\,\mathrm{mL/dL}$!), ancak serbest oksijen radikali stresini ve vazokonstriksiyonu artırabilir.
3. **“Heparin verildikten sonra ACT ölçmeden pompaya başlamak küçük olgularda sorun yaratmaz.”**  
   *Eleştirel Analiz:* Heparin direnci (antitrombin eksikliği vb.) öngörülemez. Doğrulanmamış yetersiz antikoagülasyon oksijenatörde ani pıhtılaşmaya ve dakikalar içinde ölümcül devre kaybına yol açar.

---

## 6. Öz Değerlendirme Soruları

1. **Hagen–Poiseuille yasasına göre arteriyel kanül iç yarıçapının %20 küçülmesi aynı akımda direnci yaklaşık nasıl değiştirir?**  
   *İpucu: $(1 / 0{,}8)^4 \approx 2{,}44$ kat direnç artışını ve bunun hemoliz riskini hesaplayın.*
2. **Bir hastanın boyu $160\,\mathrm{cm}$, kilosu $64\,\mathrm{kg}$ ise Mosteller formülüyle BSA'sı ve $\mathrm{CI} = 2{,}4\,\mathrm{L/dk/m^2}$ için hedef pompa debisi kaçtır?**  
   *İpucu: $\sqrt{(160 \times 64)/3600}$ işlemini adım adım çözün.*
3. **VA-ECMO ile VV-ECMO arasındaki temel anatomik-fizyolojik fark nedir ve hangi klinik durumda hangisi seçilir?**  
   *İpucu: İzole solunum yetmezliği ile eşlik eden kardiyojenik şok ayrımını yapın.*
4. **KPB sırasında hemodilüsyonu azaltmak için kullanılan ‘Retrograd Otolog Priming (RAP)’ tekniğinin temel mantığı nedir?**  
   *İpucu: Devredeki kristaloid prime sıvısının bir kısmının hastanın kendi kanıyla yer değiştirmesini açıklayın.*
5. **Ameliyathanede perfüzyonist ile cerrah arasında ‘kapalı-döngü iletişim’ neden standart nezaket konuşmasından daha güvenlidir?**  
   *İpucu: Komutun tekrar edilip doğrulanmasının (ör. “Kros-klamp kondu” / “Kros-klamp teyit, süre başlatıldı”) kritik hata riskini nasıl düşürdüğünü yazın.*

---

## Kaynakça

- Gravlee, G. P., Davis, R. F., Hammon, J. W., & Kussman, B. D. (2015). *Cardiopulmonary Bypass and Mechanical Support: Principles and Practice* (4th ed.). Wolters Kluwer.
- Hensley, F. A., Martin, D. E., & Gravlee, G. P. (2019). *A Practical Approach to Cardiac Anesthesia* (6th ed.). Wolters Kluwer.
- EACTS / EACTA / EBCP. (2020). 2019 Guidelines on cardiopulmonary bypass in adult cardiac surgery. *European Journal of Cardio-Thoracic Surgery*, 57(2), 210–251.
- Ranucci, M., et al. (2018). Goal-directed perfusion to reduce acute kidney injury: A randomized trial. *Journal of Thoracic and Cardiovascular Surgery*, 156(5), 1918–1927.
- Brogan, T. V., Lequier, L., Lorusso, R., MacLaren, G., & Peek, G. (Eds.). (2017). *Extracorporeal Life Support: The ELSO Red Book* (5th ed.). ELSO.
- Hall, J. E. (2021). *Guyton and Hall Textbook of Medical Physiology* (14th ed.). Elsevier.
