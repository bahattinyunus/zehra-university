[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Nöro Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Nöro Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Sinir dokusuyla doğrudan etkileşen her aktif uyarım veya kayıt sistemi, yük yoğunluğu limitlerinden kronik biyouyumluluğa kadar sıfır tavizli mühendislik güvenliği gerektirir.”*

Bu modül, **Nöro Mühendisliği** alanında geliştirilen nöral protezler (koklear implant, derin beyin uyarımı - DBS, omurilik stimülatörleri), biyonik uzuvlar, optogenetik/nöromodülasyon cihazları ve mikroelektrot dizilerinin tabi olduğu tıbbi cihaz, elektriksel uyarım güvenliği, biyouyumluluk ve nöroetik standartlarını kapsar.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Aktif İmplante Cihazlar** | **ISO 14708-1 / -3** | ISO | İmplante edilebilir aktif tıbbi cihazlar (`-1`) ve implante nörostimülatörler (`-3`) için genel ve özel güvenlik şartları. |
| **Elektriksel Güvenlik & EMC** | **IEC 60601-1 / -2-10 / -2-40** | IEC | Sinir/kas stimülatörleri (`-2-10`) ve EMG/uyarılmış potansiyel cihazları (`-2-40`) güvenlik ve çıkış limitleri. |
| **Biyouyumluluk Değerlendirmesi** | **ISO 10993-1 / -6 / -18** | ISO | Nöral implantlarda lokal doku reaksiyonu (`-6`), kimyasal salım/sızıntı karakterizasyonu (`-18`) ve kronik uyumluluk. |
| **Sterilizasyon Validasyonu** | **ISO 11135 (EO) / ISO 11137 (Radyasyon)** | ISO | İmplante edilebilir nöroelektronik cihazlarda `SAL ≤ 10⁻⁶` sterilite güvence seviyesi doğrulaması. |
| **MRG Güvenliği & Uyumluluk** | **ASTM F2503 / F2182 / F2052** | ASTM | İmplante elektrotların MR cihazında RF ısınması, manyetik tork ve *MR Conditional* etiketlemesi. |
| **Kalite ve Risk Yönetimi** | **ISO 13485 / ISO 14971** | ISO | Tıbbi cihaz kalite sistemi ve istenmeyen doku hasarı, termal artış veya enfeksiyon risk yönetimi. |
| **Tıbbi Yazılım ve Siber Güvenlik** | **IEC 62304 / IEC 81001-5-1** | IEC | Kapalı döngü uyarım algoritmaları (Sınıf C) ve kablosuz nörostimülatör kimlik/şifreleme koruması. |
| **Piyasa Onayı ve Hayvan/Klinik Etik** | **AB MDR Sınıf III / FDA PMA / ISO 14155** | AB / FDA / ISO | Klinik öncesi (ISO 10993-6) ve klinik araştırma (GCP) gereksinimleriyle ruhsatlandırma. |

---

## 2. Teknik Uyumluluk Mimarisi ve Doğrulama Çerçevesi

Bir nöral uyarım ve kayıt cihazının insan kullanımına uygunluğu dört fiziksel ve biyolojik sınırla doğrulanır:

1. **Shannon Doku Hasarı Limiti (Elektriksel Uyarım):** Sinir dokusuna zarar vermeyen güvenli bifazik (yük-dengeli) uyarım sınırı **Shannon denklemi** $\log_{10}(D) = k - \log_{10}(Q)$ ile kontrol edilir (`D`: yük yoğunluğu `µC/cm²/faz`, `Q`: faz başına yük `µC/faz`). Klinik güvenlik sınırı olarak **`k ≤ 1.75`** (mikroelektrotlarda çoğu zaman `k ≤ 1.50` ve `30 µC/cm²/faz` sınırı) esas alınır.
2. **Yük Dengesi ve Elektrokimyasal Pencere:** Tersinmez hidroliz ve elektrot korozyonunu önlemek için uyarım darbeleri **bifazik ve yük-dengeli** olmalı, artık DC kaçak akım **< 100 nA** seviyesinde tutulmalıdır (`DC engelleme kapasitörü` + aktif kısa devre).
3. **Termal Güvenlik (ISO 14708-1):** İmplante edilen paketin yüzey sıcaklık artışı çevre doku sıcaklığının **en fazla +2°C** üzerine çıkabilir (ör. `37°C → ≤ 39°C`).
4. **MRG Koşullu Güvenlik (ASTM F2503):** İmplante edilen elektrot uçlarında RF kaynaklı ısınma (`SAR` kısıtlı `≤ 1.5–2.0°C` artış) test edilir ve cihaz üzerine açıkça `MR Conditional` koşulları işlenir.

---

## 3. Çözümlü Mühendislik Vakası: Shannon Limiti ve Güvenli Nörostimülasyon Parametresi Hesabı

**Senaryo:** Bir derin beyin uyarımı (DBS) makroelektrotunun aktif yüzey alanı $A = 0{,}06\text{ cm}^2$'dir. Sistem `f = 130 Hz`, darbe genişliği $t_p = 60\ \mu\text{s}$ ve akım genliği $I = 3{,}0\text{ mA}$ olan simetrik bifazik darbeler üretmektedir. Elektrokimyasal doku hasarı riskini **Shannon kriteri (`k`)** ile değerlendiriniz; ayrıca güvenli maksimum yük yoğunluğu (`30 µC/cm²/faz`) eşiğiyle karşılaştırınız.

**Çözüm:**
1. **Faz başına yük (`Q`):**
   $$Q = I \cdot t_p = (3{,}0 \times 10^{-3}\text{ A}) \times (60 \times 10^{-6}\text{ s}) = 1{,}8 \times 10^{-7}\text{ C} = 0{,}18\ \mu\text{C/faz}$$
2. **Yük yoğunluğu (`D`):**
   $$D = \frac{Q}{A} = \frac{0{,}18\ \mu\text{C}}{0{,}06\text{ cm}^2} = 3{,}0\ \mu\text{C/cm}^2\text{/faz}$$
   *Not:* `3.0 µC/cm²/faz ≤ 30 µC/cm²/faz` (klinik platin-iridyum makroelektrot pratik sınırı) şartını rahatlıkla sağlar.
3. **Shannon katsayısı (`k`):**
   $$k = \log_{10}(D) + \log_{10}(Q) = \log_{10}(3{,}0) + \log_{10}(0{,}18) = 0{,}4771 + (-0{,}7447) = -0{,}2676$$
   *Değerlendirme:* Hesaplanan `k = -0.27`, doku hasarı eşiği olan `k = 1.75` değerinin **çok altındadır** (`güvenli bölge`). Aynı yük yoğunluğunda `t_p` artırılıp `I = 5 mA`, `t_p = 210 µs` (`Q = 1.05 µC`, `D = 17.5 µC/cm²`) seçilseydi bile `k = log(17.5)+log(1.05) = 1.26 < 1.75` kalırdı; ancak kronik yüksek frekans uyarımında ayrıca `ISO 14708-3` uyarınca termal/güç bütçesi doğrulanmalıdır.

---

## 4. Mesleki Sertifikasyon Yol Haritası ve Portfolyo Kontrol Listesi

**Sınav ve Yetkinlik Hazırlık Ağırlıkları:**
1. **Nörostimülasyon Fiziği ve Elektrokimya (%25):** Shannon limiti, bifazik dalga şekli, Faradayik sınır ve elektrot empedansı.
2. **İmplant Güvenliği ve Biyouyumluluk (%30):** ISO 14708-3, ISO 10993-6/-18, ISO 11135/11137 ve +2°C termal sınır.
3. **Tıbbi Kalite, Yazılım ve MRG Testleri (%25):** ISO 13485, ISO 14971, IEC 62304 Sınıf C ve ASTM F2503.
4. **Klinik Değerlendirme ve Mevzuat (%20):** AB MDR Sınıf III, FDA PMA, ISO 14155 ve nöroetik.

**Profesyonel Portfolyo Kontrol Listesi:**
- [ ] **Shannon ve Elektrokimyasal Pencere Hesap Föyü:** `Q`, `D`, `k` değerleri ve su elektroliz sınırı (`CIC`) doğrulaması.
- [ ] **ISO 14708-3 Termal & Kaçak Akım Raporu:** Paket yüzey `ΔT ≤ +2°C` FEA simülasyonu ve DC kaçak `< 100 nA`.
- [ ] **ISO 10993 Biyouyumluluk Değerlendirme Planı (BEP):** Uzun dönem implant temas matrisi ve kimyasal sızıntı analizi.
- [ ] **ISO 14971 + ASTM F2503 Etiketleme Özeti:** MR Conditional alan/SAR sınırları ve risk kontrol izlenebilirliği.

---

## 5. Kariyer Merdiveni ve Yetkinlik Seviyeleri

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Nöro-Elektronik / Test Mühendisi | Elektrot empedans spektroskopisi (EIS), biphasic test ve IEC 60601 desteği. |
| **Kıdemli (L5)** | Senior Neural Implant Engineer | ISO 14708-3 tasarımı, biyouyumluluk koordinasyonu ve MRG RF ısınma testleri. |
| **Kurmay (L6)** | Lead Neuromodulation Architect | Kapalı döngü stimülatör mimarisi, FDA PMA / MDR Sınıf III teknik dosya liderliği. |
| **Başmimar (L7+)** | Principal Neuroengineer / CTO | Yeni nesil bioelektronik tıp platformu ve klinik araştırma stratejisi. |

---

## 6. Öz Değerlendirme Soruları

1. Nörostimülatörlerde monofazik darbe yerine neden mutlaka **yük-dengeli bifazik** darbe kullanılır? Doku ve elektrot açısından açıklayınız.
2. Shannon denklemindeki `k` katsayısı tek başına mikroelektrotlarda (`A < 0.001 cm²`) doku güvenliğini garanti etmek için yeterli midir?
3. **ISO 14708-1** kapsamında aktif bir implantın yüzey sıcaklık artışının `+2°C` ile sınırlandırılmasının biyolojik gerekçesi nedir?
4. **ASTM F2503** uyarınca `MR Safe`, `MR Conditional` ve `MR Unsafe` sınıflandırmaları arasında nöral elektrotlar çoğunlukla neden `MR Conditional` olarak etiketlenir?
5. Bir nörostimülatörde kablosuz telemetri bağlantısının ele geçirilmesi riski **ISO 14971** ve **IEC 81001-5-1** çerçevesinde nasıl ele alınır?

---

## Kaynakça

1. ISO (2014 / 2017). *ISO 14708-1: Active Implantable Medical Devices* & *ISO 14708-3: Implantable Neurostimulators*.
2. IEC. *IEC 60601-2-10: Nerve and Muscle Stimulators* & *IEC 60601-2-40: Electromyographs and Evoked Response Equipment*.
3. McCreery, D. B., et al. (1990). *Charge Density and Charge per Phase as Cofactors in Neural Injury Induced by Electrical Stimulation*. IEEE Trans. Biomed. Eng.
4. ISO (2018–2020). *ISO 10993-1 / -6 / -18: Biological Evaluation of Medical Devices*.
5. ASTM International. *ASTM F2503: Standard Practice for Marking Medical Devices and Other Items for Safety in the MR Environment*.
6. European Union (2017). *Regulation (EU) 2017/745 (MDR)* & *ISO 14155: Clinical Investigation of Medical Devices*.
