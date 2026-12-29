[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Hukuk ve Yapay Zeka Etiği: Temel Aksiyomlar ve Kuramsal Giriş
### *Hukuk ve Yapay Zeka Etiği · Kademe 01 Ders ve Uygulama Modülü*

> *“Adalet ve stratejik öngörü, devletlerin ve medeniyetlerin kalıcılığını belirleyen iki temel sütundur.” — **İbn-i Haldun***

Bu modül, **Hukuk ve Yapay Zeka Etiği** disiplinini ayakta tutan temel aksiyomları, normatif yasaları ve biçimsel ilkeleri tanıtır. Kademe 02–04 arasındaki tüm sorumluluk rejimi, temel haklar denetimi, telif/veri etiği ve otonom sistem hukuku dersleri bu aksiyomatik zemin üzerine inşa edilir.

### Tarihsel ve Kavramsal Çerçeve

Otomasyonla birlikte sorumluluk ve adalet sorularının felsefi kökleri, Aristoteles'in dağıtıcı/düzeltici adalet ayrımına ve 20. yüzyıl ortasında Norbert Wiener'in sibernetik etik uyarılarına kadar uzanır. Ancak derin öğrenmenin, büyük dil modellerinin ve otonom fiziksel sistemlerin (ör. sürücüsüz araçlar, otonom silah sistemleri) yüksek belirsizlikle karar verebilmesi, klasik hukuk sistemlerindeki **kusur, illiyet bağı ve öngörülebilirlik** kavramlarını kökten zorlamaktadır.

Bir yanda AB Yapay Zeka Tüzüğü (EU AI Act), Avrupa Konseyi Yapay Zeka Çerçeve Sözleşmesi, UNESCO Yapay Zeka Etiği Tavsiye Kararı ve OECD İlkeleri küresel normatif bir iskelet oluştururken; diğer yanda pratikte **sorumluluk boşluğu (*responsibility gap*)**, **halüsinasyon/yanlış bilgi zararı**, **algoritmik ayrımcılık** ve **mahremiyet erozyonu** gibi yeni uyuşmazlık tipleri ortaya çıkmaktadır. Bu disiplin, teknik gerçeklik ile normatif adalet taleplerini birbirine tercüme etme yetkinliği kazandırır.

---

## 1. Epistemik Çekirdek İlkeler

- **Normatif Çerçeve ve Hukuk Devleti:** Yapay zeka tasarımlarını ve kullanım senaryolarını pozitif hukuk normları, insan onuru, anayasal eşitlik, ölçülülük ve uluslararası sözleşmeler ışığında temellendirmek.
- **Çok Aktörlü Güç ve Teşvik Analizi:** Geliştirici, sağlayıcı, dağıtıcı (*deployer*), düzenleyici kurum, sigortacı ve zarar gören birey arasındaki bilgi asimetrisi, maliyet ve sorumluluk dağılımını gerçekçi biçimde okumak.
- **Kaynak Doğrulama ve Nesnellik:** Birincil metinleri (mevzuat, yüksek mahkeme içtihadı, standart, teknik denetim raporu) ikincil yorum ve kurumsal halkla ilişkiler söylemlerinden titizlikle ayırmak.
- **Etik İlkelerden Doğrulanabilir Kontrole:** “Adil”, “güvenli” veya “şeffaf” gibi soyut etik beyanları, test edilebilir teknik ve hukuki göstergelere dönüştürmek.

<!-- uaos:gorsel -->
![Otonom araba](../../../assets/lessons/self_driving_car.webp)

> **🔎 Kavram Odağı · Otonom araba** — Otonom araba bilinen diğer adlarıyla robot araba, sürücüsüz araba, çevresini algılayabilen ve çok az insan girdisi veya hiç girdi olmadan hareket edebilen bir otomobil türüdür. Otomotiv ve bilgi teknolojisi şirketlerinin birge çabaları ve ortak girişimleri ile geliştirildi. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Otonom_araba)
>
> *Görsel: Phillip Pessar · CC BY 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Zoox_Self_Driving_Car_Brickell,_Miami_April_2026.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Biçimsel Aksiyomlar

### Nash Dengesi ve Sorumluluk Teşviki
Çok aktörlü bir ekosistemde (ör. YZ geliştiricisi ile piyasa denetleyicisi) her aktörün en iyi yanıtını verdiği denge profili:

$$u_i(s_i^*, s_{-i}^*) \ge u_i(s_i, s_{-i}^*) \quad \forall i$$

Hukuki sorumluluk kuralının (kusur sorumluluğu vs. kusursuz/objektif sorumluluk) seçimi, geliştiricinin **güvenlik testine ($e$) yapacağı yatırımı** doğrudan belirler. Klasik **Hand Formülü** (Ekonomik Haksız Fiil Analizi) uyarınca, bir önlem maliyeti ($B$) zararın gerçekleşme olasılığı ($P$) ile şiddetinin ($L$) çarpımından küçükse önlem almamak ihmal sayılır:

$$B < P \cdot L \implies \text{Önlem almamak hukuken kusur oluşturur}$$

### Güvenlik İkilemi ve “Önce Yayına Al” Baskısı
Küresel teknoloji yarışında bir aktörün güvenlik testlerini atlayarak piyasaya hızlı çıkma çabası, rakiplerde de aynı yönde teşvik doğurarak toplu bir **dibe doğru yarış (*race to the bottom*)** riski yaratır.

### Hukuki Kesinlik, İlliyet Bağı ve Öngörülebilirlik
Kurallar açık, genel, erişilebilir ve geriye yürümez olmalıdır. Ancak kara kutu yapay zeka kararlarında zarar gören tarafın teknik iç yapıya erişimi olmadığından, **ispat yükünün tersine çevrilmesi** veya **ürün sorumluluğu** gibi mekanizmalar tartışılır.

| Etik / Hukuki İlke | Felsefi / Normatif Dayanak | Mühendislik ve Yönetişim Karşılığı |
| :--- | :--- | :--- |
| **Zarar Vermeme (Non-Maleficence)** | Kantçı ödev etiği, haksız fiil hukuku | Kırmızı takım (red-teaming), stres testi, güvenlik eşikleri |
| **İnsan Özerkliği ve Onuru** | İnsan hakları sözleşmeleri | Manipülasyon yasağı, aydınlatılmış bildirim, insan devri |
| **Adalet ve Ayrımcılık Yasağı** | Eşitlik ilkesi, anayasal koruma | Alt grup hata analizi, temsili veri seti, itiraz hakkı |
| **Hesap Verebilirlik (Accountability)** | Hukuk devleti, yargısal denetim | Model kartı, sürüm/veri soy kütüğü, denetim günlüğü |

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["Stratejik / Hukuki Soru"] --> B["Birincil Mevzuat & Kaynak"]
    B --> C["Hipotez & Aktör Analizi (ACH)"]
    C --> D["Senaryo & Risk Değerlendirmesi"]
    D --> E["Politika / Hukuki Görüş"]
    E -->|"Geri Bildirim & Uygulama"| A
```

---

## 4. Adım Adım Çözümlü Örnek ve Sorumluluk Analizi Atölyesi

**Vaka:** Seviye-4 otonom bir teslimat aracı yoğun yağış altında sensör kaynaştırma hatası nedeniyle bir yayanın yaralanmasına yol açmıştır. Olay öncesi teknik raporda şu veriler yer almaktadır: Geliştirici firmanın gece/şiddetli yağış koşulları için ek LiDAR temizleme ve doğrulama testi paketi geliştirmesi araç başına yıllık $B = 1.200\ \text{USD}$ maliyet gerektirmektedir. Bağımsız aktüerya tahmini, bu test yapılmadığında ağır kaza olasılığının araç-yıl başına $P = 0.015$ ve ortalama tazminat/hasar maliyetinin $L = 200.000\ \text{USD}$ olduğunu göstermektedir.

**Adım 1 — Hand Formülü (Ekonomik İhmal Testi):**
Beklenen kaza zararı hesaplanır:

$$P \cdot L = 0.015 \times 200\,000 = 3\,000\ \text{USD / araç-yıl}$$

Önlem maliyeti $B = 1.200\ \text{USD} < 3.000\ \text{USD} = P \cdot L$ olduğundan, bu doğrulama ve donanım güvenlik önleminin alınmaması ekonomik-hukuki analizde açık **kusur / özen yükümlülüğü ihlali** göstergesidir.

**Adım 2 — Çok Aktörlü Sorumluluk Paylaşımı:**
1. **Geliştirici / Üretici:** Yazılım güvenlik hatası, yetersiz kenar durum (*edge case*) testi ve ürün sorumluluğu.
2. **İşletmeci / Dağıtıcı (*Deployer*):** Aracın onaylı operasyonel tasarım alanı (ODD) dışındaki ağır yağışta çalıştırılması.
3. **Altyapı / Düzenleyici:** Açık test ve ruhsatlandırma eşiklerinin eksikliği.

**Adım 3 — Etik ve Hukuki Görüş:**
Yalnızca araç içindeki “sürücüye” veya “yaya dikkatine” odaklanmak modern otonom sistemlerde adil değildir. Hukuken **kara kutu olay veri kaydedicisi (EDR)** üzerinden kayıt zorunluluğu getirilmeli, üretici ile işletmeci arasında müşterek/objektif sorumluluk ve zorunlu sigorta havuzu kurulmalıdır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Yapay Zeka Hukuki Kişilik Kazanıp Kendi Cezasını Çeksin” Yanılgısı:** Bir yazılım sisteminin ahlaki failliği, malvarlığı veya acı çekme kapasitesi yoktur. YZ'ye tüzel kişilik vermek çoğu durumda insan geliştirici ve şirketlerin sorumluluktan kaçmasını (*liability shield*) kolaylaştırır.
2. **Etik Yıkama (*Ethics Washing*):** Bağlayıcı denetim, bütçe ve yaptırım olmaksızın genel geçer “ilkeler bildirgesi” yayımlamak, gerçek hukuki ve toplumsal riskleri azaltmaz.
3. **İzin Verilen Teknolojinin Her Bağlamda Etik Olduğu Varsayımı:** Pozitif hukuk asgari toplumsal tabanı çizer; ancak yasal boşluk bulunan yeni YZ yeteneklerinde (ör. sentetik ses klonlama, duygusal gözetim) etik değerlendirme hukukun önünde gitmek zorundadır.
4. **Sadece Kodun İçine Bakmak:** Bir sistemin ürettiği zarar çoğu zaman tek başına model ağırlıklarından değil, o modelin nasıl eğitildiğinden, hangi arayüzle sunulduğundan ve kullanıcıya ne vaat edildiğinden doğar (sosyo-teknik sistem bakışı).

---

## 6. Öz Değerlendirme Soruları

1. Hand formülünde ($B < P\cdot L$) temel insan hakları veya geri döndürülemez yaşam kaybı söz konusu olduğunda salt parasal maliyet-fayda hesabı neden yetersiz kalabilir?
   *İpucu: Ödev etiği ve ölçülülük ilkesi açısından parasallaştırılamaz hakları tartışınız.*
2. Otonom bir sistemde “sorumluluk boşluğu” (*responsibility gap*) nasıl doğar ve hangi iki hukuki mekanizma bu boşluğu daraltır?
   *İpucu: Öngörülemez öğrenme davranışı karşısında kusursuz sorumluluk ve zorunlu sigortayı inceleyiniz.*
3. Bir yapay zeka sağlayıcısının “açık kaynak ağırlık” yayımlaması durumunda telif, kötüye kullanım ve güvenlik sorumluluğu neden ayrıca tartışılır?
   *İpucu: Çift kullanımlı (*dual-use*) yetenekler ve son kullanıcı erişim kontrolü kaybını düşününüz.*
4. Büyük dil modellerinin ürettiği yanlış bir bilginin (halüsinasyon) kullanıcıya zarar vermesinde, kullanıcıyı uyaran genel bir feragatname (*disclaimer*) hukuki sorumluluğu tamamen kaldırır mı?
   *İpucu: Tüketici hukuku, mesleki kullanım bağlamı ve öngörülebilir güven oluşumunu değerlendiriniz.*
5. “Dibe doğru yarış” (*race to the bottom*) dinamiğini kırmak için uluslararası düzenleme veya standartlar hangi teşvik sorununu çözer?
   *İpucu: Mahkûm ikilemi / Nash dengesi ve ortak güvenlik tabanı oluşturmayı açıklayınız.*

---

## 7. Kademe 01 Uygulama Görevleri

1. **Kavram Haritası:** *Hukuk ve Yapay Zeka Etiği* için en az 12 temel kavramı (sorumluluk boşluğu, Hand formülü, kusursuz sorumluluk, ODD, ethics washing, çift kullanım, Nash dengesi, ölçülülük, hesap verebilirlik, model kartı, EDR, sosyo-teknik sistem) ilişkisel olarak görselleştirin.
2. **Duyarlılık Analizi:** Yukarıdaki otonom araç vakasında ağır kaza olasılığı $P = 0.005$ düzeyine düşerse Hand formülü sonucunun nasıl değişeceğini ve bunun ihtiyati ilke ile gerilimini yorumlayın.
3. **Vaka Karşılaştırması:** AB Yapay Zeka Tüzüğünün dört risk düzeyini (kabul edilemez, yüksek, sınırlı, asgari) somut birer YZ uygulamasıyla eşleştirip gerekçelendirin.
4. **Eleştirel Literatür Özeti:** Kaynakçadaki eserlerden birinin ilgili bölümünü okuyup 300 kelimelik yapılandırılmış özet çıkarın.

---

## Kaynakça

- **K. N. Waltz** — *Theory of International Politics*, Addison-Wesley.
- **M. Shaw** — *International Law*, Cambridge University Press.
- **R. J. Heuer Jr.** — *Psychology of Intelligence Analysis*, CSI.
- **C. von Clausewitz** — *On War (Savaş Üzerine)*, Princeton University Press.
- **M. Coeckelbergh** — *AI Ethics*, MIT Press.
- **S. Russell** — *Human Compatible: Artificial Intelligence and the Problem of Control*, Viking.
- **UNESCO** — *Recommendation on the Ethics of Artificial Intelligence*, 2021.
