[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Gemi Makineleri İşletme: İleri Uzmanlık ve Proje Tasarımı
### *Gemi Makineleri İşletme · Kademe 03 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Kademe 00–02 boyunca kazanılan termodinamik, akışkanlar mekaniği, elektroteknik ve vardiya emniyeti temelleri, bu ileri uygulama modülünde gerçek bir gemi makine dairesi problemini uçtan uca çözmeye odaklanır. Gemi makineleri işletmesinde ileri uzmanlık; yalnızca bir pompayı sökmek veya bir sensörün kablosunu değiştirmek değil, enerji verimliliği, arıza olasılığı, yedek parça maliyeti ve MARPOL çevresel sınırları arasındaki çok boyutlu ödünleşimleri (*trade-off*) veriyle yönetebilmektir. Bu modül, öğrencinin seçtiği uzmanlaşma hattında savunulabilir, ölçülebilir ve tersane ya da işletme ortamına doğrudan uygulanabilir bir bitirme projesi tasarlamasını sağlar.

---

## 1. Epistemik Çekirdek ve İleri Uzmanlaşma Hatları

İleri düzey bir teknik proje, "çalışıyor" demenin ötesinde "neden bu mimari seçildi, sınır koşullarında nasıl davranır ve yaşam döngüsü boyunca nasıl izlenir?" sorularına yanıt vermelidir. Gemi makineleri işletme öğrencileri Kademe 03 aşamasında dört ana uzmanlaşma hattından birinde derinleşir.

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Kestirimci Bakım & Arıza Teşhisi** | Titreşim analizi, termal kamera, yağ tribolojisi ve FMEA | Veri tabanlı periyodik ve durum bazlı bakım planı |
| **Enerji Verimliliği & Atık Isı** | Atık ısı geri kazanımı, eşanjör hesabı, EEXI/CII uyumu | Enerji denge modeli ve tasarruf raporu |
| **Otomasyon, Alarm & Devreye Alma** | PLC/SCADA sensör döngüleri, PID kontrol ve emniyet kilitleme | Devreye alma test formu ve P&ID şeması |
| **DGS & İleri Mühendislik Geçişi** | Gemi makineleri işletme mühendisliği lisans hazırlığı | Modelleme destekli teknik proje ve analiz dosyası |

Seçilen hat ne olursa olsun her proje, gemideki diğer sistemlerle etkileşimini hesaba katmalıdır. Örneğin ana makinenin egzoz gazından daha fazla ısı çekmek amacıyla eklenen bir ekonomizer, egzoz geri basıncını artırarak turboşarj verimini düşürebilir ve baca sıcaklığını çiğ noktasının altına indirip asit korozyonu başlatabilir. Sistem düşüncesi, ileri uzmanlığı teknisyenlikten mühendislik düzeyine taşıyan temel eşiktir.

---

## 2. Ödünleşim Modelleri, Güvenilirlik ve Tasarım Doğrulama Çerçevesi

### Güvenilirlik, MTBF ve Kullanılabilirlik (Availability)

Bakım ve proje tasarımında bir sistemin ne kadar süre arızasız çalıştığını ölçmek için **Ortalama Arızalar Arası Süre** ($\mathrm{MTBF}$) ve **Ortalama Onarım Süresi** ($\mathrm{MTTR}$) metrikleri kullanılır. Sistemin görevde hazır bulunma olasılığını ifade eden içsel kullanılabilirlik ($A$):

$$A = \frac{\mathrm{MTBF}}{\mathrm{MTBF} + \mathrm{MTTR}}$$

Kısa bir onarım süresi kadar arızanın tekrar etme sıklığını azaltmak da kritiktir. Bir gemi yardımcı jeneratörünün $\mathrm{MTBF}$'sini yükseltmek, kestirimci bakım ve doğru yağlama analiziyle sağlanırken; $\mathrm{MTTR}$'yi düşürmek standartlaştırılmış bakım prosedürleri, yedek parça envanteri ve kolay erişilebilir borulama tasarımıyla mümkün olur.

### Risk Öncelik Sayısı (RPN — FMEA Yaklaşımı)

Önemli proje revizyonlarında olası arıza modları **Hata Türü ve Etkileri Analizi (FMEA)** ile puanlanır:

$$\mathrm{RPN} = S \times O \times D$$

Burada $S$ (Severity/Şiddet: $1-10$) arızanın can, çevre veya ekipman üzerindeki etkisini; $O$ (Occurrence/Olasılık: $1-10$) gerçekleşme sıklığını; $D$ (Detection/Saptanabilirlik: $1-10$) arıza oluşmadan fark edilebilme zorluğunu gösterir. Yüksek RPN değerine sahip her mod (örneğin yakıt hattı kaçak alarmının devre dışı kalması), tasarım revizyonu veya ek sensörle düşürülmelidir.

### Çok Boyutlu Ödünleşim Matrisi

| Boyut | Temel Tasarım Sorusu | Doğrulama Yöntemi |
| :--- | :--- | :--- |
| **Performans / Verim** | Enerji tüketimi, debi veya basınç hedefi ölçülebilir biçimde sağlandı mı? | Isı/kütle dengesi hesabı, kıyaslama ve pilot test |
| **Güvenilirlik / Emniyet** | Yedeklilik, LOTO ve arıza emniyet (*fail-safe*) modları çalışıyor mu? | FMEA tablosu, acil durum senaryosu ve stres testi |
| **Maliyet / Kaynak** | İlk yatırım, yakıt tasarrufu ve geri ödeme süresi gerçekçi mi? | Yaşam döngüsü maliyet (LCC) ve ROI hesabı |
| **Mevzuat / Çevre** | MARPOL, SOLAS ve klas kuralları eksiksiz karşılanıyor mu? | Klas kontrol listesi ve emisyon/atık denetimi |

---

## 3. Uygulamalı Proje Geliştirme Aşamaları ve İş Akışı

Başarılı bir Kademe 03 projesi, plansız bir deneme-yanılma süreci değil, 14 haftaya yayılan aşamalı bir kapı (*stage-gate*) mimarisidir. Her kapıda bir önceki aşamanın hesapları ve şemaları belgelenip doğrulanır.

```mermaid
flowchart LR
    A["Hafta 1-2: Kapsam, Kısıt ve Başarı Ölçütleri"] --> B["Hafta 3-5: Alternatif Tasarım ve Ödünleşim Matrisi"]
    B --> C["Hafta 6-9: P&ID / CAD Model, Hesap ve FMEA"]
    C --> D["Hafta 10-12: Prototip / Simülasyon ve Test"]
    D --> E["Hafta 13-14: Final Rapor, Maliyet Analizi ve Savunma"]
    E -->|"Revizyon Gerekirse"| B
```

Birinci aşamada kapsam dışı maddeler de açıkça yazılır; böylece projenin denetlenemez biçimde büyümesi (*scope creep*) önlenir. İkinci aşamada en az iki alternatif çözüm (örneğin bir soğutma pompası için sabit hızlı pompa + kısma vanası ile frekans dönüştürücülü VFD sürücü seçeneği) aynı veri seti üzerinde karşılaştırılır. Üçüncü ve dördüncü aşamalarda model veya simülasyon sonuçları test formlarıyla belgelenir; finalde ise yeniden üretilebilir teknik dosya jüriye sunulur.

---

## 4. Adım Adım Çözümlü Örnek ve Saha Uygulaması

### Vaka: Ana Makine Deniz Suyu Soğutma Pompasında VFD (Frekans Konvertörü) Yatırım ve Kullanılabilirlik Analizi

Bir konteyner gemisinde sürekli $55\text{ kW}$ güç çeken iki adet deniz suyu soğutma pompası (1 aktif, 1 *stand-by*) vardır. Gemi yılın $6.000$ saatinde soğuk ve ılıman sularda kısmi yükte seyretmekte olup, mevcut sabit devirli sistemde debi kısma vanasıyla düşürülmektedir. Mühendis ekibi, aktif pompaya frekans dönüştürücü (VFD) ekleyerek debiyi $\%80$'e ($n_2 / n_1 = 0.80$) indirmeyi ve pompa motor verimini iyileştirmeyi önermektedir. Ekipman yatırım maliyeti $C_{\text{yat}} = 18.000\text{ USD}$, gemi jeneratörü elektrik üretim maliyeti $c_e = 0.16\text{ USD/kWh}$'dir. Ayrıca pompa grubunun tarihsel $\mathrm{MTBF} = 1.980\text{ saat}$ ve $\mathrm{MTTR} = 20\text{ saat}$ olarak ölçülmüştür.

**Adım 1 — Benzerlik Yasası ile Yeni Güç Tüketimi:**
Santrifüj pompalarda debi devirle doğrusal ($Q \propto n$), gerekli mil gücü ise devrin küpüyle orantılıdır ($P \propto n^3$):
$$P_2 = P_1 \left(\frac{n_2}{n_1}\right)^3 = 55 \times (0.80)^3 = 55 \times 0.512 = 28.16\text{ kW}$$
Pratik VFD sürücü kayıplarını ($\approx \%4$, yani $\eta_{\text{VFD}} = 0.96$) dahil ettiğimizde şebekeden çekilen güç:
$$P_{2,\text{şebeke}} = \frac{28.16}{0.96} \approx 29.33\text{ kW}$$

**Adım 2 — Yıllık Enerji ve Maliyet Tasarrufu:**
Saatlik güç kazancı $\Delta P = 55.00 - 29.33 = 25.67\text{ kW}$ olur. Yıllık $6.000$ saatlik çalışma için:
$$\Delta E = 25.67\text{ kW} \times 6.000\text{ saat} = 154.020\text{ kWh/yıl}$$
$$\Delta C_{\text{yıl}} = 154.020 \times 0.16 \approx 24.643\text{ USD/yıl}$$

**Adım 3 — Basit Geri Ödeme Süresi ve Kullanılabilirlik Kontrolü:**
$$\text{Geri Ödeme Süresi} = \frac{18.000}{24.643} \approx 0.73\text{ yıl} \approx 8.8\text{ ay}$$
Sistemin mevcut kullanılabilirliği ise:
$$A = \frac{1.980}{1.980 + 20} = 0.990 \quad (\%99.0)$$

**Adım 4 — Risk ve Tasarım Notu (FMEA Etkisi):**
VFD arızalanırsa soğutma tamamen kesilmemelidir! Bu nedenle projeye mutlaka manuel **by-pass kontaktörü** (direkt şebeke bağlantısı) eklenmeli, düşük devirde deniz suyunun boru içindeki hızı tortulaşma sınırının altına düşürülmemeli ve sürücü harmonik filtreleri jeneratör koruma sistemleriyle doğrulanmalıdır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

| Kavram Yanılgısı | Mühendislik Gerçeği | Proje Riski |
| :--- | :--- | :--- |
| *“Katalogda yazan enerji tasarrufu her gemide aynı oranda gerçekleşir.”* | Deniz suyu sıcaklığı, yük profili, boru kirliliği ve jeneratör yüklenme oranı gerçek tasarrufu ciddi biçimde değiştirir. | Gerçekçi olmayan geri ödeme hesabı ve reddedilen yatırım. |
| *“VFD eklendiğinde motorun soğutma fanı da aynı verimle çalışır.”* | Düşük devirlerde mile bağlı fanın soğutma etkisi azalır; motor sargıları aşırı ısınabilir. | Zorlamalı soğutma veya PTC termistör koruması yoksa motor yanması. |
| *“Yüksek $\mathrm{MTBF}$ tek başına yeterli bir güvenilirlik garantisidir.”* | Onarım için gerekli yedek parça gemide yoksa $\mathrm{MTTR}$ haftalara uzar ve kullanılabilirlik çöker. | Uzun süreli sefer dışı kalma (*off-hire*). |
| *“Otomasyon sistemi kurmak operatör ihtiyacını sıfırlar.”* | Yanlış kalibre edilmiş sensör, otomasyonun güvenle yanlış karar üretmesine yol açar. | Çift kontrol, manuel override ve periyodik kalibrasyon şarttır. |

Eleştirel açıdan bakıldığında ileri uzmanlık projelerinde en sık karşılaşılan zayıflık, “ideal koşul” varsayımıdır. Oysa denizcilik ortamı yüksek titreşim, tuzlu nem, yalpa hareketi ve sınırlı atölye imkânlarıyla tanımlanır. Bir tasarım ancak bu zorlu çevre koşullarına ve tek hata senaryolarına (*single-point failure*) dayandığında gerçek anlamda denizciliğe hazırdır.

---

## 6. Öz Değerlendirme Soruları

1. Bir gemi yardımcı sisteminde $\mathrm{MTBF}$ değerini değiştirmeden $\mathrm{MTTR}$'yi yarıya indirmenin sistem kullanılabilirliğine ($A$) nasıl etki ettiğini somut sayılarla gösterin.  
   *İpucu:* $A = \mathrm{MTBF} / (\mathrm{MTBF} + \mathrm{MTTR})$ formülünde örneğin $\mathrm{MTBF}=400\text{ saat}$, $\mathrm{MTTR}=20\text{ ve }10\text{ saat}$ için hesap yapın.
2. FMEA analizinde şiddet ($S$) puanı $9$ olan ancak saptanabilirlik ($D$) puanı $2$'ye düşürülen bir arıza modunun, neden hâlâ yüksek dikkat gerektirdiğini açıklayın.  
   *İpucu:* Risk öncelik sayısının (RPN) düşük çıkmasının felaket boyutundaki bir sonucu tamamen ortadan kaldırmadığını tartışın.
3. Santrifüj bir pompada debiyi $\%15$ azaltmak için kısma vanası kullanmak yerine VFD kullanmak neden çok daha yüksek enerji tasarrufu sağlar?  
   *İpucu:* Vana basınç düşürerek enerjiyi ısıya çevirirken VFD benzerlik yasasına göre doğrudan şaft gücünü azaltır.
4. Bir atık ısı geri kazanım (ekonomizer) projesi tasarlarken egzoz gazı sıcaklığını neden belirli bir alt sınırın altına indirmemelisiniz?  
   *İpucu:* Yakıt kükürt oranına bağlı asit çiğ noktasını ve boru korozyonunu göz önüne alın.
5. Önerdiğiniz bir VFD retrofit projesinde tek hata noktasını (*single-point failure*) ortadan kaldırmak için hangi elektriksel ve mekanik önlemleri projeye eklersiniz?  
   *İpucu:* *By-pass* hattı, *stand-by* pompa otomatik geçişi ve harmonik/sıcaklık korumasını belirtin.

---

## Önerilen İleri Araç Yığını ve Kaynakça

- **Çizim, Şema ve Simülasyon Araçları:** `FreeCAD`, `LibreCAD`, `QElectroTech`, `KiCad`, `LTspice`, `FluidSIM Demo`, `OpenPLC`.
- **Planlama ve Veri Takibi:** `Excel / LibreOffice Calc`, `Markdown`, `Trello / Notion`.

### Kaynakça

- **Stamatis, D. H.** — *Failure Mode and Effect Analysis (FMEA)*: Risk önceliklendirme ve RPN metodolojisi.
- **Woodyard, D.** — *Pounder's Marine Diesel Engines and Gas Turbines*: Enerji dengesi, atık ısı geri kazanımı ve kestirimci bakım.
- **IMO** — *EEXI & CII Technical Guidelines (MARPOL Annex VI)*: Gemi enerji verimliliği metrikleri ve karbon yoğunluğu göstergeleri.
- **Karassik, I. J. et al.** — *Pump Handbook*: Santrifüj pompa benzerlik yasaları ve VFD uygulamaları.
- **Ebeling, C. E.** — *An Introduction to Reliability and Maintainability Engineering*: $\mathrm{MTBF}$, $\mathrm{MTTR}$ ve kullanılabilirlik analizi.