[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Nükleer Eczacılık: İleri Uzmanlık ve Proje Tasarımı
### *Nükleer Eczacılık · Kademe 03 Ders ve Uygulama Modülü*

> *“Yaşam, moleküler bilginin termodinamik ve evrimsel zaman içinde ustaca orkestrasyonudur.” — **Francis Crick***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Nükleer Eczacılık** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları altında uçtan uca proje tasarlamasını sağlar.

### Tarihsel ve Kavramsal Çerçeve

Nükleer eczacılıkta ileri uygulama ve tasarım süreçleri; radyoizotopların kısa fiziksel yarı ömürlerini, hasta radyasyon dozimetrisini ve GMP (İyi Üretim Uygulamaları) sterilite koşullarını eş zamanlı yöneten yüksek hassasiyetli bir klinik mühendisliktir. Klasik ilaç üretiminden farklı olarak radyofarmasötiklerin etkinliği üretim anından enjeksiyon anına kadar sürekli üstel bozunmaya uğrar.

Bu kademede sıcak hücre (hot cell) koruyucu tasarımı, radyokimyasal saflık kalite kontrolü (TLC/HPLC) ve ALARA (Mümkün Olan En Düşük Düzeyde Radyasyon) ilkeleri uçtan uca bir proje dosyasında birleştirilir.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **İlaç Keşfi ve PK/PD** | Hesaplamalı bağlanma (docking), QSAR ve farmakokinetik | ADME/PK simülasyon raporu |
| **Genomik ve Hesaplamalı Biyoloji** | NGS varyant analizi, tek hücre transkriptomik | Tekrarlanabilir omik boru hattı |
| **Formülasyon ve Biyofarmasötikler** | Lipid nanopartikül, biyobenzerler ve stabilite | Steril/hedefli taşıyıcı tasarımı |
| **Ruhsatlandırma ve Kalite Güvence** | GLP/GMP denetimi, ICH kılavuzları ve farmakovijilans | CTD modül özeti |

<!-- uaos:gorsel -->
![Radyofarmasötik](../../../assets/lessons/radiopharmaceutical.webp)

> **🔎 Kavram Odağı · Radyofarmasötik** — Radyofarmasötikler, radyoaktif izotoplar içeren bir ilaç grubudur. Teşhis ve tedavi ajanı olarak kullanılabilirler. Radyofarmasötikler, dış elektromanyetizmayı veya ultrasonu emen veya değiştiren kontrast maddeden farklı olarak radyasyonu kendileri yayarlar. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Radyofarmas%C3%B6tik)
>
> *Görsel: Sahehco · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Radiopharmaceutical.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Nükleer Eczacılık** projelerinde tek boyutlu optimizasyon yerine aşağıdaki dört kısıt dengelenir:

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

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: F-18 FDG Doz Hazırlığında Radyoaktif Bozunma ve Ön-Yükleme Hesabı

**Problem:** PET görüntülemede yaygın kullanılan $^{18}\text{F}$-FDG radyonüklidinin fiziksel yarı ömrü $T_{1/2} = 109.8\ \text{dk}$'dır. Bir hastaya saat $10:00$'da $A(t) = 370\ \text{MBq}$ ($10\ \text{mCi}$) aktivite enjekte edilecektir. Üretim ve kalite kontrol transfer süresi $t = 60\ \text{dk}$ ise saat $09:00$'da hazırlanması gereken başlangıç aktivitesi ($A_0$) ne olmalıdır?

**Adım 1 — Bozunma Sabiti ($\lambda$):**
$$\lambda = \frac{\ln 2}{T_{1/2}} = \frac{0.6931}{109.8} \approx 0.006313\ \text{dk}^{-1}$$

**Adım 2 — Başlangıç Aktivitesi:**
$$A_0 = A(t)\,e^{\lambda t} = 370 \times e^{0.006313 \times 60} = 370 \times e^{0.3788} \approx 540.4\ \text{MBq}$$

**Yorum:** Bir saatlik gecikme başlangıç aktivitesini $\%46$ artırmayı zorunlu kılar. Bu durum lojistik gecikmenin hem hasta doz planlamasını hem de personel radyasyon maruziyetini doğrudan büyüttüğünü gösterir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Biyolojik ve Fiziksel Yarı Ömrü Karıştırma:** Vücut içindeki gerçek temizlenme hızı etkin yarı ömre ($1/T_{\text{eff}} = 1/T_p + 1/T_b$) bağlıdır.
2. **Aktiviteyi Doğrusal Azalıyor Sanma:** Radyoaktif bozunma doğrusal değil üsteldir; 2 yarı ömürde aktivite sıfırlanmaz, dörtte birine iner.
3. **Kurşun Zırhın Her Radyasyonu Aynı Kestiği İnancı:** Yüksek enerjili beta yayıcılarda doğrudan kurşun kullanımı ikincil Bremsstrahlung X-ışını üretir.

---

## 6. Öz Değerlendirme Soruları

1. Transfer süresi 60 dakika yerine 109.8 dakika (1 tam yarı ömür) olursa hazırlanması gereken $A_0$ kaç MBq olur?
   *İpucu: $e^{\ln 2} = 2$ çarpanını uygulayınız.*
2. Radyofarmasötikte 'radyokimyasal saflık' ile 'radyonüklidik saflık' arasındaki fark nedir?
   *İpucu: İstenen kimyasal bağlanma oranı ile istenmeyen izotop karışımını ayırt ediniz.*
3. ALARA ilkesinin üç temel operasyonel ayağı nelerdir?
   *İpucu: Zaman, mesafe ve zırhlama kurallarını açıklayınız.*

---

## 7. Önerilen İleri Araç Yığını

- **Biyoinformatik:** `Biopython`, `Bioconductor (R)`, `BLAST`, `Scanpy`, `Nextflow`
- **Yapısal & Kimya:** `PyMOL`, `ChimeraX`, `RDKit`, `AutoDock Vina`, `AlphaFold DB`
- **Laboratuvar & İstatistik:** `GraphPad/R`, `ImageJ`, `Zotero`, `Benchling`
