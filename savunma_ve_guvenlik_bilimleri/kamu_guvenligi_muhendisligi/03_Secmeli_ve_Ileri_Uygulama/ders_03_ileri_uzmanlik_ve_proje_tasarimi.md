[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Kamu Güvenliği Mühendisliği: İleri Uzmanlık ve Proje Tasarımı
### *Kamu Güvenliği Mühendisliği · Kademe 03 Ders ve Uygulama Modülü*

> *“Adalet ve stratejik öngörü, devletlerin ve medeniyetlerin kalıcılığını belirleyen iki temel sütundur.” — **İbn-i Haldun***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Kamu Güvenliği Mühendisliği** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları altında uçtan uca proje tasarlamasını sağlar.

### Tarihsel ve Kavramsal Çerçeve

Kamu güvenliği mühendisliği, klasik kolluk ve yangın güvenliği uygulamalarının ötesine geçerek kalabalık dinamiği, kritik altyapı dayanıklılığı, acil durum haberleşmesi ve risk tabanlı tahliye tasarımını aynı sistem mimarisinde birleştirir. Modern kentlerde stadyumlar, metro istasyonları ve hastane yerleşkeleri gibi yüksek yoğunluklu yapılar, yalnızca normatif mevzuat kontrol listeleriyle değil; performans tabanlı mühendislik modelleri, senaryo simülasyonları ve çok katmanlı algılama ağlarıyla korunmak zorundadır.

Bu ileri uzmanlık kademesinde proje tasarımı, tekil bir güvenlik ekipmanı seçmekten ziyade algılama, karar verme, yönlendirme ve fiziksel kapasite arasındaki ödünleşimleri nicel olarak doğrulamaya odaklanır. Maliyet, estetik, günlük operasyonel akış ve ekstrem olay dayanıklılığı birbirine karşı çalışan kısıtlar olduğundan; mühendis, tek nokta arızası (single point of failure) olasılığını hesaba katan güvenli başarısızlık (fail-safe) mimarileri kurgulamak ve mevcut tahliye süresi ile gerekli tahliye süresi arasındaki marjı kanıta dayalı biçimde ortaya koymakla yükümlüdür.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Uluslararası Hukuk & Tahkim** | Deniz hukuku (UNCLOS), sözleşmeler ve uyuşmazlık çözümü | Hukuki mütalaa / vaka analizi |
| **Stratejik Güvenlik & Doktrin** | Caydırıcılık, bölgesel denge ve savunma planlaması | Masa başı kriz simülasyonu |
| **İstihbarat & Açık Kaynak Analizi** | OSINT doğrulama, dezenformasyon tespiti ve tahmin | Kaynak dereceli brifing dosyası |
| **Kamu Politikası & Diplomasi** | Düzenleyici etki analizi, müzakere ve kurumsal reform | Bakanlık/kurum politika notu |

<!-- uaos:gorsel -->
![Crowd control](../../../assets/lessons/crowd_control.webp)

> **🔎 Kavram Odağı · Crowd control** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Crowd_control)
>
> *Görsel: Katie Chan · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:London_Marathon_2014_-_First_aiders_(03).jpg)*
<!-- /uaos:gorsel -->

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Kamu Güvenliği Mühendisliği** projelerinde tek boyutlu optimizasyon yerine aşağıdaki dört kısıt dengelenir:

| Boyut | Temel Soru | Doğrulama Yöntemi |
| :--- | :--- | :--- |
| **Performans / Etki** | Hedeflenen ölçüt ölçülebilir düzeyde karşılanıyor mu? | Kıyaslama, test verisi veya pilot uygulama |
| **Güvenilirlik / Risk** | Kenar durumlar ve olası arıza modları yönetiliyor mu? | Stres testi, FMEA veya duyarlılık analizi |
| **Maliyet / Kaynak** | Zaman, bütçe, enerji veya iş gücü sınırı korunuyor mu? | Bütçe/maliyet tablosu ve alternatif analizi |
| **Etik / Sürdürülebilirlik** | Yasal, çevresel ve toplumsal etki kabul edilebilir mi? | Mevzuat, gizlilik ve yaşam döngüsü kontrolü |

---

## 3. Uygulamalı Proje Geliştirme Aşamaları

1. **Kapsam ve Kısıt Belgesi (Hafta 1–2):** Problem tanımı, ölçülebilir başarı kriterleri ve kapsam dışı maddeler netleştirilir.
2. **Alternatif Tasarım İncelemesi (Hafta 3–5):** En az iki yaklaşım avantaj/dezavantaj matrisiyle karşılaştırılır ve gerekçeli seçim yapılır.
3. **Prototip ve Doğrulama (Hafta 6–11):** Çalışan model, analiz, vaka dosyası veya tasarım iterasyonlarla test edilerek revize edilir.
4. **Final Teslim ve Savunma (Hafta 12–14):** Rapor, yeniden üretilebilir dosyalar ve yönetici özeti akran/jüri değerlendirmesine sunulur.

---

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Metro İstasyonu Platformu Performans Tabanlı Tahliye ve Yedeklilik Analizi

Yoğun saatlerde aynı anda $N = 2520$ yolcunun bulunduğu bir yeraltı metro platformunda üç eşit çıkış kapısı tasarlanmıştır; her kapının net genişliği $w = 1.8\text{ m}$ ve kalabalık koşullarında özgül akış kapasitesi $q = 1.3\text{ kişi}/(\text{m}\cdot\text{s})$ olarak kabul edilsin. Algılama, anons ve yolcu tepki süresi toplamı $t_{\text{pre}} = 60\text{ s}$, duman yayılım modelinden elde edilen kullanılabilir güvenli tahliye süresi ise $\text{ASET} = 480\text{ s}$ olarak verilmiştir.

1. **Normal çalışma (3 kapı aktif):** Toplam akış kapasitesi $Q = 3 \times 1.8 \times 1.3 = 7.02\text{ kişi/s}$ olur. Hareket süresi $t_{\text{mov}} = \frac{2520}{7.02} \approx 359\text{ s}$ ve gerekli toplam tahliye süresi:
$$\text{RSET} = t_{\text{pre}} + t_{\text{mov}} = 60 + 359 = 419\text{ s} \approx 7.0\text{ dk}$$
Bu durumda güvenlik marjı $480 - 419 = 61\text{ s}$ olur.

2. **Tek kapı devre dışı (arıza/blokaj) senaryosu:** Kalan kapasite $Q' = 2 \times 1.8 \times 1.3 = 4.68\text{ kişi/s}$ düzeyine iner; $t'_{\text{mov}} = \frac{2520}{4.68} \approx 538\text{ s}$ ve $\text{RSET}' = 60 + 538 = 598\text{ s}$ olarak bulunur.

**Eleştirel Yorum:** Normal koşulda 61 s'lik pozitif marj yeterli görünse de tek bir kapının devre dışı kalması 118 s'lik kritik bir açığa yol açmaktadır. İleri tasarım kararı, yalnızca toplam genişliği büyütmek değil; duman tahliye fanlarıyla $\text{ASET}$'i uzatmak veya dördüncü bağımsız çıkışı ekleyerek yedeklilik (N-1) kriterini sağlamaktır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Tahliye Süresini Yalnızca Yürüme Hızıyla Hesaplamak:** Uygulamada toplam sürenin önemli bir bölümü algılama ve insan tepkisi ($t_{\text{pre}}$) aşamasında harcanır; bunu ihmal etmek RSET değerini tehlikeli biçimde düşük tahmin etmeye yol açar.
2. **Nominal Kapı Genişliğinin Tamamını Etkin Akış Kabul Etmek:** İnsanlar kapı kasalarına ve duvarlara temas etmeden ilerlediğinden kenar etkisi (boundary layer) nedeniyle etkin genişlik fiziksel genişlikten küçüktür.
3. **ASET > RSET Eşitsizliğinin Her Senaryoda Yeterli Olduğunu Sanmak:** Kıl payı sağlanan bir marj, kapı blokajı veya yönlendirme tabelası kaybında hızla negatife döner; N-1 yedeklilik ve belirsizlik katsayısı zorunludur.

---

## 6. Öz Değerlendirme Soruları

1. Aynı istasyonda dördüncü bir 1.8 m kapı eklendiğinde tek kapı arızalıyken RSET kaç saniye olur?
   *İpucu: Arıza durumunda üç aktif kapının çalıştığını varsayarak normal senaryodaki Q = 7.02 kişi/s değerini tekrar kullanın.*
2. Anons ve dinamik yönlendirme sistemi tepki süresini 60 s'den 35 s'ye indirirse güvenlik marjı iki kapı senaryosunu kurtarır mı?
   *İpucu: Yeni RSET' değerini 480 s olan ASET eşiğiyle doğrudan karşılaştırarak aradaki farkı hesaplayın.*
3. Duman kontrolü ile ASET'i artırmak mı yoksa ek fiziksel çıkış açmak mı maliyet-etkinlik ve güvenilirlik açısından daha dayanıklıdır?
   *İpucu: Aktif mekanik sistemlerin enerji/bakım bağımlılığı ile pasif yapısal çözümlerin doğal güvenilirliğini kıyaslayın.*

---

## 7. Önerilen İleri Araç Yığını

- **Araştırma & Atıf:** `Zotero`, `EUR-Lex`, `Resmi Gazete`, `ICJ/ECHR HUDOC`
- **OSINT & Coğrafya:** `QGIS`, `Maltego/Gephi`, `Wayback Machine`, `Flightradar/AIS`
- **Yazım & Görselleştirme:** `Obsidian/Markdown`, `Draw.io`, `Python (networkx)`
