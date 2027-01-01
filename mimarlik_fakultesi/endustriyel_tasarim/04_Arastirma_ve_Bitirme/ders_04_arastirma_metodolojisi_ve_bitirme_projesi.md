[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Endüstriyel Tasarım: Araştırma Metodolojisi ve Bitirme Projesi
### *Endüstriyel Tasarım · Kademe 04 Ders ve Uygulama Modülü*

> *“İyi tasarım olabildiğince az tasarımdır; biçim, işlev ve duygunun dürüst dengesidir.” — **Dieter Rams***

Bu modül, **Endüstriyel Tasarım** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Endüstriyel tasarımda bitirme projesi, yalnızca estetik biçimlendirme veya üç boyutlu modelleme pratiği değil; insan faktörleri, malzeme bilimi, üretim ekonomisi ve sürdürülebilirlik kısıtlarını ampirik kanıtlarla bütünleştiren bir tasarım araştırması sürecidir. Frayling'in "tasarım yoluyla araştırma" (research through design) yaklaşımı uyarınca eskiz, düşük ve yüksek sadakatli fiziksel prototip ile kullanıcı testleri yalnızca nihai çıktının temsili değil, tasarım bilgisini üreten ve sınayan bilimsel araçlardır.

Yöntemsel sağlamlık, problemin gözlem ve bağlamsal görüşmelerle tanımlanmasını, ölçülebilir tasarım kriterlerinin belirlenmesini ve her iterasyonda nicel-nitel verilerin üçgenlenmesini (triangulation) gerektirir. Böylece bitirme jürisine sunulan ürün önerisi, öznel beğeni ifadelerine değil; ergonomi standartları, kullanılabilirlik metrikleri ve yaşam döngüsü değerlendirmesi bulgularına dayandırılır.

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Taşınabilir Medikal Cihaz Prototipinde SUS ve Eşleştirilmiş t-Testi Analizi

Bir evde bakım tansiyon cihazının ikinci iterasyon prototipi $n = 12$ kullanıcıyla görev tabanlı kullanılabilirlik testine alınmıştır. İlk prototipin ortalama Sistem Kullanılabilirlik Ölçeği (SUS) puanı $\bar{x}_0 = 62{,}5$ olarak ölçülmüştür. Örnek bir katılımcı tek numaralı (olumlu) maddelere $4, 5, 4, 4, 5$ (toplam $22$) ve çift numaralı (olumsuz) maddelere $2, 1, 2, 2, 1$ (toplam $8$) puan verdiğinde düzeltilmiş puanı:

$$\text{SUS} = 2{,}5 \times \left[(22 - 5) + (25 - 8)\right] = 2{,}5 \times 34 = 85{,}0$$

Tüm örneklemde ikinci prototip ortalaması $\bar{x}_1 = 78{,}5$, eşleştirilmiş farkların standart sapması $s_d = 12{,}0$ bulunmuştur. İstatistiksel anlamlılık testinde:

$$t = \frac{\bar{x}_1 - \bar{x}_0}{s_d / \sqrt{n}} = \frac{78{,}5 - 62{,}5}{12{,}0 / \sqrt{12}} = \frac{16{,}0}{3{,}464} \approx 4{,}62$$

Serbestlik derecesi $df = 11$ için çift kuyruklu kritik değer $t_{0{,}025, 11} = 2{,}201$ olduğundan iyileşme anlamlıdır ve etki büyüklüğü $d = 16{,}0 / 12{,}0 = 1{,}33$ düzeyindedir. Kritik yorum olarak yüksek SUS puanı tek başına yeterli değildir; görev hata oranı ve el kuvveti gereksinimi birlikte raporlanmadan tasarım doğrulaması tamamlanmış sayılmaz.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Prototipi yalnızca final jüri öncesi vitrin ürünü saymak:** Geç aşamada üretilen tek bir yüksek sadakatli model, erken kullanıcı hatasını yakalamaya imkân tanımaz; araştırma geçerliliği için kademeli düşük-orta-yüksek sadakat iterasyonları zorunludur.
2. **Beş kişilik görüşmeyi istatistiksel genelleme olarak sunmak:** Küçük nitel örneklem keşifsel içgörü ve kullanılabilirlik sorunlarını saptamak için etkilidir; ancak nüfusa genellenebilir iddia için uygun güç analizi ve nicel tasarım gerekir.
3. **Sürdürülebilirlik iddiasını yalnızca geri dönüştürülmüş malzeme seçimine indirgemek:** Ürünün enerji tüketimi, sökülebilirlik, onarılabilirlik ve nakliye hacmi dikkate alınmadan yapılan malzeme değişimi, toplam çevresel etkiyi düşürmeyebilir.

---

## 7. Öz Değerlendirme Soruları

1. Bir prototipin görev tamamlama süresi %20 kısaldığında, bu bulgunun tasarım değişikliğinden kaynaklandığını nasıl doğrularsınız?
   *İpucu: Rastgeleleştirilmiş görev sırası (öğrenme etkisini azaltmak için), aynı görev senaryosu ve eşleştirilmiş test veya güven aralığı raporlaması kullanın.*
2. SUS ölçeğinde tek ve çift numaralı maddelerin farklı dönüştürülme nedeni nedir?
   *İpucu: Ölçekte yanıt yönü yanlılığını (acquiescence bias) dengelemek için olumlu ve olumsuz maddeler ters kodlanıp 0–100 aralığına normalize edilir.*
3. Bitirme projesinde anket sonuçları ile gözlemsel video kayıtları çeliştiğinde hangi yöntemsel adımı izlersiniz?
   *İpucu: Sosyal beğeni yanlılığını kontrol edin; katılımcı davranışını bağlamsal görüşmeyle açıklayarak iki veri kaynağının farklılaştığı koşulları raporlayın.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **D. Norman** — *The Design of Everyday Things*: İnsan merkezli tasarım ve ergonomi.
- **J. Albers** — *Interaction of Color*: Renk algısı ve etkileşimi klasiği.
- **E. H. Gombrich** — *The Story of Art*: Sanat tarihine bütüncül giriş.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
