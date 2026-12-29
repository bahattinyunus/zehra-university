[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 📐 Cisco CCNA / CCNP: Temel Aksiyomlar ve Kuramsal Giriş
### *Cisco CCNA / CCNP · Kademe 01 Ders ve Uygulama Modülü*

> *“Ustalık, sınav günü değil; laboratuvarda defalarca kırıp onardığınız sistemlerin toplamıdır.” — **W. Edwards Deming***

Bu modül, **Cisco CCNA (200-301)** ve ileri **CCNP Enterprise (ENCOR / ENARSI)** sertifikasyonlarının üzerine kurulduğu temel ağ mühendisliği aksiyomlarını tanıtır. OSI ve TCP/IP katmanlı soyutlaması, **IPv4/IPv6 alt ağlama (VLSM/CIDR)**, yönlendirme tablosu seçim önceliği (*longest prefix match* ve *administrative distance*), anahtarlama/VLAN mimarisi ve Katman-2 güvenlik ilkeleri bu dersin çekirdeğini oluşturur.

Modern kurumsal ağlarda başarı, komut ezberlemekten değil; bir paketin kaynak bilgisayardan hedef sunucuya giderken her katmanda (Ethernet çerçevesi, IP başlığı, TCP/UDP portu, ACL/NAT dönüşümü) nasıl değiştiğini adım adım izleyebilmekten gelir. Laboratuvar pratiği (Packet Tracer, CML, GNS3 veya Containerlab) bu kuramsal modelin canlı doğrulama aracıdır.

---

## 1. Epistemik Çekirdek İlkeler

- **Katmanlı Kapsülleme ve Hata Ayıklama Disiplini:** Sorun gidermede rastgele komut denemek yerine OSI katmanları boyunca sistematik ilerlenir (aşağıdan yukarı: fiziksel link → VLAN/STP → IP/ARP → yönlendirme → TCP/UDP/DNS → uygulama).
- **En Uzun Önek Eşleşmesi (Longest Prefix Match):** Bir yönlendirici aynı hedef IP için birden fazla rotaya sahipse **daima en spesifik (maskesi en uzun)** ağı seçer. Yönlendirme protokolleri arasındaki güvenilirlik (*Administrative Distance — AD*) yalnızca **aynı önek uzunluğuna sahip** rotalar arasında karşılaştırılır.
- **Sınav Blueprint'i ve Laboratuvar Uyumu:** CCNA 200-301'de *Network Access* (%20), *Network Fundamentals* (%20), *IP Connectivity* (%25), *IP Services* (%10), *Security Fundamentals* (%15) ve *Automation & Programmability* (%10) ağırlıkları doğrudan çalışma süresine yansıtılır.

<!-- uaos:gorsel -->
![Ağ anahtarı](../../../assets/lessons/network_switch.webp)

> **🔎 Kavram Odağı · Ağ anahtarı** — Dağıtıcı (İngilizce: switch), bilgisayarların ve diğer ağ öğelerinin birbirlerine bağlanmasına olanak veren ağ donanımlarından biridir. OSI yedi katman modelinin 2. katmanında ve yeni dağıtıcılar IP routing yapabildiği için 3. katmanda da çalışır. [Vikipedi'de oku](https://tr.wikipedia.org/wiki/A%C4%9F_anahtar%C4%B1)
>
> *Görsel: Simon A. Eugster · CC BY-SA 3.0 · [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Netgear_Gigabit_Switch_5-port.jpg)*
<!-- /uaos:gorsel -->

---

## 2. OSI vs. TCP/IP Modeli ve Yönlendirme Hiyerarşisi

| OSI Katmanı | TCP/IP Karşılığı | Veri Birimi (PDU) | Temel Protokol / Teknoloji | Ağ Cihazı |
| :---: | :--- | :--- | :--- | :--- |
| **7–5 (Uygulama/Sunum/Oturum)** | Uygulama | Veri (Data) | HTTP/HTTPS, DNS, SSH, SNMP, DHCP, NTP | Güvenlik Duvarı (L7), Proxy |
| **4 (Taşıma)** | Taşıma | Segment / Datagram | TCP (güvenilir, 3-lü el sıkışma), UDP (hızlı) | L4 Yük Dengeleyici |
| **3 (Ağ)** | İnternet | Paket (Packet) | IPv4, IPv6, ICMP, OSPF, BGP, EIGRP | Yönlendirici (Router), L3 Switch |
| **2 (Veri Bağı)** | Ağ Erişimi | Çerçeve (Frame) | Ethernet (802.3), 802.1Q VLAN, STP, ARP | Ağ Anahtarı (Switch), WLC |
| **1 (Fiziksel)** | Ağ Erişimi | Bit | Bakır (Cat6A), Fiber (SMF/MMF), RF (Wi-Fi 6) | Kablo, SFP, Repeater |

### Cisco Varsayılan Yönetim Uzaklığı (Administrative Distance — AD)

| Rota Kaynağı | Varsayılan AD | Not |
| :--- | :---: | :--- |
| **Connected (Doğrudan Bağlı)** | `0` | En yüksek güven |
| **Static (Statik Rota)** | `1` | Manuel tanımlanan sabit yol |
| **eBGP (Dış BGP)** | `20` | Otonom sistemler arası (AS) yönlendirme |
| **EIGRP (İç)** | `90` | Cisco tabanlı gelişmiş mesafe vektörü |
| **OSPF** | `110` | Bağlantı durumu (*Link-State*, Dijkstra SPF) |
| **RIP** | `120` | Atlamaya dayalı klasik mesafe vektörü |
| **iBGP (İç BGP)** | `200` | AS içi BGP yayılımı |

### Paket Yönlendirme ve Katman Karar Akışı

```mermaid
flowchart LR
    A["Gelen Paket\n(Hedef IP Kontrolü)"] --> B["En Uzun Önek Eşleşmesi\n(Longest Prefix Match)"]
    B --> C{"Aynı Önekte\nBirden Çok Kaynak?"}
    C -->|"Evet"| D["En Düşük AD Seç\n(Connected < Static < OSPF)"]
    C -->|"Hayır"| E["En Spesifik Rotayı Seç"]
    D --> F["Aynı Protokolde İse\nEn Düşük Metrik (Cost)"]
    E --> G["Next-Hop & ARP\n(L2 Çerçeve Yeniden Yazılır)"]
    F --> G
```

---

## 3. Alt Ağlama (IPv4 Subnetting / VLSM) Formülleri ve Erişilebilirlik

Bir IPv4 alt ağında ağ öneki uzunluğu `/p` ise (ör. `/26`), host (uç cihaz) bit sayısı $h = 32 - p$ olur:

$$\text{Toplam IP} = 2^{h}, \qquad \text{Kullanılabilir Host} = 2^{h} - 2, \qquad \text{Blok Boyutu} = 2^{8 - (p \bmod 8)}$$

(Not: `/31` noktadan noktaya bağlantılar için RFC 3021'de 2 IP de kullanılabilir.)

Yedekli ağ tasarımında (ör. HSRP/VRRP çift dağıtım anahtarı ve çift ISP hattı) paralel erişilebilirlik:

$$A_{\text{paralel}} = 1 - \prod_{i} (1 - A_i)$$

---

## 4. Adım Adım Çözümlü Laboratuvar: Kurumsal Ofis VLSM Planlaması ve Yönlendirme Seçimi

**Senaryo:** Bir şube ofise `192.168.50.0/24` ($256$ IP) bloğu verilmiştir. Dört ayrı VLAN oluşturulacaktır:
- **VLAN 10 (Çalışanlar):** 100 cihaz
- **VLAN 20 (Misafir Wi-Fi):** 50 cihaz
- **VLAN 30 (IP Telefon / Ses):** 25 cihaz
- **VLAN 40 (Yönetim / Switch-AP):** 10 cihaz

**Adım 1 — VLSM Kuralı (Büyükten Küçüğe Tahsis):**
Boşluk parçalanmasını (*fragmentation*) önlemek için her zaman **en büyük ihtiyaçtan** başlanır:

| VLAN | İhtiyaç | Seçilen Maske | Kullanılabilir Host | Ağ Adresi | İlk–Son Host Aralığı | Broadcast |
| :--- | :---: | :---: | :---: | :--- | :--- | :--- |
| **VLAN 10** | 100 | `/25` ($h=7$) | $126$ | `192.168.50.0/25` | `.1` – `.126` | `.127` |
| **VLAN 20** | 50 | `/26` ($h=6$) | $62$ | `192.168.50.128/26` | `.129` – `.190` | `.191` |
| **VLAN 30** | 25 | `/27` ($h=5$) | $30$ | `192.168.50.192/27` | `.193` – `.222` | `.223` |
| **VLAN 40** | 10 | `/28` ($h=4$) | $14$ | `192.168.50.224/28` | `.225` – `.238` | `.239` |
| *Rezerve* | — | `/28` | $14$ | `192.168.50.240/28` | `.241` – `.254` | `.255` |

**Adım 2 — Cisco IOS Temel Trunk ve Router-on-a-Stick Doğrulaması:**

```ios
Switch(config)# vlan 10
Switch(config-vlan)# name CALISANLAR
Switch(config)# interface GigabitEthernet0/1
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk allowed vlan 10,20,30,40
Switch(config-if)# switchport nonegotiate

Router(config)# interface GigabitEthernet0/0.10
Router(config-subif)# encapsulation dot1Q 10
Router(config-subif)# ip address 192.168.50.1 255.255.255.128
```

**Adım 3 — Yönlendirme Tablosu Sınav Tuzağı Analizi:**
Bir yönlendiricide aşağıdaki üç rota varsa `10.1.2.45` hedef IP'sine giden paket **hangisini** seçer?
- `S   10.0.0.0/8 [1/0]` (Statik, AD = `1`)
- `O   10.1.2.0/24 [110/20]` (OSPF, AD = `110`)
- `O   10.1.2.32/27 [110/65]` (OSPF, AD = `110`)

**Cevap:** `10.1.2.32/27`! Statik rotanın AD'si (`1`) çok daha düşük olsa ve diğer OSPF rotasındaki metrik (`20`) daha küçük olsa bile **en uzun önek eşleşmesi** (`/27 > /24 > /8`) her ikisini de ezer.

---

## 5. Sık Yapılan Kavram Yanılgıları ve Eleştirel Analiz

1. **"AD değeri küçük olan rota her zaman seçilir" yanılgısı:** AD yalnızca *aynı önek uzunluğuna* sahip iki rota farklı kaynaklardan öğrenildiğinde devreye girer. Farklı öneklerde kural daima *longest prefix match*'tir.
2. **"Switch üzerinde MAC adresi ile VLAN güvenlik sınırı tek başına yeterlidir" hatası:** Gerçek üretim güvenliğinde **DHCP Snooping**, **Dynamic ARP Inspection (DAI)**, **Port Security**, **802.1X** ve **BPDU Guard** gibi Katman-2 korumaları birlikte etkinleştirilir.
3. **"Bir paket yönlendiriciden geçerken hedef IP değişir" yanılgısı:** NAT yapılmadığı sürece kaynak ve hedef **IP adresleri** uçtan uca sabit kalır; her atlamada (*hop*) yalnızca **kaynak ve hedef MAC adresleri** (ve TTL değeri) yenilenir.
4. **OSPF'de maliyeti bant genişliğiyle doğru orantılı sanmak:** OSPF `cost = Reference BW / Interface BW` formülünü kullanır; varsayılan referans `100 Mbps` olduğunda `1 Gbps` ve `10 Gbps` arayüzlerin ikisi de maliyet `1` alır! Üretim ağlarında mutlaka `auto-cost reference-bandwidth 100000` (veya daha yüksek) ayarlanır.

---

## 6. Öz Değerlendirme Soruları

1. `172.16.14.130/26` IP adresinin ait olduğu ağ adresini, ilk kullanılabilir host adresini, son host adresini ve broadcast adresini hesaplayın.
   - *İpucu:* `/26` blok boyutu 64'tür (`0, 64, 128, 192`); `130` değerinin hangi blokta kaldığını bulun.
2. Bir bilgisayardan başka bir alt ağdaki web sunucusuna gönderilen Ethernet çerçevesinin *hedef MAC adresi* kimindir?
   - *İpucu:* Paket kendi alt ağı dışına çıkarken L2 çerçevesi doğrudan uzak sunucuya değil, varsayılan ağ geçidine (*default gateway*) adreslenir.
3. Spanning Tree Protocol (STP / RSTP) içinde bir anahtarın neden **BPDU Guard** ile **PortFast** özellikleri son kullanıcı (access) portlarında birlikte açılır?
   - *İpucu:* Uç cihazların ağa hızlı bağlanması ile yanlışlıkla takılan bir switch'in kök köprü (Root Bridge) seçimini bozma riskini değerlendirin.
4. İki ayrı ISS (ISP) hattının her biri %99,5 erişilebilirliğe sahipse, bağımsız olarak paralel bağlandıklarında toplam bağlantı erişilebilirliği ve yıllık beklenen kesinti süresi yaklaşık nedir?
   - *İpucu:* $1 - (0{,}005)^2$ hesabını yapıp `8.760` saat/yıl ile çarpın.
5. `O   192.168.10.0/24 [110/20]` ve `D   192.168.10.0/24 [90/3072]` rotaları aynı yönlendiriciye gelirse hangisi yönlendirme tablosuna (*RIB*) girer? Neden?
   - *İpucu:* Önek uzunlukları eşit (`/24`); AD değerlerini (`90` vs `110`) karşılaştırın.

---

## Kaynakça

- **Wendell Odom** (2024). *CCNA 200-301 Official Cert Guide, Vol. 1 & 2* (2. baskı). Cisco Press.
- **Brad Edgeworth, Ramiro Garza Rios, David Hucaby & Jason Gooley** (2023). *CCNP and CCIE Enterprise Core ENCOR 350-401 Official Cert Guide* (2. baskı). Cisco Press.
- **Douglas E. Comer** (2015). *Internetworking with TCP/IP, Vol. 1* (6. baskı). Pearson.
- **IETF** (2001). *RFC 3021: Using 31-Bit Prefixes on IPv4 Point-to-Point Links* & *RFC 1918*.
- **Andrew S. Tanenbaum & Nick Feamster** (2021). *Computer Networks* (6. baskı). Pearson.
