[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Sosyal Hizmet: İleri Uzmanlık ve Proje Tasarımı
### *Sosyal Hizmet · Kademe 03 Ders ve Uygulama Modülü*

> *“Kendini tanımak ve toplumu anlamak, geçmişin hafızasıyla geleceğin muhakemesini birleştirir.” — **İbn-i Haldun***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Sosyal Hizmet** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları (etik kurul onayı, kırılgan gruplarla çalışma güvenliği, sınırlı kamu/STK bütçesi, çoklu kurum koordinasyonu ve ölçülebilir toplumsal etki) altında uçtan uca proje tasarlamasını sağlar. Sosyal hizmette ileri proje tasarımı yalnızca rapor yazmak değil; insan hakları, sosyal adalet ve güçlendirme (*empowerment*) ilkelerini kanıta dayalı müdahale mantığıyla (*Mantıksal Çerçeve / Değişim Kuramı / *Theory of Change**) sahaya taşımaktır.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

Kademe 03 öğrencisi aşağıdaki dört uzmanlaşma hattından birini seçerek 14 haftalık özgün bir araştırma veya uygulamalı müdahale projesi geliştirir:

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Nitel / Saha ve Toplumsal Belgeleme** | Derinlemesine görüşme, odak grup, anlatı analizi ve kurumsal etnografi | Kodlama matrisi ve yayınlanabilir nitel araştırma makalesi |
| **Nicel / Program Değerlendirme & Psikometri** | Ölçek geçerliği, ön-son test müdahale değerlendirmesi ve yoksulluk/refah göstergeleri | Açık analiz betikli veri seti ve etki değerlendirme raporu |
| **Dijital Sosyal Hizmet & Hizmet Haritalama** | Kırılgan gruplar için erişilebilirlik haritalaması, vaka izleme sistemleri ve dijital kapsayıcılık | `QGIS` / ağ haritalı dijital erişim analizi ve hizmet arayüz taslağı |
| **Kamu Politikası & Toplumsal Müdahale Tasarımı** | Çocuk koruma, göç, yaşlılık, engellilik, afet sonrası psikososyal destek | Mantıksal Çerçeve (*LogFrame*) ve uygulamalı politika dosyası |

### 1.1 Mantıksal Çerçeve ve Müdahale Değerlendirme Mantığı
Toplumsal müdahalelerde **girdi → faaliyet → çıktı → sonuç → uzun vadeli etki** zinciri net biçimde ayrıştırılır. Program etkisini nesnelleştirmek için mümkünse ön-son test ve karşılaştırma grubu içeren **Farkların Farkı (*Difference-in-Differences*)** modeli kullanılır:

$$\widehat{\delta} = (\bar{Y}_{\text{müdahale, son}} - \bar{Y}_{\text{müdahale, ilk}}) - (\bar{Y}_{\text{kontrol, son}} - \bar{Y}_{\text{kontrol, ilk}})$$

Bu yaklaşım, zaman içinde kendiliğinden oluşan genel eğilimleri (ör. mevsimsel istihdam artışı) programın gerçek katkısından ayırır.

---

## 2. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **Sosyal Hizmet** projelerinde yalnızca “iyi niyetli yardım” yeterli değildir; aşağıdaki dört kısıt dengeli ve şeffaf biçimde doğrulanır:

| Boyut | Temel Soru | Doğrulama Yöntemi |
| :--- | :--- | :--- |
| **Toplumsal Etki / Performans** | Müdahale hedef grupta ölçülebilir güçlenme ve refah artışı yaratıyor mu? | Ön-son test ölçeği, `LogFrame` KPI'ları, katılımcı geri bildirimi |
| **Güvenilirlik / Risk & Koruma** | İkincil travmatizasyon, etiketlenme veya hizmet sürekliliği kesintisi önleniyor mu? | Risk analizi, güvenlik planı, kriz sevk (*referral*) protokolü |
| **Maliyet / Kaynak Etkinliği** | Zaman, hibe bütçesi, süpervizyon ve saha personeli kapasitesi gerçekçi mi? | Maliyet-çıktı bütçesi ve alternatif müdahale karşılaştırması |
| **Etik / İnsan Hakları & Gizlilik** | Aydınlatılmış onam, kırılgan grup koruması ve KVKK/GDPR tam sağlanıyor mu? | Etik kurul dosyası, anonimleştirme ve veri imha planı |

```mermaid
flowchart TD
    A["İhtiyaç Analizi & Paydaş Katılımı\n(Kırılgan Grup Sesini Dahil Etme)"] --> B["Değişim Kuramı & LogFrame\n(Hedef, Göstergeler, Riskler)"]
    B --> C["Etik Onay & Güvenlik Protokolü\n(Onam, Anonimlik, Sevk Ağı)"]
    C --> D["Alternatif Müdahale Seçimi\n(Ön-Test / Pilot Çalışma)"]
    D --> E["Veri Toplama & Karma Analiz\n(Nitel Kodlama + Nicel Ölçek)"]
    E --> F["Politika Özeti, Jüri Savunması\nve Sürdürülebilirlik Devri"]
```

---

## 3. Uygulamalı Proje Geliştirme Aşamaları (14 Hafta)

1. **Kapsam, Etik ve Kısıt Belgesi (Hafta 1–2):** Problem tanımı, ekosistem analizi (mikro-mezzo-makro), ölçülebilir başarı kriterleri, etik kurul başvurusu ve kapsam dışı maddeler netleştirilir.
2. **Alternatif Tasarım İncelemesi (Hafta 3–5):** En az iki müdahale/araştırma modeli (ör. bireysel vaka çalışması vs. topluluk temelli akran destek grubu) maliyet, erişim ve etki matrisiyle karşılaştırılıp gerekçeli seçim yapılır.
3. **Prototip, Pilot ve Doğrulama (Hafta 6–11):** Anket/görüşme formu küçük grupta pilotlanır, nitel kodlama güvenilirliği (kodlayıcılar arası uyum) veya müdahale protokolü iterasyonlarla revize edilir.
4. **Final Teslim ve Savunma (Hafta 12–14):** Rapor, anonimleştirilmiş analiz dosyaları, politika notu ve 2 sayfalık yönetici özeti akran/jüri değerlendirmesine sunulur.

---

## 4. Adım Adım Atölye Vakası: Afet Sonrası Psikososyal Destek Programı Değerlendirmesi

**Senaryo:** Deprem sonrası geçici barınma alanında yaşayan gençlere yönelik 8 haftalık bir **topluluk temelli dayanıklılık ve sosyal uyum programı** tasarlanmıştır. Programın bütçesi $360.000\,\mathrm{TL}$ olup $120$ gence ulaşılması hedeflenmektedir. Başarı ölçütü olarak **Algılanan Sosyal Destek Ölçeği** ($12$–$84$ puan) kullanılmış; müdahale grubunda ($n=60$) ön test ortalaması $41{,}0$, son test $56{,}5$ olurken, karşılaştırma grubunda ($n=60$) ön test $40{,}5$, son test $44{,}0$ ölçülmüştür.

**Adım 1 — Birey Başına Maliyet:**
$$\text{Birim Maliyet} = \frac{360.000}{120} = \mathbf{3.000\,\mathrm{TL/gen\ddot{c}}}$$

**Adım 2 — Farkların Farkı (Net Program Etkisi):**
- Müdahale grubu değişimi: $56{,}5 - 41{,}0 = +15{,}5$ puan.
- Karşılaştırma grubu değişimi (doğal toparlanma/diğer hizmetler): $44{,}0 - 40{,}5 = +3{,}5$ puan.
$$\widehat{\delta} = 15{,}5 - 3{,}5 = \mathbf{+12{,}0\,\text{puan}}$$

**Adım 3 — Etki ve Risk Yorumu:** Zamanla oluşan doğal iyileşme ($+3{,}5$ puan) ayrıştırıldıktan sonra bile program net $+12{,}0$ puanlık anlamlı artış üretmiştir (puan başına maliyet $= 3000 / 12 = 250\,\mathrm{TL}$). Ayrıca nitel odak grup görüşmelerinde 2 katılımcıda akut travma belirtisi saptandığında proje ekibi doğrudan klinik psikoloji/psikiyatri sevk protokolünü devreye almalıdır (**sınırların bilincinde çalışma**).

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Sosyal hizmet projesi sadece ayni yardım (gıda/nakit) dağıtım planıdır.”**  
   *Eleştirel Analiz:* Acil kriz anında temel ihtiyaç gidermek zorunludur; ancak uzun vadeli sosyal hizmet, birey ve topluluğun kendi haklarına erişebilmesini ve sürdürülebilir bağımsızlığını hedefleyen **yapısal güçlendirme** yaklaşımıdır.
2. **“Örneklem sayısı ne kadar büyükse nitel araştırma o kadar bilimseldir.”**  
   *Eleştirel Analiz:* Nitel araştırmada hedef istatistiksel temsil değil **anlam derinliği ve veri doygunluğu**dur (*saturation*). İyi seçilmiş 12–20 derinlemesine görüşme, yüzeysel 200 sorudan çok daha güçlü kuramsal içgörü sağlayabilir.
3. **“Yardım alan gruptan onam almak prosedürel formalitedir.”**  
   *Eleştirel Analiz:* Yardıma bağımlı müracaatçılar “hayır dersem hizmet kesilir” kaygısı yaşayabilir (*güç asimetrisi*). Gerçek aydınlatılmış onam, katılımın hizmet erişimini etkilemeyeceğini açıkça güvenceye almalıdır.
4. **“Programın sonunda katılımcıların ‘çok memnun kaldık’ demesi etkinliğin kanıtıdır.”**  
   *Eleştirel Analiz:* Memnuniyet anketi nezaket ve sosyal istenirlik yanlılığı taşır; gerçek etki için başlangıç-bitiş karşılaştırmalı işlevsel göstergeler ve mümkünse 3–6 aylık takip ölçümü gerekir.

---

## 6. Öz Değerlendirme Soruları

1. **Mantıksal Çerçevede (*LogFrame*) ‘çıktı’ (*output*) ile ‘sonuç’ (*outcome*) arasındaki farkı bir çocuk koruma projesi üzerinden örneklendirin.**  
   *İpucu: “200 ebeveyne atölye verildi” (çıktı) ile “riskli hanelerde bakım veren stres skorunun %25 düşmesi” (sonuç) ayrımını yapın.*
2. **Kırılgan gruplarla yapılan bir saha araştırmasında güç asimetrisini azaltmak için onam sürecine hangi iki güvenceyi eklersiniz?**  
   *İpucu: Hizmetten kopmama garantisi, geri çekilme hakkı ve bağımsız anlaşılır dil/tercüman desteğini yazın.*
3. **Bir müdahale projesinde karşılaştırma grubu yoksa neden ‘Farkların Farkı’ ($\widehat{\delta}$) hesaplanamaz ve alternatif olarak hangi değerlendirme önlemi alınır?**  
   *İpucu: Olgunlaşma ve dış olay etkisini kontrol etme zorunluluğunu ve karma yöntem/çoklu zaman noktası tasarımını tartışın.*
4. **Yukarıdaki vaka çalışmasında 20 genç programı yarıda bıraktıysa (*attrition*) sonuçların yorumu neden dikkat gerektirir?**  
   *İpucu: Hayatta kalma/seçim yanlılığı (*attrition bias*) ve *intention-to-treat* yaklaşımını açıklayın.*
5. **Kademe 03 projenizde `QGIS` veya ağ analizi (`Gephi`) kullanmak sosyal politika kararına nasıl somut katkı sunar?**  
   *İpucu: Hizmet çölü bölgeleri, ulaşım engeli ve kurumlar arası sevk darboğazlarını görünür kılmayı vurgulayın.*

---

## 7. Önerilen İleri Araç Yığını

- **Kaynakça & Bilgi:** `Zotero`, `Obsidian`, `Tropy` (belge ve arşiv yönetimi)
- **Nitel & Nicel Analiz:** `Taguette/NVivo`, `Jamovi`, `R`, `Voyant Tools`
- **Mekânsal & Ağ:** `QGIS`, `Gephi`, `TimelineJS`, `Python`

---

## Kaynakça

- Rubin, A., & Babbie, E. R. (2017). *Research Methods for Social Work* (9th ed.). Cengage Learning.
- Payne, M. (2020). *Modern Social Work Theory* (5th ed.). Red Globe Press.
- Rossi, P. H., Lipsey, M. W., & Henry, G. T. (2019). *Evaluation: A Systematic Approach* (8th ed.). SAGE.
- Creswell, J. W., & Poth, C. N. (2018). *Qualitative Inquiry and Research Design* (4th ed.). SAGE.
- IFSW & IASSW. (2018). *Global Social Work Statement of Ethical Principles*. International Federation of Social Workers.
- Mertens, D. M. (2020). *Research and Evaluation in Education and Psychology* (5th ed.). SAGE.
