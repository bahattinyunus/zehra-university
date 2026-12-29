[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Merkeziyetsiz Finans (DeFi): Temel Aksiyomlar ve Kuramsal Giriş
### *Merkeziyetsiz Finans (DeFi) · Kademe 01 Ders ve Uygulama Modülü*

> *“İyi iktisatçı yalnızca bir politikanın görünen etkilerini değil, görünmeyen uzun dönem sonuçlarını da okur.” — **Frédéric Bastiat***

Bu modül, **Merkeziyetsiz Finans (DeFi)** disiplinini ayakta tutan temel iktisadi, kriptografik ve matematiksel aksiyomları tanıtır. Kademe 02–04 arasındaki tüm otomatik piyasa yapıcılar (AMM), teminatlı borç verme protokolleri, akıllı sözleşme denetimi ve zincir üstü risk yönetimi dersleri bu aksiyomatik zemin üzerine inşa edilir.

### Tarihsel ve Kavramsal Çerçeve

Merkeziyetsiz finansın kavramsal kökeni, 2008 küresel finansal krizi sonrasında merkezi aracılara duyulan güven sorgulamasına ve 2009'da Bitcoin ağının merkezi bir takas odası olmaksızın çifte harcama sorununu çözmesine dayanır. 2015'te Ethereum'un Turing-tam akıllı sözleşmeleri yaygınlaştırması ve 2018–2020 döneminde sabit çarpımlı otomatik piyasa yapıcılar (Uniswap), aşırı teminatlı borç verme havuzları (MakerDAO, Aave, Compound) ile algoritmik stablecoin deneylerinin ortaya çıkması, klasik finansal ilkel araçların (**takas, borç verme, türev, sigorta, varlık yönetimi**) izin gerektirmeyen (*permissionless*) ve birleştirilebilir (*composable*) yazılım protokolleri olarak yeniden inşa edilmesini sağladı.

DeFi bir aracı kurumu ortadan kaldırırken riski yok etmez; **karşı taraf ve saklama riskini**, **akıllı sözleşme güvenlik riski, kâhin (oracle) manipülasyonu, likidite sıkışması, yönetişim ele geçirme ve düzenleyici belirsizlik** gibi yeni risk biçimlerine dönüştürür. Bu nedenle DeFi analizi, yüksek nominal yıllık getiri oranlarını (APY) değil, bu getirinin hangi gerçek nakit akışından üretildiğini ve hangi kuyruk risklerini taşıdığını soğukkanlılıkla ayrıştırmayı gerektirir.

---

## 1. Epistemik Çekirdek İlkeler

- **Teşvikler ve Fırsat Maliyeti:** Her protokol mekanizmasını rasyonel kullanıcıların, likidite sağlayıcılarının (LP), arbitrajcıların ve çıkarılabilir değer (MEV) arayıcılarının tepkisel teşvikleriyle analiz etmek.
- **Gerçek Getiri ve Nakit Akışı Gerçekçiliği:** Token enflasyonuyla sübvanse edilen nominal getiri (emisyon) ile gerçek protokol ücreti / borçlanma faizi gelirini ve geçici kayıp (*impermanent loss*) etkisini birbirinden ayırmak.
- **Nedensel Çıkarım ve Zincir Üstü Şeffaflık:** TVL (kilitli toplam değer) şişirmesini organik hacimden ayırmak; zincir üstü veriler ve ekonometrik yöntemlerle gerçek benimsenmeyi ölçmek.
- **Kod Güvenliği ve Ekonomik Değişmezler (*Invariants*):** Akıllı sözleşmelerin yalnızca sözdizimsel olarak hatasız olmasını değil, aşırı piyasa oynaklığı ve flaş kredi (*flash loan*) saldırıları altında da teminat yeterliliğini korumasını denetlemek.

<!-- uaos:gorsel -->
![Akıllı sözleşme](../../../assets/lessons/smart_contract.webp)

> **🔎 Kavram Odağı · Akıllı sözleşme** — Akıllı sözleşmeler (İngilizce: Smart contract) anonim taraflar arasındaki işlemleri ve anlaşmaları güvenilir ve tutarlı bir şekilde yürütülebilen, geriye dönük değişimin mümkün olmadığı bilgisayar programlarıdır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Ak%C4%B1ll%C4%B1_s%C3%B6zle%C5%9Fme)
>
> *Görsel: Davidstankiewicz · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Blockchain_Illustration_4.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Biçimsel Aksiyomlar

### Net Bugünkü Değer (NPV) ve Fisher Denklemi
Protokol token değerlemesi, ücret gelirleri ve zaman değeri klasik finans yasalarına uyar:

$$\mathrm{NPV} = \sum_{t=0}^{T} \frac{CF_t}{(1+r)^t}, \qquad 1 + i = (1 + r)(1 + \pi^e)$$

Burada $\pi^e$, bir tokenın dolaşımdaki arz genişlemesi (**emisyon enflasyonu**) gibi düşünüldüğünde, nominal %40 APY vadeden bir havuzun token arzı yılda %50 genişliyorsa reel getiri **negatiftir**.

### Sabit Çarpımlı Otomatik Piyasa Yapıcı (CPMM / AMM)
Emir defteri yerine iki varlık ($x, y$) rezervinden oluşan bir likidite havuzunun temel değişmezi (ücretler hariç):

$$x \cdot y = k \implies p = \frac{y}{x}$$

Burada $k$ havuz değişmezini ve $p$ marjinal spot fiyatı gösterir. Bir yatırımcının fiyatı $k_{\text{oran}} = P_1 / P_0$ kat değiştiğinde yalnızca tutup beklemeye (*HODL*) kıyasla yaşadığı **Geçici Kayıp (Impermanent Loss, IL)**:

$$\mathrm{IL}(k_{\text{oran}}) = \frac{2\sqrt{k_{\text{oran}}}}{1 + k_{\text{oran}}} - 1$$

### Teminatlandırma Oranı (CR) ve Tasfiye Eşiği
Kripto varlıkların yüksek oynaklığı nedeniyle izin gerektirmeyen borçlanma protokolleri **aşırı teminatlandırma** kullanır:

$$\mathrm{CR} = \frac{\text{Teminat Değeri}}{\text{Borç Değeri}} \ge \mathrm{CR}_{\min} \quad (\text{ör. } 125\%\text{–}150\%)$$

Fiyat düşüşüyle $\mathrm{CR} < \mathrm{CR}_{\min}$ olduğunda bağımsız tasfiyeciler (*liquidators*) borcu kapatıp teminatı indirimli olarak devralır.

| DeFi İlkel Bileşeni | Klasik Finans Karşılığı | Temel Matematiksel / Mekanizma Kuralı | Başlıca Risk Faktörü |
| :--- | :--- | :--- | :--- |
| **DEX / AMM** | Spot borsa ve piyasa yapıcı | $x\cdot y = k$ (veya yoğunlaştırılmış likidite) | Geçici kayıp (IL), MEV/sandviç saldırısı |
| **Borç Verme Havuzu** | Para piyasası / banka kredisi | Dinamik faiz eğrisi, $\mathrm{CR} \ge \mathrm{CR}_{\min}$ | Oracle manipülasyonu, kötü borç birikimi |
| **Teminatlı Stablecoin** | Para kurulu / rezerv destekli varlık | $1$ birim borca $>1$ birim likit teminat | De-peg, tasfiye tıkanması (*gas spike*) |
| **Zincir Üstü Türevler** | Vadeli işlem ve opsiyon piyasası | Sürekli fonlama oranı (*funding rate*) | Kaldıraçlı zincirleme tasfiye |

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["Ekonomik / Finansal Soru"] --> B["Kuramsal Model & Veri"]
    B --> C["Tablo / Ekonometrik Analiz"]
    C --> D["Senaryo & Duyarlılık Testi"]
    D --> E["Risk-Ayarlı Karar Önerisi"]
    E -->|"Performans İzleme"| A
```

---

## 4. Adım Adım Çözümlü Örnek ve AMM / Tasfiye Atölyesi

**Problem:** İki parçalı bir zincir üstü risk analizi yapınız:
1. Bir sabit çarpımlı AMM havuzunda başlangıçta $x_0 = 100\ \text{ETH}$ ve $y_0 = 200.000\ \text{USDC}$ bulunmaktadır (başlangıç fiyatı $P_0 = 2.000\ \text{USDC/ETH}$). Ücretler ihmal edilerek bir yatırımcı havuza $10.000\ \text{USDC}$ karşılığı ETH satmak (yani havuzdan ETH çekmek) istemektedir. Yatırımcının alacağı ETH miktarını ve **fiyat kaymasını (*slippage*)** hesaplayınız.
2. Ardından piyasa fiyatı $P_1 = 8.000\ \text{USDC/ETH}$'ye ($k_{\text{oran}} = 4$) yükselirse likidite sağlayıcının yaşayacağı **geçici kayıp (IL)** yüzdesini bulunuz.

**Adım 1 — Havuz Değişmezi ve Takas Hesabı:**
- Havuz değişmezi: $k = x_0 \cdot y_0 = 100 \times 200\,000 = 2 \times 10^7$
- Havuza $10.000\ \text{USDC}$ eklendiğinde yeni USDC rezervi: $y' = 210\,000\ \text{USDC}$
- Yeni ETH rezervi:
  $$x' = \frac{k}{y'} = \frac{20\,000\,000}{210\,000} \approx 95.238\ \text{ETH}$$
- Yatırımcının aldığı ETH: $\Delta x = 100 - 95.238 = \mathbf{4.762\ \text{ETH}}$
- Efektif işlem fiyatı: $P_{\text{efektif}} = 10\,000 / 4.762 \approx 2\,100\ \text{USDC/ETH}$
- **Fiyat kayması (*slippage*):** $(2\,100 - 2\,000) / 2\,000 = \mathbf{+5.0\%}$

**Adım 2 — Fiyat 4 Katına Çıktığında Geçici Kayıp (IL):**

$$\mathrm{IL}(4) = \frac{2\sqrt{4}}{1 + 4} - 1 = \frac{4}{5} - 1 = -0.20 = \mathbf{-20.0\%}$$

**Adım 3 — Mühendislik ve İktisadi Yorum:**
Bir havuzun toplam büyüklüğüne göre %5'lik bir takas dahi %5 fiyat kayması üretmiştir. Ayrıca fiyat 4 katına çıktığında LP pozisyonunun değeri, aynı varlıkları cüzdanda tutmaya göre %20 daha düşüktür; bu kayıp yalnızca kazanılan **işlem ücretlerinin %20 farkı aşması** halinde telafi edilebilir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Yüksek APY = Yüksek Zenginleşme” Yanılgısı:** %500 APY çoğunlukla piyasaya hızla basılan düşük likiditeli ödül tokenlarından gelir. Fisher denklemi gereği emisyon enflasyonu nominal getiriyi aştığında yatırımcı reel değer kaybeder.
2. **“Merkeziyetsiz = Tamamen Güvenli ve Değiştirilemez” Yanılgısı:** Birçok DeFi protokolü birkaç kişinin çoklu imza (*multisig*) anahtarıyla yükseltilebilir vekil (*proxy*) sözleşmeler kullanır; yönetişim saldırısı ve anahtar ele geçirme gerçek risklerdir.
3. **“Denetim (Audit) = Sıfır Hata Garantisi” Yanılgısı:** Akıllı sözleşme denetimleri bilinen kod hatalarını azaltır ancak karmaşık ekonomik mantık açıklarını, flaş kredi manipülasyonlarını veya zincir dışı oracle kesintilerini tamamen engelleyemez.
4. **“Geçici Kayıp Sadece Fiyat Düşünce Olur” Yanılgısı:** IL formülü $k_{\text{oran}}$ hem arttığında hem düştüğünde (ör. $4$ ve $1/4$ için aynı **%20**) negatiftir; tek belirleyici, başlangıç fiyatına kıyasla göreli uzaklaşmadır.

---

## 6. Öz Değerlendirme Soruları

1. Bir AMM havuzunda fiyat yarıya indiğinde ($k_{\text{oran}} = 0.5$) ve iki katına çıktığında ($k_{\text{oran}} = 2$) geçici kayıp oranı neden aynı çıkar?
   *İpucu: $\mathrm{IL}(1/k)$ ifadesini sadeleştirerek $\mathrm{IL}(k)$ ile eşitliğini gösteriniz.*
2. Yukarıdaki havuz örneğinde $10.000\ \text{USDC}$ yerine $50.000\ \text{USDC}$ takas edilseydi efektif fiyat ve slippage nasıl değişirdi?
   *İpucu: $y' = 250\,000$ üzerinden yeni $x'$ ve $\Delta x$ değerlerini hesaplayınız.*
3. Borç verme protokollerinde neden spot AMM fiyatı yerine zaman ağırlıklı ortalama fiyat (TWAP) veya merkeziyetsiz oracle ağları kullanılır?
   *İpucu: Tek blokluk flaş kredi (*flash loan*) ile spot havuzun manipüle edilmesini açıklayınız.*
4. Bir likidite sağlayıcının pozisyonu için “yıllıklandırılmış ücret geliri” hangi koşulda geçici kaybı pozitif biçimde dengeler?
   *İpucu: Oynaklığın ortalama etrafında dönmesi vs. tek yönlü trend davranışını karşılaştırınız.*
5. DeFi protokollerinde “TVL” (kilitli toplam değer) neden tek başına sağlıklı büyüme metriği değildir?
   *İpucu: Çift sayım (*rehypothecation*), token fiyat etkisi ve teşvikle kiralanan likiditeyi tartışınız.*

---

## 7. Kademe 01 Uygulama Görevleri

1. **Kavram Haritası:** *Merkeziyetsiz Finans (DeFi)* için en az 12 temel kavramı (AMM, $x\cdot y=k$, geçici kayıp, slippage, CR, tasfiye, oracle, flash loan, MEV, Fisher/emisyon enflasyonu, TVL, multisig) neden-sonuç oklarıyla görselleştirin.
2. **Duyarlılık Tablosu:** $k_{\text{oran}} = 0.25, 0.50, 1.00, 1.50, 2.00, 4.00$ için geçici kayıp yüzdelerini hesaplayıp simetrik yapıyı yorumlayın.
3. **Tasfiye Senaryosu:** $10.000\ \text{USD}$ değerinde ETH teminatla $6.000\ \text{USDC}$ borç alan bir kullanıcının $\mathrm{CR}_{\min} = 130\%$ ise fiyat yüzde kaç düşerse tasfiyeye gireceğini hesaplayın.
4. **Eleştirel Literatür Özeti:** Kaynakçadaki eserlerden birinin ilgili bölümünü veya özgün Uniswap v2/v3 teknik incelemesini 300 kelimeyle özetleyin.

---

## Kaynakça

- **G. N. Mankiw** — *Principles of Economics*, Cengage.
- **R. A. Brealey, S. C. Myers & F. Allen** — *Principles of Corporate Finance*, McGraw Hill.
- **J. M. Wooldridge** — *Introductory Econometrics*, Cengage.
- **J. C. Hull** — *Options, Futures, and Other Derivatives*, Pearson.
- **F. Schär** — *Decentralized Finance: On Blockchain- and Smart Contract-Based Financial Markets*, Federal Reserve Bank of St. Louis Review (2021).
- **A. M. Antonopoulos & G. Wood** — *Mastering Ethereum*, O'Reilly.
