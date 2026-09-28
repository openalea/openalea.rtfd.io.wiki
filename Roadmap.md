# Roadmap

## Release of `openalea` packages

- Update CI:
  - [x] `conda-forge` now releases on Python 3.14
  - [x] This implies dropping Python 3.10 support
  - [x] update miniforge
  - [ ] New VSCode for Windows
  - [ ] Nouvelle convention pour OpenGL sous linux : 
    - `cdt` -> `opengl` : https://conda-forge.org/docs/maintainer/knowledge_base.html#core-dependency-tree-packages-cdts
    - https://conda-forge.org/docs/maintainer/knowledge_base.html#libgl


- New packages:
  - `cnw-grass`
  - `stat-tool`
  - `plantscan3d`
  - `vMappleT`
  - `archicrop` ?
  - `metafspm` ?
  

## Architecture
### Provide share packages between different models
#### **simulation**
- configuration, project, log, utils
#### biophysics or ecophysiology
- light
- photosynthesis
- C, N, W
- phenology
#### modularity and dynamical systems
- metafspm, solvers, central datastructure, plugins 
#### Plant geometry
- organ geometry such as leaf for cereals, legumes,tree
- monocot leaves vs dicot
- single vs compound leaves
- parametric models vs static

## Organization
### Working Groups per thematic
- several dev for each thematic
- Meeting during weekly coding sprint
- Method for collaborative dev

### OpenAlea governance
- Define an OpenAlea Board
- Write share documents (OAEP like PEP)
- Present package and document for OA community

