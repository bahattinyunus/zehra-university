[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# ⚙️ TON OS Ekosistemi: Çekirdek Kuram ve Uygulama
### *TON OS Ekosistemi · Kademe 02 Ders ve Uygulama Modülü*

> *“Geleceği tahmin etmenin en güvenilir yolu, onu ilk ilkelerden başlayarak inşa etmektir.” — **Alan Kay***

Bu modül, **TON OS Ekosistemi** (*The Open Network*) mimarisini ayakta tutan aktör modeli, eşzamansız mesajlaşma, dinamik parçalama (*sharding*), TVM (TON Virtual Machine) ve depolama kirası ekonomisini 14 haftalık yapılandırılmış ders ve uygulama planıyla sunar.

### Tarihsel ve Mimari Çerçeve

Klasik blokzincir mimarileri (ör. sıralı EVM işlemleri) tek bir küresel durum makinesini senkron biçimde güncellemeye çalıştığı için işlem hacmi arttığında tıkanıklık ve yüksek ücret darboğazına takılır. Nikolai Durov tarafından tasarlanan **TON (The Open Network)** mimarisi bu sorunu **Aktör Modeli (Actor Model)** ve **Sonsuz Parçalama Paradigması (Infinite Sharding Paradigm)** ile çözer: her akıllı sözleşme bağımsız bir aktördür, kendi durumunu (verisini ve bakiyesini) izole biçimde tutar ve diğer sözleşmelerle **eşzamansız (*asynchronous*) iç mesajlarla** haberleşir.

Ekosistem üç katmanlı bir zincir hiyerarşisiyle organize olur: **Masterchain** (doğrulayıcı kümesi, konsensüs ve parça zincir özetleri), **Workchain'ler** (özelleştirilebilir kural ve sanal makine alanları) ve dinamik olarak bölünüp birleşebilen **Shardchain'ler** (yük arttığında bölünme, azaldığında birleşme). Bu yapı yüksek yatay ölçeklenebilirlik sağlarken; geliştiricinin geleneksel senkron `call()` zihniyetinden çıkıp **kısmi başarısızlık, geri tepme mesajı (*bounced message*) ve yarış durumu (*race condition*)** yönetimini ustalıkla öğrenmesini gerektirir.

---

## 1. 14 Haftalık Çekirdek Müfredat Planı

| Hafta | Ana Konu Başlığı | Biçimsel Kavramlar ve Yöntemler | Uygulama / Laboratuvar Çıktısı |
| :---: | :--- | :--- | :--- |
| 1–2 | TON Ontolojisi ve Zincir Hiyerarşisi | Masterchain, Workchain, Shardchain, Sonsuz Parçalama | Mimari sınır ve yük dağılım raporu |
| 3–4 | Aktör Modeli ve Hücre Veri Yapısı | Bag-of-Cells (BoC), 1023 bit / 4 referans sınırı, TL-B şemaları | Hücre serileştirme ve hash doğrulama |
| 5–6 | TVM ve Akıllı Sözleşme Geliştirme | FunC / Tact dilleri, yığın tabanlı TVM, `recv_internal` | Çalışan başlangıç (baseline) sözleşmesi |
| 7–8 | Eşzamansız İletişim ve İşlem Desenleri | Mesaj zincirleri, Jetton (TEP-74) ve NFT (TEP-62) cüzdanları | Çoklu sözleşmeli jeton/emanet prototipi |
| 9–10 | Ücret Ekonomisi, Gas ve Depolama Kirası | Hesaplama + iletim + saklama ücreti, *frozen* hesap durumu | Maliyet profili ve stres testi |
| 11–12 | Güvenlik, Geri Tepme ve Denetim | *Bounce* işleme, yarış durumları, yeniden giriş ve fuzzing | Güvenlik/denetim raporu ve test paketi |
| 13–14 | Ekosistem Servisleri ve Mini-App Sentezi | TON Storage, DNS, Proxy, Telegram Mini App entegrasyonu | Açık kaynak uçtan uca demo ve teknik rapor |

---

## 2. Çekirdek Süreç ve Sistem Mimarisi

```mermaid
flowchart LR
    A["Kullanıcı / İstemci"] --> B["Wallet Contract (Aktör)"]
    B -->|"İç Mesaj (Async)"| C["Shardchain A Sözleşmesi"]
    C -->|"İşlem / Bounced Geri Dönüş"| D["Shardchain B Sözleşmesi"]
    D --> E["Masterchain Checkpoint"]
    E -->|"Doğrulama & Ücret/Kira"| A
```

### Biçimsel Ücret ve Ölçekleme Modelleri
TON'da bir işlemin toplam maliyeti ($F_{\text{toplam}}$), hesaplama (gas), ileri iletim (*forward*), aksiyon ve durum saklama (*storage rent*) kalemlerinin toplamıdır:

$$F_{\text{toplam}} = F_{\text{storage}} + F_{\text{gas}} + F_{\text{fwd}} + F_{\text{action}}$$

Durum saklama ücreti ise sözleşmenin tuttuğu bit ($B$), hücre sayısı ($H$) ve geçen süre ($\Delta t$) ile orantılıdır:

$$F_{\text{storage}} = \frac{(B \cdot p_{\text{bit}} + H \cdot p_{\text{hücre}}) \cdot \Delta t}{2^{16}}$$

Bu kural, kullanılmayan ve bakiyesi biten sözleşmelerin dondurularak blokzincir durum şişmesini (*state bloat*) kalıcı olarak sınırlar.

---

## 3. Çalıştırılabilir Python Laboratuvarı: Shannon Entropisi, Pareto Sınırı ve Eşzamansız Mesaj Simülasyonu

```python
import math
from collections import deque

def shannon_entropy(probs: list[float]) -> float:
    return -sum(p * math.log2(p) for p in probs if p > 0)

def pareto_front(points: list[tuple[str, float, float]]) -> list[str]:
    front = []
    for name, c, s in points:
        dominated = any((c2 <= c and s2 >= s) and (c2 < c or s2 > s) for _, c2, s2 in points)
        if not dominated:
            front.append(name)
    return front

def simulate_async_transfer(src_bal: int, dst_bal: int, amount: int, fwd_fee: int, fail_dst: bool = False):
    queue = deque([("src->dst", amount, fwd_fee)])
    dst_received = 0
    while queue:
        step, val, fee = queue.popleft()
        if step == "src->dst":
            if src_bal < val + fee:
                return {"status": "aborted_at_src", "src": src_bal, "dst": dst_bal}
            src_bal -= (val + fee)
            if fail_dst:
                queue.append(("bounce->src", max(0, val - fee), 0))
            else:
                dst_bal += val
                dst_received = val
        elif step == "bounce->src":
            src_bal += val
            return {"status": "bounced", "src": src_bal, "dst": dst_bal, "refunded": val}
    return {"status": "ok", "src": src_bal, "dst": dst_bal, "received": dst_received}

if __name__ == "__main__":
    print(f"Dengeli dağılım entropisi: {shannon_entropy([0.25, 0.25, 0.25, 0.25]):.2f} bit")
    candidates = [("A", 1.0, 0.72), ("B", 2.0, 0.85), ("C", 2.5, 0.80), ("D", 4.0, 0.91)]
    print("Pareto optimal adaylar:", pareto_front(candidates))
    print("Başarılı aktarım:", simulate_async_transfer(1000, 200, 300, 10, fail_dst=False))
    print("Hedef hata/bounce:", simulate_async_transfer(1000, 200, 300, 10, fail_dst=True))
```

---

## 4. Adım Adım Çözümlü Örnek (TON Aktör ve BoC Tasarımı)

**Problem:** Merkezi bir `balances` haritası (mapping) tutan tek bir EVM tarzı ERC-20 sözleşmesini TON ekosistemine doğrudan taşıdığınızda ne sorun çıkar ve **TEP-74 Jetton** mimarisi bunu nasıl çözer? Buna ek olarak bir sözleşmenin aylık saklama maliyetini ve `1023 bit` hücre sınırının veri modeline etkisini çözümleyiniz.

**Adım 1 — Merkezi Map Neden Darboğaz ve Durum Şişmesi Yaratır?**
Tek bir sözleşmede 5 milyon kullanıcının bakiyesini tutmak, hem o sözleşmeyi tek bir shardchain içinde sıcak darboğaz yapar hem de her büyüyen sözlük (hashmap) ağacında derinliği artırarak **gas ve depolama kirasını** tek bir ana sözleşmeye yıkar. Sözleşme bakiyesi bittiğinde tüm kullanıcıların tokenları donar.

**Adım 2 — TEP-74 Jetton Çözümü (Dağıtık Aktör Mimarisi):**
TON'da tek bir dev sözleşme yerine iki tip sözleşme kullanılır:
1. **Jetton Master:** Toplam arzı ve meta veriyi tutar.
2. **Jetton Wallet (kullanıcı başına bir sözleşme):** Her kullanıcının bakiyesini *kendi* izole aktöründe tutar. Böylece kullanıcı A ile B arasındaki transfer paralel shard'larda yürür ve herkes kendi depolama kirasını öder.

**Adım 3 — Eşzamansız Geri Tepme (*Bounce*) ve Güvenlik Doğrulaması:**
Eğer gönderici cüzdanın transferi hedef cüzdanda başarısız olursa (ör. yetersiz gas veya yetki hatası), ağ `bounced=true` işaretli bir geri dönüş mesajı yollar. Yukarıdaki simülasyonda `fail_dst=True` senaryosunda kaynak $1000 - 310 = 690$'a düştükten sonra bounce dönüşüyle $690 + 290 = 980$'a geri döner ($20$ ağ ücreti düşülmüş olarak). Eğer sözleşme `bounced` bayrağını kontrol etmezse bakiyeyi yanlışlıkla kalıcı olarak kaybeder!

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“TON Sözleşmeleri de Atomik Geri Alınır (Rollback)” Yanılgısı:** EVM'den farklı olarak bir işlem zincirinde A sözleşmesi başarıyla tamamlanıp B'ye mesaj gönderdikten sonra B hata verirse, A'nın durumu kendiliğinden geri alınmaz! Geliştirici `bounced` işleyicisiyle telafi mantığını açıkça yazmalıdır.
2. **“Depolama Tek Seferlik Ödenir” Yanılgısı:** TON'da sınırsız bedava saklama yoktur; zaman geçtikçe kira birikir ve bakiye tükenirse sözleşme *frozen* (dondurulmuş) hale gelir.
3. **“Her Veri Tek Bir Dizi/Map İçinde Tutulabilir” Yanılgısı:** Her TON hücresi en fazla `1023 bit` veri ve `4 referans` içerir. Sınırsız büyüyen diziler gas patlamasına yol açar; durum mutlaka dağıtık alt sözleşmelere veya sabit derinlikli yapılara bölünmelidir.
4. **“Mesaj Gönderim Sırası Her Zaman Garanti Edilir” Yanılgısı:** Farklı shard'lar arası çoklu aktör etkileşimlerinde mantıksal zaman sırası dikkatle yönetilmeli; kritik yetki değişimleri idempotent ve durum-kontrollü tasarlanmalıdır.

---

## 6. Öz Değerlendirme Soruları

1. TON'un aktör modelinde milyonlarca kullanıcılı bir token için neden tek sözleşme içi `mapping` yerine kullanıcı başına ayrı Jetton Wallet aktörü tercih edilir?
   *İpucu: Paralel shard yürütme ve depolama kirasının dağıtılmasını açıklayınız.*
2. Bir iç mesajda (`internal message`) `bounced=true` işlenmezse hangi muhasebe tutarsızlığı ortaya çıkar?
   *İpucu: Göndericinin düşülen bakiyesinin hedef hata aldığında iade edilememesini inceleyiniz.*
3. Her bir TON hücresinin `1023 bit` ve en fazla `4 referans` ile sınırlandırılmasının ağ doğrulama performansı açısından ne avantajı vardır?
   *İpucu: Merkle kanıtı boyutu, bellek düzeni ve hızlı hash hesaplamasını düşününüz.*
4. Yukarıdaki Python simülasyonunda `fail_dst=True` olduğunda kaynak bakiyenin `1000` yerine `980` olmasının nedeni nedir?
   *İpucu: Gidiş ve dönüş mesajlarındaki iletim ücretlerinin ($2 \times 10$) geri ödenmemesini açıklayınız.*
5. Depolama kirası (*storage rent*) mekanizması uzun yıllar boyunca ağ düğümlerinin donanım maliyetini neden sürdürülebilir kılar?
   *İpucu: Terk edilmiş verilerin (*state bloat*) zamanla dondurulmasını ve ekonomik teşviki değerlendiriniz.*

---

## 7. Çekirdek Değerlendirme Ağırlıkları

| Bileşen | Ağırlık | Beklenen Kanıt |
| :--- | :---: | :--- |
| **Kuramsal Temeller ve Mimari** | %30 | Aktör modeli, shard hiyerarşisi, BoC ve ücret denklemleri. |
| **Prototip ve Sözleşme Tasarımı** | %25 | FunC/Tact başlangıç sözleşmesi, TEP-74/62 uyumu ve testler. |
| **Değerlendirme ve Sağlamlık** | %25 | Gas/kira profili, bounce senaryoları ve kenar durum testleri. |
| **Güvenlik, Etik ve Yönetişim** | %20 | Yarış durumu önleme, denetim listesi ve açık kaynak belgelemesi. |

---

## Kaynakça

- **N. Durov** — *Telegram Open Network (TON) Technical Whitepaper & TVM Specification*.
- **TON Foundation** — *TON Documentation & TON Enhancement Proposals (TEP-62, TEP-74, TEP-85)*.
- **I. Goodfellow, Y. Bengio & A. Courville** — *Deep Learning*, MIT Press.
- **D. MacKay** — *Information Theory, Inference, and Learning Algorithms*, Cambridge University Press.
- **S. Russell & P. Norvig** — *Artificial Intelligence: A Modern Approach*, Pearson.
- **C. Hewitt, P. Bishop & R. Steiger** — *A Universal Modular ACTOR Formalism for Artificial Intelligence*, IJCAI (1973).
