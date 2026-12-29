[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Dilbilim: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Dilbilim · Kademe 06 Ders ve Uygulama Modülü*

> *“Bir dil öğrenmek, dünyayı görmek için yeni bir pencere açmaktır.” — **Johann Wolfgang von Goethe***

Bu modül, **Dilbilim** akademik birikimini küresel ölçekte geçerli dil kodlama, sesbilimsel çevriyazı, derlem etiketleme ve yapay zekâ veri kalitesi standartlarına, mesleki sertifikasyonlara ve doğrulanabilir bir kariyer portfolyosuna dönüştürmek için hazırlanmıştır. Modern teknoloji ekosisteminde (doğal dil işleme / NLP, ses tanıma / ASR, konuşma sentezi / TTS, büyük dil modelleri / LLM ve tehlike altındaki dillerin belgelenmesi); kuramsal dilbilimciler artık yalnızca akademide değil, **açıklama şeması mimarı (*linguistic annotation architect*), hesaplamalı dilbilimci, konuşma verisi uzmanı ve MTPE/LLM değerlendiricisi** olarak kritik roller üstlenmektedir.

---

## 1. Tarihsel ve Kurumsal Çerçeve: Yapısal Dilbilimden Makine Okunabilir Dil Standartlarına

Ferdinand de Saussure'ün gösterge kuramı, Prag Okulu'nun sesbirim analizi ve Noam Chomsky'nin üretici sözdizimi ile biçimselleşen modern dilbilim; 1990'lardan itibaren **Penn Treebank**, **Brown Corpus** ve **British National Corpus** gibi dev dijital derlemlerin kurulmasıyla hesaplamalı standartlar çağına girmiştir. Bir dilin yalnızca insan tarafından anlaşılır betimlenmesi değil, farklı laboratuvarların ve yapay zekâ sistemlerinin aynı veri üzerinde birlikte çalışabilmesi için **ISO/TC 37**, **International Phonetic Association (IPA)** ve **Universal Dependencies (UD)** gibi küresel standart konsorsiyumları doğmuştur.

---

## 2. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Dil ve Alfabe Kodları** | **ISO 639-3 / ISO 15924 / BCP 47** | ISO / IETF | 7.000+ dünya dilinin, yazı sisteminin ve yerel varyantların benzersiz etiketlenmesi. |
| **Sesbilimsel Çevriyazı** | **IPA (*International Phonetic Alphabet*)** | Int. Phonetic Assoc. | Evrensel akustik-sesletim gösterimi; ASR/TTS telaffuz sözlüklerinin temeli. |
| **Biçim-Sözdizim Etiketleme** | **Universal Dependencies (UD) / Leipzig Glossing Rules** | UD Consortium / Max Planck | Diller arası tutarlı POS, biçimsel özellik ve bağımlılık ağacı kodlaması. |
| **Anlam ve Söylem Şeması** | **ISO 24617 (SemAF) / TEI-XML** | ISO / TEI | Diyalog edimleri, zaman ifadeleri, eşgönderim ve arşiv metin işaretleme. |
| **Dil Arşivleme & Veri** | **OLAC / CLARIN / FAIR** | OLAC / CLARIN | Tehlike altındaki dil kayıtlarının (`ELAN`, `Praat`) uzun süreli saklanması. |
| **Dil & Çeviri Kalitesi** | **CEFR / ISO 17100 / ISO 704 (TBX) / ISO 18587** | Avrupa Konseyi / ISO | Çok dilli yerelleştirme, terminoloji ve MTPE kalite standartları. |
| **Akademik Atıf** | **LSA Style / APA 7 / Chicago 17 / MLA 9** | LSA / APA / UCP | Dilbilim makaleleri, satırarası çözümleme (*glossing*) ve kaynakça düzeni. |

### Dilbilim ve Yapay Zekâ Endüstrisinde Öne Çıkan Veri Kalitesi Ölçütleri

| Ölçüt / Yöntem | Amaç | Hedeflenen Başarı Eşiği | Tipik Kullanım Alanı |
| :--- | :--- | :--- | :--- |
| **Cohen's $\kappa$ / Fleiss' $\kappa$** | Etiketleyiciler arası uyum (*IAA*) | Genellikle $\kappa \ge 0.75$–$0.80$ | Anlam, duygu, sözdizim ve LLM güvenlik etiketleme |
| **WER / CER (Kelime/Karakter Hata Oranı)** | ASR (konuşma tanıma) başarımı | Alan/dil zorluğuna göre %5 altı hedef | Sesli asistan ve deşifre sistemleri |
| **MQM (*Multidimensional Quality Metrics*)** | Çeviri/MTPE hata puanlaması | Kritik hata = 0 | ISO 18587 makine çevirisi ve yerelleştirme denetimi |
| **Biçimsel Tutarlılık / `CoNLL-U`** | UD bağımlılık ağacı doğruluğu | Otomatik `validate.py` sıfır hata | Hesaplamalı morfoloji ve ayrıştırıcı eğitimi |

---

## 3. Adım Adım Standart Uyum ve Portfolyo Yol Haritası (6–10 Ay)

Kuramsal dilbilim birikimini **hesaplamalı dilbilim, konuşma teknolojisi veya LLM değerlendirme uzmanlığına** dönüştürmek isteyen bir adayın 4 aşamalı yol haritası:

1. **Aşama 1 — Evrensel Dilbilimsel Araç Seti (Ay 1–2):** **IPA** klavyesi/Unicode kodlaması, **Leipzig Glossing Rules** ile satırarası çözümleme ve **BCP 47 / ISO 639-3** etiketleme disiplini belgelenir. Örneğin Türkçenin eklemeli (*agglutinative*) yapısı üzerine 10 karmaşık cümle eksiksiz biçim-sözlük (*gloss*) formatında çözülür.
2. **Aşama 2 — Ses ve Zaman Hizalı Veri Üretimi (Ay 3–5):** `Praat` üzerinde akustik analiz (*formant* $F_1/F_2$, VOT, perde/F0 ölçümü) veya `ELAN` üzerinde çok katmanlı konuşma/söylem deşifresi (`TextGrid`/`.eaf`) oluşturulur; **OLAC** uyumlu metaveri şemasıyla paketlenir.
3. **Aşama 3 — Universal Dependencies ve Etiketleme Kılavuzu (Ay 6–8):** 100 Türkçe (veya hedef dil) cümlesi **CoNLL-U** formatında `UD` kurallarına göre etiketlenir. Ayrıca küçük bir etiketleme görevi için *Etiketleme Kılavuzu* (*Annotation Guideline*) yazılıp iki farklı etiketleyici arasındaki **Cohen's $\kappa$** uyumu `Python` ile hesaplanır ve anlaşmazlık analizi (*adjudication*) raporlanır.
4. **Aşama 4 — NLP/LLM Değerlendirme Çıktısı (Ay 9–10):** `spaCy`, `Stanza` veya `Python` ile bir derlem sıklık/eşdizimlilik betiği hazırlanır; mevcut bir dil modelinin Türkçedeki ünlü uyumu, kip/görünüş (`-miş` kanıtsallık eki) veya deyim hatalarını ölçen küçük bir benchmark dosyası yayımlanır.

---

## 4. Örnek Sertifikasyon ve Sınav Hazırlık Planı

1. **Sesbilim, Biçimbilim ve Sözdizim (%25):** IPA, ünlü/ünsüz sistemleri, ek dizilimi, **Leipzig Glossing** ve bağımlılık/bileşen ağaçları.
2. **Anlambilim, Edimbilim ve Metin Çözümleme (%25):** Koşulluluk, sezdirim, söz edimleri, bilgi yapısı ve yakın okuma.
3. **Derlem, Etiketleme ve Eşdeğerlik (%25):** **UD / CoNLL-U**, IAA (**Cohen's $\kappa$**), ISO 17100/18587 çeviri ve MQM değerlendirme.
4. **Dil Tipolojisi, Tarihçe ve Akademik Yazım (%25):** Dil aileleri, dil ölümü/canlandırma etiği, ISO 639-3 ve LSA/APA atıf düzeni.

---

## 5. Profesyonel Portfolyo Kontrol Listesi

- [ ] **Yakın Okuma ve Dilbilimsel Çözümleme Makalesi:** Kanonik bir metin veya doğal konuşma verisi üzerine Leipzig Glossing ve IPA içeren analiz.
- [ ] **Açıklamalı Etiketleme Kılavuzu & IAA Raporu:** Sınır durum (*edge case*) örnekleri ve Cohen's $\kappa$ doğrulamasıyla birlikte.
- [ ] **İki Dilli Terimce (Glossary):** ISO 704 ilkeleriyle tanımlanmış en az 100 dilbilim/NLP kavramı.
- [ ] **Derlem / Sıklık veya UD (`CoNLL-U`) Raporu:** `Python`/`AntConc`/`Praat` ile hazırlanmış tekrarlanabilir kısa rapor.
- [ ] **LLM / MTPE Hata Analizi:** Türkçeye özgü biçim-sözdizim veya kanıtsallık hatalarını örnekleyen MQM dosyası.

---

## 6. Dilbilim Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Dil Verisi Uzmanı / Etiketleyici / Çevirmen / Editör | Derlem temizleme, IPA telaffuz sözlüğü, ses deşifresi ve kalite kontrol. |
| **Kıdemli (L5)** | Kıdemli Hesaplamalı Dilbilimci / Terminolog / AI Eval Uzmanı | Etiketleme şeması tasarımı, IAA yönetimi, NLG/ASR hata analizi ve yerelleştirme. |
| **Lider (L6)** | Dil Teknolojileri / Veri Kalite Koordinatörü | Çok dilli ekipler, ISO 17100/18587 süreçleri, benchmark stratejisi ve stil kılavuzu. |
| **Akademik (L7+)** | Dilbilimci / Tipolog / Profesör | Kuramsal dilbilim, gramer yazımı, tehlike altındaki dil arşivleri ve standart geliştirme. |

---

## 7. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **Yanılgı 1 — “Dilbilimci olmak çok sayıda yabancı dil bilmek (poliglotluk) demektir.”** Dilbilim, dilleri konuşmaktan çok **dillerin yapısal mekaniğini, edinimini, bilişsel temsilini ve değişimini** bilimsel yöntemlerle analiz etme disiplinidir.
- **Yanılgı 2 — “Büyük dil modelleri (LLM) artık biçimsel dilbilime olan ihtiyacı ortadan kaldırmıştır.”** Düşük kaynaklı diller, eklemeli biçimbilim, kanıtsallık ve sistematik kıyaslama (*benchmark*) tasarımı için dilbilimsel kuram ve titiz etiketleme mimarisi her zamankinden daha değerlidir.
- **Yanılgı 3 — “Yüzde 90 ham uyum (*percent agreement*) daima mükemmel veri kalitesi gösterir.”** Sınıflardan biri çok nadir olduğunda (ör. %95 negatif, %5 pozitif) rastgele tahmin bile %90 uyum verir; şans düzeltmeli **Cohen's $\kappa$** veya **Krippendorff's $\alpha$** hesaplamak zorunludur.
- **Yanılgı 4 — “Geniş ve dar sesbilimsel çevriyazı (*broad vs. narrow transcription*) birbirinin yerine kullanılabilir.”** Eğik çizgili (`/…/`) sesbirimsel gösterim ile köşeli parantezli (`[…]`) ayrıntılı sesletim gösterimini karıştırmak, ASR ve diyalektoloji verilerinde ciddi hata doğurur.

---

## 8. Öz Değerlendirme Soruları

1. **ISO 639-3 ve BCP 47:** Neden büyük bir çok dilli veri setinde yalnızca `"tr"` veya `"ku"` yazmak yerine gerektiğinde yazı sistemi ve bölge içeren **BCP 47** etiketleri (`az-Latn-AZ`, `zh-Hant-TW`) kullanılmalıdır? *(İpucu: Aynı dilin birden çok alfabe ve bölgesel değişkeye sahip olması durumunu değerlendirin.)*
2. **Cohen's $\kappa$ Yorumu:** Bir metin sınıflandırma görevinde iki uzmanın ham uyumu %88 iken **Cohen's $\kappa = 0.35$** çıkarsa bu neye işaret eder? *(İpucu: Dengesiz sınıf dağılımı ve şans eseri anlaşma etkisini açıklayın.)*
3. **Leipzig Glossing Rules:** Türkçedeki `evlerimizdeymiş` sözcüğünü biçimbirimlerine ayırıp standart **Leipzig** kısaltmalarıyla satırarası çözümleyiniz. *(İpucu: `PL`, `1PL.POSS`, `LOC`, `COP`, `EVID` etiketlerini doğru sırada kullanın.)*
4. **Universal Dependencies (UD):** Eklemeli dillerde sözcük sınırıyla sözdizimsel birim (*syntactic word*) her zaman örtüşmediğinde (ör. bileşik biçimler veya Arapça/İspanyolca bitişik edat/zamirler) UD nasıl çözüm üretir? *(İpucu: Çok sözcüklü belirteç / *multi-word token* bölünmesini hatırlayın.)*
5. **Veri Etiği ve Tehlike Altındaki Diller:** Küçük bir konuşucu topluluğunun sözlü kayıtlarını **CLARIN/OLAC** arşivine yüklerken hangi izin ve anonimleştirme adımları zorunludur? *(İpucu: Konuşucu onamı, topluluk erişim kısıtları ve telif/atıf hakkını ele alın.)*

---

## Kaynakça

- International Organization for Standardization (ISO). *ISO 639-3*; *ISO 15924*; *ISO 24617 (SemAF)*; *ISO 17100*; *ISO 18587*.
- Comrie, B., Haspelmath, M., & Bickel, B. (2015). *The Leipzig Glossing Rules*. Max Planck Institute for Evolutionary Anthropology.
- de Marneffe, M.-C. et al. (2021). Universal Dependencies. *Computational Linguistics*, 47(2), 255–308.
- International Phonetic Association (1999). *Handbook of the International Phonetic Association*. Cambridge University Press.
- Jurafsky, D., & Martin, J. H. (2024). *Speech and Language Processing* (3rd ed. draft).
- Artstein, R., & Poesio, M. (2008). Inter-coder agreement for computational linguistics. *Computational Linguistics*, 34(4), 555–596.
