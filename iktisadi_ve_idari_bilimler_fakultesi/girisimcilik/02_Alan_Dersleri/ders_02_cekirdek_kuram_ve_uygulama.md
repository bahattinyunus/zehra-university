[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# ⚙️ Girişimcilik: Çekirdek Kuram ve Uygulama
### *Girişimcilik · Kademe 02 Ders ve Uygulama Modülü*

> *“Strateji, ne yapacağınıza olduğu kadar ne yapmayacağınıza karar vermektir.” — **Michael Porter***

Stratejik yönetim, pazarlama, finansal okuryazarlık, insan kaynakları, ticaret ve operasyon disiplinlerini vaka temelli sentezler. Bu modül, **Girişimcilik** bölümünün zorunlu alan omurgasını 14 haftalık yapılandırılmış ders ve teslimat planıyla sunar.

### Tarihsel ve Kavramsal Çerçeve

Girişimcilikte çekirdek kuram ve uygulama, parlak bir ürün fikrinin sürdürülebilir ve ölçeklenebilir bir işletme modeline dönüşüp dönüşemeyeceğini birim ekonomi (unit economics) ve stratejik karar analiziyle sınar. Erken aşama girişimlerin büyük bölümü ürün eksikliğinden değil; müşteri edinim maliyetinin (CAC) müşteri yaşam boyu değerini (LTV) aşması veya nakit tükenme hızının (burn rate) gelir büyümesinden hızlı olması nedeniyle başarısız olur.

Bu düzeyde öğrenci, sabit ve değişken maliyet yapısını, aylık kayıp oranını (churn), brüt kâr marjını ve başabaş abone sayısını tek bir tutarlı denklem sisteminde birleştirir. Böylece büyüme kararları —pazarlama bütçesini artırmak mı, yoksa fiyatlama ve tutundurmayı düzeltmek mi gerektiği— iyimser tahminler yerine ölçülebilir finansal eşiklerle verilir.

---

## 1. 14 Haftalık Çekirdek Müfredat Planı

| Hafta | Ana Konu Başlığı | Biçimsel Kavramlar ve Yöntemler | Uygulama / Laboratuvar Çıktısı |
| :---: | :--- | :--- | :--- |
| 1–2 | Yönetim Bilimi ve Örgüt Kuramı | Planlama, örgütleme, liderlik, kontrol ve örgüt kültürü | Kurum analizi notu |
| 3–4 | Pazarlama ve Müşteri İçgörüsü | Segmentasyon, değer önerisi, fiyatlandırma ve kanal yönetimi | Pazarlama planı taslağı |
| 5–6 | Finansal Yönetim ve Bütçeleme | Nakit akışı, başabaş, maliyet muhasebesi ve bütçe kontrolü | İş planı finansal tablosu |
| 7–8 | İnsan Kaynakları ve Örgütsel Davranış | Yetkinlik, performans, motivasyon ve çatışma yönetimi | İşe alım/yetkinlik matrisi |
| 9–10 | Operasyon, Dış Ticaret ve Lojistik | Tedarik ağları, Incoterms, gümrük ve stok stratejisi | Dış ticaret maliyet hesabı |
| 11–12 | Dijital Dönüşüm ve Girişimcilik | İş modeli kanvası, veri analitiği, platform ekonomisi | MVP doğrulama dosyası |
| 13–14 | Stratejik Yönetim, Etik ve ESG | Porter 5 Güç, kurumsal yönetişim ve sürdürülebilirlik | Kapsamlı strateji raporu |

<!-- uaos:gorsel -->
![Kanvas iş modeli](../../../assets/lessons/business_model_canvas.webp)

> **🔎 Kavram Odağı · Kanvas iş modeli** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Business_model_canvas)
>
> *Görsel: Business Model Alchemist and pharma industry · CC BY-SA 1.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Business_Model_Canvas.png)*
<!-- /uaos:gorsel -->

---

## 2. Çekirdek Süreç ve Sistem Mimarisi

```mermaid
flowchart LR
    A["Çevre & Pazar Analizi"] --> B["Değer Önerisi & Strateji"]
    B --> C["Kaynak, Bütçe & Ekip Planı"]
    C --> D["Operasyon & Tedarik Yürütme"]
    D --> E["KPI / OKR & Müşteri Geri Bildirimi"]
    E -->|"Uyarlama"| B
```

---

## 3. Uygulamalı İş Vakası: Başabaş, Birim Ekonomi ve Stratejik Karar Analizi

```python
def unit_economics(arpu_monthly: float, gross_margin: float, churn_monthly: float, cac: float) -> dict:
    ltv = (arpu_monthly * gross_margin) / churn_monthly
    payback_months = cac / (arpu_monthly * gross_margin)
    return {"LTV": ltv, "ratio": ltv / cac, "payback_m": payback_months}

if __name__ == "__main__":
    res = unit_economics(arpu_monthly=120, gross_margin=0.75, churn_monthly=0.05, cac=350)
    print(f"LTV: {res['LTV']:.0f} | LTV/CAC: {res['ratio']:.2f} | Geri dönüş: {res['payback_m']:.1f} ay")
```

---

## 4. Çekirdek Değerlendirme Ağırlıkları

| Bileşen | Ağırlık | Beklenen Kanıt |
| :--- | :---: | :--- |
| **Strateji ve Örgüt (%25)** | — | SWOT/PESTEL, Porter 5 Güç ve yönetişim. |
| **Finansal & Birim Ekonomi (%25)** | — | Başabaş, bütçe, LTV/CAC ve yatırım getirisi. |
| **Pazarlama & Ticaret (%25)** | — | Segmentasyon, fiyatlandırma ve Incoterms. |
| **Operasyon, İK ve Etik (%25)** | — | Proje yönetimi, KPI/OKR ve sürdürülebilirlik. |

---

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: SaaS Girişiminde LTV/CAC Birim Ekonomisi ve Başabaş Analizi

B2B yazılım hizmeti (SaaS) sunan bir girişimde aylık kullanıcı başı ortalama gelir $\mathrm{ARPU} = 500\ \mathrm{TL}$, brüt kâr marjı $\%80$ ($400\ \mathrm{TL/ay}$ katkı payı), aylık müşteri kayıp oranı (churn) $\%4{,}0$, müşteri edinim maliyeti $\mathrm{CAC} = 2{,}800\ \mathrm{TL}$ ve aylık sabit giderler (ekip, sunucu, ofis) $FC = 320{,}000\ \mathrm{TL}$ olarak veriliyor.

1. Müşteri Yaşam Boyu Değeri (LTV):

$$\mathrm{LTV} = \frac{\mathrm{ARPU} \times \text{Brüt Marj}}{\text{Churn}} = \frac{500 \times 0{,}80}{0{,}04} = \frac{400}{0{,}04} = 10{,}000\ \mathrm{TL}$$

2. Birim ekonomi sağlığı ve CAC geri ödeme süresi:

$$\frac{\mathrm{LTV}}{\mathrm{CAC}} = \frac{10{,}000}{2{,}800} \approx 3{,}57,\quad \text{Geri Ödeme} = \frac{2{,}800}{400} = 7{,}0\ \text{ay}$$

3. Sabit giderleri karşılayacak başabaş aktif abone sayısı: $Q^* = 320{,}000 / 400 = 800$ abone (aylık $400{,}000\ \mathrm{TL}$ MRR). $\mathrm{LTV}/\mathrm{CAC} > 3$ ve geri ödeme $< 12$ ay sağlıklı görünse de churn $\%4$'ten $\%8$'e fırlarsa LTV yarıya iner ve büyüme sermaye tüketmeye başlar.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **LTV Hesabında Brüt Marjı Unutmak:** Doğrudan gelir ($\mathrm{ARPU}/\text{churn}$) kullanmak sunucu ve destek maliyetlerini gizleyerek LTV'yi yapay biçimde şişirir.
2. **Kârlı Olmayan Büyüme Ölçekle Düzelir:** Negatif birim ekonomiyle daha fazla müşteri kazanmak toplam nakit yakımını azaltmak yerine hızlandırır.
3. **Başabaş Noktası Nakit Yeterliliğini Garanti Eder:** Uzun CAC geri ödeme süresi ve tahsilat gecikmeleri, kâğıt üzerinde kârlı bir girişimi bile likidite krizine sokabilir.

---

## 7. Öz Değerlendirme Soruları

1. Aylık churn $\%4$'ten $\%2$'ye düşürülürse (fiyat ve marj sabitken) LTV nasıl değişir?
   *İpucu: Payda yarıya indiğinden $\mathrm{LTV} = 400 / 0{,}02 = 20{,}000\ \mathrm{TL}$ olur (iki katına çıkar).*
2. Aynı girişim sabit giderini $320{,}000$'den $400{,}000\ \mathrm{TL}$'ye çıkarırsa başabaş abone sayısı kaç olur?
   *İpucu: $400{,}000 / 400 = 1{,}000$ aktif abone (aylık $500{,}000\ \mathrm{TL}$ MRR) gerekir.*
3. Bir girişim henüz ürün-pazar uyumunu (PMF) doğrulamadan neden agresif reklam bütçesi harcamamalıdır?
   *İpucu: Yüksek churn ve düşük dönüşüm nedeniyle reklam harcaması kalıcı gelir yerine sızan bir kovaya akar.*

---

## 8. Kanonik Ders Kitapları

- **P. Drucker** — *The Effective Executive*: Yönetsel etkinlik ve öncelik yönetimi klasiği.
- **M. E. Porter** — *Competitive Strategy*: Rekabet avantajı ve sektör analizi.
- **P. Kotler & K. L. Keller** — *Marketing Management*: Modern pazarlama ve değer önerisi.
- **A. Osterwalder & Y. Pigneur** — *Business Model Generation*: İş modeli tasarımı ve yenilik.
