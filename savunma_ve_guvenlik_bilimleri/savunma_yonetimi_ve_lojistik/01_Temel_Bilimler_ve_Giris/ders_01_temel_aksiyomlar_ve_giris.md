[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Savunma Yönetimi ve Lojistik: Temel Aksiyomlar ve Kuramsal Giriş
### *Savunma Yönetimi ve Lojistik · Kademe 01 Ders ve Uygulama Modülü*

> *“Adalet ve stratejik öngörü, devletlerin ve medeniyetlerin kalıcılığını belirleyen iki temel sütundur.” — **İbn-i Haldun***

Bu modül, **Savunma Yönetimi ve Lojistik** disiplinini ayakta tutan temel aksiyomları, askerî ikmal sınıflarını, güvenilirlik-idame edilebilirlik matematiğini ve dayanıklı tedarik zinciri ilkelerini tanıtır. Kademe 02–04 arasındaki tüm harekât lojistiği, bakım planlama, stok optimizasyonu ve savunma bütçelemesi dersleri bu aksiyomatik zemin üzerine inşa edilir.

Askerî tarihin değişmeyen yasası şudur: *"Amatörler strateji konuşur, profesyoneller lojistik konuşur."* Harekât planları en iyi ihtimalle ateş gücü ve manevra olasılığını tanımlar; o planın kaç gün sürdürülebileceğini ise mühimmat, akaryakıt, yedek parça, bakım ekibi, ulaştırma koridorları ve sıhhiye zinciri belirler. Savunma lojistiği ticari "tam zamanında" (*Just-in-Time*) modellerden ayrılır; çünkü barış zamanında verimlilik (*efficiency*) öncelikliyken, kriz ve harp ortamında **dayanıklılık, yedeklilik ve hayatta kalabilirlik (*Just-in-Case / resilience*)** belirleyicidir.

---

## 1. Epistemik Çekirdek İlkeler

- **İhtiyaçtan İkmal Noktasına Uçtan Uca Zincir (5D/6R):** Doğru malzemenin, doğru miktarda, doğru durumda, doğru zamanda, doğru yerde ve kabul edilebilir kaynak maliyetiyle (*Right item, quantity, condition, time, place, cost*) ulaştırılması temel ölçüdür.
- **Verimlilik–Dayanıklılık Ödünleşimi:** Sıfır stoklu yalın tedarik zincirleri barışta bütçe tasarrufu sağlar ancak tek bir liman kapanması, ambargo veya ulaştırma hattı saldırısında tüm birliği hareketsiz bırakır. Stratejik emniyet stoku (*war reserve stock*) bir israf değil, caydırıcılık sigortasıdır.
- **Öngörücü ve Durum Bazlı İdame (PBL / CBM):** Sabit takvimli parça değişimi yerine sensör verisi, arıza oranı ve görev profiline dayalı bakım (*Condition-Based Maintenance*) hem arıza riskini azaltır hem de yedek parça tüketimini optimize eder.
- **Harekât Sürdürülebilirliği ve Hukuk:** Lojistik sözleşmeler, müttefik ev sahibi ülke desteği (HNS — *Host Nation Support*), kamu ihale mevzuatı ve uluslararası insancıl hukukta sivil-askerî lojistik ayrımı sıkı kurallara bağlanır.

<!-- uaos:gorsel -->
![Askerî tedarik zinciri yönetimi](../../../assets/lessons/military_supply_chain_management.webp)

> **🔎 Kavram Odağı · Askerî tedarik zinciri yönetimi** — Askerî tedarik zinciri yönetimi, askeriyede tedarik zinciri yönetimidir. Bu, askerî malzeme uygulamaları için ürün ve hizmetlerin tedarik edilmesi, imalat ve sunulmasına yönelik çapraz fonksiyonlu bir yaklaşımdır. Geniş yönetim kapsamı alt tedarikçileri, tedarikçileri, dahili bilgileri fonlamanı içerir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Asker%C3%AE_tedarik_zinciri_y%C3%B6netimi)
>
> *Görsel: Navy Petty Officer 2nd Class Damon Grosvenor · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Navy_Petty_Officer_fires_a_line_to_the_USNS_Supply_in_the_Baltic_Sea.jpg)*
<!-- /uaos:gorsel -->

---

## 2. NATO İkmal Sınıfları ve Savunma Lojistiği Yapısı

NATO doktrini (AJP-4), planlama ve müttefikler arası ortak dil oluşturmak amacıyla askerî malzemeleri beş temel sınıfa ayırır (ABD sınıflandırması I–X arası daha ayrıntılıdır):

| NATO Sınıfı | Kapsam | Harekât Kritikliği | Tipik Planlama Birimi |
| :---: | :--- | :--- | :--- |
| **Sınıf I** | Kumanya, içme suyu ve gıda maddeleri | Günlük personel devamlılığı | kg / kişi / gün; litre / kişi / gün |
| **Sınıf II** | Giyim, bireysel teçhizat, araç-gereç, idame donanımı | İklim uyumu ve koruma | Birlik/personel başına standart kadro |
| **Sınıf III** | Akaryakıt, madeni yağlar (POL) | Tüm mekanize/hava/deniz hareketliliğinin kalbi | litre (galon) / araç / km veya uçuş saati |
| **Sınıf IV** | İstihkâm ve tahkimat malzemeleri | Savunma hattı, köprü, sığınak inşası | ton / birlik / görev |
| **Sınıf V** | Her türlü mühimmat, roket, füze, patlayıcı | Muharebe ateşi ve caydırıcılık | Atış günü (*Days of Supply — DOS*) / birlik |

### Yığın Akışı vs. Çekme Akışı (Push vs. Pull)

Harekâtın ilk günlerinde tüketim belirsizliği çok yüksekken birliklerin hızla beslenmesi için **itme (*push*)** modeliyle standart paketler öne sevk edilir. Hatlar istikrar kazandıkça ve tüketim raporları (LOGREP) geldikçe aşırı yığılmayı önlemek için **çekme (*pull*)** modeline geçilir.

---

## 3. Temel Modeller: Harekât Hazırlık Oranı ($A_o$) ve Emniyet Stoku

### 3.1 Harekât Hazırlık Oranı (Operational Availability, $A_o$)

Bir araç, radar veya uçak filosunun belirli bir anda göreve çıkabilir olma olasılığı yalnızca tasarım kalitesine değil, **lojistik gecikme süresine** bağlıdır:

$$A_o = \frac{MTBF}{MTBF + MTTR + MLDT}$$

- $MTBF$: Arızalar arası ortalama süre (*Mean Time Between Failures*, saat).
- $MTTR$: Ortalama onarım süresi (*Mean Time To Repair*, saat).
- $MLDT$: Ortalama lojistik gecikme süresi (*Mean Logistics Delay Time* — yedek parça bekleme, nakliye, onay).

Bu denklem çarpıcı bir yönetim aksiyomu ortaya koyar: En modern platform bile tedarik zinciri darboğazı yüzünden $MLDT$ değeri büyürse kâğıt üzerinde güçlü, sahada ise kullanılamaz hale gelir.

### 3.2 Belirsiz Talepte Yeniden Sipariş Noktası (ROP) ve Emniyet Stoku

Günlük ortalama tüketim $\mu_d$, tüketim standart sapması $\sigma_d$, temin süresi $L$ (gün) ve hedeflenen hizmet düzeyi z-skoru $z$ (ör. %95 hizmet düzeyi için $z \approx 1{,}645$) olmak üzere:

$$SS = z \cdot \sigma_d \cdot \sqrt{L}, \qquad ROP = \mu_d \cdot L + SS$$

```mermaid
flowchart LR
    A["Milli Sanayi &\nYedek Üretici Tabanı"] --> B["Stratejik Depo\n(War Reserve / Ana Üs)"]
    B --> C["Harekât Alanı İkmal Merkezi\n(Tiyatro Lojistik Üssü)"]
    C --> D["İleri İkmal Noktası\n(FOB / İkmal Konvoyu)"]
    D --> E["Muharip Birlik\n(Tüketim & Arıza Bildirimi)"]
    E -->|"Geri Akış: Onarım / Tahliye\n(Tersine Lojistik)"| B
```

---

## 4. Adım Adım Çözümlü Uygulama: Akaryakıt (Sınıf III), Mühimmat ve $A_o$ Hesabı

**Senaryo:** Bir zırhlı mekanize tugay, 5 günlük yoğun manevra senaryosuna planlanmaktadır. Tugayda 40 ana muharebe tankı ve 80 zırhlı muharebe aracı (ZMA) vardır.
- Tank yakıt tüketimi: yoğun harekâtta $500\text{ L/gün/araç}$.
- ZMA yakıt tüketimi: yoğun harekâtta $180\text{ L/gün/araç}$.
- İkmal hattı kayıp ve beklenmedik rota uzaması emniyet payı: **%20**.
- Tanker kapasitesi: $20.000\text{ L/tanker}$.

**Adım 1 — Günlük Nominal Akaryakıt Tüketimi:**

$$Q_{\text{gün}} = (40 \times 500) + (80 \times 180) = 20.000 + 14.400 = 34.400\text{ L/gün}$$

**Adım 2 — 5 Günlük Emniyet Paylı İhtiyaç ve Tanker Sayısı:**

$$Q_{\text{5 gün}} = 34.400 \times 5 \times 1{,}20 = 206.400\text{ L}$$

$$\text{Gerekli tanker sortisi} = \left\lceil \frac{206.400}{20.000} \right\rceil = \lceil 10{,}32 \rceil = 11\text{ tanker sortisi}$$

**Adım 3 — Yedek Parça Beklemenin Filo Hazırlığına ($A_o$) Etkisi:**
Tugaydaki kritik termal görüş sisteminin $MTBF = 200\text{ saat}$, saha onarım süresi $MTTR = 5\text{ saat}$ olsun:
- İleri depoda yedek parça varsa ($MLDT = 5\text{ saat}$):

$$A_o^{(1)} = \frac{200}{200 + 5 + 5} = \frac{200}{210} \approx \%95{,}2 \quad (\text{40 tanktan }\approx 38\text{ aktif})$$

- Yedek parça yalnızca yurt dışından temin ediliyorsa ($MLDT = 95\text{ saat}$):

$$A_o^{(2)} = \frac{200}{200 + 5 + 95} = \frac{200}{300} \approx \%66{,}7 \quad (\text{40 tanktan yalnızca }\approx 27\text{ aktif!})$$

Görüldüğü gibi aynı fiyata sahip, aynı zırh ve topu taşıyan bir tank tugayı, yalnızca **lojistik gecikme süresindeki** artış yüzünden muharebe gücünün yaklaşık **üçte birini** tek bir mermi bile atılmadan kaybetmektedir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **"Ticari JIT (Just-in-Time) modeli savunmada da en iyisidir" yanılgısı:** Depo maliyetini sıfırlamak ticari rekabette avantajlı olabilir; ancak yüksek yoğunluklu krizlerde arz şokunu absorbe edecek emniyet tamponu yoksa sistem günler içinde durur.
2. **"Lojistik yalnızca malzeme taşımaktan ibarettir" hatası:** Bakım, tersine lojistik (hasarlı platformun tahliyesi ve geri kazanımı), sıhhiye tahliyesi (MEDEVAC), sözleşme yönetimi ve standartlaştırma birlikte ele alınmadıkça yalnızca "kamyon göndermek" tıkanma (*iron mountain*) yaratır.
3. **"Birim fiyatı en düşük yedek parçayı almak bütçe dostudur" yanılgısı:** Güvenilirliği düşük parça $MTBF$'yi düşürerek toplam $A_o$'yu aşağı çeker ve işçilik/nakliye maliyetini katlar.
4. **Standartlaştırma eksikliğini küçümsemek:** Aynı birlikte üç farklı kalibrede mühimmat veya dört farklı marka dizel motor bulundurmak yedek parça SKU sayısını patlatır ve sahada değiş tokuş (*cannibalization*) imkânını yok eder.

---

## 6. Öz Değerlendirme Soruları

1. Harekât hazırlık oranı ($A_o$) formülünde mühendislik iyileştirmesi ($MTBF$ artırımı) ile lojistik iyileştirme ($MLDT$ azaltımı) arasındaki maliyet-etkinlik farkını tartışın.
   - *İpucu:* Tasarım değişikliğinin yıllar sürdüğünü, buna karşılık ileri yedek parça konumlandırmanın hemen etki edebileceğini karşılaştırın.
2. NATO ikmal sınıfları tablosuna göre neden Sınıf III (akaryakıt) ve Sınıf V (mühimmat) genellikle toplam tonajın en büyük payını oluşturur?
   - *İpucu:* Yüksek yoğunluklu mekanize ve topçu/hava harekâtlarının tüketim hızlarını düşünün.
3. Emniyet stoku denkleminde $SS = z \cdot \sigma_d \cdot \sqrt{L}$ temin süresi ($L$) **4 kat** uzarsa, aynı hizmet düzeyini korumak için emniyet stoku kaç katına çıkarılmalıdır?
   - *İpucu:* Karekök ilişkisi ($\sqrt{4} = 2$) üzerinden yorumlayın ve tedarik hattı çeşitlendirmesinin stok tasarrufunu açıklayın.
4. *Push* (itme) ve *Pull* (çekme) lojistik modelleri bir krizin hangi evrelerinde tercih edilmelidir?
   - *İpucu:* İletişim kesintisi ve tüketim belirsizliği ile "demir dağ" (*iron mountain*) yığılma riskini dengeleyin.
5. Tersine lojistiğin (*reverse logistics*) savunma yönetiminin sürdürülebilirliği açısından kritik olan iki işlevini açıklayın.
   - *İpucu:* Onarılabilir pahalı modüllerin depoya geri dönüşü ve tehlikeli/hassas malzeme imha güvenliğini değerlendirin.

---

## Kaynakça

- **Martin van Creveld** (1977). *Supplying War: Logistics from Wallenstein to Patton*. Cambridge University Press.
- **Moshe Kress** (2016). *Operational Logistics: The Art and Science of Sustaining Military Operations* (2. baskı). Springer.
- **NATO** (2018). *AJP-4: Allied Joint Doctrine for Logistics*. NATO Standardization Office.
- **Benjamin S. Blanchard** (2013). *Logistics Engineering and Management* (6. baskı). Pearson.
- **David Simchi-Levi, Philip Kaminsky & Edith Simchi-Levi** (2008). *Designing and Managing the Supply Chain* (3. baskı). McGraw-Hill.
- **Christopher S. Tang** (2006). *Perspectives in Supply Chain Risk Management*. International Journal of Production Economics.
