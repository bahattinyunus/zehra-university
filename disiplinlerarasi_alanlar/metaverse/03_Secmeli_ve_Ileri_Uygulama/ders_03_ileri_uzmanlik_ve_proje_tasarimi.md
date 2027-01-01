[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Metaverse: İleri Uzmanlık ve Proje Tasarımı
### *Metaverse · Kademe 03 Ders ve Uygulama Modülü*

> *“Geleceği tahmin etmenin en güvenilir yolu, onu ilk ilkelerden başlayarak inşa etmektir.” — **Alan Kay***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Metaverse** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları altında uçtan uca proje tasarlamasını sağlar.

### Tarihsel ve Kavramsal Çerçeve

Metaverse ve uzamsal bilişim, bilgisayar grafikleri, düşük gecikmeli ağ iletişimi, insan-bilgisayar etkileşimi ve dağıtık durum senkronizasyonunu birleştiren disiplinlerarası bir sistem mimarisidir. Bir sanal gerçeklik (VR/XR) deneyiminin inandırıcı ve fizyolojik olarak konforlu olabilmesi yalnızca poligon sayısıyla değil; kullanıcının baş hareketiyle ekranda yeni görüntünün oluşması arasındaki "hareketten fotona gecikme" (motion-to-photon, MTP) süresiyle belirlenir.

Kademe 03 ileri uzmanlık ve proje tasarımı, insan görsel-vestibüler sisteminin tolerans sınırı olan $\text{MTP} \le 20\,\text{ms}$ eşiğini katmanlı bir zaman bütçesi (sensör, ağ, render, ekran yenileme) üzerinden doğrular. Gecikme bu eşiği aştığında iç kulaktaki denge algısı ile gözdeki görüntü ayrışır ve sanal hareket bulantısı (cybersickness) hızla ortaya çıkar.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Çekirdek Kuram & Algoritma** | Yeni mimariler, verimlilik ve matematiksel sınırlar | Kuramsal/deneysel makale taslağı |
| **Sistem & Uçtan Uca Prototip** | Donanım-yazılım eş-tasarımı ve ölçekleme | Açık kaynak çalışan demo |
| **Ölçüm, Eval & Güvenilirlik** | Otomatik değerlendirme ve sağlamlık kıyaslaması | Açık benchmark paketi |
| **Yönetişim, Politika & Strateji** | Standart, düzenleme ve toplumsal etki analizi | Politika ve risk çerçevesi |

<!-- uaos:gorsel -->
![Sanal dünya](../../../assets/lessons/virtual_world.webp)

> **🔎 Kavram Odağı · Sanal dünya** — Sanal yaşam ortamı kullanıcıların çevrimiçi olarak 3 boyutlu modellenmiş bir dünyada işlerini yapabilmelerini sağlayan sistemlerdir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Sanal_d%C3%BCnya)
>
> *Görsel: Walt Faulds · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:SL_Motorbike.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Metaverse** projelerinde tek boyutlu optimizasyon yerine aşağıdaki dört kısıt dengelenir:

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

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: VR/XR Sistemlerinde Hareketten Fotona (MTP) Gecikme Bütçesi Analizi

Bulut/kenar (edge) destekli çok kullanıcılı bir XR eğitim sahnesi $90\,\text{Hz}$ ekran yenileme hızıyla çalıştırılmaktadır. Bir karenin yenileme periyodu $T_{90} = \frac{1000}{90} \approx 11{,}11\,\text{ms}$'dir.

1. **Uçtan uca gecikme bütçesi ($90\,\text{Hz}$ hedefi):**
- Baş izleme sensör füzyonu: $1{,}50\,\text{ms}$
- Ağ iletimi ve kenar sunucu senkronizasyonu: $4{,}00\,\text{ms}$
- Grafik işleme (render) ve zamansal yeniden projeksiyon: $8{,}50\,\text{ms}$
- Ekran tarama ve piksel tepki süresi: $3{,}00\,\text{ms}$
$$\text{MTP}_{90} = 1{,}50 + 4{,}00 + 8{,}50 + 3{,}00 = 17{,}00\,\text{ms}$$
Bu değer $20\,\text{ms}$ fizyolojik eşiğinin altında kaldığından kullanıcı konforu korunur.
2. **$60\,\text{Hz}$ ekrana düşme senaryosu:** Kare periyodu $\frac{1000}{60} \approx 16{,}67\,\text{ms}$'ye uzayarak $+5{,}56\,\text{ms}$ ek bekleme getirir:
$$\text{MTP}_{60} = 17{,}00 + 5{,}56 = 22{,}56\,\text{ms} > 20\,\text{ms}$$
3. **Tasarım yorumu:** Yüksek çözünürlük uğruna kare hızını $60\,\text{Hz}$'e düşürmek sistemi eşik üstüne iter; bunun yerine foveated rendering (göz bebeği odaklı çözünürlük) ile render süresini azaltmak daha doğru bir mimari karardır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Daha Yüksek Çözünürlük Her Zaman Daha İyi VR Deneyimi Sunar:** Çözünürlük artışı render süresini ve MTP gecikmesini yükselterek konforu bozabilir; gecikme kararlılığı saf piksel sayısından önceliklidir.
2. **Standart İnternet Bağlantısı Gerçek Zamanlı Uzamsal Senkronizasyona Yeter:** Geniş bant genişliği yüksek olsa da yüksek paket gidiş-dönüş süresi (RTT > 30 ms) veya jitter avatar hareketlerini kopuklaştırır.
3. **Sanal Bulantı Yalnızca Yeni Kullanıcılarda Geçici Olarak Görülür:** MTP > 20 ms olan kalitesiz bir sistem deneyimli kullanıcılarda bile baş dönmesi ve göz yorgunluğu üretir.

---

## 6. Öz Değerlendirme Soruları

1. Ağ gecikmesi 4,0 ms'den 9,5 ms'ye çıkarsa 90 Hz sistemde toplam MTP kaç ms olur ve eşiği aşar mı?
   *İpucu: Diğer üç bileşeni sabit tutup $9{,}5\,\text{ms}$ ekleyerek $20\,\text{ms}$ sınırıyla karşılaştırın.*
2. 120 Hz ekran yenileme ($8{,}33\,\text{ms}$) kullanımının 90 Hz'e göre sağladığı teorik periyot kazancı kaç milisaniyedir?
   *İpucu: $11{,}11 - 8{,}33$ farkını hesaplayıp hareket bulanıklığına (motion blur) etkisini açıklayın.*
3. Zamansal yeniden projeksiyon (timewarp) tekniği yavaş ağ bağlantısının gecikmesini neden tamamen ortadan kaldıramaz?
   *İpucu: Baş dönmesi açısal olarak düzeltilebilse de sahnedeki diğer nesnelerin veya kullanıcıların fiziksel yer değişimlerinin nasıl öngörülemediğini tartışın.*

---

## 7. Önerilen İleri Araç Yığını

- **Hesaplama & ML:** `Python`, `PyTorch`, `JAX`, `Jupyter`, `Git`
- **Eval & Takip:** `Weights & Biases/MLflow`, `pytest`, `Docker`, `DVC`
- **Literatür:** `arXiv`, `Semantic Scholar`, `Zotero`, `LaTeX`
