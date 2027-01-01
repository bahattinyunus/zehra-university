[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Uçak Teknolojisi: İleri Uzmanlık ve Proje Tasarımı
### *Uçak Teknolojisi · Kademe 03 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Uçak Teknolojisi** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları altında uçtan uca proje tasarlamasını sağlar.

### Tarihsel ve Kavramsal Çerçeve

Uçak teknolojisinde ileri uzmanlık ve proje tasarımı, EASA Part-66/Part-145 bakım standartlarını aerodinamik, yapısal onarım ve uçuşa elverişlilik disipliniyle birleştirir. Bir hava aracında yapılan her aviyonik ekleme, kompozit yama veya kargo konfigürasyonu değişikliği yalnızca mekanik sağlamlık açısından değil; ağırlık ve denge (Weight & Balance) zarfı, elektriksel yük dengesi ve bakım el kitabı (AMM/SRM) izlenebilirliği bakımından da doğrulanmak zorundadır.

Ağırlık merkezi (CG) izin verilen zarfın önüne kaydığında kumanda otoritesi azalır ve yakıt tüketimi artar; arkaya kaydığında ise boylamsal kararlılık zayıflayıp stall'dan çıkış zorlaşır. İleri proje tasarımı sürecinde teknisyen, yalnızca kalkış anını değil yakıt tüketildikçe değişen tüm uçuş zarfını hesaplayıp belgelendirir.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Bakım, Onarım & Arıza Uzmanı** | Kestirimci bakım, titreşim/termal izleme ve arıza giderme | Periyodik bakım planı |
| **CAD / Üretim & Montaj** | Teknik resim, prototip, kalite kontrol ve tolerans | Üretime hazır çizim paketi |
| **Otomasyon & Devreye Alma** | Sensör, PLC, sürücü ve saha montaj koordinasyonu | Devreye alma test formu |
| **DGS & Lisans Tamamlama** | İlgili mühendislik lisansına geçiş hazırlığı | Matematik/fizik/DGS planı |

<!-- uaos:gorsel -->
![İniş takımı](../../../assets/lessons/landing_gear.webp)

> **🔎 Kavram Odağı · İniş takımı** — İniş takımı, havacılıkta uçağın yere inişini kolaylaştıran yapıya (genelde bu tekerlek olur) denir. İniş takımları uçak kalktıktan inene kadar geçen süre içinde kapalı tutulur. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/%C4%B0ni%C5%9F_tak%C4%B1m%C4%B1)
>
> *Görsel: Olivier Cleynen · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Main_landing_gear_of_747-8F.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Uçak Teknolojisi** projelerinde tek boyutlu optimizasyon yerine aşağıdaki dört kısıt dengelenir:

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

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Hafif Uçakta Yükleme ve Yakıt Tüketimi Sonrası Ağırlık Merkezi (CG) Kontrolü

Bir eğitim/genel havacılık uçağında izin verilen CG zarfı referans datumdan itibaren $[2{,}05\text{ m},\; 2{,}20\text{ m}]$ arasındadır. Kalkış yükleme tablosu: boş uçak $m_0 = 800\text{ kg}$ (kol $x_0 = 2{,}10\text{ m}$, moment $1680\text{ kg}\cdot\text{m}$), pilot ve yolcu $m_1 = 170\text{ kg}$ ($x_1 = 2{,}00\text{ m}$, moment $340$), yakıt $m_2 = 130\text{ kg}$ ($x_2 = 2{,}30\text{ m}$, moment $299$) ve bagaj $m_3 = 50\text{ kg}$ ($x_3 = 3{,}20\text{ m}$, moment $160$). Toplam kütle ve kalkış CG'si:

$$M_{\text{kalkış}} = 1150\text{ kg}, \quad \sum M_i x_i = 2479\text{ kg}\cdot\text{m} \implies \text{CG}_{\text{kalkış}} = \frac{2479}{1150} \approx 2{,}156\text{ m}$$

Uçuş sonunda $130\text{ kg}$ yakıtın tamamının tüketildiği sıfır yakıt durumunda:

$$M_{\text{kuru}} = 1020\text{ kg}, \quad \text{Moment}_{\text{kuru}} = 2479 - 299 = 2180\text{ kg}\cdot\text{m} \implies \text{CG}_{\text{kuru}} = \frac{2180}{1020} \approx 2{,}137\text{ m}$$

Hem kalkış hem iniş CG değerleri $[2{,}05,\; 2{,}20]\text{ m}$ zarfı içindedir; ancak bagaj bölümüne fazladan $40\text{ kg}$ eklenirse arka limitin aşılıp aşılmadığı mutlaka yeniden kontrol edilmelidir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Toplam kalkış kütlesi (MTOW) aşılmadıkça yükün nereye konulduğunun önemsiz olduğunu sanmak:** Kütle limitinin altında bile arka bagajdaki aşırı yük CG'yi arka sınırın dışına taşıyarak uçağı boylamsal olarak kararsız hale getirebilir.
2. **Kompozit yapı onarımında görsel düzgünlüğü iç bütünlük kanıtı kabul etmek:** Yüzeyde görünmeyen delaminasyon ve çekirdek ezilmesi uçuş yüklerinde büyüyebilir; ultrasonik/tap testi gibi tahribatsız muayeneler (NDT) şarttır.
3. **Aviyonik veya küçük yapısal tadilatı ağırlık-denge kaydını güncellemeden kapatmak:** Kümülatif küçük modifikasyonlar zamanla temel boş kütleyi (BEW) ve kolu kaydırarak sonraki seferlerde zarf ihlaline yol açar.

---

## 6. Öz Değerlendirme Soruları

1. Yukarıdaki kalkış yüklemesine arka bagaj bölmesine ($x = 3{,}20\text{ m}$) $40\text{ kg}$ daha eklenirse yeni kalkış CG değeri arka limiti ($2{,}20\text{ m}$) aşar mı?
   *İpucu: Yeni moment $2479 + 128 = 2607\text{ kg}\cdot\text{m}$ ve yeni kütle $1190\text{ kg}$ olur; $\text{CG} = 2607 / 1190 \approx 2{,}191\text{ m}$ sınırın çok yakınına dayanır.*
2. Uçuşa elverişlilik bakım kayıtlarında 'onaylı veri' (approved data) kullanma zorunluluğu neyi kapsar?
   *İpucu: Tüm onarım ve değişikliklerin yalnızca AMM, SRM, SB veya otorite onaylı mühendislik talimatlarına dayanmasını zorunlu kılar.*
3. Arka CG sınırının hemen içinde uçan bir uçak ön CG sınırına göre neden daha düşük yakıt tüketir fakat daha az kararlıdır?
   *İpucu: Yatay stabilizatörün denge için aşağı yönlü kuvvet (downforce) üretme ihtiyacı azaldığından indüklenmiş sürükleme düşer; ancak boylamsal kararlılık marjı daralır.*

---

## 7. Önerilen İleri Araç Yığını

- **Çizim & Şema:** `FreeCAD`, `LibreCAD`, `QElectroTech`, `KiCad`
- **Simülasyon:** `LTspice`, `FluidSIM Demo`, `OpenPLC`
- **Takip & Veri:** `Excel/Sheets`, `Trello/Notion`, `Markdown`
