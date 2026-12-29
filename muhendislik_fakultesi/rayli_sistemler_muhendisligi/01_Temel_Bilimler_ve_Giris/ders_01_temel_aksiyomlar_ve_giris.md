[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Raylı Sistemler Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Raylı Sistemler Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Çelik tekerleğin çelik rayla milimetrekarelik teması, insanlık tarihinin en düşük yuvarlanma dirençli ve en yüksek kapasiteli kara ulaşım sistemini mümkün kılar — fakat aynı küçük temas izi, frenleme ve sinyalizasyonda sıfır toleranslı disiplin gerektirir.”*

Bu modül, **Raylı Sistemler Mühendisliği** disiplinini ayakta tutan tekerlek–ray temas mekaniği, tren seyir direnci (Davis denklemi), kurp geometrisi ve dever (superelevation), cer (çekiş) gücü ve frenleme dinamiği ile **hata-güvenli (fail-safe)** sinyalizasyon aksiyomlarını sunar. Bir demiryolu sistemi yalnızca lokomotif veya vagondan oluşmaz; altyapı (balast/beton yol, ray, travers), üstyapı/araç (boji, süspansiyon, cer motoru), enerji temini (katener/üçüncü ray) ve kontrol-komuta (ETCS/CBTC) alt sistemlerinin yüksek güvenilirlikli bir bütünüdür.

---

## 1. Epistemik Çekirdek İlkeler

- **Düşük Yuvarlanma Direnci ve Düşük Adezyon İkilemi:** Çelik–çelik teması lastik–asfalta göre yaklaşık **5–8 kat daha düşük yuvarlanma direnci** sağlayarak ağır yüklerde olağanüstü enerji verimliliği üretir. Bunun doğal bedeli, kuru rayda $\mu \approx 0{,}25\text{–}0{,}35$ ve ıslak/yapraklı rayda $\mu \approx 0{,}05\text{–}0{,}15$ bandına düşen düşük adezyon sınırıdır; bu yüzden trenlerin durma mesafesi kilometrelerle ölçülebilir.
- **Kılavuzlamalı Kinematik ve Koniklik (Conicity):** Demiryolu tekerlekleri silindirik değil koniktir; tekerlek takımının (dingil) konik profili, aracın ray ekseninde kendiliğinden merkezlenmesini ve kurplarda diferansiyel olmadan farklı yay boylarını almasını sağlar.
- **Hata-Güvenli (Fail-Safe) Sinyalizasyon İlkesi:** Demiryolunda bir sensör, ray devresi, enerji beslemesi veya yazılım bileşeni arızalandığında sistem "belirsiz/geç" durumuna değil, zorunlu olarak **"en kısıtlayıcı güvenli duruş" (kırmızı bildirim / acil fren)** durumuna geçer.

<!-- uaos:gorsel -->
![Demiryolu ulaşımı](../../../assets/lessons/rail_transport.webp)

> **🔎 Kavram Odağı · Demiryolu ulaşımı** — Bir yerden bir yere madeni bir yol üzerinde, mekanik bir güçle hareket ettirilen araçlar içinde, insan ve eşya taşımasını temin eden tesislerin hepsine birden demiryolu denir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Demiryolu_ula%C5%9F%C4%B1m%C4%B1)
>
> *Görsel: Carl Chapman from Phoenix · CC BY-SA 2.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Alaska_Railroad_oil_train_at_Nenna.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### 2.1. Tren Seyir Direnci (Davis Denklemi) ve Eğim Direnci

Düz yolda $v$ hızıyla ilerleyen bir trenin toplam aerodinamik ve mekanik seyir direnci genellikle ikinci dereceden **Davis polinomu** ile modellenir:

$$R_{\text{temel}}(v) = A + B v + C v^2$$

Burada $A$ kütleyle orantılı sabit mekanik/yuvarlanma direncini ($\text{kN}$), $B v$ hızla doğrusal artan flanş/hava giriş sürtünmesini ve $C v^2$ (tünelde belirgin biçimde artan) aerodinamik sürüklemeyi temsil eder. $s$ binde (‰) eğime sahip bir rampada toplam direnç (kütlesi $m$ ton olan tren için):

$$R_{\text{toplam}} = \left(A + Bv + Cv^2\right) + m \, g \cdot \frac{s}{1000} + R_{\text{kurp}}$$

Birim kontrolünde $m$ ton ve $g \approx 9{,}81\;\text{m/s}^2$ ise eğim terimi yaklaşık $0{,}00981 \cdot m \cdot s$ kN olarak elde edilir (ör. $10‰$ eğim, ton başına yaklaşık $98{,}1\;\text{N}$ ek direnç doğurur).

### 2.2. Kurp Dengesi ve Dever (Superelevation)

Yarıçapı $R$ olan bir kurpta $v$ hızıyla ilerleyen trenin merkezkaç ivmesi, raylardan dış rayın iç raya göre $h$ kadar yükseltilmesiyle (**dever**) dengelenir. İki ray ekseni arası mesafe $e$ (standart $1.435\;\text{mm}$ açıklık için genellikle $e \approx 1.500\;\text{mm} = 1{,}5\;\text{m}$ alınır) olmak üzere tam denge deveri:

$$h_{\text{denge}} = \frac{e \, v^2}{g \, R}$$

Bir hatta hem hızlı yolcu hem yavaş yük trenleri çalıştığı için pratikte dış ray aşırı eğimli yapılmaz; bunun yerine $h_{\text{uyg}} < h_{\text{denge}}$ seçilir ve aradaki fark **dever eksikliği (cant deficiency, $h_d$)** olarak sınırlandırılır (ör. konvansiyonel hatlarda tipik $h_d \le 110\text{–}150\;\text{mm}$).

### 2.3. Frenleme Mesafesi ve Blok Sinyalizasyonu

$\mu_{\text{eff}}$ etkin frenleme/adezyon katsayısı, $s$ binde eğim ve $\delta$ dönen kütle faktörü altında $v_0$ hızından durmaya kadar geçen teorik frenleme mesafesi (sabit ivme varsayımıyla):

$$d_f = \frac{\delta \, v_0^2}{2 g \left(\mu_{\text{eff}} + \frac{s}{1000}\right)}$$

*(İniş eğiminde $s$ negatif alınır; yokuş aşağı frenleme mesafesinin uzadığı buradan doğrudan görülür.)*

### 2.4. Başlıca Raylı Sistem Türleri Karşılaştırma Tablosu

| Sistem Tipi | Standart Açıklık | Tipik Maks. Hız | Besleme / Kontrol | Ana Kullanım Amacı |
| :--- | :---: | :---: | :--- | :--- |
| **Yüksek Hızlı Tren (YHT)** | $1.435\;\text{mm}$ | $250\text{–}350\;\text{km/h}$ | $25\;\text{kV AC}$, ETCS Seviye 2 | Şehirlerarası hızlı yolcu taşımacılığı |
| **Konvansiyonel Anahat** | $1.435\;\text{mm}$ | $100\text{–}160\;\text{km/h}$ | $25\;\text{kV AC}$ / Dizel | Karma yük ve yolcu koridoru |
| **Metro (Ağır Raylı)** | $1.435\;\text{mm}$ | $80\text{–}100\;\text{km/h}$ | $750\text{–}1.500\;\text{V DC}$, CBTC | Yüksek kapasiteli kentsel omurga |
| **Tramvay / Hafif Raylı** | $1.435\;\text{mm}$ (çoğu) | $50\text{–}80\;\text{km/h}$ | $750\;\text{V DC}$ katener | Esnek şehir içi dağıtım ve erişim |

---

## 3. Entegre Raylı Sistem Mühendislik Akışı

```mermaid
flowchart LR
    A["Talep, Hat Profili & Altyapı Geometrisi"] --> B["Seyir Direnci & Cer/Enerji Hesabı"]
    B --> C["Araç, Boji & Tekerlek-Ray Dinamiği"]
    C --> D["Sinyalizasyon (ETCS/CBTC) & Fren Eğrisi"]
    D --> E["RAMS Doğrulama (EN 50126) & Test"]
    E -->|"İşletme Geri Bildirimi & Bakım"| A
```

---

## 4. Adım Adım Çözümlü Örnek: YHT Kurp Deveri ve Rampa Cer Gücü Hesabı

**Problem (İki Parçalı):**
1. **Bölüm A (Kurp ve Dever):** Standart açıklıklı ($e = 1{,}50\;\text{m}$) bir yüksek hızlı tren hattında yarıçapı $R = 3.000\;\text{m}$ olan bir kurptan trenlerin $V = 252\;\text{km/h}$ ($v = 70\;\text{m/s}$) hızla geçmesi planlanmaktadır. (i) Teorik denge deverini ($h_{\text{denge}}$, mm), (ii) hatta izin verilen maksimum uygulamalı dever $h_{\text{uyg}} = 150\;\text{mm}$ ise ortaya çıkacak dever eksikliğini ($h_d$) ve (iii) yolcunun hissettiği dengelenmemiş yanal ivmeyi ($a_y$) hesaplayınız.
2. **Bölüm B (Frenleme ve Blok Mesafesi):** Kuru olmayan (hafif nemli) rayda etkin yavaşlama ivmesi $a_f = 0{,}90\;\text{m/s}^2$ olarak sınırlandırılan aynı trenin, düz yolda $v_0 = 70\;\text{m/s}$ hızdan tamamen durması için gereken frenleme süresini ve durma mesafesini (2 saniyelik tepki/fren dolum gecikmesi dahil) bulunuz.

**Çözüm:**

1. **Bölüm A (i) — Tam Denge Deveri:**
   $$h_{\text{denge}} = \frac{e \, v^2}{g \, R} = \frac{1{,}50 \times 70^2}{9{,}81 \times 3.000} = \frac{7.350}{29.430} \approx 0{,}2497\;\text{m} \approx \mathbf{250\;\text{mm}}$$

2. **Bölüm A (ii) — Dever Eksikliği ($h_d$):**
   $$h_d = h_{\text{denge}} - h_{\text{uyg}} = 250 - 150 = \mathbf{100\;\text{mm}}$$
   *Tasarım Yorumu:* $100\;\text{mm}$ dever eksikliği, yüksek hızlı hat standartları ($100\text{–}130\;\text{mm}$ sınırı) içinde konforlu ve güvenlidir.

3. **Bölüm A (iii) — Dengelenmemiş Yanal İvme ($a_y$):**
   $$a_y = \frac{g \cdot h_d}{e} = \frac{9{,}81 \times 0{,}100}{1{,}50} \approx \mathbf{0{,}654\;\text{m/s}^2}\;(\approx 0{,}067\,g)$$
   Bu değer yolcu konfor sınırı olan $\sim 0{,}8\text{–}1{,}0\;\text{m/s}^2$'nin altındadır.

4. **Bölüm B — Frenleme Süresi ve Durma Mesafesi:**
   - Gecikme (reaksiyon + pnömatik fren dolum) boyunca alınan yol:
     $$d_1 = v_0 \cdot t_{\text{gecikme}} = 70 \times 2 = 140\;\text{m}$$
   - Aktif frenleme mesafesi ve süresi:
     $$d_2 = \frac{v_0^2}{2 a_f} = \frac{70^2}{2 \times 0{,}90} = \frac{4.900}{1{,}80} \approx 2.722{,}2\;\text{m}, \qquad t_f = \frac{v_0}{a_f} = \frac{70}{0{,}90} \approx 77{,}8\;\text{s}$$
   - Toplam durma mesafesi:
     $$d_{\text{toplam}} = 140 + 2.722{,}2 \approx \mathbf{2.862\;\text{m}\;(\approx 2{,}86\;\text{km})}$$
   *Operasyonel Sonuç:* $252\;\text{km/h}$ hızla giden bir trenin makinisti görüş mesafesine göre duramaz! Bu hesap, yüksek hızlı demiryollarında kabin içi sürekli sinyalizasyonun (**ETCS**) fiziksel zorunluluğunu kanıtlar.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Yanılgı:** *"Tren raydan yalnızca kurp hızında dışarı doğru merkezkaç kuvvetiyle çıkar; düşük hızda asla sorun olmaz."*
   **Gerçek:** Aşırı yüksek dever bulunan bir kurpta tren durursa veya çok yavaş giderse bu kez **dever fazlalığı** nedeniyle iç raya aşırı yük biner ve aşınma/oluklaşma hızlanır. Ayrıca tekerlek tırmanma (flange climb) deraymanı, Nadal kriteri gereği yüksek yanal kuvvetin ($Y$) düşük düşey yükle ($Q$) birleşmesinden ($Y/Q$ oranının aşılması) doğar.

2. **Yanılgı:** *"Fren gücünü büyütüp disklere daha fazla basınç uygularsak trenin durma mesafesini istediğimiz kadar kısaltabiliriz."*
   **Gerçek:** Frenleme kuvveti hiçbir zaman tekerlek–ray adezyon sınırını ($\mu F_z$) aşamaz. Daha fazla fren torku tekerleği kilitler, kaymayı başlatır, hem durma mesafesini uzatır hem de tekerlek yüzeyinde **yassılaşma (wheel flat)** hasarı oluşturur. Yüksek hızlı trenler bu nedenle rejeneratif elektrik freni ve ray üstü girdap akımı (eddy-current) frenini birlikte kullanır.

3. **Yanılgı:** *"Demiryolu araçlarında viraj almak için otomobillerdeki gibi mekanik diferansiyel bulunur."*
   **Gerçek:** Tekerlek takımı tek bir rijit dingile sıkı geçirilmiştir; kurpta dış tekerleğin daha fazla yol alabilmesini sağlayan şey **tekerlek bandajının konikliğidir** (merkezkaçla dışa kayan dış tekerlek daha büyük yuvarlanma yarıçapında, iç tekerlek daha küçük yarıçapta döner).

4. **Yanılgı:** *"İki trenin aynı hat üzerinde çalışmasında yalnızca tarifeyi (zaman çizelgesini) dakik tutmak çarpışmayı önlemeye yeter."*
   **Gerçek:** Saatlik sapmalar ve arızalar kaçınılmazdır. Fiziksel güvenliği sağlayan tek mekanizma **sabit veya hareketli blok koruması (interlocking + ATP/ETCS/CBTC)** ile trenlerin fiziksel olarak frenleme mesafesinden daha yakın olmasının otomatik engellenmesidir.

---

## 6. Öz Değerlendirme Soruları

1. **Soru:** Bir lokomotif $1.000\;\text{ton}$ yük trenini düz yoldan $15‰$ (binde 15) eğimli bir rampaya sokarsa ek eğim direnci yaklaşık kaç kilonewton ($\text{kN}$) olur?
   *İpucu:* $R_e = m g (s/1000)$ bağıntısında $m = 1.000\;\text{t}$, $g = 9{,}81\;\text{m/s}^2$, $s = 15$ alınız.

2. **Soru:** Davis denkleminde hızın $100\;\text{km/h}$'den $300\;\text{km/h}$'ye çıkarılmasıyla $Cv^2$ aerodinamik direnç kuvveti ve bu dirence karşı gereken aerodinamik güç ($Cv^3$) kaç katına çıkar?
   *İpucu:* Hız oranının ($3$) karesini ve küpünü hesaplayın.

3. **Soru:** Bir ray devresinde (track circuit) raylardan biri kırılıp elektriksel süreklilik kesilirse sinyalizasyon sistemi tren sürücüsüne hangi bildirimi vermelidir?
   *İpucu:* **Fail-safe** (hata-güvenli) ilkesini açıklayın.

4. **Soru:** Uzun tünellerde yüksek hızlı trenlerin karşılaştığı "piston etkisi" ve basınç dalgaları hangi iki tasarımı (araç ve tünel) zorunlu kılar?
   *İpucu:* Basınç sızdırmaz vagon gövdeleri, aerodinamik burun ve tünel giriş portallarını tartışın.

5. **Soru:** Metro sistemlerinde klasik sabit blok yerine **CBTC (hareketli blok)** sistemine geçilmesi hat kapasitesini (sefer sıklığını) nasıl artırır?
   *İpucu:* Sabit blok boyları ile öndeki trenin gerçek konumuna ve anlık frenleme eğrisine dayalı dinamik aralığı karşılaştırın.

---

## Kaynakça

- **Colin Cole, Maksym Spiryagin, Qing Wu & Yan Quan Sun** — *Handbook of Railway Vehicle Dynamics*, CRC Press.
- **Vukan R. Vuchic** — *Urban Transit: Systems and Technology*, Wiley.
- **Coenraad Esveld** — *Modern Railway Track*, MRT-Productions.
- **I. A. Hansen & J. Pachl** — *Railway Timetabling & Operations*, Eurailpress.
- **CENELEC** — *EN 50126 (RAMS)* ve *ETCS/ERTMS Sistem Şartnameleri*.
