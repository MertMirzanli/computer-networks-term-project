# Bilgisayar Ağları Dönem Projesi – Adım Adım Kurulum Rehberi

Projede 3 parça var:

1. **Packet Tracer – DHCP ağı** (Video 4: DHCP/Router/Switch, Video 5: iki router arası `ip route`, Video 6: VLAN)
2. **Packet Tracer – Akıllı Ev/Ofis (IoT)** (en az 2 akıllı cihaz → biz 4 tane kullanıyoruz)
3. **GNS3 – DHCP ağı**

Değerlendirme: Router, Gateway, IoT cihaz, IoT server, Rapor → her biri 20 puan. Aşağıdaki tasarım beşini de kapsıyor.

> **Packet Tracer kısmı hazır:** `PacketTracer_DHCP_VLAN_IoT.pkt` dosyasında Bölüm 1 ve 2 kurulu ve test edilmiş durumda. Hazır dosyada gerçek bağlantılar şöyle: SW1'de PC0 → Fa0/1, PC1 → Fa0/3 (VLAN 10), PC2 → Fa0/5, PC3 → Fa0/7 (VLAN 20). R1'in R2'ye bağlı portu **G0/2**, R2 tarafı G0/1. IoT cihazları varsayılan, şifresiz "HomeGateway" Wi-Fi ağına bağlı. Akıllı telefon kullanılmadı; IoT paneli PC5'in tarayıcısından (`http://192.168.30.2`, admin/admin) yönetiliyor. Aşağıdaki adımlar ağı sıfırdan kurmak ya da hocaya anlatmak için.
>
> **GNS3 kısmı da hazır:** Proje `C:\Users\pc\GNS3\projects\GNS3_DHCP` klasöründe, bir kopyası da `GNS3_DHCP/` içinde. Sunumda GNS3'ü aç, projeyi aç, yeşil ▶ ile hepsini başlat. Sonra bir PC'ye çift tıklayıp `show ip` yaz, router'da `show ip dhcp binding` yaz. PC'ler DHCP ayarını `save` ile kaydetti; IP gelmezse `ip dhcp` yazman yeterli.

Tüm komutlar `configs/` klasöründe hazır. Cihazın **CLI** sekmesine kopyala-yapıştır yapman yeterli.

---

## IP Planı

| Ağ | Adres | Gateway | IP nasıl alınır |
|---|---|---|---|
| VLAN 10 – STAFF (Ofis A) | 192.168.10.0/24 | 192.168.10.1 (R1 G0/0.10) | DHCP (R1) |
| VLAN 20 – GUEST (Ofis A) | 192.168.20.0/24 | 192.168.20.1 (R1 G0/0.20) | DHCP (R1) |
| R1 ↔ R2 bağlantısı | 10.0.0.0/30 | R1 = .1, R2 = .2 | Statik |
| Ofis B + IoT Server | 192.168.30.0/24 | 192.168.30.1 (R2 G0/0) | DHCP (R2), Server statik **192.168.30.2** |
| Akıllı Ev WAN | 192.168.40.0/24 | 192.168.40.1 (R2 G0/2) | Home Gateway DHCP ile alır (R2) |
| Akıllı Ev iç ağ (Wi-Fi) | 192.168.25.0/24 | 192.168.25.1 (Home Gateway) | DHCP (Home Gateway) |

## Topoloji

```
 PC1 PC2 (VLAN10)   PC3 PC4 (VLAN20)                 PC5  PC6   IoT-Server (192.168.30.2)
      \  |              |  /                            \   |   /
       [ SW1 2960 ] Gi0/1 ──trunk── G0/0 [R1 2911] G0/1 ──── G0/1 [R2 2911] G0/0 ── [ SW2 2960 ]
                                                                   │ G0/2
                                                          (Internet port)
                                                          [ Home Gateway DLC100 ]
                                                              ))) Wi-Fi )))
                                     Smart Light · Motion Detector · Smart Door · Webcam · Smartphone
```

---

## BÖLÜM 1 – Packet Tracer DHCP + VLAN + Statik Yönlendirme

### 1.1 Cihazları yerleştir
- **Routers:** 2 × **2911** → isimleri R1, R2
- **Switches:** 2 × **2960-24TT** → SW1, SW2
- **End Devices:** 6 × PC (PC1–PC6), 1 × **Server** (IoT-Server)

### 1.2 Kabloları bağla (Copper Straight-Through)
| Kablo | Uç 1 | Uç 2 |
|---|---|---|
| 1 | R1 G0/0 | SW1 Gi0/1 |
| 2 | R1 G0/1 | R2 G0/1 |
| 3 | R2 G0/0 | SW2 Gi0/1 |
| 4–5 | PC1, PC2 FastEthernet0 | SW1 Fa0/1, Fa0/2 |
| 6–7 | PC3, PC4 FastEthernet0 | SW1 Fa0/3, Fa0/4 |
| 8–9 | PC5, PC6 FastEthernet0 | SW2 Fa0/1, Fa0/2 |
| 10 | IoT-Server FastEthernet0 | SW2 Fa0/3 |

(Router–router arası da düz kablo çalışır; Packet Tracer'da gigabit portlar auto-MDIX'tir.)

### 1.3 Konfigürasyon
Sırayla her cihazın **CLI** sekmesini aç, "Would you like to enter the initial configuration dialog?" sorusuna `no` de, sonra dosyanın içeriğini yapıştır:
- SW1 → `configs/SW1.txt`
- SW2 → `configs/SW2.txt`
- R1 → `configs/R1.txt`
- R2 → `configs/R2.txt`

### 1.4 PC'lere DHCP
Her PC: **Desktop → IP Configuration → DHCP** seç. Birkaç saniye sonra IP gelir:
- PC1/PC2 → 192.168.10.11, .12 …
- PC3/PC4 → 192.168.20.11, .12 …
- PC5/PC6 → 192.168.30.11, .12 …

> "DHCP request failed" görürsen: R1'de `show ip interface brief` ile portların **up/up** olduğunu kontrol et ve tekrar DHCP'ye tıkla.

### 1.5 Testler (sunumda göstereceklerin)
- PC1 → Command Prompt: `ipconfig` (DHCP'den gelen IP)
- PC1 → `ping 192.168.20.11` (VLAN'lar arası, R1 üzerinden)
- PC1 → `ping 192.168.30.11` (iki router arası, statik route)
- R1: `show ip dhcp binding`, `show ip route`, `show vlan brief` (SW1'de)

Dosyayı **Bolum1_DHCP.pkt** olarak kaydet, sonra aynı dosyayla Bölüm 2'ye devam et.

---

## BÖLÜM 2 – Akıllı Ev / Ofis (IoT)

### 2.1 IoT Server
1. IoT-Server → **Desktop → IP Configuration → Static**: IP `192.168.30.2`, Mask `255.255.255.0`, Gateway `192.168.30.1`
2. **Services → IoT → On**
3. PC5 → Desktop → **Web Browser** → `http://192.168.30.2` → **Sign up now** → kullanıcı `admin`, şifre `admin` → Create.

### 2.2 Home Gateway (Gateway puanı)
1. **Network Devices → Wireless Devices → Home Gateway (DLC100)** ekle.
2. Kablo: Home Gateway **Internet** portu ↔ R2 **G0/2** (Copper Straight-Through).
3. Home Gateway → **Config → Internet**: **DHCP** seç → 192.168.40.x adresi gelmeli.
4. **Config → Wireless**: SSID `SmartHome`, Authentication **WPA2-PSK**, şifre `smarthome123` (rapor böyle yazıyor).

### 2.3 Akıllı cihazlar (IoT cihaz puanı)
**End Devices → Home** kategorisinden ekle: **Smart Light**, **Motion Detector**, **Smart Door**, **Webcam**. Ayrıca bir **Smartphone** ekle.

Her IoT cihaz için:
1. Cihaza tıkla → **Advanced** (sağ alttaki buton) → **I/O Config** → **Network Adapter**: `PT-IOT-NM-1W` (kablosuz) seç.
2. **Config → Wireless0**: SSID `SmartHome`, WPA2-PSK, şifre `smarthome123`, IP Configuration **DHCP** → 192.168.25.x almalı.
3. **Config → Settings → IoT Server**: **Remote Server** seç
   - Server Address: `192.168.30.2`
   - User: `admin`, Password: `admin`
   - **Connect** → "Connected" yazmalı.

Smartphone: **Config → Wireless0** aynı SSID, DHCP.

### 2.4 Kurallar (Conditions)
Smartphone → **Desktop → IoT Monitor** (veya Web Browser → `192.168.30.2`) → admin/admin ile giriş. 4 cihazı listede görmelisin.

**Conditions → Add**:
| İsim | If | Then |
|---|---|---|
| Hareket→Işık Aç | Motion Detector: On is true | Smart Light: Status = On |
| Hareket Yok→Işık Kapat | Motion Detector: On is false | Smart Light: Status = Off |
| Kapı Açık→Kamera Aç | Smart Door: Open is true | Webcam: On is true |
| Kapı Kapalı→Kamera Kapat | Smart Door: Open is false | Webcam: On is false |

### 2.5 Test
- Motion Detector'ün üzerine **Alt tuşuna basılı tutarak** fareyi gezdir → ışık yanar.
- IoT Monitor'den Smart Door'u aç (Open) → Webcam açılır.
- Ofis A'daki PC1'den de `http://192.168.30.2` açılabildiğini göster (tüm ağ bağlantılı).

Kaydet: **Bolum2_IoT.pkt**

---

## BÖLÜM 3 – GNS3 DHCP

### 3.1 Hazırlık
- GNS3 kur (GNS3 VM önerilir). **Edit → Preferences → Dynamips → IOS routers → New** ile **c3725** IOS imajını ekle (ör. `c3725-adventerprisek9-mz.124-15.T14.bin`; hocanın verdiği imajı kullan). Idle-PC değerini **Idle-PC finder** ile hesaplat (CPU %100'ü önler).
- VPCS GNS3 ile birlikte gelir.

### 3.2 Topoloji
- 1 × c3725 router (GNS-R1)
- 2 × **Ethernet switch** (Switch1, Switch2)
- 4 × **VPCS** (PC1–PC4)

Bağlantılar:
- GNS-R1 **f0/0** ↔ Switch1 port 1; PC1, PC2 ↔ Switch1 port 2, 3
- GNS-R1 **f0/1** ↔ Switch2 port 1; PC3, PC4 ↔ Switch2 port 2, 3

### 3.3 Konfigürasyon
- Hepsini başlat (yeşil ▶).
- GNS-R1 konsol → `enable` → `configs/GNS3-R1.txt` içeriğini yapıştır.
- Her VPCS konsolunda: `ip dhcp` → `show ip` (bkz. `configs/GNS3-VPCS.txt`)
  - PC1/PC2 → 192.168.50.11, .12
  - PC3/PC4 → 192.168.60.11, .12

### 3.4 Test
- PC1: `ping 192.168.50.1`, `ping 192.168.60.11`
- GNS-R1: `show ip dhcp binding`
- İstersen R1 f0/0 linkine sağ tık → **Start capture** → Wireshark'ta DHCP **Discover/Offer/Request/Ack** paketlerini göster (ekstra artı).

---

## Teslim / Sunum Kontrol Listesi
- [ ] Bolum1_DHCP.pkt, Bolum2_IoT.pkt, GNS3 proje klasörü (USB'de/laptopta)
- [ ] Rapor (3–5 sayfa, kapak dahil) **çıktı alınmış** halde – `Rapor.docx` içindeki isim/numara ve ekran görüntüsü yerlerini doldur
- [ ] Grup üyelerinin ikisi de derste olmalı
- [ ] Sunumda: `ipconfig`, `show ip dhcp binding`, VLAN'lar arası ping, router'lar arası ping, Motion→Light ve Door→Webcam kuralları, GNS3'te `ip dhcp`
