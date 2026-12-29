[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Muhasebe ve Finans Yönetimi: Temel Aksiyomlar ve Kuramsal Giriş
### *Muhasebe ve Finans Yönetimi · Kademe 01 Ders ve Uygulama Modülü*

> *“İyi iktisatçı yalnızca bir politikanın görünen etkilerini değil, görünmeyen uzun dönem sonuçlarını da okur.” — **Frédéric Bastiat***

Bu modül, **Muhasebe ve Finans Yönetimi** disiplinini çift taraflı kayıt sistemi, tahakkuk-nakit ayrımı, bilanço bütünlüğü, paranın zaman değeri ve risk-ayarlı sermaye maliyeti aksiyomları üzerinden temellendirir. Muhasebe, işletmenin ekonomik gerçekliğini güvenilir biçimde ölçme ve raporlama dilidir; finans ise o bilgiyi gelecekteki serbest nakit akışı ve değer yaratma kararlarına çevirir. Kademe 02–04 arasındaki tüm maliyet muhasebesi, denetim, kurumsal finans ve değerleme dersleri bu zemin üzerinde yükselir.

---

## 1. Epistemik Çekirdek İlkeler

- **Muhasebe Özdeşliği ve Çift Taraflı Kayıt:** Luca Pacioli'nin 1494'te sistemleştirdiği çift taraflı kayıt (*double-entry*), her finansal işlemin en az iki hesabı eşzamanlı etkileyerek `Varlıklar = Borçlar + Özkaynaklar` dengesini korumasını zorunlu kılar.
- **Denge ve Nakit Akışı Gerçekçiliği:** Tahakkuk esası ekonomik faaliyeti doğru döneme yazar; ancak şirketin ayakta kalmasını belirleyen şey kâğıt üzerindeki net kâr değil, **serbest nakit akışı** ve likidite dayanıklılığıdır.
- **Fırsat Maliyeti ve Risk-Getiri Ödünleşimi:** Sermaye bedava değildir. Her yatırım projesi, aynı risk sınıfındaki en iyi alternatif piyasa getirisiyle (**iskonto oranı / WACC**) karşılaştırılır.
- **Temsil Maliyeti ve Nedensel İnceleme:** Yöneticiler ile ortaklar arasındaki çıkar ayrışmaları (*agency problem*) şeffaf raporlama, iç kontrol ve ekonometrik/istatistiksel denetim disipliniyle yönetilir.

<!-- uaos:gorsel -->
![Luca Pacioli](../../../assets/lessons/luca_pacioli.webp)

> **🔎 Kavram Odağı · Luca Pacioli** — Fra Luca Bartolomeo de Pacioli, İtalyan matematikçi ve Fransisken rahip. Pacioli, çocukluğundan beri her şeyi merak ediyor, özellikle sayılar ve şekiller dünyası matematikle büyüleniyordu. Karar verme yaşına gelince, geçim derdine düşmeden matematiği öğreneceği yerin manastırlar olduğunu görerek din adamlığını seçiyordu. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Luca_Pacioli)
>
> *Görsel: Attributed to Jacopo de' Barbari · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Pacioli.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### Temel Muhasebe Eşitliği ve Finansal Tablo Bağı
Her raporlama anında işletmenin kaynak yapısı aşağıdaki özdeşliği sağlar:

$$A = L + E \qquad \text{(Varlıklar = Yükümlülükler + Özkaynaklar)}$$

Gelir tablosunda dönem net kârı, temettü dağıtımları düşüldükten sonra özkaynaklardaki *geçmiş yıl kârları* kalemine akar; **Nakit Akış Tablosu** ise tahakkuk bazlı kârı işletme sermayesi ve amortisman düzeltmeleriyle gerçek nakit değişimine bağlar.

### DuPont Özkaynak Kârlılığı (ROE) Ayrıştırması
Bir şirketin özkaynak kârlılığı üç operasyonel ve finansal sürücüye ayrılır:

$$\mathrm{ROE} = \underbrace{\frac{\text{Net Kâr}}{\text{Satışlar}}}_{\text{Kâr Marjı}} \times \underbrace{\frac{\text{Satışlar}}{\text{Toplam Varlıklar}}}_{\text{Varlık Devir Hızı}} \times \underbrace{\frac{\text{Toplam Varlıklar}}{\text{Özkaynaklar}}}_{\text{Finansal Kaldıraç}}$$

### Net Bugünkü Değer (NPV) ve Sermaye Maliyeti
Paranın zaman değeri temel yatırım ölçütü olup beklenen serbest nakit akışlarının ($CF_t$) risk-ayarlı sermaye maliyetiyle ($r$) bugüne indirgenmesine dayanır:

$$\mathrm{NPV} = \sum_{t=0}^{T} \frac{CF_t}{(1+r)^t}$$

### Fisher Denklemi ve Enflasyon Muhasebesi
Yüksek enflasyon dönemlerinde tarihi maliyetle tutulan sabit varlıklar ve nominal faizler yanıltıcı kâr üretir. Nominal ($i$), reel ($r$) ve beklenen enflasyon ($\pi^e$) ayrımı kritik önemdedir:

$$1 + i = (1 + r)(1 + \pi^e)$$

### Doğrusal Regresyon (OLS) ve Beta ($\beta$) Tahmini
Bir hissenin sistematik piyasa riskini ölçen **CAPM betası**, varlık getirisinin piyasa getirisi üzerine regresyon eğimiyle bulunur:

$$y_i = \beta_0 + \beta_1 x_i + \varepsilon_i$$

| Finansal Bakış | Odak Noktası | Kritik Yanılgı Riski |
| :--- | :--- | :--- |
| **Gelir Tablosu (Tahakkuk)** | Dönem gelir-gider eşleşmesi | Tahsil edilmemiş kârı nakit sanmak |
| **Nakit Akış Tablosu** | Fiilî nakit giriş-çıkışı | Tek seferlik varlık satışını sürdürülebilir sanmak |
| **Bilanço (Stok)** | Belirli gündeki varlık/borç dengesi | Tarihi defter değerini piyasa değeri sanmak |

### Temsil Sorunu (*Agency Problem*) ve İç Kontrol
Modern şirketlerde sahiplik (ortaklar) ile yönetim (profesyonel yöneticiler) ayrıldığında çıkar çatışmaları doğar. Yöneticiler kısa dönemli prim hedefleri için agresif muhasebe tercihlerine yönelebilir veya gereksiz kurumsal harcamalar yapabilir. Şeffaf finansal raporlama, bağımsız denetim komitesi, performansa dayalı uzun vadeli teşvikler ve güçlü görevler ayrılığı ilkesi (*segregation of duties*) bu maliyeti düşürerek sermaye maliyetini aşağı çeker.

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["Ekonomik Olay & Belge"] --> B["Çift Taraflı Kayıt & TFRS"]
    B --> C["Bilanço, Gelir & Nakit Akışı"]
    C --> D["DuPont, Oran & Regresyon Analizi"]
    D --> E["NPV & Sermaye Bütçeleme Kararı"]
    E -->|"Performans & Denetim"| A
```

---

## 4. Adım Adım Çalışılmış Örnek: NPV Kararı ve DuPont Yorumu

Bir üretim işletmesi bugün `CF_0 = -1.000.000 TL` yatırımla üç yıl boyunca sırasıyla `400.000 TL`, `500.000 TL` ve `450.000 TL` serbest nakit akışı üretecek bir makine alımını değerlendirsin. Risk-ayarlı iskonto oranı (WACC) `%12` olsun.

1. **İskonto Çarpanları:**
   - 1. yıl: $1 / 1.12^1 = 0.89286$
   - 2. yıl: $1 / 1.12^2 = 0.79719$
   - 3. yıl: $1 / 1.12^3 = 0.71178$
2. **Bugünkü Değerler Toplamı:**
   $$\mathrm{PV} = 400\,000(0.89286) + 500\,000(0.79719) + 450\,000(0.71178)$$
   $$\mathrm{PV} = 357\,144 + 398\,595 + 320\,301 = 1\,076\,040\text{ TL}$$
3. **NPV Sonucu:**
   $$\mathrm{NPV} = 1\,076\,040 - 1\,000\,000 = +76\,040\text{ TL} > 0$$
   Proje sermaye maliyetini karşıladıktan sonra firma değerine `76.040 TL` net katkı üretir; kabul edilir.
4. **Duyarlılık Kontrolü:** Eğer iskonto oranı `%18`'e çıkarsa $\mathrm{PV} = 338\,983 + 359\,092 + 273\,884 = 971\,959\text{ TL}$ olur ve $\mathrm{NPV} = -28\,041\text{ TL}$'ye düşer. Dolayısıyla projenin iç verim oranı (IRR) `%12` ile `%18` arasındadır (yaklaşık `%16.3`).

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **"Kârlı bir şirket iflas edemez":** Yanılgıdır. Hızlı büyüyen fakat alacak vadesi uzun, stok devir süresi ağır olan şirketler kâr açıklarken vadesi gelen borçlarını ödeyecek nakdi bulamayarak likidite krizine (*overtrading*) girebilir.
- **"Amortisman nakit çıkışıdır":** Hayır. Amortisman, önceki dönemde alınmış sabit kıymetin maliyetini dönemlere dağıtan muhasebe kaydıdır; nakit çıkışı yatırımın yapıldığı anda gerçekleşmiştir. Ancak amortisman vergi matrahını düşürdüğü için *vergi kalkanı* üzerinden nakit akışını olumlu etkiler.
- **"Yüksek ROE her zaman üstün yönetimin kanıtıdır":** DuPont denklemine göre yüksek ROE, operasyonel başarıdan değil aşırı **finansal kaldıraçtan** (yüksek borç/özkaynak) kaynaklanıyor olabilir; bu durumda iflas riski de katlanır.
- **"İç Verim Oranı (IRR) her zaman NPV ile aynı sıralamayı verir":** Birbirini dışlayan projelerde, farklı ölçekler ve ara nakit akışı yeniden yatırım varsayımları nedeniyle IRR ile NPV çelişebilir; kurumsal değer maksimizasyonunda **NPV** temel ölçüttür.

---

## 6. Öz Değerlendirme Soruları

1. **Bir şirket peşin tahsil ettiği ancak henüz teslim etmediği yıllık abonelik bedelini muhasebe denkleminde ($A = L + E$) nasıl kaydeder?** *(İpucu: Nakit varlık artışı ile kazanılmamış gelir/yükümlülük ilişkisini düşünün.)*
2. **DuPont formülüne göre net kâr marjı `%5`, varlık devir hızı `1.8` ve toplam varlık/özkaynak oranı `2.5` olan firmanın ROE değeri kaçtır?** *(İpucu: Üç çarpanı birlikte çarpın.)*
3. **Nominal nakit akışlarını *reel* iskonto oranıyla bugüne indirgemek NPV'yi hangi yönde bozar?** *(İpucu: Fisher denklemi gereği tutarlılık kuralını — nominal ile nominal, reel ile reel — hatırlayın.)*
4. **Çalışma sermayesindeki (*alacaklar + stoklar - ticari borçlar*) ani bir artış serbest nakit akışını neden azaltır?** *(İpucu: Bağlanan nakdin nakit dönüşüm döngüsüne etkisini yorumlayın.)*
5. **Örnek problemdeki proje `%18` iskonto oranında reddediliyorsa enflasyon kaynaklı faiz artışı yatırım iştahını nasıl etkiler?** *(İpucu: Nominal maliyet ve sabit sözleşmeli nakit akışlarını kıyaslayın.)*

---

## Kaynakça

- **R. A. Brealey, S. C. Myers, F. Allen** — *Principles of Corporate Finance* (McGraw-Hill): Kurumsal finans ve NPV kanonu.
- **W. T. Harrison, C. T. Horngren, C. W. Thomas** — *Financial Accounting* (Pearson): Çift taraflı kayıt ve tablo ilişkileri.
- **A. Damodaran** — *Investment Valuation* (Wiley): Serbest nakit akışı, risk primi ve değerleme uygulamaları.
- **J. M. Wooldridge** — *Introductory Econometrics* (Cengage): Beta tahmini ve ampirik finans araçları.
- **G. N. Mankiw** — *Principles of Economics* (Cengage): Fırsat maliyeti ve zamanlar arası seçim temelleri.
