[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Endüstriyel Tasarım Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Endüstriyel Tasarım Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Ölçemediğiniz şeyi iyileştiremez, optimize etmediğiniz sistemi ölçekleyemezsiniz.” — **W. Edwards Deming***

Bu modül, **Endüstriyel Tasarım Mühendisliği** disiplinini ayakta tutan temel aksiyomları, kavramsal ürün tasarımını mekanik-üretim mühendisliği ve süreç optimizasyonuyla birleştiren köprü ilkeleri tanıtmaktadır. Bir ürünün yalnızca güzel görünmesi değil; milyonlarca adet enjeksiyon kalıplama veya sac şekillendirme hattında sıfıra yakın fireyle üretilmesi, mekanik yüke dayanması, ergonomik olması ve tedarik zincirinde rekabetçi maliyetle taşınabilmesi bu melez disiplinin temel problemidir. Kademe 02–04 arasındaki CAD/CAM/CAE, imalata uygun tasarım (DFMA), malzeme seçimi ve üretim sistemleri optimizasyonu dersleri bu aksiyomatik zemin üzerine kuruludur.

---

## 1. Disiplinin Epistemolojisi ve Çekirdek İlkeler

Endüstriyel tasarım mühendisliği, **insan merkezli tasarımın sezgisel keşif gücü ile mühendisliğin analitik optimizasyon disiplinini aynı masaya oturtur**. Klasik ürün geliştirme sürecinde tasarımcı biçimi çizer ve mühendise "bunu üret" derdi; sonuçta "duvarın üzerinden atılan tasarım" (*over-the-wall design*) nedeniyle maliyetli revizyonlar ve gecikmeler yaşanırdı. Bu kopuş üç çekirdek epistemik ilkeyle aşılır.

Birinci ilke **bütünsel sistem düşüncesi ve eşzamanlı mühendisliktir**. Parça sayısı, montaj süresi, kalıp karmaşıklığı, kullanıcı ergonomisi ve ambalaj lojistiği tek bir değer zinciri içinde eşzamanlı optimize edilir. Tasarım aşamasında kilitlenen kararlar, toplam ürün maliyetinin tipik olarak $\%70\text{–}80$'ini daha fabrika hattı kurulmadan belirler.

İkinci ilke **veriye dayalı karar verme ve parametrik doğrulamadır**. Kalite fonksiyon yayılımı (QFD), ağırlıklı karar matrisleri, sonlu elemanlar analizi (FEA), tolerans yığılma (stack-up) hesapları ve istatistiksel hipotez testleri; tasarım tartışmalarını kişisel beğeniden ölçülebilir mühendislik gerekçelerine taşır.

Üçüncü ilke **yalın, üretilebilir ve dayanıklı akıştır (DFMA & Muda eliminasyonu)**. Gereksiz vida/bağlantı elemanlarını azaltmak, simetrik/hata önleyici (*poka-yoke*) birleşimler kurgulamak ve modüler ürün mimarisi benimsemek hem imalat israfını keser hem de tedarik şoklarına karşı üretim hattını esnek kılar.

<!-- uaos:gorsel -->
![Bilgisayar destekli tasarım](../../../assets/lessons/computer_aided_design.webp)

> **🔎 Kavram Odağı · Bilgisayar destekli tasarım** — Bilgisayar destekli grafik-tasarım (İngilizce: Computer-aided design, CAD), bir tasarımın oluşturulmasına, değiştirilmesine, analizine veya optimizasyonuna yardımcı olmak için kullanılan bir yazılım programı. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Bilgisayar_destekli_tasar%C4%B1m)
>
> *Görsel: Thorsten Hartmann · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Schneckengetriebe.png)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomatik Çerçeve

Endüstriyel tasarım mühendisliğinde kavram seçimi, montaj verimliliği, hat dengesi ve malzeme/tedarik planlaması nicel modeller üzerinden yürütülür.

### 2.1. Kingman Kuyruk Yaklaşımı ve Üretim Akışı

Bir CNC veya hızlı prototipleme atölyesinde değişkenlik ($c_a, c_s$) ve makine doluluk oranı ($\rho$) yükseldikçe iş kuyruğu ve tasarım iterasyon beklemesi üstel büyür:

$$W_q \approx \left(\frac{\rho}{1 - \rho}\right)\left(\frac{c_a^2 + c_s^2}{2}\right)\frac{1}{\mu}$$

### 2.2. Ekonomik Sipariş / Üretim Lotu (EOQ) ve Doğrusal Optimizasyon

Kalıp/ayar (setup) maliyeti $S$ ile stok tutma maliyeti $H$ arasındaki optimum dengeyi belirleyen temel formül:

$$Q^* = \sqrt{\frac{2 D S}{H}}$$

Malzeme seçimi, çok kriterli maliyet–ağırlık–dayanım dengesi ve tedarik kaynağı atama kararları ise **Doğrusal Optimizasyon** kanonik biçiminde çözülür:

$$\min_{\mathbf{x}} \mathbf{c}^\top \mathbf{x} \quad \text{s.t. } A\mathbf{x} \ge \mathbf{b},\; \mathbf{x} \ge 0$$

### 2.3. Montaj Tasarım Verimliliği (Boothroyd–Dewhurst DFMA İndeksi)

Bir ürünün montaja uygunluğunu ölçen temel metrik, teorik minimum parça sayısının ($N_{\min}$) standart bir parçanın ideal montaj süresiyle ($t_{\text{ideal}} \approx 3\;\text{sn}$) çarpımının gerçek toplam montaj süresine ($t_{\text{top}}$) oranıdır:

$$E_{\text{ma}} = \frac{N_{\min} \cdot t_{\text{ideal}}}{t_{\text{top}}}$$

Bir parçanın "mutlaka ayrı parça" sayılması için üç sorudan en az birine "evet" yanıtı verilmelidir: (1) diğer parçaya göre göreli hareket yapıyor mu? (2) farklı bir malzeme olmak zorunda mı? (3) montaj/servis için sökülmesi gerekiyor mu?

| Model / Araç | Biçimsel İfade | Uygulama Alanı | Temel Kazanç / Risk |
| :--- | :--- | :--- | :--- |
| DFMA Verimliliği | $E_{ma} = (N_{\min} t_{\text{ideal}})/t_{\text{top}}$ | Parça konsolidasyonu ve montaj | Maliyet ve hata oranında düşüş |
| Kingman Yaklaşımı | $W_q \approx \frac{\rho}{1-\rho}\frac{c_a^2+c_s^2}{2}\frac{1}{\mu}$ | Prototip ve kalıp atölyesi akışı | $\%90+$ dolulukta darboğaz patlaması |
| EOQ Modeli | $Q^* = \sqrt{2DS/H}$ | Komponent satın alma / parti boyu | Aşırı stok veya sık kalıp değişimi |
| Doğrusal Programlama | $\min \mathbf{c}^\top \mathbf{x},\; A\mathbf{x} \ge \mathbf{b}$ | Malzeme, ağırlık ve maliyet dengesi | Alt-optimizasyon riskini giderme |
| Ashby Performans İndeksi | Örn. rijit kiriş için $M = E^{1/2}/\rho$ | CAD/malzeme seçimi | Ağırlık/maliyet optimizasyonu |

---

## 3. Kavramsal ve Operasyonel İş Akışı

Tasarım mühendisliği süreci; kullanıcı gereksinimlerinin teknik spesifikasyonlara çevrilmesinden parametrik 3B CAD, simülasyon, kalıp doğrulama ve SPC izlemeye uzanan eşzamanlı bir döngüdür.

```mermaid
flowchart LR
    A["Kullanıcı İhtiyacı & QFD / Veri Toplama"] --> B["Konsept, Karar Matrisi & Maliyet Hedefi"]
    B --> C["Parametrik 3B CAD & DFMA Analizi"]
    C --> D["FEA / Termal / Tolerans Simülasyonu"]
    D --> E["Prototip, DMAIC Pilot & Kullanıcı Testi"]
    E --> F["Kalıp / Seri Üretim & KPI / SPC İzleme"]
    D -->|"Gerilme / Montaj Hatası"| C
```

---

## 4. Adım Adım Çözümlü Örnek: Akıllı Ev Cihazında DFMA İyileştirmesi ve EOQ Maliyet Analizi

**Vaka Tanımı:** Küçük bir hava temizleyici gövdesinin ilk tasarımında toplam $22$ parça (gövde kabukları, metal braketler, $12$ adet vida ve rondela) kullanılmakta olup toplam montaj süresi $t_{\text{top},1} = 180\;\text{sn}$'dir. Boothroyd–Dewhurst analiziyle teorik minimum parça sayısının $N_{\min} = 6$ olduğu belirlenmiştir ($t_{\text{ideal}} = 3\;\text{sn}$). Yeniden tasarımla enjeksiyon kalıpta bütünleşik geçme tırnakları (snap-fit) ve kaburgalar eklenerek parça sayısı $9$'a, montaj süresi ise $t_{\text{top},2} = 72\;\text{sn}$'ye indirilmiştir. Ayrıca bu cihazın ana HEPA filtre modülü için yıllık talep $D = 18\,000\;\text{adet/yıl}$, sipariş verme maliyeti $S = 400\;\text{TL/sipariş}$ ve yıllık birim elde tutma maliyeti $H = 16\;\text{TL/adet/yıl}$'dır.

**Adım 1 — Önceki ve Yeni DFMA Montaj Verimliliğinin Hesabı:**
$$E_{ma,1} = \frac{6 \times 3}{180} = \frac{18}{180} = 0{,}10 \; (\%10{,}0)$$
$$E_{ma,2} = \frac{6 \times 3}{72} = \frac{18}{72} = 0{,}25 \; (\%25{,}0)$$
Montaj süresi $\%60$ kısalmış ($180 \to 72\;\text{sn}$), montaj verimliliği ise **$2{,}5$ katına** çıkmıştır. Yıllık $18\,000$ adet üretimde kazanılan işçilik süresi $18\,000 \times 108\;\text{sn} = 1\,944\,000\;\text{sn} = 540\;\text{saat/yıl}$ doğrudan tasarruftur.

**Adım 2 — HEPA Filtre Modülü İçin EOQ Hesabı:**
$$Q^* = \sqrt{\frac{2 D S}{H}} = \sqrt{\frac{2 \times 18\,000 \times 400}{16}} = \sqrt{\frac{14\,400\,000}{16}} = \sqrt{900\,000} \approx 949\;\text{adet/sipariş}$$
Yıllık optimum sipariş sayısı $D/Q^* = 18\,000 / 949 \approx 19\;\text{sipariş/yıl}$ ($\approx$ her $19$ günde bir).

**Adım 3 — Toplam Yıllık Stok + Sipariş Maliyeti:**
$$TC^* = \left(\frac{D}{Q^*}\right) S + \left(\frac{Q^*}{2}\right) H \approx (18{,}97 \times 400) + (474{,}3 \times 16) \approx 7\,589 + 7\,589 = 15\,179\;\text{TL/yıl}$$

**Yorum:** Dikkat edilirse EOQ optimum noktasında yıllık sipariş maliyeti ile yıllık elde tutma maliyeti birbirine tam eşittir ($\approx 7\,589\;\text{TL}$). Üstelik DFMA sayesinde düşen parça sayısı yalnızca montaj süresini değil, satın alma ve stok kalemlerini de daraltarak toplam tedarik zinciri karmaşıklığını küçültür.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

Endüstriyel tasarım mühendisliğinde yaygın bir yanılgı, **"DFMA'nın yalnızca en ucuz plastik ve geçme tırnağı (snap-fit) kullanmak olduğu"** düşüncesidir. Oysa sökülmesi gereken bir batarya veya tamir edilmesi beklenen bir motor kapağını kalıcı snap-fit ya da yapıştırıcıyla kapatmak döngüsel ekonomiyi ve servis edilebilirliği yok eder. İyi DFMA, servis gereksinimini daima dikkate alır.

İkinci yanılgı, **"3B CAD modelinde kusursuz görünen ve FEA'dan geçen bir parçanın seri üretimde de sorunsuz üretileceği"** sanısıdır. Plastik enjeksiyonda çıkma açısı (draft angle), eşit et kalınlığı ve çekme/çarpılma (warpage) hesaba katılmazsa parça kalıptan çıkmaz. Üçüncü yanılgı ise "ürün maliyetini seri üretime geçtikten sonra düşürmenin kolay olduğu" inancıdır; gerçekte tasarım dondurulduktan sonra yapılan tek bir kalıp revizyonu kavramsal aşamadaki bir değişikliğin on ila yüz katı maliyet çıkarır.

---

## 6. Öz Değerlendirme Soruları

1. Bir parçanın ayrı bir bileşen olarak kalmasının gerekip gerekmediğini sınayan Boothroyd–Dewhurst'ün üç temel sorusu nelerdir?  
   *İpucu:* Göreli hareket, farklı malzeme zorunluluğu ve sökülme/servis gereksinimini sıralayın.
2. Yıllık toplam maliyetin %70–80'inin neden fabrika imalatında değil tasarım aşamasında kilitlendiğini açıklayınız.  
   *İpucu:* Malzeme, tolerans, kalıp ve montaj mimarisi kararlarının sonraki esnekliği nasıl daralttığını tartışın.
3. Bir CAD modelinde "poka-yoke" (hata önleyici) montaj geometrisi nasıl oluşturulur? Somut bir örnek veriniz.  
   *İpucu:* Ters takılmasını engelleyen asimetrik pim veya USB konnektör mantığını düşünün.
4. Kingman yaklaşımına göre prototip 3B yazıcı/CNC atölyesinde kullanım oranı $\%95$'e çıktığında tasarım iterasyon hızı neden dramatik biçimde düşer?  
   *İpucu:* $\rho/(1-\rho)$ çarpanının büyümesini sayısal olarak gösterin.
5. EOQ hesabında yıllık sipariş maliyeti ($S$) düşürülürse (ör. dijital e-satın alma) optimum sipariş miktarı $Q^*$ nasıl değişir?  
   *İpucu:* $Q^* = \sqrt{2DS/H}$ formülündeki karekök ilişkisini yorumlayın.

---

## Kaynakça

1. Ulrich, K. T., Eppinger, S. D., & Yang, M. C. (2020). *Product Design and Development* (7th ed.). McGraw-Hill.
2. Boothroyd, G., Dewhurst, P., & Knight, W. A. (2011). *Product Design for Manufacture and Assembly* (3rd ed.). CRC Press.
3. Ashby, M. F. (2016). *Materials Selection in Mechanical Design* (5th ed.). Butterworth-Heinemann.
4. Hopp, W. J., & Spearman, M. L. (2011). *Factory Physics* (3rd ed.). Waveland Press.
5. Montgomery, D. C. (2019). *Introduction to Statistical Quality Control* (8th ed.). Wiley.
