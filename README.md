# Práctica 5 – Optimización de escenas para Realidad Virtual

**Autor:** César Oliva Torres
**Motor:** Unreal Engine 5 + Meta XR Plugin

## Entorno de FAB utilizado

- **Nombre:** Coffee Shop Environment (Leartes Studios)
- **Enlace:** https://fab.com/s/0673d885a064
- **Mapa de trabajo:** `Content/RestaurantScene/Maps/MapaOptimizacion` (copia del mapa `Showcase` del pack con el pawn VR de la plantilla)

## Ramas del repositorio

| Rama | Contenido |
|---|---|
| `escena-inicial` | Entorno integrado en el proyecto VR, **sin optimizar** |
| `main` | Escena optimizada, con un commit por técnica |

Commits en `main`: `Iluminación bakeada` → `Texturas reducidas` → `Reducción de draw calls` → `LODs configurados`.

## Métricas antes / después

Medido en **VR Preview** (Meta XR Simulator, 1680×1760 por ojo) desde el mismo **Player Start**, sin mover la vista y en la misma sesión: la rama `escena-inicial` para el "antes" y `main` para el "después". Tiempos con `stat fps` y `stat unit`; draw calls y triángulos con `stat rhi`.

| Métrica | Antes | Después | Mejora |
|---|---|---|---|
| FPS | 46,52 | **61,76** | **+33 %** |
| Tiempo de fotograma (Frame) | 22,31 ms | **14,51 ms** | **−35 %** |
| CPU (Game thread) | 22,87 ms | 15,80 ms | −31 % |
| GPU | 12,17 ms | **7,12 ms** | **−41 %** |
| Draw calls | 948 | **515** | **−46 %** |
| Triángulos | 720,8 K | **194,7 K** | **−73 %** |
| Memoria de texturas del entorno* | 112,7 MB | **41,2 MB** | **−63 %** |
| Actores en el nivel | 422 | ~100 | −76 % |

\* Total *Fully Loaded Memory* de **Tools › Audit › Statistics › Texture Stats**. No uso *Texture 2D Memory* de `stat rhi` (168,9 MB → 174,6 MB) porque esa cifra incluye también los lightmaps que genera el bakeo y los render targets del motor, así que no refleja solo las texturas del entorno. Que suba un poco es lo esperable al pasar de luz dinámica a luz precalculada.

**Nota:** con la escena optimizada, la GPU tarda 7,12 ms, muy por debajo del presupuesto de 11,1 ms a 90 Hz. El fotograma lo limita ahora el *Game thread* (~15,8 ms), que en VR Preview incluye la sobrecarga del propio editor y la sincronización con el simulador. En una build fuera del editor ese margen sería mayor.

## Capturas (mismo punto de vista)

Comparación visual desde la misma cámara del editor en las dos ramas. En la de antes se ve el aviso del motor por las luces *Movable* con sombras solapadas, que desaparece al bakear. Las métricas de la tabla son las de VR Preview, no las del contador de esta vista.

| Antes | Después |
|---|---|
| ![Antes](Capturas/antes.png) | ![Después](Capturas/despues.png) |

### Métricas

| | `stat fps` | `stat unit` | `stat rhi` |
|---|---|---|---|
| **Antes** | ![](Capturas/stats_antes_fps.png) | ![](Capturas/stats_antes_unit.png) | ![](Capturas/stats_antes_rhi.png) |
| **Después** | ![](Capturas/stats_despues_fps.png) | ![](Capturas/stats_despues_unit.png) | ![](Capturas/stats_despues_rhi.png) |

### LODs (Level of Detail Coloration)

![LODs](Capturas/lods.png)

## 1. Iluminación bakeada

- **Project Settings › Rendering:** Dynamic Global Illumination Method y Reflection Method en **None** (Lumen desactivado), Shadow Map Method en **Shadow Maps** (sin Virtual Shadow Maps) y **Allow Static Lighting** activado. Además desactivé **Generate Mesh Distance Fields**, que solo usaba Lumen y ocupaba memoria sin aportar nada. Estos ajustes estaban bloqueados en el editor, así que los cambié directamente en `Config/DefaultEngine.ini`.
- **PostProcessVolume:** comprobado que no fuerza Lumen en GI ni en reflejos.
- **Luces:** todas (13 focos, puntuales, rectangulares, SkyLight y direccional) en **Static**. No usé Stationary porque la escena tenía más de 4 luces con sombras solapadas, y Stationary no admite ese caso (el motor ya mostraba el aviso *Too many overlapping shadowed movable lights*).
- **Mallas** en Static para que reciban lightmaps.
- **Lightmass Importance Volume:** revisado el que traía el pack para que cubra solo el interior jugable de la cafetería. Se mantiene el **Lightmass Portal** de la ventana.
- **Resolución de lightmaps** revisada con el modo **Lightmap Density**: casi todo en verde. Bajé los props pequeños que salían en rojo: botellas y cables a **16**, lámpara de techo a **32** (con *Min Lightmap Resolution* 64 para corregir un *overlapping UVs*) y carrito a **128** (mismo motivo).
- **Bakeo:** primero en Preview para comprobar y después en **Production**, sin errores en *Lighting Results*.

## 2. Texturas

Revisadas con **Texture Stats** ordenando por memoria. Las compresiones ya eran correctas (BC5/Normalmap para normales, DXT1 para color y máscaras) y todas las dimensiones son potencia de dos, así que el trabajo fue ajustar la **Maximum Texture Size** según la importancia de cada objeto:

| Texturas | Uso | Resolución |
|---|---|---|
| `HDRI_Cloud` | Cielo visto por las ventanas | 2048 Float RGBA → **1024 BC6H** (21,9 MB → 0,7 MB) |
| `T_EpoxyFlooring` B/N, `T_BoothChairsTables` B/N | Suelo, sofás y mesas (lo más cercano) | **2048** (sin cambios) |
| ORM de suelo y mobiliario, `T_PeeledPaintWall` (techo), `T_ACCables_Trim`, `T_Props_SubstancePainter`, `T_DirtMasks`, `T_PropDecals`, `T_WoodTrim` | Techo, conductos, props, máscaras y molduras | **1024** |
| `T_Kprops`, `T_PlantPot` | Props pequeños de cocina y macetas | **512** |

Resultado: **112,7 MB → 41,2 MB**. Comprobado desde el punto de vista VR que no se nota la diferencia.

## 3. Reducción de draw calls

Con **Tools › Merge Actors**:

- **Instancias (modo Batch → Hierarchical Instanced Static Mesh):** sofás, sillas y mesas; botellas de vino; servilleteros, saleros y pimenteros; lámparas de techo; platos; estanterías, pizarras y cuadros; y el resto de props de mesa (cubiertos, macetas, números de mesa…). Cada grupo pasa de decenas de actores sueltos a unos pocos componentes instanciados. Usé HISM para que el motor pueda descartar por grupos las instancias que no se ven.
- **Fusión (modo Merge):** los 56 elementos del techo (conductos de ventilación, soportes y cables), que siempre se ven juntos, se fusionaron en `SM_Techo_Conductos` (lightmap de 512). Las piezas que comparten material se agrupan en la misma sección, así que se reducen también las ranuras de material.
- **Criterio:** no he fusionado toda la escena, para no perder el descarte de lo que no se ve. Las paredes no se instancian porque tienen colores de vértice pintados y el Batch los perdería. Los Blueprints (`BP_Cablespline`, `PF_UtilityCart`), el cielo y los *LightBlockers* se dejaron intactos.
- Después se volvió a bakear la iluminación para generar los lightmaps de las mallas nuevas.

Resultado: **948 → 515 draw calls** (`stat rhi`) y de **422 a ~100 actores**.

## 4. LODs

- **Nanite:** comprobado que ninguna malla del entorno lo tiene activado (Property Matrix y *Nanite Visualization › Mask*).
- **LOD Group** asignado a las mallas con más triángulos totales (triángulos × número de copias, según *Primitive Stats*):
  - **LargeProp:** `SM_Chair`, `SM_Booth`, `SM_Table`, `SM_UtilityCart`, `SM_Techo_Conductos`.
  - **SmallProp:** `SM_CeilingLamp`, `SM_NapkinDispenser`, `SM_PlantPot`, `SM_Plate`, `SM_Plate2`, `SM_Shaker_Salt`, `SM_Shaker_Pepper`, `SM_Winebottle_1/2/3`.
- Comprobado con **Level of Detail Coloration › Mesh LODs**: lo cercano se mantiene en LOD0 y las mesas y sillas del fondo pasan a LOD1/LOD2 sin que se note el cambio.

## Técnica con más impacto

La **iluminación bakeada**. La escena original tenía 13 focos *Movable* con sombras dinámicas, además de Lumen y Virtual Shadow Maps. Eso obligaba a recalcular la luz y a volver a dibujar la geometría para las sombras en cada fotograma y en cada ojo. Al pasar todo a lightmaps desapareció la mayor parte de ese trabajo, y por eso la GPU baja de 12,2 a 7,1 ms y los triángulos dibujados caen un 73 %.

La **reducción de draw calls** fue la segunda en importancia, porque redujo a la mitad el trabajo de CPU de enviar objetos a la GPU. Esto es especialmente importante en VR, donde todo se dibuja dos veces.
