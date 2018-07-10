## What are Edit Policies
Edit Policies are Rules responsible for user actions. Edit Policies are queried whether a user action is allowed to be executed or not. User actions can be:
* Create
* Add
* Delete
* Move
* Select

of Objects/Shapes/Relations.

### EditPolicies in editor Frameworks:
Edit Policy rules need to be checked in many different places throughout the codebase. 
That can make the maintenance of EditPolicy rules difficult and error prone. 
Additionaly FRaMED editpolicies depend on a feature configuration. This configuration can be changed by the user during runtime.

FRaMED, Sirius, GMF and EuGENia use different approaches and abstractions to write and maintain Edit Policies.
The following provides an overview of these different approaches.

***
The following criteria are used to compare different Editpolicy implementations:
1. Constraint language
    * How are policy rules written?
      * modifying the editors sourcecode?
      * declaration in separate editpolicy files?

2. Modularity
    * Can policies be split up in separate modules?

3. Conflict awareness
    * Can conflicting policies be identified?

4. Configuration Dependent
    * Are policies evaluated based on a feature configuration?

5. Compilation Required
    * Expression need to be compiled before execution

|           | Constraint language |   Modularity    | Conflict awareness | Configuration dependent | Compilation required |
|-----------| ---------------------------------------------------|-----------------|--------------------|-------------------------|-----|
|     GEF   |      Java Code      |         No      |             No     |            No           | Yes |
|  Graphiti |      Java Code      |         No      |             No     |            No           | Yes  |
| GMF/Sirius| Aceleo/AQL, +java-access (GUI Editor) | No file level modularity |      No     | with custom expressions | No  |
|  FRaMED-1 | custom DSL, based on custom Model | No, only one DSL file  | No   |     Yes          | Yes |
|  FRaMED-2 | custom DSL, based on custom Model | Yes, separate DSL files | Yes  |     Yes          | Yes |

![](https://raw.githubusercontent.com/nullsub/framed_editpolicy/master/editors.png)

## Implementation in FRaMED-2
* Editpolices are written in a [cusom DSL](https://github.com/Eden-06/EditpolicyDSL).
  * No changes to sourcecode necessary when changing editpolicies.
* Editpolicies can be written in separate files.
  * Supports File/Package based modularization.

### DSL:
Policies are grouped by their actions (Create/Add/Reconnect/Start Fulfillment/Compartment).
When an action is executed (e.g an Compartment is Created), all editpolicies corresponding to this action (Create Compartment) are ORed and checked.

### DSL Syntax:
The following is an example for an editpolicy which allows Add and Create of CompartmentTypes.
`Add CompartmentType (Compartment_Types) when !InType(CompartmentType);`

`Create CompartmentType (Compartment_Types) when !InType(CompartmentType);`

### DSL semantics:
Constraints for each action are ORed and checked.
Reordering editpolicies or moving editpolicies to separate files has no impact on the way the rules are evaluated.

### underlying model for DSL
![](https://raw.githubusercontent.com/Eden-06/FRaMED-2.0/feature-editpolicy/org.framed.iorm.editpolicymodel/EditpolicymodelDiagram.png)

### Validation of Editpolices
Editpolicies can be validated to find the following errors and problems in rules:
Prüfen ob alle Policies notwendig sind:
1. Exist rules which subsume other rules?

        Rule1:  ACTION X (f1) when c1;
        Rule2:  ACTION X (f2) when c2;
        Rule1 is obsolete and can be removed if:
                f1 subsumes f2
                and
                c1 subsumes c2
   
2. Are all feature- and constraintexpressions satisfiable?

