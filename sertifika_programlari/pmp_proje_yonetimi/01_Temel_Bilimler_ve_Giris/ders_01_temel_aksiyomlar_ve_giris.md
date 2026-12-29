[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 PMP Proje Yönetimi: Temel Aksiyomlar ve Kuramsal Giriş
### *PMP Proje Yönetimi · Kademe 01 Ders ve Uygulama Modülü*

> *“Ustalık, sınav günü değil; laboratuvarda defalarca kırıp onardığınız sistemlerin toplamıdır.” — **W. Edwards Deming***

Bu modül, **PMP (Project Management Professional)** sertifikasyonunun (**PMBOK 7. Baskı** ve **Agile Practice Guide**) üzerine kurulduğu temel aksiyomları tanıtır. Güncel PMP sınavı (180 soru, 230 dakika), eski 49 süreç tablosunu ezberlemekten ziyade **üç alan üzerinden liderlik ve değer odaklı karar vermeyi** ölçer: **İnsan (*People*, %42)**, **Süreç (*Process*, %50)** ve **İş Ortamı (*Business Environment*, %8)**. Ayrıca soruların yaklaşık yarısı **çevik (*Agile*) ve hibrit** proje yaşam döngülerini kapsar.

Bu derste; öngörücü (*predictive/waterfall*), çevik (*agile*) ve hibrit yaklaşımların seçim aksiyomlarını, **Kritik Yol Yöntemini (CPM)**, **Kazanılmış Değer Yönetimini (EVM)** ve paydaş/risk/değişim kontrolü disiplinini biçimsel ve uygulamalı olarak kuracağız.

---

## 1. Epistemik Çekirdek İlkeler

- **Çıktıdan Değere (Output → Outcome / Value Delivery):** PMBOK 7'nin temel aksiyomu, projenin yalnızca kapsam-takvim-bütçe üçgenini tutturmasının yeterli olmadığı, asıl ölçütün kurum için **sürdürülebilir iş değeri** üretmesi olduğudur.
- **Yaşam Döngüsünü Bağlama Uyarlamak (Tailoring):** Gereksinimler baştan net ve değişiklik maliyeti çok yüksekse (ör. köprü inşaatı) *öngörücü (predictive)*; gereksinimler belirsiz ve hızlı öğrenme kritikse (ör. yeni yazılım ürünü) *çevik (agile/adaptive)*; donanım+yazılım bir aradaysa *hibrit* yaklaşım seçilir.
- **Hizmetkâr Liderlik (Servant Leadership) ve Etik:** Proje yöneticisi buyruk veren bir kontrol memuru değil; engelleri kaldıran, psikolojik güvenlik kuran, paydaşları şeffafça hizalayan ve **PMI Etik Kurallarına** (*Responsibility, Respect, Fairness, Honesty*) bağlı bir kolaylaştırıcıdır.
- **Proaktif Değişim ve Risk Yönetimi:** Onaylı temel çizgideki (*baseline*) hiçbir değişiklik değerlendirilmeden (*Integrated Change Control*) kabul edilmez; riskler ise gerçekleştikten sonra değil, kayıt defterinde (*Risk Register*) önceden puanlanıp yanıt planlarıyla yönetilir.

<!-- uaos:gorsel -->
![Gantt çizelgesi](../../../assets/lessons/gantt_chart.webp)

> **🔎 Kavram Odağı · Gantt çizelgesi** — Gantt çizelgesi, Henry Gantt tarafından tasarlanan, iş yönetiminde planlılığı sağlamaya yönelik grafik tasarımıdır. Gantt çizelgeleri, yükleme ve planlamada yararlı olan görsel yardımcılardır. Grafikler, iş merkezleri ve işgücü gibi kaynakların kullanımını göstermektedir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Gantt_%C3%A7izelgesi)
>
> *Görsel: GanttChartAnatomy.png: Original uploader was Garrybooker at… · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:GanttChartAnatomy.svg)*
<!-- /uaos:gorsel -->

---

## 2. Yaşam Döngüsü Modelleri ve PMBOK 7 Performans Alanları

| Özellik | Öngörücü (*Predictive / Waterfall*) | Çevik (*Agile / Adaptive*) | Hibrit (*Hybrid*) |
| :--- | :--- | :--- | :--- |
| **Gereksinimler** | Başlangıçta ayrıntılı ve sabit | Dinamik, sürekli keşfedilen (*backlog*) | Çekirdek sabit, modüller uyarlanabilir |
| **Teslimat Modeli** | Proje sonunda tek seferlik teslim | Sık ve küçük artımlı (*incremental*) teslimat | Fazlı omurga + çevik sprint'ler |
| **Başarı Ölçütü** | Plan (*baseline*) uyumu | Müşteri/iş değeri ve geri bildirim uyumu | Stratejik km taşları + hız/değer dengesi |
| **Değişiklik Yönetimi** | Resmî CCB (*Change Control Board*) | Her *Sprint/Iteration* planlamasında yeniden önceliklendirme | Çekirdek kapsamda CCB, arayüzde çevik backlog |
| **Örnek Proje** | Hastane inşaatı, köprü, regüle enerji tesisi | SaaS ürün geliştirme, dijital dönüşüm | Elektrikli araç, uydu + görev yazılımı |

### Proje Yürütme ve Kontrol Akışı

```mermaid
flowchart LR
    A["İş İhtiyacı &\nProje Tüzüğü (Charter)"] --> B["Paydaş Analizi &\nYaklaşım Seçimi (Tailoring)"]
    B --> C["Planlama & Temel Çizgi\n(WBS, CPM, Bütçe, Risk)"]
    C --> D["Yürütme & Sprintler\n(Ekip Liderliği, İletişim)"]
    D --> E["İzleme & Kontrol\n(EVM: CPI/SPI, CCB, KPI)"]
    E -->|"Varyans / Yeni Değer Fırsatı"| C
    E --> F["Kapanış & Ders Çıkarımı\n(Benefits Realization)"]
```

---

## 3. Temel Biçimsel Modeller: CPM ve Kazanılmış Değer Yönetimi (EVM)

### 3.1 Kritik Yol Yöntemi (Critical Path Method — CPM)

Bir proje ağ diyagramında **Kritik Yol**, başlangıçtan bitişe uzanan **en uzun süreli** bağımlılık zinciridir. Kritik yol üzerindeki faaliyetlerin **toplam bolluğu (*Total Float*) sıfırdır** (`TF = LS - ES = LF - EF = 0`). Bu faaliyetlerdeki 1 günlük gecikme, projenin bitiş tarihini doğrudan 1 gün erteler.

### 3.2 Kazanılmış Değer Yönetimi (Earned Value Management — EVM)

EVM, kapsam, zaman ve bütçeyi tek bir parasal eksende birleştirir:
- **$PV$ (*Planned Value*):** Bugüne kadar yapılması *planlanan* işin onaylı bütçesi.
- **$EV$ (*Earned Value*):** Bugüne kadar *fiilen tamamlanan* işin onaylı bütçesi (`% Tamamlanan × BAC`).
- **$AC$ (*Actual Cost*):** Yapılan iş için *gerçekte harcanan* para.
- **$BAC$ (*Budget at Completion*):** Projenin toplam onaylı bütçesi.

| Metrik | Formül | Yorum Kuralı |
| :--- | :--- | :--- |
| **Maliyet Sapması ($CV$)** | $CV = EV - AC$ | $>0$: Bütçe altında (iyi); $<0$: Bütçe aşımı |
| **Takvim Sapması ($SV$)** | $SV = EV - PV$ | $>0$: Takvim önünde (iyi); $<0$: Gecikme var |
| **Maliyet Performans İndeksi ($CPI$)** | $CPI = EV / AC$ | $\ge 1{,}0$: Verimli (her 1 TL için ≥ 1 TL değer) |
| **Takvim Performans İndeksi ($SPI$)** | $SPI = EV / PV$ | $\ge 1{,}0$: Planlanan hızda veya daha hızlı |
| **Tamamlanma Tahmini ($EAC$)** | $EAC = BAC / CPI$ | Mevcut maliyet performansı sürerse toplam maliyet tahmini |
| **Kalan İş Tahmini ($ETC$)** | $ETC = EAC - AC$ | Projeyi bitirmek için gereken ek nakit |

---

## 4. Adım Adım Çözümlü Uygulama: EVM Durum Raporu ve Kök Neden Kararı

**Senaryo:** 10 aylık bir kurumsal ERP geçiş projesinin toplam bütçesi $BAC = \$500.000$'dır. 5. ay sonunda raporlanan değerler:
- Planlanan ilerleme: %50 → $PV = \$250.000$
- Gerçekleşen ilerleme: %40 → $EV = 0{,}40 \times 500.000 = \$200.000$
- Fiilen harcanan tutar: $AC = \$250.000$

**Adım 1 — Sapma ve İndeks Hesapları:**
- $CV = EV - AC = 200.000 - 250.000 = -\$50.000$ (**bütçe aşımı!**)
- $SV = EV - PV = 200.000 - 250.000 = -\$50.000$ (**takvim gerisinde!**)
- $CPI = \frac{200.000}{250.000} = 0{,}80$ (Harcanan her \$1 yalnızca **\$0,80** değer üretiyor.)
- $SPI = \frac{200.000}{250.000} = 0{,}80$ (Planlanan hızın yalnızca **%80'inde** ilerliyoruz.)

**Adım 2 — Gelecek Tahmini ($EAC$, $ETC$, $VAC$):**
Mevcut verimsizliğin proje sonuna kadar süreceğini varsayarsak:

$$EAC = \frac{BAC}{CPI} = \frac{500.000}{0{,}80} = \$625.000$$

$$ETC = EAC - AC = 625.000 - 250.000 = \$375.000$$

$$VAC = BAC - EAC = 500.000 - 625.000 = -\$125.000$$

**Adım 3 — PMP Sınavı ve Yönetici Kararı:**
Kötü performans karşısında "hemen ek bütçe isteyip herkesi hafta sonu çalıştıralım" yerine proje yöneticisinin ilk adımları:
1. Kök neden analizi yapılır (ekip darboğazı mı, kapsam kayması *scope creep* mi, yanlış tahmin mi?).
2. Kritik yoldaki faaliyetler için **Hızlı İzleme (*Fast Tracking* — paralel yapma, risk artışı)** veya **Sıkıştırma (*Crashing* — kaynak ekleme, maliyet artışı)** seçenekleri kıyaslanır.
3. Bulgular şeffafça proje sponsoru ve paydaşlarla paylaşılır; gerekirse resmî değişiklik talebi (*Change Request*) açılır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **"%50 bütçe harcandı, demek ki proje %50 bitti" yanılgısı:** Örnekteki ERP vakasında da görüldüğü üzere `$250.000` ($AC$) harcanmış olmasına rağmen tamamlanan iş ($EV$) yalnızca `$200.000`'dır (%40). İlerlemeyi harcama değil, **Kazanılmış Değer ($EV$)** ölçer.
2. **"Kapsam kayması (*Scope Creep*) müşteriyi mutlu etmek için faydalıdır" hatası:** Onaylanmamış ve etki analizi yapılmamış her ek istek takvimi, maliyeti ve ekip tükenmişliğini sessizce büyütür; *Gold Plating* (altın kaplama) dahil edilmemelidir.
3. **"Çevik (Agile) projelerde planlama ve dokümantasyon yoktur" yanılgısı:** Çevik yaklaşım plansız değil, **sürekli ve uyarlanabilir planlamadır** (*rolling wave planning*); yalnızca değer üretmeyen ağır bürokrasi azaltılır.
4. **Sınavda ilk refleks olarak "Sponsora/Müşteriye şikâyet et (escalate)" şıkkını seçmek:** PMP zihniyetinde proje yöneticisi sorunu önce **ekiple ve ilgili paydaşla analiz eder, seçenek üretir**, ancak yetki sınırını aşan konularda (ör. yönetim rezervi, tüzük değişikliği) sponsora gider.

---

## 6. Öz Değerlendirme Soruları

1. Bir projede `CPI = 1,10` ve `SPI = 0,85` çıkarsa projenin bütçe ve takvim durumunu tek cümlede yorumlayın.
   - *İpucu:* Maliyet açısından bütçenin altında/verimli, takvim açısından ise planlananın gerisinde olduğunu açıklayın.
2. `BAC = $1.000.000` olan bir projede `EV = $400.000` ve `AC = $500.000` ise `CPI` ve tipik `EAC` (`BAC / CPI`) değerleri kaçtır?
   - *İpucu:* `CPI = 0,80` ve `EAC = $1.250.000` hesabını doğrulayın.
3. Bir takvimi kısaltmak için kullanılan **Crashing** ile **Fast Tracking** tekniklerinin en belirgin risk/maliyet farkı nedir?
   - *İpucu:* Ek maliyet vs. yeniden iş (*rework*) ve kalite riski karşılaştırmasını yapın.
4. Kritik yol üzerinde bulunan bir faaliyetin **Total Float** (toplam bolluk) değeri kaçtır? Bolluk değeri `5 gün` olan kritik dışı bir faaliyet 3 gün gecikirse proje bitiş tarihi değişir mi?
   - *İpucu:* `TF = 0` tanımını kullanın; 3 günlük gecikmenin 5 günlük tampon içinde emildiğini açıklayın.
5. **Risk** ile **Sorun (*Issue*)** arasındaki temel zamanlama farkı nedir ve PMP yaklaşımında her biri hangi kayıt defterinde izlenir?
   - *İpucu:* Belirsiz gelecek olay (*Risk Register*) vs. zaten gerçekleşmiş mevcut engel (*Issue Log*).

---

## Kaynakça

- **Project Management Institute (PMI)** (2021). *A Guide to the Project Management Body of Knowledge (PMBOK Guide)* (7. baskı).
- **Project Management Institute (PMI)** (2017). *Agile Practice Guide*. PMI.
- **Project Management Institute (PMI)** (2024). *PMP Examination Content Outline (ECO)*.
- **Rita Mulcahy** (2023). *Rita Mulcahy's PMP Exam Prep* (11. baskı). RMC Learning Solutions.
- **Harold Kerzner** (2022). *Project Management: A Systems Approach to Planning, Scheduling, and Controlling* (13. baskı). Wiley.
