[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Şehir ve Bölge Planlama: Temel Aksiyomlar ve Kuramsal Giriş
### *Şehir ve Bölge Planlama · Kademe 01 Ders ve Uygulama Modülü*

> *“Kentler, yalnızca binaların toplamı değil; toplumsal ilişkilerin, ekolojinin, ekonominin ve yurttaşlık hakkının mekânsal organizmasıdır.” — **Lewis Mumford***

Bu modül, **Şehir ve Bölge Planlama** disiplinini ayakta tutan temel aksiyomları, arazi kullanımı ve imar katsayılarını (TAKS, KAKS/Emsal, yoğunluk), bölgesel yerleşim kuramlarını (Christaller Merkezi Yerler Kuramı), sürdürülebilir ulaşım ve 15 dakikalık kent ilkelerini, ayrıca planlama kademelenmesini bütüncül olarak tanıtır. Kademe 02–04 arasındaki kentsel tasarım, Coğrafi Bilgi Sistemleri (CBS/GIS), ulaşım planlaması, afet dirençli kentler ve bölge ekonomisi dersleri bu aksiyomatik zemin üzerine inşa edilir.

---

## 1. Epistemik Çekirdek İlkeler ve Kamu Yararı

Şehir ve bölge planlama, kıt kaynak olan **mekânı** toplumun ortak iyiliği (**kamu yararı**) doğrultusunda, doğal eşikler ve gelecek kuşakların haklarıyla dengeli biçimde düzenleyen bilimsel ve politik bir disiplindir. Dört temel aksiyom öne çıkar:

1. **Kamu Yararı ve Mekânsal Adalet Aksiyomu:** Planlama kararları tekil parsel rantını değil; temiz hava, güvenli konut, erişilebilir yeşil alan, eğitim ve sağlık donatılarına herkesin eşit erişimini önceler.
2. **Planlama Kademelenmesi (Hiyerarşi) Aksiyomu:** Alt ölçekli planlar üst ölçekli plan kararlarına uymak zorundadır. Türkiye'de **Mekânsal Strateji Planları** → **Çevre Düzeni Planı (1/100.000–1/50.000)** → **Nazım İmar Planı (1/5.000)** → **Uygulama İmar Planı (1/1.000)** zinciri kesintisiz bir tutarlılık kurar.
3. **Ekolojik Taşıma Kapasitesi ve Afet Direnci Aksiyomu:** Dere yatakları, aktif fay zonları, verimli tarım toprakları (1. sınıf) ve su toplama havzaları yapılaşmaya açılamaz. Kent doğayla savaşarak değil, doğal eşiklere uyumlanarak büyür.
4. **Katılımcılık ve Şeffaflık Aksiyomu:** Kentlilerin, yerel yönetimlerin, meslek odalarının ve sivil toplumun dahil edilmediği yukarıdan inmeci planlar sahada direnç ve toplumsal kırılma üretir.

<!-- uaos:gorsel -->
![Şehir](../../../assets/lessons/city.webp)

> **🔎 Kavram Odağı · Şehir** — Şehir veya kent, en büyük yerleşim birimidir. Şehirler genellikle barınma, emlak, sanitasyon, kamu hizmeti, temel kamu hizmetleri, arazi kullanımı, imalat, hizmet, toplu ulaşım, kavşak ve iletişim için kapsamlı altyapı ve sistemlere sahiptir. Şehirler eski ve modern mimariye sahiptir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/%C5%9Eehir)
>
> *Görsel: Camille Pissarro · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Camille_Pissarro_-_Boulevard_Montmartre,_Spring_-_Google_Art_Project.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel İmar Parametreleri, Yoğunluk Hesabı ve Mekânsal Kuramlar

### TAKS, KAKS (Emsal) ve Yapılaşma Geometrisi
Bir imar parselindeki yapılaşma hakkı ve açık alan dengesi iki temel oranla denetlenir:

$$\mathrm{TAKS} = \frac{\text{Taban Alanı (Bina İzi)}}{\text{Parsel Alanı}}$$

$$\mathrm{KAKS\ (Emsal)} = \frac{\text{Toplam İnşaat Alanı}}{\text{Parsel Alanı}}$$

Pratik yaklaşık kat sayısı bağıntısı: $\text{Yaklaşık Kat} \approx \frac{\mathrm{KAKS}}{\mathrm{TAKS}}$. Örneğin $\mathrm{TAKS} = 0,25$ ve $\mathrm{KAKS} = 1,50$ ise aynı toplam inşaat hakkı, parselin %75'ini açık/yeşil alana bırakarak yaklaşık **6 katlı** daha ferah bir blokta çözülebilir.

### Nüfus Yoğunluğu ve Donatı Standartları
- **Brüt Nüfus Yoğunluğu:** Toplam mahalle/kent nüfusunun yollar, parklar ve okullar dâhil *tüm kentsel alana* ($\text{hektar, ha}$) bölünmesidir ($\text{kişi/ha}$).
- **Net Nüfus Yoğunluğu:** Yalnızca *konut parsellerinin alanına* bölünür.
- **Erişilebilirlik ve Donatı:** Türkiye'de Mekânsal Planlar Yapım Yönetmeliği, kişi başına asgari sosyal/teknik altyapı alanlarını tanımlar (örneğin kişi başı **en az 10 m² aktif yeşil alan** hedefi ve okul/sağlık ocağı için yürüyüş mesafesi eşikleri — genellikle 400–500 m).

### Başlıca Kent ve Bölge Planlama Kuramları Tablosu

| Kuram / Model | Geliştiren | Temel Mekânsal Önerme | Günümüzdeki Yansıması |
| :--- | :--- | :--- | :--- |
| **Bahçe Kent (Garden City)** | Ebenezer Howard (1898) | Kentin konforu + kırın doğasını yeşil kuşakla birleştirmek | Uydu kentler, yeşil kuşak politikaları |
| **Merkezi Yerler Kuramı** | Walter Christaller (1933) | Yerleşimlerin eşik nüfus ve hizmet erişim mesafesiyle altıgen hiyerarşisi | Bölgesel hizmet ve merkez kademelenmesi |
| **Ortak Merkezli / Sektör Modeli** | Burgess / Hoyt | Merkezi iş alanından (MİA) dışa doğru arazi kullanım ve ulaşım aksları | Arazi değeri (rent gradient) ve koridor gelişimi |
| **TOD (Toplu Taşıma Odaklı Gelişim)** | Peter Calthorpe | Yüksek yoğunluklu karma kullanımı raylı sistem istasyonlarına odaklamak | 15 dakikalık kent, araç bağımlılığını azaltma |

### Ulaşım ve Arazi Kullanımı Geri Bildirimi
Yeni bir otoyol inşa etmek kısa vadede trafiği rahatlatır gibi görünse de **uyarılmış talep (induced demand)** yasası gereği çeperlerde düşük yoğunluklu yayılmayı (*urban sprawl*) ve özel araç kullanımını tetikleyerek birkaç yıl içinde tıkanıklığı geri getirir. Sürdürülebilir kent *hareketlilikten (mobility)* çok *erişilebilirliği (accessibility)* optimize eder.

---

## 3. Kavramsal Mekânsal Planlama Süreci Akışı

```mermaid
flowchart LR
    A["Doğal / Demografik / Sosyoekonomik Analiz"] --> B["Sentez, Eşikler & Risk (Afet / Ekoloji)"]
    B --> C["Vizyon, Senaryolar & Kamu Katılımı"]
    C --> D["Üst Ölçek Plan (1/100.000 -> 1/5.000)"]
    D --> E["Uygulama İmar Planı (1/1.000) & Kentsel Tasarım"]
    E -->|"İzleme, CBS Güncelleme & Revizyon"| A
```

---

## 4. Adım Adım Uygulamalı Planlama Problemi: Yeni Bir Mahalle İçin Yoğunluk ve Donatı Hesabı

**Senaryo:** **20 hektar** ($200.000\text{ m}^2$) büyüklüğünde afet açısından güvenli yeni bir gelişme alanı planlanacaktır. Planlama ekibi alan dağılımını şu şekilde önermiştir:
- Konut parselleri: %50 (**10 ha**) | Aktif yeşil alan/parklar: %15 (**3 ha**) | Yol/meydan/toplu taşıma: %22 (**4,4 ha**) | Eğitim, sağlık ve sosyal donatı: %13 (**2,6 ha**).
- Konut parsellerinde ortalama **$\mathrm{KAKS} = 1,20$** ve **$\mathrm{TAKS} = 0,30$** öngörülmekte; kişi başı brüt konut kullanım alanı **40 m²/kişi** kabul edilmektedir.

1. **Adım 1 — Toplam Konut İnşaat Alanı ve Tahmini Nüfus:**
   - Konut parsel alanı: $10\text{ ha} = 100.000\text{ m}^2$.
   - Toplam konut inşaat alanı: $100.000 \times 1,20 = \mathbf{120.000\text{ m}^2}$.
   - Tahmini nüfus: $\frac{120.000\text{ m}^2}{40\text{ m}^2/\text{kişi}} = \mathbf{3.000\text{ kişi}}$.
   - Yaklaşık kat yüksekliği: $\frac{1,20}{0,30} = \mathbf{4\text{ kat}}$ (insan ölçeğine ve gün ışığına oldukça uyumlu).
2. **Adım 2 — Net ve Brüt Nüfus Yoğunluğu:**
   - Net Yoğunluk: $\frac{3.000}{10\text{ ha}} = \mathbf{300\text{ kişi/ha}}$.
   - Brüt Yoğunluk: $\frac{3.000}{20\text{ ha}} = \mathbf{150\text{ kişi/ha}}$.
3. **Adım 3 — Aktif Yeşil Alan Yeterlilik Kontrolü:**
   - Kişi başı aktif yeşil alan: $\frac{30.000\text{ m}^2}{3.000\text{ kişi}} = \mathbf{10,0\text{ m}^2/\text{kişi}}$.
   *Değerlendirme:* Yönetmelik asgari eşiği tam olarak sağlanmaktadır; ancak iklim krizi ve kentsel ısı adası etkisi düşünülerek yeşil ağın kesintisiz ekolojik koridorlarla bağlanması ve geçirgen yüzeylerin artırılması önerilir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **Yanılgı 1: “Şehir planlama yalnızca harita çizip arsaya kaç kat verileceğine karar vermektir.”** *Eleştiri:* İmar çizimi planlamanın son aşamasıdır; arka planında demografi, yerel ekonomi, toprak/jeoloji etüdü, ulaşım modellemesi, altyapı maliyeti, iklim uyumu ve hukuk yer alır.
- **Yanılgı 2: “Şehirdeki trafik sıkışıklığının kalıcı çözümü yolları sürekli genişletmek ve yeni kavşak yapmaktır.”** *Eleştiri:* *Uyarılmış talep* nedeniyle yeni şeritler kısa sürede yeni araçlarla dolar. Kalıcı çözüm; karma kullanım, güçlü toplu taşıma, bisiklet/yaya önceliği ve talep yönetimidir.
- **Yanılgı 3: “Yüksek yoğunluk her zaman kötü, düşük yoğunluklu bahçeli yayılma her zaman çevrecidir.”** *Eleştiri:* Kontrolsüz banliyö yayılması tarım topraklarını yutar, su/kanalizasyon maliyetini katlar ve karbon salımını patlatır. Doğru tasarlanmış **orta-yüksek yoğunluklu, yeşil donatılı, raylı sisteme entegre** kompakt kent çok daha sürdürülebilirdir.
- **Yanılgı 4: “Plan değişikliğiyle tek bir parselin emsalini artırmak çevreye etki etmez.”** *Eleştiri:* *Parçacıl (noktasal) imar değişiklikleri*, o bölgedeki okul, park, kanalizasyon ve yol kapasitesini zorlayarak bütüncül plan mantığını çökertir.

---

## 6. Öz Değerlendirme Soruları

1. **Planlama kademelenmesi ilkesine göre 1/1.000 ölçekli Uygulama İmar Planı'nın 1/5.000 ölçekli Nazım İmar Planı'na aykırı olması neden hukuki ve teknik sorun doğurur?** *(İpucu: Bütüncül altyapı, yoğunluk dengesi ve Danıştay içtihatları.)*
2. **8.000 m²'lik bir konut parselinde $\mathrm{TAKS} = 0,25$ ve $\mathrm{KAKS} = 1,25$ ise maksimum taban alanı, toplam inşaat alanı ve yaklaşık kat sayısı nedir?** *(İpucu: Her ikisini de parsel alanıyla çarpın.)*
3. **25 hektarlık bir mahallede 4.000 kişi yaşıyor ve aktif yeşil alan 28.000 m² ise kişi başı yeşil alan kaç m²'dir? Asgari 10 m² hedefi karşılanmış mıdır?** *(İpucu: $28.000 / 4.000$.)*
4. **“Uyarılmış talep (induced demand)” mekanizmasının otoyol yatırımları ile TOD (Toplu Taşıma Odaklı Gelişim) arasındaki stratejik farkı nasıl belirlediğini tartışın.** *(İpucu: Özel araç maliyeti ve kent çeperine yayılma.)*
5. **Depreme dirençli kent planlamasında “toplanma alanları”nın dağılımını belirlerken hangi iki temel mekânsal kriteri kullanırsınız?** *(İpucu: Yürüme erişimi — 400–500 m — ve yapı yıkıntı/fay mesafesi güvenliği.)*

---

## Kaynakça

- **K. Lynch** — *The Image of the City*: Kent algısı ve okunabilirlik (yollar, sınırlar, bölgeler, düğümler, nirengiler).
- **J. Jacobs** — *The Death and Life of Great American Cities*: Karma kullanım, sokak güvenliği ve canlı kent eleştirisi.
- **P. Hall & M. Tewdwr-Jones** — *Urban and Regional Planning*: Planlama tarihinin ve kuramlarının klasik kaynağı.
- **J. Gehl** — *Cities for People*: İnsan ölçeğinde yaya ve kamusal mekân tasarımı.
- **T.C. Mevzuatı** — *3194 Sayılı İmar Kanunu* ve *Mekânsal Planlar Yapım Yönetmeliği*.
