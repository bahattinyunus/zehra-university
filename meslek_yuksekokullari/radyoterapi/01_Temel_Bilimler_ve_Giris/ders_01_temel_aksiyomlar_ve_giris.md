[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Radyoterapi: Temel Aksiyomlar ve Kuramsal Giriş
### *Radyoterapi · Kademe 01 Ders ve Uygulama Modülü*

> *“Radyasyon tedavisinde başarı, tümöre verilen maksimum dozdan çok, sağlıklı dokuya gösterilen milimetrik saygıda gizlidir.” — **Harold Elford Johns***

Bu modül, **Radyoterapi** disiplinini ayakta tutan temel aksiyomları, iyonlaştırıcı radyasyonun fiziksel yasalarını ve klinik radyobiyoloji ilkelerini tanıtmaktadır. Onkoloji tedavilerinde doğrusal hızlandırıcılar (LINAC), brakiterapi üniteleri ve ileri görüntü kılavuzlu sistemler aracılığıyla yürütülen ışınlama süreçleri; yüksek enerjili fizik, insan anatomisi ve sıfır hata kültürünün birleştiği hassas bir disiplindir. Kademe 02–04 arasındaki tüm tedavi planlama, dozimetri, simülasyon ve cihaz kalite güvencesi dersleri bu aksiyomatik zemin üzerine kuruludur.

---

## 1. Disiplinin Epistemolojisi ve Çekirdek İlkeler

Radyoterapi biliminin temel sorunsalı, iyonlaştırıcı radyasyonun hücre DNA’sında yarattığı biyolojik hasarı seçici olarak tümör dokusuna yoğunlaştırmak ve çevre sağlıklı organları (risk altındaki organlar, OAR) tolerans dozlarının altında tutmaktır. Bu denge literatürde **terapötik oran** kavramıyla ifade edilir ve üç çekirdek epistemik ilke etrafında yönetilir.

Birinci ilke **dozimetrik doğruluk ve geometrik tekrarlanabilirliktir**. Radyoterapi tek bir seanstan değil, genellikle haftalara yayılan fraksiyonlardan oluşur. Uluslararası Radyasyon Birimleri ve Ölçümleri Komisyonu (ICRU) ilkelerine göre planlanan hedef hacme (PTV) ulaştırılan dozun nominal değerden sapması mümkün olduğunca $\%5$ sınırının altında tutulmalıdır. Bu hassasiyet ancak hasta immobilizasyon araçları (termoplastik maskeler, vakum yatakları), lazer hizalama sistemleri ve görüntü kılavuzluğu (IGRT) ile sürdürülebilir.

İkinci ilke **radyasyon güvenliği ve ALARA yaklaşımıdır**. İyonlaştırıcı radyasyon, hem hasta hem de sağlık personeli için deterministik (eşik dozlu) ve stokastik (olasılıksal) riskler taşır. Bu nedenle gereksiz her maruziyetin önlenmesi amacıyla zamanın kısaltılması, mesafenin artırılması ve uygun zırhlamanın kullanılması vazgeçilmez bir mesleki aksiyomdur. Ayrıca **Beş Doğru Kuralı** (doğru hasta, doğru tedavi alanı, doğru doz, doğru enerji/teknik, doğru zaman) her fraksiyon öncesinde çift kimlik doğrulamasıyla uygulanır.

Üçüncü ilke **ekip içi denetim, enfeksiyon kontrolü ve kayıt bütünlüğüdür**. Radyoterapi teknikeri; radyasyon onkoloğu ve medikal fizik uzmanının onayladığı planı hastaya eksiksiz uygulayan son güvenlik halkasıdır. İmmün sistemi baskılanmış onkoloji hastalarında **Enfeksiyon Zinciri**nin kırılması, immobilizasyon aparatlarının dezenfeksiyonu ve her seansın kayıt-doğrulama (R&V) sisteminde izlenmesi hasta güvenliğinin ayrılmaz parçasıdır.

<!-- uaos:gorsel -->
![Doğrusal parçacık hızlandırıcı](../../../assets/lessons/linear_particle_accelerator.webp)

> **🔎 Kavram Odağı · Doğrusal parçacık hızlandırıcı** — Doğrusal parçacık hızlandırıcı, yüklü atomaltı parçacıkları ya da iyonları, doğrusal bir ışın hattı boyunca uygulanan birtakım salınımlı elektrik potansiyelleriyle hızlandıran bir tür parçacık hızlandırıcıdır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Do%C4%9Frusal_par%C3%A7ac%C4%B1k_h%C4%B1zland%C4%B1r%C4%B1c%C4%B1)
>
> *Görsel: jjron · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Aust.-Synchrotron,-Linac,-14.06.2007.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Matematiksel Modeller ve Aksiyomatik Çerçeve

Radyoterapinin kuramsal çatısı, radyasyonun uzayda yayılımını, maddede soğurulmasını ve canlı dokudaki biyolojik yanıtını açıklayan üç temel matematiksel yasaya dayanır.

### 2.1. Ters Kare Yasası ve ALARA Güvenlik Kuralı

Noktasal ve izotropik bir radyasyon kaynağından çıkan foton akısı, kaynaktan uzaklığın karesiyle ters orantılı olarak azalır. Kaynaktan $d_1$ mesafedeki şiddet (veya doz hızı) $I_1$ ise $d_2$ mesafedeki şiddet:

$$I_2 = I_1 \left(\frac{d_1}{d_2}\right)^2$$

Bu yasa hem personel radyasyondan korunma hesaplarında hem de eksternal ışın tedavilerinde kaynak–cilt mesafesi (SSD) değiştiğinde meydana gelen doz düşüşünün (PDD düzeltmesi) hesaplanmasında temel araçtır.

### 2.2. Üstel Soğurulma Yasası (Beer–Lambert / Zayıflatma)

Monokromatik ve dar demet bir foton ışını, kalınlığı $x$ ve lineer zayıflatma katsayısı $\mu$ ($\text{cm}^{-1}$) olan bir ortamdan geçtiğinde şiddeti üstel olarak azalır:

$$I(x) = I_0 \, e^{-\mu x}$$

Zırhlama tasarımında sıklıkla **Yarı Değer Kalınlığı** ($\text{HVL} = \ln 2 / \mu \approx 0{,}693/\mu$) ve **Onda Bir Değer Kalınlığı** ($\text{TVL} = \ln 10 / \mu \approx 2{,}303/\mu$) kullanılır. Beton bunkerin duvar kalınlığı veya kurşun blokların etkinliği bu bağıntıdan türetilir.

### 2.3. Lineer–Kuadratik (LQ) Radyobiyoloji Modeli

Fraksiyonlu tedavinin mantığını açıklayan LQ modeli, $d$ dozuna maruz kalan hücrelerin sağkalım olasılığını ($S$) iki parametre ($\alpha$: tek vuruşlu öldürücü hasar, $\beta$: çift vuruşlu onarılabilir hasar) üzerinden tanımlar. Toplam $n$ fraksiyonluk bir rejimin biyolojik etkin dozu ($\text{BED}$):

$$\text{BED} = n d \left(1 + \frac{d}{\alpha/\beta}\right)$$

Erken yanıt veren dokular ve çoğu tümör için $\alpha/\beta \approx 10\;\text{Gy}$ alınırken, geç yanıt veren sağlıklı dokular (örneğin omurilik) için $\alpha/\beta \approx 2\text{–}3\;\text{Gy}$ kabul edilir. Bu fark, toplam dozu küçük fraksiyonlara bölerek sağlıklı dokuları korumanın matematiksel nedenidir.

| Yasa / Kavram | Biçimsel Bağıntı | Birim / Parametre | Klinik Uygulama Alanı |
| :--- | :--- | :--- | :--- |
| Ters Kare Yasası | $I_2 = I_1 (d_1/d_2)^2$ | $\text{mGy/dk}$, $\text{cm}$ | SSD düzeltmesi, brakiterapi ve ALARA |
| Üstel Zayıflatma | $I(x) = I_0 e^{-\mu x}$ | $\mu\;(\text{cm}^{-1})$, HVL | Zırhlama hesabı, kurşun blok / MLC |
| Soğurulmuş Doz | $D = dE / dm$ | $\text{Gray (Gy)} = \text{J/kg}$ | Tümör ve OAR doz reçetesi |
| Biyolojik Etkin Doz | $\text{BED} = nd(1 + d/(\alpha/\beta))$ | $\text{Gy}$ | Farklı fraksiyon şemalarını kıyaslama |
| ICRU Hedef Zinciri | $\text{GTV} \subset \text{CTV} \subset \text{PTV}$ | Hacim ($\text{cm}^3$) | Belirsizlik marjları ve konturlama |

---

## 3. Kavramsal ve Operasyonel İş Akışı

Modern bir radyoterapi merkezi, tanıdan son fraksiyona kadar kesintisiz kalite güvencesi altında çalışan çok aşamalı bir üretim hattına benzer. BT simülasyonda elde edilen üç boyutlu anatomik görüntüler tedavi planlama sistemine (TPS) aktarılır; burada hekim hedef hacimleri ve kritik organları belirler, medikal fizikçi ise doz dağılımını optimize eder.

```mermaid
flowchart LR
    A["Çift Kimlik & BT Simülasyon"] --> B["GTV/CTV/PTV & OAR Konturlama"]
    B --> C["Doz Hesabı & Plan Optimizasyonu (TPS)"]
    C --> D["Fizik Kalite Kontrol & Plan Onayı"]
    D --> E["IGRT Doğrulama & Fraksiyon Işınlaması"]
    E --> F["R&V Kayıt & Yan Etki İzlemi"]
    E -->|"Set-up Sapması > Tolerans"| G["Yeniden Konumlandırma & Fizik Bildirimi"]
```

---

## 4. Adım Adım Çözümlü Örnek: Zırhlama, Mesafe Düzeltmesi ve BED Karşılaştırması

**Vaka Tanımı:** Bir radyoterapi teknisyeni, $6\;\text{MV}$ foton enerjili zayıflatma ortamı için üç ayrı güvenlik ve planlama kontrolü yapmaktadır. (a) Kaynaktan $d_1 = 1{,}0\;\text{m}$ mesafede ölçülen sızıntı/saçılma doz hızı $I_1 = 180\;\mu\text{Sv/saat}$ ise $d_2 = 3{,}0\;\text{m}$ mesafedeki doz hızı nedir? (b) Bir koruyucu malzemenin $\text{HVL}$ değeri $1{,}2\;\text{cm}$ ise doz hızını $\%12{,}5$ düzeyine indirmek için kaç $\text{cm}$ kalınlık gerekir? (c) Bir tümör ($\alpha/\beta = 10\;\text{Gy}$) için standart $30 \times 2{,}0\;\text{Gy}$ şeması ile hipofraksiyone $20 \times 2{,}7\;\text{Gy}$ şemasının $\text{BED}_{10}$ değerlerini karşılaştırınız.

**Adım 1 — Ters Kare Hesabı:**
$$I_2 = 180 \times \left(\frac{1{,}0}{3{,}0}\right)^2 = 180 \times \frac{1}{9} = 20\;\mu\text{Sv/saat}$$
Mesafe üç katına çıktığında doz hızı dokuzda birine inmiştir.

**Adım 2 — Üstel Zayıflatma ve HVL Hesabı:** Hedeflenen aktarım oranı $I/I_0 = 0{,}125 = (1/2)^3$ olduğundan tam $3$ yarı değer kalınlığı gerekir:
$$x = 3 \times \text{HVL} = 3 \times 1{,}2 = 3{,}6\;\text{cm}$$
Doğrulama için $\mu = \ln 2 / 1{,}2 \approx 0{,}5776\;\text{cm}^{-1}$ yazıldığında $e^{-0{,}5776 \times 3{,}6} = e^{-2{,}0794} = 0{,}125$ bulunur.

**Adım 3 — LQ Modeli ile BED Karşılaştırması:**
- Standart şema ($30 \times 2{,}0\;\text{Gy} = 60\;\text{Gy}$):
  $$\text{BED}_{10,\text{std}} = 30 \times 2{,}0 \left(1 + \frac{2{,}0}{10}\right) = 60 \times 1{,}20 = 72{,}0\;\text{Gy}_{10}$$
- Hipofraksiyone şema ($20 \times 2{,}7\;\text{Gy} = 54\;\text{Gy}$):
  $$\text{BED}_{10,\text{hipo}} = 20 \times 2{,}7 \left(1 + \frac{2{,}7}{10}\right) = 54 \times 1{,}27 = 68{,}58\;\text{Gy}_{10}$$

**Yorum:** Toplam fiziksel doz $6\;\text{Gy}$ daha düşük olmasına rağmen hipofraksiyone şema biyolojik olarak $68{,}58\;\text{Gy}_{10}$ etki üretmektedir; ancak geç yanıt veren sağlıklı doku ($\alpha/\beta = 3\;\text{Gy}$) için aynı hesap yapıldığında standart şema $\text{BED}_3 = 100{,}0\;\text{Gy}_3$, hipofraksiyone şema ise $\text{BED}_3 = 102{,}6\;\text{Gy}_3$ değerine ulaşarak geç yan etki riskinin arttığını gösterir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

Radyoterapide yaygın bir yanılgı, toplam fiziksel dozun (Gy) tek başına biyolojik etkiyi belirlediğini sanmaktır. Yukarıdaki örnekte görüldüğü üzere aynı toplam doz farklı fraksiyon büyüklükleriyle verildiğinde hem tümör kontrol olasılığı hem de geç doku toksisitesi kökten değişir. Bu nedenle iki tedavi şeması kıyaslanırken mutlaka ilgili dokunun $\alpha/\beta$ oranı dikkate alınmalıdır.

İkinci yanılgı, ters kare yasasını geniş alanlı saçılma kaynaklarında veya hastaya çok yakın mesafelerde mutlak doğru kabul etmektir. Bu yasa yalnızca vakumda veya zayıflatması ihmal edilebilen ortamda **noktasal** kaynaklar için kesin sonuç verir; tedavi odası duvarlarından geri saçılan fotonlar veya geniş kolime edilmiş bir alan bu ideal varsayımı bozar. Üçüncü yanılgı ise "radyasyon hastasının odadan çıktığında çevresine radyasyon yaydığı" düşüncesidir. Eksternal ışın tedavisinde (LINAC fotonları) hasta **radyoaktif hâle gelmez**; yalnızca düşük enerjili fotonların ötesinde çok yüksek enerjilerde ($> 10\;\text{MV}$) ihmal edilebilir düzeyde nötron aktivasyonu gündeme gelir. Radyoaktivite taşıma riski esasen kalıcı brakiterapi implantlarında ve nükleer tıp uygulamalarında söz konusudur.

---

## 6. Öz Değerlendirme Soruları

1. Kaynaktan $2\;\text{m}$ uzakta $40\;\mu\text{Sv/saat}$ ölçülen bir doz hızını ters kare yasasıyla $10\;\mu\text{Sv/saat}$ seviyesine düşürmek için en az kaç metreye gidilmelidir?  
   *İpucu:* Şiddetin dörtte bire inmesi için mesafenin hangi oranda artması gerektiğini belirleyin.
2. $\text{GTV}$, $\text{CTV}$ ve $\text{PTV}$ kavramları arasındaki klinik farkları ve geometrik kapsama sırasını açıklayınız.  
   *İpucu:* Görüntülenebilir tümör, mikroskobik yayılım ve set-up/organ hareket belirsizliklerini eşleştirin.
3. Kurşun önlüklerin yüksek enerjili ($6\text{–}15\;\text{MV}$) LINAC ışın odası birincil demetinden korunmada yetersiz kalmasının fiziksel nedeni nedir?  
   *İpucu:* Tanısal X-ışını ($\text{keV}$) ile terapi fotonları ($\text{MeV}$) için yarı değer kalınlıklarını karşılaştırın.
4. Geç yanıt veren bir sağlıklı doku için $\alpha/\beta = 3\;\text{Gy}$ değerinin düşük olması fraksiyon büyüklüğüne duyarlılık hakkında ne söyler?  
   *İpucu:* $\text{BED}$ formülündeki $d/(\alpha/\beta)$ teriminin büyümesini inceleyin.
5. Eksternal radyoterapi uygulanan bir hastada **Beş Doğru Kuralı**nın ihlal edilmesinin en ağır sonuçları hangi aşamada önlenir?  
   *İpucu:* Kayıt-doğrulama (R&V) kilidi ve IGRT eşleştirme adımının rolünü tartışın.

---

## Kaynakça

1. Khan, F. M., & Gibbons, J. P. (2014). *Khan's The Physics of Radiation Therapy* (5th ed.). Lippincott Williams & Wilkins.
2. Hall, E. J., & Giaccia, A. J. (2019). *Radiobiology for the Radiologist* (8th ed.). Wolters Kluwer.
3. Podgorsak, E. B. (2005). *Radiation Oncology Physics: A Handbook for Teachers and Students*. International Atomic Energy Agency (IAEA).
4. ICRP Publication 103. *The 2007 Recommendations of the International Commission on Radiological Protection*.
5. T.C. Sağlık Bakanlığı / NDK. *Radyasyon Güvenliği Yönetmeliği ve Sağlıkta Kalite Standartları (SKS)*.
