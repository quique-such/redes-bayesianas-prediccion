# Predicción académica con redes bayesianas

[![Tecnologías](https://skillicons.dev/icons?i=py)](https://skillicons.dev)

Modelo probabilístico que predice la nota de un examen a partir de los hábitos del estudiante: horas de estudio, sueño, asistencia y notas previas.

<p><img src="docs/red-experta.jpg" width="49%" alt="Red diseñada a mano"> <img src="docs/red-aprendida.jpg" width="49%" alt="Red aprendida con Hill-Climbing"></p>

## Qué hace

- Construye una red diseñada a mano con criterio experto y otra aprendida de los datos con Hill-Climbing.
- Compara ambas estructuras y cómo responden a la inferencia.
- Hace consultas probabilísticas y un análisis de sensibilidad para ver qué variables pesan más.

## Resultados

El dataset tiene 200 estudiantes. Para la red, cada hábito se divide en terciles (bajo, medio y alto) y la nota del examen en suspenso (menos de 50), aprobado y sobresaliente (80 o más). El 71 % aprueba, el 19 % saca sobresaliente y el 10 % suspende.

**Red experta frente a red aprendida.** Las dos estructuras están en las imágenes de arriba. Según el BIC, la red diseñada a mano encaja mejor con los datos que la que encuentra Hill-Climbing, que es más densa: −1421 frente a −1528 (cuanto más alto, mejor).

**Qué pesa más para sacar un sobresaliente.** Con la red experta, la probabilidad de sobresaliente cambia así según el nivel de cada hábito:

| Hábito | Nivel bajo | Nivel medio | Nivel alto |
|---|---|---|---|
| Horas de estudio | 2 % | 13 % | 40 % |
| Notas previas | 7 % | 13 % | 35 % |
| Asistencia | 16 % | 13 % | 28 % |
| Horas de sueño | 12 % | 22 % | 23 % |

Lo curioso es la asistencia: con una asistencia media sale menos sobresaliente que con una baja.

![Cuánto cambia la probabilidad de sobresaliente con cada hábito](docs/sensibilidad.jpg)

## Cómo ejecutarlo

```bash
pip install pgmpy pandas numpy matplotlib networkx seaborn jupyter
jupyter notebook FAIKR_M3_PROJECT_EnriqueSuch_DavidValls.ipynb
```

## Contenido

| Fichero | Qué es |
|---|---|
| `FAIKR_M3_PROJECT_EnriqueSuch_DavidValls.ipynb` | Notebook con todo el desarrollo |
| `REPORT_FAIKR_M3_PROJECT_EnriqueSuch_DavidValls.pdf` | Informe del proyecto |
| `Bayesian Network.pptx` | Presentación |
| `student_exam_scores.csv` | Dataset |
| `docs/` | Imágenes del README, sacadas de las salidas del notebook. Si se vuelve a ejecutar, cambian las cifras y hay que rehacerlas |

---

Proyecto en pareja de la asignatura FAIKR del Máster en Inteligencia Artificial, Università di Bologna (Erasmus+). Forma parte de mi [portfolio](https://quique-such.github.io/portafolio/).
