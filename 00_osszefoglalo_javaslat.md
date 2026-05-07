# Összefoglaló döntési javaslat — 6 db 800×400 kijelző, kb. 50 m

## Rövid válasz

A két vizsgált irány közül:

1. **CAN / CAN FD**
   - jó vezérlésre,
   - CAN FD-vel még használható kisebb tartalomfeltöltésre,
   - klasszikus CAN-nel nagyobb képek/videók feltöltése lassú.

2. **10BASE-T1S**
   - sokkal jobb tartalomfeltöltésre,
   - buszos/felfűzhető,
   - 6 eszköz logikailag jó,
   - de **50 m teljes buszhossz** miatt fizikai réteg szempontból validálni kell.

## Legjobb rendszerelv

Ne élő videójelet küldj a hat kijelzőre, hanem:

```text
1. Tartalom feltöltése az egységek háttértárába
2. CRC-ellenőrzés
3. Lokális tárolás
4. Később központi SHOW / PLAY parancs
5. Opcionális időzített indítás
```

## Javasolt háttértár

| Használat | Minimum | Javasolt |
|---|---:|---:|
| csak képek | 64–128 MB | 256 MB |
| képek + pár rövid videó | 256 MB | 512 MB–1 GB |
| több tartalomcsomag, firmware update, naplózás | 512 MB | 1–4 GB |

**Gyakorlati ajánlás:** 1 GB / kijelzőegység.

## Becsült teljes tartalom

20 kép + 3 rövid, 20–30 mp-es videó:

| Minőség | Méret |
|---|---:|
| minimális | 8–15 MB |
| reális | 25–40 MB |
| magasabb | 60–100 MB |

## Feltöltési idő, reális 30 MB-os csomaggal

| Kommunikáció | 30 MB feltöltés |
|---|---:|
| Klasszikus CAN 500k | kb. 25 perc |
| Klasszikus CAN 1M | kb. 12,5 perc |
| CAN FD 500k/2M | kb. 3 perc |
| CAN FD 500k/5M | kb. 1,5 perc |
| 10BASE-T1S | kb. 40–60 mp multicast esetén |

## Kijelzők közötti késés

Ha a tartalom már lokálisan tárolva és előtöltve van:

| Kommunikáció | Becsült eltérés |
|---|---:|
| CAN broadcast | kb. 5–50 ms |
| CAN FD broadcast | kb. 2–20 ms |
| 10BASE-T1S multicast | kb. 1–30 ms |
| időzített start parancs + előtöltés | kb. 1–10 ms |

Videóindításnál a fő eltérést nem a busz, hanem a kijelzőegység fájlmegnyitása, dekódere és pufferelése adja. Emiatt videóra érdemes:

```text
PRELOAD_VIDEO file_id
START_AT timestamp
```

## Végső javaslat

Ha csak a két irány közül kell választani:

```text
CAN FD      → egyszerűbb, robusztusabb, de lassabb
10BASE-T1S  → gyorsabb és modernebb, de 50 m-en validálni kell
```

A legjobb kompromisszum szerintem:

```text
10BASE-T1S, ha a 50 m fizikai réteg tesztelve működik
CAN FD csak vezérlésre / fallback-re
```

Ha nem ragaszkodsz a buszos felfűzéshez, akkor a legbiztosabb profi irány:

```text
100BASE-T1 Automotive Ethernet + switch
```