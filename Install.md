* Install exclipse oxygen 
* Install packages from update sites `eclipse->install new stoftware`
   * graphiti: `http://download.eclipse.org/graphiti/updates/0.14.0/`
   * EMF SDK 2.2.5: `http://download.eclipse.org/modeling/emf/updates/releases/`


* Install following packages via `Eclipse -> Eclipse Marketplace`
  * FeatureIDE3.3.2
  * epsilon
  * xtend
  * xtext
  * emf compare


* Import framed2 and crom code from github:
  * `Eclipse->File-Import` select framed2 github repository
  * `Eclipse->File-Import` select crom github repository `https://github.com/Eden-06/CROM`

* Fix java level for crom metamodel package:
  * metamodel--> MetaInf-> Manifest: java 1.8
  * metamodel--> genmodel --> compliance level: 8

* reload crom metamodel and `generate all` from context menu

* Start Framed2 editor:
   * select `org.framed.iorm.model.edit`, run as -> Eclipse application



