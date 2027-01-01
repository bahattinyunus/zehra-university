[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Perfüzyon Teknikleri: İleri Uzmanlık ve Proje Tasarımı
### *Perfüzyon Teknikleri · Kademe 03 Ders ve Uygulama Modülü*

> *“Sağlıkta mükemmeliyet, her ölçümün, her kaydın ve her sterilizasyon adımının kusursuz tekrarındadır.” — **Florence Nightingale***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Perfüzyon Teknikleri** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları altında uçtan uca proje tasarlamasını sağlar.

### Tarihsel ve Kavramsal Çerçeve

Perfüzyon tekniklerinde ileri uzmanlık ve proje tasarımı, kardiyopulmoner bypass (CPB) devresinin fizyolojik sınırlar içinde işletilmesini doku oksijenlenmesi, hemodilüsyon dengesi ve biyomalzeme uyumluluğu arasındaki hassas ödünleşimlerle yönetmeyi amaçlar. Kalp-akciğer makinesinin pompa debisi, oksijenatör gaz değişimi ve prime solüsyonu hacmi birbirine sıkı sıkıya bağlıdır; bir parametredeki yetersiz veya aşırı müdahale organ hipoperfüzyonu ya da ağır hemodilüsyon doğurabilir.

Tasarım doğrulama çerçevesinde öğrenci, vücut yüzey alanı (BSA) ve kardiyak indeks üzerinden hedef debiyi doğrulamayı, karışım hematokritini önceden hesaplamayı ve kan ürünü kullanımını azaltan düşük prime hacimli devre tasarımlarını kıyaslamayı öğrenir. Bu analitik disiplin, ameliyathanede saniyeler içinde alınan kritik güvenlik kararlarının fizyolojik temelini oluşturur.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Cihaz & Kalite Uzmanlığı** | Kalibrasyon, günlük IQC ve bakım koordinasyonu | Cihaz kalite kontrol dosyası |
| **Klinik Süreç & Hasta Akışı** | Randevu, hazırlık, triyaj ve çoklu birim koordinasyonu | Süreç iyileştirme kontrol listesi |
| **Enfeksiyon & İş Güvenliği** | Sterilizasyon denetimi, KKD ve radyasyon/biyolojik emniyet | Biyogüvenlik denetim raporu |
| **DGS & Lisans Geçiş Hazırlığı** | İlgili lisans programına dikey geçiş akademik temeli | DGS çalışma ve ders planı |

<!-- uaos:gorsel -->
![Dolaşım sistemi](../../../assets/lessons/circulatory_system.webp)

> **🔎 Kavram Odağı · Dolaşım sistemi** — Dolaşım sistemi veya kardiyovasküler sistem maddelerin vücuttaki dolaşımını sağlayan organ sistemidir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Dola%C5%9F%C4%B1m_sistemi)
>
> *Görsel: LadyofHats, Mariana Ruiz Villarreal · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Circulatory_System_en.svg)*
<!-- /uaos:gorsel -->

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Perfüzyon Teknikleri** projelerinde tek boyutlu optimizasyon yerine aşağıdaki dört kısıt dengelenir:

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

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Kardiyopulmoner Bypass Hedef Debisi ve Hemodilüsyon (Hct) Hesabı

Açık kalp ameliyatı öncesi erişkin bir hastada vücut ağırlığı $80\ \mathrm{kg}$, tahmini dolaşan kan hacmi $V_b = 5{,}6\ \mathrm{L}$ ($70\ \mathrm{mL/kg}$), başlangıç hematokriti $\mathrm{Hct}_0 = \%40$ ve vücut yüzey alanı $\mathrm{BSA} = 2{,}0\ \mathrm{m^2}$ olarak belirleniyor. Normotermik durumda hedeflenen kardiyak indeks $\mathrm{CI} = 2{,}4\ \mathrm{L/(dk\cdot m^2)}$ ve standart CPB devre prime hacmi $V_p = 1{,}4\ \mathrm{L}$'dir.

1. Hedef tam pompa akış hızı (debi):

$$Q = \mathrm{BSA} \times \mathrm{CI} = 2{,}0 \times 2{,}4 = 4{,}8\ \mathrm{L/dk}$$

2. Hemodilüsyon sonrası tahmini başlangıç hematokriti (prime sıvısı eritrositsiz kristaloid kabul edilirse):

$$\mathrm{Hct}_1 = \frac{V_b \times \mathrm{Hct}_0}{V_b + V_p} = \frac{5{,}6 \times 40}{5{,}6 + 1{,}4} = \frac{224}{7{,}0} = \%32{,}0$$

Bulunan $\%32{,}0$ hematokrit değeri doku oksijen taşıma kapasitesi için güvenli koridorun (genellikle $\%24\text{–}30$ üstü) içindedir. Ancak küçük vücutlu veya başlangıç $\mathrm{Hct}_0 = \%30$ olan bir hastada aynı $1{,}4\ \mathrm{L}$ prime hacmi kritik anemiyi tetikleyebileceğinden retrograd otolog priming (RAP) veya kompakt devre seçimi zorunlu hâle gelir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Sabit Prime Hacmi Her Hastaya Uygundur:** Düşük kilolu veya başlangıçta anemik hastalarda aynı prime hacmi tehlikeli derecede düşük hematokrit üretir.
2. **Yüksek Pompa Debisi Her Zaman Daha İyidir:** Aşırı akış hızı mekanik hemoliz, kanül yerinde yüksek kesme gerilmesi ve hava mikroemboli riskini artırır.
3. **Hematokrit Tek Başına Oksijenlenmeyi Gösterir:** Doku perfüzyon yeterliliği yalnız Hct ile değil; laktat, mikst venöz oksijen satürasyonu ($SvO_2$) ve idrar çıktısıyla birlikte izlenir.

---

## 6. Öz Değerlendirme Soruları

1. Aynı hastanın başlangıç hematokriti $\mathrm{Hct}_0 = \%30$ olsaydı $V_p = 1{,}4\ \mathrm{L}$ prime ile karışım $\mathrm{Hct}_1$ kaç olurdu?
   *İpucu: $\mathrm{Hct}_1 = (5{,}6 \times 30) / 7{,}0 = \%24{,}0$'e düşerek güvenlik alt sınırına iner.*
2. Vücut ağırlığı $50\ \mathrm{kg}$ ($V_b = 3{,}5\ \mathrm{L}$) olan bir hastada prime hacmi $1{,}4\ \mathrm{L}$ yerine $0{,}9\ \mathrm{L}$'ye düşürülürse hemodilüsyon neden belirgin azalır?
   *İpucu: $\mathrm{Hct}_0 = \%36$ iken karışım oranı $3{,}5/4{,}9 = 0{,}714$ ($\mathrm{Hct}=\%25{,}7$) yerine $3{,}5/4{,}4 = 0{,}795$ ($\mathrm{Hct}=\%28{,}6$) düzeyinde korunur.*
3. Hipotermi ($28\text{–}32^\circ\mathrm{C}$) uygulandığında hedef kardiyak indeks ($\mathrm{CI}$) neden düşürülebilir?
   *İpucu: Düşen sıcaklık hücresel metabolizma hızını ve oksijen tüketimini ($VO_2$) azalttığı için daha düşük debi yeterli perfüzyon sağlar.*

---

## 7. Önerilen İleri Araç Yığını

- **Kayıt & Eğitim:** `Anki`, `WHO ICD-11 Tarayıcı`, `HBYS Eğitim Demoları`
- **Güvenlik & Kalite:** `SKS Kontrol Listeleri`, `Excel/Sheets (IQC grafikleri)`
- **Dokümantasyon:** `Google Docs/LibreOffice`, `Markdown`
