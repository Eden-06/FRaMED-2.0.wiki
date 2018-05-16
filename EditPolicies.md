## What are Edit Policies
Edit Policies are Rules responsible for user actions. Edit Policies are queried whether a user action is allowed to be executed or not. User actions can be:
* Create
* Delete
* Move
* Select

of Objects/Shapes/Relations.

### Example:
Simple Edit Policy in pseudo code:
~~~~
canConnectInheritence() {
    //do not allow Cyclic inheritence
    return !isCyclic(inheritance);
}
~~~~

In FRaMED, Edit Policies depend on a feature Configuration. This configuration can be changed by the user during runtime.
Having Edit Policy Rules in java, makes it diffuclt to maintain and editing/update lots of EditPolicy rules.

FRaMED, Sirius, GMF and EuGENia use different approaches to write and maintain Edit Policies.
The following provides an overview of these different approaches.

***
The following criteria are used to compare different Editpolicy implementations:
1. Expressiveness
    * What kind of expressions can be evaluated?

2. Changeability
    * How are policies configured?
    * Possibilities:
      * modifying the editors sourcecode.
      * configuration via separate configuration file.

2. Extensibility
    * How can policies be extended?
    * Possibilities:
      * Existing policies need to be replaced.
      * Multiple policies for one feature can be configured.

3. Modularity
    * Can policies be split up in separate modules?

4. Conflict awareness
    * can conflicting policies be identified?

5. Uses Feature Configuration
    * are policies are evaluated based on feature configuration?

***

|            | Expressiveness  | Changeability |   Extensibility  |    Modularity     | Conflict awareness | Feature Configuration | 
|------------| --------------- |---------------| -----------------|------------------------|-------|-----|
|     GEF    |  any, Java Code |  Sourcecoude  | Fully extensible | using separate classes |  No   | No  |
|  graphiti  |  any, Java Code |  Sourcecoude  | Fully extensible | using separate classes |  No   | No  |
| GMF/Sirius |  any, Java Code |  Sourcecoude  | Fully extensible | using separate classes |  No   | No  |
|FRaMED-1 DSL|  custom DSL     |  DSL-Editor   | Fully extensible | No, only one DSL file  | Todo  | Yes |
|FRaMED-2 DSL|  custom DSL     |  DSL-Editor   | Fully extensible | Yes, separate DSL files | Todo  | Yes |

![](https://raw.githubusercontent.com/nullsub/framed_editpolicy/master/editors.png)


### DSL considerations
example Policy:
### old FRaMED-1 syntax
~~~~
p3_behavior : !(CommandName ORMAttributeOperationCreate && ParentType CompartmentType)
~~~~

## notes
added to following funcions:

canDirectEdit(IDirectEditingContext editingContext)

*       TODO

canStartConnection:

*       TODO source, target type 

canReconnect:

*       TODO
canCreate:
* 	DataTypePattern::canCreate ICreateContext
* 	AttributePattern::canCreate ICreateContext
* 	CompartmentTypePattern::canCreate ICreateContext
* 	GroupPattern::canCreate ICreateContext
* 	ModelPattern::canCreate ICreateContext
* 	NaturalTypePattern::canCreate ICreateContext
* 	OperationTypePattern::canCreate ICreateContext
* 	RoleTypePattern::canCreate ICreateContext
* 	FulfillmentPattern::canCreate ICreateConnectionContext
* 	InheritancePattern::canCreate ICreateConnectionContext
* 	RelationshipPattern::canCreate ICreateConnectionContext
* 	AbstractInterRelationshipConstraintPattern::canCreate ICreateConnectionContext
* 	AbstractIntraRelationshipConstraintPattern::canCreate ICreateContext
* 	AbstractRoleConstraintPattern::canCreate ICreateConnectionContext

canAdd:
* 	FulfillmentPattern
* 	InheritancePattern
* 	RelationshipPattern
* 	RelationshipExclusionConstraintPattern
* 	RelationshipImplicationConstraintPattern

* 	For all in folder:
* 		AbstractInterRelationshipConstraintPattern
* 		AbstractIntraRelationshipConstraintPattern
* 		AbstractRoleConstraintPattern

* 	AttributeOperationCommonPattern
* 	CompartmentTypePattern
* 	GroupPattern
* 	DataTypePattern
* 	ModelPattern
* 	NaturalTypePattern
* 	RoleTypePattern

canDelete:
*       notNeeded

## Beschreibungen von Edit Policies in separaten Modulen
* Aufteilen der Policies in Action und Constraints.
* Policies werden mit OR verknüpft

Policies werden anhand ihrer Action (Create/Add/Reconnect/Start Fulfillment/Inheritance) gruppiert.
Beim Prüfen einer Action werden die Constrains aller Module OR verknüpft

Falls Regeln eingeschränkt werden sollen (AND Verknüpfung), kann das Keyword override genutzt werden.

### Beispiel:
Im default Module wird Fulfillment von NaturalType zu CompartmentType erlaubt.
In Module2 und Module3 werden noch DataType und CompartmentType als Source erlaubt.

DefaultModule

        Create Fulfillment {
            true => isStepOut() and isSource(NaturalType) and isTarget(CompartmentType)
        }

Module2
        Create Fulfillment {
            FEATURE_X => isStepOut() and isSource(DataType) and isTarget(CompartmentType)
        }

Module3

        Create Fulfillment {
            FEATURE_Y => isStepOut() and isSource(CompartmentType) and isTarget(CompartmentType)
        }


![](https://raw.githubusercontent.com/Eden-06/FRaMED-2.0/feature-editpolicy/org.framed.iorm.editpolicymodel/EditpolicymodelDiagram.png)
