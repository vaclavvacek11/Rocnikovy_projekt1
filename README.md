# Rocnikovy_projekt1
Fotbalový informační displej s Raspberry Pi Pico 2 W, který zobrazuje výsledky a tabulky fotbalových soutěží.
# ⚽ Fotbalový informační displej s Raspberry Pi Pico 2 W

**Ročníkový projekt**  
**Autor:** *Doplň své jméno*  
**Školní rok:** 2026/2027

---

## 📑 Obsah
1. [Cíl projektu](#-1-cíl-projektu)
2. [Použitý hardware a software](#-2-použitý-hardware-a-software)
3. [Popis funkčnosti zařízení](#-3-popis-funkčnosti-zařízení)
4. [Postup realizace](#-4-postup-realizace)
5. [Problémy během realizace a jejich řešení](#-5-problémy-během-realizace-a-jejich-řešení)
6. [Cenová rozvaha](#-6-cenová-rozvaha)
7. [Současný stav projektu](#-7-současný-stav-projektu)
8. [Možná budoucí vylepšení](#-8-možná-budoucí-vylepšení)
9. [Fotografie, video a ukázky programu](#-9-fotografie-video-a-ukázky-programu)
10. [Použité zdroje](#-10-použité-zdroje)
11. [Poděkování](#-11-poděkování)

---

## 🎯 1. Cíl projektu

Cílem ročníkového projektu je vytvořit malý fotbalový informační displej, který zobrazuje tabulky vybraných fotbalových soutěží a výsledky posledních odehraných zápasů.

Základem zařízení je **Raspberry Pi Pico 2 W** a barevný LCD displej **Waveshare Pico-LCD-1.8**. Pomocí Wi-Fi se zařízení připojuje k internetu a získává fotbalová data z API služby Football-data.org.

Hlavní cíle projektu:
- sestavit funkční zařízení z Raspberry Pi Pico 2 W a LCD displeje,
- připojit zařízení k internetu pomocí Wi-Fi,
- získávat fotbalová data z internetového API,
- zobrazovat tabulky fotbalových soutěží a počet bodů týmů,
- zobrazovat výsledky posledních odehraných zápasů,
- ukládat stažená data do místní cache,
- vytvořit zařízení, které se po připojení napájení samo spustí.

Výsledkem je přenosný displej, který zobrazuje fotbalové informace bez nutnosti mít zapnutý počítač.

---

## 🔧 2. Použitý hardware a software

### Hardware

| Součást | Model / popis | Využití |
|---|---|---|
| Mikrokontrolér | Raspberry Pi Pico 2 W | Řízení zařízení, Wi-Fi a zpracování dat |
| LCD displej | Waveshare Pico-LCD-1.8 | Zobrazování tabulek, výsledků a log týmů |
| Napájení | USB / powerbanka | Napájení zařízení |

### Software a technologie

| Software / technologie | Využití |
|---|---|
| MicroPython | Programování mikrokontroléru |
| Thonny IDE | Psaní, nahrávání a ladění programu |
| Football-data.org API | Získávání fotbalových tabulek a výsledků |
| Wi-Fi | Připojení zařízení k internetu |
| JSON | Formát přijatých a uložených dat |
| GitHub | Uložení zdrojových souborů a dokumentace |

### Použité fotbalové soutěže
- Premier League,
- La Liga,
- Bundesliga,
- Liga mistrů UEFA.

**📷 Fotografie hardwaru:** Sem vlož fotografii Raspberry Pi Pico 2 W s nasazeným LCD displejem.  
Doporučený soubor: `zapojeni.jpg`.

Po nahrání obrázku do složky `obrazky` vlož například:
```markdown
![Zapojení Raspberry Pi Pico 2 W a LCD displeje](obrazky/zapojeni.jpg)
```

---

## 🖥️ 3. Popis funkčnosti zařízení

Po připojení napájení se automaticky spustí hlavní program `main.py`. Program inicializuje displej, načte uložená data a pokusí se připojit k Wi-Fi.

Pokud je připojení dostupné, zařízení stáhne fotbalová data z API Football-data.org. Stažené informace uloží do souboru `football_data.json`, který slouží jako místní cache.

Na displeji se automaticky střídají dvě hlavní obrazovky.

### 3.1 Tabulky soutěží
Postupně se zobrazují tabulky všech čtyř soutěží. U týmů se zobrazuje jejich zkratka a počet bodů. Kvůli omezené velikosti displeje se zobrazují první týmy tabulky.

### 3.2 Poslední odehrané zápasy
Druhá obrazovka zobrazuje posledních osm dokončených zápasů. Výsledky jsou rozdělené do dvou sloupců, aby se na displej vešly přehledně.

### 3.3 Aktualizace dat
Program kontroluje dostupnost Wi-Fi a fotbalová data obnovuje přibližně jednou za hodinu. Jednotlivé obrazovky se mezi sebou automaticky přepínají.

### 3.4 Týmová loga
Zařízení používá připravené soubory s logy fotbalových týmů. Loga jsou uložená v adresáři `loga` a program je vybírá podle identifikátoru týmu.

### Schéma fungování

```mermaid
flowchart TD
    A[Zapnutí zařízení] --> B[Raspberry Pi Pico 2 W]
    B --> C[Inicializace LCD]
    B --> D[Připojení k Wi-Fi]
    D --> E[Football-data.org API]
    E --> F[Stažení tabulek a výsledků]
    F --> G[Uložení dat do cache]
    G --> H[Zobrazení informací na LCD]
    H --> I[Pravidelná aktualizace dat]
    I --> E
```

---

## 🛠️ 4. Postup realizace

### 4.1 Příprava Raspberry Pi Pico 2 W
Nejprve jsem připojil Raspberry Pi Pico 2 W k počítači a připravil ho pro práci s MicroPythonem. Pro psaní a nahrávání programu jsem použil vývojové prostředí Thonny.

### 4.2 Zprovoznění LCD displeje
Pro ovládání displeje Waveshare Pico-LCD-1.8 používám samostatný soubor `lcd.py`, který obsahuje ovladač displeje. Po ověření komunikace s displejem jsem vyzkoušel vykreslování textu, barev a dalších grafických prvků.

### 4.3 Připojení k Wi-Fi
Do programu jsem doplnil připojení k bezdrátové síti. Díky tomu může Raspberry Pi Pico 2 W komunikovat s internetem a získávat data z API.

### 4.4 Napojení na Football-data.org
Program získává tabulky čtyř soutěží a výsledky dokončených zápasů. Přijatá data jsou ve formátu JSON a program z nich vybírá informace potřebné pro zobrazení na displeji.

### 4.5 Zobrazení tabulek a výsledků
Vytvořil jsem funkce pro vykreslení tabulek soutěží a posledních zápasů. Kvůli omezenému prostoru displeje používám zkratky týmů a omezený počet zobrazovaných řádků.

### 4.6 Příprava týmových log
Připravil jsem soubory s logy týmů. Loga jsou uložena v adresáři `loga` a program je načítá podle identifikátoru týmu.

### 4.7 Automatický start a pravidelná aktualizace
Hlavní program `main.py` se spouští automaticky po zapnutí zařízení. Program pravidelně kontroluje připojení a přibližně jednou za hodinu obnovuje získaná data.

**📷 Fotografie z průběhu práce:** Sem vlož fotografii práce v Thonny nebo fotografii zařízení při testování.  
Doporučený soubor: `vyvoj.jpg`.

**📷 Ukázka zdrojového kódu:** Sem vlož snímek obrazovky z Thonny s částí programu, například funkcí pro stahování tabulek nebo vykreslování výsledků.  
Doporučený soubor: `kod-thonny.jpg`.

Před zveřejněním snímku kódu zkontroluj, že na něm není vidět skutečné Wi-Fi heslo ani API token.

---

## ⚠️ 5. Problémy během realizace a jejich řešení

| Problém | Příčina | Řešení |
|---|---|---|
| Displej nezobrazoval správně obsah | Bylo potřeba zprovoznit správný ovladač a inicializaci displeje | Použití a otestování souboru `lcd.py` |
| Některé znaky se zobrazovaly nesprávně | Omezení použitého fontu na displeji | Použití kratších zkratek týmů a textů bez problematické diakritiky |
| Celé názvy týmů se nevešly na displej | Malé rozlišení LCD | Zobrazení krátkých zkratek týmů |
| Loga se při testu nezobrazovala | Soubory s logy nebyly ještě nahrané v zařízení | Příprava a nahrání souborů log do adresáře `loga` |
| Některé barvy neodpovídaly očekávání | Odlišné mapování barev displeje | Otestování barevných hodnot a výběr vhodných hodnot pro program |
| Výsledky zápasů se špatně četly | Omezený prostor a délka názvů týmů | Rozdělení výsledků do dvou sloupců a úprava délky názvů |

---

## 💰 6. Cenová rozvaha

| Součást | Cena |
|---|---:|
| Raspberry Pi Pico 2 W | *Doplň cenu* |
| Waveshare Pico-LCD-1.8 | *Doplň cenu* |
| Napájení / powerbanka | *Doplň cenu, pokud byla zakoupena pro projekt* |
| **Celkem** | **Doplň celkovou cenu** |

*Ceny doplň podle skutečných pořizovacích cen. Pokud jsi některou součást už měl, můžeš uvést, že byla k dispozici.*

---

## ✅ 7. Současný stav projektu

Projekt je v současné době funkční.

Hotové části:
- [x] Raspberry Pi Pico 2 W je propojené s LCD displejem.
- [x] Displej se správně inicializuje a zobrazuje informace.
- [x] Zařízení se připojuje k Wi-Fi.
- [x] Program získává data z Football-data.org API.
- [x] Fungují tabulky Premier League, La Ligy, Bundesligy a Ligy mistrů.
- [x] Zobrazují se výsledky posledních osmi dokončených zápasů.
- [x] Obrazovky se automaticky střídají.
- [x] Data se ukládají do místní cache.
- [x] Data se přibližně jednou za hodinu aktualizují.
- [x] Program `main.py` se spouští automaticky po připojení napájení.

### Fotografie výsledného zařízení

**📷 Hlavní fotografie:** Sem vlož fotografii hotového fotbalového displeje.  
Doporučený soubor: `hotovy-displej.jpg`.

**📷 Tabulka soutěže:** Sem vlož fotografii obrazovky s tabulkou některé soutěže.  
Doporučený soubor: `tabulka-souteze.jpg`.

**📷 Výsledky zápasů:** Sem vlož fotografii obrazovky s posledními výsledky.  
Doporučený soubor: `vysledky-zapasu.jpg`.

---

## 🚀 8. Možná budoucí vylepšení

- zobrazování podrobnějších statistik týmů,
- zobrazování nadcházejících zápasů,
- možnost ručního přepínání soutěží pomocí tlačítek,
- nastavení jasu displeje,
- přidání dalších fotbalových soutěží,
- další úpravy grafického rozhraní,
- upozornění na začátek zápasu.

---

## 📸 9. Fotografie, video a ukázky programu

Tato část dokumentuje výslednou podobu projektu a jeho funkčnost.

### 9.1 Video – ukázka funkčního displeje

**🎥 Sem vlož odkaz na video, ve kterém ukážeš celý funkční displej.**

Ve videu doporučuji ukázat:
1. zařízení jako celek a jeho zapnutí,
2. že se displej po zapnutí sám spustí,
3. přepínání tabulek všech čtyř soutěží,
4. obrazovku s posledními výsledky zápasů,
5. týmová loga a další zobrazované informace.

Video můžeš nahrát například na YouTube jako neveřejné a sem vložit odkaz:

```markdown
[Video – ukázka funkčního fotbalového displeje](SEM_VLOŽ_ODKAZ_NA_VIDEO)
```

### 9.2 Fotografie výsledku
Do složky `obrazky` nahraj fotografie hotového zařízení, tabulek soutěží, výsledků zápasů a detailu zapojení.

### 9.3 Ukázka zdrojového kódu
**📷 Sem vlož snímek obrazovky z Thonny s částí programu.**

Vhodné části k vyfocení:
- `connect_wifi()` – připojení k Wi-Fi,
- `download_tables()` – stahování tabulek,
- `download_matches()` – stahování výsledků,
- `show_table()` – vykreslování tabulky na displeji.

Není potřeba fotografovat celý program. Stačí několik přehledných ukázek důležitých částí. Před zveřejněním skryj API token a heslo k Wi-Fi.

---

## 📚 10. Použité zdroje

### Dokumentace a internetové zdroje

1. **Football-data.org – dokumentace API**  
   https://www.football-data.org/documentation/quickstart  
   Zdroj pro získávání fotbalových tabulek a výsledků.

2. **MicroPython – dokumentace**  
   https://docs.micropython.org/  
   Referenční dokumentace jazyka a knihoven MicroPython.

3. **Waveshare – Pico-LCD-1.8**  
   https://www.waveshare.com/Pico-LCD-1.8.htm  
   Informace o použitém LCD modulu.

4. **Thonny IDE**  
   https://thonny.org/  
   Vývojové prostředí použité pro psaní a nahrávání programu.

5. **OpenAI – ChatGPT**  
   https://chatgpt.com/  
   Pomocný nástroj využitý při vysvětlování programových částí, řešení chyb a úpravách zdrojového kódu.

### YouTube videa

6. **Raspberry Pi Pico 2W Setup | MicroPython | Circuit Python | Thonny IDE | 2026 – RonsTechHub**  
   https://www.youtube.com/watch?v=3qTxBXVQ4yo  
   Video ukazuje přípravu Raspberry Pi Pico 2 W, instalaci MicroPythonu a nastavení Thonny. Uveď ho jako zdroj pouze v případě, že jsi podle něj skutečně postupoval.

7. **Raspberry Pi Pico 2 W: Programming from Scratch – Tech & Tails**  
   https://www.youtube.com/watch?v=nYyF8zpW5X8  
   Video vysvětluje základy práce s Raspberry Pi Pico 2 W, nastavení Thonny, MicroPython a Wi-Fi. Uveď ho jako zdroj pouze v případě, že jsi ho skutečně použil.

---

## 🙏 11. Poděkování

Při realizaci projektu jsem využíval pomoc AI asistenta ChatGPT při řešení programovacích problémů, návrhu grafiky a úpravách zdrojového kódu.

Vlastní realizace zahrnovala sestavení zařízení, nastavení hardwaru, testování displeje, přípravu dat, tvorbu a úpravy programu a řešení problémů během vývoje.
