[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Sümeroloji: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Sümeroloji · Kademe 06 Ders ve Uygulama Modülü*

> *“Tarih Sümer'de başlar.” — **Samuel Noah Kramer***

---

## 1. Kavramsal Çerçeve: Çivi Yazılı Tabletlerden Dijital Asuroloji ve Uluslararası Filoloji Standartlarına

**Sümeroloji**, ölü bir dil ve izole bir dilbilim alanı olan Sümercenin çivi yazılı kil tabletlerini, idari-ekonomik kayıtlarını, hukuk metinlerini ve edebi-mitolojik külliyatını (ör. *Gılgamış* döngüsü, *İnanna'nın Yeraltına İnişi*, *Ur-Namma Yasaları*) çözümleyen ileri düzey bir filoloji disiplinidir. Modern dünyada Sümeroloji araştırmacısı yalnızca el kopyası (*autograph*) çizen bir epigraf değil; küresel açık erişimli dijital derlemlere (**CDLI**, **ORACC**, **ETCSL**, **ePSD2**) standart sözdiziminde veri üreten, **Unicode Cuneiform** ve **ATF** kodlamasına hâkim, **UNESCO 1970** kapsamında köken araştırması (*provenance*) etiğini uygulayan bir dijital beşerî bilimler uzmanıdır.

Bu modül; yaşayan dillerin CEFR ölçeğinden farklı olarak **epigrafik doğrulama**, **üç katmanlı transliterasyon**, **dijital görüntüleme (RTI/3B)**, **müze/kültür mirası etiği** ve **uluslararası akademik neşir** standartlarını Sümerolojiye özgü biçimde yapılandırır.

---

## 2. Küresel Standartlar, Dijital Derlemler ve Mesleki Yetkinlik Matrisi

| Kategori | Standart / Platform / Norm | Kurum / Proje | Kapsam ve Bilimsel / Kurumsal Değer |
| :--- | :--- | :--- | :--- |
| **Dijital Çivi Yazısı Derlemi** | **CDLI & ATF** (*ASCII Transliteration Format*) | UCLA / Max Planck / Oxford | 350.000+ tabletin metadata, fotoğraf ve makinece ayrıştırılabilir transliterasyon standardı (`P-numarası` kalıcı kimlik). |
| **Derlem ve Sözdizim** | **ORACC** (*Open Richly Annotated Cuneiform Corpus*) | UPenn / LMU Münih / Cambridge | Lemmatize edilmiş, morfolojik etiketli çivi yazılı metin yayıncılığı ve XTF/TEI uyumu. |
| **Sözlük ve Edebiyat** | **ePSD2** & **ETCSL** | UPenn / Oxford Üniversitesi | Elektronik Sümerce Sözlük ve Sümer Edebiyatı Elektronik Derlemi; standart eser kısaltmaları. |
| **İşaret Listeleri** | **Borger (MZL) / Labat / Ellermeier / ŠL** | Uluslararası Asuroloji | Çivi yazısı işaret değerlerinin tekil katalog numaralarıyla çapraz referanslanması. |
| **Epigrafik İşaretleme** | **Leiden Sözleşmesi (CDLI/ORACC Uyarlaması)** | Uluslararası Epigrafi | Kırık, okunamayan, restore edilen ve silinen işaretlerin köşeli/yarım parantezlerle şeffaf gösterimi. |
| **Karakter Kodlama** | **Unicode Cuneiform (`U+12000–U+123FF`)** | Unicode Consortium | Kil tablet işaretlerinin dijital ortamda yazı tipi bağımsız temsili (tarihsel öncül: *Sumero-Akkadian*). |
| **Yüzey Belgeleme** | **RTI** (*Reflectance Transformation Imaging*) / 3B | Cultural Heritage Imaging | Aşınmış tablet yüzeylerindeki silik çivi izlerini sanal yönlü ışıkla kayıpsız görüntüleme. |
| **Etik ve Kaçakçılık Önleme** | **UNESCO 1970 Sözleşmesi / ICOM / ASOR** | UNESCO / ICOM / ASOR | 1970 sonrası yasadışı yollarla çıkarılmış, kökeni belirsiz tabletlerin yayın ve alım yasağı. |
| **Akademik Atıf & Dil** | **Chicago 17 / SBL Handbook + Akadca/Modern Dil** | UCP / SBL | Çivi yazılı alıntı biçimleri, *determinatif* üst simgeleri (`ᵈ`, `ᵏⁱ`) ve akademik İngilizce/Almanca/Fransızca yeterlilik. |

**Yaşayan Dillerle Karşılaştırma Notu:** Sümeroloji mezunları için **CEFR** ölçütü Sümercede değil; alanın uluslararası birincil yayın dilleri olan **İngilizce**, **Almanca** ve **Fransızca** (yanı sıra *Akadca* ve *Hititçe* karşılaştırmalı filoloji bilgisi) ile **ISO 17100** uyumlu bilimsel/kültürel çeviri projelerinde devreye girer.

---

## 3. Uçtan Uca Epigrafik Belgeleme ve Dijital Yayın Akışı

```mermaid
flowchart LR
    A["Köken & Etik Kontrol\n(UNESCO 1970 / Müze Envanteri)"] --> B["Yüksek Çözünürlüklü Belgeleme\n(RTI / 3B Tarama / El Kopyası)"]
    B --> C["Transliterasyon (ATF)\n(İşaret-bazlı · Leiden Parantezleri)"]
    C --> D["Normalizasyon & Morfoloji\n(Ergatif/Absolütif · ePSD2 Lemmatizasyon)"]
    D --> E["Çeviri & Filolojik Notlar\n(Bağlam, Paralel Tabletler, Chicago/SBL)"]
    E --> F["Açık Erişim Yayın\n(CDLI P-no / ORACC / Müze Kataloğu)"]
```

---

## 4. Örnek Uzmanlık ve Yeterlilik Hazırlık Planı

1. **Çivi Yazısı Paleografisi ve Dilbilgisi (%25):** Ur III, Eski Babil (*Old Babylonian*) ve Neo-Sümer dönemlerinin işaret biçim evrimi; Sümercenin **ergatif–absolütif** (*-e* / *-∅*) hâl sistemi, fiil öneki zinciri (*modal/ventif/boyut önekleri*) ve *logogram–fonetik tamamlayıcı–determinatif* ayrımı.
2. **Epigrafik Okuma ve Transliterasyon (%25):** Kırık tablet yüzeyinden **Borger/Labat** dizinleriyle işaret tanıma, belirsiz okumaları üslup ve büyük/küçük harf koduyla (Sümerce küçük, Akadca italik, *logogram* BÜYÜK) ayırt etme.
3. **Çeviri, Eşdeğerlik ve Terminoloji (%25):** İdari/ekonomik tabletlerde ölçü-ağırlık birimleri (`gur, ban₂, sila₃, gin₂`), takvim adları ve edebi metinlerde şiirsel paralelizmi modern Türkçeye akademik doğrulukla aktarma.
4. **Kültürel Miras Etiği, Köken Araştırması ve Yazım (%25):** **2863 S.K.**, **UNESCO 1970** çerçevesi, müze kataloglama (**CIDOC-CRM / Dublin Core**) ve **SBL/Chicago 17** atıf düzeni.

---

## 5. Çözümlü Uygulama Atölyesi: Ur III İdari Tabletinin CDLI-ATF Transliterasyonu ve Leiden Analizi

**Senaryo:** Bir müze koleksiyonunda korunan, envanter kaydı doğrulanmış Ur III dönemine (y. MÖ 2050) ait kısa bir arpa teslimatı tabletinin ilk iki satırı dijital derleme hazırlanmaktadır.

**Adım 1 — İşaret Okuma ve CDLI-ATF Çıktısı (Ham Katman):**
```text
&P000000 = Örnek Ur III Tableti
#atf: lang sux
@tablet
@obverse
1. 2(disz) gur sze lugal
2. ki ur-{d}namma-ta
```
*(Not: `sux` Sümercenin ISO 639-3 dil kodudur; `{d}` tanrı determinatifini (`dingir`), `-ta` ayrılma hâli ekini belirtir.)*

**Adım 2 — Üç Katmanlı Filolojik Sunum:**

| Katman | Gösterim | Açıklama ve Standart Kuralı |
| :--- | :--- | :--- |
| **1. Transliterasyon** | `2(diš) gur še lugal / ki ur-ᵈnamma-ta` | Her çivi işareti tek tek, sayısal işaretler ve üst simge determinatifle (`ᵈ`) yazılır. |
| **2. Normalizasyon / Çözümleme** | `min gur še lugal / ki Urnamma-k-ta` | Ölü dilde rekonstrüktif okunuş ve iyelik + ablatif morfemi ayrıştırması (*-ak-ta*). |
| **3. Bilimsel Çeviri** | *“Kral (ölçeğiyle) 2 gur arpa; Ur-Namma'dan (alındı).”* | Metinde olmayan fakat bağlamdan tamamlanan sözcükler **normal parantez** `( )` içinde gösterilir. |

**Adım 3 — Epigrafik İşaret Kılavuzu (Leiden / CDLI Kuralları):**
- `[še]` → Kırık nedeniyle **tamamen kayıp**, bağlamdan tamamlanan işaret.
- `⌈še⌉` → Kısmen hasarlı, izlerden okunabilen işaret (*half-brackets*).
- `[x]` → Sayısı bilinen ama okunamayan kayıp işaret; `[...]` → uzunluğu belirsiz kırık.
- `še!` → Antik kâtibin hatalı yazdığı, modern filolog tarafından düzeltilmiş işaret (dipnot zorunlu).

**Adım 4 — Ölçü Doğrulaması:** Ur III standart kral ölçeğinde `1 gur = 300 sila₃` (~300 litre hacim) kabul edilir; dolayısıyla `2 gur` ≈ **600 litre arpa** karşılığında ekonomik kayıt olarak müze veri tabanına ve **ePSD2** bağlantısına işlenir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Sümercedeki her çivi işareti yalnızca tek bir kelimeye veya sese karşılık gelir.”** — *Eleştiri:* Çivi yazısı **çok sesli (*polyvalent*)** ve **çok anlamlı (*logografik + hecesel*)** bir sistemdir. Örneğin tek bir işaret bağlama göre hem `dingir` (tanrı), hem `an` (gök), hem de özel ad önünde okunmayan bir *determinatif* (`ᵈ`) işlevi görür.
2. **“Modern çeviride kırık kısımları parantezsiz tamamlamak okunabilirliği artırır ve sakıncasızdır.”** — *Eleştiri:* Epigrafide antik kâtibin yazdığı ile modern uzmanın tahmini arasındaki sınırın silinmesi **bilimsel sahtecilik riski** yaratır. Köşeli/normal parantez disiplini zorunludur.
3. **“Sümerologlar yalnızca eski müzelerde çalışır; dijital standartlara ihtiyaçları yoktur.”** — *Eleştiri:* Günümüzde büyük kazı ve koleksiyon projeleri (CDLI, ORACC, OCHRE), **XML/TEI**, **Unicode**, **Python ile metin madenciliği** ve **RTI/fotogrametri** bilen uzmanları tercih etmektedir.
4. **“Özel koleksiyonda bulunan kökeni belirsiz bir kil tableti çevirip yayımlamak bilime hizmettir.”** — *Eleştiri:* **UNESCO 1970** ve **ASOR/ICA** etik ilkeleri uyarınca kökeni belgelenmemiş eserlerin akademik yayını yasadışı piyasaya değer/meşruiyet kazandırır ve yağmalanmış sit alanlarının bağlamını yok eder.

---

## 7. Kariyer Merdiveni ve Profesyonel Portfolyo Kontrol Listesi

| Seviye | Unvan Örnekleri | Beklenen Yetkinlik / Belge | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- | :--- |
| **Giriş (L3–L4)** | Müze Uzman Yrd. / Dijital Arşiv Asistanı | Lisans + CDLI-ATF / Yabancı Dil (B2+) | Tablet envanter kaydı, RTI çekim desteği, veri temizleme ve çeviri. |
| **Kıdemli (L5)** | Epigraf / Müze Küratörü / Dijital Beşerî Bilimler Uzmanı | Yüksek Lisans + Akadca / ORACC / QGIS | Kazı tablet neşri, müze sergisi kürasyonu ve terminoloji/ontoloji tasarımı. |
| **Lider (L6)** | Kazı Epigrafi Koordinatörü / Arşiv Müdürü | Çok Yıllı Saha + UNESCO/2863 Mevzuat | Uluslararası kazı ekipleri, hibe projeleri ve dijital derlem yönetimi. |
| **Akademik (L7+)** | Sümerolog / Asurolog / Öğretim Üyesi | Doktora + Uluslararası Monograf | Eleştirel edebi metin neşirleri, dilbilgisi ve sözlük çalışmaları. |

**Portfolyo Doğrulama Kontrol Listesi:**
- [ ] **Yakın Okuma / Epigrafi Makalesi:** En az bir tabletin fotoğraf, ATF transliterasyon, normalizasyon, çeviri ve yorum paketi.
- [ ] **Köken ve Etik Değerlendirme Notu:** İncelenen materyalin müze envanteri ve **UNESCO 1970** uyumluluk beyanı.
- [ ] **İki Dilli Terimce (Glossary):** En az 100 Sümerce kavramlık (işaret/transliterasyon + ePSD2 lemma + Türkçe karşılık) alan sözlüğü.
- [ ] **Derlem / Sıklık Analizi:** ORACC veya CDLI açık verisi üzerinden yapılmış kişi adı/ürün/zaman dağılım raporu.

---

## 8. Öz Değerlendirme Soruları

1. **Soru:** Sümeroloji metin neşrinde **transliterasyon**, **normalizasyon** ve **çeviri** katmanlarını birbirinden ayırmak neden zorunludur?
   *İpucu:* İşaretlerin çok sesliliği ile ölü dilde okunuş tahminlerinin bilimsel şeffaflığını açıklayın.
2. **Soru:** `CDLI-ATF` sözdiziminde `2(diš) gur še lugal` ve `ki ur-{d}namma-ta` satırlarındaki `{d}` ve `-ta` öğelerinin dilbilimsel işlevleri nelerdir?
   *İpucu:* Tanrı determinatifi (*dingir*) ve ayrılma (*ablatif*) hâli ekini tanımlayın.
3. **Soru:** Epigrafik metinde `[ ]`, `⌈ ⌉` ve `( )` işaretlerinin her biri hangi farklı durumu bildirir?
   *İpucu:* Tamamen kayıp/restore edilmiş, kısmen hasarlı okunabilir ve modern çeviriye eklenen açıklayıcı öğeleri ayırt edin.
4. **Soru:** Aşınmış bir kil tabletin okunmasında geleneksel sabit ışıklı fotoğraf yerine **RTI** (*Reflectance Transformation Imaging*) neden tercih edilir?
   *İpucu:* Çok açılı aydınlatma ve sanal yüzey normal haritasının sığ çivi izlerindeki kontrastı artırma etkisini anlatın.
5. **Soru:** Bir Sümerolog neden kökeni belgelenmemiş, 1970 sonrası piyasaya çıkmış bir tableti inceleyip yayımlamayı reddetmelidir?
   *İpucu:* **UNESCO 1970 Sözleşmesi**, arkeolojik bağlam kaybı ve yasadışı ticarete dolaylı meşruiyet üretme riskini açıklayın.

---

## Kaynakça

- **CDLI (Cuneiform Digital Library Initiative).** *ATF (ASCII Transliteration Format) Specification & Documentation.* UCLA / Max Planck Institute.
- **ORACC (Open Richly Annotated Cuneiform Corpus).** *Lemmatization & Encoding Guidelines.*
- **ePSD2 & ETCSL.** *The Electronic Pennsylvania Sumerian Dictionary* (UPenn) & *Electronic Text Corpus of Sumerian Literature* (Oxford).
- **Borger, R.** *Mesopotamisches Zeichenlexikon (MZL).* Ugarit-Verlag, 2004.
- **Jagersma, B.** *A Descriptive Grammar of Sumerian.* Leiden University, 2010.
- **UNESCO.** *Convention on the Means of Prohibiting and Preventing the Illicit Import, Export and Transfer of Ownership of Cultural Property.* 1970.
- **Society of Biblical Literature (SBL).** *The SBL Handbook of Style* (2nd ed.) & **Chicago Manual of Style** (17th ed.).
