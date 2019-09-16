[[HOME]] > [[USERS | users]] > [[STEP BY STEP INSTALLATION| Install]]

Here, each step of the installation process is presented.

## Installation

1. Download, install, and start "Eclipse Modeling Tools" (version Photon) [\[here\]](https://www.eclipse.org/downloads/packages/release/photon/r/eclipse-modeling-tools).
2. Install the following packages via `Help -> Eclipse Marketplace`
    * Install *Epsilon 1.5.1*
        * Search for `epsilon`
        * Select it, click on the *"Install"* link, and complete the installation   
        * (Installing *Eugenia* is not required, so it can be discarded)
    * Install *FeatureIDE 3.6.0*
        * Search for `featureide`
        * Select it, click on the *"Install"* link, and complete the installation
    * Install *Xtext 2.19.0*
        * Search for `xtext`
        * Select it, click on the *"Install"* link, and complete the installation
    * Install *Xtend 2.19.0*
        * Search for `xtend`
        * Select it, click on the *"Install"* link, and complete the installation    
3. Install *Graphiti 0.15.0* via `Help -> Install New Software …`
    * Add *Graphiti's* update site [`http://download.eclipse.org/graphiti/updates/0.15.0`](http://download.eclipse.org/graphiti/updates/0.15.0) via `Add...` and press ok 
    * Select *Graphiti* and hit `Next>` until the installation is completed
4. Import *CROM* repository via <https://github.com/Eden-06/CROM.git> in the same way.
    * Open the `src-gen/crom_l1_composed.genmodel` in the GenModel Editor 
    * `Reload...` the model via the context menu (using the `model/crom_l1_composed.ecore` file)
    * `Generate all` classes via the context menu
5. Import the *FRaMED 2.0* repository into Eclipse.
    1. Select "File" -> "Import" to open the import wizard, select "Projects from Git" and hit "Next>".
    2. Enter <https://github.com/Eden-06/FRaMED-2.0.git> into the URI field and hit "Next>"
    3. Only select the **master** branch and continue with "Next>"
    4. Continue with "Next>" until you can "Finish" the project import.
6. Start the **FRaMED 2.0** editor:
   * Select `org.framed.iorm.ui`, `Run As -> Eclipse Application`
   * If you get a validation error `org.apache.xmlrpc` just continue
