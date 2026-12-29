[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Yönetim Bilişim Sistemleri: İleri Uzmanlık ve Proje Tasarımı
### *Yönetim Bilişim Sistemleri · Kademe 03 Ders ve Uygulama Modülü*

> *“Strateji, ne yapacağınıza olduğu kadar ne yapmayacağınıza karar vermektir.” — **Michael Porter***

Bu modül, sosyo-teknik kuram, veri modelleme, süreç analizi ve işletme çekirdeğini (**Kademe 00–02**) tamamlayan öğrencinin **Yönetim Bilişim Sistemleri** alanında gerçek kurumsal kısıtlar (bütçe, eski sistem (*legacy*) uyumu, siber güvenlik, kullanıcı adaptasyonu ve yasal düzenleme) altında uçtan uca bir bilişim dönüşüm projesi tasarlamasını sağlar.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Dijital Dönüşüm & Kurumsal Mimari** | ERP/CRM entegrasyonu, BPMN süreç iyileştirme, API ekosistemi | Mimari dönüşüm yol haritası ve TCO/ROI dosyası |
| **Veri Mühendisliği, BI & Karar Analitiği** | Medallion veri gölü, yıldız şema, KPI sözlüğü ve tahminleme | Uçtan uca ETL + etkileşimli karar paneli |
| **BT Yönetişimi, Siber Risk & Uyum** | COBIT 2019, ISO 27001, felaket kurtarma ve KVKK/GDPR | Kurumsal BT risk kütüğü ve uyum denetim dosyası |
| **Dijital Ürün & Platform İnovasyonu** | Ürün keşfi, MVP doğrulama, birim ekonomi ve büyüme | Çalışan prototip, OKR planı ve yatırımcı sunumu |

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey YBS projeleri yalnızca "en yeni teknoloji" seçimine değil, dört boyutlu kurumsal dengeye dayanır:

| Boyut | Temel Soru | Doğrulama Yöntemi |
| :--- | :--- | :--- |
| **İş Etkisi / Performans** | Hedeflenen süreç süresi, gelir veya doğruluk artışı ölçülüyor mu? | Önce/sonra kıyaslama (*baseline*), A/B veya pilot test |
| **Güvenilirlik / Risk** | Kesinti, veri kaybı ve tedarikçi kilitlenmesi (*vendor lock-in*) yönetiliyor mu? | FMEA, `RTO/RPO` kurtarma hedefleri, stres testi |
| **Maliyet / TCO** | 3–5 yıllık toplam sahip olma maliyeti bütçeyle uyumlu mu? | Bulut vs yerinde kurulum *TCO* ve NPV/ROI hesabı |
| **Etik / Mevzuat Uyumu** | KVKK, erişilebilirlik ve yapay zekâ açıklanabilirliği korunuyor mu? | Veri etki değerlendirmesi (*DPIA*) ve rol bazlı erişim |

### Toplam Sahip Olma Maliyeti (TCO) ve Net Yatırım Getirisi
YBS projelerinde lisans fiyatı buzdağının görünen ucudur. `T` yıllık ufukta toplam maliyet:

$$\mathrm{TCO} = C_{\text{kurulum}} + \sum_{t=1}^{T} \frac{C_{\text{lisans},t} + C_{\text{bulut},t} + C_{\text{bakım},t} + C_{\text{eğitim},t}}{(1+r)^t}$$

$$\mathrm{ROI} = \frac{\mathrm{PV}(\text{Toplam Fayda}) - \mathrm{TCO}}{\mathrm{TCO}} \times 100$$

---

## 3. Uygulamalı Proje Geliştirme Aşamaları

```mermaid
flowchart LR
    A["As-Is BPMN & Paydaş Analizi"] --> B["Alternatif Mimari: Yap vs Al (Build/Buy)"]
    B --> C["To-Be Tasarım, Veri Şeması & TCO"]
    C --> D["Pilot Uygulama & Kullanıcı Testi (UAT)"]
    D --> E["DPIA, FMEA & Değişim Yönetimi"]
    E -->|"Jüri & Yönetim Savunması"| A
```

1. **Kapsam ve Kısıt Belgesi (Hafta 1–2):** Mevcut süreç darboğazları (*As-Is BPMN*), ölçülebilir OKR hedefleri, kapsam dışı maddeler ve güvenlik sınırları tanımlanır.
2. **Alternatif Tasarım İncelemesi (Hafta 3–5):** *Geliştir vs Satın Al* (*Build vs Buy*) veya *Bulut vs Hibrit* seçenekleri ağırlıklı karar matrisiyle kıyaslanır.
3. **Prototip ve Doğrulama (Hafta 6–11):** Çalışan veri hattı, BI paneli, düşük/orta sadakatli prototip veya ERP yapılandırması gerçek kullanıcı kabul testleri (*UAT*) ile sınanır.
4. **Final Teslim ve Savunma (Hafta 12–14):** Teknik belge, yeniden üretilebilir dosyalar, 3 yıllık TCO tablosu ve yönetici sunumu jüriye sunulur.

---

## 4. Adım Adım Çalışılmış Vaka: Bulut ERP mi, Yerinde (On-Prem) ERP mi?

`120` kullanıcılı orta ölçekli bir dağıtım firması 3 yıllık ($T = 3$) dönem için iki ERP alternatifini yıllık `%10` iskonto oranı (`r = 0.10`, 3 yıllık anüite faktörü `2.4869`) altında karşılaştırsın:

- **Seçenek A (SaaS Bulut ERP):** Kurulum/taşıma `400.000 TL`; yıllık abonelik `650.000 TL` + eğitim/destek `150.000 TL` = yıllık `800.000 TL`.
  $$\mathrm{TCO}_A = 400\,000 + 800\,000 \times 2.4869 \approx 2\,389\,520\text{ TL}$$
- **Seçenek B (Yerinde / On-Prem ERP):** Sunucu+lisans+kurulum `1.600.000 TL`; yıllık bakım/elektrik/BT personeli payı `350.000 TL`.
  $$\mathrm{TCO}_B = 1\,600\,000 + 350\,000 \times 2.4869 \approx 2\,470\,415\text{ TL}$$

1. **Nicel Karşılaştırma:** 3 yıllık bugünkü değerde Bulut ERP (`2.39 M TL`), Yerinde ERP'den (`2.47 M TL`) yaklaşık `81.000 TL` daha ekonomiktir ve nakit çıkışını zamana yayar.
2. **Nitel Risk Ağırlıklandırması:** Bulut seçeneği hızlı ölçekleme ve yüksek felaket kurtarma sunarken *tedarikçi kilitlenmesi* ve internet kesintisi riski taşır; Yerinde ERP ise tam veri denetimi sağlarken donanım eskime ve siber güvenlik operasyon yükünü iç ekibe bindirir.
3. **Karar ve Çıkış Planı:** Bulut ERP seçilir; ancak sözleşmeye açık veri dışa aktarma formatı (`JSON/CSV/SQL`), `%99.9` SLA taahhüdü ve yerel veri ikametgahı (KVKK) maddeleri eklenerek risk dengelenir. Ayrıca canlıya geçişte (*cutover*) tek seferde riskli kesinti yerine önce bir pilot depoda paralel çalışma yürütülür; kullanıcı eğitimleri, veri doğrulama mutabakatı ve geri dönüş (*rollback*) planı onaylandıktan sonra tüm şubelere kademeli yaygınlaştırma yapılır. Proje sonrası `90.` günde ilk KPI ölçümü (sipariş hazırlama süresi, stok sayım farkı, aylık kapanış hızı) başlangıç *baseline* değeriyle karşılaştırılır.

---

## 5. Önerilen İleri Araç Yığını

- **Analiz, Veri & Raporlama:** `SQL`, `Python (pandas)`, `Power BI / Metabase`, `Excel/Sheets`
- **Mimari, Süreç & Proje:** `BPMN / Draw.io`, `Jira / Linear`, `Notion`, `Miro`
- **Kurumsal Uygulama & Sürümleme:** `Odoo / ERPNext`, `Git`, `Zotero`

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **"En düşük lisans bedeli en düşük maliyeti verir":** Yanılgıdır. Gizli entegrasyon, veri temizleme, eğitim ve destek maliyetleri çoğu zaman lisans bedelini aşar; karar her zaman çok yıllı **TCO** üzerinden verilmelidir.
- **"Veri ambarına tüm ham veriyi yığmak analitiği güçlendirir":** Yönetişimi ve veri sözlüğü olmayan veri gölleri hızla kullanılamaz bir "veri bataklığına" (*data swamp*) dönüşür.
- **"Teknik olarak çalışan bir prototip kurumsal kullanıma hazırdır":** Kullanıcı yetkilendirme (RBAC), yedekleme testi, denetim izi (*audit log*), KVKK silme politikası ve eğitim materyalleri olmadan hiçbir sistem üretime alınamaz.
- **"Build (içeride geliştirme) her zaman rekabet avantajı yaratır":** Standart muhasebe veya bordro gibi farklılaştırıcı olmayan işlevlerde tekerleği yeniden icat etmek yerine hazır sistem (*Buy*) seçmek, mühendislik kapasitesini gerçek rekabet alanlarına saklar.

---

## 7. Öz Değerlendirme Soruları

1. **Verilen ERP vakasında 5 yıllık ($T = 5$) ufukta hangi seçenek öne geçer? Sezgisel ve sayısal olarak gerekçelendirin.** *(İpucu: Yüksek başlangıç yatırımına karşılık düşük yıllık bakım giderinin uzun ufuktaki etkisini test edin.)*
2. **Bir bilgi sisteminde `RTO` (Kurtarma Süresi Hedefi) ve `RPO` (Kurtarma Noktası Hedefi) kavramları arasındaki fark nedir?** *(İpucu: "Ne kadar süre kapalı kalabiliriz?" ve "Ne kadar veri kaybına razıyız?" sorularını eşleştirin.)*
3. **Medallion veri mimarisinde *Bronze*, *Silver* ve *Gold* katmanlarının görevleri nelerdir?** *(İpucu: Ham veri, temizlenmiş/doğrulanmış veri ve iş birimine hazır özet katmanı ayrımını açıklayın.)*
4. **Sözleşmeli bir SaaS geçişinde *tedarikçi kilitlenmesini* (*vendor lock-in*) azaltmak için hangi iki teknik ve bir hukuki önlem alınmalıdır?** *(İpucu: Açık API, standart veri şeması ve çıkış/taşıma maddesini düşünün.)*
5. **UAT (*Kullanıcı Kabul Testi*) sırasında iş biriminin en sık atladığı kenar durum (*edge case*) örnekleri nelerdir?** *(İpucu: Hatalı/eksik giriş, eşzamanlı işlem, iptal/iade akışı ve yetkisiz erişimi düşünün.)*

---

## Kaynakça

- **K. C. Laudon & J. P. Laudon** — *Management Information Systems* (Pearson): Kurumsal mimari ve dönüşüm yönetimi.
- **M. Dumas, M. La Rosa, J. Mendling, H. A. Reijers** — *Fundamentals of Business Process Management* (Springer): BPMN 2.0 ve süreç analizi.
- **M. Kleppmann** — *Designing Data-Intensive Applications* (O'Reilly): Güvenilir, ölçeklenebilir veri sistemleri.
- **ISACA / AXELOS** — *COBIT 2019 & ITIL 4 Foundation*: BT yönetişimi ve hizmet yönetimi standartları.
- **R. Kimball & M. Ross** — *The Data Warehouse Toolkit* (Wiley): İş zekâsı ve boyutsal tasarım.
