[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🎓 TON OS Ekosistemi: Lisansüstü Literatür ve Araştırma Metodolojisi
### *TON OS Ekosistemi · Kademe 05 Ders ve Uygulama Modülü*

> *“Geleceği tahmin etmenin en güvenilir yolu, onu ilk ilkelerden başlayarak inşa etmektir.” — **Alan Kay***

Lisansüstü düzeyde **TON OS Ekosistemi** ve genel olarak aktör tabanlı, parçalanmış (*sharded*) dağıtık işletim sistemleri üzerine araştırma yürütmek, yalnızca mevcut protokol belgelerini okumakla sınırlı değildir. Araştırmacının birincil hakemli literatürü sistematik biçimde izlemesi, iddiaları tekrarlanabilir deneylerle sınaması, güvenlik tehdit modellerini biçimsel olarak tanımlaması ve fonlanabilir araştırma soruları üretmesi gerekir. Erken dönem blokzincir literatüründeki pek çok çalışma, dar test ortamlarında elde edilmiş iyimser saniye başına işlem (TPS) rakamlarına veya eksik saldırı analizlerine dayandığı için gerçek dünya koşullarında başarısız olmuştur. Kademe 05 seviyesindeki bilimsel titizlik, bu tür yüzeysel kıyaslamaların ötesine geçerek nedensel kanıt, ablasyon ve resmi doğrulama kültürü inşa etmeyi hedefler.

Bu modül, **TON OS Ekosistemi** alanında yüksek lisans, doktora veya bağımsız ileri araştırma hedefleyen araştırmacının literatür taramasını yapılandırması, deney tasarlaması ve hakemli yayın/hibe önerisi geliştirmesi için kapsamlı bir metodoloji sunar.

---

## 1. Amiral Hakemli Dergiler, Konferanslar ve Yayın Ekosistemi

Dağıtık sistemler, biçimsel doğrulama ve kriptografik protokoller alanındaki bilimsel bilgi üretimi geleneksel dergilerden çok hızlı hakemli konferans bildirileri ve açık erişimli ön baskı platformları etrafında yoğunlaşır. Literatür taraması yapılırken bir çalışmanın hangi değerlendirme süzgecinden geçtiğini bilmek, kanıt kalitesini tartmak açısından belirleyicidir.

| Yayın / Konferans Platformu | Bilimsel Odak ve Konum | Öne Çıkan Araştırma Soruları | Okuma ve Doğrulama Önceliği |
| :--- | :--- | :--- | :--- |
| **OSDI / SOSP / NSDI** | Dağıtık işletim sistemleri ve ağ sistemleri zirvesi | Parçalama gecikmesi, bellek/durum yönetimi, depolama verimliliği | Sistem mimarisi ve deney düzeneği standardı |
| **IEEE S&P / USENIX Security / ACM CCS** | Güvenlik ve kriptografik protokoller | Akıllı sözleşme zafiyetleri, MEV, BFT saldırı vektörleri | Tehdit modeli (*threat model*) derinliği |
| **FC (Financial Cryptography) / PODC / DISC** | Konsensüs kuramı ve merkeziyetsiz finans | Bizans hata toleransı, canlılık (*liveness*) kanıtları, teşvik uyumluluğu | Biçimsel teorem ve ispat tutarlılığı |
| **POPL / PLDI / CAV** | Programlama dilleri ve biçimsel doğrulama | Asenkron aktör sözleşmeleri, TVM bayt kodu statik analizi | Değişmezlerin (*invariants*) matematiksel ispatı |
| **IACR ePrint / arXiv (cs.DC, cs.CR)** | Hakem öncesi en güncel teknik raporlar | Yeni kriptografik ilkeller, sıfır bilgi kanıtları, erken prototipler | Yüksek hız; ancak bağımsız doğrulama şarttır |

Literatür takibinde **kartopu tekniği (*snowballing*)** oldukça etkilidir: belirlenen bir çekirdek çalışmanın (örneğin temel BFT veya aktör tabanlı parçalama makalesi) hem geriye doğru kaynakçası (öncül fikirler) hem de ileriye doğru atıf ağı (güncel iyileştirmeler) taranarak beş ila on yıllık entelektüel soykütüğü haritalanır.

---

## 2. İleri Araştırma, Deney ve Doğrulama Yöntemleri

Kademe 05 araştırmalarında "sistemimiz daha hızlı ve daha güvenli" gibi nitel iddialar bilimsel değer taşımaz. İddianın güvenilirliği üç temel doğrulama sütununa dayanır:

İlk sütun **sistematik ablasyon deneyleri**dir. Örneğin önerdiğiniz yeni bir çapraz parça (*cross-shard*) yönlendirme algoritması gecikmeyi %30 düşürüyorsa, bu iyileşmenin mesaj sıkıştırmasından mı, öncelik kuyruğundan mı yoksa doğrulayıcı topolojisinden mi kaynaklandığını her bileşeni tek tek devre dışı bırakarak izole etmeniz gerekir. İkinci sütun **kırmızı takım (*red-teaming*) ve karşıt senaryo analizi**dir. Gerçek ağlarda düğümler her zaman dürüst ve senkron değildir; ağ bölünmeleri (*network partition*), yapay mesaj gecikmeleri, spam yükü ve kasıtlı *bounce* saldırıları altında sistemin kuyruk derinliğini ve bellek tüketimini raporlamak zorunludur. Üçüncü sütun **çoğaltma çalışması (*replication*) ve artefakt değerlendirmesi**dir. Kod deposunun, sabitlenmiş bağımlılık sürümlerinin (konteyner/Dockerfile), rastgelelik tohumlarının (*random seed*) ve ham ölçüm çıktılarının açık biçimde paylaşılması, bağımsız araştırma ekiplerinin aynı bulguyu yeniden üretmesini sağlar.

### Araştırma ve Hakemlik Yaşam Döngüsü

```mermaid
flowchart LR
    A["Literatür Haritası ve Boşluk Tespiti"] --> B["Tehdit Modeli ve Hipotez Tanımı"]
    B --> C["Biçimsel İspat / Prototip Gerçekleştirme"]
    C --> D["Ablasyon ve Karşıt Yük Testleri"]
    D --> E["Açık Artefakt ve Yeniden Üretilebilirlik"]
    E --> F["Hakemli Yayın / Doktora Tezi Savunması"]
    F -->|"Yeni Açık Problemler"| A
```

---

## 3. Açık Problemler ve Doktora Araştırma Gündemi

TON OS ekosistemi ve asenkron parçalama mimarisi, hâlen olgunlaşmamış çok sayıda yüksek etkili doktora problemine ev sahipliği yapmaktadır. Birincisi **asenkron kompozisyonun biçimsel doğrulanması**dır: birden fazla parça zincire yayılan akıllı sözleşmelerin mesaj gecikmeleri ve kısmi başarısızlıklar altında küresel değişmezleri (örneğin toplam token arzının korunması) ihlal etmediğini otomatik olarak kanıtlayan model denetleyiciler (*model checkers*) önemli bir açık alandır. İkincisi **durum şişmesi (*state bloat*) ve sürdürülebilir depolama ekonomisi**dir: milyarlarca hesabın ve geçmiş durumların doğrulayıcı donanım sınırlarını aşmadan hızlı Merkle kanıtlarıyla doğrulanabilmesi için dinamik budama ve sıfır bilgi durum geçişleri araştırılmaktadır. Üçüncüsü **adaptif yönlendirme ve yüksek çekişmeli yük dengeleme**dir: tek bir popüler sözleşme etrafında oluşan trafik patlamalarında parça bölünme/birleşme eşiklerinin gecikmeyi ve çapraz parça iletişim maliyetini nasıl optimize edeceği hâlen aktif bir modelleme konusudur.

---

## 4. Adım Adım Vaka Analizi: Araştırma Önerisi ve Deney Tasarımı Denetimi

Bir doktora öğrencisi şu tez hipotezini öne sürmektedir: *"Önerdiğimiz dinamik mesaj gruplama yöntemi, TON benzeri 16 parçalı bir ağda çapraz parça işlem gecikmesini %40 azaltırken güvenlikten hiçbir ödün vermez."* Bu iddiayı bilimsel bir araştırma protokolüne dönüştürmek için aşağıdaki beş adımlı değerlendirme uygulanır:

**Adım 1 — Muğlak ifadeleri ölçülebilir değişkenlere çevirin.**
"%40 daha hızlı" yerine hangi metrik? Ortalama gecikme yerine kuyruk gecikmeleri ($p_{50}$, $p_{95}$, $p_{99}$), kesinleşme süresi (*time to finality*) ve birim işlem başına doğrulayıcı bant genişliği ayrı ayrı tanımlanmalıdır. "Güvenlikten ödün vermez" ifadesi ise açık bir tehdit modeliyle ($f < n/3$ Bizans doğrulayıcı, maksimum mesaj gecikmesi $\Delta$, eşzamanlı DDoS yükü) sınırlandırılmalıdır.

**Adım 2 — Güçlü karşılaştırma temeli (*baseline*) seçin.**
Yönteminizi yalnızca kendi eski sürümünüzle değil, literatürde kabul görmüş en iyi referans yaklaşımla (örneğin standart sabit pencere gruplama ve öncelikli kuyruk yönlendirmesi) aynı donanım ve aynı ağ topolojisi altında kıyaslayın.

**Adım 3 — İş yükü çeşitliliğini garanti edin.**
Yalnızca tekdüze (*uniform*) hesaplar arası transfer testi gerçekçi değildir. Deney matrisine en az üç iş yükü ekleyin: (i) yerel parça içi transfer ağırlıklı senaryo, (ii) Zipf dağılımlı sıcak hesap (*hot account*) senaryosu ve (iii) yüksek çapraz parça oranlı karmaşık DeFi senaryosu.

**Adım 4 — İstatistiksel anlamlılık ve ablasyon ekleyin.**
Her senaryo farklı rastgelelik tohumlarıyla en az 5–10 kez çalıştırılmalı, medyan ve çeyrekler açıklığı (IQR) ya da %95 güven aralığı raporlanmalıdır. Ayrıca gruplama pencere süresinin gecikme ile verim (*throughput*) arasındaki ödünleşim eğrisi (*Pareto frontier*) çizilmelidir.

**Adım 5 — Hibe ve iş paketi planını gerçekçi kurgulayın.**
Öneriyi 4 net iş paketine (WP1: Literatür ve tehdit modeli, WP2: Biçimsel modelleme, WP3: Simülatör/test ağı gerçeklemesi ve ablasyon, WP4: Açık artefakt ve makale yazımı) ayırarak olası teknik darboğazlar için B planı (örneğin gerçek ağ gecikmesinde veri toplama riskine karşı izlenebilir ağ emülatörü kullanımı) ekleyin.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

Lisansüstü araştırmacılarda sık görülen ilk hata, **mühendislik ürün geliştirmesi ile bilimsel katkıyı birbirine karıştırmaktır**. Yeni bir uygulama yazmak veya mevcut bir sözleşmeyi optimize etmek değerli bir mühendislik çıktısıdır; ancak doktora düzeyinde katkı, o tasarımın genelleştirilebilir bir ilkeyi, yeni bir alt/üst sınırı veya daha önce açıklanamayan bir davranış mekanizmasını ortaya koymasını gerektirir.

İkinci kritik yanılgı, **ön baskıları (arXiv / ePrint) hakemli kesin gerçek gibi kaynak göstermektir**. Ön baskılar güncel fikirleri yakalamak için vazgeçilmezdir, ancak içerdikleri deneyler veya ispatlar henüz bağımsız denetimden geçmemiştir; dolayısıyla bu kaynaklara dayanırken varsayımlarının bizzat kontrol edilmesi gerekir. Üçüncü hata ise **yalnızca ortalama performansı raporlayıp uç değerleri ($p_{99}$) ve başarısızlık modlarını gizlemektir**; dağıtık sistemlerde gerçek kırılmalar neredeyse her zaman kuyruk gecikmelerinin ve nadir yarış koşullarının birikimiyle ortaya çıkar.

---

## 6. Öz Değerlendirme Soruları

1. Dağıtık sistem araştırmalarında bir iyileştirme iddiasını kanıtlamak için "ablasyon çalışması" neden yalnızca uçtan uca toplam hız testi yapmaktan daha güçlüdür? (*İpucu: Değişkenler arası nedensel katkıyı izole etme gereksinimini açıklayın.*)
2. Bir araştırma makalesini hakem olarak değerlendirirken, tehdit modelinde varsayılmamış bir saldırı vektörü tespit ederseniz makalenin hangi bölümünü nasıl eleştirirsiniz? (*İpucu: İddia edilen güvenlik sınırı ile gerçekçi düşman kapasitesi arasındaki uyuşmazlığı belirtin.*)
3. Ortalama işlem gecikmesi yerine $p_{95}$ ve $p_{99}$ gecikmelerini raporlamak aktör tabanlı bir ağda hangi yapısal sorunu görünür kılar? (*İpucu: Kuyruk birikimi ve çapraz parça sıcak noktalarını düşünün.*)
4. Hakemli bir konferans bildirisine kıyasla bir ön baskıyı (arXiv) temel dayanak alırken hangi ek doğrulama adımlarını uygulamanız gerekir? (*İpucu: Kanıt denetimi, kod çoğaltma ve varsayım sorgulamasını sıralayın.*)
5. Kendi lisansüstü araştırma önerinizde "tekrarlanabilirlik paketi" (artefakt) oluşturmak için hangi dört temel bileşeni depoya eklemelisiniz? (*İpucu: Kod, ortam yapılandırması, veri/senaryo ve ham çıktı betiklerini hatırlayın.*)

---

## Kaynakça

- **Keshav, S.** (2007). How to Read a Paper. *ACM SIGCOMM Computer Communication Review*, 37(3), 83–84. (Bilimsel makale okuma ve eleştirel değerlendirmede üç geçişli yöntem.)
- **Cachin, C., Guerraoui, R., & Rodrigues, L.** (2011). *Introduction to Reliable and Secure Distributed Programming* (2nd ed.). Springer. (Dağıtık protokollerin biçimsel tanımı ve güvenlik/canlılık ispatları.)
- **van der Aalst, W., & Stahl, C.** (2011). *Modeling Business Processes* / İlgili dağıtık durum doğrulama literatürü ve **Baier, C., & Katoen, J.-P.** (2008). *Principles of Model Checking*. MIT Press. (Durum uzayı ve değişmezlerin otomatik doğrulanması.)
- **Mytkowicz, T., Diwan, A., Hauswirth, M., & Sweeney, P. F.** (2009). Producing Wrong Data Without Doing Anything Obviously Wrong! *ASPLOS*. (Bilgisayar sistemlerinde ölçüm yanlılığı ve deneysel metodoloji klasikleri.)
- **Durov, N.** (2018–2020). *TON Blockchain & TVM Technical Specification*. (Ekosistem mimarisi ve birincil teknik başvuru.)
- **Creswell, J. W., & Creswell, J. D.** (2018). *Research Design: Qualitative, Quantitative, and Mixed Methods Approaches* (5th ed.). SAGE. (Araştırma sorusu ve metodoloji tasarımı çerçevesi.)
