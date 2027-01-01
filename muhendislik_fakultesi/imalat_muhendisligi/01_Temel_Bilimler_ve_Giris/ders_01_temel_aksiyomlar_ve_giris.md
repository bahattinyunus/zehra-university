[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 İmalat Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *İmalat Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Bilim var olanı inceler; mühendislik ise hiç var olmamış olanı inşa eder.” — **Theodore von Kármán***

Bu modül, **İmalat Mühendisliği** disiplinini ayakta tutan temel aksiyomları, kavramsal yasaları ve biçimsel ilkeleri tanıtır. Kademe 02–04 arasındaki tüm ileri dersler ve uygulamalar bu aksiyomatik zemin üzerine inşa edilir.

### Tarihsel ve Kavramsal Çerçeve

İmalat Mühendisliği, hammaddeleri kontrollü enerji, takım geometrisi ve otomasyon süreçleriyle istenilen toleransta fonksiyonel parçalara dönüştürme bilimidir. Frederick W. Taylor'ın 1906'da deneysel olarak ortaya koyduğu takım ömrü yasası ($V T^n = C$), talaşlı imalatta kesme hızı ($V$) ile takımın aşınmadan çalışma süresi ($T$) arasındaki doğrusal olmayan ilişkiyi özetler. Kesme hızını artırmak parça işleme süresini kısaltır ancak sürtünme ve kesme bölgesi sıcaklığını hızla yükselterek takım değiştirme sıklığını ve takım maliyetini patlatır.

Kademe 01'in kuramsal giriş aksiyomları, imalat hattında "en hızlı devir en ucuz üretimdir" yanılgısını kırar. Taylor denkleminin üssel hassasiyeti ($n$ takım malzemesine bağlı olarak $0{,}12$–$0{,}50$ arası) sayesinde, kesme hızındaki küçük bir ayarlama takım ömründe iki kattan fazla değişim üreterek birim parça maliyetini doğrudan belirler.

---

## 1. Epistemik Çekirdek İlkeler

- **Korunum Yasaları:** Kütle, momentum ve enerji korunumunu kontrol hacmi ve serbest cisim diyagramları üzerinden kurmak.
- **Tasarım–Malzeme–İmalat Üçgeni:** Mekanik dayanımı, ağırlık, yorulma ömrü ve üretilebilirlik kısıtlarıyla birlikte optimize etmek.
- **Deneysel Doğrulama ve Tolerans:** CAD/FEA/CFD tahminlerini fiziksel test verisi ve GD&T boyutsal toleranslarla eşleştirmek.

<!-- uaos:gorsel -->
![Sayısal kontrol](../../../assets/lessons/numerical_control.webp)

> **🔎 Kavram Odağı · Sayısal kontrol** — Sayısal kontrol (İngilizce: numerical control, NC) veya tam ismi ile bilgisayarlı sayısal kontrol (İngilizce: computer numerical control, CNC), işleme takımlarının (matkaplar, delme takımları, torna tezgâhları gibi) ve 3B yazıcıların bir bilgisayar aracılığıyla otomatik olarak kontrol edilerek şekil verilecek iş parçasının… [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Say%C4%B1sal_kontrol)
>
> *Görsel: Elma Verhouden · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:CNC_machine.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### Newton–Euler Hareket
Öteleme ve dönme dinamiklerinin temel denklemleri.

$$\sum \mathbf{F} = m\mathbf{a}, \quad \sum \mathbf{M}_G = I_G\boldsymbol{\alpha} + \boldsymbol{\omega} \times (I_G\boldsymbol{\omega})$$

### Termodinamiğin 1. ve 2. Yasası
Kapalı ve açık sistemlerde enerji korunumu ile entropi üretimi.

$$\dot{Q} - \dot{W} = \sum \dot{m}_e h_e - \sum \dot{m}_i h_i, \quad \dot{S}_{\text{gen}} \ge 0$$

### Hooke Yasası ve von Mises
Elastik davranış ve sünek malzemeler için eşdeğer akma kriteri.

$$\sigma_{\text{vm}} = \sqrt{\frac{(\sigma_1-\sigma_2)^2 + (\sigma_2-\sigma_3)^2 + (\sigma_3-\sigma_1)^2}{2}}$$

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["İşlev & Yük Tanımı"] --> B["Analitik Hesap & Malzeme"]
    B --> C["Parametrik 3B CAD & GD&T"]
    C --> D["FEA / CFD / Termal Doğrulama"]
    D --> E["Prototip & Test Standı"]
    E -->|"Tasarım İyileştirme"| C
```

---

## 4. Kademe 01 Uygulama ve Kendini Sınama Görevleri

1. **Kavram Haritası:** *İmalat Mühendisliği* için en az 12 temel kavramı neden-sonuç ve hiyerarşi oklarıyla tek sayfada görselleştirin.
2. **İlk İlkeler Çözümlemesi:** Alanda sık kullanılan bir kuralın veya formülün hangi varsayımlar altında geçerli olduğunu ve nerede bozulduğunu yazın.
3. **Başlangıç Problemi:** Temel yasalardan birini kullanarak somut bir örnek olgu/veri üzerinde adım adım çözüm üretin ve birimleri doğrulayın.
4. **Literatür Özeti:** Aşağıdaki kanonik kaynakların ilk bölümlerinden birini okuyup 300 kelimelik eleştirel özet çıkarın.

---

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Taylor Takım Ömrü Denkleminde Kesme Hızı ($V$) Duyarlılık Analizi

Sertleştirilmiş alaşımlı çeliğin karbür kesici uçla tornalanmasında deneysel Taylor parametreleri $n = 0{,}25$ ve $C = 300$ (burada $V$ $\text{m/dk}$ ve $T$ $\text{dk}$) olarak belirlenmiştir. İki kesme hızı ($V_1 = 150\,\text{m/dk}$ ve $V_2 = 120\,\text{m/dk}$) karşılaştırılmaktadır.

1. **$V_1 = 150\,\text{m/dk}$ durumunda takım ömrü:**
$$T_1 = \left(\frac{C}{V_1}\right)^{1/n} = \left(\frac{300}{150}\right)^{4} = 2^4 = 16{,}00\,\text{dk}$$
2. **$V_2 = 120\,\text{m/dk}$ durumunda takım ömrü ($\%20$ hız düşüşü):**
$$T_2 = \left(\frac{300}{120}\right)^{4} = (2{,}5)^4 = 39{,}06\,\text{dk}$$
3. **Mühendislik yorumu:** Kesme hızını yalnızca $\%20$ düşürmek, $1/n = 4$ üssü nedeniyle takım ömrünü $\frac{39{,}06}{16{,}00} \approx 2{,}44$ katına çıkarmıştır. Üretim darboğazı yoksa daha yavaş hız takım değiştirme duruşlarını ve uç maliyetini ciddi ölçüde azaltır.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Kesme Hızını İki Katına Çıkarmak Takım Ömrünü Yarıya İndirir:** Karbür uçta ($n = 0{,}25$) hızı iki katına çıkarmak takım ömrünü $2^4 = 16$ kat kısaltır; sıcaklık artışı aşınmayı üssel hızlandırır.
2. **Taylor Sabiti $C$ Tüm Malzemeler İçin Aynıdır:** $C$, $1$ dakikalık takım ömründeki teorik kesme hızıdır ve iş parçası sertliği, kesici kaplama ve soğutma sıvısıyla tamamen değişir.
3. **Maksimum Talaş Kaldırma Oranı (MRR) Minimum Maliyeti Verir:** Minimum birim maliyet hızı her zaman maksimum üretim hızından daha düşüktür; arada takım değiştirme zamanı ve uç fiyatı belirleyicidir.

---

## 7. Öz Değerlendirme Soruları

1. Aynı işlemde seramik uç yerine daha düşük $n = 0{,}125$ üslü yüksek hız çeliği (HSS) kullanılsaydı, hızı %20 düşürmek takım ömrünü yaklaşık kaç kat artırırdı?
   *İpucu: $1/n = 8$ olduğundan $(1/0{,}8)^8 = (1{,}25)^8$ değerini hesaplayıp karbürle karşılaştırın.*
2. Talaş kaldırma oranı $MRR = V \cdot f \cdot a_p$ iken, takım ömrünü daha az bozarak MRR artırmak için neden hız ($V$) yerine ilerleme ($f$) veya kesme derinliği ($a_p$) büyütülür?
   *İpucu: Genişletilmiş Taylor denkleminde $V$'nin üssünün $f$ ve $a_p$'den çok daha baskın olduğunu açıklayın.*
3. Operatörün aşınmış ucu değiştirmesi 4 dakika sürüyorsa 16 dakikalık takım ömründe makine zamanının yüzde kaçı verimsiz duruşa gider?
   *İpucu: $4 / (16 + 4)$ oranını hesaplayarak net çalışma oranını yorumlayın.*

---

## 8. Kanonik Giriş Kaynakları

- **R. C. Hibbeler** — *Engineering Mechanics & Mechanics of Materials*: Statik, dinamik ve mukavemetin standart ders kaynağı.
- **Yunus A. Çengel & Michael A. Boles** — *Thermodynamics: An Engineering Approach*: Termodinamik ve enerji çevrimleri.
- **Frank M. White** — *Fluid Mechanics*: Akışkanlar mekaniği ve boyutsuz analiz.
- **Richard G. Budynas & J. Keith Nisbett** — *Shigley's Mechanical Engineering Design*: Makine elemanları ve yorulma tasarımı.
