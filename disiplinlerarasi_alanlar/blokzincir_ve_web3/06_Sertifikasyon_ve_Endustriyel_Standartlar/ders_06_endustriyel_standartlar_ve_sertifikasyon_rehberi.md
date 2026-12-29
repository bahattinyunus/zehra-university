[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Blokzincir ve Web3: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Blokzincir ve Web3 · Kademe 06 Ders ve Uygulama Modülü*

> *“Dağıtık sistemlerde güven, sözleşmelerin geri alınamazlığı nedeniyle kod kalitesinin ve biçimsel doğrulamanın en yüksek standardını zorunlu kılar.”*

Bu modül, **Blokzincir ve Web3** alanında geliştirilen akıllı sözleşmelerin, Katman-1/Katman-2 protokollerinin, cüzdan ve saklama (custody) altyapılarının ve tokenize varlık sistemlerinin küresel güvenlik, uyumluluk, kimlik ve düzenleyici standartlarla entegrasyonunu kapsar.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Akıllı Sözleşme Güvenliği** | **CCSS (CryptoCurrency Security Standard) / SCSVS** | C4 / OWASP | Kripto anahtar üretimi, saklanması, yedeklenmesi ve akıllı sözleşme güvenlik doğrulama standardı. |
| **Token ve Arayüz Standartları** | **ERC-20 / ERC-721 / ERC-1155 / ERC-4337** | Ethereum (EIP) | Fungible, NFT, çoklu token ve hesap soyutlama (Account Abstraction) birlikte çalışabilirlik protokolleri. |
| **Merkeziyetsiz Kimlik** | **W3C DID 1.0 & Verifiable Credentials (VC)** | W3C | Öz-egemen kimlik (SSI) ve kriptografik olarak doğrulanabilir yetki/kimlik belgeleri. |
| **Blokzincir Terminolojisi & Gizlilik** | **ISO/TC 307 (ISO 22739 / 23257)** | ISO | Dağıtık defter teknolojileri (DLT) referans mimarisi, yönetişim ve birlikte çalışabilirlik çerçevesi. |
| **AB Kripto Varlık Düzenlemesi** | **AB MiCA (2023/1114)** | AB | Kripto varlık hizmet sağlayıcıları (CASP), sabitkoin rezervleri ve teknik izahname (whitepaper) uyumu. |
| **Kara Para Aklamayı Önleme** | **FATF Travel Rule (Rec. 16)** | FATF / MASAK | Belirli eşik üzeri sanal varlık transferlerinde gönderen/alıcı bilgisinin güvenli iletimi. |
| **Anahtar Yönetimi ve Donanım** | **FIPS 140-3 Seviye 3 / ISO 27001** | NIST / ISO | Kurumsal HSM/MPC cüzdanlarda donanımsal anahtar güvenliği ve bilgi güvenliği yönetim sistemi. |
| **Mesleki Sertifikasyon** | **CBP / CBS / Smart Contract Auditor** | C4 / ConsenSys | Blokzincir mimarisi, kriptografi ve denetim yetkinlik sertifikaları. |

---

## 2. Teknik Uyumluluk Mimarisi ve Doğrulama Çerçevesi

Üretim düzeyinde bir Web3 protokolünün ana ağa (mainnet) çıkışı dört denetim katmanıyla onaylanır:

1. **Çoklu Güvenlik Analizi (OWASP Smart Contract Top 10):** Yeniden giriş (*reentrancy*), erişim kontrolü açığı, fiyat kâhini (oracle) manipülasyonu, tamsayı/yuvarlama hataları ve flaş kredi saldırılarına karşı statik analiz (`Slither`), sembolik yürütme (`Mythril`) ve bulanık test (`Foundry Fuzzing` / `Echidna`) uygulanır.
2. **Ekonomik ve Değişmez (Invariant) Doğrulama:** DeFi protokollerinde toplam borç/teminat oranı, arz-bakiye denkliği ve tasfiye eşikleri **invariant testing** ve **biçimsel doğrulama** (Certora/Halmos) ile en az milyonlarca rastgele işlem dizisinde sınanır.
3. **Anahtar Saklama ve Çoklu İmza (CCSS Seviye 3):** Yönetici (`owner/admin`) ve yükseltilebilir vekil (*proxy upgrade*) yetkileri tek bir EOA cüzdanında tutulamaz; en az `3/5` veya `4/7` donanım cüzdanlı çoklu imza (**multisig**) + zaman kilidi (`Timelock ≥ 48 saat`) kullanılır.
4. **Düzenleyici ve Veri Gizliliği Uyumu (MiCA & KVKK/GDPR):** Zincir üstüne (on-chain) asla ham kişisel veri yazılmaz; yalnızca tuzlanmış özet (*salted hash*) veya sıfır bilgi kanıtı (ZKP) taahhüdü saklanarak "unutulma hakkı" ihlali önlenir.

---

## 3. Çözümlü Mühendislik Vakası: BFT Konsensüs Hata Toleransı ve Köprü/Çoklu İmza Risk Analizi

**Senaryo:** Kurumsal bir izinli/hibrit Katman-1 ağı **Bizans Hata Toleranslı (BFT / Tendermint-PBFT)** konsensüs kullanmaktadır. Ağda `n = 22` doğrulayıcı (validator) düğüm bulunmaktadır. Güvenliği (*safety*) ve canlılığı (*liveness*) kaybetmeden ağın tolere edebileceği maksimum kötü niyetli/çevrimdışı düğüm sayısını (`f`) ve kesinlik (finality) için gereken minimum oy sayısını hesaplayınız. Ayrıca bir DeFi kasasında `20 milyon USD` kilitli değer (TVL) varken `2/3` multisig ile `4/7` donanım multisig tasarımını güvenlik marjı açısından karşılaştırınız.

**Çözüm:**
1. **BFT düğüm toleransı (`n ≥ 3f + 1`):**
   $$f = \left\lfloor \frac{n - 1}{3} \right\rfloor = \left\lfloor \frac{22 - 1}{3} \right\rfloor = \left\lfloor 7 \right\rfloor = 7\text{ düğüm}$$
   *Not:* `n = 22`, `3f + 1 = 22` sınırında tam verimli bir BFT kümesidir. En fazla **7** Bizans/çevrimdışı düğüm tolere edilir.
2. **Kesinlik (Quorum) oy sayısı:**
   $$Q = 2f + 1 = 2(7) + 1 = 15\text{ doğrulayıcı oyu}\ (\%68{,}2)$$
   Herhangi iki quorum kümesi en az $2(15) - 22 = 8 > f$ düğümde kesişir; bu sayede en az bir dürüst düğüm çatallanmayı (double-spending) matematiksel olarak engeller.
3. **Çoklu imza (Multisig) karşılaştırması:**
   - `2/3` yapısında tek bir anahtarın kaybı erişilebilirlik eşiğine (`2` kalan), iki anahtarın ele geçirilmesi ise toplam `20M USD` kayba yol açar (`k_saldırı = 2`, `k_kayıp = 2`).
   - `4/7` CCSS Seviye 3 yapısında (farklı coğrafyalarda donanım anahtarları + `48h Timelock`), bir saldırganın sistemi ele geçirmesi için **4 bağımsız anahtara** (`k_saldırı = 4`), sistemin kilitlenmesi için de **4 anahtarın kaybına** (`k_kayıp = 4`) ihtiyaç vardır. Bu yapı tekil insan/tedarikçi hatasını ortadan kaldırır.

---

## 4. Mesleki Sertifikasyon Yol Haritası ve Portfolyo Kontrol Listesi

**Sınav ve Yetkinlik Hazırlık Ağırlıkları:**
1. **Kriptografi, Konsensüs ve Ağ (%25):** Eliptik eğri imzaları (ECDSA/Ed25519), Merkle ağaçları, BFT/PoS ve ZKP temelleri.
2. **Akıllı Sözleşme Güvenliği ve Denetim (%30):** OWASP SCSVS, Foundry fuzz/invariant test, proxy desenleri ve gas optimizasyonu.
3. **Anahtar Yönetimi ve Kurumsal Mimari (%25):** CCSS, MPC/HSM (FIPS 140-3), ERC-4337 ve W3C DID/VC.
4. **Düzenleme ve Uyumluluk (%20):** AB MiCA, FATF Travel Rule, ISO/TC 307 ve zincir içi uyumluluk (KYT/AML).

**Profesyonel Portfolyo Kontrol Listesi:**
- [ ] **Denetlenmiş Akıllı Sözleşme Deposu:** `%100` kritik fonksiyon kapsamlı Foundry birim/fuzz/invariant testleri.
- [ ] **Güvenlik Denetim Raporu (Audit Report):** Yüksek/Orta/Düşük bulgular, PoC sömürü testi ve düzeltme doğrulaması.
- [ ] **CCSS Anahtar Yönetimi Politikası:** `M-of-N` multisig/MPC kurtarma tatbikatı ve Timelock yönetişim diyagramı.
- [ ] **MiCA / Gizlilik Uyum Kontrol Föyü:** Zincir üstü-dışı veri ayrımı, token sınıflandırması ve olay müdahale planı.

---

## 5. Kariyer Merdiveni ve Yetkinlik Seviyeleri

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Smart Contract / Web3 Geliştirici | ERC standartları, birim/entegrasyon testleri ve temel statik analiz. |
| **Kıdemli (L5)** | Senior Blockchain Security Auditor | Derinlemesine güvenlik denetimi, fuzz/invariant modelleme ve tehdit analizi. |
| **Kurmay (L6)** | Lead Protocol / Custody Architect | L1/L2 köprü güvenliği, FIPS 140-3 HSM/MPC mimarisi ve biçimsel doğrulama. |
| **Başmimar (L7+)** | Principal Cryptographer / Chief Architect | Yeni nesil ZKP/rollup protokolleri ve küresel düzenleyici uyumluluk stratejisi. |

---

## 6. Öz Değerlendirme Soruları

1. `n = 3f + 1` BFT kuralında neden `2f + 1` değil de `3f + 1` düğüm gereklidir? Quorum kesişimi üzerinden gösteriniz.
2. Akıllı sözleşmelerde **Checks-Effects-Interactions** deseni hangi OWASP güvenlik açığını engeller?
3. Kişisel verilerin KVKK/GDPR uyumlu biçimde blokzincir uygulamalarına entegrasyonunda neden doğrudan zincir üstü depolama yerine `DID/VC` ve `hash taahhüdü` kullanılır?
4. Yükseltilebilir vekil (*upgradeable proxy*) sözleşmelerde `Timelock` ve `multisig` bulunmaması hangi yönetişim riskini doğurur?
5. AB MiCA düzenlemesi sabitkoin (*ART/EMT*) ihraççılarına rezerv yönetimi ve şeffaflık açısından hangi temel yükümlülükleri getirir?

---

## Kaynakça

1. ISO/TC 307. *ISO 22739: Blockchain and Distributed Ledger Technologies — Vocabulary* & *ISO 23257: Reference Architecture*.
2. OWASP Foundation. *Smart Contract Security Verification Standard (SCSVS)* & *Smart Contract Top 10*.
3. CryptoCurrency Certification Consortium (C4). *CryptoCurrency Security Standard (CCSS)*.
4. W3C (2022). *Decentralized Identifiers (DIDs) v1.0* & *Verifiable Credentials Data Model v2.0*.
5. European Union (2023). *Regulation (EU) 2023/1114 on Markets in Crypto-Assets (MiCA)*.
6. FATF (2021). *Updated Guidance for a Risk-Based Approach to Virtual Assets and VASPs (Recommendation 16)*.
