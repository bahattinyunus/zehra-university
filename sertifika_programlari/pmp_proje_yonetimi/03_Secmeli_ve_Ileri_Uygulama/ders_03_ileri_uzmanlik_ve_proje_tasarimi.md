[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 PMP Proje Yönetimi: İleri Uzmanlık ve Proje Tasarımı
### *PMP Proje Yönetimi · Kademe 03 Ders ve Uygulama Modülü*

> *“Ustalık, sınav günü değil; laboratuvarda defalarca kırıp onardığınız sistemlerin toplamıdır.” — **W. Edwards Deming***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **PMP Proje Yönetimi** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları altında uçtan uca proje tasarlamasını sağlar.

### Tarihsel ve Kavramsal Çerçeve

PMP (Project Management Professional) sertifikasyonu düzeyinde ileri proje tasarımı, yalnızca Gantt şeması çizip görev takip etmenin çok ötesinde; kapsam, zaman, maliyet, kalite ve risk kısıtlarını tek bir performans tabanında (performance measurement baseline) bütünleştirir. PMBOK çerçevesinde Kazanılmış Değer Yönetimi (Earned Value Management - EVM), bir projenin "ne kadar para harcadığını" değil, "harcanan parayla gerçekten ne kadar iş ürettiğini" objektif olarak gösteren en güçlü erken uyarı aracıdır.

Üst yönetime raporlama yaparken yalnızca gerçekleşen harcama ile planlanan bütçeyi kıyaslamak yanıltıcıdır; çünkü bütçe altında görünen bir proje gerçekte takvimin çok gerisinde olabilir. EVM indeksleri ($CPI$, $SPI$), tamamlanma tahminini ($EAC$) ve bütçe içinde bitirebilmek için kalan işlerde ulaşılması gereken verimlilik katsayısını ($TCPI$) ortaya koyarak karar alıcıları düzeltici aksiyona zamanında yönlendirir.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Hızlı Sınav Pisti (6–8 Hafta)** | Önceden deneyimli adaylar için yoğun blueprint ve deneme | Geçmiş skor ve özet kartları |
| **Kapsamlı Ustalık Pisti (12–16 Hafta)** | Sıfırdan derin uygulama ve portfolyo odaklı ilerleyiş | Laboratuvar reposu ve sertifika |
| **İleri / Profesyonel Seviye** | Associate/Foundation sonrası mimari/uzman seviye geçiş | Gerçek dünya vaka dokümanı |
| **Sürekli Eğitim & Yenileme** | PDU/CPE kredileri ve güncel sürüm takibi | Yıllık güncelleme notları |

<!-- uaos:gorsel -->
![Kritik yol metodu](../../../assets/lessons/critical_path_method.webp)

> **🔎 Kavram Odağı · Kritik yol metodu** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Critical_path_method)
>
> *Görsel: Pertchartcolored.gif: Original uploader was Jeremykemp at… · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Pert_chart_colored.svg)*
<!-- /uaos:gorsel -->

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **PMP Proje Yönetimi** projelerinde tek boyutlu optimizasyon yerine aşağıdaki dört kısıt dengelenir:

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

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Kurumsal Yazılım Projesinde Kazanılmış Değer Yönetimi (EVM) ve EAC Tahmini

Toplam onaylı bütçesi $\text{BAC} = 1\,200\,000\text{ TL}$ olan 12 aylık bir ERP geçiş projesinin 6. ay sonundaki durum verileri şöyledir: planlanan değer $\text{PV} = 600\,000\text{ TL}$, tamamlanan işlerin bütçelenmiş karşılığı (kazanılmış değer) $\text{EV} = 540\,000\text{ TL}$ ve gerçekleşen harcama $\text{AC} = 620\,000\text{ TL}$.

1. **Sapmalar ve performans indeksleri:**
$$\text{CV} = \text{EV} - \text{AC} = 540\,000 - 620\,000 = -80\,000\text{ TL}\quad (\text{bütçe aşımı})$$
$$\text{SV} = \text{EV} - \text{PV} = 540\,000 - 600\,000 = -60\,000\text{ TL}\quad (\text{gecikme})$$
$$\text{CPI} = \frac{540\,000}{620\,000} \approx 0.871, \qquad \text{SPI} = \frac{540\,000}{600\,000} = 0.900$$

2. **Mevcut verimlilik sürerse tamamlanma tahmini (EAC, VAC ve TCPI):**
$$\text{EAC} = \frac{\text{BAC}}{\text{CPI}} = \frac{1\,200\,000}{0.87097} \approx 1\,377\,778\text{ TL} \implies \text{VAC} = -177\,778\text{ TL}$$
$$\text{TCPI} = \frac{\text{BAC} - \text{EV}}{\text{BAC} - \text{AC}} = \frac{660\,000}{580\,000} \approx 1.138$$

**Eleştirel Yorum:** Proje her $1\text{ TL}$ harcamaya karşılık yalnızca $0.87\text{ TL}$ değer üretmektedir. Onaylı bütçe ($1.2\text{ M TL}$) içinde kalabilmek için ekibin kalan sürede maliyet verimliliğini $0.87$'den $1.14$'e sıçratması gerekir; bu gerçekçi değilse kapsam önceliklendirmesi veya yönetim rezervi talebi gündeme alınmalıdır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Planlanandan Az Para Harcanmasını (AC < PV) Bütçe Tasarrufu Sanmak:** Eğer işler yavaş ilerlediği için fatura kesilmediyse (EV çok düşükse) proje tasarruf etmiyor, takvim ve maliyet krizine giriyor demektir.
2. **EAC Hesabını Her Zaman 'AC + (BAC - EV)' Formülüyle İyimser Yapmak:** Bu formül geçmiş sapmanın tek seferlik olduğunu varsayar; sistematik verimlilik sorunu varsa $BAC / CPI$ daha gerçekçi bir erken uyarı verir.
3. **SPI = 1.0 Olduğunda Kritik Yolun Zamanında Olduğunu Varsaymak:** SPI parasal ortalamayı gösterir; kritik olmayan görevlerdeki erken ilerleme, kritik yoldaki ciddi gecikmeyi maskeleyebilir.

---

## 6. Öz Değerlendirme Soruları

1. Maliyet sapmasının tamamen tek seferlik bir donanım arızasından kaynaklandığı biliniyorsa yeni EAC kaç TL tahmin edilir?
   *İpucu: Kalan bütçeli işin planlanan maliyetle biteceğini varsayarak $EAC = AC + (BAC - EV)$ formülünü kullanın.*
2. CPI < 0.90 ve SPI < 0.90 olan bu projede sponsor onaylı hangi iki düzeltici aksiyon değerlendirilebilir?
   *İpucu: Kapsam sadeleştirme (de-scoping), paralel yürütme (fast-tracking) veya kritik yol kaynak kaydırma (crashing) seçeneklerini tartışın.*
3. TCPI > 1.10 çıktığında PMP yaklaşımına göre proje yöneticisi ekip üzerinde nasıl bir riskle karşı karşıyadır?
   *İpucu: Aşırı verimlilik baskısının kalite kaybı, teknik borç ve ekip tükenmişliği doğurma riskini açıklayın.*

---

## 7. Önerilen İleri Araç Yığını

- **Pratik & Lab:** `Docker`, `Terraform`, `Packet Tracer/GNS3`, `VirtualBox/WSL`
- **Hafıza & Not:** `Anki`, `Obsidian`, `Markdown`
- **Takip & Zaman:** `Pomodoro`, `Excel/Sheets (skor analizi)`
