# isquemica-fevi-fenogrupos

Fenotipado no supervisado de variables ecocardiográficas basales para identificar qué pacientes con cardiopatía isquémica y FEVI <50 % mejoran la fracción de eyección a 6–12 meses de terapia médica fundacional.

> **Proyecto teórico.** Este repositorio se creó como actividad de la Maestría en Bioinformática (UNIR México). No contiene datos de pacientes reales.

---

## Contexto

La etiología isquémica es uno de los factores asociados a menor probabilidad de mejoría de la FEVI en insuficiencia cardiaca con FEVI reducida. Aun así, una parte de estos pacientes mejora con tratamiento. El proyecto busca caracterizar, con variables ecocardiográficas obtenidas de forma rutinaria, qué fenotipos tienen más probabilidad de mejorar.

## Pregunta de investigación

En pacientes con antecedente de cardiopatía isquémica (infarto agudo de miocardio o síndrome coronario crónico) e insuficiencia cardiaca con FEVI reducida, ¿existen fenogrupos ecocardiográficos basales que se asocien con mejoría de la FEVI en el ecocardiograma de control a 6–12 meses de terapia médica fundacional?

## Objetivos

1. Identificar fenogrupos mediante agrupamiento no supervisado de variables ecocardiográficas basales.
2. Comparar la proporción de pacientes con FEVI mejorada entre fenogrupos.
3. Evaluar si el fenogrupo aporta información adicional a los predictores clínicos conocidos.

## Diseño

| Elemento | Definición | Fuente |
|---|---|---|
| Población | Cardiopatía isquémica (IAM o SCC previo) con IC y FEVI <50 % | ESC 2026 (ICFEr: FEVI <50 %) |
| Exposición | Terapia médica fundacional (FMT): betabloqueador, IECA/ARNI/ARA, ARM e iSGLT2 | ESC 2026 |
| Desenlace principal | FEVI mejorada: aumento absoluto ≥10 puntos y FEVI de control >40 % | ESC 2026; Segunda Definición Universal de IC 2026 |
| Desenlace secundario | Cambio continuo de FEVI (puntos porcentuales) | — |
| Seguimiento | Ecocardiograma de control a 6–12 meses | — |

**Covariables del modelo de desenlace** (no se usan en el agrupamiento):

- Intensidad de FMT: número de pilares y si es FMT óptima (dosis máximas toleradas).
- Revascularización entre ambos ecocardiogramas.
- Terapia intervencionista dirigida por guías (GDIT) entre ambos estudios, por ejemplo terapia de resincronización.
- FEVI basal y tiempo desde el evento coronario.

Mortalidad, hospitalizaciones y reingresos quedan fuera del alcance de este proyecto.

## Métodos (plan)

1. Preprocesamiento: estandarización de variables e imputación de datos faltantes.
2. Reducción de dimensionalidad: PCA / UMAP.
3. Agrupamiento: k-means y modelos de mezcla gaussiana. El número de grupos se elige con silhouette y BIC, y la estabilidad se evalúa por bootstrap.
4. Desenlace: comparación de la proporción de FEVI mejorada por fenogrupo y regresión logística ajustada por covariables.

Los fenogrupos se construyen únicamente con variables del ecocardiograma basal. El desenlace y los tratamientos posteriores no entran al agrupamiento.

## Origen de los datos: generador de reportes ecocardiográficos

Las variables provienen de un generador de reportes de ecocardiograma transtorácico en HTML, desarrollado originalmente para **incrementar la velocidad de elaboración de los reportes** en la práctica clínica. El usuario captura las mediciones y la herramienta calcula índices y genera las conclusiones según guías vigentes (ASE 2025 para función diastólica; ESC/EACTS 2025 para valvulopatías).

Como cada estudio se captura en campos estructurados, la misma herramienta **puede servir para generar bases de datos**. Exportar cada estudio como registro estructurado (JSON/CSV) permitiría construir cohortes para análisis como el de este proyecto.

Variables de interés para el fenotipo isquémico: DDVI, volúmenes indexados (VFDi, VFSi), índice de masa VI, grosor parietal relativo, FEVI, strain global longitudinal, índice de motilidad parietal (17 segmentos), número de segmentos acinéticos/discinéticos, aneurisma, E/e′, volumen indexado de AI, strain de reservorio de AI, TAPSE, PSAP, TAPSE/PSAP e insuficiencia mitral secundaria.

## Estructura del repositorio

```
data/raw/         # vacía; nunca se suben datos de pacientes
data/synthetic/   # cohorte simulada
docs/             # protocolo y diccionario de variables
src/              # scripts del análisis
notebooks/        # análisis reproducible
results/          # figuras y tablas
```

## Limitaciones

- Sin grupo control: el diseño identifica quién mejora con FMT, no estima el efecto causal de la FMT por fenogrupo.
- Variabilidad intra e interobservador en la medición de la FEVI.
- La viabilidad miocárdica no siempre está disponible.

## Referencias

- Køber L, Adamo M, et al. 2026 ESC Guidelines for the management of heart failure. *Eur Heart J*. 2026;47:5346–5457. doi:10.1093/eurheartj/ehag100
- Walsh MN, Køber L, et al. AHA/ACC/ESC/WHF Expert Consensus Document: Second Universal Definition of Heart Failure (2026). *Circulation*. 2026;154:e279–e293. doi:10.1161/CIR.0000000000001455
- Cikes M, Sanchez-Martinez S, et al. Machine learning-based phenogrouping in heart failure to identify responders to cardiac resynchronization therapy. *Eur J Heart Fail*. 2019;21:74–85. doi:10.1002/ejhf.1333

## Licencia

MIT. Ver [LICENSE](LICENSE).

## Autor

Dr. Josué Isaac Andrés Cervantes Angulo — Cardiología Clínica
