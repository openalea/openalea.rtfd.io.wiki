We are proud to announce the release 2025 of OpenAlea platform!

The following packages have been released:

**Formalism and data structure**
  - [openalea.plantgl](https://plantgl.readthedocs.io/en/latest/): 3D Plant Geometric Library 
  - [openalea.mtg](https://mtg.readthedocs.io/en/latest/): Multiscale Tree Graph datastructure and algorithms 
  - [openalea.rsml](https://rsml.readthedocs.io/en/latest/): Data format for Root System, compatible with MTG 

**Software Platform and Scientific Workflow System**
  - [openalea.core](https://openalea-core.readthedocs.io/en/latest/): Main Component software formalisms and implementation 
  - [openalea.visualea](https://visualea.readthedocs.io/en/latest/): Visual Programming Environment
  - [openalea.grapheditor](https://grapheditor.readthedocs.io/en/latest/): Generic Graph Edition, interaction and Visualisation with OpenAlea/VisuAlea 
  - [openalea.scipack](https://scipack.readthedocs.io/en/latest/): Scientific Python Stack for VisuAlea 
  - [openalea.oalab](https://github.com/openalea/oalab): Make your application reusable!
  - [openalea.widgets](https://oawidgets.readthedocs.io/en/latest/): Jupyter Widgets for MTG, PlantGL, and LPy 

**Light Interception & Ecophysiology**
  - [openalea.caribu](https://caribu.readthedocs.io/en/latest/): Light Intercetion by Plants
  - [openalea.ratp](https://pyratp.readthedocs.io/): Radiation, Absorption, Transpiration, and Photosynthesis
  - [openalea.spice](https://openalea-spice.readthedocs.io/en/stable/): Fast Path Tracer for Light Interception
  - [openalea.astk](https://openalea-astk.readthedocs.io/en/latest/): Sky luminance and sky sources from Weather data 

**Functional Plant Models**
  - [openalea.hydroroot](https://hydroroot.readthedocs.io/en/latest/): Simulating and phenotyping Root Hydraulic Architecture
  - [openalea.hydroshoot](https://hydroshoot.readthedocs.io/en/latest/): Simulating Shoot Hydraulic Transport, Leaf Energy budget, and Gas Exchange Fluxes. 
  
**Simulation and 3D reconstruction**
  - [openalea.lpy](https://lpy.readthedocs.io/en/latest/): L-System Plant Simulation Environment 
  - [openalea.adel](https://adel.readthedocs.io/en/latest/): 3D reconstruction of Maize and Wheat
  - [openalea.weberpenn](https://visualea.readthedocs.io/en/latest/user/weberpenn.html): 3D Generation of Trees from Parameters
  - [openalea.phenomenal](https://phenomenal.readthedocs.io/en/stable/): 3D shoot architecture reconstruction and analysis for image-based plant phenotyping 

Details about the release can be found in [the release notes](https://openalea.readthedocs.io/en/latest/release.html) 

### Installation

The installation of the release relies on the [conda](https://conda-forge.org/download/) / [mamba](https://mamba.readthedocs.io/en/latest/index.html) package manager, and it gets as simple as:

```bash
mamba create -n openalea -c openalea3 -c conda-forge openalea
mamba activate openalea
```

"et voilà !"
