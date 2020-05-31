

## NonVR Mode 

[TOC]

### Getting Started 
#### Mouse Usage

Operation on the structure is controlled by mouse. 

![img](figs/de/mouse.png)


| Operation | Mouse Usage |
| :------ | :------ |
|Rotate|Press & hold **LEFT** mouse button, then move.|
|Translate|Press & hold **RIGHT** mouse button, then move.|
|Zoom|Scroll **UP** to zoom in; scroll **DOWN** to zoom out.|



#### Loading Structure 

Users can access VRmol at https://vrmol.net through any [WebGL supported browsers](https://threejs.org/docs/index.html#manual/en/introduction/Browser-support). Then type a PDB code (like 1MBS) in the textbox and then press enter button. A structure will appear in the user interface. In addition, VRmol also surpports loading  structure by inputing a remote URL (such as `https://files.rcsb.org/view/1mbs.pdb`) or uploading a local structural file.![image-20190216151253839](figs/de/input.png)



### Main Structure

By clicking "Main Structure" option in the interface, you can view 12 different representation styles for "Main Structure", including **Line**, **Backbone**, **Sphere**, **Stick**, **Ball & Rod**, **Tube**, **Ribbon-flat**, **Ribbon-ellipse**, **Ribbon-rectangle**, **Ribbon-strip**, **Ribbon-railway**, **Ribbon-SS**. 

``
Main Structure → Line
``

``
Main Structure → Backbone
``

``
Main Structure → Sphere
``

``
Main Structure → Stick
``

``
Main Structure → Ball & Rod
``

``
Main Structure → Tube
``

``
Main Structure → Ribbon-flat
``

``
Main Structure → Ribbon-ellipse
``

``
Main Structure → Ribbon-rectangle
``

``
Main Structure → Ribbon-ellipse
``

``
Main Structure → Ribbon-strip
``

``
Main Structure → Ribbon-railway
``

``
Main Structure → Ribbon-Secondary Structure
``

![Representation_1](figs/de/mainstr1.png)

The gallery of the styles is shown below.

| Line    | Backbone  |  Sphere  |
| :------: | :------: | :------: |
| ![Representation_1](figs/de/Representation_3.png)| ![Representation_2](figs/de/Representation_5.png) | ![Representation_3](figs/de/Representation_6.png) |

| Stick  | Ball & Rod  |   Tube  |
| :------: | :------: | :------: |
| ![Representation_4](figs/de/Representation_7.png)| ![Representation_5](figs/de/Representation_8.png) | ![Representation_6](figs/de/Representation_9.png)|

| Ribbon-flat | Ribbon-ellipse   |   Ribbon-rectangle  |
| :------: | :------: | :------: |
| ![Representation_7](figs/de/Representation_10.png)| ![Representation_12](figs/de/Representation_11.png) | ![Representation_8](figs/de/Representation_12.png)|

| Ribbon-strip | Ribbon-railway   |   Ribbon-Secondary Structure  |
| :------: | :------: | :------: |
| ![Representation_9](figs/de/Representation_13.png) |  ![Representation_10](figs/de/Representation_14.png) |  ![Representation_11](figs/de/Representation_15.png) |



### Ligand

By clicking "Ligand", you can select ligand representation styles.

![ligand_1](figs/de/ligand1.png)

You can view the ligand in four representation styles by clicking these affiliated options, including **Line**, **Sphere**, **Stick**, **Ball & Rod** .

``
Ligand → Line
``

``
Ligand → Sphere
``

``
Ligand → Stick
``

``
Ligand → Ball & Rod
``

| Line | Sphere  |   Stick | Ball & Rod |
| :------: | :------: | :------: | :------: |
| ![ligand_line](figs/de/ligand_3.png) |  ![ligand_sphere](figs/de/ligand_4.png) |  ![ligand_stick](figs/de/ligand_5.png) |![ligand_ball&rod](figs/de/ligand_6.png) |



### Surface

The "Surface" option includes **Van der Waals**, **Solvent excluded**, **Solvent accessible** and **Molecular** surface. The transparency of structure surface can be adjusted by clicking **1.0-0.5** in the affiliated options. In addition, by selecting **Wireframe**, the structure surface can be viewed as meshed surface.

``
Surface → Van der Waals surface
``

``
Surface → Solvent accessible surface
``

``
Surface → Solvent excluded surface
``

``
Surface → Molecular surface
``

``
Surface → 1.0  (Transparency) 
``

``
Surface → 0.8  (Transparency) 
``

``
Surface → Wireframe
``

![surface_1](figs/de/surface1.png)

The gallery of the surface representation styles is shown below. 

| Van der Waals surface  | Solvent excluded surface | Solvent accessible surface |
| :------: | :------: | :------: |
| ![surface_1](figs/de/surface_2.png)|  ![surface_1](figs/de/surface_3.png)|![surface_1](figs/de/surface_4.png)|

| Molecular surface | Van der Waals surface with Wireframe | Van der Waals surface with transparency(0.8) |
| :------: | :------: | :------: |
| ![surface_1](figs/de/surface_5.png) |  ![surface_1](figs/de/surface_6.png)|![surface_1](figs/de/surface_7.png)|



### Color Scheme

By choosing options in "Color", the structure can be variedly colored according to 10 different schemes, such as **Element**, **Residue **,**Secondary structure**,**Representation**, **Chain**, **B-factor**, **Spectrum**, **Chain Spectrum**, **Hydrophobicity**, **Sequence Conservation**.

``
Color → By Element 
``

``
Color → By Residue 
``

``
Color → By Second Structure 
``

``
Color → By Representation 
``

``
Color → By B-Factor 
``

``
Color → By Spectrum 
``

``
Color → By Chain Spectrum 
``

``
Color → By Hydrophobicity
``

``
Color → By Conservation
``

![surface_1](figs/de/color1.png)

The gallery of the color schema is shown below.  

| Color by Element    | Color by Residue   |  Color by Second Structure   |
| :------: | :------: | :------: |
| ![color_1](figs/de/color_1.png) | ![color_1](figs/de/color_2.png) | ![color_3](figs/de/color_3.png) |

| Color by Representation    | Color by B-Factor   |   Color by Spectrum   |
| :------: | :------: | :------: |
| ![color_1](figs/de/color_4.png) | ![color_1](figs/de/color_5.png) | ![color_3](figs/de/color_6.png) |

| Color by Chain Spectrum    | Color by Hydrophobicity    |   Color by Conservation   |
| :------: | :------: | :------: |
| ![color_1](figs/de/color_7.png) | ![color_1](figs/de/color_8.png) | ![color_1](figs/de/color_9.png) |




### Fragmentation (V)


You can highlight specific fragments by presenting them with varied representation styles. Firstly, click "Fragment", and two affiliated options, **Region** and **Editing**, will appear.

![fragment_1](figs/de/fragment1.png)

Click the **Region** option, and the Fragment panel will appear as follows. The steps for representation of the selected fragments are labeled in the panel.

![fragment_2](figs/de/fragment_2.png)

![fragment_3](figs/de/fragment_3.png)
Here is an example video for fragment regions.

<video preload="none" src="v/de/fragment.mov" controls="controls" />




### Structure Editing (V)

Structure Editing provides a method to replace one amino acid with another one. Click "Fragment", and then click its affiliated option **Editing**.

![fragment_2](figs/de/editing0.png)

 Here will appear an editing panel as follows. In this panel, you can select a specific chain by selecting its chain ID, and then select the residue that you want to replace. Next select the target residue and its representation style in the resulting structure. Finally, click **Replace** button in the panel, and you will see the original residue is replaced by the target residue highlighted by your selected representation style. Notably, the edited structure can be exported as a new PDB file by click "Export" option in the VRmol user interface.

![fragment_2](figs/de/editing1.png)
![fragment_2](figs/de/editing2.png)

Here is an example videos for structure editing in VRmol.

<video preload="none" src="v/de/editing.mov" controls="controls" />



### Genomic Variations (V)

"Mutation" option provides a handy way to view genomic variation sites in the target structure by connecting to TCGA, CCLE, ExAc and dbSNP databases. By clicking "Mutation", **TCGA**, **CCLE**, **ExAC** and **dbSNP** will apear. And you can view genomic mutation sites (highlighted by twinkling balls) on the loaded structure by selecting these databases.

``
Mutation → TCGA
``

``
Mutation → CCLE
``

``
Mutation → ExAc
``

``
Mutation → dbSNP
``

![mutation](figs/de/mutation1.png)



![mutation](figs/de/mutation2.png)

Here is an example video for visualizing genomic variation.  [Try it](https://vrmol.net?id=4pyp&from=docs)

<video preload="none" src="v/de/mutation.mov" controls="controls" />




### Drug Docking (V)

"Drugs" option in VRmol provides a handy way for the structure-related drugs visualization and drug molecules docking analysis. In "Drugs" option, choose **Load Drug**, and the structure-related drug (from DrugBank databse) will be loaded into the user interface. And choose **Drug Random Migration** to perform drug docking. You can define the searching space in drug docking by clicking **Show BoxHelper** for getting more efficient and meaningful docking results. Once you click **Show BoxHelper**, there will appear a "Box Helper Limit" board in the upper right of the user interface, where searching space can be defined by inputing x, y and z coordinates.

![mutation](figs/de/drugs1.png)


![image-20190124155039841](figs/de/docking-results.png)

Here is an example video for drug docking.  [Try it](https://vrmol.net?id=2w9n&from=docs)

<video preload="none" src="v/de/docking.mov" controls="controls" />



### Density Map 

If the input structure (PDB) has corresponding density map (like electron microscopy density map in EMDB), you can easily load this density map by clicking "Density Map" and then **Load Density Map** (as  shown in the following figure). And the loaded density map can be visualized in several representation styles as listed in "Control panel for density map" in the following figure. 

``Density Map → Load Density Map``![mutation](figs/de/densitymap1.png)

"Surface" (I), "Slice" (II) and "Solid" (III) representation styles of density map are shown below.
![density_map](figs/de/density_map.png)

Notably, a local individual density map can also be directly uploaded by clicking "+Upload" button in the user interface.

