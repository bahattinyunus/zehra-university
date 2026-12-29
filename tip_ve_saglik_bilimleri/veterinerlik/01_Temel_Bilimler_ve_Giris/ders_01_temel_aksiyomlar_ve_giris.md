[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Veterinerlik: Temel Aksiyomlar ve Kuramsal Giriş
### *Veterinerlik · Kademe 01 Ders ve Uygulama Modülü*

> *“İyi uygulayıcı hastalığı tedavi eder; büyük uygulayıcı ise hastayı bütünüyle anlar ve korur.” — **William Osler***

Bu modül, **Veterinerlik** (*Veteriner Hekimlik*) disiplinini ayakta tutan temel aksiyomları, **Tek Sağlık (*One Health*)** paradigmasını, türler arası fizyoloji-farmakoloji yasalarını, biyogüvenlik ve hayvan refahı ilkelerini tanıtır. Veteriner hekimlik; evcil, çiftlik, egzotik ve yaban hayvanlarının tanı, tedavi ve koruyucu hekimliğini yürütmenin yanında zoonotik hastalıkların kontrolü, hayvansal gıda güvenliği (çiftlikten sofraya) ve antimikrobiyal dirençle mücadele yoluyla doğrudan **insan ve ekosistem sağlığını** koruyan kritik bir tıp dalıdır. Kademe 02–04 arasındaki anatomi, patoloji, farmakoloji, iç hastalıkları, cerrahi ve sürü sağlığı dersleri bu zemin üzerine inşa edilir.

---

## 1. Epistemik Çekirdek İlkeler

İnsan tıbbından farklı olarak veteriner hekim, sözel öykü veremeyen ve fizyolojileri birbirinden radikal biçimde ayrılan **çoklu türlerle** (karnivor, omnivor, herbivor/ruminant, kanatlı, balık) çalışır:

- **Tek Sağlık (*One Health*) Aksiyomu:** İnsan, hayvan ve çevre sağlığı ayrılmaz bir bütündür. Küresel yeni çıkan bulaşıcı hastalıkların yaklaşık %60'ı zoonotik kökenli olup sürü sağlığı, vektör kontrolü ve gıda hijyeni halk sağlığının ilk savunma hattıdır.
- **Türlere Özgü Farmakoloji ve Kanıta Dayalı Uygulama:** Bir türde güvenli olan ilaç başka bir türde ölümcül olabilir (ör. kedide glukuronidasyon eksikliği nedeniyle parasetamol toksisitesi, sığırda veya tavşanda uygunsuz antibiyotikle rumen/çekum flora yıkımı). Kararlar güncel veteriner kılavuzlarına ve kanıt hiyerarşisine dayanır.
- **Hayvan Refahı (Beş Özgürlük / Beş Alan) ve Biyoetik:** Açlık ve susuzluktan, rahatsızlıktan, ağrı-hastalıktan, korku-stresten uzak olma ve doğal davranış sergileme özgürlükleri; ayrıca **akılcı antibiyotik kullanımı** (*kalıntı ve arınma süresi — withdrawal time*) temel etik sorumluluktur.
- **Biyogüvenlik ve Multidisipliner İş Birliği:** Kişisel koruyucu donanım, karantina, aşılama, kuduz/bruselloz/şarbon gibi ihbarı zorunlu hastalıkların bildirimi ve halk sağlığı/gıda mühendisliği ekipleriyle eşgüdüm zorunludur.

<!-- uaos:gorsel -->
![Veteriner hekim](../../../assets/lessons/veterinarian.webp)

> **🔎 Kavram Odağı · Veteriner hekim** — Veteriner hekim ya da eski adıyla baytar, veteriner tıp uygulamalarını uzmanlıkla yapan ve insan harici hayvanların üremelerinin engellenmesi veya arttırılmasına, beslenmelerine, hastalıklarına, rahatsızlıklarına ve yaralanmalarına uzmanlıkla müdahale eden, koruyucu hekimlik uygulamalarıyla hastalıkları ve bozuklukları daha… [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Veteriner_hekim)
>
> *Görsel: rawpixel.com · CC0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Surgery_performed_on_a_domestic_cat.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### 2.1 Kleiber'in Allometrik Metabolizma Yasası (Türler Arası Dozaj)
Farklı büyüklükteki hayvanlarda bazal metabolizma hızı ($BMR$) vücut kütlesiyle ($M$, $\mathrm{kg}$) doğrusal değil, **$M^{0{,}75}$** ile ölçeklenir:

$$BMR \approx 70 \cdot M^{0{,}75}\quad (\mathrm{kcal/g\ddot{u}n})$$

Bu nedenle küçük bir köpeğin veya kedinin kilogram başına enerji, sıvı ve birçok ilaç ihtiyacı dev bir sığırdan veya attan daha yüksektir; “her hayvana lineer $\mathrm{mg/kg}$” kuralı türler arası aktarımda tehlikeli hatalar üretebilir.

### 2.2 Bayesyen Sürü/Birey Tanı Güncellemesi ve İlaç Klirensi
Tanı testlerinin (ör. bruselloz serolojisi veya parvo hızlı testi) pozitif sonucunu yorumlarken prevalans mutlaka hesaba katılır:

$$P(D\mid T^+) = \frac{P(T^+\mid D)P(D)}{P(T^+)}$$

Tedavide kararlı durum plazma derişimi ($C_{ss} = R_0 / CL$) ve çiftlik hayvanlarında et/süt için **yasal arınma süresi** (doku derişiminin maksimum kalıntı limitinin `MRL` altına düşmesi için gereken süre) gözetilir.

### 2.3 Sıvı Tedavisi Temel Formülü (Dehidrasyon + İdame)
Akut sıvı açığı olan küçük hayvanlarda toplam 24 saatlik replasman:

$$V_{\text{açık}}\,(\mathrm{mL}) = \text{Vücut Ağırlığı (kg)} \times \%\text{Dehidrasyon (ondalık)} \times 1000$$

### 2.4 Başlıca Evcil Türlerin Temel Fizyolojik Referanslarının Karşılaştırması

| Tür | Vücut Sıcaklığı ($^\circ\mathrm{C}$) | Nabız (atım/dk) | Solunum (kez/dk) | Sindirim Özelliği | Kritik Farmakolojik Uyarı |
| :--- | :---: | :---: | :---: | :--- | :--- |
| **Kedi** | 38,0–39,2 | 140–220 | 20–30 | Zorunlu karnivor | Parasetamol/permetrin ölümcül toksik |
| **Köpek** | 37,5–39,2 | 70–140 | 15–30 | Omnivor-karnivor | Ksilitol, çikolata (teobromin) toksik |
| **Sığır (Yetişkin)** | 38,0–39,3 | 48–84 | 15–35 | Ruminant (ön mide) | Uzun süt/et arınma süreleri zorunlu |
| **At** | 37,2–38,2 | 28–44 | 8–16 | Arka bağırsak fermantasyon | Kolik ve laminitis hassasiyeti |

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart TD
    A["Başvuru & Anamnez (Hayvan Sahibi)\n(Tür, Irk, Aşı, Beslenme, Sürü Öyküsü)"] --> B["Fiziksel Muayene (TPR)\n(Ateş, Nabız, Solunum, CRT, Dehidrasyon)"]
    B --> C{"Acil / Zoonotik Kırmızı Bayrak?\n(Şok, Kuduz Şüphesi, İhbarı Zorunlu)"}
    C -->|"Evet"| D["Acil Stabilizasyon, İzolasyon\nve Gerekirse Resmi Bildirim"]
    C -->|"Hayır"| E["Ayırıcı Tanı & Hedefe Yönelik Tetkik\n(Hemogram, Biyokimya, Görüntüleme, PCR)"]
    E --> F["Türe Özgü Kanıta Dayalı Tedavi\n(Akılcı İlaç + Sıvı + Ağrı Kontrolü)"]
    F --> G["İzlem, Koruyucu Aşılama\nve Sahip/Yetiştirici Eğitimi"]
```

---

## 4. Adım Adım Çözümlü Uygulama: Dehidrate Köpekte Sıvı ve Enerji Hesabı

**Olgu:** $10\,\mathrm{kg}$ ağırlığında bir köpek kusma ve ishal nedeniyle kliniğe getirilmiştir. Mukozalar yapışkan, deri turgor testi yavaşlamış ve klinik dehidrasyon **%8 ($0{,}08$)** olarak tahmin edilmiştir. Günlük idame sıvı ihtiyacı bu boyuttaki bir köpek için yaklaşık $50\,\mathrm{mL/kg/g\ddot{u}n}$ kabul edilsin.

**Adım 1 — Sıvı Açığının (Defisit) Hesaplanması:**
$$V_{\text{açık}} = 10 \times 0{,}08 \times 1000 = \mathbf{800\,\mathrm{mL}}$$

**Adım 2 — 24 Saatlik İdame Sıvı Gereksinimi:**
$$V_{\text{idame}} = 10 \times 50 = \mathbf{500\,\mathrm{mL}}$$

**Adım 3 — Toplam 24 Saatlik Temel Sıvı Planı (Süregelen kusma/ishal kaybı ayrıca eklenmelidir):**
$$V_{\text{toplam}} = 800 + 500 = 1300\,\mathrm{mL} \implies \text{Ortalama hız} \approx \frac{1300}{24} \approx \mathbf{54\,\mathrm{mL/saat}}$$

**Adım 4 — Dinlenme Enerji Gereksinimi (Kleiber/RER):**
$$\mathrm{RER} = 70 \times 10^{0{,}75} = 70 \times 5{,}623 \approx \mathbf{394\,\mathrm{kcal/g\ddot{u}n}}$$

**Klinik Yorum:** Hasta şok tablosunda değilse açık 12–24 saatte dengeli kristaloid (ör. Laktatlı Ringer) ile yerine konur; kardiyak üfürüm veya böbrek yetmezliği şüphesinde aşırı yüklenme (*fluid overload*) açısından solunum hızı ve akciğer oskültasyonu sık izlenir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Kedi küçük bir köpektir; köpeğe verilen ilaç dozunu kiloya bölüp verebiliriz.”**  
   *Eleştirel Analiz:* Kedilerin karaciğerinde birçok toksik ve ilaç metabolitini temizleyen glukuronil transferaz enzimi eksiktir; ayrıca pire/kene için köpeklerde kullanılan permetrin damlaları kedide şiddetli nöbet ve ölüme yol açar.
2. **“Çiftlik hayvanlarında antibiyotik kullandığımız gün sütü veya eti hemen tüketilebilir.”**  
   *Eleştirel Analiz:* Her antibiyotiğin resmi **kalıntı arınma süresi** vardır. Bu süreye uyulmaması insanlarda alerji, toksisite ve küresel **antimikrobiyal direnç** krizini hızlandırır.
3. **“Aşılanmış bir hayvanda hastalık ihtimali sıfırdır; ayrıca evden hiç çıkmayan kediye aşı gerekmez.”**  
   *Eleştirel Analiz:* Aşılar yüksek koruma sağlar ama tam %100 değildir; ayrıca bazı etkenler (parvovirüs, panlökopeni) ayakkabı ve kıyafetlerle dışarıdan eve taşınabilir. Kuduz gibi zoonozlarda aşılama yasal ve halk sağlığı zorunluluğudur.

---

## 6. Öz Değerlendirme Soruları

1. **‘Tek Sağlık (*One Health*)’ yaklaşımını bir zoonotik hastalık (ör. kuduz veya bruselloz) üzerinden üç paydaşlı (insan–hayvan–çevre) olarak açıklayın.**  
   *İpucu: Rezervuar hayvan aşılama, insan maruziyet önleme ve gıda/çevre biyogüvenliğini ilişkilendirin.*
2. **Kleiber yasasına göre $16\,\mathrm{kg}$ ağırlığında bir köpeğin dinlenme enerji ihtiyacı ($\mathrm{RER}$) yaklaşık kaç $\mathrm{kcal/g\ddot{u}n}$'dür?**  
   *İpucu: $16^{0{,}75} = (16^{1/4})^3 = 2^3 = 8$ olduğundan hesaplamayı kolayca yapın ($70 \times 8$).*
3. **Çiftlik hayvanlarında antibiyotik tedavisinde ‘yasal arınma süresi’ (*withdrawal time*) kuralına uyulmazsa hangi iki halk sağlığı sorunu oluşur?**  
   *İpucu: Gıdada ilaç kalıntısı/alerji ve antimikrobiyal direnç (AMR) gelişimini tartışın.*
4. **%5 dehidrate $6\,\mathrm{kg}$ ağırlığında bir kedide (idame $50\,\mathrm{mL/kg/g\ddot{u}n}$) 24 saatlik toplam temel sıvı miktarını ve saatlik hızını hesaplayın.**  
   *İpucu: $V_{\text{açık}} = 300\,\mathrm{mL}$ ve $V_{\text{idame}} = 300\,\mathrm{mL}$ toplamını 24 saate bölün.*
5. **Prevalansı %1 olan bir sürüde %99 duyarlı ve %95 özgül bir tarama testi pozitif çıktığında gerçek hasta olma olasılığının neden düşük kaldığını açıklayın.**  
   *İpucu: Bayes formülünde sağlıklı %99'luk popülasyondan gelen %5'lik yalancı pozitif sayısını ($0{,}0495$) gerçek pozitiflerle ($0{,}0099$) karşılaştırın.*

---

## Kaynakça

- Ettinger, S. J., Feldman, E. C., & Côté, E. (2017). *Textbook of Veterinary Internal Medicine* (8th ed.). Elsevier.
- Constable, P. D., Hinchcliff, K. W., Done, S. H., & Grünberg, W. (2017). *Veterinary Medicine: A Textbook of the Diseases of Cattle, Horses, Sheep, Pigs and Goats* (11th ed.). Elsevier.
- Riviere, J. E., & Papich, M. G. (2018). *Veterinary Pharmacology and Therapeutics* (10th ed.). Wiley-Blackwell.
- World Organisation for Animal Health (WOAH). (2023). *Terrestrial Animal Health Code*. WOAH.
- World Health Organization (WHO), FAO, WOAH & UNEP. (2022). *One Health Joint Plan of Action (2022–2026)*.
- Loscalzo, J., Fauci, A., et al. (2022). *Harrison's Principles of Internal Medicine* (21st ed.). McGraw Hill.
