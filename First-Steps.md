[[HOME]] > [[FIRST STEPS]]

## Starting the Editor

Starting the UI is easy after you have set up the project (using the installation guide [[Install]]): just make a right-click on the org.framed.iorm.ui project in the project manager and select _"Run As" -> "Eclipse Application"_ in the context menu. A new Eclipse instance will be opened with the ORM Editor.

![Start UI](Images/run_editor.png)

## Creating A New Role Model

1. Create an empty CROM project: 
 1. Right click in the project manager
 2. "New" -> "Other..."
 3. Choose "Compartment Role Object Models" -> "CROM Project" -> Button "Next >"
 4. Type in a project name and finish the wizard. A new CROM project should appear in your project manager.
2. Create the Compartment Role Object Model
 1. Right click on the new created project in the project manager
 2. "New" -> "Other..."
 3. Choose "Compartment Role Object Models" -> "Compartment Role Object Model" -> Button "Next >"
 3. Choose a filename and click on Finish

Now the editor will be opened and you can start creating your role model.

![New Project and CROM](Images/new_model.png)

## Saving A Role Model
Saving a role model will create (or update) two files - the graphical model and the corresponding semantic model. During the save action, the model transformation (cf. [[Transformation]]) is triggered, and the graphical representation is transformed into a *CROM* model.