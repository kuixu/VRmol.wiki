

## VR Mode 

[TOC]

### Getting Started 
#### VR Device

For experiencing VR Scene in VRmol, a VR device is required. VR devices such as HTC Vive, Oculus Rift, and Microsoft Mixed Reality are well-supported by VRmol. Specifically, for HTC Vive, you should install SteamVR from Steam library and setup the room environment in advance. The compatibility between these VR devices and web browsers listed in the following table has been successfully tested in VRmol.

<table>
<thead>
<tr>
<th><strong>Device</strong></th>
<th><strong>OS</strong></th>
<th><strong>Web Browser</strong></th>
</tr>
</thead>
   <tbody>
      <tr>
         <td>Windows Mixed Reality*</td>
         <td>Windows 10    (build 1903+)</td>
         <td>
            <a href="https://www.microsoft.com/en-us/edge">Microsoft Edge(v81+)</a>
            <a>Google Chrome(v81+)</a>
            <a>Firefox Reality</a>
         </td>
      </tr>
      <tr>
         <td>HTC VIVE</td>
         <td>Windows 10    (build 1903+)</td>
         <td>
            <a href="https://www.microsoft.com/en-us/edge">Microsoft Edge(v81+)</a>
            <a>Google Chrome(v81+)</a>
            <a>Firefox Reality</a>
         </td>
      </tr>
      <tr>
         <td>Oculus Rift</td>
         <td>Windows 10    (build 1903+)</td>
         <td>
            <a href="https://www.microsoft.com/en-us/edge">Microsoft Edge(v81+)</a>
            <a>Google Chrome(v81+)</a>
            <a>Firefox Reality</a>
         </td>
      </tr>
      
    </tbody>
</table>
 \*: Recommanded.




The operating elements in the VR device and their functions in VR mode are described as follows:

- **Trigger.** Select an object or enter a function by pressing **TriggerButton.**
- **ThumbStickButton** & **ThumbPadButton** for Structure translation and rotation. For HTC Vive, Up and Down area in **ThumbStickButton** is used to transit the structure. Left and Right area in **ThumbStickButton** is used to rotate the structure. The axis can be changed in VR menu. For Oculus Rift and Windows Mixed Reality, Up and Down area in **ThumbPad** is used to transit the structure. Left and Right area in **ThumbPad** is used to rotate the structure. The axis can be changed in VR menu.
- **Grip Button.** Show VR menu.

VR Controllers input map is shown below:

| HTC Vive     | Oculus Rift  |  Windows Mixed Reality  |
| :------: | :------: | :------: |
| ![vr_menu](figs/vr/c/HTC-Vive2.jpg)| ![Oculus Rift](figs/vr/c/Oclus-rift2.jpg)| ![vr_menu](figs/vr/c/Microsoftmixed.png) |
|![HTC Vive](figs/vr/c/HTC-Vive.jpg)|![Oculus Rift](figs/vr/c/Oclus-rift.jpg)|![Windows Mixed Reality Controllers](figs/vr/c/Microsoftmixed0.jpg)|
|[Setup docs](https://www.vive.com/eu/setup/vive/)|[Setup docs](https://support.oculus.com/rift/)|[Setup docs](https://support.microsoft.com/en-us/help/4043101/windows-10-set-up-windows-mixed-reality), [Hardware guidelines](https://support.microsoft.com/en-us/help/4039260/windows-10-mixed-reality-pc-hardware-guidelines)|

Notably, the mouse in the desktop interface can also control structural operations in VR environment.




#### Entering VR Scene (V)

Access VRmol at https://VRmol.net through a [WebVR](https://webvr.rocks/) enabled web browser, such as Microsoft Edge and Firefox Nightly. Once you finish typing the website and press Enter button, an VRmol user interface will appear as follows:![image-20190216151729944](figs/de/vrmode.png)

Click `VR Mode` button at the bottom of the VRmol user interface using the left mouse button, and the VR starting interface will appear as follows. Click the `ENTER VR` button by using the left mouse button to enter VR Scene.![image-20190216153456628](figs/de/entervr.png)

Alternatively, you can also point the laser tip of the controller to `ENTER VR` button and press the trigger to Enter VR Scene.![video](figs/vr/entervr2.png)

Here is an example video of entering VR Mode. 
<video preload="none" src="v/vr/entervr.mp4" controls="controls" />




#### VR Menu

Press `Menu` button on the controller,  a VR menu will appear in front of you in VR Scene (as shown below).The VR menu contains four parts. The top part (labeled in red box) is a VR keyboard including a 26-character alphabet, 10 numbers and a deletion (<--) button; the other three parts consist of a main menu colored in blue, a submenu in green and an information board in pink. 

![vr_menu](figs/vr/vrmenu.png)




#### Loading Structure (V)

Press `Menu` button on the controller to get VR menu. By pointing the laser tip of the controller to alphabet or number in the VR keyboard and pressing the trigger, and a 4-character PDB ID can be typed and the corresponding structure will be afterwards loaded into the VR Scene. Alternatively, the structure in PDB format can also be loaded into the VR environment by typing its PDB ID, inputing a remote URL (such as `https://files.rcsb.org/view/1mbs.pdb`) or uploading a local structural file in the VRmol Desktop user interface.

![vr_menu](figs/vr/input.png)

A screenshot of structure visualization with stereo view.
![Screen shot](figs/vr/screenshot.png)

Press `Menu` button on the controller again, you will go back to the VR menu. By pointing the laser tip to options in other three parts of the menu and pressing the trigger, you can experience structrual visualization styles and analysis in VR Scene, as is concretely described in the following sections.

Here is a video for eploring the structure in VRmol VR mode.

<video preload="none" src="v/vr/overview.mp4" controls="controls" />




### Main Structure

Point the laser tip to "Main Structure" option in VR menu and press the trigger, and 12 different representation styles will appear in the submenu board, including **Line**, **Backbone**, **Sphere**, **Stick**, **Ball & Rod**, **Tube**, **Ribbon-flat**, **Ribbon-ellipse**, **Ribbon-rectangle**, **Ribbon-strip**, **Ribbon-railway**, **Ribbon-SS**. You can visualize the input structure in your favorable style by choosing the specific representation style.

``
Menu → Main Structure → Line
``

``
Menu → Main Structure → Backbone
``

``
Menu → Main Structure → Sphere
``

``
Menu → Main Structure → Stick
``

``
Menu → Main Structure → Ball & Rod
``

``
Menu → Main Structure → Tube
``

``
Menu → Main Structure → Ribbon-flat
``

``
Menu → Main Structure → Ribbon-ellipse
``

``
Menu → Main Structure → Ribbon-rectangle
``

``
Menu → Main Structure → Ribbon-strip
``

``
Menu → Main Structure → Ribbon-railway
``

``
Menu → Main Structure → Ribbon-SS
``

![vr_menu](figs/vr/mainstr1.png)

The gallery of these styles is shown below.
| Line    | Backbone  |  Sphere  |
| :------: | :------: | :------: |
| ![Representation_1](figs\vr\Representation_1.png)| ![Representation_2](figs\vr\Representation_2.png) | ![Representation_3](figs\vr\Representation_3.png) |

| Stick  | Ball & Rod  |   Tube  |
| :------: | :------: | :------: |
| ![Representation_4](figs\vr\Representation_4.png)| ![Representation_5](figs\vr\Representation_5.png) | ![Representation_6](figs\vr\Representation_6.png)|

| Ribbon-flat | Ribbon-ellipse   |   Ribbon-rectangle  |
| :------: | :------: | :------: |
| ![Representation_7](figs\vr\Representation_7.png)| ![Representation_12](figs\vr\Representation_12.png) | ![Representation_8](figs\vr\Representation_8.png)|

| Ribbon-strip | Ribbon-railway   |   Ribbon-Secondary Structure  |
| :------: | :------: | :------: |
| ![Representation_9](figs\vr\Representation_9.png) |  ![Representation_10](figs\vr\Representation_10.png) |  ![Representation_11](figs\vr\Representation_11.png) |





### Ligand

Point the laser tip to "Ligand" in VR menu and press the trigger to choose the "ligand" option, and there will be 4 ligand representation styles in the submenu board: **Line**, **Sphere**, **Stick**, **Ball & Rod**.


``
Menu → Ligand → Line
``

``
Menu → Ligand → Sphere
``

``
Menu → Ligand → Stick
``

``
Menu → Ligand → Ball & Rod
``

![vr_menu](figs/vr/ligand1.png)

The gallery of these styles is shown below.

| Line | Sphere  |   Stick | Ball & Rod |
| :------: | :------: | :------: | :------: |
| ![ligand_line](figs\vr\ligand_line.png) |  ![ligand_sphere](figs\vr\ligand_sphere.png) |  ![ligand_stick](figs\vr\ligand_stick.png) |![ligand_ball&rod](figs\vr\ligand_ball&rod.png) |




### Surface

The "Surface" option includes **Van der Waals**, **Solvent excluded**, **Solvent accessible** and **Molecular** surface. The transparence of the structure surface can be adjusted by pointing the laser tip to **Opacity 1.0-0.5** in submenu and pressing the trigger. In addition, by pointing the laser tip to **Wireframe** in submenu and pressing the trigger, the structure surface can be viewed as meshed surface.

``
Menu → Surface → Van der Waals surface 
``

``
Menu → Surface → solvent accessible surface
``

``
Menu → Surface → solvent excluded surface
``

``
Menu → Surface → molecular surface
``

![surface_1](figs/vr/surface1.png) 

The gallery of these styles is shown below.

| Van der Waals surface | Van der Waals surface with Wireframesolvent accessible surface | Van der Waals surface with transparency(0.8) |
| :------: | :------: | -------- |
| ![surface_1](figs/vr/surface_1.png)|![surface_1](figs/vr/surface_2.png)|![surface_1](figs/vr/surface_3.png)|

| Van der Waals surface with transparency(0.5)| solvent accessible surface |solvent excluded surface |
| :------: | :------: | -------- |
|![surface_1](figs/vr/surface_4.png) | ![surface_1](figs/vr/surface_6.png)|![surface_1](figs/vr/surface_7.png)|




### Color Scheme

By choosing options in "Color" submenu in VR menu, the structure can be variedly colored according to 10 different schemes, such **Element**, **Residue **,**Secondary structure**,**Representation**, **Chain**, **B-factor**, **Spectrum**, **Chain Spectrum**, **Hydrophobicity**, **Sequence Conservation**.


``
Menu → Color → Element
``

``
Menu → Color → Residue
``

``
Menu → Color → Secondary Structure
``

``
Menu → Color → Representation
``

``
Menu → Color → Chain
``

``
Menu → Color → B-factor
``

``
Menu → Color → Spectrum
``

``
Menu → Color → Chain Spectrum
``

``
Menu → Color → Hydrophobicity
``

``
Menu → Color → Conservation
``

![vr_menu](figs/vr/color1.png)

The gallery of these styles is shown below.

| Color by Element    | Color by Residue   | Color by Secondary Structure |
| :------: | :------: | :------: |
| ![color_1](figs\vr\color_ele2.png) | ![color_1](figs\vr\color_8.png) | ![color_3](figs\vr\color_9.png) |

| Color by Representation    | Color by B-Factor   |   Color by Spectrum   |
| :------: | :------: | :------: |
| ![color_1](figs\vr\color_7.png) | ![color_1](figs\vr\color_1.png) | ![color_1](figs\vr\color_10.png)|

| Color by Chain Spectrum    | Color by Hydrophobicity    |   Color by Conservation   |
| :------: | :------: | :------: |
| ![color_1](figs\vr\color_2.png) | ![color_1](figs\vr\color_5.png) | ![color_1](figs\vr\color_6.png) |




### Measurement (V)

In VR menu, choose "Measure" and there will be **Distance** and **Angle** appearing in the submenu. 

Point the laser tip to **Distance** option and press the trigger, the VR Scene containing the structure will appear. Point the laser tip to a residue and press the trigger to select it; then point the laser tip to another residue and press the trigger to select the second one. The distance between these two residues will be automatically presented. 

Point the laser tip to **Angle** option and press the trigger, and then select three residues in the VR Scene. The angle among them will be automatically presented.

``
Menu → Measure → Distance
``

``
Menu → Measure →  Angle
``
![vr_menu](figs/vr/measure1.png)

Here is an example video for computing distance in VR.
<video preload="none" src="v/vr/distance.mp4" controls="controls" />




### Drag (V)

"Drag" option is designed for dragging specific elements in the structure. By selecting **Drag Chain**, **Drag Ligand**, **Drag Residue** or **Drag Drug**, you can drag the individual chain, ligand, residue or drug of the structure in VR Scene.
![vr_menu](figs/vr/drag1.png)

Here is an example video for dragging  specific elements in VR.
<video preload="none" src="v/vr/drag.mp4" controls="controls" />




### Fragmentation (V)

You can highlight specific fragments by presenting them with varied representation styles in the VR Scene. Firstly, enter "Fragment" in VR menu, and 12  representation styles will appear in submenu. Then choose a target representation style, and  the VR Scene containing the input structure will apear. Next pick two residues by using the laser tip and pressing the trigger, and you will see the highlighted fragments presented with the previously-chosen representation style in VR scene. 

``
Menu → Fragment
``
![vr_menu](figs/vr/fragment1.png)

A selected fragment is highlighted with Ball&Rod style.![fragment_3](figs/vr/region2.png)

Here is an example video for fragments visualization.
<video preload="none" src="v/vr/fragment.mp4" controls="controls" />




### Structure Editing (V)

"Editing" provides a method to replace one amino acid with another one. Enter "Editing" in VR menu, and 20 types of amino acids will appear in the submenu. Choose the target type residue in the submenu by pointing the laser tip to it and pressing the trigger. Then pick the residue that you want to replace in the structure in VR Scene by pointing the laser tip to it and pressing the trigger, and you will see the picked residue is replaced by the target residue.

``
Menu  → Editing
``
![fragment_3](figs/vr/editing1.png)

The edited structure can be exported as a new PDB file by using **Export PDB** in "Export" option in VR menu.  
![fragment_3](figs/vr/export1.png)

Here is an example video for structure editing in VR Scene. 

<video preload="none" src="v/vr/editing.mp4" controls="controls" />




### Genomic Variations (V)

"Mutation" option in VR menu provides a handy way to view genomic variation sites in the target structure by connecting to TCGA, CCLE and ExAc databases. By choosing "Mutation" in VR menu, **TCGA**, **CCLE** and **ExAC** will apear in submenu board. And you can view genomic mutation sites (highlighted by twinkling balls) in the loaded structure by selecting these databases.

``
Menu → Mutation → TCGA
``

``
Menu → Mutation → CCLE
``

``
Menu → Mutation → ExAc
``
![mutation](figs/vr/mutation1.png)

Here is an example video for genomic variations visualization. [Try it](https://vrmol.net?id=4pyp&vmode=vr&from=docs)

<video preload="none" src="v/vr/mutation.mp4" controls="controls" />



### Drug Docking (V)

In "Drugs" option in VR menu, choose **Load Drug**, and the structure-related drug (from DrugBank databse) will be loaded into the VR Scene. Press `Menu` button in the controller, and go back to VR menu. And choose **Drug Random Migration** to interactively perform drug docking in VR Scene.

``
Menu → Drugs  → Load Drugs  → docking
``
![docking](figs/vr/drugs1.png)

An example video for interactive docking in VR mode. [Try it](https://vrmol.net?id=2w9n&vmode=vr&from=docs)

<video preload="none" src="v/vr/docking.mp4" controls="controls" />




### Speech Recognition
VRmol provides speech recognition option, enabling users to operate the structure by speaking commands (the commands in English are listed below). Chinese commands can be accessed [here](cmds.html).

<table>
   <tr>
      <td>Category</td>
      <td>Command</td>
   </tr>
   <tr>
      <td rowspan="3">Visualization Mode</td>
      <td>go to desktop mode</td>
   </tr>
   <tr>
      <td>go to virtual reality mode</td>
   </tr>
   <tr>
      <td>go to travel mode</td>
   </tr>
   <tr>
      <td rowspan="10">Main structure style</td>
      <td>change to dot style</td>
   </tr>
   <tr>
      <td>change to line style</td>
   </tr>
   <tr>
      <td>change to backbone style</td>
   </tr>
   <tr>
      <td>change to sphere style</td>
   </tr>
   <tr>
      <td>change to stick style</td>
   </tr>
   <tr>
      <td>change to ball and rod style</td>
   </tr>
   <tr>
      <td>change to tube style</td>
   </tr>
   <tr>
      <td>change to second structure style</td>
   </tr>
   <tr>
      <td>hide main structure</td>
   </tr>
   <tr>
      <td>show main structure</td>
   </tr>
   <tr>
      <td rowspan="6">Ligand structure style</td>
      <td>change Ligand to line style</td>
   </tr>
   <tr>
      <td>change Ligand to sphere style</td>
   </tr>
   <tr>
      <td>change Ligand to stick style</td>
   </tr>
   <tr>
      <td>change Ligand to ball and rod style</td>
   </tr>
   <tr>
      <td>hide ligand structure</td>
   </tr>
   <tr>
      <td>show ligand structure</td>
   </tr>
   <tr>
      <td rowspan="6">Show Other</td>
      <td>show water </td>
   </tr>
   <tr>
      <td>hide water</td>
   </tr>
   <tr>
      <td>show hydrogen bond</td>
   </tr>
   <tr>
      <td>hide hydrogen bond</td>
   </tr>
   <tr>
      <td>show mutation</td>
   </tr>
   <tr>
      <td>hide mutation</td>
   </tr>
   <tr>
      <td rowspan="4">Surface</td>
      <td>show the surface of main structure</td>
   </tr>
   <tr>
      <td>show transparency</td>
   </tr>
   <tr>
      <td>show mesh</td>
   </tr>
   <tr>
      <td>hide the surface of main structure</td>
   </tr>
   <tr>
      <td rowspan="8">Color</td>
      <td>color by element</td>
   </tr>
   <tr>
      <td>color by residue</td>
   </tr>
   <tr>
      <td>color by second structure</td>
   </tr>
   <tr>
      <td>color by chain</td>
   </tr>
   <tr>
      <td>color by b-factor</td>
   </tr>
   <tr>
      <td>color by spectrum</td>
   </tr>
   <tr>
      <td>color by hydrophobicity</td>
   </tr>
   <tr>
      <td>color by conservation</td>
   </tr>
   <tr>
      <td rowspan="14">Interaction</td>
      <td>open dragging function</td>
   </tr>
   <tr>
      <td>open labelling function</td>
   </tr>
   <tr>
      <td>rotation</td>
   </tr>
   <tr>
      <td>rotation by x</td>
   </tr>
   <tr>
      <td>rotation by y</td>
   </tr>
   <tr>
      <td>rotation by z</td>
   </tr>
   <tr>
      <td>clockwise rotation</td>
   </tr>
   <tr>
      <td>anticlockwise rotation</td>
   </tr>
   <tr>
      <td>move</td>
   </tr>
   <tr>
      <td>move along x</td>
   </tr>
   <tr>
      <td>move along y</td>
   </tr>
   <tr>
      <td>move along z</td>
   </tr>
   <tr>
      <td>move forward</td>
   </tr>
   <tr>
      <td>move backward</td>
   </tr>
</table>

In VR menu, select "Speech" options. And then follow these steps:

1. Choose a language by pointing the laser tip to **Chinese Voice** or **English Voice** and pressing the trigger. The default language is English.
2. Point **Voice** in VR menu, and press down the trigger.
3. Hold on pressing the trigger untill you finish speaking the command. The voice will be recorded and automatically uploaded to the server for recognization.
4. VRmol will operate the structure according to the recognized command.

``
Menu → Speech → Voice
``
![Speech_recognition](figs/vr/speech1.png)


