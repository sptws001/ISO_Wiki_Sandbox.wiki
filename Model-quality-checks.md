# Model quality checks and implementation

The following list of quality checks has been developed by teams and are available for use to imrpvoe model quality and productivity during and following the model development process. The list of checks and tools will continue to evolve over time.

| Model entity type   |    Attribute    |  Quality Check |  Notes  |  Tool  | Implementation Mechanism |
|:----------|:----------|:----------|:----------||:----------|:----------|
| EaElement | Name | An element must not have the same name as a second component in the same package. |  | val_package_is_namespace | ModelSearch |
| EaElement | General | Author, version and status have been set correctly on all elements and diagrams (script). |  |  |  |
| UmlClass | Definition | A class must have a definition. |  | val_class_definition | ModelSearch |
| UmlClass | Name | A class must have a name. | A class name must begin with a capital letter, must not contain spaces, and must not begin with a digit. | val_class_name | ModelSearch |
| UmlClass | Scope | Scope on a class must always be Public. |  | val_class_scope | ModelSearch |
| UmlAttribute | Definition | An attribute must have a definition. |  | val_attribute_definition | ModelSearch |
| UmlAttribute | Name | An attribute must have a name | A name of an attribute of a class or data type should not contain spaces and should not start with a digit. If the name starts with a capital letter, it should be followed by a small letter. | val_attribute_name | ModelSearch |
| UmlAttribute | Type | An attribute type must be one of the following types: an ISO type, a custom and existing data type or a custom and existing enumeration. |  | val_attribute_type | ModelSearch |
| UmlAttribute | Name | An attributes in a class must have a unique name within the context of that class. |  | VAL Validate property names and roles | ModelScript |
| UmlAttribute | Scope | Scope on an attribute must always be Public. |  | val_attribute_scope | ModelSearch |
| UmlPackage | Name | A package name must start with a capital letter and must not contain spaces. |  | val_package_name | ModelSearch |
| UmlPackage | Presence | A dependency (Usage) to another package must be indicated in a package diagram. |  | VAL Validate package dependencies | ModelScript |
| UmlRelationship | Navigation | An association or aggregation must be navigable in at least one direction. |  | val_connector_end_navigability | ModelSearch |
| UmlRelationship | Name | An association or aggregation must have a name. | The name of an association or aggregation shall not contain spaces. | val_connector_name | ModelSearch |
| UmlRelationship | Navigation | Reading direction must be stated on an association / aggregation / composition. |  | VAL Validate association reading order | ModelScript |
| UmlRelationshipEnd | Definition | A relationship end must have a definition. |  | val_connector_end_definition | ModelSearch |
| UmlRelationshipEnd | Multiplicity | A relationship end must have a multiplicity. |  | val_connector_end_multiplicity | ModelSearch |
| UmlRelationshipEnd | Name | A relationship end must have a name. | The name should not contain spaces and should not start with a digit. If the name starts with a large letter, it should followed by a small letter. | val_connector_end_name | ModelSearch |
| UmlDataType | Definition | A data type must have a definition. |  | val_class_definition | ModelSearch |
| UmlDataType | Name | A data type must have a name. | A data type name must begin with a capital letter, must not contain spaces, and must not begin with a digit. | val_class_name | ModelSearch |
| UmlDataType | Scope | Scope on a data type must always be Public. |  | val_class_scope | ModelSearch |
| UmlEnumeration | Value | A value in an enumeration must be a "literal" (checkbox Is Literal in EA). |  | val_enumeration_attributes_literals | ModelSearch |
| UmlEnumeration | Definition | An enumeration must have a definition. |  | val_class_definition | ModelSearch |
| UmlEnumeration | Name | An enumeration must have a name. | An enumeration name must begin with a capital letter, must not contain spaces, and must not begin with a digit. | val_class_name | ModelSearch |
| UmlEnumeration | Scope | Scope on an enumeration must always be Public. |  | val_class_scope | ModelSearch |