[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 TON OS Ekosistemi: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *TON OS Ekosistemi · Kademe 06 Ders ve Uygulama Modülü*

> *“Merkeziyetsiz bir işletim sistemi ekosisteminde güven, marka beyanıyla değil; açık spesifikasyon, biçimsel doğrulama ve kriptografik olarak tekrarlanabilir denetimle kazanılır.”*

Bu modül, **TON OS Ekosistemi** (The Open Network, TVM akıllı sözleşmeleri, asenkron aktör modeli, sharding ve merkeziyetsiz depolama/DNS bileşenleri) kapsamındaki yazılım geliştirme ve mimari bilgiyi uluslararası güvenlik standartlarına, akıllı sözleşme denetim metodolojilerine ve doğrulanabilir bir mühendislik portfolyosuna dönüştürür.

---

## 1. Standartlar, Protokol Spesifikasyonları ve Güvenlik Matrisi

| Kategori | Standart / TEP / Sertifikasyon | Kurum / Topluluk | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **TON Token Standartları** | **TEP-74 (Jetton) & TEP-62 (NFT)** | TON Foundation | Değiştirilebilir (Jetton) ve benzersiz (NFT) varlık cüzdan/kontrat arayüzleri. |
| **Kimlik & İmza Standartları** | **TEP-64 (Metadata) & TON Connect 2.0** | TON Foundation | Cüzdan bağlantısı, off-chain metadata bütünlüğü ve işlem imzalama protokolü. |
| **Kriptografi & Güvenlik** | **FIPS 186-5 (Ed25519) & SHA-256** | NIST | TON cüzdan anahtar çiftleri, hücre (Cell) hash ağaçları ve Merkle doğrulama. |
| **Akıllı Sözleşme Güvenliği** | **SCSVS / OWASP Smart Contract Top 10** | OWASP | Yarış durumu, bounce yönetimi, gas tükenmesi ve erişim kontrol denetimi. |
| **Kurumsal Bilgi Güvenliği** | **ISO/IEC 27001 & SOC 2 Type II** | ISO / AICPA | Anahtar yönetimi (HSM/MPC), düğüm altyapısı ve kurumsal saklama (custody) uyumu. |
| **Yazılım Kalite ve Test** | **ISO/IEC 25010 & IEEE 829** | ISO / IEEE | Birim, fuzzing ve entegrasyon test kapsamı ile hata sınıflandırma disiplini. |
| **Finansal Uyum ve Risk** | **FATF Travel Rule & MiCA (AB 2023/1114)** | FATF / AB | Sanal varlık hizmet sağlayıcıları (VASP) için şeffaflık, rezerv ve uyumluluk. |
| **Açık Kaynak Lisanslama** | **LGPL-2.1 / MIT / Apache 2.0** | OSI | Çekirdek düğüm, SDK ve dApp bileşenlerinde yasal yeniden kullanım güvencesi. |

---

## 2. TON/TVM Özelinde Denetim ve Sertifikasyon Hazırlık Alanları

Asenkron mesajlaşma mimarisi nedeniyle TON üzerinde yapılan bir güvenlik denetimi, senkron EVM denetimlerinden yapısal olarak farklıdır:

1. **Asenkron Aktör Modeli ve Mesaj Güvenliği (%30):** Her mesajın bağımsız işlem oluşturması, `bounced` (geri seken) mesajların idempotent işlenmesi, kısmi durum güncellemelerinde telafi (rollback/compensation) mantığı.
2. **Gas, Depolama Ücreti ve DoS Dayanımı (%25):** `storage_fee` nedeniyle kontratın donmasını (freeze) önleme, `fwd_fee` hesaplamaları, sınırsız sözlük (`Hashmap`) büyümesine karşı sayfalama ve `accept_message()` kötüye kullanım koruması.
3. **TEP Uyumluluğu ve Erişim Kontrolü (%25):** TEP-74 `internal_transfer` çağrılarında gönderen jetton cüzdan adresinin deterministik doğrulanması, admin/owner yetkilerinin ayrıştırılması ve upgrade kilitleme.
4. **Kriptografi, Anahtar Yönetimi ve Altyapı (%20):** Ed25519 imza tekrar saldırısı (`seqno` / `valid_until` / `subwallet_id`) önlemleri, RPC düğüm yedekliliği ve CI/CD tekrarlanabilir derleme (FunC/Tact/Tolk → BoC hash eşleştirmesi).

---

## 3. Çözümlü Mühendislik Vakası: TON Depolama Ücreti ve Gas Bütçesi Hesabı

**Senaryo:** Bir TEP-74 Jetton ana kontratı ve bağlı kullanıcı cüzdan kontratları yüksek hacimli dağıtım yapacaktır. Bir Jetton cüzdan kontratı `800 bit` veri ve `2` hücre (cell) kaplamaktadır. Temel çalışma zinciri (workchain `0`) varsayılan parametrelerinde depolama birim fiyatı saniyede bit başına yaklaşık `bit_price_ps = 1` (ölçek $2^{16}$) ve hücre başına `cell_price_ps = 500` (ölçek $2^{16}$) kabul edilsin. Tek bir transfer zinciri (kullanıcı → kaynak jetton cüzdanı → hedef jetton cüzdanı → bildirim) için tahmini toplam hesaplama/iletme gas maliyeti `0,05 TON`'dur.

**Çözüm:**

1. **Yıllık Depolama Ücreti (1 Yıl = $31\,536\,000\ \text{s}$):**
   $$\text{storage\_fee} = \frac{(N_{\text{bits}} \cdot p_{\text{bit}} + N_{\text{cells}} \cdot p_{\text{cell}}) \cdot \Delta t}{2^{16}}$$
   $$\text{Pay} = (800 \times 1 + 2 \times 500) \times 31\,536\,000 = 1\,800 \times 31\,536\,000 = 5{,}67648 \times 10^{10}$$
   $$\text{storage\_fee} = \frac{5{,}67648 \times 10^{10}}{65\,536} \approx 866\,162\ \text{nanoTON} \approx \mathbf{0{,}000866\ \text{TON/yıl}}$$
   - (Not: Masterchain `-1` üzerindeki ücretler çalışma zincirinden yüzlerce kat yüksek olduğundan kullanıcı durumları mutlaka workchain `0`'da tutulmalıdır.)

2. **Minimum Kiralama Bakiyesi ve İletim Bütçesi:**
   - 5 yıllık kesintisiz donma koruması için cüzdanda tutulacak minimum rezerv: $5 \times 0{,}000866 \approx 0{,}00433\ \text{TON}$. Güvenlik marjı ile **0,01 TON** `state_init` / minimum bakiye bırakılır.
   - Bir Jetton transferinde `0,05 TON` gönderilip kullanılmayan fazlalığın `response_destination` adresine `excesses` (`op = 0xd53276db`) ile iade edilmesi kullanıcı kaybını önler.

3. **Güvenlik Doğrulama Kontrolü:**
   - 1.000.000 adet Jetton cüzdan kontratının yıllık toplam depolama maliyeti yaklaşık $866\ \text{TON/yıl}$ olur; bu durum kontrat tasarımında gereksiz dizi/metin saklamaktan kaçınılması gerektiğini sayısal olarak kanıtlar.

---

## 4. Profesyonel Portfolyo Kontrol Listesi ve Kariyer Merdiveni

- [ ] **TEP-74/TEP-62 Uyumlu Akıllı Sözleşme Deposu:** FunC/Tact kaynak kodu, deterministik BoC hash çıktısı ve %90+ kapsama oranlı Sandbox (TypeScript) test takımı.
- [ ] **Asenkron Hata Senaryosu & Bounce Raporu:** Yetersiz gas, geri seken mesaj ve tekrar saldırısı (replay) fuzzing test bulguları.
- [ ] **TON Connect 2.0 + Güvenlik Tehdit Modeli:** İstemci–cüzdan–düğüm veri akışı ve STRIDE tehdit analizi.
- [ ] **Düğüm İzleme ve Olay Müdahale Kitabı:** Liteserver/Toncenter yedekleme, anahtar rotasyonu ve SLA metrikleri.

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Akıllı Sözleşme / dApp Geliştirici | TEP uyumlu kontrat yazımı, Sandbox birim testleri ve TON Connect entegrasyonu. |
| **Kıdemli (L5)** | Senior TVM / Security Engineer | Asenkron protokol tasarımı, gas optimizasyonu ve dış denetim koordinasyonu. |
| **Lider (L6)** | Protocol Lead / Blockchain Architect | Çok parçalı (shard-aware) ölçekleme, köprü güvenliği ve doğrulayıcı operasyonu. |
| **Üst Düzey (L7+)** | Principal Researcher / CTO | Çekirdek VM/konsensüs standartları, kurumsal saklama ve düzenleyici uyum stratejisi. |

---

## 5. Öz-Değerlendirme Soruları

1. TON'un asenkron aktör modelinde iki aşamalı bir varlık takasında (swap) ikinci mesaj `bounced` olarak geri döndüğünde, ilk adımda güncellenmiş olan yerel durumun tutarsız kalmaması için hangi tasarım deseni uygulanır?
2. Bir TEP-74 Jetton cüzdanı `internal_transfer` mesajı aldığında gönderen adresin sahte bir kontrat olmadığını tek bir merkeziyetsiz işlemle (harici sorgu yapmadan) nasıl doğrular?
3. Kullanıcı bakiyeleri ve NFT öğeleri neden masterchain (`-1`) yerine basechain (`0`) üzerinde konuşlandırılmalıdır?
4. `accept_message()` çağrısını dış mesaj (`external_message`) işleyicisinde imza doğrulamasından önce çağırmak hangi kritik güvenlik açığına yol açar?
5. Bir kurumun MiCA ve ISO/IEC 27001 uyumu kapsamında TON cüzdan özel anahtarlarını saklamak için tekil yazılım cüzdanı yerine neden MPC/HSM ve çoklu imza (multisig) mimarisi tercih etmesi gerekir?

---

## Kaynakça

1. TON Foundation. *TON Enhancement Proposals (TEP-62, TEP-64, TEP-74) & TON Blockchain Technical Documentation*.
2. Durov, N. (2019). *TON Virtual Machine (TVM) Specification* & *Telegram Open Network Whitepaper*.
3. OWASP Foundation. *Smart Contract Security Verification Standard (SCSVS)*.
4. European Union. (2023). *Regulation (EU) 2023/1114 on Markets in Crypto-Assets (MiCA)*.
5. NIST. (2023). *FIPS 186-5: Digital Signature Standard (DSS)*.
6. ISO/IEC. (2022). *ISO/IEC 27001: Information security, cybersecurity and privacy protection*.
