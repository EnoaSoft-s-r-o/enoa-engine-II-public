# Enoa-Engine II — veřejné informace

**Vlastní herní engine a Windows editor EnoaSoftu, vyvíjený v C++.** Tento repozitář je **veřejná prezentace projektu**, nikoliv zveřejnění zdrojového kódu.

![Enoa-Engine II editor](../media/screenshots/editor-scene.jpg)

## O projektu

Enoa-Engine II je vlastní engine EnoaSoftu pro příběhové FPS hry pro jednoho hráče. Má vlastní editor pro Windows a renderer postavený na **Vulkanu a Direct3D 12**, Direct3D 11 zůstává jako volba.

Technologie vzniká společně se hrou **Silent Patrol: Vietnam**, příběhovou taktickou FPS z Vietnamu roku 1967, která se vyvíjí v Enoa-Engine II. Engine poskytuje obecné systémy, hra obsah — postavy, zbraně a mise.

## Aktuální verze

**4.1.0** (23. prosince 2026) přidala nástroje pro příběhové kampaně: editory kampaní, misí, dialogů, cutscén, postav a rozvrhů. Nástroje jsou hotové, samotný obsah kampaně Silent Patrol je stále ve vývoji.

**4.0.0** (3. prosince 2026) přinesla nový renderer Vulkan / Direct3D 12. Direct3D 11 zůstává jako volba.

## Co je ve vývojových buildech

- **Engine a editor:** C++ jádro, Windows editor, renderer Vulkan / Direct3D 12 s volbou Direct3D 11.
- **Příběhové nástroje:** editory kampaní, misí, dialogů, cutscén, postav a rozvrhů.
- **Render:** PBR materiály, dynamické stíny, mlha a atmosféra, voda, počasí a světla.
- **Tvorba světa:** terén, vegetace, import GLB/glTF, propojení s Blenderem.
- **Herní systémy:** FPS controller, fyzika a kolize, Lua skripty, vnímání AI, navigace přes mosty, schody a plošiny.
- **Prezentace:** zvuk, menu, kamerové cesty a cutscény.

Nejde o tvrzení, že je vše produkčně hotové. Multiplayer má zatím jen základ síťové vrstvy a dedikovaný server, hra se k němu ještě nepřipojuje a práce na něm pokračuje po singleplayeru.

## Testování

Engine umí běžet bez okna pro automatizované testování. Dne 22. prosince 2026 prošlo všech **64 z 64** automatizovaných PC testů, včetně GPU testů na AMD Radeon RX 6600. V jedné testovací městské scéně klesl čas snímku z 36,6 ms na 13,7 ms a počet draw callů z 8 031 na 3 908; jde o jednu scénu, ne slib stejného zrychlení všude.

## Přístup k projektu

Zdrojový kód, editor a herní projekt jsou soukromé. Tento veřejný repozitář neobsahuje otevřenou licenci, SDK ani vydanou hru. Datum vydání zatím není stanovené. Další informace najdete v [aktuálním statusu](STATUS.md) a [FAQ](FAQ.md).

**Oficiální web:** https://enoasoft.cz
**Projekt:** Enoa-Engine II · **Studio:** EnoaSoft
