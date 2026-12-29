[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 TON OS Ekosistemi: İleri Uzmanlık ve Proje Tasarımı
### *TON OS Ekosistemi · Kademe 03 Ders ve Uygulama Modülü*

> *“Geleceği tahmin etmenin en güvenilir yolu, onu ilk ilkelerden başlayarak inşa etmektir.” — **Alan Kay***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **TON OS Ekosistemi** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları altında uçtan uca proje tasarlamasını sağlar. Dağıtık sistemler, asenkron aktör modeli, sonsuz parçalama (*infinite sharding*), biçimsel hücre tabanlı veri yapıları (*Cell / Bag of Cells*) ve yüksek verimli blokzincir çalışma zamanları gibi temel taşlar üzerinde yükselen TON mimarisi; klasik tek zincirli ve senkron yürütmeli akıllı sözleşme platformlarından köklü biçimde ayrılır. Bu nedenle ileri uzmanlık düzeyinde proje tasarlamak, yalnızca iş mantığını koda dökmekten ibaret değildir; eşzamanlı mesaj akışlarını, geri alınamaz asenkron durum geçişlerini, depolama kirası (*storage fee*) ekonomisini ve iş zinciri (*workchain*) sınırlarını ilk ilkelerden itibaren hesaplamayı gerektirir.

---

## 1. Kavramsal ve Mimari Çerçeve

TON (*The Open Network*) ekosistemi, Nikolai Durov tarafından kurgulanan teknik spesifikasyona dayanarak küresel ölçekte milyonlarca kullanıcıyı tek bir dağıtık işletim katmanında barındırmak üzere tasarlanmıştır. Klasik Ethereum Sanal Makinesi (EVM) mimarisinde bir sözleşme başka bir sözleşmeyi doğrudan ve senkron biçimde çağırabilir; çağrı yığını (*call stack*) tek bir işlem içinde atomik olarak geri alınabilir. Buna karşın TON, Carl Hewitt'in aktör modelini temel alır: her akıllı sözleşme kendi durumuna ve adresine sahip bağımsız bir aktördür ve diğer aktörlerle yalnızca **asenkron iç mesajlar** (*internal messages*) aracılığıyla haberleşir.

Bu tasarım tercihi, **sonsuz parçalama paradigması** (*Infinite Sharding Paradigm*) ile doğrudan bağlantılıdır. Ağ yükü arttığında bir parça zincir (*shardchain*) ikili ağaç mantığıyla ikiye bölünür; yük düştüğünde yeniden birleşir. Senkron çağrılara izin verilseydi, farklı parça zincirlerde bulunan iki sözleşme arasında küresel kilitlenme (*global lock*) ve gecikme patlaması kaçınılmaz olurdu. Asenkron mesajlaşma sayesinde her parça zincir kendi işlemlerini paralel olarak doğrular ve sonuca ulaştırır; zincirler arası koordinasyon ise Hiperküp Yönlendirme (*Hypercube Routing*) ile logaritmik adımda taşınır.

Veri gösterim katmanında TON, bellek alanlarını rastgele bayt dizileri yerine **Hücre** (*Cell*) adı verilen, en fazla 1023 bit veri ve en fazla 4 referans içeren yönlü döngüsüz çizgeler (DAG) halinde saklar. Akıllı sözleşme kodları, durum ağaçları, blok başlıkları ve ağ mesajları **TL-B** (*Type Language – Binary*) şemalarıyla tanımlanır ve **BoC** (*Bag of Cells*) formatında serileştirilir. Bu katı yapı, TVM (*TON Virtual Machine*) üzerinde deterministik gaz ve depolama maliyetinin hesaplanmasını mümkün kılar. Öte yandan geliştiricinin TVM bayt kodu üreten **FunC**, yüksek seviyeli güvenli **Tact** ya da düşük seviyeli **Fift** araç zincirleri arasında doğru soyutlama düzeyini seçmesi, proje güvenliği ile performans arasındaki kritik dengeyi belirler.

---

## 2. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | TON Özgü Teknik Odak | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- | :--- |
| **Çekirdek Kuram & Algoritma** | Asenkron konsensüs, yönlendirme ve matematiksel sınırlar | Catchain BFT, Hiperküp yönlendirme, TL-B biçimsel doğrulama | Kuramsal/deneysel makale ve formal model |
| **Sistem & Uçtan Uca Prototip** | Yüksek verimli sözleşme-istemci eş-tasarımı ve ölçekleme | FunC/Tact sözleşmeleri, Jetton/NFT mimarisi, TON Storage & Proxy | Açık kaynak çalışan dApp ve dağıtım betikleri |
| **Ölçüm, Eval & Güvenilirlik** | Otomatik değerlendirme, yarış durumu (*race condition*) ve sağlamlık | Sandbox fuzzing, gaz profilleme, geri tepme (*bounce*) analizi | Açık benchmark ve güvenlik denetim paketi |
| **Yönetişim, Politika & Strateji** | Doğrulayıcı teşvikleri, ağ ekonomisi ve düzenleyici uyum | Staking ekonomisi, depolama kirası, köprü (*bridge*) riskleri | Protokol yönetişim ve risk çerçevesi |

Aşağıdaki karşılaştırma tablosu, klasik senkron mimari alışkanlıklarıyla TON OS tasarım gereksinimlerinin hangi noktalarda keskin biçimde ayrıştığını özetler:

| Mimari Boyut | Senkron Akıllı Sözleşme (EVM Tipi) | Asenkron Aktör Modeli (TON OS) | Proje Tasarımına Etkisi |
| :--- | :--- | :--- | :--- |
| **Sözleşmeler Arası Çağrı** | Atomik ve tek blok içinde tamamlanır | Asenkron mesaj kuyruğu; birden çok blok sürebilir | Kısmi başarısızlık ve telafi edici geri alma (*compensating rollback*) gerekir |
| **Veri Saklama Modeli** | Merkezi durum eşlemesi (*mapping*), tek seferlik yazma maliyeti | Ayrı sözleşmelere bölünmüş (*sharded*) durum + sürekli depolama kirası | Sınırsız büyüyen sözlüklerden kaçınılır; Jetton cüzdanı benzeri dağıtık desen kullanılır |
| **İkili Şema & Serileştirme** | ABI kodlaması | TL-B şemaları ve 1023 bitlik Cell/DAG ağacı | Bit hizalaması ve referans derinliği sınırı önceden tasarlanır |
| **Ölçeklenebilirlik** | Tek iş parçacıklı global durum darboğazı | Dinamik bölünen/birleşen parça zincirler | Kullanıcı başına ayrı sözleşme (*actor-per-user*) doğal paralellik sağlar |

---

## 3. Ödünleşim (Trade-Off) ve Tasarım Doğrulama Çerçevesi

İleri düzey **TON OS Ekosistemi** projelerinde tek boyutlu optimizasyon yerine aşağıdaki dört kısıt dengelenir:

| Boyut | Temel Soru | Doğrulama Yöntemi |
| :--- | :--- | :--- |
| **Performans / Etki** | Hedeflenen ölçüt ölçülebilir düzeyde karşılanıyor mu? | TVM gaz tüketimi ölçümü, paralel yük testi ve TPS kıyaslaması |
| **Güvenilirlik / Risk** | Kenar durumlar ve olası arıza modları yönetiliyor mu? | Bounceable mesaj stres testi, FMEA, tekrar oynatma (*replay*) ve fuzzing |
| **Maliyet / Kaynak** | Zaman, bütçe, enerji veya depolama kirası sınırı korunuyor mu? | Hücre/bit başına depolama maliyeti hesabı ve iletim ücreti (*forward fee*) analizi |
| **Etik / Sürdürülebilirlik** | Yasal, çevresel ve toplumsal etki kabul edilebilir mi? | Mevzuat, gizlilik, merkeziyetsizleşme derecesi ve yaşam döngüsü kontrolü |

---

## 4. Adım Adım Uygulamalı Vaka: Dağıtık Çoklu-İmza (Multisig) ve Emanet Sistemi Tasarımı

Bir **TON OS** uzmanlık projesinin uçtan uca nasıl kurgulanacağını somutlaştırmak için, bir araştırma konsorsiyumunun hazine yönetimini üstlenecek **parçalama uyumlu emanet (*escrow*) ve çoklu-imza sistemi** vakasını ele alalım.

1. **Adım 1 — Durum Dağıtımı ve Aktör Sınırlarının Çizimi:** Tüm teklifleri ve onayları tek bir ana sözleşmenin sözlüğünde (*dict*) tutmak, zamanla hem gaz maliyetini patlatır hem de depolama kirasının sözleşme bakiyesini tüketip aktörü dondurmasına (*frozen state*) yol açar. Bunun yerine *Order-per-Contract* (sipariş başına sözleşme) deseni seçilir: ana `Multisig` aktörü yalnızca eşik sayısını (`threshold`), imzacı listesini ve bir sonraki sipariş indisini tutar; her yeni harcama teklifi deterministik `StateInit` ile kendi `Order` aktörünü konuşlandırır.
2. **Adım 2 — TL-B Şeması ve Hücre Bütçesinin Hesaplanması:** Bir `Order` aktörünün başlangıç durum hücresi; `query_id` (64 bit), `multisig_addr` (267 bit `MsgAddressInt`), `expiration_date` (32 bit), `threshold` (8 bit) ve `approvals_mask` (256 bit) alanlarını içerir. Toplam veri alanı $64 + 267 + 32 + 8 + 256 = 627\text{ bit}$ olduğundan tek bir kök hücrenin $1023\text{ bit}$ sınırına rahatça sığar; yürütülecek hedef mesajların gövdesi ise bir referans (*ref*) hücresinde tutulur.
3. **Adım 3 — Asenkron Yarış Durumu ve `bounce` Protokolü:** İki imzacı aynı anda son onayı gönderdiğinde mesajlar `Order` aktörüne ardışık varır. Sözleşme, ilk tetikleyen mesajda `executed = 1` bayrağını kalıcı hale getirmeden dışarıya ödeme mesajı yollarsa yeniden giriş benzeri tutarsızlık veya çift ödeme riski doğar. Ayrıca hedef adresin işlemi reddetmesi halinde geri dönen `bounced` mesajı yakalanıp `executed` bayrağının nasıl telafi edileceği (veya fonların iade edilip manuel yeniden oylama açılacağı) açıkça kodlanır.
4. **Adım 4 — Gaz ve Depolama Kirası Modellemesi:** Her mesajın `value` değeri; iletim ücreti, hesaplama ücreti (*compute fee*) ve `Order` aktörünün zaman aşımına kadar hayatta kalmasını sağlayacak minimum depolama rezervinin toplamından büyük seçilmelidir. Aksi takdirde onay toplama sürecinde aktör dondurulur ve hazine kilitlenir. Süre bitiminde imzalanmamış siparişlerin kendi kendini yok etme (`mode = 128 + 32`) ile kalan TON miktarını ana hazineye iade etmesi zorunludur.
5. **Adım 5 — Sandbox Doğrulama ve Değişmezlik (*Invariant*) Testleri:** `@ton/sandbox` ortamında sahte blok zamanı ilerletilerek şu değişmezler otomatik doğrulanır: (a) onay sayısı eşikten küçükken asla harcama mesajı üretilmez; (b) süresi dolmuş teklif yürütülemez; (c) aynı teklif iki kez yürütülemez; (d) `bounced` yanıtında bakiye kaybolmaz ve izlenebilir olay (*external-out message*) yayılır.

```mermaid
flowchart LR
    A["İmzacı İstemcisi"] -->|"Onay Mesajı (op: approve)"| B["Multisig Ana Aktörü"]
    B -->|"Deterministik Deploy (StateInit)"| C["Order Aktörü (Tekil Teklif)"]
    C -->|"Eşik Sağlandı: execute"| D["Hedef Sözleşme / Hazine"]
    D -.->|"Hata Halinde: bounced"| C
    C -->|"Kalan Bakiye İadesi (mode 128+32)"| B
```

---

## 5. Uygulamalı Proje Geliştirme Aşamaları

1. **Kapsam ve Kısıt Belgesi (Hafta 1–2):** Problem tanımı, aktör topolojisi, ölçülebilir başarı kriterleri (gaz tavanı, gecikme sınırı, güvenlik değişmezleri) ve kapsam dışı maddeler netleştirilir.
2. **Alternatif Tasarım İncelemesi (Hafta 3–5):** En az iki yaklaşım (ör. tek sözleşmede sözlük yapısı ile aktör-başına-sözleşme deseni; FunC ile Tact uygulaması) avantaj/dezavantaj matrisiyle karşılaştırılır ve gerekçeli seçim yapılır.
3. **Prototip ve Doğrulama (Hafta 6–11):** Çalışan sözleşmeler, TL-B şemaları, TypeScript sarmalayıcıları (*wrappers*) ve fuzz/stres test paketleri iterasyonlarla sınanıp revize edilir.
4. **Final Teslim ve Savunma (Hafta 12–14):** Teknik tasarım raporu, test ağı (*testnet*) dağıtım adresleri, yeniden üretilebilir depo ve yönetici özeti akran/jüri değerlendirmesine sunulur.

---

## 6. Önerilen İleri Araç Yığını

- **Sözleşme Geliştirme & Şema:** `FunC`, `Tact`, `Fift`, `Blueprint`, `TL-B` şema doğrulayıcıları
- **Test, Eval & Takip:** `@ton/sandbox`, `@ton/core`, `Jest`, `Git`, `Docker`, gaz profilleme betikleri
- **Ekoloji & İstemci Katmanı:** `TON Connect`, `TON Storage`, `TON DNS`, `TON Center / TonAPI`, `Zotero`, `LaTeX`

---

## 7. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

- **Yanılgı 1 — “Asenkron mesaj gönderildiği anda karşı tarafta başarıyla işlenmiştir.”** Gerçekte mesaj yalnızca giden kuyruğa (*out_msg*) eklenir. Hedef aktör yetersiz gaz, mantıksal doğrulama hatası veya silinmiş kod nedeniyle işlemi reddedebilir; gönderen aktör mutlaka `bounced` durumunu veya açık onay (*acknowledgement*) mesajını yönetmelidir.
- **Yanılgı 2 — “Sınırsız büyüyen bir Hashmap/Dict yapısı tek bir sözleşmede sorunsuz tutulabilir.”** TVM'de bir sözlük ağacı büyüdükçe hücre sayısı, Merkle kanıtı boyutu ve her güncellemede ödenen hem hesaplama hem depolama kirası hızla yükselir; belirli bir eşikte tek bir aktör işlem yapamaz hale gelir.
- **Yanılgı 3 — “Harici mesajlar (*external messages*) her zaman güvenilirdir ve sırayla işlenir.”** Harici mesajlar ücret ödemeden doğrulayıcılara ulaştığı için `accept_message()` çağrısından önce kriptografik imza, `seqno` (veya `query_id`) ve son geçerlilik zamanı doğrulanmazsa saldırgan sözleşmenin bakiyesini anında tüketebilir (*gas draining*).
- **Yanılgı 4 — “Bakiye rezervi olmadan `send_raw_message` ile tüm bakiye gönderilebilir.”** Bir aktör `raw_reserve` veya uygun mesaj modu (`mode 64`, `mode 128`) stratejisi kurmazsa kendi depolama kirasını ödeyemeyip silinme riskine girer; bu nedenle ileri tasarım her zaman bakiye muhasebesini (*toncoin accounting*) açık değişmez olarak yazar.

---

## 8. Öz Değerlendirme Soruları

1. **Aktör Modeli ve Parçalama:** TON'da senkron sözleşmeler arası çağrıların yasaklanması, sonsuz parçalama (*infinite sharding*) hedefiyle nasıl bir nedensellik bağı kurar? *(İpucu: Farklı parça zincirler arasındaki küresel kilitlenme ve işlem atomikliği maliyetini düşünün.)*
2. **Hücre (Cell) Mimarisi:** Bir akıllı sözleşmenin durum verisi 1023 bit sınırını aştığında tasarım nasıl yapılandırılmalıdır ve derin referans zincirlerinin okuma/yazma gaz maliyetine etkisi nedir? *(İpucu: Referans dallanma faktörü 4, Merkle derinliği ve TL-B şema tasarımını inceleyin.)*
3. **Mesaj Gönderim Modları:** `mode = 64` ile `mode = 128 + 32` arasındaki işlevsel farkı açıklayarak her birinin hangi yaşam döngüsü adımında tercih edildiğini belirtiniz. *(İpucu: Gelen mesajın kalan değerini aktarma ile aktörün tüm bakiyesini boşaltıp kendini yok etme ayrımına odaklanın.)*
4. **Harici Mesaj Güvenliği:** Bir cüzdan sözleşmesinde imza doğrulaması yapılmadan `accept_message()` çalıştırılması hangi saldırı vektörünü açar? *(İpucu: Hesaplama ücretinin kim tarafından ödendiğini ve replay saldırılarını hatırlayın.)*
5. **Mimari Ödünleşim:** Tek bir merkezi sözleşmede sözlük tutmak yerine *actor-per-user* desenini benimsemenin avantajları kadar getirdiği operasyonel karmaşıklıkları (dağıtım, güncelleme, keşfedilebilirlik) tartışınız. *(İpucu: Deterministik adres türetme ve zincir dışı indeksleyicilerin rolünü değerlendirin.)*

---

## Kaynakça

- Durov, N. (2018–2020). *The Open Network (TON) Technical Whitepaper & TVM Specification*. TON Foundation.
- TON Foundation. *TON Documentation: Cells, TL-B, Workchains, Sharding, FunC & Tact Guides*. https://docs.ton.org
- Hewitt, C., Bishop, P., & Steiger, R. (1973). A universal modular ACTOR formalism for artificial intelligence. *Proceedings of IJCAI*.
- Castro, M., & Liskov, B. (1999). Practical Byzantine Fault Tolerance. *Proceedings of OSDI*.
- Kleppmann, M. (2017). *Designing Data-Intensive Applications*. O'Reilly Media.
- Antonopoulos, A. M., & Wood, G. (2018). *Mastering Ethereum* (Karşılaştırmalı senkron VM referansı için). O'Reilly Media.
