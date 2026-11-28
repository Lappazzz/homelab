# Homelab-infrastruktuuri ja dokumentaatio

> **Yhteenveto:** Tämä dokumentaatio kuvaa henkilökohtaisen kotilaboratorioympäristöni (homelab) arkkitehtuurin, laitteiston, palvelut ja tietoturvakäytännöt. Ympäristö yhdistää virtualisoinnin (Proxmox VE), kevyet Linux-kontit (LXC), monikontti-orkestroinnin (Docker Compose), Zero Trust -etäyhteydet (Cloudflare Tunnel), salatun etähallinnan (WireGuard VPN), IoT-automaation sekä paikallisen tekoälyn (Ollama).

## 1. Tavoitteet ja osoitettu osaaminen

Tämän ympäristön suunnittelun, rakentamisen ja ylläpidon avulla harjoittelen ja osoitan käytännön osaamista seuraavilta alueilta:

* **Virtualisointi ja kontitus:** Proxmox VE -hypervisorin hallinta, LXC-konttien ja KVM-virtuaalikoneiden (Ubuntu Server) eriyttäminen sekä monikonttiympäristöjen orkestrointi Docker Composella.
* **Verkkotekniikka ja tietoturva:** Verkkopalveluiden julkaisu Zero Trust -periaatteella (Cloudflare Tunnel), käänteisvälityspalvelimen (Nginx) konfigurointi, salattu etähallinta sisäverkkoon (WireGuard VPN) sekä konttikohtaisen liikenteen eristäminen VPN-tunneliin (Gluetun).
* **Linux-ylläpito:** Debian-pohjaisten järjestelmien (Ubuntu Server, DietPi, Proxmox) hallinta, resurssien optimointi ja palveluiden automatisointi.
* **Valvonta ja saatavuus:** Kriittisten palveluiden tilan seuranta (Uptime Kuma) ja vikojen rajaaminen fyysisten solmujen avulla.
* **IoT ja paikallinen tekoäly (Local AI):** Älykotijärjestelmien integrointi MQTT-viestinvälityksellä (Home Assistant) sekä paikallisten kielimallien ajaminen (Ollama).

## 2. Arkkitehtuuri ja järjestelmäkaavio

Ympäristö on jaettu kahteen fyysiseen solmuun (nodeen) roolien ja vikaantumispisteiden eriyttämiseksi: kotiautomaatio sekä sisäverkon etähallinta (WireGuard VPN) pyörivät erillisellä, energiatehokkaalla Raspberry Pi 5 -alustalla, kun taas raskaammat palvelut, virtualisointi, verkkopalvelut ja tekoäly pyörivät Proxmox-palvelimella (`pve1`).

```mermaid
graph TD
    Internet((Internet)) -->|Zero Trust Tunnel| CF[LXC: cloudflared]
    Internet -->|Salattu VPN-yhteys| WG[WireGuard VPN]
    CF --> NGINX[LXC: nginx<br/>Reverse Proxy]

    subgraph PVE1 [Node 1: pve1 - Dell OptiPlex 7050 / Proxmox VE]
        NGINX
        CF
        UK[LXC: uptimekuma<br/>Valvonta]
        OLL[LXC: ollama<br/>Paikallinen LLM]

        subgraph VM1 [VM: Ubuntu Server / Docker]
            JF[Jellyfin & Seerr]
            ARR[*Arr-automaatiopino<br/>Sonarr, Radarr, Lidarr,<br/>Bazarr, Prowlarr, FlareSolverr]
            GLU[Gluetun VPN] --- QBIT[qBittorrent]
        end
    end

    subgraph RPI5 [Node 2: Raspberry Pi 5 / DietPi]
        WG
        subgraph DOCK2 [Docker]
            HA[Home Assistant]
            MQTT[MQTT Broker]
            HA <--> MQTT
        end
    end

    NGINX --> JF
    NGINX --> HA
    WG -.->|Etähallinta / Sisäverkko| PVE1
    UK -.->|Tilan seuranta| VM1
    UK -.->|Tilan seuranta| RPI5
    UK -.->|Tilan seuranta| OLL
```

## 3. Laitteisto (Hardware)

Laitteisto on valittu hiljaisuus, energiatehokkuus ja hyvä suorituskyky-hinta-suhde huomioiden.

| Solmu / Rooli | Laite | CPU | RAM | Tallennustila | Käyttöjärjestelmä / Alusta |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`pve1` (Pääpalvelin)** | Dell OptiPlex 7050 | Intel Core i5-7400 | 16 GB | 1 TB NVMe SSD | Proxmox VE |
| **IoT & Etähallinta** | Raspberry Pi 5 | Broadcom BCM2712 (ARM) | 8 GB | MicroSD | DietPi (Debian-pohjainen) + Docker |

## 4. Palvelut ja ohjelmistopino

Palvelut on jaettu käyttötarkoituksen ja eristystarpeen mukaan joko Proxmoxin kevyisiin LXC-kontteihin, Ubuntu Server -virtuaalikoneen Docker-pinoon tai erilliselle Raspberry Pi -alustalle.

### 4.1 Proxmox LXC -kontit (`pve1`)

Kevyet infrastruktuuri- ja tukipalvelut on eriytetty omiin LXC-kontteihinsa resurssitehokkuuden ja helpon hallittavuuden vuoksi.

| LXC-kontti | Kategoria | Kuvaus ja rooli |
| :--- | :--- | :--- |
| **`cloudflared`** | Etäyhteys / Tietoturva | Luo salatun ulospäin suuntautuvan tunnelin Cloudflaren verkkoon, mahdollistaen verkkopalveluiden turvallisen julkaisun ilman HTTP/HTTPS-porttiohjauksia (palvelut pidetään kuitenkin pääasiallisesti suljetussa verkossa VPN:n takana). |
| **`nginx`** | Verkko / Reverse Proxy | Käänteisvälityspalvelin sisäisen ja ulkoisen HTTP/HTTPS-liikenteen reitittämiseen oikeille palveluille. |
| **`uptimekuma`** | Valvonta (Monitoring) | Valvoo jatkuvasti palveluiden, konttien ja solmujen saatavuutta sekä hälyttää mahdollisista katkoksista. |
| **`ollama`** | Tekoäly (Local AI) | Paikallisten kielimallien (LLM) ajamiseen ja testaamiseen tarkoitettu palvelin rajapintoineen. |

### 4.2 Ubuntu Server VM – Docker-orkestrointi (`pve1`)

Virtuaalikoneessa pyörii laaja, Docker Composella hallittu mikropalvelupino, jossa on hyödynnetty konttien välistä verkotusta ja rajapintaintegraatioita.

| Kontti / Komponentti | Rooli arkkitehtuurissa | Tekninen toteutus |
| :--- | :--- | :--- |
| **Jellyfin & Seerr** | Mediapalvelin & pyyntöportaali | Itse isännöity suoratoistoalusta ja käyttäjäystävällinen käyttöliittymä sisällön hallintaan. |
| **Gluetun** | Verkon eristys / VPN-yhdyskäytävä | Kevyt VPN-asiakaskontti, joka toimii verkkoyhdyskäytävänä ja *kill-switchinä* valituille konteille. |
| **qBittorrent** | Tiedonsiirto | Verkkoliikenne reititetty pakotetusti `Gluetun`-kontin verkkonimiavaruuden (`network_mode`) kautta. |
| **Sonarr, Radarr, Lidarr, Bazarr** | Automaatiopino (\*Arr-stack) | Automatisoidut sisällönhallinta- ja tekstityspalvelut, jotka kommunikoivat keskenään REST API -rajapintojen kautta. |
| **Prowlarr & FlareSolverr** | Indeksointi & välityspalvelu | Keskitetty hakemistojen hallinta ja automaattinen synkronointi muihin \*Arr-palveluihin. |

### 4.3 Raspberry Pi 5 – Kotiautomaatio ja etähallinta (`DietPi`)

Kotiautomaatio sekä sisäverkon VPN-yhteys on eriytetty omalle fyysiselle laitteelleen. Näin kodin kriittiset toiminnot sekä etähallintayhteys pysyvät toiminnassa myös pääpalvelimen (`pve1`) huoltotöiden, päivitysten ja uudelleenkäynnistysten aikana.

| Palvelu / Kontti | Kategoria | Kuvaus |
| :--- | :--- | :--- |
| **WireGuard** | Etähallinta / VPN | Moderni, avainpohjainen ja suorituskykyinen VPN-palvelin, joka mahdollistaa salatun pääsyn sisäverkkoon ja hallintarajapintoihin (esim. Proxmox VE, SSH) ulkoverkosta. |
| **Home Assistant** | Kotiautomaatio (Docker) | Keskitetty alusta älykotilaitteiden hallintaan, automaatioihin ja tilaseurantaan. |
| **MQTT** | Viestinvälitys / IoT (Docker) | Kevyt publish/subscribe-protokollan välityspalvelin (broker) IoT-laitteiden ja Home Assistantin väliseen reaaliaikaiseen kommunikointiin. |

## 5. Tietoturva ja verkkokäytännöt

* **Minimoitu hyökkäyspinta-ala:** (VPN-ensijainen arkkitehtuuri): Verkkopalveluita ja hallintarajapintoja (kuten Proxmox VE, SSH, Jellyfin ja Home Assistant) ei ole julkaistu julkiseen internetiin. Kaikki etäkäyttö tapahtuu ensisijaisesti salatun ja avainparilla suojatun WireGuard VPN -yhteyden kautta.
* **Korkea saatavuus etähallinnassa:** WireGuardin sijoittaminen erilliselle Raspberry Pi 5 varmistaa vikasietoisen etäyhteyden sisäverkkoon, vaikka pääpalvelin (`pve1`) olisi alhaalla tai huollossa.
* **Liikenteen eristäminen (VPN Kill-Switch):** Konttikohtainen ulospäin suuntautuva liikenne (qBittorrent) on pakotettu kulkemaan `Gluetun`-kontin kautta. Jos VPN-yhteys katkeaa, kontti ei pääse verkkoon.
* **Eriytetyt ympäristöt:** Infrastruktuuripalvelut (LXC), sovelluspinot (Ubuntu VM) ja IoT/etähallinta (Raspberry Pi 5) on erotettu toisistaan vikojen rajaamiseksi (*fault isolation*).

## 6. Ylläpito ja varmuuskopiointi

* **Konfiguraationhallinta:** Docker-palvelut on määritelty deklaratiivisesti `docker-compose.yml`-tiedostoilla, mikä mahdollistaa ympäristön nopean palauttamisen ja siirrettävyyden.

## 7. Keskeiset opit ja ratkaistut haasteet

* **Turvallinen etähallinta ja verkon reititys:** WireGuard VPN:n konfigurointi Raspberry Pi 5:lle sekä reitityssääntöjen määrittely siten, että VPN-asiakkaat pääsevät luotettavasti hallinnoimaan Proxmox-ympäristöä ja muita sisäverkon laitteita.
* **Resurssien optimointi:** 16 GB keskusmuistin ja i5-7400 -prosessorin tehokas jakaminen Proxmoxissa LXC-konttien, Ubuntu-virtuaalikoneen ja paikallisen Ollama-tekoälyn kesken.

## 8. Jatkokehitys (Roadmap)

* [ ] Varmuuskopioinnin automatisointi (esim. Proxmox Backup Server tai off-site -varmuuskopiot pilveen).
* [ ] Docker Compose -tiedostojen ja konfiguraatioiden vieminen Git-versionhallintaan (Infrastructure as Code).
* [ ] Uuden kiintolevyn hankinta ja asennus, ja median siirtäminen sinne.
