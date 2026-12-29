[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Çalışma Ekonomisi ve Endüstri İlişkileri: Temel Aksiyomlar ve Kuramsal Giriş
### *Çalışma Ekonomisi ve Endüstri İlişkileri · Kademe 01 Ders ve Uygulama Modülü*

> *“İyi iktisatçı yalnızca bir politikanın görünen etkilerini değil, görünmeyen uzun dönem sonuçlarını da okur.” — **Frédéric Bastiat***

Bu modül, **Çalışma Ekonomisi ve Endüstri İlişkileri** disiplinini emek piyasası teorisi, beşeri sermaye yatırımı, ücret belirleme mekanizmaları, toplu pazarlık dinamikleri ve sosyal politika dengesi üzerinden temellendiren temel aksiyomları tanıtır. Kademe 02–04 arasındaki tüm iş hukuku, sosyal güvenlik, istihdam politikası ve endüstri ilişkileri dersleri bu kuramsal zemine oturur.

---

## 1. Epistemik Çekirdek İlkeler

- **Emek-Zaman Ödünleşimi ve Fırsat Maliyeti:** Bireyin çalışma kararı yalnızca ücret düzeyine değil, vazgeçilen boş zamanın (*leisure*) marjinal faydasına ve hanehalkı gelir yapısına bağlıdır.
- **Sözleşme, Güç Asimetrisi ve Kurumsal Çerçeve:** İş gücü sıradan bir meta değildir; işçi ile işveren arasındaki pazarlık gücü asimetrisi, sendikalar, toplu iş sözleşmeleri, asgari ücret ve iş hukuku normlarıyla dengelenir.
- **Nedensel Çıkarım Disiplini:** Örneğin asgari ücret artışının istihdam üzerindeki etkisini ölçmek için basit zaman serisi korelasyonu yerine *farkların farkı (DiD)* gibi ekonometrik tanımlama stratejileri kullanılır.
- **Denge ve Reel Satın Alma Gücü Gerçekçiliği:** Ücret müzakereleri nominal rakamlardan ziyade enflasyonla düzeltilmiş reel ücret, verimlilik artışı ve uzun dönemli istihdam/bilanço sürdürülebilirliği üzerinden değerlendirilir.

<!-- uaos:gorsel -->
![İşçi sendikası](../../../assets/lessons/trade_union.webp)

> **🔎 Kavram Odağı · İşçi sendikası** — İşçi sendikası, çalışanların sosyal, ekonomik hak ve çıkarlarını korumak, sorunlarını çözme amacı ile kurulmuş ekonomik öğeler taşıyan, devlet, siyasi parti ve iktidar örgütlenmelerinden bağımsız örgütlerdir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/%C4%B0%C5%9F%C3%A7i_sendikas%C4%B1)
>
> *Görsel: Ralph Chaplin · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:The_hand_that_will_rule_the_world.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### Beşeri Sermaye ve Net Bugünkü Değer (NPV)
Eğitim ve mesleki nitelik kazanımı bir yatırım kararıdır. Ek eğitim kararının rasyonel olması için gelecekteki beklenen ücret farklarının bugünkü değeri doğrudan ve dolaylı (vazgeçilen gelir) maliyetleri aşmalıdır:

$$\mathrm{NPV} = \sum_{t=0}^{T} \frac{CF_t}{(1+r)^t} \ge 0$$

### Fisher Denklemi ve Reel Ücret Koruma
Toplu iş sözleşmelerinde nominal ücret zammı ($i$), hedeflenen reel refah artışı ($r$) ve beklenen enflasyon ($\pi^e$) arasındaki temel denge Fisher denklemiyle ifade edilir:

$$1 + i = (1 + r)(1 + \pi^e)$$

Örneğin beklenen enflasyon yüksekken yalnızca eski gerçekleşen enflasyona göre zam yapmak, çalışanların reel satın alma gücünü dönem içinde aşındırır.

### Mincer Kazanç Fonksiyonu ve Doğrusal Regresyon (OLS)
İş gücü ekonomisinin en yaygın ampirik denklemi, logaritmik ücreti eğitim süresi ($S$) ve iş tecrübesiyle ($E$) ilişkilendirir:

$$y_i = \beta_0 + \beta_1 x_i + \varepsilon_i \quad \longrightarrow \quad \ln(w_i) = \beta_0 + \beta_1 S_i + \beta_2 E_i + \beta_3 E_i^2 + \varepsilon_i$$

Burada $\beta_1$ eğitimin yaklaşık yıllık getiri oranını, $\beta_2 > 0$ ve $\beta_3 < 0$ ise tecrübeye göre azalan marjinal kazanç artışını temsil eder.

### Emek Piyasası Yapılarının Karşılaştırması

| Piyasa Modeli | Ücret Belirleme Kuralı | İstihdam Etkisi (Asgari Ücret Artışında) |
| :--- | :--- | :--- |
| **Tam Rekabet** | $w = VMP_L$ (Marjinal ürün değeri) | Denge üzeri eşikte istihdam azalması beklenir |
| **Monopson (Tek Alıcı)** | $w < VMP_L$, $MFC_L = VMP_L$ | Belirli bir aralıkta *hem* ücret *hem* istihdam artabilir |
| **İkili Pazarlık / Sendika** | Nash pazarlık çözümü | Gelir paylaşımı ve verimlilik artışı öne çıkar |
| **Etkin Ücret (Efficiency Wage)** | Piyasa üstü ücret ile devamsızlık/çıkışı düşürme | İş gücü devri azalır, kuyruk işsizlik oluşabilir |

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["İş Gücü / Endüstri Sorunu"] --> B["Kuramsal Model & Anket/İdari Veri"]
    B --> C["Ekonometrik / Pazarlık Analizi"]
    C --> D["Senaryo: Ücret, Verimlilik & Enflasyon"]
    D --> E["Politika / Toplu Sözleşme Önerisi"]
    E -->|"İstihdam & Refah İzleme"| A
```

---

## 4. Adım Adım Çalışılmış Vaka: Toplu Sözleşmede Reel Ücret ve Eğitim Getirisi Analizi

Bir sanayi işletmesinde iki yıllık toplu sözleşme öncesi sendika ve işveren tarafının iki temel hesabı inceleyelim:

1. **Fisher Denklemiyle Nominal Zam Hesabı:** Beklenen yıllık enflasyon $\pi^e = 0.28$ (`%28`) ve iş kolu verimlilik artışı üzerinden hedeflenen yıllık reel ücret artışı $r = 0.04$ (`%4`) olsun.
   $$1 + i = (1 + 0.04)(1 + 0.28) = 1.04 \times 1.28 = 1.3312 \implies i = \%33.12$$
   Basit toplama ile yapılan `28 + 4 = %32.0` hesabı `1.12` puanlık reel kayıp doğururdu.
2. **Gelir ve İkame Etkisinin Ayrıştırılması:** Eğer ücret zammı sonrasında çalışanlar daha fazla mesai yapıyorsa **ikame etkisi** (boş zamanın pahalılaşması) baskındır; daha az mesai talep ediyorlarsa **gelir etkisi** (yüksek gelirle daha çok boş zaman tüketme isteği) baskındır.
3. **Mincer Katsayısının Yorumu:** Aynı sektör verisiyle tahmin edilen Mincer denkleminde $\hat{\beta}_1 = 0.085$ çıkmışsa, her ek yıl örgün eğitim ücreti ortalama yaklaşık `%8.5` (tam olarak $e^{0.085} - 1 \approx \%8.87$) artırmaktadır.
4. **Duyarlılık Kontrolü:** Eğer yetenek (*ability*) değişkenden dışlanmışsa $\hat{\beta}_1$ yukarı yönlü sapmalı (*omitted variable bias*) olabilir; bu nedenle mesleki eğitim politikalarında salt korelasyona dayanarak sübvansiyon bütçesi belirlenmez.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **"Her ücret artışı mutlaka işsizlik doğurur":** Bu sonuç yalnızca tam rekabetçi piyasa varsayımında kesindir. Monopsonistik yerel iş gücü piyasalarında, arama maliyetlerinin yüksek olduğu sektörlerde ve verimlilik kanallarının (*etkin ücret*) çalıştığı ortamlarda ılımlı ücret artışları istihdamı daraltmayabilir.
- **"Nominal ücret artışı refah artışıdır":** Para yanılsaması (*money illusion*) nedeniyle sık düşülen hatadır. Refahı belirleyen tek ölçüt, fiyatlar genel düzeyiyle düzeltilmiş reel ücret ve sosyal hakların toplamıdır.
- **"Eğitim süresi her zaman doğrudan üretkenlik yaratır":** *Sinyalleme (signaling)* kuramına göre diploma bazen bireyin becerisini artırmaktan çok mevcut yeteneğini işverene gösteren bir filtre işlevi görür; bu ayrım kamu eğitim bütçesi kararlarında kritiktir.
- **"Sendikalar yalnızca maliyet unsuru oluşturur":** Freeman ve Medoff'un *çıkış-ses (exit-voice)* yaklaşımına göre sendikalar, çalışanlara sorunları dile getirme kanalı sunarak iş gücü devir hızını (*turnover*) düşürebilir ve kurumsal verimliliği destekleyebilir.

---

## 6. Öz Değerlendirme Soruları

1. **Çalışanların "rezervasyon ücreti" nedir ve sosyal yardım tasarımı bu eşiği nasıl etkiler?** *(İpucu: Bireyin iş gücü piyasasına girmeye razı olduğu en düşük ücret ile çalışma dışı geliri ilişkilendirin.)*
2. **Geriye kıvrılan (*backward-bending*) emek arzı eğrisinin üst bölgesinde hangi etki baskındır?** *(İpucu: Yüksek ücret düzeylerinde gelir etkisi ile ikame etkisinin yönlerini kıyaslayın.)*
3. **Beklenen enflasyon `%20`, nominal ücret zammı `%26` ise kesin reel ücret değişimi kaçtır?** *(İpucu: $(1.26 / 1.20) - 1$ oranını hesaplayın.)*
4. **Mincer denkleminde tecrübenin karesinin ($E^2$) katsayısının genellikle negatif çıkması iktisaden ne anlama gelir?** *(İpucu: Yaşam boyu beşeri sermaye birikimi ve azalan marjinal getiriye değinin.)*
5. **ILO'nun temel çalışma standartları ile işletmenin kısa vadeli maliyet baskısı arasındaki gerilim kurumsal sürdürülebilirlik açısından nasıl yönetilir?** *(İpucu: Uzun dönemli verimlilik, itibar ve tedarik zinciri uyum risklerini tartışın.)*

---

## Kaynakça

- **G. J. Borjas** — *Labor Economics* (McGraw-Hill): Emek arzı, talebi, beşeri sermaye ve işsizlik teorisi.
- **R. G. Ehrenberg, R. S. Smith, K. F. Hallock** — *Modern Labor Economics* (Routledge): Uygulamalı iş gücü piyasası politikaları.
- **R. B. Freeman & J. L. Medoff** — *What Do Unions Do?* (Basic Books): Sendikaların *tekel* ve *ses* yüzlerinin ampirik analizi.
- **G. N. Mankiw** — *Principles of Economics* (Cengage): Mikro ve makroekonomi temel çerçevesi.
- **J. M. Wooldridge** — *Introductory Econometrics* (Cengage): Mincer denklemi, içsellik ve politika etki analizi.
- **ILO** — *Declaration on Fundamental Principles and Rights at Work*: Uluslararası temel çalışma standartları.
