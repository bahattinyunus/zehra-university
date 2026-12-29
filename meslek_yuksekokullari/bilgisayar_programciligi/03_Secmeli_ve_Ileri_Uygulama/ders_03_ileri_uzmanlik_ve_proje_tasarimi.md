[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🚀 Sistem Programlama, Bulut-Yerel Uygulamalar ve Bitirme Projesi Tasarımı

### *Bilgisayar Programcılığı · Kademe 03 Ders ve Uygulama Modülü*

> *“Önce çalışır hale getir, sonra doğru hale getir, sonra hızlı hale getir.”* — **Kent Beck**

---

## 1. İleri Uzmanlaşma Odakları ve Üretim Ortamı Gerçeği

Kademe 01–02'de algoritma, bellek, veri yapıları ve temel web servislerini öğrenen öğrenci, Kademe 03'te artık “laboratuvar betiği” ile **gerçek dünyada 7/24 yaşayan üretim yazılımı** arasındaki farkla yüzleşir. Gerçek bir sistem; yalnızca mutlu senaryoda çalışmakla kalmaz, ağ kesintilerine dayanır, kimlik ve sır yönetimini sıkı tutar, eşzamanlı trafik altında yanıt süresini korur, otomatik testlerden geçmeden canlıya çıkmaz ve hata verdiğinde izlenebilir log/metrik üretir.

| Uzmanlaşma Alanı | Problem Uzayı | Teknoloji Yığını | Beklenen Somut Çıktı |
| :--- | :--- | :--- | :--- |
| **Full-Stack Web Geliştirme** | Kimlik doğrulamalı, gerçek zamanlı ve duyarlı web uygulaması | `React / Vue`, `FastAPI / Node`, `PostgreSQL`, `Redis` | Canlıya alınmış SaaS prototipi ve API belgesi |
| **Mobil Uygulama** | Çevrimdışı çalışabilen, bildirim ve senkronizasyon destekli istemci | `Flutter / Kotlin / React Native` | Mağaza ölçütlerine hazır mobil uygulama |
| **Sistem ve Performans Programlama** | Bellek-güvenli, eşzamanlı ve düşük gecikmeli arka uç servisleri | `Rust`, `Go`, `tokio`, `io_uring` | Yük testinden geçmiş yüksek verimli mikroservis |
| **Veri ve Otomasyon** | Veri kazıma, ETL ve zamanlanmış güvenilir iş akışları | `Python`, `pandas`, `Airflow`, `cron`, `DuckDB` | İzlenebilir otomatik raporlama hattı |

<!-- uaos:gorsel -->
![Ada Lovelace](../../../assets/lessons/ada_lovelace.webp)

> **🔎 Kavram Odağı · Ada Lovelace** — Augusta Ada King, Lovelace Kontesi (10 Aralık 1815, Londra - 27 Kasım 1852, Londra), Augusta Ada Byron adıyla doğan ve günümüzde yaygın olarak Ada Lovelace adıyla bilinen, İngiliz matematikçi ve yazardır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/Ada_Lovelace)
>
> *Görsel: Antoine Claudet · Public domain · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Ada_Lovelace_daguerreotype_by_Antoine_Claudet_1843_-_cropped.png)*
<!-- /uaos:gorsel -->

---

## 2. Mühendislik İlkeleri: CI/CD, Konteynerleşme ve Gözlemlenebilirlik

Modern yazılım dağıtımı manuel FTP yüklemelerine veya “bende çalışıyor” güvencesine bırakılamaz. **Sürekli Entegrasyon (CI)**, her kod değişikliğinde (Pull Request) otomatik lint, tip denetimi, birim/entegrasyon testi ve güvenlik taraması çalıştırarak hatanın ana dala girmesini engeller. **Sürekli Dağıtım (CD)** ise doğrulanan uygulamayı tekrarlanabilir bir konteyner imajına (Docker) paketleyerek önce test (*staging*), ardından sağlık kontrolünden geçmiş biçimde üretim (*production*) ortamına taşır.

Üretim sistemlerinde performansı yalnızca *ortalama yanıt süresi* ile ölçmek yanıltıcıdır; çünkü 95 hızlı istek, 5 adet 10 saniyelik kilitlenmeyi gizler. Bu nedenle **yüzdelik gecikme ($p95$, $p99$)** kullanılır: $p95 < 300\text{ ms}$, gelen her 100 isteğin en az 95'inin 300 milisaniyenin altında yanıtlandığını güvence altına alır. **Gözlemlenebilirliğin üç sütunu** ise *yapılandırılmış loglar* (ne oldu?), *metrikler* (sistem ne kadar sağlıklı? — hata oranı, gecikme, CPU/RAM) ve *dağıtık izleme*dir (istek nerede vakit kaybetti?).

### Açık Kaynak Araç Yığını
- **Geliştirme ve Kod Kalitesi:** `VS Code / Neovim`, `Git`, `pre-commit`, `ruff`, `mypy`, `clippy`.
- **Test ve Gözlemlenebilirlik:** `pytest`, `k6 / Locust` (yük testi), `Prometheus`, `Grafana`, `OpenTelemetry`.
- **Dağıtım ve Altyapı:** `Docker`, `GitHub Actions`, `Nginx / Caddy`, `Kubernetes (k3s)`.

---

## 3. Bitirme Projesi Mimarisi ve Dağıtım Hattı

Öğrenci; gerçek bir topluluk veya işletme ihtiyacına (randevu sistemi, envanter takibi, laboratuvar ödünç verme veya kulüp yönetimi) yönelik, uçtan uca test edilmiş ve CI/CD ile dağıtılan bir servis geliştirir:

```mermaid
flowchart LR
    DEV["Özellik Dalı\n(feature/*)"] --> PR["Pull Request\n(Kod İncelemesi)"]
    PR --> CI["GitHub Actions\n(Lint + Test + Güvenlik)"]
    CI --> IMG["Çok Aşamalı Docker İmajı"]
    IMG --> DEP["Staging -> Production\n(Sağlık Kontrollü Dağıtım)"]
    DEP --> MON["İzleme ve Alarm\n(Hata Oranı, p95 Gecikme)"]
```

---

## 4. Adım Adım Uygulama: Çok Aşamalı Güvenli Dockerfile ve Performans Analizi

**Senaryo:** *Bir envanter API servisinin Docker imajı ilk denemede `1.1 GB` çıkmış ve `root` kullanıcısı ile çalışmaktadır. Ayrıca 100 eşzamanlı kullanıcı altında yapılan `k6` yük testinde ortalama yanıt süresi `110 ms` iken $p95$ süresi `840 ms` ölçülmüştür.*

**Adım 1 — Çok Aşamalı (Multi-Stage) Güvenli Dockerfile:** Build araçları (derleyiciler, önbellekler) son imajdan çıkarılır ve konteyner **root olmayan** bir kullanıcıyla başlatılır:
```dockerfile
FROM python:3.12-slim AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

FROM python:3.12-slim AS runtime
RUN useradd -m -u 10001 appuser
WORKDIR /app
COPY --from=builder /install /usr/local
COPY --chown=appuser:appuser src/ ./src/
USER appuser
EXPOSE 8000
HEALTHCHECK CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health')"
CMD ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8000"]
```
Bu dönüşümle imaj boyutu tipik olarak yüzlerce MB küçülür, saldırı yüzeyi daralır ve otomatik sağlık kontrolü devreye girer.

**Adım 2 — $p95$ Gecikmesinin Kök Neden Çözümü:** Ortalama düşük (`110 ms`) ama $p95$ yüksek (`840 ms`) olduğunda sorun genellikle tüm isteklerin yavaşlığı değil, *kuyruk sıkışması* veya *N+1 veritabanı sorgusu*dur. İstek izleme kayıtları incelendiğinde envanter listesinin her satır için ayrı bir kategori sorgusu attığı (N+1) ve bağlantı havuzunun (*connection pool*) 5 bağlantıyla sınırlı olduğu tespit edilir. Sorgu `JOIN` ile tekilleştirilip indeks eklendiğinde ve havuz boyutu ayarlandığında $p95$ değeri $300\text{ ms}$ hedefinin altına iner.

**Adım 3 — Değerlendirme Rubriği Doğrulaması:**
1. **Kod Kalitesi:** Lint ve tip hatası sıfır, test kapsamı $\ge \%80$, anlamlı atomik commit geçmişi.
2. **Güvenlik:** Parametreli sorgular, parolaların `bcrypt` veya `argon2` ile özetlenmesi, tüm API anahtarlarının ortam değişkenlerinde (`.env` / Secret Manager) tutulması.
3. **Performans:** 100 eşzamanlı kullanıcıda $p95 < 300\text{ ms}$ ve hata oranı $< \%0.1$.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

İlk tehlikeli yanılgı, **“`.env` dosyasını veya API anahtarını GitHub deposuna atıp sonra silersem güvendeyim”** düşüncesidir. Git geçmişi silinen dosyayı sonsuza dek saklar; sızan bir anahtar saniyeler içinde otomatik tarayıcılar tarafından ele geçirilebilir. Yapılması gereken ilk işlem anahtarı derhâl iptal edip yenilemek (*rotate*) ve gizli dosyaları `.gitignore` ile baştan hariç tutmaktır.

İkinci yanılgı, **“%90 test kapsamım var, demek ki kodumda hiç hata yok”** varsayımıdır. Anlamsız veya doğrulama (`assert`) içermeyen testler yüksek yüzde üretse bile gerçek iş kuralı hatalarını yakalayamaz. Kaliteli test; sınır durumları, yetkisiz erişim girişimlerini ve veritabanı hata yollarını doğrular.

Üçüncü yanılgı ise **mikroservis mimarisini her projede zorunlu “ileri seviye”** sanmaktır. Küçük bir ekip veya erken aşama bir ürün için iyi modülerleştirilmiş tek parça bir uygulama (*modular monolith*), dağıtık sistemin getirdiği ağ gecikmesi, işlem tutarlılığı ve işletim karmaşıklığından katbekat verimlidir.

---

## 6. Öz Değerlendirme Soruları

1. Üretim ortamındaki bir API'nin performansını izlerken neden yalnızca *ortalama* yanıt süresi değil *p95 / p99* gecikme değerleri de takip edilir? *(İpucu: Kuyruk gecikmesi ve aykırı kullanıcı deneyimi.)*
2. Çok aşamalı (*multi-stage*) Docker build ve `USER appuser` kullanımı güvenlik ile dağıtım hızına nasıl katkı sağlar? *(İpucu: Daha küçük saldırı yüzeyi, ayrıcalık kısıtı, hızlı imaj çekme.)*
3. Bir web uygulamasında parolalar neden düz metin veya hızlı `SHA-256` yerine `argon2` / `bcrypt` ile saklanır? *(İpucu: Tuzlama ve kaba kuvvete karşı kasıtlı yavaşlatma.)*
4. Veritabanında “N+1 sorgu problemi” nasıl oluşur ve `k6` yük testinde nasıl bir gecikme belirtisi verir? *(İpucu: Döngü içinde tekil sorgular; artan bağlantıyla sıçrayan $p95$.)*
5. Erken aşama bir bitirme projesinde mikroservisler yerine *modüler monolit* tercih etmenin iki somut avantajını yazınız. *(İpucu: Basit dağıtım, tek transaction, düşük gecikme.)*

---

## Kaynakça

- **M. Kleppmann**, *Designing Data-Intensive Applications*, O'Reilly Media.
- **G. Kim, J. Humble, P. Debois & J. Willis**, *The DevOps Handbook*, IT Revolution Press.
- **B. Beyer vd.**, *Site Reliability Engineering (SRE)*, O'Reilly Media (Açık Erişim).
- **S. Newman**, *Building Microservices*, O'Reilly Media.
- **OWASP**, *OWASP Top 10 Web Application Security Risks*.
- **K. Beck**, *Test-Driven Development: By Example*, Addison-Wesley.
