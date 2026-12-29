[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Gazetecilik: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Gazetecilik · Kademe 06 Ders ve Uygulama Modülü*

> *“Ortam, mesajın ta kendisidir; teknolojinin biçimi toplumsal algıyı yeniden kurar.” — **Marshall McLuhan***

Bu modül, **Gazetecilik** lisans birikimini küresel ölçekte kabul gören meslek etiği bildirgelerine, teyitçilik ilkelerine (**IFCN**), basın ve telif hukuku çerçevesine (**5187 sayılı Basın Kanunu**, **5846 sayılı FSEK**), yayın ses/görüntü teknik standartlarına (**EBU R128 / Rec.709**) ve doğrulanabilir bir haber portfolyosuna dönüştürmek üzere hazırlanmıştır. Günümüz bilgi ekosisteminde gazetecinin rekabet avantajı hız değil, şeffaf yöntemle kazanılmış kurumsal güvendir.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Gazetecilik Etiği** | **TGC Bildirgesi / IFJ Küresel Şartı** | TGC / IFJ | Doğruluk, çıkar çatışmasından kaçınma, bağımsızlık ve kişilik hakları |
| **Teyitçilik (Fact-Checking)** | **IFCN İlkeler Kılavuzu** | Poynter / IFCN | Tarafsızlık, kaynak/yöntem/fon şeffaflığı ve açık düzeltme politikası |
| **Yayın Ses & Görüntü** | **EBU R128 / ITU-R BT.709** | EBU / ITU | Dijital yayında `-23 LUFS` ses yüksekliği ve HD renk uzayı standardı |
| **Erişilebilirlik** | **WCAG 2.2 (AA) / Altyazı İlkeleri** | W3C | İşitme/görme engelli okurlar için altyazı, döküm ve kontrast uyumu |
| **Basın & Telif Hukuku** | **5187 Sayılı Basın Kanunu / FSEK (5846)** | TBMM | Düzeltme-cevap (*tekzip*), alıntı serbestisi, eser ve kaynak hakları |
| **Etki Ölçümleme** | **Barcelona Principles 3.0** | AMEC | Tıklama/gösterim yerine anlamlı etki ve okur güveni göstergeleri |

---

## 2. IFCN 5 Temel İlkesi ve Hukuki Uyum Kontrolü

Bir haber veya teyit merkezinin uluslararası **IFCN** (*International Fact-Checking Network*) akreditasyonuna hak kazanması beş somut yükümlülüğe bağlıdır:

1. **Tarafsızlık ve Hakkaniyet:** Aynı kanıt standardının her siyasi veya ticari aktöre eşit uygulanması.
2. **Kaynak Şeffaflığı:** Gizli kalması zorunlu (can güvenliği riski) kaynaklar hariç, okurun iddiayı kendi başına yeniden doğrulayabilmesini sağlayacak birincil bağlantılar.
3. **Finansman ve Kurumsal Şeffaflık:** Gelir kaynaklarının ve mülkiyet yapısının açıkça yayımlanması.
4. **Metodoloji Şeffaflığı:** İddianın nasıl seçildiğinin, araştırıldığının ve derecelendirildiğinin net açıklaması.
5. **Açık ve Dürüst Düzeltme Politikası:** Hata yapıldığında sessizce silmek yerine zaman damgalı düzeltme notu düşülmesi ve okur itiraz kanalının açık tutulması.

---

## 3. Örnek Sertifikasyon ve Sınav Hazırlık Planı

1. **Kuram, Basın Etiği ve Hukuk (%25):** 5187 sayılı kanun (tekzip süre ve şekli), FSEK md. 35 iktibas sınırı, nefret söylemi ve mahremiyet ayrımı.
2. **Yazım, Anlatı ve Editoryal Doğruluk (%25):** 5N1K eksiksizliği, ters piramit ve özellikli dosya kurgusu, tarafsız başlıklandırma.
3. **Multimedya ve Yayın Teknikleri (%25):** Ses düzenlemede `-23 LUFS` hedefi, Rec.709 renk dengesi, mobil okuma düzeni ve WCAG 2.2 altyazı kuralları.
4. **Teyit, Veri ve Şeffaf Düzeltme (%25):** OSINT araçları, görsel/video doğrulama, veri bağlamı kontrolü ve IFCN düzeltme prosedürleri.

```mermaid
flowchart LR
    A["Haber / İddia Seçimi"] --> B["Birincil Kaynak & IFCN Teyidi"]
    B --> C["Basın Kanunu / FSEK / Etik Kontrol"]
    C --> D["EBU R128 & WCAG 2.2 Üretimi"]
    D --> E["Yayın & Düzeltme Kayıt Politikası"]
    E -->|"Okur Güven Geri Bildirimi"| A
```

---

## 4. Adım Adım Uygulamalı Vaka: Yayın Öncesi Hata ve Tekzip Yönetimi

Bir dijital haber odasının akşam bülteninde bir kamu ihalesiyle ilgili hatalı bir tutar (`120 milyon TL` yerine `12 milyon TL`) yayımlandığını varsayalım.

1. **Acil Tespit ve Doğrulama:** Hata okur bildirimi veya iç denetimle yakalandığında ilk adım, EKAP/resmî belge üzerinden doğru rakamın (`12 milyon TL`) yeniden teyit edilmesidir.
2. **Sessiz Düzeltme Yasağı (IFCN İlkesi):** Metindeki `0` rakamını gizlice silip geçmek güven kaybına ve kötü niyet algısına yol açar. Bunun yerine başlık/metin güncellenir ve metnin hemen altına görünür bir **Düzeltme Notu** eklenir (*"Saat 19:40 güncellemesi: Haberin ilk sürümünde sehven 120 milyon TL yazılan tutar, resmî ihale belgesi doğrultusunda 12 milyon TL olarak düzeltilmiştir."*).
3. **Sosyal Medya ve Dağıtım Senkronizasyonu:** Hatalı eski rakam X/Instagram/bülten kanallarında paylaşıldıysa o kanallarda da aynı görünürlükte düzeltme yayını yapılır.
4. **Hukuki Çerçeve ve Tekzip:** 5187 sayılı Basın Kanunu kapsamında kişilik haklarına saldırı veya gerçeğe aykırı yayın hâlinde ilgilinin düzeltme ve cevap hakkı (*tekzip*) yasal süresi içinde, aynı punto/büyüklük ve görünürlükte yayımlanır.
5. **Kök Neden Önlemi:** Olay sonrası editoryal kontrol listesine *"Tüm parasal rakamlar ve birimler (milyon/milyar) yayın öncesi ikinci bir editör tarafından kaynak belgeyle karşılaştırılır"* kuralı eklenir.

---

## 5. Profesyonel Portfolyo Kontrol Listesi

- [ ] **Yayınlanmış veya Hazır Dosya Haber:** Birincil kaynaklı, cevap hakkı uygulanmış ve hukuki riskten arındırılmış metin/belgesel.
- [ ] **IFCN Uyumlu Teyit (*Fact-Check*) Raporu:** İddia, kanıt zinciri, kaynak güvenilirliği ve net derecelendirme.
- [ ] **Teknik Yayın Kontrol Çizelgesi:** `-23 LUFS` ses ölçümü, Rec.709 görünüm ve senkronize altyazı dosyası (`.srt/.vtt`).
- [ ] **Düzeltme ve Şeffaflık Beyanı:** Kendi haberlerinizde metodoloji, veri kaynağı ve olası çıkar çatışması beyanı.

---

## 6. Gazetecilik Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Muhabir / Dijital Editör / Teyitçi Yrd. | Saha haberciliği, doğrulama desteği, metin ve temel multimedya kurgusu. |
| **Kıdemli (L5)** | Araştırmacı Gazeteci / Veri Editörü | Uzun soluklu dosya yönetimi, kaynak güvenliği ve veri görselleştirme. |
| **Lider (L6)** | Yazı İşleri Müdürü / Yayın Editörü | Editoryal standart, hukuki/etik onay, düzeltme politikası ve haber odası yönetimi. |
| **Üst Düzey (L7+)** | Genel Yayın Yönetmeni / İçerik Direktörü | Kurumsal editoryal bağımsızlık, iş modeli sürdürülebilirliği ve kamu güveni. |

---

## 7. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **"Teyitçilik yalnızca siyasi liderleri kontrol etmektir":** Yanlış. Sağlık, ekonomi, iklim, bilimsel bulgu ve afet görsellerindeki yanlış bilgi de doğrudan halk sağlığı ve kamu güvenliğini tehdit eder.
- **"Hata yapmamak imkânsız olduğu için küçük hataları sessizce değiştirmek yeterlidir":** Şeffaflık, hatadan daha fazla güven üretir. Sessiz değişiklikler dijital arşivler (*Wayback Machine*) çağında kurumsal itibara çok daha ağır zarar verir.
- **"Telifsiz yazan veya internette herkese açık her fotoğraf haberde ücretsiz kullanılabilir":** FSEK kapsamında bir eserin kamuya açık web sitesinde bulunması onun telif hakkını ortadan kaldırmaz; *CC lisansı*, *izin* veya *iktibas/güncel olay istisnası* şartları doğrulanmalı ve kaynak gösterilmelidir.
- **"Yüksek tıklanma (*pageviews*) kaliteli gazetecilik göstergesidir":** Tıklama tuzağı (*clickbait*) kısa vadede trafik yaratırken okur sadakatini ve marka güvenini yıkar; modern ölçümleme *okuma derinliği*, *abonelik dönüşümü* ve *toplumsal etki* odaklıdır.

---

## 8. Öz Değerlendirme Soruları

1. **IFCN ilkelerine göre bir teyit kuruluşu tek bir siyasi partiden bağış alsa bile neden finansman şeffaflığı kritik bir sınama sayılır?** *(İpucu: Algılanan ve gerçek çıkar çatışmasının okur güvenine etkisini açıklayın.)*
2. **FSEK kapsamında bir fotoğrafı veya video kesitini haberde kullanırken *alıntı serbestisi* ile *telif ihlali* arasındaki temel ölçütler nelerdir?** *(İpucu: Zorunluluk ölçüsü, kaynak gösterme ve ekonomik zarar verme riskini değerlendirin.)*
3. **Neden bir haber videosu YouTube'da çok yüksek, televizyon yayınında çok kısık duyulabilir?** *(İpucu: Yayın ses standardı `EBU R128` (`-23 LUFS`) ile dijital platform normalizasyon farkını hatırlayın.)*
4. **Düzeltme notu yazarken "yanlış bilgiyi tekrarlamak" (*backfire effect*) riski nasıl en aza indirilir?** *(İpucu: Doğru bilgiyi öne çıkarıp hatayı kısa, nesnel ve duygu yüklü olmayan bir ifadeyle belirtmeyi tartışın.)*
5. **Gazetecilik portfolyosunda neden bitmiş haberin yanı sıra ham *teyit ve kaynak haritasını* da göstermek işe alımda büyük avantaj sağlar?** *(İpucu: İşverenin yalnızca yazım yeteneğini değil, editoryal karar sürecini görmek istediğini düşünün.)*

---

## Kaynakça

- **IFCN / Poynter Institute** — *International Fact-Checking Network Code of Principles*: Küresel doğrulama standartları.
- **TGC** — *Türkiye Gazetecileri Hak ve Sorumluluk Bildirgesi*: Ulusal gazetecilik etiği rehberi.
- **EBU** — *EBU R128 Loudness Normalisation*: Yayın ses yüksekliği uluslararası standardı.
- **W3C** — *Web Content Accessibility Guidelines (WCAG) 2.2*: Medya ve dijital erişilebilirlik ölçütleri.
- **T.C. Mevzuatı** — *5187 Sayılı Basın Kanunu, 5846 Sayılı FSEK ve 4982 Sayılı Bilgi Edinme Hakkı Kanunu*.
- **AMEC** — *Barcelona Principles 3.0*: İletişim ve medya etki ölçümleme ilkeleri.
