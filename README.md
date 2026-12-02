# Timber!!! (SFML 3)

Aquest és el nostre Timber, fet amb C++ i SFML 3 per a l'assignatura de [NOM ASSIGNATURA]. Partíem del joc base i hi hem anat afegint els reptes, fins a tenir una versió força més completa que l'original. Es talla l'arbre, s'esquiven les branques i s'intenta aguantar el màxim de temps.

Web del projecte: https://EL_TEU_USUARI.github.io/timber-sfml/
Descàrrega: Release v1.0 (a la pestanya Releases)

## Com es juga

- `1` / `2`: triar mode al menú (RELAXED 10 s o HARD 5 s)
- `Enter`: començar o reiniciar
- `←` / `→`: tallar per l'esquerra o per la dreta
- `M`: tornar al menú quan s'acaba la partida
- `Esc`: sortir

Tens 3 vides (al HUD surt un `*` per cada una) i en perds una cada cop que una branca et toca. La barra de temps sempre va baixant, però cada tall te'n retorna una mica. Si et quedes sense vides o sense temps, s'acaba. El rècord de cada mode es guarda a `records.csv` i surt al HUD com a `Best`.

Al `docs/` hi ha un vídeo d'una partida (`timber.mp4`).

## Què hem fet

- **Repte 1:** carreguem tots els recursos i si en falta algun ho diu per consola i el joc s'atura.
- **Repte 2:** més NPC (abelles i núvols) amb un `struct NPC`.
- **Repte 3:** un bosc d'arbres decoratius amb `struct Tree`, en dues capes per donar profunditat.
- **Repte 4:** les vides amb una font pròpia i un panell semitransparent al darrere.
- **Repte 5:** comptador d'FPS (limitat a 60) i missatges d'esdeveniments per consola.
- **Repte 6:** les branques passen a ser un `vector<Branch>` i es recorren amb `for` per interval.
- **Repte 7:** dos modes, RELAXED i HARD, que canvien el temps inicial.
- **Repte 8:** rècords persistents en un CSV, validant cada línia amb una regex.
- **Repte 9:** una excepció pròpia per als recursos, `assert` per als invariants i `continue` en alguns bucles.

Cada repte té el seu issue i els issues estan agrupats en milestones (Nivell 1, Nivell 2 i Entrega v1.0).

[AFEGEIX AQUÍ 2-3 LÍNIES: quin repte us va costar més i per què, p. ex. "El de la regex ens va donar guerra perquè..."]

## Estructura del repositori

```
TimberSFML3_final.cpp   el codi, tot en un fitxer però separat en funcions
graphics/  fonts/  sound/
records.csv             es crea sol quan es supera un rècord
docs/                   la web (index.html, timber.mp4, captura.png)
README.md
```

Dins del codi hi ha uns quants structs que organitzen el joc: `Resources` (textures, fonts i sons), `Scene` (sprites, bosc, NPC i branques), `Hud` (textos i barres), `GameState` (puntuació, vides, temps, mode i rècords), i `Branch`, `NPC` i `Tree` per als elements individuals.

El `records.csv` té una línia per rècord, amb el format `puntuació,mode,data`:

```
45,RELAXED,2026-11-19
12,HARD,2026-11-19
```

Si una línia està malament, el joc l'ignora i ho avisa per consola.

## Com compilar-lo

1. Visual Studio 2022 amb el workload de C++ d'escriptori.
2. Instal·lar SFML 3 i enllaçar `sfml-graphics`, `sfml-window`, `sfml-system` i `sfml-audio`.
3. Compilar amb C++17 o superior.
4. Executar des d'una carpeta que tingui `graphics/`, `fonts/` i `sound/`.

## Autors

EL_TEU_NOM i EL_NOM_DE_LA_PARELLA (DAM). El professor (`rblanch8`) està convidat al repositori.

## Llicència

Projecte acadèmic. Els recursos gràfics i sonors són nostres o d'ús lliure.
