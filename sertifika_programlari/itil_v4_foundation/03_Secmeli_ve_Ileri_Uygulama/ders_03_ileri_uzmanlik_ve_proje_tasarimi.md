[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 ITIL v4 Foundation: İleri Uzmanlık ve Proje Tasarımı
### *ITIL v4 Foundation · Kademe 03 Ders ve Uygulama Modülü*

> *“Ustalık, sınav günü değil; laboratuvarda defalarca kırıp onardığınız sistemlerin toplamıdır.” — **W. Edwards Deming***

Bu modül, **ITIL v4 Foundation** temelini (**Kademe 00–02**) tamamlayan öğrencinin ileri Managing Professional / Strategic Leader düzeyindeki pratikleri (**Değer Akışı Haritalama — *Value Stream Mapping***, **Major Incident & Problem Yönetişimi**, **SLA/XLA Deneyim Tasarımı** ve **DevOps/SRE Entegrasyonu**) gerçek bir kurum vakası üzerinde uçtan uca projelendirmesini sağlar.

Sertifikasyon sonrası gerçek fark yaratan yetkinlik, ITIL terminolojisini bilmek değil; bir kurumun dağılmış bilet kuyruklarını, manuel değişiklik onaylarını ve yorgun yardım masası süreçlerini **ölçülebilir iş değeri üreten yalın bir Değer Akışına (*Value Stream*)** dönüştürebilmektir.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | ITIL 4 İleri Modül Bağlantısı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- | :--- |
| **Create, Deliver & Support (CDS)** | Değer Akışı & Operasyon | Silolar arası bilet beklemeleri, ekip iş yükü ve vardiya/eskalasyon | Uçtan uca Değer Akışı Haritası (VSM) ve otomasyon yol haritası |
| **Drive Stakeholder Value (DSV)** | Müşteri Yolculuğu & SLA/XLA | Gerçek deneyimle kopuk SLA'lar, tedarikçi (SIAM) koordinasyonu | İş odaklı SLA + XLA (*Experience Level Agreement*) sözleşme taslağı |
| **High-Velocity IT (HVIT)** | Agile, DevOps & SRE Uyumu | Yavaş değişiklik onayları (*CAB darboğazı*) ve güvenilirlik dengesi | Standart/otomatik değişiklik politikası ve SLO/Error Budget çerçevesi |
| **Direct, Plan & Improve (DPI)** | Yönetişim & Sürekli İyileştirme | Dağınık araçlar, ölçülmemiş süreçler ve OCM direnci | 90 günlük Continual Improvement (CI) Kayıt Defteri ve KPI panosu |

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **ITIL v4** dönüşüm projelerinde tek boyutlu optimizasyon (ör. yalnızca bilet kapatma sayısını artırmak) ters tepki yaratır. Bunun yerine dört kısıt birlikte dengelenir:

| Boyut | Temel Soru | Doğrulama Yöntemi |
| :--- | :--- | :--- |
| **Akış Hızı / Çeviklik** | Talep veya değişiklik fikri canlıya ne kadar sürede (*Lead Time*) ulaşıyor? | Değer Akışı Haritalama: aktif çalışma vs. bekleme süresi oranı (*%C/A*) |
| **İstikrar / Risk Kontrolü** | Hız artarken başarısız değişiklik oranı (*Change Failure Rate*) düşük kalıyor mu? | DORA metrikleri (MTTR, CFR) ve geri alma (*rollback*) tatbikatı |
| **Maliyet / Kaynak Verimi** | İlk temasta çözüm (*FCR*) ve self-servis otomasyon destek maliyetini düşürüyor mu? | Bilet başına maliyet analizi, otomasyon ROI tablosu |
| **Kullanıcı Deneyimi / Kültür** | Çalışan ve müşteri memnuniyeti (*XLA*) ile suçlama-dışı (*blameless*) kültür korunuyor mu? | Post-Incident Review (PIR) katılımı ve CSAT/eNPS anketleri |

```mermaid
flowchart LR
    A["Mevcut Durum Analizi\n(Start Where You Are)"] --> B["Değer Akışı Haritalama\n(Aktif Süre vs Bekleme)"]
    B --> C["Darboğaz & Atık Eleme\n(CAB -> Peer Review / Otomasyon)"]
    C --> D["Pilot Uygulama\n(Geri Bildirimle Aşamalı İlerleme)"]
    D --> E["DORA + SLA/XLA Ölçümü\n(MTTR, FCR, CFR, CSAT)"]
    E -->|"Sürekli İyileştirme (CI Register)"| A
```

---

## 3. Adım Adım Çalıştırılmış Proje Atölyesi: Bir Bankanın Değişiklik ve Olay Değer Akışı Reformu

**Proje Senaryosu:** 1.200 çalışanlı bir finans kurumunda yazılım ekipleri ayda ortalama 40 değişiklik talebi açmaktadır. Ancak haftada bir toplanan Merkezi Değişiklik Kurulu (CAB) yüzünden **ortalama Lead Time 9 gün** sürmekte, buna rağmen **başarısız değişiklik oranı (CFR) %18** ve acil düzeltme (P1 Incident) ortalaması **MTTR = 4,5 saat** çıkmaktadır.

**Adım 1 — Değer Akışı Haritalama (VSM) Bulgusu:**
Bir değişikliğin yaşam döngüsü ölçüldüğünde:
- Geliştirme ve birim test (aktif): `3,5 saat`
- Güvenlik ve kod incelemesi (aktif): `1,0 saat`
- **CAB toplantısını bekleme (atık/bekleme):** **`144 saat` (6 gün)**
- Dağıtım ve doğrulama (aktif): `0,5 saat`
- **Akış Verimliliği (Flow Efficiency):** $\frac{5\text{ saat}}{216\text{ saat}} \approx \mathbf{\%2{,}3}$! Yani sürenin **%97,7'si** değer üretilmeyen kuyrukta beklemekle geçmektedir.

**Adım 2 — ITIL 4 + HVIT Tasarım Kararı:**
- **Değişiklikleri Risk Bazlı Ayrıştırma:** Değişikliklerin %75'i düşük riskli ve tekrarlanabilirdir; bunlar CI/CD güvenlik kapılarını ve otomatik geri almayı geçtiğinde **Standart Değişiklik (Pre-approved)** sınıfına alınır (0 dk CAB beklemesi!).
- **Akran Onayı (*Peer Review*):** Merkezi CAB'ın her teknik satırı onaylaması yerine, kodu yazan dışındaki kıdemli mühendis + otomatik test sonucu yetkilendirme ölçütü olur.
- **CAB'ın Yeni Rolü:** Yalnızca yüksek riskli, çok ekibi etkileyen **Normal** değişiklikleri ve geçmiş trendleri/çakışmaları koordine eder.

**Adım 3 — 6 Aylık Hedef Ölçüm Tablosu (Beklenen İyileşme):**
| KPI / Metrik | Mevcut Durum | 6. Ay Hedefi | Doğrulama Kaynağı |
| :--- | :---: | :---: | :--- |
| **Lead Time (Değişiklik)** | 9 gün | **< 24 saat** | ITSM + Git/CI kayıtları |
| **Akış Verimliliği (*Flow Efficiency*)** | %2,3 | **> %25** | Aylık VSM güncellemesi |
| **Change Failure Rate (CFR)** | %18 | **< %7** | Incident–Change eşleştirme |
| **MTTR (P1 Incident)** | 4,5 saat | **< 45 dk** | On-call çağrı & kapanış damgası |
| **FCR (İlk Temasta Çözüm)** | %52 | **> %75** | Service Desk raporu + KB |

**Adım 4 — Değişim Direnci ve Örgütsel Yönetim:**
"CAB onayını kaldırırsak denetimden kalırız" endişesi, **otomatik denetim izi (*automated audit trail*)** ile yanıtlanır: Her Pull Request, test raporu, onaylayan kimliği ve dağıtım zaman damgası değiştirilemez biçimde ITSM kaydına API üzerinden yazılır.

---

## 4. Uygulamalı Proje Geliştirme Aşamaları (14 Hafta)

1. **Kapsam ve Mevcut Durum Envanteri (Hafta 1–2):** İyileştirilecek tek bir hizmet/değer akışı seçilir; son 90 günlük bilet, değişiklik ve SLA verileri toplanır.
2. **Değer Akışı Haritası ve Kök Neden (Hafta 3–5):** Bekleme noktaları, yeniden iş (*rework*) ve tek nokta bağımlılıkları haritalanır; en az iki iyileştirme seçeneği fayda/maliyet matrisiyle karşılaştırılır.
3. **Pilot Tasarım ve KPI/XLA Doğrulaması (Hafta 6–11):** Yeni iş akışı (ör. Standart Change şablonu, KEDB, Major Incident runbook) seçilen tek bir ekipte 4–6 hafta pilotlanır ve metrik farkları kaydedilir.
4. **Final Teslim ve Üst Yönetim Savunması (Hafta 12–14):** CI Kayıt Defteri, önce/sonra VSM diyagramı, ROI hesabı ve yönetici sunumu jüriye teslim edilir.

---

## 5. Önerilen İleri Araç Yığını

- **ITSM & İş Akışı:** `Jira Service Management`, `ServiceNow (PDI)`, `GLPI` (açık kaynak)
- **Haritalama & Analiz:** `Miro / Draw.io` (VSM), `Excel/Power BI` (DORA/MTTR panosu), `Obsidian/Markdown`
- **Otomasyon & Sınav Takibi:** `GitHub Actions / Terraform`, `Prometheus + Grafana`, `Anki`

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **"ITIL 4 sertifikalı kurumlarda tüm değişiklikler CAB toplantısından geçmelidir" yanılgısı:** ITIL 4 resmi rehberi, merkezi CAB'ın bir darboğaz ve sorumluluk dağıtıcısı hâline gelmemesi gerektiğini açıkça vurgular; *Change Authority* risk düzeyine göre yerelleştirilmelidir.
2. **"Daha çok KPI takip etmek daha iyi yönetişim sağlar" hatası:** 40 farklı gösterge takip edildiğinde ekipler asıl değeri değil, tabloları yeşile boyamayı (*gaming the metrics*) optimize eder. 5–7 dengeli metrik yeterlidir.
3. **"Suçlama odaklı Olay Sonrası İnceleme (PIR) disiplini artırır" yanılgısı:** Kişileri cezalandıran PIR'lar hataların gizlenmesine neden olur; *blameless postmortem* sistemik zayıflıkları açığa çıkarır.
4. **"Self-servis portal kurmak bilet sayısını otomatik sıfırlar" hatası:** Karmaşık formlar ve güncel olmayan bilgi bankası (KB) kullanıcıyı telefona ve gölge BT'ye geri iter.

---

## 7. Öz Değerlendirme Soruları

1. Çalıştırılan banka atölyesinde **akış verimliliğinin (Flow Efficiency) %2,3** çıkması, yöneticilerin neden "daha hızlı kod yazın" demek yerine **bekleme kuyruklarını** kesmesi gerektiğini kanıtlar?
   - *İpucu:* Toplam 216 saatin yalnızca 5 saatinin aktif mühendislik işi olduğunu vurgulayın.
2. **Standart Değişiklik (*Standard Change*)** ile **Otomatikleştirilmiş Değişiklik** hangi güvenlik/denetim kapıları sayesinde merkezi CAB onayı olmadan güvenli sayılır?
   - *İpucu:* Otomatik testler, küçük parti boyutu, aşamalı dağıtım (canary), otomatik rollback ve değişmez denetim izini belirtin.
3. Bir ITIL 4 dönüşüm projesinde **SLA** ile **XLA (*Experience Level Agreement*)** arasındaki farkı birer örnekle açıklayın.
   - *İpucu:* "Bilet yanıt süresi < 4 saat" (SLA) vs. "Çalışanın BT destek deneyimi memnuniyet puanı ≥ 4,5/5" (XLA).
4. **DORA metriklerinden** ikisini (*Lead Time, Deployment Frequency, CFR, MTTR*) ITIL 4'ün *Change Enablement* ve *Incident Management* pratikleriyle eşleştirin.
   - *İpucu:* Hız metrikleri ve istikrar/kurtarma metrikleri ayrımını kullanın.
5. Suçlama-dışı (*blameless*) **Olay Sonrası İnceleme (PIR)** kültürü neden uzun vadede hem güvenilirliği hem de güvenlik raporlama hızını yükseltir?
   - *İpucu:* İnsan hatasının genellikle kötü tasarlanmış bir sistemin veya eksik korkuluğun sonucu olduğunu tartışın.

---

## Kaynakça

- **AXELOS / PeopleCert** (2020). *ITIL 4: Create, Deliver and Support (CDS)* & *High-Velocity IT (HVIT)*. TSO.
- **AXELOS / PeopleCert** (2020). *ITIL 4: Direct, Plan and Improve (DPI)* & *Drive Stakeholder Value (DSV)*. TSO.
- **Nicole Forsgren, Jez Humble & Gene Kim** (2018). *Accelerate: The Science of Lean Software and DevOps*. IT Revolution Press.
- **Mike Rother & John Shook** (2003). *Learning to See: Value Stream Mapping*. Lean Enterprise Institute.
- **John Allspaw** (2012). *Blameless PostMortems and a Just Culture*. Code as Craft.
