[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Adli Bilişim Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Adli Bilişim Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Bir mahkeme salonunda teknik bulgunun değeri, ne kadar karmaşık bir araçla bulunduğuna değil; delil zincirinin bozulmadan, tekrarlanabilir ve doğrulanabilir biçimde korunduğuna bağlıdır.”*

Bu modül, **Adli Bilişim Mühendisliği** (disk/bellek/mobil/bulut adli incelemesi, olay müdahalesi, kötü amaçlı yazılım analizi ve bilirkişilik) alanındaki teknik birikimi ISO/IEC adli bilişim standartlarına, akreditasyon gereksinimlerine ve uluslararası geçerli mesleki sertifikasyonlara dönüştürür.

---

## 1. Küresel Adli Bilişim Standartları ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Dijital Delil Toplama** | **ISO/IEC 27037** | ISO/IEC | Dijital delilin tanımlanması, toplanması, edinimi ve korunması ilkeleri. |
| **Analiz ve Yorumlama** | **ISO/IEC 27041 · 27042 · 27043** | ISO/IEC | Yöntem uygunluğu, delil analizi/yorumlama ve olay inceleme süreç modeli. |
| **Adli Laboratuvar Akreditasyonu** | **ISO/IEC 17025 (Adli Kapsam)** | ISO / TÜRKAK | Adli laboratuvar yeterliliği, araç doğrulama ve ölçüm belirsizliği. |
| **Ulusal Ceza Usulü** | **5271 Sayılı CMK Madde 134** | T.C. Mevzuatı | Bilgisayarlarda, kütüklerde arama, kopyalama ve elkoymada hash/imaj şartı. |
| **Teknik Olay Müdahale** | **NIST SP 800-86 & SP 800-61** | NIST | Adli bilişim tekniklerinin olay müdahale yaşam döngüsüne entegrasyonu. |
| **Uygulamalı Sertifikalar** | **GIAC GCFE / GCFA / GNFA · EnCE** | SANS / OpenText | Disk/Windows, kurumsal olay müdahale, ağ trafiği ve bellek inceleme yetkinliği. |
| **Mobil & Bulut İnceleme** | **CCE · CHFI · CCO/CCPA** | ISFCE / EC-Council / Cellebrite | Şifreli mobil cihazlardan veri edinimi, SQLite/plist ve bulut günlük incelemesi. |
| **Araç Doğrulama** | **NIST CFTT & SWGDE Kılavuzları** | NIST / SWGDE | Donanım yazma engelleyici (write-blocker) ve adli yazılımların doğrulanması. |

---

## 2. Sertifikasyon Hazırlık ve Adli Kalite Odak Alanları

1. **Delil Bütünlüğü ve Delil Zinciri (%30):** Donanımsal yazma engelleyici (write-blocker) kullanımı, bit-stream imaj alma (`E01`/`AFF4`), çift kriptografik özet (SHA-256 + SHA-512), zaman damgası ve kesintisiz teslim tutanağı (*Chain of Custody*).
2. **Disk, Bellek (RAM) ve Dosya Sistemi Analizi (%25):** NTFS (`$MFT`, `$UsnJrnl`, `$LogFile`), ext4/APFS yapıları, silinmiş dosya kurtarma (*carving*), Windows kayıt defteri/Prefetch/EVTX ve Volatility ile uçucu bellek incelemesi.
3. **Ağ, Bulut ve Mobil İnceleme (%25):** PCAP zaman çizelgesi rekonstrüksiyonu, TLS oturum metaverileri, bulut denetim günlükleri (AWS CloudTrail, M365 Unified Audit Log) ve zaman dilimi (UTC) normalizasyonu.
4. **Hukuk, Bilirkişi Raporlama ve Kalite (%20):** CMK 134 usul kuralları, tarafsız/açıklanabilir rapor dili, alternatif hipotezlerin değerlendirilmesi ve NIST CFTT araç validasyon kayıtları.

---

## 3. Çözümlü Mühendislik Vakası: Bit-Stream İmaj Bütünlüğü, Süre ve Şifre/Hash Doğrulama Hesabı

**Senaryo:** Bir siber olay incelemesinde şüpheli sunucudan `2 TB` ($2 \times 10^{12}$ bayt) kapasiteli bir NVMe disk için donanım yazma engelleyici üzerinden `E01` formatında adli imaj alınacaktır. Yazma engelleyicinin sürdürülebilir okuma/yazma aktarım hızı `320 MB/s` (ondalık $3{,}2 \times 10^8\ \text{B/s}$), sıkıştırma oranı `%25` boyut azaltımı sağlamakta ancak SHA-256 hesaplaması kaynak ham veri üzerinden paralel yürütülmektedir. Olay mahallinde imaj alma sonrası ayrıca doğrulama (verify) geçişi yapılacaktır.

**Çözüm:**

1. **Ham Veri İmaj Alma ve Doğrulama Süresi:**
   - Tek geçiş (okuma + paralel sıkıştırma + hash):
     $$t_{\text{edinim}} = \frac{2 \times 10^{12}\ \text{B}}{3{,}2 \times 10^8\ \text{B/s}} = 6\,250\ \text{s} \approx \mathbf{1\ \text{saat}\ 44\ \text{dakika}\ 10\ \text{saniye}}$$
   - Çıktı `E01` dosya boyutu (%25 sıkıştırma ile): $2\,000\ \text{GB} \times 0{,}75 = \mathbf{1\,500\ \text{GB}}$ (hedef medya en az %20 boş alanla **2 TB** veya üstü olmalıdır).
   - Eğer ikinci aşama olarak yalnızca kaydedilen sıkıştırılmış imajın `320 MB/s` hızında yeniden açılıp hash doğrulaması yapılırsa:
     $$t_{\text{doğrulama}} \approx \frac{1{,}5 \times 10^{12}\ \text{B}}{3{,}2 \times 10^8\ \text{B/s}} = 4\,687{,}5\ \text{s} \approx \mathbf{1\ \text{saat}\ 18\ \text{dakika}}$$
   - Toplam saha edinim + doğrulama penceresi: yaklaşık **3 saat 3 dakika** (ekip planlamasında en az 3,5 saat ayrılır).

2. **Bütünlük ve Hukuki Geçerlilik Kontrolü:**
   - Kaynak diskin SHA-256 özeti ile imaj dosyasının (açılmış bit akışı) SHA-256 özeti bit-bazında eşit olmalıdır. MD5 tek başına çakışma saldırılarına açık olduğundan (RFC 6151) **asla tek başına** kullanılmamalı; SHA-256 (veya SHA-512) mutlaka zorunlu tutulmalıdır.
   - 5271 sayılı CMK m.134/4 uyarınca kopyadan bir nüsha ilgiliye verilerek hash değeri tutanağa geçirilir; zaman çizelgesinde cihazın BIOS saati ile referans NTP/UTC zamanı arasındaki fark (*clock skew*) saniye hassasiyetiyle not edilir.

---

## 4. Profesyonel Portfolyo Kontrol Listesi ve Kariyer Merdiveni

- [ ] **ISO/IEC 27037 Uyumlu Delil Zinciri ve İmaj Tutanağı:** Write-blocker seri no, dual SHA-256/512 çıktısı ve BIOS saat sapması kaydı.
- [ ] **Süper Zaman Çizelgesi (Super Timeline) Raporu:** Plaso/log2timeline ile üretilmiş, UTC normalize edilmiş olay rekonstrüksiyonu.
- [ ] **Uçucu Bellek (RAM) Analiz Defteri:** Volatility 3 çıktıları, şüpheli süreç/DLL enjeksiyonu ve IoC eşleştirmesi.
- [ ] **Bilirkişi Tarzı Teknik Rapor:** Yönetici özeti, araç/sürüm doğrulama tablosu, bulgular ve alternatif hipotez değerlendirmesi.

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Adli Bilişim / SOC Analisti | İmaj alma, temel disk/log analizi, delil zinciri ve raporlama desteği. |
| **Kıdemli (L5)** | Senior DFIR / Malware Engineer | Bellek analizi, fidye yazılımı kök neden incelemesi ve bulut adli soruşturması. |
| **Lider (L6)** | DFIR Team Lead / Baş Bilirkişi | ISO/IEC 17025 laboratuvar yönetimi, kritik kriz müdahalesi ve mahkeme beyanı. |
| **Üst Düzey (L7+)** | Principal Forensics Architect / Direktör | Ulusal/kurumsal adli bilişim stratejisi, araç validasyonu ve regülasyon liderliği. |

---

## 5. Öz-Değerlendirme Soruları

1. Uçucu bellek (RAM) incelemesi yapılmadan şüpheli bir sunucunun doğrudan fişinin çekilmesi ("pull the plug"), RFC 3227 "Uçuculuk Sırası" (Order of Volatility) açısından hangi kritik delillerin kalıcı kaybına yol açar?
2. 5271 sayılı CMK Madde 134 kapsamında dijital imaj alma sırasında hash değerinin tutanağa geçirilmemesi ve ilgili tarafa kopya verilmemesi yargılama sürecinde nasıl bir hukuki sonuç doğurur?
3. Yukarıdaki vakada disk kapasitesi `4 TB` olsaydı ve saha aktarım hızı USB 3.0 limitleriyle `160 MB/s`'ye düşseydi yalnızca ilk imaj alma süresi kaç saate çıkardı?
4. ISO/IEC 27037 ile ISO/IEC 27042 arasındaki görev ayrımı nedir? Laboratuvar dışı bir olay müdahale uzmanının hangi standartla uyumlu hareket etmesi önceliklidir?
5. Bir adli inceleme raporunda yalnızca MD5 hash kullanılması yerine neden SHA-256/SHA-512 birlikte önerilir?

---

## Kaynakça

1. ISO/IEC. (2012). *ISO/IEC 27037: Guidelines for identification, collection, acquisition and preservation of digital evidence*.
2. ISO/IEC. (2015). *ISO/IEC 27042: Guidelines for the analysis and interpretation of digital evidence*.
3. NIST. (2006). *SP 800-86: Guide to Integrating Forensic Techniques into Incident Response*.
4. T.C. Mevzuatı. *5271 Sayılı Ceza Muhakemesi Kanunu (Madde 134 – Bilgisayarlarda Arama, Kopyalama ve Elkoyma)*.
5. IETF. (2002). *RFC 3227: Guidelines for Evidence Collection and Archiving*.
6. Casey, E. (2011). *Digital Evidence and Computer Crime* (3rd ed.). Academic Press.
