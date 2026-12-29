[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Nöro-Tasarım: Temel Aksiyomlar ve Kuramsal Giriş
### *Nöro-Tasarım · Kademe 01 Ders ve Uygulama Modülü*

> *“Geleceği tahmin etmenin en güvenilir yolu, onu ilk ilkelerden başlayarak inşa etmektir.” — **Alan Kay***

Bu modül, **Nöro-Tasarım** disiplinini ayakta tutan bilişsel ve algısal aksiyomları, insan-bilgisayar etkileşiminin (HCI) nicel yasalarını, göz izleme/biyometrik ölçüm temellerini ve nöroetik tasarım ilkelerini tanıtır. Nöro-tasarım; ürün, arayüz, fiziksel mekân ve bilgi mimarisini tasarımcının öznel sezgisinden çıkarıp insan beyninin dikkat, algı, çalışma belleği ve karar verme sınırlarıyla hizalayan kanıta dayalı bir disiplindir. Kademe 02–04 arasındaki tüm kullanıcı deneyimi araştırması, çok modlu biyometrik test ve nöromimari dersleri bu aksiyomatik zemin üzerine inşa edilir.

---

## 1. Tarihsel Bağlam ve Epistemolojik Çerçeve

İnsan zihninin sınırlarını tasarım kurallarına dönüştürme çabası, II. Dünya Savaşı sonrasında havacılık kokpit kazalarını inceleyen **insan faktörleri mühendisliği (ergonomi)** ile başladı. 1954'te Paul Fitts motor kontrol hız-doğruluk yasasını biçimselleştirdi; 1952'de William Hick ve Ray Hyman seçim sayısı ile karar süresi arasındaki logaritmik ilişkiyi keşfetti. 1956'da George Miller çalışma belleğinin kapasite sınırını tartışmaya açtı; 1988'de Don Norman *The Design of Everyday Things* ile zihinsel modeller ve algılanabilir ipuçları (affordances) kavramlarını tasarım literatürüne yerleştirdi. Aynı yıl John Sweller **Bilişsel Yük Kuramını** geliştirdi. 2000'lerden sonra kızılötesi göz izleme (eye-tracking), taşınabilir EEG, deri iletkenliği (EDA) ve yüz mikro-ifade analizlerinin ucuzlaması sayesinde davranışsal ölçüm ile nörofizyolojik ölçüm birleşerek modern **Nöro-Tasarım** disiplinini doğurdu.

Epistemolojik açıdan bu alanda en büyük tehlike, bilimsel terimleri ("dopamin tetikleme", "amigdala hackleme") pazarlama süsü olarak kullanmaktır (**nöro-mitoloji**). Sağlam bir nöro-tasarımcı şu üç ilkeye sıkı sıkıya bağlı kalır:

- **İlk İlkelerden Biliş ve Algı Modellemesi:** Bir arayüzün veya mekânın "güzel" olup olmadığını tartışmak yerine görsel dikkat rekabetini, bilişsel yükü, motor hareket maliyetini ve bilgi entropisini nicel olarak modellemek.
- **Tekrarlanabilir Çok Modlu Doğrulama:** Beyin/biyometrik veriyi (göz izleme, EEG, EDA) tek başına yorumlamayıp görev tamamlama süresi, hata oranı ve öznel rapor (NASA-TLX) gibi davranışsal ölçütlerle üçgenleyerek (triangulation) sınamak.
- **Aydınlık Tasarım (Anti-Dark-Pattern) ve Nöroetik:** İnsan beyninin evrimsel kestirmelerini (kayıptan kaçınma, değişken ödül, dikkat yakalama) kullanıcıyı manipüle etmek için değil, karar kalitesini ve refahını korumak için kullanmak.

<!-- uaos:gorsel -->
![Nöropazarlama](../../../assets/lessons/neuromarketing.webp)

> **🔎 Kavram Odağı · Nöropazarlama** — Nöropazarlama, nörobilim ve pazarlama ana bilim dallarındaki yöntem ve uygulamaların disiplinlerarası bir yaklaşımla pazarlama alanında kullanılmasını ifade etmektedir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/N%C3%B6ropazarlama)
>
> *Görsel: Alanmkg · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Outil_Eye_tracking_fixe.jpeg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### Karar Belirsizliği ve Hick–Hyman Yasası

İnsan zihninin bilgi işleme hızı sonludur. Bir kullanıcının eşit olasılıklı $n$ seçenek arasından doğru eylemi seçme süresi ($RT$), seçenek sayısının ikili logaritmasıyla (yani Shannon bilgi entropisi $H = -\sum p_i \log_2 p_i$ ile) doğrusal olarak artar:

$$RT = a + b \log_2(n + 1)$$

Burada $a$ karar dışı taban süreyi (algı ve motor başlatma, $\mathrm{ms}$), $b$ ise bit başına bilişsel işleme hızını ($\mathrm{ms/bit}$, tipik olarak $150$–$200\,\mathrm{ms/bit}$) gösterir. Bu yasa, bir menüdeki veya acil durum kontrol panelindeki gereksiz seçenek kalabalığının karar süresini nasıl uzattığını ve bilgi hiyerarşisinin (kademeli açıklama / progressive disclosure) neden kritik olduğunu açıklar.

### Motor Hedefleme: Fitts Yasası

Bir işaretçiyi veya eli $D$ uzaklıktaki $W$ genişliğinde bir hedefe (düğme, simge, fiziksel şalter) ulaştırmak için gereken ortalama hareket süresi ($MT$):

$$MT = a + b \log_2\!\left(1 + \frac{D}{W}\right)$$

Parantez içindeki $\mathrm{ID} = \log_2(1 + D/W)$ terimine **Zorluk İndeksi (Index of Difficulty, bit)** denir. Ekran kenarları ve köşeleri imlecin durdurulması için sonsuz etkin genişlik ($W \to \infty$) sunduğundan, kritik kontrolleri kenarlara yerleştirmek Fitts maliyetini dramatik biçimde düşürür.

### Algısal Eşikler (Weber–Fechner) ve Bilişsel Yük

Bir görsel veya işitsel uyarandaki fark edilebilir en küçük değişiklik ($\Delta I$), mevcut uyaran şiddetiyle ($I$) orantılıdır: $\Delta I / I = k$ (**Weber Yasası**). Tasarımda kontrast oranlarının (WCAG erişilebilirlik normları), tipografik ölçeklerin ve sesli uyarıların yalnızca mutlak değerle değil, arka plan bağlamına göre tasarlanmasının nedeni budur. **Sweller'in Bilişsel Yük Kuramı** ise toplam bilişsel yükü üç bileşene ayırır: görevin doğasından gelen *içsel yük (intrinsic)*, kötü tasarımdan doğan *gereksiz yük (extraneous)* ve öğrenme/şema kurmaya yarayan *yapıcı yük (germane)*. Nöro-tasarımın birincil hedefi gereksiz yükü sıfıra yaklaştırmaktır.

### Nöro-Tasarım Ölçüm Yöntemleri Karşılaştırması

| Ölçüm Yöntemi | Ölçülen Sinyal | Bilişsel / Duygusal Gösterge | Zamansal Çözünürlük | Tipik Tasarım Çıktısı |
| :--- | :--- | :--- | :--- | :--- |
| **Göz İzleme (Eye-Tracking)** | Sabitlenme (fixation), sıçrama (saccade) | Dikkat odağı, tarama yolu, kafa karışıklığı | $60$–$1\,000\,\mathrm{Hz}$ | Isı haritası, AOI bekleme süresi |
| **Pupilometri** | Gözbebeği çapı değişimi | Bilişsel çaba ve uyarılma (ışık kontrollü) | $60$–$300\,\mathrm{Hz}$ | Görev adımı bazlı yük profili |
| **Deri İletkenliği (EDA/GSR)** | Ter bezi aktivitesi (mikrosiemens) | Otonom uyarılma (arousal) | $\sim 1$–$5\,\mathrm{s}$ gecikmeli | Stres/heyecan tepkisi (valans vermez!) |
| **Taşınabilir EEG** | Frontal/parietal bant gücü ($\theta, \alpha$) | İş yükü, yorgunluk, dikkat dalgalanması | $<10\,\mathrm{ms}$ | Deneysel arayüz kıyaslaması |
| **Davranışsal + NASA-TLX** | Süre, hata, öznel yük anketi | Nesnel etkinlik ve algılanan zorluk | Görev sonu | Temel başarı doğrulaması |

---

## 3. Kanıta Dayalı Nöro-Tasarım Döngüsü

```mermaid
flowchart LR
    A["Bilişsel Hipotez & Görev Analizi"] --> B["Prototip (A vs B Tasarım Varyantı)"]
    B --> C["Çok Modlu Ölçüm (Göz İzleme + Görev)"]
    C --> D["İstatistiksel & Biyometrik Çözümleme"]
    D --> E["Gereksiz Yükü Azaltma & Etik Denetim"]
    E -->|"Yeniden Test / İterasyon"| A
```

---

## 4. Adım Adım Çözümlü Örnek: Acil Servis İlaç Panelinde Fitts ve Hick Analizi

**Problem:** Bir hastane yazılım ekibi, acil serviste kullanılan ilaç onay ekranının iki tasarımını karşılaştırmaktadır ($a_{\mathrm{Hick}} = 200\,\mathrm{ms}, b_{\mathrm{Hick}} = 150\,\mathrm{ms/bit}$; $a_{\mathrm{Fitts}} = 100\,\mathrm{ms}, b_{\mathrm{Fitts}} = 120\,\mathrm{ms/bit}$):
- **Tasarım A (Kalabalık Düz Liste):** Ekranda aynı anda $n = 31$ eşit görünümlü düğme vardır. Hedef "Onayla" düğmesinin fare imlecinden ortalama uzaklığı $D = 420\,\mathrm{px}$ ve genişliği $W = 28\,\mathrm{px}$'dir.
- **Tasarım B (Gruplanmış Hiyerarşik Panel):** En sık kullanılan kritik işlemler $n = 3$ belirgin gruba indirilmiştir. "Onayla" düğmesi daha büyük ($W = 112\,\mathrm{px}$) ve daha yakındır ($D = 224\,\mathrm{px}$).

**Adım 1 — Hick–Hyman Karar Süresi Karşılaştırması:**
- **Tasarım A:** $RT_A = 200 + 150 \log_2(31 + 1) = 200 + 150 \log_2(32) = 200 + 150(5) = 950\,\mathrm{ms}$
- **Tasarım B:** $RT_B = 200 + 150 \log_2(3 + 1) = 200 + 150 \log_2(4) = 200 + 150(2) = 500\,\mathrm{ms}$

(Yalnızca seçenek sayısını $31$'den $3$ ana gruba indirmek zihinsel karar süresinde $450\,\mathrm{ms}$ kazanç sağlar.)

**Adım 2 — Fitts Motor Hareket Süresi Karşılaştırması:**
- **Tasarım A:** $\mathrm{ID}_A = \log_2\!\left(1 + \frac{420}{28}\right) = \log_2(1 + 15) = \log_2(16) = 4.0\,\mathrm{bit}$
  $$MT_A = 100 + 120(4.0) = 580\,\mathrm{ms}$$
- **Tasarım B:** $\mathrm{ID}_B = \log_2\!\left(1 + \frac{224}{112}\right) = \log_2(1 + 2) = \log_2(3) \approx 1.585\,\mathrm{bit}$
  $$MT_B = 100 + 120(1.585) \approx 290\,\mathrm{ms}$$

**Adım 3 — Toplam Süre ve Klinik Yorum:**
Bir eylem başına yaklaşık toplam süre (karar + hareket):
- **Tasarım A:** $950 + 580 = 1\,530\,\mathrm{ms}$ ($1.53\,\mathrm{s}$)
- **Tasarım B:** $500 + 290 = 790\,\mathrm{ms}$ ($0.79\,\mathrm{s}$)

Tasarım B eylem süresini yaklaşık **yarıya indirmiştir** ($\sim \%48$ hızlanma). Ancak gerçek bir tasarımda bu sayıların yukarıdaki görseldeki gibi bir **sabit göz izleme (eye-tracking)** cihazıyla doğrulanması şarttır; çünkü eğer kritik düğmenin yanındaki uyarı metni atlanıp yanlış ilaca hızlı basılıyorsa, hız kazancı hasta güvenliği pahasına alınmış demektir (**hız-doğruluk ödünleşimi**).

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

### Yanılgı 1: "Göz izleme ısı haritasındaki kırmızı bölge her zaman 'beğeni' veya 'başarı' gösterir"
Bir kullanıcı bir düğmeye veya başlığa $8$ saniye boyunca bakıyorsa (yüksek AOI bekleme süresi), bu durum yüksek *ilgi* göstergesi olabileceği gibi şiddetli **kafa karışıklığı ve anlaşılmazlık** göstergesi de olabilir. Göz izleme verisi mutlaka sesli düşünme (think-aloud) veya görev başarısıyla birlikte yorumlanmalıdır.

### Yanılgı 2: "Deri iletkenliğindeki (EDA) artış mutluluğu veya satın alma isteğini ölçer"
EDA/GSR yalnızca sempatik sinir sisteminin **uyarılma şiddetini (arousal)** ölçer; bu uyarılmanın olumlu (heyecan) mu yoksa olumsuz (hayal kırıklığı, stres, korku) mu olduğunu ayırt edemez.

### Yanılgı 3: "Sadeleştirmek her zaman daha az bilgi göstermek demektir"
Yüksek karmaşıklıklı uzman ekranlarında (uçuş kokpiti, yoğun bakım monitörü) kritik bilgiyi gizlemek hata riskini artırır. Hick yasası bağlamında doğru sadeleştirme veriyi *silmek* değil, anlamlı görsel gruplama (chunking) ve öncelik hiyerarşisiyle tarama entropisini azaltmaktır.

### Yanılgı 4: "İnsan beyninin önyargılarını sömürmek 'etkili nöro-tasarım'dır"
Sahte geri sayım sayaçları, kafa karıştırıcı iptal düğmeleri ve bağımlılık döngüleri (**dark patterns**) kısa vadede tıklama oranını artırabilir; ancak uzun vadede güven kaybına, düzenleyici yaptırımlara ve ciddi etik ihlallere yol açar.

---

## 6. Kademe 01 Uygulama ve Kendini Sınama Görevleri

1. **Kavram Haritası:** *Nöro-Tasarım* için Hick–Hyman yasası, Fitts yasası, Weber–Fechner, Bilişsel Yük Kuramı (içsel/gereksiz/yapıcı), sabitlenme (fixation), sıçrama (saccade), AOI, pupilometri, EDA uyarılması, hız-doğruluk ödünleşimi, dark pattern ve nöroetik kavramlarını neden-sonuç oklarıyla görselleştirin.
2. **İlk İlkeler Çözümlemesi:** Sık kullandığınız bir mobil uygulamanın ana ekranını seçip gereksiz bilişsel yük yaratan en az 3 görsel öğeyi ve Fitts yasasına göre ulaşılması zor 2 kritik kontrolü belgeleyin.
3. **Başlangıç Problemi:** Bir ekran köşesindeki menü düğmesine imleçle ulaşırken Fitts zorluk indeksinin ($\mathrm{ID}$) neden düştüğünü ve bir dokunmatik telefonda bu "sonsuz kenar" avantajının neden ortadan kalktığını açıklayın.
4. **Literatür Özeti:** Don Norman'ın *The Design of Everyday Things* kitabının ilk bölümünü veya Sweller (1988) Bilişsel Yük Kuramı makalesini okuyup 300 kelimelik eleştirel özet hazırlayın.

---

## 7. Öz Değerlendirme Soruları

1. **Hick–Hyman yasasına göre seçenek sayısı $7$'den $15$'e çıkarsa karar süresi neden iki katına değil daha az bir oranda artar?**  
   *İpucu:* $\log_2(8) = 3\,\mathrm{bit}$ ve $\log_2(16) = 4\,\mathrm{bit}$ logaritmik büyümesini açıklayın.
2. **Pupilometri (gözbebeği çapı) deneylerinde ortam ve ekran parlaklığının sıkı biçimde sabitlenmesi neden zorunludur?**  
   *İpucu:* Pupiller ışık refleksi, bilişsel yükün yarattığı küçük ($\sim 0.1$–$0.5\,\mathrm{mm}$) çap değişimlerini kolayca maskeler.
3. **Göz izleme (eye-tracking) ısı haritası tek başına bir tasarımın başarılı olduğunu kanıtlamaya neden yetmez?**  
   *İpucu:* Uzun bakış süresi ilgi/odaklanmadan veya tam tersi anlaşılmazlıktan kaynaklanabilir.
4. **Sweller'in tanımladığı üç bilişsel yük türünden hangisi doğrudan kötü arayüz tasarımının sonucudur ve sıfıra yaklaştırılmalıdır?**  
   *İpucu:* Gereksiz bilişsel yük (extraneous cognitive load).
5. **Bir web sitesindeki "Aboneliği İptal Et" düğmesinin soluk gri, "Abone Kal" düğmesinin parlak yeşil yapılması hangi etik dışı pratiğe örnektir?**  
   *İpucu:* Görsel yönlendirme / karanlık örüntü (dark pattern) ve kullanıcı özerkliğinin zedelenmesi.

---

## Kaynakça

- **D. A. Norman** — *The Design of Everyday Things* (Gözden geçirilmiş baskı, Basic Books, 2013): Zihinsel modeller, affordance ve insan odaklı tasarım kanonu.
- **K. Holmqvist et al.** — *Eye Tracking: A Comprehensive Guide to Methods and Measures* (Oxford University Press, 2011): Göz izleme metodolojisi ve metrik standartları.
- **J. Sweller** — *Cognitive load during problem solving: Effects on learning* (Cognitive Science, 1988): Bilişsel yük kuramının kurucu makalesi.
- **P. M. Fitts** — *The information capacity of the human motor system in controlling the amplitude of movement* (Journal of Experimental Psychology, 1954).
- **I. S. MacKenzie** — *Human-Computer Interaction: An Empirical Research Perspective* (Morgan Kaufmann, 2013): Deney tasarımı, Fitts/Hick yasaları ve istatistiksel doğrulama.
