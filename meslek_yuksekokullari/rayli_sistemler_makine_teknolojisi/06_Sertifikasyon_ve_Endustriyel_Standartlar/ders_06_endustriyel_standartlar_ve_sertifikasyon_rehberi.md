[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Raylı Sistemler Makine Teknolojisi: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Raylı Sistemler Makine Teknolojisi · Kademe 06 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **Raylı Sistemler Makine Teknolojisi** ön lisans birikimini çeken ve çekilen araçların mekanik tasarımı, bojiler, tekerlek takımları, fren sistemleri, kaynaklı imalat ve tahribatsız muayene (NDT) alanlarındaki küresel endüstri standartlarına taşır. Bir demiryolu aracında meydana gelen eksen çatlağı, fren balatası aşırı aşınması veya kaynak hatası doğrudan raydan çıkma (derayman) riski doğurduğu için bu sektör en sıkı uluslararası belgelendirme rejimlerinden birine tabidir.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum / Otorite | Kapsam, Yenileme ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Kaynaklı İmalat Kalitesi** | **EN 15085-1…5 (CL1–CL4)** | CEN / DVS / TSE | Demiryolu araçları ve bileşenlerinin kaynaklı imalatı, bakım ve onarımı; seviye CL1 güvenlik kritik parçaları kapsar. |
| **Tahribatsız Muayene (NDT)** | **TS EN ISO 9712 (UT/MT/PT/VT)** | ISO / TÜRKAK | Aks, tekerlek çemberi ve boji gövdesinde çatlak tespiti; Seviye 1–2–3 sertifikasyon (5 yılda bir yenileme). |
| **Araç Bakım Sertifikasyonu** | **ECM (AB 2019/779)** | ERA / UAB | Bakımdan Sorumlu Kuruluş (Entity in Charge of Maintenance) yükümlülükleri ve bakım dosya izlenebilirliği. |
| **Tekerlek Takımı & Boji** | **EN 13260 / EN 13261 / EN 13749** | CEN | Tekerlek takımı boyutsal toleransları, aks malzeme/yorulma şartları ve boji gövdesi yapısal testleri. |
| **Fren & Pnömatik Sistemler** | **EN 14198 / UIC 540–547** | CEN / UIC | Demiryolu hava fren sistemleri, kaçak testi, dağıtıcı valf kalibrasyonu ve fren pabucu performansı. |
| **Karşılıklı İşletilebilirlik** | **ERA TSI LOC&PAS / TSI WAG** | ERA | Lokomotif, yolcu ve yük vagonları için mekanik arayüz, tampon, darbe emici ve yangın güvenliği (EN 45545). |
| **Kalite & Ölçüm** | **ISO/TS 22163 (IRIS) / ISO 9001** | UNIFE / ISO | Demiryolu tedarik zinciri kalite standardı ve kalibre edilmiş ölçüm cihazı (profilometre, tork anahtarı) takibi. |
| **İSG & Kaldırma Ekipmanları** | **6331 Sayılı Kanun / ISO 45001** | ÇSGB / ISO | Kriko senkronizasyonu, vinçle boji kaldırma, basınçlı hava güvenliği ve LOTO prosedürleri. |

---

## 2. Sertifikasyon ve Sınav Hazırlık Planı

1. **Teknik Resim, Tolerans ve Malzeme (%20):** ISO 128 çizim kuralları, GD&T (şekil-konum toleransları), aks/tekerlek çelikleri (EA1N, EA4T, ER7) ve ısıl işlem bilgisi.
2. **Kaynak ve Tahribatsız Muayene (%25):** EN 15085 sınıflandırması (CL1–CL3), WPS/WPQR okuma, manyetik parçacık (MT) ve ultrasonik (UT) aks muayenesi esasları.
3. **Boji, Tekerlek Profili ve Fren (%30):** Tekerlek konikliği, buden (flange) kalınlığı/yüksekliği ($S_d$, $S_h$, $q_R$), fren silindiri basınç testi ve pnömatik şema okuma.
4. **ECM Bakım Yönetimi ve İSG (%25):** Bakım kademeleri (R1–R2–R3 / IS–A–B), tork kontrolü, krikolama güvenliği ve ölçüm kayıt izlenebilirliği.

---

## 3. Çözümlü Uygulamalı Vaka: Tekerlek Profili Aşınma Kontrolü ve Fren Kuvveti Hesabı

**Senaryo:** Bakım atölyesinde bir yolcu vagonunun tekerlek takımı ve disk fren sistemi EN 13260 ve EN 15313 bakım limitleri kapsamında kontrol edilmektedir.
- **Veri A (Tekerlek Ölçümü):** Nominal tekerlek çapı $D = 920\text{ mm}$ olan tekerleğin profil ölçümünde buden kalınlığı $S_d = 28,4\text{ mm}$, buden yüksekliği $S_h = 33,2\text{ mm}$ ve $q_R = 7,1\text{ mm}$ ölçülmüştür. İşletme limitleri: $S_{d,\min} = 27,5\text{ mm}$, $S_{h,\max} = 36,0\text{ mm}$, $q_{R,\min} = 6,5\text{ mm}$’dir.
- **Veri B (Pnömatik Disk Fren):** Acil frenlemede fren silindirine $p = 3,8\text{ bar}$ ($3,8 \times 10^5\text{ Pa}$) basınç uygulanmakta olup etkin piston alanı $A = 0,049\text{ m}^2$, mekanik kaldıraç oranı $\eta_k = 2,2$, mekanik verim $\eta = 0,92$ ve disk-balata sürtünme katsayısı $\mu = 0,35$’tir.

**Çözüm:**
1. **Profil Limit Karşılaştırması:**
   - $S_d = 28,4 \ge 27,5\text{ mm}$ (uygun, aşınma payı $0,9\text{ mm}$)
   - $S_h = 33,2 \le 36,0\text{ mm}$ (uygun, kalan pay $2,8\text{ mm}$)
   - $q_R = 7,1 \ge 6,5\text{ mm}$ (uygun, kalan pay $0,6\text{ mm}$)
   Tüm parametreler sınır içindedir; ancak $q_R$ değeri limite yaklaştığı için bir sonraki bakım periyodunda torna (profil düzeltme) iş emri planlanmalıdır.
2. **Normal Bastırma Kuvveti ($F_N$) ve Frenleme Teğetsel Kuvveti ($F_f$):**
   $$F_N = p \cdot A \cdot \eta_k \cdot \eta = (3,8 \times 10^5) \times 0,049 \times 2,2 \times 0,92 \approx 37.687\text{ N}$$
   $$F_f = \mu \cdot F_N = 0,35 \times 37.687 \approx 13.190\text{ N} \approx 13,19\text{ kN}$$
   Disk üzerindeki tek bir kaliper grubunun ürettiği teğetsel kuvvet $13,19\text{ kN}$ olarak doğrulanmıştır.

---

## 4. Profesyonel Portfolyo Kontrol Listesi

- [ ] **Tekerlek Profili Ölçüm Föyü:** En az 4 aks için $D$, $S_d$, $S_h$ ve $q_R$ kayıtlarını ve torna kararını içeren rapor.
- [ ] **Kaynak Kalite Dosyası Örneği:** EN 15085-2’ye göre CL sınıflandırması yapılmış WPS ve görsel muayene (VT) formu.
- [ ] **Pnömatik Fren Şeması:** Ana hava deposu, dağıtıcı valf, fren silindiri ve röle valf akışını gösteren çizim.
- [ ] **NDT Uygulama Özeti:** Aks üzerinde ultrasonik (UT) ve manyetik parçacık (MT) test hazırlık kontrol listesi.
- [ ] **Tork & Kalibrasyon Takip Tablosu:** Kritik civata bağlantıları (aks kutusu, fren diski) için sıkma değerleri ve cihaz kalibrasyon tarihleri.

---

## 5. Raylı Sistemler Makine Teknolojisi Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (0–2 yıl)** | Araç Bakım / Mekanik Teknikeri | Periyodik yağlama, balata değişimi, tekerlek ölçümü ve iş emri kaydı. |
| **Deneyimli (2–5 yıl)** | NDT Teknikeri (Seviye 2) / Fren Test Uzmanı | UT/MT çatlak muayenesi, boji revizyonu ve pnömatik kaçak testi. |
| **Lider (5+ yıl)** | Atölye / Revizyon Şefi / ECM Kalite Sorumlusu | EN 15085 ve IRIS denetimleri, tekerlek torna planlaması ve ekip koordinasyonu. |
| **DGS / İleri Kariyer** | Makine Mühendisi / Kaynak Mühendisi (IWE) | DGS ile lisans tamamlama; araç tasarımı, yapısal analiz ve homologasyon liderliği. |

---

## 6. Öz Değerlendirme Soruları

1. **EN 15085** standardındaki **CL1, CL2 ve CL3** kaynak sınıflandırma düzeylerini güvenlik etkisi açısından birer araç bileşeni örneğiyle açıklayınız.
2. Tekerlek profili ölçümünde **$q_R$** değerinin alt sınırın altına düşmesi işletme güvenliği açısından hangi doğrudan tehlikeyi doğurur?
3. **ECM (Bakımdan Sorumlu Kuruluş)** yönetmeliğinin demiryolu yük vagonu işletmecilerine getirdiği dört temel fonksiyon nelerdir?
4. **TS EN ISO 9712** kapsamında aks muayenesinde ultrasonik (UT) testin tek başına görsel muayeneye (VT) göre sağladığı avantajı açıklayınız.
5. Fren silindiri basıncı $4,0\text{ bar}$, etkin alan $0,045\text{ m}^2$, kaldıraç oranı $2,0$, mekanik verim $0,90$ ve sürtünme katsayısı $0,32$ ise disk üzerindeki teğetsel fren kuvvetini ($F_f$) hesaplayınız.

---

## Kaynakça

- CEN. *EN 15085-1…5: Railway Applications — Welding of Railway Vehicles and Components*.
- CEN. *EN 13260: Wheelsets and Bogies — Wheelsets — Product Requirements* ve *EN 13749: Methods of Specifying Structural Requirements of Bogie Frames*.
- ISO. *ISO 9712: Non-Destructive Testing — Qualification and Certification of NDT Personnel*.
- Avrupa Komisyonu. *Commission Implementing Regulation (EU) 2019/779 on a System of Certification of Entities in Charge of Maintenance for Vehicles (ECM)*.
- UNIFE. *ISO/TS 22163: Railway Applications — Quality Management System (IRIS)*.
- UIC. *UIC 540 / 541 / 544: Brakes — Air Brakes for Freight and Passenger Trains*.
- T.C. Çalışma ve Sosyal Güvenlik Bakanlığı. *6331 Sayılı İş Sağlığı ve Güvenliği Kanunu*.
