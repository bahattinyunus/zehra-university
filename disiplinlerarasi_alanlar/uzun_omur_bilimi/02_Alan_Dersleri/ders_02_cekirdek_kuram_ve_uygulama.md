[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# ⚙️ Uzun Ömür Bilimi (Longevity): Çekirdek Kuram ve Uygulama
### *Uzun Ömür Bilimi (Longevity) · Kademe 02 Ders ve Uygulama Modülü*

> *“Yaşam, moleküler bilginin termodinamik ve evrimsel zaman içinde ustaca orkestrasyonudur.” — **Francis Crick***

Moleküler genetik, analitik kimya, farmakokinetik, biyoinformatik, epigenetik saat modellemesi ve kalite-düzenleme standartlarını bütünleştirir. Bu modül, **Uzun Ömür Bilimi (Longevity)** bölümünün zorunlu alan omurgasını 14 haftalık yapılandırılmış ders, deneysel protokol ve teslimat planıyla sunar. Kademe 01'deki aksiyomatik zemin üzerine kurulan bu seviye; öğrencinin yalnızca literatürdeki yaşlanma yolaklarını tanımasını değil, bu yolakları laboratuvar ölçüm yöntemleri, Python tabanlı sayısal PK/PD simülasyonları ve uluslararası düzenleyici gereksinimlerle uçtan uca bağlamasını hedefler.

---

## 1. Kavramsal Omurga: Geroscience Hipotezinden Deneysel Doğrulamaya

*Geroscience* hipotezi, kardiyovasküler hastalıklar, tip 2 diyabet, nörodejeneratif bozukluklar ve kanser gibi ileri yaş patolojilerinin birbirinden bağımsız organ arızaları değil, ortak biyolojik yaşlanma mekanizmalarının farklı dokulardaki tezahürleri olduğunu öne sürer. Bu nedenle çekirdek kuram; tek bir hastalık belirtisini bastırmak yerine **mTORC1**, **AMPK**, **sirtuinler (SIRT1–7)**, **insülin/IGF-1 sinyali** ve **hücresel yaşlanma (p16^INK4a / p21^CIP1)** gibi üst düzey regülatör düğümlerini ölçmeyi ve modüle etmeyi öğretir.

Ölçüm tarafında kronolojik yaşın yetersiz kalması, **biyolojik yaş saatlerinin** (*epigenetic clocks*) geliştirilmesini doğurmuştur. Birinci nesil saatler (Horvath, Hannum) kronolojik yaşı CpG adacıklarındaki metilasyon desenlerinden tahmin ederken, ikinci ve üçüncü nesil modeller (PhenoAge, GrimAge, DunedinPACE) doğrudan ölüm riski, inflamasyon göstergeleri ve boylamsal yaşlanma hızını kestirmeye odaklanır. Çekirdek laboratuvar ve veri analizi çalışmalarında her biyobelirteç iddiası mutlaka analitik geçerlilik (kesinlik, doğruluk, doğrusallık), klinik geçerlilik ve yeniden üretilebilirlik kriterlerinden geçirilmelidir.

---

## 2. 14 Haftalık Çekirdek Müfredat Planı

| Hafta | Ana Konu Başlığı | Biçimsel Kavramlar ve Yöntemler | Uygulama / Laboratuvar Çıktısı |
| :---: | :--- | :--- | :--- |
| 1–2 | Biyomoleküller, Tamponlar ve Biyogüvenlik | Proteinler, nükleik asitler, NAD⁺/NADH redoks dengesi, pipetleme | Tampon, pH ve molarite hesap dosyası |
| 3–4 | Hücre Yaşlanması ve Genetik Yolaklar | Telomer ölçümü, p16/p21 yolağı, SASP, otfaji ve mitofaji | qPCR / jel elektroforez deney planı |
| 5–6 | Analitik Yöntemler ve Enstrümantasyon | HPLC, UV-Vis, kütle spektrometrisi (LC-MS/MS), ELISA | Kalibrasyon eğrisi ve LOD/LOQ raporu |
| 7–8 | Farmakoloji ve Geroprotektif Mekanizmalar | mTOR/AMPK, senolitikler, ADME, enzim kinetiği, aralık dozlaması | Doz-yanıt ve terapötik pencere analizi |
| 9–10 | Genomik, Epigenetik Saatler ve Çoklu-Omik | RNA-seq hizalama, diferansiyel ekspresyon, CpG metilasyon skoru | Yeniden üretilebilir RNA-seq/saat hattı |
| 11–12 | Formülasyon, Nanotaşıyıcılar ve Biyoproses | Lipozomlar, LNP, doku hedefli salım, hızlandırılmış stabilite | Preformülasyon tasarım dosyası |
| 13–14 | Düzenleyici Bilim, GLP/GMP ve Biyoetik | Klinik fazlar (I–IV), bileşik sonlanım noktaları (TAME modeli) | Kalite, etik ve ruhsat yol haritası |

---

## 3. Çekirdek Süreç ve Sistem Mimarisi

```mermaid
flowchart LR
    A["Hedef Keşfi & Omik Analiz"] --> B["Moleküler Tasarım / Tarama"]
    B --> C["In-Vitro / Analitik Validasyon"]
    C --> D["Formülasyon & PK/PD Modeli"]
    D --> E["Preklinik & Klinik Fazlar"]
    E -->|"Ruhsat & Farmakovijilans"| A
```

---

## 4. Çalıştırılabilir Python Laboratuvarı: Michaelis–Menten, Çoklu Doz PK ve Biyolojik Risk Simülasyonu

Aşağıdaki betik, bir enzim kinetiği hesabını tek bölmeli plazma profili ve tekrarlı dozlama birikim oranıyla ($R_{\text{acc}}$) birleştirir. Böylece hem sürekli maruziyetin toksisite sınırını hem de aralıklı (*intermittent*) geroprotektif dozlamanın kararlı durum derişimini hızlıca karşılaştırabilirsiniz.

```python
import math

def mm_velocity(s: float, vmax: float, km: float) -> float:
    return (vmax * s) / (km + s)

def pk_conc(dose_mg: float, vd_l: float, ke_per_h: float, t_h: float) -> float:
    return (dose_mg / vd_l) * math.exp(-ke_per_h * t_h)

def accumulation_ratio(ke_per_h: float, tau_h: float) -> float:
    return 1.0 / (1.0 - math.exp(-ke_per_h * tau_h))

def css_peak_trough(dose_mg: float, vd_l: float, ke_per_h: float, tau_h: float):
    r_acc = accumulation_ratio(ke_per_h, tau_h)
    c_peak = (dose_mg / vd_l) * r_acc
    c_trough = c_peak * math.exp(-ke_per_h * tau_h)
    return r_acc, c_peak, c_trough

if __name__ == "__main__":
    print(f"V([S]=Km): {mm_velocity(5.0, 100.0, 5.0):.1f} umol/min")
    ke = 0.12
    t_half = math.log(2) / ke
    print(f"Yari omur t1/2: {t_half:.2f} saat | t=6s derisim: {pk_conc(500, 40, ke, 6):.2f} mg/L")
    for tau in (12.0, 24.0):
        r_acc, c_max, c_min = css_peak_trough(500, 40, ke, tau)
        print(f"tau={tau:.0f}s -> R_acc={r_acc:.2f}, Css_max={c_max:.2f} mg/L, Css_min={c_min:.2f} mg/L")
```

---

## 5. Adım Adım Çalışılmış Laboratuvar Vakası: Aralıklı mTOR İnhibisyonu Doz Planlaması

Haftada tek doz (aralıklı) verilen bir mTORC1 modülatör adayı ile günlük sürekli verilen aynı adayın plazma vadi (*trough*) derişimini kıyaslayalım. Adayın dağılım hacmi $V_d = 40\text{ L}$ ve eliminasyon hız sabiti $k_e = 0.12\text{ saat}^{-1}$ ($t_{1/2} = 5.78\text{ saat}$) olsun.

1. **Adım 1 — Günlük Dozlama ($\tau = 24\text{ saat}$):** Birikim oranı $R_{\text{acc}} = 1 / (1 - e^{-0.12 \times 24}) = 1 / (1 - 0.0561) \approx 1.06$. Kararlı durum zirvesi $C_{\text{ss,max}} = (500/40) \times 1.06 = 13.24\text{ mg/L}$ iken vadi derişimi $C_{\text{ss,min}} = 13.24 \times 0.0561 = 0.74\text{ mg/L}$ olur.
2. **Adım 2 — Sık Dozlama Riski ($\tau = 12\text{ saat}$):** Bu kez $e^{-1.44} = 0.2369$ olduğundan $R_{\text{acc}} \approx 1.31$; vadi derişimi $3.88\text{ mg/L}$ seviyesine fırlar. Sürekli yüksek vadi derişimi, hedef dışı mTORC2 inhibisyonuna bağlı insülin direnci ve dislipidemi riskini artırabilir.
3. **Adım 3 — Yorumlama ve Analitik İzlem:** Aralıklı protokolün mTORC1/mTORC2 seçicilik penceresini koruduğunu göstermek için HPLC veya LC-MS/MS yöntemiyle en az beş zaman noktasında ($t = 0.5, 2, 6, 12, 24\text{ s}$) plazma örneklemesi planlanır; alt tayin sınırı (**LOQ**) beklenen vadi derişiminin en az onda biri ($<0.07\text{ mg/L}$) seçilir.

---

## 6. Çekirdek Değerlendirme Ağırlıkları

| Bileşen | Ağırlık | Beklenen Kanıt |
| :--- | :---: | :--- |
| **Biyokimya ve Moleküler Temeller** | %30 | Biyomoleküller, gen ifadesi, hücresel yaşlanma ve enzim kinetiği. |
| **Analitik ve Formülasyon** | %25 | HPLC/MS validasyonu, LOD/LOQ hesapları ve hedefli taşıyıcı sistemler. |
| **PK/PD ve Farmakoloji** | %25 | ADME, yarı ömür, aralıklı dozlama ve terapötik pencere güvenliği. |
| **Kalite, Biyoetik ve Düzenleme** | %20 | GLP/GMP, ICH kılavuzları ve klinik faz sonlanım tasarımı. |

---

## 7. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **Yanılgı 1 — “Daha yüksek doz her zaman daha güçlü geroprotektif etki yaratır.”** Uzun ömür farmakolojisinde pek çok yolak U-şekilli veya hormetik doz-yanıt eğrisi sergiler; düşük/aralıklı dozlar onarımı tetiklerken aşırı doz immün baskılama ve metabolik bozulma doğurur.
- **Yanılgı 2 — “LC-MS/MS kalibrasyon eğrisinde $R^2 > 0.99$ olması analitik doğrulama için yeterlidir.”** Düşük derişimlerde bağıl sapma (%RE) kontrol edilmeden, matris etkisi ve geri kazanım (*recovery*) ölçülmeden yalnızca determinasyon katsayısına güvenmek hatalı PK hesaplarına yol açar.
- **Yanılgı 3 — “RNA-seq'te ifade artışı protein aktivitesinin arttığını kesin olarak kanıtlar.”** mRNA düzeyi; çeviri hızı, post-translasyonel modifikasyonlar (ör. fosforilasyon, asetilasyon) ve ubikitin-proteazom yıkımı nedeniyle aktif protein düzeyinden belirgin biçimde sapabilir.
- **Yanılgı 4 — “Bireysel tek noktalı kan testiyle yaşlanma hızı güvenilir biçimde ölçülebilir.”** Günlük sirkadiyen ritim, akut enfeksiyon, uyku ve beslenme durumu biyobelirteçlerde yüksek gürültü yaratır; anlamlı eğilim için standartlaştırılmış boylamsal tekrar ölçümler zorunludur.

---

## 8. Öz Değerlendirme Soruları

1. **Hormesis ve Dozlama:** Bir mTOR modülatörünün sürekli yüksek doz yerine aralıklı verilmesinin hücresel fizyoloji açısından temel avantajını açıklayınız. *(İpucu: mTORC1 ile mTORC2 komplekslerinin inhibisyon kinetiklerini kıyaslayın.)*
2. **Epigenetik Saatler:** Birinci nesil kronolojik yaş saatleri ile üçüncü nesil pace-of-aging saatleri arasındaki tasarım hedefi farkını belirtiniz. *(İpucu: Eğitim hedef değişkeninin takvim yaşı mı yoksa mortalite/fizyolojik değişim hızı mı olduğunu vurgulayın.)*
3. **Analitik Validasyon:** Plazma örneklerinde alt tayin sınırının (LOQ) beklenen vadi derişiminin ($C_{\text{min}}$) üzerinde kalması farmakokinetik modeli nasıl bozar? *(İpucu: Eliminasyon fazı eğiminin ve yarı ömrün hatalı tahminine odaklanın.)*
4. **Tek Bölmeli Model Kısıtı:** Bir bileşiğin yağ dokusuna yavaş dağılıp oradan geri salınması durumunda tek bölmeli PK denklemi hangi sistematik hatayı üretir? *(İpucu: Dağılım ve eliminasyon fazları ayrımını, iki bölmeli modeli düşünün.)*
5. **Klinik Sonlanım Noktası:** Sağlıklı bireylerde yürütülecek bir yaşlanma karşıtı Faz III çalışmasında "tüm nedenlere bağlı ölüm" yerine neden bileşik sonlanım noktaları tercih edilir? *(İpucu: Örneklem büyüklüğü, takip süresi ve bütçe kısıtlarını değerlendirin.)*

---

## Kaynakça

- Nelson, D. L., & Cox, M. M. (2021). *Lehninger Principles of Biochemistry* (8th ed.). Macmillan Learning.
- Alberts, B. et al. (2022). *Molecular Biology of the Cell* (7th ed.). W. W. Norton.
- Aulton, M. E., & Taylor, K. M. G. (2017). *Aulton's Pharmaceutics* (5th ed.). Elsevier.
- Brunton, L. L., & Knollmann, B. C. (2023). *Goodman & Gilman's Pharmacology* (14th ed.). McGraw-Hill.
- Horvath, S., & Raj, K. (2018). DNA methylation-based biomarkers and the epigenetic clock theory of ageing. *Nature Reviews Genetics*, 19(6), 371–384.
- Barzilai, N., Crandall, J. P., Kritchevsky, S. B., & Espeland, M. A. (2016). Metformin as a tool to target aging. *Cell Metabolism*, 23(6), 1060–1065.
