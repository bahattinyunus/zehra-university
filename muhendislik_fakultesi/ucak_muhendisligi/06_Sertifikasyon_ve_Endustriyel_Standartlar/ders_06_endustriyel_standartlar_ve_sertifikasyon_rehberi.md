[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Uçak Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Uçak Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Uçmak, yerçekimini inkâr etmek değil; fiziğin yasalarını kusursuz bir hassasiyetle yönetmektir.” — **Orville Wright***

Bu modül, **Uçak Mühendisliği** eğitimini sivil ve askeri hava araçlarının tasarımından seri üretimine ve sürekli uçuşa elverişliliğine (CAMO/MRO) kadar uzanan **EASA CS-25 / CS-23**, **FAA 14 CFR Part 25**, **Part 21**, **Part 145**, **AS9100D** ve **DO-178C/254** sertifikasyon standartlarına dönüştürmek üzere hazırlanmıştır.

---

## 1. Küresel ve Ulusal Standartlar ile Sertifikasyon Matrisi

Uçak mühendisliğinde bir parçanın yalnızca hafif ve mukavemetli olması yetmez; tip sertifikasyonu (TC), hasar toleransı, bakım kolaylığı ve acil tahliye dahil tüm yaşam döngüsü boyunca otorite tarafından doğrulanması gerekir.

| Kategori | Standart / Yönetmelik / Sertifika | Düzenleyici Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Büyük Uçak Sertifikasyonu** | **EASA CS-25 / FAA 14 CFR Part 25** | EASA / FAA | Büyük ticari yolcu/kargo uçakları için yük zarfı, performans, uçuş kalitesi ve acil tahliye (90 sn) şartları. |
| **Hafif/Genel Havacılık Uçakları** | **EASA CS-23 / FAA Part 23** | EASA / FAA | Performans tabanlı hafif uçak sertifikasyonu; yeni elektrikli/hibrit uçak uyarlamaları. |
| **Tasarım ve Üretim Onayı** | **EASA Part 21 (DOA/POA) / SHGM SHT-21** | EASA / SHGM | Tip Sertifikası (TC), Ek Tip Sertifikası (STC), Uçuşa Elverişlilik ve tasarım onay organizasyonu. |
| **Bakım & Sürekli Uçuşa Elverişlilik** | **EASA Part 145 / Part M (CAMO) / Part 66** | EASA / SHGM | Yetkili bakım kuruluşları (MRO), bakım programı yönetimi ve lisanslı teknisyen yetkinliği. |
| **Yapısal Güvenlik & Hasar Toleransı** | **CS 25.571 / AC 25.571-1D** | EASA / FAA | Yorulma, çatlak ilerlemesi, çoklu saha hasarı (MSD) ve periyodik muayene aralıkları. |
| **Yazılım & Donanım Güvencesi** | **RTCA DO-178C / DO-254** | RTCA / EUROCAE | Fly-by-wire uçuş kontrol ve aviyonik sistemlerde DAL A–E güvence seviyeleri. |
| **Sistem Emniyeti & Geliştirme** | **SAE ARP4754B / ARP4761A** | SAE International | Araç düzeyi emniyet değerlendirme, FHA, PSSA, SSA ve ortak neden analizi (CCA). |
| **Kalite Yönetim Sistemi** | **AS9100D / AS9110 (MRO) / Nadcap** | IAQG / PRI | Havacılık üretim, bakım ve özel proses (kompozit, ısıl işlem, NDT) kalite güvencesi. |
| **Çevresel, Buzlanma & Yıldırım** | **RTCA DO-160G / CS-25 Appendix C/O** | RTCA / EASA | HIRF, yıldırım çarpması, yüksek irtifa buzlanması ve çevresel dayanıklılık doğrulaması. |
| **Gürültü ve Emisyon** | **ICAO Annex 16 (Vol I–IV) / CORSIA** | ICAO | Motor gürültü sertifikasyonu, `NOx`/partikül emisyonu ve uluslararası havacılık karbon dengesi. |

---

## 2. CS-25 Uçuş Yük Zarfı ve Sertifikasyon Hazırlık Planı

Sivil uçak tasarımında yapısal mühendislik hesaplarının tamamı, **limit yük (`L`)** ve **nihai/kritik yük (`U = 1,5 × L`)** ayrımına dayanır:
- **Limit Yük (1,0×):** Uçağın operasyon ömrü boyunca maruz kalabileceği maksimum beklenen yük; bu yükte **kalıcı (plastik) şekil değişimi olmamalıdır**.
- **Nihai Yük (1,5× — CS 25.303):** Emniyet katsayısı `1,5` ile çarpılan yük; bu yük altında yapı en az **3 saniye kırılmadan** dayanmalıdır.

### Örnek Sertifikasyon ve Sınav Hazırlık Planı
1. **Aerodinamik ve Performans Sertifikasyonu (%25):** CS-25 kalkış/iniş mesafeleri (V1, VR, V2, dengeli alan uzunluğu), tek motor arızasında tırmanma gradyanı ve tutunma hızı (Vs).
2. **Yapısal Mekanik, V–n Diyagramı ve Hasar Toleransı (%30):** Manevra ve sağanak (gust) yükleri, akma/kırılma güvenlik payları (MS), yorulma ömrü ve kompozit darbe hasarı (BVID).
3. **Aviyonik, GNC ve Sistem Emniyeti (%25):** Uçuş dinamiği, kararlılık marjları, ARP4754B/4761A ve DO-178C/254 arayüzleri.
4. **Hava Aracı Bakım, MRO ve Mevzuat (%20):** Part 21/Part 145/CAMO, MSG-3 bakım aralıkları, AD (Uçuşa Elverişlilik Direktifi) ve SB (Servis Bülteni).

---

## 3. Çözümlü Mühendislik Vakası: CS-25 Yapısal Emniyet Payı (Margin of Safety — MS) ve Yük Faktörü

**Senaryo:** Azami kalkış kütlesi `M_TO = 60.000 kg` (`W = 588,6 kN`) olan bir bölgesel yolcu uçağı için CS 25.337 uyarınca pozitif manevra limit yük faktörü `n_limit = +2,5 g` olarak hesaplanmıştır. Ana kanat kökündeki bir alt spar flanşına limit yükte (`+2,5 g`) etkiyen eksenel çekme gerilmesi `σ_limit = 215 MPa` olarak bulunmuştur. Seçilen `Al 7075-T651` alaşımının izin verilen akma dayanımı `F_ty = 434 MPa` ve çekme (nihai) dayanımı `F_tu = 510 MPa`'dır.

**Çözüm ve CS 25.303 / CS 25.305 Uygunluk Kontrolü:**

1. **Limit Yük Durumunda (Akma Kontrolü — Kalıcı Deformasyon Olmamalı):**
   - `MS_akma = (F_ty / σ_limit) − 1`
   - `MS_akma = (434 / 215) − 1 = 2,019 − 1 = +1,02` (**UYGUN**, `MS ≥ 0`)
2. **Nihai Yük Durumunda (`SF = 1,5` ile Kırılma Kontrolü):**
   - `σ_nihai = 1,5 × σ_limit = 1,5 × 215 = 322,5 MPa`
   - `MS_nihai = (F_tu / σ_nihai) − 1`
   - `MS_nihai = (510 / 322,5) − 1 = 1,581 − 1 = +0,58` (**UYGUN**, `MS ≥ 0`)
3. **Hasar Toleransı ve Yorulma Notu:**
   - Statik açıdan `MS_nihai = +0,58` güvenli görünse de uçak alt kanat sparları çekme–çekme çevrimsel yorulmasına maruzdur. Bu nedenle **CS 25.571** kapsamında çatlak ilerleme analizi (ör. `NASGRO`), tipik olarak gerilme seviyesinin `120–160 MPa` bandına çekilmesini ve periyodik ultrasonik/eddy-current (NDT) muayene aralığının belirlenmesini gerektirebilir.
4. **Mühendislik Kararı:** Parça **statik dayanım** kriterini tam karşılar; ancak tasarım dondurulmadan (CDR) önce sağanak yükü (CS 25.341) ve 60.000 uçuş döngüsü yorulma ömrü kontrolü tamamlanmalıdır.

---

## 4. Profesyonel Portfolyo Kontrol Listesi ve Kariyer Merdiveni

### Doğrulanabilir Portfolyo Çıktıları
- [ ] **V–n Zarfı ve Kanat Yükü Hesabı:** CS-25 manevra/sağanak yük faktörleri, kesme kuvveti, eğilme momenti ve MS tablosu.
- [ ] **Kalkış/Menzil Performans Dosyası:** Tek motor arızası (OEI), dengeli alan uzunluğu (V1) ve payload–range diyagramı.
- [ ] **FEA / Kompozit Laminat Analiz Raporu:** Tsai-Wu / Hashin hasar ölçütü ve BVID hasar toleransı değerlendirmesi.
- [ ] **Part 21 Uyumluluk Matrisi (MoC):** Gereksinim → Doğrulama Yöntemi (MC0–MC9) → Test/Analiz Kanıtı tablosu.

### Uçak Mühendisliği Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Yapısal / Aerodinamik / Performans / MRO Müh. | FEA/CFD koşuları, MS hesap föyleri, bakım emri (EO) ve uçuş testi desteği. |
| **Kıdemli (L5)** | Senior Stress / Flight Test / CAMO Engineer | Sertifikasyon raporu hazırlama, hasar toleransı ve STC/tamir tasarımı. |
| **Kurmay (L6)** | CVE (Compliance Verification Engineer) / Chief Stress | EASA Part 21/SHGM imza yetkisi, tip sertifikasyon paketi onayı. |
| **Başmimar (L7+)** | Başmühendis / VP Engineering / Program Fellow | Yeni ticari uçak platformu mimarisi, sertifikasyon stratejisi ve filo emniyeti. |

---

## 5. Öz-Değerlendirme Soruları

1. EASA CS-25.303 standardındaki `1,5` nihai yük emniyet katsayısı ile Margin of Safety (`MS`) arasındaki fark nedir? `MS = 0` durumu ne anlama gelir?
2. Bir ticari uçağın kalkışında `V1` (karar hızı) anında tek motor arızası yaşandığında CS-25 "dengeli alan uzunluğu" kavramı nasıl uygulanır?
3. Statik analizde pozitif `MS` değerine sahip bir alüminyum kanat kök flanşı neden CS 25.571 hasar toleransı değerlendirmesinden geçemeyebilir?
4. EASA Part 21 (Tasarım/Üretim) ile Part 145 (Bakım) ve Part M/CAMO (Sürekli Uçuşa Elverişlilik) arasındaki görev ayrımını açıklayınız.
5. Kompozit yapılarda "çıplak gözle zar zor görülen darbe hasarı (BVID)" sertifikasyon testlerinde neden kritik bir kabul ölçütüdür?

---

## Kaynakça

- **EASA.** *CS-25: Certification Specifications for Large Aeroplanes* ve *Part 21 / Part 145 / Part-CAMO* kuralları.
- **FAA.** *14 CFR Part 25* ve *AC 25.571-1D: Damage Tolerance and Fatigue Evaluation of Structure*.
- **SHGM.** *SHT-21: Hava Aracı ve İlgili Ürün, Parça ve Cihazların Uçuşa Elverişlilik ve Çevresel Sertifikasyonu Talimatı*.
- **ICAO.** *Annex 16: Environmental Protection (Volumes I–IV)*.
- **Megson, T. H. G.** *Aircraft Structures for Engineering Students*. Butterworth-Heinemann.
