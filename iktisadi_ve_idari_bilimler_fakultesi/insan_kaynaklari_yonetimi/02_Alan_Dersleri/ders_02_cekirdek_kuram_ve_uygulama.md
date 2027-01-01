[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# ⚙️ İnsan Kaynakları Yönetimi: Çekirdek Kuram ve Uygulama
### *İnsan Kaynakları Yönetimi · Kademe 02 Ders ve Uygulama Modülü*

> *“Strateji, ne yapacağınıza olduğu kadar ne yapmayacağınıza karar vermektir.” — **Michael Porter***

Stratejik yönetim, pazarlama, finansal okuryazarlık, insan kaynakları, ticaret ve operasyon disiplinlerini vaka temelli sentezler. Bu modül, **İnsan Kaynakları Yönetimi** bölümünün zorunlu alan omurgasını 14 haftalık yapılandırılmış ders ve teslimat planıyla sunar.

### Tarihsel ve Kavramsal Çerçeve

İnsan kaynakları yönetiminin çekirdek kuram ve uygulama katmanı, işe alım, performans, ücretlendirme ve eğitim süreçlerini yalnız davranışsal yaklaşımlarla değil örgütsel ekonomi ve kaynak tahsisi perspektifiyle bütünleştirir. İnsan sermayesi yatırımları sınırlı kurumsal bütçeler üzerinde rekabet eder; bu nedenle her İK programının katkı payı, başabaş noktası ve marjinal verimlilik etkisi şeffaf bir iş vakası içinde modellenmelidir.

Bu düzeyde öğrenci, sabit ve değişken eğitim/yetenek geliştirme giderlerini ayrıştırmayı, çalışan başına net verimlilik kazanımını tanımlamayı ve stratejik ölçek kararlarını sayısal olarak gerekçelendirmeyi öğrenir. Kuram ile finansal mantığın birleşimi, İK uzmanını destek birimi olmaktan çıkarıp stratejik karar ortağı konumuna yükseltir.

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
![Organizational chart](../../../assets/lessons/organizational_chart.webp)

> **🔎 Kavram Odağı · Organizational chart** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Organizational_chart)
>
> *Görsel: S.s.kulkarni9090 · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Departments_in_advertising_agencies.jpg)*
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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Kurumsal Yetenek Geliştirme Programında Başabaş ve Birim Ekonomi

Bir perakende zincirinin İK direktörlüğü, yeni satış danışmanları için dijital eğitim platformu kuruyor. Platform lisanslama ve içerik geliştirme sabit maliyeti $FC = 180{,}000\ \mathrm{TL}$, katılımcı başına değişken gider (eğitmen geri bildirimi, materyal, sınav) $VC = 3{,}000\ \mathrm{TL}$ ve program sonrası çalışan başına yıllık beklenen net verimlilik/hata azaltma faydası $B = 9{,}000\ \mathrm{TL}$ olarak tahmin ediliyor.

1. Çalışan başına katkı payı (birim net fayda):

$$CM = B - VC = 9{,}000 - 3{,}000 = 6{,}000\ \mathrm{TL/çalışan}$$

2. Başabaş katılımcı sayısı:

$$Q^* = \frac{FC}{CM} = \frac{180{,}000}{6{,}000} = 30\ \text{çalışan}$$

3. Program $Q = 50$ çalışana uygulandığında toplam net fayda $(50 \times 6{,}000) - 180{,}000 = 120{,}000\ \mathrm{TL}$ ve toplam yatırım üzerinden $\mathrm{ROI} = 120{,}000 / 330{,}000 \approx \%36{,}4$ olur. Buna karşın eğitilen çalışanların yarısı $6$ ay içinde işten ayrılırsa gerçekleşen net fayda hızla başabaş eşiğinin altına inebilir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Eğitim Her Zaman Maliyetsiz Yatırımdır:** Doğrudan fatura giderine ek olarak çalışanın işten uzak kaldığı fırsat maliyeti (saatlik üretim kaybı) da değişken gidere eklenmelidir.
2. **Başabaş Noktasında Proje Başarılıdır:** Başabaş yalnız sıfır kaybı gösterir; sermaye maliyeti ve eğitim sonrası devir riski için güvenli marj bırakılmalıdır.
3. **Sabit ve Değişken Gider Sabit Kalır:** Katılımcı sayısı arttıkça ek eğitmen ve sunucu ihtiyacı sabit giderde basamaklı sıçrama (step-fixed cost) yaratır.

---

## 7. Öz Değerlendirme Soruları

1. Eğer çalışan başına beklenen fayda $B = 9{,}000$ yerine $7{,}500\ \mathrm{TL}$ gerçekleşirse yeni başabaş sayısı ($Q^*$) kaç olur?
   *İpucu: Katkı payı $4{,}500\ \mathrm{TL}$'ye düşer ve $Q^* = 180{,}000 / 4{,}500 = 40$ çalışan gerekir.*
2. Programın toplam $Q = 25$ çalışana verildiği küçük bir birimde hangi stratejik karar daha rasyoneldir?
   *İpucu: Yüksek sabit maliyetli özel platform yerine dışarıdan kişi başı kiralanan (SaaS/modüler) eğitim seçeneği tercih edilmelidir.*
3. İK iş vakasında verimlilik artışını doğrulamak için hangi ölçüm modeli (Kirkpatrick vb.) kullanılır?
   *İpucu: Katılımcı memnuniyetiyle yetinmeyip öğrenme (Düzey 2), davranış transferi (Düzey 3) ve iş sonucu (Düzey 4) ölçülür.*

---

## 8. Kanonik Ders Kitapları

- **P. Drucker** — *The Effective Executive*: Yönetsel etkinlik ve öncelik yönetimi klasiği.
- **M. E. Porter** — *Competitive Strategy*: Rekabet avantajı ve sektör analizi.
- **P. Kotler & K. L. Keller** — *Marketing Management*: Modern pazarlama ve değer önerisi.
- **A. Osterwalder & Y. Pigneur** — *Business Model Generation*: İş modeli tasarımı ve yenilik.
