[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Kamu Güvenliği Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Kamu Güvenliği Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Adalet ve stratejik öngörü, devletlerin ve medeniyetlerin kalıcılığını belirleyen iki temel sütundur.” — **İbn-i Haldun***

Bu modül, **Kamu Güvenliği Mühendisliği** disiplinini ayakta tutan temel aksiyomları, risk matematiğini, kritik altyapı dayanıklılığını (*resilience*) ve acil durum müdahale mimarilerini tanıtır. Kademe 02–04 arasındaki tüm afet yönetimi, fiziksel güvenlik tasarımı, kalabalık dinamiği ve iş sürekliliği dersleri bu aksiyomatik zemin üzerine inşa edilir.

Kamu güvenliği mühendisliği, klasik kolluk yaklaşımından farklı olarak riskleri yalnızca insan müdahalesiyle değil; **fiziksel tasarım, algılama-uyarı sistemleri, yedekli iletişim, tahliye geometrisi ve kurumsal prosedürlerin** bütüncül mühendisliğiyle yönetir. Bir şehrin ulaşım tünelleri, enerji şebekeleri, hastaneleri, veri merkezleri ve acil çağrı hatları tek bir kırılgan zincirin halkaları değil, kademeli savunma (*defense-in-depth*) ilkeleriyle korunan sosyo-teknik sistemler olarak ele alınır.

---

## 1. Epistemik Çekirdek İlkeler

- **Sıfır Risk Değil, Kabul Edilebilir Risk:** Mühendislikte hiçbir sistem mutlak güvenli kabul edilemez. Temel ilke; tehdit olasılığını, sistem kırılganlığını ve sonuç şiddetini nicel olarak ölçerek bütçe-yarar dengesi içinde *makul ölçüde düşük* (ALARP — *As Low As Reasonably Practicable*) düzeye indirmektir.
- **Derinlemesine Savunma (Defense-in-Depth):** Tek bir bariyerin (örneğin yalnızca bir güvenlik görevlisi veya tek bir şifre) başarısızlığı felakete yol açmamalıdır. Önleme, caydırma, algılama, geciktirme ve müdahale katmanları birbirinden bağımsız çalışmalıdır.
- **Tüm Tehlikeler (All-Hazards) Yaklaşımı:** Deprem, sel, yangın, endüstriyel sızıntı, siber kesinti veya toplu şiddet olaylarının kök nedenleri farklı olsa da haberleşme, tahliye, triyaj, komuta-kontrol ve kaynak lojistiği gibi ortak müdahale omurgaları aynı standartla kurulur.
- **Hukuk Devleti ve Orantılılık:** Gözetim sensörleri, erişim kontrolü ve olağanüstü hâl tedbirleri kişisel verilerin korunması, ifade özgürlüğü ve ölçülülük ilkeleriyle sınırlandırılır.

<!-- uaos:gorsel -->
![Acil telefon numarası](../../../assets/lessons/emergency_telephone_number.webp)

> **🔎 Kavram Odağı · Acil telefon numarası** — Acil telefon numarası ani gelişen ciddi bir durumda çabuk yardım gerektiğinde telefonla aranması gereken, bu amaçla cevap verebilecek birilerinin başında bulunduğu telefon numarasıdır. Acil telefon numarası birçok ülkede yerel acil servislere ulaşmak için bulunan numaralardır. Acil telefon numarası ülkeden ülkeye değişir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Acil_telefon_numaras%C4%B1)
>
> *Görsel: The RedBurn · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Emergency_telephone_numbers_in_the_world.svg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Risk Matematiği ve Dayanıklılık Modelleri

### 2.1 Klasik Risk Denklemi (TVR Modeli)

Doğal afetlerde *Tehlike × Maruziyet × Kırılganlık* olarak kurulan denklem, insan kaynaklı tehditlerde ve kritik altyapı korumasında şu biçimde yazılır:

$$R = P(T) \times P(V \mid T) \times C$$

- $P(T)$: Belirli bir zaman diliminde tehdidin (deprem, yangın, saldırı, arıza) gerçekleşme olasılığı.
- $P(V \mid T)$: Tehdit gerçekleştiğinde mevcut kontrol ve bariyerlerin başarısız olma (kırılganlık) olasılığı.
- $C$: Can kaybı, yaralanma, ekonomik maliyet ve hizmet kesintisi cinsinden sonuç şiddeti (*Consequence*).

### 2.2 Fiziksel Güvenlikte Zaman Dengesi ($T_D$ vs. $T_R$)

Tesis ve kritik altyapı korumasında EASI (*Estimate of Adversary Sequence Interruption*) yaklaşımının temel aksiyomu, müdahale süresinin saldırganın/olayın kritik noktaya ulaşma süresinden küçük olmasıdır:

$$T_{\text{tespit}} + T_{\text{değerlendirme}} + T_{\text{müdahale}} < T_{\text{geciktirme}}$$

Bu eşitsizlik bozulduğunda ne kadar pahalı kamera veya alarm kurulursa kurulsun önleme sağlanamaz; yalnızca olay sonrası kayıt (adli iz) elde edilir.

### 2.3 Seri–Paralel Güvenilirlik ve Kriz Yaşam Döngüsü

Acil çağrı merkezleri, yedek güç jeneratörleri ve telsiz röleleri **seri** bağlandığında toplam güvenilirlik en zayıf halkadan bile düşük olur ($\prod R_i$); **paralel** yedekli bağlandığında ise $1 - \prod (1 - R_i)$ ile hızla 1'e yaklaşır.

| Afet / Güvenlik Evresi | Mühendislik Odak Noktası | Tipik Performans Ölçütü (KPI) |
| :--- | :--- | :--- |
| **Zarar Azaltma (Mitigation)** | Yapısal güçlendirme, yangın bölmeleri, kriptografik/fiziksel ayrım | Tasarım ivmesi, yangın dayanım sınıfı (EI 120), yedeklilik oranı |
| **Hazırlık (Preparedness)** | Erken uyarı, tatbikat, stoklama, ICS/AFAD komuta şeması | Tatbikat sıklığı, acil stok yeterliliği (gün), kapsama alanı (%) |
| **Müdahale (Response)** | Triyaj, tahliye, yangın söndürme, ortak olay komuta (ICS) | Çağrı yanıtlama süresi (sn), olay yerine varış (dk), tahliye süresi |
| **İyileştirme (Recovery)** | Geçici enerji/su, hasar tespiti, hizmet restorasyonu, ders çıkarma | RTO (Hedef Kurtarma Süresi), RPO (Hedef Veri Kaybı), kök neden kapanışı |

```mermaid
flowchart LR
    A["Tehdit & Tehlike Tanımı"] --> B["Kırılganlık & Etki Analizi\n(R = T x V x C)"]
    B --> C["Kontrol Tasarımı\n(Önleme / Algılama / Geciktirme)"]
    C --> D["Acil Müdahale Planı\n(ICS & 112 Entegrasyonu)"]
    D --> E["Tatbikat & Stres Testi\n(Tahliye & Yük Ölçümü)"]
    E -->|"Sürekli İyileştirme (ALARP)"| A
```

---

## 3. Adım Adım Çözümlü Uygulama: Stadyum Tahliyesi ve Çağrı Merkezi Yedeklilik Hesabı

**Senaryo:** 12.000 kişilik bir kapalı spor salonunda acil tahliye ve 112 ihbar/yönlendirme hattı kapasitesi doğrulanacaktır.

**Bölüm A — Tahliye Kapasitesi Kontrolü:**
- Kullanılabilir toplam çıkış genişliği: 8 adet çift kanatlı çıkış kapısı, her biri net $W = 2{,}0\text{ m}$ olmak üzere toplam $W_{\text{top}} = 16\text{ m}$.
- Yoğun kalabalıkta kapı akış katsayısı (uluslararası yangın ve kalabalık güvenliği tasarım değeri): yaklaşık $F = 1{,}25\text{ kişi/(m}\cdot\text{sn)}$.
- İlk kapılara ulaşım ve alarm farkındalık gecikmesi: $t_{\text{fark}} = 90\text{ sn}$.

**Adım 1 — Maksimum Akış Debisi:**

$$Q = W_{\text{top}} \times F = 16\text{ m} \times 1{,}25\text{ kişi/(m}\cdot\text{sn)} = 20\text{ kişi/sn}$$

**Adım 2 — Toplam Tahliye Süresi (RSET — *Required Safe Egress Time*):**

$$t_{\text{akış}} = \frac{12.000}{20} = 600\text{ sn} = 10\text{ dk}$$

$$RSET = t_{\text{fark}} + t_{\text{akış}} = 90 + 600 = 690\text{ sn} = 11{,}5\text{ dk}$$

**Adım 3 — Güvenlik Emniyet Kontrolü (ASET > RSET):**
Bir kapının duman veya arıza nedeniyle kullanılamadığı **N−1 bozulma senaryosunda** net genişlik $14\text{ m}$'ye düşer; yeni debi $17{,}5\text{ kişi/sn}$ ve $RSET' = 90 + 686 = 776\text{ sn} \approx 12{,}9\text{ dk}$ olur. Eğer yangın simülasyonu sonucu oluşan güvenli kalış süresi (*Available Safe Egress Time* — $ASET$) **8 dk (480 sn)** ise sistem **güvensizdir** ($ASET < RSET$). Mühendis, ek çıkış genişliği tasarlamalı ve yönlendirme ışıklı panoları ile anons süresini kısaltmalıdır.

**Bölüm B — Acil Çağrı Altyapısı Güvenilirliği:**
Yılda %99,0 erişilebilirliğe ($R = 0{,}99$) sahip tek bir haberleşme hattı yılda yaklaşık $365 \times 24 \times 0{,}01 = 87{,}6\text{ saat}$ kesinti riski taşır. Birbirinden fiziksel olarak bağımsız (örneğin fiber + uydu/telsiz) iki hat **paralel** bağlandığında:

$$R_{\text{sistem}} = 1 - (1 - 0{,}99)^2 = 0{,}9999 \quad (\%99{,}99 \implies \text{yılda } \approx 52{,}6\text{ dk})$$

Burada kritik mühendislik koşulu *ortak neden arızası (common-mode failure)* olmamasıdır: İki fiber kablo aynı menholden geçiyorsa sistem gerçekte paralel değil, **seri** gibi davranır.

---

## 4. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **"Daha fazla kamera daha güvenli mekân demektir" yanılgısı:** İzlenmeyen veya gecikme süresi müdahale süresinden uzun olan sensör ağları önleme sağlamaz; yalnızca bütçe tüketir ve mahremiyet riski doğurur.
2. **"Acil durumlarda insanlar kaçınılmaz olarak kaotik panik yapar" miti:** Kalabalık psikolojisi araştırmaları (ör. Mawson ve Drury) insanların çoğunlukla iş birliği eğiliminde olduğunu; asıl ezilme ve tıkanmaların **yanlış kapı geometrisi, yetersiz yönlendirme ve çelişkili anonslardan** kaynaklandığını gösterir.
3. **"Yedekli sistemler her zaman yüksek erişilebilirlik verir" hatası:** İki jeneratör aynı yakıt tankına veya aynı elektrik odasındaki su baskını riskine bağlıysa bağımsızlık varsayımı çöker.
4. **"Sadece olasılığı yüksek tehditlere odaklanmalıyız" yanılgısı:** Düşük olasılıklı fakat yıkıcı sonuçlu (*low-probability, high-consequence*) olaylar risk değerini baskılar; enerji ve hastane altyapıları bu olaylara göre esnek tasarlanır.

---

## 5. Öz Değerlendirme Soruları

1. Risk denkleminde $P(T) = 0{,}2$, $P(V \mid T) = 0{,}5$ ve $C = 10$ milyon TL ise beklenen yıllık risk nedir? Bariyer güçlendirme ile $P(V \mid T)$ değeri $0{,}1$'e indirildiğinde yıllık beklenen zarar kaç TL azalır?
   - *İpucu:* İlk ve ikinci risk değerlerini ayrı ayrı hesaplayıp aradaki farkı yatırım maliyetiyle kıyaslayın.
2. Fiziksel güvenlik tasarımında **algılama ($T_D$)** olmadan **geciktirme ($T_d$)** bariyeri (örneğin kalın çelik kapı) kurmak neden tek başına yetersizdir?
   - *İpucu:* Müdahale ekibinin harekete geçmesini tetikleyen zaman başlangıcının hangi anda oluştuğunu düşünün.
3. *ASET > RSET* eşitsizliğinde yer alan bileşenlerin her birini açıklayarak bir hastanede $RSET$'in neden bir ofis binasına göre daha uzun olduğunu yorumlayın.
   - *İpucu:* Hareket kısıtlılığı, yaşam destek cihazları ve yatay tahliye gereksinimlerini dahil edin.
4. İki bağımsız acil güç kaynağına sahip bir veri merkezinde neden hâlâ *ortak neden arızası (common-mode failure)* testi yapılır? İki somut örnek verin.
   - *İpucu:* Yakıt ikmali, transfer anahtarı (ATS), soğutma veya operatör hatası senaryolarını değerlendirin.
5. Tüm tehlikeler (*all-hazards*) yaklaşımı kurumsal bütçe ve eğitim planlamasında nasıl bir verimlilik sağlar?
   - *İpucu:* Deprem, sel ve kimyasal sızıntı senaryolarında ortak kullanılan komuta, iletişim ve lojistik modüllerini listeleyin.

---

## Kaynakça

- **Mary Lynn Garcia** (2008). *The Design and Evaluation of Physical Protection Systems* (2. baskı). Butterworth-Heinemann.
- **Daniel A. Crowl & Joseph F. Louvar** (2019). *Chemical Process Safety: Fundamentals with Applications* (4. baskı). Pearson.
- **NFPA** (2024). *NFPA 101: Life Safety Code*. National Fire Protection Association.
- **ISO** (2019). *ISO 22301: Security and Resilience — Business Continuity Management Systems*. International Organization for Standardization.
- **FEMA** (2017). *National Incident Management System (NIMS)*. U.S. Department of Homeland Security.
- **AFAD** (2022). *Türkiye Afet Müdahale Planı (TAMP)*. T.C. İçişleri Bakanlığı Afet ve Acil Durum Yönetimi Başkanlığı.
