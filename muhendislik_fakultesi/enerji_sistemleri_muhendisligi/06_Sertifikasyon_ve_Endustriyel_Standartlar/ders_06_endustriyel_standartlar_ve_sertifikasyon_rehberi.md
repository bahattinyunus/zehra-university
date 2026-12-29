[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Enerji Sistemleri Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Enerji Sistemleri Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Enerji dönüşümünde bir kilowatt-saatlik tasarruf veya bir megawattlık yenilenebilir kapasite; ancak ölçme-doğrulama protokolü, şebeke kodu ve karbon sertifikasıyla bankable (finanse edilebilir) bir varlığa dönüşür.”*

Bu modül, **Enerji Sistemleri Mühendisliği** (güneş/rüzgar santralleri, enerji verimliliği, depolama/BESS, hidrojen, akıllı şebeke ve enerji ekonomisi) birikimini küresel ISO 50001, IEC yenilenebilir enerji standartları, şebeke bağlantı yönetmelikleri ve ulusal Enerji Yöneticisi / EVD yetkinliklerine dönüştürür.

---

## 1. Küresel ve Ulusal Enerji Standartları Matrisi

| Kategori | Standart / Yönetmelik / Sertifika | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Enerji Yönetim Sistemi** | **TS EN ISO 50001:2018** | ISO / TSE | Kurumsal enerji gözden geçirme, EnPI göstergeleri, baz çizgisi ve sürekli tasarruf. |
| **Enerji Etüdü & M&V** | **EN 16247 · ISO 50002 · IPMVP** | CEN / ISO / EVO | Sanayi ve bina enerji etütleri ile tasarruf ölçme ve doğrulama protokolü. |
| **Güneş PV Standartları** | **IEC 61215 · IEC 61730 · IEC 62446** | IEC | PV modül tasarım/güvenlik kalifikasyonu ve santral devreye alma testi. |
| **Rüzgar Türbini Standartları** | **IEC 61400 Serisi** | IEC | Rüzgar sınıfı, yük analizi, güç eğrisi ve şebeke kalite doğrulaması. |
| **Batarya Depolama (BESS)** | **UL 9540 / 9540A · IEC 62933 · NFPA 855** | UL / IEC / NFPA | Termal kaçak yayılım testi, yangın güvenliği ve şebeke depolama performansı. |
| **Şebeke Bağlantı & Kalite** | **IEEE 1547 · TEİAŞ Şebeke Yönetmeliği** | IEEE / EPDK | Düşük gerilim geçiş (LVRT), frekans-güç tepkisi ve lisanssız/lisanslı bağlantı. |
| **Ulusal Yetki & Mesleki Belge** | **Enerji Yöneticisi · CEM (AEE) · EKB** | ETKB / AEE | 5627 sayılı Kanun kapsamında zorunlu enerji yönetimi ve etüt-proje belgesi. |
| **Yenilenebilir & Yeşil Sertifika** | **I-REC · YEK-G · ISO 14064 · RFNBO** | I-REC / EPİAŞ / AB | Yenilenebilir elektrik köken garantisi ve yeşil hidrojen sertifikasyonu. |

---

## 2. Sertifikasyon, Enerji Etüdü ve Şebeke Uyum Alanları

1. **ISO 50001 ve IPMVP Doğrulama (%25):** Önemli enerji kullanıcılarının (SEU) tespiti, çok değişkenli regresyonla enerji referans çizgisi (EnB), normalized tasarruf ($E_{\text{tasarruf}} = E_{\text{baz, düzeltilmiş}} - E_{\text{rapor}}$).
2. **Yenilenebilir Santral Performans & Kalifikasyon (%30):** PV'de Performans Oranı ($\text{PR}$), ışınım/sıcaklık düzeltmesi, gölgeleme/soiling analizi; rüzgarda Weibull dağılımı ve uyanıklık (*wake*) kaybı.
3. **BESS Güvenlik ve Şebeke Kodu (%25):** Lityum-iyon/LFP termal kaçak havalandırması, UL 9540A gaz/ısı salınım verisi, IEEE 1547 gerilim/frekans koruma rölesi ayarları ve NFPA 855 ayrım mesafeleri.
4. **Enerji Ekonomisi ve Finansal Sertifikasyon (%20):** LCOE (seviyelendirilmiş enerji maliyeti), NPV/IRR duyarlılık analizi, VAP (Verimlilik Artırıcı Proje) teşvik dosyaları ve YEK-G / I-REC karbon geliri.

---

## 3. Çözümlü Mühendislik Vakası: Güneş PV Santrali Performans Oranı (PR) ve LCOE Analizi

**Senaryo:** Bir fabrika çatısında kurulu $P_{\text{STC}} = 1\,000\ \text{kWp}$ (1 MWp) şebeke bağlantılı güneş PV santralinin 1 yıllık izleme verileri IEC 61724-1 standardına göre incelenmektedir. Panel düzlemine düşen yıllık toplam ışınım $H_{\text{POA}} = 1\,750\ \text{kWh/m}^2$ ($G_{\text{STC}} = 1\ \text{kW/m}^2$ referansında $1\,750$ eşdeğer güneş saati), AC tarafta ölçülen yıllık net enerji üretimi $E_{\text{AC}} = 1\,435\,000\ \text{kWh}$'tir. İlk yatırım maliyeti $\text{CAPEX} = 750\,000\ \text{USD}$, yıllık işletme-bakım maliyeti $\text{OPEX} = 15\,000\ \text{USD/yıl}$, ekonomik ömür $N = 25\ \text{yıl}$ ve iskonto oranı $r = \%8$ (panel bozulması ilk yaklaşımda ihmal edilmiş sabit model).

**Çözüm:**

1. **Özgül Verim ($Y_f$) ve Performans Oranı (PR):**
   $$Y_f = \frac{E_{\text{AC}}}{P_{\text{STC}}} = \frac{1\,435\,000\ \text{kWh}}{1\,000\ \text{kWp}} = \mathbf{1\,435\ \text{kWh/kWp}\cdot\text{yıl}}$$
   $$\text{PR} = \frac{Y_f}{H_{\text{POA}} / G_{\text{STC}}} = \frac{1\,435}{1\,750} = \mathbf{0{,}820\ (\%82{,}0)}$$
   - Modern şebeke bağlantılı PV santrallerde kabul edilebilir tipik PR bandı `%78–85` olup santral **IEC 61724-1** açısından yüksek performanslıdır. (PR `< %75` olsaydı kirlenme, inverter arızası veya PID/hotspot denetimi gerekirdi.)

2. **Sermaye Geri Kazanım Faktörü (CRF) ve Basitleştirilmiş LCOE:**
   $$\text{CRF} = \frac{r(1+r)^N}{(1+r)^N - 1} = \frac{0{,}08 \times (1{,}08)^{25}}{(1{,}08)^{25} - 1}$$
   - $(1{,}08)^{25} \approx 6{,}8485$:
     $$\text{CRF} = \frac{0{,}08 \times 6{,}8485}{5{,}8485} \approx \mathbf{0{,}09368}$$
   - Yıllıklaştırılmış toplam maliyet:
     $$C_{\text{yıllık}} = 750\,000 \times 0{,}09368 + 15\,000 = 70\,260 + 15\,000 = \mathbf{85\,260\ \text{USD/yıl}}$$
   - Seviyelendirilmiş Enerji Maliyeti (LCOE):
     $$\text{LCOE} = \frac{85\,260\ \text{USD/yıl}}{1\,435\,000\ \text{kWh/yıl}} \approx \mathbf{0{,}0594\ \text{USD/kWh}}\ (59{,}4\ \text{USD/MWh})$$

**Değerlendirme:** Şebeke sanayi tarifesinin `0,11–0,13 USD/kWh` olduğu bir pazarda çatı PV yatırımı yüksek net getiri sağlar; yıllık `%0,5` panel degradasyonu hesaba katıldığında gerçek LCOE yaklaşık `0,062–0,063 USD/kWh` bandında raporlanır.

---

## 4. Profesyonel Portfolyo Kontrol Listesi ve Kariyer Merdiveni

- [ ] **ISO 50001 / EN 16247 Enerji Etüt Raporu:** Sankey diyagramı, SEU listesi, basit geri ödeme (SGP) ve IRR tablosu.
- [ ] **PVSyst / Open-Source PV & BESS Modeli:** PR kayıp ağacı (sıcaklık, kablo, inverter, soiling) ve IEC 62446 test listesi.
- [ ] **IPMVP Tasarruf Doğrulama Dosyası:** Seçenek A/B/C/D gerekçesi, regresyon $R^2$ ve belirsizlik hesabı.
- [ ] **Şebeke Bağlantı & Karbon Raporu:** IEEE 1547 röle ayar tablosu, YEK-G/I-REC ve Kapsam 2 emisyon azaltım hesabı.

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Enerji / PV Saha / Verimlilik Müh. | SCADA takibi, fatura analizi, ön etüt ve devreye alma testleri. |
| **Kıdemli (L5)** | Senior Energy / BESS Engineer | Ayrıntılı etüt, IEC 62446/61400 doğrulama, fizibilite ve VAP dosyası. |
| **Kurmay (L6)** | Enerji Yöneticisi / Teknik Lider | Çok tesisli ISO 50001, PPA/BESS ihale şartnameleri ve şebeke uyumu. |
| **Üst Düzey (L7+)** | Enerji Direktörü / Chief Sustainability Off. | Dekarbonizasyon portfolyosu, hidrojen/depolama yatırımı ve regülasyon. |

---

## 5. Öz-Değerlendirme Soruları

1. 5627 sayılı Enerji Verimliliği Kanunu uyarınca Türkiye'de hangi tüketim (TEP/yıl) eşiğinin üzerindeki endüstriyel işletmelerin Enerji Yöneticisi ataması ve ISO 50001 uygulaması zorunludur?
2. Yukarıdaki PV santrali vakasında panel kirlenmesi nedeniyle yıllık net üretim `%12` azalarak `1.262.800 kWh`'e düşerse yeni PR ve LCOE değerleri ne olur?
3. IPMVP (Uluslararası Performans Ölçme ve Doğrulama Protokolü) Seçenek C (Tüm Tesis) ile Seçenek A (Ölçülen Parametre) hangi tür verimlilik projelerinde tercih edilir?
4. Şebeke ölçekli Lityum-iyon BESS konteynerlerinde UL 9540A testinin temel amacı nedir ve UL 9540 sertifikasından nasıl ayrılır?
5. Bir işletmenin tükettiği şebeke elektriğini YEK-G veya I-REC sertifikasıyla belgelemesi ISO 14064-1 Kapsam 2 (piyasa bazlı vs konum bazlı) raporlamasını nasıl etkiler?

---

## Kaynakça

1. ISO. (2018). *ISO 50001: Energy management systems* & (2014). *ISO 50002: Energy audits*.
2. IEC. (2021). *IEC 61724-1: Photovoltaic system performance – Monitoring* & *IEC 62446-1*.
3. Efficiency Valuation Organization (EVO). (2022). *International Performance Measurement and Verification Protocol (IPMVP)*.
4. IEEE. (2018). *IEEE Std 1547-2018: Interconnection and Interoperability of Distributed Energy Resources*.
5. UL. *ANSI/CAN/UL 9540 & UL 9540A: Energy Storage Systems and Test Method for Evaluating Thermal Runaway*.
6. T.C. Enerji ve Tabii Kaynaklar Bakanlığı. *5627 Sayılı Enerji Verimliliği Kanunu* ve *Enerji Kaynaklarının ve Enerjinin Kullanımında Verimliliğin Artırılmasına Dair Yönetmelik*.
