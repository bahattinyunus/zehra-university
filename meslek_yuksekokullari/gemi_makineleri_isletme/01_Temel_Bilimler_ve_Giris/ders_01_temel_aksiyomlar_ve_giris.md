[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Gemi Makineleri İşletme: Temel Aksiyomlar ve Kuramsal Giriş
### *Gemi Makineleri İşletme · Kademe 01 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Gemi makineleri işletme, açık denizde dış dünyadan tamamen bağımsız çalışan yüzer bir enerji santralinin ve tahrik sisteminin kesintisiz, ekonomik ve güvenli biçimde yönetilmesidir. Bir gemi makine dairesi; ana dizel motorlar, yardımcı dizel jeneratörler, buhar kazanları, yakıt ve yağ separatörleri, soğutma suyu devreleri, hidrolik dümen makineleri ve sintine-balast pompalarından oluşan son derece yoğun bir termodinamik ve elektromekanik ekosistemdir. Karadaki bir fabrikada enerji kesintisi üretim duruşuyla sınırlı kalırken, fırtınalı bir denizde yaşanan ana makine veya dümen kaybı doğrudan geminin ve mürettebatın hayatına mal olabilir. Bu giriş modülü, ileri makine işletme ve vardiya mühendisliği derslerinin yaslandığı termodinamik, akışkanlar, elektrik ve emniyet aksiyomlarını kurar.

---

## 1. Epistemik Çekirdek ve Disiplinin Temelleri

Gemi makineleri işletmenin çekirdeği üç temel ilke etrafında örülür: enerji dönüşüm verimliliği, kestirimci/önleyici bakım disiplini ve sıfır toleranslı vardiya emniyeti. Bir denizcinin en temel görevi arızayı gerçekleştikten sonra onarmak değil, sıcaklık, basınç, titreşim, egzoz rengi ve yağ analizindeki ince sapmaları önceden okuyarak arızanın oluşumunu engellemektir. Makine dairesinde duyulan sesin tonundaki değişiklik veya soğutma suyu dönüş sıcaklığındaki birkaç derecelik artış, sistemin yardım çağrısıdır.

İkinci temel ilke, denizcilikte her devrenin yedeklilik ve izolasyon mantığıyla tasarlanmış olmasıdır. Kritik sistemler (örneğin yağlama yağı pompaları, yakıt besleme pompaları, dümen hidrolik üniteleri) daima *stand-by* (yedekte bekleyen) eşlenikleriyle birlikte kurulur. İşletme teknikeri yalnızca sistemin normal çalışma rejimini değil, birincil pompa devre dışı kaldığında valf dizilimini, basınç sınırlarını ve acil geçiş senaryolarını da karanlıkta dahi uygulayabilecek düzeyde kavramak zorundadır.

Üçüncü ilke ise çevresel uyum ve iş güvenliğidir. MARPOL sözleşmesi uyarınca sintine suyunun yağ ayırıcıdan (*Oily Water Separator*) geçirilip $15\text{ ppm}$ sınırının altında tahliye edilmesi, yakıt kükürt oranlarına uyulması ve egzoz emisyonlarının denetlenmesi yasal ve ahlaki bir zorunluluktur. Bunun yanında yüksek basınçlı yakıt hatları, sıcak buhar devreleri, dönen şaftlar ve yüksek gürültü nedeniyle KKD, kilitleme-etiketleme (LOTO) ve yangın güvenliği her müdahalenin değişmez başlangıcıdır.

<!-- uaos:gorsel -->
![Engine room](../../../assets/lessons/engine_room.webp)

> **🔎 Kavram Odağı · Engine room** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Engine_room)
>
> *Görsel: No machine-readable author provided. Clipper assumed (based on… · CC BY 2.5 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:DSCF0443.JPG)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Biçimsel Modeller ve Aksiyomatik Çerçeve

### Termodinamik Verim ve Özgül Yakıt Tüketimi (SFOC)

Ana dizel makineler kimyasal yakıt enerjisini mekanik şaft işine dönüştürür. Makinenin ürettiği efektif güç ($P_e$), tüketilen yakıt kütlesel debisi ($\dot{m}_f$) ve yakıtın alt ısıl değeri ($H_u$) cinsinden ısıl verim ($\eta_{th}$) aşağıdaki gibi tanımlanır:

$$\eta_{th} = \frac{P_e}{\dot{m}_f \cdot H_u}$$

Denizcilikte işletme ekonomisi en sık **Özgül Yakıt Tüketimi** ($\mathrm{SFOC}$) ile takip edilir:

$$\mathrm{SFOC} = \frac{\dot{m}_f}{P_e} \quad \left[\frac{\text{g}}{\text{kWh}}\right]$$

Modern büyük iki zamanlı ana makineler $\%50$'yi aşan ısıl verime ve $160 - 180\text{ g/kWh}$ civarında $\mathrm{SFOC}$ değerlerine ulaşabilirken, kalan enerjinin büyük bölümü egzoz gazı ve soğutma suyu üzerinden ısı olarak atılır. Atık ısının egzoz kazanı (*economizer*) ve taze su jeneratörüyle geri kazanılması enerji yönetiminin temel aksiyomudur.

### Şaft Gücü, Tork ve Kübik Pervane Yasası

Bir ana makinenin şaft gücü ($P$), tork ($T$) ve açısal hız ($\omega = 2\pi n / 60$) cinsinden:

$$P = T \cdot \omega = \frac{2\pi n T}{60}$$

Sabit hatveli bir pervanede gerekli güç devir sayısının yaklaşık küpüyle orantılıdır ($P \propto n^3$). Bu nedenle seyir hızını küçük bir oranda düşürmek (*slow steaming*) yakıt tüketiminde çarpıcı tasarruf sağlar.

### Hidrolik (Pascal) ve Elektriksel Temel Bağıntılar

Dümen makineleri ve vinç sistemleri kapalı akışkanlarda basınç iletimini tanımlayan Pascal ilkesine ($\frac{F_1}{A_1} = \frac{F_2}{A_2}$) dayanırken, yardımcı güç dağıtımı Ohm ve güç yasalarıyla ($V = I \cdot R$, üç fazlı sistemde $P = \sqrt{3} V I \cos\varphi$) yönetilir.

### Gemi Makine Dairesi Temel Yardımcı Sistemleri

| Sistem | Temel İşlev | Kritik İzlem Parametreleri | Yaygın Arıza Riski |
| :--- | :--- | :--- | :--- |
| **Ana Tahrik (Dizel)** | Pervane şaftına mekanik güç sağlama | Silindir egzoz sıcaklığı, turbo devri, yağ basıncı | Enjektör tıkanması, segman aşınması |
| **Yakıt & Separatör** | Su ve tortu ayırma, viskozite ayarı | Sıcaklık, geri basınç, akış hızı | Yanlış gravite diski, yüksek su oranı |
| **Soğutma Devresi (HT/LT)** | Motor ve yağ ısı yükünü denize atma | Giriş-çıkış $\Delta T$, genleşme tankı seviyesi | Eşanjör kirlenmesi, hava yapması |
| **Buhar & Yardımcı Kazan** | Yakıt ısıtma, yaşam mahalli ısıtma | Kazan basıncı, su seviyesi, tuzluluk | Düşük su, kireçlenme, alev kaybı |
| **Elektrik Santrali** | Yardımcı donanım ve aydınlatma | Frekans ($50/60\text{ Hz}$), gerilim, $\cos\varphi$, izolasyon | Senkronizasyon hatası, toprak kaçağı |

---

## 3. Kavramsal İş Akışı ve Sistem Mimarisi

Makine dairesi işletimi, vardiya devralmadan başlayıp bir sonraki vardiya devrine kadar süren disiplinli bir gözlem ve müdahale döngüsüdür. Vardiya devralındığında önce aktif makineler, *stand-by* pompaların konumu, kazan su seviyesi, tank dolulukları, alarm listesi ve makine jurnali (*engine room logbook*) incelenir. Herhangi bir bakım veya arıza müdahalesi öncesinde 5 adımlı teşhis protokolü işletilir.

```mermaid
flowchart LR
    A["Vardiya Devralma, Alarm ve LOTO Kontrolü"] --> B["Şematik İnceleme ve Parametre Kaydı"]
    B --> C["Belirti Gözlemi ve Ölçüm / Kök Neden Analizi"]
    C --> D["İzolasyon, Onarım ve Yedek Sistem Yönetimi"]
    D --> E["Yükte Fonksiyon Testi ve Jurnal Kaydı"]
    E -->|"Anormal Sapma / Yangın / Sintine"| F["Köprüüstü ve Başmühendise Bildirim"]
```

Bu mimarinin ayrılmaz parçası köprüüstü ile kurulan iletişimdir. Manevra öncesi hazırlıkta yardımcı jeneratörlerin paralel alınması, dümen makinesinin test edilmesi ve hava tüplerinin tam basınca doldurulması gerekir. Seyir sırasında ortaya çıkan ve hız düşürmeyi gerektiren her makine arızasında kaptan/vardiya zabiti derhal bilgilendirilmelidir.

---

## 4. Adım Adım Çözümlü Örnek ve Saha Uygulaması

### Problem: Ana Makine Yakıt Tüketimi, Isıl Verim ve Slow Steaming Etkisi

Bir kuru yük gemisinin ana dizel makinesi $90\text{ rpm}$ nominal devirde $P_e = 6.000\text{ kW}$ şaft gücü üretmektedir. Bu rejimde saatlik yakıt tüketimi $\dot{m}_f = 1.050\text{ kg/saat}$ ve kullanılan yakıtın alt ısıl değeri $H_u = 40.500\text{ kJ/kg}$ olarak ölçülmüştür.

**Adım 1 — Özgül Yakıt Tüketiminin ($\mathrm{SFOC}$) Hesaplanması:**
Önce yakıt debisini grama çevirelim: $\dot{m}_f = 1.050\text{ kg/saat} = 1.050.000\text{ g/saat}$.
$$\mathrm{SFOC} = \frac{1.050.000\text{ g/saat}}{6.000\text{ kW}} = 175.0\text{ g/kWh}$$
Bu değer büyük iki zamanlı bir ana makine için sağlıklı işletme aralığındadır.

**Adım 2 — Isıl Verimin ($\eta_{th}$) Hesaplanması:**
Birim tutarlılığı için yakıt debisini $\text{kg/s}$ birimine dönüştürelim:
$$\dot{m}_f = \frac{1.050}{3.600} \approx 0.2917\text{ kg/s}$$
Toplam yakıt ısıl gücü:
$$\dot{Q}_f = \dot{m}_f \cdot H_u = 0.2917\text{ kg/s} \times 40.500\text{ kJ/kg} \approx 11.812.5\text{ kW}$$
$$\eta_{th} = \frac{P_e}{\dot{Q}_f} = \frac{6.000}{11.812.5} \approx 0.508 \quad (\%50.8)$$

**Adım 3 — Devir $\%10$ Azaltıldığında (81 rpm) Kübik Yasa Tahmini:**
$P_2 / P_1 \approx (n_2 / n_1)^3 = (0.90)^3 = 0.729$.
Yani hızda yalnızca $\%10$ civarında bir azalma, pervane güç ihtiyacını yaklaşık $\%27$ düşürerek $P_2 \approx 4.374\text{ kW}$ seviyesine indirir. Günlük tonaj bazında bu yaklaşım hem yakıt maliyetinde hem de $\text{CO}_2$ emisyonunda büyük tasarruf sağlar.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

| Kavram Yanılgısı | Termodinamik ve İşletme Gerçeği | Olası Arıza / Risk |
| :--- | :--- | :--- |
| *“Soğutma suyunu ne kadar soğuk tutarsak motor o kadar iyi korunur.”* | Aşırı düşük soğutma suyu sıcaklığı silindir gömleğinde kükürt asitlerinin yoğuşmasına yol açar (*cold corrosion*). | Gömlek ve segmanlarda hızlanmış korozif aşınma. |
| *“Alarmı susturmak sorunu geçici olarak çözer.”* | Alarm, fiziksel sınırın aşıldığının belirtisidir; kök neden ölçülmeden sürdürülen çalışma zincirleme hasar üretir. | Krank mili yatak sarması veya kazan patlaması. |
| *“Separatörden geçen yakıtta su ve partikül tamamen sıfırlanmıştır.”* | Yüksek debi veya yanlış sıcaklık/gravite diski ayarı ayırma verimini hızla düşürür. | Yakıt pompası ve enjektörlerde kavitasyon/aşınma. |
| *“Otomatik kumanda paneli varsa düzenli makine dairesi turuna gerek yoktur.”* | Sensörler arızalanabilir veya sensörün bulunmadığı noktalarda küçük yakıt/yağ sızıntıları başlayabilir. | Sıcak egzoz manifolduna damlayan yağ kaynaklı yangın. |

Eleştirel bir bakış açısıyla, vardiya disiplinindeki en büyük tehlike “alışkanlık körlüğü”dür: aylarca sorunsuz çalışan bir sistemde parametrelerin yavaşça kayması (trend değişimi) gün içinde fark edilmez. Bu nedenle makine jurnalindeki değerler yalnızca anlık sınırlarla değil, önceki haftaların bazal değerleriyle karşılaştırılarak analiz edilmelidir.

---

## 6. Öz Değerlendirme Soruları

1. Gemi makine dairesindeki kritik yardımcı pompaların *stand-by* düzeniyle çiftlenmesinin işletme güvenliği açısından temel gerekçeleri nelerdir?  
   *İpucu:* Açık denizde tamir süresini ve ana makine yağlama kaybının saniyeler içindeki etkisini düşünün.
2. Özgül yakıt tüketimi $180\text{ g/kWh}$ olan bir ana makine $4.500\text{ kW}$ yükte 24 saat boyunca çalışırsa günde kaç ton yakıt tüketir?  
   *İpucu:* Önce saatlik tüketimi gram cinsinden hesaplayıp $24$'le çarpın ve $10^6$'ya bölerek tona çevirin.
3. Kübik pervane yasasına göre gemi devrini $\%20$ azaltmak teorik olarak şaft güç ihtiyacını yaklaşık yüzde kaç düşürür?  
   *İpucu:* $(0.80)^3$ oranını hesaplayın.
4. Sıcak bir dizel motorda soğutma suyu sıcaklığının üretici değerinin çok altına indirilmesi neden zararlıdır?  
   *İpucu:* Yanma gazlarındaki sülfürik asit yoğuşma noktasını (çiğ noktası) hatırlayın.
5. Elektrik jeneratörlerini paralel bağlamadan (senkronize etmeden) önce hangi dört elektriksel koşulun sağlanması zorunludur?  
   *İpucu:* Gerilim büyüklüğü, frekans, faz sırası ve faz açısı eşitliğini kontrol edin.

---

## Kaynakça

- **Taylor, D. A.** — *Introduction to Marine Engineering*: Gemi ana ve yardımcı makineleri, soğutma, yakıt ve elektrik sistemleri.
- **Woodyard, D.** — *Pounder's Marine Diesel Engines and Gas Turbines*: İki ve dört zamanlı deniz dizellerinde verim, $\mathrm{SFOC}$ ve bakım.
- **Çengel, Y. A. & Boles, M. A.** — *Termodinamik: Mühendislik Yaklaşımıyla*: Isıl verim, ısı transferi ve atık ısı geri kazanımı.
- **IMO** — *MARPOL Annex I & Annex VI*: Sintine suyu deşarj limitleri ($15\text{ ppm}$) ve emisyon kuralları.
- **STCW Sözleşmesi** — *Makine Vardiyası Standartları*: Uluslararası vardiya, güvenlik ve acil durum yeterlilikleri.