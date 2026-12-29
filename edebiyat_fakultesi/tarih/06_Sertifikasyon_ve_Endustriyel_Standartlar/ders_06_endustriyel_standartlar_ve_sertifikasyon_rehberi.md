[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Tarih: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Tarih · Kademe 06 Ders ve Uygulama Modülü*

> *“Kendini tanımak ve toplumu anlamak, geçmişin hafızasıyla geleceğin muhakemesini birleştirir.” — **İbn-i Haldun***

---

## 1. Kavramsal Çerçeve: Kaynak Tenkidinden Küresel Arşivcilik, Dijital Tarih ve Etik Standartlara

**Tarih** disiplini, geçmişteki insan topluluklarını birincil ve ikincil kaynakların sistematik eleştirisi (*dış ve iç tenkit*) yoluyla anlamlandırma bilimidir. Ancak günümüzün arşiv merkezlerinde, kamu ve özel vakıf koleksiyonlarında, yayıncılıkta, kültürel miras kurumlarında ve dijital beşerî bilimler projelerinde tarihçilerden geleneksel paleografi ve anlatı becerisinin yanında **uluslararası arşiv tanımlama normları** (**ISAD(G)**, **ISAAR(CPF)**, **EAD**), **metin kodlama standartları** (**TEI P5**), **yapay zekâ destekli el yazması okuma (HTR)**, **atıf sistemleri** (**İSNAD 2**, **Chicago 17**) ve **veri gizliliği mevzuatı** (**KVKK / GDPR**) ile çalışma yetkinliği beklenmektedir.

Bu modül, tarihçinin klasik kaynak tenkidi geleneğini modern arşiv mühendisliği, dijital haritalama (HGIS) ve doğrulanabilir akademik yayın standartlarıyla birleştirir.

---

## 2. Küresel Standartlar, Arşiv Şemaları ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Arşiv Tanımlama** | **ISAD(G)** (2. edisyon, 26 alan) | ICA (*International Council on Archives*) | Fon–alt fon–dosya–belge düzeyinde çok katmanlı uluslararası arşiv tanımlama standardı. |
| **Otorite Kayıtları** | **ISAAR(CPF)** | ICA | Tarihsel kişi, aile ve kurum adlarını (ör. *Osmanlı divan kâtipleri/kurumları*) standartlaştırır. |
| **Dijital Arşiv XML** | **EAD / Dublin Core / MARC21** | LOC / SAA / DCMI / IFLA | Kütüphane ve arşiv envanterlerinin web üzerinden birlikte çalışabilir değişim şemaları. |
| **El Yazması Kodlama** | **TEI P5** (*Text Encoding Initiative*) | TEI Consortium | Ferman, mektup, vakfiye ve kroniklerin XML ile dipnot, varyant ve tarih etiketlemesi. |
| **Tarihsel Transkripsiyon** | **İA / TDV Çeviriyazı Sistemi** | İslâm Ansiklopedisi / TDV | Osmanlıca/Arap harfli metinlerin ses-harf karşılığı korunmuş bilimsel Latin transkripsiyonu. |
| **HTR & Dijital Yayın** | **Transkribus / IIIF** | READ-COOP / IIIF | El yazması görüntü tanıma (HTR) ve yüksek çözünürlüklü karşılaştırmalı belge yayını. |
| **Akademik Atıf** | **İSNAD 2 / Chicago 17 (Notes & Bib.)** | İSNAD / UCP | Türkiye'de sosyal/beşerî bilimler ve İlahiyat/Tarih atıf standardı ile küresel tarih standardı. |
| **Arşiv Etiği & Gizlilik** | **ICA Etik Kuralları / KVKK / 3473 S.K.** | ICA / KVKK / Devlet Arşivleri | Belge bütünlüğünü koruma, erişimde eşitlik ve yaşayan kişilerin gizlilik sürelerine uyum. |

**ISAD(G) Hiyerarşi İlkesi:** Arşiv tanımlaması **genelden özele** doğru ilerler; belgeye ait üst bağlam (*fon*) kaybolursa tek başına belge (*respect des fonds* / köken ilkesi) tarihsel anlamını yitirir. Bu nedenle her dijitalleştirilmiş tekil belge mutlaka üst fon ve dosya künyesine bağlanır.

---

## 3. Uçtan Uca Arşivsel Belgeleme ve Dijital Tarih İş Akışı

```mermaid
flowchart LR
    A["Kaynak Keşfi & Fon Bilgisi\n(BOA / VGMA / Millî Kütüphane)"] --> B["Dış & İç Kaynak Tenkidi\n(Kâğıt, Mühür, Üslup, Çapraz Okuma)"]
    B --> C["ISAD(G) & ISAAR Künyesi\n(Fon-Dosya-Gömlek-Tarih)"]
    C --> D["Transkripsiyon & Kodlama\n(TDV Çeviriyazı / TEI P5 / HTR)"]
    D --> E["Mekân & Ağ Analizi\n(QGIS / HGIS / Gephi)"]
    E --> F["Akademik Yayın & Atıf\n(İSNAD 2 / Chicago 17 / IIIF)"]
```

---

## 4. Örnek Sertifikasyon ve Sınav Hazırlık Planı

1. **Tarih Yazıcılığı, Kuram ve Kavramlar (%30):** Ranke'nin belgeci yöntemi, *Annales* Okulu (*longue durée*, konjonktür, olay), sözlü tarih, mikro tarih (Ginzburg) ve küresel/karşılaştırmalı tarih yaklaşımları.
2. **Paleografi, Diplomatik ve Araştırma Yöntemleri (%25):** Osmanlıca rik'a/siyakat/nesih okuma pratikleri, tarih çevirisi (Hicrî–Rûmî–Milâdî doğrulaması), mühür/tığra/filigran tespiti ve dış-iç tenkit şeması.
3. **Analiz, Mekânsal Tarih ve Yorumlama (%25):** Çapraz kaynak doğrulaması (ör. yerli tahrir defteri ile yabancı konsolosluk/seyahatname raporunu karşılaştırma), **QGIS** ile tarihsel sınır ve ticaret yolu haritalama.
4. **Arşiv Etiği, Gizlilik ve Akademik Yazım (%20):** İntihalden kaçınma, **İSNAD 2** / **Chicago 17** dipnot düzeni, sözlü tarih görüşmelerinde **KVKK / aydınlatılmış onam** ve kamu arşivlerinde gizlilik sürelerine saygı.

---

## 5. Çözümlü Uygulama Atölyesi: 16. Yüzyıl Arşiv Belgesinin ISAD(G) Kaydı, Tenkidi ve İSNAD Atfı

**Senaryo:** Bir vakıf/kadı sicilinde yer alan 1568 (H. 976) tarihli bir su yolu tamiri hükmü araştırma arşivine ve makaleye hazırlanmaktadır.

**Adım 1 — ISAD(G) Çok Düzeyli Künyeleme (Temel Alanlar):**

| ISAD(G) Alanı | Kod | Standart Kayıt Değeri (Örnek) |
| :--- | :--- | :--- |
| Referans Kodu | `3.1.1` | `TR-BOA-A.DVNS.MHM.d / 7 / Hüküm 1422` *(örnek şema)* |
| Başlık | `3.1.2` | H. 976 tarihli su yolu tamiri ve usta tahsisine dair hüküm |
| Tarih(ler) | `3.1.3` | `976 / 1568-1569` (kesin ay-gün doğrulamasıyla ISO 8601 eklenir) |
| Tanımlama Düzeyi | `3.1.4` | Belge (*Item*) — Üst düzey: Mühimme Defteri 7 (Dosya/Cilt) |
| Kapsam ve İçerik | `3.3.1` | Kemer onarımı, iş gücü/kereste temini ve harcama muhasebesi |
| Fiziksel Nitelik | `3.1.5` | Defter varak, âharlı kâğıt, divanî/siyakat rakamlı metin |
| Erişim Koşulları | `3.4.1` | Açık (kamu arşiv yönetmeliği kapsamında) |

**Adım 2 — Dış ve İç Kaynak Tenkidi (Çift Aşamalı):**
- *Dış Tenkit:* Belge gerçekten ilgili defterin kronolojik sırası, mürekkep/kâğıt yapısı ve divan kalemi formülleriyle uyuşuyor mu?
- *İç Tenkit:* Emirde yazan “tamir edildi” veya “şu kadar usta gönderilsin” ifadesi fiilî gerçekleşmeyi kanıtlar mı? Hayır! *Mühimme hükümleri* çoğu zaman **merkezin iradesini/emrini** yansıtır; işin gerçekten tamamlanıp tamamlanmadığı ayrıca *muhasebe/inşaat defteri* veya *yerel kadı sicili* ile çapraz doğrulanmalıdır.

**Adım 3 — Akademik Atıf (İSNAD 2 & Chicago 17 Karşılaştırması):**
- **İSNAD 2 Dipnot:** Türkiye Cumhuriyeti Cumhurbaşkanlığı Devlet Arşivleri Başkanlığı Osmanlı Arşivi [BOA], *Mühimme Defteri [A.DVNS.MHM.d.]*, nr. 7, hüküm 1422 (Tarih: H. 976 / M. 1568).
- **Kural Notu:** Hicrî–Milâdî tarih dönüşümü tek bir güvenilir cetvelden (ör. TTK Tarih Çevirme Kılavuzu) yapılır ve dönüştürülmüş tarih köşeli/açıklayıcı parantezle belirtilir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Bir arşiv belgesi birincil kaynak olduğu için içeriği mutlaka mutlak gerçektir.”** — *Eleştiri:* Resmî belgeler devletin/kurumun bakış açısını, ideolojik dilini ve bürokratik sınırlarını yansıtır; gerçekliğin kendisi değil, yorumlanması gereken **taraflı bir tanıklıktır**. İç tenkit ve çapraz doğrulama zorunludur.
2. **“Tarihsel olayları bugünün değer yargılarıyla değerlendirmek derin analizdir.”** — *Eleştiri:* Bu yaklaşım **anakronizm** (*presentism*) yanılgısıdır. Tarihçi, geçmiş aktörlerin kavram dünyasını ve maddi koşullarını kendi dönemi içinde anlamaya çalışmalıdır; bu ahlaki onaylama değil **epistemik disiplindir**.
3. **“Otomatik el yazması tanıma (HTR / Transkribus) paleografi eğitimini gereksiz kılar.”** — *Eleştiri:* HTR modelleri büyük defter serilerini hızlandırır ancak yüksek doğruluk için eğitim verisi üretmek ve hatalı okumaları (özellikle *siyakat*, özel ad ve kırık satırları) düzeltmek yine uzman paleograf gerektirir.
4. **“Hicrî yıldan 622 çıkarıp toplamak tam Milâdî yılı verir.”** — *Eleştiri:* Hicrî kamerî yıl (~354 gün) güneş yılından (~365 gün) yaklaşık 11 gün kısadır; basit çıkarma-toplama ciddi kronoloji hataları doğurur. Daima dönüştürme formülü veya resmî takvim cetveli kullanılmalıdır.

---

## 7. Kariyer Merdiveni ve Profesyonel Portfolyo Kontrol Listesi

| Seviye | Unvan Örnekleri | Beklenen Yetkinlik / Belge | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- | :--- |
| **Giriş (L3–L4)** | Arşiv Uzman Yrd. / Araştırmacı / Editör | Lisans + Paleografi / ISAD(G) | Fon tasnifi, transkripsiyon, katalog girişi ve kaynak doğrulama. |
| **Kıdemli (L5)** | Kıdemli Arşivci / Kurumsal Tarih & Miras Uzmanı | Yüksek Lisans + TEI P5 / QGIS | Sözlü tarih projeleri, sergi/kitap editörlüğü ve dijital arşiv yönetimi. |
| **Lider (L6)** | Arşiv / Araştırma Merkezi / Yayınevi Müdürü | Kurumsal Strateji + 3473/KVKK Mevzuat | Koleksiyon edinimi, hibe yönetimi ve çok disiplinli ekip liderliği. |
| **Akademik (L7+)** | Tarihçi / Öğretim Üyesi / Yayın Kurulu Üyesi | Doktora + Monograf / Eleştirel Neşir | Kuramsal katkı, arşiv kaynak yayınları ve tarih politikası danışmanlığı. |

**Portfolyo Doğrulama Kontrol Listesi:**
- [ ] **Açıklamalı Bibliyografya:** En az 15 birincil ve ikincil kaynağın dış/iç tenkit odaklı eleştirel sentezi.
- [ ] **ISAD(G) + Transkripsiyon Dosyası:** Birincil belgenin özgün görsel/künye, çeviriyazı ve çapraz doğrulama çıktısı.
- [ ] **Dijital Harita / Ağ Görselleştirmesi:** QGIS veya Gephi ile tarihsel yerleşim/ticaret/yazışma ağı analizi.
- [ ] **Araştırma Makalesi Taslağı:** İSNAD 2 veya Chicago 17 uyumlu, dipnot/kaynakça bütünlüğü sağlanmış metin.

---

## 8. Öz Değerlendirme Soruları

1. **Soru:** Arşivcilikteki **“köken ilkesi” (*respect des fonds*)** nedir ve bir belgenin ISAD(G) hiyerarşisinden koparılması neden tarihsel yorumu zedeler?
   *İpucu:* Belgenin üretildiği kurum ve komşu belgelerle ilişkisinin (*fon bağlamı*) anlam üzerindeki belirleyiciliğini açıklayın.
2. **Soru:** *Mühimme Defteri*'ndeki bir padişah hükmü ile yerel bir *Kadı Sicili* kaydı arasındaki kaynak değeri ve “emrin gerçekleşmesi” açısından fark nedir?
   *İpucu:* Merkezi niyet/normatif metin ile yerel uygulama/muhasebe kanıtının çapraz okunmasını tartışın.
3. **Soru:** **İSNAD 2** ve **Chicago 17** atıf sistemlerinin arşiv belgesi göstermede ortak olarak zorunlu kıldığı dört temel künye öğesi nelerdir?
   *İpucu:* Kurum/arşiv adı, fon/seri kodu, dosya/hüküm/varak numarası ve tarih bilgisini sıralayın.
4. **Soru:** Sözlü tarih görüşmelerinde **KVKK** ve **Belmont** ilkeleri uyarınca hangi etik adımlar görüşme öncesinde tamamlanmalıdır?
   *İpucu:* Ses/görüntü kaydı izni, arşivde açılma zamanı/ambargo tercihi ve anonimleştirme/geri çekilme hakkını açıklayın.
5. **Soru:** *Annales* Okulu'nun uzun süre (*longue durée*), konjonktür ve kısa olay zamanı ayrımı bir şehrin tarihini incelerken geleneksel siyasi kronolojiden nasıl farklı bir soru seti üretir?
   *İpucu:* Coğrafya/iklim, demografik-ekonomik dalgalar ve tekil antlaşma/savaş olaylarını karşılaştırın.

---

## Kaynakça

- **ICA (International Council on Archives).** *ISAD(G): General International Standard Archival Description* (2nd ed.) & *ISAAR(CPF).*
- **TEI Consortium.** *TEI P5: Guidelines for Electronic Text Encoding and Interchange.*
- **İSNAD Atıf Sistemi (2. Edisyon).** *Sosyal ve Beşerî Bilimler için Akademik Yazım ve Kaynak Gösterme Standardı.*
- **University of Chicago Press.** *The Chicago Manual of Style* (17th ed.). Chicago, 2017.
- **Unat, F. R.** *Hicrî Tarihleri Milâdî Tarihe Çevirme Kılavuzu.* Türk Tarih Kurumu.
- **Kütükoğlu, M. S.** *Tarih Araştırmalarında Usûl* & *Osmanlı Belgelerinin Dili (Diplomatik).* Türk Tarih Kurumu.
- **T.C. Resmî Gazete.** *6698 Sayılı KVKK* & *3473 Sayılı Muhafazasına Lüzum Kalmayan Evrak ve Malzemenin Yok Edilmesi Hakkında Kanun.*
