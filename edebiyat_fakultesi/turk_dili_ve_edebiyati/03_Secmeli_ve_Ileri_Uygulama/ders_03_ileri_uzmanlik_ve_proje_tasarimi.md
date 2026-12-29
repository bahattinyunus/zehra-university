[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔍 Metin Tenkidi, Dijital Beşeri Bilimler ve Edim-Bilim Projeleri

### *Türk Dili ve Edebiyatı · Kademe 03 Ders ve Uygulama Modülü*

> *“Geçmişin yazma mirasını dijital çağın hesaplamalı araçlarıyla buluşturmak, yalnızca arşivlemek değil; o metinleri yeniden konuşturmaktır.”* — **Dijital Beşeri Bilimler İlkesi**

---

Bu modül, **Türk Dili ve Edebiyatı** disiplininde geleneksel metin tenkidi (*edisyon kritik*) ile çağdaş dijital beşeri bilimler (*Digital Humanities*), hesaplamalı Türkoloji ve ileri söylem/edim-bilim projelerini tek bir uygulamalı araştırma mimarisinde buluşturur. Kademe 01–02’de edinilen Osmanlı Türkçesi, klasik/modern edebiyat tarihi ve dilbilgisi birikimi; burada **TEI-XML** kodlama, el yazması soy ağacı (*stemma codicum*) kurma, doğal dil işleme (NLP) tabanlı derlem analizi ve bilimsel proje tasarımı becerilerine dönüştürülür.

---

## 1. Epistemolojik Çerçeve: Geleneksel Filoloji ile Hesaplamalı Araçların Buluşması

Metin tenkidi, 19. yüzyılda Karl Lachmann’ın klasik filolojide sistemleştirdiği soy kütüğü yönteminden (*recensio, examinatio, emendatio*) itibaren tekil ve hataya açık nüshaların ötesine geçerek bir eserin en güvenilir tarihsel biçimini kurmayı hedeflemiştir. Türkoloji geleneğinde de Türkiye Yazma Eserler Kurumu Başkanlığı (YEK), üniversite edebiyat fakülteleri ve araştırmacılar binlerce divan, mesnevi, tezkire ve tarih yazmasını tenkitli neşir ilkeleriyle yayımlamıştır. Ancak dijital çağda basılı aparat sayfaları tek başına yeterli olmaktan çıkmıştır: Araştırmacılar artık onlarca nüshayı aynı anda karşılaştırabilen, sözcük sıklığı ve aruz kalıplarını otomatik sorgulayabilen, XML şemalarıyla **makine tarafından okunabilir ve birlikte çalışabilir** (*FAIR: Findable, Accessible, Interoperable, Reusable*) bilimsel neşirler üretmek durumundadır.

Buradaki temel ilke şudur: Hesaplamalı araçlar filoloğun yerini almaz, filoloğun gözünü ve belleğini büyütür. Örneğin `BERTurk` veya `Zemberek` ile tarihî bir derlemde binlerce beyit üzerinde sözcük dağılımı çıkarılabilir; fakat bir beyitteki *tevriye* sanatını, nüsha farkının müstensih (*kopyacı*) dalgınlığından mı yoksa şairin bilinçli ikinci düzeltisinden mi kaynaklandığını yorumlamak hâlâ derin filolojik sezgi ve tarihsel bağlam bilgisi gerektirir.

<!-- uaos:gorsel -->
![Dede Korkut Kitabı](../../../assets/lessons/book_of_dede_korkut.webp)

> **🔎 Kavram Odağı · Dede Korkut Kitabı** — Dede Korkut Kitabı (Dresden yazmasının adıyla: Kitāb-ı Dedem Ḳorḳud Alā Lisān-ı Tāife-i Oġuzân; Vatikan yazmasının adıyla: Hikâyet-i Oğuznâme, Kazan Beğ ve Gayrı), Oğuz Türklerinin bilinen en eski epik destansı hikâyeleridir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Dede_Korkut_Kitab%C4%B1)
>
> *Görsel: Unknown authorUnknown author · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Kitab-%C4%B1_Dede_Korkut_ala-lisan-i_Ta%27ife-i_O%C4%9Fuzhan,_Dresden.jpg)*
<!-- /uaos:gorsel -->

---

## 2. İleri Uzmanlaşma Odakları

| Odak Alanı | Problem Uzayı | Araç Seti | Beklenen Bilimsel Çıktı |
| :--- | :--- | :--- | :--- |
| **Tenkitli Metin Neşri** | Çoklu el yazması nüshalarından şecere (*stemma*) kurma ve kritik aparat hazırlama | `LaTeX (reledmac / ekdosis)`, `TEI-XML`, `CollateX` | Doğrulanmış eleştirel edisyon dosyası |
| **Hesaplamalı Türkoloji (NLP)** | Türkçe morfolojik belirsizlik giderme, özel ad tanıma (NER) ve tarihî metin etiketleme | `spaCy`, `Zemberek`, `BERTurk`, `UD-Turkish` | Açık kaynak etiketli tarihî derlem |
| **Karşılaştırmalı Mitoloji & Halkbilimi** | Aarne-Thompson-Uther masal tipleri ve Dede Korkut motif indeksleme | `Thompson Motif Index`, `QGIS`, `Python` | Motif haritası ve yapısal ağ incelemesi |
| **Modern Roman & Söylem Analizi** | Bakhtin çoksesliliği, bilinç akışı, anlatı ağı ve ideolojik söylem çözümlemesi | `Voyant Tools`, `NVivo` / `Python` | Karakter ağı ve söylem analizi raporu |

---

## 3. Açık Kaynak Araç Yığını ve Şema Standartları

Modern bir dijital filoloji projesi kapalı ve özel dosya biçimlerine hapsedilmemelidir. Metin kodlama ve eleştirel neşir katmanında **TEI-XML (P5)** uluslararası altın standarttır; `Oxygen XML` veya `VS Code XML` eklentileri şema doğrulamasını otomatik yapar. Dizgi ve basılı/PDF çıktı için `LaTeX (ekdosis / reledmac)` paketleri TEI kaynak dosyasından doğrudan çok sütunlu eleştirel aparat üretebilir.

Türkçe doğal dil işleme ve derlem katmanında `Zemberek-NLP`, `BERTurk` (HuggingFace ekosistemi), `AntConc` ve `Voyant Tools` eşdizimlilik (*collocation*), anahtarlık (*keyness*) ve stilometri işlemlerini hızlandırır. Görüntü ve paleografya katmanında ise **IIIF** (*International Image Interoperability Framework*) yazma kütüphanelerinin yüksek çözünürlüklü varak görüntülerini doğrudan karşılaştırma imkânı verirken, **Transkribus** el yazması tanıma (**HTR**) modelleri büyük arşivlerin ön-transkripsiyonunu ciddi ölçüde hızlandırır.

---

## 4. Bitirme Projesi: TEI-XML Tabanlı Dijital Divan/Yazma Edisyonu ve Stilometri Panosu

Öğrenci; en az 3 farklı yazma nüshası bulunan bir klasik veya geç dönem metninin (ör. 100 beyitlik bir mesnevi bölümü, gazel seçkisi veya bir *Dede Korkut* boyunun karşılaştırmalı bölümü) dijital tenkitli neşrini ve istatistiksel incelemesini üretir:

```mermaid
flowchart LR
    MSS["Yazma Nüshalar\n(A, B, C Kütüphane Kopyaları)"] --> TRANS["Transkripsiyon &\nNüsha Karşılaştırma"]
    TRANS --> TEI["TEI-XML Kritik Aparat\n(&lt;app&gt;, &lt;lem&gt;, &lt;rdg&gt;)"]
    TEI --> PDF["Bilimsel Neşir\n(HTML + PDF/LaTeX)"]
    TEI --> NLP["Derlem Analizi\n(Sözcük/Kafiye/Stilometri)"]
```

---

## 5. Adım Adım Çözümlü Uygulama Örneği: TEI-XML Kritik Aparat Kodlaması

Farz edelim bir klasik mesnevinin 14. beytindeki bir dizede üç yazma nüsha (`#A`, `#B`, `#C`) arasında sözcük farkı saptandı: En eski ve güvenilir olan `#A` ve `#B` nüshalarında *“gönül”*, daha geç istinsah edilen `#C` nüshasında ise müstensih kaymasıyla *“ömrün”* okunuşu yer alıyor.

**Adım 1 — Metin Tanığı Kimlikleri:** TEI `<teiHeader>` içindeki `<listWit>` bloğunda her yazma nüsha için kütüphane, demirbaş numarası, varak aralığı ve istinsah tarihi benzersiz bir `xml:id` ile (`A`, `B`, `C`) tanımlanır.

**Adım 2 — `<app>`, `<lem>` ve `<rdg>` Etiketlemesi:** Tercih edilen ana okuma (`<lem>` = *lemma*) ve diğer nüsha farkları (`<rdg>` = *reading*) tek bir kritik aparat düğümünde birleştirilir:

```xml
<l n="14">
  <app>
    <lem wit="#A #B">gönül</lem>
    <rdg wit="#C" cause="scribal-error">ömrün</rdg>
  </app>
  bağında açıldı hezâr gül
</l>
```

**Adım 3 — Vezin ve Anlam Kontrolü:** Aruz kalıbı ve kafiye zinciri (`hece ağırlığı` ve *teşbih* tutarlılığı) kontrol edilerek neden `#A` ve `#B` nüshalarının tercih edildiği aparat notuna işlenir. Aynı XML dosyası hem okuyucuya temiz metin (yalnızca `<lem>`) hem de uzmana karşılaştırmalı aparat (tüm `<rdg>` kayıtları) olarak farklı arayüzlerden sunulabilir.

### Değerlendirme Rubriği

1. **Filolojik Doğruluk:** Transkripsiyon işaretleri (uzun ünlüler, `ḥ/ḫ/ẓ/ʿ` ayrımları) ve nüsha farkları (*variant readings*) bilimsel aparata eksiksiz ve kaynak varak numaralarıyla işlenmelidir.
2. **TEI-XML Geçerliliği:** Üretilen XML belgesi resmi TEI P5 şemasından sıfır doğrulama hatasıyla geçmelidir.
3. **Analitik Sentez:** Metnin aruz/vezin sapmaları, müstensih hata tipleri (*atlama/dittografi/yanlış okuma*) ve sözvarlığı istatistikleri tarihsel dönemle ilişkilendirilmelidir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

İlk yaygın yanılgı, **en eski tarihli yazma nüshayı otomatik olarak “en doğru nüsha” sanmaktır**. Filolojide geçerli olan *recentiores, non deteriores* (“daha yeni olanlar mutlaka daha kötü değildir”) ilkesine göre, geç tarihli bir kopya çok daha eski ve sağlam bir kayıp ana nüshadan doğrudan istinsah edilmiş olabilir. İkinci hata, **Transkribus veya OCR çıktısını denetimsiz biçimde “bilimsel transkripsiyon” diye yayımlamaktır**: Otomatik tanıma yalnızca hızlandırıcı taslaktır; harekesiz Osmanlıca/Arap harfli metinlerde her satır uzman gözüyle doğrulanmalıdır. Üçüncü hata ise **anlamlı stilometrik çıkarım için çok kısa metin kullanmaktır**: 200 kelimelik bir gazelden hesaplanan yazarlık atfı istatistiksel gürültüye yenilir; karşılaştırmalı stilometri daha geniş ve tür bakımından dengeli derlemler ister.

---

## 7. Öz Değerlendirme Soruları

1. **Soru:** TEI-XML’deki `<lem>` ve `<rdg>` etiketleri arasındaki işlevsel farkı açıklayın. *(İpucu: Ana tercih edilen okuma ile nüsha farklarını karşılaştırın.)*
2. **Soru:** “*Recentiores, non deteriores*” ilkesi, yazma şeceresi (*stemma codicum*) kurarken hangi yüzeysel hatayı önler? *(İpucu: Sadece istinsah tarihine bakarak nüsha kalitesine hükmetme riskini açıklayın.)*
3. **Soru:** Bir Osmanlıca gazel derleminde `Zemberek` veya `BERTurk` gibi modern Türkçe NLP araçlarını doğrudan çalıştırmak neden sorun yaratır? *(İpucu: Tarihî Arapça/Farsça sözvarlığı, ek değişimleri ve imla farklılıklarına değinin.)*
4. **Soru:** FAIR veri ilkeleri bir dijital edebiyat projesinin akademik etkisini nasıl artırır? *(İpucu: Açık erişim, standart üstveri ve tekrar kullanılabilirliği vurgulayın.)*
5. **Soru:** Dede Korkut boyları gibi sözlü gelenek kökenli bir metinde “tek bir özgün yazar nüshası” aramak neden sorunludur? *(İpucu: Sözlü yeniden yaratım ve çoklu varyant doğasını hatırlayın.)*

---

## Kaynakça

- **Burnard, L.** (2014). *What Is the Text Encoding Initiative?*. Marseille: OpenEdition Press.
- **Ergin, M.** (2016). *Dede Korkut Kitabı I (Giriş–Metin–Faksimile)*. Ankara: Türk Dil Kurumu.
- **Kırkkılıç, A., & Aktaş, H.** (2018). *Metin Şerhi ve Tenkitli Metin Neşri Yöntemleri*. İstanbul: Kesit Yayınları.
- **Maas, P.** (1958). *Textual Criticism*. Oxford: Clarendon Press.
- **Moretti, F.** (2013). *Distant Reading*. London: Verso.
- **TEI Consortium.** (2024). *TEI P5: Guidelines for Electronic Text Encoding and Interchange*. TEI.
