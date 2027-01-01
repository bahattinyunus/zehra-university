[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Six Sigma (Green / Black Belt): Temel Aksiyomlar ve Kuramsal Giriş
### *Six Sigma (Green / Black Belt) · Kademe 01 Ders ve Uygulama Modülü*

> *“Ustalık, sınav günü değil; laboratuvarda defalarca kırıp onardığınız sistemlerin toplamıdır.” — **W. Edwards Deming***

Bu modül, **Six Sigma (Green / Black Belt)** disiplinini ayakta tutan temel aksiyomları, kavramsal yasaları ve biçimsel ilkeleri tanıtır. Kademe 02–04 arasındaki tüm ileri dersler ve uygulamalar bu aksiyomatik zemin üzerine inşa edilir.

### Tarihsel ve Kavramsal Çerçeve

Altı Sigma (Six Sigma), kökenini 1980'lerde Motorola'nın kalite devrimine ve ardından General Electric'in kurumsal yaygınlaştırma modeline dayandıran veri temelli bir süreç iyileştirme metodolojisidir. Temel aksiyomu, müşteri memnuniyetsizliğinin ana kaynağının yalnızca ortalama sapmalar değil, süreçteki değişkenlik (varyasyon) olduğudur. DMAIC (Tanımla, Ölç, Analiz Et, İyileştir, Kontrol Et) döngüsü sayesinde problemler sezgi veya kişisel deneyimle değil, hipotez testleri ve istatistiksel süreç kontrolüyle (SPC) çözülür.

Bu giriş kademesinde proses yeterliliği indeksleri ($C_p$ ve $C_{pk}$) ile DPMO (Milyon Fırsat Başına Hata) kavramı, mühendis ve yöneticinin ortak dilini oluşturur. $C_p$ bir sürecin yalnızca potansiyel genişliğini (yayılımını) ölçerken, $C_{pk}$ ortalamanın spesifikasyon merkezinden ne kadar kaydığını cezalandırır. Değişkenliği azaltmak ile ortalamayı hedefe çekmek iki farklı müdahale gerektirdiğinden, iyileştirme projelerinde bu iki metriğin ayrıştırılması zorunludur.

---

## 1. Epistemik Çekirdek İlkeler

- **Sınav Ağırlığına Göre Stratejik Hazırlık:** Resmi sınav kılavuzu (blueprint) yüzdelerini çalışma takvimine doğrudan yansıtmak.
- **Ezber Yerine Hands-On Laboratuvar:** Her kavramı sanal laboratuvar, yapılandırma dosyası veya vaka senaryosuyla bizzat doğrulamak.
- **Gerçek Dünya Mimari Muhakemesi:** Soruları en ucuz, en güvenli, en dayanıklı ve standarda en uygun çözüm mantığıyla okumak.

<!-- uaos:gorsel -->
![Kontrol diyagramı](../../../assets/lessons/control_chart.webp)

> **🔎 Kavram Odağı · Kontrol diyagramı** — Kontrol diyagramı, bir kalite izleme diyagramıdır. Doğada, toplumda ve insan etkisi ile meydana gelen tüm olaylarda değişkenlik bilinen bir olgudur. Bu nedenle üretim sürecinde çeşitli nedenlerin etkisi sonucu değişkenliğin ortaya çıkması, doğal ve kaçınılmaz kabul edilmektedir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Kontrol_diyagram%C4%B1)
>
> *Görsel: DanielPenfield · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Xbar_chart_for_a_paired_xbar_and_R_chart.svg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### Erişilebilirlik Matematiği
Paralel bağımsız bileşenlerle toplam sistem erişilebilirliği.

$$A_{\text{paralel}} = 1 - \prod_i (1 - A_i)$$

### 80/20 Hazırlık İlkesi
Blueprint'teki en yüksek ağırlıklı alanlar ve zayıf konular toplam puanın büyük bölümünü belirler.

### Aktif Geri Çağırma
Pasif video izlemek yerine aralıklı tekrar ve süreli senaryo çözümü kalıcılığı artırır.

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["Resmi Blueprint & Hedef"] --> B["Çekirdek Teori & Özet"]
    B --> C["Hands-On Lab / Vaka Pratiği"]
    C --> D["Süreli Deneme Sınavı"]
    D --> E["Zayıf Alan Kök Neden Tekrarı"]
    E -->|"Hedef Skor %85+"| F["Sınav & Portfolyo"]
```

---

## 4. Kademe 01 Uygulama ve Kendini Sınama Görevleri

1. **Kavram Haritası:** *Six Sigma (Green / Black Belt)* için en az 12 temel kavramı neden-sonuç ve hiyerarşi oklarıyla tek sayfada görselleştirin.
2. **İlk İlkeler Çözümlemesi:** Alanda sık kullanılan bir kuralın veya formülün hangi varsayımlar altında geçerli olduğunu ve nerede bozulduğunu yazın.
3. **Başlangıç Problemi:** Temel yasalardan birini kullanarak somut bir örnek olgu/veri üzerinde adım adım çözüm üretin ve birimleri doğrulayın.
4. **Literatür Özeti:** Aşağıdaki kanonik kaynakların ilk bölümlerinden birini okuyup 300 kelimelik eleştirel özet çıkarın.

---

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: CNC Mil Üretiminde $C_p$, $C_{pk}$ ve DPMO Yeterlilik Analizi

Bir otomotiv yan sanayi hattında üretilen çelik milin çap spesifikasyonu $\text{LSL} = 19.90\text{ mm}$ ve $\text{USL} = 20.10\text{ mm}$ (hedef $T = 20.00\text{ mm}$) olarak tanımlanmıştır. Kontrol altındaki bir süreçten alınan örneklemde ortalama $\bar{x} = 20.03\text{ mm}$ ve standart sapma $\sigma = 0.025\text{ mm}$ bulunmuştur. Ayrıca aylık $50\,000$ parçalık üretimde parça başı 4 kritik kalite özelliği (CTQ) incelenmiş ve toplam $180$ hata kaydedilmiştir.

1. **Potansiyel proses yeterliliği ($C_p$):**
$$C_p = \frac{\text{USL} - \text{LSL}}{6\sigma} = \frac{20.10 - 19.90}{6 \times 0.025} = \frac{0.20}{0.15} = 1.333$$

2. **Gerçek proses yeterliliği ($C_{pk}$):**
$$C_{pu} = \frac{20.10 - 20.03}{3 \times 0.025} = \frac{0.07}{0.075} = 0.933, \qquad C_{pl} = \frac{20.03 - 19.90}{3 \times 0.025} = \frac{0.13}{0.075} = 1.733$$
$$C_{pk} = \min(C_{pu}, C_{pl}) = 0.933$$

3. **DPMO hesabı:**
$$\text{DPMO} = \frac{180}{50\,000 \times 4} \times 10^6 = 900\text{ hata / milyon fırsat}$$

**Eleştirel Yorum:** $C_p = 1.333$ değeri sürecin teknik olarak yeterli potansiyele sahip olduğunu gösterir; ancak $+0.03\text{ mm}$'lik merkez kayması yüzünden $C_{pk} = 0.933$'e düşmüş ve üst sınırda hurda/yeniden işleme riski doğmuştur. İlk iyileştirme adımı pahalı makine revizyonu değil, takım ofset kalibrasyonuyla ortalamayı $20.00\text{ mm}$'ye çekmektir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Yalnızca $C_p$ Değerine Bakarak Sürecin Müşteri Şartını Karşıladığını İlan Etmek:** $C_p$ ortalamanın nerede olduğunu görmez; çok dar yayılımlı ama tamamen spesifikasyon dışına kaymış bir süreç yüksek $C_p$ ve sıfırın altında $C_{pk}$ üretebilir.
2. **Hata Fırsatı (CTQ) Sayısını Hesaba Katmadan Hata Oranı İle DPMO Karıştırmak:** Birden fazla kritik özelliğe sahip karmaşık ürünlerde her birim tek bir fırsat değildir; toplam fırsat = birim sayısı × birim başı fırsat sayısıdır.
3. **Ölçüm Sistemi Yeterliliğini (Gage R&R) Doğrulamadan Süreç Verisi Analiz Etmek:** Gözlenen toplam varyasyonun büyük kısmı ölçüm cihazından veya operatörden geliyorsa üretim sürecine yapılan her ayarlama gereksiz oynaklık (over-adjustment) yaratır.

---

## 7. Öz Değerlendirme Soruları

1. Takım ofseti düzeltilip ortalama tam 20.00 mm'ye çekilirse yeni $C_{pk}$ değeri kaç olur?
   *İpucu: Ortalama spesifikasyon merkezindeyken $C_{pk}$ değerinin $C_p$'ye eşitlendiğini hatırlayın.*
2. Aynı 50 000 parçada parça başı 4 yerine 2 CTQ tanımlanmış olsaydı 180 hatanın DPMO karşılığı nasıl değişirdi?
   *İpucu: Paydadaki toplam fırsat sayısının yarıya inmesinin DPMO'yu iki katına çıkardığını doğrulayın.*
3. DMAIC döngüsünde İyileştir (Improve) aşamasından sonra Kontrol (Control) aşaması neden vazgeçilmezdir?
   *İpucu: Kazanımların zamanla eski alışkanlıklara dönmesini önleyen kontrol kartları ve standart iş belgeleri açısından yanıtlayın.*

---

## 8. Kanonik Giriş Kaynakları

- **T. Pyzdek & P. Keller** — *The Six Sigma Handbook*: DMAIC ve SPC başyapıtı.
- **İlgili Kurum** — *Official Cert Guide / Study Guide*: Güncel sınav hedeflerinin resmi referansı.
- **J. Allspaw / Google SRE** — *Site Reliability Engineering*: Üretim güvenilirliği ve operasyon.
- **R. C. Martin / M. Kleppmann** — *Mimari ve Veri Kaynakları*: Uzun ömürlü temel ilkeler.
- **A. B. Badiru / P. L. M.** — *Project & Quality Management*: Süreç ve risk yönetimi.
