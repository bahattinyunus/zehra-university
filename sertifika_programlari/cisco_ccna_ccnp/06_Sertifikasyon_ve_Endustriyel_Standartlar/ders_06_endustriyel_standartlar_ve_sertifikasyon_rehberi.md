[← Kademe](./README.md) · [📚 Bölüm](../README.md) · [🌌 ZEHRA Ana Sayfa](../../../readme.md)

# 🏆 Cisco CCNA / CCNP: Endüstriyel Standartlar ve Sertifikasyon Rehberi
### *Cisco CCNA / CCNP · Kademe 06 Ders ve Uygulama Modülü*

> *“Ustalık, sınav günü değil; laboratuvarda defalarca kırıp onardığınız sistemlerin toplamıdır.” — **W. Edwards Deming***

Bu modül, **Cisco CCNA (200-301 v1.1)** ve **CCNP Enterprise (ENCOR 350-401 + konsantrasyon)** sertifikasyon yolculuğunu küresel ağ standartlarına (**IEEE 802.1Q/802.1X/802.11ax**, **IETF RFC**, **ISO/IEC 17024**), pratik laboratuvar kanıtlarına ve doğrulanabilir bir ağ mühendisliği portfolyosuna dönüştürmek için hazırlanmıştır. Cisco sertifikaları **3 yıl geçerlidir** ve sınav veya **Continuing Education (CE) kredileri** (CCNA için 30 CE, CCNP için 80 CE) ile yenilenir.

---

## 1. Cisco Sınav Mimarisi ve Küresel Ağ Standartları Matrisi

| Kategori | Sertifika / Standart | Kurum | Kapsam ve Endüstriyel Değer |
| :--- | :--- | :--- | :--- |
| **Giriş / Çekirdek** | **CCNA (200-301 v1.1)** | Cisco | 120 dk; yönlendirme, anahtarlama, kablosuz, IP servisleri, güvenlik temelleri ve otomasyon. |
| **Profesyonel Çekirdek** | **CCNP Enterprise – ENCOR (350-401)** | Cisco | Çift katman/kampüs mimarisi, sanallaştırma, SD-Access, SD-WAN, güvenlik ve Python/REST API. |
| **Profesyonel Uzmanlık** | **ENARSI (300-410)** | Cisco | İleri Katman 3 yönlendirme (OSPF, EIGRP, BGP, MPLS VPN), yeniden dağıtım ve sorun giderme. |
| **Anahtarlama & Erişim** | **IEEE 802.1Q · 802.1w (RSTP) · 802.1X** | IEEE | VLAN etiketleme, hızlı ağaç yayılımı, port tabanlı ağ erişim kontrolü (NAC). |
| **Yönlendirme & IP** | **RFC 1918 · RFC 2328 (OSPFv2) · RFC 4271 (BGP)** | IETF | Özel adres alanları, bağlantı durumu yönlendirme ve otonom sistemler arası trafik. |
| **Ağ Güvenliği & Yönetim** | **ISO/IEC 27001 · SNMPv3 · SSHv2 · AAA** | ISO / IETF | Güvenli cihaz erişimi (TACACS+/RADIUS), şifreli telemetri ve izleme. |
| **Otomasyon Standardı** | **NETCONF / RESTCONF / YANG / Ansible** | IETF / Open | Bildirimsel (*declarative*) ağ yapılandırması ve *Infrastructure as Code* (NetDevOps). |

---

## 2. CCNA 200-301 v1.1 Resmi Ağırlık Dağılımı ve Hazırlık Planı

1. **IP Connectivity (%25):** Yönlendirme tablosu önceliği (*longest prefix match*, *administrative distance*), statik rotalar, OSPFv2 (tek alan) ve FHRP (HSRP/VRRP/GLBP).
2. **Network Fundamentals (%20) & Network Access (%20):** OSI/TCP-IP, IPv4/IPv6 VLSM alt ağlama, VLAN/Trunk, EtherChannel (LACP/PAgP), RSTP ve WLC kablosuz mimarisi.
3. **Security Fundamentals (%15):** ACL (Standart/Genişletilmiş), DHCP Snooping, Dynamic ARP Inspection (DAI), Port Security, WPA3 ve VPN kavramları.
4. **IP Services (%10) & Automation/Programmability (%10):** NAT/PAT, NTP, DHCP, DNS, SNMP, Syslog, QoS, JSON, REST API, Ansible/Terraform ve yapay zekâ destekli ağ analizi.

---

## 3. Çözümlü Uygulamalı Vaka: VLSM Alt Ağlama ve OSPF Maliyet Hesabı

**Bölüm A – VLSM (Değişken Uzunluklu Alt Ağ Maskesi) Tasarımı:**
Kuruma `192.168.10.0/24` (256 toplam IP) bloğu atanmıştır. İhtiyaçlar büyükten küçüğe sıralanır:
1. **Mühendislik VLAN 10:** `100` ana bilgisayar (host).
2. **Yönetim VLAN 20:** `50` host.
3. **Misafir Wi-Fi VLAN 30:** `20` host.
4. **Yönlendirici Noktadan Noktaya (P2P) Bağlantı:** `2` host.

*Çözüm (en az $2^h - 2 \ge \text{host}$ olacak biçimde $h$ bit seçilir):*

| Birim | İstenen Host | Alt Ağ / CIDR | Alt Ağ Maskesi | Kullanılabilir Host Aralığı | Yayın (Broadcast) |
| :--- | :---: | :--- | :--- | :--- | :--- |
| VLAN 10 | 100 | `192.168.10.0/25` | `255.255.255.128` | `.1` – `.126` (126) | `.127` |
| VLAN 20 | 50 | `192.168.10.128/26` | `255.255.255.192` | `.129` – `.190` (62) | `.191` |
| VLAN 30 | 20 | `192.168.10.192/27` | `255.255.255.224` | `.193` – `.222` (30) | `.223` |
| P2P Link | 2 | `192.168.10.224/30` | `255.255.255.252` | `.225` – `.226` (2) | `.227` |

*(Kalan blok: `.228/30` ile `.255` arası ilerideki büyüme için yedektir.)*

**Bölüm B – OSPF Maliyet (Cost) Tuzak Hesabı:**
Varsayılan Cisco OSPF referans bant genişliği `100 Mbps`'dir ($\text{Cost} = \frac{\text{Ref BW}}{\text{Interface BW}}$). Bu ayarla hem `1 Gbps` hem `10 Gbps` bağlantıların maliyeti `1`'e yuvarlanır ve OSPF hızlı hattı ayırt edemez. Tüm yönlendiricilerde aşağıdaki komut uygulanırsa:
```text
router ospf 1
 auto-cost reference-bandwidth 100000
```
Referans `100.000 Mbps` (100 Gbps) olur: `10 Gbps` → Cost `10`, `1 Gbps` → Cost `100`, `100 Mbps` → Cost `1.000` (tutarlı seçim).

---

## 4. Profesyonel Portfolyo Kontrol Listesi

- [ ] **Packet Tracer / CML / EVE-NG Kampüs Laboratuvarı:** VLAN, LACP, RSTP, HSRP, OSPFv2, NAT/PAT ve ACL içeren tam çalışan topoloji.
- [ ] **IPv4/IPv6 VLSM Adresleme Planı:** Excel/Markdown formatında büyüme paylı alt ağ tablosu.
- [ ] **NetDevOps Mini Repo:** Python (`netmiko` veya `RESTCONF`) ile cihazlardan otomatik yedek/durum çeken betik.
- [ ] **Sorun Giderme (*Troubleshooting*) Günlüğü:** `show` çıktılarıyla kök neden analizi yapılmış 5 vaka.
- [ ] **CE Yenileme Takvimi:** Cisco U. ücretsiz kursları ve sınav takvimiyle 3 yıllık kredi planı.

---

## 5. Cisco CCNA / CCNP Kariyer Merdiveni

| Seviye | Unvan Örnekleri | Temel Sorumluluk ve Etki Alanı |
| :--- | :--- | :--- |
| **Giriş (CCNA)** | NOC Analyst / Junior Network Engineer | VLAN, port güvenliği, temel OSPF/ACL yönetimi ve Tier-1/2 sorun giderme. |
| **Profesyonel (CCNP)** | Senior Network Engineer | Kurumsal WAN/LAN mimarisi, BGP/OSPF tasarımı, SD-WAN ve yüksek erişilebilirlik. |
| **Uzman / Architect** | Network Architect / NetDevOps Lead | Çok kampüslü/hibrit bulut ağı, sıfır güven segmentasyonu ve tam otomasyon. |
| **Üst Düzey (CCIE)** | Principal Engineer / Distinguished Consultant | Küresel omurga, telekom/veri merkezi tasarımı ve kritik kesinti liderliği. |

---

## 6. Öz Değerlendirme Soruları

1. **Aynı hedefe hem statik rota (AD=1), hem EIGRP (AD=90), hem OSPFv2 (AD=110) üzerinden rota varsa ancak OSPF en uzun öneke (*longest prefix*, `/28` vs `/24`) sahipse yönlendirici hangi rotayı seçer?**
2. **OSPF varsayılan referans bant genişliğinin (`100 Mbps`) modern `1G/10G/40G` ağlarda değiştirilmemesi neden alt-optimal yönlendirmeye yol açar?**
3. **EtherChannel (LACP) kurulumunda her iki uçtaki portlar `active/active` veya `active/passive` yerine `passive/passive` yapılırsa ne olur?**
4. **IEEE 802.1Q VLAN etiketleme ve Dynamic ARP Inspection (DAI) hangi Katman 2 saldırı türlerini engeller?**
5. **CLI üzerinden tek tek yapılandırma yapmak ile NETCONF/YANG veya Ansible tabanlı bildirimsel otomasyon arasındaki sürdürülebilirlik ve hata riski farklarını açıklayınız.**

---

## Kaynakça

- Cisco Systems. (2024). *CCNA 200-301 v1.1 Exam Topics Blueprint & CCNP Enterprise (ENCOR 350-401)*.
- Odom, W. (2024). *CCNA 200-301 Official Cert Guide Library* (2nd ed.). Cisco Press.
- Edgeworth, B., Rios, R., & Gooley, J. (2023). *CCNP and CCIE Enterprise Core ENCOR 350-401 Official Cert Guide*. Cisco Press.
- IETF. *RFC 1918, RFC 2328 (OSPFv2), RFC 4271 (BGP-4)*.
- IEEE. *IEEE 802.1Q (VLAN), 802.1w (RSTP), 802.1X (Port-Based NAC)*.
