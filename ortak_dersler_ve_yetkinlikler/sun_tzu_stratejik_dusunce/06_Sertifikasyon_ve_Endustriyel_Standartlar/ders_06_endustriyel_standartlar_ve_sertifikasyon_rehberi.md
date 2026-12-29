[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Sun Tzu Stratejik Düşünce: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Sun Tzu Stratejik Düşünce · Kademe 06 Ders ve Uygulama Modülü*

> *“Kendi zihnini ve alışkanlıklarını yöneten insan, dış dünyanın dalgalanmaları karşısında sarsılmaz.” — **Marcus Aurelius***

Bu modül, **Sun Tzu'nun *Savaş Sanatı* ilkelerini** (ön hesaplama, konumlanma, asimetri, istihbarat ve savaşmadan kazanma) modern kurumsal strateji, rekabet analizi ve dayanıklılık standartlarına (**Porter**, **OODA**, **Wardley Mapping**, **ISO 31000**, **ISO 22301**) bağlayarak uygulanabilir bir stratejik karar portfolyosuna dönüştürmek amacıyla hazırlanmıştır. Strateji, taktiksel koşturmaca değil; **nereye oynanacağını, nerede oynanmayacağını ve kısıtlı kaynakların hangi darboğaza odaklanacağını** seçmektir.

---

## 1. Stratejik Çerçeveler, Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Çerçeve / Sertifika | Kurum / Kuramcı | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Klasik Strateji** | **Beş Faktör & Yedi Hesaplama** | Sun Tzu (*Savaş Sanatı*) | Yol (amaç), hava (zamanlama), yer (pazar), komutan (liderlik), disiplin (yönetişim). |
| **Rekabet Yapısı** | **Porter Beş Güç & Değer Zinciri** | Michael Porter | Sektör kârlılığı, giriş engelleri, ikame tehdidi ve pazarlık gücü analizi. |
| **Durumsal Evrim** | **Wardley Mapping** | Simon Wardley | Değer zincirinin belirsizlik–emtialaşma ekseninde konumlandırılması ve zamanlama. |
| **Hızlı Karar Döngüsü** | **OODA Loop (Gözlem–Yönelim–Karar–Eylem)** | John Boyd | Belirsiz ve hızlı değişen rekabet ortamında tempo ve adaptasyon üstünlüğü. |
| **Risk ve Dayanıklılık** | **ISO 31000 & ISO 22301 (BCM)** | ISO | Kurumsal risk yönetimi, iş sürekliliği ve kriz senaryolarına hazırlık standardı. |
| **Strateji Çekirdeği** | **Rumelt Stratejik Çekirdeği (Kernel)** | Richard Rumelt | Teşhis (*diagnosis*), yönlendirici politika ve tutarlı eylem seti disiplini. |
| **Kurumsal Sertifika** | **CSCP / SMS / Strategic Management (IAP/SMS)** | Strategic Management Society / ASP | Kurumsal strateji planlama, rekabet istihbaratı ve icra sertifikasyonu. |

---

## 2. Stratejik Analiz ve Sınav / Uygulama Hazırlık Planı

1. **Teşhis ve İstihbarat (%30):** Birincil veri toplama, rakip maliyet/yetenek haritası, *base-rate* analizi ve kör nokta (*pre-mortem*) tespiti.
2. **Konumlanma ve Asimetri (%25):** Güçlü rakibin kalesine cephe saldırısı yerine savunmasız nişlere odaklanma ve düşük maliyetli opsiyonellik.
3. **Kaynak Tahsisi ve Beklenen Değer (%25):** Fırsat maliyeti, karar ağacı, beklenen değer (EV) ve tersine çevrilebilir (Tip 2) vs. geri dönüşsüz (Tip 1) kararlar.
4. **İcra, Tempo ve Geri Bildirim (%20):** OKR bağlantısı, erken uyarı göstergeleri (*kill criteria*) ve OODA geri bildirim çevrimi.

---

## 3. Çözümlü Uygulamalı Vaka: Asimetrik Pazar Girişi ve Beklenen Değer (EV) Analizi

**Senaryo:** Sermayesi sınırlı bir B2B yazılım girişimi (`200.000 USD` bütçe), pazarın `%65`'ini elinde tutan büyük bir rakiple karşılaşmaktadır. Yönetim iki strateji arasındadır:
- **Strateji A (Cephe Çatışması):** Tüm özellikleri klonlayıp genel pazara reklamla girmek. Başarı olasılığı `%15` (`+1.200.000 USD` net değer), başarısızlık olasılığı `%85` (`-200.000 USD` bütçe kaybı).
- **Strateji B (Sun Tzu "Boşluğa Saldırı" / Niş Konumlanma):** Rakibin ihmal ettiği regüle bir niş sektöre (ör. ISO uyumlu yerel raporlama) odaklanıp düşük maliyetli ortaklıklarla girmek. Başarı olasılığı `%55` (`+480.000 USD`), kısmi başarı `%30` (`+60.000 USD`), başarısızlık `%15` (`-120.000 USD`, kalan nakit korunur).

**Beklenen Değer (EV) Hesabı:**
- $\text{EV}_A = (0{,}15 \times 1.200.000) + (0{,}85 \times -200.000) = 180.000 - 170.000 = \mathbf{+10.000\text{ USD}}$ *(yüksek iflas/yıkım riski!)*
- $\text{EV}_B = (0{,}55 \times 480.000) + (0{,}30 \times 60.000) + (0{,}15 \times -120.000) = 264.000 + 18.000 - 18.000 = \mathbf{+264.000\text{ USD}}$

**Stratejik Yorum (Sun Tzu & ISO 31000):**
- Strateji A yalnızca daha düşük EV üretmekle kalmaz, aynı zamanda `%85` olasılıkla girişimin tüm nakdini tüketerek oyun dışı kalma (*ruin problem*) riski doğurur.
- Strateji B, **asimetrik üstünlük** ilkesiyle rakibin maliyet yapısının kârlı görmediği segmente yerleşir; başarısızlık hâlinde bile `80.000 USD` tampon bırakır. Ayrıca *kill criterion* önceden tanımlanır: "6. ayda 12 ücretli pilot kuruma ulaşılamazsa segment pivotu yapılır."

---

## 4. Profesyonel Portfolyo Kontrol Listesi

- [ ] **1 Sayfalık Rumelt Strateji Kartı:** Teşhis, yönlendirici politika, tutarlı eylemler ve açıkça "yapmayacaklarımız" listesi.
- [ ] **Porter & Wardley Haritası:** Seçilen bir sektörün evrim haritası ve rekabet gücü değerlendirmesi.
- [ ] **Pre-Mortem ve Kriz Senaryosu (ISO 22301):** En olası 5 başarısızlık nedeni, erken uyarı metriği ve B planı.
- [ ] **Karar Ağacı & EV Modeli:** Opsiyonellik ve *kill criteria* içeren kaynak tahsisi tablosu.

---

## 5. Sun Tzu Stratejik Düşünce Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Temel Seviye** | Strateji / İş Analisti | Pazar araştırması, rakip haritalama ve karar destek tabloları. |
| **İleri Seviye** | Strategy Manager / BizOps | İş birimi konumlanması, EV modellemesi ve yıllık planlama. |
| **Liderlik** | Head of Strategy / Chief of Staff | Çok yıllı portföy tahsisi, M&A/ortaklık değerlendirmesi ve kriz yönetimi. |
| **Polimatik Ustalık** | CEO / Board Advisor / Stratejist | Asimetrik pazar inşası, ekosistem mimarisi ve uzun dönemli dayanıklılık. |

---

## 6. Öz Değerlendirme Soruları

1. **Sun Tzu'nun 'savaşmadan boyun eğdirme' ilkesini modern bir şirketin rekabetçi hendek (*moat*) ve standart belirleme stratejisiyle ilişkilendiriniz.**
2. **Richard Rumelt'e göre '2027'ye kadar pazar lideri olmak' ifadesi neden bir strateji değil, yalnızca bir temennidir?**
3. **OODA döngüsünde 'Yönelim' (*Orient*) aşamasının en kritik halka olmasının nedeni nedir? Zihinsel modeller bu aşamayı nasıl etkiler?**
4. **Karar analizinde beklenen değeri (EV) pozitif olsa bile yüksek iflas riski (*ruin probability*) taşıyan hamlelerden neden kaçınılmalıdır?**
5. **Stratejik planlamada önceden belirlenmiş vazgeçme ölçütleri (*kill criteria*) batık maliyet yanılgısını nasıl önler?**

---

## Kaynakça

- Sun Tzu. *The Art of War* (Çev. Samuel B. Griffith / Lionel Giles).
- Rumelt, R. (2011). *Good Strategy Bad Strategy*. Crown Business.
- Porter, M. E. (2008). The five competitive forces that shape strategy. *Harvard Business Review*, 86(1), 78–93.
- Wardley, S. (2016). *Wardley Maps: Topographical Intelligence in Business*.
- Boyd, J. R. (1996). *The Essence of Winning and Losing* (OODA Briefings).
- ISO. (2018–2019). *ISO 31000 (Risk Management) & ISO 22301 (Business Continuity)*.
