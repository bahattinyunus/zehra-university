[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Prompt Mühendisliği: Araştırma Metodolojisi ve Bitirme Projesi
### *Prompt Mühendisliği · Kademe 04 Ders ve Uygulama Modülü*

> *“Geleceği tahmin etmenin en güvenilir yolu, onu ilk ilkelerden başlayarak inşa etmektir.” — **Alan Kay***

Bu modül, **Prompt Mühendisliği** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Prompt mühendisliği araştırmaları, büyük dil modellerinin sezgisel deneme-yanılma ile yönlendirilmesinden sistematik değerlendirme kümeleri, bağlam mimarisi, RAG boru hatları ve istatistiksel ablasyon deneylerine doğru olgunlaşmaktadır. Bir sistem isteminin kalitesi üç-beş el yapımı örnekle değil, versiyonlanmış test setleri, halüsinasyon oranları ve gecikme-maliyet bütçesiyle ölçülür.

Bitirme projesinde her istem şablonu Git üzerinde sürüm kontrolüne alınmalı, model sıcaklığı (temperature), sistem talimatı, bağlam penceresi boyutu ve değerlendirme rubriği sabitlenmelidir. Tekrarlanabilir olmayan ekran görüntüleri akademik kanıt olarak kabul edilmez.

---

## 1. Bitirme Araştırma Tasarımı ve Yöntemler

| Yöntem / Yaklaşım | Kapsam ve Uygulama Amacı |
| :--- | :--- |
| **Sistematik Ablasyon Deneyleri** | Hipotezin hangi bileşenden kaynaklandığını izole etme. |
| **Kırmızı Takım (Red-Teaming)** | Adversarial senaryolarla başarısızlık modlarını keşfetme. |
| **Çoğaltma Çalışması (Replication)** | Önde gelen makalelerin bulgularını bağımsız kodla doğrulama. |

---

## 2. Güncel Açık Problemler ve Bitirme Konu Havuzu

1. **Düşük veri ve enerjiyle yüksek genelleme başarımı sağlayan verimli mimariler**
2. **Karmaşık çoklu ajan sistemlerinde güvenilirlik ve hata birikiminin kontrolü**
3. **Sınır teknolojilerin küresel erişim, etik ve güvenlik dengesi**

---

## 3. 14 Haftalık Bitirme Projesi Takvimi

| Faz | Hafta | Ana Kilometre Taşı | Teslimat |
| :--- | :---: | :--- | :--- |
| **I. Keşif & Soru** | 1–3 | Literatür taraması, araştırma boşluğu ve hipotez tanımı | Öneri formu (Proposal) |
| **II. Tasarım & Etik** | 4–5 | Veri/örneklem/araç seçimi ve etik/güvenlik onayı | Yöntem bölümü taslağı |
| **III. Uygulama** | 6–10 | Deney, saha, simülasyon, analiz veya vaka yürütme | Ara rapor ve ham bulgular |
| **IV. Doğrulama** | 11–12 | Hata/duyarlılık analizi, sınırlılıklar ve karşılaştırma | Bulgular & tartışma bölümü |
| **V. Yazım & Savunma** | 13–14 | Redaksiyon, kaynakça denetimi ve jüri sunumu | Nihai tez/rapor & savunma |

---

## 4. Kalite, Tekrarlanabilirlik ve Savunma Kontrol Listesi

- [ ] **Açık Araştırma Sorusu:** Ölçülebilir, daraltılmış ve literatürdeki bir boşluğa bağlanmış soru.
- [ ] **Kanıt ve Veri Bütünlüğü:** Ham veriler, kaynaklar veya hesap adımları bağımsız doğrulamaya hazır.
- [ ] **Sınırlılıkların Bildirimi:** Çalışmanın geçerli olduğu sınırlar ve olası yanlılıklar şeffafça tartışıldı.
- [ ] **Etik ve Atıf Uyumu:** İntihal taraması, gizlilik/KVKK kontrolü ve tutarlı kaynakça biçimi tamamlandı.
- [ ] **Temiz Sunum:** 10–15 dakikalık akıcı savunma sunumu ve olası jüri sorularına yedek ekler hazır.

---

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: RAG İstem Şablonunda Maliyet, Gecikme ve Doğruluk Ödünleşim Analizi

**Senaryo:** Kurumsal bir teknik destek asistanında iki istem stratejisi $N = 200$ etiketli soruluk sabit bir değerlendirme kümesinde sınanmaktadır. Strateji A (tek aşamalı, ortalama $1\,200$ girdi + $250$ çıktı token) %78 doğruluk ve soru başı $1.1\ \text{s}$ gecikme verirken; Strateji B (atıf zorunlu + doğrulama adımlı, ortalama $3\,000$ girdi + $600$ çıktı token) %86 doğruluk ve $2.8\ \text{s}$ gecikme üretmektedir.

**Adım 1 — Örnek Maliyet Hesabı:** ($1\text{M}$ girdi token $= \$2$, $1\text{M}$ çıktı token $= \$8$ varsayımıyla)
$$C_A = \frac{1200 \times 2 + 250 \times 8}{10^6} = \$0.0044/\text{soru}, \qquad C_B = \frac{3000 \times 2 + 600 \times 8}{10^6} = \$0.0108/\text{soru}$$

**Adım 2 — Karar Yorumu:** Aylık $100\,000$ sorguda B stratejisi $\$640$ ek maliyet getirirken hata sayısını $22\,000$'den $14\,000$'e indirir ($8\,000$ daha az hata; hata başı ek maliyet $\$0.08$). Kritik regüle alanlarda B, düşük riskli sohbet akışlarında ise yönlendirmeli hibrit mimari tercih edilir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Kısa Testle Genelleme Yapma:** On soruluk keyfi denemede iyi çalışan bir istem kenar durumlarda ve uzun bağlamlarda hızla bozulur.
2. **Daha Uzun Bağlam = Daha Doğru Yanıt:** İlgisiz belgelerin doldurulduğu uzun bağlamlarda 'ortada kaybolma' (*lost in the middle*) etkisi doğruluğu düşürür.
3. **Deterministik Çıktı Varsayımı:** `temperature = 0` bile bulut sağlayıcıların kayan nokta ve parti değişiklikleri nedeniyle her zaman birebir aynı yanıtı garanti etmez.

---

## 7. Öz Değerlendirme Soruları

1. İstem değişikliklerini değerlendirirken 'LLM-as-a-Judge' kullanıyorsanız hangi yanlılık kontrolünü eklemelisiniz?
   *İpucu: Konum yanlılığı ve insan etiketli alt küme kalibrasyonunu düşününüz.*
2. Yukarıdaki örnekte hata başı birim maliyet $\$0.08$ iken bir çağrı merkezi eskalasyonunun maliyeti $\$3.50$ ise hangi strateji rasyoneldir?
   *İpucu: Hata önleme kazancıyla ek token maliyetini kıyaslayınız.*
3. Prompt enjeksiyonu riskine karşı güvenilmeyen kullanıcı metnini nasıl izole edersiniz?
   *İpucu: Yapılandırılmış sınır etiketleri ve yetki ayrımını açıklayınız.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **I. Goodfellow, Y. Bengio, A. Courville** — *Deep Learning*: Modern derin öğrenme temelleri.
- **D. MacKay** — *Information Theory, Inference, and Learning Algorithms*: Bilgi kuramı ve olasılık.
- **S. Russell & P. Norvig** — *Artificial Intelligence: A Modern Approach*: Klasik ve modern YZ ansiklopedisi.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
