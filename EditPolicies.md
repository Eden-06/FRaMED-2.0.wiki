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

### Edit Policies in FRaMED

### Edit Policies in Eclipse Sirius

### Edit Policies in Eclipse GMF

### Edit Policies in Eclipse EuGENia

### DSL considerations
example Policy:
### old FRaMED-1 syntax
~~~~
p3_behavior : !(CommandName ORMAttributeOperationCreate && ParentType CompartmentType)
~~~~

## notes
added to following funcions:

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
* 	FulfilmentPattern::canCreate ICreateConnectionContext
* 	InheritancePattern::canCreate ICreateConnectionContext
* 	RelationshipPattern::canCreate ICreateConnectionContext
* 	AbstractInterRelationshipConstraintPattern::canCreate ICreateConnectionContext
* 	AbstractIntraRelationshipConstraintPattern::canCreate ICreateContext
* 	AbstractRoleConstraintPattern::canCreate ICreateConnectionContext

canAdd:
* 	FulfilmentPattern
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


## AQL
https://www.eclipse.org/acceleo/documentation/aql.html

