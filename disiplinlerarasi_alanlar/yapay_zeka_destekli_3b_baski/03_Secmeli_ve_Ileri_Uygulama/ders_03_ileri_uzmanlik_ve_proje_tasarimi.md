[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Yapay Zeka Destekli 3B Baskı: İleri Uzmanlık ve Proje Tasarımı
### *Yapay Zeka Destekli 3B Baskı · Kademe 03 Ders ve Uygulama Modülü*

> *“Geleceği tahmin etmenin en güvenilir yolu, onu ilk ilkelerden başlayarak inşa etmektir.” — **Alan Kay***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Yapay Zeka Destekli 3B Baskı** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları altında uçtan uca proje tasarlamasını sağlar.

### Tarihsel ve Kavramsal Çerçeve

Yapay Zeka Destekli 3B Baskı (akıllı eklemeli imalat), katmanlı üretim geometrisini bilgisayarlı görü, anomali tespiti ve gerçek zamanlı parametre optimizasyonuyla birleştiren ileri üretim paradigmasıdır. FDM, SLA ve metal SLM süreçlerinde en temel fiziksel ödünleşim, katman kalınlığı ($t$) üzerinden yüzey pürüzlülüğü ("merdiven basamağı" / stair-stepping hatası) ile toplam baskı süresi arasındaki ters ilişkidir.

Kademe 03 ileri uzmanlık ve proje tasarımı, yapay zeka katmanını rastgele bir "kara kutu" olarak değil, geometriye duyarlı adaptif dilimleme (adaptive slicing) ve üretim içi hata yakalama aracı olarak kurgular. Sabit ince katman tüm baskı süresini iki katına çıkarırken, eğimli yüzeyleri tanıyan akıllı dilimleme hem yüksek yüzey kalitesini korur hem de makine zamanı ve enerji tüketimini optimize eder.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Çekirdek Kuram & Algoritma** | Yeni mimariler, verimlilik ve matematiksel sınırlar | Kuramsal/deneysel makale taslağı |
| **Sistem & Uçtan Uca Prototip** | Donanım-yazılım eş-tasarımı ve ölçekleme | Açık kaynak çalışan demo |
| **Ölçüm, Eval & Güvenilirlik** | Otomatik değerlendirme ve sağlamlık kıyaslaması | Açık benchmark paketi |
| **Yönetişim, Politika & Strateji** | Standart, düzenleme ve toplumsal etki analizi | Politika ve risk çerçevesi |

<!-- uaos:gorsel -->
![Stereolithography](../../../assets/lessons/stereolithography.webp)

> **🔎 Kavram Odağı · Stereolithography** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Stereolithography)
>
> *Görsel: Paolo Cignoni · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Schematic_representation_of_Stereolithography.png)*
<!-- /uaos:gorsel -->

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Yapay Zeka Destekli 3B Baskı** projelerinde tek boyutlu optimizasyon yerine aşağıdaki dört kısıt dengelenir:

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

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: 3B Baskıda Katman Kalınlığı, Merdiven Hatası ve Süre Ödünleşimi

Toplam yüksekliği $H = 60\,\text{mm}$ olan bir havacılık bağlantı braketinin $45^\circ$ eğimli kritik yüzeyi bulunmaktadır. İki sabit dilimleme ayarı karşılaştırılmaktadır: $t_1 = 0{,}20\,\text{mm}$ ve $t_2 = 0{,}10\,\text{mm}$.

1. **Normal yöndeki maksimum merdiven basamağı (cusp) hatası:**
$$\delta = t \cos\theta$$
- $t_1 = 0{,}20\,\text{mm}$ için: $\delta_1 = 0{,}20 \cos 45^\circ \approx 0{,}1414\,\text{mm}$ ($141{,}4\,\mu\text{m}$).
- $t_2 = 0{,}10\,\text{mm}$ için: $\delta_2 = 0{,}10 \cos 45^\circ \approx 0{,}0707\,\text{mm}$ ($70{,}7\,\mu\text{m}$).
2. **Katman sayısı ve süre maliyeti:**
$$N_1 = \frac{60}{0{,}20} = 300\text{ katman}, \qquad N_2 = \frac{60}{0{,}10} = 600\text{ katman}$$
3. **Adaptif YZ yorumu:** Sabit $0{,}10\,\text{mm}$ seçmek hatayı yarıya indirir fakat baskı süresini yaklaşık iki katına çıkarır. Dikey ($90^\circ$) duvarlarda $\cos 90^\circ = 0$ olduğundan $0{,}20\,\text{mm}$ kullanıp yalnızca eğimli $15\,\text{mm}$ yüksekliğinde $0{,}10\,\text{mm}$ seçen adaptif algoritma, toplam katman sayısını yalnızca $\frac{45}{0{,}20} + \frac{15}{0{,}10} = 225 + 150 = 375$ katmana çıkararak kritik yüzey hassasiyetini korur.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Daha İnce Katman Her Zaman Daha Güçlü Mekanik Parça Üretir:** Çok ince katmanlarda FDM'de aşırı ısınma veya katmanlar arası bağlanma zayıflaması oluşabilir; en yüksek çekme dayanımı nozul çapının ~%50'si civarındadır.
2. **Yapay Zeka Sensörü Kötü G-Code Tasarımını Tamamen Kurtarır:** Kamera tabanlı anomali tespiti spagetti veya katman kaymasını durdurup hurdayı azaltır; ancak temel destek ve termal büzülme tasarımının yerini tutmaz.
3. **Baskı Parçası İzotropik (Her Yönde Eşit Dayanımlı) Malzemedir:** Eklemeli imalatta $Z$ ekseni (katmanlar arası) bağlanma dayanımı genellikle $XY$ düzleminden belirgin biçimde düşüktür.

---

## 6. Öz Değerlendirme Soruları

1. Parçadaki yüzey açısı yataya daha yakın ($20^\circ$) olsaydı $t = 0{,}20\,\text{mm}$ için merdiven hatası $\delta$ nasıl değişirdi?
   *İpucu: $\cos 20^\circ \approx 0{,}940$ değerini $\cos 45^\circ \approx 0{,}707$ ile karşılaştırarak eğim azaldıkça hatanın büyüdüğünü gösterin.*
2. Adaptif dilimleme 600 yerine 375 katman kullandığında sabit ince katmana göre katman sayısında yüzde kaç tasarruf sağlar?
   *İpucu: $(600 - 375)/600$ oranını hesaplayın.*
3. Görüntü tabanlı bir anomali tespit modeli yüksek duyarlılığa (%98) fakat düşük kesinliğe (%30) sahipse üretim hattında ne sorun yaşanır?
   *İpucu: Yanlış pozitif alarmların sürekli duruş yaratıp toplam hat verimliliğini (OEE) nasıl düşüreceğini değerlendirin.*

---

## 7. Önerilen İleri Araç Yığını

- **Hesaplama & ML:** `Python`, `PyTorch`, `JAX`, `Jupyter`, `Git`
- **Eval & Takip:** `Weights & Biases/MLflow`, `pytest`, `Docker`, `DVC`
- **Literatür:** `arXiv`, `Semantic Scholar`, `Zotero`, `LaTeX`
