[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Uluslararası Kruvaziyer Yönetimi: İleri Uzmanlık ve Proje Tasarımı
### *Uluslararası Kruvaziyer Yönetimi · Kademe 03 Ders ve Uygulama Modülü*

> *“Mükemmellik tek seferlik bir eylem değil; ölçülü antrenman, misafirperverlik ve sürekli disiplinin alışkanlığıdır.” — **Aristoteles***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Uluslararası Kruvaziyer Yönetimi** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları (liman slotları, yakıt ve `IMO` emisyon tavanları, `USPH/CDC` gemi hijyeni, çok uluslu mürettebat, yüksek sabit maliyetler ve mevsimsel talep dalgalanmaları) altında uçtan uca proje tasarlamasını sağlar. Bir kruvaziyer gemisi; aynı anda lüks bir otel, çok restoranlı bir gastronomi merkezi, bir eğlence kompleksi ve açık denizde işleyen bağımsız bir şehir altyapısıdır.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

Kademe 03 öğrencisi aşağıdaki dört uzmanlaşma hattından birini seçerek 14 haftalık uygulamalı proje geliştirir:

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Güzergâh Planlama & Liman Operasyonu** | Yakıt tüketimi, liman dönüş (*turnaround*), slot tahsisi ve `shorex` senkronu | Çok limanlı sezonluk itinerary ve yakıt-zaman optimizasyon raporu |
| **Gelir Yönetimi & Gemi İçi Harcama (`OBR`)** | Kabin dinamik fiyatlandırması, `RevPAC`, yeme-içme, spa ve kumarhane/perakende dengesi | Gelir, `Food Cost` ve kabin karması optimizasyon modeli |
| **Hijyen, Deniz Emniyeti & `SOLAS`/`MLC`** | `USPH/VSP` salgın önleme (norovirüs), `HACCP`, tahliye ve mürettebat refahı | Kapsamlı sanitasyon, kriz ve acil tahliye SOP dosyası |
| **Sürdürülebilirlik & Karbonsuzlaşma** | `LNG`/biyoyakıt, kıyı elektriği (*shore power*), gri/siyah su arıtımı ve aşırı turizm | Çevresel uyum (`MARPOL`/`CII`) ve destinasyon etki raporu |

### 1.1 Kruvaziyer Gelir Yönetimi Denklemleri
Klasik otelcilikteki `RevPAR` kavramı kruvaziyerde çift doluluk ve gemi içi yan gelirlerle (**On-Board Revenue — OBR**) genişler:

$$\mathrm{Net\ Yield} = \frac{\text{Bilet Geliri} + \text{Gemi İçi Net Gelir} - \text{Komisyon ve Liman Vergileri}}{\text{Mevcut Yolcu Seyir Günü (ALBD)}}$$

$$\mathrm{RevPAC} = \frac{\text{Toplam Gelir (Bilet + OBR)}}{\text{Yolcu Sayısı}}, \qquad \mathrm{Food\ Cost\ \%} = \frac{\text{Reçete Maliyeti}}{\text{Satış Fiyatı}} \times 100$$

Modern kruvaziyer hatlarında **çift doluluk (%100 = her kabinde 2 kişi)** üzerine çıkan aile/üçüncü yolcu talebi sayesinde gemi dolulukları sıklıkla **%105–%115** bandına ulaşır.

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Uluslararası Kruvaziyer Yönetimi** projelerinde aşağıdaki dört kısıt dengelenerek savunulur:

| Boyut | Temel Soru | Doğrulama Yöntemi |
| :--- | :--- | :--- |
| **Performans / Gelir & Deneyim** | `Net Yield`, `NPS` ve `ALBD` hedefleri ölçülebilir biçimde sağlanıyor mu? | Dinamik fiyat senaryosu, yolcu memnuniyet kıyaslaması |
| **Güvenilirlik / Emniyet & Hijyen** | Fırtına, liman iptali, norovirüs veya teknik arıza senaryoları yönetiliyor mu? | `SOLAS`/FMEA stres testi, alternatif liman planı |
| **Maliyet / Yakıt & Kaynak** | Yakıt (hızın küpüyle artar!), liman harcı, `F&B` ve mürettebat bütçesi korunuyor mu? | Sefer kâr-zarar (`P&L`) ve başabaş doluluk analizi |
| **Etik / Çevre & Mevzuat** | `IMO MARPOL`, `CII` karbon yoğunluğu, `MLC 2006` ve yerel liman taşıma kapasitesi uyumlu mu? | Yaşam döngüsü emisyon hesabı ve mevzuat kontrol listesi |

```mermaid
flowchart TD
    A["Sezon & Pazar Analizi\n(Hedef Segment, Mevsimsellik)"] --> B["Güzergâh & Hız Tasarımı\n(Liman Slotları, Yakıt Küp Yasası)"]
    B --> C["Gelir & Operasyon Modeli\n(Net Yield, OBR, F&B, Shorex)"]
    C --> D["Risk, Hijyen & Çevre Doğrulaması\n(SOLAS, USPH/VSP, MARPOL/CII)"]
    D --> E["Stres Testi / Simülasyon\n(Yakıt Şoku, Liman İptali)"]
    E --> F["Yönetim Kurulu Savunması\nve Final Proje Dosyası"]
```

---

## 3. Uygulamalı Proje Geliştirme Aşamaları (14 Hafta)

1. **Kapsam ve Kısıt Belgesi (Hafta 1–2):** Gemi sınıfı/kapasitesi (ör. 1.200 kabin / 2.400 baz yolcu), hedef bölge (Doğu Akdeniz, Ege, Adriyatik vb.), mevzuat ve kapsam dışı maddeler tanımlanır.
2. **Alternatif Tasarım İncelemesi (Hafta 3–5):** En az iki alternatif güzergâh/fiyatlandırma kurgusu (ör. yüksek hızlı 6 liman vs. yavaş seyirli 4 liman + derin kıyı deneyimi) yakıt, emisyon ve `Net Yield` matrisiyle karşılaştırılır.
3. **Model, SOP ve Doğrulama (Hafta 6–11):** Sefer `P&L` tablosu, 10–12 saatlik liman *turnaround* (indirme, ikmal, bagaj, biniş, güvenlik tatbikatı) akış şeması ve `USPH`/acil durum protokolü stres testiyle revize edilir.
4. **Final Teslim ve Savunma (Hafta 12–14):** Rapor, yeniden üretilebilir Excel/CBS dosyaları ve 2 sayfalık yönetici özeti jüriye sunulur.

---

## 4. Adım Adım Atölye Vakası: Hız–Yakıt Küp Yasası ve Sefer `Net Yield` Analizi

**Senaryo:** Doğu Akdeniz'de **7 gecelik** bir sefer yapan $1000$ kabinli ($2000$ baz yatak; $ALBD = 2000 \times 7 = \mathbf{14.000}$ yolcu-gün) bir gemide doluluk %105 (**$2100$ yolcu**) olarak gerçekleşmektedir. Ortalama bilet geliri yolcu başı $800\,\$$, gemi içi net harcama (`OBR`) $250\,\$$, seyahat acentesi komisyonu ve liman vergileri toplamı yolcu başı $150\,\$$'dır. Gemi, **Senaryo A**'da $20\,\mathrm{knot}$ hızda günlük $120\,\text{ton}$ yakıt ($600\,\$/\text{ton}$) tüketmektedir. **Senaryo B**'de güzergâh iyileştirilerek hız **$16\,\mathrm{knot}$**'a düşürülecektir.

**Adım 1 — Seferin `Net Yield` Değeri:**
- Net bilet + OBR geliri: $2100 \times (800 + 250 - 150) = 2100 \times 900 = \mathbf{1.890.000\,\$}$
$$\mathrm{Net\ Yield} = \frac{1.890.000}{14.000} = \mathbf{135{,}0\,\$/ALBD}$$

**Adım 2 — Admirallik / Küp Yasasıyla Yakıt Tasarrufu (6 seyir günü varsayılırsa):**
Gemilerde hidrodinamik direnç nedeniyle günlük yakıt tüketimi hızın yaklaşık küpüyle ($P \propto v^3$) orantılıdır:
$$\text{Günlük Yakıt}_{16\,\mathrm{kn}} \approx 120 \times \left(\frac{16}{20}\right)^3 = 120 \times (0{,}8)^3 = 120 \times 0{,}512 = \mathbf{61{,}44\,\text{ton/gün}}$$

*(Not: Seyir süresi 6 gün yerine aynı mesafe daha yavaş gidileceğinde toplam tüketim hızın karesiyle $v^2$ orantılı azalır; ancak limanda bekleme azaltılıp aynı 7 günlük döngü korunduğunda sabit seyir günü üzerinden günlük tüketim dramatik biçimde düşer!)*

**Adım 3 — 6 Seyir Günlük Yakıt Maliyeti ve $\mathrm{CO}_2$ Etkisi:**
- Senaryo A: $6 \times 120 \times 600 = 432.000\,\$$
- Senaryo B: $6 \times 61{,}44 \times 600 \approx 221.184\,\$$
- **Sefer Başına Tasarruf:** yaklaşık **$210.816\,\$$** (ve deniz yakıtında ton başına ~3,1 ton $\mathrm{CO}_2$ hesabıyla **$1000$ tonun üzerinde $\mathrm{CO}_2$ azaltımı**)!

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Kruvaziyerde doluluk %100'ü geçemez.”**  
   *Eleştirel Analiz:* Standart kapasite çift doluluk (kabin başına 2 yatak) üzerinden tanımlanır. Üçüncü ve dördüncü katlanır yatakların kullanılmasıyla %105–%115 doluluk olağandır.
2. **“Bilet fiyatı en ucuz olan sefer her zaman zarar eder.”**  
   *Eleştirel Analiz:* Yüksek sabit maliyetli gemide marjinal bir ek yolcunun maliyeti düşüktür; düşük biletli yolcu gemi içi içecek, spa, `shorex` ve perakende harcamalarıyla (**OBR**) güçlü pozitif katkı payı üretebilir.
3. **“Gemi hızını %20 düşürmek yakıtı sadece %20 azaltır.”**  
   *Eleştirel Analiz:* Hidrodinamik küp yasası gereği anlık/günlük tüketim hızın küpüyle (**%48,8**), sabit mesafe toplam tüketimi ise hızın karesiyle (**%36**) düşer; rota optimizasyonu en yüksek getirili sürdürülebilirlik kaldıracıdır.

---

## 6. Öz Değerlendirme Soruları

1. **Kruvaziyer yönetiminde `Net Yield` ile klasik otelcilikteki `RevPAR` arasındaki iki temel farkı açıklayın.**  
   *İpucu: `ALBD` paydası, çift doluluk üstü kullanım ve komisyon/liman vergileri düşüldükten sonraki `OBR` katkısını belirtin.*
2. **Bir gemi seferinde liman *turnaround* (sabah 07:00 varış, akşam 17:00 kalkış) sürecinde darboğaz oluşturabilecek üç operasyonu sıralayın.**  
   *İpucu: Gümrük/pasaport kontrolü, eşzamanlı yakıt/gıda ikmali ve 2.500+ bagajın ayrıştırılmasını ele alın.*
3. **`USPH/VSP` standartlarına göre gemide norovirüs şüphesi çıktığında ilk 4 saatte alınacak üç önleyici adımı yazın.**  
   *İpucu: Hasta izolasyonu, açık büfeden servisli sisteme geçiş ve yüksek dokunulan yüzeylerin klor bazlı dezenfeksiyonunu ekleyin.*
4. **Kıyı elektriği (*shore power / cold ironing*) sisteminin liman şehirlerindeki çevresel avantajını ve uygulama ön koşulunu tartışın.**  
   *İpucu: Liman içi yardımcı dizel jeneratör emisyonlarının/gürültüsünün sıfırlanması ile yüksek altyapı yatırım maliyetini karşılaştırın.*
5. **Yukarıdaki vakada geminin 7 günlük seferinde aynı $1920$ deniz mili mesafe kat edildiği varsayılırsa $20\,\mathrm{knot}$ yerine $16\,\mathrm{knot}$ hızda toplam mesafe yakıt tüketimi yüzde kaç azalır?**  
   *İpucu: Süre $1{,}25$ katına çıkarken günlük tüketim $0{,}512$ katına iner: $1{,}25 \times 0{,}512 = 0{,}64$ (%36 azalma).*

---

## 7. Önerilen İleri Araç Yığını

- **Rota & Haritalama:** `QGIS`, deniz mesafesi tabloları, `AIS` trafik verisi
- **Gelir & Modelleme:** `Excel/Sheets` (`Net Yield`, `P&L`, duyarlılık), `PMS/F&B` simülatörleri
- **Standart & Kaynak:** `IMO MARPOL/CII`, `CDC VSP Manual`, `CLIA` raporları, `Zotero`

---

## Kaynakça

- Gibson, P., & Parkman, R. (2019). *Cruise Operations Management: Hospitality Perspectives* (3rd ed.). Routledge.
- Papathanassis, A. (Ed.). (2019). *Cruise Business Development*. Springer.
- Dowling, R., & Weeden, C. (Eds.). (2017). *Cruise Ship Tourism* (2nd ed.). CABI.
- CDC / USPH. (2018). *Vessel Sanitation Program (VSP) Operations Manual*. U.S. Department of Health and Human Services.
- International Maritime Organization (IMO). (2023). *MARPOL Annex VI & Carbon Intensity Indicator (CII) Guidelines*.
- Kotler, P., Bowen, J., Makens, J., & Baloglu, S. (2021). *Marketing for Hospitality and Tourism* (8th ed.). Pearson.
