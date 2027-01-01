[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 CompTIA A+ & Security+: Temel Aksiyomlar ve Kuramsal Giriş
### *CompTIA A+ & Security+ · Kademe 01 Ders ve Uygulama Modülü*

> *“Ustalık, sınav günü değil; laboratuvarda defalarca kırıp onardığınız sistemlerin toplamıdır.” — **W. Edwards Deming***

Bu modül, **CompTIA A+ & Security+** disiplinini ayakta tutan temel aksiyomları, kavramsal yasaları ve biçimsel ilkeleri tanıtır. Kademe 02–04 arasındaki tüm ileri dersler ve uygulamalar bu aksiyomatik zemin üzerine inşa edilir.

### Tarihsel ve Kavramsal Çerçeve

CompTIA A+ ve Security+ sertifikasyon yolunun temel aksiyomları, modern bilgi teknolojileri altyapısını donanım sürekliliğinden savunma derinliğine (defense in depth) uzanan tek bir risk yönetimi çerçevesinde ele alır. Güvenlik yalnızca güvenlik duvarı kurmak değil; Gizlilik (Confidentiality), Bütünlük (Integrity) ve Erişilebilirlik (Availability) üçlüsünü (CIA) iş hedefleriyle dengeleyen ölçülebilir bir kontrol mimarisidir. Bu temel kademede teknik destek uzmanından beklenen ilk refleks, rastgele araç satın almak değil; varlık değerini, tehdit olasılığını ve kontrol maliyetini nicel biçimde kıyaslamaktır.

Özellikle küçük ve orta ölçekli işletmelerde bütçe kısıtlı olduğundan, sıfır risk hedefi hem imkânsız hem de ekonomik açıdan verimsizdir. Nicel risk analizi (SLE, ARO, ALE) ve kontrol yatırım getirisi (ROSI), teknik ekibin yönetim katına savunulabilir gerekçeler sunmasını sağlar. Böylece donanım arızası, kimlik avı veya fidye yazılımı senaryolarında hangi önlemin önceliklendirilmesi gerektiği somut veriye dayanır.

---

## 1. Epistemik Çekirdek İlkeler

- **Sınav Ağırlığına Göre Stratejik Hazırlık:** Resmi sınav kılavuzu (blueprint) yüzdelerini çalışma takvimine doğrudan yansıtmak.
- **Ezber Yerine Hands-On Laboratuvar:** Her kavramı sanal laboratuvar, yapılandırma dosyası veya vaka senaryosuyla bizzat doğrulamak.
- **Gerçek Dünya Mimari Muhakemesi:** Soruları en ucuz, en güvenli, en dayanıklı ve standarda en uygun çözüm mantığıyla okumak.

<!-- uaos:gorsel -->
![Bilgisayar donanımı](../../../assets/lessons/computer_hardware.webp)

> **🔎 Kavram Odağı · Bilgisayar donanımı** — Bilgisayar donanımı, bir bilgisayar sistemini oluşturan, elle tutulabilen fiziksel parçaların tümüne verilen addır. Anakart, merkezî işlem birimi (CPU), bellek, depolama aygıtları, grafik kartı, güç kaynağı, giriş ile çıkış aygıtları ve bunları içine alan kasa başlıca donanım bileşenleridir. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Bilgisayar_donan%C4%B1m%C4%B1)
>
> *Görsel: Retro-Computing Society of Rhode Island · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:PDP-11-M7270.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### Erişilebilirlik Matematiği
Paralel bağımsız bileşenlerle toplam sistem erişilebilirliği.

$$A_{\text{paralel}} = 1 - \prod_i (1 - A_i)$$

### 80/20 Hazırlık İlkesi
Blueprint'teki en yüksek ağırlıklı alanlar ve zayıf konular toplam puanın büyük bölümünü belirler.

### Aktif Geri Çağırma
Pasif video izlemek yerine aralıklı tekrar ve süreli senaryo çözümü kalıcılığı artırır.

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart LR
    A["Resmi Blueprint & Hedef"] --> B["Çekirdek Teori & Özet"]
    B --> C["Hands-On Lab / Vaka Pratiği"]
    C --> D["Süreli Deneme Sınavı"]
    D --> E["Zayıf Alan Kök Neden Tekrarı"]
    E -->|"Hedef Skor %85+"| F["Sınav & Portfolyo"]
```

---

## 4. Kademe 01 Uygulama ve Kendini Sınama Görevleri

1. **Kavram Haritası:** *CompTIA A+ & Security+* için en az 12 temel kavramı neden-sonuç ve hiyerarşi oklarıyla tek sayfada görselleştirin.
2. **İlk İlkeler Çözümlemesi:** Alanda sık kullanılan bir kuralın veya formülün hangi varsayımlar altında geçerli olduğunu ve nerede bozulduğunu yazın.
3. **Başlangıç Problemi:** Temel yasalardan birini kullanarak somut bir örnek olgu/veri üzerinde adım adım çözüm üretin ve birimleri doğrulayın.
4. **Literatür Özeti:** Aşağıdaki kanonik kaynakların ilk bölümlerinden birini okuyup 300 kelimelik eleştirel özet çıkarın.

---

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Fidye Yazılımı Riski İçin ALE Hesabı ve Güvenlik Kontrolü Maliyet-Fayda Analizi

Bir kurumda kritik dosya sunucusunun toplam varlık değeri (donanım + kesinti + veri kurtarma) $\text{AV} = 250\,000\text{ TL}$ olarak belirlenmiştir. Mevcut durumda fidye yazılımı bulaşması hâlinde maruziyet faktörü $\text{EF}_0 = 0.40$ ve yıllık gerçekleşme oranı $\text{ARO}_0 = 0.50$ (iki yılda bir) tahmin edilmektedir. Önerilen EDR (uç nokta algılama ve yanıt) + çevrimdışı (air-gapped) yedekleme paketinin yıllık maliyeti $\text{AC} = 18\,000\text{ TL}$ olup $\text{EF}_1 = 0.10$ ve $\text{ARO}_1 = 0.05$ düzeylerine iniş sağlamaktadır.

1. **Kontrol öncesi yıllık beklenen kayıp ($\text{ALE}_0$):**
$$\text{SLE}_0 = \text{AV} \times \text{EF}_0 = 250\,000 \times 0.40 = 100\,000\text{ TL}$$
$$\text{ALE}_0 = \text{SLE}_0 \times \text{ARO}_0 = 100\,000 \times 0.50 = 50\,000\text{ TL/yıl}$$

2. **Kontrol sonrası yıllık beklenen kayıp ($\text{ALE}_1$):**
$$\text{SLE}_1 = 250\,000 \times 0.10 = 25\,000\text{ TL}, \qquad \text{ALE}_1 = 25\,000 \times 0.05 = 1250\text{ TL/yıl}$$

3. **Kontrolün yıllık net değeri:**
$$\text{Net Fayda} = (\text{ALE}_0 - \text{ALE}_1) - \text{AC} = (50\,000 - 1250) - 18\,000 = 30\,750\text{ TL/yıl}$$

**Eleştirel Yorum:** Pozitif net fayda ($+30\,750\text{ TL/yıl}$) yatırımın ekonomik olarak kesinlikle rasyonel olduğunu gösterir. Güvenlik bütçesi kararlarında "bu kontrol pahalı mı?" yerine "artık riski kontrol maliyetinden daha fazla mı düşürüyor?" sorusu esas alınmalıdır.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Yedeklemenin Her Zaman Fidye Yazılımından Koruduğunu Sanmak:** Ağa sürekli bağlı çevrimiçi yedekler de şifrelenebilir; erişilebilirlik ve bütünlük için 3-2-1 kuralı ve değiştirilemez/çevrimdışı (immutable/offline) kopya şarttır.
2. **Bir Kontrolün Maliyetinin Koruduğu Varlığın ALE Değerini Aşabileceğini Görmezden Gelmek:** Yıllık kayıp beklentisinden pahalı bir kontrol negatif getiri üretir; teknik mükemmeliyet değil orantılı risk azaltma hedeflenmelidir.
3. **Kimlik Doğrulama (Authentication) ile Yetkilendirmeyi (Authorization) Karıştırmak:** Kimlik doğrulama kullanıcının kim olduğunu kanıtlar; yetkilendirme ise doğrulanan kimliğin hangi kaynaklara en az ayrıcalık ilkesiyle erişebileceğini belirler.

---

## 7. Öz Değerlendirme Soruları

1. Önerilen güvenlik paketinin yıllık maliyeti 55 000 TL olsaydı aynı risk parametreleriyle yatırım ekonomik olarak mantıklı olur muydu?
   *İpucu: Risk azaltım tutarı ($ALE_0 - ALE_1 = 48\,750\text{ TL}$) ile yıllık maliyeti doğrudan karşılaştırın.*
2. Güvenlik yatırım getirisi (ROSI) yüzdesi olarak $[(ALE_0 - ALE_1) - AC] / AC$ hesaplandığında bu örnekte sonuç kaç çıkar?
   *İpucu: 30 750 TL net faydayı 18 000 TL yıllık kontrol maliyetine bölüp yüzdeye çevirin.*
3. Ağ segmentasyonu ve en az ayrıcalık (least privilege) ilkeleri fidye yazılımında maruziyet faktörünü (EF) neden düşürür?
   *İpucu: Yanal hareketin (lateral movement) sınırlandırılmasının etkilenen dosya/sunucu oranına etkisini açıklayın.*

---

## 8. Kanonik Giriş Kaynakları

- **D. Gibson / M. Meyers** — *CompTIA Security+ & A+ Study Guides*: Temel güvenlik ve sistem desteği.
- **İlgili Kurum** — *Official Cert Guide / Study Guide*: Güncel sınav hedeflerinin resmi referansı.
- **J. Allspaw / Google SRE** — *Site Reliability Engineering*: Üretim güvenilirliği ve operasyon.
- **R. C. Martin / M. Kleppmann** — *Mimari ve Veri Kaynakları*: Uzun ömürlü temel ilkeler.
- **A. B. Badiru / P. L. M.** — *Project & Quality Management*: Süreç ve risk yönetimi.
