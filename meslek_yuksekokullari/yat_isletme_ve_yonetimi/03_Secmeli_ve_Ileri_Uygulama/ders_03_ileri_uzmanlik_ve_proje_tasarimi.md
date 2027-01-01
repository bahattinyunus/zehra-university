[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Yat İşletme ve Yönetimi: İleri Uzmanlık ve Proje Tasarımı
### *Yat İşletme ve Yönetimi · Kademe 03 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Yat İşletme ve Yönetimi** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları altında uçtan uca proje tasarlamasını sağlar.

### Tarihsel ve Kavramsal Çerçeve

Yat İşletme ve Yönetimi, Akdeniz havzasından küresel charter ağlarına uzanan deniz turizmi ekosisteminde denizcilik güvenliği, marina lojistiği ve hizmet işletmeciliğini birleştiren uygulamalı bir alandır. Ticari yatların operasyonel çerçevesi; STCW mürettebat yeterlilikleri, SOLAS ve MARPOL çevre düzenlemeleri, bayrak devleti sörveyleri ve mevsimsel talep dalgalanmaları tarafından belirlenir. Başarılı bir işletmeci yalnızca rota çizmez; sabit bağlama ve sigorta maliyetleriyle değişken yakıt ve kumanya giderlerini sezonluk gelir projeksiyonuyla dengeler.

Kademe 03 ileri proje tasarımı, haftalık charter operasyonunun finansal başa baş noktasını (BEP) ve emniyetli seyir yakıt planlamasını tek bir işletme dosyasında bütünleştirir. Yüksek sabit maliyet yapısına sahip deniz araçlarında doluluk oranındaki birkaç haftalık kayıp tüm sezon kârlılığını silebilirken, yetersiz yakıt rezervi doğrudan can ve çevre güvenliği riskine dönüşür.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Bakım, Onarım & Arıza Uzmanı** | Kestirimci bakım, titreşim/termal izleme ve arıza giderme | Periyodik bakım planı |
| **CAD / Üretim & Montaj** | Teknik resim, prototip, kalite kontrol ve tolerans | Üretime hazır çizim paketi |
| **Otomasyon & Devreye Alma** | Sensör, PLC, sürücü ve saha montaj koordinasyonu | Devreye alma test formu |
| **DGS & Lisans Tamamlama** | İlgili mühendislik lisansına geçiş hazırlığı | Matematik/fizik/DGS planı |

<!-- uaos:gorsel -->
![Yacht charter](../../../assets/lessons/yacht_charter.webp)

> **🔎 Kavram Odağı · Yacht charter** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Yacht_charter)
>
> *Görsel: RickY09A · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Yacht-Charter-Bay-420121.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Yat İşletme ve Yönetimi** projelerinde tek boyutlu optimizasyon yerine aşağıdaki dört kısıt dengelenir:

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

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Haftalık Yat Charter Başa Baş Analizi ve Seyir Yakıt Rezervi

18 metrelik bir ticari motor yatın yaz sezonu sabit maliyetleri (marina yıllık bağlama, tekne sigortası, mürettebat maaşı ve bakım) $F = 120{,}000\,\text{EUR}$'dur. Haftalık değişken charter gideri (liman harcı, temizlik, sigorta primi farkı) $v = 3{,}000\,\text{EUR}$, haftalık ortalama kira geliri ise $p = 11{,}000\,\text{EUR}$'dur.

1. **Başa baş hafta sayısı (BEP):**
$$BEP = \frac{F}{p - v} = \frac{120{,}000}{11{,}000 - 3{,}000} = \frac{120{,}000}{8{,}000} = 15\text{ hafta}$$
2. **Sezonluk kâr projeksiyonu:** $22$ haftalık bir sezonda tam doluluk sağlanırsa beklenen işletme kârı:
$$\text{Kâr} = (22 - 15) \times 8{,}000 = 56{,}000\,\text{EUR}$$
3. **Seyir yakıt ve güvenlik rezervi:** Haftalık rota $180\,\text{deniz mili}$, ekonomik seyir hızı $12\,\text{knot}$ ve çift makine toplam tüketimi $40\,\text{L/saat}$ ise seyir süresi $180 / 12 = 15\,\text{saat}$, net yakıt $15 \times 40 = 600\,\text{L}$'dir. Olumsuz hava ve akıntı için $\%20$ emniyet rezervi eklendiğinde tankta en az $600 \times 1{,}20 = 720\,\text{L}$ yakıt bulunmalıdır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Nominal Seyir Tüketimi Fırtınada da Geçerlidir:** Karşı rüzgâr, yüksek dalga ve kirli karina direnci motor yükünü artırarak saatlik yakıt tüketimini kolayca %25–40 yukarı çeker.
2. **Kiralama Fiyatını Artırmak Her Zaman Kârı Yükseltir:** Yüksek günlük ücret doluluğu 15 haftanın altına düşürürse sabit maliyetler karşılanamadığı için sezon zarar yazar.
3. **Yıllık Bakım Değişken Maliyet Gibi Ertelenebilir:** Sörvey ve koruyucu bakım gecikmeleri yüksek sezonda beklenmedik arıza ve iptal tazminatlarına yol açarak daha büyük sabit kayıp yaratır.

---

## 6. Öz Değerlendirme Soruları

1. Rekabet nedeniyle haftalık charter fiyatı 11.000 EUR yerine 9.000 EUR'ya düşerse yeni başa baş hafta sayısı kaç olur?
   *İpucu: Katkı payını $9000 - 3000 = 6000$ EUR olarak yeniden hesaplayıp 120.000 EUR sabit maliyete bölün.*
2. Yakıt tüketimini 40 L/saat'ten 28 L/saat'e düşürmek için hız 12 knot'tan 10 knot'a çekilirse 180 millik rota toplamda kaç litre yakıt tüketir?
   *İpucu: Yeni seyir süresinin $180/10 = 18$ saat olduğunu unutmayın ve saatlik tüketimle çarpıp rezervi ekleyin.*
3. Sezonun 14. haftasında meydana gelen bir jeneratör arızası yüzünden 2 haftalık charter iptal edilirse işletmenin mali durumu ne olur?
   *İpucu: Başa baş noktası olan 15 haftanın altına düşülüp düşülmediğini katkı payı üzerinden değerlendirin.*

---

## 7. Önerilen İleri Araç Yığını

- **Çizim & Şema:** `FreeCAD`, `LibreCAD`, `QElectroTech`, `KiCad`
- **Simülasyon:** `LTspice`, `FluidSIM Demo`, `OpenPLC`
- **Takip & Veri:** `Excel/Sheets`, `Trello/Notion`, `Markdown`
