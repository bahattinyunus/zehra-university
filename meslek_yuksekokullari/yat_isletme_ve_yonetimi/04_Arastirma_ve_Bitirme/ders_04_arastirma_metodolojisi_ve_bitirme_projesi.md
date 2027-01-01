[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Yat İşletme ve Yönetimi: Araştırma Metodolojisi ve Bitirme Projesi
### *Yat İşletme ve Yönetimi · Kademe 04 Ders ve Uygulama Modülü*

> *“Uygulamaya dökülmeyen teori eksiktir; atölye ve saha ustalığı mühendisliğin can damarıdır.” — **El-Cezerî***

Bu modül, **Yat İşletme ve Yönetimi** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Yat işletme ve yönetimi bitirme projeleri; marina operasyonları, çarter (kiralama) gelir yönetimi, sezonluk bakım bütçelemesi ve deniz turizmi pazar analizini gerçekçi maliyet-gelir verileriyle birleştiren uygulamalı çalışmalardır. Yatçılık sektörünün en belirgin yapısal özelliği yüksek mevsimsellik ve sabit bağlama/sigorta/kışlama giderleridir; bu nedenle brüt kiralama cirosuna bakarak yapılan değerlendirmeler işletmenin gerçek nakit dönüşünü gizler.

Yöntemsel sağlamlık, acente komisyonları, dönüş (turnaround) değişken giderleri ve kış dönemi bakım rezervlerinin şeffaf biçimde ayrıştırılmasını gerektirir. Başabaş doluluk analizi ve duyarlılık senaryoları, hem yat sahibi hem de marina işletmecisi için veriye dayalı fiyatlandırma ve kapasite planlama zemini sunar.

---

## 1. Bitirme Araştırma Tasarımı ve Yöntemler

| Yöntem / Yaklaşım | Kapsam ve Uygulama Amacı |
| :--- | :--- |
| **Arıza Modu ve Etkileri (FMEA)** | Sık yaşanan arızaların şiddet, olasılık ve tespit puanlaması. |
| **Ölçüm Sistem Analizi** | Tekrarlanabilir ölçüm ve kumpas/cihaz doğrulama. |
| **Verim ve Duruş Analizi** | MTBF/MTTR metrikleriyle bakım etkinliği hesabı. |

---

## 2. Güncel Açık Problemler ve Bitirme Konu Havuzu

1. **Eski ekipmanlara düşük maliyetli IoT sensörleriyle kestirimci bakım eklenmesi**
2. **Enerji verimliliğini artıracak sürücü ve yalıtım iyileştirmeleri**
3. **Güvenlik kritik tesislerde dijital ikiz destekli personel eğitimi**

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Sezonluk Çarter Yat İşletmesinde Katkı Payı ve Başabaş Doluluk Analizi

$24$ haftalık Akdeniz çarter sezonunda faaliyet gösteren $15\text{ m}$'lik bir yatın haftalık liste fiyatı $8000\text{ EUR}$, acente komisyonu $\%15$ ($1200\text{ EUR}$), haftalık değişken temizlik/devir gideri $1200\text{ EUR}$ ve yıllık sabit gideri (marina bağlama, sigorta, kışlama ve bakım) $68\,000\text{ EUR}$ olsun. Haftalık katkı payı:

$$\text{KP}_{\text{hafta}} = 8000(1 - 0{,}15) - 1200 = 6800 - 1200 = 5600\text{ EUR}$$

Başabaş kiralama haftası ve doluluk oranı:

$$N_{\text{BB}} = \frac{68\,000}{5600} \approx 12{,}14\text{ hafta}\;(\text{en az }13\text{ hafta},\; \%54{,}2\text{ doluluk})$$

$\%75$ doluluk ($18$ hafta) gerçekleştiğinde net kiralama geliri $122\,400\text{ EUR}$, toplam değişken gider $21\,600\text{ EUR}$ ve işletme kârı (amortisman öncesi) $122\,400 - 21\,600 - 68\,000 = 32\,800\text{ EUR}$ olur. Sezonun sonbahar aylarında fiyat indirimi kararı katkı payı eşiğine göre verilmelidir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Çarter fiyatını doğrudan brüt gelir sayıp acente komisyonu ve işletme kesintilerini ihmal etmek:** Komisyon (%15–20), marina vergileri ve hasar/arıza yedekleri dışlandığında yatırımın geri dönüş süresi aşırı iyimser hesaplanır.
2. **Mevsim dışı düşük talepte fiyatı her zaman sabit birim maliyete göre tutmak:** Kısa vadede sabit marina ve sigorta gideri zaten ödendiğinden değişken maliyeti ($1200\text{ EUR}$) aşan net her rezervasyon sabit gidere katkı sağlar.
3. **Yat bakım bütçesini yalnızca önceki yılın arızasız giderine eşitlemek:** Motor saati, arma yenileme ve zehirli boya gibi dönemsel ağır bakımlar yıllık rezerv (sinking fund) ayrılmazsa nakit krizi yaratır.

---

## 7. Öz Değerlendirme Soruları

1. Haftalık liste fiyatı rekabet nedeniyle $\%10$ indirilip $7200\text{ EUR}$ yapılırsa başabaş hafta sayısı kaça yükselir?
   *İpucu: Yeni net gelir $6120\text{ EUR}$, katkı payı $4920\text{ EUR}$ olur; $68\,000 / 4920 \approx 13{,}82$ (en az $14$ hafta) gerektiğini doğrulayın.*
2. Bir marina doluluk ve hizmet kalitesi araştırmasında yabancı bayraklı ve yerli tekne sahiplerini neden ayrı tabakalandırmalısınız?
   *İpucu: Beklentiler (kışlama hizmeti, teknik atölye, gümrük/transitlog hızı) ve fiyat esnekliği iki segment arasında farklılaşır.*
3. Yat işletmesinde Mavi Bayrak veya sürdürülebilir marina sertifikalarının finansal faydası nasıl ölçülebilir?
   *İpucu: Çevre duyarlı üst segment müşterinin kalış süresi, tekrar ziyaret oranı ve bağlama fiyatı primi üzerinden kıyaslama yapılabilir.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **R. L. Boylestad** — *Introductory Circuit Analysis*: Temel elektrik ve devre uygulamaları.
- **TSE / MEB Modülleri** — *Teknik Resim ve Ölçme Bilgisi*: Standart çizim ve atölye pratikleri.
- **M. Groover** — *Automation, Production Systems*: Otomasyon ve üretim sistemleri.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
