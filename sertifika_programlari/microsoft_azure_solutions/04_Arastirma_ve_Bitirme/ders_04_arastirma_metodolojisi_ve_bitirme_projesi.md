[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Microsoft Azure Solutions: Araştırma Metodolojisi ve Bitirme Projesi
### *Microsoft Azure Solutions · Kademe 04 Ders ve Uygulama Modülü*

> *“Ustalık, sınav günü değil; laboratuvarda defalarca kırıp onardığınız sistemlerin toplamıdır.” — **W. Edwards Deming***

Bu modül, **Microsoft Azure Solutions** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Microsoft Azure Solutions bitirme projeleri, bulut mimarisi tasarımını yalnızca diyagram çizimi veya portal tıklama rehberi olmaktan çıkarıp Azure Well-Architected Framework ilkeleriyle (güvenilirlik, güvenlik, maliyet optimizasyonu, operasyonel mükemmeliyet, performans verimliliği) nicel olarak doğrulayan mühendislik araştırmalarıdır. Üretim düzeyindeki bir çözüm önerisinde servis seviye anlaşması (SLA), kurtarma süresi hedefi (RTO), kurtarma noktası hedefi (RPO) ve aylık FinOps bütçesi ölçülebilir biçimde modellenmelidir.

Sık yapılan mimari hata, bileşenlerin tekil SLA değerlerini birbirinden bağımsız veya ortalama alarak değerlendirmektir. Seri bağlı sistemlerde bileşik kullanılabilirlik her bileşenin çarpımına eşittir ve en düşük erişilebilirliğe sahip tekil bileşen (tek hata noktası) bütün mimarinin gerçek kesinti süresini belirler.

---

## 1. Bitirme Araştırma Tasarımı ve Yöntemler

| Yöntem / Yaklaşım | Kapsam ve Uygulama Amacı |
| :--- | :--- |
| **Senaryo Tabanlı Karşılaştırma** | Aynı iş gereksiniminde 2–3 mimari seçeneğin maliyet/risk kıyası. |
| **Arıza Enjeksiyonu ve Kurtarma** | Planlı kesintiyle yedeklilik ve sorun giderme süresini ölçme. |
| **Resmi Sürüm Takibi** | Değişiklik günlükleri (changelog) ve yeni hedef güncellemeleri. |

---

## 2. Güncel Açık Problemler ve Bitirme Konu Havuzu

1. **Teorik sınav başarısının gerçek üretim ortamı tecrübesiyle dengelenmesi**
2. **Hızla değişen bulut/güvenlik/AI servislerinde güncel kalma maliyeti**
3. **Otomasyon çağında çoklu sertifikasyon yerine derin pratik uzmanlığın önemi**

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Azure Çok Katmanlı Mimaride Bileşik SLA ve Darboğaz Analizi

Bir web uygulaması şu üç katmandan oluşsun: Azure Load Balancer ($A_{\text{LB}} = 99{,}99\%$), uygulama sanal makinesi ($A_{\text{VM}} = 99{,}90\%$) ve tek bölgeli Azure SQL Database ($A_{\text{SQL}} = 99{,}95\%$). Yedekliksiz seri mimaride bileşik SLA:

$$A_{\text{seri}} = 0{,}9999 \times 0{,}9990 \times 0{,}9995 \approx 0{,}99840 = 99{,}84\%$$

Bu oran yılda $8760 \times (1 - 0{,}99840) \approx 14{,}0\text{ saat}$ olası kesinti anlamına gelir. Farklı Availability Zone'larda paralel iki VM kullanıldığında uygulama katmanı kullanılabilirliği:

$$A_{\text{VM,par}} = 1 - (1 - 0{,}9990)^2 = 1 - 10^{-6} = 99{,}9999\%$$

Yeni bileşik SLA $0{,}9999 \times 0{,}999999 \times 0{,}9995 \approx 0{,}99940 = 99{,}94\%$ ($\approx 5{,}26\text{ sa/yıl}$ kesinti) düzeyine iyileşir. Dikkat edilirse ek VM yatırımı sonrasında kesinti süresinin $\%83$'ü artık tek bölgeli SQL katmanından gelmektedir; daha yüksek SLA için Zone-Redundant SQL tercih edilmelidir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Bileşen SLA'larının ortalamasını alarak sistemin 'yaklaşık %99,95' erişilebilir olduğunu iddia etmek:** Seri bağlı hizmetlerde kullanılabilirlikler çarpılır; en zayıf bağlantı tüm mimarinin SLA tavanını aşağı çeker.
2. **Yüksek erişilebilirlik (HA) ile felaket kurtarmayı (DR) aynı mimari kavram sanmak:** HA yerel zon/sunucu arızalarına karşı otomatik kesintisiz çalışmayı hedefler; DR ise tüm bölgenin devre dışı kalması, fidye yazılımı veya veri kaybı senaryolarını kapsar.
3. **Bulutta maliyet optimizasyonunu yalnızca sunucu kapatmaya indirgemek:** Rezerve örnekler (Reserved Instances), doğru boyutlandırma (rightsizing), otomatik ölçekleme ve veri çıkışı (egress) mimarisi birlikte yönetilmelidir.

---

## 7. Öz Değerlendirme Soruları

1. SQL katmanı da Zone-Redundant ($\,\%99{,}995$) yapıldığında yeni bileşik SLA ve yıllık maksimum kesinti süresi yaklaşık ne olur?
   *İpucu: $0{,}9999 \times 0{,}999999 \times 0{,}99995 \approx 0{,}999849 = 99{,}985\%$ ($\approx 1{,}32\text{ sa/yıl}$); artış ile lisans maliyeti arasındaki ödünleşimi tartışın.*
2. Bir bitirme projesinde $\text{RPO} = 5\text{ dk}$ ve $\text{RTO} = 30\text{ dk}$ hedefleri yedekleme stratejisini nasıl şekillendirir?
   *İpucu: Veri kaybını $5\text{ dk}$ içinde tutmak için günlük tam yedek yetersizdir; sürekli işlem günlüğü (transaction log) replikasyonu veya geo-replikasyon gerekir.*
3. Infrastructure as Code (Bicep/Terraform) kullanmanın bitirme projesi tekrarlanabilirliğine katkısı nedir?
   *İpucu: Ortamın sürüm kontrollü, hatasız ve denetlenebilir biçimde sıfırdan yeniden kurulabilmesini sağlayarak yapılandırma kaymasını (drift) önler.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **Microsoft Learn** — *Azure Architecture Center*: Referans bulut mimarileri.
- **İlgili Kurum** — *Official Cert Guide / Study Guide*: Güncel sınav hedeflerinin resmi referansı.
- **J. Allspaw / Google SRE** — *Site Reliability Engineering*: Üretim güvenilirliği ve operasyon.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
