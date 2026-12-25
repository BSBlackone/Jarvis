# Jarvis

![A Jarvis képernyője](jarvis.jpg)

Magyarul beszélő és magyarul értő asszisztens Windowsra. Szóra programokat nyit és zár, zenét indít, keres a böngészőben, megmondja az időjárást, jegyzetel, emlékeztet, és ha van hozzá eszköze, a lámpákat is kezeli.

A beszédét a saját gépe ismeri fel, a hangfelvétel nem kerül ki az internetre.

## Letöltés

A [legújabb kiadásnál](../../releases/latest) találja:

| Fájl | Kinek kell |
|---|---|
| `Jarvis.zip` | Mindenkinek. Ezzel már működik. |
| `Jarvis-nvidia.zip` | NVIDIA videokártyához, gyorsabb beszédfelismerés. |
| `Jarvis-magyar-modell.zip` | A `Jarvis-nvidia.zip` mellé, pontosabb magyar felismerés. |

## Telepítés

1. Csomagolja ki a `Jarvis.zip` fájlt egy saját mappába, például ide: `C:\Jarvis`. A Program Files mappa nem jó, mert oda a program nem írhat.
2. Ha a kiegészítőket is letöltötte, azokat ugyanoda csomagolja ki. A `modell` mappák összeolvadnak.
3. Indítsa el a `Jarvis.exe` programot.
4. Kattintson a gömbre, vagy kapcsolja be a Beállításokban „A »Jarvis« szóra figyel” sort, és beszéljen.

A programnak nincs digitális aláírása, ezért a Windows az első indításkor figyelmeztethet. A letöltött fájlok SHA-256 ellenőrző összege a kiadás leírásában van.

## Mi kell hozzá

- 64 bites Windows 11 és AVX2-t ismerő processzor
- [Microsoft Visual C++ futtatókörnyezet (x64)](https://aka.ms/vs/17/release/vc_redist.x64.exe). A legtöbb gépen már fent van. Ha a program hiányzó `VCRUNTIME140.dll` vagy `MSVCP140.dll` fájlra panaszkodik, ezt telepítse.
- [WebView2](https://developer.microsoft.com/microsoft-edge/webview2/). A Windows 11 része.
- mikrofon
- a `Jarvis-nvidia.zip` csomaghoz friss NVIDIA-meghajtó

## Saját kulcsok

Az egyszerű parancsok kulcs nélkül mennek. A szabad beszélgetéshez és az összetettebb kérésekhez saját Claude API-kulcs kell a [platform.claude.com](https://platform.claude.com) oldalról. Ennek a használata pénzbe kerül. A havi keret alapból 10 dollár, a Beállításokban módosítható.

Nem kötelező: Homey okosotthon, Gmail-összefoglaló, Bluetooth-os MELK lámpák, SkyDimo LED-szalag. Mindet a Beállításokban vagy a Lámpák panelen lehet megadni.

Az automatikus indulás, a háttérképmód, a telefonos vezérlés és az elhangzott mondatok megőrzése alapból ki van kapcsolva.

## Adatok

- Minden beállítás a program mellett, a `data` mappában marad. A kulcsokat és jelszavakat a Windows titkosítva tárolja.
- Ha megadott Claude-kulcsot, a helyben nem értett kérések szövege a Claude-hoz kerül. Képernyőkép csak kérésre készül, és azt is a Claude nézi meg.
- Az időjárás az Open-Meteo, a betűtípus a Google Fonts oldaláról jön.

## Tudnivalók

- A Jarvis hangja gépi hang, nem valódi ember beszéde.
- Ez egy magánszemély saját készítésű programja, garancia nélkül. Nem áll kapcsolatban a Marvellel, a Disneyvel, sem az itt említett cégekkel.
- A program ingyen letölthető és használható. A forráskódja nem nyilvános.
- A felhasznált modellek és programok licence a csomag `licencek` mappájában és [itt](licencek/OLVASSEL.md) van. A hangmodellre felhasználási korlátok vonatkoznak, ezeket Önnek is be kell tartania.
