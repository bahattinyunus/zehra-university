[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Havacılık Sporları: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Havacılık Sporları · Kademe 06 Ders ve Uygulama Modülü*

> *“Mükemmellik tek seferlik bir eylem değil; ölçülü antrenman, misafirperverlik ve sürekli disiplinin alışkanlığıdır.” — **Aristoteles***

Bu modül, **Havacılık Sporları** (yamaç paraşütü, yelken kanat, planör, sıcak hava balonu, serbest paraşütçülük ve model uçak/İHA sporları) alanındaki aerodinamik, meteoroloji ve uçuş emniyeti birikimini; **FAI**, **THK**, **SHGM**, **EASA** ve **APPI** lisanslama standartları ile Emniyet Yönetim Sistemi (**SMS**) protokollerine dönüştürür.

---

## 1. Küresel ve Ulusal Standartlar Matrisi

Havacılık sporları yüksek risk-yüksek disiplin gerektiren bir alandır; uçuş güvenliği ve ticari tandem operasyonları uluslararası sivil havacılık ve hava sporları kuruluşlarının sıkı denetimine tabidir.

| Kategori | Standart / Sertifikasyon | Yetkili Kurum | Teknik Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Uluslararası Lisans Denkliği** | **FAI IPPI Kartı (Stage 1–5) & Sporting Licence** | FAI (CIVL / IGC / IPC) | Yamaç paraşütü, planör ve paraşütte dünya çapında pilot seviye denkliği ve uluslararası yarışma/rekor uçuş iznidir. |
| **Ulusal Eğitim & Sertifika** | **THK P1–P5 (Yamaç Paraşütü) / S1–S5 / Planör** | THK / THSF | Türkiye Hava Kurumu ve Türkiye Hava Sporları Federasyonu bünyesinde başlangıçtan eğitmenliğe ve tandem (T1–T2) kademelerine geçiş sistemidir. |
| **Sivil Havacılık & Balon/İHA** | **SHGM Ticari Balon / İHA-0..2 / Uçuş İzni** | SHGM / ICAO | Hava sahası kullanımı, NOTAM takibi, ticari balon pilot lisansı ve sportif/tarımsal İHA tescil ve pilotaj ruhsatlarıdır. |
| **Kanat / Ekipman Sertifikası** | **EN 926-1/2 (A-B-C-D) & LTF** | CEN / DHV / EAPR | Yamaç paraşütü kanatlarının yük dayanım testi (EN 926-1) ve uçuşta kapanma/toparlanma davranış sınıflandırmasıdır (EN 926-2). |
| **Yedek Paraşüt & Kask** | **EN 12491 (Yedek) / EN 966 (Hava Sporu Kaskı)** | CEN / TÜV | Yedek paraşüt açılma süresi/çöküş hızı (< 5,5 m/s) ve kask darbe emilim standartlarıdır. |
| **Emniyet Yönetim Sistemi** | **ICAO Annex 19 (SMS) & ISO 45001** | ICAO / ISO | Risk matrisi, ramak kala (near-miss) raporlama, tandem uçuş öncesi çeklist ve meteorolojik iptal eşikleridir. |
| **Uluslararası Eğitmenlik** | **APPI / USPA (Paraşüt) / WADA Uyumu** | APPI / USPA / WADA | Ticari tandem merkezleri, uluslararası dropzone güvenliği ve yarışmalarda temiz spor/alkol-madde sıfır tolerans kurallarıdır. |

---

## 2. Sınav, Uçuş Emniyeti ve Meteoroloji Yetkinlik Planı

THK/THSF eğitmenlik, FAI yarışma hakemliği ve ticari uçuş operasyon yöneticiliği için önerilen hazırlık dağılımı:

1. **Aerodinamik ve Uçuş Mekaniği (%25):** Taşıma/sürükleme (L/D polar eğrisi), hücum açısı, stall/spin, asimetrik kapanma ve ağırlık-yükleme etkisi.
2. **Mikrometeoroloji ve Termal/Dalga Analizi (%25):** Rüzgar gradyanı, rotor türbülansı, bulut tabanı/CB (kümülonimbus) riskleri, METAR/TAF ve Skew-T okuma.
3. **Hava Hukuku, Navigasyon ve NOTAM (%25):** Hava sahası sınıfları (A–G), öncelik/geçiş hakları, GNSS/FLARM çarpışma önleme ve acil durum frekansları.
4. **SMS, İnsan Faktörleri ve İlk Yardım (%25):** Hipoksi (> 3.000 m), yorgunluk/karar tuzakları (get-there-itis), ekipman yıllık/2 yıllık periyodik bakım ve travma ilk yardımı.

---

## 3. Çözümlü Uygulama Vakası: Yamaç Paraşütü Karşı Rüzgar Menzili ve Süzülüş (Glide Ratio) Hesabı

**Senaryo:** Bir EN-B sınıfı yamaç paraşütü kanadının durgun havada trim hızı **v_hava = 36 km/saat** (`10,0 m/s`) ve bu hızdaki çöküş hızı **v_çök = 1,25 m/s**'dir (durgun hava süzülüş oranı L/D = `10,0 ÷ 1,25 = 8,0`). Pilot, iniş alanından **h = 800 m** yüksekte ve rüzgar altı yönünde bulunmaktadır. Uçuş koridorunda **w = 14,4 km/saat** (`4,0 m/s`) sabit **karşı rüzgar** (headwind) esmektedir. Güvenlik protokolü (SMS) gereği iniş alanına ulaşım hesabında **%20 emniyet rezervi** ayrılacaktır.

**Çözüm:**
1. **Net Yer Hızı ve Toplam Havada Kalış Süresi:**
   - Net yer hızı: `v_yer = v_hava − w = 10,0 − 4,0 = 6,0 m/s` (`21,6 km/saat`).
   - 800 m irtifadan yere inme süresi (termal/bastırıcı yok varsayımıyla):
     `t = 800 m ÷ 1,25 m/s = 640 saniye` (≈ `10 dk 40 sn`).
2. **Durgun Hava vs. Karşı Rüzgar Menzili ve Efektif L/D:**
   - Durgun havada teorik menzil: `10,0 m/s × 640 s = 6.400 m` (`6,40 km`).
   - Karşı rüzgarda gerçek menzil: `6,0 m/s × 640 s = 3.840 m` (`3,84 km`).
   - Karşı rüzgardaki efektif süzülüş oranı: `3.840 ÷ 800 = 4,80` (8,0'dan **%40** düşüş!).
3. **Emniyet Rezervi Dahil Güvenli Planlama Menzili:**
   `3,84 km × (1 − 0,20) ≈ 3,07 km`.
   *(Operasyonel Karar: Pilot kalkıştan veya vadiden çıkmadan önce iniş alanı mesafesi 3,07 km'yi aşıyorsa acil/yedek iniş alanı belirlemeli; ayrıca bastırıcı hava akımı riskine karşı polar hız çubuğu (speed bar) kullanımının çöküş hızını artırarak süzülüş oranına etkisini dikkate almalıdır.)*

---

## 4. Profesyonel Portfolyo Kontrol Listesi

- [ ] **Uçuş Kayıt Defteri (Logbook) & İPPİ/THK Belgeleri:** Onaylı uçuş saatleri, kalkış/iniş lokasyonları, SIV (uçuş güvenliği manevra) eğitimi ve yedek katlama kayıtları.
- [ ] **Ekipman Bakım ve Porozite Dosyası:** Kanat kumaş geçirgenlik testi (EN 926), ip kopma dayanım raporu, harness karabina ömrü (5–10 yıl) takibi.
- [ ] **Operasyonel SMS & Risk Matrisi:** Tandem uçuş öncesi meteo limitleri (ör. maks. kalkış rüzgarı/gust farkı), kalkış/iniş iptal kriterleri ve kurtarma koordinasyonu.
- [ ] **METAR/TAF ve Hava Sahası Brifing Örneği:** Seçili bir uçuş bölgesi için NOTAM, CTR/TMA tavan limitleri ve termal tahmin özeti.

---

## 5. Kariyer Merdiveni ve Öz Değerlendirme

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Başlangıç/Orta Seviye Pilot / Saha Destek | Ekipman kontrolü, meteoroloji gözlemi, radyo koordinasyonu ve temel uçuş. |
| **Kıdemli (L5)** | Ticari Tandem Pilotu / Uçuş Eğitmeni | Yolcu güvenliği, başlangıç-orta eğitim müfredatı ve SIV destek görevi. |
| **Lider (L6)** | Uçuş Okulu Müdürü / Yarışma Direktörü (Meet Dir.) | FAI Cat 2 yarışma organizasyonu, SMS denetimi, rota/hava sahası izinleri. |
| **Üst Düzey (L7+)** | Baş Uçuş Eğitmeni / Hava Sporları Emniyet Direktörü | Ulusal lisanslama politikaları, kaza inceleme ve havacılık turizmi stratejisi. |

### Öz Değerlendirme Soruları
1. EN 926-2 standardına göre EN-A ile EN-D sınıfı yamaç paraşütü kanatları arasındaki pasif güvenlik ve pilot müdahale gereksinimi farkını açıklayınız.
2. Yamaç paraşütü ve balon uçuşlarında rüzgar altı (lee-side) rotor türbülansı neden en tehlikeli mikrometeorolojik risklerden biridir?
3. ICAO Annex 19 Emniyet Yönetim Sistemi (SMS) çerçevesinde cezalandırmayan (just culture) ramak kala raporlama kültürünün kazaları azaltmadaki rolü nedir?
4. Karşı rüzgar hızının `4,0 m/s`'den `7,0 m/s`'ye çıkması durumunda verilen örnekteki güvenli planlama menzili (%20 rezervle) kaç km'ye düşer? Hesaplayınız.

---

## Kaynakça
- FAI (Fédération Aéronautique Internationale). *Sporting Code — Section 7 (Hang Gliding & Paragliding) / IPPI Card System*.
- CEN. *EN 926-1/2 (Paragliding equipment)*, *EN 12491 (Emergency parachutes)* & *EN 966 (Helmets for airborne sports)*.
- ICAO. *Annex 19 — Safety Management (SMS)*.
- Sivil Havacılık Genel Müdürlüğü (SHGM). *SHT-Balon, SHT-İHA ve Hava Sahası/NOTAM Talimatları*.
- Türk Hava Kurumu (THK) / THSF. *Yamaç Paraşütü ve Hava Sporları Eğitim Yönetmelikleri*.
