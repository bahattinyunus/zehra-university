[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Mühendislik Ortak Dersleri: Temel Aksiyomlar ve Kuramsal Giriş
### *Mühendislik Ortak Dersleri · Kademe 01 Ders ve Uygulama Modülü*

> *“Disiplinler ayrılır, araçlar değişir; fakat diferansiyel değişim, boyutsal tutarlılık, korunum yasaları ve belirsizlik analizi tüm mühendislik dallarının ortak anadilidir.”*

Bu modül, hangi uzmanlık dalında (makine, elektrik, inşaat, kimya, bilgisayar, havacılık veya biyomedikal) olursa olsun her mühendisin taşıması gereken **ortak matematiksel ve fiziksel temel aksiyomları** bir araya getirir. Gerçek dünyadaki problemler "türev sorusu" ya da "integral sorusu" etiketleriyle gelmez; mühendis önce fiziksel gerçekliği bir **diferansiyel/cebir modeline** dönüştürür, **boyutsal analizle** tutarlılığını sınar, **Fermi kestirimiyle** büyüklük mertebesini denetler ve sayısal ya da analitik çözümünün **hata payını** raporlar.

---

## 1. Epistemik Çekirdek İlkeler

- **Değişim ve Birikim Dili (Kalkülüs):** Türev anlık değişim hızını (ivme, ısı akısı, akım, gerilme gradyanı), integral ise zaman veya uzay üzerindeki toplam birikimi (yol, iş, enerji, toplam kütle, olasılık) ifade eder. Birçok fizik yasası bu iki işlemin dengesi olan **adi ve kısmi diferansiyel denklemlerle** (ODE/PDE) yazılır.
- **Boyutsal Homojenlik Aksiyomu:** Fiziksel olarak anlamlı her denklemde eşitliğin sağ ve sol taraflarının, ayrıca toplanan/çıkarılan her terimin **SI temel birimleri ($M, L, T, I, \Theta, N, J$)** birebir aynı olmak zorundadır. Tek bir birim uyuşmazlığı, geri kalan tüm hesabı geçersiz kılar.
- **Büyüklük Mertebesi (Fermi) ve Hata Bilinci:** Bilgisayar simülasyonuna ya da hesap makinesine güvenmeden önce sonucun $10\;\text{W}$ mı yoksa $10\;\text{MW}$ mı çıkacağını zihinsel olarak kestirebilmek, mühendisin en güçlü felaket önleme refleksidir.

<!-- uaos:gorsel -->
![Kalkülüs](../../../assets/lessons/calculus.webp)

> **🔎 Kavram Odağı · Kalkülüs** — Başlangıçta sonsuz küçük hesap veya "sonsuz küçüklerin hesabı" olarak adlandırılan kalkülüs, geometrinin şekillerle çalışması ve cebrin aritmetik işlemlerin genellemelerinin incelenmesi gibi, kalkülüs sürekli değişimin matematiksel çalışmasıdır. Kalkülüsün diferansiyel kalkülüs ve integral olmak üzere iki ana dalı vardır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Kalk%C3%BCl%C3%BCs)
>
> *Görsel: Leonid 2 · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Riemann_sqrt.svg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### 2.1. Evrensel Korunum Denklemi (Kontrol Hacmi)

Kütle, doğrusal momentum, açısal momentum, elektrik yükü veya enerji ($Q$) için herhangi bir kontrol hacminde temel muhasebe yasası özdeştir:

$$\frac{dQ_{\text{sistem}}}{dt} = \dot{Q}_{\text{giriş}} - \dot{Q}_{\text{çıkış}} + \dot{Q}_{\text{üretim}} - \dot{Q}_{\text{tüketim}}$$

Birinci dereceden pek çok mühendislik sistemi (RC devre devrimi, Newton soğuma yasası, tank boşalması, kimyasal bozunma) bu denklemden doğarak aynı üstel çözümü paylaşır:

$$\tau \frac{dy}{dt} + y = y_\infty \implies y(t) = y_\infty + (y_0 - y_\infty) e^{-t/\tau}$$

Burada $\tau$ **zaman sabitidir**; $t = \tau$ anında değişimin `%63,2`'si, $t = 5\tau$ anında ise `%99,3`'ü tamamlanır.

### 2.2. Buckingham $\Pi$ Teoremi (Boyutsal Analiz)

$n$ fiziksel değişkenin ve $k$ bağımsız temel boyutun (ör. $M, L, T$) yer aldığı bir fiziksel ilişki, yalnızca **$p = n - k$ adet boyutsuz $\Pi$ grubuyla** ifade edilebilir:

$$f(q_1, q_2, \dots, q_n) = 0 \iff \Phi(\Pi_1, \Pi_2, \dots, \Pi_{n-k}) = 0$$

Örneğin akışkanlar mekaniğindeki **Reynolds sayısı ($Re = \rho V L / \mu$)**, ısı transferindeki **Nusselt ($Nu$)** ve **Prandtl ($Pr$)** sayıları bu teorem sayesinde laboratuvar modelinden gerçek ölçekli tesise geçmeyi mümkün kılar.

### 2.3. Doğrusallaştırma ve Taylor Yaklaşımı

Düzgün bir $f(x)$ fonksiyonu bir $x_0$ çalışma noktası etrafında **Taylor serisi** ile yaklaştırılabilir; bu, hem sayısal türev/integralin hem de doğrusal olmayan mühendislik sistemlerinin kontrol teorisi için doğrusallaştırılmasının temelidir:

$$f(x) \approx f(x_0) + f'(x_0)(x - x_0) + \frac{f''(x_0)}{2!}(x - x_0)^2 + \mathcal{O}\big((x - x_0)^3\big)$$

### 2.4. Disiplinler Arası Birinci Derece Sistem Analojisi Tablosu

| Mühendislik Alanı | Potansiyel / Sürücü | Akış / Değişim | Direnç / Kapasitans | Zaman Sabiti ($\tau$) |
| :--- | :--- | :--- | :--- | :---: |
| **Elektrik (RC Devresi)** | Gerilim ($V$) | Akım ($I$) | $R$, $C$ | $R \cdot C$ |
| **Termal (Toplu Kapasitans)** | Sıcaklık farkı ($\Delta T$) | Isı hızı ($\dot{Q}$) | $1/(hA)$, $m c_p$ | $m c_p / (hA)$ |
| **Mekanik (Yay–Sönümleyici)** | Kuvvet ($F$) | Hız ($v$) | $c$, $1/k$ | $c / k$ |
| **Hidrolik / Proses** | Yükseklik ($H$) | Hacimsel debi ($Q$) | $R_h$, $A_{\text{tank}}$ | $R_h \cdot A_{\text{tank}}$ |

---

## 3. Evrensel Mühendislik Modelleme ve Doğrulama Akışı

```mermaid
flowchart LR
    A["Fiziksel Problem & Varsayımlar"] --> B["Kontrol Hacmi & Matematiksel Model (ODE/Lineer)"]
    B --> C["Boyutsal Analiz & Fermi Kestirimi"]
    C --> D["Analitik / Sayısal Çözüm (Python / MATLAB)"]
    D --> E["Duyarlılık, Hata & Sınır Durum Kontrolü"]
    E -->|"Model Kalibrasyonu"| B
```

---

## 4. Adım Adım Çözümlü Örnek: Ortak Zaman Sabiti ve Hata Yayılımı

**Problem (İki Parçalı):**
1. **Bölüm A (Evrensel 1. Derece Sistem — Soğuma / RC Analojisi):** Başlangıç sıcaklığı $T_0 = 90^\circ\text{C}$ olan metal bir sensör gövdesi $T_\infty = 20^\circ\text{C}$ ortamına bırakılmıştır. Kütlesi $m = 0{,}20\;\text{kg}$, özgül ısısı $c_p = 450\;\text{J/(kg}\cdot\text{K)}$, yüzey alanı $A = 0{,}015\;\text{m}^2$ ve taşınım katsayısı $h = 40\;\text{W/(m}^2\cdot\text{K)}$ olduğuna göre; (i) termal zaman sabitini ($\tau$), (ii) $t = 300\;\text{s}$ sonra sensör sıcaklığını ve (iii) sistemin denge sıcaklığının `%1` içine girmesi için gereken yaklaşık süreyi bulunuz.
2. **Bölüm B (Belirsizlik / Hata Yayılımı):** Bir elektrik devresinde güç $P = I^2 R$ bağıntısıyla hesaplanmaktadır. Akım $I = 2{,}00 \pm 0{,}04\;\text{A}$ ve direnç $R = 10{,}0 \pm 0{,}2\;\Omega$ olarak ölçüldüğüne göre $P$'nin değerini ve bağıl/mutlak standart belirsizliğini hesaplayınız.

**Çözüm:**

1. **Bölüm A (i) — Termal Zaman Sabiti ($\tau$):**
   $$\tau = \frac{m c_p}{h A} = \frac{0{,}20 \times 450}{40 \times 0{,}015} = \frac{90}{0{,}60} = \mathbf{150\;\text{s}}$$
   *Birim Kontrolü:* $[\text{kg}\cdot\text{J/(kg}\cdot\text{K)}] / [\text{W/(m}^2\cdot\text{K)}\cdot\text{m}^2] = [\text{J/K}] / [(\text{J/s})/\text{K}] = \text{s}$. Tam tutarlılık!

2. **Bölüm A (ii) — $t = 300\;\text{s}$ ($= 2\tau$) Sonra Sıcaklık:**
   $$T(300) = 20 + (90 - 20) e^{-300/150} = 20 + 70 \cdot e^{-2} = 20 + 70 \times 0{,}1353 \approx \mathbf{29{,}47^\circ\text{C}}$$

3. **Bölüm A (iii) — Yerleşme Süresi (`%99`):**
   $t \approx 4{,}6\tau \text{ ila } 5\tau \approx 750\;\text{s}\;(12{,}5\;\text{dk})$. (İster bir RC kondansatör ister sıcak bir sensör olsun, `5τ` kuralı evrenseldir!)

4. **Bölüm B — Güç Belirsizlik Yayılımı:**
   Nominal değer: $P = I^2 R = 2{,}00^2 \times 10{,}0 = \mathbf{40{,}0\;\text{W}}$.
   Bağımsız rastgele hatalar için bağıl belirsizlik:
   $$\frac{\delta P}{P} = \sqrt{\left(2 \frac{\delta I}{I}\right)^2 + \left(1 \frac{\delta R}{R}\right)^2}$$
   Burada $\delta I / I = 0{,}04 / 2{,}00 = 0{,}02\;(\%2)$ ve $\delta R / R = 0{,}2 / 10{,}0 = 0{,}02\;(\%2)$ olduğundan:
   $$\frac{\delta P}{P} = \sqrt{(2 \times 0{,}02)^2 + (0{,}02)^2} = \sqrt{0{,}0016 + 0{,}0004} = \sqrt{0{,}0020} \approx 0{,}0447\;(\%4{,}47)$$
   $$\delta P = 40{,}0 \times 0{,}0447 \approx \mathbf{1{,}79\;\text{W}} \implies P = 40{,}0 \pm 1{,}8\;\text{W}$$
   *Mühendislik Yorumu:* $I^2$ üssü nedeniyle akımdaki yüzde 2'lik hata güce dirençteki yüzde 2'lik hatadan **iki kat güçlü** (varyans olarak 4 kat büyük!) etki etmiştir. Bu bilgi deney bütçesini doğru sensöre yönlendirmeyi sağlar.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Yanılgı:** *"Hesap makinesi veya Python çıktısı 10 ondalık basamak verdiğinde mühendislik cevabım o kadar hassastır."*
   **Gerçek:** Çıktı, yalnızca **en belirsiz girdinin anlamlı basamak (significant figures)** sayısı kadar güvenilirdir. `10 ± 0,2 Ω` ölçümüyle elde edilen sonucu `40,12847362 W` olarak raporlamak bilimsel yanıltıcılıktır.

2. **Yanılgı:** *"Sayısal benzetim (FEA / CFD / simülasyon) yazılımı çalıştığı sürece ürettiği renkli grafik doğrudur."*
   **Gerçek:** *"Çöp girerse çöp çıkar" (GIGO).* Yanlış sınır koşulu, yetersiz ağ (mesh) sıklığı veya fiziksel olmayan malzeme parametresi son derece inandırıcı ama tamamen yanlış sonuçlar üretir. Simülasyon mutlaka **analitik limit durumlar** ve **ağ bağımsızlık testi** ile doğrulanmalıdır.

3. **Yanılgı:** *"İki değişken arasındaki yüksek korelasyon ($r > 0{,}9$), doğrudan nedensellik kanıtıdır."*
   **Gerçek:** Korelasyon ortak bir üçüncü değişkenden (confounding variable) veya tesadüften doğabilir. Mühendislikte nedensellik ancak kontrollü deney, fiziksel mekanizma ve müdahale testiyle kurulur.

4. **Yanılgı:** *"Mühendislik yalnızca teknik doğruluktan ibarettir; etik ve maliyet mühendisin sorumluluğu dışındadır."*
   **Gerçek:** Güvenlik faktörü, kamu sağlığı, gizlilik ve çevresel etki, teknik formüllerin *içindeki* tasarım kısıtlarıdır.

---

## 6. Öz Değerlendirme Soruları

1. **Soru:** Bir denklemde $x = x_0 + v_0 t + \frac{1}{2} a t^3$ şeklinde bir yazım hatası olduğunu yalnızca **boyutsal analizle** nasıl anında tespit edersiniz?
   *İpucu:* Üçüncü terimin ($[L/T^2] \cdot [T^3] = [L \cdot T]$) uzunluk boyutu vermediğini gösterin.

2. **Soru:** Çapı $d$ olan bir silindirin hacmi $V = \frac{\pi}{4} d^2 h$ ile hesaplanırken, çap ölçümündeki $\%3$ hata ile yükseklik ölçümündeki $\%3$ hatadan hangisi hacim belirsizliğini daha çok büyütür?
   *İpucu:* Çapın kuvvet üssü (2) ile yüksekliğin kuvvet üssünü (1) karşılaştırın.

3. **Soru:** Taylor yaklaşımında $\sin(x) \approx x$ kabulü küçük açılarda ($x = 0{,}1\;\text{rad} \approx 5{,}7^\circ$) ne kadar bağıl hata üretir?
   *İpucu:* $\sin(0{,}1) \approx 0{,}099833$ değerini $0{,}1$ ile kıyaslayın (bir sonraki terim $-x^3/6$).

4. **Soru:** Ağırlıklı olarak bilgisayar üzerinde doğrusal denklem sistemi ($A\mathbf{x} = \mathbf{b}$) çözerken yüksek **koşul sayısına (condition number $\kappa(A) \gg 1$)** sahip bir matris ne tür bir tehlike haber verir?
   *İpucu:* $\mathbf{b}$ ölçüm verisindeki çok küçük bir gürültünün çözüm $\mathbf{x}$ içinde dev salınımlara yol açacağını açıklayın.

5. **Soru:** **Fermi Kestirimi:** Bir büyükşehirde yaklaşık 4 milyon araç varsa ve ortalama bir araç yılda 15.000 km yol yapıyorsa, kaba bir yaklaşımla yılda kaç milyar litre akaryakıt tüketildiğini kestiriniz?
   *İpucu:* Ortalama tüketimi `7–8 L / 100 km` varsayıp çarparak mertebeyi ($10^9$ L) doğrulayın.

---

## Kaynakça

- **Erwin Kreyszig** — *Advanced Engineering Mathematics*, Wiley.
- **Gilbert Strang** — *Introduction to Linear Algebra*, Wellesley-Cambridge Press.
- **Steven C. Chapra & Raymond P. Canale** — *Numerical Methods for Engineers*, McGraw-Hill.
- **John R. Taylor** — *An Introduction to Error Analysis*, University Science Books.
- **Sanjoy Mahajan** — *Street-Fighting Mathematics*, MIT Press.
