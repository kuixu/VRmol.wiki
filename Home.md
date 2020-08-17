<p align="center"> <img src="figs/misc/logo.png" width=200px></p>

--------------------------------------------------------------------------------

# VRmol: Virtual Reality for Molecular Structures 


## Introduction

We leverage the most cutting-edge computational technologies to develop a virtual reality (VR) system - VRmol - that provides the visualization and analysis of macromolecule structures in an infinite virtual environment on the web. VRmol is natively built with WebVR technology, providing all structural analysis functions in a fully immersive, inspiring virtual environment. It is convenient to use, runs on internet and requires no software downloading and installation. And by connecting to a number of cloud-based genomic and drug databases, it provides an integrative platform to perform advanced structural and translational research. It can be freely accessed online by typing [https://VRmol.net](https://VRmol.net?from=github) in VR-supported browser. 

## News
 - 06/03/2020: [Wiki](https://github.com/kuixu/VRmol/wiki) is online.
 - 05/18/2020: Upgrade based on the WebXR core API, which supports Chrome(>=81), Microsoft Edge (>=81). 
 - 02/21/2020: `Special Vis` for COVID-19 from [Tsinghua Univ.](https://mp.weixin.qq.com/s/J6j7Ya6Z7zOiLWufy_HApQ): [[Click to Vis]](https://vrmol.net/?id=https://vrmol.net/data/2019-nCoV-RBD-ACE2-sse.pdb), [NMDC](http://nmdc.cn/?from=groupmessage#/resource/detail?no=NMDCS0000001): [[Click to Vis]](https://vrmol.net/?id=https://vrmol.net/data/2019nCoV-S_RBD_ACE2-sse.pdb) and [West Lake Univ.](https://mp.weixin.qq.com/s/84jx6ggh-7VmFNK5it7O0g): [[Click to Vis]](https://vrmol.net/?id=https://vrmol.net/data/RBD-ACE2-B0AT1-sse.pdb), [[Open Conformation]](https://vrmol.net/?id=https://vrmol.net/data/ACE2_B0AT1_open_conformation-sse.pdb), [[Closed Conformation]](https://vrmol.net/?id=https://vrmol.net/data/ACE2_B0AT1_closed_conformation-sse.pdb)
 - 05/17/2019: VRmol is return to normal.
 - 05/16/2019: The service provider is sufferring of Network Rounte Issue, VRmol server is outage.
 - 04/27/2019: VRmol is being on show at Tsinghua's 108th anniversary. [News](http://life.tsinghua.edu.cn/publish/smkx/11192/2019/20190429100026441636257/20190429100026441636257_.html)
 - 02/27/2019: VRmol is applied in teaching structural biology cource at Tsinghua University.

## Demo

<img src="figs/misc/entervr-320.gif" width=50%>


## Documentation

Tutorials of VRmol can be accessed at [here](https://vrmol.net/docs).

VRmol provides two modes:
- [**VR Mode**](https://vrmol.net/docs/#header-n5340) will guide you to experience VRmol in Virtual Reality environment.
- [**nonVR Mode**](https://vrmol.net/docs/#header-n5609) will guide you to experience VRmol on the desktop.

### Video Tutorials

- [**Entering VR Scene**](https://vrmol.net/docs/#header-n59) [[YouTube]](https://www.youtube.com/watch?v=k-qsnA9e5-o)
- [**Loading Structure**](https://vrmol.net/docs/#header-n72) [[YouTube]](https://www.youtube.com/watch?v=qAvqJ8WrTKA)
- [**Measurement**](https://vrmol.net/docs/#header-n227) 
- [**Drag Structure elements**](https://vrmol.net/docs/#header-n237) 
- [**Structure Editing**](https://vrmol.net/docs/#header-n251) 
- [**Genome Variations**](https://vrmol.net/docs/#header-n259) 
- [**Interactive Docking**](https://vrmol.net/docs/#header-n267) [[YouTube]](https://www.youtube.com/watch?v=iblEtcxJTos)
- [**Entering VR Scene**](https://vrmol.net/docs/#header-n59) 
- [**Fragmentation  in nonVR mode**](https://vrmol.net/docs/#header-n459)
- [**Structure Editing  in nonVR mode**](https://vrmol.net/docs/#header-n468)
- [**Genome Variations  in nonVR mode**](https://vrmol.net/docs/#header-n476)
- [**Interactive Docking in nonVR mode**](https://vrmol.net/docs/#header-n489)


## Practice VRmol

You could practice VRmol with VR device on [WebXR supported browsers](https://caniuse.com/#search=webxr) below:
  - Google Chrome(v81+)
  - Microsoft Edge (v81+) [Download](https://www.microsoft.com/en-us/edge)
  - Firefox Reality Android standalones and PC in (Q1 2020)

Supported VR devices:
  - Windows Mixed Reality*
  - HTC Vive*
  - Oculus Rift

> *: indicates well tested devices.

Operation System:
  - Windows 10 (build verion: 1903+)

Also you could practice VRmol without VR device by using [WebXR API Emulator extension](https://blog.mozvr.com/webxr-emulator-extension/), download the WebXR API Emulator for your supported browser below:
  - [Google Chrome](https://chrome.google.com/webstore/detail/webxr-api-emulator/mjddjgeghkdijejnciaefnkjmkafnnje)
  - [Mozilla Firefox](https://addons.mozilla.org/en-US/firefox/addon/webxr-api-emulator/)

The [source code](https://github.com/MozillaReality/WebXR-emulator-extension) for the extension is also available.



## Framework

The framework of VRmol.

<img src="figs/misc/framework.png" width=50%>

## Screenshot

A screenshot of structure visualization with stereo view.
<img src="figs/misc/screenshot.png" width=80%>


## Deploy VRmol

Steps of Deploy VRmol on your own server Using VRmol API Services
  - Download the code into the apache server web directory
  - Set `SERVERURL` as your URL (like https://example.com) at `libs/core.js`
  - Start the Speech Recognition service by run:
    ```python
    python3 server/speech/sr.py
    ```

## Setup VRmol API Services

Setup VRmol API Services on your own server
  - Installation of external tools
     - [AutoDock Vina](http://vina.scripps.edu/)
     - [MGLTools](http://mgltools.scripps.edu/)
     - [OpenBabel](http://openbabel.org/wiki/Main_Page)
  - Data files used to build the Database
     - [Google Drive](https://drive.google.com/open?id=1HhRsWi7R1oI5pGtVvOYc4TuUFlePCbbh)


Server Tools
  - Linux/Windows/macOS [Apache](https://httpd.apache.org/)
  - Integretive tool for Linux [LAMP](https://github.com/teddysun/lamp)
  - Integretive tool for Windowns [WAMP](http://www.wampserver.com/en/)



## Release Versions
  - [Releases](https://github.com/kuixu/VRmol/releases)
  - [v1.0](https://github.com/kuixu/VRmol/tree/v1.0)
  - [v0.2](https://github.com/kuixu/VRmol/tree/v0.2)
  - [v0.1](https://github.com/kuixu/VRmol/tree/v0.1)

## Citation

Paper: [Biorxiv](https://www.biorxiv.org/content/early/2019/03/27/589366.1)
```
@article {Xu589366,
	author = {Xu, Kui and Liu, Nan and Xu, Jingle and Guo, Chunlong and Zhao, Lingyun and Wang, Hong-wei and Zhang, Qiangfeng Cliff},
	title = {VRmol: an Integrative Cloud-Based Virtual Reality System to Explore Macromolecular Structure},
	elocation-id = {589366},
	year = {2019},
	doi = {10.1101/589366},
	publisher = {Cold Spring Harbor Laboratory},
	URL = {https://www.biorxiv.org/content/early/2019/03/27/589366.1},
	eprint = {https://www.biorxiv.org/content/early/2019/03/27/589366.1.full.pdf},
	journal = {bioRxiv}
}

```

## Acknowledgments

VRmol is developed based on [three.js](https://threejs.org) and [WebXR](https://www.w3.org/TR/webxr/) with the help of Dawei Zhang and Xun Ran, and we would like to express our special thanks to those open-source projects below.
  - [https://immersiveweb.dev/#supporttable](https://immersiveweb.dev/#supporttable)
  - [https://www.w3.org/TR/webxr/](https://github.com/MozillaReality/WebXR-emulator-extension)
  - [Web3DMol](https://web3dmol.net) - for PDB file loading and parsing
  - [GLmol.js](https://github.com/biochem-fan/GLmol) - for calculating surface 
  - [Chroma.js](https://github.com/gka/chroma.js) - for color handling
  - [gunzip.min.js](https://github.com/imaya/zlib.js) - for decompress EM map files
  - [AutoDock vina](http://vina.scripts.edu) - for Docking Drugs in VR scene
  - [MGLTools](http://mgltools.scripps.edu/) - for preparing docking files
  - [OpenBabel](http://openbabel.org/wiki/Main_Page) - for convert docking results

