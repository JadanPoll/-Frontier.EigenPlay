# Visual programming for linear algebra — research landscape

Initial survey, 2026-12-04. Existing README: a Scratch-inspired module that lets high school students discover what matrices can do. Existing Scratch GUI pointer and design document remain untouched.

## 1. Research, working implementations and knowledge ecosystems

| Source | What to investigate |
|---|---|
| [Scratch Blocks](https://github.com/scratchfoundation/scratch-blocks) | Block editor and educational interaction precedent. |
| [Blockly](https://github.com/google/blockly) | Typed block composition and code generation. |
| [GeoScratch](https://github.com/liqinshen9/GeoScratch) | Direct precedent: block-based geometry and linear algebra with live Three.js scene. |
| [3Blue1Brown linear transformations](https://www.3blue1brown.com/lessons/linear-transformations/) | Geometry-first explanatory model. |
| [GeoGebra](https://www.geogebra.org/) | Interactive mathematical constructions. |
| [Papert, Mindstorms](https://mitpress.mit.edu/9781541675124/mindstorms/) | Constructionist learning; bibliographic direction. |

These are research entry points, not claims that every implementation has been inspected or reproduced. Pin versions and read primary sources before relying on specific results.

## 2. Investigation possibility landscape

| Territory | Generative question |
|---|---|
| Representation | Can a student make a grid rotate by dragging just two basis vectors, then recover the matrix from the result? |
| Composition | Why does rotating a sprite and then stretching it produce a different picture than stretching and then rotating it? |
| Rank | Can a student squash an entire plane onto a line and discover why the original points cannot be recovered? |
| Eigenvectors | Can repeated transformations make an arbitrary arrow converge toward a special direction, and when does this fail? |
| Applications | Could the same blocks let students build a camera, simple animation, image warp and least-squares fit without switching tools? |
| Learning | Does manipulating a transformation before seeing its numerical matrix improve transfer to a new problem a week later? |

## 3. First discriminating experiment

Build one browser scene with draggable basis vectors and three composable transform blocks. Compare a prediction-before-animation challenge with ordinary matrix entry; use a novel transformation task rather than self-reported enjoyment alone.

## 4. How to extend this research

Start from existing functioning implementations and concrete phenomena. Follow [Operational2](https://github.com/JadanPoll/FKEN.REA_CaseStudies/blob/main/Operational2.md), [Operational2B](https://github.com/JadanPoll/FKEN.REA_CaseStudies/blob/main/Operational2B.md) and [Operation2Bminor](https://github.com/JadanPoll/FKEN.REA_CaseStudies/blob/main/Operation2Bminor.md). Record evidence, assumptions, failed alternatives and reproducible artifacts. Questions should be recognizable as belonging to this project, non-obvious and curiosity-generating; do not turn the survey into a generic topic inventory. No experiments have been executed as part of this initial survey.
