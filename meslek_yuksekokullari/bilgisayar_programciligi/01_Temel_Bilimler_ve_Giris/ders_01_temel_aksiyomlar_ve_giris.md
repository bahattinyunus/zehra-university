[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🧮 Algoritma Analizi, Bellek Modeli ve Programlamanın Temel Aksiyomları

### *Bilgisayar Programcılığı · Kademe 01 Ders ve Uygulama Modülü*

> *“Algoritmalar + Veri Yapıları = Programlar.”* — **Niklaus Wirth**

---

## 1. Modülün Amacı ve Programlamanın Kuramsal Zemini

Kademe 01, bilgisayar programcılığını rastgele kod yazma alışkanlığından çıkarıp matematiksel doğruluk ve donanım farkındalığına sahip bir mühendislik disiplinine dönüştürür. Bir yazılımın “benim bilgisayarımda çalışıyor” olması yeterli değildir; aynı kod on binlerce kullanıcıya, milyonlarca kayda ve sınırlı bellek/işlemci bütçesine ulaştığında öngörülebilir biçimde ölçeklenebilmelidir.

Bu nedenle modül dört temel sütunu birleştirir: **asimptotik karmaşıklık analizi** (algoritmanın girdi büyüdükçe nasıl yavaşladığını ölçmek), **bellek hiyerarşisi ve yerellik ilkesi** (CPU önbelleğinden diske uzanan gerçek erişim maliyetini kavramak), **değer/referans semantiği ile bellek güvenliği** (yığın ve öbek belleğin nasıl yönetildiğini bilmek) ve **doğruluğu kanıtlanabilir problem çözme** (döngü değişmezi ve uç durum testleri). Kademe 02'deki veri yapıları, veritabanı indeksleri ve web API derslerinin tamamı bu aksiyomatik zemin üzerinde yükselir.

<!-- uaos:gorsel -->
![Kaynak kodu](../../../assets/lessons/source_code.webp)

> **🔎 Kavram Odağı · Kaynak kodu** — Kaynak kodu (İngilizce: source code), yazılımı oluşturan yazıdır. Kaynak kod, herhangi bir yazılımın işlenip makine diline çevrilmeden önce insanların okuyup üzerinde çalışabildiği programlama diliyle yazılmış halidir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Kaynak_kodu)
>
> *Görsel: No machine-readable author provided. Tysto assumed (based on… · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Html-source-code.png)*
<!-- /uaos:gorsel -->

---

## 2. Programlamanın Temel Aksiyomları ve Donanım Gerçeği

### 2.1 Asimptotik Karmaşıklık (Big-O, $\Theta$ ve $\Omega$)
Bir algoritmanın çalışma süresi $T(n)$, donanıma ve programlama diline göre değişir; bu yüzden teorik analizde sabit çarpanlar soyutlanır ve girdi boyutu $n \to \infty$ iken büyüme hızı ölçülür. Yeterince büyük $n \ge n_0$ değerleri için $T(n) \le c \cdot g(n)$ sağlayan pozitif $c$ ve $n_0$ sabitleri varsa **$T(n) \in O(g(n))$** yazılır (üst sınır). Benzer biçimde $\Omega$ alt sınırı, $\Theta$ ise sıkı sınırı gösterir. Örneğin ikili arama her adımda arama uzayını yarıya indirdiğinden yineleme bağıntısı şöyledir:

$$T(n) = T\left(\frac{n}{2}\right) + O(1) \implies T(n) = O(\log_2 n)$$

| Karmaşıklık Sınıfı | Adı | Örnek Algoritma / İşlem | $n = 1.000.000$ İçin Yaklaşık Adım |
| :--- | :--- | :--- | :--- |
| $O(1)$ | Sabit zaman | Dizi indeks erişimi, karma tablo ortalama arama | $\sim 1$ |
| $O(\log n)$ | Logaritmik | İkili arama, dengeli BST (AVL/Red-Black) arama | $\sim 20$ |
| $O(n)$ | Doğrusal | Sırasız dizide arama, tek döngülü toplam | $\sim 1.000.000$ |
| $O(n \log n)$ | Doğrusal-logaritmik | Birleştirmeli sıralama (Merge Sort), Timsort | $\sim 20.000.000$ |
| $O(n^2)$ | Karesel | İç içe iki döngü, kabarcık/eklemeli sıralama | $\sim 10^{12}$ (pratikte çöker) |

### 2.2 Bellek Hiyerarşisi ve Yerellik İlkesi
İşlemci bir toplama işlemini nanosaniyeden kısa sürede yaparken, veriyi bellekten beklemek çoğu zaman asıl darboğazdır. Tipik erişim gecikmeleri katmanlar arasında mertebe olarak sıçrar: **L1 önbellek ~1 ns**, **L2/L3 önbellek ~4–20 ns**, **RAM ~100 ns**, **NVMe SSD ~100 µs (100.000 ns)** ve **ağ çağrısı ~1–100 ms**.

Bu gerçek **yerellik ilkesini** (*locality of reference*) doğurur: işlemci bir bellek adresini okuduğunda, yakınındaki baytları (*uzamsal yerellik*) ve az önce kullandığı verileri (*zamansal yerellik*) önbellekte tutar. Bu nedenle teorik olarak aynı $O(n)$ karmaşıklığa sahip olsalar bile ardışık bellek kullanan bir dizi taraması, bellekte dağınık duran bir bağlı liste taramasından pratikte katbekat hızlı çalışır.

### 2.3 Yığın (Stack), Öbek (Heap) ve Bellek Güvenliği Paradigmaları
Program çalışırken bellek başlıca iki dinamik bölgede yönetilir. **Yığın (Stack)**, fonksiyon çağrı çerçevelerini ve boyutu bilinen yerel değişkenleri LIFO düzeniyle çok hızlı tahsis/iade eder. **Öbek (Heap)** ise boyutu çalışma zamanında değişen veya çağrı ömrünü aşan dinamik nesneleri barındırır.

```mermaid
flowchart LR
    SRC["Kaynak Kod"] --> COMP["Derleyici / Yorumlayıcı"]
    COMP --> STACK["Stack\n(Yerel değişken, çağrı çerçevesi)"]
    COMP --> HEAP["Heap\n(Dinamik nesneler)"]
    HEAP --> GC["Manuel (C) / GC (Python, Java)\nveya Sahiplik (Rust)"]
    GC --> SAFE["Bellek Güvenliği\n(Sızıntı ve Use-After-Free Yok)"]
```

C/C++ gibi dillerde geliştirici `malloc/free` ile manuel yönetim yapar; bu maksimum kontrol sağlarken *sızıntı* veya *askıda işaretçi* riskini doğurur. Python, Java, Go ve JavaScript gibi diller çalışma zamanında **çöp toplayıcı (GC)** kullanır. Rust ise derleme zamanında doğrulanan **sahiplik ve ödünç alma (*ownership & borrowing*)** kurallarıyla GC duraksaması olmadan bellek güvenliğini sağlar.

---

## 3. Adım Adım Çözümlü Uygulama: Doğrusal Arama ve İkili Arama

**Problem:** *$n = 1.000.000$ elemanlı sıralı bir öğrenci numarası listesinde aranan numara en sonda (veya listede yok) olsun. Doğrusal arama ve ikili arama en kötü durumda kaç karşılaştırma yapar? Ayrıca veri sırasızsa tek bir arama için sıralamak mantıklı mıdır?*

**Adım 1 — En Kötü Durum Analizi:**
- **Doğrusal arama:** Tüm liste baştan sona taranır: **$1.000.000$** karşılaştırma.
- **İkili arama:** Her adımda kalan eleman sayısı yarıya iner:
  $$\lceil \log_2(1.000.000) \rceil = \lceil 19.93 \rceil = \mathbf{20}\text{ karşılaştırma}$$
- **Fark:** İkili arama yaklaşık **50.000 kat** daha az adım atar.

**Adım 2 — Amortize Maliyet / Ön Koşul Kontrolü:** Eğer liste **sırasızsa** ve yalnızca **1 kez** arama yapılacaksa, listeyi sıralamak $O(n \log n) \approx 2 \times 10^7$ işlem gerektirir; bu durumda doğrudan $O(n)$ doğrusal arama çok daha ucuzdur. Ancak aynı liste üzerinde $k$ kez ($k \gg \log n$) arama yapılacaksa bir kez sıralayıp ardından her sorguyu $O(\log n)$'de yanıtlamak büyük kazanç sağlar.

**Adım 3 — Uç Durumları Gözeten Python Uygulaması:**
```python
def ikili_arama(liste, hedef):
    sol, sag, adim = 0, len(liste) - 1, 0
    while sol <= sag:
        adim += 1
        # C/Java gibi taşma riski olan dillerde: sol + (sag - sol) // 2
        orta = (sol + sag) // 2
        if liste[orta] == hedef:
            return orta, adim
        if liste[orta] < hedef:
            sol = orta + 1
        else:
            sag = orta - 1
    return -1, adim

veri = list(range(1_000_000))
print(ikili_arama(veri, 999_999))  # (999999, 20)
print(ikili_arama(veri, -5))       # (-1, 20)
print(ikili_arama([], 10))         # (-1, 0) - boş liste uç durumu
```

---

## 4. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

İlk yaygın yanılgı, **Big-O notasyonunu “kesin çalışma süresi”** sanmaktır. $O(n)$ bir fonksiyon $n = 10$ için $O(n^2)$ bir fonksiyondan daha yavaş olabilir; çünkü büyük sabit çarpanlar, bellek tahsisi veya önbellek ıskalamaları küçük $n$ değerlerinde baskındır. Örneğin modern sıralama algoritmaları (*Timsort* gibi) küçük alt dizilerde eklemeli sıralamaya ($O(n^2)$) geçer.

İkinci yanılgı, **“çöp toplayıcı (GC) varsa bellek sızıntısı olmaz”** düşüncesidir. Python veya Java'da bile kapatılmayan global listeler, dinleyiciler veya önbellek sözlükleri nesnelere canlı referans tutmaya devam ederse GC onları silemez ve uygulama zamanla belleği tüketir.

Üçüncü yanılgı ise **erken optimizasyon** tuzağıdır. Profilleme yapmadan okunaklı kodu karmaşık hilelerle “hızlandırmaya” çalışmak hata üretir; doğru sıra önce açık ve doğru algoritmayı yazmak, ardından gerçek darboğazı ölçüp iyileştirmektir.

---

## 5. Öz Değerlendirme Soruları

1. $n = 1.000$ için $O(n^2)$ çalışan bir algoritma $n = 10.000$'e çıktığında çalışma süresi yaklaşık kaç katına çıkar? *(İpucu: $(10)^2 = 100$ kat.)*
2. Neden aynı $O(n)$ karmaşıklığa sahip bir dizi taraması, bellekte dağınık duran bağlı liste taramasından belirgin biçimde hızlıdır? *(İpucu: Uzamsal yerellik ve CPU önbellek satırı.)*
3. İkili aramada `orta = (sol + sag) // 2` ifadesi 32-bit tam sayılı dillerde neden risk taşır ve nasıl yazılmalıdır? *(İpucu: Tam sayı taşması — `sol + (sag - sol) // 2`.)*
4. Sırasız bir dizide yalnızca bir kez en küçük elemanı bulmak istiyorsanız önce sıralamak mı yoksa doğrusal tarama yapmak mı daha verimlidir? *(İpucu: $O(n \log n)$ vs. $O(n)$.)*
5. Stack ve Heap bellek bölgelerini yaşam süresi ve tahsis hızı bakımından karşılaştırınız. *(İpucu: Fonksiyon kapsamı vs. dinamik ömür.)*

---

## Kaynakça

- **T. H. Cormen, C. E. Leiserson, R. L. Rivest & C. Stein**, *Introduction to Algorithms (CLRS)*, MIT Press.
- **R. E. Bryant & D. R. O'Hallaron**, *Computer Systems: A Programmer's Perspective*, Pearson.
- **S. Klabnik & C. Nichols**, *The Rust Programming Language* (Açık Erişim).
- **N. Wirth**, *Algorithms + Data Structures = Programs*, Prentice Hall.
- **D. E. Knuth**, *The Art of Computer Programming*, Addison-Wesley.
- **J. L. Bentley**, *Programming Pearls*, Addison-Wesley.
