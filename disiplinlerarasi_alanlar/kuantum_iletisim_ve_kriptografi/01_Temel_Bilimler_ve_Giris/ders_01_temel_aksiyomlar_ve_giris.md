[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Kuantum İletişim ve Kriptografi: Temel Aksiyomlar ve Kuramsal Giriş
### *Kuantum İletişim ve Kriptografi · Kademe 01 Ders ve Uygulama Modülü*

> *“Geleceği tahmin etmenin en güvenilir yolu, onu ilk ilkelerden başlayarak inşa etmektir.” — **Alan Kay***

Bu modül, **Kuantum İletişim ve Kriptografi** disiplinini ayakta tutan kuantum mekaniği aksiyomlarını, bilgi-kuramsal güvenlik teoremlerini, kuantum anahtar dağıtımı (QKD) protokollerini ve optik kanal sınırlarını tanıtır. Klasik açık anahtarlı kriptografi (RSA, ECC) güvenliğini henüz kanıtlanmamış *hesaplamalı zorluk varsayımlarına* dayandırırken, kuantum kriptografisi güvenliğini doğrudan *doğa yasalarına* — özellikle **Klonlanamazlık Teoremi** ve ölçümün kuantum durumunu bozması ilkesine — dayandırır. Kademe 02–04 arasındaki kuantum ağlar, dolanıklık dağıtımı ve kuantum sonrası kriptografi (PQC) dersleri bu aksiyomatik zemin üzerine inşa edilir.

---

## 1. Tarihsel Bağlam ve Epistemolojik Çerçeve

Kuantum bilgisinin şifreleme amacıyla kullanılması fikri, 1969 yılında Stephen Wiesner'in taklit edilemez "kuantum parası" (quantum money) önerisiyle ortaya çıktı. 1984 yılında Charles Bennett ve Gilles Brassard, bu fikri iki uzak taraf (Alice ve Bob) arasında güvenli anahtar paylaşımına uyarlayarak ilk ve en ünlü protokol olan **BB84**'ü geliştirdi. 1991'de Artur Ekert, Bell eşitsizliğinin ihlaline ve kuantum dolanıklığa dayanan **E91** protokolünü sundu. 1994'te Peter Shor'un büyük sayıları çarpanlara ayırmada üstel hızlanma sağlayan kuantum algoritmasını keşfetmesi, klasik internet güvenliğinin temelini sarsarak hem QKD araştırmalarını hem de klasik bilgisayarlarda çalışan **kuantum sonrası kriptografi (PQC)** standardizasyonunu küresel bir zorunluluk haline getirdi. 2016'da fırlatılan Micius uydusuyla kıtalararası QKD deneyleri gerçekleştirilerek alan laboratuvar masalarından uzay-fiber hibrit ağlara taşındı.

Epistemolojik açıdan bu disiplini değerlendirirken "fiziksel güvenlik" ile "uygulama güvenliği" arasındaki ayrım kritik önem taşır. Alan üç çekirdek ilkeye dayanır:

- **İlk İlkelerden Fiziksel Güvenlik Modellemesi:** İletişim güvenliğini rakibin işlem gücünün sınırlılığına değil, Hilbert uzayının doğrusallığına ve kuantum ölçüm postülatlarına indirgemek.
- **Kanal Kaybı, Gürültü ve Tekrarlanabilir Ölçüm Disiplini:** Tek foton dedektörlerinin karanlık sayımlarını (dark counts), fiber soğurmasını ve hata oranını (QBER) gerçekçi gürültülü deney düzenekleriyle ölçmek ve gizlilik güçlendirme (privacy amplification) hesabını açıkça yapmak.
- **Klasik–Kuantum Katmanlı Güvenlik ve Yönetişim:** QKD'nin kimlik doğrulama gerektirdiğini (ortadaki adam saldırısına karşı) ve yan kanal saldırılarına açık olabileceğini hesaba katarak PQC ve klasik güvenlik standartlarıyla birlikte bütüncül bir mimari kurmak.

<!-- uaos:gorsel -->
![Kuantum anahtar dağıtımı](../../../assets/lessons/quantum_key_distribution.webp)

> **🔎 Kavram Odağı · Kuantum anahtar dağıtımı** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Quantum_key_distribution)
>
> *Görsel: Gpkp · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:9th_Bengaluru_Space_Expo_2026,_Bangalore_International_Exhibition_Centre_251.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### Kübit Süperpozisyonu ve Klonlanamazlık Teoremi

Kuantum bilgisinin en temel birimi olan kübit, iki boyutlu bir Hilbert uzayında $|0\rangle$ ve $|1\rangle$ taban vektörlerinin doğrusal bir birleşimi olarak tanımlanır:

$$|\psi\rangle = \alpha|0\rangle + \beta|1\rangle, \qquad |\alpha|^2 + |\beta|^2 = 1$$

Bilinmeyen bir $|\psi\rangle$ durumunun kusursuz bir kopyasını üreten $U$ biçiminde evrensel bir üniter operatör ($U|\psi\rangle|0\rangle = |\psi\rangle|\psi\rangle$) **var olamaz**. Bunu iki satırda kanıtlayabiliriz: iki farklı dik olmayan durum $|\psi\rangle$ ve $|\phi\rangle$ için iç çarpım üniter dönüşümde korunmalıdır; bu da $\langle\psi|\phi\rangle = (\langle\psi|\phi\rangle)^2$ eşitliğini doğurur. Bu eşitlik yalnızca $\langle\psi|\phi\rangle \in \{0, 1\}$ (yani durumlar tamamen dik veya özdeş) olduğunda sağlanır. **Klonlanamazlık teoremi**, gizli dinleyici Eve'in fiber hattından geçen bir fotonu kopyalayıp orijinalini dokunmadan Bob'a iletmesini temel fizik yasası gereği imkânsız kılar.

### Bilgi Entropisi, QBER ve Gizli Anahtar Hızı

Bir BB84 protokolünde Alice ve Bob birbirinden uyumsuz iki taban ($Z = \{|0\rangle, |1\rangle\}$ ve $X = \{|+\rangle, |-\rangle\}$) arasından rastgele seçim yapar. Eleme (sifting) sonrası kalan anahtardaki **Kuantum Bit Hata Oranı (QBER)**, kanal gürültüsü veya Eve'in müdahalesini ölçer. Gizlilik güçlendirme ve hata düzeltme sonrası elde edilebilen asimptotik gizli anahtar oranı (Shor–Preskill sınırı) ikili Shannon entropisi $h(e) = -e\log_2 e - (1-e)\log_2(1-e)$ ile belirlenir:

$$r_{\mathrm{BB84}} = 1 - 2 h(e)$$

$h(e) = 0.5$ değerine karşılık gelen **$e \approx 11\%$** QBER eşiğinde $r_{\mathrm{BB84}} = 0$ olur; bu oranın üstünde güvenli bir anahtar çıkarmak teorik olarak mümkün değildir ve oturum iptal edilir.

### Optik Fiber İletimi ve Uzaklık Sınırı

Standart telekomünikasyon optik fiberinde ($1550\,\mathrm{nm}$ dalga boyu) foton zayıflama katsayısı tipik olarak $\alpha \approx 0.2\,\mathrm{dB/km}$ düzeyindedir. $L$ kilometre sonunda tek bir fotonun kaybolmadan hedefe ulaşma olasılığı üstel olarak düşer:

$$\eta(L) = 10^{-\alpha L / 10}$$

Kuantum durumları klonlanamadığından klasik fiber hatlardaki gibi basit bir erbium katkılı yükselteçle (amplifier) güçlendirilemez; bu nedenle uzun mesafeli karasal QKD ağları güvenilir düğümlere (trusted nodes) veya henüz geliştirme aşamasındaki **kuantum tekrarlayıcılara (quantum repeaters)** ve uydu bağlantılarına ihtiyaç duyar.

### Kuantum Güvenliği ve Klasik Yöntemlerin Karşılaştırması

| Güvenlik Yaklaşımı | Temel Dayanak | Kuantum Bilgisayara Karşı | Mesafe / Dağıtım | Başlıca Zayıf Nokta |
| :--- | :--- | :--- | :--- | :--- |
| **RSA / ECC (Klasik)** | Çarpanlara ayırma / ayrık log | Kırılır (Shor algoritması) | Küresel internet | "Şimdi kaydet, sonra çöz" tehdidi |
| **PQC (Kafes / Hash tabanlı)** | NP-benzeri kafes problemleri | Dayanıklı (varsayımsal) | Küresel yazılım güncellemesi | Matematiksel varsayımın kırılma riski |
| **BB84 (Hazırla–Ölç QKD)** | Klonlanamazlık ve ölçüm bozması | Bilgi-kuramsal güvenli | Fiber $\sim 100$–$200\,\mathrm{km}$ | Dedektör yan kanalları, donanım maliyeti |
| **E91 (Dolanıklık Tabanlı)** | Bell/CHSH eşitsizliği ($S > 2$) | Bilgi-kuramsal (cihaz-bağımsız hedefi) | Fiber / uydu hattı | Düşük foton çifti üretim ve yakalama hızı |

---

## 3. Kavramsal BB84 Kuantum Anahtar Dağıtım Akışı

```mermaid
flowchart LR
    A["Alice: Rastgele Bit & Taban (Z/X)"] --> B["Kuantum Kanalı (Tek Fotonlar)"]
    B --> C["Bob: Rastgele Tabanda Ölçüm"]
    C --> D["Klasik Kanal: Taban Eşleştirme (Sifting)"]
    D --> E["QBER Tahmini (Örneklem Açıklama)"]
    E --> F{"QBER < %11?"}
    F -->|"Evet"| G["Hata Düzeltme & Gizlilik Güçlendirme"]
    F -->|"Hayır"| H["Dinleme Şüphesi: Anahtarı İptal Et"]
```

---

## 4. Adım Adım Çözümlü Örnek: Eve'in Dinleme Etkisi ve 100 km Fiber Kaybı

**Problem:** İki parçalı bir analiz yapalım:
1. BB84 protokolünde gizli dinleyici Eve'in her fotonu yakalayıp rastgele bir tabanda ($Z$ veya $X$) ölçtüğünü ve elde ettiği sonucu yeniden gönderdiğini (intercept-resend saldırısı) varsayalım. Alice ve Bob'un aynı tabanı seçtiği eleme sonrası bitlerde Eve'in oluşturacağı **QBER** değeri nedir?
2. $\alpha = 0.2\,\mathrm{dB/km}$ kayıplı $L = 100\,\mathrm{km}$'lik bir fiber hatta saniyede $R_0 = 10^8$ ($100\,\mathrm{MHz}$) ideal tek foton gönderildiğinde, dedektör verimi $\%20$ ise saniyede ortalama kaç foton algılanır?

**Adım 1 — Intercept-Resend Saldırısında QBER Hesabı:**
Alice ve Bob'un aynı tabanı (örneğin $Z$) seçtiği bir biti inceleyelim:
- Eve **$\%50$ olasılıkla** doğru tabanı ($Z$) seçer: fotonun durumunu bozmaz, Bob doğru biti okur (**hata olasılığı = $0$**).
- Eve **$\%50$ olasılıkla** yanlış tabanı ($X$) seçer: fotonu $|+\rangle$ veya $|-\rangle$ durumuna çökertir. Bob bu durumu yeniden $Z$ tabanında ölçtüğünde $\%50$ doğru, **$\%50$ yanlış** sonuç elde eder.

Toplam beklenen kuantum bit hata oranı:
$$\mathrm{QBER}_{\mathrm{Eve}} = (0.50 \times 0) + (0.50 \times 0.50) = 0.25 = \%25$$
$\%25$, $\%11$ güvenlik eşiğinin çok üstündedir. Sadece $N = 20$ kontrol biti açıklandığında bile Eve'in hiç hata bırakmadan yakalanmama olasılığı $(0.75)^{20} \approx 0.0032$ ($\%0.32$), $N = 100$ kontrol bitinde ise $(0.75)^{100} \approx 3.2 \times 10^{-13}$ (pratikte sıfır) olur.

**Adım 2 — 100 km Fiber Hattında Foton İletimi:**
Toplam optik kayıp $0.2 \times 100 = 20\,\mathrm{dB}$'dir. İletim oranı:
$$\eta(100) = 10^{-20/10} = 10^{-2} = 0.01 \ (\%1)$$
Dedektör verimi $\eta_{\mathrm{det}} = 0.20$ ile çarpıldığında toplam algılama olasılığı $0.002$ bulunur. Saniyede ulaşan ham foton sayısı:
$$R_{\mathrm{det}} = 10^8 \times 0.01 \times 0.20 = 2 \times 10^5\ \mathrm{foton/s}$$
BB84 elemesi ($\times 0.5$) ve hata düzeltme/gizlilik güçlendirme faktörlerinden sonra bu hız tipik olarak on binlerce bit/s gizli anahtara karşılık gelir; ancak mesafe $L = 300\,\mathrm{km}$'ye çıktığında kayıp $60\,\mathrm{dB}$ ($\eta = 10^{-6}$) olacağından dedektör karanlık sayımları sinyali bastırır ve anahtar hızı çöker.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

### Yanılgı 1: "Kuantum kriptografisi tüm mesajı fotonlarla doğrudan iletir"
QKD genellikle büyük veriyi şifrelemek için değil, simetrik bir anahtarı (örneğin AES-256 veya teorik tek kullanımlık şerit için) iki taraf arasında güvenli şekilde **paylaşmak** için kullanılır. Asıl veri trafiği klasik yüksek hızlı fiber kanallarda simetrik şifreleme ile akar.

### Yanılgı 2: "QKD klasik kimlik doğrulamaya hiç ihtiyaç duymaz"
Klasik kanalda kimlik doğrulaması (authentication) yoksa, Eve kendisini Alice'e Bob, Bob'a da Alice gibi tanıtarak iki ayrı QKD oturumu kurabilir (**ortadaki adam saldırısı**). Dolayısıyla QKD sistemleri başlangıçta paylaşılmış kısa bir gizli anahtar veya PQC dijital imzasıyla **"anahtar büyütme"** (key expansion) düzeneği olarak çalışır.

### Yanılgı 3: "Fizik yasalarına dayanan QKD tamamen hacklenemez"
Teorik güvenlik kanıtları idealize tek foton kaynakları ve mükemmel dedektörler varsayar. Gerçek dünyadaki cihazlar ise dedektör körleştirme (detector blinding) ve zamanlama yan kanalları gibi mühendislik açıklarına maruz kalabilir. Bu yüzden pratik sistemler **ölçüm-cihazı-bağımsız QKD (MDI-QKD)** ve titiz sertifikasyon gerektirir.

### Yanılgı 4: "QKD geldiğine göre PQC'ye (kuantum sonrası kriptografi) gerek yoktur"
PQC mevcut internet protokollerinde (TLS, SSH, dijital imza) donanım değişikliği gerektirmeden yazılım güncellemesiyle çalışır ve cihaz kimlik doğrulaması sağlar. QKD ise özel optik hat ve donanım gerektirir. Bu iki teknoloji rakip değil, birbirini tamamlayan katmanlardır.

---

## 6. Kademe 01 Uygulama ve Kendini Sınama Görevleri

1. **Kavram Haritası:** *Kuantum İletişim ve Kriptografi* için kübit, süperpozisyon, klonlanamazlık teoremi, BB84, E91, QBER, gizlilik güçlendirme, fiber zayıflaması, Shor algoritması, PQC, MDI-QKD ve kimlik doğrulama kavramlarını neden-sonuç oklarıyla görselleştirin.
2. **İlk İlkeler Çözümlemesi:** Alice $Z$ tabanında $|0\rangle$ ve $|1\rangle$ yerine birbirine dik olmayan $|0\rangle$ ve $|+\rangle$ durumlarını kullansaydı Eve'in bu iki durumu tek ölçümde ayırt edebilmesinin neden imkânsız olduğunu iç çarpım $\langle 0|+\rangle = 1/\sqrt{2}$ üzerinden açıklayın.
3. **Başlangıç Problemi:** $L = 150\,\mathrm{km}$ fiber hatta ($\alpha = 0.2\,\mathrm{dB/km}$) zayıflama oranını ($\eta$) hesaplayın ve $e = 0.05$ ($\%5$) QBER için Shor–Preskill asimptotik gizli anahtar oranı $r_{\mathrm{BB84}} = 1 - 2h(e)$ değerini adım adım bulun.
4. **Literatür Özeti:** Bennett ve Brassard (1984) veya Gisin et al. (2002) derlemesinin ilk bölümlerini okuyup 300 kelimelik eleştirel özet hazırlayın.

---

## 7. Öz Değerlendirme Soruları

1. **Klonlanamazlık teoreminin BB84 güvenliğindeki doğrudan rolü nedir?**  
   *İpucu:* Eve'in fotonu kopyalayıp orijinali bozmadan Bob'a yollayarak sonraki taban açıklamasını beklemesini engeller.
2. **Eve her fotonun yalnızca yarısını (%50'sini) intercept-resend ile dinlerse eleme sonrası beklenen QBER kaç olur?**  
   *İpucu:* Tam dinleme %25 QBER ürettiğine göre yarısını dinlemek yaklaşık %12.5 QBER üretir (hâlâ %11 eşiğinin üstünde!).
3. **Klasik internet kablolarındaki erbium optik yükselteçler neden QKD fiber hatlarında kullanılamaz?**  
   *İpucu:* Klonlama yasağı gereği rastgele kuantum durumunu gürültüsüz kopyalamak/yükseltmek mümkün değildir; kendiliğinden ışıma (spontaneous emission) durumu bozar.
4. **QBER neden yalnızca %11'e kadar (Shor–Preskill sınırında) tolere edilebilir?**  
   *İpucu:* İkili entropi $h(0.11) \approx 0.50$ olduğunda Eve'in ele geçirdiği bilgi miktarı Alice–Bob arasındaki düzeltilebilir bilgiye eşitlenir ($1 - 2h(e) = 0$).
5. **Kuantum bilgisayarı henüz üretilmemişken "şimdi kaydet, sonra çöz" (harvest now, decrypt later) tehdidi neden bugünkü verileri riske atar?**  
   *İpucu:* Bugün şifreli akan uzun ömürlü devlet/sağlık/finans verileri depolanıp gelecekte Shor algoritmasıyla çözülebilir.

---

## Kaynakça

- **M. A. Nielsen & I. L. Chuang** — *Quantum Computation and Quantum Information* (Cambridge University Press, 2010): Kuantum bilgi ve klonlanamazlık kanonu.
- **C. H. Bennett & G. Brassard** — *Quantum Cryptography: Public Key Distribution and Coin Tossing* (IEEE ICCSS, 1984): BB84 protokolünün kurucu makalesi.
- **N. Gisin, G. Ribordy, W. Tittel & H. Zbinden** — *Quantum cryptography* (Reviews of Modern Physics, 2002): QKD'nin deneysel ve kuramsal kapsamlı derlemesi.
- **V. Scarani et al.** — *The security of practical quantum key distribution* (Reviews of Modern Physics, 2009): Pratik güvenlik, yan kanallar ve anahtar oranları.
- **S. Pirandola et al.** — *Advances in quantum cryptography* (Advances in Optics and Photonics, 2020): Modern kuantum iletişim ve mesafe sınırları.
