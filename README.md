# Lucky Player — Borderlands 2

**[English](#english) · [Español](#español)**

![Boss legendary](capturas/legendaria-de-jefe.png)

---

## English

A mod for **Borderlands 2** made with the [willow2 Python SDK](https://github.com/bl-sdk/willow2-mod-manager).

### Features
- **Each boss drops ALL its own unique loot, guaranteed, in one kill:** weapons, shields, grenade mods, class mods and relics. The mod reads the boss's loot pools live from the game data, including scripted ones (Terramorphous → Pitchfork, Teeth, Hide, Breath and Blood of Terramorphous; BNK-3R → Bitch + Sham; Saturn → Hive + Invader). Bosses without their own loot drop a random legendary. Always on top of the normal loot. Compatible with mods that edit loot pools (e.g. UCP): whatever they add to a boss is dropped too.
- **Optional bosses always spawn:** Black Queen, Savage Lee, Doc Mercy, McNally, Dukino's Mom, Madame Von Bartlesby, Geary, Spycho, Muscles, Sinkhole, Tumbaa, Bad Maw and Unmotivated Golem. Story characters are never touched.
- **Speed multiplier:** 1x to 3x (default 2x).
- **Jump multiplier:** 1x to 3x (default 3x).
- **Mission XP multiplier:** 0.1x to 5x (default 5x).
- **General XP multiplier:** everything except missions (kills, looting, etc.), 1x to 10x (default 1x).
- **Golden keys:** a button that adds 1 to 100 golden keys to your profile.
- **Extra boss legendaries (optional, Off by default):** on top of its unique loot, each boss also drops up to 3 legendaries from its generic pools (class mod, shield, grenade).
- **Extra loot in chests (On by default):** every chest with weapons also drops a legendary weapon. Turn it off for normal chests. Works in co-op.
- **Get unstuck button:** if you get stuck, it takes you to the last New-U station you passed.

- **Every feature has its own On/Off switch.** When a feature is Off, the mod does not touch that part of the game at all (no conflicts with other mods).

All options are in the **Mods** menu on the main menu (Spanish or English: set "Idioma / Language" at the top, then close and reopen the menu).

### Installation
1. Install the [willow2 SDK for Borderlands 2](https://bl-sdk.github.io/willow2-mod-db/) (v3.8 or newer).
2. Copy `LuckyPlayer.sdkmod` into the game's `sdk_mods` folder.
3. Start the game, open **Mods** on the main menu and enable **Lucky Player**.

**Linux / Steam Deck:** the SDK needs the Windows version of the game. In Steam → Properties → Compatibility, force **Proton**, and add this launch option:
```
WINEDLLOVERRIDES="ddraw=n,b" %command%
```
If mouse clicks stop working in menus, set the display mode to **borderless window** in the video options.

### Notes
- Recommended for offline / single-player.
- Golden keys are saved in your profile, so all your characters can use them.
- Uninstall: delete `LuckyPlayer.sdkmod`. The mod does not modify your save by itself, but anything you picked up stays in it.

### Changelog
**1.2.4**
- Creeper Badass (Caustic Caverns) now drops its own loot.
- Boll (In Memoriam) now counts as a boss and drops the Fastball.

**1.2.3**
- Possible fix for a fatal error when entering the Warrior's lair: the mod no longer checks the Warrior's health while he is loading in.
- The mod waits until the map has loaded before looking for bosses, and does nothing during loading screens.

**1.2.2**
- OP levels: boss legendaries now drop at the boss level (on OP 10 they drop as 80+10 instead of 80). Chest legendaries also add your OP level.

**1.2.1**
- Fixed: some bosses were not detected and dropped nothing: Boom and Bewm, the Sheriff of Lynchwood, Vermivorous, the Ultimate Badass Varkid, Truckasaurus, Motor Mama, No-Beard, Big Sleep, the Gold Golem, Greedtooth, the named Drifters and the Hammerlock DLC mission creatures. Found by checking every enemy in all 539 map packages of the game and DLCs.

**1.2.0**
- New "Extra loot in chests" switch: chest legendaries are back as an option (On by default).
- Mod menu in English: new "Idioma / Language" option.

**1.1.1**
- Fixed: some bosses (e.g. Henry) dropped too much: extra legendaries, purple shields and grenades, and sometimes duplicates (The Cradle twice). Now each boss drops only its own unique loot, never the same item twice.
- New switch **"Jefes: legendarias extra"** (Off by default): when On, bosses also drop up to 3 legendaries from their generic pools (class mod, shield, grenade), like before.
- New button **"Destrabarse"** (get unstuck): takes you to the last New-U station you passed.

**1.1.0**
- Bosses now drop **all** their unique loot (weapons, shields, grenades, class mods, relics) in a single kill, read from the game's loot pools, including raid bosses (Terramorphous) and scripted bosses (BNK-3R, The Warrior).
- On/Off switch for every feature (boss loot, optional bosses, speed, jump, mission XP, general XP, golden keys). Off = the mod doesn't touch it.
- Weapon chests no longer drop an extra legendary.
- Fixed: BNK-3R and Terramorphous were not detected; Terramorphous' tentacles no longer count as bosses.

**1.0.1**
- Boss legendaries now drop right next to the player (they could land behind rocks or off a ledge).
- Optional bosses: their spawn is re-enabled if the map turns it off, and quitting to the main menu and loading the same map now resets them (farming works every time).
- Common enemies are no longer treated as bosses (Spiderant Warriors, "Chubby" enemies, Loot Midgets, threshers/tentacles, Jack's clones and turrets, Bunker loaders, Laney's dwarves, regular dragons...). Bosses drop exactly one extra legendary.
- More retries when a legendary fails to generate.

---

## Español

Mod para **Borderlands 2** hecho con el [SDK de Python willow2](https://github.com/bl-sdk/willow2-mod-manager).

### Qué hace
- **Cada jefe suelta TODO su botín único, asegurado y de una vez:** armas, escudos, granadas, class mods y reliquias. El mod lee en vivo las bolsas de botín del juego, también las de guion (Terramorphous → Pitchfork, Teeth, Hide, Breath y Blood of Terramorphous; BNK-3R → Bitch + Sham; Saturn → Hive + Invader). Los jefes sin botín propio sueltan una legendaria al azar. Siempre además de su botín normal. Compatible con mods que editan el botín (p. ej. UCP).
- **Los jefes opcionales aparecen siempre:** Viuda Negra, Savage Lee, Doc Mercy, McNally, la mamá de Dukino, Madame Von Bartlesby, Geary, Spycho, Muscles, Sinkhole, Tumbaa, Bad Maw y Unmotivated Golem. Nunca toca a personajes de la historia.
- **Multiplicador de velocidad:** de 1x a 3x (viene en 2x).
- **Multiplicador de salto:** de 1x a 3x (viene en 3x).
- **Experiencia recibida por misión:** de 0,1x a 5x (viene en 5x).
- **Multiplicador de experiencia en general:** todo menos misiones (matar, saquear, etc.), de 1x a 10x (viene en 1x).
- **Llaves doradas:** un botón que añade de 1 a 100 llaves doradas a tu perfil.
- **Legendarias extra de jefes (opcional, viene apagado):** además de su botín único, cada jefe suelta hasta 3 legendarias de sus bolsas generales (class mod, escudo, granada).
- **Extra loot en cofres (viene encendido):** cada cofre con armas suelta además un arma legendaria. Apágalo para cofres normales. Funciona en cooperativo.
- **Botón Destrabarse:** si quedas atascado, te lleva a la última estación New-U por la que pasaste.

- **Cada función tiene su propio interruptor On/Off.** Apagada, el mod no toca esa parte del juego (sin conflictos con otros mods).

Todo se ajusta desde **Mods** en el menú principal del juego (en español o inglés: opción "Idioma / Language" arriba de todo; luego cierra y vuelve a abrir el menú).

### Instalación
1. Instala el [SDK willow2 para Borderlands 2](https://bl-sdk.github.io/willow2-mod-db/) (v3.8 o superior).
2. Copia `LuckyPlayer.sdkmod` en la carpeta `sdk_mods` del juego.
3. Abre el juego, entra a **Mods** en el menú principal y activa **Lucky Player**.

**Linux / Steam Deck:** el SDK necesita la versión de Windows del juego. En Steam → Propiedades → Compatibilidad, fuerza **Proton** y agrega esta opción de lanzamiento:
```
WINEDLLOVERRIDES="ddraw=n,b" %command%
```
Si los clics del mouse dejan de funcionar en los menús, pon el modo de pantalla en **ventana sin bordes** en las opciones de video.

### Notas
- Recomendado para jugar sin conexión / un jugador.
- Las llaves doradas se guardan en tu perfil, así que las pueden usar todos tus personajes.
- Desinstalar: borra `LuckyPlayer.sdkmod`. El mod no modifica tu partida por sí mismo, pero lo que recojas se queda en ella.

### Cambios
**1.2.4**
- El Creeper Cabronazo (Caustic Caverns) ahora suelta su botín propio.
- Boll (In Memoriam) ahora cuenta como jefe y suelta la Fastball.

**1.2.3**
- Posible arreglo de un error fatal al entrar a la guarida del Guerrero: el mod ya no consulta su vida mientras está apareciendo.
- El mod espera a que cargue el mapa antes de buscar jefes y no hace nada en las pantallas de carga.

**1.2.2**
- Niveles OP: las legendarias de los jefes ahora salen al nivel del jefe (en OP 10 salen como 80+10 en vez de 80). Las legendarias de cofres también suman tu nivel OP.

**1.2.1**
- Arreglado: algunos jefes no se detectaban y no soltaban nada: Boom y Bewm, el Sheriff de Lynchwood, Vermivorous, el Varkid Ultimate Badass, Truckasaurus, Motor Mama, No-Beard, Big Sleep, el Golem de oro, Greedtooth, los Drifters con nombre y las criaturas de misiones del DLC de Hammerlock. Hallados revisando todos los enemigos de los 539 paquetes de mapas del juego y los DLC.

**1.2.0**
- Nuevo interruptor "Extra loot en cofres": vuelven las legendarias de cofres como opción (viene encendido).
- Menú del mod en inglés: nueva opción "Idioma / Language".

**1.1.1**
- Arreglado: algunos jefes (p. ej. Henry) soltaban de más: legendarias extra, escudos y granadas moradas, y a veces repetidos (dos Cradle). Ahora cada jefe suelta solo su botín único, sin repetir objetos.
- Interruptor nuevo **"Jefes: legendarias extra"** (viene apagado): encendido, los jefes también sueltan hasta 3 legendarias de sus bolsas generales (class mod, escudo, granada), como antes.
- Botón nuevo **"Destrabarse"**: te lleva a la última estación New-U por la que pasaste.

**1.1.0**
- Los jefes sueltan **todo** su botín único (armas, escudos, granadas, class mods, reliquias) de una vez, leído de las bolsas del juego, incluidos los jefes de raid (Terramorphous) y los de guion (BNK-3R, el Guerrero).
- Interruptor On/Off para cada función (botín de jefes, jefes opcionales, velocidad, salto, XP de misiones, XP general, llaves doradas). Apagado = el mod no lo toca.
- Los cofres de armas ya no sueltan una legendaria extra.
- Arreglado: el BNK-3R y Terramorphous no se detectaban; los tentáculos de Terramorphous ya no cuentan como jefes.

**1.0.1**
- La legendaria de los jefes ahora cae junto al jugador (podía quedar detrás de rocas o caer por un borde).
- Jefes opcionales: se reactiva su aparición si el mapa la apaga, y salir al menú y volver al mismo mapa los reinicia (farmear funciona siempre).
- Los enemigos comunes ya no cuentan como jefes (arañas guerreras, enemigos "Chubby", Loot Midgets, threshers/tentáculos, clones y torretas de Jack, loaders del Bunker, enanos de Laney, dragones normales...). Cada jefe suelta exactamente una legendaria extra.
- Más reintentos si una legendaria no se genera.

---

MIT License © 2026 Angel
