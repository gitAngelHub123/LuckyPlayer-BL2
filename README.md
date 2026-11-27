# Lucky Player — Borderlands 2

**[English](#english) · [Español](#español)**

![Boss legendary](capturas/legendaria-de-jefe.png)

---

## English

A mod for **Borderlands 2** made with the [willow2 Python SDK](https://github.com/bl-sdk/willow2-mod-manager).

### Features
- **Each boss drops its own legendary:** the legendary the game assigns to that boss (Black Queen → Nukem, Savage Lee → Unkempt Harold, The Warrior → Conference Call / Flakker / Volcano...). Bosses without one drop a random legendary. Always on top of the normal loot.
- **Optional bosses always spawn:** Black Queen, Savage Lee, Doc Mercy, McNally, Dukino's Mom, Madame Von Bartlesby, Geary, Spycho, Muscles, Sinkhole, Tumbaa, Bad Maw and Unmotivated Golem. Story characters are never touched.
- **Legendary from weapon chests:** every chest that contains weapons drops one orange weapon on top of it.
- **Speed multiplier:** 1x to 3x (default 2x).
- **Jump multiplier:** 1x to 3x (default 3x).
- **Mission XP multiplier:** 0.1x to 5x (default 5x).
- **General XP multiplier:** everything except missions (kills, looting, etc.), 1x to 10x (default 1x).
- **Golden keys:** a button that adds 1 to 100 golden keys to your profile.

All options are in the **Mods** menu on the main menu (option names are in Spanish).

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
**1.0.1**
- Boss legendaries now drop right next to the player (they could land behind rocks or off a ledge).
- Optional bosses: their spawn is re-enabled if the map turns it off, and quitting to the main menu and loading the same map now resets them (farming works every time).
- Common enemies are no longer treated as bosses (Spiderant Warriors, "Chubby" enemies, Loot Midgets, threshers/tentacles, Jack's clones and turrets, Bunker loaders, Laney's dwarves, regular dragons...). Bosses drop exactly one extra legendary.
- More retries when a legendary fails to generate.

---

## Español

Mod para **Borderlands 2** hecho con el [SDK de Python willow2](https://github.com/bl-sdk/willow2-mod-manager).

### Qué hace
- **Cada jefe suelta su propia legendaria:** la que el juego le asigna (Viuda Negra → Nukem, Savage Lee → Unkempt Harold, el Guerrero → Conference Call / Flakker / Volcano...). Los jefes que no tienen una sueltan una legendaria al azar. Siempre además de su botín normal.
- **Los jefes opcionales aparecen siempre:** Viuda Negra, Savage Lee, Doc Mercy, McNally, la mamá de Dukino, Madame Von Bartlesby, Geary, Spycho, Muscles, Sinkhole, Tumbaa, Bad Maw y Unmotivated Golem. Nunca toca a personajes de la historia.
- **Legendaria en cofres con armas:** cada cofre que trae armas suelta un arma naranja encima.
- **Multiplicador de velocidad:** de 1x a 3x (viene en 2x).
- **Multiplicador de salto:** de 1x a 3x (viene en 3x).
- **Experiencia recibida por misión:** de 0,1x a 5x (viene en 5x).
- **Multiplicador de experiencia en general:** todo menos misiones (matar, saquear, etc.), de 1x a 10x (viene en 1x).
- **Llaves doradas:** un botón que añade de 1 a 100 llaves doradas a tu perfil.

Todo se ajusta desde **Mods** en el menú principal del juego.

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
**1.0.1**
- La legendaria de los jefes ahora cae junto al jugador (podía quedar detrás de rocas o caer por un borde).
- Jefes opcionales: se reactiva su aparición si el mapa la apaga, y salir al menú y volver al mismo mapa los reinicia (farmear funciona siempre).
- Los enemigos comunes ya no cuentan como jefes (arañas guerreras, enemigos "Chubby", Loot Midgets, threshers/tentáculos, clones y torretas de Jack, loaders del Bunker, enanos de Laney, dragones normales...). Cada jefe suelta exactamente una legendaria extra.
- Más reintentos si una legendaria no se genera.

---

MIT License © 2026 Angel
