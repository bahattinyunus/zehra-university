[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Dijital Tiyatro: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Dijital Tiyatro · Kademe 06 Ders ve Uygulama Modülü*

> *“Teknoloji sahneyi devralmak için değil, insan varlığını ve canlı karşılaşmayı daha derin bir algı eşiğine taşımak için vardır.” — **Robert Lepage***

Dijital tiyatro ve canlı gösteri teknolojileri; gerçek zamanlı medya sunucularını, ağ tabanlı ışık ve ses protokollerini, yüksek gerilim/askı (rigging) güvenliğini ve hibrit yayın altyapılarını birleştiren yüksek riskli bir disiplinlerarası alandır. Bu modül, **Dijital Tiyatro** öğrencilerinin ve uygulayıcılarının **DMX512/sACN**, **SMPTE ST 2110**, **OSC**, **Dante**, **EN 17206** ve **WCAG 2.2** gibi uluslararası sahne endüstrisi standartlarını eksiksiz kavramasını sağlar.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Yürütücü Kurum | Teknik Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Sahne Işık Kontrolü** | **ANSI E1.11 (DMX512-A) / RDM / sACN (E1.31)** | ESTA / ANSI | 512 kanallı evrensel ışık/efekt kontrolü, çift yönlü cihaz izleme (RDM) ve Gigabit Ethernet üzerinden çok evrenli aktarım. |
| **Medya & Zaman Senkronu** | **SMPTE ST 2110 / ST 2059 (PTP) / LTC** | SMPTE | Sıkıştırılmamış IP tabanlı video/ses/meta veri aktarımı ve milisaniye altı (sub-ms) sahne-zaman kodu eşitlemesi. |
| **Ağ Ses Sistemleri** | **AES67 / Audinate Dante Certification (Level 1–3)** | AES / Audinate | Düşük gecikmeli (< 1 ms) dijital ses yönlendirme, yedekli (primary/secondary) ağ mimarisi ve canlı tiyatro mikrofon yönetimi. |
| **Etkileşim Protokolleri** | **OSC (Open Sound Control) / Art-Net 4 / MIDI 2.0** | CNMAT / Artistic Licence / MMA | TouchDesigner, Unreal Engine, QLab ve hareket yakalama sistemleri arasında düşük gecikmeli tetikleme dili. |
| **Sahne Güvenliği & Rigging** | **EN 17206 / ANSI E1.4 / ETCP Certification** | CEN / ESTA / ETCP | Sahne kaldırma sistemleri, motorlu traversler, yük faktörleri ve canlı performans sırasında tavan güvenliği sertifikasyonu. |
| **Canlı Gösteri & Medya** | **Disguise / Notch / QLab Specialist** | Disguise / Notch / Figure 53 | Projeksiyon haritalama (projection mapping), kamera takipli XR sahneler ve otomatik gösteri yürütme (show control). |
| **Lazer & LED Güvenliği** | **IEC 60825-1 / EN 62471** | IEC / CENELEC | Seyirciye dönük lazer ve yüksek lümenli LED ekranların göz sağlığı, fotobiyolojik güvenlik ve ışığa duyarlı nöbet sınırları. |
| **Erişilebilirlik & Yayın** | **WCAG 2.2 AA / TS 9111 / ISO/IEC TS 20071-25** | W3C / TSE / ISO | Üst yazı (surtitling), işitme döngüsü (induction loop), canlı sesli betimleme ve çevrimiçi akış erişilebilirliği. |
| **Telif & Dijital Haklar** | **5846 sayılı FSEK / KVKK / GDPR** | TBMM / KVKK | Canlı yayın kaydı hakları, oyuncu biyometrik/hareket yakalama (mocap) verilerinin korunması ve seyirci izni. |

---

## 2. Sertifikasyon ve Teknik Yeterlilik Sınav Hazırlık Planı

Canlı etkinlik ve dijital sahne mühendisliği alanında sertifikasyona hazırlanan bir uzman için dört temel değerlendirme ekseni:

1. **Ağ Mimarisi ve Protokol Hakimiyeti (%25):** VLAN ayrımı (Işık/sACN, Ses/Dante, Video/NDI-SMPTE, Kontrol/OSC), IPv4 alt ağ planlaması, multicast IGMP snooping ve yedeklilik (failover) topolojileri.
2. **Gerçek Zamanlı Görsel-İşitsel Tasarım (%25):** Projeksiyon optik hesabı (atım oranı / throw ratio, piksel yoğunluğu, ANSI lümen bütçesi), medya sunucusu genlock/frame-sync ve çok kanallı uzamsal ses (Dolby Atmos / d&b Soundscape / Ambisonics).
3. **Sahne Güvenliği, Elektrik ve Yasal Uyumluluk (%25):** EN 17206 yük sınırları, üç fazlı güç dağıtımı, topraklama (ground loop önleme), lazer güvenliği ve yangına dayanıklı (EN 13501-1 B1) dekor/perde sınıfı.
4. **Show Control ve Canlı Kriz Yönetimi (%25):** SMPTE zaman koduna bağlı otomatik sahne akışı (cue stack), canlı performans sırasında yedek sunucuya kesintisiz geçiş ve teknik rider (technical rider) dokümantasyonu.

---

## 3. Çözümlü Stüdyo Vaka Senaryosu: Hibrit Sahne Ağ Çöküşü ve Senkron Kaybı

**Senaryo:** 600 kişilik bir black-box sahnede, projeksiyon haritalama, canlı kamera takibi (NDI), 18 kanallı kablosuz mikrofon (Dante) ve 64 hareketli ışık armatürü (sACN) aynı anda çalışan hibrit bir dijital tiyatro oyununun genel provasında üç sorun yaşanır: (1) Projeksiyon ve LED duvar görüntüleri arasında yaklaşık 90 ms (yaklaşık 2–3 kare) gecikme, (2) Işık masasının rastgele anlarda donması ve titreme (flicker), (3) Oyuncunun hareket sensörü verisi tetiklendiğinde Dante sesinde çıtırtı (packet drop).

**Adım Adım Çözüm:**
1. **Ağ Segmentasyonu (VLAN + QoS):** Tüm cihazların aynı düz (flat) Ethernet switch üzerinde olduğu tespit edilir. Yönetilebilir L2+/L3 switch üzerinde 4 ayrı VLAN kurulur: `VLAN 10` (Dante — DSCP EF yüksek öncelik), `VLAN 20` (sACN/Art-Net), `VLAN 30` (Video/NDI), `VLAN 40` (OSC/Kontrol). `VLAN 20` ve `VLAN 30` için **IGMP Snooping ve Querier** aktif edilerek multicast fırtınasının ışık masasını boğması engellenir.
2. **Zaman ve Kare Eşitleme (Genlock & PTP):** Medya sunucularının ve kameraların serbest çalışma modunda (free-run) olduğu görülür. Merkezi bir ana saat üreticisi (master sync generator) üzerinden tüm kameralar ve medya çıkışları **Tri-Level Sync / 50 Hz (PAL)** genlock hattına, Dante ses ağı ise **PTP v1/v2** saatine kilitlenir. Video gecikmesi 90 ms'den 1 kare altına (< 20 ms) düşer.
3. **Sınırlandırma ve Güvenli Yedeklilik:** DMX/sACN yenileme hızı kararlı **30 Hz** düzeyinde tutulur, OSC sensör veri hızı 120 Hz'den 60 Hz'e yumuşatılır ve Dante için **Primary/Secondary** fiziksel yedek kablo hattı devreye alınır.
4. **Hukuki ve Erişilebilirlik Kontrolü:** Canlı çevrimiçi akışa katılan seyirciler için senkron üst yazı (EBU-TT) ve salonda ses-görsel kayıt bilgilendirme panosu (KVKK aydınlatma metni) tamamlanır.

**Sonuç:** Genel prova ve prömiyer temsili sıfır paket kaybı, kesintisiz ışık-ses senkronu ve tam yedekli altyapıyla gerçekleştirilir.

---

## 4. Profesyonel Dijital Sahne Portfolyo ve Technical Rider Kontrol Listesi

- [ ] **Ağ ve Sinyal Akış Şeması (Signal Flow Diagram):** Ses, ışık, video, OSC ve yedeklilik hatlarının ISO sembolleriyle çizilmiş tam diyagramı.
- [ ] **Projeksiyon ve Rigging Planı:** Atım oranı hesabı, ışık açıları ve EN 17206 uyumlu asma yük dağılım tablosu.
- [ ] **Show Control Cue Listesi:** SMPTE zaman kodu, QLab/Disguise/GrandMA tetikleme eşleştirmeleri ve manuel acil durum geçiş (panic) protokolü.
- [ ] **Kayıt, Telif ve Biyometrik Veri Politikası:** Hareket yakalama ve canlı yayın arşiv haklarını belgeleyen onay formları.

---

## 5. Dijital Tiyatro Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Endüstriyel Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Video Tech / Sound-Light Operator / Stage Crew | Sahne kurulumu, DMX/sACN adresleme, projeksiyon kalibrasyonu ve prova cue takibi. |
| **Kıdemli (L5)** | Media Server Operator / Interactive Artist / Lighting Programmer | TouchDesigner/Disguise/Unreal programlama, ağ VLAN yönetimi ve canlı gösteri yürütme. |
| **Lider (L6)** | Technical Director / Show Caller / Projection Designer | Tüm sahne teknolojilerinin entegrasyonu, ETCP/EN 17206 güvenlik onayı ve teknik rider yönetimi. |
| **Üst Düzey (L7+)** | Creative Technologist / Artistic Producer / Head of Stage Tech | Çoklu mekân festival altyapısı, uluslararası turne bütçesi ve XR/hibrit sahne stratejisi. |

---

## 6. Öz Değerlendirme Soruları

1. Aynı Gigabit Ethernet switch üzerinde **Dante** ses, **sACN** ışık ve **NDI** video trafiğini VLAN ayrımı ve IGMP Snooping olmadan çalıştırmak canlı performansta hangi arızalara neden olur?
2. **SMPTE ST 2110** ile **ST 2059 (PTP)** birlikteliği, geleneksel SDI kablolamasına kıyasla büyük ölçekli dijital tiyatro ve XR prodüksiyonlarında nasıl bir esneklik sunar?
3. Bir projeksiyon haritalama tasarımında ortam ışığı, perde kazancı (screen gain) ve atım oranı (throw ratio) yanlış hesaplanırsa sahnede hangi görsel kayıplar oluşur?
4. **EN 17206** standardı kapsamında canlı seyirci üzerinde hareket ettirilen motorlu sahne elemanları için hangi temel güvenlik önlemleri ve belgeleme zorunludur?
5. Bir oyuncunun hareket yakalama (mocap) ve ses verisinin arşivlenerek yapay zekâ veya sonraki sezonlarda yeniden kullanılması **5846 sayılı FSEK** ve **KVKK** açısından hangi izinleri gerektirir?

---

## Kaynakça

- ESTA Technical Standards Program. *ANSI E1.11 (DMX512-A), ANSI E1.31 (sACN) ve ETCP Sertifikasyon Standartları*.
- Society of Motion Picture and Television Engineers (SMPTE). *ST 2110 & ST 2059 Professional Media Over Managed IP Networks*.
- CEN (European Committee for Standardization). *EN 17206: Entertainment Technology — Machinery for Stages and Other Production Areas*.
- Audinate. *Dante Certification Program Curriculum (Levels 1–3)*.
- IEC. *IEC 60825-1: Safety of Laser Products*.
- Dixon, S. (2007). *Digital Performance: A History of New Media in Theater, Dance, Performance Art, and Installation*. MIT Press.
