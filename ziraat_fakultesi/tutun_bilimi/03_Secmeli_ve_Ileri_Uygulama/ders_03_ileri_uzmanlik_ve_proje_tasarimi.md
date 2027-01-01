[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Tütün Bilimi: İleri Uzmanlık ve Proje Tasarımı
### *Tütün Bilimi · Kademe 03 Ders ve Uygulama Modülü*

> *“Toprağın sağlığı, toplumun sağlığının ve medeniyetin sürekliliğinin ilk koşuludur.” — **Norman Borlaug***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Tütün Bilimi** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları altında uçtan uca proje tasarlamasını sağlar.

### Tarihsel ve Kavramsal Çerçeve

Tütün Bilimi (*Nicotiana tabacum*), tarla agronomisinden yaprak kimyasına, kurutma (kürleme) termodinamiğinden kalite sınıflandırmasına uzanan özel bir endüstri bitkileri disiplinidir. Türk (Oryantal) tipi güneş kurutmalı tütünlerle Virginia (fırın/flue-cured) ve Burley (hava kurutmalı) tiplerinin duyusal ve ticari değeri, hasat sonrası yaprak içi nişastanın şekere dönüşümü ile azotlu bileşik/nikotin dengesinin hassas nem-sıcaklık eğrisinde yönetilmesine bağlıdır.

Kademe 03 ileri uzmanlık ve proje tasarımı, yaş yapraktan depolanabilir kuru balyaya geçişteki kütle dengesini ve indirgen şeker/nikotin (Schmuck ilişkili kalite) oranını nicel olarak hesaplamayı kapsar. Yetersiz kurutma küflenme ve mikotoksin riskine yol açarken, aşırı hızlı kurutma yeşil yaprak sabitlenmesine ve yüksek ticari sınıf kaybına neden olur.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Hassas & Dijital Tarım** | İHA, uydu görüntüsü, sensör ve otomatik sulama | NDVI/verim optimizasyon raporu |
| **Islah & Biyoteknoloji** | Kurağa/hastalığa dayanıklı çeşit ve verim artırma | Deneme tasarımı ve analiz raporu |
| **Sürdürülebilir & Organik Üretim** | Onarıcı tarım, karbon tutulumu ve sertifikalı üretim | Organik/İyi Tarım geçiş planı |
| **Gıda Güvenliği & Soğuk Zincir** | HACCP, raf ömrü, işleme teknolojisi ve kalite | HACCP planı ve izlenebilirlik dosyası |

<!-- uaos:gorsel -->
![Curing of tobacco](../../../assets/lessons/curing_of_tobacco.webp)

> **🔎 Kavram Odağı · Curing of tobacco** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Curing_of_tobacco)
>
> *Görsel: Sjschen (Sjschen) · CC BY 2.5 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:DunhillEarlyMorningPipeMurrays.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Tütün Bilimi** projelerinde tek boyutlu optimizasyon yerine aşağıdaki dört kısıt dengelenir:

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

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Tütün Kürlemesinde Kütle Dengesi ve Şeker/Nikotin Kalite Oranı

Bir kurutma odasına (flue-curing) başlangıç nemi $\%82$ olan $m_1 = 1{,}000\,\text{kg}$ yaş Virginia tütün yaprağı yüklenmiştir. Hedef depo denge nemi $\%14$'tür. Kürleme sonunda laboratuvar analizinde indirgen şeker $\%16{,}2$ ve nikotin oranı $\%1{,}8$ olarak ölçülmüştür.

1. **Kuru madde korunumu ve son kütle hesabı:**
Başlangıçtaki kuru madde kütlesi sabittir:
$$m_{\text{kuru}} = 1{,}000 \times (1 - 0{,}82) = 180{,}0\,\text{kg}$$
$\%14$ nemdeki kuru yaprak toplam kütlesi ($\%86$ kuru madde içerir):
$$m_2 = \frac{180{,}0}{1 - 0{,}14} = \frac{180{,}0}{0{,}86} \approx 209{,}30\,\text{kg}$$
2. **Buharlaştırılacak su miktarı:**
$$m_{\text{su}} = 1{,}000 - 209{,}30 = 790{,}70\,\text{kg}$$
3. **Şeker/nikotin kalite indeksi:**
$$\frac{\text{İndirgen Şeker}}{\text{Nikotin}} = \frac{16{,}2}{1{,}8} = 9{,}00$$
Bu oran dengeli Virginia harman aralığı ($\approx 8$–$10$) içinde yer alır; aşırı azot gübrelemesi nikotini yükseltip şekeri düşürerek yaprağı sertleştirir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **%82'den %14'e Kurutmak Toplam Kütleyi %68 Azaltır:** Yüzde nemler farklı bazlara (yaş vs. kuru kütle) göre tanımlandığından gerçek kütle kaybı %68 değil %79,07'dir.
2. **Kürleme Sadece Suyun Buharlaştırıldığı Fiziksel Bir İşlemdir:** Sarartma evresi canlı biyokimyasal bir süreçtir; klorofil parçalanıp nişasta şekere döner, sıcaklık erken yükselirse enzimler ölür.
3. **Yüksek Azot Gübrelemesi Her Zaman Daha Kaliteli Yaprak Verir:** Fazla azot yeşil olgunlaşmayı geciktirir, protein ve nikotin oranını artırarak şeker/nikotin dengesini bozar.

---

## 6. Öz Değerlendirme Soruları

1. Kurutma işlemi %14 yerine %18 nemde erken durdurulursa 1.000 kg yaş yapraktan kaç kg ürün çıkar ve depolama riski nedir?
   *İpucu: $180 / 0{,}82$ hesabı yaparak fazla suyun mikrobiyal bozulma ve küflenmeye etkisini açıklayın.*
2. Şeker oranı %12,6'ya düşüp nikotin %2,1'e çıkarsa şeker/nikotin oranı kaç olur ve içim karakteri nasıl değişir?
   *İpucu: 12,6 / 2,1 oranını hesaplayarak dengeli 8–10 aralığından sapmanın yönünü belirtin.*
3. 790,7 kg suyun buharlaştırılması için gerekli gizli ısı ($L_v \approx 2{,}4\,\text{MJ/kg}$) yaklaşık kaç MJ enerji ister?
   *İpucu: $790{,}7 \times 2{,}4$ çarpımıyla kürleme odası ısıl veriminin enerji maliyetine etkisini yorumlayın.*

---

## 7. Önerilen İleri Araç Yığını

- **Hassas Tarım & CBS:** `QGIS`, `ESA SNAP`, `Google Earth Engine`, `Arduino/LoRa`
- **İstatistik & Veri:** `R (agricolae)`, `Jamovi`, `Python (pandas)`
- **Yönetim & Kayıt:** `FarmOS`, `Excel/Sheets`, `Zotero`
