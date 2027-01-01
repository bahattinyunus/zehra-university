[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 İtalyan Dili ve Edebiyatı: İleri Uzmanlık ve Proje Tasarımı
### *İtalyan Dili ve Edebiyatı · Kademe 03 Ders ve Uygulama Modülü*

> *“Ruhun yükselmesi, hakikati ve güzelliği birlikte aramasıdır.” — **Dante Alighieri***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **İtalyan Dili ve Edebiyatı** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları altında uçtan uca proje tasarlamasını sağlar.

### Tarihsel ve Kavramsal Çerçeve

İtalyan Dili ve Edebiyatı, Dante Alighieri'nin *terza rima* kafiye örgüsü ve *endecasillabo* (11 hecelik) dize yapısından Petrarca ve Boccaccio'nun Rönesans kanonuna, oradan da modern anlatı tekniklerine uzanan derin bir filoloji geleneğine sahiptir. Günümüzde ileri uzmanlık araştırmaları, yakın okuma (close reading) yöntemini TEI/XML metin kodlama ve korpus dilbilimi araçlarıyla bütünleştirerek biçem özelliklerini nicel olarak doğrulamaktadır.

Kademe 03 ileri uzmanlık ve proje tasarımı, sözcük çeşitliliğini ölçen Tip-Birim Oranı (Type-Token Ratio — TTR) gibi dijital beşeri bilimler metriklerindeki metin uzunluğu yanlılığını kritik biçimde denetler. Farklı uzunluktaki bir Dante kantosu ile bir roman bölümü doğrudan ham TTR ile kıyaslandığında, edebî üsluptan bağımsız olarak kısa metin yapay biçimde daha "zengin" görünür.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Karşılaştırmalı Edebiyat & Eleştiri** | Tür, tema ve medeniyetler arası edebi etkileşimler | Karşılaştırmalı analiz makalesi |
| **Teorik & Uygulamalı Dilbilim** | Sözdizim, anlambilim, edinim ve derlem çalışmaları | Ampirik dilbilim raporu |
| **Çeviri, Redaksiyon & Yerelleştirme** | Edebi/teknik çeviri, yazılım yerelleştirme ve CAT araçları | Açıklamalı çeviri & terimce |
| **Dijital Filoloji & Metin Madenciliği** | El yazması sayısallaştırma, NLP ve üslup ölçümü | Derlem analiz defteri |

<!-- uaos:gorsel -->
![Petrarca](../../../assets/lessons/petrarch.webp)

> **🔎 Kavram Odağı · Petrarca** — Francesco Petrarca, İtalyan hümanist ve şair. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Petrarca)
>
> *Görsel: Altichiero · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Altichiero,_ritratto_di_Francesco_Petrarca.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **İtalyan Dili ve Edebiyatı** projelerinde tek boyutlu optimizasyon yerine aşağıdaki dört kısıt dengelenir:

| Boyut | Temel Soru | Doğrulama Yöntemi |
| :--- | :--- | :--- |
| **Performans / Etki** | Hedeflenen ölçüt ölçülebilir düzeyde karşılanıyor mu? | Kıyaslama, test verisi veya pilot uygulama |
| **Güvenilirlik / Risk** | Kenar durumlar ve olası arıza modları yönetiliyor mu? | Stres testi, FMEA veya duyarlılık analizi |
| **Maliyet / Kaynak** | Zaman, bütçe, enerji veya iş gücü sınırı korunuyor mu? | Bütçe/maliyet tablosu ve alternatif analizi |
| **Etik / Sürdürülebilirlik** | Yasal, çevresel ve toplumsal etki kabul edilebilir mi? | Mevzuat, gizlilik ve yaşam döngüsü kontrolü |

---

## 3. Uygulamalı Proje Geliştirme Aşamaları

1. **Kapsam ve Kısıt Belgesi (Hafta 1–2):** Problem tanımı, ölçülebilir başarı kriterleri ve kapsam dışı maddeler netleştirilir.
2. **Alternatif Tasarım İncelemesi (Hafta 3–5):** En az iki yaklaşım avantaj/dezavantaj matrisiyle karşılaştırılır ve gerekçeli seçim yapılır.
3. **Prototip ve Doğrulama (Hafta 6–11):** Çalışan model, analiz, vaka dosyası veya tasarım iterasyonlarla test edilerek revize edilir.
4. **Final Teslim ve Savunma (Hafta 12–14):** Rapor, yeniden üretilebilir dosyalar ve yönetici özeti akran/jüri değerlendirmesine sunulur.

---

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: İtalyan Şiir ve Nesir Metinlerinde TTR Sözcük Çeşitliliği ve Uzunluk Yanlılığı

Bir karşılaştırmalı biçem projesinde klasik İtalyan şiirinden $N_1 = 200$ sözcüklük bir pasajda (136 özgün sözcük türü / type) ve çağdaş bir İtalyan romanından $N_2 = 2{,}000$ sözcüklük bir bölümde (680 özgün sözcük türü) sözcük çeşitliliği ölçülmektedir.

1. **Ham Tip-Birim Oranı ($TTR = \frac{\text{Özgün Sözcük Sayısı}}{\text{Toplam Sözcük Sayısı}}$):**
$$TTR_1 = \frac{136}{200} = 0{,}680, \qquad TTR_2 = \frac{680}{2{,}000} = 0{,}340$$
Ham orana bakılırsa şiirin tam iki kat daha zengin olduğu sanılabilir; ancak uzun metinlerde işlevsel bağlaç ve edatların (*il, di, che, e*) tekrarı kaçınılmaz olarak paydayı büyütür.
2. **Eşit pencereli düzeltme (MATTR — 200 sözcüklük hareketli pencere):** Roman metni 200'er sözcüklük pencerelerde kaydırmalı olarak ölçüldüğünde ortalama $MATTR_2 = 0{,}560$ bulunmuştur.
3. **Filolojik yorum:** Gerçek sözcük çeşitliliği farkı $0{,}340$ puan değil $0{,}680 - 0{,}560 = 0{,}120$ puandır. İtalyan lirik geleneğindeki yoğun imgeli ekonomik dil bu farkı açıklamakla birlikte, lematizasyon (fiil/isim çekimlerini köke indirgeme) yapılmadan kesin yargıya varılmamalıdır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Ham TTR Farklı Uzunlukta İki Eseri Adil Kıyaslar:** Metin uzadıkça tekrarlanan işlevsel kelimeler artar ve TTR mekanik olarak düşer; MATTR veya MTLD gibi uzunluktan bağımsız ölçütler gereklidir.
2. **İtalyancada Çekimli Fiil Biçimlerini Ayrı Sözcük Saymak Zararsızdır:** Zengin fiil çekimi olan İtalyancada *andare, vado, andremo* biçimlerini lemaya indirgememek morfolojik çeşitliliği sözlük zenginliğiyle karıştırır.
3. **Sayısal Biçem Analizi Filolojik Yakın Okumanın Yerini Alır:** İstatistiksel örüntüler ironi, ses uyumu ve kültürel göndermeleri (metinlerarasılık) tek başına çözemez; yorum için yakın okuma şarttır.

---

## 6. Öz Değerlendirme Soruları

1. Dante'nin *endecasillabo* ölçüsüyle yazılmış 3 dizelik bir *terza rima* benti yaklaşık 33 heceden oluşur; bu sıkı biçim kısıtı şairin sözcük seçimini nasıl etkiler?
   *İpucu: Kafiye ve ritim zorunluluğunun eş anlamlı kullanımını ve sözcük çeşitliliğini nasıl şekillendirdiğini açıklayın.*
2. 2.000 sözcüklük nesir metninde özgün sözcük sayısı 680'den 800'e çıksaydı ham TTR kaç olurdu ve yine 200 sözcüklük şiirle kıyaslanabilir miydi?
   *İpucu: $800/2000 = 0{,}400$ değerini bularak eşit pencereleme olmadan kıyaslamanın neden geçersiz kaldığını gösterin.*
3. TEI/XML standardında bir elyazması metni işaretlerken yalnızca düz yazı çıktısı yerine varyant okumaları ve notları etiketlemek neden önemlidir?
   *İpucu: Dijital eleştirel basım (edizione critica) ile tekrarlanabilir filolojik araştırma arasındaki ilişkiyi değerlendirin.*

---

## 7. Önerilen İleri Araç Yığını

- **Çeviri & Terminoloji (CAT):** `OmegaT`, `Smartcat`, `TBX/TermBase`, `TMX`
- **Derlem & Dilbilim:** `AntConc`, `Sketch Engine`, `Python (NLTK/spaCy)`, `Praat`
- **Araştırma & Yazım:** `Zotero`, `Obsidian`, `Anki (aralıklı tekrar)`
