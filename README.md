# Información del sujeto y reconocimiento de agarres funcionales en representaciones de sEMG para usuarios no vistos

Código, resultados y manuscrito de un estudio que compara una red convolucional 1D con seis líneas base de características clásicas para reconocer los **23 agarres funcionales de NinaPro DB2 (Ejercicio C)** en personas que no participaron en el entrenamiento. Todo se evalúa con **validación dejando un sujeto fuera (LOSO)** sobre los 40 sujetos.

La pregunta no es solo qué tan bien se reconoce el agarre en un usuario nuevo. También se mide **cuánta información de la persona conserva la representación** y cuánto de la exactitud que se logra dentro de cada persona se conserva al pasar a otra.

> Proyecto de pregrado, Universidad de Antioquia (Medellín, Colombia).

---

## Resultados principales

| Medida (40 sujetos, LOSO) | Red (codificador) | Características clásicas |
|---|---|---|
| Exactitud kNN entre sujetos, por ventana de 200 ms | **24.0 %** | 18.4 % (mejor línea base, B4) |
| Exactitud kNN, ventana suavizada (N = 12) | **37.0 %** | 23.9 % (B3) |
| Exactitud kNN, por repetición | **46.1 %** | 29.8 % (B3) |
| Mismo clasificador lineal (LDA) sobre ambas | 25.9 % | 23.2 % (B4) |
| Sonda de identidad del sujeto (azar: 2.6 %) | **27.5 %** | 80.3 % (sin proyectar); 46–50 % (proyección LDA) |
| Exactitud kNN dentro del sujeto | 48.6 % | **63.0 %** |

El azar para 23 agarres es 4.3 %.

- La red supera a la mejor línea base en 5.6 puntos (IC 95 %: 4.6–6.7; 39 de 40 sujetos). Con el mismo clasificador lineal sobre las dos representaciones, la diferencia baja a 2.7 puntos. Buena parte de la ventaja viene de la supervisión con varios sujetos.
- La ventaja se mantiene en los 30 sujetos que no participaron en la elección del modelo.
- La red tiene mucha menos información del sujeto que las características, pero **no es invariante**: la sonda queda unas diez veces por encima del azar. Además, separa peor los agarres dentro de cada persona.
- En la ablación sobre 10 sujetos, la entropía cruzada superó a una pérdida contrastiva supervisada (SupCon) cuyos positivos son el mismo agarre hecho por otro sujeto. Los componentes pensados para la invarianza (positivos en otro sujeto, lotes por sujeto, EA) redujeron la información del sujeto sin cambiar la exactitud.
- Las confusiones que se repiten entre sujetos ocurren entre agarres de postura parecida. Las características clásicas confunden en buena parte los mismos pares.

---

## Estructura del repositorio

```
.
├── README.md
├── requirements.txt
├── articulo/                      Manuscrito en LaTeX (plantilla arxiv) y figuras
│   ├── articulo_emg.tex
│   └── images/
├── notebooks/                     Pipeline del artículo, en orden de ejecución
│   ├── 00-modelo-final-entropia-cruzada.ipynb
│   ├── 01-lineas-base.ipynb
│   ├── 02-ablaciones.ipynb
│   ├── 03-prueba-barajado.ipynb
│   ├── 04-informacion-sujeto-y-confusiones.ipynb
│   └── anteriores/                Versiones previas (sin salidas), como referencia
│       ├── 05-supcon-entre-sujetos.ipynb
│       ├── 06-prueba-base-nueva.ipynb
│       └── 07-validacion-por-sujeto.ipynb
└── resultados/
    └── ablaciones/                Métricas LOSO de cada variante (config.json + CSV)
```

Los notebooks principales se dejaron **con sus salidas**, así que se pueden leer en GitHub sin volver a correrlos.

---

## Datos

Los datos **no están en el repositorio**. Hay que descargarlos de la página oficial de NinaPro: <https://ninapro.hevs.ch/>. Su uso está sujeto a las condiciones de esa página.

- Base: **NinaPro DB2**, 40 sujetos sanos, archivos `S<n>_E2_A1.mat`. En DB2 el Ejercicio C está en `E2`.
- Se usan los 8 electrodos del anillo, la señal `emg`, las etiquetas `restimulus` (agarres con ID 18–40) y `rerepetition`.
- Los notebooks buscan los `.mat` de forma recursiva bajo `DATA_DIR`. Cambia esa variable en la celda de configuración si no corres en Kaggle.

> El código puede unir otras bases (DB1, DB4, DB5, DB7) con la variable `DATABASES`, pero el artículo usa solo DB2.

---

## Pipeline

| Paso | Detalle |
|---|---|
| Filtrado y remuestreo | Butterworth pasa-banda de orden 4 y remuestreo anti-alias (`resample_poly`) |
| Segmentación | Ventanas de 200 ms con paso de 100 ms, dentro de cada repetición |
| Filtro de actividad | Envolvente normalizada por el reposo del sujeto; umbral = mediana + 2·MAD del reposo. Conserva 185 834 de 227 325 ventanas |
| Normalización | z-score por sujeto y alineamiento euclidiano (EA, *shrinkage* 0.1). Los estadísticos del sujeto de prueba se estiman **sin etiquetas** sobre su propia sesión (transductivo) |
| Codificador | CNN 1D (291 584 parámetros) → embedding de 128 dimensiones, con una cabeza lineal de 23 clases y entropía cruzada |
| Entrenamiento | Lotes por sujeto (8 sujetos × 23 agarres × 4 ventanas = 736), aumento de datos antes del EA, AdamW (lr 10⁻³, *weight decay* 10⁻⁴), decaimiento coseno, 125 épocas × 100 pasos, semilla 42 |
| Evaluación | LOSO con 40 pliegues: kNN coseno (k = 15 en ventanas, k = 5 en repeticiones), centroide, margen, ARI, sonda de sujeto, índice de invarianza, RSA, razón de transferencia y pares de confusión |
| Estadística | Bootstrap sobre sujetos (10 000 remuestreos, IC 95 %), Wilcoxon, corrección de Holm, r biserial de rangos |

### Líneas base

| ID | Representación |
|---|---|
| B0 | 64 características (8 por canal), Yeo-Johnson + z-score por sujeto, distancia euclidiana |
| B1 | B0 con distancia coseno |
| B2 | B0 calculada después del EA |
| B3 | B2 + LDA (22 dimensiones) |
| B4 | Características de Hudgins + VAR + MNF (48), después del EA, + LDA |
| B5 | Espacio tangente riemanniano con recentrado por sujeto + LDA |

---

## Cómo reproducir

Los notebooks se escribieron para **Kaggle**. Las rutas por defecto apuntan a `/kaggle/input/...` y se cambian en la primera celda de configuración de cada uno.

| Orden | Notebook | Qué hace | GPU | Entrada | Salida |
|---|---|---|---|---|---|
| 00 | `00-modelo-final-entropia-cruzada` | Entrena el codificador en los 40 pliegues LOSO, calcula las métricas y guarda los embeddings | Sí (probado con 2 × T4) | `.mat` de DB2 | `fold_S*.npz`, `loso_metrics.csv`, figuras, `final/` |
| 01 | `01-lineas-base` | Calcula B0–B5, las compara con el codificador y corre la sonda sobre LDA y la comprobación en los 30 sujetos que no entraron en la ablación | No | `.mat` + carpeta de `fold_S*.npz` del notebook 00 (`MODEL_DIR_NAME`) | `outputs/15_lineas_base_ce` |
| 02 | `02-ablaciones` | Una corrida por variante (`ABLATION = "A0b"`, `"A1"`, `"A2b"`, …) sobre 10 sujetos fijos (S2, S6, …, S38) | Sí | `.mat` | `outputs/16_ablacion_<ID>` |
| 03 | `03-prueba-barajado` | Combinación de ventanas contiguas frente a no contiguas | No | `fold_S*.npz` del notebook 00 | `prueba_barajado/` |
| 04 | `04-informacion-sujeto-y-confusiones` | Índice de invarianza, RSA, dentro frente a entre sujetos, confusiones, dendrograma y categorías de Feix | No | `fold_S*.npz` del notebook 00 | figuras y CSV |

### Numeración anterior

Durante el proyecto los notebooks tenían otra numeración, y el texto interno de los notebooks y los nombres de las carpetas de salida (`11b_db2_…`, `outputs/15_lineas_base_ce`, `outputs/16_ablacion_<ID>`) la conservan:

| Repositorio | Durante el proyecto |
|---|---|
| 00 | 11c |
| 01 | 15 (versión `-ce`) |
| 02 | 16 |
| 03 | 14 (prueba de barajado, versión `-ce`) |
| 04 | 18 |
| 05 | 11b (SupCon) |
| 06 | 13 |
| 07 | 14 (validación por sujeto del 11b) |

`RESUME_LOSO = True` reutiliza los pliegues ya terminados. Si Kaggle corta la sesión, al volver a correr se sigue donde iba.

### Sobre las ablaciones

En `resultados/ablaciones/` está la salida de cada corrida, y su `config.json` dice exactamente qué se cambió.

- **Variantes de un solo factor sobre A0b**: `A0b` (referencia SupCon), `A1`, `A2b`, `A3b` y `A4b`. Son las que se reportan como tales en el artículo.
- **Secuencia acumulada**: `A2`, `A3`, `A4`, `A5` y `A6` arrastraron cambios de las corridas anteriores, porque se ejecutaron en el mismo kernel antes de corregir el notebook. Por eso no son de un solo factor. El artículo reporta `A4`, `A5` y `A6` solo como secuencia acumulada; `A2` y `A3` no se usan.
- El notebook `02-ablaciones.ipynb` del repositorio ya trae la corrección: restablece la configuración base antes de cada corrida y comprueba que los datos sean los mismos.

### Entorno local

```bash
python -m venv .venv
source .venv/bin/activate          # en Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

---

## Manuscrito

`articulo/articulo_emg.tex` usa la plantilla `arxiv.sty` (no incluida), `natbib` con estilo autor-año y `babel` en español. Las figuras están en `articulo/images/`. Para compilar:

```bash
cd articulo
pdflatex articulo_emg.tex && pdflatex articulo_emg.tex
```

---

## Subir este proyecto a GitHub

**Opción A: desde la página de GitHub y la terminal**

1. En <https://github.com/new>, crea un repositorio vacío, por ejemplo `emg-agarres-loso`, **sin** README, `.gitignore` ni licencia (ya vienen aquí).
2. En la terminal, dentro de esta carpeta:

```bash
git init
git add .
git commit -m "Código, resultados y manuscrito del estudio de agarres con sEMG"
git branch -M main
git remote add origin https://github.com/<tu-usuario>/emg-agarres-loso.git
git push -u origin main
```

**Opción B: con GitHub CLI (`gh`)**

```bash
gh auth login
git init && git add . && git commit -m "Código, resultados y manuscrito del estudio de agarres con sEMG"
gh repo create emg-agarres-loso --public --source=. --remote=origin --push
```

Después de subirlo:
- Pon la URL del repositorio en la sección «Disponibilidad» del artículo.
- Agrega una licencia desde GitHub (*Add file → Create new file → `LICENSE`* → *Choose a license template*). MIT es la opción habitual para código académico.
- Si el repositorio es público, revisa antes que los notebooks no tengan rutas o datos personales que no quieras mostrar.

---

## Cita

Si usas este código, cita el artículo (referencia por completar cuando se publique) y la base de datos:

> Atzori, M., Gijsberts, A., Castellini, C., Caputo, B., Hager, A.-G. M., Elsig, S., Giatsidis, G., Bassetto, F., y Müller, H. (2014). Electromyography data for non-invasive naturally-controlled robotic hand prostheses. *Scientific Data, 1*, 140053. https://doi.org/10.1038/sdata.2014.53

## Agradecimientos

Laboratorio de Sistemas de Información Inteligentes (In2Lab) y Grupo de Investigación en Bioinstrumentación e Ingeniería Clínica (GIBIC), Universidad de Antioquia.
