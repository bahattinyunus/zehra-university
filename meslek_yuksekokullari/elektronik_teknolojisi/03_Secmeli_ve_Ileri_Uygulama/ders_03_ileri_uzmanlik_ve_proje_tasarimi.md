[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Elektronik Teknolojisi: İleri Uzmanlık ve Proje Tasarımı
### *Elektronik Teknolojisi · Kademe 03 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Elektronik Teknolojisi** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları altında uçtan uca proje tasarlamasını sağlar. Kademe 03 aşamasında breadboard üzerinde çalışan basit bir demo devre yeterli değildir; artık besleme kararlılığı, termal yönetim, elektromanyetik uyumluluk (EMC/EMI), korumalı muhafaza, test edilebilirlik, malzeme listesi (BOM) ve bakım dokümantasyonuyla sahada güvenle çalışabilecek bir ürün/sistem prototipi hedeflenir.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Bakım, Onarım & Arıza Uzmanı** | Kestirimci bakım, termal/titreşim izleme, güç kartı onarımı ve kök neden analizi | Periyodik bakım planı, test noktası haritası ve arıza ağacı |
| **CAD / PCB Üretim & Montaj** | Şematik, çok katmanlı PCB yerleşimi, lehimleme toleransı ve test fikstürü | Üretime hazır Gerber/BOM/teknik resim paketi |
| **Otomasyon & Devreye Alma** | Endüstriyel sensör, PLC, motor sürücü, 24 V DC pano ve saha montajı | Devreye alma (FAT/SAT) test formu ve PLC proje arşivi |
| **DGS & Lisans Tamamlama** | Elektrik-Elektronik veya Mekatronik Mühendisliğine dikey geçiş | Matematik/fizik/devre analizi odaklı DGS çalışma planı |

<!-- uaos:gorsel -->
![Breadboard](../../../assets/lessons/breadboard.webp)

> **🔎 Kavram Odağı · Breadboard** — [Vikipedi'de oku](https://en.wikipedia.org/wiki/Breadboard)
>
> *Görsel: Guhuru · CC0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Breadboard.png)*
<!-- /uaos:gorsel -->

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Elektronik Teknolojisi** projelerinde yalnızca "devre çalıştı" demek yeterli değildir; dört kısıt birlikte optimize edilir ve ölçülür:

| Boyut | Temel Soru | Doğrulama Yöntemi |
| :--- | :--- | :--- |
| **Performans / Etki** | Gürültü, doğruluk, tepki süresi veya verimlilik hedefi sağlanıyor mu? | Osiloskop dalga şekli, multimetre ve yük altında verim ölçümü |
| **Güvenilirlik / Risk** | Ters polarite, aşırı akım, kısa devre ve ESD durumları yönetiliyor mu? | Stres testi, termal kamera izlemi ve FMEA analizi |
| **Maliyet / Kaynak** | PCB alanı, komponent bulunabilirliği, enerji ve işçilik sınırı korunuyor mu? | Fiyatlandırılmış BOM tablosu ve alternatif parça karşılaştırması |
| **Etik / Sürdürülebilirlik** | Elektriksel güvenlik (LVD/CE), RoHS uyumu ve e-atık yönetimi gözetiliyor mu? | Yalıtım/topraklama testi ve yaşam döngüsü değerlendirmesi |

### Güç Bütçesi ve Termal Doğrulama Bağıntıları
Doğrusal regülatör veya güç yarı iletkeni seçiminde harcanan güç ve jonksiyon sıcaklığı şu bağıntılarla denetlenir:

$$P_{\text{kayıp}} = (V_{\text{giriş}} - V_{\text{çıkış}}) \cdot I_{\text{yük}}, \qquad T_j = T_{\text{ortam}} + P_{\text{kayıp}} \cdot R_{\theta JA}$$

Burada $T_j$ izin verilen maksimum jonksiyon sıcaklığını aşmamalıdır; aksi hâlde ya anahtarlamalı regülatöre (buck/boost) geçilmeli ya da soğutucu (heatsink) ile $R_{\theta JA}$ düşürülmelidir.

---

## 3. İleri Proje Süreç Mimarisi

```mermaid
flowchart LR
    A["Kapsam, Şartname & İSG"] --> B["Blok Şema & LTspice Simülasyonu"]
    B --> C["KiCad Şematik, PCB & BOM"]
    C --> D["Breadboard → Prototip Montaj"]
    D --> E["Osiloskop, Termal & Stres Testi"]
    E --> F["Dokümantasyon, Maliyet & Savunma"]
```

---

## 4. Uygulamalı Proje Geliştirme Aşamaları

1. **Kapsam ve Kısıt Belgesi (Hafta 1–2):** Giriş gerilim aralığı, çıkış akımı, doğruluk toleransı, çalışma sıcaklığı ve bütçe tavanı sayısal olarak tanımlanır; kapsam dışı özellikler listelenir.
2. **Alternatif Tasarım İncelemesi (Hafta 3–5):** En az iki mimari (örneğin doğrusal regülatör vs. buck dönüştürücü veya röle vs. MOSFET anahtarlama) verim, maliyet ve gürültü matrisiyle kıyaslanır.
3. **Prototip ve Doğrulama (Hafta 6–11):** Breadboard denemeleri tamamlanıp PCB/delikli plaket veya pano prototipine geçilir. Besleme dalgalanması (ripple), akım çekimi ve sıcaklık ölçümleri kaydedilir.
4. **Final Teslim ve Savunma (Hafta 12–14):** Şematik PDF, Gerber dosyaları, kaynak kod, BOM, test günlüğü ve yönetici özeti jüriye sunulur.

---

## 5. Adım Adım Çözümlü Mühendislik Vakası

**Vaka:** Bir atölye otomasyon kartında **24 V DC** endüstriyel hattan **5 V DC / 0,8 A** mikrodenetleyici ve sensör beslemesi elde edilecektir. Ortam sıcaklığı yazın en fazla **40 °C** olmaktadır. İki çözüm değerlendiriliyor:
- *Alternatif A:* Klasik doğrusal regülatör (LM7805, TO-220, soğutucusuz $R_{\theta JA} = 65\,^\circ\text{C/W}$, $T_{j,\max} = 125\,^\circ\text{C}$).
- *Alternatif B:* Anahtarlamalı buck regülatör modülü (verim $\eta = \%88$).

**Adım 1 — Alternatif A (Doğrusal Regülatör) Isı Hesabı:**
$$P_{\text{kayıp,A}} = (24 - 5) \times 0{,}8 = 15{,}2\ \text{W}$$
Soğutucusuz jonksiyon sıcaklığı:
$$T_{j,A} = 40 + (15{,}2 \times 65) = 1.028\,^\circ\text{C} \gg 125\,^\circ\text{C}$$
Bu değer fiziksel olarak imkânsızdır; çip anında termal korumaya geçer veya yanar. Çok büyük ve pahalı bir soğutucu bile 15 W ısıyı kapalı kutuda taşımakta zorlanır.

**Adım 2 — Alternatif B (Buck Dönüştürücü) Verim ve Isı Hesabı:**
Çıkış gücü $P_{\text{çıkış}} = 5 \times 0{,}8 = 4{,}0\ \text{W}$.
Giriş gücü:
$$P_{\text{giriş}} = \frac{4{,}0}{0{,}88} \approx 4{,}55\ \text{W}$$
Harcanan kayıp gücü:
$$P_{\text{kayıp,B}} = 4{,}55 - 4{,}00 = 0{,}55\ \text{W}$$
Aynı ısıl direnç varsayılsa bile sıcaklık artışı yalnızca $0{,}55 \times 65 \approx 35{,}8\,^\circ\text{C}$ olur ($T_j \approx 75{,}8\,^\circ\text{C}$).

**Adım 3 — Koruma ve PCB Kararı:**
Alternatif B seçilir. Girişe ters polarite koruması (Schottky diyot veya P-MOSFET), aşırı akım sigortası ve TVS diyot eklenir. Ayrıca anahtarlama gürültüsünü bastırmak için analog sensör besleme hattında LC filtre ve yıldız topraklama (star ground) uygulanır.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **"Breadboard'da çalışan devre PCB'de ve sahada kesinlikle sorunsuz çalışır."** Yanlıştır. Breadboard kontakları yüksek parazitik kapasitans ve direnç taşır; öte yandan uzun kablolar ve endüstriyel motor gürültüsü sahada bambaşka EMI sorunları yaratır.
- **"Dekuplaj (bypass) kondansatörleri opsiyoneldir."** Yanlıştır. Mikrodenetleyici veya op-amp besleme pinlerinin hemen dibine konulmayan 100 nF dekuplaj kondansatörü, anlık akım darbelerinde kararsız reset ve ölçüm gürültüsüne neden olur.
- **"Sigorta yalnızca kısa devre yangınını önler, seçimi önemsizdir."** Yanlıştır. Yavaş atan veya yüksek değerli bir sigorta, yarı iletken elemanı koruyamaz; nominal yük ve inrush (kalkış) akımına göre seçilmelidir.
- **"Multimetre RMS değeri her kare/PWM sinyalde doğrudur."** Yanlıştır. Standart multimetreler sinüzoidal 50/60 Hz sinyale kalibrelidir; bozuk dalgalar için True-RMS cihaz veya osiloskop gerekir.

---

## 7. Öz Değerlendirme Soruları

1. **Verim Kıyaslaması:** 12 V kaynaktan 3,3 V / 0,5 A çekildiğinde doğrusal regülatörün elektriksel verimi yaklaşık yüzde kaç olur? *(İpucu: $V_{\text{çıkış}} / V_{\text{giriş}}$ oranını hesaplayın.)*
2. **PCB Akım Taşıma Kapasitesi:** Yüksek akım taşıyan bir bakır yolun dar çizilmesi hangi iki elektriksel/termal soruna yol açar? *(İpucu: $I^2 R$ ısınması ve gerilim düşümü.)*
3. **Topraklama Hijyeni:** Güç sürücü dönüş akımıyla hassas analog sensör dönüş akımı aynı ince bakır yoldan geçerse ne olur? *(İpucu: Ortak empedans kuplajı ve ölçüm kaymasını düşünün.)*
4. **Kestirimci Bakım:** Bir kontrol panosunda termal kamerayla gevşek klemens bağlantısı nasıl fark edilir? *(İpucu: Temas direnci artışı ve yerel sıcak nokta.)*
5. **Test Noktası Tasarımı:** Üretime gönderilen bir PCB üzerine neden açıkça etiketlenmiş `TP_GND`, `TP_5V` ve sinyal test noktaları eklenir? *(İpucu: Devreye alma ve arıza teşhis hızı açısından değerlendirin.)*

---

## 8. Önerilen İleri Araç Yığını

- **Çizim & Şema:** `FreeCAD`, `LibreCAD`, `QElectroTech`, `KiCad`
- **Simülasyon:** `LTspice`, `FluidSIM Demo`, `OpenPLC`
- **Takip & Veri:** `Excel/Sheets`, `Trello/Notion`, `Markdown`

---

## Kaynakça

- **P. Horowitz & W. Hill** — *The Art of Electronics*: Pratik devre tasarımı, gürültü azaltma ve güç yönetimi başyapıtı.
- **R. L. Boylestad** — *Introductory Circuit Analysis*: Temel devre teoremleri ve güç hesapları.
- **IPC-2221 / IPC-2152** — *Generic Standard on Printed Board Design*: PCB yol genişliği, izolasyon ve termal standartlar.
- **H. W. Ott** — *Electromagnetic Compatibility Engineering*: Topraklama, ekranlama ve EMI/EMC tasarımı.
- **M. Groover** — *Automation, Production Systems*: Endüstriyel otomasyon ve PLC entegrasyonu.
