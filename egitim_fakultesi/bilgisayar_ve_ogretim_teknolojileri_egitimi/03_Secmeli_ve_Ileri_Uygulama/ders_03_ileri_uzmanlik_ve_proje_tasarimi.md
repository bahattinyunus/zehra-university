[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Uyarlamalı Öğrenme Sistemleri, AI Pedagojik Ajanlar ve Capstone Tasarımı

### *Bilgisayar ve Öğretim Teknolojileri Eğitimi · Kademe 03 Ders ve Uygulama Modülü*

> *“Yapay zekâ destekli bir öğrenme ortamının gerçek sınavı, öğrenciye cevabı ne kadar hızlı verdiği değil; öğrencinin kendi cevabını bulmasını sağlayan Sokratik soruyu ne zaman sorduğudur.”* — **Akıllı Öğretim Sistemleri İlkesi**

---

Bu modül, **Bilgisayar ve Öğretim Teknolojileri Eğitimi (BÖTE)** alanında uyarlamalı öğrenme sistemleri (*adaptive learning*), psikometrik kestirim modelleri (BKT/IRT), yapay zekâ tabanlı pedagojik ajanlar ve öğrenme analitiği (*learning analytics*) capstone projesi tasarımını kapsamlı biçimde ele alır. Kademe 01–02’de edinilen öğretim tasarımı, web programlama, veri tabanı ve eğitim psikolojisi temelleri; bu kademede **gerçek öğrenci etkileşimlerini ölçen, açıklanabilir, erişilebilir ve pedagojik olarak doğrulanmış** çalışan yazılım sistemlerine dönüştürülür.

---

## 1. Kuramsal ve Teknolojik Çerçeve: Uyarlamalı Sistemlerin Dört Ayağı

Tarihsel olarak bilgisayar destekli öğretim (CAI), doğrusal ders sunumlarından 1970–80’lerde **Akıllı Öğretim Sistemleri**ne (*Intelligent Tutoring Systems — ITS*), 2000’lerde ise **LMS + Öğrenme Analitiği** ekosistemine evrilmiştir. Günümüzün LLM/RAG destekli pedagojik ajanları, öğrenciyle doğal dilde etkileşim kurabilse de tek başına “iyi bir öğretmen” değildir: Pedagojik iskele (*scaffolding*) kuramından, psikometrik modellemeden ve veri gizliliği standartlarından (KVKK/GDPR) kopuk bir sohbet botu, öğrenciye cevabı doğrudan vererek **bilişsel kısayol** ve yüzeysel öğrenme yaratır.

Bu nedenle ileri BÖTE projesi dört katmanı birlikte kurgular: (1) **Alan Modeli** (kazanımlar ve kavram bağımlılık grafiği), (2) **Öğrenci Modeli** (öğrencinin gizil yetenek düzeyi $\theta$ veya beceri ustalık olasılığı $P(L_t)$), (3) **Pedagojik Model** (yanıt doğruluğu ve hata tipine göre Sokratik ipucu seçimi) ve (4) **Arayüz / Telemetri Katmanı** (`WCAG 2.2 AA` uyumlu erişilebilir UI ve `xAPI` etkinlik kayıtları).

<!-- uaos:gorsel -->
![Bilgisayar laboratuvarı](../../../assets/lessons/computer_lab.webp)

> **🔎 Kavram Odağı · Bilgisayar laboratuvarı** — Bilgisayar laboratuvarı, kütüphaneler, okullar, hükümet binaları, fen laboratuvarları, toplum merkezleri gibi kamuya açık alanlarda yer alan bir odanın internete bağlı bilgisayarlarla dekore edilerek, kişilerin bilgisayar üzerinden çalışma ve işlem yapmalarını sağlayan odalardır. Bu odalar İnternet kafelerden farklıdır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Bilgisayar_laboratuvar%C4%B1)
>
> *Görsel: PurchY0 · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Contemporary_Computer_Lab.jpg)*
<!-- /uaos:gorsel -->

---

## 2. İleri Uzmanlaşma Odakları

| Uzmanlaşma Alanı | Problem Uzayı | Teknoloji Yığını | Beklenen Bilimsel/Teknik Çıktı |
| :--- | :--- | :--- | :--- |
| **Akıllı Öğretim Sistemleri (ITS)** | Öğrenci hatasına göre adım adım Sokratik ipucu ve iskele (*scaffolding*) üretimi | `Python`, `BKT/IRT`, `LLM + RAG`, `FastAPI` | Kişiselleştirilmiş mikro-öğretmen ajanı |
| **Oyunlaştırılmış Sanal Laboratuvar** | Fizik, kimya veya ağ topolojisi için etkileşimli Web simülasyonu | `HTML5 Canvas`, `Three.js`, `PhET` stili | Tarayıcı tabanlı deneysel simülasyon |
| **Eğitim Veri Madenciliği (EDM)** | LMS loglarından erken dönem bırakma (*dropout*) risk tahmini | `pandas`, `scikit-learn`, `SHAP` | Açıklanabilir erken uyarı panosu |
| **Erişilebilir Mobil Öğrenme** | Düşük bant genişliğinde çalışan, ekran okuyucu uyumlu çevrimdışı PWA | `PWA`, `IndexedDB`, `WCAG 2.2 AA` | Çevrimdışı erişilebilir öğrenme modülü |

---

## 3. Açık Kaynak Eğitim Teknolojisi Araç Yığını ve Psikometrik Model

Modern uyarlamalı sistemler açık standartlar üzerine inşa edilmelidir. İçerik ve ders yönetimi için `Moodle`, `Canvas LMS`, `H5P`, `Adapt Learning` ve `JupyterHub / nbgrader` yaygın biçimde kullanılır. Öğrenme etkinliklerinin platformlar arası taşınabilmesi için **xAPI (Experience API / Tin Can)** JSON ifadeleri (`Actor–Verb–Object`), bir **LRS (Learning Record Store — ör. Learning Locker)** üzerinde saklanır; araç entegrasyonu ise **LTI 1.3** güvenlik standardıyla sağlanır.

Psikometrik ve uyarlamalı ölçme çekirdeğinde ise `Python (pyBKT, girth)`, `R (mirt, ltm)` ve açıklanabilir yapay zekâ için `SHAP` kütüphaneleri kullanılır. Özellikle **2 Parametreli Lojistik Madde Tepki Kuramı (2PL IRT)**, bir öğrencinin $\theta$ yetenek düzeyinde $a_i$ ayırt edicilik ve $b_i$ güçlük parametresine sahip bir soruyu doğru yanıtlama olasılığını şöyle modeller:

$$P(X_i = 1 \mid \theta) = \frac{1}{1 + e^{-a_i(\theta - b_i)}}$$

Uyarlamalı testte (**CAT**) bir sonraki soru, öğrencinin mevcut $\theta$ kestiriminde **Fisher Bilgi Fonksiyonunu** maksimize eden madde seçilerek belirlenir:

$$I_i(\theta) = a_i^2 \cdot P_i(\theta) \cdot (1 - P_i(\theta))$$

Bu sayede çok az sayıda soruyla (klasik testlerin %40–60’ı kadar) yüksek ölçme hassasiyetine ulaşılır.

---

## 4. Bitirme Projesi: Uyarlamalı Ölçme (CAT) ve xAPI Öğrenme Analitiği Platformu

Öğrenci; belirli bir STEM veya dil alanında, soruları öğrenci düzeyine ($\theta$) göre dinamik seçen, etkileşimleri `xAPI` formatında kaydeden ve öğretmen/öğrenciye görsel yetkinlik haritası sunan bir platform geliştirir:

```mermaid
flowchart LR
    UI["Erişilebilir Web Arayüzü\n(WCAG 2.2 AA)"] --> CAT["Uyarlamalı Seçim Motoru\n(2PL IRT / Maks. Bilgi)"]
    CAT --> FB["Sokratik Geri Bildirim &\nHata Tanı Modülü"]
    UI --> LRS["xAPI Etkinlik Günlüğü\n(JSON Statements)"]
    LRS --> DASH["Öğrenme Analitiği Panosu\n(Ustalık Haritası & Risk)"]
```

---

## 5. Adım Adım Çözümlü Psikometrik Seçim Örneği (2PL IRT / CAT)

Bir öğrencinin güncel yetenek kestiriminin $\hat{\theta} = 0.5$ olduğunu varsayalım. Soru havuzunda iki aday madde vardır:
- **Madde A:** $a_A = 1.5$, $b_A = 0.5$ (öğrencinin düzeyine tam eşit)
- **Madde B:** $a_B = 1.5$, $b_B = 2.0$ (öğrenci için oldukça zor)

**Adım 1 — Doğru Yanıtlama Olasılıklarını Hesaplama:**
- Madde A için $a_A(\theta - b_A) = 1.5(0.5 - 0.5) = 0 \implies P_A = \frac{1}{1+e^0} = 0.50$.
- Madde B için $a_B(\theta - b_B) = 1.5(0.5 - 2.0) = -2.25 \implies P_B = \frac{1}{1+e^{2.25}} \approx 0.095$.

**Adım 2 — Fisher Bilgi Değerini Karşılaştırma:**
- $I_A(0.5) = 1.5^2 \times 0.50 \times 0.50 = 2.25 \times 0.25 = \mathbf{0.5625}$
- $I_B(0.5) = 1.5^2 \times 0.095 \times 0.905 \approx 2.25 \times 0.086 = \mathbf{0.1935}$

**Adım 3 — Uyarlamalı Seçim Kararı:** Madde A, Madde B’nin neredeyse **üç katı** ölçme bilgisi ürettiği için CAT motoru bir sonraki adımda **Madde A**’yı seçer. Yanıt doğruysa $\hat{\theta}$ yukarı, yanlışsa aşağı güncellenir ve süreç durma koşuluna (`SE < 0.30` veya maksimum madde sayısı) kadar sürer.

### Değerlendirme Rubriği

1. **Psikometrik Doğruluk:** Seçim algoritması simüle edilmiş 100 sanal öğrencide $\theta$ kestirim hatasını (`RMSE < 0.35`) yakalamalıdır.
2. **Erişilebilirlik (WCAG 2.2):** Klavye ile tam gezilebilirlik, WCAG AA kontrast ($\ge 4.5:1$), alt metinler ve semantik ARIA etiketleri.
3. **Pedagojik Geçerlilik:** İçerik uzmanından alınmış hedefler–kazanımlar–ölçme uyum tablosu ve etik/KVKK onay notu.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

İlk yaygın yanılgı, **“yapay zekâ ajanı doğrudan doğru cevabı verince öğrenme hızlanır”** sanısıdır. Oysa bilişsel yük ve *desirable difficulties* araştırmaları, öğrenci mücadele etmeden sunulan yanıtların kısa süreli akıcılık illüzyonu yarattığını ve kalıcı transferi zayıflattığını gösterir; etkili ajan kademeli ipucu (*hint ladder*) kullanmalıdır.

İkinci hata, **sadece doğruluk puanına bakıp “kara kutu” risk modeli kurmaktır**. Öğrencinin bırakma riskini açıklayamayan bir yapay zekâ uyarısı öğretmene hiçbir eyleme geçirilebilir bilgi sunmaz; `SHAP` gibi açıklanabilirlik araçları ve pedagojik müdahale planı şarttır. Üçüncü kritik hata ise **erişilebilirliği proje sonuna bırakmaktır**: Ekran okuyucu uyumu, klavye odağı ve renk kontrastı mimari tasarımın ilk gününden itibaren kurulmazsa sonradan eklenmesi büyük maliyet ve hata doğurur.

---

## 7. Öz Değerlendirme Soruları

1. **Soru:** 2PL IRT modelinde bir öğrencinin $\theta$ düzeyine eşit güçlükteki ($b_i = \theta$) bir maddenin neden en yüksek Fisher bilgisini verdiğini matematiksel olarak açıklayın. *(İpucu: $P(1-P)$ çarpımının $P = 0.5$ noktasında maksimuma ulaştığını gösterin.)*
2. **Soru:** Klasik SCORM ile `xAPI` (Tin Can) standartları arasındaki temel veri ve bağlam farkı nedir? *(İpucu: Sadece LMS içi oturum/skor vs. mobil, simülasyon ve çevrimdışı öğrenme kayıtları.)*
3. **Soru:** Bir LLM tabanlı pedagojik ajanda “Sokratik ipucu” tasarımının doğrudan yanıt vermekten pedagojik üstünlüğü nedir? *(İpucu: Yakınsal Gelişim Alanı ve aktif geri çağırma mekanizmasına değinin.)*
4. **Soru:** Eğitim veri madenciliğinde “algoritmik yanlılık” (*bias*) hangi koşullarda oluşabilir? *(İpucu: Eksik temsil edilen öğrenci grupları ve sosyoekonomik erişim farklarını düşünün.)*
5. **Soru:** `WCAG 2.2 AA` uyumlu bir uyarlamalı öğrenme arayüzünde mutlaka sağlanması gereken üç somut kontrol maddesi sayın. *(İpucu: Kontrast oranı, klavye gezilebilirliği ve semantik ARIA/etiketleme.)*

---

## Kaynakça

- **Baker, R. S.** (2019). Challenges for the Future of Educational Data Mining: The Baker Learning Analytics Prizes. *Journal of Educational Data Mining*, 11(1), 1–17.
- **Embretson, S. E., & Reise, S. P.** (2013). *Item Response Theory for Psychologists*. New York: Psychology Press.
- **Koedinger, K. R., Corbett, A. T., & Perfetti, C.** (2012). The Knowledge-Learning-Instruction Framework: Bridging the Science-Practice Chasm to Enhance Robust Student Learning. *Cognitive Science*, 36(5), 757–798.
- **VanLehn, K.** (2011). The Relative Effectiveness of Human Tutoring, Intelligent Tutoring Systems, and Other Tutoring Systems. *Educational Psychologist*, 46(4), 197–221.
- **W3C.** (2023). *Web Content Accessibility Guidelines (WCAG) 2.2*. W3C Recommendation.
