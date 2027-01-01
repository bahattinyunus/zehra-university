[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Sivil Hava Ulaştırma İşletmeciliği: İleri Uzmanlık ve Proje Tasarımı
### *Sivil Hava Ulaştırma İşletmeciliği · Kademe 03 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Sivil Hava Ulaştırma İşletmeciliği** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları altında uçtan uca proje tasarlamasını sağlar.

### Tarihsel ve Kavramsal Çerçeve

Sivil Hava Ulaştırma İşletmeciliği, 1944 Şikago Sözleşmesi ile kurulan küresel ICAO standartları ve IATA ticari çerçevesi içinde güvenlik, dakiklik ve ince kâr marjlarıyla çalışan yüksek sermaye yoğunluklu bir hizmet disiplinidir. Havayolu işletmeleri sabit uçak kiralama, mürettebat ve slot yükümlülüklerini; yer hizmetleri dönüş süresi (turnaround), yakıt dalgalanması ve dinamik fiyatlamayla optimize etmek zorundadır.

Kademe 03 ileri proje tasarımı, tekil uçuş operasyonunu RASK (arz edilen koltuk-km başına gelir), CASK (arz edilen koltuk-km başına maliyet) ve başa baş yük faktörü ($LF_{BE}$) metrikleriyle analiz eder. Boş koltuk stoklanamayan bir hizmet olduğu için, bir uçuşun ticari başarısı doluluk oranıyla ortalama bilet gelirinin doğru denge noktasında buluşmasına bağlıdır.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Bakım, Onarım & Arıza Uzmanı** | Kestirimci bakım, titreşim/termal izleme ve arıza giderme | Periyodik bakım planı |
| **CAD / Üretim & Montaj** | Teknik resim, prototip, kalite kontrol ve tolerans | Üretime hazır çizim paketi |
| **Otomasyon & Devreye Alma** | Sensör, PLC, sürücü ve saha montaj koordinasyonu | Devreye alma test formu |
| **DGS & Lisans Tamamlama** | İlgili mühendislik lisansına geçiş hazırlığı | Matematik/fizik/DGS planı |

<!-- uaos:gorsel -->
![Ground support equipment](../../../assets/lessons/ground_support_equipment.webp)

> **🔎 Kavram Odağı · Ground support equipment** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Ground_support_equipment)
>
> *Görsel: darwinfish105 · CC BY 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Time-lapse_and_tilt-shift_views_of_Osaka_International_Airport,_Osaka,_Japan.webm)*
<!-- /uaos:gorsel -->

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Sivil Hava Ulaştırma İşletmeciliği** projelerinde tek boyutlu optimizasyon yerine aşağıdaki dört kısıt dengelenir:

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

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Dar Gövde Uçuşta RASK–CASK ve Başa Baş Yük Faktörü Analizi

180 koltuk kapasiteli bir A320 uçağı $d = 1{,}000\,\text{km}$ mesafeli bir hatta $\%82$ doluluk ($180 \times 0{,}82 = 147{,}6 \approx 148$ yolcu) ile uçmaktadır. Yolcu başına ortalama bilet ve yan gelir $Y = 95\,\text{EUR}$, hattın birim maliyeti ise $CASK = 6{,}40\,\text{cent/ASK}$ ($0{,}064\,\text{EUR/ASK}$)'tir.

1. **Arz edilen koltuk-kilometre ve toplam gelir:**
$$ASK = 180 \times 1{,}000 = 180{,}000\,\text{koltuk-km}$$
$$\text{Gelir} = 148 \times 95 = 14{,}060\,\text{EUR}, \qquad RASK = \frac{14{,}060}{180{,}000} \approx 0{,}0781\,\text{EUR/ASK} = 7{,}81\,\text{cent/ASK}$$
2. **Toplam maliyet ve uçuş kârı:**
$$\text{Maliyet} = 180{,}000 \times 0{,}064 = 11{,}520\,\text{EUR}, \qquad \text{Kâr} = 14{,}060 - 11{,}520 = 2{,}540\,\text{EUR}$$
3. **Başa baş yolcu ve yük faktörü:**
$$Q_{BE} = \frac{11{,}520}{95} \approx 121{,}26 \Rightarrow 122\,\text{yolcu}, \qquad LF_{BE} = \frac{122}{180} \approx \%67{,}78$$
RASK ile CASK arasındaki $+1{,}41\,\text{cent/ASK}$ fark, uçuşun kârlı marjını oluşturur.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Yüksek Doluluk Oranı Her Zaman Kâr Garantiler:** Bilet fiyatı $CASK$'in altında tutularak sağlanan %95 doluluk bile uçuş başına net zarar üretir.
2. **Kısa Mesafeli Uçuşların CASK Değeri Daha Düşüktür:** Kalkış, iniş, yer hizmetleri ve havalimanı vergileri mesafeden bağımsız sabitlendiğinden kısa hatlarda birim km maliyeti daha yüksektir.
3. **Dönüş Süresi Yalnızca Yer Personelinin Sorumluluğudur:** Yakıt ikmali, temizlik, ikram ve kabin boarding süreçleri kritik yolda eşzamanlı yürütülmezse slot kaçırma tüm ağı geciktirir.

---

## 6. Öz Değerlendirme Soruları

1. Ortalama yolcu geliri 95 EUR'dan 80 EUR'ya düşerse aynı CASK altında yeni başa baş yolcu sayısı ve yük faktörü kaç olur?
   *İpucu: 11.520 EUR maliyeti 80 EUR'ya bölüp yukarı yuvarlayarak 180 koltuğa oranlayın.*
2. Turnaround süresini 50 dakikadan 30 dakikaya indiren bir düşük maliyetli havayolu günlük uçuş sayısını ve sabit kira CASK'ini nasıl etkiler?
   *İpucu: Uçağın günlük havada kalma süresi (utilization) arttıkça sabit maliyetin daha fazla ASK'ye bölündüğünü açıklayın.*
3. Yan gelirlerin (bagaj, koltuk seçimi) bilet dışı payı artarken RASK-CASK makası nasıl korunur?
   *İpucu: Fiyat duyarlılığı yüksek pazarda temel bilet fiyatını rekabetçi tutup ortalama yolcu getirisini koruma stratejisini tartışın.*

---

## 7. Önerilen İleri Araç Yığını

- **Çizim & Şema:** `FreeCAD`, `LibreCAD`, `QElectroTech`, `KiCad`
- **Simülasyon:** `LTspice`, `FluidSIM Demo`, `OpenPLC`
- **Takip & Veri:** `Excel/Sheets`, `Trello/Notion`, `Markdown`
