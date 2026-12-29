[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 CompTIA A+ & Security+: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *CompTIA A+ & Security+ · Kademe 06 Ders ve Uygulama Modülü*

> *“Ustalık, sınav günü değil; laboratuvarda defalarca kırıp onardığınız sistemlerin toplamıdır.” — **W. Edwards Deming***

Bu modül, **CompTIA A+ (Core 1 & Core 2)** donanım/sistem destek yetkinliği ile **CompTIA Security+ (SY0-701)** siber güvenlik temel sertifikasyonunu küresel akreditasyon ve risk yönetimi standartlarına (**ISO/IEC 17024**, **NIST CSF 2.0**, **DoD 8140/8570**, **CIS Controls**) bağlayarak doğrulanabilir bir BT ve güvenlik portfolyosuna dönüştürmek için hazırlanmıştır. Her iki sertifika da **3 yıl geçerlidir** ve CEU (*Continuing Education Unit*: A+ için 20 CEU, Security+ için 50 CEU) veya üst seviye sınavla (ör. CySA+, PenTest+) yenilenir.

---

## 1. CompTIA Sertifikasyon ve Küresel Standartlar Matrisi

| Kategori | Sertifika / Standart | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **BT Destek Çekirdek** | **CompTIA A+ (Core 1 & Core 2)** | CompTIA | Mobil, ağ, donanım, sanallaştırma/bulut, işletim sistemleri (Win/Linux/macOS), güvenlik ve sorun giderme. |
| **Güvenlik Temeli** | **CompTIA Security+ (SY0-701)** | CompTIA | Maks. 90 soru (MCQ + PBQ), 90 dk, geçme puanı **750/900**; satıcı-bağımsız küresel giriş standardı. |
| **Akreditasyon & Uyum** | **ISO/IEC 17024 · DoD 8140 / 8570** | ISO / ABD Savunma | Uluslararası personel belgelendirme güvencesi ve kamu/savunma güvenlik rol şartı. |
| **Siber Güvenlik Çerçevesi** | **NIST CSF 2.0 & NIST SP 800-61** | NIST | *Govern, Identify, Protect, Detect, Respond, Recover* fonksiyonları ve olay müdahale süreci. |
| **Tehdit ve Kontrol** | **MITRE ATT&CK & CIS Critical Controls v8** | MITRE / CIS | Saldırgan taktik-teknik haritalaması (TTPs) ve önceliklendirilmiş güvenlik hijyeni. |
| **Güvenlik Yönetimi** | **ISO/IEC 27001:2022 & KVKK/GDPR** | ISO / AB / KVKK | BGYS risk değerlendirmesi, Ek-A kontrolleri, veri sınıflandırma ve ihlal bildirimi. |
| **Süreç & Hizmet** | **ITIL v4 Foundation** | PeopleCert | Olay (*incident*), sorun (*problem*) ve değişiklik (*change*) yönetimi uyumu. |

---

## 2. CompTIA Security+ (SY0-701) Resmi Blueprint ve Hazırlık Planı

1. **Security Operations (%28):** Log analizi (SIEM/Syslog), EDR/XDR, güvenlik duvarı/IDS/IPS, zafiyet tarama, adli bilişim (*order of volatility*) ve olay müdahale adımları.
2. **Threats, Vulnerabilities, and Mitigations (%22):** Phishing, ransomware, tedarik zinciri saldırıları, SQLi/XSS/SSRF, yamama ve sertleştirme.
3. **Security Program Management and Oversight (%20):** Risk yönetimi (nicel/nitel), denetim, üçüncü taraf riski, politika/standart/prosedür ve gizlilik.
4. **Security Architecture (%18) & General Security Concepts (%12):** Zero Trust, savunma katmanları, PKI/TLS/AES/RSA, MFA, RBAC/ABAC ve CIA üçlüsü.

---

## 3. Çözümlü Uygulamalı Vaka: Nicel Risk Analizi (SLE, ARO, ALE) ve Kontrol Yatırımı

**Senaryo:** Bir e-ticaret şirketinin ana veritabanı sunucusunun fidye yazılımı (*ransomware*) nedeniyle kesintiye uğrama vakasında:
- **Varlık Değeri (AV):** `400.000 USD` (kesinti, kurtarma ve itibar kaybı dahil).
- **Maruziyet Faktörü (EF):** `%25` (tek bir olayda beklenen kayıp oranı).
- **Yıllık Gerçekleşme Oranı (ARO):** `0,5` (istatistiksel olarak 2 yılda 1 kez).
- **Önerilen Kontrol:** Immutable (değiştirilemez) çevrimdışı yedekleme + EDR + MFA dağıtımı. Kontrol sonrası EF `%5`'e, ARO `0,2`'ye düşmektedir. Kontrolün yıllık maliyeti `28.000 USD`'dir.

**Adım 1 – Kontrol Öncesi Beklenen Yıllık Kayıp (ALE₁):**
$$\text{SLE}_1 = \text{AV} \times \text{EF}_1 = 400.000 \times 0{,}25 = 100.000\text{ USD}$$
$$\text{ALE}_1 = \text{SLE}_1 \times \text{ARO}_1 = 100.000 \times 0{,}5 = \mathbf{50.000\text{ USD/yıl}}$$

**Adım 2 – Kontrol Sonrası Beklenen Yıllık Kayıp (ALE₂):**
$$\text{SLE}_2 = 400.000 \times 0{,}05 = 20.000\text{ USD}$$
$$\text{ALE}_2 = 20.000 \times 0{,}2 = \mathbf{4.000\text{ USD/yıl}}$$

**Adım 3 – Kontrolün Yıllık Net Değeri (Güvenlik Yatırımı Getirisi):**
$$\text{Net Tasarruf} = (\text{ALE}_1 - \text{ALE}_2) - \text{Yıllık Kontrol Maliyeti} = (50.000 - 4.000) - 28.000 = \mathbf{+18.000\text{ USD/yıl}}$$
**Karar:** Pozitif net fayda (`+18.000 USD/yıl`) sağladığından güvenlik kontrolü finansal ve operasyonel olarak onaylanır. Ayrıca CompTIA'nın **7 Adımlı Sorun Giderme / 6 Adımlı Olay Müdahale** (Preparation → Identification → Containment → Eradication → Recovery → Lessons Learned) akışı belgelenir.

---

## 4. Profesyonel Portfolyo Kontrol Listesi

- [ ] **Ev Laboratuvarı (*Home Lab*):** VirtualBox/VMware üzerinde Active Directory, Ubuntu Linux, pfSense ve Wazuh/Splunk SIEM kurulumu.
- [ ] **SY0-701 PBQ Çalışma Dosyası:** Güvenlik duvarı ACL kuralları, şifre/sertifika zinciri ve log okuma ekran görüntüleri.
- [ ] **Olay Müdahale Oyun Kitabı (*Playbook*):** Fidye yazılımı veya hesap ele geçirme (*account takeover*) için NIST uyumlu kontrol listesi.
- [ ] **Risk Değerlendirme Tablosu:** AV, EF, SLE, ARO, ALE ve artık risk hesaplı örnek şablon.
- [ ] **A+ / Security+ CEU Takvimi:** 3 yıllık yenileme ve sonraki hedef sertifika (CySA+ / Network+ / BTL1) planı.

---

## 5. CompTIA A+ & Security+ Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (A+)** | IT Help Desk / Desktop Support Technician | Donanım/OS arıza giderme, bilet (ITIL) yönetimi, temel ağ ve kullanıcı güvenliği. |
| **Temel Güvenlik (Sec+)** | SOC Analyst L1 / Junior Security Admin | SIEM uyarı triyajı, EDR izleme, MFA/IAM desteği ve temel olay müdahale. |
| **İleri (CySA+ / Sec+ + Exp)** | SOC Analyst L2 / GRC / Vulnerability Analyst | Tehdit avcılığı, zafiyet yönetimi, ISO 27001/NIST uyumluluk denetimi. |
| **Lider (CASP+/SecurityX)** | Security Architect / CISO | Kurumsal savunma mimarisi, bütçe/risk yönetişimi ve kriz yönetimi. |

---

## 6. Öz Değerlendirme Soruları

1. **Zero Trust mimarisinde 'asla güvenme, her zaman doğrula' ilkesi klasik çevre (*castle-and-moat*) güvenlik modelindeki hangi temel zayıflığı kapatır?**
2. **Güvenlik kontrolünün yıllık maliyeti beklenen risk azalmasından ($\text{ALE}_1 - \text{ALE}_2$) yüksek çıkarsa hangi risk yanıt stratejileri değerlendirilmelidir?**
3. **Adli bilişim kanıt toplama sırasında *order of volatility* (uçuculuk sırası) kuralına göre RAM görüntüsü neden sabit disk imajından önce alınmalıdır?**
4. **CompTIA Security+ (SY0-701) kapsamında 'simetrik şifreleme' (AES) ile 'asimetrik şifreleme' (RSA/ECC) TLS el sıkışmasında neden hibrit olarak birlikte kullanılır?**
5. **Bir kuruluşta `en az ayrıcalık` (*least privilege*) ve `görevler ayrılığı` (*separation of duties*) ilkeleri içeriden gelen tehditleri (*insider threat*) nasıl sınırlar?**

---

## Kaynakça

- CompTIA. (2023). *CompTIA Security+ (SY0-701) Exam Objectives*.
- CompTIA. (2022–2025). *CompTIA A+ Core 1 & Core 2 Exam Objectives*.
- NIST. (2024). *The NIST Cybersecurity Framework (CSF) 2.0*.
- NIST. *SP 800-61 Rev. 2/3: Computer Security Incident Handling Guide*.
- CIS. (2021). *CIS Critical Security Controls Version 8*.
- ISO/IEC. (2022). *ISO/IEC 27001: Information security, cybersecurity and privacy protection*.
