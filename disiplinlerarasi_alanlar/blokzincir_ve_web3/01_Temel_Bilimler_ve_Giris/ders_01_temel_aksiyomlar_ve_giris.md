[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Blokzincir ve Web3: Temel Aksiyomlar ve Kuramsal Giriş
### *Blokzincir ve Web3 · Kademe 01 Ders ve Uygulama Modülü*

> *“Geleceği tahmin etmenin en güvenilir yolu, onu ilk ilkelerden başlayarak inşa etmektir.” — **Alan Kay***

Bu modül, **Blokzincir ve Web3** disiplinini ayakta tutan kriptografik aksiyomları, dağıtık sistemler ve mutabakat (consensus) yasalarını, oyun-kuramsal teşvik mekanizmalarını ve ölçeklenebilirlik sınırlarını tanıtır. Bir blokzincir, sihirli bir veri tabanı değildir; birbirine güvenmeyen ve kısmen düşmanca (Bizans) davranabilen düğümlerin, merkezi bir otorite olmaksızın **ekleme-only (append-only)** bir durum defteri üzerinde matematiksel ve ekonomik olarak anlaşmaya varmasını sağlayan dağıtık bir durum makinesidir. Kademe 02–04 arasındaki akıllı sözleşme güvenliği, sıfır bilgi ispatları (ZKP) ve Katman-2 (L2) mimari dersleri bu aksiyomatik zemin üzerine inşa edilir.

---

## 1. Tarihsel Bağlam ve Epistemolojik Çerçeve

Blokzincir mimarisi tek bir anda icat edilmemiştir; kırk yıllık kriptografi ve dağıtık sistem araştırmasının bir sentezidir. 1976'da Whitfield Diffie ve Martin Hellman açık anahtarlı kriptografiyi tanımladı; 1979'da Ralph Merkle verimli doğrulama sağlayan **Merkle ağaçlarını** önerdi; 1982'de Leslie Lamport ve arkadaşları **Bizans Generalleri Problemi** ile arızalı/kötü niyetli düğümler altında mutabakatın teorik sınırlarını çizdi. 1991'de Stuart Haber ve W. Scott Stornetta belgelerin kriptografik zaman damgasıyla zincirlenmesini tasarladı; Adam Back'in Hashcash (İş İspatı) ve Hal Finney'nin RPOW deneylerinin ardından **Satoshi Nakamoto** 2008'de Bitcoin beyaz kitabını yayınlayarak *çifte harcama (double-spending)* sorununu açık, izinsiz bir ağda çözdü. 2015'te Ethereum, bu defteri Turing-bütün bir sanal makineye (EVM) ve programlanabilir akıllı sözleşmelere genişletti.

Epistemolojik açıdan bu disiplini doğru kavrayabilmek için pazarlama gürültüsünü mühendislik gerçeklerinden ayırmak ve üç çekirdek ilkeyi benimsemek şarttır:

- **İlk İlkelerden Kriptografi ve Sistem Modellemesi:** "Güvenilmez" (trustless) sistem kavramını mutlak güvensizlik olarak değil, insani güveni **kriptografik varsayımlara, ağ senkronisine ve şeffaf oyun kuramı teşviklerine** indirgeme olarak modellemek.
- **Tekrarlanabilir Protokol Doğrulaması ve Biçimsel Analiz:** Akıllı sözleşmeleri ve mutabakat protokollerini yalnızca mutlu yol (happy-path) birim testleriyle değil, biçimsel doğrulama, fuzzing ve iktisadi saldırı simülasyonlarıyla (MEV, flaş kredi manipülasyonu) sınamak.
- **Güvenlik, Gizlilik ve Yönetişim Dengesi:** Şeffaflık ile kişisel mahremiyet arasındaki gerilimi, anahtar kurtarma riskini, enerji/çevre ayak izini ve yasal uyumluluğu mimari aşamada birlikte ele almak.

<!-- uaos:gorsel -->
![Bitcoin](../../../assets/lessons/bitcoin.webp)

> **🔎 Kavram Odağı · Bitcoin** — Bitcoin, Satoshi Nakamoto adını kullanmış bilinmeyen bir kişi veya grup tarafından 2008'de icat edilmiş bir kripto paradır. 2009'da bir açık kaynak kodlu yazılım olarak piyasaya sürüldüğünde insanlar tarafından kullanılmaya başlandı. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Bitcoin)
>
> *Görsel: Bitcoin Developers · MIT · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Bitcoin-core-v0.10.0.png)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### Kriptografik Özet (Hash) Fonksiyonları ve Doğum Günü Sınırı

Blokzincirin değişmezlik omurgası, sabit uzunlukta ($n$ bit, örneğin SHA-256 için $n = 256$) çıktı üreten tek yönlü özet fonksiyonlarıdır. Güvenli bir özet fonksiyonu üç temel özellik sağlamalıdır: **öngörüntü direnci** (çıktıdan girdiyi bulamamak, $\sim 2^n$ deneme), **ikinci öngörüntü direnci** (verilen $x$ için aynı özete sahip $x' \ne x$ bulamamak, $\sim 2^n$ deneme) ve **çakışma direnci** (herhangi bir $x \ne x'$ çifti bulamamak). Doğum günü paradoksu nedeniyle çakışma bulma maliyeti öngörüntü direncinin karekökü mertebesindedir:

$$T_{\mathrm{çakışma}} \approx 2^{n/2}$$

Bir bloktaki $N$ işlemin bütünlüğü, ikili **Merkle ağacı** ile tek bir $256$ bitlik köke (Merkle root) sıkıştırılır. Hafif bir istemci (SPV), tüm bloku indirmeden herhangi bir işlemin blokta yer aldığını yalnızca $\lceil \log_2 N \rceil$ adet kardeş özetle ($O(\log N)$ boyut ve doğrulama süresi) kanıtlayabilir.

### Bizans Hata Toleransı (BFT) Sınırı

Klasik dağıtık sistemlerde $f$ adet düğümün keyfi (kötü niyetli veya çelişkili mesaj gönderen Bizans) arıza sergileyebildiği kısmen senkron bir ağda **güvenlik (safety)** ve **canlılık (liveness)** özelliklerini aynı anda garanti etmek için toplam düğüm sayısı $n$ şu alt sınırı sağlamalıdır:

$$n \ge 3f + 1$$

Örneğin sistem $f = 3$ kötü niyetli doğrulayıcıyı tolere edecekse en az $n = 10$ doğrulayıcı gerekir. Ağ bölünmesi (partition) altında **CAP teoremi** gereği sistem ya tutarlılığı (safety: çatal oluşmaması, klasik BFT/Tendermint) ya da erişilebilirliği (liveness: blok üretiminin durmaması, Nakamoto en uzun zincir kuralı) önceliklendirir.

### Bilgi Entropisi ve Nakamoto Güvenliği

Özel anahtarların tahmin edilemezliği Shannon entropisiyle ölçülür: $H(K) = -\sum_i p_i \log_2 p_i$. $256$ bitlik gerçek rastgele bir anahtar uzayı ($2^{256} \approx 1.16 \times 10^{77}$) evrendeki gözlemlenebilir atom sayısı mertebesine yaklaştığından kaba kuvvet saldırıları termodinamik olarak imkânsızdır. Öte yandan Bitcoin benzeri İş İspatı (PoW) zincirlerinde, toplam ağ hesaplama gücünün $q < 0.5$ oranını kontrol eden bir saldırganın $z$ onay derinliğindeki bir işlemi geriye dönük değiştirme olasılığı (Satoshi'nin Poisson yaklaşımıyla) $z$ arttıkça üstel olarak çöker: $P(z) \sim (q/p)^z$, burada $p = 1 - q$.

### Mutabakat Aileleri Karşılaştırması

| Mutabakat Ailesi | Örnek Protokol | Hata Eşiği | Kesinlik (Finality) | Mesaj Karmaşıklığı | Ölçek / Enerji Profili |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **PoW (Nakamoto)** | Bitcoin | $< \%50$ hash gücü | Olasılıksal (6 onay $\approx 1$ sa) | $O(n)$ (gossip) | Düşük TPS, çok yüksek enerji |
| **PoS + Hibrit BFT** | Ethereum (Gasper) | $< 1/3$ stake (safety) | Ekonomik kesinlik ($\sim 13$ dk) | $O(n)$ (toplanmış imza) | Orta TPS, düşük enerji |
| **Klasik BFT** | Tendermint / HotStuff | $< 1/3$ oy ağırlığı | Anlık deterministik | $O(n^2)$ – $O(n)$ | Yüksek TPS, sınırlı doğrulayıcı |
| **ZK / Optimistic Rollup** | Katman-2 (L2) ağlar | L1 mirası + 1 dürüst kanıtlayıcı | Kriptografik / süreye bağlı | L1'e sıkıştırılmış veri | Çok yüksek TPS, düşük ücret |

---

## 3. Kavramsal İşlem ve Mutabakat Yaşam Döngüsü

```mermaid
flowchart LR
    A["Anahtar & İmza (ECDSA/Ed25519)"] --> B["P2P Mempool Yayını"]
    B --> C["Blok Önerisi & Merkle Kökü"]
    C --> D["Mutabakat Doğrulaması (PoW / PoS / BFT)"]
    D --> E["Durum Geçişi & Finality"]
    E -->|"Ekonomik Teşvik & Denetim"| A
```

---

## 4. Adım Adım Çözümlü Örnek: Merkle İspatı, BFT Quorumu ve Çifte Harcama Riski

**Problem:** Yeni tasarlanan bir konsorsiyum ve halka açık hibrit ağda şu üç mühendislik sorusu yanıtlanacaktır:
1. Bir blokta $N = 4\,096$ işlem yer almaktadır ve her SHA-256 özeti $32\,\mathrm{bayt}$'tır. Hafif bir istemcinin tek bir işlemi doğrulaması için gereken Merkle ispatı boyutu kaç bayttır ve tam blok verisine göre tasarruf oranı nedir?
2. Ağın $f = 5$ Bizans (kötü niyetli) doğrulayıcıya karşı güvenliğini koruması için gereken minimum doğrulayıcı sayısı nedir?
3. Eşdeğer bir PoW yan zincirinde bir saldırgan toplam hash gücünün $q = 0.20$ ($\%20$) kısmına sahipse, $z = 6$ onay sonrası basit $(q/p)^z$ kumarbazın iflası (Gambler's Ruin) yaklaşımıyla yakalama olasılığı yaklaşık kaçtır?

**Adım 1 — Merkle İspatı Boyutu:**
İkili ağacın derinliği $h = \log_2(4\,096) = 12$ düzeydir. Bir işlemin Merkle köküne kadar doğrulanması için her düzeyde yalnızca tek bir kardeş özet düğümü gerekir:
$$\text{İspat Boyutu} = 12 \times 32\,\mathrm{bayt} = 384\,\mathrm{bayt}$$
Ortalama her işlem $250\,\mathrm{bayt}$ olsaydı tam blok gövdesi $4\,096 \times 250 = 1\,024\,000\,\mathrm{bayt} \approx 1\,\mathrm{MB}$ olurdu. Merkle ispatıyla istemci yalnızca $384\,\mathrm{bayt}$ (yaklaşık $2\,666$ kat daha küçük veri) indirerek matematiksel içerme kanıtı elde eder.

**Adım 2 — Minimum BFT Doğrulayıcı Sayısı:**
Kısmen senkron BFT kuralı $n \ge 3f + 1$ uygulandığında:
$$n_{\min} = 3(5) + 1 = 16\ \text{doğrulayıcı}$$
Burada $2f + 1 = 11$ oyluk iki farklı quorumun kesişimi en az $11 + 11 - 16 = 6 > f$ düğüm içerir; bu nedenle kesişimde **her zaman en az bir dürüst düğüm** bulunur ve çelişkili iki blok aynı anda kesinleşemez.

**Adım 3 — PoW Yeniden Düzenleme (Reorg) Yaklaşımı:**
$q = 0.20$ ve $p = 1 - 0.20 = 0.80$ olduğuna göre oran $q/p = 0.25$'tir. $z = 6$ onay derinliği için alt sınır/basit yaklaşım:
$$P_{\mathrm{yaklaşık}} \approx \left(\frac{q}{p}\right)^z = (0.25)^6 = \frac{1}{4^6} = \frac{1}{4\,096} \approx 0.0244\%$$
(Not: Tam Satoshi Poisson formülü saldırganın $z$ blok boyunca şans eseri kısmen ilerlemesini de saydığından gerçek değer $q=0.20, z=6$ için biraz daha yüksektir, ancak yaklaşık $\%0.1$–$\%0.2$ mertebesinde hızla azalır.) Bu nedenle yüksek tutarlı transferlerde borsalar ve kurumlar onay derinliğini artırır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

### Yanılgı 1: "Blokzincirde her veri hem tamamen anonim hem tamamen değiştirilemezdir"
Bitcoin ve Ethereum gibi açık zincirler **anonim değil takma adlıdır (pseudonymous)**: tüm bakiye ve transfer grafiği herkese açıktır; kimlik eşleştirme (on-chain analytics) ve borsa KYC kayıtlarıyla adresler gerçek kişilere bağlanabilir. Benzer şekilde değiştirilemezlik (immutability) fiziksel bir yasa değil, ekonomik/toplumsal bir özelliktir; küçük ve düşük hash güçlü zincirlerde $\%51$ saldırılarıyla geçmiş bloklar yeniden yazılmıştır.

### Yanılgı 2: "Verinin blokzincire yazılması, o verinin 'doğru' olduğu anlamına gelir"
Kriptografi yalnızca verinin *kim tarafından imzalandığını* ve *yazıldıktan sonra değiştirilmediğini* kanıtlar; gerçek dünyadaki kaynağın dürüstlüğünü garanti etmez (**Oracle Problemi** — "garbage in, immutable garbage out"). Sıcaklık sensörü, fiyat akışı veya tapu kaydı dış dünyadan zincire taşınırken güvenilir ve merkeziyetsiz kahin (oracle) mekanizmaları gerektirir.

### Yanılgı 3: "Akıllı sözleşme açık kaynaksa mutlaka güvenlidir"
Kodun herkes tarafından okunabilir olması denetimi kolaylaştırır; ancak yeniden giriş (re-entrancy), tam sayı taşması, fiyat manipülasyonu ve erişim kontrolü zafiyetlerini kendiliğinden önlemez. Blokzincirde yazılım hataları çoğu zaman geri alınamaz doğrudan finansal kayıplarla sonuçlandığından savunma derinliği (bağımsız denetim, ödül avcılığı, durdurma devreleri) şarttır.

### Yanılgı 4: "Ölçeklenebilirlik, güvenlik ve merkeziyetsizlik aynı anda tek bir katmanda zahmetsizce sağlanır"
**Blokzincir Üçlemi (Trilemma)**, blok boyutunu ve hızını artırıp tam düğüm çalıştırmayı pahalılaştırmanın merkeziyetsizliği aşındırdığını hatırlatır. Modern mühendislik bu yüzden **modüler mimariye** (yürütmenin L2 rollup katmanına taşınıp uzlaşma ve veri erişilebilirliğinin L1'de tutulmasına) yönelmektedir.

---

## 6. Kademe 01 Uygulama ve Kendini Sınama Görevleri

1. **Kavram Haritası:** *Blokzincir ve Web3* için hash fonksiyonu, doğum günü sınırı, Merkle ağacı, açık/özel anahtar, UTXO/hesap modeli, BFT, $3f+1$, CAP teoremi, Trilemma, Oracle problemi, Rollup ve MEV kavramlarını neden-sonuç oklarıyla görselleştirin.
2. **İlk İlkeler Çözümlemesi:** SHA-256 yerine yalnızca $64$ bitlik bir özet fonksiyonu kullansaydık doğum günü çakışma maliyetinin kaç denemeye düşeceğini ve modern donanımlarla neden kırılabilir olacağını hesaplayın.
3. **Başlangıç Problemi:** $n = 13$ doğrulayıcılı bir Tendermint/BFT ağının en fazla kaç kötü niyetli düğümü ($f$) tolere edebileceğini ve $f = 5$ düğüm çevrimdışı kaldığında ağın neden durabileceğini (canlılık kaybı) açıklayın.
4. **Literatür Özeti:** Satoshi Nakamoto'nun 2008 tarihli Bitcoin makalesini okuyup 300 kelimelik eleştirel özet çıkarın; enerji tüketimi ve ölçeklenebilirlik sınırlarını kendi sözlerinizle değerlendirin.

---

## 7. Öz Değerlendirme Soruları

1. **SHA-256 için öngörüntü direnci $2^{256}$ iken çakışma direncinin neden $2^{128}$ mertebesinde olduğunu açıklayın.**  
   *İpucu:* Doğum günü paradoksu gereği sabit bir hedefe değil herhangi iki farklı girdinin aynı özeti üretmesine bakılır.
2. **$1\,048\,576$ ($2^{20}$) işlem içeren bir blokta Merkle içerme ispatı kaç adet kardeş özet düğümü gerektirir?**  
   *İpucu:* $\log_2(2^{20}) = 20$ adet ($20 \times 32 = 640\,\mathrm{bayt}$).
3. **Bir BFT ağında $f$ adet kötü niyetli düğüm için neden $2f+1$ değil de en az $3f+1$ toplam düğüm gerekir?**  
   *İpucu:* $f$ düğüm susarken kalan $n-f$ düğümün kendi içinde $f$ yalancıya rağmen iki quorumun kesişiminde dürüst düğüm kalmasını sağlamak gerekir.
4. **Oracle problemi nedir ve akıllı sözleşmelerde neden tek bir merkezi fiyat API'si kullanmak kritik risk oluşturur?**  
   *İpucu:* Tek hata noktası (SPOF) ve manipülasyon saldırısı; zincir dışından gelen verinin doğruluğu kriptografik olarak otomatik kanıtlanamaz.
5. **Katman-2 (L2) rollup mimarisi blokzincir üçlemini hangi iş bölümüyle hafifletir?**  
   *İpucu:* İşlem yürütmesini zincir dışına (off-chain) alıp nihai durum özetini ve ispatını yüksek güvenlikli L1 katmanında sabitleyerek.

---

## Kaynakça

- **S. Nakamoto** — *Bitcoin: A Peer-to-Peer Electronic Cash System* (2008): İzinsiz dağıtık defter ve çifte harcama çözümünün kurucu belgesi.
- **A. Narayanan, J. Bonneau, E. Felten, A. Miller & S. Goldfeder** — *Bitcoin and Cryptocurrency Technologies* (Princeton University Press, 2016): Kriptografi, mutabakat ve oyun kuramının temel ders kitabı.
- **A. M. Antonopoulos & G. Wood** — *Mastering Ethereum* (O'Reilly, 2018): EVM, akıllı sözleşmeler ve güvenlik pratikleri.
- **L. Lamport, R. Shostak & M. Pease** — *The Byzantine Generals Problem* (ACM TOPLAS, 1982): Bizans hata toleransının biçimsel ispatı.
- **M. Kleppmann** — *Designing Data-Intensive Applications* (O'Reilly, 2017): Dağıtık sistemler, CAP teoremi ve tutarlılık modelleri.
