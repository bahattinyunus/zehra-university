[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Makine Resim ve Konstrüksiyon: İleri Uzmanlık ve Proje Tasarımı
### *Makine Resim ve Konstrüksiyon · Kademe 03 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Makine Resim ve Konstrüksiyon** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları altında uçtan uca proje tasarlamasını sağlar.

### Tarihsel ve Kavramsal Çerçeve

Makine Resim ve Konstrüksiyon disiplini, sanayi devriminin değiştirilebilir parça (interchangeability) devriminden ISO 286 tolerans ve geçme standartlarına, oradan da günümüzün parametrik CAD/CAM ve geometrik boyutlandırma ve toleranslandırma (GD&T) diline uzanan mühendislik iletişim omurgasıdır. Teknik resim yalnızca geometrik bir çizim değil; tasarımcı, imalatçı ve kalite kontrol teknisyeni arasında yasal bağlayıcılığı olan sözleşmedir. Eksik veya aşırı sıkı tanımlanan bir tolerans, ya montajın kilitlenmesine ya da imalat maliyetinin katlanmasına neden olur.

Kademe 03 ileri konstrüksiyon projesi, parçaların ayrı ayrı değil çalışan mekanizmalar halinde (mil-yatak uyumu, termal genleşme payı, yağlama filmi kalınlığı) tasarlanmasını hedefler. Öğrenciler nominal ölçülerin etrafındaki istatistiksel saçılmayı öngörerek en kötü durum (worst-case) boşluk ve sıkılık analizlerini doğrudan teknik resim antetine ve üretim kontrol planına yansıtır.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Bakım, Onarım & Arıza Uzmanı** | Kestirimci bakım, titreşim/termal izleme ve arıza giderme | Periyodik bakım planı |
| **CAD / Üretim & Montaj** | Teknik resim, prototip, kalite kontrol ve tolerans | Üretime hazır çizim paketi |
| **Otomasyon & Devreye Alma** | Sensör, PLC, sürücü ve saha montaj koordinasyonu | Devreye alma test formu |
| **DGS & Lisans Tamamlama** | İlgili mühendislik lisansına geçiş hazırlığı | Matematik/fizik/DGS planı |

<!-- uaos:gorsel -->
![Screw thread](../../../assets/lessons/screw_thread.webp)

> **🔎 Kavram Odağı · Screw thread** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Screw_thread)
>
> *Görsel: Audrius Meskauskas · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Dubendorf_floodgate.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Makine Resim ve Konstrüksiyon** projelerinde tek boyutlu optimizasyon yerine aşağıdaki dört kısıt dengelenir:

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

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: ISO $\varnothing 40\,\text{H7/g6}$ Boşluklu Geçme ve Tolerans Analizi

Dönen bir dişli kutusu milinde kaymalı yatak bağlantısı için delik tabanlı ISO $\varnothing 40\,\text{H7/g6}$ boşluklu geçme seçilmiştir. Nominal çap $D = 40\,\text{mm}$'dir.

1. **ISO 286 sınır sapmaları:**
- $\text{H7}$ delik: üst sapma $+0{,}025\,\text{mm}$, alt sapma $0{,}000\,\text{mm}$ $\Rightarrow [40{,}000,\; 40{,}025]\,\text{mm}$ ($IT7 = 25\,\mu\text{m}$).
- $\text{g6}$ mil: üst sapma $-0{,}009\,\text{mm}$, alt sapma $-0{,}025\,\text{mm}$ $\Rightarrow [39{,}975,\; 39{,}991]\,\text{mm}$ ($IT6 = 16\,\mu\text{m}$).
2. **Minimum ve maksimum boşluklar:**
$$B_{\min} = D_{\min} - d_{\max} = 40{,}000 - 39{,}991 = 0{,}009\,\text{mm} = 9\,\mu\text{m}$$
$$B_{\max} = D_{\max} - d_{\min} = 40{,}025 - 39{,}975 = 0{,}050\,\text{mm} = 50\,\mu\text{m}$$
3. **Doğrulama ve mühendislik yorumu:** Geçme toleransı $T_G = B_{\max} - B_{\min} = 50 - 9 = 41\,\mu\text{m}$ olup $IT7 + IT6 = 25 + 16 = 41\,\mu\text{m}$ eşitliğini sağlar. $9$–$50\,\mu\text{m}$ aralığı sürekli yağ filmi oluştururken aşırı titreşim yaratmayan hassas bir çalışma geçmesidir; ısıl genleşme $10\,\mu\text{m}$'yi aşarsa sıkışma riski doğar.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Mümkün Olan En Dar Tolerans Her Zaman En İyi Tasarımdır:** IT5 gibi dar toleranslar taşlama ve iklimlendirilmiş ölçüm gerektirerek parça maliyetini katlar; işleve uygun en geniş tolerans seçilmelidir.
2. **Delik Tabanlı ve Mil Tabanlı Sistemler Aynı Resmi Üretir:** Delik tabanlı sistemde standart matkap ve raybalar korunarak mil farklı toleranslarla işlenir; takım maliyeti açısından endüstride çoğunlukla tercih edilir.
3. **Boyut Toleransı Yüzey Pürüzlülüğünü Otomatik Kontrol Eder:** İki parça mikrometrede $\varnothing 40\text{H7}$ ölçülebilir; ancak silindiriklik, eşmerkezlilik ve yüzey pürüzlülüğü ($R_a$) ayrı GD&T sembolleri ister.

---

## 6. Öz Değerlendirme Soruları

1. Çelik mil alüminyum gövdeye göre çalışma sırasında $8\,\mu\text{m}$ daha fazla genleşirse $\varnothing 40\,\text{H7/g6}$ geçmede yeni minimum boşluk kaç $\mu\text{m}$ olur?
   *İpucu: $B_{\min} = 9\,\mu\text{m}$ değerinden ısıl boşluk kaybını çıkararak yağ filmi yeterliliğini değerlendirin.*
2. Aynı nominal çapta H7 delik ile g6 yerine h6 mil kullanılırsa $B_{\min}$ sıfır olur mu? Montaj açısından ne değişir?
   *İpucu: h6 milin üst sapmasının $0{,}000\,\text{mm}$ olduğunu hatırlayarak temas olasılığını yorumlayın.*
3. Üretimde 100 deliğin ölçümü $40{,}020\,\text{mm}$ civarında toplanıyorsa bu durum istatistiksel montaj boşluğunu nominal tasarımdan nasıl saptırır?
   *İpucu: Dağılımın üst sınıra yaklaşmasının ortalama boşluğu artırarak titreşim ve aşınma riski yaratıp yaratmadığını inceleyin.*

---

## 7. Önerilen İleri Araç Yığını

- **Çizim & Şema:** `FreeCAD`, `LibreCAD`, `QElectroTech`, `KiCad`
- **Simülasyon:** `LTspice`, `FluidSIM Demo`, `OpenPLC`
- **Takip & Veri:** `Excel/Sheets`, `Trello/Notion`, `Markdown`
