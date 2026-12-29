[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Hukuk ve Yapay Zeka Etiği: İleri Uzmanlık ve Proje Tasarımı
### *Hukuk ve Yapay Zeka Etiği · Kademe 03 Ders ve Uygulama Modülü*

> *“Adalet ve stratejik öngörü, devletlerin ve medeniyetlerin kalıcılığını belirleyen iki temel sütundur.” — **İbn-i Haldun***

Bu modül, temel ve çekirdek kuramı (**Kademe 00–02**) tamamlayan öğrencinin **Hukuk ve Yapay Zeka Etiği** alanında belirli bir uzmanlaşma hattına odaklanarak gerçek dünya kısıtları altında uçtan uca proje tasarlamasını, düzenleyici etki analizi yürütmesini ve savunulabilir bir hukuki/etik yönetişim paketi üretmesini sağlar.

### Kavramsal ve Uygulamalı Çerçeve

Kademe 03 düzeyi, soyut etik ilkelerin tartışıldığı bir aşama değil; bir kurumun veya kamu otoritesinin önüne gelen **somut bir yapay zeka uyuşmazlığını veya yüksek riskli sistem devreye alımını** disiplinli metodolojiyle çözümleme aşamasıdır. Örneğin üretken bir yapay zeka sisteminin telif hakkı korunan eserlerle eğitilmesi, hastane triyajında algoritmik önceliklendirme veya sınır geçişlerinde biyometrik doğrulama projeleri; yalnızca hukukçu tarafından ya da yalnızca mühendis tarafından çözülemez. Başarılı bir proje; normatif hiyerarşi, teknik ölçüm, risk önceliklendirmesi ve paydaş iletişimini tek bir karar dosyasında birleştirir.

---

## 1. İleri Uzmanlaşma Hatları (Specialization Tracks)

| Uzmanlaşma Hattı | Çekirdek Problem Uzayı | Hedeflenen Başyapıt Çıktısı |
| :--- | :--- | :--- |
| **Uluslararası Hukuk & Tahkim** | Sınır aşan YZ zararları, UNCLOS/otonom deniz araçları, sözleşmeler ve tahkim | Gerekçeli hukuki mütalaa ve içtihat karşılaştırma dosyası |
| **Stratejik Güvenlik & Doktrin** | Otonom savunma sistemlerinde insan denetimi, caydırıcılık ve dezenformasyon | Masa başı kriz simülasyonu ve angajman doktrini taslağı |
| **İstihbarat & Açık Kaynak Analizi** | Deepfake/OSINT doğrulama, yapay zeka kaynaklı dezenformasyon ve kaynak güveni | Kaynak dereceli ACH brifing dosyası |
| **Kamu Politikası, Telif & Düzenleme** | Temel Haklar Etki Değerlendirmesi (FRIA), ürün sorumluluğu ve veri yönetişimi | Bakanlık/kurum politika notu ve uyum kontrol listesi |

---

## 2. Ödünleşim (Trade-Off), Biçimsel Değerlendirme ve Tasarım Doğrulama Çerçevesi

İleri düzey **Hukuk ve Yapay Zeka Etiği** projelerinde tek boyutlu optimizasyon yerine aşağıdaki dört kısıt dengelenir:

| Boyut | Temel Soru | Doğrulama Yöntemi |
| :--- | :--- | :--- |
| **Performans / Etki** | Sistemin veya düzenlemenin amaçlanan kamu yararı ölçülebilir düzeyde sağlanıyor mu? | Karşılaştırmalı vaka kıyaslaması, pilot ölçüm |
| **Güvenilirlik / Risk** | Kenar durumlar, kötüye kullanım (*red-teaming*) ve hak ihlali modları yönetiliyor mu? | Stres testi, FMEA, senaryo ve duyarlılık analizi |
| **Maliyet / Kaynak** | Uyum ve denetim maliyeti küçük aktörleri dışlamadan uygulanabilir mi? | Düzenleyici etki analizi (RIA) ve alternatif karşılaştırması |
| **Etik / Sürdürülebilirlik** | İnsan onuru, gizlilik, çevresel enerji/su ayak izi ve demokratik hesap verebilirlik korunuyor mu? | FRIA, yaşam döngüsü ve mevzuat uyum kontrolü |

### Çok Ölçütlü Risk ve Orantılılık Puanlaması
Düzenleyici seçenekler ($a_j$) ağırlıklandırılmış karar matrisiyle karşılaştırılır:

$$S(a_j) = \sum_{k=1}^{m} w_k \, u_k(a_j), \qquad \sum_{k=1}^{m} w_k = 1, \quad w_k \ge 0$$

Burada $u_k(a_j) \in [0,10]$ ilgili seçeneğin *temel hak koruması*, *hukuki belirlilik*, *yenilik/rekabet dostuluğu* ve *uygulama fizibilitesi* ölçütlerindeki puanını gösterir. Ağırlıkların ($w_k$) şeffaf biçimde ilan edilmesi, siyasi ve etik tercihlerin teknik rakamların arkasına saklanmasını önler.

---

## 3. Adım Adım İleri Proje Tasarım Atölyesi (FRIA ve Politika Seçeneği)

**Proje Konusu:** Bir büyükşehir belediyesi, toplu taşıma güvenliğini artırmak amacıyla tüm istasyonlarda gerçek zamanlı yüz tanıma tabanlı şüpheli kişi eşleştirme sistemi kurmak istemektedir. Sizden Kademe 03 proje ekibi olarak **Temel Haklar Etki Değerlendirmesi (FRIA)** ve üç politika seçeneğinin karşılaştırmalı karar dosyasını hazırlamanız istenmektedir.

**Adım 1 — Kapsam ve Normatif Çerçeve:**
Anayasal özel hayatın gizliliği, ölçülülük ilkesi (elverişlilik, gereklilik, orantılılık), KVKK/GDPR biyometrik veri hükümleri ve ayrımcılık yasağı birincil kısıtlar olarak listelenir.

**Adım 2 — Seçeneklerin Ağırlıklı Karar Matrisi:**
Ölçüt ağırlıkları: Temel hak koruması ($w_1 = 0.40$), Güvenlik katkısı ($w_2 = 0.25$), Hukuki belirlilik/uyum ($w_3 = 0.20$), Maliyet/fizibilite ($w_4 = 0.15$).

| Seçenek | Temel Hak ($0.40$) | Güvenlik ($0.25$) | Hukuki Uyum ($0.20$) | Maliyet ($0.15$) | Toplam Skor $S$ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **A: 7/24 Gerçek Zamanlı Yüz Tanıma** | 2.0 | 8.0 | 2.5 | 4.0 | **3.90** |
| **B: Sadece Savcılık Kararıyla Olay Sonrası İnceleme** | 7.5 | 6.5 | 8.5 | 7.5 | **7.45** |
| **C: Yüz Tanımasız Anomali Tespiti (Düşme/Kavga)** | 8.5 | 7.0 | 9.0 | 8.0 | **8.15** |

**Adım 3 — Duyarlılık Testi ve Tasarım Kararı:**
Seçenek A yalnızca *güvenlik ağırlığı* aşırı yükseltilse dahi ($w_2 > 0.70$) öne çıkabilir; ancak bu durum ölçülülük ilkesinin temel hak çekirdeğini zedeler. Seçenek C (kişisel kimliklendirme yapmayan anonim hareket anomalisi) ve ağır suçlarda sınırlı Seçenek B'nin hibrit biçimde uygulanması en dengeli ve hukuken savunulabilir mimariyi oluşturur.

---

## 4. Uygulamalı Proje Geliştirme Aşamaları

1. **Kapsam, Mevzuat Envanteri ve Kısıt Belgesi (Hafta 1–2):** Problem tanımı, birincil norm kaynakları, ölçülebilir başarı kriterleri ve kapsam dışı maddeler netleştirilir.
2. **Alternatif Tasarım ve Paydaş İncelemesi (Hafta 3–5):** En az üç politika/mimari yaklaşım avantaj, dezavantaj ve ağırlıklı karar matrisiyle karşılaştırılır; etkilenen grupların riskleri haritalanır.
3. **Prototip, FRIA ve Stres Testi (Hafta 6–11):** Hukuki mütalaa, uyum kontrol listesi, ACH matrisi veya küçük ölçekli red-team raporu iterasyonlarla sınanarak revize edilir.
4. **Final Teslim ve Jüri Savunması (Hafta 12–14):** Rapor, yeniden üretilebilir ekler, kaynakça ve 2 sayfalık yönetici özeti akran/jüri değerlendirmesine sunulur.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **“Matematiksel Karar Matrisi Objektif Gerçeği Verir” Yanılgısı:** Ağırlıklar ($w_k$) normatif değer yargılarıdır. Profesyonel bir rapor tek bir skor vermekle kalmaz, ağırlıklar değiştiğinde kararın hangi eşikte döndüğünü gösteren **duyarlılık analizi** sunar.
2. **Biyometrik ve Kişisel Veride Rıza Yeterliliği Yanılgısı:** Kamu alanında (ör. metro istasyonu veya zorunlu kamu hizmeti) bireyin gerçek bir reddetme şansı olmadığından “açık rıza” hukuken geçerli dayanak oluşturmaz; açık kanuni temel ve ölçülülük gerekir.
3. **Yalnızca Yabancı Mevzuatı Kopyalamak:** AB veya ABD metinleri doğrudan yerel hukuk sistemine çevrilemez; iç hukuk normlar hiyerarşisi, anayasal yargı içtihatları ve kurumsal denetim kapasitesi dikkate alınmalıdır.
4. **Paydaş Katılımının Atlanması:** Yüksek riskli projelerde yalnızca teknik uzmanların görüşüne başvurmak kör noktalar üretir; sivil toplum, son kullanıcı ve alan çalışanlarının deneyimi erken aşamada toplanmalıdır.

---

## 6. Öz Değerlendirme Soruları

1. Yukarıdaki toplu taşıma vakasında “gereklilik” (necessity) alt ilkesi neden Seçenek A'yı doğrudan zayıflatmaktadır?
   *İpucu: Aynı güvenlik amacına daha az hak sınırlayan Seçenek B/C ile ulaşılıp ulaşılamadığını değerlendiriniz.*
2. Bir yapay zeka projesinde *red-teaming* (kırmızı takım) testi ile standart birim testi arasındaki temel amaç farkı nedir?
   *İpucu: Beklenen çalışma koşulları vs. kötü niyetli/beklenmedik kenar durum keşfini karşılaştırınız.*
3. Üretken yapay zeka modellerinde eğitim verisi telif uyuşmazlıklarını çözmek için hangi iki temel politika aracı tartışılmaktadır?
   *İpucu: Lisanslama/şeffaflık yükümlülüğü ile metin ve veri madenciliği (TDM) istisnalarını inceleyiniz.*
4. Bir hukuki mütalaada “birincil kaynak” ile “ikincil kaynak” hiyerarşisi neden atıf disiplininin temelidir?
   *İpucu: Kanun metni ve bağlayıcı mahkeme kararı karşısında doktrin/yorumun yerini açıklayınız.*
5. Ağırlıklı karar matrisinde bir paydaş grubu duyarlılık analizinde $w_2 = 0.60$'a çıkarırsa Seçenek C hâlâ birinci mi olur, yoksa sonuç değişir mi?
   *İpucu: Değişen ağırlıkları normalleştirip ($w_1, w_3, w_4$ oranlarını koruyarak) yaklaşık sıralamayı kontrol ediniz.*

---

## 7. Önerilen İleri Araç Yığını

- **Araştırma & Atıf:** `Zotero`, `EUR-Lex`, `Resmi Gazete`, `ICJ/ECHR HUDOC`, `Anayasa Mahkemesi Bilgi Bankası`
- **OSINT & Ağ Analizi:** `QGIS`, `Maltego/Gephi`, `Wayback Machine`, `Flightradar/AIS`
- **Yazım, Modelleme & Görselleştirme:** `Obsidian/Markdown`, `Draw.io`, `Python (networkx)`

---

## Kaynakça

- **K. N. Waltz** — *Theory of International Politics*, Addison-Wesley.
- **M. Shaw** — *International Law*, Cambridge University Press.
- **R. J. Heuer Jr.** — *Psychology of Intelligence Analysis*, CSI.
- **Avrupa Birliği** — *Regulation (EU) 2024/1689 (Artificial Intelligence Act)* — Madde 27 FRIA Çerçevesi.
- **Avrupa Konseyi** — *Framework Convention on Artificial Intelligence and Human Rights, Democracy and the Rule of Law* (2024).
- **K. Crawford** — *Atlas of AI: Power, Politics, and the Planetary Costs of Artificial Intelligence*, Yale University Press.
