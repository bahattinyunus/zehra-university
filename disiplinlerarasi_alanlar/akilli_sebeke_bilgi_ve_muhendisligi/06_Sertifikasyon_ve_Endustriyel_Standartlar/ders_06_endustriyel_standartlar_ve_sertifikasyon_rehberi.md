[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Akıllı Şebeke Bilgi ve Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Akıllı Şebeke Bilgi ve Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Akıllı şebeke, enerji akışı ile deterministik veri akışının milisaniye düzeyinde siber-güvenli senkronizasyonudur.”*

Bu modül, **Akıllı Şebeke Bilgi ve Mühendisliği** alanında trafo merkezi otomasyonu, dağıtık enerji kaynakları (DER), senkronfazör izleme (WAMS), akıllı sayaç altyapıları (AMI) ve enerji yönetim sistemlerinin (SCADA/EMS/ADMS) tabi olduğu küresel birlikte çalışabilirlik, şebeke bağlantı ve siber güvenlik standartlarını kapsar.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Trafo Otomasyonu** | **IEC 61850 Serisi** | IEC | GOOSE (`< 3 ms`), Sampled Values (SV) ve MMS protokolleriyle birlikte çalışabilir dijital trafo mimarisi. |
| **Dağıtık Enerji Bağlantısı** | **IEEE 1547-2018** | IEEE | Güneş, rüzgâr ve batarya (DER) sistemlerinin şebekeye bağlanması, gerilim/frekans sürüş (ride-through) kuralları. |
| **Akıllı Şebeke Mimarisi** | **IEEE 2030 / SGAM** | IEEE / CEN-CENELEC | Güç, haberleşme ve bilgi teknolojileri katmanlarını eşleyen referans mimari çerçevesi. |
| **Uzak Kontrol / SCADA** | **IEC 60870-5-104 / DNP3 (IEEE 1815)** | IEC / IEEE | Kontrol merkezi ile RTU/IED arasında TCP/IP tabanlı telekontrol ve teleölçüm iletişimi. |
| **OT Siber Güvenliği** | **IEC 62351 / IEC 62443** | IEC | IEC 61850, 104 ve DNP3 protokollerinin TLS/HMAC ile kimlik doğrulaması ve bölge-kanal (zone-conduit) yalıtımı. |
| **Senkronfazör (PMU)** | **IEEE C37.118.1 / .2 (IEC/IEEE 60255-118-1)** | IEEE / IEC | Geniş alan izlemede GPS/PTP zaman damgalı fazör doğruluğu (`TVE ≤ %1`). |
| **Güç Kalitesi** | **EN 50160 / IEC 61000-4-30** | CENELEC / IEC | Dağıtım şebekesinde harmonik (THD), gerilim çökmesi ve fliker sınır değerleri (Sınıf A ölçüm). |
| **Akıllı Sayaç / AMI** | **DLMS/COSEM (IEC 62056)** | IEC | Sayaç veri modeli ve güvenli çift yönlü haberleşme standardı. |

---

## 2. Teknik Uyumluluk Mimarisi ve Doğrulama Çerçevesi

Bir akıllı şebeke projesinin devreye alınması dört zorunlu doğrulama ekseninde değerlendirilir:

1. **Gerçek Zamanlı Koruma Performansı (IEC 61850-5):** Sınıf P2/P3 koruma açma (trip) mesajları için **GOOSE** aktarım süresi **3 ms**'yi aşmamalıdır. Süreç veriyolunda (process bus) `50 Hz` şebekede koruma için saniyede `4000` örnek (`80 örnek/periyot`), güç kalitesi için `12.800` örnek (`256 örnek/periyot`) **Sampled Values** akışı üretilir.
2. **Senkronfazör Doğruluğu (IEEE C37.118.1):** PMU ölçümlerinde Toplam Vektör Hatası (**TVE** — *Total Vector Error*) kararlı durumda **≤ %1.0** olmalıdır. `1 µs` zaman senkron hatası `50 Hz` şebekede `0.018°` faz hatasına karşılık gelir (`TVE ≈ %0.031`); `26 µs` hata ise tek başına `%0.82` TVE sınırına yaklaşır.
3. **Siber Güvenlik Sertleştirmesi (IEC 62351 & NERC CIP):** GOOSE ve SV mesajları gecikme kısıtı nedeniyle asimetrik şifreleme yerine hafifletilmiş **HMAC-SHA256** veya **GMAC** mesaj doğrulama kodlarıyla korunur; MMS ve IEC 104 trafiğinde TLS 1.3 + RBAC uygulanır.
4. **Şebeke Destek İşlevleri (IEEE 1547-2018 Kategori III):** İnvertör tabanlı DER'ler gerilim `0.50 pu` değerine düştüğünde geçici süre devrede kalma (LVRT) ve `Volt-VAR` / `Freq-Watt` eğrileriyle aktif şebeke desteği sağlamalıdır.

---

## 3. Çözümlü Mühendislik Vakası: PMU Toplam Vektör Hatası (TVE) ve GOOSE Bant Genişliği Analizi

**Senaryo:** `50 Hz` bir iletim şebekesindeki PMU cihazının ölçtüğü gerilim fazöründe genlik hatası `%0.4` (`ΔV/V = +0.004`) ve GPS alıcısındaki sapmadan kaynaklı zamanlama hatası `Δt = 18 µs` olarak ölçülmüştür. Ayrıca aynı trafo merkezinde `80 örnek/periyot` hızında çalışan 6 adet Merging Unit (MU) için IEC 61850-9-2LE Sampled Values (SV) toplam bant genişliğini hesaplayıp TVE uyumunu değerlendiriniz.

**Çözüm:**
1. **Zaman hatasının faz açısına dönüşümü (`50 Hz`):**
   $$\Delta \theta = 2\pi f \cdot \Delta t = 2\pi \times 50 \times 18 \times 10^{-6} = 0{,}005655\text{ rad} \approx 0{,}324^\circ$$
2. **Toplam Vektör Hatası (TVE) hesabı:**
   Küçük açılar için $\text{TVE} \approx \sqrt{\left(\frac{\Delta V}{V}\right)^2 + (\Delta \theta)^2}$:
   $$\text{TVE} = \sqrt{(0{,}004)^2 + (0{,}005655)^2} = \sqrt{1{,}6 \times 10^{-5} + 3{,}2 \times 10^{-5}} = 0{,}00693 = \%0{,}693$$
   *Sonuç:* `%0.693 ≤ %1.0` olduğundan PMU ölçümü **IEEE C37.118.1** kararlı durum TVE sınırına **uygundur**.
3. **Sampled Values (SV) bant genişliği (6 MU):**
   IEC 61850-9-2LE profilinde 1 adet 80 örnek/periyot (`4000 paket/s`) SV akışı yaklaşık `126 bayt` çerçeve uzunluğu taşır (`Ethernet + VLAN + SV PDU`):
   $$R_{\text{1 MU}} = 4000 \times 126 \times 8 = 4{,}032\text{ Mbps}$$
   $$R_{\text{6 MU}} = 6 \times 4{,}032 = 24{,}19\text{ Mbps}$$
   Gerçek zamanlı kuyruk gecikmesini sıfıra yakın tutmak ve PRP/HSR yedekliliğini desteklemek için süreç veriyolunda **1GbE VLAN-öncelikli (IEEE 802.1Q PCP=4)** fiber optik anahtarlama önerilir.

---

## 4. Mesleki Sertifikasyon Yol Haritası ve Portfolyo Kontrol Listesi

**Önerilen Sınav Hazırlık Planı (GICSP / IEC 61850 Uzmanlık):**
1. **Güç Sistemleri ve Koruma Röleleri (%25):** Arıza akımları, mesafe/diferansiyel koruma ve IEEE 1547.
2. **IEC 61850 ve İletişim Protokolleri (%30):** SCL (`ICD/SCD/CID`) dosyaları, GOOSE, SV, DNP3, IEC 104.
3. **Senkronizasyon ve WAMS (%20):** PTP (IEEE C37.238), IRIG-B, PMU/PDC ve TVE.
4. **OT Siber Güvenliği (%25):** IEC 62351, IEC 62443, ağ bölümleme ve anomali tespiti.

**Profesyonel Portfolyo Kontrol Listesi:**
- [ ] **SCL / SCD Mühendislik Dosyası:** Örnek bir trafo fiderinin mantıksal düğümleri (`XCBR`, `PTOC`, `MMXU`).
- [ ] **Wireshark GOOSE / SV Analiz Raporu:** Paket aralıkları, `stNum/sqNum` değişimi ve `< 3 ms` gecikme doğrulaması.
- [ ] **IEC 62443 Bölge ve Kanal (Zone & Conduit) Şeması:** Kurumsal BT ile trafo OT ağını ayıran DMZ tasarımı.
- [ ] **DER Volt-VAR Simülasyonu:** IEEE 1547-2018 uyumlu şebeke gerilim regülasyonu çıktısı.

---

## 5. Kariyer Merdiveni ve Yetkinlik Seviyeleri

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | SCADA / Otomasyon / Koruma Mühendisi | RTU/IED yapılandırması, IEC 104/61850 nokta testleri ve saha devreye alma. |
| **Kıdemli (L5)** | Senior Smart Grid / OT Security Engineer | SCD mimarisi, PMU/WAMS entegrasyonu ve IEC 62443 güvenlik denetimi. |
| **Kurmay (L6)** | Lead ADMS / Grid Systems Architect | Dağıtım şebekesi optimizasyonu, DERMS entegrasyonu ve siber dayanıklılık stratejisi. |
| **Başmimar (L7+)** | Chief Grid Architect / CTO | Ulusal ölçekte enerji dönüşümü ve sıfır-karbon şebeke mimarisi. |

---

## 6. Öz Değerlendirme Soruları

1. IEC 61850 standardında MMS, GOOSE ve Sampled Values protokollerinin OSI katman yerleşimlerini ve kullanım amaçlarını karşılaştırınız.
2. `50 Hz` şebekede yalnızca zamanlama hatasından kaynaklı TVE'nin `%1.0` sınırına ulaşmasına neden olan maksimum `Δt` sapmasını hesaplayınız.
3. GOOSE mesajlarında doğrudan RSA/AES şifrelemesi yerine HMAC/GMAC tabanlı bütünlük korumasının tercih edilmesinin teknik gerekçesi nedir?
4. IEEE 1547-2018 Kategori III gereksinimleri şebekedeki yüksek güneş enerjisi penetrasyonunda gerilim dalgalanmalarını nasıl sınırlar?
5. Bir trafo merkezinde PRP (IEC 62439-3) çift-ağ yedekliliği ile geleneksel RSTP arasındaki kurtarma süresi (failover time) farkını açıklayınız.

---

## Kaynakça

1. IEC (2020–2023). *IEC 61850 Series: Communication Networks and Systems for Power Utility Automation* (Part 5, 7-4, 8-1, 9-2).
2. IEEE (2018). *IEEE Std 1547-2018: Standard for Interconnection and Interoperability of Distributed Energy Resources with Associated Electric Power Systems Interfaces*.
3. IEEE / IEC (2018). *IEC/IEEE 60255-118-1: Measuring Relays and Protection Equipment — Synchrophasor for Power Systems*.
4. IEC (2021). *IEC 62351 Series: Power Systems Management and Associated Information Exchange — Data and Communications Security*.
5. IEC (2018–2020). *IEC 62443 Series: Industrial Communication Networks — Network and System Security*.
6. IEEE (2011). *IEEE Std 2030: Guide for Smart Grid Interoperability of Energy Technology and Information Technology Operation*.
