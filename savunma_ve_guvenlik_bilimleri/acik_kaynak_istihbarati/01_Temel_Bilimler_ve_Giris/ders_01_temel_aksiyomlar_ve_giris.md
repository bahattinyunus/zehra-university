[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Açık Kaynak İstihbaratı (OSINT): Temel Aksiyomlar ve Kuramsal Giriş
### *Açık Kaynak İstihbaratı (OSINT) · Kademe 01 Ders ve Uygulama Modülü*

> *“İstihbaratın gerçek değeri sırrın gizliliğinde değil; dağınık ve kamuya açık sinyaller arasından doğrulanmış anlamı zamanında çıkarabilme disiplinindedir.” — **Sherman Kent (uyarlama)***

Açık Kaynak İstihbaratı (*Open-Source Intelligence — OSINT*), yasal olarak kamuya açık bulunan verilerin —uydu görüntüleri, ticari gemi/uçak konum yayınları (AIS/ADS-B), resmî siciller, akademik yayınlar, medya akışları, harita katmanları ve arşivlenmiş web sayfalarının— sistematik biçimde toplanması, doğrulanması, analiz edilmesi ve karar vericiye anlamlı istihbarat ürünü olarak sunulması disiplinidir. Önemli bir kavramsal ayrım baştan yapılmalıdır: *açık kaynak verisi (ham bilgi)* ile *istihbarat (doğrulanmış, bağlamsallaştırılmış ve belirsizliği ölçülmüş yargı)* aynı şey değildir. Bu giriş modülü, Kademe 02–04 arasındaki coğrafi konumlama (GEOINT/geolocation), zamanlama doğrulaması (chronolocation), dijital arşivleme ve yapılandırılmış analitik teknikler (*ACH*) derslerinin epistemik ve etik temelini oluşturur.

---

## 1. Epistemik Çekirdek İlkeler

Profesyonel OSINT çalışması üç vazgeçilmez aksiyoma dayanır. Birinci ilke **kaynak doğrulama ve doğrulama zinciridir (*Chain of Verification*)**. Dijital çağda bir görüntünün veya belgenin viral olması onun doğruluğu hakkında hiçbir kanıt sunmaz. Her ham veri; *kimlik* (ilk kim yükledi?), *mekân* (gerçekten iddia edilen yerde mi çekildi?), *zaman* (eski bir olayın yeniden dolaşıma sokulmuş hâli mi?) ve *bütünlük* (manipüle edilmiş veya bağlamından koparılmış mı?) sorularından geçirilmeden analitik ürüne dahil edilemez.

İkinci ilke **bilişsel önyargılara karşı yapılandırılmış savunmadır**. Richards J. Heuer'in klasikleşmiş incelemesinde gösterdiği gibi istihbarat hatalarının çoğu bilgi eksikliğinden değil, analistin kendi *doğrulama önyargısı* (confirmation bias) ve *çapa etkisi* (anchoring) yüzünden kanıtları ilk sezgisine uydurmasından doğar. Bu nedenle OSINT analisti tek bir hikâyeyi destekleyen delilleri toplamakla yetinmez; **Rakip Hipotezlerin Analizi (ACH)** yöntemiyle hangi kanıtın kendi en sevdiği hipotezi *çürütebileceğini* aktif biçimde arar.

Üçüncü ilke **hukuki meşruiyet, etik sınır ve kaynak koruma (OPSEC)** ilkesidir. Gerçek OSINT yalnızca yasal ve kamuya açık kaynakları kullanır; yetkisiz sistem erişimi, kimlik avı, sızdırılmış özel kişisel verilerin kötüye kullanımı veya sivil mahremiyet ihlalleri OSINT değil yasadışı faaliyet kapsamındadır. Ayrıca analist kendi araştırma izinin (*digital footprint*) hedef aktörleri uyarmaması veya üçüncü kişileri tehlikeye atmaması için pasif araştırma hijyenine uymalıdır.

<!-- uaos:gorsel -->
![Geopositioning](../../../assets/lessons/geolocation.webp)

> **🔎 Kavram Odağı · Geopositioning** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Geopositioning)
>
> *Görsel: Éric Chassaing · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Geolocation.png)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Formal Modeller ve Karşılaştırma

### 2.1. NATO / Admiralty 6×6 Kaynak ve Bilgi Güvenilirlik Sistemi
Her OSINT bulgusu iki bağımsız eksende derecelendirilir; böylece “kaynağın geçmiş güvenilirliği” ile “tekil bilginin doğrulanabilirliği” birbirine karışmaz:

| Kaynak Güvenilirliği (Harf) | Bilgi Doğruluğu (Rakam) | Analitik Anlam |
| :--- | :--- | :--- |
| **A** — Tamamen güvenilir | **1** — Bağımsız kaynaklarla doğrulandı | Birinci sınıf birincil kanıt (`A1`) |
| **B** — Genellikle güvenilir | **2** — Büyük olasılıkla doğru | Çoğu zaman güçlü istihbarat temeli (`B2`) |
| **C** — Oldukça güvenilir | **3** — Muhtemelen doğru | Ek doğrulama gerektirir (`C3`) |
| **D** — Genellikle güvenilir değil | **4** — Şüpheli / kuşkulu | Tek başına karar dayanağı olamaz |
| **E** — Güvenilir değil | **5** — Olasılık dışı | Dezenformasyon şüphesiyle incelenir |
| **F** — Güvenilirliği değerlendirilemiyor | **6** — Doğruluğu değerlendirilemiyor | Yeni / anonim açık kaynak (`F6`) |

### 2.2. Gölge Geometrisiyle Zaman Doğrulama (Chronolocation)
Açık havada çekilmiş bir görüntüde yüksekliği $H$ olan dik bir cismin (direk, bina) gölge uzunluğu $L$ ölçüldüğünde güneşin yükseklik açısı ($\alpha$) şu temel trigonometrik bağıntıyla bulunur:

$$\tan(\alpha) = \frac{H}{L}$$

Coğrafi koordinatlar (enlem/boylam) bilindiğinde, güneşin gökyüzündeki azimut (pusula yönü) ve yükseklik açısı ($\alpha$) belirli tarih/saat çiftleri için astro-geometrik araçlarla eşleştirilerek görüntünün iddia edilen gün ve saatte çekilip çekilmediği yüksek doğrulukla sınanır.

### 2.3. İstihbarat Disiplinleri İçinde OSINT'in Konumu

| Disiplin | Ana Veri Kaynağı | Güçlü Yönü | Başlıca Kısıtı |
| :--- | :--- | :--- | :--- |
| **OSINT** | Kamuya açık dijital/basılı kaynaklar | Düşük maliyet, paylaşılabilirlik, hızlı ölçek | Dezenformasyon ve manipülasyon gürültüsü |
| **GEOINT / IMINT** | Ticari veya askerî uydu/hava görüntüleri | Nesnel fiziksel mekân ve değişim tespiti | Bulut örtüsü, yeniden geçiş aralığı |
| **SIGINT** | Elektronik/haberleşme sinyalleri | Yüksek gizlilikte anlık operasyonel bilgi | Yüksek teknik maliyet ve hukuki kısıt |
| **HUMINT** | İnsan kaynakları | Niyet, moral ve gizli karar bağlamı | Kaynak yanlılığı, güvenilirlik ve güvenlik riski |

---

## 3. Uçtan Uca OSINT İstihbarat Döngüsü

```mermaid
flowchart LR
    A["İstihbarat İhtiyacı &\nSoru Tanımlama"] --> B["Açık Kaynak Toplama\nve Arşivleme (Hash)"]
    B --> C["Kaynak & İçerik Doğrulama\n(Admiralty A1–F6)"]
    C --> D["Coğrafi / Zamanlama &\nACH Hipotez Analizi"]
    D --> E["Güven Düzeyli Rapor\n(Olasılık Dili)"]
    E -->|"Karar Verici Geri Bildirimi\n& Bilgi Boşluğu"| A
```

---

## 4. Adım Adım Çözümlü Örnek: Sosyal Medya Fotoğrafının Doğrulama ve ACH Analizi

Bir kriz bölgesinden paylaşılan bir fotoğrafta “*Bu sabah saat 10:00'da kuzey limanındaki depoda yangın çıktığı*” iddia edilmektedir. Analist bu iddiayı dört adımda doğrular.

**Adım 1 — Tersine Görsel Arama ve Arşivleme:**
Görüntünün orijinal dosyası değiştirilmeden kaydedilir, SHA-256 özeti (hash) alınır ve farklı arama motorlarında tersine görsel arama yapılır. Aynı fotoğrafın 3 ay önce farklı bir blogda yer almadığı görülür; yani görüntü ilk bakışta *geri dönüştürülmüş* değildir (ancak henüz doğrulanmış da değildir).

**Adım 2 — Coğrafi Konumlama (Geolocation):**
Fotoğrafın arka planındaki silindirik yakıt tanklarının dizilimi, vinç renkleri ve kıyı şeridi eğriliği açık uydu görüntüleriyle çakıştırılır. Üç bağımsız nirengi noktası (tank sayısı = 4, kırmızı-beyaz kule, yol kesişimi açısı) doğu yönlü bir sanayi limanıyla tam eşleşir; ancak iddia edilen *kuzey limanı* ile eşleşmediği ortaya çıkar!

**Adım 3 — Gölge Geometrisiyle Zaman Kontrolü (Chronolocation):**
Depo yanındaki 10 metrelik düz direğin gölge uzunluğu yaklaşık 5.8 m ölçülür ($\tan \alpha = 10 / 5.8 \approx 1.72 \implies \alpha \approx 59.9^\circ$). Ayrıca gölge güneybatı değil kuzeydoğu yönüne düşmektedir. Mevsimsel güneş tablolarına göre o enlemde sabah 10:00'da güneş yüksekliği yalnızca $\sim 34^\circ$'dir ve gölge batıya düşer. Dolayısıyla fotoğraf iddia edilen sabah saat 10:00'da değil, **öğleden sonra erken saatlerde** çekilmiştir.

**Adım 4 — Raporlama (Kalibre Edilmiş Olasılık Dili):**
Analist kesin konuşma tuzaklarından kaçınarak net bir yargı sunar: *“Görselin yüksek olasılıkla doğu sanayi limanına ait olduğu, ancak iddia edilen kuzey limanını temsil etmediği; ayrıca gölge geometrisi nedeniyle sabah 10:00 yerine öğleden sonra saatlerinde çekildiği değerlendirilmektedir (`B2` doğrulama düzeyi).”*

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Üç farklı haber sitesi aynı bilgiyi yazdıysa doğrulanmış demektir.”** *Döngüsel raporlama (circular reporting)* tuzağıdır. On site de aynı tekil anonim sosyal medya gönderisini kaynak gösteriyorsa elinizde on kanıt değil, yalnızca **bir** doğrulanmamış kaynak vardır.
2. **“OSINT araçları (otomatik tarayıcılar) analistin yerini alır.”** Araçlar veri toplama hızını artırır; ancak bağlamı okuma, sahte niyeti sezme ve hipotez çürütme yeteneği yalnızca disiplinli insan muhakemesine aittir.
3. **“Açık kaynaktan bulunan her kişisel veri sınırsızca yayınlanabilir.”** Hukuki ve etik açıdan büyük hatadır. Kamuya açık verinin toplu hâlde profil çıkarımı (*doxxing*) amacıyla derlenmesi hem veri koruma yasalarını ihlal eder hem de ciddi fiziksel güvenlik riski doğurur.

---

## 6. Öz Değerlendirme Soruları

1. Ham açık kaynak verisi (OSINF) ile bitmiş açık kaynak istihbaratı (OSINT) arasındaki temel farkı somut bir örnekle açıklayın. *(İpucu: Doğrulama, bağlam ve karar vericiye yönelik olasılıklı yargı.)*
2. NATO Admiralty sisteminde `B2` ile `F1` notlarının neden birbirinden farklı analitik anlam taşıdığını açıklayın. *(İpucu: Kaynak geçmişi vs. tekil olayın bağımsız teyidi.)*
3. Bir fotoğrafın doğrulaması sırasında *döngüsel raporlama* hatasına düşmemek için hangi kontrol sorusunu sormalısınız? *(İpucu: “İlk orijinal kaynak kim?”)*
4. Gölge uzunluğunun cismin kendi boyuna tam eşit olduğu ($L = H$) bir açık alan fotoğrafında güneş yükseklik açısı ($\alpha$) kaç derecedir? *(İpucu: $\tan \alpha = 1$.)*
5. Rakip Hipotezlerin Analizi (ACH) matrisinde neden hipotezi “destekleyen” kanıtlardan çok onu “tutarsız kılan / çürüten” kanıtlar belirleyicidir? *(İpucu: Doğrulama önyargısını kırma ve yanlışlama gücü.)*

---

## Kaynakça

- **R. J. Heuer Jr.** — *Psychology of Intelligence Analysis* (CIA Center for the Study of Intelligence): Bilişsel önyargılar ve ACH yönteminin kurucu metni.
- **E. Higgins** — *We Are Bellingcat* (Bloomsbury): Modern açık kaynak doğrulama, geolocation ve vaka analizi örnekleri.
- **M. Bazzell** — *Open Source Intelligence Techniques*: Disiplinli açık kaynak toplama, arşivleme ve operasyonel hijyen.
- **R. J. Heuer Jr. & R. H. Pherson** — *Structured Analytic Techniques for Intelligence Analysis* (CQ Press): Yapılandırılmış istihbarat analiz teknikleri.
- **M. Lowenthal** — *Intelligence: From Secrets to Policy* (CQ Press): İstihbarat döngüsü ve karar verici ilişkisi.
