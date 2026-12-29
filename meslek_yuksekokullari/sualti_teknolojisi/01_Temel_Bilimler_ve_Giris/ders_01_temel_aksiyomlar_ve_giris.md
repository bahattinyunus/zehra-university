[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Sualtı Teknolojisi: Temel Aksiyomlar ve Kuramsal Giriş
### *Sualtı Teknolojisi · Kademe 01 Ders ve Uygulama Modülü*

> *“Deniz altında hata için ikinci bir şans yoktur; her metre derinlik, fizik yasalarına duyulan saygıyı sınar.” — **Jacques-Yves Cousteau***

Bu modül, **Sualtı Teknolojisi** disiplinini ayakta tutan temel aksiyomları, hidrostatik basınç ve gaz yasalarını, kaldırma mekaniğini ve endüstriyel dalış güvenliği ilkelerini tanıtmaktadır. Liman inşaatlarından denizaltı boru hatlarının tahribatsız muayenesine, sualtı kaynak-kesim işlemlerinden uzaktan kumandalı araç (ROV) operasyonlarına kadar tüm ticari dalış faaliyetleri; insan fizyolojisinin yüksek basınç altındaki sınırlarının ve sualtı ekipmanlarının mühendislik güvenliğinin kusursuz yönetimini gerektirir. Kademe 02–04 arasındaki dekompresyon planlaması, sualtı inşaatı, hiperbarik tıp temelleri ve gaz karışımları dersleri bu aksiyomatik zemin üzerine kuruludur.

---

## 1. Disiplinin Epistemolojisi ve Çekirdek İlkeler

Sualtı teknolojisinin epistemolojisi, **kara atmosferi için evrimleşmiş bir organizmayı ve elektromekanik sistemleri yüksek basınçlı, düşük görüşlü, yüksek ısı iletkenlikli bir ortamda işletme** problemine dayanır. Su, havadan yaklaşık $800$ kat daha yoğun ve ısıyı yaklaşık $25$ kat daha hızlı ileten bir ortamdır. Bu fiziksel gerçeklik disiplini üç çekirdek ilke üzerine inşa eder.

İlk ilke **koşulsuz dalış güvenliği, LOTO ve yedeklilik kültürüdür**. Yüzeyden beslemeli ticari dalışta (SSDS), dalgıcın hava kaynağına (umbilikal), haberleşmesine ve acil durum tüpüne (bail-out bottle) yönelik her müdahale çift kontrol ve iş öncesi risk değerlendirmesiyle yapılır. Dalış sahasındaki vinçler, hidrolik güç üniteleri, sualtı kesim trafoları ve gemi pervaneleri kilitleme-etiketleme (LOTO) prosedürleriyle izole edilmeden hiçbir dalgıç suya indirilmez.

İkinci ilke **gaz yasalarına ve dekompresyon disiplinlerine mutlak sadakattir**. Basınç arttıkça solunan gazların yoğunluğu ve doku çözünürlüğü yükselir; dolayısıyla azot narkozu, oksijen zehirlenmesi ve çıkış sırasında dekompresyon hastalığı (vurgun) riski doğrudan fizik yasalarından doğar. Bu tehlikeler cesaretle değil, doğru hesaplanmış dalış tabloları, derinlik-zaman profilleri ve basınç odası hazırlığıyla yönetilir.

Üçüncü ilke **ölçüm, ekipman bakımı ve standartlara uygun sualtı işçiliğidir**. Regülatör ara basınçları, hidrolik hortum testleri, katodik koruma potansiyel ölçümleri ve kaynak dikişi kontrolleri TS/EN/IMCA standartlarına göre kayıt altına alınır. Sualtı görüşünün sınırlı olduğu durumlarda teknik resim hakimiyeti ve yüzeyle net sesli iletişim hatayı önleyen en güçlü araçlardır.

<!-- uaos:gorsel -->
![Aletli dalış](../../../assets/lessons/scuba_diving.webp)

> **🔎 Kavram Odağı · Aletli dalış** — Donanımlı (aletli) dalış, sualtında nefes almak için özel donanımların kullanıldığı dalış türüdür. Scuba diving, sualtında bağımsız ve taşınabilen bir tüpte taşıdığımız basınçlı hava ve/ veya gazların ortam basıncına regüle edilerek solunmasını sağlayan sistemi tarif eder. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Aletli_dal%C4%B1%C5%9F)
>
> *Görsel: Soljaguar · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Underwater_photograph_of_a_recreational_scuba_diver_in_Playa_del_Carmen_2006.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Matematiksel Modeller ve Aksiyomatik Çerçeve

Sualtı mühendisliği ve ticari dalış planlaması; akışkanlar statiği, ideal gaz yasaları, elektriksel/hidrolik güç dengesi ve çözünürlük kurallarından türetilen temel bağıntılarla yürütülür.

### 2.1. Hidrostatik Basınç ve Mutlak Basınç

$h$ derinliğinde ($\text{m}$), yoğunluğu $\rho$ olan su sütununun oluşturduğu hidrostatik basınç ile atmosfer basıncının ($P_0 \approx 1\;\text{bar}$) toplamı **mutlak basıncı** ($P_{\text{abs}}$) verir:

$$P_{\text{abs}} = P_0 + \rho g h$$

Pratik deniz suyu hesabında ($\rho \approx 1\,025\;\text{kg/m}^3$) her $10\;\text{m}$ derinlik yaklaşık $1\;\text{bar}$ ($\approx 1\;\text{ATA}$) ilave basınç yaratır; yani $30\;\text{m}$ derinlikteki mutlak basınç $P_{\text{abs}} \approx 4\;\text{bar}$ düzeyindedir.

### 2.2. Boyle–Mariotte ve Dalton Kısmi Basınç Yasaları

Sabit sıcaklıkta belirli miktardaki gazın hacmi mutlak basınçla ters orantılıdır:

$$P_1 V_1 = P_2 V_2$$

Bu yasa akciğer barotravması riskinin neden en fazla yüzeye yakın ilk $10\;\text{m}$'de ($1 \to 2\;\text{ATA}$, $\%100$ hacim değişimi!) yüksek olduğunu açıklar. Gaz karışımlarının fizyolojik etkisini ise **Dalton Yasası** belirler; bir bileşen gazın kısmi basıncı ($P_i$), o gazın mol/hacim kesri ($f_i$) ile ortam mutlak basıncının çarpımıdır:

$$P_i = f_i \cdot P_{\text{abs}}$$

### 2.3. Arşimet Kaldırma Kuvveti, Pascal ve Elektrik Güç Yasaları

Sualtı kaldırma balonları (lift bag) ve yapı elemanlarının yüzerlik hesabı Arşimet ilkesiyle ($F_b = \rho_{\text{su}} \cdot g \cdot V_{\text{taşan}}$), sualtı hidrolik aletlerinin kuvvet aktarımı Pascal ilkesiyle ($F_1/A_1 = F_2/A_2$), ROV ve aydınlatma devrelerinin kontrolü ise Ohm ve Güç yasalarıyla ($V = I \cdot R,\; P = V \cdot I$) hesaplanır. Ayrıca her ekipman arızasında **5-Adım Arıza Teşhisi** (güvenliği sağla → belirtiyi gözle → ölç → onar → yükte test et) uygulanır.

| Yasa / İlke | Matematiksel Bağıntı | Tipik Sualtı Örneği | Güvenlik / Tasarım Sınırı |
| :--- | :--- | :--- | :--- |
| Hidrostatik Basınç | $P_{\text{abs}} = P_0 + \rho g h$ | $10\;\text{m} \approx +1\;\text{bar}$ | Ekipman ve kask derinlik derecesi |
| Boyle Yasası | $P_1 V_1 = P_2 V_2$ | Tüp hava tüketimi, çıkışta genleşme | Nefes tutarak çıkışta akciğer yırtılması |
| Dalton Yasası | $P_i = f_i \cdot P_{\text{abs}}$ | Havada $f_{O_2}=0{,}21$, $f_{N_2}=0{,}79$ | $P_{O_2} > 1{,}4\text{–}1{,}6\;\text{bar}$ (MSS toksisitesi) |
| Arşimet İlkesi | $F_b = \rho g V$ | Kaldırma balonu boyutlandırması | Kontrolsüz hızlı yükseliş riski |
| Ohm & Pascal | $V=IR$, $F_1/A_1 = F_2/A_2$ | ROV güç hattı ve hidrolik kesici | Kaçak akım ve hortum patlaması |

---

## 3. Kavramsal ve Operasyonel İş Akışı

Ticari bir sualtı operasyonu, dalgıcın suya girişinden çok önce dalış planının, acil durum senaryosunun ve yüzey destek donanımının doğrulanmasıyla başlar; her adım dalış amiri (supervisor) kontrolünde ve kayıtlı biçimde yürütülür.

```mermaid
flowchart LR
    A["İş Emri, Risk Analizi & LOTO"] --> B["Dalış Tablosu & Gaz / Ekipman Testi"]
    B --> C["İniş, İletişim & Çalışma Kontrolü"]
    C --> D["Sualtı Görev (Montaj / Muayene / Kaynak)"]
    D --> E["Kontrollü Çıkış & Dekompresyon"]
    E --> F["Dalış Sonu Kontrol, Kayıt & 5S"]
    C -->|"Gaz / İletişim Arızası"| G["Bail-out Geçişi & Acil Çıkış"]
```

---

## 4. Adım Adım Çözümlü Örnek: $30\;\text{m}$ Deniz Dalışında Hava Tüketimi, Kısmi Basınç ve Kaldırma Balonu Hesabı

**Vaka Tanımı:** Tuzlu suda ($\rho = 1\,025\;\text{kg/m}^3$, $g = 9{,}81\;\text{m/s}^2$) $h = 30\;\text{m}$ derinlikte boru hattı kelepçesi montajı yapacak bir dalgıcın yüzeydeki solunum dakikası (SAC) değeri $25\;\text{L/dk}$ olarak belirlenmiştir. Çalışma süresi $t = 20\;\text{dk}$'dır ve standart hava ($\%21\;O_2$, $\%79\;N_2$) solunmaktadır. Aynı operasyonda kütlesi $m = 600\;\text{kg}$ ve hacmi $V_c = 0{,}10\;\text{m}^3$ olan çelik bir flanş parçasını kaldırmak için gerekli minimum kaldırma balonu hacmi de hesaplanacaktır.

**Adım 1 — Mutlak Basınç Hesabı:**
$$P_{\text{abs}} = 101\,325 + (1\,025 \times 9{,}81 \times 30) \approx 402\,983\;\text{Pa} \approx 4{,}03\;\text{bar}$$
Pratik dalış hesabında yaklaşık $4{,}0\;\text{ATA}$ kabul edilir.

**Adım 2 — Gerçek Hava Tüketimi (RMV) ve Toplam Gaz Hacmi:** Dalgıcın $4{,}0\;\text{ATA}$ ortam basıncındaki eşdeğer yüzey hacmi (Boyle yasası gereği):
$$\dot{V}_{30\text{m}} = \text{SAC} \times P_{\text{abs}} = 25 \times 4{,}03 \approx 100{,}8\;\text{L/dk}$$
$20\;\text{dk}$ dip süresi için gereken toplam yüzey eşdeğeri hava hacmi:
$$V_{\text{toplam}} = 100{,}8 \times 20 \approx 2\,016\;\text{L}$$
Eğer bu görev $12\;\text{L}$ hacimli bir tüple bağımsız yapılsaydı tüpün $168\;\text{bar}$'lık kısmı yalnızca dip süresinde tüketileceğinden rezerv/çıkış payıyla tek tüp **yetersiz** kalacaktır; bu yüzden yüzeyden besleme veya çift tüp zorunludur.

**Adım 3 — Dalton Kısmi Basınçları:**
$$P_{O_2} = 0{,}21 \times 4{,}03 \approx 0{,}85\;\text{bar}, \qquad P_{N_2} = 0{,}79 \times 4{,}03 \approx 3{,}18\;\text{bar}$$
$P_{O_2} = 0{,}85\;\text{bar}$ değeri oksijen zehirlenmesi sınırının ($1{,}4\;\text{bar}$) oldukça altındadır; ancak $P_{N_2} = 3{,}18\;\text{bar}$ düzeyi hafif azot narkozu başlangıç bölgesine yaklaştığından dalgıç dikkati yakından izlenmelidir.

**Adım 4 — Flanş İçin Minimum Kaldırma Balonu Hacmi:** Flanşın havadaki ağırlığı $W = 600 \times 9{,}81 = 5\,886\;\text{N}$, kendi hacminin oluşturduğu su kaldırma kuvveti $F_{b,c} = 1\,025 \times 9{,}81 \times 0{,}10 \approx 1\,006\;\text{N}$'dur. Suyun içindeki net ağırlığı:
$$W_{\text{net}} = 5\,886 - 1\,006 = 4\,880\;\text{N}$$
Bunu dengelemek için gereken minimum hava hacmi:
$$V_{\text{balon}} = \frac{4\,880}{1\,025 \times 9{,}81} \approx 0{,}485\;\text{m}^3 = 485\;\text{L}$$

**Yorum:** Uygulamada güvenlik ve kontrollü çekiş için en az $500\text{–}1\,000\;\text{L}$ kapasiteli, aşırı basınç tahliye valfli bir kaldırma balonu seçilir; flanş yükselmeye başladığında balon içindeki hava Boyle yasasıyla genleşeceğinden tahliye valfi hayati önem taşır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

Sualtı teknolojisinde en tehlikeli yanılgı, akciğer barotravmasının yalnızca çok derin dalışlarda gerçekleşeceğini sanmaktır. Oysa Boyle yasasına göre mutlak basıncın göreceli değişimi en dik **sığ suda** olur: $40\;\text{m}$'den $30\;\text{m}$'ye çıkmak basıncı $5 \to 4\;\text{ATA}$ ($\%25$ genleşme) değiştirirken, $10\;\text{m}$'den yüzeye ($0\;\text{m}$) çıkmak basıncı $2 \to 1\;\text{ATA}$ ($\%100$ hacim artışı) değiştirir. Bu nedenle $3\;\text{m}$'lik bir havuzda bile nefes tutarak yükselmek akciğer yaralanması riski taşır.

İkinci yanılgı, "kaldırma balonu ne kadar büyükse o kadar güvenlidir" düşüncesidir. Aşırı büyük bir balon tamamen şişirildiğinde yükseliş sırasında hızlanan kontrolsüz bir füze etkisi yaratır ve yüzeye fırlayarak hem dalgıcı hem de su üstündeki destek teknesini riske atar. Üçüncü yanılgı ise sualtında elektrik akımının karadaki gibi davrandığını varsaymaktır; tuzlu suyun yüksek iletkenliği nedeniyle izolasyonu zedelenmiş kablolar ve sualtı kaynak ekipmanları yalnızca doğru polarite, kaçak akım koruması ve şalter disipliniyle güvenle çalıştırılabilir.

---

## 6. Öz Değerlendirme Soruları

1. Bir dalgıç $40\;\text{m}$ derinlikte hava solurken $P_{O_2}$ ve $P_{N_2}$ kısmi basınçları yaklaşık kaç $\text{bar}$ olur?  
   *İpucu:* $P_{\text{abs}} \approx 5{,}0\;\text{ATA}$ alıp Dalton yasasını uygulayın.
2. Kapalı tabanlı bir kaldırma balonunun tahliye valfi tıkalı olursa $30\;\text{m}$'den $10\;\text{m}$'ye çıkışta içindeki gazın hacmi ideal olarak nasıl değişir?  
   *İpucu:* $P_1 V_1 = P_2 V_2$ oranını $4\;\text{ATA}$'dan $2\;\text{ATA}$'ya göre hesaplayın.
3. Tatlı su (ör. baraj gölü, $\rho \approx 1\,000\;\text{kg/m}^3$) ile deniz suyunda aynı cisim neden farklı kaldırma kuvvetine maruz kalır?  
   *İpucu:* Arşimet bağıntısındaki sıvı yoğunluğu ($\rho$) terimini yorumlayın.
4. Dalgıcın nefesini tutmadan yavaş ve kontrollü yükselmesi Boyle yasası açısından hangi organı korur?  
   *İpucu:* Çıkışta genleşen havanın serbestçe tahliye edilmesini açıklayın.
5. Gemi gövdesi altında pervaneye yakın bir sualtı muayenesinde hangi LOTO adımları tamamlanmadan dalış başlatılamaz?  
   *İpucu:* Ana makine, şaft kilidi, köprü üstü etiketleme ve telsiz/sesli onay prosedürünü belirtin.

---

## Kaynakça

1. U.S. Navy. *U.S. Navy Diving Manual* (Revision 7). Naval Sea Systems Command.
2. IMCA (International Marine Contractors Association). *IMCA D 014 — International Code of Practice for Offshore Diving*.
3. Joiner, J. T. (Ed.). (2001). *NOAA Diving Manual: Diving for Science and Technology*. Best Publishing.
4. Çengel, Y. A., & Cimbala, J. M. (2018). *Fluid Mechanics: Fundamentals and Applications* (4th ed.). McGraw-Hill.
5. Boylestad, R. L. (2016). *Introductory Circuit Analysis* (13th ed.). Pearson.
