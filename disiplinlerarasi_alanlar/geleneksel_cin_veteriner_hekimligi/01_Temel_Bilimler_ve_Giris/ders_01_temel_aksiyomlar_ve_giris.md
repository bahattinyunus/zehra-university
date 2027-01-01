[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Geleneksel Çin Veteriner Hekimliği: Temel Aksiyomlar ve Kuramsal Giriş
### *Geleneksel Çin Veteriner Hekimliği · Kademe 01 Ders ve Uygulama Modülü*

> *“İyi uygulayıcı hastalığı tedavi eder; büyük uygulayıcı ise hastayı bütünüyle anlar ve korur.” — **William Osler***

Bu modül, **Geleneksel Çin Veteriner Hekimliği** disiplinini ayakta tutan temel aksiyomları, kavramsal yasaları ve biçimsel ilkeleri tanıtır. Kademe 02–04 arasındaki tüm ileri dersler ve uygulamalar bu aksiyomatik zemin üzerine inşa edilir.

### Tarihsel ve Kavramsal Çerçeve

Geleneksel Çin Veteriner Hekimliği (TCVM), binlerce yıllık klinik gözlem birikimini Yin-Yang dengesi, Beş Element (Wu Xing), Qi-Kan dolaşımı ve meridyen (Jing-Luo) ağı aksiyomlarıyla sistemleştiren bütüncül bir yaklaşımdır. Modern veteriner tıbbından farklı olarak hastalıkları yalnızca tekil bir patojen veya organ lezyonu şeklinde değil, organizma ile çevresel faktörler arasındaki dinamik örüntü (pattern/Zhi-Zheng) bozukluğu olarak sınıflandırır.

Bu giriş kademesinde kritik bilimsel disiplin, geleneksel örüntü farklılaştırma (Bian Zheng) dilini modern kanıta dayalı veteriner tıp ölçütleriyle (ör. AAEP topallık skoru, ağrı ölçekleri) köprülemektir. TCVM uygulamaları özellikle kronik ağrı, kas-iskelet sertliği ve yaşam kalitesi desteğinde bütünleyici (integrative) olarak kullanıldığında, tedavi etkisinin nesnel skorlarla izlenmesi ve kontrol grubuyla kıyaslanması epistemik güvenilirliği sağlar.

---

## 1. Epistemik Çekirdek İlkeler

- **Kanıta Dayalı Uygulama:** Klinik kararları güncel sistematik derlemeler, randomize çalışmalar ve ulusal/uluslararası kılavuzlara dayandırmak.
- **Hasta Güvenliği ve Biyoetik:** Önce zarar verme (primum non nocere), aydınlatılmış onam, mahremiyet ve enfeksiyon kontrolünü mutlak kılmak.
- **Multidisipliner Ekip Bakımı:** Tanı, tedavi, rehabilitasyon ve takip süreçlerinde hekim, hemşire, eczacı ve terapist eşgüdümü sağlamak.

<!-- uaos:gorsel -->
![At](../../../assets/lessons/horse.webp)

> **🔎 Kavram Odağı · At** — At (Equus ferus caballus), atgiller (Equidae) ailesine (familya) ait otobur bir toynaklı memeli. Evcil olan bu at alt türü (caballus alt türüne mensup atlar), Altay dağlarının her iki yanındaki açık arazilerde yaşayan ve “Prezewalski” denen yaban atlarıyla ve Amerikan bozkırlarında yaşayan, esasen evcil atların sonradan… [Vikipedi'de oku](https://tr.wikipedia.org/wiki/At)
>
> *Görsel: NokotaHorses.jpg: François Marchal derivative work: Dana boomer (talk) · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Nokota_Horses_cropped.jpg)*
<!-- /uaos:gorsel -->

---

## 2. Temel Yasalar, Modeller ve Aksiyomlar

### Bayesyen Tanı Güncellemesi
Test öncesi olasılık ve olabilirlik oranı (LR) ile hastalık olasılığını güncelleme.

$$P(D\mid T^+) = \frac{P(T^+\mid D)P(D)}{P(T^+)}$$

### Doz ve Klirens İlişkisi
Kararlı durum plazma derişimi ve infüzyon hızı dengesi.

$$C_{ss} = \frac{R_0}{CL}$$

### Kanıt Düzeyi Hiyerarşisi
Sistematik derleme > RKÇ > Kohort > Vaka-kontrol > Uzman görüşü.

---

## 3. Kavramsal Başlangıç Akışı

```mermaid
flowchart TD
    A["Başvuru & Vital Bulgular"] --> B["Anamnez & Klinik Değerlendirme"]
    B --> C{"Acil Tehdit / Kırmızı Bayrak?"}
    C -->|"Evet"| D["Acil Stabilizasyon & Triyaj"]
    C -->|"Hayır"| E["Ayırıcı Tanı & Hedefe Yönelik Tetkik"]
    E --> F["Kanıta Dayalı Tedavi / Bakım Planı"]
    F --> G["İzlem, Hasta Eğitimi & Rehabilitasyon"]
```

---

## 4. Kademe 01 Uygulama ve Kendini Sınama Görevleri

1. **Kavram Haritası:** *Geleneksel Çin Veteriner Hekimliği* için en az 12 temel kavramı neden-sonuç ve hiyerarşi oklarıyla tek sayfada görselleştirin.
2. **İlk İlkeler Çözümlemesi:** Alanda sık kullanılan bir kuralın veya formülün hangi varsayımlar altında geçerli olduğunu ve nerede bozulduğunu yazın.
3. **Başlangıç Problemi:** Temel yasalardan birini kullanarak somut bir örnek olgu/veri üzerinde adım adım çözüm üretin ve birimleri doğrulayın.
4. **Literatür Özeti:** Aşağıdaki kanonik kaynakların ilk bölümlerinden birini okuyup 300 kelimelik eleştirel özet çıkarın.

---

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Kronik At Topallığında Bütünleyici Akupunktur Protokolünün AAEP Skoru İle Karşılaştırılması

Kronik kas-iskelet kaynaklı topallığı olan $N = 40$ spor atı rastgele iki eşit gruba ayrılmıştır: $n_1 = 20$ at standart veteriner bakımına ek olarak haftada bir elektro-akupunktur (bütünleyici grup), $n_2 = 20$ at ise yalnızca standart bakım (kontrol grubu) almıştır. Değerlendirme, Amerikan At Uygulayıcıları Birliği (AAEP) topallık ölçeği ($0 = \text{normal}$, $5 = \text{ağırlık verememe}$) ile yapılmıştır.

1. **Başlangıç ve 6. hafta ortalamaları:**
- Bütünleyici grup: $\bar{x}_{1,\text{ön}} = 3.2 \longrightarrow \bar{x}_{1,\text{son}} = 1.4$ ($\Delta_1 = 1.4 - 3.2 = -1.8$ puan)
- Kontrol grubu: $\bar{x}_{2,\text{ön}} = 3.1 \longrightarrow \bar{x}_{2,\text{son}} = 2.3$ ($\Delta_2 = 2.3 - 3.1 = -0.8$ puan)

2. **Net grup farkı (farkların farkı - DiD):**
$$\text{DiD} = \Delta_1 - \Delta_2 = -1.8 - (-0.8) = -1.0\text{ puan}$$

**Eleştirel Yorum:** Her iki grupta da zamanla iyileşme görülmüştür; kontrol grubundaki $-0.8$ puanlık düşüş dinlenme ve standart bakımın etkisini yansıtır. Bütünleyici grupta gözlenen ek $1.0$ puanlık azalma umut vericidir, ancak değerlendiricinin körleştirilmesi (blinding) ve örneklem varyansına dayalı hipotez testi yapılmadan nedensel üstünlük kesin ilan edilmemelidir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Bütünleyici TCVM'yi Acil Travma veya Akut Enfeksiyon Tedavisinin Yerine Geçirmek:** Akut kırık, sepsis veya kolik cerrahisinde modern acil veteriner müdahalesi vazgeçilmezdir; TCVM tamamlayıcı ve destekleyici bir katman olarak konumlanır.
2. **Önce-Sonra Gelişimini Tamamen Akupunktura Bağlayıp Kontrol Grubunu İhmal Etmek:** Dinlenme, doğal iyileşme ve bakımveren beklentisi skorları aşağı çekebilir; gerçek ek etki ancak karşılaştırma grubuyla (DiD) ayrıştırılır.
3. **Yin-Yang ve Beş Element Kavramlarını Katı Anatomik Organlarla Birebir Eşitlemek:** Geleneksel sistemdeki 'Karaciğer' veya 'Böbrek' kavramları yalnızca modern histolojik organı değil, işlevsel düzenleyici ağları (tendonlar, kemik/yaşam özü gibi) ifade eder.

---

## 7. Öz Değerlendirme Soruları

1. Kontrol grubu olmadan yalnızca bütünleyici grubun 3.2'den 1.4'e düşmesine bakılsaydı tedavi etkisi kaç puan abartılmış olurdu?
   *İpucu: Kontrol grubunun kendiliğinden/standart bakımla sağladığı -0.8 puanlık iyileşmeyi göz önünde bulundurun.*
2. AAEP topallık değerlendirmesinde 'körleştirme' (blinding) yapılmadığında hangi önyargı türü sonucu şişirebilir?
   *İpucu: Hekimin veya at sahibinin tedavi beklentisine bağlı gözlemci yanlılığını (expectation bias) tartışın.*
3. Beş Element (Wu Xing) döngüsünde üretim (Sheng) ve denetim (Ke) ilişkileri klinik dengesizliği okumada nasıl kullanılır?
   *İpucu: Bir elementteki aşırılık veya eksikliğin komşu işlevsel ağlara etkisini kavramsal olarak açıklayın.*

---

## 8. Kanonik Giriş Kaynakları

- **J. Loscalzo, A. Fauci et al.** — *Harrison's Principles of Internal Medicine*: Klinik muhakeme ve iç hastalıkları referansı.
- **V. Kumar, A. Abbas, J. Aster** — *Robbins & Cotran Pathologic Basis of Disease*: Genel ve sistemik patoloji.
- **J. E. Hall** — *Guyton and Hall Textbook of Medical Physiology*: İnsan fizyolojisi ve homeostaz.
- **B. G. Katzung** — *Basic & Clinical Pharmacology*: Klinik farmakoloji ve ilaç güvenliği.
