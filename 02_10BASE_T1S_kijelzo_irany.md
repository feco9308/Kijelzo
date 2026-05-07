# Irány 2 — 10BASE-T1S alapú buszos Automotive Ethernet kijelzőhálózat


## Kiinduló feltételezések

- Kijelző: **800 × 400 px**, azaz **320 000 pixel**
- Egységek száma: **6 db**
- Teljes felfűzött távolság: **kb. 50 m**
- Cél: előre feltöltött képek/videók tárolása az egységekben, majd központi paranccsal azonos vagy eltérő tartalom megjelenítése
- A számok becslések, mert a valós érték függ a kodektől, tömörítéstől, fájlformátumtól, buszterheléstől, ACK/NACK protokolltól és a kijelzőegység szoftverétől.

## Tartalomméret becslés 800 × 400 px-re

### Állókép

| Formátum / minőség | Becsült méret / kép |
|---|---:|
| Nyers RGB565 | kb. 640 kB |
| Nyers RGB888 | kb. 960 kB |
| JPEG / WebP alacsony-közepes | kb. 50–150 kB |
| JPEG / WebP jó minőség | kb. 150–350 kB |
| PNG grafika / ikon / felirat | kb. 20–300 kB, tartalomtól erősen függ |

**15–20 kép becsült tárhelye:**

| Minőség | 15 kép | 20 kép |
|---|---:|---:|
| tömörített, kicsi | kb. 0,75–2,25 MB | kb. 1–3 MB |
| tipikus jó JPEG/WebP | kb. 2,25–5,25 MB | kb. 3–7 MB |
| nyers RGB565 | kb. 9,6 MB | kb. 12,8 MB |
| nyers RGB888 | kb. 14,4 MB | kb. 19,2 MB |

### Videó

800 × 400 px esetén H.264/H.265/WebM jellegű tömörített videóra érdemes számolni, nem nyers videóra.

| Videó minőség | Bitráta | 20 mp | 30 mp |
|---|---:|---:|---:|
| alacsony | 0,5 Mbit/s | kb. 1,25 MB | kb. 1,9 MB |
| normál | 1 Mbit/s | kb. 2,5 MB | kb. 3,75 MB |
| jó | 2 Mbit/s | kb. 5 MB | kb. 7,5 MB |
| magasabb | 4 Mbit/s | kb. 10 MB | kb. 15 MB |

**3 db 20–30 mp-es videó becslése:**

| Minőség | Becsült összméret |
|---|---:|
| alacsony | kb. 4–6 MB |
| normál | kb. 8–12 MB |
| jó | kb. 15–25 MB |
| magasabb | kb. 30–45 MB |

### Teljes tartalomcsomag becslés

Ha van **20 kép + 3 videó**:

| Csomag típusa | Becsült összméret |
|---|---:|
| minimális / erősen tömörített | kb. 8–15 MB |
| reális, jó minőségű | kb. 25–40 MB |
| magasabb minőség / több tartalék | kb. 60–100 MB |

## Ajánlott háttértár kijelzőegységenként

| Megoldás | Mikor elég? |
|---|---|
| 64 MB külső QSPI flash | csak képekhez vagy kevés rövid videóhoz, szűkösen |
| 128 MB külső flash | minimális rendszerhez már használható |
| 256 MB flash | kényelmesebb, de videóknál még korlátozott |
| **512 MB** | ajánlott minimum, ha több videó is van |
| **1 GB vagy több** | javasolt, ha frissítés, tartaléktartalom, firmware update, naplózás is kell |

**Javaslat:** minden kijelzőegységbe legalább **512 MB**, inkább **1 GB** háttértár kerüljön.  
Ha a videók magasabb minőségűek vagy több tartalomcsomag kell, akkor **4–8 GB eMMC / microSD / NAND** kényelmesebb.


## Rendszerötlet

A 10BASE-T1S egy **10 Mbit/s-os, egy érpáros, half-duplex Automotive Ethernet** megoldás. Előnye, hogy tud **multi-drop** topológiát, tehát CAN-szerűen több eszköz felfűzhető egy közös buszra.

```text
Központi vezérlő
   │
   ├── 10BASE-T1S busz
   │
Egység 1 ─ Egység 2 ─ Egység 3 ─ Egység 4 ─ Egység 5 ─ Egység 6
```

Minden kijelzőegység lehet Ethernet-eszköz:

```text
Display 1: IP / MAC / node ID
Display 2: IP / MAC / node ID
...
Display 6: IP / MAC / node ID
```

## Fontos 50 m megjegyzés

A 10BASE-T1S tipikus multidrop ajánlásai gyakran **kb. 25 m és kb. 8 node** környékét említik. A te rendszeredben a **6 node jó**, de az **50 m teljes buszhossz már túl van a tipikus 25 m-es tartományon**.

Ezért 50 m-re három út van:

1. valós prototípusmérés és megfelelő PHY/kábel kiválasztása,
2. busz szegmentálása / repeater / bridge,
3. 100BASE-T1 + switch használata, ha biztosabb, hosszabb és gyorsabb rendszer kell.

## Javasolt protokoll 10BASE-T1S fölött

Mivel Ethernet alapú, használható normál hálózati logika:

| Protokoll | Mire jó |
|---|---|
| UDP multicast | egyszerű broadcast/multicast parancsok |
| TCP | megbízható egyedi fájlfeltöltés |
| HTTP REST | egyszerű fejlesztés és diagnosztika |
| MQTT | parancsok, státuszok, csoportvezérlés |
| TFTP | egyszerű tartalom- vagy firmware-feltöltés |
| SOME/IP | autóipari ECU-szerű kommunikáció |

Egyszerű, praktikus megoldás:

```text
TCP/HTTP vagy TFTP → fájlok feltöltése
UDP multicast      → egyszerre indítás / show command
MQTT vagy UDP      → státusz és események
```

Példa:

```text
PUT /images/logo.jpg
PUT /videos/intro.mp4
POST /show/logo.jpg
POST /play/intro.mp4
GET /status
```

Vagy multicast parancs:

```text
GROUP=ALL CMD=SHOW file_id=12 start_time=123456
```

## Becsült gyakorlati hasznos sebesség

A 10BASE-T1S névleges sebessége 10 Mbit/s. Half-duplex, multi-drop és protokoll-overhead miatt a gyakorlati alkalmazási hasznos sebesség tipikusan ennél kisebb.

Becslés:

| Eset | Hasznos adatsebesség |
|---|---:|
| óvatos becslés | kb. 0,5–0,7 MB/s |
| reális jó implementáció | kb. 0,7–1,0 MB/s |
| optimista | kb. 1,0 MB/s körül |

A számításokhoz **0,8 MB/s** átlagos hasznos sebességet használok.

## Feltöltési idők egy kijelzőre

| Tartalomcsomag | 10BASE-T1S, 0,8 MB/s |
|---:|---:|
| 3 MB, kb. csak képek | kb. 4 mp |
| 15 MB, minimális képek+videó | kb. 19 mp |
| 30 MB, reális csomag | kb. 38 mp |
| 80 MB, magasabb minőség | kb. 100 mp |

## Ha ugyanaz a tartalom kell mind a 6 kijelzőre

Kétféle megoldás van:

### 1. Multicast / broadcast feltöltés

A központ egyszer küldi a fájlt, mind a 6 egység egyszerre menti. Ez sávszélességben hatékony, de neked kell jó visszaigazolási mechanizmus.

```text
TX: multicast file blocks
RX: kijelzők ACK/NACK státusza
```

Becsült idő:

| Tartalomcsomag | Mind a 6 kijelzőre, multicast |
|---:|---:|
| 3 MB | kb. 4–6 mp |
| 15 MB | kb. 20–30 mp |
| 30 MB | kb. 40–60 mp |
| 80 MB | kb. 2–3 perc |

### 2. Egyenkénti TCP feltöltés

Egyszerűbb megbízhatóság, de kb. hatszoros idő.

| Tartalomcsomag / kijelző | 6 kijelző egyenként |
|---:|---:|
| 3 MB | kb. 25–35 mp |
| 15 MB | kb. 2–3 perc |
| 30 MB | kb. 4–5 perc |
| 80 MB | kb. 10–13 perc |

## Ha minden kijelzőre más tartalom kell

Ilyenkor a teljes feltöltendő adatmennyiség összeadódik.

Példa: **30 MB / kijelző × 6 = 180 MB**

| Megoldás | Becsült idő |
|---|---:|
| 10BASE-T1S teljes buszon | kb. 3,5–5 perc |
| CAN FD 5M összehasonlításként | kb. 8–9 perc 180 MB-ra, ha 350 kB/s hasznos sebességgel számolunk |
| Klasszikus CAN | nem praktikus |

Megjegyzés: 10BASE-T1S-nél a busz osztott, tehát egyszerre minden adat ugyanazon a 10 Mbit/s linken megy. Ha sok egyedi tartalmat töltesz, az idő nő.

## Megjelenítési késés a kijelzők között

Ha a tartalom már lokálisan a kijelzőegységeken van, akkor a megjelenítéshez csak kis parancs kell.

### Ugyanaz a tartalom mindenkinek

UDP multicast paranccsal:

```text
MULTICAST CMD=SHOW file_id=12 start_time=now+100ms
```

Várható eltérés:

| Módszer | Kijelzők közötti becsült eltérés |
|---|---:|
| sima multicast SHOW | kb. 2–30 ms |
| előbetöltött kép + multicast SHOW | kb. 1–10 ms |
| időszinkron + start_time mező | kb. 1–5 ms |
| videóindítás dekódolással | kb. 20–200 ms, kijelző hardvertől függ |

### Különböző tartalom mindenkinek

Két módszer:

1. mindegyik kijelző előtölti a saját tartalmát,
2. egy közös időbélyeggel indítod.

```text
TO=1 PRELOAD image_10
TO=2 PRELOAD image_11
...
MULTICAST START_PRELOADED at_time=123456
```

Így a hat kijelző közötti eltérés alacsonyan tartható.

## Előnyök

- CAN-nél nagyságrendekkel gyorsabb fájlfeltöltés
- Buszos / felfűzhető Ethernet-jelleg
- 6 node logikailag jól kezelhető
- IP/MAC címzés, multicast, diagnosztika
- Könnyebb tartalomfrissítés és csoportvezérlés

## Hátrányok

- 50 m buszhossz a tipikus 10BASE-T1S multidrop ajánláshoz képest hosszú
- Half-duplex, osztott 10 Mbit/s sávszélesség
- Ethernet stack kell
- Hardver és EMC-tervezés bonyolultabb, mint RS485/CAN
- Nem videóstreamre való, inkább fájl + parancs + lokális lejátszás

## Javasolt kijelzőegység-funkciók

Minden kijelzőegységben legyen:

```text
- 10BASE-T1S PHY vagy MAC-PHY
- MCU / MPU Ethernet stackkel
- legalább 512 MB, inkább 1 GB háttértár
- dekóder: JPEG/WebP + H.264/H.265/MJPEG igény szerint
- helyi tartalomindex
- watchdog
- CRC ellenőrzött feltöltés
- opcionális időszinkron
```

## Döntés 10BASE-T1S irányra

10BASE-T1S-t akkor választanám, ha:

- ragaszkodsz a buszos, felfűzött topológiához,
- 6 egység van,
- a tartalmat lokálisan tárolják,
- nem élő videóstreamet akarsz küldeni,
- elfogadható a 10 Mbit/s osztott sávszélesség,
- az 50 m-es fizikai réteget prototípussal validáljátok.

**Műszakilag ez a CAN FD-nél sokkal jobb tartalomfeltöltésre, de az 50 m miatt kockázatosabb, mint egy switch-es 100BASE-T1 rendszer.**