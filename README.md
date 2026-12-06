# larp RTX 3060 — profil mesuré (GIMZZY 2.0.0)

> Dépôt **privé**. Profil de réglages pour **GTA VI 1.0.2.1 (scarlett)** via **larp, build GIMZZY 2.0.0** (dérivé de `gamingwithhomie/larp`, GPL-3.0-or-later), sur **NVIDIA RTX 3060 12 Go** sous Windows 10.
>
> **Ce dépôt contient le paquet complet (binaires et DLL inclus), mais aucun fichier de jeu et aucun cache.** Le dossier `build/` est une sauvegarde prête à copier ; les réglages et les mesures sont dans `config-pc/` et `docs/`.

## Machine de test

| Composant | Valeur |
|---|---|
| CPU | AMD Ryzen 5 5600X (6 cœurs / 12 threads) |
| GPU | NVIDIA GeForce RTX 3060 — 12 Go (12 288 MiB, 12 115 MiB rapportés par le runtime) |
| Pilote | 32.0.16.2140 (`nvidia-smi` : 621.40) |
| RAM | 32 Go |
| Système | Windows 10 Pro 22H2 (19045) |
| Écran | 1920×1080 @ 179 Hz |
| Jeu | GTA VI 1.0.2.1, plateforme scarlett, `D:\jeux\GTAVI\game_scarlett_master.exe` |

## Résultat mesuré (06/12/2026)

Réglages actifs :

| Réglage | Valeur |
|---|---|
| Console | **Series S** |
| Résolution de sortie | 1920×1080 |
| Upscaler | DLSS (`default`) |
| Mode upscaler | **performance** (rendu 960×540) |
| Sharpening | 0.8 |
| Frame generation | **2×** (générateur FSR) |
| Ray tracing | **reduced** (ombres RT coupées) |
| Budget textures | `default` (3 977 Mo, Series S) |
| Plafond | 60 |

Mesures relevées en jeu, cache chaud :

| Métrique | Valeur |
|---|---:|
| FPS réels (titre) | **16,4** |
| Images affichées | **~32** (2×) |
| ms/frame | 60,8 – 61,1 |
| Intervalle entre images | médiane 59,0 ms · p95 61,5 · p99 67,3 |
| Draws/frame | 8 882 |
| Frames perdues | **0** |
| GPU | 92–100 %, 94 W, 51 °C, ~1 960 MHz |
| VRAM | 10,3 – 10,7 / 12,3 Go |
| RAM du jeu | 12,5 Go |
| RAM libre système | 4,9 Go |
| Cache pipelines | 94 109 fichiers / 3,74 Go |

Variations observées dans la même session : 20 fps / 50,6 ms / 6 450 draws après la compilation (sans frame generation), 15 fps / 65,1 ms avec le mode ultra performance + 3×, 17 fps / 59,1 ms en ultra performance + 2×. Les scènes ne sont pas identiques : ce ne sont pas des mesures de benchmark contrôlées.

## Pourquoi ces réglages sur une 3060

- **DLSS Frame Generation n'existe pas sur RTX 30** (le runtime le confirme : `slIsFeatureSupported` = 6). Le frame generation passe donc par **FSR**, qui ne génère qu'une image sur deux → **2× maximum**. Le 3×/4× n'apporte rien ici.
- **performance (540p)** plutôt que **ultra performance (360p)** : image nettement plus propre sur l'eau et les reflets, et la VRAM redescend. L'ultra performance ne gagne pas de fps réels sur cette carte, qui est GPU-bound.
- **ray tracing `reduced`** : coupe les ombres ray-tracées (le poste le plus cher) sans toucher aux reflets ni à l'éclairage de l'eau.
- Le gain principal du build par rapport à VIctory n'est pas le framerate mais la **RAM** : ~12,5 Go au lieu de ~20–32 Go, ce qui supprime le mur du commit (32,7/48,6 Go au lieu de 45/51 Go).

## Installation

Le dossier `build/` de ce dépôt contient le **paquet complet** (binaires, DLL, scripts, licences), sans cache ni données. Il peut être copié tel quel, par exemple dans `D:\Gimzzy-Larp1`.

1. Copier `build/` vers `D:\Gimzzy-Larp1` (ou extraire `Gimzzy-Larp_3.zip`, canal windows-nvidia).
2. Lancer `configure.cmd` → indiquer le dossier du jeu (celui qui contient `game_scarlett_master.exe`).
3. Vérifier que `options.ini` est celui de `config-pc/options.ini` (c'est déjà celui du dossier `build/`).
4. Lancer `nvidia-profile.cmd` **en administrateur** (profil `cnf`, voir `config-pc/profil-nvidia.txt`).
5. Lancer `lancer-3060.cmd` (le chemin interne pointe vers `D:\Gimzzy-Larp1` ; l'adapter si besoin).
6. **Premier lancement** : laisser la compilation des pipelines aller au bout (~94 000 entrées, ~3,7 Go de cache). Les premières minutes sont lentes, ce n'est pas représentatif.
7. En jeu : **F10** pour vérifier upscaler/mode/frame generation, **F9** pour le panneau perf (fps, ms, VRAM, heaps).

Les sauvegardes et réglages du titre vivent dans `%APPDATA%\GimzzyLarp\data\<profil>\`. Le cache vit dans `D:\Gimzzy-Larp1\cache`.

## Limites et précautions

- **VRAM serrée** : 10,7 Go sur 12,3, avec ~1 Go libre dans les heaps. Ne pas passer en `graphics = ultra`, ne pas monter le stream budget.
- **16 fps réels** : le frame generation lisse l'image mais **n'améliore pas la réactivité**. Pour viser mieux, il faudra un build plus rapide, pas un réglage de plus.
- **Ne pas activer le MFG Unlocker 3×/4×** sur cette carte : coût VRAM et latence pour un gain visuel faible.
- Build dérivé de VIctory → **risque de retrait (DMCA)** à tout moment : garder le zip d'origine.
- **GPL-3.0-or-later** : attribution GIMZZY conservée. Ce dépôt contient les binaires mais **pas le zip source `gimzzy-larp-src`** ; pour toute redistribution publique, la source correspondante doit être ajoutée (voir `SOURCE-GPL.txt`).
- Aucune affiliation avec Rockstar, Take-Two, Microsoft, NVIDIA ou AMD.

## Rollback

foxhound v0.8.2 (cache chaud, 83 544 pipelines) : ~20 fps / 50,8 ms / 3 327 draws, RAM ~20 Go. Plus rapide en image brute, mais beaucoup plus gourmand en RAM et moins détaillé (deux fois moins de draws).

## Contenu

| Fichier | Rôle |
|---|---|
| `build/` | paquet larp GIMZZY 2.0.0 complet (sans cache ni données) |
| `config-pc/options.ini` | réglages lus au lancement (plafond, stream budget, RT, préchargement) |
| `config-pc/settings.ini` | réglages du titre/depuis F10 (upscaler, mode, frame generation) |
| `config-pc/lancer-3060.cmd` | lancement direct Series S + 1920×1080 |
| `config-pc/profil-nvidia.txt` | réglage du profil pilote NVIDIA |
| `docs/mesures-2026-12-06.md` | journal des mesures de la session |

> Le cache de pipelines (`cache/`, ~3,7 Go) et les sauvegardes ne sont **pas** versionnés : ils se reconstruisent au premier lancement.
