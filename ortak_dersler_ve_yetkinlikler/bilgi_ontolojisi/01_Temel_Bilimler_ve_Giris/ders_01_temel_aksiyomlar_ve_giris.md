[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Bilgi Ontolojisi: Temel Aksiyomlar ve Kuramsal Giriş
### *Bilgi Ontolojisi · Kademe 01 Ders ve Uygulama Modülü*

> *“Düzenlenmemiş bilgi gürültüdür; ilişkilendirilmemiş gerçekler ise yalnızca hafızayı yoran ağır birer yüktür.” — **Thomas Gruber (uyarlama)***

Bilgi ontolojisi, hem klasik felsefedeki varlık bilimi (*ontologia*: “ne vardır ve nasıl kategorize edilir?”) geleneğini hem de modern bilgisayar ve bilişsel bilimlerdeki biçimsel bilgi temsili (*formal ontology*) disiplinini birleştiren köprü alandır. Bir kütüphane kataloğundan tıbbi teşhis sistemlerine, kurumsal bilgi grafiklerinden kişisel Zettelkasten arşivlerine kadar her güvenilir bilgi yapısı açık ya da örtük bir ontolojiye dayanır. Kavramlar arasındaki ilişkiler tutarlı biçimde tanımlanmadığında insanlar birbirini yanlış anlar, yazılımlar aynı veriyi farklı yorumlar ve yapay zekâ modelleri mantıksal çelişkiler üretir. Bu giriş modülü, Kademe 02–04 arasındaki bilgi grafikleri, anlamsal web, kişisel bilgi mimarisi ve epistemik doğrulama derslerinin aksiyomatik zeminini kurar.

---

## 1. Epistemik Çekirdek İlkeler

Bilgi ontolojisinin kuramsal sağlamlığı üç temel ilkeye dayanır. Birinci ilke **kavramsal açıklık ve ayrışık atomikliktir**. Ontolojik bir sistemde her düğüm (kavram veya varlık) tek bir anlamı temsil etmeli ve muğlak eşanlamlılar denetimli sözlükle tekilleştirilmelidir. İki farklı uzman “müşteri”, “kullanıcı” ve “abone” terimlerini ayrı tanımlarla kullandığında ortaya çıkan semantik sürüklenme, veri bütünlüğünü hızla bozar. Bu nedenle iyi bir ontoloji yalnızca terimlerin listesini değil, her terimin sınırlarını ve kapsam dışı bıraktığı durumları da açıkça beyan eder.

İkinci ilke **ilişkisel zenginlik ve hiyerarşi disiplinidir**. Pek çok amatör not sistemi yalnızca klasörleme (ağaç hiyerarşisi) kullanır. Oysa gerçek dünyadaki kavramlar nadiren tek bir dala aittir; bir kavram aynı anda hem tarihsel bir olaya, hem matematiksel bir modele, hem de güncel bir uygulamaya bağlanabilir. Biçimsel ontoloji bu çok boyutluluğu *sınıf-alt sınıf* (`is-a`), *parça-bütün* (`part-of`), *neden-sonuç* (`causes`) ve *örnekleme* (`instance-of`) gibi tipli ve yönlü ilişkilerle ifade ederek bilgiyi düz bir listeden çok boyutlu bir çıkarım ağına dönüştürür.

Üçüncü ilke **açık dünya varsayımı ve sürekli evrimdir**. Biçimsel bilgi sistemlerinde “kaydedilmemiş olan şey yanlıştır” yaklaşımı (kapalı dünya varsayımı) bilimsel bilgi üretimi için çoğu kez tehlikelidir. Bir araştırmacı veya kurum, bilgisinin eksik olduğunu kabul etmeli; yeni kanıtlar geldiğinde mevcut şemayı yıkmadan yeni sınıflar ve özellikler ekleyebilecek genişletilebilir bir yapı kurmalıdır. Ontoloji donmuş bir müze vitrini değil, yaşayan bir kavramsal işletim sistemidir.

<!-- uaos:gorsel -->
![Semantic network](../../../assets/lessons/semantic_network.webp)

> **🔎 Kavram Odağı · Semantic network** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Semantic_network)
>
> *Görsel: Wikimedia Commons · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Semantic_Net.svg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Formal Modeller ve Karşılaştırma

### 2.1. Ontolojinin Biçimsel Beşlisi
Bilgisayar bilimi ve bilgi mühendisliğinde bir ontoloji genellikle beş bileşenli bir demet olarak modellenir:

$$\mathcal{O} = (\mathcal{C},\; \mathcal{H},\; \mathcal{R},\; \mathcal{A},\; \mathcal{I})$$

Burada $\mathcal{C}$ kavram/sınıf kümesini, $\mathcal{H} \subseteq \mathcal{C} \times \mathcal{C}$ taksonomik (`is-a`) hiyerarşiyi, $\mathcal{R}$ kavramlar arası tipli ilişkileri (ör. `yazaridir`, `uygular`), $\mathcal{A}$ sistemde her zaman doğru kabul edilen aksiyom ve kısıt kurallarını, $\mathcal{I}$ ise somut örnekleri (bireyleri) ifade eder. Bir çizge üzerinde düşünüldüğünde temel atomik bilgi birimi `(Özne, Yüklem, Nesne)` üçlüsüdür (*RDF triple*); örneğin `(Sokrates, ornegidir, Insan)`.

### 2.2. Geçişlilik ve Kalıtım Aksiyomu
Sınıflandırıcı hiyerarşinin en güçlü özelliği mantıksal çıkarım üretmesidir. Eğer $A \sqsubseteq B$ ($A$, $B$'nin alt sınıfıdır) ve $B \sqsubseteq C$ ise geçişlilik gereği $A \sqsubseteq C$ otomatik olarak doğrudur. Benzer şekilde $x \in A$ bireyi, $A$'nın sahip olduğu tüm zorunlu özellikleri $C$'den de devralır. Bu sayede her düğüme aynı bilgiyi tekrar tekrar yazmak gerekmez; tutarsızlıklar ise aksiyom denetleyicileriyle (*reasoner*) anında yakalanır.

### 2.3. Bilgi Düzenleme Modellerinin Karşılaştırılması

| Düzenleme Modeli | Temel Yapı | İlişki Türleri | Çıkarım / Sorgulama Gücü | Tipik Kullanım |
| :--- | :--- | :--- | :--- | :--- |
| **Klasör Hiyerarşisi** | Ağaç (tek ebeveyn) | Yalnızca kapsama | Düşük (dosya yolu araması) | Basit belge arşivleri |
| **Taksonomi / Etiket** | Kontrollü ağaç veya çoklu etiket | `is-a` veya düz etiketleme | Orta (kategori filtreleme) | Kütüphane, e-ticaret kataloğu |
| **Tezaurus** | Eş/zıt/geniş/dar terim ağı | `BT`, `NT`, `RT`, `SYN` | Orta–Yüksek (kavram genişletme) | Akademik dizinleme (MeSH) |
| **Biçimsel Ontoloji** | Yönlü etiketli çizge + aksiyomlar | Keyfî tipli ilişkiler + mantık kuralları | Çok Yüksek (otomatik çıkarım ve çelişki kontrolü) | Biyomedikal veri, bilgi grafikleri, AI RAG |

---

## 3. Ontoloji Tasarım ve Evrim Süreci

Thomas Gruber'in klasik tasarım ilkelerine (açıklık, tutarlılık, genişletilebilirlik, en az kodlama yanlılığı ve en az ontolojik taahhüt) uygun bir bilgi yapısı şu adımlarla kurulur:

```mermaid
flowchart LR
    A["Kapsam ve Yetkinlik\nSorularının Belirlenmesi"] --> B["Çekirdek Terimlerin\nToplanması ve Tanımı"]
    B --> C["Sınıf Hiyerarşisi\n(is-a / part-of)"]
    C --> D["İlişki, Alan/Değer\nve Aksiyom Tanımı"]
    D --> E["Örneklemeler (Instances)\nve Tutarlılık Testi"]
    E -->|"Yeni Alan Kanıtı"| A
```

---

## 4. Adım Adım Çözümlü Örnek: Kişisel Akademik Araştırma Ontolojisi Kurulumu

Bir lisansüstü öğrencisinin yüzlerce PDF makaleyi ve ders notunu sadece `2026/Makale/` klasörlerinde sakladığını, ancak bir tez bölümü yazarken argümanları birbirine bağlayamadığını varsayalım. Bu yapıyı basit ama işlevsel bir ontolojiye dönüştürelim.

**Adım 1 — Yetkinlik Sorularını Yazma:**
Ontoloji şu somut soruları yanıtlayabilmelidir: *(i)* “Hangi makaleler *X* hipotezini ampirik olarak destekliyor veya çürütüyor?”, *(ii)* “Hangi yöntemler *Y* veri seti üzerinde sınanmış?”, *(iii)* “Hangi temel kavram benim birden fazla dersimde tekrar ediyor?”

**Adım 2 — Çekirdek Sınıfları ($\mathcal{C}$) Tanımlama:**
Gereksiz ayrıntıya kaçmadan beş temel üst sınıf tanımlanır: `Kaynak`, `Kavram`, `Iddia`, `Yontem`, `Kanit`. Her dosya veya not artık yalnızca tek bir sınıfa aittir.

**Adım 3 — Tipli İlişkileri ($\mathcal{R}$) Belirleme:**
- `destekler(Kanit, Iddia)`
- `curutur(Kanit, Iddia)`
- `uygular(Kaynak, Yontem)`
- `tanimlar(Kaynak, Kavram)`
- `alt_kavramidir(Kavram, Kavram)` *(geçişli ilişki)*

**Adım 4 — Üçlü (Triple) Dökümü ve Çıkarım:**
- `(Makale_042, uygular, Panel_Regresyon)`
- `(Deney_17, destekler, Hipotez_Gelir_Esitsizligi)`
- `(Deney_17, curutur, Hipotez_Tam_Etkinlik)`
- `(Panel_Regresyon, alt_kavramidir, Ekonometrik_Yontem)`

Sadece dört satırlık bu yapı sayesinde sistem artık şu otomatik çıkarımı yapabilir: “`Makale_042`, bir `Ekonometrik_Yontem` uygular” ve “`Hipotez_Gelir_Esitsizligi` ile `Hipotez_Tam_Etkinlik` aynı veri kaynağından zıt kanıtlarla sınanmaktadır.” Klasik klasör yapısında bu mantıksal kesişimi görmek neredeyse imkânsızdır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“`is-a` (alt sınıf) ile `part-of` (parça-bütün) ilişkisini karıştırmak.”** En yaygın ontoloji hatasıdır. “Tekerlek bir otomobilin parçasıdır” (`part-of`), ama “tekerlek bir otomobildir” (`is-a`) değildir. Bu iki ilişki karıştırıldığında geçişlilik hatalı çıkarımlara (“tekerlek motorlu taşıttır”) yol açar.
2. **“Mükemmel ve evrensel bir ontolojiyi baştan eksiksiz kurmak gerekir.”** Aşırı mühendislik tuzağıdır. Kullanıcının hiçbir yetkinlik sorusuna hizmet etmeyen 200 sınıflık bir şema pratikte bakım yükü nedeniyle terk edilir. Sağlam kural, önce küçük ve net bir çekirdek kurup yalnızca gerçek ihtiyaç doğdukça genişletmektir.
3. **“Bilgi grafiği oluşturmak anlamayı garanti eder.”** Görsel olarak etkileyici düğüm ağları, tek başına derin düşünceyi ikame etmez. Eğer kavram bağlantıları öğrencinin kendi cümleleriyle gerekçelendirilmiyorsa yalnızca “etiketlenmiş kopyala-yapıştır” yığınına dönüşür.

---

## 6. Öz Değerlendirme Soruları

1. Kapalı dünya varsayımı ile açık dünya varsayımı arasındaki farkı bilimsel bir literatür veritabanı örneği üzerinde açıklayın. *(İpucu: Veritabanında bir yazarın ödül kaydının olmaması ne anlama gelir?)*
2. `is-a` ve `part-of` ilişkilerini doğru kullanan dörder kavram çifti yazın ve her biri için geçişlilik testini uygulayın. *(İpucu: “X bir Y'dir” cümlesinin doğruluğunu kontrol edin.)*
3. Bir hastanenin acil servisi için tasarlanacak basit bir ontolojide `C` sınıfları ve `R` ilişkilerini kapsayan üç adet yetkinlik sorusu (competency question) yazın. *(İpucu: Hasta, belirti, tetkik ve ön tanı arasındaki bağlantıları hedefleyin.)*
4. Kişisel not alma sisteminde neden “her şeyi tek bir katı klasöre koymak” yerine atomik not + tipli bağlantı modeli daha yüksek uzun vadeli kaldıraç sağlar? *(İpucu: Çok boyutlu bağlam ve yeniden keşfedilebilirlik.)*
5. Yukarıdaki beş bileşenli $\mathcal{O} = (\mathcal{C}, \mathcal{H}, \mathcal{R}, \mathcal{A}, \mathcal{I})$ modelinde aksiyom kümesi ($\mathcal{A}$) tamamen boş bırakılırsa sistem hangi yeteneğini kaybeder? *(İpucu: Çelişki denetimi ve otomatik çıkarım.)*

---

## Kaynakça

- **T. R. Gruber** — *A Translation Approach to Portable Ontology Specifications* (Knowledge Acquisition, 1993): Ontoloji tasarım ilkelerinin kurucu makalesi.
- **N. F. Noy & D. L. McGuinness** — *Ontology Development 101: A Guide to Creating Your First Ontology* (Stanford KSL): Uygulamalı ontoloji geliştirme kılavuzu.
- **D. Allemang, J. Hendler & F. Gandon** — *Semantic Web for the Working Ontologist* (ACM Books): RDF, RDFS, OWL ve bilgi grafikleri kanonu.
- **S. Ahrens** — *How to Take Smart Notes*: Zettelkasten, atomik notlama ve kişisel bilgi ağları.
- **B. Smith** — *Ontology* (Blackwell Guide to the Philosophy of Computing and Information): Felsefi ve biçimsel ontoloji ayrımı.
