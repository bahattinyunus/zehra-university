[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Anestezi: Temel Aksiyomlar ve Kuramsal Giriş
### *Anestezi · Kademe 01 Ders ve Uygulama Modülü*

> *“İyi uygulayıcı hastalığı tedavi eder; büyük uygulayıcı ise hastayı bütünüyle anlar ve korur.” — **William Osler***

Bu modül, **Anestezi** disiplinini ayakta tutan temel fizyolojik, farmakolojik, cihaz güvenliği ve klinik muhakeme aksiyomlarını tanıtır. Anestezi teknikerleri ve ekibi, hastanın bilincini, solunumunu ve hemodinamik dengesini geri döndürülebilir biçimde askıya alırken aynı anda hayati organ perfüzyonunu koruyan yüksek güvenilirlikli bir sistem içinde çalışır. Kademe 02–04 arasındaki tüm klinik anestezi, monitörizasyon ve acil hava yolu dersleri bu aksiyomatik zemin üzerine kurulur.

---

## 1. Epistemik Çekirdek İlkeler

- **Hasta Güvenliği ve Ön-Kontrol Kültürü (*Fail-Safe*):** Cerrahi başlangıcından önce anestezi makinesi sızıntı testi, oksijen kaynağı, aspiratör, monitör ve acil hava yolu seti mutlaka kontrol listesiyle (*checklist*) doğrulanır. "Az sonra bakarım" yaklaşımı kabul edilmez.
- **Kanıta Dayalı ve Fizyoloji Temelli Uygulama:** İlaç dozları, sıvı yönetimi ve ventilasyon ayarları yalnızca alışkanlığa değil; hastanın **ASA fiziksel durum sınıflamasına**, ağırlığına (ideal vs gerçek vücut ağırlığı), böbrek/karaciğer klirensine ve güncel kılavuzlara dayanır.
- **Biyoetik ve Sır Saklama:** Önce zarar verme (*primum non nocere*), aydınlatılmış onam doğrulaması, sterilite/enfeksiyon kontrolü ve hasta mahremiyeti mutlak sınır çizgileridir.
- **Multidisipliner Ekip İletişimi:** Kapalı döngü iletişim (*closed-loop communication*) sayesinde hekim, tekniker ve hemşire arasındaki kritik doz ve alarm aktarımlarında hata payı düşürülür.

<!-- uaos:gorsel -->
![Anestezi makinesi](../../../assets/lessons/anaesthetic_machine.webp)

> **🔎 Kavram Odağı · Anestezi makinesi** — Bir anestezi makinesi, anesteziyi başlatmak ve sürdürmek amacıyla tıbbi gazların ve inhalasyon anestezik maddelerinin taze gaz akışını oluşturmak ve karıştırmak için kullanılan tıbbi bir cihazdır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Anestezi_makinesi)
>
> *Görsel: DiverDave · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Maquet_Flow-I_anesthesia_machine.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### ASA Fiziksel Durum Sınıflaması ve Hava Yolu Riski
Ameliyat öncesi risk değerlendirmesinin evrensel dili **ASA (American Society of Anesthesiologists)** sınıflamasıdır:

| Sınıf | Tanım | Kısa Klinik Örnek |
| :---: | :--- | :--- |
| **ASA I** | Normal sağlıklı birey | Sigara kullanmayan, ek hastalığı olmayan genç hasta |
| **ASA II** | Hafif sistemik hastalık | Kontrollü hipertansiyon, gebelik, sigara içimi |
| **ASA III** | Ciddi sistemik hastalık | Kötü kontrollü diyabet, ciddi KOAH, geçirilmiş MI (>3 ay) |
| **ASA IV** | Hayatı sürekli tehdit eden hastalık | Akut MI (<3 ay), ağır sepsis, ileri kalp yetmezliği |
| **ASA V** | Cerrahi olmadan yaşaması beklenmeyen hasta | Rüptüre aort anevrizması, ağır çoklu travma |
| **ASA VI** | Beyin ölümü gerçekleşmiş organ donörü | Organ nakli için hazırlanan donör |

*(Acil cerrahi hâlinde sınıfın sonuna **"E"** eklenir, ör. `ASA IIE`.)* Hava yolu açıklığı **Mallampati skoru (I–IV)**, tiromental mesafe (`< 6 cm` zor entübasyon riski) ve boyun hareket açıklığıyla önceden değerlendirilir.

### Anestezi Makinesi Güvenlik Mekanizmaları ve MAC Kavramı
Modern anestezi cihazı hipoksik karışımı önlemek için **Pin-Index Güvenlik Sistemi** (tüp yanlış bağlanmasını engeller), **DISS** (merkezi duvar hattı), **oksijen arıza koruma valfi** (*fail-safe*), `O_2/N_2O` oranlayıcı ve **soda lime** içeren $\mathrm{CO_2}$ absorbanlı halka (*circle*) solunum devresine sahiptir.

İnhalasyon anesteziklerinin gücü **MAC (Minimum Alveoler Konsantrasyon)** ile ifade edilir: standart bir cerrahi insizyona hastaların `%50`'sinin hareketle yanıt vermediği alveoler gaz yüzdesidir (ör. yaklaşık olarak sevofluran `~%2.0`, desfluran `~%6.0`). İlacın hızlı etki başlangıcı ve uyanışı **kan:gaz dağılım katsayısıyla** ters orantılıdır (düşük katsayı = daha hızlı uyanma).

### Doz, Klirens ve Kararlı Durum İlişkisi
Sürekli intravenöz infüzyonda kararlı durum plazma derişimi ($C_{ss}$), infüzyon hızının ($R_0$) klirense ($CL$) oranıdır:

$$C_{ss} = \frac{R_0}{CL}$$

Yükleme dozu ($LD$) ise hedef derişime hızlı ulaşmak için dağılım hacmiyle ($V_d$) belirlenir: $LD = C_{\text{hedef}} \cdot V_d$.

### Bayesyen Klinik Güncelleme ve Temel Monitörizasyon
Zor hava yolu veya pulmoner emboli gibi tanısal belirsizliklerde test öncesi olasılık (*pre-test*) olabilirlik oranıyla güncellenir:

$$P(D\mid T^+) = \frac{P(T^+\mid D)P(D)}{P(T^+)}$$

Standart temel monitörizasyon beşli zinciri: **EKG**, **SpO$_2$ (nabız oksimetrisi)**, **NIBP (non-invaziv kan basıncı)**, **EtCO$_2$ (kapnografi — entübasyon doğrulamanın altın standardı)** ve **vücut sıcaklığı**.

**Kanıt Düzeyi Hiyerarşisi:** Sistematik derleme / Meta-analiz > Randomize Kontrollü Çalışma (RKÇ) > Kohort > Vaka-kontrol > Uzman görüşü.

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart TD
    A["Preoperatif Değerlendirme (ASA & Mallampati)"] --> B["Anestezi Makinesi & İlaç Kontrol Listesi"]
    B --> C["Temel Monitörizasyon: EKG, SpO2, NIBP, EtCO2"]
    C --> D{"Hava Yolu / Oksijenasyon Tehdidi?"}
    D -->|"Evet"| E["Acil Hava Yolu Algoritması & Yardım Çağır"]
    D -->|"Hayır"| F["İndüksiyon, İdame (MAC / TİVA) & Sıvı"]
    F --> G["Uyanma, Ekstübasyon & PACU İzlemi"]
```

---

## 4. Adım Adım Çalışılmış Klinik Hesap: İnfüzyon Hızı ve Yükleme Dozu

`70 kg` ağırlığında bir erişkin hastada hedef plazma derişimi $C_{ss} = 3\text{ mg/L}$ olacak biçimde kısa etkili bir anestezik/analjezik ajan infüzyonu planlansın. Örnek farmakokinetik parametreler: klirens $CL = 1.5\text{ L/dk}$, merkezi dağılım hacmi $V_d = 12\text{ L}$.

1. **Kararlı Durum İnfüzyon Hızı ($R_0$):**
   $$R_0 = C_{ss} \times CL = 3\text{ mg/L} \times 1.5\text{ L/dk} = 4.5\text{ mg/dk}$$
   Saatlik eşdeğeri: $4.5 \times 60 = 270\text{ mg/saat}$.
2. **Enjektör Pompası Akış Hızı:** Hazırlanan çözeltinin derişimi `10 mg/mL` ise pompa hızı:
   $$\frac{270\text{ mg/saat}}{10\text{ mg/mL}} = 27.0\text{ mL/saat}$$
3. **Yükleme Dozu (Bolus):** Dağılım hacmine göre hızlı başlangıç dozu:
   $$LD = C_{\text{hedef}} \times V_d = 3 \times 12 = 36\text{ mg}\quad (\text{yani } 3.6\text{ mL})$$
4. **Güvenlik ve Birim Kontrolü:** `mg/L` × `L/dk` → `mg/dk`; `mg/saat` ÷ `mg/mL` → `mL/saat`. İleri yaşlı veya hipotansif hastada duyarlılık artacağından başlangıç bolusu hekim onayıyla titre edilerek verilir ve **EtCO$_2$ / SpO$_2$ / tansiyon** yakından izlenir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **"Normal SpO$_2$ (`%98–100`) her zaman yeterli ventilasyon demektir":** Tehlikeli bir yanılgıdır. Ek oksijen alan bir hastada solunum durmuş (*apne*) olsa bile kan oksijen doygunluğu dakikalarca yüksek kalabilirken $\mathrm{CO_2}$ ölümcül düzeye yükselebilir. Ventilasyonu anında gösteren asıl ölçüt **kapnografi (EtCO$_2$)** dalgasıdır.
- **"MAC `%1.0` değeri hastanın kesinlikle hareket etmeyeceği anlamına gelir":** Hayır. `1.0 MAC` hastaların yalnızca `%50`'sinin hareketini engeller; `%95` olasılıkla hareketsizlik için yaklaşık `1.2–1.3 MAC` gerekir.
- **"Renk koduna bakmak gaz bağlantısı için yeterlidir":** Yanlış. Uluslararası renk kodları ülkeler arası farklılık gösterebilir (ör. oksijen silindiri bazı ülkelerde beyaz, bazılarında yeşil); tek güvenilir emniyet **etiket okuma + Pin-Index / DISS** mekanik kilididir.
- **"Obez hastada tüm ilaç dozları toplam vücut ağırlığıyla çarpılır":** Yanlıştır. Yağda çözünen ajanlarda dağılım hacmi artarken bazı kas gevşeticiler *ideal vücut ağırlığına (IBW)* göre hesaplanmalıdır; aşırı doz solunum derlenme süresini tehlikeli biçimde uzatır.

---

## 6. Öz Değerlendirme Soruları

1. **Entübasyon sonrası endotrakeal tüpün özofagus yerine trakeada olduğunu anında doğrulayan en güvenilir monitör verisi nedir?** *(İpucu: Sürekli dalga formlu kapnografi / $\mathrm{EtCO_2}$ eğrisini açıklayın.)*
2. **İleri yaşlı (75 yaş) ve hipotermik bir hastada inhalasyon anesteziği MAC gereksinimi genç bir erişkine göre nasıl değişir?** *(İpucu: İleri yaş ve hipoterminin MAC değerini düşürdüğünü hatırlayın.)*
3. **Verilen klinik hesapta hastanın karaciğer/böbrek yetmezliği nedeniyle klirensi yarıya düşerse (`CL = 0.75 L/dk`), aynı `C_ss` için infüzyon hızı ne olmalıdır?** *(İpucu: $R_0 = C_{ss} \times CL$ doğrusallığını kullanın.)*
4. **Soda lime $\mathrm{CO_2}$ absorbanının tükendiğini ameliyat sırasında hangi iki belirti gösterir?** *(İpucu: Renk indikatör değişimi ve inspiratuvar $\mathrm{CO_2}$ değerinin yükselmesine bakın.)*
5. **Preoperatif kontrolde `SpO_2` ölçümü normalken hastanın *ASA IIIE* olarak sınıflandırılması anestezi ekibi için ne ifade eder?** *(İpucu: Ciddi kronik sistemik hastalık ve acil cerrahi (`E`) kombinasyonunun aspirasyon/hemodinamik riskini açıklayın.)*

---

## Kaynakça

- **J. F. Butterworth, D. C. Mackey, J. D. Wasnick** — *Morgan & Mikhail's Clinical Anesthesiology* (McGraw-Hill): Anestezi pratiği ve cihaz güvenliği kanonu.
- **M. A. Gropper (ed.)** — *Miller's Anesthesia* (Elsevier): İleri anesteziyoloji ve farmakokinetik referans.
- **J. E. Hall** — *Guyton and Hall Textbook of Medical Physiology* (Elsevier): Solunum ve dolaşım fizyolojisi.
- **B. G. Katzung** — *Basic & Clinical Pharmacology* (McGraw-Hill): İlaç güvenliği ve klirens ilkeleri.
- **TARD** — *Türk Anesteziyoloji ve Reanimasyon Derneği Klinik Uygulama Kılavuzları*: Ulusal monitörizasyon ve hava yolu standartları.
