[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🔬 Google Cloud Professional: Araştırma Metodolojisi ve Bitirme Projesi
### *Google Cloud Professional · Kademe 04 Ders ve Uygulama Modülü*

> *“Ustalık, sınav günü değil; laboratuvarda defalarca kırıp onardığınız sistemlerin toplamıdır.” — **W. Edwards Deming***

Bu modül, **Google Cloud Professional** alanında lisans bitirme projesi veya uygulamalı araştırma çalışması yürütecek öğrenciye soru formülasyonu, metodoloji seçimi, doğrulama, etik uyum ve tez savunması için uçtan uca bir yol haritası sunar.

### Yöntemsel ve Bilimsel Çerçeve

Google Cloud Professional Cloud Architect bitirme projeleri, kurumsal ölçekte yüksek erişilebilirlik, veri mühendisliği (BigQuery/Dataflow), Kubernetes (GKE) orkestrasyonu ve sıfır güven (Zero Trust / IAM) güvenliğini gerçekçi iş kısıtları altında tasarlamaya odaklanır. Yalnızca hizmet adlarını listelemek yeterli değildir; her mimari tercih SLO/SLI metrikleri, geçiş stratejisi ve aylık FinOps bütçesiyle gerekçelendirilmelidir.

Bu kademede bitirme teslimatı; mimari diyagram, Terraform/IaC taslağı, felaket kurtarma testi planı ve maliyet optimizasyon raporuyla savunulabilir hale getirilir.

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

## 5. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Hata Bütçesi (SLO/Error Budget) ve Çok Bölgeli Yük Dengeleme Tasarımı

**Senaryo:** Küresel bir SaaS hizmeti aylık $30\ \text{gün} = 43\,200\ \text{dk}$ çalışma süresinde $\%99.95$ erişilebilirlik SLO'su taahhüt etmektedir. Geçen ay içinde 1. dağıtım hatası $9\ \text{dk}$, 2. veritabanı yükseltmesi $7\ \text{dk}$ ve geçici ağ kesintisi $8\ \text{dk}$ erişim kaybı yaratmıştır.

**Adım 1 — Aylık Hata Bütçesi Hesabı:**
$$\text{Bütçe} = 43\,200 \times (1 - 0.9995) = 21.6\ \text{dk}$$

**Adım 2 — Tüketim ve Operasyonel Karar:** Toplam kesinti $9 + 7 + 8 = 24.0\ \text{dk}$ olup bütçe $\%111.1$ oranında aşılmıştır ($-2.4\ \text{dk}$). SRE ilkeleri gereği yeni özellik dağıtımları geçici olarak dondurulmalı, kaynaklar kademeli canary dağıtımı ve otomatik geri alma (*rollback*) iyileştirmelerine yönlendirilmelidir.

---

## 6. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **%100 Erişilebilirlik Hedeflemek:** Sıfır kesinti hedefi marjinal maliyeti sonsuza taşır ve güvenli inovasyon hızını kilitler.
2. **Kayıtsız Çok Bölgeli (Multi-Region) Kurulum:** Aktif-aktif veritabanı senkronizasyonunun gecikme ve çakışma çözümü maliyeti tek bölgeden çok daha karmaşıktır.
3. **FinOps İzlemesini Yayın Sonrasına Bırakmak:** Otomatik ölçeklendirme tavanı ve bütçe uyarısı tanımlanmayan sorgu/kümeler beklenmedik fatura şokları doğurur.

---

## 7. Öz Değerlendirme Soruları

1. Aynı serviste SLO $\%99.90$'a gevşetilirse 30 günlük hata bütçesi kaç dakikaya çıkar?
   *İpucu: $43\,200 \times 0.001$ işlemini hesaplayınız.*
2. Bir GKE mikroservis dağıtımında büyük bir hatayı kullanıcıların yalnızca $\%5$'iyle sınırlamak için hangi yayın tekniği kullanılır?
   *İpucu: Canary ve blue-green dağıtım stratejilerini karşılaştırınız.*
3. Google Cloud'da hizmet hesapları için uzun ömürlü JSON anahtar dosyası yerine neden Workload Identity önerilir?
   *İpucu: Kısa ömürlü kimlik belirteçleri ve anahtar sızıntısı riskini düşününüz.*

---

## 8. Temel Referanslar ve Yazım Araçları

- **Google Cloud** — *Cloud Architecture Framework*: Güvenilirlik, güvenlik ve maliyet ilkeleri.
- **İlgili Kurum** — *Official Cert Guide / Study Guide*: Güncel sınav hedeflerinin resmi referansı.
- **J. Allspaw / Google SRE** — *Site Reliability Engineering*: Üretim güvenilirliği ve operasyon.
- **Araçlar:** `Zotero`, `LaTeX / Markdown`, `Git`, `Python / R / Jamovi`
