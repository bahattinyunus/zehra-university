[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Bilgi ve Belge Yönetimi: Temel Aksiyomlar ve Kuramsal Giriş
### *Bilgi ve Belge Yönetimi · Kademe 01 Ders ve Uygulama Modülü*

> *“Kendini tanımak ve toplumu anlamak, geçmişin hafızasıyla geleceğin muhakemesini birleştirir.” — **İbn-i Haldun***

İnsanlık tarihinin sürekliliği, bilginin yalnızca üretilmesine değil; **kayıt altına alınmasına, düzenlenmesine, doğruluğunun korunmasına ve gelecek kuşaklara erişilebilir kılınmasına** bağlıdır. Mezopotamya kil tabletlerinden İskenderiye Kütüphanesine, Osmanlı arşiv defterlerinden modern dijital kütüphanelere ve veri depolarına uzanan bu gelenek, günümüzde **Bilgi ve Belge Yönetimi** (kütüphanecilik, arşivcilik ve enformasyon bilimi) disiplininde kuramsallaşmıştır. Paul Otlet ve Henri La Fontaine'in 20. yüzyıl başında evrensel bibliyografik sınıflandırma hayali, S. R. Ranganathan'ın 1931'de formüle ettiği *"Kütüphane Biliminin Beş Yasası"* ve Claude Shannon ile Gerard Salton'ın bilgi erişim modelleri bu alanın entelektüel omurgasını oluşturur. Günümüzdeki dijital bolluk çağında temel sorun artık bilgiye ulaşamamak değil; güvenilir, bağlamı korunmuş, uzun vadede okunabilir ve aranabilir bilgiyi gürültüden ayırabilmektir.

Bu modül, **Bilgi ve Belge Yönetimi** disiplinini ayakta tutan temel aksiyomları, kavramsal yasaları ve biçimsel ilkeleri tanıtır. Kademe 02–04 arasındaki kataloglama (RDA/MARC21), arşivsel tasnif, dijital koruma (OAIS), bilgi erişim ve bibliyometri dersleri bu aksiyomatik zemin üzerine inşa edilir.

---

## 1. Epistemik Çekirdek İlkeler

Bilgi ve belge yönetimi üç temel epistemik ilkeye dayanır. Birincisi **birincil kaynak ve bağlamsallaştırma**dır: özellikle arşivcilikte bir belge tek başına asla bir kütüphane kitabı gibi "konusuna göre" parçalanmaz; belgenin üretildiği kurum ve işlem süreciyle olan bağı (**köken/provenance ilkesi**) onun hukuki ve tarihsel kanıt değerinin (*authenticity* ve *reliability*) teminatıdır. İkincisi **yöntemsel çoğulculuk**tur: kullanıcı bilgi arama davranışlarını anlamak için etnografik gözlem ve mülakat gibi nitel yöntemlerle; bibliyometrik atıf analizi, arama motoru duyarlılık/kesinlik (*precision/recall*) testleri ve ölçek güvenilirliği gibi nicel yöntemler birlikte kullanılır. Üçüncüsü **etik ve refleksivite**dir: sansür karşıtı bilgi erişim özgürlüğü, kişisel verilerin gizliliği, telif hakları dengesi ve sınıflandırma şemalarının taşıyabileceği kültürel önyargıların şeffaf biçimde sorgulanması meslek etiğinin çekirdeğidir.

<!-- uaos:gorsel -->
![Arşiv](../../../assets/lessons/archive.webp)

> **🔎 Kavram Odağı · Arşiv** — Arşiv ya da belgelik, bütün dünyada kurumların gerçek ve tüzel kişilerin faaliyetleri sonucunda meydana gelen, idari, hukuksal, tanıklık, kurumsal değeri olan ya da tekrar kullanılmak üzere üretilen her türlü görsel, yazılı ve data bilgilerinin tutulduğu ve saklandığı yerdir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Ar%C5%9Fiv)
>
> *Görsel: Archivo-FSP · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Fondos_archivo.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

Bilgi ve belge yönetiminin temelini oluşturan kanonik ilkeler ve ölçüm araçları aşağıdaki gibidir.

### Arşivciliğin İki Büyük İlkesi: *Provenance* ve *Original Order*

19. yüzyılda Fransız ve Hollanda arşiv okullarınca formüle edilen ***Respect des fonds* (Köken İlkesi)**, farklı kurum veya kişilerin ürettiği belgelerin asla birbirine karıştırılmamasını emreder. ***Original Order* (Asli Düzen İlkesi)** ise belgelerin üretildiği kurumdaki orijinal dosyalama sırasının korunmasını gerektirir; çünkü düzenin kendisi idari kararların izini taşır.

### Ranganathan'ın Beş Yasası ve FAIR Veri İlkeleri

S. R. Ranganathan'ın *"Kitaplar kullanım içindir; her okura kitabı; her kitaba okuru; okurun zamanını koruyun; kütüphane büyüyen bir organizmadır"* yasaları, modern dijital çağda araştırma verisi için **FAIR** ilkelerine (Bulunabilir — *Findable*, Erişilebilir — *Accessible*, Birlikte Çalışabilir — *Interoperable*, Yeniden Kullanılabilir — *Reusable*) evrilmiştir.

### Bilgi Erişim Başarımı ve Ölçüm Güvenilirliği

Bir arama veya kataloglama sisteminin etkinliği **Kesinlik ($P$ — *Precision*)**, **Duyarlılık ($R$ — *Recall*)** ve bunların harmonik ortalaması olan **$F_1$ skoru** ile ölçülür:

$$P = \frac{TP}{TP + FP}, \qquad R = \frac{TP}{TP + FN}, \qquad F_1 = \frac{2PR}{P + R}$$

Kullanıcı memnuniyeti, bilgi okuryazarlığı veya dijital hizmet kalitesi gibi anket tabanlı değerlendirmelerde ise ölçek maddelerinin iç tutarlılığı **Cronbach $\alpha$** ile doğrulanır:

$$\alpha = \frac{k}{k-1}\left(1 - \frac{\sum_{i=1}^k \sigma_i^2}{\sigma_T^2}\right)$$

### Üçgenleme ve Dönemsel Bağlam İlkeleri

Bir arşiv fonunun veya bibliyometrik eğilimin yorumlanmasında üstveri (*metadata*), fiziksel/dijital belge incelemesi ve kullanıcı logları çapraz doğrulanır (üçgenleme); geçmiş dönem sınıflandırma başlıkları da kendi tarihsel bağlamında eleştirel biçimde okunur.

### Kütüphane, Arşiv ve Dijital Veri Deposunun Karşılaştırması

| Boyut | Kütüphane | Arşiv | Dijital Veri Deposu (Repository) |
| :--- | :--- | :--- | :--- |
| **Temel Materyal** | Yayınlanmış kitap, dergi, medya | Kurumsal/kişisel organik kayıt ve belgeler | Araştırma veri setleri, ön baskılar, kod |
| **Düzenleme İlkesi** | Konu sınıflandırması (DDC, UDC, LCC) | Köken (*provenance*) ve asli düzen | Kalıcı tanımlayıcı (DOI), üstveri (Dublin Core) |
| **Biriciklik** | Çoğu zaman çok nüshalı | Tek/eşsiz, bağlama bağımlı | Sürüm kontrollü ve sağlama toplamlı (*checksum*) |
| **Temel Risk** | Koleksiyon güncelliği ve erişim | Fiziksel bozulma ve bağlam kaybı | Format eskimesi ve bit çürümesi (*bit rot*) |

### Bilgi Yaşam Döngüsü ve Erişim Akışı

```mermaid
flowchart LR
    A["Bilgi / Belge Üretimi"] --> B["Değerlendirme ve Ayıklama"]
    B --> C["Köken Koruma ve Üstveri (Metadata)"]
    C --> D["Uzun Süreli Saklama (OAIS / Koruma)"]
    D --> E["Dizinleme ve Erişim Hizmeti (P/R)"]
    E --> F["Kullanıcı Analizi ve Üçgenleme"]
    F -->|"Yeni Bilgi Üretimi ve Geri Bildirim"| A
```

---

## 3. Adım Adım Çözümlü Uygulama: Bilgi Erişim Sistemi ($P$, $R$, $F_1$) Değerlendirmesi

Bir üniversite kütüphanesi arşivindeki 1\,000 belgelik test derleminde belirli bir araştırma konusuyla gerçekten ilgili (uzmanlarca işaretlenmiş) toplam **80 belge** bulunmaktadır. İki farklı arama stratejisi sınanmıştır:
- **Strateji A (Dar Anahtar Sözcük Arama):** Toplam **50 belge** getirmiş, bunların **40'ı** gerçekten ilgili çıkmıştır.
- **Strateji B (Genişletilmiş Kontrollü Terim / Eş anlamlı Arama):** Toplam **120 belge** getirmiş, bunların **72'si** gerçekten ilgili çıkmıştır.

**Adım 1 — Karmaşıklık bileşenlerini ($TP, FP, FN$) çıkaralım.**
- *Strateji A:* $TP = 40$, $FP = 50 - 40 = 10$, $FN = 80 - 40 = 40$.
- *Strateji B:* $TP = 72$, $FP = 120 - 72 = 48$, $FN = 80 - 72 = 8$.

**Adım 2 — Kesinlik ($P$), Duyarlılık ($R$) ve $F_1$ skorlarını hesaplayalım.**
- *Strateji A:*
$$P_A = \frac{40}{50} = 0.80\ (\%80), \quad R_A = \frac{40}{80} = 0.50\ (\%50)$$
$$F_{1,A} = \frac{2 \times 0.80 \times 0.50}{0.80 + 0.50} = \frac{0.80}{1.30} \approx 0.615$$
- *Strateji B:*
$$P_B = \frac{72}{120} = 0.60\ (\%60), \quad R_B = \frac{72}{80} = 0.90\ (\%90)$$
$$F_{1,B} = \frac{2 \times 0.60 \times 0.90}{0.60 + 0.90} = \frac{1.08}{1.50} = 0.720$$

**Adım 3 — Uygulamalı karar yorumu.**
Bir lisans öğrencisi hızlıca birkaç temiz kaynak arıyorsa Strateji A'nın yüksek kesinliği ($\%80$) daha verimlidir. Ancak sistematik derleme veya hukuki arşiv taraması yapan bir araştırmacı ilgili belgelerin yarısını kaybetmeyi göze alamaz; bu nedenle yüksek duyarlılıklı ($\%90$) ve daha yüksek genel dengeli ($F_1 = 0.720$) Strateji B tercih edilmelidir.

---

## 4. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

Bu alanda en sık düşülen yanılgı, **"her şeyi tarayıp PDF yaparak buluta yüklemenin dijital koruma anlamına geldiği"** düşüncesidir. Oysa sayısallaştırma yalnızca erişim kopyası üretir; gerçek uzun süreli dijital koruma açık/standart dosya biçimleri (PDF/A, TIFF, XML), teknik ve idari üstveri, düzenli bütünlük denetimi (*checksum/fixity*) ve çoklu coğrafi yedekleme (örneğin 3-2-1 kuralı) gerektirir.

İkinci yaygın yanılgı, **"Google gibi arama motorları varken kataloglama, otorite dizini ve kontrollü sözlüklerin gereksiz olduğu"** varsayımıdır. Tam metin arama eşanlamlıları, yazım varyasyonlarını, eski/yeni yer ve kişi adlarını (örneğin farklı yazılmış yazar soyadlarını) birleştiremez; oysa otorite kontrolü ve üstveri şemaları yüksek duyarlılık ve kesinliği birlikte güvence altına alır. Üçüncü kritik hata ise **arşiv belgelerini konu başlıklarına göre parçalayarak yeniden dosyalamaktır**; bu müdahale *provenance* ilkesini ihlal eder ve belgenin kanıt bağlamını kalıcı olarak tahrip eder.

---

## 5. Öz Değerlendirme Soruları

1. Arşivcilikte *provenance* (köken) ve *original order* (asli düzen) ilkeleri neden kütüphanelerin konu sınıflandırmasından farklı bir mantık izler? (*İpucu: Belgenin organik işlem bağlamı ile tekil kitapların konu bağımsızlığını kıyaslayın.*)
2. Yukarıdaki örnekte Strateji C 100 belge getirip bunların 60'ının ilgili olduğunu gösterirse (toplam ilgili yine 80), $P$, $R$ ve $F_1$ değerlerini hesaplayın. (*İpucu: $P=0.60$, $R=0.75$ için harmonik ortalamayı bulun.*)
3. "Bir belgeyi tarayıp bulut diskte saklamak" ile OAIS standardına uygun "dijital koruma" arasındaki temel farklar nelerdir? (*İpucu: Üstveri, format göçü ve sağlama toplamı kavramlarını ekleyin.*)
4. Bilgi erişimde kesinlik (*precision*) ile duyarlılık (*recall*) arasındaki ödünleşim (*trade-off*) neden kaçınılmazdır? (*İpucu: Hukuki/tıbbi tarama ile hızlı bilgi aramayı karşılaştırın.*)
5. FAIR veri ilkelerinin bilimde tekrarlanabilirlik ve uzun vadeli kurumsal hafıza açısından katkısını özetleyin. (*İpucu: Bulunabilirlik ve birlikte çalışabilirlik standartlarını düşünün.*)

---

## Kaynakça

- **Ranganathan, S. R.** (1931). *The Five Laws of Library Science*. Madras Library Association. (Kütüphane ve bilgi biliminin kurucu beş aksiyomu.)
- **Manning, C. D., Raghavan, P., & Schütze, H.** (2008). *Introduction to Information Retrieval*. Cambridge University Press. (Kesinlik, duyarlılık, $F_1$ ve dizinleme kuramı.)
- **Schellenberg, T. R.** (1956/2003). *Modern Archives: Principles and Techniques*. Society of American Archivists. (Modern arşiv değerlendirme ve düzenleme ilkeleri.)
- **Wilkinson, M. D. et al.** (2016). The FAIR Guiding Principles for scientific data management and stewardship. *Scientific Data*, 3, 160018. (Modern araştırma verisi yönetim standardı.)
- **İbn-i Haldun** (1377/2019). *Mukaddime* (Çev. S. Uludağ). Dergâh Yayınları. (Tarihsel kaynak ve toplumsal hafıza perspektifi.)
- **Creswell, J. W., & Creswell, J. D.** (2018). *Research Design* (5th ed.). SAGE. (Kullanıcı araştırmalarında karma yöntem ve Cronbach $\alpha$ güvenilirliği.)
