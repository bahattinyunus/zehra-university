[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Raylı Sistemler Mühendisliği: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Raylı Sistemler Mühendisliği · Kademe 06 Ders ve Uygulama Modülü*

> *“Bilim var olanı inceler; mühendislik ise hiç var olmamış olanı inşa eder.” — **Theodore von Kármán***

Bu modül, **Raylı Sistemler Mühendisliği** akademik birikimini küresel ölçekte geçerli standartlara, akreditasyonlara, mesleki sertifikasyonlara ve doğrulanabilir bir kariyer portfolyosuna dönüştürmek için hazırlanmıştır.

### Tarihsel ve Kurumsal Çerçeve

Raylı sistemler mühendisliği, yüksek yolcu güvenliği gereksinimi nedeniyle dünyanın en sıkı emniyet ve birlikte çalışabilirlik standartlarına tabidir. EN 50126 (RAMS), EN 50128 (yazılım emniyeti), EN 50129 (sinyalizasyon donanımı) ve TSI (Karşılıklı İşletilebilirlik Teknik Şartnameleri) bir projenin işletmeye alınabilmesi için zorunlu bağımsız doğrulama çerçevesini oluşturur.

Bu kademede yalnızca tasarım hesabı değil; Güvenlik Bütünlük Seviyesi (SIL 0–4) tahsisi, tehlike günlüğü (Hazard Log) ve bağımsız emniyet değerlendiricisi (ISA) onayı esas alınır.

---

## 1. Küresel Standartlar ve Sertifikasyon Matrisi

| Kategori | Standart / Sertifikasyon | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Teknik Resim / Tolerans** | **ISO 1101 / ASME Y14.5** | ISO / ASME | Geometrik boyutlandırma ve toleranslandırma standardı. |
| **Basınçlı Kaplar** | **ASME BPVC / PED 2014/68/EU** | ASME / AB | Basınçlı sistem tasarım, test ve belgelendirme. |
| **Kalite Yönetimi** | **ISO 9001 / IATF 16949** | ISO / IATF | Genel ve otomotiv üretim kalite standardı. |
| **Makine Emniyeti** | **ISO 12100 / 2006/42/EC** | ISO / AB | Risk değerlendirme ve güvenli makine tasarımı. |
| **Kaynaklı İmalat** | **ISO 3834 / EN 1090** | ISO / CEN | Metalik yapı ve kaynak kalite yeterlilikleri. |
| **Enerji / Termal** | **ASHRAE 90.1 / ISO 50001** | ASHRAE / ISO | Isıl sistem verimliliği ve enerji yönetimi. |

---

## 2. Örnek Sertifikasyon ve Sınav Hazırlık Planı

1. **Statik, Dinamik ve Mukavemet (%30):** Denge, gerilme analizi, yorulma ve burkulma.
2. **Termodinamik ve Isı Transferi (%25):** Çevrim analizi, ısı değiştiriciler ve verimlilik.
3. **Akışkanlar Mekaniği (%20):** Basınç kayıpları, pompa/türbin seçimi ve akış rejimleri.
4. **Tasarım, Malzeme ve İmalat (%25):** GD&T, makine elemanları, DfMA ve emniyet standartları.

---

## 3. Profesyonel Portfolyo Kontrol Listesi

- [ ] **Parametrik 3B CAD Montajı:** Tam tanımlı teknik resimler ve tolerans yığın (stack-up) analizi.
- [ ] **FEA / CFD Doğrulama Raporu:** Ağ yakınsama çalışması ve güvenlik katsayısı özeti.
- [ ] **Termal / Akış Hesap Notları:** Tekrarlanabilir Python/MATLAB boyutlandırma defteri.
- [ ] **Üretim Planı & Malzeme Dosyası:** Maliyet, işlenebilirlik ve çevresel etki karşılaştırması.

---

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Sinyalizasyon Sisteminde Tehlikeli Arıza Oranı (THR) ve SIL Seviyesi Kontrolü

**Problem:** Bir yüksek hızlı tren hattının sinyalizasyon bileşeni için EN 50129 kapsamında hedeflenen tolere edilebilir tehlikeli arıza oranı $\text{THR} \le 10^{-8}\ \text{saat}^{-1}$'dir. Seri yapıda iki kritik alt sistemden A'nın saatlik tehlikeli arıza oranı $\lambda_A = 4 \times 10^{-9}\ \text{sa}^{-1}$ ve B'nin $\lambda_B = 3 \times 10^{-9}\ \text{sa}^{-1}$ hesaplanmıştır.

**Adım 1 — Toplam Sistem Arıza Oranı:**
$$\text{THR}_{\text{toplam}} \approx \lambda_A + \lambda_B = 7 \times 10^{-9}\ \text{sa}^{-1}$$

**Adım 2 — SIL Uygunluk Yorumu:** $7 \times 10^{-9} \le 10^{-8}$ olduğundan sistem **SIL 4** ($10^{-9} \le \text{THR} < 10^{-8}$) bandının gerekliliğini karşılar; ancak sınır değerine yakınlık nedeniyle donanım arızalarına karşı çeşitlendirilmiş yedeklilik (*2oo3 oylama*) ve düzenli test marjı korunmalıdır.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Yüksek Güvenilirlik = Yüksek Emniyet:** Bir sinyal lambası sürekli kırmızı kalarak emniyetli duruş sağlayabilir (düşük erişilebilirlik, yüksek emniyet).
2. **SIL 4'ü Sadece Yazılımla Kanıtlama:** EN 50128/50129 donanım-yazılım ayrımı, biçimsel doğrulama ve bağımsız inceleme zinciri şart koşar.
3. **Tek Seferlik Onayla Ömür Boyu İşletim:** Yazılım yaması veya araç modifikasyonu sonrası etki analizi ve yeniden sertifikasyon zorunludur.

---

## 6. Öz Değerlendirme Soruları

1. Seri mimariye $\lambda_C = 5 \times 10^{-9}\ \text{sa}^{-1}$ oranlı üçüncü bir bileşen eklenirse SIL 4 hedefi korunur mu?
   *İpucu: Toplam THR ile $10^{-8}$ eşiğini kıyaslayınız.*
2. RAMS kısaltmasındaki dört kavramı raylı sistem örneğiyle birer cümlede tanımlayınız.
   *İpucu: Güvenilirlik, erişilebilirlik, bakım kolaylığı ve emniyet ayrımını yapınız.*
3. Bağımsız Emniyet Değerlendiricisinin (ISA) tasarım ekibinden organizasyonel olarak ayrı olması neden zorunludur?
   *İpucu: Çıkar çatışması ve doğrulama tarafsızlığını düşününüz.*

---

## 7. Raylı Sistemler Mühendisliği Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (L3–L4)** | Tasarım / İmalat / Test Mühendisi | CAD modelleme, teknik resim, prototip testi ve üretim desteği. |
| **Kıdemli (L5)** | Senior Mechanical / CAE Engineer | Alt sistem tasarımı, FEA/CFD doğrulaması ve tedarikçi teknik onayı. |
| **Kurmay (L6)** | Lead / Staff Systems Engineer | Ürün platform mimarisi, DfMA stratejisi ve güvenilirlik mühendisliği. |
| **Başmimar (L7+)** | Chief Mechanical Engineer | Çok disiplinli araç/makine geliştirme liderliği. |
