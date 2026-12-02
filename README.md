# Timber!!! (SFML 3)

Versió ampliada del joc **Timber**, feta amb **C++ i SFML 3**. Talla l'arbre amb les fletxes, esquiva les branques i aguanta el màxim de temps possible.

| | |
|---|---|
| 🌐 **Web del projecte** | https://EL_TEU_USUARI.github.io/EL_TEU_REPO/ |
| 📦 **Descàrrega (release v1.0)** | https://github.com/EL_TEU_USUARI/EL_TEU_REPO/releases/tag/v1.0 |
| 🗂️ **Issues i milestones** | https://github.com/EL_TEU_USUARI/EL_TEU_REPO/issues |

![Captura del joc](docs/captura.png)

## Com es juga

| Tecla | Acció |
|---|---|
| `1` / `2` | Triar mode al menú (RELAXED 10 s / HARD 5 s) |
| `Enter` | Començar o reiniciar la partida |
| `←` / `→` | Tallar l'arbre per l'esquerra o per la dreta |
| `M` | Tornar al menú (en acabar la partida) |
| `Esc` | Sortir |

- Tens **3 vides**, que es veuen al HUD com una estrella (`*`) per vida.
- Perds una vida si una branca t'arriba al costat.
- La barra de temps baixa sempre, i cada tall en suma una mica.
- La partida acaba quan et quedes sense vides o sense temps.
- El joc va limitat a **60 FPS** i mostra els FPS actuals a la cantonada.
- El **rècord** de cada mode es guarda a `records.csv` i es mostra al HUD (`Best = ...`).

## Vídeo de demostració

Hi ha una gravació de la partida a la web del projecte (`docs/timber.mp4`).

## Reptes i ampliacions

| Repte | Descripció | Estat |
|---|---|---|
| 1 | Recursos propis i càrrega amb comprovació d'errors | ✅ |
| 2 | Més NPC (abelles i núvols) amb `struct NPC` | ✅ |
| 3 | Bosc d'arbres amb `struct Tree` i array estàtic | ✅ |
| 4 | Vides amb font pròpia i panell semitransparent | ✅ |
| 5 | Indicador d'FPS (límit 60) i missatges per consola | ✅ |
| 6 | Branques amb `struct Branch` i `vector` | ✅ |
| 7 | Dos modes de joc (RELAXED i HARD) | ✅ |
| 8 | Rècord persistent en fitxer (`records.csv`) | ✅ |
| 9 | Depuració: excepcions pròpies, `assert` i punts de ruptura | ✅ |

Cada repte i cada ampliació té el seu *issue*, agrupats en *milestones* per nivell (Nivell 1, Nivell 2 i Entrega v1.0).

## Estructura del repositori

```
TimberSFML3_final.cpp   Codi font (un sol fitxer, organitzat en funcions)
graphics/               Imatges (fons, arbre, jugador, branques...)
fonts/                  Fonts (KOMIKAP_.ttf, 28 Days Later.ttf)
sound/                  Sons (chop, death, out_of_time)
records.csv             Rècords (es crea sol en superar-ne un)
docs/                   Web de GitHub Pages
  ├─ index.html         Presentació, vídeo i diagrames
  ├─ timber.mp4         Vídeo de la partida
  └─ captura.png        Captura del joc
README.md
```

### Estructures principals

| Estructura | Què guarda |
|---|---|
| `Branch` | Sprite i costat (`LEFT`, `RIGHT`, `NONE`) de cada branca |
| `NPC` | Sprite, velocitat, alçada, sentit i capa (davant o darrere) |
| `Tree` | Sprite i capa de cada arbre decoratiu |
| `Resources` | Textures, fonts i sons (han de viure tant com el joc) |
| `GameState` | Puntuació, vides, temps, mode, rècords i FPS |
| `Hud` | Textos, panell de vides i barra de temps |
| `Scene` | Sprites de l'escena, bosc, NPC i branques |

### Format de `records.csv`

Una línia per rècord: `puntuació,mode,data`

```
45,RELAXED,2026-11-19
12,HARD,2026-11-19
```

Les línies amb un format incorrecte s'ignoren i el joc ho indica per consola.

## Com compilar

1. **Visual Studio 2022** amb el workload *Desenvolupament d'escriptori amb C++*.
2. Instal·la **SFML 3** i enllaça `sfml-graphics`, `sfml-window`, `sfml-system` i `sfml-audio`.
3. Compila amb **C++17** o superior.
4. Deixa les carpetes `graphics/`, `fonts/` i `sound/` al directori de treball.
5. Executa. Si falta algun recurs, el joc ho diu per consola i s'atura sense petar.

## Com executar la release

1. Descarrega el `.zip` de la [release v1.0](https://github.com/EL_TEU_USUARI/EL_TEU_REPO/releases/tag/v1.0).
2. Descomprimeix-lo en una carpeta.
3. Executa `timber.exe`. Les DLL de SFML i les carpetes de recursos han d'estar al costat de l'executable.

## Autors

- EL_TEU_NOM i EL_NOM_DE_LA_PARELLA (cicle DAM)
- Professor convidat al repositori: `rblanch8`

## Llicència

Projecte acadèmic. Els recursos gràfics i sonors són de l'alumnat o d'ús lliure; consulta els crèdits de cada fitxer.
