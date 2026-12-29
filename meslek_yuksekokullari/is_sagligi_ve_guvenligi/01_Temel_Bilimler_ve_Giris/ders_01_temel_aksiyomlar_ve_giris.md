[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 İş Sağlığı ve Güvenliği: Temel Aksiyomlar ve Kuramsal Giriş
### *İş Sağlığı ve Güvenliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Önlemek, ödemekten ve kaybetmekten her zaman daha insani, daha ahlaki ve daha ekonomiktir.” — **Bernardo Ramazzini’nin iş hekimliği geleneğine ithafen***

İş sağlığı ve güvenliği (İSG), çalışanların bedensel, ruhsal ve sosyal iyilik hâlini korumayı; iş kazaları ile meslek hastalıklarını ortaya çıkmadan önce sistematik olarak engellemeyi amaçlayan çok disiplinli bir bilim ve yönetim alanıdır. Modern İSG yaklaşımı “kaza kaderdir” ya da “dikkatsiz işçinin suçudur” şeklindeki çağ dışı anlayışı tümüyle reddeder. Bunun yerine tehlikeyi tanımlayan, riski nicel olarak ölçen, kontrol hiyerarşisini kaynaktan başlayarak uygulayan ve güvenlik kültürünü tüm organizasyona yayan proaktif bir mühendislik ve hukuk çerçevesi kurar. Bu giriş modülü, Kademe 02–04 arasındaki risk analizi, ergonomi, kimyasal/fiziksel etmenler ve 6331 sayılı kanun derslerinin yaslandığı aksiyomları ve hesap yöntemlerini tanıtır.

---

## 1. Epistemik Çekirdek ve Disiplinin Temelleri

İSG disiplini üç temel ilke üzerine inşa edilir: **önleme önceliği ve kontrol hiyerarşisi**, **tehlike ile riskin kesin ayrımı**, ve **sürekli iyileştirme (PUKÖ) ile katılım**. Tehlike, zarar verme potansiyeli taşıyan herhangi bir kaynak, durum veya eylemdir (örneğin açıkta duran elektrik panosu, gürültülü pres makinesi ya da toksik bir çözücü). Risk ise bu tehlikenin gerçekleşme olasılığı ile doğuracağı zararın şiddetinin bileşimidir. Kapatılmış, kilitlenmiş ve izole edilmiş bir kimyasal deposunda tehlike hâlâ mevcuttur, ancak kontrol tedbirleri sayesinde risk kabul edilebilir düzeye indirilmiştir.

İkinci temel aksiyom **Kontrol Hiyerarşisi**dir (ISO 45001). Bir riske karşı mücadelede ilk seçenek asla çalışanlara baret veya maske dağıtmak değildir. Etkililik sırası şöyledir: (1) **Ortadan kaldırma** (tehlikeyi tamamen yok etme), (2) **İkame** (tehlikeli olanı daha az tehlikeliyle değiştirme), (3) **Mühendislik kontrolleri** (kapalı sistem, havalandırma, makine koruyucusu, LOTO), (4) **İdari kontroller** (rotasyon, eğitim, iş izni, uyarı levhası) ve en son çare olarak (5) **Kişisel Koruyucu Donanım (KKD)**. KKD tehlikeyi ortadan kaldırmaz; yalnızca çalışanla tehlike arasında son ve kırılgan bir bariyer oluşturur.

Üçüncü ilke ise hukuki sorumluluk ve veri temelli sürekli iyileştirmedir. 6331 sayılı İş Sağlığı ve Güvenliği Kanunu uyarınca işveren, çalışanların işle ilgili sağlık ve güvenliğini sağlamakla yükümlüdür; iş güvenliği profesyonelleri ise bu süreci bilimsel ölçümlerle rehberlendirir. Ramak kala (*near-miss*) olayların cezalandırma korkusu olmadan raporlanması, büyük kazalardan önce sistemi uyaran en değerli erken istihbarat kaynağıdır.

<!-- uaos:gorsel -->
![Kişisel koruyucu ekipman](../../../assets/lessons/personal_protective_equipment.webp)

> **🔎 Kavram Odağı · Kişisel koruyucu ekipman** — Kişisel koruyucu ekipman, koruyucu giysi, kask, koruma gözlüğü veya kullanıcının vücudunu yaralanma ve enfeksiyon gibi dış tehlikelere karşı koruyacak şekilde tasarlanmış diğer giysi veya ekipmandır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Ki%C5%9Fisel_koruyucu_ekipman)
>
> *Görsel: Mstyslav Chernov · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:COVID-19_patient_wearing_scuba_mask_in_absence_of_available_artificial_lung_ventilation._Chernivtsi,_Ukraine.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Biçimsel Modeller ve Aksiyomatik Çerçeve

### Risk Büyüklüğü ve Fine-Kinney Yaklaşımı

Klasik $L$-tipi matriste risk ($R$), olasılık ($P$) ve şiddet ($S$) çarpımı olarak ifade edilir:

$$R = P \times S$$

Daha ayrıntılı saha değerlendirmelerinde ise maruziyet sıklığını (*frekans*, $F$) da hesaba katan **Fine-Kinney** yöntemi kullanılır:

$$R = P \times F \times S$$

Burada $R < 20$ önemsiz riski, $70 < R \le 200$ belirgin riski, $R > 400$ ise derhal işin durdurulmasını gerektiren çok yüksek riski temsil eder. Bu sayısal modeller öznel yargıyı yapılandırsa da gerçek ölçüm verisi (gürültü, toz, kimyasal buhar) olmadan tek başına kullanıldığında kör noktalar bırakabilir.

### İş Kazası Sıklık ve Ağırlık Oranları

Bir işletmenin İSG performansını yıllar içinde veya diğer firmalarla objektif biçimde karşılaştırmak için ham kaza sayısı yeterli değildir; toplam çalışma saati hesaba katılmalıdır. **Kaza Sıklık Oranı (KSO)**:

$$\mathrm{KSO} = \frac{\text{İş Kazası Sayısı} \times 1.000.000}{\text{Toplam Çalışma Saati}}$$

**Kaza Ağırlık Oranı (KAO)** ise kayıp iş günlerini ölçer:

$$\mathrm{KAO} = \frac{\text{Kayıp İş Günü Sayısı} \times 1.000}{\text{Toplam Çalışma Saati}}$$

### Fiziksel Maruziyet İlkesi: Gürültü ve Logaritmik Toplama

Endüstriyel ortamlarda gürültü desibel ($\text{dB}$) cinsinden logaritmik bir ölçekte ölçülür. Dolayısıyla ses basıncı düzeyindeki her $+3\text{ dB}$ artış, ortamdaki akustik enerjiyi yaklaşık **iki katına** çıkarır. Türkiye mevzuatında 8 saatlik günlük maruziyet eylem değerleri $80\text{ dB(A)}$ (en düşük), $85\text{ dB(A)}$ (en yüksek) ve maruziyet sınır değeri $87\text{ dB(A)}$ (KKD koruması dikkate alınarak) olarak tanımlanmıştır.

### Kontrol Hiyerarşisi Karşılaştırma Tablosu

| Basamak | Etkililik | Uygulama Örneği (Gürültülü / Tozlu Atölye) | Kısıt / Bağımlılık |
| :--- | :--- | :--- | :--- |
| **1. Ortadan Kaldırma** | En Yüksek | Gürültülü/tehlikeli ara işlemin tamamen kaldırılması | Her süreçte teknik olarak mümkün olmayabilir |
| **2. İkame** | Çok Yüksek | Toksik çözücü yerine su bazlı kimyasal kullanımı | Yeni kimyasalın ikincil riskleri taranmalıdır |
| **3. Mühendislik** | Yüksek | Lokal egzoz havalandırması, akustik kabin, sensör bariyeri | İlk yatırım ve periyodik bakım gerektirir |
| **4. İdari Kontrol** | Orta | Maruziyet süresi kısaltma, LOTO, eğitim, rotasyon | İnsan davranışına bağlıdır |
| **5. KKD** | En Düşük | Kulaklık, FFP3 maske, emniyet kemeri | Yanlış kullanımda sıfır koruma riski |

---

## 3. Kavramsal İş Akışı ve Sistem Mimarisi

ISO 45001 uyumlu bir İSG yönetim sistemi **PUKÖ (Planla – Uygula – Kontrol Et – Önlem Al)** döngüsüyle yaşayan dinamik bir yapıdır. Özellikle kritik bakım faaliyetlerinde enerjinin izole edilmesini sağlayan **LOTO (Kilitleme–Etiketleme)** protokolü kazaların önlenmesinde kilit mühendislik ve idari kontrol halkasıdır.

```mermaid
flowchart LR
    A["İşyerinde Tehlike Belirleme ve Mevzuat Taraması"] --> B["Risk Değerlendirmesi ve Ölçüm (Gürültü, Toz, Kimyasal)"]
    B --> C["Kontrol Hiyerarşisine Göre Önlem ve LOTO Planı"]
    C --> D["Eğitim, Sağlık Gözetimi ve Saha Uygulaması"]
    D --> E["Denetim, Ramak Kala Kaydı ve Kaza Analizi (KSO/KAO)"]
    E -->|"Sürekli İyileştirme (PUKÖ)"| B
```

İsviçre Peyniri (*Swiss Cheese*) kaza modeline göre ciddi iş kazaları tek bir hatanın değil, kurumsal tasarım, bakım, denetim ve KKD bariyerlerindeki “deliklerin” aynı anda hizalanmasının sonucudur. Bu nedenle birden fazla bağımsız savunma katmanı kurmak İSG'nin temel sistem aksiyomudur.

---

## 4. Adım Adım Çözümlü Örnek ve Saha Uygulaması

### Problem: Bir Üretim Tesisinde KSO, KAO ve Fine-Kinney Risk Değerlendirmesi

Orta ölçekli bir metal işleme fabrikasında $150$ çalışan, yılda kişi başı ortalama $2.000$ saat çalışmaktadır. Yıl içinde kayıt altına alınan iş kazası sayısı $9$ ve bu kazalara bağlı toplam kayıp iş günü sayısı $135$'tir. Aynı tesiste bakım sırasında elektrik panosunun enerjisi kesilmeden müdahale edilmesi senaryosu için Fine-Kinney puanlaması şu şekilde belirlenmiştir: olasılık $P = 3$ (mümkün ama sık değil), frekans $F = 6$ (günlük bakım teması), şiddet $S = 40$ (ölümcül sonuç).

**Adım 1 — Toplam Çalışma Saatinin Hesaplanması:**
$$\text{Toplam Saat} = 150 \times 2.000 = 300.000\text{ saat/yıl}$$

**Adım 2 — Kaza Sıklık Oranı (KSO):**
$$\mathrm{KSO} = \frac{9 \times 1.000.000}{300.000} = 30.0$$
Bu değer, her $1.000.000$ çalışma saatinde $30$ iş kazası meydana geldiğini gösterir ve sektör kıyaslamasında yüksek iyileştirme alanı olduğunu işaret eder.

**Adım 3 — Kaza Ağırlık Oranı (KAO):**
$$\mathrm{KAO} = \frac{135 \times 1.000}{300.000} = 0.45$$
Yani her $1.000$ çalışma saatine yaklaşık $0.45$ kayıp iş günü düşmektedir.

**Adım 4 — Fine-Kinney Skoru ve Kontrol Hiyerarşisi Kararı:**
$$R = P \times F \times S = 3 \times 6 \times 40 = 720$$
$R > 400$ olduğundan bu durum **tolerans gösterilemez (çok yüksek)** risk sınıfındadır. İş derhal durdurulur; mühendislik ve idari kontrol olarak **LOTO kilitleme-etiketleme prosedürü**, enerjisizlik doğrulama ölçümü, kapak açıldığında devreyi kesen *interlock* anahtarı ve son katman olarak yalıtkan eldiven/yüz siperi uygulanarak risk kabul edilebilir düzeye indirilir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

| Kavram Yanılgısı | Bilimsel İSG Gerçeği | Kurumsal Sonuç |
| :--- | :--- | :--- |
| *“Kaza olduysa mutlaka çalışanın dikkatsizliğindendir.”* | Kazaların büyük bölümü güvensiz ortam, zayıf ergonomi, yetersiz eğitim ve üretim baskısının birleşiminden doğar. | Kök neden çözülmez, aynı kaza başka bir çalışanda tekrar eder. |
| *“Çalışana KKD zimmetlemek işverenin tüm sorumluluğunu bitirir.”* | KKD kontrol hiyerarşisinin en son basamağıdır; mühendislik kontrolleri yapılmadan KKD'ye sığınmak mevzuata aykırıdır. | Hem hukuki yaptırım hem de ciddi yaralanma riski. |
| *“$80\text{ dB}$ ile $86\text{ dB}$ arasında çok küçük bir fark vardır.”* | Ölçek logaritmiktir; $6\text{ dB}$ artış akustik enerjiyi yaklaşık **dört katına** çıkarır. | Kalıcı gürültüye bağlı işitme kaybı. |
| *“Risk değerlendirmesi bir kez yazılıp dosyaya kaldırılan statik bir belgedir.”* | Süreç değişimi, yeni makine, kaza veya ramak kala sonrasında mutlaka güncellenmelidir. | Güncel olmayan analiz yeni tehlikelere karşı kör kalır. |

Eleştirel bir bakış açısıyla, “kâğıt üzerinde kusursuz ama sahada işlemez” güvenlik dosyaları gerçek bir güvenlik açığı yaratır. Gerçek İSG liderliği, mevzuat maddelerini kopyalamakta değil; çalışanların karar süreçlerine katıldığı, tehlikeyi bildiren kişinin desteklendiği ve üretimi güvenle durdurma yetkisinin fiilen korunduğu bir kurum kültürü kurmaktadır.

---

## 6. Öz Değerlendirme Soruları

1. Bir kaynak atölyesindeki metal dumanı tehlikesi için Kontrol Hiyerarşisi'nin beş basamağının her birine birer somut uygulama örneği yazın.  
   *İpucu:* Ortadan kaldırmadan KKD'ye doğru sıralayın; lokal egzoz havalandırmasını doğru basamağa yerleştirin.
2. Yıllık $500.000$ çalışma saatinde $5$ iş kazası ve $75$ kayıp iş günü yaşanan bir işletmenin KSO ve KAO değerlerini hesaplayın.  
   *İpucu:* KSO için $1.000.000$, KAO için $1.000$ çarpanını kullanın.
3. Gürültü düzeyinin $82\text{ dB(A)}$'dan $85\text{ dB(A)}$'ya çıkması çalışanın kulağına ulaşan akustik enerjiyi nasıl değiştirir ve mevzuatta hangi eşiği tetikler?  
   *İpucu:* $+3\text{ dB}$ kuralını ve en yüksek maruziyet eylem değerini hatırlayın.
4. *Swiss Cheese* (İsviçre Peyniri) modeline göre ramak kala (*near-miss*) olayların raporlanması büyük kazaları önlemede neden hayati öneme sahiptir?  
   *İpucu:* Hizalanan savunma boşluklarını kaza gerçekleşmeden önce tespit edip kapatma mantığını açıklayın.
5. Enerjili bir bakım alanında LOTO uygulamasında “kilitlemek ve etiketlemek” neden tek başına yeterli değildir?  
   *İpucu:* Gerilimin/basıncın gerçekten sıfır olduğunu test etme (*test before touch*) adımını ekleyin.

---

## Kaynakça

- **T.C. 6331 Sayılı İş Sağlığı ve Güvenliği Kanunu** ve ilgili uygulama yönetmelikleri (*Risk Değerlendirmesi, KKD, Gürültü, Kimyasal Maddeler*).
- **ISO 45001:2018** — *Occupational Health and Safety Management Systems*: PUKÖ döngüsü, liderlik ve çalışan katılımı.
- **Reason, J.** — *Managing the Risks of Organizational Accidents*: İsviçre Peyniri modeli ve insan hatasının sistemik analizi.
- **Alli, B. O. (ILO)** — *Fundamental Principles of Occupational Health and Safety*: Uluslararası İSG prensipleri ve önleme kültürü.
- **Goetsch, D. L.** — *Occupational Safety and Health for Technologists, Engineers, and Managers*: Fine-Kinney, KSO/KAO ve endüstriyel hijyen.