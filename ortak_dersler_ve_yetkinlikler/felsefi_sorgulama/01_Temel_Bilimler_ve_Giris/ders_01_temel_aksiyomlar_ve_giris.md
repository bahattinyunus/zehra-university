[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Felsefi Sorgulama: Temel Aksiyomlar ve Kuramsal Giriş
### *Felsefi Sorgulama · Kademe 01 Ders ve Uygulama Modülü*

> *“Sorgulanmamış bir hayat yaşamaya değmez.” — **Sokrates (Platon, Sokrates'in Savunması)***

Felsefi sorgulama, gündelik hayatta, bilimde ve politikada çoğu kez sessizce kabul ettiğimiz varsayımları görünür kılma ve mantıksal sınamadan geçirme sanatıdır. Bilgi miktarının tarihsel olarak zirveye ulaştığı bir çağda asıl kıt kaynak veri değil; neyin sağlam bir gerekçe, neyin süslü bir safsata ve neyin çözülmemiş bir değer çatışması olduğunu ayırt edebilme yetisidir. Bu modül, bir mühendisin, doktorun, hukukçunun veya yöneticinin mesleki kararlarının altında yatan kavramsal ve etik temelleri inceleyebilmesi için Sokratik diyalog, argüman analizi, geçerlilik–sağlamlık ayrımı ve safsata tespitinin temel aksiyomlarını sunar.

---

## 1. Epistemik Çekirdek İlkeler

Disiplinli bir felsefi sorgulama üç temel ilkeye yaslanır. Birinci ilke **kavramsal açıklık ve tanım titizliğidir**. Tartışmaların şaşırtıcı bir bölümü gerçek bir fikir ayrılığından değil, aynı sözcüğe tarafların farklı anlamlar yüklemesinden doğar. “Adalet”, “özgürlük”, “yapay zekâ”, “verimlilik” veya “doğal” gibi yoğun kavramlar somut ölçütlerle tanımlanmadan kurulan hiçbir tartışma verimli bir sonuca ulaşamaz. Sokratik sorgulamanın ilk adımı olan “Tam olarak neyi kastediyorsun?” sorusu bu nedenle epistemik hijyenin başlangıcıdır.

İkinci ilke **cömertlik ilkesidir (*Principle of Charity*)**. Bir karşı görüşü eleştirmeden önce onu en zayıf, en karikatürize biçimiyle (*korkuluk safsatası*) değil, savunucusunun kurabileceği en güçlü ve en tutarlı biçimiyle (*çelik adam / steelman*) yeniden kurmak gerekir. Zayıf bir iddiayı çürütmek kolaydır ama entelektüel değer üretmez; gerçek ilerleme ancak en güçlü karşı argümanla yüzleşildiğinde kazanılır.

Üçüncü ilke **kanıt yükü ve yanlışlanabilirlik bilincidir**. Bir önermenin kabul edilebilirliği onu savunan kişinin özgüvenine ya da tarihsel otoritesine değil, öncüllerinin doğruluğuna ve mantıksal sonucuna bağlıdır. Ayrıca felsefi sorgulama yalnızca başkalarının inançlarını parçalamaya değil, kendi temel kabullerimizi de “Hangi yeni kanıt veya argüman beni fikrimi değiştirmeye zorlardı?” sorusuyla sınamaya dayanır.

<!-- uaos:gorsel -->
![Sokrates'in Ölümü](../../../assets/lessons/the_death_of_socrates.webp)

> **🔎 Kavram Odağı · Sokrates'in Ölümü** — Sokrates'in Ölümü, Fransız ressam Jacques-Louis David'in 1787 yılında yaptığı bir yağlı boya tablodur. Bazı Atinalılara karşı düşüncelerini ifade etmesi ve gençlerin ahlakını bozma suçlamaları sonucunda baldıran zehri içirilerek ölüme mahkûm edilen Yunan filozof Sokrates'in ölüm sahnesini temsil eder. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Sokrates%27in_%C3%96l%C3%BCm%C3%BC)
>
> *Görsel: Jacques-Louis David · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:David_-_The_Death_of_Socrates.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Formal Modeller ve Karşılaştırma

### 2.1. Argümanın Yapısı: Geçerlilik ve Sağlamlık
Bir argüman, bir veya daha fazla *öncülden* ($P_1, P_2, \dots, P_n$) mantıksal bir *sonuca* ($C$) ulaşma girişimidir. Biçimsel mantıkta iki kritik ölçüt birbirinden titizlikle ayrılır:
- **Geçerlilik (*Validity*):** Eğer tüm öncüller doğru olsaydı, sonucun yanlış olması *imkânsız* olurdu. Geçerlilik yalnızca mantıksal *biçimle* ilgilidir; öncüllerin gerçek dünyada doğru olup olmadığına bakmaz.
- **Sağlamlık (*Soundness*):** Bir argüman hem **geçerli** hem de **tüm öncülleri gerçekten doğru** ise sağlamdır.

Örneğin Klasik Modus Ponens biçimi her zaman geçerlidir:

$$P \to Q, \quad P \quad \vdash \quad Q$$

Buna karşılık “Yağmur yağıyorsa yer ıslaktır ($P \to Q$). Yer ıslaktır ($Q$). O hâlde yağmur yağmıştır ($P$)” çıkarımı, **ardılı onaylama (*affirming the consequent*)** adı verilen biçimsel bir hatadır; çünkü yeri ıslatan başka bir neden (ör. sulama aracı) olabilir.

### 2.2. Başlıca Akıl Yürütme Türlerinin Karşılaştırılması

| Akıl Yürütme Türü | Mantıksal Yön | Sonucun Kesinliği | Güçlü Yönü | Başlıca Risk |
| :--- | :--- | :--- | :--- | :--- |
| **Tümdengelim (Dedüksiyon)** | Genel ilkeden tikele | Öncüller doğru ve biçim geçerliyse %100 | Kesinlik, tutarlılık denetimi | Yanlış başlangıç aksiyomu |
| **Tümevarım (İndüksiyon)** | Gözlenen örneklerden genele | Olasılıksal (kesin değil) | Ampirik bilim ve tahmin | Siyah kuğu (eksik örneklem) |
| **Abduksiyon (En İyi Açıklama)** | Bulgudan en makul nedene | Geçici hipotez | Teşhis, dedektiflik, keşif | Eşdeğer alternatif açıklamaların gözden kaçması |
| **Sokratik Elenchus** | İddiadan çelişkiye | Yanlışlama gücü yüksek | Gizli varsayımları açığa çıkarma | Yıkıcı ama yapıcı öneri üretmeyebilir |

### 2.3. Yaygın Mantıksal Safsatalar
Eleştirel okur şu klasik tuzakları refleks olarak tanımalıdır: **Kişiye Saldırı (*Ad Hominem*)** (iddia yerine söyleyenin kişiliğine hücum), **Korkuluk (*Straw Man*)** (karşı tezi zayıflatıp çürütme), **Sahte İkilem (*False Dilemma*)** (ara seçenekleri gizleyip yalnızca iki uç sunma), **Kaygan Zemin (*Slippery Slope*)** (kanıtsız zincirleme felaket senaryosu) ve **Korelasyonu Nedensellik Sanma (*Post Hoc*)** (zaman sırasını neden ilişkisi sayma).

---

## 3. Felsefi Sorgulama ve Diyalektik Döngü

```mermaid
flowchart LR
    A["Ham İddia veya\nSezgisel İnanç"] --> B["Kavram Analizi &\nNet Tanım"]
    B --> C["Öncül ve Gizli\nVarsayım Dökümü"]
    C --> D["Karşı Örnek &\nGeçerlilik Testi"]
    D --> E["Safsata & Etik\nSonuç Denetimi"]
    E -->|"Revize / Daha Sağlam\nTez"| A
```

---

## 4. Adım Adım Çözümlü Örnek: Politika ve Teknoloji İddiasının Argüman Analizi

Güncel bir tartışmada şu açıklama yapılmış olsun:
> *“Otonom araçlar bir gün kesinlikle kusursuz olacak; çünkü önceki yüzyılda otomobiller de başlangıçta tehlikeli sayılıyordu ama bugün milyonlarca insan onları kullanıyor. Üstelik bu teknolojiye karşı çıkanlar zaten ilerlemeden korkan eski kafalı insanlardır. Ya tam otonomiyi hemen serbest bırakacağız ya da rekabette sonsuza kadar geri kalacağız.”*

**Adım 1 — Metni Standart Biçime Ayırma:**
Metinde aslında birbiriyle bağlantılı üç ayrı iddia yer alıyor: (1) Tarihsel benzerlikten yola çıkan teknolojik kesinlik tahmini, (2) karşıt görüşlü kişilerin motivasyonuna yönelik etiketleme, (3) düzenleme politikasına dair ikili bir zorunluluk.

**Adım 2 — Örtük Varsayımlar ve Safsata Tespiti:**
- *“Otomobiller yaygınlaştı ⇒ Otonom araçlar kusursuz olacak”:* Zayıf analoji ve **ölçüt kayması**. Bugün otomobillerin yaygın kullanılması onların “kusursuz” olduğu anlamına gelmez; trafik kazaları hâlen ciddi bir ölüm nedenidir.
- *“Karşı çıkanlar ilerlemeden korkan eski kafalılardır”:* Doğrudan **Ad Hominem** (kişiye saldırı). Eleştiri yapanların güvenlik, sorumluluk hukuku veya sensör sınırı argümanlarına hiç yanıt verilmemiştir.
- *“Ya hemen tam serbest bırakma ya sonsuza kadar geri kalma”:* **Sahte İkilem (False Dilemma)**. Kademeli pilot bölgeler, bağımsız güvenlik testleri, belirli hız/hava kısıtları ve uluslararası sertifikasyon gibi rasyonel ara seçenekler tamamen gizlenmiştir.

**Adım 3 — Çelik Adam (Steelman) Yeniden İnşası:**
Aynı tezi felsefi açıdan savunulabilir en güçlü biçime getirirsek şu hâli alır: *“Geçmiş ulaştırma teknolojileri başlangıçtaki risklere rağmen zamanla olgunlaşmıştır; benzer şekilde otonom sürüş de uygun yasal çerçeve ve ölçülebilir güvenlik testleri eşliğinde kademeli olarak devreye alındığında insan kaynaklı kazaları belirgin biçimde azaltma potansiyeli taşır.”* Bu yeniden inşa, verimli ve kanıta dayalı bir tartışmanın kapısını açar.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Felsefe kesin cevap üretmediği için pratikte işe yaramaz.”** Bilim belirli bir alandaki olgusal soruları yanıtlar; ancak “Hangi soruları sormaya değer?”, “Özgürlük ile güvenlik çatıştığında hangisi önceliklidir?” veya “Bilimsel kanıt ne zaman yeterli sayılır?” soruları doğrudan felsefidir.
2. **“Geçerli bir argümanın sonucu her zaman doğrudur.”** Hayır! Geçerli biçime sahip fakat yanlış öncüllere dayanan bir argüman son derece tehlikeli biçimde yanlış ama “mantıklı görünen” bir sonuç üretebilir.
3. **“Her fikir eşittir; dolayısıyla her eleştiri saygısızlıktır.”** Kişilere saygı duymak zorunludur, ancak *iddialara* eleştiri getirmek rasyonel bir topluluğun temel sorumluluğudur. Felsefi sorgulama, kişiyi değil argümanı sınar.

---

## 6. Öz Değerlendirme Soruları

1. Geçerli fakat *sağlam olmayan* (unsound) bir argüman örneği kurun ve hangi öncülünün neden yanlış olduğunu belirtin. *(İpucu: Modus Ponens biçimini kullanıp yanlış bir genel kural seçin.)*
2. “Yüksek dondurma tüketimi ile boğulma vakaları aynı aylarda artıyor; demek ki dondurma yemek boğulmaya neden oluyor.” ifadesindeki mantıksal hatayı tanımlayın ve gizli değişkeni (*confounding variable*) bulun. *(İpucu: Yaz mevsimi ve sıcaklık.)*
3. Sokratik diyalogda *korkuluk safsatası* yerine *çelik adam* ilkesini uygulamak tartışmanın sonucunu nasıl değiştirir? *(İpucu: Kendi konumunun zayıflıklarını görme ve güven inşası.)*
4. Tümevarıma dayanan bilimsel bir genellemenin neden hiçbir zaman matematiksel teorem kesinliğine ulaşamayacağını David Hume perspektifinden kısaca açıklayın. *(İpucu: Geleceğin geçmişe benzeyeceği varsayımı.)*
5. Yukarıdaki otonom araç örneğinde “kademeli düzenleme” seçeneği hangi etik değeri korumaya çalışmaktadır? *(İpucu: Yarar maksimizasyonu ile zarar vermeme / ihtiyat ilkesi arasındaki denge.)*

---

## Kaynakça

- **Platon** — *Sokrates'in Savunması ve Menon*: Sokratik sorgulama (*elenchus*) ve tanım arayışının kurucu metinleri.
- **A. Weston** — *A Rulebook for Arguments* (Hackett): Kısa, berrak ve uygulamalı argüman yazma/çözümleme kılavuzu.
- **I. M. Copi, C. Cohen & K. McMahon** — *Introduction to Logic* (Pearson): Biçimsel mantık, geçerlilik ve safsatalar kanonu.
- **D. Dennett** — *Intuition Pumps and Other Tools for Thinking* (Norton): Düşünce deneyleri ve Rapoport/steelman eleştiri kuralları.
- **K. Popper** — *Bilimsel Araştırmanın Mantığı*: Yanlışlanabilirlik ilkesi ve eleştirel rasyonalizm.
