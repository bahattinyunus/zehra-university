[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Metalurji ve Malzeme Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Metalurji ve Malzeme Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Bir malzemenin kaderi, kimyasal bileşiminden çok atomlarının nasıl dizildiği, kusurlarının nasıl yönetildiği ve hangi termodinamik geçmişten geçirildiğiyle yazılır.”*

Bu modül, **Metalurji ve Malzeme Mühendisliği** disiplinini ayakta tutan temel bağ-yapı-özellik paradigmasını, faz dengesi termodinamiğini, katı hâl difüzyonunu, dislokasyon ve tane sınırı mukavemetlendirme yasalarını ve cevherden metale ekstraktif metalurji ilkelerini sunar. Bir çelik kirişin depreme dayanıklı sünekliği, bir türbin kanadının $1.100^\circ\text{C}$'de sürünmeye direnci ya da bir lityum-iyon elektrodun çevrim ömrü, atomik ölçekteki kusurlar ile makroskobik işleme süreçleri arasındaki nedensel zincirin eseridir.

---

## 1. Epistemik Çekirdek İlkeler

- **Yapı–İşlem–Özellik–Performans Dörtlüsü (Malzeme Tetraedri):** Hiçbir malzeme yalnızca "kimyasal formülü" ile tanımlanamaz. Aynı kimyasal bileşime sahip bir ötektoid çelik ($\text{\%0,77 C}$), soğuma hızına göre yumuşak perlit ya da cam kadar kırılgan martenzit oluşturabilir. Tasarımın özü, işleme (döküm, haddeleme, ısıl işlem, sinterleme) yoluyla mikroyapıyı kontrol etmektir.
- **Kusurların Mühendisliği (Defect Engineering):** Kusursuz bir kristal kafes yalnızca ideal modeldir; gerçek malzemelerin plastik şekil değiştirmesini **dislokasyonlar**, difüzyonunu **boşluklar (vacancies)** ve kırılmasını **mikro-çatlaklar** belirler. Mukavemetlendirme mekanizmaları, dislokasyon hareketini bilinçli engellerle zorlaştırma sanatıdır.
- **Termodinamik ve Kinetik Çift Kontrolü:** **Faz diyagramları** (ör. $\text{Fe–Fe}_3\text{C}$) sistemin *denge* hâlinde nereye gitmek istediğini (termodinamik) söyler; **TTT/CCT diyagramları** ise bu dönüşümün belirli bir soğuma hızında *ne kadar sürede* gerçekleşeceğini (kinetik) gösterir.

<!-- uaos:gorsel -->
![Yüksek fırın](../../../assets/lessons/blast_furnace.webp)

> **🔎 Kavram Odağı · Yüksek fırın** — Yüksek fırın, metal cevherlerini (çoğunlukla demir cevheri) işlemekte kullanılan dikey izabe fırını. Bir yüksek fırında; demirli malzemeler (demir cevheri, sinter ve pelet), yakıt malzemeleri (metalurjik kok) ve cüruflaştırıcı malzemeler (kireçtaşı) fırının tepesinden kesintisiz bir şekilde şarj edilirken sıcak hava ise fırının… [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Y%C3%BCksek_f%C4%B1r%C4%B1n)
>
> *Görsel: Diego Delso · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Alto_Horno,_Puerto_de_Sagunto,_Espa%C3%B1a,_2015-01-04,_DD_91.JPG)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### 2.1. Gibbs Faz Kuralı ve Kaldıraç Kuralı

Denge hâlindeki çok bileşenli bir sistemde serbestlik derecesi ($F$, bağımsız olarak değiştirilebilen sıcaklık, basınç ve bileşim değişkeni sayısı), bileşen sayısı ($C$) ve faz sayısı ($P$) ile belirlenir:

$$F = C - P + 2 \qquad (\text{sabit basınçlı metalurjik diyagramlarda } F = C - P + 1)$$

İkili bir faz diyagramında iki fazın ($\alpha + \beta$) bir arada bulunduğu bölgede ortalama bileşim $C_0$ ise fazların kütle kesirleri **kaldıraç kuralı (lever rule)** ile hesaplanır:

$$W_\alpha = \frac{C_\beta - C_0}{C_\beta - C_\alpha}, \qquad W_\beta = \frac{C_0 - C_\alpha}{C_\beta - C_\alpha}$$

### 2.2. Katı Hâl Difüzyonu (Fick Yasaları ve Arrhenius)

Kararlı durum atomik difüzyon akısı ($J$) derişim gradyanıyla ters yönlüdür (**Fick'in 1. yasası**):

$$J = -D \frac{dC}{dx}, \qquad D(T) = D_0 \exp\left(-\frac{Q_d}{RT}\right)$$

Zamana bağlı derişim değişimi ise **Fick'in 2. yasası** ile yönetilir; yarı-sonsuz katıda sabit yüzey derişimi $C_s$ ve başlangıç derişimi $C_0$ için analitik çözüm hata fonksiyonu ($\mathrm{erf}$) üzerinden verilir:

$$\frac{C(x, t) - C_0}{C_s - C_0} = 1 - \operatorname{erf}\left(\frac{x}{2\sqrt{Dt}}\right)$$

Bu denklem, çeliğin sementasyon (karbürleme) ve nitrürleme derinliği tasarımının doğrudan temelidir.

### 2.3. Hall–Petch Tane Sınırı Mukavemetlendirme Bağıntısı

Çok kristalli bir metalde ortalama tane çapı ($d$) küçüldükçe tane sınırı alanı artar, dislokasyon hareketi daha sık engellenir ve akma dayanımı ($\sigma_y$) yükselir:

$$\sigma_y = \sigma_0 + \frac{k_y}{\sqrt{d}}$$

Burada $\sigma_0$ kafes sürtünme gerilmesi ve $k_y$ kilitleme katsayısıdır. Tane inceltme, metallerde **hem dayanımı hem de kırılma tokluğunu aynı anda artıran** nadir mekanizmalardan biridir.

### 2.4. Temel Mühendislik Malzeme Sınıfları Tablosu

| Malzeme Sınıfı | Baskın Atomik Bağ | Karakteristik Özellik | Tipik Uygulama |
| :--- | :--- | :--- | :--- |
| **Metaller ve Alaşımlar** | Metalik | Yüksek süneklik, tokluk, elektrik/ısı iletkenliği | Yapı çelikleri, türbin süperalaşımları |
| **Seramikler** | İyonik / Kovalent | Yüksek sertlik, refrakterlik, korozyon direnci; gevrek | Kesici uçlar, ısı kalkanı, biyoseramik |
| **Polimerler** | Kovalent + van der Waals | Düşük yoğunluk, yüksek şekillendirilebilirlik, düşük modül | Ambalaj, medikal implant, yalıtım |
| **Kompozitler** | Çok fazlı ara yüzey | Yüksek özgül dayanım ($E/\rho$, $\sigma/\rho$) | Havacılık gövdeleri, rüzgâr türbini kanadı |

---

## 3. Kavramsal Metalurji ve Malzeme Geliştirme Akışı

```mermaid
flowchart LR
    A["Cevher / Hammadde & Termodinamik (Ellingham)"] --> B["Üretim & Şekillendirme (Döküm / Haddeleme)"]
    B --> C["Isıl İşlem & Mikroyapı Kontrolü (TTT/CCT)"]
    C --> D["Karakterizasyon (XRD / SEM / Çekme-Darbe)"]
    D --> E["Hizmet Ömrü, Korozyon & Yorulma Değerlendirmesi"]
    E -->|"Geri Dönüşüm & İyileştirme"| B
```

---

## 4. Adım Adım Çözümlü Örnek: $\text{Fe–Fe}_3\text{C}$ Kaldıraç Kuralı ve Difüzyon Derinliği

**Problem (İki Parçalı):**
1. **Bölüm A (Faz Diyagramı — Kaldıraç Kuralı):** Kütlece $C_0 = \%0{,}40\;\text{C}$ içeren bir hipoötektoid karbon çeliği ötektoid sıcaklığın hemen altında ($726^\circ\text{C}$) dengede soğutulmuştur. Bu sıcaklıkta ferrit ($\alpha$) bileşimi $C_\alpha = \%0{,}022\;\text{C}$, ötektoid (perlit) noktası $C_p = \%0{,}77\;\text{C}$ ve sementit ($\text{Fe}_3\text{C}$) bileşimi $C_{\text{cem}} = \%6{,}70\;\text{C}$'dir. (i) Toplam ferrit ve toplam sementit faz kesirlerini, (ii) mikroyapıdaki **ötektoid öncesi (proötektoid) ferrit** ve **perlit** oranlarını hesaplayınız.
2. **Bölüm B (Hall–Petch):** Bir düşük karbonlu çelik için $\sigma_0 = 70\;\text{MPa}$ ve $k_y = 0{,}74\;\text{MPa}\cdot\text{m}^{1/2}$ olarak ölçülmüştür. Ortalama tane çapı $d_1 = 64\;\mu\text{m}$ değerinden termomekanik haddeleme ile $d_2 = 16\;\mu\text{m}$ değerine indirilirse akma dayanımındaki artışı hesaplayınız.

**Çözüm:**

1. **Bölüm A (i) — Toplam $\alpha$ ve $\text{Fe}_3\text{C}$ Faz Oranları:**
   $$W_\alpha = \frac{6{,}70 - 0{,}40}{6{,}70 - 0{,}022} = \frac{6{,}30}{6{,}678} \approx 0{,}9434\;(\%94{,}3)$$
   $$W_{\text{Fe}_3\text{C}} = \frac{0{,}40 - 0{,}022}{6{,}70 - 0{,}022} = \frac{0{,}378}{6{,}678} \approx 0{,}0566\;(\%5{,}7)$$
   Kontrol: $0{,}9434 + 0{,}0566 = 1{,}0000$.

2. **Bölüm A (ii) — Mikro-Bileşenler (Proötektoid Ferrit ve Perlit):**
   Ötektoid reaksiyon sırasında kalan östenit ($\%0{,}77\;\text{C}$) tamamen perlite dönüşür:
   $$W_{\alpha,\text{pro}} = \frac{0{,}77 - 0{,}40}{0{,}77 - 0{,}022} = \frac{0{,}37}{0{,}748} \approx 0{,}4947\;(\%49{,}5)$$
   $$W_{\text{perlit}} = \frac{0{,}40 - 0{,}022}{0{,}77 - 0{,}022} = \frac{0{,}378}{0{,}748} \approx 0{,}5053\;(\%50{,}5)$$
   *Mikroyapı Yorumu:* $\%0{,}40\;\text{C}$ (ör. AISI 1040) çeliğinin denge mikroyapısı yaklaşık yarı yarıya yumuşak/sünek proötektoid ferrit ve tabakalı/dayanıklı perlitten oluşur; bu da onu makine millerinde iyi bir dayanım-tokluk dengesine ulaştırır.

3. **Bölüm B — Hall–Petch Hesabı (SI Birim Dönüşümü):**
   Tane çapları metreye çevrilir: $d_1 = 64 \times 10^{-6}\;\text{m} \implies \sqrt{d_1} = 8 \times 10^{-3}\;\text{m}^{1/2}$; $d_2 = 16 \times 10^{-6}\;\text{m} \implies \sqrt{d_2} = 4 \times 10^{-3}\;\text{m}^{1/2}$.
   $$\sigma_{y1} = 70 + \frac{0{,}74}{0{,}008} = 70 + 92{,}5 = 162{,}5\;\text{MPa}$$
   $$\sigma_{y2} = 70 + \frac{0{,}74}{0{,}004} = 70 + 185{,}0 = 255{,}0\;\text{MPa}$$
   Akma dayanımındaki artış: $\Delta \sigma_y = 255{,}0 - 162{,}5 = +92{,}5\;\text{MPa}$ (yaklaşık **yüzde 57 artış**). Birim kontrolü: $[\text{MPa}\cdot\text{m}^{1/2}] / [\text{m}^{1/2}] = \text{MPa}$.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Yanılgı:** *"Bir metali ne kadar sertleştirirsek her türlü mekanik yük altında o kadar güvenli olur."*
   **Gerçek:** Çoğu mukavemetlendirme mekanizması (soğuk şekil verme, su verme ile martenzit oluşturma) dayanım ve sertliği artırırken **sünekliği ve kırılma tokluğunu** düşürür. Sert ama gevrek bir parça çentik etkisi veya darbe altında plastik uyarı vermeden ani kırılır.

2. **Yanılgı:** *"$\text{Fe–Fe}_3\text{C}$ diyagramında martenzit fazını belirli bir sıcaklık ve bileşim bölgesinde bulabiliriz."*
   **Gerçek:** Martenzit, **denge dışı (non-equilibrium)** ve difüzyonsuz bir dönüşüm ürünüdür. Bu nedenle denge şartlarını temsil eden $\text{Fe–Fe}_3\text{C}$ faz diyagramında martenzit yer almaz; yalnızca **TTT / CCT diyagramlarında** görünür.

3. **Yanılgı:** *"Elastisite modülü (Young modülü, $E$) ısıl işlem veya soğuk haddeleme ile belirgin biçimde artırılabilir."*
   **Gerçek:** $E$, doğrudan atomlar arası bağ enerjisinin potansiyel çukuru eğriliğine bağlıdır. Isıl işlem, soğuk şekil verme veya küçük miktarda alaşımlama akma dayanımını ($\sigma_y$) katlayarak artırabilir ama çeliğin elastisite modülünü ($\approx 200\text{–}210\;\text{GPa}$) neredeyse hiç değiştirmez.

4. **Yanılgı:** *"Yüksek fırında demir oksidi ($\text{Fe}_2\text{O}_3$) metalik demire indirgeyen ana madde yalnızca katı karbondur."*
   **Gerçek:** Yüksek fırının orta/üst bölgelerinde dolaylı indirgeme esas olarak yükselen **$\text{CO}$ gazı** tarafından yürütülür; katı kok karbonu hem ısı üretir, hem gazı $\text{CO}$'ye çevirir (Boudouard tepkimesi) hem de fırın içinde yükün geçirgen iskeletini taşır.

---

## 6. Öz Değerlendirme Soruları

1. **Soru:** İkili bir alaşımın ötektik sıcaklığında (sabit basınçta) üç faz ($L + \alpha + \beta$) bir arada bulunurken Gibbs faz kuralına göre serbestlik derecesi $F$ kaçtır? Bu ne anlama gelir?
   *İpucu:* $F = C - P + 1$ denkleminde $C = 2$ ve $P = 3$ yazınız.

2. **Soru:** Katı hâl difüzyonunda ara yer (interstitial) atomların (ör. C'nin Fe içinde) difüzyon hızı neden yeralan (substitutional) atomlara (ör. Ni'nin Fe içinde) göre çok daha yüksektir?
   *İpucu:* Boşluk oluşum enerjisi gereksinimini ve atomik boyut farkını tartışın.

3. **Soru:** $700^\circ\text{C}$'de sementasyon (karbürleme) yapmak isteyen bir mühendis neden işlemi $925^\circ\text{C}$ gibi YMK ($\gamma$-östenit) bölgesinde yapar?
   *İpucu:* Hem Arrhenius difüzyon katsayısı artışını hem de $\gamma$-demirin karbon çözünürlüğünü ($\alpha$-demirden ~100 kat fazla) dikkate alın.

4. **Soru:** Hall–Petch ilişkisi nanometre altı/tek haneli nanometre tane boyutlarında ($\approx 10\text{–}15\;\text{nm}$ altı) neden tersine dönmeye ("Inverse Hall–Petch") başlar?
   *İpucu:* Dislokasyon yığılması yerine tane sınırı kaymasının baskın mekanizma hâline gelmesini açıklayın.

5. **Soru:** Paslanmaz çeliklerin korozyon direncini sağlayan en az yaklaşık yüzde 10,5–12 krom ($\text{Cr}$) ilavesi hangi yüzey mekanizmasıyla çalışır?
   *İpucu:* Kendiliğinden oluşan ince, yoğun ve kendini onaran pasif $\text{Cr}_2\text{O}_3$ oksit tabakasını açıklayın.

---

## Kaynakça

- **William D. Callister Jr. & David G. Rethwisch** — *Materials Science and Engineering: An Introduction*, Wiley.
- **David A. Porter, Kenneth E. Easterling & Mohamed Y. Sherif** — *Phase Transformations in Metals and Alloys*, CRC Press.
- **Donald R. Askeland & Wendelin J. Wright** — *The Science and Engineering of Materials*, Cengage Learning.
- **David R. Gaskell & David E. Laughlin** — *Introduction to the Thermodynamics of Materials*, CRC Press.
- **Ahmet Aran / Hüseyin Çimenoğlu** — *Malzeme Bilgisi ve Metalurji Ders Notları*.
