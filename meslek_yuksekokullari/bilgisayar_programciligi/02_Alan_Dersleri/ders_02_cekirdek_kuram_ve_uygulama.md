[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🗄️ Veri Yapıları, Veritabanı, Web API ve Nesne Yönelimli Programlama

### *Bilgisayar Programcılığı · Kademe 02 Ders ve Uygulama Modülü*

> *“Kötü programcılar kodu dert eder; iyi programcılar veri yapılarını ve onların ilişkilerini dert eder.”* — **Linus Torvalds**

---

## 1. Modülün Kapsamı ve 14 Haftalık Çekirdek Müfredat

Kademe 02, Kademe 01'deki algoritma ve bellek temellerini gerçek dünyada çalışan çok katmanlı yazılım sistemlerine taşır. Modern bir web veya mobil uygulama tek bir kod dosyasından ibaret değildir: istemciden gelen istekler bir HTTP/REST arayüzünden geçer, iş kuralları nesne yönelimli ve test edilebilir modüllerde işlenir, veriler ilişkisel bir veritabanında ACID garantileriyle saklanır, sık okunan sonuçlar bellek içi önbellekten döndürülür ve tüm sistem otomatik testlerle korunarak konteyner içinde dağıtılır.

| Hafta | Alan | İşlenecek Çekirdek Konular | Somut Laboratuvar Çıktısı |
| :---: | :--- | :--- | :--- |
| **1–2** | Veri Yapıları I | Dizi, bağlı liste, yığın, kuyruk, karma tablo (*hash map*) | Çarpışma çözümlemeli kendi hash map uygulaması |
| **3–4** | Veri Yapıları II | Ağaçlar (BST, heap), graf temsili, BFS / DFS | Kısa yol bulan labirent çözücü (BFS) |
| **5–6** | Nesne Yönelimli Programlama | Kapsülleme, kalıtım, çok biçimlilik, SOLID ilkeleri | Testli kütüphane yönetim sistemi |
| **7–8** | İlişkisel Veritabanı | Normalizasyon (1NF–3NF), SQL JOIN, indeks, işlem (ACID) | PostgreSQL ilişkisel şema ve sorgu seti |
| **9–10** | Web & REST API | HTTP metotları, durum kodları, JSON, kimlik doğrulama (JWT) | FastAPI ile doğrulamalı CRUD servisi |
| **11–12** | Test & Kalite | Birim/entegrasyon testi, kod kapsamı, lint, tip denetimi | `pytest` ile %80+ test kapsamı |
| **13–14** | Dağıtım & DevOps | Docker, docker-compose, GitHub Actions CI | Konteynerize edilmiş canlı API |

<!-- uaos:gorsel -->
![Programlama dili](../../../assets/lessons/programming_language.webp)

> **🔎 Kavram Odağı · Programlama dili** — Programlama dili, yazılımcının bir algoritmayı ifade etmek amacıyla, bir bilgisayara ne yapmasını istediğini anlatmasının tektipleştirilmiş yoludur. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Programlama_dili)
>
> *Görsel: Esquivalience · CC0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:C_Hello_World_Program.png)*
<!-- /uaos:gorsel -->

---

## 2. Kuramsal Yapı: Veri Yapıları, İndeksler ve Mimari Akış

### 2.1 Karma Tablo (*Hash Map*) ve Yük Faktörü
Karma tablolar, anahtardan dizi indeksine sabit zamanda eşleme yaparak sözlük/önbellek işlemlerini hızlandırır. $n$ öğe sayısı ve $m$ kova sayısı olmak üzere **yük faktörü** $\alpha = n / m$ olarak tanımlanır. İyi bir karma fonksiyonu ve basit düzgün dağılım varsayımı altında, zincirlemeli bir karma tabloda başarısız aramanın beklenen maliyeti $\Theta(1 + \alpha)$ olur. $\alpha$ belirli bir eşiği (tipik olarak **$0.75$**) aştığında tablo büyütülüp yeniden karma (*rehash*) edilir; böylece tekil ekleme maliyeti amortize $O(1)$ kalır.

### 2.2 B+ Ağacı İndeksleri ve Disk Erişim Maliyeti
Bellekte çalışan karma tablolar eşitlik sorgularında ($=$) mükemmeldir ancak disk tabanlı veritabanlarında aralık sorgularını (`BETWEEN`, `ORDER BY`, `<`, `>`) verimli çalıştıramaz. Bu nedenle PostgreSQL, MySQL ve SQLite gibi sistemler disk blok boyutuna uyumlu **B+ ağaçlarını** kullanır. Dallanma faktörü $B$ yüzlerce olduğundan, B+ ağacının yüksekliği $O(\log_B n)$ mertebesindedir: milyonlarca satır içeren bir tabloda dahi tek bir kayda ulaşmak çoğu zaman yalnızca **3–4 disk okuması** gerektirir.

### 2.3 İlişkisel Normalizasyon ve ACID Garantileri
Veri tekrarını ve güncelleme anomalilerini önlemek için şema tasarımında **1NF** (atomik sütunlar), **2NF** (kısmi bağımlılıkların kaldırılması) ve **3NF** (geçişli bağımlılıkların ayrılması) uygulanır. Finansal transfer veya stok düşümü gibi çok adımlı işlemler ise **ACID** ilkeleriyle korunur: *Atomicity* (hep ya hiç), *Consistency* (kısıtların korunması), *Isolation* (eşzamanlı işlemlerin birbirini bozmaması) ve *Durability* (kalıcı yazım).

```mermaid
flowchart LR
    CLI["İstemci\n(Web / Mobil)"] -->|"HTTP + JSON"| API["REST API\n(FastAPI / Express)"]
    API --> AUTH["Kimlik Doğrulama\n(JWT / Yetki)"]
    API --> ORM["ORM / Parametreli SQL"]
    ORM --> DB["PostgreSQL\n(B+ İndeksli Tablolar)"]
    API --> CACHE["Redis Önbellek"]
```

---

## 3. Adım Adım Laboratuvar: SQLite Tabanlı Güvenli Not Yönetim Servisi

Aşağıdaki uygulama, standart kütüphane ile üçüncü normal forma (3NF) uygun ilişkisel bir şema kurar, yabancı anahtar kısıtını etkinleştirir, `EXPLAIN QUERY PLAN` ile indeks kullanımını gözler ve **parametreli sorgu** kullanarak SQL enjeksiyonu açığını kapatır.

```python
import sqlite3

con = sqlite3.connect(":memory:")
con.execute("PRAGMA foreign_keys = ON;")  # SQLite'da FK kısıtını aç
cur = con.cursor()

cur.executescript("""
CREATE TABLE ogrenci (
    id INTEGER PRIMARY KEY,
    ad TEXT NOT NULL
);
CREATE TABLE notlar (
    id INTEGER PRIMARY KEY,
    ogrenci_id INTEGER NOT NULL REFERENCES ogrenci(id),
    ders TEXT NOT NULL,
    puan INTEGER NOT NULL CHECK (puan BETWEEN 0 AND 100)
);
CREATE INDEX idx_notlar_ogrenci ON notlar(ogrenci_id);
""")

cur.executemany("INSERT INTO ogrenci(ad) VALUES (?)", [("Ayşe",), ("Mehmet",), ("Deniz",)])
cur.executemany(
    "INSERT INTO notlar(ogrenci_id, ders, puan) VALUES (?, ?, ?)",
    [(1, "Veri Yapıları", 92), (1, "Veritabanı", 85), (2, "Veri Yapıları", 74)],
)

# LEFT JOIN: henüz notu olmayan öğrenciyi (Deniz) de raporda göster
for ad, ort in cur.execute("""
    SELECT o.ad, COALESCE(ROUND(AVG(n.puan), 1), 0.0) AS ortalama
    FROM ogrenci o
    LEFT JOIN notlar n ON n.ogrenci_id = o.id
    GROUP BY o.id
    ORDER BY ortalama DESC
"""):
    print(f"{ad}: ortalama {ort}")

# Güvenli parametreli arama (SQL enjeksiyonuna kapalı)
kullanici_girdisi = "Ayşe' OR '1'='1"
sonuc = cur.execute("SELECT id, ad FROM ogrenci WHERE ad = ?", (kullanici_girdisi,)).fetchall()
print("Enjeksiyon testi sonucu:", sonuc)  # [] (saldırı başarısız!)
```

**Çözüm Analizi:**
1. `PRAGMA foreign_keys = ON;` satırı unutulursa SQLite yabancı anahtar ihlalini sessizce geçer.
2. `INNER JOIN` kullanılsaydı hiç notu olmayan `Deniz` listeden düşerdi; raporun tamlığı için `LEFT JOIN` ve `COALESCE` tercih edilmiştir.
3. `idx_notlar_ogrenci` indeksi, `ogrenci_id` üzerinden yapılan birleştirmelerde ve silme/güncelleme denetimlerinde tam tablo taramasını (*full table scan*) önler.

---

## 4. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

İlk tehlikeli yanılgı, **SQL sorgularını metin birleştirme (`f"SELECT ... '{girdi}'"`) ile kurmaktır**. Bu alışkanlık en yaygın web zafiyetlerinden biri olan **SQL enjeksiyonuna** davetiye çıkarır; parametreli sorgu (*prepared statement*) veri ile komut yapısını kesin olarak ayırır.

İkinci yanılgı, **“her sütuna indeks eklersem veritabanı hep hızlanır”** düşüncesidir. Her indeks okuma sorgularını hızlandırırken, `INSERT`, `UPDATE` ve `DELETE` işlemlerinde ekstra B+ ağacı güncellemesi ve disk alanı maliyeti doğurur. İndeksler gerçek sorgu planı (`EXPLAIN ANALYZE`) ile kanıtlanmış darboğazlara eklenmelidir.

Üçüncü yanılgı ise **REST API tasarımında tüm hatalara `200 OK` döndürüp gövdede `{ "error": true }` yazmaktır**. Doğru HTTP durum kodlarını kullanmak (`201 Created`, `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `409 Conflict`, `500 Internal Server Error`) istemcilerin, ara katman önbelleklerinin ve izleme araçlarının sistemi doğru yönetmesini sağlar.

---

## 5. Öz Değerlendirme Soruları

1. Zincirlemeli bir karma tabloda yük faktörü $\alpha = 0.75$ sınırını aştığında yeniden boyutlandırma (*rehash*) yapılmasının gerekçesi nedir? *(İpucu: Çarpışma zincirlerinin uzaması ve $O(1)$ performans kaybı.)*
2. Neden ilişkisel veritabanlarında disk indeksleri için karma tablo yerine çoğunlukla B+ ağacı tercih edilir? *(İpucu: Aralık sorguları, sıralama ve blok tabanlı disk okuma.)*
3. Bir e-ticaret sipariş ödemesinde stok düşümü ile ödeme kaydının aynı *transaction* (ACID) içinde çalıştırılmaması hangi tutarsızlığa yol açar? *(İpucu: Atomicity ihlali ve hayalet sipariş/eksi stok.)*
4. Örnekteki sorguda `INNER JOIN` yerine `LEFT JOIN` kullanılması hangi pratik hatayı önlemiştir? *(İpucu: İlişkili kaydı henüz bulunmayan satırların kaybı.)*
5. HTTP `401 Unauthorized` ile `403 Forbidden` durum kodları arasındaki anlam farkını bir örnek üzerinden açıklayınız. *(İpucu: Kimlik doğrulanmamış vs. doğrulanmış ama yetkisiz.)*

---

## Kaynakça

- **R. C. Martin**, *Clean Code: A Handbook of Agile Software Craftsmanship*, Prentice Hall.
- **A. Silberschatz, H. F. Korth & S. Sudarshan**, *Database System Concepts*, McGraw-Hill.
- **A. Bhargava**, *Grokking Algorithms*, Manning Publications.
- **M. Kleppmann**, *Designing Data-Intensive Applications*, O'Reilly Media.
- **E. Gamma vd.**, *Design Patterns: Elements of Reusable Object-Oriented Software*, Addison-Wesley.
- **M. Lutz**, *Fluent Python* (Luciano Ramalho), O'Reilly Media.
