[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Asansör Teknolojisi: İleri Uzmanlık ve Proje Tasarımı
### *Asansör Teknolojisi · Kademe 03 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, mekanik aktarım, elektrik kumanda devreleri, hidrolik/halatlı tahrik ve temel güvenlik bileşenleri (**Kademe 00–02**) bilgisini tamamlayan öğrencinin **Asansör Teknolojisi** alanında **EN 81-20 / EN 81-50** güvenlik standartları, karşı ağırlık dengesi, tahrik sürtünme hesabı, PLC/VVVF kontrolü ve devreye alma testleri çerçevesinde uçtan uca saha projesi tasarlamasını sağlar.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Periyodik Bakım & Kestirimci Analiz** | Titreşim/termal izleme, halat aşınması, kapı sensör arızaları | Yıllık bakım ve arıza giderme planı |
| **Mekanik Tasarım & Kuyu Yerleşimi** | Kabin-karşı ağırlık rayları, kuyu dibi/üstü sığınma hacimleri | EN 81-20 uyumlu teknik çizim paketi |
| **VVVF Sürücü, PLC & Kurtarma** | Emniyet devresi zinciri, enkoder geri besleme, UPS kurtarma | Devre şeması ve devreye alma test formu |
| **DGS & Mühendislik Lisans Tamamlama** | Makine/Elektrik-Elektronik mühendisliğine dikey geçiş | Matematik/fizik ve DGS çalışma dosyası |

<!-- uaos:gorsel -->
![Paternoster](../../../assets/lessons/paternoster_lift.webp)

> **🔎 Kavram Odağı · Paternoster** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Paternoster_lift)
>
> *Görsel: Helfmann · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Paternoster.png)*
<!-- /uaos:gorsel -->

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Asansör Teknolojisi** projelerinde hız ve konfor hiçbir zaman **can güvenliği** pahasına optimize edilmez; aşağıdaki dört boyut dengelenir:

| Boyut | Temel Soru | Doğrulama Yöntemi |
| :--- | :--- | :--- |
| **Güvenlik / EN 81-20 Uyumu** | Hız regülatörü, paraşüt fren ve emniyet zinciri sağlam mı? | `%125` statik/dinamik fren ve kayma testleri |
| **Enerji Verimliliği / Performans** | Motor gücü, karşı ağırlık ve sürüş eğrisi optimize mi? | Amper/watt ölçümü ve duruş hassasiyeti (`±5 mm`) |
| **Maliyet / Bakım Ömrü** | Halat, kasnak ve fren balatası değişim maliyeti dengeli mi? | Ömür boyu bakım tablosu ve yedek parça planı |
| **Erişilebilirlik & Etik** | Engelli erişimi (EN 81-70) ve periyodik etiketleme eksiksiz mi? | Yeşil etiket denetim listesi ve kurtarma tatbikatı |

### Temel Tahrik ve Güvenlik Formülleri
**Karşı Ağırlık Dengeleme Formülü:** Motor gücünü ve tüketimini en aza indirmek için karşı ağırlık ($m_{KA}$), boş kabin kütlesi ($m_K$) ile beyan yükünün ($Q$) yaklaşık `%40–%50`'si ($\phi = 0.45$–$0.50$) kadar seçilir:

$$m_{KA} = m_K + \phi \cdot Q$$

**Euler-Eytelwein Halat Çekiş (Sürtünme) Koşulu:** Tahrik kasnağında halatların kaymaması için yüklü taraf gerilimi ($T_1$) ile hafif taraf gerilimi ($T_2$) oranı, sürtünme katsayısı ($f$) ve sarım açısı ($\alpha$, radyan) ile sınırlanır:

$$\frac{T_1}{T_2} \le e^{f \cdot \alpha}$$

---

## 3. Uygulamalı Proje Geliştirme Aşamaları

```mermaid
flowchart LR
    A["Bina Trafik & Yük Gereksinimi"] --> B["EN 81-20 Kuyu & Karşı Ağırlık Hesabı"]
    B --> C["Halat Sürtünme, VVVF & Emniyet Zinciri"]
    C --> D["Montaj / Simülasyon & Ön Kontrol"]
    D --> E["Devreye Alma (%125 Test) & Etiket"]
    E -->|"Periyodik Bakım & Arıza Kaydı"| A
```

1. **Kapsam ve Trafik Analizi (Hafta 1–2):** Kat sayısı, seyir mesafesi, beyan yükü (`Q`, kg), anma hızı (`v`, m/s) ve trafik yoğunluğu belirlenir; kuyu ölçüleri **EN 81-20** sığınma alanlarıyla doğrulanır.
2. **Alternatif Tahrik Karşılaştırması (Hafta 3–5):** *Dişlisiz (Gearless) Senkron + VVVF*, *Dişlili Halatlı* ve *Hidrolik* sistemler enerji tüketimi, kuyu üstü/makine dairesi ihtiyacı ve bakım maliyetiyle kıyaslanır.
3. **Teknik Çizim, Şema ve Simülasyon (Hafta 6–11):** `QElectroTech`/`FreeCAD` ile emniyet devresi (acil stop, kuyu dibi, hız regülatörü, kapı kilit kontakları seri zinciri) ve karşı ağırlık/halat hesabı hazırlanır; `OpenPLC` ile kat çağırma ve hız eğrisi simüle edilir.
4. **Devreye Alma ve Final Savunma (Hafta 12–14):** Test kontrol çizelgeleri, FMEA arıza modları matrisi (ör. kapı sıkışması, halat gevşemesi, aşırı yük) ve bakım rehberi jüriye sunulur.

---

## 4. Adım Adım Çalışılmış Vaka: 8 Kişilik Asansörde Karşı Ağırlık ve Çekiş Hesabı

Bir konut binasında beyan yükü $Q = 630\text{ kg}$ (`8 kişi`), boş kabin kütlesi $m_K = 750\text{ kg}$, halat sarım açısı $\alpha = \pi\text{ rad}$ (`180°`) ve yarım daire/V-kanallı kasnak etkin sürtünme katsayısı $f = 0.25$ olsun (yüksüz alt ağırlık ve ivmelenme ihmal edilerek statik kontrol).

1. **Karşı Ağırlık Kütlesi ($\phi = 0.50$):**
   $$m_{KA} = 750 + 0.50 \times 630 = 750 + 315 = 1\,065\text{ kg}$$
   Böylece kabin tam yarım yüklü (`315 kg`) olduğunda motor yalnızca sürtünmeyi yener; dengesiz maksimum yük `315 kg` ile sınırlanır.
2. **Tahrik Sürtünme Sınırı ($e^{f\alpha}$):**
   $$e^{0.25 \times 3.1416} = e^{0.7854} \approx 2.193$$
3. **Tam Yükte Gerilim Oranı Kontrolü (`1:1` askı, statik):**
   $$T_1 = (m_K + Q)g = (750 + 630)g = 1\,380g, \qquad T_2 = m_{KA}g = 1\,065g$$
   $$\frac{T_1}{T_2} = \frac{1\,380}{1\,065} \approx 1.296 \le 2.193$$
   Bu oran statik olarak güvenlidir; gerçek tasarımda **acil frenleme ve `%125` aşırı yük** dinamik katsayıları ile ayrıca doğrulanır.
4. **Hız Regülatörü Eşiği:** Nominal hız `v = 1.0 m/s` olan sistemde hız regülatörü mekanik/elektriksel olarak EN 81-20 uyarınca nominal hızın `%115`'inden (`1.15 m/s`) itibaren devreye girip kabini paraşüt frenlerle kılavuz raylara kilitler.

---

## 5. Önerilen İleri Araç Yığını

- **Çizim & Elektrik Şeması:** `FreeCAD`, `LibreCAD`, `QElectroTech`, `KiCad`
- **Simülasyon & Kontrol:** `LTspice`, `FluidSIM Demo`, `OpenPLC`
- **Takip & Raporlama:** `Excel / Sheets`, `Trello / Notion`, `Markdown`

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **"Emniyet kontağını kısa devre (*köprüleme*) yaparak arıza geçici olarak çözülebilir":** Kesinlikle yasaktır ve ölümcül kazaların bir numaralı sebebidir. Emniyet devresinin (`kapı kilit`, `limit switch`, `paraşüt kontağı`) köprülenmesi hâlinde kabin açık kapıyla hareket edebilir.
- **"Aynı miktarda karşı ağırlık her asansörde daha fazla enerji tasarrufu sağlar":** Yalnızca bina trafik profili yarım yük etrafında yoğunlaştığında `%50` optimumdur; sürekli hafif yükle çalışan az katlı konutlarda `%40–%45` dengeleme faktörü daha verimli olabilir.
- **"Asansör halatı yalnızca koptuğunda tehlike oluşur":** Hayır. Halat çapının incelmesi, dış tel kırıkları (*yorgunluk*), kasnak kanalı aşınması ve gerginlik dengesizliği kopma öncesinde kritik uyarı işaretleridir; periyodik muayenede mutlaka ölçülür.
- **"VVVF sürücü sadece konfor sağlar":** Kalkış/duruş ivmesini yumuşatmasının yanında mekanik şoku, dişli/fren aşınmasını ve şebekeden çekilen kalkış akım pikini ciddi biçimde azaltır.

---

## 7. Öz Değerlendirme Soruları

1. **Verilen asansör vakasında aşırı yük sensörü devre dışı kalsa ve kabine `1.000 kg` binerse `T_1/T_2` oranı kaç olur? Riskli midir?** *(İpucu: `(750 + 1000) / 1065` oranını dinamik ivmelenme payını da gözeterek yorumlayın.)*
2. **Emniyet devresindeki tüm anahtarlar neden paralel değil *seri* bağlanır?** *(İpucu: Herhangi bir kapının veya limit anahtarının açılmasının fren/kontaktör enerjisini derhâl kesmesi ilkesini açıklayın.)*
3. **Sıcaklık ve yağ sızıntısının kritik olduğu düşük katlı ağır yük asansörlerinde neden halatlı yerine hidrolik tahrik tercih edilebilir?** *(İpucu: Kuyu yük dağılımı, hız ihtiyacı ve enerji tüketimi ödünleşimini kıyaslayın.)*
4. **Periyodik kontrolde alınan *Kırmızı Etiket* ile *Sarı Etiket* arasındaki operasyonel fark nedir?** *(İpucu: Can güvenliği açısından derhâl kullanımdan men etme ile belirli sürede giderilmesi gereken kusuru ayırt edin.)*
5. **Dişlisiz (*gearless*) senkron motorlu bir asansörün eski tip sonsuz vida dişlili sisteme göre iki temel avantajı nedir?** *(İpucu: Mekanik verim, bakım ihtiyacı ve makine dairesiz (*MRL*) kuyu yerleşimini belirtin.)*

---

## Kaynakça

- **CEN / TSE** — *TS EN 81-20 & TS EN 81-50*: Asansörlerin yapım ve montajı için güvenlik kuralları ve hesap standartları.
- **CEN / TSE** — *TS EN 81-70*: Engelliler dâhil yolcular için erişilebilirlik standardı.
- **T.C. Sanayi ve Teknoloji Bakanlığı** — *Asansör İşletme ve Bakım Yönetmeliği*.
- **G. R. Strakosch & R. S. Caporale** — *The Vertical Transportation Handbook* (Wiley): Trafik analizi, tahrik ve kuyu tasarımı.
- **C. M. B. Al-Sharif** — *Elevator Traffic Engineering*: Simülasyon ve modern kontrol sistemleri.
