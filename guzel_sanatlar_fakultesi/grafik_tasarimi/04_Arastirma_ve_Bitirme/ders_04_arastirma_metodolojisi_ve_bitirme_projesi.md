[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Grafik Tasarımı: Araştırma Metodolojisi ve Bitirme Projesi
### *Grafik Tasarımı · Kademe 04 Ders ve Uygulama Modülü*

> *“İyi tasarım olabildiğince az tasarımdır; biçim, işlev ve duygunun dürüst dengesidir.” — **Dieter Rams***

Bu modül, **Grafik Tasarımı** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Grafik tasarımında araştırma metodolojisi ve bitirme projesi, görsel iletişim kuramını tipografik mühendislik, modüler ızgara (grid) sistemleri ve kullanıcı okunabilirlik testleriyle bütünleştirir. Etkili bir kurumsal kimlik, yayın tasarımı veya dijital arayüz yalnızca sezgisel beğeniye dayanmaz; hiyerarşi oranı, boşluk dengesi, kontrast erişilebilirliği ve farklı ekran boyutlarında ölçeklenebilirlik gibi ölçülebilir ilkelerle savunulmalıdır.

Bitirme araştırmasında tasarımcı, tasarım problemini tanımladıktan sonra görsel rakip analizi, prototip yinelemeleri ve kullanılabilirlik/göz tarama gözlemleriyle çözümünü doğrular. Böylece portfolyoda sergilenen her karar —sütun genişliğinden punto ölçeğine kadar— bilinçli, tutarlı ve tekrar üretilebilir bir tasarım sisteminin parçası olarak sunulur.

---

## 1. Bitirme Araştırma Tasarımı ve Yöntemler

| Yöntem / Yaklaşım | Kapsam ve Uygulama Amacı |
| :--- | :--- |
| **Tasarım Tabanlı Araştırma** | Prototipleme ve yinelemeli değerlendirme yoluyla bilgi üretimi. |
| **İkonografik ve Biçimsel Analiz** | Eserlerin kompozisyon, malzeme ve sembolik katmanlarının okunması. |
| **Kullanıcı ve Mekan Gözlemi** | Davranış haritalama ve kullanılabilirlik testleri. |

---

## 2. Güncel Açık Problemler ve Bitirme Konu Havuzu

1. **Üretken yapay zeka araçlarında telif, özgünlük ve sanatçı emeğinin korunması**
2. **Hızlı tüketime karşı onarılabilir, yerel ve düşük karbonlu tasarım ekosistemi**
3. **Dijital koruma ile fiziksel özgünlük arasındaki küratöryel denge**

---

## 3. 14 Haftalık Bitirme Projesi Takvimi

| Faz | Hafta | Ana Kilometre Taşı | Teslimat |
| :--- | :---: | :--- | :--- |
| **I. Keşif & Soru** | 1–3 | Literatür taraması, araştırma boşluğu ve hipotez tanımı | Öneri formu (Proposal) |
| **II. Tasarım & Etik** | 4–5 | Veri/örneklem/araç seçimi ve etik/güvenlik onayı | Yöntem bölümü taslağı |
| **III. Uygulama** | 6–10 | Deney, saha, simülasyon, analiz veya vaka yürütme | Ara rapor ve ham bulgular |
| **IV. Doğrulama** | 11–12 | Hata/duyarlılık analizi, sınırlılıklar ve karşılaştırma | Bulgular & tartışma bölümü |
| **V. Yazım & Savunma** | 13–14 | Redaksiyon, kaynakça denetimi ve jüri sunumu | Nihai tez/rapor & savunma |

---

## 4. Kalite, Tekrarlanabilirlik ve Savunma Kontrol Listesi

- [ ] **Açık Araştırma Sorusu:** Ölçülebilir, daraltılmış ve literatürdeki bir boşluğa bağlanmış soru.
- [ ] **Kanıt ve Veri Bütünlüğü:** Ham veriler, kaynaklar veya hesap adımları bağımsız doğrulamaya hazır.
- [ ] **Sınırlılıkların Bildirimi:** Çalışmanın geçerli olduğu sınırlar ve olası yanlılıklar şeffafça tartışıldı.
- [ ] **Etik ve Atıf Uyumu:** İntihal taraması, gizlilik/KVKK kontrolü ve tutarlı kaynakça biçimi tamamlandı.
- [ ] **Temiz Sunum:** 10–15 dakikalık akıcı savunma sunumu ve olası jüri sorularına yedek ekler hazır.

---

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: 12 Sütunlu Web Izgara Sistemi ve Modüler Tipografi Ölçeği

Bir dijital yayın bitirme projesi için masaüstü referans genişliği $W = 1{,}440\ \mathrm{px}$, sağ-sol kenar boşluğu (margin) $M = 60\ \mathrm{px}$ ve sütunlar arası oluk (gutter) $G = 24\ \mathrm{px}$ olan $12$ sütunlu simetrik ızgara kuruluyor. Tipografik hiyerarşi için "Major Third" ($r = 1{,}25$) modüler ölçeği ve $p_0 = 16\ \mathrm{px}$ gövde metni seçiliyor.

1. Toplam kullanılabilir içerik genişliği ve tek sütun genişliği ($11$ oluk bulunur):

$$W_{\text{iç}} = 1{,}440 - (2 \times 60) - (11 \times 24) = 1{,}440 - 120 - 264 = 1{,}056\ \mathrm{px}$$

$$C = \frac{1{,}056}{12} = 88\ \mathrm{px/sütun}$$

2. Modüler tipografi ölçeği ($p_k = 16 \times 1{,}25^k$):
- Gövde ($k=0$): $16{,}0\ \mathrm{px}$
- Alt başlık ($k=1$): $20{,}0\ \mathrm{px}$
- H3 ($k=2$): $25{,}0\ \mathrm{px}$
- H2 ($k=3$): $31{,}25\ \mathrm{px}$
- H1 ($k=4$): $39{,}06\ \mathrm{px}$

Bu tam sayı sütun geometrisi ve geometrik punto dizisi, kırılma noktalarında (breakpoint) kesir kaynaklı piksel bulanıklığını engeller ve tutarlı görsel ritim sağlar.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Daha Çok Font = Daha Zengin Tasarım:** Aynı çalışmada üçten fazla uyumsuz yazı tipi kullanmak görsel gürültü ve okuma maliyeti doğurur; çoğunlukla 1–2 aile yeterlidir.
2. **Boşluk (Negatif Alan) İsraftır:** Yeterli beyaz alan ve satır aralığı ($1{,}4\text{–}1{,}6$) göz takibini kolaylaştırır ve bilgi hiyerarşisini görünür kılar.
3. **Logoda Küçük Detaylar Kalite Gösterir:** 16 px favicon veya tek renk baskıda okunamayan ince çizgiler ve gradyanlar kurumsal kimlik esnekliğini bozar.

---

## 7. Öz Değerlendirme Soruları

1. Aynı ızgarada bir makale kartı $4$ sütun kaplarsa oluklarla birlikte toplam kart genişliği kaç piksel olur?
   *İpucu: $4 \times 88 + 3 \times 24 = 352 + 72 = 424\ \mathrm{px}$ olur.*
2. Gövde metninde satır uzunluğu (measure) neden yaklaşık $50\text{–}75$ karakter aralığında sınırlandırılır?
   *İpucu: Aşırı uzun satırlar gözün bir sonraki satır başına dönüşünü zorlaştırır; çok kısa satırlar ise okuma ritmini böler.*
3. Tasarım bitirme projesinde baskı ve dijital çıktılar için neden farklı renk uzayları (CMYK vs sRGB) ayrı ayrı teslim edilir?
   *İpucu: Çıkarmalı mürekkep gamı ile toplamsal ekran gamı farklı fiziksel sınırlara sahip olduğundan renk doğruluğu ancak ayrı profillerle korunur.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **D. Norman** — *The Design of Everyday Things*: İnsan merkezli tasarım ve ergonomi.
- **J. Albers** — *Interaction of Color*: Renk algısı ve etkileşimi klasiği.
- **E. H. Gombrich** — *The Story of Art*: Sanat tarihine bütüncül giriş.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
