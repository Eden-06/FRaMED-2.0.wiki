[[HOME]] > [[USERS | users]] > [[STEP BY STEP INSTALLATION| Install]]

Here, each step of the installation process is presented.

## Installation

1. Download, install, and start "Eclipse Modeling Tools" (version Oxygen) [\[here\]](https://www.eclipse.org/downloads/packages/eclipse-modeling-tools/oxygen/3a).
2. Install the following packages from the individual *update sites* via `Help -> Install New Software...`
3. Install the following packages via `Help -> Marketplace`
   * Install *Epsilon 1.2*
       * Search for `epsilon`
       * Select it, click on the *"Install"* link, and complete the installation   
   * Install *FeatureIDE 3.5.0*
       * Search for `epsilon`
       * Select it, click on the *"Install"* link, and complete the installation   
4. Install the following *modeling components* via `Help -> Install Modeling Components`
   * Install *Graphiti*
       * Search for `graphiti`
       * Select it, click on *"Finish"*, and complete the installation
       * (Installing *Eugenia* is not required, so it can be discarded)
   * Install *Xtext*
       * Search for `xtend`
       * Select it, click on *"Finish"*, and complete the installation
5. Import the *FRaMED 2.0* repository into Eclipse.
    1. Select "File" -> "Import" to open the import wizard, select "Projects from Git" and hit "Next>".
    3. Enter <https://github.com/Eden-06/FRaMED-2.0.git> into the URI field and hit "Next>"
    4. Only select the **developer** branch and continue with "Next>"
    5. Continue with "Next>" until you can "Finish" the project import.
7. Import *CROM* repository via <https://github.com/Eden-06/CROM.git> in the same way.
    * Open the `src-gen/*.genmodel` and "Reload..." the model via the context menu (using the `model/crom_l1_composed.ecore` file)
    * Afterwards, generate all classes via the context menu of the GenModel Editor.
    * Fix java level for the crom metamodel package:
       * `metamodel -> MetaInf -> Manifest.MF`: JavaSE-1.8
       * `metamodel -> genmodel -> Properties`: compliance level: 8.0
    * Right click on `org.rosi.crom.toformal` and open *"Properties..."*
    * There click on *"Builders"* and remove the `Invalid External Tool Builder`
8. Start the **FRaMED 2.0** editor:
   * Select `org.framed.iorm.ui`, `Run As -> Eclipse Application`
   * If you get a validation error `org.apache.xmlrpc` just continue



