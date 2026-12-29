[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Gemi İnşaatı: Temel Aksiyomlar ve Kuramsal Giriş
### *Gemi İnşaatı · Kademe 01 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Gemi inşaatı, bir çelik veya kompozit gövdenin yalnızca suda yüzmesini değil; dalga yükleri altında yapısal bütünlüğünü korumasını, en olumsuz deniz koşullarında dengesini yitirmemesini, verimli bir hidrodinamik dirençle ilerlemesini ve tersanede hatasız biçimde inşa edilmesini sağlayan disiplinlerarası bir mühendislik alanıdır. Her tekne, karadaki yapılardan farklı olarak hareketli, aşındırıcı ve yüksek enerjili bir sıvı ortamda çalışır. Bu nedenle Kademe 01 modülü; Arşimet kaldırma yasasından hidrostatik stabiliteye, gemi geometrisi tanımlarından blok imalatı toleranslarına ve tersane iş güvenliği kültürüne kadar ileri tasarım ve konstrüksiyon derslerinin yaslandığı kuramsal temeli inşa eder.

---

## 1. Epistemik Çekirdek ve Disiplinin Temelleri

Gemi inşaatı disiplininin çekirdek bilgi yapısı üç sarsılmaz ilkeye dayanır: fiziksel denge ve denizde güvenlik, endüstriyel standartlara uygun hassas üretim, ve tersane iş sağlığı ile güvenliği. Bir geminin yüzebilmesi yeterli değildir; küçük veya büyük açılarda yana yattığında kendini tekrar dik konuma getirebilecek pozitif bir başlangıç dengesine (stabiliteye), su sızdırmaz bölme düzenine ve yeterli friborda sahip olması gerekir. Denizcilik tarihindeki büyük kayıpların çoğu ağırlık merkezinin hesaplanandan yüksekte kalması, yük kayması veya su almış bölmelerdeki serbest yüzey etkisi gibi temel hidrostatik kuralların ihlalinden doğmuştur.

İkinci ilke olan hassas imalat ve klas kuralları, tersanedeki çizim masası ile kızak arasındaki köprüyü kurar. Bir gemi yüzlerce çelik levha, profil ve blokun binlerce metre kaynakla birleştirilmesiyle ortaya çıkar. Levha kalınlıklarındaki, kaynak nüfuziyetindeki veya blok hizalamasındaki küçük bir sapma yorulma çatlaklarına, korozyona veya titreşim problemlerine dönüşür. Bu yüzden uluslararası klas kuruluşlarının (Türk Loydu, DNV, Lloyd's Register, BV vb.) ve Uluslararası Denizcilik Örgütü'nün (IMO) kuralları tasarım ve üretimde bağlayıcı teknik anayasa işlevi görür.

Üçüncü ilke ise tersane ortamının yüksek riskli doğası nedeniyle taviz verilemeyen İSG ve kilitleme-etiketleme (LOTO) kültürüdür. Kapalı tanklara giriş, sıcak çalışma (kaynak-kesme), ağır blok kaldırma ve yüksekte çalışma tersanenin günlük gerçekleridir. Güvenlik prosedürleri üretimi yavaşlatan bir engel değil, sıfır kayıp ve sürdürülebilir kalite için üretim akışının ön koşuludur.

<!-- uaos:gorsel -->
![Gemi inşaatı ve deniz mühendisliği](../../../assets/lessons/shipbuilding.webp)

> **🔎 Kavram Odağı · Gemi inşaatı ve deniz mühendisliği** — Gemi inşaatı ve deniz mühendisliği, gemilerin, yatların, denizaltıların ve petrol platformları gibi açık deniz yapılarının tasarım, analiz ve üretim süreçlerini kapsayan bir mühendislik disiplinidir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Gemi_in%C5%9Faat%C4%B1_ve_deniz_m%C3%BChendisli%C4%9Fi)
>
> *Görsel: Winslow Homer · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Shipbuilding.png)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Biçimsel Modeller ve Aksiyomatik Çerçeve

### Arşimet İlkesi ve Deplasman Dengesi

Suda dengede duran bir gemiye iki temel düşey kuvvet etki eder: geminin toplam ağırlığı ($W$, yerçekimi merkezi $G$'den aşağı doğru) ve yer değiştiren suyun oluşturduğu kaldırma kuvveti ($\Delta$, sephiye merkezi $B$'den yukarı doğru). Statik denge için bu iki kuvvet eşit ve aynı düşey doğru üzerinde olmalıdır:

$$\Delta = \rho \cdot g \cdot \nabla$$

Burada $\Delta$ deplasman kuvvetini ($\text{N}$), $\rho$ suyun yoğunluğunu (tatlı su için $\approx 1000\text{ kg/m}^3$, deniz suyu için $\approx 1025\text{ kg/m}^3$), $g$ yerçekimi ivmesini ($9.81\text{ m/s}^2$) ve $\nabla$ geminin su altındaki hacmini ($\text{m}^3$) ifade eder. Kütle cinsinden deplasman doğrudan $m_{\Delta} = \rho \cdot \nabla$ (ton veya $\text{kg}$) şeklinde yazılır.

### Blok Katsayısı ($C_B$) ve Form Karakteristiği

Bir gemi gövdesinin dolgunluğunu veya narinliğini hızlıca kıyaslamak için su altı hacminin, su hattı boyu ($L_{WL}$), genişliği ($B$) ve draftı ($T$) ile oluşturulan dikdörtgenler prizmasının hacmine oranı kullanılır:

$$C_B = \frac{\nabla}{L_{WL} \cdot B \cdot T}$$

Blok katsayısı daima $0 < C_B < 1$ aralığındadır; yüksek hız gerektiren gemilerde narinlik nedeniyle düşük değerler, yüksek taşıma kapasitesi gerektiren yük gemilerinde ise dolgun gövde nedeniyle yüksek değerler tercih edilir.

### Enine Metasantrik Yükseklik ($GM$) ve Başlangıç Stabilitesi

Bir gemi küçük bir açıyla ($\theta$) yana yattığında sephiye merkezi ($B$) yeni bir konuma ($B'$) kayar ve kaldırma kuvvetinin etki çizgisi simetri eksenini metasantr ($M$) noktasında keser. Başlangıç dengesinin ölçüsü olan metasantrik yükseklik ($GM$), omurgadan itibaren ölçülen mesafelerle şöyle tanımlanır:

$$GM = KB + BM - KG, \quad BM = \frac{I_T}{\nabla}$$

Burada $KB$ omurgadan sephiye merkezine yükseklik, $KG$ omurgadan ağırlık merkezine yükseklik ve $I_T$ su hattı alanının boyuna eksene göre atalet momentidir. $GM > 0$ durumu kararlı dengeyi, $GM = 0$ kayıtsız dengeyi, $GM < 0$ ise kararsız (alabora eğilimli) dengeyi gösterir. Bu formül küçük açılar (yaklaşık $\theta \le 10^\circ$) ve su almayan sabit gövde varsayımı altında geçerlidir.

### Başlıca Gemi Tiplerinin Tipik Form Katsayıları

| Gemi Tipi | Tipik $C_B$ Aralığı | Öne Çıkan Tasarım Önceliği | Yapısal / Stabilite Notu |
| :--- | :--- | :--- | :--- |
| **Dökme Yük / Tanker** | $0.78 - 0.86$ | Maksimum yük hacmi ve düşük birim maliyet | Yüksek serbest yüzey riski, çift cidar |
| **Konteyner Gemisi** | $0.58 - 0.68$ | Yüksek seyir hızı ve güverte istifi | Geniş güverte yükü nedeniyle $KG$ hassasiyeti |
| **Yolcu / Ro-Ro** | $0.55 - 0.65$ | Konfor, hız ve yaralı stabilite güvenliği | Su geçirmez bölme ve araç güvertesi emniyeti |
| **Hızlı Tekne / Fırkateyn** | $0.45 - 0.55$ | Düşük dalga direnci ve manevra kabiliyeti | Narin gövde, yüksek hız-boy oranı |

---

## 3. Kavramsal İş Akışı ve Sistem Mimarisi

Modern tersanelerde gemi inşası, klasik olarak tekne iskeletinin kızakta tek tek çatılması yerine **modüler blok inşa** yöntemiyle yürütülür. Tasarım verileri doğrudan CAD/CAM ortamından CNC plazma/lazer kesim tezgâhlarına aktarılır; alt montaj panelleri oluşturulur, kaynak ve boyutsal kalite kontrolünden geçer, ardından raspa-boya ve ön donatım (boru, kablo tavası, havalandırma) işlemleri tamamlanarak kızak veya kuru havuzda birleştirilir.

```mermaid
flowchart LR
    A["Ön Dizayn, Hidrostatik ve Klas Onayı"] --> B["Detay CAD/CAM ve CNC Kesim"]
    B --> C["Panel ve Blok İmalatı + NDT Kaynak Kontrolü"]
    C --> D["Ön Donatım, Raspa ve Boya"]
    D --> E["Kızakta Blok Birleştirme ve Denize İndirme"]
    E -->|"Seyir Tecrübesi ve Meyil Deneyi"| F["Sertifikasyon ve Teslim"]
```

Bu zincirin en kritik doğrulama aşamalarından biri denize indirme sonrası yapılan **meyil deneyidir (*inclining experiment*)**. Kâğıt üzerinde hesaplanan $KG$ ve boş gemi ağırlığı, gerçek ağırlıkların sahada ölçülmesiyle teyit edilir ve klas onaylı stabilite kitapçığı bu verilerle kesinleştirilir.

---

## 4. Adım Adım Çözümlü Örnek ve Saha Uygulaması

### Problem: Basit Bir Kutu Mavnanın Deplasman ve Başlangıç Stabilitesi ($GM$) Hesabı

İnşası tamamlanan dikdörtgen prizma kesitli küçük bir servis mavnasının su hattı boyu $L = 20.0\text{ m}$, genişliği $B = 6.0\text{ m}$ ve deniz suyundaki ($\rho = 1025\text{ kg/m}^3$) draftı $T = 1.5\text{ m}$'dir. Yapılan ağırlık hesabında mavnanın ağırlık merkezinin omurgadan yüksekliği $KG = 2.10\text{ m}$ olarak bulunmuştur.

**Adım 1 — Su Altı Hacmi ve Deplasmanın Hesaplanması:**
Kutu kesitli mavnada $C_B = 1.0$'dır:
$$\nabla = L \cdot B \cdot T = 20.0 \times 6.0 \times 1.5 = 180.0\text{ m}^3$$
$$m_{\Delta} = \rho \cdot \nabla = 1.025\text{ t/m}^3 \times 180.0\text{ m}^3 = 184.5\text{ ton}$$

**Adım 2 — $KB$ Değerinin Bulunması:**
Homojen dikdörtgen kesitte sephiye merkezi draftın tam yarısındadır:
$$KB = \frac{T}{2} = \frac{1.5}{2} = 0.75\text{ m}$$

**Adım 3 — Su Hattı Atalet Momenti ($I_T$) ve Metasantrik Yarıçap ($BM$):**
Dikdörtgen su hattının boyuna eksene göre atalet momenti $I_T = \frac{L \cdot B^3}{12}$ bağıntısıyla hesaplanır:
$$I_T = \frac{20.0 \times 6.0^3}{12} = \frac{20.0 \times 216.0}{12} = 360.0\text{ m}^4$$
$$BM = \frac{I_T}{\nabla} = \frac{360.0\text{ m}^4}{180.0\text{ m}^3} = 2.00\text{ m}$$

**Adım 4 — $GM$ Değeri ve Güvenlik Yorumu:**
$$GM = KB + BM - KG = 0.75 + 2.00 - 2.10 = +0.65\text{ m}$$
Pozitif değer ($+0.65\text{ m}$) mavnanın başlangıçta kararlı dengede olduğunu gösterir. Ancak güverteye yüksek bir vinç veya ağır yük konulduğunda $KG$ artacak; aynı anda balast tanklarının kısmen dolu olması serbest yüzey etkisiyle sanal bir $KG$ artışı yaratıp $GM$'yi sıfırın altına çekebilecektir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

| Kavram Yanılgısı | Mühendislik Gerçeği | Tasarım / İşletme Sonucu |
| :--- | :--- | :--- |
| *“Ne kadar büyük $GM$ varsa gemi o kadar konforludur.”* | Aşırı yüksek $GM$, gemiyi dalgalara karşı çok “sert” (*stiff*) yapar; hızlı ve sarsıntılı yalpa periyodu doğurur. | Mürettebat konforu düşer ve yük bağlamalarına aşırı ivme biner. |
| *“Tatlı sudan deniz suyuna geçen gemi daha fazla batar.”* | Deniz suyunun yoğunluğu ($\approx 1025\text{ kg/m}^3$) tatlı sudan ($\approx 1000\text{ kg/m}^3$) büyüktür; aynı ağırlık daha az hacim taşırır. | Deniz suyuna geçince draft azalır; tersinde (nehre girişte) draft artar. |
| *“Kısmen dolu tank yalnızca ağırlık ekler, dengeye zarar vermez.”* | Yana yatma sırasında sıvının alçak tarafa akması sanal bir ağırlık merkezi yükselmesine (serbest yüzey etkisi) yol açar. | Görünürde yeterli $GM$ varken gemi beklenmedik şekilde alabora olabilir. |
| *“Kaynak dikişi dışarıdan pürüzsüzse içten de sağlamdır.”* | İç boşluk, cüruf kalıntısı veya nüfuziyet eksikliği gözle görülemez. | Kritik dikişler radyografik (RT) veya ultrasonik (UT) tahribatsız muayeneyle doğrulanmalıdır. |

Eleştirel bir bakış açısıyla, genç bir gemi inşa teknikeri için en büyük tuzak dijital CAD yazılımının ürettiği üç boyutlu modele mutlak güven duymaktır. Oysa tersanede kaynak çekmesi (deformasyon), kesim toleransı sapmaları ve montaj sırası gerçek gemiyi kâğıttaki modelden farklılaştırır. Sağlam bir üretim kültürü, sayısal hesapları saha ölçümü ve tahribatsız muayene verileriyle sürekli doğrulamayı gerektirir.

---

## 6. Öz Değerlendirme Soruları

1. Aynı deplasmana sahip bir yük gemisi tatlı su nehrinden tuzlu denize çıktığında draftı nasıl değişir? Arşimet ilkesiyle gerekçelendirin.  
   *İpucu:* $m_{\Delta} = \rho \cdot \nabla$ eşitliğinde kütle sabitken yoğunluk artınca hacmin nasıl değişeceğini inceleyin.
2. Enine metasantrik yükseklik ($GM$) bağıntısında genişliğin ($B$) küpüyle artan $I_T$ terimi, tekne tasarımında neden genişliği en kritik denge parametresi hâline getirir?  
   *İpucu:* $I_T = L B^3 / 12$ formülünde $B$'nin küçük bir yüzdesel artışının $BM$'ye etkisini düşünün.
3. Su hattı boyu $100\text{ m}$, genişliği $16\text{ m}$, draftı $6\text{ m}$ ve deplasman hacmi $6.720\text{ m}^3$ olan bir geminin blok katsayısını ($C_B$) hesaplayın ve bu değerin hangi gemi tipine uyduğunu yorumlayın.  
   *İpucu:* $C_B = \nabla / (L_{WL} \cdot B \cdot T)$ bağıntısını uygulayın.
4. Serbest yüzey etkisi bir tankın enine genişliğiyle nasıl ilişkilidir ve tersanede/gemide bu etkiyi azaltmak için hangi yapısal önlem alınır?  
   *İpucu:* Tankı boyuna perdelerle daha dar bölmelere ayırmanın atalet momentine etkisini değerlendirin.
5. Tersanede kapalı bir balast tankı içinde kaynak veya bakım yapılmadan önce hangi üç temel İSG adımı eksiksiz tamamlanmalıdır?  
   *İpucu:* Gaz ölçümü ve havalandırma, sıcak/kapalı alan izni ve dışarıda gözcü bulundurma süreçlerini düşünün.

---

## Kaynakça

- **Rawson, K. J. & Tupper, E. C.** — *Basic Ship Theory* (Vol. 1 & 2): Hidrostatik, stabilite, direnç ve yapısal mukavemetin temel kanonu.
- **Barrass, C. B. & Derrett, D. R.** — *Ship Stability for Masters and Mates*: Başlangıç stabilitesi, serbest yüzey etkisi ve meyil deneyi uygulamaları.
- **Tupper, E. C.** — *Introduction to Naval Architecture*: Gemi geometrisi, form katsayıları ve blok inşa esasları.
- **IMO** — *International Code on Intact Stability (2008 IS Code)*: Uluslararası stabilite kriterleri ve güvenlik sınırları.
- **Türk Loydu** — *Çelik Tekne İnşa Kuralları*: Levha kalınlıkları, kaynak standartları ve NDT muayene esasları.