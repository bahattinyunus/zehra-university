[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Maliye: Temel Aksiyomlar ve Kuramsal Giriş
### *Maliye · Kademe 01 Ders ve Uygulama Modülü*

> *“İyi iktisatçı yalnızca bir politikanın görünen etkilerini değil, görünmeyen uzun dönem sonuçlarını da okur.” — **Frédéric Bastiat***

Bu modül, **Maliye** (kamu ekonomisi) disiplinini piyasa başarısızlıkları, kamusal mallar, dışsallıklar, vergi teorisi, gelir dağılımı ve kamu borcu sürdürülebilirliği ekseninde kuran temel aksiyomları tanıtır. Devletin ekonomide *neden*, *hangi araçlarla* ve *hangi verimlilik-adalet ödünleşimi altında* müdahale ettiğini çözümlemek, Kademe 02–04 arasındaki tüm vergi hukuku, bütçe ve maliye politikası derslerinin omurgasıdır.

---

## 1. Epistemik Çekirdek İlkeler

- **Görünen ve Görünmeyen Mali Etkiler:** Frédéric Bastiat'nın uyardığı gibi, bir verginin *kanuni mükellefi* ile *ekonomik yükünü taşıyan* (*vergi yansıması*) aynı kişi olmayabilir. Politika analizi ikincil davranışsal tepkileri hesaba katar.
- **Verimlilik ve Hakkaniyet Ödünleşimi:** Neredeyse her vergi ve transfer sistemi nispi fiyatları bozarak bir refah kaybı (*deadweight loss / Harberger üçgeni*) doğurur. Maliye biliminin özü, toplumsal adalet hedeflerini en düşük verimlilik kaybıyla finanse etmektir.
- **Bütçe Kısıtı ve Zamanlar Arası Gerçekçilik:** Bugünün borçla finanse edilen kamu harcaması, yarının vergi veya enflasyon yükümlülüğüdür. Reel faiz ($r$) ile büyüme hızı ($g$) arasındaki fark, borç dinamiğinin temel belirleyicisidir.
- **Nedensel Çıkarım Disiplini:** Vergi oranı değişikliklerinin gelir, kayıt dışılık ve yatırım üzerindeki etkisini ölçmek için korelasyondan arındırılmış ekonometrik tanımlama stratejileri kullanılır.

<!-- uaos:gorsel -->
![Vergi](../../../assets/lessons/tax.webp)

> **🔎 Kavram Odağı · Vergi** — Vergi, bir kamu otoritesinin vergiye tâbi olan bir alışveriş gerçekleştiren herkesten tahsil ettiği karşılıksız bir ödemedir. Vergi mükelleffiyeti, hem gerçek kişileri, hem de tüzel kişileri kapsar. Gelir elde etmek ikincil bir amaç olabilir. Ücretler ve katkı payları ise belirli görevler ve hizmetler için kullanılır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Vergi)
>
> *Görsel: Pieter Brueghel the Younger · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Pieter_Brueghel_the_Younger,_%27Paying_the_Tax_(The_Tax_Collector)%27_oil_on_panel,_1620-1640._USC_Fisher_Museum_of_Art.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### Kamu Malları ve Samuelson Koşulu
Mallar, tüketimde *rekabet* (*rivalry*) ve tüketimden *dışlanabilirlik* (*excludability*) ekseninde dörde ayrılır:

| Mal Türü | Rekabet Var mı? | Dışlanabilir mi? | Tipik Örnek | Temel Piyasa Sorunu |
| :--- | :---: | :---: | :--- | :--- |
| **Özel Mal** | Evet | Evet | Gıda, giyim | Yok (piyasa etkin çalışabilir) |
| **Kulüp Malı** | Hayır | Evet | Şifreli yayın, ücretli otoyol | Doğal tekel fiyatlaması |
| **Ortak Kaynak** | Evet | Hayır | Açık deniz balıkçılığı, mera | Ortakların trajedisi (aşırı kullanım) |
| **Tam Kamusal Mal** | Hayır | Hayır | Ulusal savunma, deniz feneri | Bedavacılık (*free-rider*) ve yetersiz sunum |

Tam kamusal mallarda optimal üretim düzeyi, özel mallardan farklı olarak bireysel talep eğrilerinin *dikey* toplamının marjinal maliyete eşitlendiği **Samuelson Koşulu** ile belirlenir: $\sum_{i=1}^{n} MRS_i = MRT$.

### Vergi Yansıması ve Dara Kaybı (Deadweight Loss)
Birim vergi ($t$) altında tüketici ve üreticinin vergi yükünü paylaşım oranı, talep ($\varepsilon_d$) ve arz ($\varepsilon_s$) fiyat esnekliklerinin görece büyüklüğüne bağlıdır: daha esnek olmayan (*inelastic*) taraf yükün daha büyük kısmını taşır. Verginin yarattığı etkinlik kaybı (*Harberger üçgeni*), yaklaşık olarak vergi oranının **karesiyle** büyür:

$$\mathrm{DWL} \approx \frac{1}{2} \cdot \tau^2 \cdot \frac{\varepsilon_s |\varepsilon_d|}{\varepsilon_s + |\varepsilon_d|} \cdot (P \cdot Q)$$

Bu ilişki, vergi oranını iki katına çıkarmanın verimlilik kaybını yaklaşık **dört katına** çıkarması nedeniyle *düşük oranlı, geniş tabanlı* vergi ilkesinin matematiksel temelidir.

### Paranın Zaman Değeri, Fisher ve Kamu Borcu Dinamiği
Kamu altyapı yatırımları ve uzun vadeli sosyal güvenlik yükümlülükleri **NPV** ve **Fisher denklemi** üzerinden reel olarak değerlendirilir:

$$\mathrm{NPV} = \sum_{t=0}^{T} \frac{CF_t}{(1+r)^t}, \qquad 1 + i = (1 + r)(1 + \pi^e)$$

Kamu borç/GSYH oranının ($b_t$) yıllık hareket denklemi ise birincil bütçe dengesi ($pb_t$ — faiz dışı fazla pozitif) üzerinden yazılır:

$$\Delta b_t \approx \frac{r - g}{1 + g}\, b_{t-1} - pb_t$$

Eğer reel borçlanma faizi ($r$) reel büyüme hızından ($g$) büyükse ($r > g$), borç oranını sabit tutabilmek için devletin mutlaka **faiz dışı fazla** ($pb_t > 0$) vermesi gerekir.

### Ampirik Maliye ve Doğrusal Regresyon (OLS)
Vergi esnekliği (*tax buoyancy*) ve mali çarpan tahminleri ekonometrik regresyonlarla sınanır:

$$y_i = \beta_0 + \beta_1 x_i + \varepsilon_i$$

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["Piyasa Başarısızlığı / Kamu İhtiyacı"] --> B["Araç Seçimi: Vergi, Sübvansiyon, Düzenleme"]
    B --> C["Yansıma, DWL & Bölüşüm Analizi"]
    C --> D["Bütçe & Borç Dinamiği Testi (r-g)"]
    D --> E["Maliye Politikası Önerisi"]
    E -->|"Sayıştay & Etki İzleme"| A
```

---

## 4. Adım Adım Çalışılmış Örnek: Borç Sürdürülebilirliği ve Vergi Dara Kaybı

Bir ülkenin kamu borcu/GSYH oranı $b_{t-1} = 0.60$ (`%60`), yıllık reel faiz oranı $r = 0.06$ (`%6`) ve reel GSYH büyüme hızı $g = 0.03$ (`%3`) olsun.

1. **Borç Oranını Sabitleyecek Faiz Dışı Fazla ($\Delta b_t = 0$):**
   $$pb^* = \frac{r - g}{1 + g}\, b_{t-1} = \frac{0.06 - 0.03}{1.03} \times 0.60 \approx 0.01748 \quad (\%1.75\text{ GSYH})$$
   Eğer bütçe dengesi `0` (`pb = 0`) ise borç/GSYH oranı bir yılda yaklaşık `1.75` puan kendiliğinden artar.
2. **Faiz Şoku Duyarlılığı:** Reel faizin `%6`'dan `%9`'a sıçraması hâlinde gereken faiz dışı fazla:
   $$pb^* = \frac{0.09 - 0.03}{1.03} \times 0.60 \approx \%3.50\text{ GSYH}$$
   Yani yalnızca `3` puanlık reel faiz artışı gereken mali uyumu tam iki katına çıkarır.
3. **Vergi Tabanı vs Oran Karşılaştırması:** Bu ek geliri sağlamak için zaten `%20` vergi uygulanan tek bir dar sektörde oranı `%30`'a çıkarmak, orandaki `%50` artış nedeniyle DWL'yi $(30/20)^2 = 2.25$ katına sıçratır. Buna karşın muafiyetleri daraltıp kayıt dışılığı azaltarak geniş tabanlı `%2`–`3` ek oran uygulamak çok daha düşük refah kaybı üretir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **"Kurumlar vergisini yalnızca sermayedarlar öder":** Hayır. Sermayenin uluslararası hareketli olduğu açık ekonomilerde vergi yükü kısmen daha düşük ücretler (emek) ve daha yüksek ürün fiyatları (tüketiciler) üzerinden toplumun geniş kesimlerine yansır.
- **"Vergi oranını artırmak her zaman vergi gelirini artırır":** Laffer eğrisi mantığına göre çok yüksek oranlarda kaçınma, kayıt dışılık ve iş/yatırım daralması nedeniyle toplam tahsilat azalabilir; ancak çoğu ülke pratikte eğrinin yükselen tarafında bulunduğundan her indirim de "kendi kendini finanse etmez".
- **"Kamu bütçesi ile aile bütçesi tamamen aynıdır":** Yanlıştır. Kendi parasını ihraç eden ve vergilendirme yetkisine sahip bir devlet, durgunluk dönemlerinde *otomatik dengeleyiciler* ve karşı-konjonktürel maliye politikası kullanabilir; ancak bu alan enflasyon ve borç sürdürülebilirliği ($r-g$) kısıtlarıyla sınırlıdır.
- **"Dışsallıklar sadece yasak veya vergi ile çözülür":** *Coase Teoremi*, mülkiyet hakları net tanımlı ve işlem maliyetleri düşük olduğunda tarafların doğrudan pazarlıkla da etkin sonuca ulaşabileceğini gösterir; ancak milyonlarca kirleticinin olduğu iklim krizi gibi sorunlarda Pigou vergisi veya emisyon ticareti zorunlu hâle gelir.

---

## 6. Öz Değerlendirme Soruları

1. **Bir malın "kamusal mal" olabilmesi için mutlaka devlet tarafından üretilmesi gerekir mi? *Sunum* ve *finansman* ayrımını açıklayın.** *(İpucu: Kamu tarafından finanse edilip özel şirketçe üretilen altyapı veya aşı alımlarını düşünün.)*
2. **İnsülin gibi talep esnekliği sıfıra yakın bir ilaca üretici üzerinden birim vergi konursa ekonomik yükü kim taşır?** *(İpucu: Yansıma kuralını esnekliği düşük olan tarafa uygulayın.)*
3. **Borç/GSYH oranı `%80`, reel büyüme `%4` ve reel faiz `%2` ise borç oranı faiz dışı denge `0` iken nasıl değişir?** *(İpucu: $(r-g)$ farkının negatif işaretine dikkat edin.)*
4. **Vergi oranını `%10`'dan `%20`'ye çıkarmak dara kaybını (Harberger üçgeni) yaklaşık kaç katına çıkarır?** *(İpucu: DWL'nin vergi oranının karesiyle orantılı olduğunu hatırlayın.)*
5. **Ramsey optimal vergileme kuralının temel verimlilik önerisi neden gelir dağılımı adaleti açısından tartışmalıdır?** *(İpucu: Zorunlu tüketim mallarının düşük talep esnekliği ve azalan oranlılık (*regressivity*) sorununu tartışın.)*

---

## Kaynakça

- **J. Gruber** — *Public Finance and Public Policy* (Worth Publishers): Modern uygulamalı kamu ekonomisi ders kitabı.
- **H. S. Rosen & T. Gayer** — *Public Finance* (McGraw-Hill): Vergi teorisi, DWL ve harcama analizi kanonu.
- **J. E. Stiglitz & J. K. Rosengard** — *Economics of the Public Sector* (W. W. Norton): Piyasa başarısızlığı ve devlet rolü.
- **A. B. Atkinson & J. E. Stiglitz** — *Lectures on Public Economics* (Princeton University Press): İleri optimal vergileme.
- **G. N. Mankiw** — *Principles of Economics* (Cengage): Esneklik, vergi yansıması ve teşvik temelleri.
