[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Su Sektörü Ekonomisi ve Yönetimi: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Su Sektörü Ekonomisi ve Yönetimi · Kademe 06 Ders ve Uygulama Modülü*

> *“Su yönetiminde ekonomik sürdürülebilirlik; gelir getirmeyen su kaybını (NRW) ölçebilmek, tam maliyet geri kazanımını tarifelendirmek ve havza kalitesini standartlarla güvenceye almaktan geçer.”*

Bu modül, **Su Sektörü Ekonomisi ve Yönetimi** kapsamında içme suyu ve atıksu idarelerinin (*water utilities*), sulama birliklerinin ve endüstriyel su tesislerinin tabi olduğu uluslararası su hizmeti yönetimi, su ayak izi, kayıp-kaçak (NRW) göstergeleri, içme suyu kalitesi ve finansal sürdürülebilirlik standartlarını sistematize eder.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Su ve Atıksu Hizmet Yönetimi** | **ISO 24510 / 24511 / 24512** | ISO | İçme suyu ve atıksu hizmetlerinde müşteri odağı, performans göstergeleri ve şebeke yönetimi. |
| **Su Verimliliği Yönetim Sistemi** | **ISO 46001:2019** | ISO | Sanayi ve kurumlarda su ölçümü, kayıp azaltımı, yeniden kullanım (gri su) ve verimlilik iyileştirmesi. |
| **Su Ayak İzi (LCA)** | **ISO 14046:2014** | ISO | Ürün, süreç veya kuruluş bazında kıtlık ağırlıklı su tüketim ve su kirliliği ayak izi değerlendirmesi. |
| **Su Kayıp ve Kaçak (NRW)** | **IWA Su Dengesi & ILI İndeksi** | IWA / AWWA | Gelir Getirmeyen Su (*Non-Revenue Water*) bileşenleri ve Altyapı Kaçak İndeksi (`ILI`) hesaplaması. |
| **İçme Suyu Güvenliği** | **AB 2020/2184 / WHO / İTSHKY** | AB / WHO / Sağlık Bak. | Mikrobiyolojik/kimyasal limitler, PFAS/kurşun sınırları ve risk temelli Su Güvenlik Planı (`WSP`). |
| **Endüstriyel Su Sorumluluğu** | **AWS (Alliance for Water Stewardship)** | AWS | Havza ölçeğinde sürdürülebilir su dengesi, iyi su yönetişimi ve ekosistem koruma sertifikasyonu. |
| **Su Varlık Yönetimi** | **ISO 55001 / ISO 24516** | ISO | Boru hattı, pompa, arıtma ve rezervuarların yaşam döngüsü maliyet (`LCC`) ve yenileme planlaması. |
| **Su Risk & İklim Finansmanı** | **AB Su Çerçeve Direktifi (2000/60/EC)** | AB | İyi ekolojik statü, tam maliyet geri kazanımı (`FCR`) ve "kirleten öder" fiyatlandırma ilkesi. |

---

## 2. Teknik Uyumluluk Mimarisi ve Doğrulama Çerçevesi

Modern bir su idaresi ve endüstriyel su tesisi dört ölçülebilir performans göstergesiyle (KPI) denetlenir:

1. **IWA Su Dengesi ve Gelir Getirmeyen Su (NRW):** Sisteme verilen toplam su hacmi (`SIV`), **Faturalanmış İzinli Tüketim** (gelir getiren) ve **NRW** (`Faturalanmamış İzinli` + `İdari/Ticari Kayıplar` + `Fiziksel/Gerçek Kayıplar`) olarak ayrıştırılır. AB/ulusal hedeflerde ideal şebekede **`NRW ≤ %20–25`** amaçlanır (ör. Türkiye'de mevzuat gereği büyükşehir su kaybı hedefi kademeli olarak `%25` altına indirilmektedir).
2. **Altyapı Kaçak İndeksi (ILI — *Infrastructure Leakage Index*):** Gerçek fiziksel kaybın (*CARL*), teknik olarak kaçınılmaz asgari yıllık kayba (*UARL*) oranıdır (`ILI = CARL / UARL`). Dünya Bankası/IWA sınıfına göre gelişmiş ülkelerde **`ILI < 2.0`** (A sınıfı: mükemmel şebeke), `2–4` (B), `4–8` (C), `> 8` (D: kritik yatırım gerektirir).
3. **Tarife ve Tam Maliyet Geri Kazanımı (AB WFD Madde 9):** Su tarifesi yalnızca işletme-bakım (`OPEX`) maliyetini değil, aynı zamanda sermaye yenileme (`CAPEX`), çevresel ve kaynak maliyetlerini de karşılamalıdır; sosyal adalet için **kademeli artan blok tarife (IBT)** uygulanır.
4. **Su Geri Kullanımı ve Yeniden Değerlendirme:** **ISO 46001** ve AB `2020/741` (arıtılmış atıksuyun tarımsal sulamada kullanımı, `Sınıf A–D`) ile birim ürün/hizmet başına spesifik su tüketimi düşürülür.

---

## 3. Çözümlü Mühendislik Vakası: IWA Su Dengesi, NRW Oranı ve Ekonomik Kayıp Hesabı

**Senaryo:** Bir belediye su idaresi şebekeye yılda toplam $\text{SIV} = 20{,}0\text{ milyon m}^3$ arıtılmış su vermektedir. Denetim sonucu yıllık veriler şu şekildedir:
- Faturalanmış ölçülü + ölçüsüz tüketim: `12,6 milyon m³`
- Faturalanmamış izinli tüketim (yangın, şebeke yıkama): `0,4 milyon m³`
- İdari (ticari) kayıplar (sayaç ölçüm hatası + kaçak kullanım): `1,8 milyon m³`
- Gerçek (fiziksel) kayıplar (boru patlakları, sızıntılar): `5,2 milyon m³`
Ortalama su satış tarifesi `25 TL/m³` ve arıtma/pompalama marjinal üretim maliyeti `8 TL/m³` olduğuna göre; **NRW hacmini/yüzdesini**, yıllık doğrudan **gelir/maliyet kaybını** ve `2.0 milyon m³` fiziksel kayıp azaltımının yatırım geri ödeme eşdeğerini hesaplayınız.

**Çözüm:**
1. **NRW (Gelir Getirmeyen Su) hacmi ve yüzdesi:**
   $$\text{NRW} = 20{,}0 - 12{,}6 = 7{,}4\text{ milyon m}^3$$
   $$\%\text{NRW} = \frac{7{,}4}{20{,}0} \times 100 = \%37{,}0$$
   *Bileşen kontrolü:* `0.4 + 1.8 + 5.2 = 7.4 milyon m³` (tam denklik).
   *Değerlendirme:* `%37.0` NRW oranı sürdürülebilir `%25` eşiğinin belirgin üzerindedir; IWA eylem planında önce idari kayıp (sayaç yenileme) ve aktif kaçak kontrolü (**ALC** + basınç yönetimi) önceliklendirilmelidir.
2. **Yıllık ekonomik kayıp (basitleştirilmiş ayrım):**
   - İdari kayıplar tüketici tarafından kullanıldığı için **satış tarifesinden** değerlenir: $1{,}8\text{ M m}^3 \times 25\text{ TL/m}^3 = 45{,}0\text{ milyon TL/yıl}$
   - Fiziksel kayıplar **marjinal üretim/enerji maliyetinden** değerlenir: $5{,}2\text{ M m}^3 \times 8\text{ TL/m}^3 = 41{,}6\text{ milyon TL/yıl}$
   $$\text{Toplam Yıllık Ekonomik Kayıp} \approx 86{,}6\text{ milyon TL/yıl}$$
   *(Su kıtlığı yaşanan dönemlerde fiziksel kayıp marjinal maliyet yerine yeni kaynak geliştirme maliyetiyle değerlendirilir.)*
3. **`2.0 M m³/yıl` fiziksel kayıp azaltımının nakit akışı:**
   Yalnızca enerji ve kimyasal tasarrufundan yılda $2{,}0 \times 8 = 16{,}0\text{ milyon TL/yıl}$ nakit kazanç oluşur (DMA kurulumu ve akustik kaçak tespit projeleri tipik olarak `2–4 yıl` içinde kendini geri öder).

---

## 4. Mesleki Sertifikasyon Yol Haritası ve Portfolyo Kontrol Listesi

**Sınav ve Yetkinlik Hazırlık Ağırlıkları:**
1. **Su Ekonomisi, Tarife ve Finans (%30):** FCR, OPEX/CAPEX, blok tarife (IBT), LCC ve yatırım analizi (NPV/BCR).
2. **IWA Su Dengesi ve Kayıp Kontrolü (%25):** NRW, ILI, CARL/UARL, DMA (izole ölçüm bölgesi) ve basınç yönetimi.
3. **Standartlar ve Kalite Mevzuatı (%25):** ISO 24510–12, ISO 46001, ISO 14046, AWS ve AB 2020/2184.
4. **Varlık Yönetimi ve Sürdürülebilirlik (%20):** ISO 55001, kuraklık/iklim riski, arıtılmış su yeniden kullanımı.

**Profesyonel Portfolyo Kontrol Listesi:**
- [ ] **IWA Standart Su Dengesi Tablosu:** NRW bileşenleri, `ILI` hesabı ve %95 güven aralığı belirsizliği.
- [ ] **Su Kayıp Azaltım İş Planı (Business Case):** `ELL` (*Economic Level of Leakage*) eğrisi ve DMA ROI hesabı.
- [ ] **ISO 46001 / ISO 14046 Su Verimliliği Raporu:** Birim ürün başına su yoğunluğu ve geri kazanım senaryosu.
- [ ] **Kademeli Tarife ve Karşılanabilirlik Analizi:** Düşük gelirli hane harcama oranı (BM eşiği `≤ %3–5`) ve FCR modeli.

---

## 5. Kariyer Merdiveni ve Yetkinlik Seviyeleri

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Su Verimliliği / Tarife Analisti | IWA su dengesi veri derleme, sayaç performans analizi ve ISO 46001 ölçümü. |
| **Kıdemli (L5)** | Senior Water Economist / NRW Specialist | DMA/basınç yönetimi fizibilitesi, ELL hesabı ve tarife/FCR modelleme. |
| **Kurmay (L6)** | Lead Water Asset & Policy Manager | ISO 55001 yatırım önceliklendirme, PPP/kalkınma bankası finansmanı ve AWS uyumu. |
| **Başmimar (L7+)** | Water Utility Director / Chief Advisor | Havza ölçeğinde entegre su kaynakları yönetimi (IWRM) ve kuraklık stratejisi. |

---

## 6. Öz Değerlendirme Soruları

1. IWA Su Dengesinde **idari (ticari) kayıpların** ekonomik değeri neden marjinal üretim maliyeti yerine **perakende su tarifesi** üzerinden hesaplanır?
2. `NRW = %35` olan bir su idaresinde yalnızca yüzde (`%`) göstergesine bakmak neden bazen yanıltıcı olabilir? `ILI` ve `L/bağlantı/gün` göstergeleriyle birlikte nasıl yorumlanmalıdır?
3. **ISO 14046** su ayak izinde *kıtlık ağırlıklı (water scarcity)* hesaplama neden basit hacimsel (`m³`) su tüketiminden daha gerçekçi bir risk ölçütüdür?
4. **AB Su Çerçeve Direktifi (WFD)** uyarınca tam maliyet geri kazanımı (`FCR`) ile dar gelirli haneler için su hakkı (*affordability*) nasıl dengelenir?
5. **ISO 46001** su verimliliği yönetim sistemi, endüstriyel tesislerde **AWS (Alliance for Water Stewardship)** sertifikasyonundan kapsam olarak nasıl ayrılır?

---

## Kaynakça

1. ISO (2007 / 2019). *ISO 24510 / 24511 / 24512: Activities Relating to Drinking Water and Wastewater Services* & *ISO 46001: Water Efficiency Management Systems*.
2. ISO (2014). *ISO 14046: Environmental Management — Water Footprint* & *ISO 55001: Asset Management*.
3. IWA Water Loss Specialist Group. *Standard Water Balance, NRW Performance Indicators and ILI Methodology*.
4. European Union (2000 / 2020). *Water Framework Directive (2000/60/EC)*, *Drinking Water Directive (EU) 2020/2184* & *Water Reuse Regulation (EU) 2020/741*.
5. Alliance for Water Stewardship (AWS). *International Water Stewardship Standard v2.0*.
6. T.C. Tarım ve Orman Bakanlığı. *İçme Suyu Temin ve Dağıtım Sistemlerindeki Su Kayıplarının Kontrolü Yönetmeliği*.
