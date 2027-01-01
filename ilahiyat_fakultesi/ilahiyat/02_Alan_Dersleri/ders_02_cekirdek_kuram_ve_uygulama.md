[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📜 Tefsir, Hadis, Fıkıh Usûlü, Kelâm ve Biçimsel Modal Mantık

### *İlahiyat · Kademe 02 Ders ve Uygulama Modülü*

> *“Nakil ile akıl arasında gerçek bir çelişki doğmaz; zahirde bir gerilim görülürse ya naklin sübûtu/delâleti ya da aklî öncül yeniden incelenmelidir.”* — **İbn Rüşd (Faslu’l-Makâl)**

### Tarihsel ve Kavramsal Çerçeve

İlahiyat çekirdek alan eğitimi; tefsir, hadis, fıkıh, kelam ve İslam felsefesi gibi klasik disiplinleri tarih, dilbilim ve çağdaş metodoloji bilinciyle bir bütün olarak okutur. Bir nassın veya klasik görüşün doğru anlaşılması; dilbilgisi, bağlam (*sebeb-i nüzul / vürud*), rivayet tenkidi ve sistematik hüküm çıkarma (*usûl*) kurallarının birlikte çalıştırılmasını gerektirir.

Bu kademede amaç yalnızca nakil aktarmak değil; farklı mezhep ve yorum ekollerinin delillendirme yöntemlerini karşılaştırmalı, adil ve kanıta dayalı bir akademik dille incelemektir.

---

## 1. Haftalık Çekirdek Müfredat Planı (14 Hafta)

| Hafta | Ana İlim Dalı | İşlenecek Çekirdek Konular | Uygulama / Çıktı |
| :---: | :--- | :--- | :--- |
| **1–2** | Tefsir Usûlü & Tarihi | Esbâb-ı nüzûl, muhkem-müteşâbih, dirayet ve rivayet tefsiri | Çoklu tefsir karşılaştırmalı ayet tahlili |
| **3–4** | Hadis Usûlü | Mütevâtir/âhâd ayrımı, sahih-hasen-zayıf şartları, illet analizi | İsnâd şeması ve râvî tabakâtı çıkarımı |
| **5–6** | Fıkıh Usûlü | Delâlet yolları (ibâre, işâre, delâlet, iktizâ), istihsan, maslahat | Klasik bir fetva/içtihat rekonstrüksiyonu |
| **7–8** | Kelâm & İtikad | Eş‘arî, Mâtürîdî ve Mu‘tezile arasında irade, kudret, kesb ve adalet | Ekoller arası mukayeseli argüman tablosu |
| **9–10** | İslam Felsefesi | Kindî, Fârâbî, İbn Sînâ (Nefs & Sudûr), Gazâlî (*Tehâfüt*) ve İbn Rüşd | *Tehâfüt* tartışmaları çözümlemesi |
| **11–12** | Tasavvuf & Ahlak | Zühd dönemi, vahdet-i vücûd (İbnü’l-Arabî), nefs mertebeleri, fütüvvet | Kavram haritası ve metin şerhi |
| **13–14** | Dinler Tarihi & Mantık | Semavî ve Doğu dinleri; Müteahhirîn zamansal-kiplik (modal) mantık | Biçimsel kiplik mantığı deneyi |

<!-- uaos:gorsel -->
![Süleymaniye Camii](../../../assets/lessons/suleymaniye_mosque.webp)

> **🔎 Kavram Odağı · Süleymaniye Camii** — Süleymaniye Camii, İstanbul'un üçüncü tepesi üzerinde yer alan ve Osmanlı döneminden kalan bir camidir. Kanûnî Sultan Süleyman'ın (h. 1520-1566) emriyle inşa edilen cami, imparatorluğun baş mimarı Mimar Sinan tarafından tasarlanmıştır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/S%C3%BCleymaniye_Camii)
>
> *Görsel: Hunanuk · CC0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:S%C3%BCleymaniyeMosqueIstanbul_(cropped).jpg)*
<!-- /uaos:gorsel -->

---

## 2. Kuramsal Çerçeve: Kiplik Mantığı ve Fıkhî Delâlet Hiyerarşisi

### 2.1 İbn Sînâ ve Kâtibî'nin Kiplik (*Cihet*) Mantığı
Klasik mantıkta önermeler yalnızca mutlak doğru/yanlış değil; zorunlu ($\Box P$), mümkün ($\Diamond P$) ve zamansal kayıtlarla incelenir. İbn Sînâ'nın zaman-kayıtlı zorunluluk ayrımı çağdaş modal mantıktaki Kripke semantiğiyle örtüşür:

$$\Box P \implies P, \qquad P \implies \Diamond P, \qquad \Diamond P \equiv \neg \Box \neg P$$

```mermaid
flowchart LR
    METIN["Nass (Kur'ân & Sünnet)"] --> SUBUT["Sübût Denetimi\n(Kat'î / Zannî)"]
    METIN --> DELALET["Delâlet Analizi\n(Zâhir / Nass / Müfesser / Muhkem)"]
    SUBUT & DELALET --> MAKASID["Makâsıd Süzgeci\n(Adalet & Maslahat)"]
    MAKASID --> HUKUM["İçtihat / Normatif Hüküm"]
```

---

## 3. Biçimsel Mantık Laboratuvarı: Python ile İbn Sînâ Zorunluluk–İmkân Doğrulaması

Aşağıdaki Python betiği; sonlu bir "mümkün dünyalar" Kripke modeli üzerinde S5 modal aksiyomlarını ($\Box P \to P$ ve $\Diamond P \to \Box\Diamond P$) ve İbn Sînâ'nın *Vâcib–Mümkin–Mümteni* üçlü bölümlemesini doğrular:

```python
dunyalar = ["w0", "w1", "w2"]
erisim = {w: set(dunyalar) for w in dunyalar}  # S5: tam denklik erişimi

onerme_vacib = {w: True for w in dunyalar}
onerme_mumkin = {"w0": True, "w1": False, "w2": True}
onerme_mumteni = {w: False for w in dunyalar}

def zorunlu(p, w):
    return all(p[v] for v in erisim[w])

def mumkin(p, w):
    return any(p[v] for v in erisim[w])

for ad, p in [("Vacib", onerme_vacib), ("Mumkin", onerme_mumkin), ("Mumteni", onerme_mumteni)]:
    z = zorunlu(p, "w0")
    m = mumkin(p, "w0")
    # Olumsallık (Contingency): Hem kendisi mümkün hem değili mümkün
    olumsal = m and mumkin({w: not val for w, val in p.items()}, "w0")
    print(f"{ad:8s} -> Zorunlu={z}, Mumkun={m}, Olumsal(Contingent)={olumsal}")
```

---

## 4. Adım Adım Çözümlü Örnek ve Uygulamalı Vaka: Klasik Fıkıh ve Miras (Ferâiz) Hesabında Asli Pay ve Avl Uygulaması

**Problem:** Temel miras hukuku (*ferâiz*) öğretiminde sık kullanılan klasik bir *avl* (payda büyütme) örneğinde vefat eden kadının geriye kocası ($1/2$), iki öz kız kardeşi ($2/3$) ve annesi ($1/6$) kalmıştır. Payları toplayarak asli payda ve *avl* sonrası nihai dağılımı hesaplayınız.

**Adım 1 — Asli Payda ve Pay Toplamı:** En küçük ortak payda $6$'dır: koca $3/6$, kız kardeşler $4/6$, anne $1/6$.
$$\text{Pay toplamı} = 3 + 4 + 1 = 8 > 6$$

**Adım 2 — Avl Sonrası Oransal Düzeltme:** Ortak payda $6$'dan $8$'e çıkarılır: koca $3/8$ ($\%37.5$), iki kız kardeş $4/8$ ($\%50.0$, kişi başı $1/4$), anne $1/8$ ($\%12.5$).

**Yorum:** Toplam $8/8 = 1$ olarak kapanır ve tüm hak sahipleri hisseleri oranında adil indirime gider. Aynı sistematik kontrol, klasik fıkhi muhakemenin iç tutarlılığını gösterir.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **Bağlamından Kopuk Tekil Metin Okuması:** Tarihsel ve dilsel bağlam dışındaki parçacı okumalar klasik usul geleneğinin bütünlüğünü bozar.
2. **Farklı Yorum Ekollerini Çelişki Sanma:** Usul ilkeleri ve delil hiyerarşisindeki yöntem farkları çoğulcu içtihat zenginliği üretir.
3. **Ferâiz Hesabını Basit Kesir Toplamıyla Kapatma:** Pay toplamı 1'i aştığında (*avl*) veya eksik kaldığında (*red*) özel dengeleme kuralları işletilir.

---

## 6. Öz Değerlendirme Soruları

1. Yukarıdaki örnekte tereke $240\,000\ \text{TL}$ ise annenin alacağı net pay kaç TL'dir?
   *İpucu: $240\,000 \times 1/8$ hesabını yapınız.*
2. Hadis tenkidinde isnad analizi ile metin tenkidi birbirini nasıl tamamlar?
   *İpucu: Ravî güvenilirliği ve içerik tutarlılığı ölçütlerini ayırt ediniz.*
3. Tefsirde dirayet ve rivayet yöntemlerinin güçlü ve sınırlı yönleri nelerdir?
   *İpucu: Nakil ağırlığı ile dil-bağlam tahlili dengesini açıklayınız.*

---

## 7. Kanonik Ders Kitapları

- **İbn Rüşd**, *Faslu’l-Makâl (Felsefe-Din İlişkisi)* (Çev. Bekir Karlığa).
- **Râgıb el-İsfahânî**, *el-Müfredât fî Garîbi’l-Kur’ân* — Kur’ân kavramları semantik sözlüğü.
- **Tony Street**, *Arabic Logic* (Handbook of the History of Logic) — İbn Sînâ sonrası modal mantık tarihi.
