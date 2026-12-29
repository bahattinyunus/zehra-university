[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# ⚙️ Yönetim Bilişim Sistemleri: Çekirdek Kuram ve Uygulama
### *Yönetim Bilişim Sistemleri · Kademe 02 Ders ve Uygulama Modülü*

> *“Strateji, ne yapacağınıza olduğu kadar ne yapmayacağınıza karar vermektir.” — **Michael Porter***

**Yönetim Bilişim Sistemleri (YBS)**; bilgi teknolojilerini tek başına kodlama olarak değil, insan, iş süreci, veri, organizasyon yapısı ve rekabet stratejisinden oluşan **sosyo-teknik bir sistem** olarak inceler. Bu modül, bölümün zorunlu alan omurgasını **14 haftalık** yapılandırılmış müfredat, temel mimari prensipler, birim ekonomi Python uygulaması ve yönetsel değerlendirme çerçevesiyle birleştirir.

---

## 1. 14 Haftalık Çekirdek Müfredat Planı

| Hafta | Ana Konu Başlığı | Biçimsel Kavramlar ve Yöntemler | Uygulama / Laboratuvar Çıktısı |
| :---: | :--- | :--- | :--- |
| 1–2 | Sosyo-Teknik Sistemler ve Örgüt Kuramı | Değer zinciri, karar düzeyleri (operasyonel/taktik/stratejik), örgüt kültürü | Kurumsal bilgi akışı haritası |
| 3–4 | Süreç Modelleme ve Kurumsal Mimari | BPMN 2.0, ERP/CRM/SCM entegrasyonu, ana veri yönetimi (*MDM*) | İş süreci darboğaz raporu |
| 5–6 | Veri Modelleme, SQL ve İş Zekâsı (BI) | İlişkisel şema (3NF), yıldız şema (*OLAP*), ETL ve KPI panelleri | SQL sorgu ve BI gösterge paneli |
| 7–8 | Dijital Ürün ve Birim Ekonomi | İş modeli kanvası, SaaS metrikleri (`LTV`, `CAC`, `Churn`, `NRR`), başabaş | Birim ekonomi duyarlılık modeli |
| 9–10 | Proje Yönetimi ve Çevik Dönüşüm | PMI/Scrum, kritik yol (CPM), değişim yönetimi (ADKAR/Kotter) | Sprint planı ve risk kütüğü |
| 11–12 | BT Yönetişimi, Güvenlik ve Uyum | COBIT 2019, ITIL 4, ISO 27001, KVKK/GDPR veri yaşam döngüsü | Bilgi güvenliği uyum kontrolü |
| 13–14 | Stratejik Yönetim, Platform Ekonomisi ve Etik | Porter 5 Güç, ağ etkileri, yapay zekâ yönetişimi ve ESG | Kapsamlı dijital strateji raporu |

---

## 2. Çekirdek Süreç ve Sosyo-Teknik Sistem Mimarisi

```mermaid
flowchart LR
    A["Pazar & Paydaş Gereksinimi"] --> B["Strateji & Değer Önerisi"]
    B --> C["Veri, ERP/CRM & BPMN Süreçleri"]
    C --> D["Yazılım, Ekip & BT Yönetişimi"]
    D --> E["BI Panelleri, KPI / OKR İzleme"]
    E -->|"Sürekli İyileştirme & Uyarlama"| B
```

### Temel Kurumsal Sistemlerin Karşılaştırması

| Sistem | Birincil Odak | Temel Veri Yapısı | Tipik Stratejik Katkı |
| :--- | :--- | :--- | :--- |
| **ERP** | Finans, üretim, stok, İK bütünleşmesi | İşlemsel (*OLTP*) bütünleşik defter | Süreç standartlaştırma ve maliyet kontrolü |
| **CRM** | Müşteri kazanımı, satış hattı, sadakat | Etkileşim, fırsat ve segment kayıtları | Dönüşüm hızı ve müşteri yaşam boyu değeri |
| **SCM** | Tedarikçiden müşteriye malzeme ve bilgi akışı | Sipariş, envanter ve lojistik zaman serisi | Stok devir hızı ve tedarik dayanıklılığı |
| **BI / DWH** | Geçmiş ve tahmine dayalı karar desteği | Boyutsal (*OLAP*) yıldız/kar tanesi şema | Yönetici karar hızı ve performans görünürlüğü |

---

## 3. Uygulamalı İş Vakası: SaaS Birim Ekonomi ve Duyarlılık Analizi

Dijital abonelik tabanlı bir B2B yazılım girişiminin sürdürülebilir büyümesini test edelim. Temel formüller:

$$\mathrm{LTV} = \frac{\mathrm{ARPU} \times \mathrm{GM}}{c}, \qquad \mathrm{Payback\;(ay)} = \frac{\mathrm{CAC}}{\mathrm{ARPU} \times \mathrm{GM}}$$

Burada $\mathrm{ARPU}$ aylık kullanıcı başına ortalama gelir, $\mathrm{GM}$ brüt kâr marjı, $c$ aylık müşteri kayıp oranı (*churn*) ve $\mathrm{CAC}$ müşteri edinim maliyetidir. Sağlıklı SaaS işletmelerinde genellikle `LTV / CAC >= 3.0` ve geri dönüş süresi `<= 12–18 ay` hedeflenir.

```python
def unit_economics(arpu_monthly: float, gross_margin: float, churn_monthly: float, cac: float) -> dict:
    contribution = arpu_monthly * gross_margin
    ltv = contribution / churn_monthly
    payback_months = cac / contribution
    return {"katki": contribution, "LTV": ltv, "ratio": ltv / cac, "payback_m": payback_months}

if __name__ == "__main__":
    base = unit_economics(arpu_monthly=120, gross_margin=0.75, churn_monthly=0.05, cac=350)
    print(f"Baz -> LTV: {base['LTV']:.0f} | LTV/CAC: {base['ratio']:.2f} | Geri dönüş: {base['payback_m']:.1f} ay")

    # Churn oranının %5'ten %3'e düşürülmesi (ürün/CRM iyileştirmesi)
    retained = unit_economics(arpu_monthly=120, gross_margin=0.75, churn_monthly=0.03, cac=350)
    print(f"İyileşme -> LTV: {retained['LTV']:.0f} | LTV/CAC: {retained['ratio']:.2f} | Geri dönüş: {retained['payback_m']:.1f} ay")
```

### Adım Adım Hesap ve Yönetsel Yorum
1. **Baz Senaryo:** Aylık katkı payı $120 \times 0.75 = 90\text{ TL/ay}$. `churn = 0.05` (`%5`) altında beklenen müşteri ömrü `20 ay` olup $\mathrm{LTV} = 90 / 0.05 = 1\,800\text{ TL}$'dir. `LTV/CAC = 1800 / 350 = 5.14` ve geri dönüş süresi $350 / 90 \approx 3.9\text{ ay}$ çıkar; bu model sermaye verimliliği açısından çok sağlıklıdır.
2. **Elde Tutma (*Retention*) Kaldıracı:** CRM otomasyonu ve müşteri başarı ekibiyle aylık kaybı `%5`'ten `%3`'e indirmek, ortalama müşteri ömrünü `33.3 ay`'a ve LTV'yi `3.000 TL`'ye (`%66.7` artış!) yükseltir. Pazarlama bütçesini aynı oranda büyütmeden kârlılık katlanmıştır.
3. **Kısıt Uyarısı:** Gerçek dünyada sabit `churn` varsayımı her kohort için geçerli değildir; bu nedenle yıllık kohort (*cohort retention*) analizi ve nakit akışı zamanlaması ile çapraz doğrulama yapılır.

---

## 4. Çekirdek Değerlendirme Ağırlıkları

| Bileşen | Ağırlık | Beklenen Kanıt |
| :--- | :---: | :--- |
| **Strateji ve Örgüt** | `%25` | Porter 5 Güç, değer zinciri ve dijital dönüşüm yol haritası. |
| **Veri, SQL ve Süreç Mimarisi** | `%25` | BPMN diyagramı, normalleştirilmiş şema ve BI KPI tasarımı. |
| **Finansal & Birim Ekonomi** | `%25` | Başabaş, bütçe, `LTV/CAC` duyarlılık tablosu ve yatırım getirisi. |
| **BT Yönetişimi, Güvenlik ve Etik** | `%25` | COBIT/ITIL uyumu, KVKK risk değerlendirmesi ve sürdürülebilirlik. |

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **"Teknoloji satın almak otomatik olarak dijital dönüşüm sağlar":** Yanılgıdır. Bozuk ve belirsiz bir iş sürecinin üzerine pahalı bir ERP kurmak, yalnızca verimsizliği daha hızlı ve pahalı hâle getirir. Önce süreç yalınlaştırılmalı ve çalışan adaptasyonu planlanmalıdır.
- **"SQL ve BI panelleri tek başına stratejik içgörü üretir":** Yanlış tanımlanmış veya kalitesiz ana veriye (*garbage in, garbage out*) dayanan şık paneller, yöneticilerin yanlış kararlara aşırı güven duymasına yol açar.
- **"LTV/CAC yüksekse büyüme hızı sınırsız artırılabilir":** Pazar doygunluğu nedeniyle yeni müşteri segmentlerinde `CAC` zamanla yükselir; ayrıca geri dönüş süresi (*payback*) uzarsa şirket kârlı görünmesine rağmen işletme sermayesi/nakit krizine girebilir.
- **"BT güvenliği yalnızca sistem yöneticisinin görevidir":** COBIT ve ISO 27001 yaklaşımında bilgi güvenliği, en üst yönetimden son kullanıcıya kadar tüm kurumun paylaştığı bir yönetişim sorumluluğudur.

---

## 6. Öz Değerlendirme Soruları

1. **Bir ERP projesinin teknik olarak zamanında bitmesine rağmen sahada çalışanlarca reddedilmesinin en yaygın üç sosyo-teknik nedeni nelerdir?** *(İpucu: Eğitim, teşvik uyumu ve süreç sahipliğini tartışın.)*
2. **İlişkisel veritabanındaki 3NF (*OLTP*) şema ile BI veri ambarındaki yıldız (*OLAP*) şema neden farklı tasarım ilkeleri izler?** *(İpucu: Yazma tutarlılığı/güncelleme hızı ile okuma/toplulaştırma performansını kıyaslayın.)*
3. **Verilen Python modelinde `gross_margin = 0.75` yerine `0.45` olsaydı `payback_months` ve `LTV/CAC` nasıl değişirdi? Hesaplayın.** *(İpucu: Yeni aylık katkı payını `120 x 0.45 = 54` üzerinden hesaplayın.)*
4. **Çift taraflı bir dijital platformda (*marketplace*) *ağ etkilerinin* Porter'ın yeni giriş engellerine etkisi nedir?** *(İpucu: Kullanıcı sayısı büyüdükçe geçiş maliyetinin nasıl arttığını açıklayın.)*
5. **Müşteri segmentasyonu yapan bir CRM modelinde KVKK açısından *amaçla sınırlılık* ve *veri minimizasyonu* nasıl uygulanır?** *(İpucu: Gerekli olmayan kişisel alanların tutulmaması ve anonimleştirme ilkelerini düşünün.)*

---

## Kaynakça

- **K. C. Laudon & J. P. Laudon** — *Management Information Systems: Managing the Digital Firm* (Pearson): YBS alanının temel ders kitabı.
- **M. E. Porter** — *Competitive Strategy* (Free Press): Rekabet avantajı ve değer zinciri analizi.
- **A. Osterwalder & Y. Pigneur** — *Business Model Generation* (Wiley): İş modeli kanvası ve değer tasarımı.
- **R. Kimball & M. Ross** — *The Data Warehouse Toolkit* (Wiley): Boyutsal modelleme ve yıldız şema.
- **ISACA** — *COBIT 2019 Framework*: Kurumsal BT yönetişimi ve değer yaratımı.
- **P. Drucker** — *The Effective Executive* (HarperBusiness): Yönetsel etkinlik ve önceliklendirme.
