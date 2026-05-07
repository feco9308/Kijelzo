# Irány 1 — CAN / CAN FD alapú kijelzőegység-feltöltés és vezérlés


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

CAN esetén nem folyamatos videójelet küldenék, hanem **tartalomfeltöltést + lokális tárolást + parancsvezérlést**.

```text
Központi vezérlő
   │
   ├── CAN / CAN FD busz, kb. 50 m
   │
Egység 1 ─ Egység 2 ─ Egység 3 ─ Egység 4 ─ Egység 5 ─ Egység 6
```

Minden kijelzőegység saját címet kap:

```text
Display 1: ID=1
Display 2: ID=2
...
Display 6: ID=6
Broadcast: ID=255 / ALL
```

## Javasolt protokoll

A CAN fölé saját fájlátviteli protokoll kell:

```text
START_UPLOAD
DATA_BLOCK
END_UPLOAD
CRC_CHECK
ACK / NACK
SHOW_IMAGE
PLAY_VIDEO
STOP
GET_STATUS
DELETE_CONTENT
LIST_CONTENT
```

Példa üzenetlogika:

```text
TO=ALL  START_UPLOAD file_id=12 size=3145728 crc=...
TO=ALL  DATA_BLOCK index=0 data=...
TO=ALL  DATA_BLOCK index=1 data=...
...
TO=ALL  END_UPLOAD file_id=12
RX      ACK_BITMAP: egység 1-6 OK vagy hiba

TO=1    SHOW_IMAGE file_id=12
TO=2    SHOW_IMAGE file_id=14
TO=ALL  PLAY_VIDEO file_id=20
```

## Klasszikus CAN vs CAN FD

| Típus | Hasznos payload | Megjegyzés |
|---|---:|---|
| Klasszikus CAN | 8 byte / frame | fájlfeltöltésre lassú |
| CAN FD | max. 64 byte / frame | sokkal jobb tartalomfeltöltésre |
| CAN XL | sokkal nagyobb | jó lenne, de ma kevésbé elterjedt |

## Becsült hasznos átviteli sebességek

A valós sebesség kisebb, mint a névleges buszsebesség, mert van CAN overhead, CRC, bit stuffing, ACK, sorszámozás, újraküldés és buszterhelés.

| Busz | Becsült gyakorlati hasznos sebesség |
|---|---:|
| Klasszikus CAN 500 kbit/s | kb. 15–25 kB/s |
| Klasszikus CAN 1 Mbit/s | kb. 30–50 kB/s |
| CAN FD 500k/2M | kb. 120–200 kB/s |
| CAN FD 500k/5M | kb. 250–500 kB/s |

A számításokhoz középértékkel számolok:

| Busz | Számolt érték |
|---|---:|
| CAN 500 kbit/s | 20 kB/s |
| CAN 1 Mbit/s | 40 kB/s |
| CAN FD 500k/2M | 160 kB/s |
| CAN FD 500k/5M | 350 kB/s |

## Feltöltési idők egy kijelzőegységre vagy broadcast módon mind a hatra

Ha ugyanazt a tartalmat mind a hat egységre kell küldeni, akkor CAN-en lehet **broadcast feltöltés** is: minden kijelző egyszerre hallgatja és menti ugyanazt. Ilyenkor az idő nagyjából **nem hatszorozódik**, csak az ACK/hibakezelés ad hozzá többletet.

| Tartalomcsomag | CAN 500k | CAN 1M | CAN FD 2M | CAN FD 5M |
|---:|---:|---:|---:|---:|
| 3 MB, kb. csak képek | kb. 2,5 perc | kb. 1,3 perc | kb. 19 mp | kb. 9 mp |
| 15 MB, minimális képek+videó | kb. 12,5 perc | kb. 6,3 perc | kb. 1,6 perc | kb. 44 mp |
| 30 MB, reális csomag | kb. 25 perc | kb. 12,5 perc | kb. 3,1 perc | kb. 1,5 perc |
| 80 MB, magasabb minőség | kb. 67 perc | kb. 33 perc | kb. 8,3 perc | kb. 3,8 perc |

## Ha minden kijelzőre más tartalom kell

Ha 6 kijelzőre 6 különböző csomagot kell feltölteni, az idő közelítőleg hatszoros.

Példa **30 MB / kijelző** esetén:

| Busz | 6 kijelző teljes feltöltése |
|---|---:|
| CAN 500k | kb. 2,5 óra |
| CAN 1M | kb. 1,25 óra |
| CAN FD 2M | kb. 19 perc |
| CAN FD 5M | kb. 8–9 perc |

## Megjelenítési késés a kijelzők között

Fontos különválasztani:

1. **Tartalomfeltöltési idő** — ez lehet másodperc vagy perc.
2. **Megjelenítési parancs késése** — ha a tartalom már a kijelzőn van, ez nagyon kicsi.

### Ha ugyanazt kell egyszerre megjeleníteni

Broadcast paranccsal:

```text
TO=ALL SHOW_IMAGE file_id=12 start_time=now+100ms
```

Becsült kijelzők közötti eltérés:

| Megoldás | Várható eltérés |
|---|---:|
| egyszerű broadcast, nincs lokális időszinkron | kb. 5–50 ms |
| broadcast + előre betöltés RAM-ba | kb. 2–20 ms |
| broadcast + lokális időszinkron / start_time | kb. 1–10 ms |
| videóindítás fájlból, gyengébb MCU-val | akár 50–200 ms |

### Ha egymás után külön parancsokat kapnak

```text
TO=1 SHOW_IMAGE 10
TO=2 SHOW_IMAGE 11
...
TO=6 SHOW_IMAGE 15
```

Becsült eltérés:

| Busz | 6 parancs elküldési ideje + feldolgozás |
|---|---:|
| Klasszikus CAN | kb. 10–100 ms |
| CAN FD | kb. 5–50 ms |

A kijelző saját dekódolási/betöltési ideje ennél nagyobb is lehet, ezért érdemes **előbetöltés** parancsot használni:

```text
PRELOAD file_id=12
SHOW_PRELOADED at_time=123456
```

## 50 m buszhossz

CAN / CAN FD esetén az 50 m reális, de a sebességtől függ:

| Sebesség | 50 m megvalósíthatóság |
|---|---|
| Klasszikus CAN 500 kbit/s | reális |
| Klasszikus CAN 1 Mbit/s | már körültekintő kábelezést igényel |
| CAN FD 2 Mbit/s data fázis | jellemzően reális jó fizikai réteggel |
| CAN FD 5 Mbit/s data fázis | 50 m-en kockázatosabb, tesztelni kell |

## Előnyök

- Egyszerű buszos felfűzés
- Autóiparban ismert, robusztus
- Jó parancsra, státuszra, hibakódra
- CAN FD-vel kisebb tartalomcsomagokra használható

## Hátrányok

- Fájl- és videótartalom feltöltésre lassú
- Klasszikus CAN-nel 30–80 MB már nagyon hosszú idő
- Saját darabolás, CRC, ACK/NACK, újraküldés kell
- Nagy feltöltés terheli a vezérlőbuszt

## Döntés CAN irányra

CAN-t akkor választanám, ha:

- a tartalom ritkán változik,
- a videók kicsik és erősen tömörítettek,
- CAN FD használható,
- elfogadható a több tíz másodperces vagy perces feltöltési idő.

**Klasszikus CAN-t erre nem javasolnám fő adatcsatornának. CAN FD már használható kompromisszum.**