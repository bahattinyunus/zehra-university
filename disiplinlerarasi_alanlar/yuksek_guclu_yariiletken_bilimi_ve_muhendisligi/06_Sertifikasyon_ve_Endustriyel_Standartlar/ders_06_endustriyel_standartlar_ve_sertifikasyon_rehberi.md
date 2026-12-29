[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Yüksek Güçlü Yarıiletken Bilimi ve Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Yüksek Güçlü Yarıiletken Bilimi ve Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Geniş bant aralıklı (SiC/GaN) güç yarıiletkenlerinde gerçek devrim, laboratuvar verimliliği değil; milyonlarca termal çevrim ve kilovolt gerilim altında sıfır arızalı güvenilirlik sertifikasıdır.”*

Bu modül, **Yüksek Güçlü Yarıiletken Bilimi ve Mühendisliği** (Si IGBT, SiC MOSFET, GaN HEMT, epitaksi, paketleme ve yüksek gerilim yalıtım tasarımı) birikimini küresel JEDEC, otomotiv AEC-Q101, demiryolu/endüstriyel IEC güvenilirlik ve EMC standartlarıyla buluşturur.

---

## 1. Küresel Güç Yarıiletkenleri Standart ve Kalifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Ayrık Güç Elemanı Kalifikasyonu** | **AEC-Q101** | Automotive Electronics Council | Otomotiv Si/SiC/GaN diyot ve MOSFET için stres testi (HTRB, HTGB, TC, PC). |
| **Güç Modülü Güvenilirliği** | **AQG 324** | ECPE (Avrupa) | EV çekiş inverteri SiC/IGBT güç modüllerinde dinamik ve güç çevrimi (PC) testi. |
| **SiC / GaN Özel Testleri** | **JEDEC JEP180 & JEP184** | JEDEC | GaN dinamik $R_{DS(on)}$ ve SiC eşik gerilimi ($V_{th}$) sürüklenmesi değerlendirmesi. |
| **Güvenilirlik ve Hızlandırılmış Test** | **JEDEC JESD47 & JESD22** | JEDEC | Yüksek sıcaklık ters öngerilim (HTRB), nem/basınç (HAST/THB) ve ESD (HBM/CDM). |
| **Yalıtım ve Havayolu Mesafesi** | **IEC 60664-1 & UL 1577** | IEC / UL | Yüksek gerilim PCB ve paket tasarımlarında *clearance* / *creepage* ve izolasyon. |
| **Güç Dönüştürücü Güvenliği** | **IEC 62477-1 & IEC 61800-5-1** | IEC | Orta/alçak gerilim güç elektroniği sistemlerinde şok ve ark koruması. |
| **Otomotiv Fonksiyonel Güvenlik** | **ISO 26262 (ASIL C/D)** | ISO | Sürücü devresi (gate driver) desatürasyon koruması ve güvenli durum geçişi. |
| **EMC / EMI Sınırları** | **CISPR 25 (Otomotiv) & CISPR 11** | IEC | Yüksek $dv/dt$ anahtarlamada yayılan ve iletilen gürültü uyumluluğu. |

---

## 2. Sertifikasyon Hazırlık ve Güvenilirlik Test Odak Alanları

1. **SiC/GaN Fiziksel Kısıtları ve Karakterizasyon (%30):** Çift darbe testi (DPT) ile $E_{\text{on}}/E_{\text{off}}$ anahtarlama kayıpları, ters toparlanma ($Q_{rr}$), Miller kapasitansı kaynaklı sahte iletime geçme (*parasitic turn-on*) ve $dv/dt$ bağışıklığı.
2. **Termal Yönetim ve Paket Ömrü (%25):** Geçici termal empedans ($Z_{th,jc}$), gümüş sinterleme vs lehim arayüzü, bakır tel bağlama (wire-bond) yerine klip/planar yapı ve $\Delta T_j$ güç çevrimi ömür modelleri (Coffin–Manson / Bayerer).
3. **Kalifikasyon Stres Testleri (%25):** HTRB ($T_{j,\max}$, %80–100 $V_{BR}$, 1.000 saat), HTGB (pozitif/negatif kapı öngerilimi) ve kısa devre dayanım süresi ($t_{sc}$: SiC için tipik 2–3 $\mu\text{s}$).
4. **Yalıtım Koordinasyonu ve EMC (%20):** 800 V EV mimarisinde kirlilik derecesi (PD2), malzeme grubu (CTI ≥ 600), kısmi deşarj (PD) eşiği ve aktif kapı sürme ile $dv/dt$ şekillendirme.

---

## 3. Çözümlü Mühendislik Vakası: 1200 V SiC MOSFET Kayıp ve Eklem Sıcaklığı ($T_j$) Doğrulaması

**Senaryo:** 800 V DC baralı bir EV inverter faz bacağında 1200 V sınıfı bir SiC MOSFET modülü anahtarlama frekansı $f_{sw} = 20\ \text{kHz}$ ile çalışmaktadır. Görev oranında etkin drain akımı $I_{D,\text{rms}} = 120\ \text{A}$, $T_j = 150\ ^\circ\text{C}$'de iletim direnci $R_{DS(on)} = 12\ \text{m}\Omega$, bir anahtarlama çevrimindeki toplam kayıp enerjisi $E_{sw} = E_{\text{on}} + E_{\text{off}} = 3{,}8\ \text{mJ}$'dür. Eklem-soğutucu arası toplam termal direnç $R_{th,j-c} + R_{th,c-s} = 0{,}28\ ^\circ\text{C/W}$ ve soğutucu sıvı sıcaklığı $T_{\text{coolant}} = 65\ ^\circ\text{C}$ olarak verilmiştir. Modül için maksimum güvenli çalışma sınırı $T_{j,\max} = 175\ ^\circ\text{C}$'dir (AQG 324 tasarım marjı en az 15 °C istenmektedir).

**Çözüm:**

1. **İletim ve Anahtarlama Güç Kayıpları:**
   $$P_{\text{cond}} = I_{D,\text{rms}}^2 \cdot R_{DS(on)} = 120^2 \times 0{,}012 = 14\,400 \times 0{,}012 = \mathbf{172{,}8\ \text{W}}$$
   $$P_{sw} = (E_{\text{on}} + E_{\text{off}}) \cdot f_{sw} = (3{,}8 \times 10^{-3}\ \text{J}) \times 20\,000\ \text{Hz} = \mathbf{76{,}0\ \text{W}}$$
   $$P_{\text{toplam}} = 172{,}8 + 76{,}0 = \mathbf{248{,}8\ \text{W}}$$

2. **Kararlı Hal Eklem Sıcaklığı ($T_j$):**
   $$T_j = T_{\text{coolant}} + P_{\text{toplam}} \cdot (R_{th,j-c} + R_{th,c-s})$$
   $$T_j = 65 + 248{,}8 \times 0{,}28 = 65 + 69{,}66 = \mathbf{134{,}7\ ^\circ\text{C}}$$

3. **Güvenlik Marjı ve Sertifikasyon Kontrolü:**
   - Mevcut marj: $175 - 134{,}7 = \mathbf{40{,}3\ ^\circ\text{C}} > 15\ ^\circ\text{C}$ (termi̇k olarak **UYGUN**).
   - Eğer $R_{DS(on)}$ negatif değil pozitif sıcaklık katsayılı olduğundan $T_j$ daha yüksek çıksaydı iteratif termal-elektrik çözüm gerekecekti. Ayrıca kısa devre anında 2–3 $\mu\text{s}$ içinde kapı sürücüsünün desatürasyon korumasının devreye girdiği ISO 26262 testinde doğrulanmalıdır.

---

## 4. Profesyonel Portfolyo Kontrol Listesi ve Kariyer Merdiveni

- [ ] **DPT (Double Pulse Test) Karakterizasyon Raporu:** Osiloskop deskew ayarı, $E_{\text{on}}/E_{\text{off}}$ eğrileri ve parazitik endüktans analizi.
- [ ] **IEC 60664-1 İzolasyon ve Creepage Föyü:** 800 V DC barası için temel/güçlendirilmiş yalıtım mesafeleri hesabı.
- [ ] **AEC-Q101 / AQG 324 Kalifikasyon Matrisi:** Örneklem büyüklüğü, LTPD/başarısızlık kriterleri ve hızlandırılmış ömür modeli.
- [ ] **EMC Filtre ve Layout Tasarımı:** Kelvin source bağlantılı, düşük döngü endüktanslı PCB ve CISPR 25 spektrum tahmini.

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Güç Elektroniği / Test Mühendisi | DPT ölçümü, HTRB/HTGB test takibi ve termal veri analizi. |
| **Kıdemli (L5)** | Senior SiC/GaN Reliability Engineer | Paketleme doğrulama, arıza analizi (FA: SEM/EDX/CSAM) ve kapı sürücü tasarımı. |
| **Kurmay (L6)** | Lead Power Systems Architect | AQG 324/ISO 26262 sertifikasyon liderliği ve modül-inverter eş-tasarımı. |
| **Başmimar (L7+)** | Principal Semiconductor Fellow | Yeni nesil geniş bant aralıklı (Ga₂O₃, elmas, SiC/GaN) platform stratejisi. |

---

## 5. Öz-Değerlendirme Soruları

1. Geleneksel Si IGBT'lerden SiC MOSFET'lere geçişte anahtarlama frekansının artırılması pasif elemanları küçültürken CISPR 25 ve motor sargı yalıtımı açısından hangi yeni problemleri ortaya çıkarır?
2. AEC-Q101 ile AQG 324 arasındaki temel kapsam farkı nedir? Yüksek güçlü EV çekiş modüllerinde neden AQG 324 özellikle tercih edilir?
3. Yukarıdaki mühendislik vakasında soğutma suyu sıcaklığı 65 °C yerine 85 °C'ye yükselir ve frekans 40 kHz'e çıkarsa ($R_{DS(on)}$ sabit varsayılarak) yeni $T_j$ değeri kaç °C olur ve 15 °C tasarım marjını korur mu?
4. GaN HEMT elemanlarında görülen "dinamik $R_{DS(on)}$ artışı" (akım çökmesi / *current collapse*) olgusu JEDEC JEP180 kapsamında nasıl ölçülür?
5. SiC MOSFET'lerin kısa devre dayanım süresinin ($t_{sc}$) Si IGBT'lere göre çok daha kısa olması (2–3 $\mu\text{s}$ vs 8–10 $\mu\text{s}$) kapı sürücüsü tasarımında hangi koruma devresini zorunlu kılar?

---

## Kaynakça

1. ECPE. (2021). *AQG 324: Qualification of Power Modules for Use in Power Electronics Converter Units in Motor Vehicles*.
2. AEC. (2021). *AEC-Q101 Rev. E: Failure Mechanism Based Stress Test Qualification for Discrete Semiconductors in Automotive Applications*.
3. JEDEC. (2020–2022). *JEP180 (GaN Power Devices)*, *JEP184 (SiC Power Devices)*, & *JESD47*.
4. IEC. (2020). *IEC 60664-1: Insulation coordination for equipment within low-voltage supply systems*.
5. ISO. (2018). *ISO 26262: Road vehicles – Functional safety*.
6. Baliga, B. J. (2019). *Fundamentals of Power Semiconductor Devices* (2nd ed.). Springer.
