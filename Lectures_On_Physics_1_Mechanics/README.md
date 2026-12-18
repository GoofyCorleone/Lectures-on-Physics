# Física 1: Mecánica

Apuntes de un primer curso de mecánica: historia, fundamentos de álgebra lineal y cálculo, cinemática y movimiento relativo, con ejemplos resueltos, ejercicios propuestos y figuras propias hechas en Inkscape.

| | |
|---|---|
| **Idioma** | Español |
| **Avance** | **≈ 40 % del curso** (100 % de lo ya estructurado) |
| **Extensión** | 209 páginas |
| **PDF compilado** | [`Lectures_on_Physics_1_Mechanics.pdf`](Lectures_on_Physics_1_Mechanics.pdf) |

## Avance

| Capítulo | Estado | Avance |
|---|:---:|---:|
| 1. Introducción | ✅ | 100 % |
| 2. Fundamentos matemáticos | ✅ | 100 % |
| 3. Cinemática | ✅ | 100 % |
| 4. Movimiento relativo | ✅ | 100 % |

✅ escrito · 🟡 parcial · ⬜ pendiente

El porcentaje cuenta los apartados finales (los que no tienen subapartados) que ya están en el archivo fuente: uno escrito vale 1, uno a medias 0,5 y uno vacío 0. Mide cuánto de la estructura planteada tiene texto, no la calidad ni la revisión. Cifras calculadas el 12 de diciembre de 2026.

El libro todavía no tiene creados los capítulos de dinámica y posteriores, así que el porcentaje de la tabla no representa el curso completo. La cifra de ≈ 40 % es una estimación que supone un curso de Física 1 de unos diez capítulos (los cuatro actuales más dinámica, trabajo y energía, momento lineal, rotación y cuerpo rígido, gravitación y oscilaciones), de los que hay cuatro escritos.

## Tabla de contenidos

<details>
<summary><b>1. Introducción</b></summary>

- *(sin secciones)*

</details>

<details>
<summary><b>2. Fundamentos matemáticos</b></summary>

- Fundamentos de álgebra lineal
  - Vectores
  - Matrices
  - Transformaciones lineales
  - Ejercicios propuestos
- Fundamentos de cálculo diferencial
  - Funciones
  - Derivadas ordinarias
  - Aplicaciones de las derivadas
  - Funciones vectoriales
  - Ejercicios propuestos
- Fundamentos de cálculo integral
  - La integral
  - La antiderivada
  - El teorema fundamental del cálculo
  - Integral de línea
  - Ejercicios propuestos

</details>

<details>
<summary><b>3. Cinemática</b></summary>

- Breve historia de la cinemática
- Nociones básicas: notación científica, sistemas de unidades y análisis dimensional
  - Notación científica
  - Sistemas de unidades
  - Análisis dimensional
- Principios cinemáticos de la mecánica
- Movimiento en una y dos dimensiones
  - Movimiento rectilíneo a velocidad constante
  - Movimiento rectilíneo con aceleración constante
  - Movimiento en dos dimensiones con aceleración constante
  - Cinemática del tiro parabólico
  - Ejercicios propuestos
- Movimiento curvilíneo
  - Sistemas de coordenadas tangenciales-normales
  - Sistemas de coordenadas polares
  - Sistema de coordenadas esféricas
  - Movimiento circular uniforme
  - Movimiento circular uniformemente acelerado
- Ejercicios propuestos

</details>

<details>
<summary><b>4. Movimiento relativo</b></summary>

- Breve historia del movimiento relativo
- Movimiento relativo en una dimensión
- Movimiento relativo en dos y tres dimensiones
- Las transformaciones de Galileo
  - Transformaciones de Galileo traslacionales
  - Observadores acelerados
  - Transformaciones de Galileo rotacionales
  - El grupo de Galileo
- Las transformaciones de Lorentz
  - Transformaciones de Lorentz traslacionales
  - Dilatación del tiempo y contracción de la longitud
  - Significado geométrico del boost
  - Transformaciones de Lorentz en tres dimensiones
  - Transformaciones de Lorentz rotacionales
  - El grupo de Lorentz
  - Línea del mundo: trayectorias en el espacio-tiempo
- Ejercicios propuestos

</details>

## Pendientes y detalles conocidos

- Por escribir: dinámica y los capítulos siguientes.
- El capítulo 4 está terminado, con 20 ejercicios propuestos sin soluciones.

## Compilación

Se necesita una distribución LaTeX (TeX Live o MacTeX) con `latexmk`. Desde la raíz del repositorio:

```bash
cd Lectures_On_Physics_1_Mechanics
latexmk -pdf -outdir=out main.tex
cp out/main.pdf Lectures_on_Physics_1_Mechanics.pdf
```

## Información técnica

- **Clase:** `book`, 11 pt, carta, a doble cara
- **Paquetes principales:** `amsmath`, `amssymb`, `mathrsfs`, `graphicx`, `hyperref`, `natbib`, `braket`, `titlesec`, `epigraph`, `chapterbib`, `tcolorbox`, `cleveref`, `babel` (español)
- **Bibliografía:** `referencias.bib`, 121 entradas, estilo `apalike`
- **Figuras incluidas:** 65
- **Entornos propios:** `myDef`, `myteo`, `ejemplo`, `ejercicios`, `principio`, `ley`

## Estructura de la carpeta

```
main.tex           documento raíz
Capitulo N/        capN.tex y sus figuras en PDF
Figures/           logos de la portada
Figuras svg/       fuentes editables de Inkscape
referencias.bib    bibliografía
out/               archivos de compilación
```

[Volver al repositorio](../README.md)
