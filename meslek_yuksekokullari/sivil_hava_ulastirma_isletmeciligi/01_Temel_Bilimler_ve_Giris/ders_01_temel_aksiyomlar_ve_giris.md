[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Sivil Hava Ulaştırma İşletmeciliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Sivil Hava Ulaştırma İşletmeciliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **Sivil Hava Ulaştırma İşletmeciliği** disiplinini ayakta tutan temel aksiyomları, kavramsal yasaları ve biçimsel ilkeleri tanıtır. Kademe 02–04 arasındaki tüm ileri dersler ve uygulamalar bu aksiyomatik zemin üzerine inşa edilir. Havacılık, dünyada hata toleransı en düşük ve uluslararası standardizasyonu en yüksek ulaştırma sektörüdür. Bir havayolu veya yer hizmetleri işletmesinde uçağın emniyetle indirilip yeniden sefere hazırlanması (turnaround), yolcu ve kargo akışının yönetilmesi, slot kullanımı ve yakıt/doluluk ekonomisi; **ICAO, IATA ve SHGM** kurallarının belirlediği katı emniyet, güvenlik ve verimlilik dengesi içinde yürütülür.

---

## 1. Epistemik Çekirdek İlkeler

Sivil havacılık işletmeciliğinin üç vazgeçilmez temeli vardır:

- **Emniyet (Safety), Güvenlik (Security) ve İSG Kültürü:** Apronda yüksek görünürlüklü KKD, FOD (yabancı madde hasarı) kontrolü, jet motoru emiş/egzoz güvenlik koridoru, kilitleme-etiketleme (LOTO) ve "adil kültür" (just culture) ilkelerine bağlılık. Emniyet (kaza önleme) ile güvenlik (kasıtlı müdahale/sabotaj önleme) ayrı ama birbirini tamamlayan sistemlerdir.
- **Ölçüm, Kök Neden Analizi ve Süreç Disiplini:** Gecikme kodları (IATA Delay Codes), turnaround dakikaları, kayıp bagaj oranı, ağırlık-denge (loadsheet) sapmaları ve olay bildirimlerinin nesnel verilerle izlenmesi.
- **Uluslararası Standartlara Uygun Operasyon:** ICAO Ekleri (Annex 6, 9, 14, 17, 18, 19), SHGM talimatları, IATA tehlikeli maddeler kuralları (DGR) ve standart havacılık İngilizcesi/terminolojisiyle çalışma.

<!-- uaos:gorsel -->
![Havayolu şirketi](../../../assets/lessons/airline.webp)

> **🔎 Kavram Odağı · Havayolu şirketi** — Havayolu ya da hava yolu, hava taşıtlarıyla (büyük oranda uçaklarla), insan ve yük taşımacılığı yapan ticari şirket. Hızlı bir taşıma türü olan havayolu taşımacılığı diğer ulaşım metotlarına göre daha masraflıdır. Havayolu taşımacılığının önemli bir kısmı ekspres ve kurye kargo taşımacılığıdır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Havayolu_%C5%9Firketi)
>
> *Görsel: MarcelX42 · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Frankfurt_Airport_United_Airlines_Boeing_777-224ER_N77006_(DSC02815).jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

Havayolu işletmeciliği, teknik fizik sınırları (aerodinamik, ağırlık-denge, yakıt/hidrolik) ile yüksek sermayeli ağ ekonomisinin kesişiminde yer alır.

### Havayolu Kapasite ve Doluluk Matematiği (ASK, RPK, Load Factor)
Bir havayolunun ürettiği kapasite **Arz Edilen Koltuk Kilometre ($\text{ASK}$)**, sattığı/taşıdığı talep **Gerçekleşen Yolcu Kilometre ($\text{RPK}$)** ve ikisinin oranı **Doluluk Oranı ($\text{LF}$)** ile ölçülür:

$$\text{ASK} = \text{Koltuk Sayısı} \times \text{Mesafe (km)}, \qquad \text{RPK} = \text{Yolcu Sayısı} \times \text{Mesafe (km)}$$

$$\text{Load Factor (LF)} = \frac{\text{RPK}}{\text{ASK}} \times 100$$

### Ağırlık–Denge, Kalkış Limitleri ve Emniyet Yönetim Sistemi (SMS)
Uçağın güvenli uçabilmesi için toplam ağırlık Maksimum Kalkış Ağırlığını ($\text{MTOW}$) aşmamalı ve ağırlık merkezi ($\text{CG}$) izin verilen zarf içinde kalmalıdır. Yer operasyonlarında hidrolik yükleyiciler ve iniş takımı gibi sistemler Pascal ilkesiyle ($F_1/A_1 = F_2/A_2$), GPU (yer güç ünitesi) beslemesi ise temel elektrik yasalarıyla ($V=I\cdot R,\ P=V\cdot I$) çalışır. Tüm süreçte **5-adım arıza/olay yönetimi** (emniyeti sağla → gözle/bildir → ölç/doğrula → düzelt → yükte test et ve SMS'e kaydet) esastır.

| İşletme Modeli | Temel Gelir Yapısı | Turnaround Hedefi | Ağ Yapısı | Tipik Örnek Özellik |
| :--- | :--- | :--- | :--- | :--- |
| **Tam Hizmet (Full-Service / FSC)** | Bilet + kargo + kabin sınıfları | 45–90 dk (geniş gövdede uzun) | Hub-and-Spoke (Merkez-Çevresel) | Aktarma, lounge, ikram, geniş ittifak |
| **Düşük Maliyetli (LCC)** | Düşük taban bilet + ek hizmet (ancillary) | 25–35 dk (hızlı yer süresi) | Noktadan Noktaya (Point-to-Point) | Tek tip filo, yüksek uçak kullanım süresi |
| **Hava Kargo / Ekspres** | Ağırlık / hacimsel ağırlık (kg) | Yükleme tipine göre değişken | Global kargo hub'ları | Yüksek hız, soğuk zincir, DGR uyumu |
| **Charter / Tarifesiz** | Tur operatörü blok satışı | Sezonluk esnek | Sezonluk turistik hatlar | Çok yüksek doluluk, mevsimsel talep |

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["Slot, Uçuş Planı & Emniyet Brifingi"] --> B["Check-in, Güvenlik & DGR Kontrolü"]
    B --> C["Ramp, Yakıt, Bagaj & Loadsheet"]
    C --> D["Kapı Kapatma, Push-back & Uçuş"]
    D --> E["Varış, Turnaround & Gecikme Kaydı"]
    E -->|"SMS Raporu & Sürekli İyileştirme"| A
```

"Uçak yerde para kaybeder, havada para kazanır." Bu nedenle **kritik yol (critical path)** üzerindeki tek bir gecikme (ör. yakıt kamyonunun geç gelmesi veya son dakika bagaj indirme) hem havalimanı slotunu hem de bağlantılı yolcuları riske atar.

---

## 4. Adım Adım Çözümlü Uygulama Senaryosu

**Senaryo:** Bir havayolu şirketi **180 koltuklu** dar gövdeli bir uçakla **1.500 km** mesafeli bir rotada günde tek yönlü bir sefer düzenlemektedir. Bu uçuşta **153 yolcu** seyahat etmiş, bilet başına ortalama gelir **2.400 TL** olmuştur. Ayrıca aynı uçağın operasyonel hazırlık kontrolünde:
- Kuru İşletme Ağırlığı (DOW): **42.000 kg**
- Yolcu + bagaj toplamı: **15.300 kg** (yolcu başı ortalama 100 kg)
- Kargo: **2.200 kg**
- Sefer yakıtı (trip + rezerv): **8.500 kg**
- Uçağın Maksimum Kalkış Ağırlığı ($\text{MTOW}$): **73.500 kg**

**Adım 1 — ASK, RPK ve Load Factor (LF):**
$$\text{ASK} = 180 \times 1.500 = 270.000\ \text{koltuk}\cdot\text{km}$$
$$\text{RPK} = 153 \times 1.500 = 229.500\ \text{yolcu}\cdot\text{km}$$
$$\text{LF} = \frac{229.500}{270.000} \times 100 = \%85{,}0$$

**Adım 2 — Birim Gelir (RASK / Yield) Kontrolü:**
Toplam bilet geliri: $153 \times 2.400 = 367.200\ \text{TL}$.
$$\text{RASK} = \frac{367.200}{270.000} = 1{,}36\ \text{TL / ASK}, \qquad \text{Yield} = \frac{367.200}{229.500} = 1{,}60\ \text{TL / RPK}$$

**Adım 3 — Kalkış Ağırlığı (TOW) ve Emniyet Marjı:**
$$\text{TOW} = 42.000 + 15.300 + 2.200 + 8.500 = 68.000\ \text{kg}$$
$68.000\ \text{kg} < 73.500\ \text{kg}$ olduğu için uçak **5.500 kg emniyet payıyla** $\text{MTOW}$ sınırları içindedir (elbette yük dağılımının ağırlık merkezi zarfında kaldığı `loadsheet` üzerinden ayrıca onaylanır).

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **"Emniyet (Safety) ile Güvenlik (Security) aynı kavramdır."** Yanlıştır. Emniyet kasıtsız kazalardan (hava durumu, bakım hatası, FOD, yorgunluk) korunmayı; güvenlik ise kasıtlı yasadışı eylemlerden (terör, sabotaj, yetkisiz giriş) korunmayı ifade eder.
- **"Yüksek doluluk oranı (Load Factor) her zaman yüksek kâr demektir."** Yanlıştır. Maliyetinin çok altında satılan biletlerle %95 doluluk yakalayan bir sefer zarar edebilir; kârlılık doluluk oranı ile birim gelir (`yield` vs. `CASK`) dengesine bağlıdır.
- **"Aprondaki küçük bir cıvata veya plastik poşet önemsizdir."** Ölümcül bir yanılgıdır. FOD (Foreign Object Debris) jet motoruna emilerek motor arızasına, lastik patlamasına veya yüksek maliyetli uçak hasarına yol açar.
- **"Gecikmeyi kapatmak için yer kontrol listesi kısaltılabilir."** Yanlıştır. Havacılık tarihindeki pek çok kaza, zaman baskısı altında atlanan küçük bir doğrulama (kapı/pin/loadsheet kontrolü) zinciriyle başlamıştır.

---

## 6. Öz Değerlendirme Soruları

1. **Kapasite ve Verimlilik:** 200 koltuklu bir uçakla 1.000 km'lik uçuşta 160 yolcu taşınırsa $\text{ASK}$, $\text{RPK}$ ve $\text{LF}$ değerleri kaç olur? *(İpucu: $\text{LF} = 160/200$.)*
2. **DGR (Tehlikeli Maddeler):** Bir yolcunun kayıtlı bagajında yüksek kapasiteli yedek lityum iyon batarya taşıması neden uçuş emniyeti açısından kısıtlanır? *(İpucu: Kargo kompartımanında termal kaçak ve yangın müdahale kısıtı.)*
3. **Turnaround Kritik Yolu:** 35 dakikalık düşük maliyetli turnaround süresinde yakıt ikmali, temizlik ve yolcu inişi neden paralel/koordineli planlanmak zorundadır? *(İpucu: Sıralı işlem yapıldığında toplam sürenin aşılması.)*
4. **Hacimsel Ağırlık (Kargo):** Hava kargo ücretlendirmesinde neden yalnızca kilogram değil "hacimsel ağırlık" da hesaplanır? *(İpucu: Hafif ama büyük yer kaplayan yüklerin uçak hacim sınırını doldurması.)*
5. **Adil Kültür (Just Culture):** Bir yer hizmeti çalışanı istemeden bir kaportaya hafifçe sürttüğünde cezalandırılma korkusuyla olayı gizlerse SMS neden çöker? *(İpucu: Gizlenen küçük hasarın uçuşta büyüme riski.)*

---

## 7. Kademe 01 Uygulama Görevleri

1. **Kavram Haritası:** *Sivil Hava Ulaştırma İşletmeciliği* için en az 12 temel kavramı (ICAO, IATA, SHGM, SMS, Safety/Security, FOD, turnaround, slot, ASK, RPK, Load Factor, loadsheet) neden-sonuç oklarıyla görselleştirin.
2. **İlk İlkeler Çözümlemesi:** Hub-and-Spoke ile Point-to-Point ağ modellerini bağlantı sayısı, uçak kullanım süresi ve gecikme yayılımı açısından karşılaştırın.
3. **Başlangıç Problemi:** 220 koltuklu bir uçak için 2.000 km'lik rotada 187 yolcu, ortalama 3.100 TL bilet fiyatı ve belirlediğiniz ağırlık verileriyle $\text{ASK}$, $\text{RPK}$, $\text{LF}$, $\text{RASK}$ ve $\text{TOW}$ kontrolünü yapın.
4. **Literatür Özeti:** Aşağıdaki kaynakların havayolu ekonomisi, emniyet yönetimi (SMS) veya yer hizmetleri bölümlerinden birini okuyarak 300 kelimelik eleştirel özet hazırlayın.

---

## Kaynakça

- **R. Doganis** — *Flying Off Course: Airline Economics and Marketing*: ASK, RPK, Yield ve havayolu iş modelleri klasiği.
- **M. Bazargan** — *Airline Operations and Scheduling*: Filo planlama, turnaround, slot ve ağ optimizasyonu.
- **ICAO** — *Annex 14 (Aerodromes), Annex 17 (Security) ve Annex 19 (Safety Management / SMS)*: Uluslararası sivil havacılık standartları.
- **SHGM / IATA** — *Yer Hizmetleri, DGR ve Slot Uygulama Talimatları*: Ulusal ve küresel operasyonel mevzuat.
- **M. Groover / T. R. Chandrupatla** — *Automation, Production Systems & Quality Control*: Süreç kontrolü ve hata önleme yaklaşımı.
