[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Gemi İnşaatı: İleri Uzmanlık ve Proje Tasarımı
### *Gemi İnşaatı · Kademe 03 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Gemi İnşaatı** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları altında uçtan uca proje tasarlamasını sağlar. Bir gemi veya deniz aracı projesi; hidrostatiğin, yapısal mukavemetin, kaynak metalürjisinin, sevk sistemlerinin, korozyon korumasının ve klas kuruluşu kurallarının (Türk Loydu, DNV, BV, Lloyd's Register) aynı anda sağlandığı bütünleşik bir mühendislik problemidir. Kademe 03 seviyesinde öğrenci, yalnızca bir çizim üretmekle kalmaz; imalat sıralaması, ağırlık merkezi kontrolü, malzeme ekonomisi ve denizde güvenlik standartlarıyla doğrulanmış bir tasarım paketi oluşturur.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Bakım, Onarım & Tersane Planlama** | Havuzlama, sac yenileme, katodik koruma ve tahribatsız muayene (NDT) | Periyodik havuz bakım planı ve UT kalınlık raporu şablonu |
| **CAD / Gövde Üretim & Montaj** | Endaze çizimi, blok bölünmesi, nesting, kaynak ve tolerans yönetimi | Üretime hazır kesim/montaj resim paketi ve ağırlık tablosu |
| **Otomasyon, Donatım & Devreye Alma** | Boru devreleri, sintine/balast otomasyonu, dümen ve sevk sistemi montajı | Devreye alma (harbour/sea trial) test formu |
| **DGS & Lisans Tamamlama** | Gemi İnşaatı ve Gemi Makineleri Mühendisliği lisansına dikey geçiş | Matematik/fizik/mekanik odaklı DGS çalışma planı |

<!-- uaos:gorsel -->
![Salma](../../../assets/lessons/keel.webp)

> **🔎 Kavram Odağı · Salma** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Keel)
>
> *Görsel: U.S. Navy · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:The_keel_plate_of_USS_United_States_(CVA-58)_being_laid_in_a_construction_dry_dock_on_18_April_1948.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Gemi İnşaatı** projelerinde ağırlık artışı doğrudan yakıt tüketimini ve faydalı yük kaybını büyütür; öte yandan aşırı inceltilmiş yapı dalga yükleri altında burkulma ve yorulma riski taşır. Bu nedenle dört kısıt dengelenir:

| Boyut | Temel Soru | Doğrulama Yöntemi |
| :--- | :--- | :--- |
| **Performans / Etki** | Deplasman, direnç, hız ve stabilite hedefleri karşılanıyor mu? | Hidrostatik hesap, CFD/model veya benzer gemi kıyaslaması |
| **Güvenilirlik / Risk** | Boyuna mukavemet (hogging/sagging), kaynak kusurları ve yaralı stabilite yönetiliyor mu? | Klas kural kontrolü, NDT planı, FMEA ve duyarlılık analizi |
| **Maliyet / Kaynak** | Çelik/alüminyum tonajı, işçilik adam-saat, kaynak sarfı ve enerji korunuyor mu? | Metraj/maliyet tablosu, nesting verimliliği ve alternatif analizi |
| **Etik / Sürdürülebilirlik** | IMO EEDI/CII enerji verimliliği, balast arıtma ve tersane İSG kurallarına uyuyor mu? | MARPOL/SOLAS uyumluluk ve yaşam döngüsü değerlendirmesi |

### Gövde Malzemesi, Blok Ağırlığı ve Mukavemet İlkeleri
Gemi gövdesi dalga tepesinde **hogging** (baş-kıç sarkma), dalga çukurunda **sagging** (orta kısım çökme) eğilme momentlerine maruz kalır. Kesit tasarımında mukavemet momenti ($W = I / y$) ve izin verilen gerilme ($\sigma_{\text{em}}$) birlikte denetlenir:

$$\sigma = \frac{M}{W} \le \sigma_{\text{em}}$$

Ayrıca sac ağırlığı hesabında çelik yoğunluğu genellikle $\rho_{\text{çelik}} = 7{,}85\ \text{t/m}^3$, deniz suyu yoğunluğu $\rho_{\text{su}} = 1{,}025\ \text{t/m}^3$ alınır.

---

## 3. Uygulamalı Proje Süreç Mimarisi

```mermaid
flowchart LR
    A["Ana Boyutlar, Klas & Şartname"] --> B["Endaze, Hidrostatik & Ağırlık Tahmini"]
    B --> C["Yapısal Kesit, Blok & CAD Modeli"]
    C --> D["Malzeme Seçimi, Nesting & Donatım"]
    D --> E["NDT, Stabilite & Emniyet Doğrulama"]
    E --> F["İmalat Paketi, Bütçe & Savunma"]
```

---

## 4. Uygulamalı Proje Geliştirme Aşamaları

1. **Kapsam ve Kısıt Belgesi (Hafta 1–2):** Gemi tipi (ör. kıyı römorkörü, servis teknesi, küçük koster), $L_{BP}$, $B$, $D$, draft ($T$), hız ve yolcu/yük kapasitesi tanımlanır; seçilen klas kural seti belirlenir.
2. **Alternatif Tasarım İncelemesi (Hafta 3–5):** En az iki yapısal/malzeme seçeneği (ör. AH36 yüksek dayanımlı çelik vs. A kalite gemi çeliği veya çelik vs. deniz tipi 5083 alüminyum) ağırlık, kaynaklanabilirlik ve maliyet matrisiyle karşılaştırılır.
3. **Prototip ve Doğrulama (Hafta 6–11):** FreeCAD/LibreCAD ortamında orta kesit (midship section), blok bölünmesi ve basit ağırlık-ağırlık merkezi (LCG/VCG) tablosu hazırlanır; vinç kaldırma kapasitesine uygun blok sınırları doğrulanır.
4. **Final Teslim ve Savunma (Hafta 12–14):** Teknik çizim paketi, kesit/sac metraj tablosu, kaynak ve boya planı ile 1 sayfalık yönetici özeti jüriye sunulur.

---

## 5. Adım Adım Çözümlü Tersane Mühendisliği Vakası

**Vaka:** 24 metre boyunda bir kıyı servis teknesinin ana güverte altı **4 metrelik bir omurga-döşek bloğu** üretilecektir. İki malzeme alternatifi inceleniyor:
- *Alternatif A:* Gemi inşaat çeliği (Grade A), toplam sac alanı **$48\ \text{m}^2$**, ortalama sac kalınlığı **$10\ \text{mm}$**, yoğunluk **$7{,}85\ \text{t/m}^3$**, birim fiyat (işlenmiş yaklaşık) **48 TL/kg**.
- *Alternatif B:* Deniz tipi alüminyum (5083-H116), eşdeğer yerel rijitlik için sac kalınlığı **$14\ \text{mm}$**, alan **$48\ \text{m}^2$**, yoğunluk **$2{,}66\ \text{t/m}^3$**, birim fiyat **180 TL/kg**.
*(Ayrıca atölyedeki gezer köprülü vincin güvenli kaldırma kapasitesi **5.000 kg**'dır.)*

**Adım 1 — Çelik Blok Ağırlığı ve Maliyeti:**
$$m_A = 48\ \text{m}^2 \times 0{,}010\ \text{m} \times 7.850\ \text{kg/m}^3 = 3.768\ \text{kg}$$
Profile/kaynak payı %18 eklendiğinde tahmini blok kütlesi:
$$m_{A,\text{toplam}} = 3.768 \times 1{,}18 \approx 4.446\ \text{kg}$$
(5.000 kg vinç sınırının içindedir.) Yaklaşık malzeme maliyeti: $4.446 \times 48 \approx 213.408\ \text{TL}$.

**Adım 2 — Alüminyum Blok Ağırlığı ve Maliyeti:**
$$m_B = 48\ \text{m}^2 \times 0{,}014\ \text{m} \times 2.660\ \text{kg/m}^3 = 1.787{,}5\ \text{kg}$$
Profil/kaynak payı %18 eklendiğinde:
$$m_{B,\text{toplam}} = 1.787{,}5 \times 1{,}18 \approx 2.109\ \text{kg}$$
Yaklaşık malzeme maliyeti: $2.109 \times 180 \approx 379.620\ \text{TL}$.

**Adım 3 — Mühendislik Kararı:**
Alüminyum blok **$2.337\ \text{kg}$ (%52,6) daha hafiftir**; yüksek hızlı yolcu/pilot teknelerinde yakıt ve hız avantajı nedeniyle tercih edilir. Ancak ağır iş/römorkör hizmetinde çarpma direnci, tamir kolaylığı ve ilk yatırım maliyeti öncelikliyse **çelik (Alternatif A)** daha rasyoneldir. Ayrıca çelikte katodik koruma (çinko anot) ve epoksi boya sistemi; alüminyumda ise galvanik korozyon yalıtımı zorunludur.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **"Bloklar ne kadar büyük tasarlanırsa tersanede iş o kadar hızlı biter."** Yanlıştır. Vinç kapasitesini, atölye kapı ölçüsünü veya kaynak çarpılma toleransını aşan bloklar sahada gecikme ve güvenlik riski yaratır.
- **"Daha kalın sac her zaman daha iyi gemi demektir."** Yanlıştır. Gereksiz kalınlık gemi hafif ağırlığını (lightship) şişirir, taşıma kapasitesini düşürür ve ömür boyu yakıt tüketimini artırır.
- **"Kaynak görsel olarak temizse içi de sağlamdır."** Yanlıştır. İç gözenek, cüruf veya nüfuziyet eksikliği ancak ultrasonik (UT) veya radyografik (RT) tahribatsız muayeneyle doğrulanır.
- **"Çelik ve alüminyum birbirine doğrudan cıvatalanırsa sorun olmaz."** Yanlıştır. Deniz ortamında iki farklı metal doğrudan temas ettiğinde şiddetli galvanik korozyon oluşur; araya yalıtkan conta veya bimetalik şerit konmalıdır.

---

## 7. Öz Değerlendirme Soruları

1. **Hogging ve Sagging:** Bir geminin tam ortasında ağır bir kargo, baş ve kıç kısımlarında ise boş ambarlar bulunduğunda güvertede çekme mi yoksa basma gerilmesi mi baskın olur? *(İpucu: Geminin ortadan aşağı sarkması — sagging — hâlini düşünün.)*
2. **Omurga / Salma İşlevi:** Gemi inşaatında salma (keel) sacının kalınlığının komşu karina saclarından daha yüksek seçilmesinin iki temel nedeni nedir? *(İpucu: Havuz takoz yükü ve boyuna mukavemet.)*
3. **Nesting Verimliliği:** Sac kesim planında (nesting) fire oranını %15'ten %8'e düşürmek bir projenin hem maliyetine hem de karbon ayak izine nasıl katkı sağlar? *(İpucu: Ton başına çelik ve kesim süresi tasarrufunu yorumlayın.)*
4. **Blok Kaldırma Güvenliği:** Yukarıdaki vakada çelik bloğun 4.446 kg ağırlığı varken 5.000 kg'lık vinçte dinamik güvenlik katsayısı ve sapan açısı neden kontrol edilmelidir? *(İpucu: Eğik sapan açısında kol kuvvetinin artmasını düşünün.)*
5. **Korozyon Koruması:** Çelik bir gövdede boya sistemine ek olarak neden harcanabilir (kurban) anotlar takılır? *(İpucu: Boyanın çizildiği bölgelerde elektrokimyasal korumayı açıklayın.)*

---

## 8. Önerilen İleri Araç Yığını

- **Çizim & Şema:** `FreeCAD`, `LibreCAD`, `QElectroTech`, `KiCad`
- **Simülasyon & Analiz:** `LTspice`, `FluidSIM Demo`, `OpenPLC` (yardımcı sistemler için)
- **Takip & Veri:** `Excel/Sheets`, `Trello/Notion`, `Markdown`

---

## Kaynakça

- **T. Lamb (Ed.)** — *Ship Design and Construction* (SNAME): Gövde tasarımı, blok inşaatı ve tersane süreçlerinin temel kaynağı.
- **E. C. Tupper** — *Introduction to Naval Architecture*: Hidrostatik, stabilite, direnç ve yapısal mukavemet temelleri.
- **D. J. Eyres & G. J. Bruce** — *Ship Construction*: Omurga, döşek, borda, kaynak, NDT ve klas kuralları klasiği.
- **Türk Loydu / IACS** — *Gemi İnşa ve Sınıflandırma Kuralları*: Sac kalınlığı, malzeme ve güvenlik standartları.
- **M. Groover** — *Automation, Production Systems*: Üretim planlama, tolerans ve kalite kontrol yaklaşımı.
