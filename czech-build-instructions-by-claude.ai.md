# Nomad Keyboard – Build Instructions

> Choc v1 verze. MX verze je identická kromě přepínačů a keycapů.

---

## Obsah

- [Nomad Keyboard – Build Instructions](#nomad-keyboard--build-instructions)
  - [Obsah](#obsah)
  - [1. Nástroje a příprava](#1-nástroje-a-příprava)
  - [2. Pořadí pájení – přehled](#2-pořadí-pájení--přehled)
  - [3. Diody](#3-diody)
    - [Orientace – KRITICKÉ](#orientace--kritické)
  - [4. SK6812 Mini-E LED](#4-sk6812-mini-e-led)
    - [Orientace – KRITICKÉ](#orientace--kritické-1)
  - [5. TRRS jacky a reset tlačítka](#5-trrs-jacky-a-reset-tlačítka)
  - [6. I2C rezistory (jen pokud chceš OLED)](#6-i2c-rezistory-jen-pokud-chceš-oled)
  - [7. MCU – RP2040 kontroler](#7-mcu--rp2040-kontroler)
    - [Doporučeno: Socket (millmax nebo pin-header socket)](#doporučeno-socket-millmax-nebo-pin-header-socket)
    - [Master vs Slave](#master-vs-slave)
  - [8. OLED displej (volitelné)](#8-oled-displej-volitelné)
  - [9. Rotary encoder (volitelné)](#9-rotary-encoder-volitelné)
  - [10. Hotswap sockety a přepínače](#10-hotswap-sockety-a-přepínače)
  - [11. Test před sestavením krytu](#11-test-před-sestavením-krytu)
  - [12. Firmware – kompilace a flash](#12-firmware--kompilace-a-flash)
    - [Instalace QMK](#instalace-qmk)
    - [Stažení Nomad větve](#stažení-nomad-větve)
    - [Kompilace a flash](#kompilace-a-flash)
    - [Jak přepnout MCU do bootloader módu](#jak-přepnout-mcu-do-bootloader-módu)
    - [Vial (volitelné – real-time remap bez recompile)](#vial-volitelné--real-time-remap-bez-recompile)
  - [13. Sestavení krytu](#13-sestavení-krytu)
  - [14. Troubleshooting](#14-troubleshooting)

---

## 1. Nástroje a příprava

**Nutné:**
- Pájecí stanice, ideálně s regulací teploty (doporučeno 320–350 °C)
- Cín s tavidlem (průměr 0.6–0.8 mm, Sn63/Pb37 nebo bezolovnatý)
- Pinzeta s jemnými hroty
- Flux (extra, pokud jde SMD pájení špatně)
- Isopropylalkohol 99% + starý zubní kartáček (čištění)
- Multimetr (test kontinuity)

**Doporučené:**
- Lupa nebo USB mikroskop
- Horkovzdušná pájecí pistole (opravy LED)
- PCB holder / pomocné ruce

**Před začátkem:**
- Zkontroluj Gerbers oproti fyzickým PCB – levá a pravá polovina jsou různé (asymetrické).
- PCB má silkscreen (bílý popis) na spodní straně – to je strana, kde páješ SMD součástky.
- Přepínače jdou do horní strany (strana s logem).

---

## 2. Pořadí pájení – přehled

Pořadí je důležité – SMD součástky se musí pájet před průchozími (through-hole), jinak se k nim nedostaneš.

```
1. Diody (SMD, spodek PCB)
2. SK6812 Mini-E LED (SMD, spodek PCB)
3. TRRS jack + reset tlačítko (through-hole, spodek PCB)
4. I2C rezistory – jen pokud montujete OLED (SMD, spodek PCB)
5. MCU socket nebo přímé zapájení (through-hole, horní strana)
6. OLED socket nebo přímé zapájení (through-hole, horní strana) – volitelné
7. Rotary encoder (through-hole, horní strana) – volitelné
8. Hotswap sockety (SMD, spodek PCB)
→ Flash firmware
→ Otestuj matrix
9. Přepínače + keycaps
10. Sestavení krytu
```

---

## 3. Diody

**Součástka:** 1N4148W, SMD 0805  
**Počet:** 68 (34 na každou polovinu)  
**Umístění:** Spodní strana PCB, vedle každého klávesového symbolu.

### Orientace – KRITICKÉ

Diody jsou polarizované. Na PCB je vyznačena katoda (pruh = záporný konec) čárou nebo trojúhelníkem.  
Na součástce je katoda označena **šedým nebo černým pruhem** na jednom konci.

```
Silkscreen na PCB:   ─|◁─    (šipka = směr proudu, čárka = katoda)
Součástka:           [ ]|    (pruh na pravé straně = katoda)
→ Pruh na součástce musí být na stejné straně jako čárka na PCB.
```

**Postup:**
1. Nanesení cínu na jeden pad (jen jeden, zlehka).
2. Pinzetou polož diodu na oba pady.
3. Přichycení zahřátím předcínovaného padu – dioda "sedí".
4. Zapájení druhého padu.
5. Zkontroluj vizuálně a multimetrem (kontinuita v jednom směru).

> ⚠️ Špatná orientace diody = příslušná klávesa nebude fungovat nebo bude ghostovat.

---

## 4. SK6812 Mini-E LED

**Součástka:** SK6812 Mini-E (pozor: ne Mini, ne Mini-E-S – výhradně **Mini-E**)  
**Počet:** 68  
**Umístění:** Spodní strana PCB, větší čtvercové pady vedle každého klávesového otvoru.

### Orientace – KRITICKÉ

LED má zkosený roh = pin 1 = GND. Na PCB je odpovídající pad označen šipkou nebo zkosením.

```
LED pohled zdola:
┌──┐
│  │  ← zkosený roh (pin 1 / GND)
└──┘
```

Zkosený roh LED musí sedět na zkoseném nebo označeném padu PCB.

**Postup:**
1. Nastav teplotu na **max 280 °C** – LED jsou citlivé na přehřátí.
2. Předcinkuj jeden pad.
3. Pinzetou polož LED, přichyť zahřátím.
4. Zapájej zbývající 3 pady rychle (max 2–3 sec na pad).
5. Nechej vychladnout před dalšími LED.

> 💡 LED jsou nejčastější příčina problémů. Pokud jedna nefunguje, zbytek řetězce za ní taky ne. Testuj průběžně po každých ~10 LED.

> ⚠️ Pokud LED nefunguje a vypadá správně zapájená – zkus ji přetopit horkovzdušnou pistolí (280 °C, vzdálenost 5 cm, 3–5 sec). Często pomůže.

---

## 5. TRRS jacky a reset tlačítka

**TRRS jack:** 1× na každou polovinu, through-hole  
**Reset button:** 1× na každou polovinu, through-hole (volitelné, ale doporučené)

**Umístění:** Okraj PCB, silkscreen jasně označen.

**Postup (through-hole):**
1. Vlož součástku z horní strany PCB.
2. Překlopí PCB – páješ ze spodní strany.
3. Zapájej, ořízni nožičky flush cutters.

**TRRS zapojení (pro info):**
- Nomad používá standardní TRRS kabel (4-pin): L–R–GND–VCC
- **Nepouštěj TRRS kabel za zapnutého stavu** – může dojít ke zkratu.

---

## 6. I2C rezistory (jen pokud chceš OLED)

**Součástka:** 4× SMD rezistor **4.7 kΩ**, 0805  
**Umístění:** 2× na každé polovině, pady označené R1/R2 nebo SDA/SCL poblíž OLED konektoru.

Rezistory nejsou polarizované – orientace nezáleží.

Pokud OLED nepoužíváš, rezistory nepájej – klávesnice funguje bez nich.

---

## 7. MCU – RP2040 kontroler

**Testované modely:** SplitKB Liatris, 42.Keebs Frood  
**Kompatibilní:** Cokoli RP2040 v Pro Micro footprintu

### Doporučeno: Socket (millmax nebo pin-header socket)

Socketing = MCU lze vyjmout bez pájení. Doporučeno pro případ výměny nebo při poruše.

**Postup se sockety:**
1. Vlož socket (low-profile millmax nebo standardní pin header socket) do PCB z **horní strany**.
2. Pájet ze spodní strany – socket musí sedět rovně (použij MCU jako dočasný spacer, ale nepájej ho).
3. Po vychladnutí MCU zasuň do socketu – bez pájení.

**Postup bez socketu (přímé pájení):**
1. Vlož MCU z horní strany (USB konektor musí mířit ven, ke kraji PCB).
2. Zapájej nožičky ze spodní strany.
3. Ořízni nožičky.

> ⚠️ Zkontroluj orientaci! USB port musí být přístupný z kraje klávesnice. Špatně zapájený MCU = velmi náročná oprava.

### Master vs Slave

- **Levá polovina = master** (připojena USB kabelem k PC).
- Pravá polovina = slave (připojena TRRS kabelem k levé).
- Obě poloviny flashuješ stejným firmware.

---

## 8. OLED displej (volitelné)

**Součástka:** SSD1306, 128×32, I2C, 4-pin  
**Umístění:** Horní strana PCB, slot nad MCU.

**Postup:**
1. Zapájej 4-pin socket do PCB (nebo přímé pájení).
2. Zasuň OLED do socketu.
3. OLED vyžaduje I2C rezistory (viz krok 6) – bez nich displej nefunguje.

---

## 9. Rotary encoder (volitelné)

**Součástka:** ALPS EC12 Low-Profile  
**Umístění:** Horní strana, označení ENC1, through-hole.

1. Vlož encoder z horní strany.
2. Páješ ze spodní strany.
3. Boční nožičky (mechanické úchyty) zapájej taky – drží encoder pevně.

---

## 10. Hotswap sockety a přepínače

**Hotswap sockety** (Kailh CPG135001S30):
- Spodní strana PCB.
- Orientace: symetrické – nezáleží.
- Předcinkuj jeden pad, polož socket, přichyť, zapájej druhý pad.
- Socket musí ležet **rovně** – nesmí být naklopen, jinak switch nepasuje.

**Přepínače:**
- Montují se po dokončení firmware testu (viz krok 11).
- Zatlač switch do hotswap socketu ze shora – musíš slyšet/cítit cvaknutí.
- Zkontroluj, že piny switche nevyčnívají mimo socket (ohnutý pin = nefungující klávesa).

---

## 11. Test před sestavením krytu

Před montáží přepínačů a krytu otestuj matrix.

1. Flashni firmware (viz krok 12).
2. Připoj levou polovinu USB kabelem k PC.
3. Připoj obě poloviny TRRS kabelem.
4. Otevři [QMK Heatmap](https://config.qmk.fm/#/test) nebo Vial.
5. Zkratuj každý hotswap socket pinzetou – měla by se detekovat klávesa.
6. Ověř, že RGB LED fungují (měly by svítit po flash).

---

## 12. Firmware – kompilace a flash

### Instalace QMK

```bash
# Nainstaluj QMK CLI
pip install qmk

# Nastav prostředí
qmk setup
```

### Stažení Nomad větve

```bash
# Klonuj autorův fork s Nomad podporou
git clone -b nomad https://github.com/fiendie/qmk_firmware.git
cd qmk_firmware

# Nebo přidej fork jako remote do existujícího QMK
git remote add fiendie https://github.com/fiendie/qmk_firmware.git
git fetch fiendie
git checkout fiendie/nomad
```

### Kompilace a flash

```bash
# Zkompiluj default keymap
qmk compile -kb nomad -km default

# Flash (před spuštěním přepni MCU do bootloader módu)
qmk flash -kb nomad -km default
```

### Jak přepnout MCU do bootloader módu

- **Metoda 1:** Dvojklik na reset tlačítko na PCB.
- **Metoda 2:** Odpoj USB → drž BOOT tlačítko na MCU → připoj USB → pusť BOOT.
- RP2040 se zobrazí jako USB disk (`RPI-RP2`) – QMK flash pak zkopíruje `.uf2` soubor automaticky.

### Vial (volitelné – real-time remap bez recompile)

```bash
# Vial keymap
qmk compile -kb nomad -km vial
qmk flash -kb nomad -km vial
```

Poté stáhni [Vial aplikaci](https://get.vial.today) a klávesnici přemapuj graficky.

---

## 13. Sestavení krytu

**Materiály:**
- 3D tištěný kryt (STL z repo, doporučený materiál: PETG nebo PLA+)
- Akrylové víko (DXF z repo, tloušťka **3 mm**)
- 8× M2 standoff 12 mm
- 8× M2 countersunk šroub (zapuštěná hlava) – přes akryl shora
- 8× M2 hex šroub – zespodu krytu do standoffu
- 8× gumové nožičky (doporučený rozměr: 8–10 mm průměr, 2–3 mm výška)

**Postup:**
1. Vlož PCB do 3D tištěného krytu – pasuje jen jedním způsobem.
2. Skrz otvory v krytu zašroubuj M2 hex šrouby a nasaď standoffy (zespodu nahoru).
3. Polož akrylové víko na standoffy.
4. Přišroubuj countersunk šrouby shora.
5. Nalep gumové nožičky na spodek krytu.

> 💡 Nepřetahuj šrouby do akrylu – praskne.

---

## 14. Troubleshooting

| Problém | Příčina | Řešení |
|---|---|---|
| Klávesa nefunguje | Špatná orientace diody / špatný spoj | Zkontroluj diodu multimetrem |
| Celý řádek/sloupec nefunguje | Přerušený spoj u diody nebo MCU pinu | Trace continuity test |
| LED nefungují od určitého místa | Přerušený datový řetězec (DIN→DOUT) | Přetav LED před místem přerušení |
| Pravá polovina nefunguje | TRRS kabel / špatný spoj TRRS jacku | Vyměň kabel, zkontroluj jack |
| MCU se nedetekuje | Špatná orientace / neflashnuto | Zkontroluj orientaci, zkus bootloader mód |
| OLED nefunguje | Chybí I2C rezistory / špatný firmware | Přidej 4.7 kΩ rezistory, zkontroluj config.h |
| Encoder nereaguje | Špatné zapojení / nenastaveno ve firmware | Zkontroluj piny v `config.h` |

---

*Build guide sestavený na základě BOM, PCB souborů a specifikace Nomad Keyboard. Vychází z praxe se Sofle Choc a QMK split keyboards.*