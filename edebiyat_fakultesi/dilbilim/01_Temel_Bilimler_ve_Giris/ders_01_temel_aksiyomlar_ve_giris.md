[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Dilbilim: Temel Aksiyomlar ve Kuramsal Giriş
### *Dilbilim · Kademe 01 Ders ve Uygulama Modülü*

> *“Bir dil öğrenmek, dünyayı görmek için yeni bir pencere açmaktır.” — **Johann Wolfgang von Goethe***

Dilbilim (*Linguistics*), tek tek dilleri öğretmekten ya da "doğru/yanlış" konuşma reçeteleri yazmaktan farklı olarak, **insan dilinin evrensel yapısını, zihinsel temsilini, toplumsal işleyişini ve tarihsel evrimini** bilimsel yöntemle inceleyen disiplindir. Kökleri MÖ 4. yüzyılda Sanskrit gramerini şaşırtıcı bir cebirsel kesinlikle betimleyen Pāṇini'ye, Abbâsî döneminde Sîbeveyhi ve İbn Cinnî'ye, 11. yüzyılda Kâşgarlı Mahmud'un *Dîvânu Lugâti't-Türk*'te Türk lehçelerini karşılaştırmalı betimlemesine kadar uzanan dil incelemeleri; 20. yüzyıl başında Ferdinand de Saussure'ün *Genel Dilbilim Dersleri* ile yapısalcı modern bilime dönüşmüş, yüzyılın ortasında ise Noam Chomsky'nin üretici dilbilgisi, William Labov'un toplumdilbilim ve modern derlem/hesaplamalı dilbilim çalışmalarıyla bilişsel ve istatistiksel boyutlar kazanmıştır.

Bu modül, **Dilbilim** disiplinini ayakta tutan temel aksiyomları, kavramsal yasaları ve biçimsel ilkeleri tanıtır. Kademe 02–04 arasındaki sesbilgisi/sesbilim, biçimbilim, sözdizim, anlambilim, edimbilim ve hesaplamalı dilbilim dersleri bu aksiyomatik zemin üzerine inşa edilir.

---

## 1. Epistemik Çekirdek İlkeler

Modern dilbilimin ilk ve en önemli epistemik ayrımı **kuralcılık (*prescriptivism*) ile betimleyicilik (*descriptivism*)** arasındadır. Dilbilimci, konuşurlara "bu eki kullanmayın" diyen bir yargıç değil; bir dil topluluğunun gerçekten ürettiği ve anlamlı bulduğu yapıları gözlemleyen, veriye dayalı kurallar çıkaran bir bilim insanıdır. Bu yaklaşım üç çekirdek ilkeye dayanır.

Birincisi **metin ve söz merkezli filolojik titizlik**tir: dil öncelikle konuşulan canlı bir dizgedir (yazı onun ikincil temsilidir); dolayısıyla çözümlemeler hem yazılı metinlerin hem de doğal konuşma kayıtlarının **Uluslararası Fonetik Alfabe (IPA)** gibi standart araçlarla ses, biçim, sözdizim ve anlam katmanlarına ayrılmasını gerektirir. İkincisi **eşzamanlı (*senkronik*) ve artzamanlı (*diyakronik*) bakış**tır: Saussure'ün satranç tahtası metaforunda olduğu gibi, tahtadaki anlık durumun kuralları (eşzamanlı) ile o taşların oraya hangi hamlelerle geldiğinin tarihi (artzamanlı) birbirinden yöntem olarak ayrılır ancak birlikte okunduğunda tam açıklama sunar. Üçüncüsü **kültürel aktarım ve çeviri etiği**dir: dünya dillerinin hiçbiri "ilkel" veya "yetersiz" değildir; her dil kendi topluluğunun iletişim ihtiyaçlarını eksiksiz karşılar ve çeviri bu eşitlik temelinde pragmatik etkiyi koruma sorumluluğu taşır.

<!-- uaos:gorsel -->
![Uluslararası Fonetik Alfabe](../../../assets/lessons/international_phonetic_alphabet.webp)

> **🔎 Kavram Odağı · Uluslararası Fonetik Alfabe** — Uluslararası Fonetik Alfabe, seslerin kâğıt üzerinde gösterilebilmesi için oluşturulmuş standart alfabedir. Tüm dillerdeki konuşma seslerini bir örnek biçimde kodlayabilmek için oluşturulmuş işaretler ve simgeler sistemidir. Bu sistemden en çok dilbilimde ve sözlüklerin hazırlanmasında yararlanılır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Uluslararas%C4%B1_Fonetik_Alfabe)
>
> *Görsel: International Phonetic Association · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:IPA_Kiel_2019_full_tur_Turkish_T%C3%BCrk%C3%A7e.png)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

Dilbilim, beşeri bilimlerin yorum derinliği ile doğa/matematik bilimlerinin biçimsel modelleme gücünü birleştiren özgün aksiyomlar üzerine kuruludur.

### Saussure Gösterge İlkesi ve Çift Eklemlilik

Saussure'e göre dilsel gösterge, **gösteren** (ses imgesi) ile **gösterilen** (kavram) arasındaki nedensiz (*arbitrary*) ve uzlaşımsal bağdır. André Martinet'nin vurguladığı **çift eklemlilik (*double articulation*)** aksiyomu ise insan dilinin sınırsız üretkenliğini açıklar: sınırlı sayıda anlamsız ses biriminden (*fonem*, örn. /k/, /a/, /s/) binlerce anlamlı biçimbirim (*morfem*), bunlardan da sonsuz sayıda tümce kurulabilir.

### Zipf Yasası (Dil Derleminde Frekans Dağılımı)

George Kingsley Zipf'in keşfettiği ampirik yasaya göre hemen her insan dilinde bir sözcüğün derlemdeki geçiş sıklığı, sıklık sıralamasının ($r$) tersiyle orantılıdır:

$$f(r) \propto \frac{1}{r^s} \quad (s \approx 1)$$

Bu yasa, iletişimdeki **en az çaba ilkesi** (konuşurun kısa ve sık sözcükleri tercih etmesi ile dinleyicinin netlik ihtiyacı arasındaki denge) ile açıklanır ve modern doğal dil işleme (NLP) sistemlerinin temel istatistiksel başlangıç noktasıdır.

### Çeviri Skopos İlkesi

Dilbilimsel eşdeğerlik hiçbir zaman yalnızca kelime düzeyinde kurulmaz; çeviri stratejisini erek metnin iletişim amacı (*skopos*) belirler.

### Dilbilimin Temel Çözümleme Katmanları

| Katman | Türkçe Adı | Temel Birim | İncelenen Örnek Soru |
| :--- | :--- | :--- | :--- |
| **Phonetics / Phonology** | Sesbilgisi / Sesbilim | Fon / Fonem (`/b/`, `[p]`) | Türkçede *bal* vs. *pal* neden farklı anlam üretir? |
| **Morphology** | Biçimbilim | Morfem (*göz-lük-çü*) | Kök ve ekler hangi sırayla ve uyumla birleşir? |
| **Syntax** | Sözdizim | Öbek / Tümce (`SVO`, `SOV`) | Sözcükler hiyerarşik ağaç yapısında nasıl gruplanır? |
| **Semantics** | Anlambilim | Sözcüksel ve önermesel anlam | Eşdizim, çok anlamlılık ve doğruluk koşulları nelerdir? |
| **Pragmatics** | Edimbilim | Söz eylemi / Sezdirim | *"Hava soğuk değil mi?"* nasıl "pencereyi kapat" demek olur? |

### Kavramsal Dilbilimsel Çözümleme Akışı

```mermaid
flowchart LR
    A["Doğal Konuşma veya Yazılı Derlem"] --> B["IPA Çevriyazı ve Sesbilimsel Analiz"]
    B --> C["Biçimbilim ve Sözdizim Ağacı"]
    C --> D["Anlambilim, Edimbilim ve Bağlam"]
    D --> E["Eşzamanlı / Artzamanlı Sentez ve Zipf Testi"]
    E -->|"Kuramsal Model / Çeviri Stratejisi"| A
```

---

## 3. Adım Adım Çözümlü Uygulama: Minimal Çift, Morfem Ayrımı ve Derlem Frekansı

Aşağıdaki Türkçe veri setini sesbilim, biçimbilim ve nicel dilbilim (Zipf) düzeylerinde adım adım çözümleyelim:
- Çift: *kasa* /kasa/ — *kaza* /kaza/
- Sözcük: ***ev-ler-imiz-de-ki-ler***
- Derlem: Toplam $N = 100\,000$ sözcüklük bir derlemde en sık sözcük (`ve`) $f(1) = 4\,500$ kez geçiyor ($s = 1$ varsayılsın).

**Adım 1 — Sesbilimsel (Fonemik) minimal çift testi.**
*kasa* ve *kaza* yalnızca üçüncü ses konumunda **/s/** (ötümsüz dişyuvasıl sürtünmeli) ile **/z/** (ötümlü dişyuvasıl sürtünmeli) bakımından ayrılır ve bu tek ses farkı anlamı değiştirir. Dolayısıyla Türkçede **/s/** ve **/z/** iki ayrı **fonem**dir. Buna karşılık aynı sesin farklı ortamlardaki ince söyleyiş farkları (örneğin İngilizcede *pin* `[pʰɪn]` soluklu `[pʰ]` ile *spin* `[spɪn]` soluksuz `[p]`) anlam değiştirmiyorsa bunlar aynı fonemin **alt sesleridir (*allophones*)**.

**Adım 2 — Biçimbilimsel (Morfemik) çözümleme.**
*ev-ler-imiz-de-ki-ler* sözcüğü tam **6 morfemden** oluşur:
1. `ev` — serbest kök (ad).
2. `-ler` — çoğul eki (büyük ünlü uyumuna uyar).
3. `-imiz` — 1. çoğul kişi iyelik eki.
4. `-de` — bulunma durumu eki.
5. `-ki` — ilgi/sıfatlaştırma eki (*de-ki* birleşik yapısı yeri niteleyen yeni bir ad/sıfat gövdesi kurar).
6. `-ler` — ikinci çoğul eki. (Türkçenin sondan eklemeli yapısı sayesinde aynı sözcükte birden fazla çoğul eki farklı hiyerarşik katmanlarda görev yapabilir!)

**Adım 3 — Zipf Yasası tahmini.**
$f(r) = f(1) / r^1$ bağıntısıyla:
- 10. sıradaki sözcüğün beklenen frekansı: $f(10) = 4\,500 / 10 = \mathbf{450}$ kez.
- 100. sıradaki sözcüğün beklenen frekansı: $f(100) = 4\,500 / 100 = \mathbf{45}$ kez.
Bu çarpıcı düşüş, neden küçük bir işlev sözcükleri listesinin metinlerin önemli kısmını kaplarken anlamı taşıyan binlerce içerik sözcüğünün seyrek göründüğünü nicel olarak gösterir.

---

## 4. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

Dilbilime dair en yaygın yanılgı, **"yazı dilinin konuşma dilinden daha 'saf' veya 'asıl' dil olduğu"** düşüncesidir. İnsanlık on binlerce yıldır konuşur; yazı ise yalnızca son beş bin yılda ortaya çıkmıştır ve tüm dillerin yarısından çoğu hâlen geleneksel yazı sistemine sahip değildir. Yazım kuralları bir uzlaşımdır, ancak sesbilimsel ve sözdizimsel kurallar çocukların doğal olarak edindiği canlı zihinsel sistemlerdir.

İkinci yaygın yanılgı, **"bazı dillerin 'daha kolay', 'daha zengin' veya 'daha mantıklı' olduğu"** yargısıdır. Bir dil biçimbilim açısından sade görünüyorsa (örneğin Çince), karmaşıklığını tonlamaya, sözdizime veya edimbilime taşır; karmaşıklık farklı katmanlar arasında dengelenir. Üçüncü kritik hata ise **bir dildeki ağızları veya sokak konuşmasını "bozulmuş gramer" sanmaktır**; toplumdilbilim, her ağız ve değişkenin kendi iç tutarlılığına sahip kurallı bir sistem olduğunu defalarca kanıtlamıştır.

---

## 5. Öz Değerlendirme Soruları

1. Bir dilbilimcinin "kuralcı" değil "betimleyici" yaklaşım benimsemesi ne demektir; gündelik konuşmadaki *"geliyom"* biçimini bu iki bakış açısı nasıl değerlendirir? (*İpucu: Ses düşmesi ve toplumsal bağlam kavramlarını kullanın.*)
2. *fonem* ile *alt ses (allophone)* arasındaki farkı **minimal çift** testi üzerinden açıklayın. (*İpucu: Anlam ayrımı yaratıp yaratmadığına bakın.*)
3. Çift eklemlilik (*double articulation*) ilkesi, insan dilinin sınırlı sayıda sesle nasıl sonsuz sayıda yeni cümle üretebildiğini nasıl açıklar? (*İpucu: Anlamsız ses birimleri ve anlamlı biçimbirim katmanlarını ayırın.*)
4. Türkçede *gel-ecek-miş-sin* sözcüğünü morfemlerine ayırıp her bir ekin işlevini (zaman/kip/görünüş/kişi) sıralayın. (*İpucu: Kök + gelecek zaman + duyulan geçmiş/kanıt + 2. tekil kişi.*)
5. Bir edimbilimsel söz eylemi (*speech act*) örneği olarak *"Burası biraz karanlık olmuş"* tümcesinin düz anlamı (anlambilim) ile bağlamsal kastı (edimbilim) nasıl farklılaşır? (*İpucu: Sezdirim ve dolaylı rica işlevini belirtin.*)

---

## Kaynakça

- **Saussure, F. de** (1916/2011). *Course in General Linguistics* (Çev. W. Baskin). Columbia University Press. (Modern dilbilimin kurucu eseri.)
- **Fromkin, V., Rodman, R., & Hyams, N.** (2018). *An Introduction to Language* (11th ed.). Cengage Learning. (Kapsamlı genel dilbilim ders kitabı.)
- **Yule, G.** (2020). *The Study of Language* (7th ed.). Cambridge University Press. (Sesbilimden edimbilime berrak giriş.)
- **Göksel, A., & Kerslake, C.** (2005). *Turkish: A Comprehensive Grammar*. Routledge. (Türkçenin modern dilbilimsel başvuru grameri.)
- **Eagleton, T.** (2008). *Literary Theory: An Introduction*. University of Minnesota Press. (Yapısalcılık ve göstergebilimin edebiyattaki yansımaları.)
- **Baker, M.** (2018). *In Other Words* (3rd ed.). Routledge. (Uygulamalı çeviribilim ve eşdeğerlik.)
- **Venuti, L.** (2008). *The Translator's Invisibility* (2nd ed.). Routledge. (Çeviri etiği ve kültürel aktarım.)
