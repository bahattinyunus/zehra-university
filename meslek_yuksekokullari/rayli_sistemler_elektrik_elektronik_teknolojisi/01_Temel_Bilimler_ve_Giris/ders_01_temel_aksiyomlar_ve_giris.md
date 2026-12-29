[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Raylı Sistemler Elektrik Elektronik Teknolojisi: Temel Aksiyomlar ve Kuramsal Giriş
### *Raylı Sistemler Elektrik Elektronik Teknolojisi · Kademe 01 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **Raylı Sistemler Elektrik Elektronik Teknolojisi** disiplinini ayakta tutan temel aksiyomları, kavramsal yasaları ve biçimsel ilkeleri tanıtır. Kademe 02–04 arasındaki tüm ileri dersler ve uygulamalar bu aksiyomatik zemin üzerine inşa edilir. Yüksek hızlı trenlerden kent içi metro ve tramvaylara kadar modern raylı ulaşım; yüksek gerilimli katener/üçüncü ray enerji beslemesinin, güç elektroniği cer sürücülerinin ve **hata durumunda güvenli tarafa geçen (fail-safe)** sinyalizasyon devrelerinin kusursuz eşgüdümüyle çalışır.

---

## 1. Epistemik Çekirdek İlkeler

Raylı sistemler elektrik-elektronik bakım ve işletme pratiği üç temel ilkeye dayanır:

- **Yüksek Gerilim Güvenliği, LOTO ve İSG Kültürü:** 25 kV AC katener veya 750–1500 V DC besleme hatları ölümcül ark ve temas riski taşır. Her ölçüm, topraklama ve bakım öncesinde enerji kesimi, kilitleme-etiketleme (LOTO), gerilim yokluğu testi, kısa devre topraklama çubuğu (istaka) ve KKD kullanımı tavizsiz uygulanır.
- **Sistematik Ölçüm, Arıza Teşhisi ve Fail-Safe Doğrulaması:** Multimetre, izolasyon megeri, osiloskop ve devre şemasıyla sinyalizasyon röleleri, ray devreleri, pantograf aşınması ve cer konvertörlerinde kök neden bulma. Bir enerji veya sinyal kaybında sistem **en güvenli duruma (kırmızı sinyal / acil fren)** geçmelidir.
- **Standartlara Uygun Bakım ve Kayıt:** EN 50126/50128/50129 (RAMS), TS/EN/ISO teknik resim, tolerans, izolasyon direnci ve periyodik bakım formlarına bağlı çalışma.

<!-- uaos:gorsel -->
![Demiryolu elektrifikasyon sistemi](../../../assets/lessons/railway_electrification.webp)

> **🔎 Kavram Odağı · Demiryolu elektrifikasyon sistemi** — Demiryolu elektrifikasyonu, trenlerin hareketini sağlamak için elektrik enerjisinin kullanılmasıdır. Elektrikli demiryollarında genellikle iki tür tren kullanılır: yolcu veya yük vagonlarını çeken elektrikli lokomotifler ve her vagonunda kendi motoru bulunan elektrikli çoklu üniteler (EMU). [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Demiryolu_elektrifikasyon_sistemi)
>
> *Görsel: Bras Cyril, · CC BY-SA 2.0 fr · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Catenaire_25_kv_Caen_Paris.JPG)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

Elektrifikasyon, cer tahriki ve sinyalizasyon sistemleri aşağıdaki temel fizik ve mühendislik aksiyomlarıyla analiz edilir.

### Ohm Yasası, Güç ve Katener Gerilim Düşümü
Aynı güç talebinde gerilim yükseldikçe akım düşer; akım düştükçe iletkendeki ısısal kayıp ($I^2 R$) dramatik biçimde azalır:

$$V = I \cdot R, \qquad P = V \cdot I, \qquad P_{\text{kayıp}} = I^2 \cdot R_{\text{hat}}$$

Bu nedenle kısa mesafeli kent içi metro ve tramvaylarda **750 V – 1.500 V DC** kullanılırken, uzun mesafeli ana hat ve yüksek hızlı trenlerde çok daha düşük akım ve daha seyrek trafo merkezi gerektiren **25 kV / 50 Hz AC** tercih edilir.

### Pascal Basınç İlkesi ve Fren/Pantograf Sistemleri
Pnömatik ve hidrolik tren frenlerinde, kapı aktüatörlerinde ve pantograf kaldırma mekanizmalarında kuvvet iletimi Pascal bağıntısına uyar:

$$\frac{F_1}{A_1} = \frac{F_2}{A_2}$$

### 5-Adım Arıza Teşhisi ve Fail-Safe Aksiyomu
Saha arızalarında sıra değişmez: **Enerjiyi kes/toprakla/LOTO'yu sağla → Belirtiyi ve hata kodunu gözle → Şemaya göre ölç → Onar → Yükte ve sinyal doğrulamasında test et.**

| Besleme Sistemi | Tipik Kullanım Alanı | İletim Elemanı | Temel Avantajı | Başlıca Kısıtı |
| :--- | :--- | :--- | :--- | :--- |
| **750 V DC** | Tramvay, hafif raylı, metro | Katener veya 3. ray | Basit araç içi ekipman, kompakt gabari | Yüksek akım, sık trafo merkezi |
| **1.500 V DC** | Banliyö ve yoğun metro | Katener | İyi hızlanma, orta mesafe verimliliği | Bakım ve kaçak akım (korozyon) riski |
| **25 kV / 50 Hz AC** | Ana hat ve yüksek hızlı tren | Havai katener | Düşük hat kaybı, seyrek trafo merkezi | Büyük yalıtım gabarisi, araç içi trafo |
| **Sinyalizasyon (Ray Devresi)** | Tren algılama & blok güvenliği | Düşük gerilimli ray | Fail-safe (kopuk/şönt = meşgul/kırmızı) | Balast nemi/kirlenmesi kaynaklı yanlış meşguliyet |

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["İş Emri, Hat İzni & LOTO / Topraklama"] --> B["Şematik & Görsel İnceleme"]
    B --> C["Ölçüm (Gerilim, İzolasyon, Ray Devresi)"]
    C --> D["Onarım, Montaj veya Ayar"]
    D --> E["Fonksiyon, Fail-Safe & Yük Testi"]
    E -->|"Topraklamayı Kaldır, 5S & Teslim"| A
```

Demiryolu hatlarında enerji verilmeden önce tüm bakım personelinin hattı terk ettiği ve **taşınabilir topraklama çubuklarının söküldüğü** çift kontrolle teyit edilir.

---

## 4. Adım Adım Çözümlü Uygulama Senaryosu

**Senaryo:** Bir elektrikli lokomotif / EMU tren seti tam hızlanmada **4 MW ($4.000.000\ \text{W}$)** çekiş gücüne ihtiyaç duymaktadır. Aynı gücün iki farklı besleme sisteminde çektiği hat akımını ve toplam direnci **$R_{\text{hat}} = 0{,}5\ \Omega$** olan bir besleme kesitindeki hat kaybını karşılaştıralım (AC sistemde güç faktörünü ideal $\cos\varphi = 1$ alalım).

**Adım 1 — 1.500 V DC Beslemede Akım ve Hat Kaybı:**
$$I_{\text{DC}} = \frac{P}{V} = \frac{4.000.000}{1.500} \approx 2.666{,}7\ \text{A}$$
Hat kaybı ve gerilim düşümü:
$$\Delta V_{\text{DC}} = 2.666{,}7 \times 0{,}5 \approx 1.333\ \text{V}\ \text{(kabul edilemez düzey!)}$$
$$P_{\text{kayıp,DC}} = (2.666{,}7)^2 \times 0{,}5 \approx 3{,}56\ \text{MW}$$
Görüldüğü üzere düşük gerilimle 4 MW gücü uzun mesafeye taşımak için trafo merkezleri birbirine çok yakın kurulmalıdır.

**Adım 2 — 25 kV AC Beslemede Akım ve Hat Kaybı:**
$$I_{\text{AC}} = \frac{4.000.000}{25.000} = 160\ \text{A}$$
Hat kaybı ve gerilim düşümü:
$$\Delta V_{\text{AC}} = 160 \times 0{,}5 = 80\ \text{V}\ (\%0{,}32)$$
$$P_{\text{kayıp,AC}} = 160^2 \times 0{,}5 = 12.800\ \text{W} = 12{,}8\ \text{kW}$$

**Adım 3 — Mühendislik Yorumu:**
Aynı güç talebi için 25 kV AC sistemde akım **16,7 kat**, iletken ısınma kaybı ise **yaklaşık 278 kat** daha düşüktür. Ayrıca ray devresi testinde bir trenin dingili iki rayı kısa devre (şönt) ettiğinde röle enerjisiz kalarak sinyali kırmızıya düşürür; bu doğrudan **fail-safe** ilkesinin pratiğidir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **"Katener hattına dokunmadığım sürece çarpılmam."** Ölümcül bir yanılgıdır. 25 kV AC yüksek gerilim, doğrudan temas olmasa bile hava aralığından atlayarak (ark mesafesi / emniyet yaklaşma sınırı) ölümcül çarpılmaya neden olur.
- **"Enerji kesildiyse hat hemen güvenlidir."** Yanlıştır. Hat üzerinde biriken kapasitif yük veya yan hatlardan gelen elektromanyetik indüksiyon gerilimi bulunabilir; test cihazıyla doğrulama ve topraklama zorunludur.
- **"Ray devresinde kablo koparsa tren geçiş sinyali yeşil yanmaya devam eder."** Yanlıştır. Doğru tasarlanmış bir ray devresinde kopukluk veya enerji kaybı bloğu otomatik olarak "meşgul" kabul ederek sinyali **kırmızıya** düşürür.
- **"Rejeneratif frenleme yalnızca fren balatalarının ömrünü uzatır."** Eksik bir bilgidir. Cer motorlarının jeneratör gibi çalışması hem enerjiyi katener ağına veya depolama sistemine geri kazandırır hem de tünel içi ısı yükünü azaltır.

---

## 6. Öz Değerlendirme Soruları

1. **Gerilim Seçimi:** Neden yüksek hızlı tren hatlarında 750 V DC yerine 25 kV AC tercih edilir? *(İpucu: $P_{\text{kayıp}} = I^2 R$ ve trafo aralığı ilişkisi.)*
2. **Fail-Safe Mantığı:** Bir demiryolu sinyalizasyon rölesinin enerjisiz kaldığında yeşil yerine kırmızı kontağı kapaması hangi güvenlik felsefesine dayanır? *(İpucu: En kötü arıza hâlinde en güvenli durum.)*
3. **Gerilim Düşümü Hesabı:** 750 V DC metro hattında 1.000 A çeken bir tren için hat direnci $0{,}1\ \Omega$ ise trenin pantografındaki gerilim yaklaşık kaç volt olur? *(İpucu: $750 - I \cdot R$.)*
4. **Kaçak Akım Riski:** DC beslemeli raylı sistemlerde dönüş akımının toprağa sızması yer altındaki su/doğalgaz borularına nasıl zarar verir? *(İpucu: Elektrokimyasal korozyon / stray current.)*
5. **Bakım Güvenliği:** Hat izni ve LOTO tamamlandıktan sonra iki farklı ekibin aynı bölgede çalışması durumunda kilitleme prosedürü nasıl uygulanır? *(İpucu: Çoklu kilit / kişisel kilit ilkesi.)*

---

## 7. Kademe 01 Uygulama Görevleri

1. **Kavram Haritası:** *Raylı Sistemler Elektrik Elektronik Teknolojisi* için en az 12 temel kavramı (katener, pantograf, EMU, cer motoru, rejeneratif fren, trafo merkezi, ray devresi, fail-safe, ERTMS/ETCS, LOTO, kaçak akım, RAMS) neden-sonuç oklarıyla görselleştirin.
2. **İlk İlkeler Çözümlemesi:** Bir ray devresinin "kuru balast" ve "su basmış/çamurlu balast" durumlarındaki çalışma farkını direnç üzerinden analiz edin.
3. **Başlangıç Problemi:** 6 MW güç çeken bir yüksek hızlı tren için 25 kV AC ve 15 kV AC sistemlerde hat akımlarını ve $0{,}4\ \Omega$ hat direncindeki güç kayıplarını hesaplayın.
4. **Literatür Özeti:** Aşağıdaki kaynakların temel elektrik, güç elektroniği veya sinyalizasyon bölümlerinden birini okuyarak 300 kelimelik eleştirel özet hazırlayın.

---

## Kaynakça

- **R. L. Boylestad** — *Introductory Circuit Analysis*: Temel elektrik devreleri, güç ve gerilim düşümü hesapları.
- **R. J. Hill / A. Steimel** — *Electric Traction: Motive Power and Energy Supply*: Katener, 25 kV AC / DC sistemler ve cer tahriki.
- **EN 50126 / EN 50129** — *Railway Applications — RAMS and Safety-Related Electronic Systems*: Fail-safe ve demiryolu güvenilirlik standartları.
- **TSE / MEB Modülleri** — *Raylı Sistemler Elektrik ve Sinyalizasyon Uygulamaları*: Ulusal bakım ve teknik çizim pratikleri.
- **M. Groover** — *Automation, Production Systems*: Sensör, PLC ve otomasyon temelleri.
