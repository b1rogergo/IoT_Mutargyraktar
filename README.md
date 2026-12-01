
# IoT alapú intelligens műtárgyraktár kisvállalati környezetben

## A projektről

A repository a Nyíregyházi Egyetem mérnökinformatikus BSc szakdolgozatához elkészített Cisco Packet Tracer hálózati modellt tartalmazza.

A projekt célja egy kisvállalati környezetben alkalmazható intelligens műtárgyraktár hálózati infrastruktúrájának megtervezése, modellezése és működésének vizsgálata.

## A modell főbb elemei

- Hierarchikus hálózati topológia
- VLAN alapú hálózati szegmentáció
- Statikus és dinamikus IPv4-címzés
- VLAN-ok közötti útválasztás
- DHCP, NAT/PAT és ACL konfigurációk
- Vezetékes és vezeték nélküli hálózat
- Elkülönített dolgozói és IoT Wi-Fi hálózat
- RFID és UWB eszközök modellezése
- IoT érzékelők és beavatkozóegységek
- Kamerarendszer és központi felügyelet
- SSH alapú eszközmenedzsment
- Port Security, DHCP Snooping, Dynamic ARP Inspection
- STP, PortFast és BPDU Guard

## Rendszerkövetelmények

- Cisco Packet Tracer 9.0.0
- A Cisco Packet Tracer futtatására alkalmas számítógép

## A modell letöltése és megnyitása

1. Válassza ki a repositoryban található PKT fájlt.
2. Töltse le a Download raw file lehetőséggel.
3. Indítsa el a Cisco Packet Tracer alkalmazást.
4. A File > Open menüpont segítségével nyissa meg a letöltött fájlt.
5. A modell Logical és Physical nézetben egyaránt megtekinthető.

## Szimulációs hozzáférési adatok

Az alábbi hozzáférési adatok kizárólag a Cisco Packet Tracer szimulációs környezethez tartoznak.

| Hozzáférés | Felhasználónév / SSID | Jelszó |
|---|---|---|
| Router – SSH | admin | szakdog4 |
| Kapcsolók – SSH | admin | szakdog4 |
| Privilegizált mód (enable) | – | szakdog4 |
| Központi IoT-felügyelet | nvr_admin | szakdog4 |
| Dolgozói Wi-Fi | DOLGOZO_WIFI | dolgozo_wifi! |
| Raktári IoT Wi-Fi | RAKTAR_IOT | szakdog4 |
| Műtermi IoT Wi-Fi | MUTEREM_IOT | szakdog4 |

### Menedzsment IP-címek

| Eszköz | IPv4-cím |
|---|---|
| KOZPONTI_RTR | 192.168.99.1 |
| SW1_GEPTEREM | 192.168.99.2 |
| SW2_RAKTAR_FOGADO | 192.168.99.3 |
| SW3_IRODA_MUTEREM | 192.168.99.4 |
| SERVER_NVR | 192.168.30.20 |

A hálózati eszközök SSH-alapú menedzselése a PC_IT_ADMIN munkaállomásról végezhető el.
A központi IoT-felügyelet a PC_FELUGYELET munkaállomás webböngészőjéből, a http://192.168.30.20 címen érhető el.

## A modell korlátai

A projekt szimulációs környezetben készült, nem valós fizikai infrastruktúra.

Az ESP32 és UWB eszközök helyettesítő eszközökkel kerültek modellezésre. A külső hálózati kapcsolat szimulált internetelérést biztosít.

## Szerző

Biró Gergő

Nyíregyházi Egyetem

Mérnökinformatikus BSc – 2026
