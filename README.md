# SS-TP2: Juego de la vida en 2D y 3D

Trabajo práctico 2 de Simulación de Sistemas (ITBA, primer cuatrimestre de 2021).

Autómata celular del juego de la vida en 2D y 3D con reglas configurables (cantidad de vecinos vivos para que una
celda viva siga viva y para que una muerta nazca). En cada paso se registran la cantidad de celdas vivas y la distancia
máxima de una celda viva al centro. Incluye un generador de experimentos que varía el porcentaje inicial de celdas
vivas. La consigna está en `TP2_Enunciado(2).pdf`.

Autores (según el historial de git): Agustín Roca ([@AgustinRoca](https://github.com/AgustinRoca)) y
[@gbarbieripederiva](https://github.com/gbarbieripederiva). El repositorio original es
[JulianNeuss/2021-SDS-TP2](https://github.com/JulianNeuss/2021-SDS-TP2).

**Estado:** trabajo práctico terminado, no se mantiene. En 2026 se corrigieron los porcentajes iniciales de
`ExperimentGenerator` (en 2D se repetía el 100% y se ignoraba `minPercentageAlive`), así que los resultados no
coinciden exactamente con los entregados en 2021.

## Requisitos

- JDK (probado con Temurin 17)
- GNU Make y bash
- Python 3.10 o superior para los gráficos (dependencias fijadas en `requirements.txt`)
- ffmpeg, solo para guardar las animaciones en `.avi`

## Compilar y correr

Los programas Java leen y escriben en `./data`, así que se corren desde la raíz del repo.

```bash
make compile
make GenerateInitialFile dimension=2D rows=60 columns=60 initialRows=20 initialColumns=20 percentageAlive=0.75
make SimulationApp maxIterations=100 aroundAlive=2,3 aroundDead=3
```

`GenerateInitialFile` escribe `data/initialSetup.txt` (en 3D también acepta `depths` e `initialDepths`; la dimensión
por defecto es 3D). `SimulationApp` lo lee y escribe cada paso en `data/output.txt`. Con `endOnTouchBorder=true`
(por defecto) la simulación termina cuando una celda viva toca el borde.

Experimentos:

```bash
make ExperimentGenerator dimension=2D numberOfRuns=100 percentageQty=8 aroundAlive=2,3 aroundDead=3
```

Escribe `data/test.txt` con el promedio y el desvío de celdas vivas y distancia máxima por paso, para cada porcentaje
inicial: `percentageQty` valores equiespaciados después de `minPercentageAlive` (por defecto 0), hasta
`maxPercentageAlive` (por defecto 1).

## Visualización

```bash
visualization/installMatplot.sh   # crea visualization/.env con las dependencias
make visualizer                   # anima data/output.txt y la guarda en visualization/animations
```

`visualizer.py` acepta `--output-file-path`, `--save-video true|false`, `--animations-path` y `--filename`.

Gráficos de los experimentos (desde la carpeta `graph`, con el entorno activado):

```bash
cd graph
python graph.py         # lee ../data/test.txt
python outputGraph.py   # compara los resultados guardados en graph/testResults/selected/3D
```

## Estructura

| Carpeta | Contenido |
| --- | --- |
| `src/main/java/simulation` | Reglas, autómata 2D y 3D, generadores, parser y experimentos |
| `visualization` | Animación de una simulación en matplotlib |
| `graph` | Gráficos de los experimentos |
| `graph/testResults` | Resultados de experimentos ya corridos; el nombre de archivo es la regla (`vivas_nacen.txt`) |

## Licencia

[MIT](LICENSE)
