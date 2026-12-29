[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Sanat Tarihi: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Sanat Tarihi · Kademe 06 Ders ve Uygulama Modülü*

> *“Kendini tanımak ve toplumu anlamak, geçmişin hafızasıyla geleceğin muhakemesini birleştirir.” — **İbn-i Haldun***

---

## 1. Kavramsal Çerçeve: İkonografik Çözümlemeden Küresel Kültür Mirası ve Belgeleme Standartlarına

**Sanat Tarihi** disiplini, mimari yapıları, görsel sanatları ve zanaat ürünlerini biçim, üslup, ikonografi ve sosyokültürel bağlamları içinde çözümler. Bununla birlikte, modern miras koruma kurumlarında, müzelerde, müzayede evlerinde, dijital sanat arşivlerinde ve araştırma merkezlerinde uzmanların yalnızca estetik yargı üretmesi yeterli değildir; **köken doğrulaması (*provenance*)**, **uluslararası koruma tüzükleri** (**Venedik Tüzüğü**, **Nara Özgünlük Belgesi**), **kontrollü sözlükler** (**Getty AAT/ULAN**) ve **dijital belgeleme/metaveri şemaları** (**VRA Core**, **CDWA**, **CIDOC-CRM**, **IIIF**) ile çalışılması beklenir.

Bu modül, sanat tarihçisinin tarihsel çözümleme gücünü küresel ölçekte tanınan envanter, koruma, etik ve akademik yayıncılık standartlarına dönüştüren uygulamalı bir yol haritası sunar.

---

## 2. Küresel Standartlar, Koruma Tüzükleri ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Dünya Mirası & Koruma** | **UNESCO 1972 Sözleşmesi / ICOMOS** | UNESCO / ICOMOS | *Üstün Evrensel Değer* (OUV) ölçütleri, koruma alanları ve yönetim planları. |
| **Restorasyon İlkeleri** | **Venedik Tüzüğü (1964) & Nara Belgesi (1994)** | ICOMOS / ICCROM | Minimum müdahale, ayırt edilebilirlik, geri dönüşlü onarım ve kültürel özgünlük ilkeleri. |
| **Kontrollü Sözlükler** | **Getty Vocabularies (`AAT`, `ULAN`, `TGN`)** | Getty Research Institute | Sanat/mimarlık terimleri (`AAT`), sanatçı otorite kayıtları (`ULAN`) ve tarihsel yer adları (`TGN`). |
| **Kataloglama Şemaları** | **CDWA / VRA Core 4.0** | Getty / VRA | Sanat eseri–görsel imge ilişkisini (*work vs. image*) ayıran standart metaveri modelleri. |
| **Anlamsal Ontoloji** | **CIDOC-CRM (ISO 21127)** | ISO / ICOM-CIDOC | Eser, banî, usta, mekân ve dönemsel müdahaleleri bağlantılı veri (*linked data*) olarak modeller. |
| **Görsel Yayın** | **IIIF** (*Image & Presentation API*) | IIIF Consortium | Yüksek çözünürlüklü yazma, fresk ve mimari planların katmanlı/açıklamalı web yayını. |
| **Ulusal Mevzuat** | **2863 S.K. / Koruma Kurulu İlkeleri** | T.C. Kültür ve Turizm Bakanlığı | Taşınmaz/taşınır kültür varlıklarının tescili, rölöve-restitüsyon-restorasyon onay süreçleri. |
| **Akademik Atıf & Etik** | **Chicago 17 / İSNAD / KVKK & Telif** | UCP / İSNAD | Sanat eserlerinde fotoğraf izni, kaynakça tutarlılığı ve saha görsel verisi hakları. |

**Venedik Tüzüğü'nün Dört Temel Müdahale Kriteri:** (1) *Belgeleme önceliği* (müdahale öncesi durumun tam kaydı), (2) *Minimum müdahale* (gerekli olanın ötesine geçmemek), (3) *Ayırt edilebilirlik* (yeni eklerin özgün dokudan dikkatli gözle ayrılması, ancak bütünlüğü bozmaması), (4) *Geri dönüşlülük* (*reversibility* — gelecekte daha ileri tekniklere alan bırakmak).

---

## 3. Uçtan Uca Belgeleme, Dijital Arşivleme ve Kürasyon Akışı

```mermaid
flowchart LR
    A["Saha Tespiti & Rölöve\n(Lazer Tarama, Fotogrametri)"] --> B["Üslup & İkonografi Analizi\n(Panofsky: Ön / İkonografik / İkonolojik)"]
    B --> C["Otorite & Kontrollü Terim\n(Getty AAT / ULAN / TGN)"]
    C --> D["Metaveri & Arşiv\n(VRA Core / CDWA / CIDOC-CRM)"]
    D --> E["Koruma & Yasal Değerlendirme\n(Venedik Tüzüğü / Nara / 2863 S.K.)"]
    E --> F["Yayın & Dijital Sergi\n(IIIF, Chicago 17 / İSNAD)"]
```

---

## 4. Örnek Sertifikasyon ve Sınav Hazırlık Planı

1. **Kuramsal Yaklaşımlar, Dönemler ve Kavramlar (%30):** Erwin Panofsky'nin üç katmanlı ikonografik–ikonolojik yöntemi, Heinrich Wölfflin'in biçimsel karşıtlıkları (çizgisel/ressamca, düzlemsel/derinlikli), görsel kültür kuramı ve sanatın toplumsal tarihi.
2. **Belgeleme ve Araştırma Yöntemleri (%25):** Birincil kaynak (kitabe, vakfiye, arşiv çizimi, seyahatname) eleştirisi, tarihlendirme yöntemleri, **Getty AAT/ULAN** sorgulama ve **QGIS** ile tarihsel coğrafi haritalama.
3. **Koruma Değerlendirmesi ve Analiz (%25):** Vaka üzerinden **Venedik Tüzüğü** ve **Nara Belgesi** ölçütleriyle hatalı onarım/rekonstrüksiyon eleştirisi; özgünlük katmanlarını (biçim, malzeme, işçilik, konum, kullanım) ayrıştırma.
4. **Etik, Telif ve Akademik Yazım (%20):** Görsel kullanım izinleri (kamu malı vs. telifli çağdaş eser/müze çekim hakkı), **Chicago 17 (Notes & Bibliography)** veya **İSNAD** atıf düzeni.

---

## 5. Çözümlü Uygulama Atölyesi: VRA Core 4.0 + Getty AAT Eser Künyeleme ve Özgünlük Analizi

**Senaryo:** 13. yüzyıl Anadolu Selçuklu dönemine tarihlenen taş taçkapılı bir medrese için dijital kültür envanteri kaydı oluşturulacaktır.

**Adım 1 — Eser (*Work*) ve Görsel (*Image*) Ayrımı (VRA Core 4.0):** Dijital arşivde **anıtın kendisi** ile **onu 2026'da çeken fotoğraf** iki ayrı kayıt katmanı olarak tutulmalıdır; böylece 1950'li yıllara ait bir cam negatif ile güncel fotogrametri çıktısı aynı `Work` kimliğine bağlanır.

**Adım 2 — Kontrollü Metaveri Tablosu:**

| VRA Core 4.0 Alanı | Getty / Standart Kaynağı | Örnek Değer |
| :--- | :--- | :--- |
| `work.title` | Yerleşik Ad | Çifte Minareli Medrese Taçkapısı (örnek kayıt) |
| `work.type` | **Getty AAT** | `portals (architecture)` / taçkapı (*portal*) |
| `work.material` | **Getty AAT** | `ashlar` (kesme taş), `brick` (tuğla), `glazed tile` (çini) |
| `work.technique` | **Getty AAT** | `relief (sculpture)` / yüksek kabartma taş işçiliği |
| `work.location` | **Getty TGN** | Anadolu / Erzurum (koordinat ve tarihî idari birim notuyla) |
| `work.date` | ISO 8601 / Tarih aralığı | `1271` (veya kitabeye dayalı geç 13. yüzyıl; belirsizlik işaretlenir) |
| `image.date` | ISO 8601 | `2026-05-14` (fotoğrafçı, odak/ölçek cetveli ve telif lisansı belirtilir) |

**Adım 3 — Koruma Eleştirisi (Venedik Tüzüğü & Nara Testi):**
- Eğer yıpranmış geometrik mukarnas yüzeyinin eksik parçaları eski fotoğraf/kalıntı kanıtı **olmadan** tamamen yeni taşla doldurulup eskitilmişse, bu uygulama Venedik Tüzüğü **Madde 9** (*“varsayımın başladığı yerde onarım durmalıdır”*) ve **Madde 12** (*ayırt edilebilirlik*) ilkelerini ihlal eder.
- Doğru yaklaşım: Yapısal sağlamlaştırma sonrası yalnızca belgelenebilir kısımların geri dönüşlü malzemeyle tamamlanması ve dijital ortamda (IIIF / 3B model) varsayımsal restitüsyonun ayrı katman olarak sunulmasıdır.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Restorasyonun amacı eseri ilk yapıldığı günkü ‘yepyeni’ hâline döndürmektir.”** — *Eleştiri:* Çağdaş koruma kuramı (**Brandi**, **Venedik Tüzüğü**) eserin tarihsel zaman katmanlarını ve patinasını özgün belgesel değer sayar; kanıtsız “yeni gibi yapma” (*rekonstrüksiyon*) tarihsel sahtecilik riski taşır.
2. **“İnternette herkese açık her müze fotoğrafı akademik veya ticari yayında serbestçe kullanılabilir.”** — *Eleştiri:* Eser kamu malı (*public domain*) olsa bile üç boyutlu mimari/heykelin fotoğrafı fotoğrafçının veya kurumun telif/erişim koşullarına tabi olabilir. Lisans (`CC0`, `CC BY`, *All Rights Reserved*) her zaman doğrulanmalıdır.
3. **“Serbest metinle etiketleme (`portal`, `kapı`, `giriş`, `cümle kapısı`) dijital arşiv için yeterlidir.”** — *Eleştiri:* Eş anlamlıların kontrolsüz kullanımı aramada veri kaybına neden olur. **Getty AAT** gibi hiyerarşik kontrollü sözlükler tekil kavram kimliğiyle çok dilli erişilebilirlik sağlar.
4. **“Fotogrametri ve 3B tarama geleneksel sanat tarihi ve rölöve gözlemini gereksiz kılar.”** — *Eleştiri:* Lazer tarama geometriyi yakalar ancak taşçılık izlerini, onarım evrelerini ve kitabe anlamını ancak uzman sanat tarihçisinin saha okuması yorumlayabilir.

---

## 7. Kariyer Merdiveni ve Profesyonel Portfolyo Kontrol Listesi

| Seviye | Unvan Örnekleri | Beklenen Yetkinlik / Belge | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- | :--- |
| **Giriş (L3–L4)** | Araştırma Uzmanı / Envanter & Arşiv Görevlisi | Lisans + VRA Core / AAT / QGIS | Eser künyeleme, görsel hakları, literatür tarama ve sergi desteği. |
| **Kıdemli (L5)** | Küratör / Koruma Proje Uzmanı / Eksper | Yüksek Lisans + CIDOC-CRM / 2863 Mevzuat | Köken araştırması, katalog editörlüğü, sergi ve koruma raporları. |
| **Lider (L6)** | Müze/Galeri/Dijital Arşiv Müdürü | Kurumsal Strateji + ICOMOS/UNESCO Ağı | Büyük sergi programları, hibe yönetimi ve çok disiplinli ekip liderliği. |
| **Akademik (L7+)** | Sanat Tarihçisi / Öğretim Üyesi / Kurul Üyesi | Doktora + Uluslararası Monograf | Kuramsal sanat tarihi, miras politikası ve koruma kurulu danışmanlığı. |

**Portfolyo Doğrulama Kontrol Listesi:**
- [ ] **Açıklamalı Bibliyografya:** Seçili dönem/üslup üzerine en az 15 birincil ve ikincil kaynağın eleştirel sentezi.
- [ ] **VRA Core / Getty Envanter Dosyası:** En az 10 eser/anıt için `Work–Image` ayrımı yapılmış kontrollü metaveri tablosu.
- [ ] **Koruma veya İkonografi Vaka Raporu:** Venedik Tüzüğü ve Panofsky yöntemiyle hazırlanmış saha/arşiv analizi.
- [ ] **Dijital Harita / Ağ Görselleştirmesi:** QGIS veya Gephi ile sanatçı/banî/atölye ağını gösteren çıktı.

---

## 8. Öz Değerlendirme Soruları

1. **Soru:** **Venedik Tüzüğü (1964)** ile **Nara Özgünlük Belgesi (1994)** arasındaki temel felsefi genişleme nedir?
   *İpucu:* Batılı taş/kâgir merkezli malzeme özgünlüğünden, ahşap/yaşayan kültürlerdeki teknik ve kültürel özgünlük boyutuna geçişi açıklayın.
2. **Soru:** Bir dijital sanat arşivinde **VRA Core 4.0**'ın `Work` ve `Image` kayıtlarını birbirinden ayırması neden kritik bir veri tasarımı kararıdır?
   *İpucu:* Aynı eserin farklı tarihlerde çekilmiş, farklı telif ve çözünürlüğe sahip onlarca fotoğrafını ve restorasyon öncesi/sonrası karşılaştırmasını düşünün.
3. **Soru:** **Panofsky**'nin ikonografik ve ikonolojik çözümleme basamaklarını somut bir tablo veya kabartma örneği üzerinde ayırt edin.
   *İpucu:* Ön-ikonografik (görünen motif), ikonografik (bilinen öykü/simge) ve ikonolojik (dönemin zihniyet/kültür anlamı) katmanlarını sıralayın.
4. **Soru:** **Getty AAT**, **ULAN** ve **TGN** sözlüklerinin her biri bir sanat tarihi veri tabanında hangi tür otorite verisini standartlaştırır?
   *İpucu:* Kavram/nesne terimleri, kişi/kurum adları ve tarihsel/coğrafi yer adlarını eşleştirin.
5. **Soru:** Bir tarihî yapının eksik kısımlarının belge olmadan “ilk hâline uygun” biçimde tamamlanması hangi uluslararası koruma ilkeleriyle çelişir?
   *İpucu:* Varsayımın başladığı yerde durma, belgeleme zorunluluğu ve ayırt edilebilirlik kurallarını belirtin.

---

## Kaynakça

- **ICOMOS.** *International Charter for the Conservation and Restoration of Monuments and Sites (The Venice Charter, 1964)* & *The Nara Document on Authenticity (1994).*
- **UNESCO.** *Convention Concerning the Protection of the World Cultural and Natural Heritage.* Paris, 1972.
- **Getty Research Institute.** *Getty Vocabularies (AAT, ULAN, TGN) & Categories for the Description of Works of Art (CDWA).*
- **Visual Resources Association (VRA).** *VRA Core 4.0 Data Standard.*
- **ISO 21127:2023.** *CIDOC Conceptual Reference Model.* ISO.
- **Panofsky, E.** *Studies in Iconology: Humanistic Themes in the Art of the Renaissance.* Oxford University Press, 1939.
- **T.C. Kültür ve Turizm Bakanlığı.** *2863 Sayılı Kültür ve Tabiat Varlıklarını Koruma Kanunu.*
