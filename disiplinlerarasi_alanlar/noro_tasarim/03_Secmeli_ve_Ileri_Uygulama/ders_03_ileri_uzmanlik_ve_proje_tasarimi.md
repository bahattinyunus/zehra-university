[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Nöro-Tasarım: İleri Uzmanlık ve Proje Tasarımı
### *Nöro-Tasarım · Kademe 03 Ders ve Uygulama Modülü*

> *“Geleceği tahmin etmenin en güvenilir yolu, onu ilk ilkelerden başlayarak inşa etmektir.” — **Alan Kay***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Nöro-Tasarım** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya bilişsel, ergonomik, biyometrik ve etik kısıtlar altında uçtan uca bir araştırma ve tasarım projesi yürütmesini sağlar. Kademe 03 seviyesinde bir proje yalnızca güzel bir Figma prototipi üretmekle bitmez; önceden kayıtlı (pre-registered) bir hipotez, dengelenmiş (counterbalanced) bir deney protokolü, yeterli istatistiksel güce sahip çok modlu ölçüm ve tasarım kararlarının davranışsal kanıtla savunulmasını gerektirir.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

Nöro-tasarım pratiği son yıllarda tekil göz izleme raporlarından **bütünleşik bilişsel sistem tasarımına** evrilmiştir. Öğrenci aşağıdaki dört uzmanlaşma hattından birini seçerek başyapıt projesini kurgular:

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı | Birincil Doğrulama Metriği |
| :--- | :--- | :--- | :--- |
| **Bilişsel Mimari & Etkileşim Kuramı** | Dikkat darboğazı, karar yorgunluğu, çok adımlı görevlerde yük modelleme | Kuramsal/deneysel makale taslağı ve etkileşim modeli | Görev süresi, hata oranı, Fitts/Hick uyumu |
| **Çok Modlu Biyometrik Prototip** | Göz izleme, EEG, EDA ve davranışsal günlüklerin eşzamanlı senkronizasyonu | Açık kaynak deney/prototip ve veri analiz boru hattı | Senkron kayması ($<5\,\mathrm{ms}$), sinyal QC oranı |
| **Ölçüm, Eval & Güvenilirlik** | Arayüz veya mekân kıyaslama protokolleri, uyarlamalı dikkat benchmark'ları | Tekrarlanabilir benchmark ve değerlendirme paketi | Test-tekrar test güvenilirliği, etki büyüklüğü ($d$) |
| **Nöroetik, Politika & Yönetişim** | Dark pattern tespiti, biyometrik gizlilik ve regülatif uyumluluk | Politika, etik denetim ve tasarım risk çerçevesi | KVKK/GDPR uyumu, kullanıcı özerkliği puanı |

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Nöro-Tasarım** projelerinde tek boyutlu optimizasyon (örneğin yalnızca tıklama oranını veya tek bir biyometrik tepeyi maksimize etmek) kullanıcı güvenini ve ekolojik geçerliliği zedeler. Bunun yerine dört kısıt eş zamanlı dengelenir:

| Boyut | Temel Soru | Doğrulama Yöntemi | Tipik Başarısızlık Modu |
| :--- | :--- | :--- | :--- |
| **Performans / Etki** | Bilişsel yük düşüyor veya görev başarısı anlamlı biçimde artıyor mu? | Dengelenmiş A/B laboratuvar testi, NASA-TLX, göz izleme | Öğrenme/sıra etkisini tasarım kazancı sanmak |
| **Güvenilirlik / Risk** | Kenar durumlar (yorgun kullanıcı, stres, erişilebilirlik ihtiyacı) yönetiliyor mu? | Stres testi, FMEA, artefakt reddetme ve duyarlılık analizi | Parlaklık değişimini pupilometri sinyali sanmak |
| **Maliyet / Kaynak** | Katılımcı zamanı, sensör maliyeti, kurulum ve analiz yükü sürdürülebilir mi? | Maliyet tablosu, pilot süre ölçümü ve alternatif analizi | Gereksiz ağır sensörlerle doğal davranışı bozmak |
| **Etik / Sürdürülebilirlik** | Aydınlatılmış onam, biyometrik mahremiyet ve manipülasyondan kaçınma sağlanıyor mu? | Etik kurul onayı, veri anonimleştirme, dark pattern kontrolü | Ham biyometrik izleri gereksiz buluta yüklemek |

### Biçimsel Deney Tasarımı: Etki Büyüklüğü ve İstatistiksel Güç

İki arayüz veya mekân varyantının ($A$ ve $B$) aynı katılımcılar üzerinde sınandığı **denek içi (within-subject)** bir çalışmada, sıra etkisini gidermek için **Latince kare / dengeleme (counterbalancing)** uygulanır (katılımcıların yarısı önce $A$ sonra $B$, diğer yarısı önce $B$ sonra $A$ görür). Anlamlı tasarım farkını doğrulamak için yalnızca $p < 0.05$ yetmez; **eşleştirilmiş Cohen's $d_z$ etki büyüklüğü** ve gerekli örneklem büyüklüğü ($N$) önceden hesaplanmalıdır:

$$d_z = \frac{\bar{\Delta}}{s_{\Delta}}, \qquad N \approx \left(\frac{z_{\alpha/2} + z_\beta}{d_z}\right)^2 + \frac{z_{\alpha/2}^2}{2}$$

Burada $\bar{\Delta}$ eşleştirilmiş farkların ortalaması, $s_\Delta$ farkların standart sapması, $\alpha = 0.05$ ($z_{\alpha/2} = 1.96$) tip-I hata eşiği ve $\%80$ güç için $z_\beta = 0.84$'tür.

---

## 3. Uçtan Uca Nöro-Tasarım Proje Mimarisi

```mermaid
flowchart LR
    A["Kapsam, Etik Onay & Ön Kayıt"] --> B["Prototip A/B & Kalibrasyon"]
    B --> C["Dengelenmiş Pilot (n = 5–8)"]
    C --> D["Ana Veri Toplama & Artefakt QC"]
    D --> E["İstatistiksel Analiz (d_z, CI) & Savunma"]
    E -->|"Tasarım Revizyonu & Açık Protokol"| A
```

---

## 4. Uygulamalı Proje Geliştirme Aşamaları

1. **Kapsam, Etik ve Kısıt Belgesi (Hafta 1–2):** Problem tanımı, yanlışlanabilir hipotez, bağımlı/bağımsız değişkenler, sabit ışık/ses koşulları, etik kurul/aydınlatılmış onam metni ve kapsam dışı maddeler netleştirilir.
2. **Alternatif Tasarım İncelemesi (Hafta 3–5):** En az iki farklı bilişsel çözüm (örneğin sekmeli gruplama vs bağlamsal yan panel) Fitts/Hick tahmini ve avantaj/dezavantaj matrisiyle karşılaştırılır; sensör seçimi (neden göz izleme + NASA-TLX?) gerekçelendirilir.
3. **Pilot, Veri Toplama ve Doğrulama (Hafta 6–11):** $5$–$8$ kişilik pilotta zamanlama, parlaklık eşitleme (isoluminance) ve senkronizasyon hataları ayıklanır. Ana deney yürütülür; veri kalite eşiğinden geçmeyen gürültülü kayıtlar önceden tanımlanmış kurallarla elenir.
4. **Final Teslim ve Savunma (Hafta 12–14):** Deney protokolü, anonimleştirilmiş özet veri seti, tekrarlanabilir analiz betiği (`Python`/`R`), tasarım kılavuzu ve sınırlılıkları dürüstçe tartışan yönetici özeti jüriye sunulur.

---

## 5. Vaka Analizi: Yoğun Bakım Alarm Arayüzünde Çok Modlu Nöro-Tasarım Deneyi

**Senaryo:** Bir tasarım-mühendislik ekibi, yoğun bakım hemşirelerinin kritik alarmı (örneğin oksijen satürasyonu düşüşü) fark etme ve doğru aksiyonu başlatma performansını iyileştirmek amacıyla iki monitör arayüzünü kıyaslamaktadır:
- **Arayüz A (Mevcut):** Tüm alarmlar aynı kırmızı renkte liste halinde akar.
- **Arayüz B (Önerilen — Nöro-Tasarım):** Öncelik kodlamalı renk/şekil ayrımı, sabit uzamsal yerleşim ve gürültüsüz görsel hiyerarşi uygulanır.

**Adım 1 — Örneklem Büyüklüğü (Güç Analizi):**
Ekip, klinik açıdan anlamlı en küçük farkı orta-büyük düzeyde bir etki büyüklüğü olarak $d_z = 0.55$ belirler ($\alpha = 0.05$, güç $= \%80$, iki kuyruklu). Yaklaşık gerekli katılımcı sayısı:
$$N \approx \left(\frac{1.96 + 0.84}{0.55}\right)^2 + \frac{1.96^2}{2} = (5.09)^2 + 1.92 \approx 25.9 + 1.9 = 27.8 \implies N = 28$$
(Olası $\%15$ göz izleme kalibrasyon kaybına veya artefaktlı kayıta karşı güvenli olarak $N = 33$ katılımcı planlanır.)

**Adım 2 — Kontrol Değişkenleri ve Ölçüm Paketi:**
- **Ortam Sabitleme:** İki arayüzün ortalama ekran parlaklığı (lüminans) eşitlenir ($cd/m^2$ kalibrasyonu) ki pupilometri verisi ışıktan değil bilişsel yükten etkilensin.
- **Dengeleme:** Katılımcıların yarısı `A → B`, diğer yarısı `B → A` sırasını alır; aralarına $5$ dakikalık bilişsel dinlenme (washout) eklenir.
- **Ölçütler:** İlk sabitlenme süresi (**TTFF — Time to First Fixation**, `ms`), kritik aksiyon süresi (`s`), hatalı alarm seçimi (`%`), görev sonrası **NASA-TLX** skoru ve görev içi pupil çapı değişimi (`Δmm`).

**Adım 3 — Bulguların Yorumu (Sentez Örneği):**
Diyelim ki Arayüz B'de TTFF $1\,450\,\mathrm{ms}$'den $820\,\mathrm{ms}$'ye indi ($p < 0.001, d_z = 0.78$) ve NASA-TLX skoru $62$'den $44$'e düştü. Eğer hatalı seçim oranı da $\%9$'dan $\%2$'ye gerilemişse tasarım kazanımı **tutarlı ve çok modlu olarak doğrulanmıştır**. Buna karşılık pupil genişlemesi beklenen farkı göstermediyse bu durum dürüstçe raporlanır; seçici bulgu ayıklama (**p-hacking**) yapılmaz.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

### Yanılgı 1: "5 kullanıcı testi, biyometrik ve istatistiksel kıyaslama için de yeterlidir"
Nielsen'in "5 kullanıcı" kuralı yalnızca büyük ve bariz nitel kullanılabilirlik hatalarını keşfetmek içindir. İki arayüz arasında istatistiksel güçle fark ölçmek veya EEG/pupilometri sinyallerini güvenilir biçimde kıyaslamak çok daha büyük ($N \ge 25$–$35$) dengelenmiş örneklemler gerektirir.

### Yanılgı 2: "Ekolojik geçerliliği yok sayan yapay laboratuvar sonucu sahada aynen çalışır"
Sessiz ve karanlık bir göz izleme odasında hızla çalışan bir arayüz, gürültülü ve stresli bir acil serviste ya da güneş ışığı altındaki bir tablet ekranında çöker. Proje sonunda en azından kısıtlı bir saha veya yüksek gerçekçilikli simülasyon testi (örneğin ikincil görev/gürültü yüklemesi) eklenmelidir.

### Yanılgı 3: "Çok sayıda metrik ölçüp yalnızca p < 0.05 çıkanları raporlamak normaldir"
On beş farklı AOI ve beş farklı EEG bandını düzeltmesiz test edip yalnızca anlamlı çıkan tek metriği parlatmak **p-hacking** hatasıdır. Birincil sonuç ölçütü deney başlamadan yazılı olarak sabitlenmelidir.

---

## 7. Önerilen İleri Araç Yığını

- **Deney Tasarımı & Sunum:** `PsychoPy`, `OpenSesame`, `Lab Streaming Layer (LSL)`, `Figma`
- **Hesaplama & İstatistik:** `Python` (`scipy`, `statsmodels`, `pingouin`, `MNE-Python`), `R`, `Jupyter`, `Git`
- **Eval, Takip & Dokümantasyon:** `MLflow`/`Weights & Biases`, `pytest`, `Docker`, `OSF` (ön kayıt), `Zotero`, `LaTeX`

---

## 8. Öz Değerlendirme Soruları

1. **Denek içi (within-subject) bir nöro-tasarım deneyinde `A → B` sırasını tüm katılımcılara aynı vermek hangi sonucu bozar?**  
   *İpucu:* Öğrenme (pratik) ve yorgunluk etkileri doğrudan tasarım B ile çakışarak nedensel yorumu geçersiz kılar.
2. **Biyometrik ölçümlerde $\%15$'lik veri kaybı beklendiğinde güç analizinden çıkan $N = 28$ sayısına neden $\sim 33$ katılımcı ile başlanır?**  
   *İpucu:* Kalibrasyon başarısızlığı ve hareket artefaktı sonrası istatistiksel gücün %80'in altına düşmesini engellemek için.
3. **İki tasarımın ortalama ekran parlaklığını eşitlemek (isoluminance) özellikle hangi nöro-tasarım metriğini korur?**  
   *İpucu:* Pupilometri (gözbebeği çapı değişimi) verisini ışık refleksi karışmasından arındırmak için.
4. **Denek içi tasarımlarda "p < 0.05" dışında neden mutlaka Cohen's $d_z$ ve %95 güven aralığı raporlanır?**  
   *İpucu:* İstatistiksel anlamlılık, pratik veya klinik olarak anlamlı bir etki büyüklüğü anlamına gelmeyebilir.
5. **Birincil sonuç metriğinin deneyden önce OSF gibi bir platformda ön kayıt (pre-registration) edilmesi hangi araştırma kusurunu engeller?**  
   *İpucu:* Sonuçlara baktıktan sonra hipotez uydurma (HARKing) ve seçici raporlama (p-hacking) yanlılığını.

---

## Kaynakça

- **K. Holmqvist et al.** — *Eye Tracking: A Comprehensive Guide to Methods and Measures* (Oxford University Press, 2011).
- **I. S. MacKenzie** — *Human-Computer Interaction: An Empirical Research Perspective* (Morgan Kaufmann, 2013): Denek içi tasarım, counterbalancing ve istatistiksel analiz.
- **J. Cohen** — *Statistical Power Analysis for the Behavioral Sciences* (2. Baskı, Routledge, 1988): Etki büyüklüğü ve örneklem hesabı standardı.
- **S. G. Hart & L. E. Staveland** — *Development of NASA-TLX (Task Load Index)* (Advances in Psychology, 1988).
- **J. Sweller, P. Ayres & S. Kalyuga** — *Cognitive Load Theory* (Springer, 2011): Ölçüm yöntemleri ve tasarım ilkeleri.
