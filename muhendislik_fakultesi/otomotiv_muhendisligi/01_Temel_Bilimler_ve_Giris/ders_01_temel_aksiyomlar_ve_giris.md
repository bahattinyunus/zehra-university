[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Otomotiv Mühendisliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Otomotiv Mühendisliği · Kademe 01 Ders ve Uygulama Modülü*

> *“Bir otomobilin tüm mühendislik sırrı, dört avuç içi büyüklüğündeki lastik temas iziyle yol arasındaki kuvveti en verimli, en güvenli ve en öngörülebilir biçimde yönetmektir.”*

Bu modül, **Otomotiv Mühendisliği** disiplinini ayakta tutan boylamsal taşıt dinamiği, güç aktarma organları (içten yanmalı ve elektrikli tahrik), frenleme ve ağırlık transferi, lastik–yol teması ve süspansiyon titreşim aksiyomlarını sunar. Çağdaş bir taşıt; termodinamik, akışkanlar mekaniği (aerodinamik), malzeme hafifletme, batarya elektrokimyası, gömülü kontrol (ABS/ESC/ADAS) ve çarpışma güvenliğinin (crashworthiness) aynı şasi üzerinde bütünleştirildiği yüksek karmaşıklıklı bir mekatronik sistemdir. Kademe 02–04 arasındaki tüm motor/batarya, şasi dinamiği ve otonom sürüş dersleri bu aksiyomatik temele dayanır.

---

## 1. Epistemik Çekirdek İlkeler

- **Direnç Kuvvetleri ve Enerji Korunumu:** Taşıtı ileri iten tekerlek çekiş kuvveti, her an yuvarlanma direnci, aerodinamik sürükleme, yokuş direnci ve ivmelenme (atalet) direnciyle dengelenir. Şehir içi çevrimde rejeneratif frenleme yoksa hızlanmaya harcanan kinetik enerji doğrudan fren disklerinde ısıya dönüşüp kaybolur.
- **Lastik–Yol Temas Sınırı (Sürtünme Elipsi):** Bir aracın hızlanma, frenleme veya viraj alma kabiliyeti motor gücü ya da fren kaliperi boyutundan önce, lastik ile zemin arasındaki maksimum sürtünme kuvveti ($\mu F_z$) tarafından sınırlanır. Boylamsal ve yanal kuvvetler aynı sürtünme bütçesini paylaşır.
- **Aktif ve Pasif Güvenlik Entegrasyonu:** Pasif güvenlik (burulma/ezilme bölgeleri, emniyet kemeri, hava yastığı) çarpışma anındaki enerjiyi kontrollü sönümlerken; aktif güvenlik (ABS, ESP, AEB) sürücü ve lastik sınırlarının aşılmasını çarpışma *öncesinde* önler.

<!-- uaos:gorsel -->
![Otomobil](../../../assets/lessons/car.webp)

> **🔎 Kavram Odağı · Otomobil** — Otomobil, yolcu veya yük taşımak üzere tasarlanmış, motorlu ve tekerlekli kara ulaşım aracı. Otomobil, yakıtla çalışan bir motor sayesinde hayvan gücü kullanılmadan, itmeden veya çekmeden hareket edebilen ve üzerindekileri de taşıyabilen bir taşıttır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Otomobil)
>
> *Görsel: Daniel Lu (User:dllu) · CC BY-SA 4.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:White_Toyota_Corolla_sedan_in_San_Jose_California_dllu.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### 2.1. Boylamsal Taşıt Hareket Denklemi

Toplam kütlesi $m$, dönen kütle eşdeğer faktörü $\delta$ ($\approx 1{,}04\text{–}1{,}15$) olan bir taşıtın $\theta$ eğimli yolda $v$ hızıyla ilerlemesi için tekerlekte gereken çekiş kuvveti ($F_x$):

$$F_x = \underbrace{f_r \, m g \cos\theta}_{F_{\text{yuvarlanma}}} + \underbrace{\frac{1}{2}\rho \, C_d \, A \, v^2}_{F_{\text{aero}}} + \underbrace{m g \sin\theta}_{F_{\text{eğim}}} + \underbrace{\delta \, m \, a}_{F_{\text{atalet}}}$$

Burada $f_r$ yuvarlanma direnç katsayısı (asfaltta tipik $0{,}008\text{–}0{,}015$), $C_d$ aerodinamik sürükleme katsayısı, $A$ ön izdüşüm alanı ve $a = dv/dt$ ivmedir. Sabit hızda tekerlekte gereken güç $P_{\text{teker}} = F_x \cdot v$, motor çıkışındaki güç ise $P_{\text{motor}} = P_{\text{teker}} / \eta_{\text{aktarma}}$ olur. Aerodinamik güç bileşeninin **$v^3$ ile büyüdüğüne** dikkat ediniz.

### 2.2. Dinamik Ağırlık Transferi (Frenleme ve İvmelenme)

Dingil mesafesi $L$, ağırlık merkezi yüksekliği $h_g$ ve arka aksa uzaklığı $l_r$, ön aksa uzaklığı $l_f$ ($l_f + l_r = L$) olan bir taşıtta $a_x$ boylamsal ivmesiyle (frenlemede $a_x < 0$) aks normal yükleri değişir:

$$F_{z,\text{ön}} = \frac{m g l_r - m a_x h_g}{L}, \qquad F_{z,\text{arka}} = \frac{m g l_f + m a_x h_g}{L}$$

Frenleme sırasında ön aksa yük transferi gerçekleştiğinden (dinamik olarak toplam ağırlığın %65–80'i öne biner), ön fren diskleri arkalardan belirgin biçimde büyük tasarlanır ve kilitlenmeyi önlemek için fren kuvvet dağılımı (**EBD / ABS**) yönetilir.

### 2.3. İdeal Otto Verimi ve Çeyrek Taşıt Süspansiyon Frekansı

İçten yanmalı benzinli motorlarda sıkıştırma oranı $r$ ve özgül ısı oranı $\gamma \approx 1{,}4$ için termodinamik üst sınır (Otto çevrimi):

$$\eta_{\text{Otto}} = 1 - \frac{1}{r^{\gamma - 1}}$$

Süspansiyon sisteminde ise yaylanmış kütle $m_s$ ve yay sabiti $k_s$ için doğal sönümsüz titreşim frekansı (sürüş konforu ve yol tutuş dengesi için binek araçlarda tipik $1{,}0\text{–}1{,}5\;\text{Hz}$):

$$f_n = \frac{1}{2\pi}\sqrt{\frac{k_s}{m_s}}$$

### 2.4. Güç Aktarma Mimari Karşılaştırma Tablosu

| Mimari | Tank/Bataryadan Tekerleğe Verim | Rejeneratif Frenleme | Öne Çıkan Mühendislik Ödünleşimi |
| :--- | :---: | :---: | :--- |
| **İçten Yanmalı (ICE)** | ~%18–28 | Yok | Yüksek yakıt enerji yoğunluğu, düşük termik verim & emisyon |
| **Tam Hibrit (HEV)** | ~%30–40 | Sınırlı | Şehir içinde yüksek verim, çift sistem karmaşıklığı |
| **Bataryalı Elektrikli (BEV)** | ~%70–85 | Yüksek (%60+ geri kazanım) | Çok yüksek tahrik verimi, batarya kütlesi/maliyeti/şarj süresi |

---

## 3. Kavramsal Otomotiv Tasarım ve Doğrulama Akışı

```mermaid
flowchart LR
    A["Kullanım Profili (WLTP / Menzil / Performans)"] --> B["Boylamsal Güç & Enerji Bütçesi"]
    B --> C["Şasi, Süspansiyon & Güç Aktarma Tasarımı"]
    C --> D["CAE (FEA Çarpışma / CFD Aero / MBS Dinamik)"]
    D --> E["Prototip, Dinamometre & Pist Testi"]
    E -->|"Homologasyon & Kalibrasyon"| C
```

---

## 4. Adım Adım Çözümlü Örnek: Otoyol Seyir Gücü ve Elektrikli Araç Menzil Hesabı

**Problem:** Toplam kütlesi $m = 1.800\;\text{kg}$, ön izdüşüm alanı $A = 2{,}4\;\text{m}^2$, sürükleme katsayısı $C_d = 0{,}28$ ve yuvarlanma direnç katsayısı $f_r = 0{,}010$ olan bir bataryalı elektrikli otomobil (BEV), düz bir yolda ($\theta = 0^\circ$) ve durgun havada ($\rho = 1{,}20\;\text{kg/m}^3$) iki farklı sabit hızda seyretmektedir: (a) $v_1 = 90\;\text{km/h}$ ($25\;\text{m/s}$), (b) $v_2 = 126\;\text{km/h}$ ($35\;\text{m/s}$). Aktarma organları + invertör + motor toplam verimi $\eta = 0{,}85$, kullanılabilir batarya kapasitesi $E_{\text{bat}} = 60\;\text{kWh}$ ve yardımcı sistem tüketimi $P_{\text{aux}} = 1{,}0\;\text{kW}$ olduğuna göre; her iki hızdaki toplam sürüş gücünü, 100 km başına enerji tüketimini ($\text{kWh/100 km}$) ve teorik sabit hızlı menzili hesaplayınız ($g = 9{,}81\;\text{m/s}^2$).

**Çözüm:**

1. **Adım — Yuvarlanma Direnci (Hızdan Bağımsız Yaklaşım):**
   $$F_r = f_r \, m \, g = 0{,}010 \times 1.800 \times 9{,}81 = 176{,}58\;\text{N}$$

2. **Adım — $90\;\text{km/h}$ ($25\;\text{m/s}$) Analizi:**
   - Aerodinamik direnç:
     $$F_{d1} = \frac{1}{2} \times 1{,}20 \times 0{,}28 \times 2{,}4 \times 25^2 = 0{,}4032 \times 625 = 252{,}0\;\text{N}$$
   - Toplam tekerlek direnci ve tekerlek gücü:
     $$F_{x1} = 176{,}58 + 252{,}0 = 428{,}58\;\text{N}$$
     $$P_{\text{teker},1} = 428{,}58 \times 25 = 10.714{,}5\;\text{W} \approx 10{,}71\;\text{kW}$$
   - Bataryadan çekilen toplam elektrik gücü:
     $$P_{\text{bat},1} = \frac{10{,}71}{0{,}85} + 1{,}0 = 12{,}61 + 1{,}0 = 13{,}61\;\text{kW}$$
   - Tüketim ve menzil:
     $$e_1 = \frac{13{,}61\;\text{kW}}{90\;\text{km/h}} \times 100 = 15{,}12\;\text{kWh/100 km}, \qquad R_1 = \frac{60}{15{,}12} \times 100 \approx \mathbf{397\;\text{km}}$$

3. **Adım — $126\;\text{km/h}$ ($35\;\text{m/s}$) Analizi:**
   - Aerodinamik direnç:
     $$F_{d2} = 0{,}4032 \times 35^2 = 0{,}4032 \times 1.225 = 493{,}92\;\text{N}$$
   - Toplam tekerlek direnci ve tekerlek gücü:
     $$F_{x2} = 176{,}58 + 493{,}92 = 670{,}50\;\text{N}$$
     $$P_{\text{teker},2} = 670{,}50 \times 35 = 23.467{,}5\;\text{W} \approx 23{,}47\;\text{kW}$$
   - Bataryadan çekilen toplam elektrik gücü:
     $$P_{\text{bat},2} = \frac{23{,}47}{0{,}85} + 1{,}0 = 27{,}61 + 1{,}0 = 28{,}61\;\text{kW}$$
   - Tüketim ve menzil:
     $$e_2 = \frac{28{,}61}{126} \times 100 = 22{,}71\;\text{kWh/100 km}, \qquad R_2 = \frac{60}{22{,}71} \times 100 \approx \mathbf{264\;\text{km}}$$

4. **Adım — Mühendislik Yorumu:**
   Hız yüzde 40 arttırıldığında aerodinamik sürükleme gücü $(1{,}4)^3 = 2{,}74$ katına çıkmış ve menzil **133 km (yüzde 33,5)** kısalmıştır. Bu sonuç, otoyol odaklı araçlarda $C_d \cdot A$ optimizasyonunun batarya kapasitesi büyütmekten neden çok daha maliyet etkin olduğunu kanıtlar.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Yanılgı:** *"Bir otomobilin en yüksek hızını belirleyen ana parametre motorun maksimum torkudur."*
   **Gerçek:** Maksimum hızı belirleyen parametre tekerlekteki **maksimum güçtür** ($P_{\text{max}} = F_x v_{\max}$); çünkü şanzıman dişli oranları torku değiştirebilir ama gücü (kayıplar hariç) artıramaz. Tork ise vites değiştirilmeden sağlanan alt devir esnekliği ve ivmelenme hissiyle ilişkilidir.

2. **Yanılgı:** *"Sürücü frene asılıp tekerlekleri kilitlerse araç en kısa mesafede durur."*
   **Gerçek:** Çoğu asfalt zeminde lastiğin **maksimum tutunma (peak grip)** katsayısı yüzde 10–20 boylamsal kayma oranında oluşur. Tekerlek tamamen kilitlendiğinde (yüzde 100 kayma) hem tutunma katsayısı düşer hem de ön tekerlekler direksiyon yönlendirme kabiliyetini yitirir. ABS sistemi tekerleği tepe sürtünme bandında tutar.

3. **Yanılgı:** *"Sadece sıkıştırma oranını artırarak benzinli motor verimini sonsuza kadar büyütebiliriz."*
   **Gerçek:** Sıkıştırma oranı büyüdükçe yanma odası sıcaklık ve basıncı artar ve yakıt buji kıvılcımından önce kontrolsüz patlayarak **vuruntu (knock)** oluşturur. Bu nedenle benzinli motorlar genellikle $r \approx 10\text{–}13$ bandıyla sınırlıdır (Miller/Atkinson çevrimi veya yüksek oktanlı yakıtla hafifçe aşılabilir).

4. **Yanılgı:** *"Kış soğuğunda elektrikli araçların menzil kaybının tek nedeni bataryanın bozulmasıdır."*
   **Gerçek:** İki birincil fiziksel etken vardır: (1) kabin ısıtması için atık motor ısısının olmaması (ısı pompası yoksa PTC dirençli ısıtma 3–5 kW ek yük getirir) ve (2) düşük sıcaklıkta elektrolit viskozitesi arttığı için iç direncin yükselmesi ve rejeneratif frenleme kabul gücünün düşmesi.

---

## 6. Öz Değerlendirme Soruları

1. **Soru:** Bir araçta şehir içi dur-kalk trafiğinde mi yoksa $130\;\text{km/h}$ otoyol sürüşünde mi kütleyi $100\;\text{kg}$ azaltmak daha büyük yakıt tasarrufu sağlar?
   *İpucu:* Şehir içinde atalet ($ma$) ve yuvarlanma ($f_r mg$), otoyolda ise aerodinamik ($v^3$) teriminin baskınlığını kıyaslayın.

2. **Soru:** Frenleme anında arka tekerleklerin ön tekerleklerden önce kilitlenmesi araç kararlılığı açısından neden çok tehlikelidir?
   *İpucu:* Arka aksın yanal kuvvet tutma yeteneğini kaybetmesiyle oluşan savrulma (**spin / oversteer**) mekanizmasını açıklayın.

3. **Soru:** Dizel motorlarda benzinli motorlara göre çok daha yüksek sıkıştırma oranının ($16\text{–}21$) kullanılabilmesini sağlayan temel çalışma farkı nedir?
   *İpucu:* Sıkıştırma stroku sonunda silindir içinde yalnızca hava mı yoksa yakıt-hava karışımı mı bulunduğunu karşılaştırın.

4. **Soru:** Bir spor otomobilde süspansiyon yay sabiti ($k_s$) artırıldığında doğal frekans ($f_n$) ve sürüş konforu nasıl değişir?
   *İpucu:* $f_n = \frac{1}{2\pi}\sqrt{k_s/m_s}$ ifadesini ve yol bozukluğu titreşim iletimini yorumlayın.

5. **Soru:** $108\;\text{km/h}$ ($30\;\text{m/s}$) hızla giden bir aracın $\mu = 0{,}8$ sürtünmeli kuru asfaltta ideal teorik durma mesafesi ($d = v^2 / (2\mu g)$) kaç metredir? (Reaksiyon süresini 1 saniye alıp ayrıca ekleyiniz.)
   *İpucu:* Önce reaksiyon mesafesini ($30 \times 1\;\text{s}$), ardından frenleme mesafesini hesaplayıp toplayın.

---

## Kaynakça

- **Thomas D. Gillespie** — *Fundamentals of Vehicle Dynamics*, SAE International.
- **Reza N. Jazar** — *Vehicle Dynamics: Theory and Application*, Springer.
- **John B. Heywood** — *Internal Combustion Engine Fundamentals*, McGraw-Hill.
- **Mehrdad Ehsani, Yimin Gao, Sebastien Longo & Kambiz Ebrahimi** — *Modern Electric, Hybrid Electric, and Fuel Cell Vehicles*, CRC Press.
- **Bosch** — *Automotive Handbook*, Robert Bosch GmbH.
