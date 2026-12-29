[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Harita Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Harita Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Yeryüzünü doğru ölçemeyen bir mühendislik sistemi, en görkemli yapısını bile belirsiz bir koordinat üzerine kurmuş olur.”*

Bu modül, **Harita Mühendisliği** (Geomatik Mühendisliği) disiplinini ayakta tutan temel jeodezik, matematiksel ve ölçme-değerlendirme aksiyomlarını ortaya koyar. İster bir hızlı tren koridorunun aplikasyonu, ister kadastro sınır tespiti, isterse tektonik fay hareketlerinin milimetrik izlenmesi olsun; her geomatik problem üç soruyu yanıtlar: **Hangi referans yüzeyinde ölçüm yapıyoruz?**, **Ölçümlerimizdeki rastgele ve sistematik hatalar nasıl yayılıyor?** ve **Fazla sayıda gözlemden en olası koordinat kestirimini nasıl elde ediyoruz?** Kademe 02–04 arasındaki tüm GNSS, fotogrametri, uzaktan algılama ve CBS dersleri bu aksiyomatik temele dayanır.

---

## 1. Epistemik Çekirdek İlkeler

- **Referans Yüzeyi ve Datum Bilinci:** Yeryüzü düzgün bir küre değildir. Fiziksel yeryüzü (topografya), eşpotansiyel yerçekimi yüzeyi (**jeoid**) ve matematiksel hesaplama yüzeyi (**dönel elipsoid**, ör. GRS80 / WGS84) birbirinden kesinlikle ayrılır. İki farklı datumda üretilen koordinatlar dönüştürülmeden birleştirilemez.
- **Her Ölçüm Hatalıdır (Ölçme Belirsizliği İlkesi):** Hiçbir açı, mesafe veya uydu faz gözlemi "kesin doğru" değildir. Ölçümler kaba (blunder), sistematik (ör. atmosferik refraksiyon, prizma sabiti) ve rastgele (stochastic) hata bileşenleri taşır. Mühendisin görevi kaba hataları elemek, sistematikleri modellemek ve rastgeleleri istatistiksel olarak dengelemektir.
- **Yedekli Gözlem ve Dengeleme:** Bağımsız bir geometriyi belirlemek için gereken minimum ölçüm sayısı yerine her zaman **fazla (redundant)** gözlem yapılır ve en küçük kareler yöntemiyle Geometrik + İstatistiksel iç tutarlılık test edilir.

<!-- uaos:gorsel -->
![Takeometre](../../../assets/lessons/total_station.webp)

> **🔎 Kavram Odağı · Takeometre** — Takeometre (Fransızca: tachéomètre), bir arazinin yüzölçümünü bulup planını yapmaya yarayan, saniye hassasiyetinde, yatay veya dikey açı ölçümleri yapan ve mesafe ölçer sistemi sayesinde xyz koordinat ölçümü yapabilen ölçü aleti. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Takeometre)
>
> *Görsel: Harri Blomberg · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:GPS-m%C3%A4tning_p%C3%A5_j%C3%A4rn%C3%A5ldersboplats_i_Ytterby_sn,_Bohusl%C3%A4n,_den_28_april_2006._Bild_1.JPG)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### 2.1. Elipsoidal, Ortometrik Yükseklik ve Jeoid Ondülasyonu

GNSS alıcıları doğrudan matematiksel elipsoide göre **elipsoidal yükseklik ($h$)** ölçer; oysa su akışı, kanalizasyon ve yapı mühendisliği yerçekimine bağlı **ortometrik yükseklik ($H$)** gerektirir. İki yüzey arasındaki düşey mesafeye **jeoid ondülasyonu ($N$)** denir:

$$H \approx h - N$$

Türkiye'de $N$ değeri yaklaşık $+25\;\text{m}$ ile $+40\;\text{m}$ arasında değiştiğinden, GNSS'den okunan ham yüksekliği doğrudan proje kotu olarak kullanmak onlarca metrelik felaket düzeyinde bir hataya yol açar.

### 2.2. Temel Jeodezik Ödev (Polar Koordinat / Takeometri)

Bilinen bir $A(Y_A, X_A)$ noktasından $B$ noktasına yatay mesafe $S_{AB}$ ve semt (açıklık) açısı $(AB)$ ölçüldüğünde, düzlem (harita) koordinatları:

$$Y_B = Y_A + S_{AB} \sin(AB), \qquad X_B = X_A + S_{AB} \cos(AB)$$

Eğimli kenar $s$ ve düşey açı $z$ (zenit açısı) ile çalışıldığında yatay mesafe ve kot farkı ($h_a$: alet yüksekliği, $h_r$: reflektör yüksekliği):

$$S_{AB} = s \sin z, \qquad \Delta H_{AB} = s \cos z + h_a - h_r$$

(Uzun kenarlarda dünya eğriliği ve refraksiyon düzeltmesi $\frac{1-k}{2R} S^2$ ayrıca eklenir.)

### 2.3. En Küçük Kareler Dengelemesi ve Hata Yayılımı

Ağırlık matrisi $P = \sigma_0^2 \Sigma_{ll}^{-1}$ ile karakterize edilen doğrusal (veya doğrusallaştırılmış) gözlem modeli $\mathbf{v} = A\hat{\mathbf{x}} - \mathbf{l}$ için ağırlıklı artık kareler toplamını ($\mathbf{v}^\top P \mathbf{v}$) minimize eden en iyi doğrusal yansız kestirim (BLUE):

$$\hat{\mathbf{x}} = \left(A^\top P A\right)^{-1} A^\top P \mathbf{l}, \qquad \hat{\sigma}_0^2 = \frac{\mathbf{v}^\top P \mathbf{v}}{n - u}$$

Herhangi bir doğrusal olmayan $y = f(x_1, x_2, \dots, x_k)$ türetilmiş büyüklüğünün varyans-kovaryans matrisi **Gauss hata yayılım yasası** ile elde edilir:

$$\Sigma_{yy} = J \Sigma_{xx} J^\top, \qquad J_{ij} = \frac{\partial f_i}{\partial x_j}$$

### 2.4. Koordinat ve Referans Sistemleri Karşılaştırma Tablosu

| Referans Sistemi | Tür | Temel Özellik / Kullanım | Tipik Doğruluk / Kısıt |
| :--- | :---: | :--- | :--- |
| **ITRF96 / TUREF** | Küresel / Ulusal | Türkiye'nin resmi jeodezik datum çatısı (TUSAGA-Aktif) | cm düzeyinde dinamik tutarlılık |
| **GRS80 / WGS84** | Dönel Elipsoid | GNSS uydu ve küresel konumlama yüzeyi | Yalnızca geometrik yükseklik ($h$) verir |
| **TM (Transverse Mercator)** | Harita Projeksiyonu | Türkiye $3^\circ$ dilim sistemi (kadastral & büyük ölçek) | Dilim kenarında küçük ölçek distorsiyonu |
| **TUDKA-99** | Düşey Datum | Deniz seviyesi bazlı ortometrik yükseklik ağı | Su akışı ve mühendislik kotu için zorunlu |

---

## 3. Kavramsal Geomatik Ölçüm ve Üretim Akışı

```mermaid
flowchart LR
    A["Kontrol Ağı & Datum Seçimi (TUREF)"] --> B["Saha Gözlemi (Total Station / GNSS / LiDAR)"]
    B --> C["Sistematik Düzeltme & İndirgeme"]
    C --> D["En Küçük Kareler Dengeleme & İstatistik Test"]
    D --> E["Sayısal Ürün / CBS / Aplikasyon"]
    E -->|"Kalite Kontrol & Yeniden Ölçüm"| B
```

---

## 4. Adım Adım Çözümlü Örnek: Takeometrik Ölçüm ve Hata Yayılımı

**Problem:** Bir şantiye kontrol noktası olan $A(Y_A = 500{,}000\;\text{m},\; X_A = 1.000{,}000\;\text{m},\; H_A = 120{,}450\;\text{m})$ istasyonunda alet yüksekliği $h_a = 1{,}620\;\text{m}$ olarak ölçülmüştür. Reflektör yüksekliği $h_r = 1{,}800\;\text{m}$ olan $B$ noktasına yapılan gözlemde eğik mesafe $s = 150{,}000 \pm 0{,}005\;\text{m}$, zenit açısı $z = 84^\circ 00' 00'' \pm 10''$ ve semt açısı $(AB) = 35^\circ 00' 00''$ (açıklık açısı standart sapması ihmal edilmeden $\sigma_\alpha = 10''$ alınsın) bulunmuştur. $B$ noktasının $(Y_B, X_B, H_B)$ koordinatlarını ve yatay mesafeden kaynaklanan konumsal belirsizliği hesaplayınız.

**Çözüm:**

1. **Adım — Yatay Mesafe ($S_{AB}$):**
   $$\sin(84^\circ) = 0{,}994522, \qquad S_{AB} = s \sin z = 150{,}000 \times 0{,}994522 = 149{,}178\;\text{m}$$

2. **Adım — Düzlem Koordinatları ($Y_B, X_B$):**
   $$\sin(35^\circ) = 0{,}573576, \qquad \cos(35^\circ) = 0{,}819152$$
   $$Y_B = 500{,}000 + 149{,}178 \times 0{,}573576 = 585{,}565\;\text{m}$$
   $$X_B = 1.000{,}000 + 149{,}178 \times 0{,}819152 = 1.122{,}200\;\text{m}$$

3. **Adım — Yükseklik ($H_B$):**
   $$\cos(84^\circ) = 0{,}104528$$
   $$\Delta H_{AB} = 150{,}000 \times 0{,}104528 + 1{,}620 - 1{,}800 = 15{,}679 - 0{,}180 = 15{,}499\;\text{m}$$
   $$H_B = H_A + \Delta H_{AB} = 120{,}450 + 15{,}499 = 135{,}949\;\text{m}$$
   *(Not: $150\;\text{m}$ kısa bir mesafe olduğu için dünya eğriliği ve refraksiyon düzeltmesi $\approx 0{,}0015\;\text{m}$ olup milimetre altı/sınırındadır.)*

4. **Adım — Yatay Konum Hata Yayılımı (Boyuna + Enine):**
   Açısal belirsizlik radyana çevrilir: $\sigma_\alpha = 10'' / 206.265'' \approx 4{,}848 \times 10^{-5}\;\text{rad}$.
   - Mesafe ölçümünden gelen boyuna hata: $\sigma_S \approx 0{,}005\;\text{m}$
   - Semt açısından gelen enine hata: $\sigma_T = S_{AB} \cdot \sigma_\alpha = 149{,}178 \times 4{,}848 \times 10^{-5} \approx 0{,}0072\;\text{m}$
   - Toplam yatay konum standart sapması:
     $$\sigma_P = \sqrt{\sigma_S^2 + \sigma_T^2} = \sqrt{0{,}005^2 + 0{,}0072^2} \approx 0{,}0088\;\text{m}\;(8{,}8\;\text{mm})$$

5. **Adım — Kontrol:**
   Açısal hatanın tek başına yarattığı enine sapma ($7{,}2\;\text{mm}$), $5\;\text{mm}$ mesafe hatasından daha büyüktür. Bu durum, uzun nişanlarda açı ölçüm hassasiyetinin (ör. çift yüzlü ölçüm ve seri tekrar) neden mesafe hassasiyeti kadar belirleyici olduğunu nicel olarak gösterir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Yanılgı:** *"GNSS alıcısının ekranında görünen yükseklik deniz seviyesine göre yüksekliktir."*
   **Gerçek:** GNSS ham olarak elipsoidal yükseklik ($h$) hesaplar. Yerel bir jeoid modeli (ör. TG-20) kullanılmadan ortometrik yükseklik ($H$) elde edilemez; bu dönüşüm atlanırsa su kanalları ters eğimli inşa edilebilir.

2. **Yanılgı:** *"Yüksek hassasiyetli (ör. 1 mm ekran okumalı) bir total station kullanmak tüm hatayı 1 mm yapar."*
   **Gerçek:** **Çözünürlük (precision/display)** ile **doğruluk (accuracy)** farklı kavramlardır. Atmosferik düzeltme (sıcaklık, basınç), merkezleme hatası, prizma sabiti (offset) ve refraksiyon girilmediğinde 1 mm gösteren cihaz santimetre düzeyinde sistematik hata üretebilir.

3. **Yanılgı:** *"İki farklı projede kullanılan ED50 ve ITRF96 koordinatlarını aynı CBS katmanına koyduğumuzda birkaç metre bile fark etmez."*
   **Gerçek:** Türkiye'de ED50 ile ITRF96/WGS84 arasında yaklaşık **100–200 metre** düzeyinde kayıklık oluşabilir. Datum ve projeksiyon dönüşümü olmadan katman bindirmek ciddi planlama ve mülkiyet hatalarına yol açar.

4. **Yanılgı:** *"En küçük kareler dengelemesinde sıfıra yakın artıklar ($v \approx 0$) ölçümün kesinlikle doğru olduğunu kanıtlar."*
   **Gerçek:** Eğer ölçümlerde serbestlik derecesi ($n - u$) düşükse veya kaba hata kaldıraç etkisi (leverage) yüksek bir gözlemdeyse, kaba hata kendini diğer gözlemlere gizleyebilir. Bu nedenle mutlaka **veri uyuşmazlığı (data snooping / w-test)** uygulanmalıdır.

---

## 6. Öz Değerlendirme Soruları

1. **Soru:** Bir bölgede elipsoidal yükseklik $h = 842{,}35\;\text{m}$ ve jeoid ondülasyonu $N = +36{,}20\;\text{m}$ olarak biliniyorsa ortometrik yükseklik $H$ kaç metredir?
   *İpucu:* $H \approx h - N$ temel bağıntısını uygulayıp işaretini kontrol edin.

2. **Soru:** Bir harita projeksiyonu aynı anda hem alan koruyan (equal-area) hem de açı koruyan (conformal) olabilir mi?
   *İpucu:* Gauss'un *Theorema Egregium* sonucunu (küre/elipsoid eğriliği ile düzlem eğriliği farkını) düşünün.

3. **Soru:** Türkiye'de kullanılan $3^\circ$'lik Transverse Mercator dilimlerinde merkez meridyenden uzaklaştıkça ölçek faktörü nasıl değişir?
   *İpucu:* Merkez meridyende $k_0 = 1{,}0000$ iken kenarlara doğru mesafe büyümesini değerlendirin.

4. **Soru:** Total station ile poligon ölçümünde neden hem I. hem II. yüz (face left / face right) okuması alınır?
   *İpucu:* Yatay ve düşey indeks/kolimasyon aletsel sistematik hatalarının ortalamada nasıl elendiğini açıklayın.

5. **Soru:** 500 m uzaklıktaki bir noktaya yapılan ölçümde $20''$ lik bir yatay açı hatası kaç santimetre enine konum hatasına yol açar?
   *İpucu:* $e = S \cdot (\Delta\alpha'' / 206.265'')$ bağıntısını kullanın.

---

## Kaynakça

- **Charles D. Ghilani & Paul R. Wolf** — *Elementary Surveying: An Introduction to Geomatics*, Pearson.
- **Charles D. Ghilani** — *Adjustment Computations: Spatial Data Analysis*, Wiley.
- **Wolfgang Torge & Jürgen Müller** — *Geodesy*, De Gruyter.
- **Bernhard Hofmann-Wellenhof, Herbert Lichtenegger & Elmar Wasle** — *GNSS — Global Navigation Satellite Systems*, Springer.
- **Haluk Özener / Cemal Biyik** — *Jeodezi ve Ölçme Bilgisi Temel Ders Kaynakları*.
