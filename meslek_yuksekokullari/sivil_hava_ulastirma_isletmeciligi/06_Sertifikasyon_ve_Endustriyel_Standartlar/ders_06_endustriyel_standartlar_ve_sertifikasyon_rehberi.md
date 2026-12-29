[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Sivil Hava Ulaştırma İşletmeciliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Sivil Hava Ulaştırma İşletmeciliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **Sivil Hava Ulaştırma İşletmeciliği** ön lisans birikimini havalimanı yer hizmetleri, uçuş harekât (dispeç), hava kargo, yük denge (load control) ve havacılık emniyet-güvenlik yönetiminde uluslararası geçerliliğe sahip lisans ve standartlarla ilişkilendirir. Sivil havacılık, dünyanın en katı denetlenen ulaştırma dalıdır; her personel göreve başlamadan önce SHGM (Sivil Havacılık Genel Müdürlüğü), ICAO ve IATA tarafından tanımlanmış periyodik eğitim ve sertifikalarını geçerli tutmak zorundadır.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum / Otorite | Kapsam, Yenileme ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Havacılık Mevzuatı & Ruhsat** | **2920 Sayılı TSHK / SHY-22 / SHY-6A** | SHGM | Türk Sivil Havacılık Kanunu, yer hizmetleri kuruluşları çalışma esasları ve hava taşıma işletmeciliği. |
| **Yer Hizmetleri Güvenliği** | **ISAGO (IATA Safety Audit for Ground Operations)** | IATA | Apron, rampa, yolcu ve kargo operasyonlarında küresel denetim ve hasar önleme standardı. |
| **Tehlikeli Maddeler** | **IATA DGR (CBT / CBTA Fonksiyon Bazlı Eğitim)** | IATA / SHGM | Hava kargosu ve yolcu bagajında tehlikeli maddelerin kabulü, ayrımı ve NOTOC bildirimi (24 ayda bir yenileme). |
| **Emniyet Yönetim Sistemi** | **ICAO Annex 19 / SHT-SMS** | ICAO / SHGM | Reaktif değil proaktif risk yönetimi, emniyet raporlama kültürü (Just Culture) ve apron risk matrisi. |
| **Havacılık Güvenliği** | **ICAO Annex 17 / MSHGP** | ICAO / SHGM | Milli Sivil Havacılık Güvenlik Programı, yolcu/kargo tarama, hava tarafı giriş kartı ve yasaklı madde kontrolü. |
| **Uçuş Harekât & Yük Denge** | **SHY-UHU (Lisans) / IATA AHM** | SHGM / IATA | Uçuş harekât uzmanı (dispatcher) lisansı; ağırlık-denge (Loadsheet), MAC ve turnaround standartları. |
| **Hava Yolu Kalite & Çevre** | **IOSA / ISO 14001 / CORSIA** | IATA / ICAO | Havayolu operasyonel emniyet denetimi, gürültü ve karbon dengeleme raporlaması. |
| **Kişisel Veri & Rezervasyon** | **KVKK / PNR Mevzuatı / IATA Resolution 753** | KVKK / IATA | Yolcu kimlik verisi güvenliği ve bagajın kabulden teslime dört noktada takibi. |

---

## 2. Sertifikasyon ve Sınav Hazırlık Planı

1. **SHGM Mevzuatı, ICAO ve SMS (%25):** 2920 sayılı Kanun, SHY-22, emniyet raporlama (olay/ramak kala), yabancı madde hasarı (FOD) ve apron trafik kuralları.
2. **Yolcu Hizmetleri, GDS ve Bagaj (%25):** Amadeus/Troya rezervasyon akışı, check-in, IATA Resolution 753 bagaj izleme, PIR (kayıp bagaj) ve yolcu hakları (SHY-YOLCU).
3. **Ağırlık-Denge (Weight & Balance) ve Rampa (%30):** ZFW/TOW/LAW limitleri, ortalama aerodinamik veter (%MAC), uçak turnaround zaman çizelgesi ve de-icing/anti-icing koordinasyonu.
4. **IATA DGR ve Havacılık Güvenliği (%20):** Tehlikeli madde sınıfları (1–9), NOTOC hazırlığı, lityum pil kuralları ve MSHGP tarama prosedürleri.

---

## 3. Çözümlü Uygulamalı Vaka: Ağırlık-Denge (Loadsheet) ve Turnaround Hesabı

**Senaryo:** Dar gövdeli bir yolcu uçağının (ör. A320/B737 sınıfı) İstanbul–İzmir seferi öncesi yük kontrol memuru tarafından kalkış ağırlığı ve yakıt marjı doğrulanmaktadır.
- **Veri:**
  - Boş işletme ağırlığı (DOW): $42.500\text{ kg}$
  - Toplam yolcu ağırlığı (165 yolcu × 84 kg standart): $13.860\text{ kg}$
  - Bagaj ve kargo: $2.940\text{ kg}$
  - Maksimum Sıfır Yakıt Ağırlığı (MZFW): $61.000\text{ kg}$
  - Kalkış yakıtı (TOF): $7.200\text{ kg}$, Yolculuk yakıtı (Trip Fuel): $3.100\text{ kg}$
  - Maksimum Kalkış Ağırlığı (MTOW): $73.500\text{ kg}$, Maksimum İniş Ağırlığı (MLW): $64.500\text{ kg}$

**Çözüm:**
1. **Gerçek Sıfır Yakıt Ağırlığı (AZFW):**
   $$\text{AZFW} = 42.500 + 13.860 + 2.940 = 59.300\text{ kg} \le 61.000\text{ kg}\; (\text{Uygun, marj } 1.700\text{ kg})$$
2. **Gerçek Kalkış Ağırlığı (ATOW):**
   $$\text{ATOW} = \text{AZFW} + \text{TOF} = 59.300 + 7.200 = 66.500\text{ kg} \le 73.500\text{ kg}\; (\text{Uygun, marj } 7.000\text{ kg})$$
3. **Tahmini İniş Ağırlığı (ELAW):**
   $$\text{ELAW} = \text{ATOW} - \text{Trip Fuel} = 66.500 - 3.100 = 63.400\text{ kg} \le 64.500\text{ kg}\; (\text{Uygun, marj } 1.100\text{ kg})$$
4. **Kısıtlayıcı Limit Yorumu:** En düşük marj iniş ağırlığındadır ($1.100\text{ kg}$); bu nedenle uçağa son dakikada (LMC) en fazla $1.100\text{ kg}$ ek yük alınabilir.

---

## 4. Profesyonel Portfolyo Kontrol Listesi

- [ ] **Örnek Loadsheet ve Trim Sheet Çalışması:** AZFW/ATOW/ELAW limitleri ve %MAC konumu doğrulanmış 2 örnek uçuş dosyası.
- [ ] **45 Dakikalık Turnaround Gantt Şeması:** Chocks-on’dan push-back’e yakıt, temizlik, catering, yolcu ve bagaj kritik yol planı.
- [ ] **IATA DGR Kabul Kontrol Listesi:** Örnek bir tehlikeli madde gönderisi ve NOTOC formu.
- [ ] **SHY-YOLCU Hakları Özet Kartı:** Tehir (gecikme), iptal ve fazla satış (denied boarding) durumlarında tazminat/hizmet akışı.
- [ ] **FOD & Apron Emniyet Raporu:** Ramak kala olayı için SHT-SMS formatında doldurulmuş örnek bildirim.

---

## 5. Sivil Hava Ulaştırma İşletmeciliği Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (0–2 yıl)** | Yolcu Hizmetleri / Rampa / Harekât Memuru | Check-in, boarding, bagaj eşleştirme, apron koordinasyonu ve kayıt. |
| **Deneyimli (2–5 yıl)** | Load Control / Uçuş Harekât Uzmanı (Dispeçer) | Loadsheet/LMC onayı, uçuş planı (OFP), NOTAM ve hava durumu analizi. |
| **Lider (5+ yıl)** | İstasyon Müdürü / Yer Hizmetleri / SMS Şefi | ISAGO denetimleri, slot/turnaround KPI’ları, kriz yönetimi ve ekip planlama. |
| **DGS / İleri Kariyer** | Havacılık Yönetimi Lisansı / Operasyon Direktörü | DGS ile Havacılık Yönetimine geçiş; ağ planlama, filo ve gelir yönetimi. |

---

## 6. Öz Değerlendirme Soruları

1. **SHY-22** ve **ISAGO** standartlarının havalimanı yer hizmetleri güvenliği açısından birbirini nasıl tamamladığını açıklayınız.
2. **IATA DGR** eğitim sertifikasının yenileme periyodu nedir ve **NOTOC** belgesinin kaptan pilota imzalatılması neden zorunludur?
3. Bir uçuşta **ATOW** limiti uygun olmasına rağmen **ELAW** limitinin aşılması hangi operasyonel riski doğurur ve yük kontrol memuru nasıl aksiyon alır?
4. **IATA Resolution 753** bagaj takip standardının gerektirdiği dört temel tarama noktasını sıralayınız.
5. **Just Culture (Adil Kültür)** ilkesinin **ICAO Annex 19 / SMS** raporlama performansına etkisini tartışınız.

---

## Kaynakça

- T.C. Sivil Havacılık Genel Müdürlüğü (SHGM). *2920 Sayılı Türk Sivil Havacılık Kanunu*, *SHY-22 Havaalanları Yer Hizmetleri Yönetmeliği*, *SHY-YOLCU* ve *SHT-SMS*.
- ICAO. *Annex 17: Aviation Security* ve *Annex 19: Safety Management*. Montreal: ICAO.
- IATA. *Dangerous Goods Regulations (DGR)*, *Airport Handling Manual (AHM)* ve *ISAGO Standards Manual*.
- IATA. *Resolution 753: Baggage Tracking*.
- T.C. Cumhurbaşkanlığı Mevzuat Bilgi Sistemi. *6698 Sayılı Kişisel Verilerin Korunması Kanunu*.
