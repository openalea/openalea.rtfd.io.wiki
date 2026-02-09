OpenAlea organization is proud to announce the release 2025 of OpenAlea platform. In this 1st phase of release the following packages have been released:

**FSPM formalism and data structure**
  - openalea.plantgl: 3D Plant Geometric Library 
  - openalea.lpy: L-System Plant Simulation Environment 
  - openalea.mtg: Multiscale Tree Graph datastructure and algorithms 
  - openalea.rsml: Data format for Root System, compatible with MTG 

**Software Platform and Scientific Workflow System **
  - openalea.core: Main Component software formalisms and implementation 
  - openalea.visualea: Visual Programming Environment
  - openalea.grapheditor: Generic Graph Edition, interaction and Visualisation with OpenAlea/VisuAlea 
  - openalea.scipack: Scientific Python Stack for VisuAlea 
  - openalea.oalab: Make your application reusable!
  - openalea.widgets: Jupyter Widgets for MTG, PlantGL, and LPy 

**Light Interception & Ecophysiology**
  - openalea.caribu: Light Intercetion by Plants
  - openalea.ratp: Radiation, Absorption, Transpiration, and Photosynthesis
  - openalea.spice: Fast Path Tracer for Light Interception
  - openalea.astk: Sky luminance and sky sources from Weather data 

**FunctionalStructural Plant Models aka FSPM**
  - openalea.hydroroot: Simulating and phenotyping Root Hydraulic Architecture
  - openalea.hydroshoot: Simulating Shoot Hydraulic Transport, Leaf Energy budget, and Gas Exchange Fluxes. 
  -  
**simulation and 3D reconstruction **
  - openalea.adel: 3D reconstruction of Maize and Wheat
  - openalea.weberpenn: 3D Generation of Trees from Parameters


Details can be found in [the release notes](https://github.com/openalea/openalea.rtfd.io/blob/release/doc/release.md) #TODO change to the correct link

### Installation
The release can be simply installed as follows:
```bash
mamba create -n openalea -c openalea3 -c conda-forge openalea
```

The environement and the package can be installed also as follows:
```bash
mamba env create -f conda/environment.yml
```
