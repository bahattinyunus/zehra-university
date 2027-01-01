[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Atık Yönetimi: İleri Uzmanlık ve Proje Tasarımı
### *Atık Yönetimi · Kademe 03 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Atık Yönetimi** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları altında uçtan uca proje tasarlamasını sağlar.

### Tarihsel ve Kavramsal Çerçeve

Atık yönetimi ileri uzmanlık kademesinde biyolojik arıtma ve kompostlaştırma süreçleri, kentsel organik atıkların düzenli depolamaya gitmesini önleyen en etkili döngüsel ekonomi uygulamalarından biridir. Kompostlaşma sürecinde aerobik mikroorganizmaların organik maddeyi koku üretmeden kararlı humusa dönüştürebilmesi için başlangıç karışımının Karbon/Azot ($\text{C/N}$) oranının $25:1$ ile $35:1$ (ideal olarak $\approx 30:1$) aralığında dengelenmesi gerekir.

Gıda ve mutfak atıkları yüksek azot içerikleri nedeniyle çok düşük $\text{C/N}$ oranına sahiptir; tek başına yığın hâline getirildiklerinde amonyak kokusu ve anaerobik bozulma üretirler. Proje tasarımında talaş, budama artığı veya kuru yaprak gibi karbonca zengin yapı maddelerinin doğru kütle oranında harmanlanması, havalandırma enerjisini düşüren ve son kompost kalitesini garanti eden temel süreç mühendisliği adımıdır.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Bakım, Onarım & Arıza Uzmanı** | Kestirimci bakım, titreşim/termal izleme ve arıza giderme | Periyodik bakım planı |
| **CAD / Üretim & Montaj** | Teknik resim, prototip, kalite kontrol ve tolerans | Üretime hazır çizim paketi |
| **Otomasyon & Devreye Alma** | Sensör, PLC, sürücü ve saha montaj koordinasyonu | Devreye alma test formu |
| **DGS & Lisans Tamamlama** | İlgili mühendislik lisansına geçiş hazırlığı | Matematik/fizik/DGS planı |

<!-- uaos:gorsel -->
![Kompost](../../../assets/lessons/compost.webp)

> **🔎 Kavram Odağı · Kompost** — Kompost, bitkisel ve hayvansal atıkların nemli-oksijenli ortamda bozunarak dönüştüğü organik gübredir. Kompost değişik şekillerde ve değişik araçlar kullanarak elde edilebilir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Kompost)
>
> *Görsel: Crystalclear · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Compost_site_germany.JPG)*
<!-- /uaos:gorsel -->

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Atık Yönetimi** projelerinde tek boyutlu optimizasyon yerine aşağıdaki dört kısıt dengelenir:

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

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Belediye Kompost Tesisinde C/N Oranı Dengeleme ve Karışım Oranı Hesabı

Bir kompostlaştırma ünitesine gelen kaynakta ayrılmış gıda atığının karbon oranı $\%30.0$, azot oranı $\%2.0$ ($\text{C/N} = 15$) olarak analiz edilmiştir. Dengeleyici katkı maddesi olarak kullanılacak kuru odun talaşının karbon oranı $\%60.0$ ve azot oranı $\%0.2$ ($\text{C/N} = 300$)'dir. Hedef başlangıç karışım oranı $\text{C/N} = 30.0$ olarak belirlenmiştir.

$1\text{ kg}$ gıda atığına eklenecek talaş miktarına $x\text{ kg}$ diyelim:
$$\frac{\text{Toplam C}}{\text{Toplam N}} = \frac{0.30(1) + 0.60 x}{0.020(1) + 0.002 x} = 30$$

1. **Cebirsel çözüm:**
$$0.30 + 0.60 x = 30(0.020 + 0.002 x) = 0.60 + 0.06 x$$
$$0.54 x = 0.30 \implies x = \frac{0.30}{0.54} \approx 0.556\text{ kg talaş / kg gıda atığı}$$

2. **Doğrulama:** $1\text{ kg}$ gıda + $0.556\text{ kg}$ talaş karışımında toplam $\text{C} = 0.30 + 0.3336 = 0.6336\text{ kg}$, toplam $\text{N} = 0.020 + 0.00111 = 0.02111\text{ kg}$ ve $\text{C/N} = 0.6336 / 0.02111 \approx 30.01$ elde edilir.

**Eleştirel Yorum:** Günlük $10\text{ ton}$ gıda atığı işleyen bir tesiste yaklaşık $5.56\text{ ton}$ talaş/dal parçası gerekecektir. Karışımın sadece kimyasal $\text{C/N}$ oranı değil, nem içeriği ($\%50$–$60$) ve gözenekliliği (oksijen geçişi) de eşzamanlı kontrol edilmelidir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **C/N Oranını Ağırlıklı Element Toplamları Yerine İki Oranın Basit Ortalaması İle Bulmak:** Farklı malzemelerin azot derişimleri çok farklı olduğundan (ör. %2.0 vs %0.2) C/N oranlarının aritmetik ortalaması tamamen yanlış sonuç verir; daima toplam C / toplam N hesaplanır.
2. **Yüksek Karbonlu (Talaş Ağır) Karışımın Sadece Daha Yavaş Değil Daha Kaliteli Kompost Üreteceğini Sanmak:** C/N > 40 olduğunda mikroorganizmalar azot kıtlığına girer, sıcaklık yeterince yükselmez ve patojen inaktivasyonu başarısız olur.
3. **Sadece Kötü Koku Yoksa Kompostun Olgun ve Tarım İçin Güvenli Olduğunu Varsaymak:** Olgunlaşmamış kompost topraktan azot çalarak bitki gelişimini baskılar; çimlenme testi ve termofilik faz (≥55 °C) kayıtları doğrulanmalıdır.

---

## 6. Öz Değerlendirme Soruları

1. Gıda atığı miktarı günlük 18 ton olursa hedef C/N = 30 için günlük yaklaşık kaç ton kuru talaş eklenmelidir?
   *İpucu: 18 ton değerini bulunan $x = 0.556$ kg/kg oranıyla doğrudan çarpın.*
2. Kompost yığınında nem %70'in üzerine çıktığında neden hızla çürük yumurta/amonyak kokusu başlar?
   *İpucu: Gözeneklerin suyla dolmasının oksijen difüzyonunu keserek anaerobik fermantasyona yol açması üzerinden açıklayın.*
3. Tesisin termofilik evrede birkaç gün boyunca 55 °C üzerinde tutulmasının yasal ve biyolojik gerekçesi nedir?
   *İpucu: Yabancı ot tohumları ve insan/bitki patojenlerinin hijyenizasyonu açısından yanıtlayın.*

---

## 7. Önerilen İleri Araç Yığını

- **Çizim & Şema:** `FreeCAD`, `LibreCAD`, `QElectroTech`, `KiCad`
- **Simülasyon:** `LTspice`, `FluidSIM Demo`, `OpenPLC`
- **Takip & Veri:** `Excel/Sheets`, `Trello/Notion`, `Markdown`
