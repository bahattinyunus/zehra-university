[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Deri Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Deri Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Modern deri mühendisliğinde küresel pazar erişimi; yalnızca lif kalitesi ve estetik finisajla değil, sıfır kısıtlı madde (ZDHC), krom VI kontrolü ve denetlenebilir su/enerji iziyle (LWG) tescillenir.”*

Bu modül, **Deri Mühendisliği** (ham deri koruma, tabaklama kimyası, boyama/yağlama, mekanik finisaj, atıksu arıtma ve çevresel izlenebilirlik) birikimini uluslararası LWG, OEKO-TEX, REACH/KKDİK ve ISO/IULTCS fiziksel-kimyasal test standartlarına dönüştürür.

---

## 1. Küresel Deri Endüstrisi Standart ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Çevresel Tabakhane Denetimi** | **LWG (Leather Working Group) Protokol 7.x** | LWG | Su/enerji tüketimi, atıksu, kimyasal yönetim ve izlenebilirlik (Altın/Gümüş/Bronz). |
| **Kimyasal Güvenlik & MRSL** | **ZDHC MRSL v3.1 & Gateway** | ZDHC | Üretimde yasaklı kimyasalların (AZO, PFAS, ftalat, ağır metal) sıfırlanması. |
| **Yasal Kimyasal Kısıtlama** | **AB REACH (Ek XVII) & Türkiye KKDİK** | ECHA / ÇŞİDB | Deride $\text{Cr(VI)} < 3\ \text{mg/kg}$, PCP, formaldehit ve yasaklı azo boyar madde sınırları. |
| **Ürün Ekolojik Sertifikası** | **OEKO-TEX Leather Standard** | OEKO-TEX | Son kullanıcıya ulaşan deri üründe zararlı madde bulunmadığının bağımsız onayı. |
| **Kimyasal & Fiziksel Testler** | **ISO 17075-1/2 · ISO 3376 · ISO 3377** | ISO / IULTCS | Krom(VI) tayini, çekme dayanımı, yırtılma dayanımı ve büzülme sıcaklığı ($T_s$). |
| **Laboratuvar & Süreç Kalitesi** | **ISO/IEC 17025 & ISO 9001** | ISO / TÜRKAK | Test akreditasyonu, renk haslığı (ISO 11640) ve lot bazlı proses tekrarlanabilirliği. |
| **Çevre, İSG ve Karbon** | **ISO 14001 · ISO 45001 · ISO 14064** | ISO | $\text{H}_2\text{S}$ gaz güvenliği, krom geri kazanımı ve karbon ayak izi raporlaması. |
| **Sektörel Referans (AB)** | **AB BAT / BREF (Tanning of Hides & Skins)** | Avrupa Komisyonu | Tabakhaneler için mevcut en iyi teknikler (su: 12–25 $\text{m}^3$/ton ham deri). |

---

## 2. Sertifikasyon, LWG Denetim ve Kimyasal Uyum Alanları

1. **İzlenebilirlik ve Hammadde Kaynağı (%20):** LWG kapsamında ham derinin kesimhane ve coğrafi bölgeye kadar (orman tahribatı olmayan tedarik zinciri – EUDR 2023/1115 uyumu dahil) belgelenmesi.
2. **Su, Enerji ve Krom Yönetimi (%30):** Ton ham deri başına özgül su tüketimi ($\text{m}^3/\text{t}$), kapalı devre krom geri kazanım/yeniden kullanım verimi ve buhar/doğalgaz yoğunluğu (MJ/t).
3. **Kısıtlı Maddeler ve $\text{Cr(VI)}$ Önleme (%30):** Yaşlandırma testi (ISO 17075 + ISO 10195), pH dengesinin 3,8–4,2 bandında tutulması, düşük doymamış yağlı (*fatliquor*) reçete ve bitkisel antioksidan kullanımı.
4. **Atıksu, Çamur ve İş Güvenliği (%20):** Sülfür oksidasyonu, krom çöktürme/geri kazanım, toplam çözünmüş katı (TDS/klorür) kontrolü ve kapalı dolaplarda $\text{H}_2\text{S}$ algılama sistemleri.

---

## 3. Çözümlü Mühendislik Vakası: Tabakhane Su Yoğunluğu ve Krom Kütle Bilançosu

**Senaryo:** LWG Altın (Gold) madalya hedefleyen bir sığır derisi tabakhanesi günde $M = 20\ \text{ton}$ yaş tuzlanmış ham deri işlemektedir. Yaş işlemlerde günlük toplam proses suyu tüketimi $V_w = 340\ \text{m}^3/\text{gün}$ olup, tabaklama adımında ham deri ağırlığının `%6,0`'sı kadar bazik krom sülfat tozu (`%25 Cr₂O₃` içerikli) kullanılmaktadır. Doğrudan deşarj yerine krom geri kazanımı kurulmadan önce banyo tüketim/sabitleme oranı `%72`'dir. Atıksu akışındaki toplam $\text{Cr}$ konsantrasyonu için yerel deşarj limiti `2 mg/L`'dir.

**Çözüm:**

1. **Özgül Su Tüketimi ve LWG/BAT Karşılaştırması:**
   $$q_w = \frac{340\ \text{m}^3/\text{gün}}{20\ \text{ton/gün}} = \mathbf{17{,}0\ \text{m}^3/\text{ton ham deri}}$$
   - AB BREF (sığır derisi için tipik **12–25 $\text{m}^3$/t**) bandındadır; LWG yüksek puanlama için ek durulama optimizasyonu ile `< 15 m³/t` hedeflenmelidir.

2. **Krom ($\text{Cr}_2\text{O}_3$ ve Elementel $\text{Cr}$) Kütle Bilançosu:**
   - Günlük kullanılan bazik krom sülfat: $20\,000\ \text{kg} \times 0{,}060 = 1\,200\ \text{kg/gün}$.
   - Verilen $\text{Cr}_2\text{O}_3$ kütlesi: $1\,200 \times 0{,}25 = 300\ \text{kg Cr}_2\text{O}_3/\text{gün}$.
   - Elementel $\text{Cr}$ oranı ($\frac{2 \times 52}{2 \times 52 + 3 \times 16} = \frac{104}{152} \approx 0{,}6842$):
     $$m_{\text{Cr,giriş}} = 300 \times 0{,}6842 \approx \mathbf{205{,}3\ \text{kg Cr/gün}}$$
   - Banyoda kalan (%28) ve atıksuya giden krom:
     $$m_{\text{Cr,atık}} = 205{,}3 \times 0{,}28 \approx \mathbf{57{,}5\ \text{kg Cr/gün}}$$

3. **Eşitlenmiş Atıksuda Krom Konsantrasyonu ve Geri Kazanım Gereksinimi:**
   $$C_{\text{Cr}} = \frac{57{,}5 \times 10^6\ \text{mg/gün}}{340\,000\ \text{L/gün}} \approx \mathbf{169{,}1\ \text{mg/L}}$$
   - Bu değer yasal deşarj sınırının (`2 mg/L`) **84,5 katıdır**. Bu nedenle kromlu atıksuyun diğer akımlardan ayrılması, çöktürme/geri kazanım (%98+ tutma) veya yüksek tüketimli (*high-exhaustion*) tabaklama ile banyoda tutulması **zorunludur**.

---

## 4. Profesyonel Portfolyo Kontrol Listesi ve Kariyer Merdiveni

- [ ] **LWG Öz-Değerlendirme Dosyası:** Bölüm bazlı puan tahmini, enerji/su KPI tablosu ve iyileştirme planı.
- [ ] **ZDHC MRSL Kimyasal Envanteri (InCheck Uyumu):** Tedarikçi SDS/MSDS kontrol matrisi ve riskli kimyasal ikame planı.
- [ ] **ISO/IULTCS Laboratuvar Kalite Dosyası:** ISO 17075 ($\text{Cr(VI)}$), ISO 3376 (çekme), ISO 11640 (sürtme haslığı) raporları.
- [ ] **Krom Geri Kazanım & $\text{H}_2\text{S}$ Emniyet SOP'si:** pH/ORP kontrol noktaları ve acil gaz tahliye prosedürü.

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Üretim / Laboratuvar / Kalite Müh. | Reçete takibi, fiziksel/kimyasal test, SDS kontrolü ve numune onay. |
| **Kıdemli (L5)** | Senior Process / Sustainability Eng. | Yüksek tüketimli tabaklama, LWG/ZDHC hazırlığı ve atıksu optimizasyonu. |
| **Lider (L6)** | İşletme / Ar-Ge / Uyum Müdürü | Marka denetimleri, krom-suz (metal-free) dönüşüm ve bütçe yönetimi. |
| **Üst Düzey (L7+)** | Teknik Direktör / Baş Danışman | Küresel sürdürülebilir deri stratejisi, EUDR izlenebilirlik ve LCA yönetimi. |

---

## 5. Öz-Değerlendirme Soruları

1. Deri mamulde $\text{Cr(III)}$ yararlı bir tabaklama maddesiyken, ürün yaşam döngüsünde hangi kimyasal/termal koşullar (pH, yüksek sıcaklık, doymamış yağ oksidasyonu, UV) toksik $\text{Cr(VI)}$ oluşumunu tetikler?
2. REACH Ek XVII kapsamında deri ürünlerde maksimum izin verilen $\text{Cr(VI)}$ limiti nedir ve hangi ISO standart çifti (ör. renkli derilerde) tayin için kullanılır?
3. Yukarıdaki mühendislik vakasında tabakhane yüksek tüketimli tabaklama ile sabitleme oranını `%72`'den `%90`'a çıkarırsa atıksuya giden günlük elementel krom yükü kaç kg/gün'e iner?
4. LWG denetiminde "izlenebilirlik" ile AB Ormansızlaşma Tüzüğü (EUDR 2023/1115) arasındaki veri beklentisi örtüşmesi nedir?
5. Kireçlik ve kıl giderme banyolarında sülfür bileşenlerinin asidik atıksuyla karışması neden ölümcül bir iş güvenliği riski ($\text{H}_2\text{S}$) oluşturur?

---

## Kaynakça

1. Leather Working Group (LWG). (2023). *Leather Manufacturer Audit Protocol Version 7.2*.
2. ZDHC Foundation. (2022). *Manufacturing Restricted Substances List (MRSL) Version 3.1*.
3. European Commission. (2013). *BAT Reference Document (BREF) for the Tanning of Hides and Skins*.
4. ISO. (2017). *ISO 17075-1/2: Leather – Chemical determination of chromium(VI) content*.
5. European Union. *REACH Regulation (EC) No 1907/2006 (Annex XVII)* & *Regulation (EU) 2023/1115 (EUDR)*.
6. Covington, A. D., & Wise, W. R. (2020). *Tanning Chemistry: The Science of Leather* (2nd ed.). Royal Society of Chemistry.
