# CDIF Data Description Profile — Implementation Guide

# Table of contents

- [1. Purpose and scope](#1-purpose-and-scope)
- [2. Conformance](#2-conformance)
- [Classes](#classes)
  - [schema:Dataset](#schemadataset)
  - [schema:DataDownload](#schemadatadownload)
  - [cdi:TabularTextDataSet](#cditabulartextdataset)
  - [cdi:StructuredDataSet](#cdistructureddataset)
  - [cdi:InstanceVariable](#cdiinstancevariable)
  - [cdif:SentinelValueDomain, cdif:SubstantiveValueDomain](#cdifsentinelvaluedomain-cdifsubstantivevaluedomain)
  - [cdif:EnumerationDomain](#cdifenumerationdomain)
  - [cdif:Codelist](#cdifcodelist)
  - [cdi:ValueAndConceptDescription](#cdivalueandconceptdescription)
  - [cdi:Statistics](#cdistatistics)
  - [cdi:CategoryStatistics](#cdicategorystatistics)
  - [cdi:StatisticsCollection](#cdistatisticscollection)
  - [cdif:PhysicalMapping](#cdifphysicalmapping)
  - [cdif:TextMapping](#cdiftextmapping)
  - [cdif:LocatorMapping](#cdiflocatormapping)
- [Value types](#value-types)
  - [cdifConceptOrTerm](#cdifconceptorterm)
  - [cdifConceptOrTermOrString](#cdifconceptortermorstring)
- [Validation](#validation)
- [Provenance of the artefacts](#provenance-of-the-artefacts)

## 1. Purpose and scope

[^ Back to TOC](#table-of-contents)

The **CDIF Data Description profile** (`cdifDataDescription`) documents the *internal structure of a dataset's values* so that the data can be understood and integrated, not merely discovered. It builds on the CDIF discovery foundation and adds constraints that describe the variables a dataset measures, how those variables map to the physical file, the dataset's keys, and summary statistics. 

This profile is combined with core, discovery and data description profiles in these document specifications:

- **doc-discoverydatadescription** — core + discovery + data description.
- **doc-discoverydatadescriptionstructure** — core + discovery + data description + data-structure (keys, components, foreign keys).

This guide documents the profile's added constraints; consult those repositories for end-to-end examples.

## 2. Conformance

[^ Back to TOC](#table-of-contents)

An instance document that includes this profile must declare conformance:

```json
"schema:subjectOf": {
  "@id": "https://example.org/metadata/record-1",
  "@type": ["schema:Dataset"],
  "schema:additionalType": [{"@id": "dcat:CatalogRecord"}],
  "schema:about": {"@id": "https://example.org/dataset/1"},
  "dcterms:conformsTo": [
    {"@id": "https://w3id.org/cdif/core/2.0"},
    {"@id": "https://w3id.org/cdif/data_description/2.0"}
  ]
}
```
A record conforming to several profiles lists every profile IRI in dcterms:conformsTo. A record that uses this module through the DiscoveryDataDescription composite must also declare https://w3id.org/cdif/core/2.0 and https://w3id.org/cdif/discovery/2.0.

schema:variableMeasured is required. A record that declares data_description/2.0 conformance, as shown above, describes at least one variable, and a record whose schema:variableMeasured is non-empty must declare it. Each variable must be typed cdi:InstanceVariable.

See also [graphical presentation of Data Description Profile](https://cross-domain-interoperability-framework.github.io/metadataBuildingBlocks/cdif-uml-model/CDIFDataDescription/index.html)

# Classes

[^ Back to TOC](#table-of-contents)

The profile adds properties to two classes defined by the Core profile, `schema:Dataset` and `schema:DataDownload`, and defines the classes that describe a dataset's variables, their value domains, summary statistics and physical mappings.

|class|`@type` token|role|
|-|-|-|
|[schema:Dataset](#schemadataset)|`schema:Dataset`|The root dataset. This profile adds the variables measured, the primary key and dataset-level statistics.|
|[schema:DataDownload](#schemadatadownload)|`schema:DataDownload`|A distribution of the dataset. This profile adds the physical mappings and the character set.|
|[cdi:TabularTextDataSet](#cditabulartextdataset)|`cdi:TabularTextDataSet` (on a `schema:DataDownload`)|A distribution that is a delimited or fixed-width text file.|
|[cdi:StructuredDataSet](#cdistructureddataset)|`cdi:StructuredDataSet` (on a `schema:DataDownload`)|A distribution that is a structured (hierarchical) document such as XML or JSON.|
|[cdi:InstanceVariable](#cdiinstancevariable)|`cdi:InstanceVariable` (with `schema:PropertyValue` or `schema:PropertyValueSpecification`)|A variable the dataset measures. The item type of `schema:variableMeasured`.|
|[cdif:SentinelValueDomain](#cdifsentinelvaluedomain-cdifsubstantivevaluedomain)|`cdif:SentinelValueDomain`|The sentinel values a variable may take. The value of `cdif:takesSentinelValuesFrom`.|
|[cdif:SubstantiveValueDomain](#cdifsentinelvaluedomain-cdifsubstantivevaluedomain)|`cdif:SubstantiveValueDomain`|The valid, meaningful values of a variable. The value of `cdif:takesSubstantiveValuesFrom`.|
|[cdif:EnumerationDomain](#cdifenumerationdomain)|`cdif:EnumerationDomain`|A wrapper documenting a codelist as an enumerated value domain. The value of `cdif:takesValuesFrom`.|
|[cdif:Codelist](#cdifcodelist)|`skos:ConceptScheme`|The codelist an enumeration domain references. Defined by the Codelist profile.|
|[cdi:ValueAndConceptDescription](#cdivalueandconceptdescription)|`cdi:ValueAndConceptDescription`|A formal description of a set of values. The value of `cdif:isDescribedBy` on a value domain.|
|[cdi:Statistics](#cdistatistics)|`cdi:Statistics`|A bundle of Statistic value objects.|
|[cdi:CategoryStatistics](#cdicategorystatistics)|`cdi:CategoryStatistics`|Statistics for one Category of a variable.|
|[cdi:StatisticsCollection](#cdistatisticscollection)|`cdi:StatisticsCollection`|A group of Statistics nodes.|
|[cdif:PhysicalMapping](#cdifphysicalmapping)|`cdif:PhysicalMapping`|How one variable is represented in a distribution. The item type of `cdif:hasPhysicalMapping`.|
|[cdif:TextMapping](#cdiftextmapping)|`cdif:TextMapping`|A physical mapping for delimited or fixed-width text.|
|[cdif:LocatorMapping](#cdiflocatormapping)|`cdif:LocatorMapping`|A physical mapping that locates a value in a structured document.|

Values that are structures rather than classes in their own right — `cdifConceptOrTerm` and `cdifConceptOrTermOrString` — are described under [Value types](#value-types).

## schema:Dataset

[^ Back to TOC](#table-of-contents)

A Data Description record adds the following properties on the root schema:Dataset class:

|property|cardinality|content|
|-|-|-|
|`schema:variableMeasured`|**Required**, repeatable|array of [cdi:InstanceVariable](#cdiinstancevariable) (at least one when the record declares data_description/2.0)|
|`cdif:hasPrimaryKey`|Optional|inline cdif:PrimaryKey or object reference|
|`cdif:statistics`|Optional, repeatable|array of [cdi:Statistics](#cdistatistics), [cdi:CategoryStatistics](#cdicategorystatistics) or [cdi:StatisticsCollection](#cdistatisticscollection), inline or object reference|

### cdif:hasPrimaryKey

* **Cardinality:** Optional
* **Content:** inline cdif:PrimaryKey or object reference
* **Description:** the value is an object reference to a cdif:PrimaryKey, or an inline cdif:PrimaryKey. The cdif:PrimaryKey is an ordered set of cdi:InstanceVariables that uniquely identify a data instance. Each variable is named by a cdi:ComponentPosition wrapper carrying cdif:indexes (an `@id` reference to the variable -- an inline variable definition is **not** permitted) and cdif:value (the 1-based position in the key, default `1`). The cdif:PrimaryKey object is a profile of the canonical DDI-CDI PrimaryKey structure. The DataStructure profile uses the same cdif:PrimaryKey for its primary and foreign keys, but there the referenced variables are RepresentedVariables rather than InstanceVariables.

### cdif:statistics

* **Cardinality:** Optional, Repeatable
* **Content:** array of [cdi:Statistics](#cdistatistics), [cdi:CategoryStatistics](#cdicategorystatistics) or [cdi:StatisticsCollection](#cdistatisticscollection), inline or object reference
* **Description:** summary statistics for the dataset: each entry is a **cdi:Statistics** bundle, **cdi:CategoryStatistics**, or a **cdi:StatisticsCollection**, given inline or as an `@id` reference to a node declared elsewhere in the document.

### schema:variableMeasured

* **Cardinality:** Required, Repeatable
* **Content:** array of [cdi:InstanceVariable](#cdiinstancevariable) (at least one when the record declares data_description/2.0)
* **Description:** The DataDescription profile add **cdi:InstanceVariable** as a type for the schema:variableMeasured property. If the DataDescription profile is composed with the Discovery profile, the schema @type will include both schema:PropertyValue and cdi:InstanceVariable. 

## schema:DataDownload

[^ Back to TOC](#table-of-contents)

Distribution-level characterisation — properties describing the physical file(s) on `schema:distribution` (e.g. character set, content size).

|property|cardinality|content|
|-|-|-|
|`cdif:hasPhysicalMapping`|Required if the distribution is also typed `cdi:TabularTextDataSet`, otherwise Optional; repeatable|array of [cdif:PhysicalMapping](#cdifphysicalmapping), [cdif:TextMapping](#cdiftextmapping) or [cdif:LocatorMapping](#cdiflocatormapping)|
|`cdif:characterSet`|Optional|string|

### cdif:hasPhysicalMapping

* **Cardinality:** Required if the distribution is also typed `cdi:TabularTextDataSet`, otherwise Optional; Repeatable
* **Content:** array of [cdif:PhysicalMapping](#cdifphysicalmapping), [cdif:TextMapping](#cdiftextmapping) or [cdif:LocatorMapping](#cdiflocatormapping)
* **Description:** Per-field physical mappings linking the variable measured to the physical representation in the file - column index, format, physical data type, null sequence, etc. Each item is a cdifPhysicalMapping or one of its specialisations (cdifTextMapping for tabular text, cdifLocatorMapping for structured data); the dataset-type branches below tighten the item type.

**Note on file-size properties.** Earlier drafts defined `cdif:fileSize` / `cdif:fileSizeUofM`; these have been removed. Use `schema:contentSize` (a **string**) on the distribution instead.

### cdif:characterSet

* **Cardinality:** Optional
* **Content:** string
* **Description:** The character set used in the distribution (e.g., UTF-8, ASCII).

A schema:DataDownload distribution should additionally be typed cdi:PhysicalDataSet or one of its subclasses, cdi:TabularTextDataSet or cdi:StructuredDataSet (not enforced by the JSON Schema). The two subclasses add the following.

## cdi:TabularTextDataSet

[^ Back to TOC](#table-of-contents)

A distribution whose @type also contains cdi:TabularTextDataSet is a delimited or fixed-width text file (CSV, TSV, fixed-width). It **requires** cdif:hasPhysicalMapping (per-field mappings are cdif:TextMapping), and exactly one of cdif:isDelimited / cdif:isFixedWidth must be present with the value true (if the other is present it must be false; the cdif:isDelimited default of true does not count, so a delimited file states `cdif:isDelimited: true`). Optional layout properties: cdif:arrayBase (integer, default 1), cdif:commentPrefix (string), cdif:delimiter (string), cdif:escapeCharacter (string), cdif:hasHeader (boolean, default true), cdif:headerIsCaseSensitive (boolean, default false), cdif:headerRowCount (integer, default 1), cdif:isDelimited (boolean), cdif:isFixedWidth (boolean), cdif:lineTerminator (array of string), cdif:nullSequence (string), cdif:quoteCharacter (string, default `"`), cdif:skipBlankRows (boolean, default false), cdif:skipDataColumns (integer, default 0), cdif:skipInitialSpace (boolean), cdif:skipRows (integer, default 0), cdif:tableDirection {Auto, Ltr, Rtl}, cdif:textDirection {Auto, Inherit, Ltr, Rtl}, cdif:treatConsecutiveDelimitersAsOne (boolean, default false), cdif:trim {Both, End, Neither, Start}.

## cdi:StructuredDataSet

[^ Back to TOC](#table-of-contents)

A distribution whose @type also contains cdi:StructuredDataSet is a structured (hierarchical) document such as XML or JSON. It may carry cdif:encoding, the character encoding / serialisation of the document (e.g., utf-8, application/json; type: string). Its fields are located with cdif:LocatorMapping items in cdif:hasPhysicalMapping, or with index-based cdif:PhysicalMapping items.

## cdi:InstanceVariable

[^ Back to TOC](#table-of-contents)

A variable the dataset measures: each item of schema:variableMeasured is a cdi:InstanceVariable, typed also schema:PropertyValue or schema:PropertyValueSpecification.

|property|cardinality|content|
|-|-|-|
|`@id`|**Required**|string|
|`@type`|**Required**, repeatable|array of string|
|`schema:name`|**Required**|string|
|`cdif:qualifies`|Required if `cdif:role` is `Attribute`, otherwise Optional|object reference|
|`cdif:physicalDataType`|Optional|[cdifConceptOrTermOrString](#cdifconceptortermorstring)|
|`cdif:role`|Optional|string; Enumeration: {UnitIdentifier, Measure, Attribute, Dimension, Descriptor, ReferenceVariable}|
|`cdif:simpleUnitOfMeasure`|Optional|string|
|`cdif:usesConcept`|Optional, repeatable|array of [cdifConceptOrTermOrString](#cdifconceptortermorstring)|
|`cdif:isDefinedByRepresentedVariable`|Optional|object reference|
|`cdif:function`|Optional, repeatable|array of [cdifConceptOrTermOrString](#cdifconceptortermorstring)|
|`cdif:platformType`|Optional|[cdifConceptOrTermOrString](#cdifconceptortermorstring)|
|`cdif:source`|Optional|string or object reference|
|`cdif:isDescribedByStatisticsCollection`|Optional|**cdi:StatisticsCollection** or object reference|
|`cdif:describedUnitOfMeasure`|Optional|string, object reference, DefinedTerm, or skos:Concept|
|`cdif:takesSentinelValuesFrom`|Optional, repeatable|array of SentinelValueDomain or object reference to a SentinelValue Domain|
|`cdif:takesSubstantiveValuesFrom`|Optional|SubstantiveValueDomain or object reference to a SubstantiveValueDomain (not an array)|

### @id

* **Cardinality:** Required
* **Content:** string
* **Description:** URI identifier for the variable; the target of cdif:formatsInstanceVariable references in physical mappings and of cdif:indexes references in keys.

### @type

* **Cardinality:** Required, Repeatable
* **Content:** array of string
* **Description:** must contain cdi:InstanceVariable, and schema:PropertyValue or schema:PropertyValueSpecification. Additional types may be included.

### schema:name

* **Cardinality:** Required
* **Content:** string
* **Description:** string label associated with the variable in the dataset serialisation. The other schema:PropertyValue properties of a variable are described in the [Core profile PropertyValue table](https://github.com/Cross-Domain-Interoperability-Framework/profile-core/blob/main/CDIFCoreImplementationGuide.md#polymorphism-of-propertyvalue).

### cdif:physicalDataType

* **Cardinality:** Optional
* **Content:** [cdifConceptOrTermOrString](#cdifconceptortermorstring)
* **Description:** Identifier or name for the data type concept. A single value wherever it appears — on a variable(`cdi:InstanceVariable`) and on a physical mapping alike. The value may be a plain string (e.g. `"xsd:decimal"`)or a cdifConceptOrTerm.

### cdif:role

* **Cardinality:** Optional
* **Content:** string; Enumeration: {UnitIdentifier, Measure, Attribute, Dimension, Descriptor, ReferenceVariable}
* **Description:** Specifies the role this variable plays in a data structure. UnitIdentifier names the unit a row describes; Measure holds observed/derived values; Attribute qualifies an observation; Dimension addresses a cell in a multi-dimensional cube; Descriptor names the variable that a Reference column records values for (long format); ReferenceVariable holds those recorded values.

### cdif:simpleUnitOfMeasure

* **Cardinality:** Optional
* **Content:** string
* **Description:** The unit in which the data values are measured (kg, pound, euro), expressed as a simple string, in cases where no additional information is available (in the legacy system)or needed (as in the case of broad agreement within the community of use [i.e., ISOcountry codes, currencies, etc. in SDMX]). Use cdif:describedUnitOfMeasure if there is a unit of measure definition from a published vocabulary that can be cited.

### cdif:usesConcept

* **Cardinality:** Optional, Repeatable
* **Content:** array of [cdifConceptOrTermOrString](#cdifconceptortermorstring)
* **Description:** The concept(s) this variable measures or represents: a string, an @id reference, a schema:DefinedTerm or an inline skos:Concept. Narrower than schema:propertyID, which names the property a PropertyValue states. Not a link to a RepresentedVariable: to link the variable to a RepresentedVariable, use cdif:isDefinedByRepresentedVariable. Named cdif:uses until 2026-12-01.

### cdif:isDefinedByRepresentedVariable

* **Cardinality:** Optional
* **Content:** object reference
* **Description:** The RepresentedVariable this InstanceVariable instantiates, typically one defined for the CDIF Data Structure profile. An object reference only (`@id`, nothing else): the represented-variable-level properties are defined once on the RepresentedVariable, so when this property is present the InstanceVariable may **not** also declare cdif:takesSubstantiveValuesFrom, cdif:takesSentinelValuesFrom, cdif:hasIntendedDataType, cdif:describedUnitOfMeasure, cdif:unitOfMeasureKind, cdif:measures, cdif:externalDefinition, cdif:usesConcept or cdif:definition.

### cdif:function

* **Cardinality:** Optional, Repeatable
* **Content:** array of [cdifConceptOrTermOrString](#cdifconceptortermorstring)
* **Description:** Immutable characteristic of the variable such as geographic designator, weight, temporal designation, etc.

### cdif:platformType

* **Cardinality:** Optional
* **Content:** [cdifConceptOrTermOrString](#cdifconceptortermorstring)
* **Description:** The application or technical system context in which the variable has been realised, typically a statistical processing package or processing environment.

### cdif:source

* **Cardinality:** Optional
* **Content:** string or object reference
* **Description:** Reference capturing provenance information for this InstanceVariable, either a string citation or object reference to the source resource.

### cdif:isDescribedByStatisticsCollection

* **Cardinality:** Optional
* **Content:** **cdi:StatisticsCollection** or object reference
* **Description:** A StatisticsCollection holding summary / category statistics for this InstanceVariable.

### cdif:describedUnitOfMeasure

* **Cardinality:** Optional
* **Content:** string, object reference, DefinedTerm, or skos:Concept
* **Description:** The unit in which the data values are measured, expressed as a controlled-vocabulary entry. For a plain-string unit, use cdif:simpleUnitOfMeasure instead.

### cdif:qualifies

* **Cardinality:** Required if `cdif:role` is `Attribute`, otherwise Optional
* **Content:** object reference
* **Description:** reference to an instance variable defined for this dataset. Required when cdif:role is 'Attribute'; should not be used otherwise.

### cdif:takesSentinelValuesFrom

* **Cardinality:** Optional, Repeatable
* **Content:** array of SentinelValueDomain or object reference to a SentinelValue Domain
* **Description:** an enumerated domain that specifies possible sentinel values used by a variable. Sentinel values are special values used to indicate various invalid conditions for a variable, e.g. below detection, missing value.

### cdif:takesSubstantiveValuesFrom

* **Cardinality:** Optional
* **Content:** SubstantiveValueDomain or object reference to a SubstantiveValueDomain (not an array)
* **Description:** Specification of the set of valid, meaningful values for a variable. Might be an enumeration/controlled vocabulary, a numeric limit, or constraints on strings - e.g. length, regular expressions. A single SubstantiveValueDomain or object reference to a SubstantiveValueDomain (not an array).

## cdif:SentinelValueDomain, cdif:SubstantiveValueDomain

[^ Back to TOC](#table-of-contents)

- value domain specifications are the same except for the @type values cdif:SentinelValueDomain and cdif:SubstantiveValueDomain respectively (@type is required)
- at least one of cdif:takesValuesFrom or cdif:recommendedDataType is required

|property|cardinality|content|
|-|-|-|
|`cdif:takesValuesFrom`|Choice-at least one of cdif:takesValuesFrom, cdif:recommendedDataType is required|[cdif:EnumerationDomain](#cdifenumerationdomain) or object reference|
|`cdif:recommendedDataType`|Choice-at least one of cdif:takesValuesFrom, cdif:recommendedDataType is required; repeatable|array of xsdDataTypes|
|`cdif:displayLabel`|Optional, repeatable|array of: string or language-tagged value (`@value` with `@language`)|
|`cdif:isDescribedBy`|Optional|[cdi:ValueAndConceptDescription](#cdivalueandconceptdescription) or object reference|

### cdif:takesValuesFrom

* **Cardinality:** Choice-at least one of cdif:takesValuesFrom, cdif:recommendedDataType is required
* **Content:** [cdif:EnumerationDomain](#cdifenumerationdomain) or object reference
* **Description:** value is a **cdif:EnumerationDomain** or an object reference to an EnumerationDomain. The enumeration domain is  wrapper for a cdif codelist object.

### cdif:displayLabel

* **Cardinality:** Optional, Repeatable
* **Content:** array of: string or language-tagged value (`@value` with `@language`)
* **Description:** A human-readable display label for the value domain.

### cdif:recommendedDataType

* **Cardinality:** Choice-at least one of cdif:takesValuesFrom, cdif:recommendedDataType is required; Repeatable
* **Content:** array of xsdDataTypes
* **Description:** The data type(s) that are recommended for use with this domain.

### cdif:isDescribedBy

* **Cardinality:** Optional
* **Content:** [cdi:ValueAndConceptDescription](#cdivalueandconceptdescription) or object reference
* **Description:** A **cdi:ValueAndConceptDescription** object or reference to a ValueAndConceptDescription. This is a formal description (ranges, patterns, classification level, expressions) of the values this domain admits.

## cdif:EnumerationDomain

[^ Back to TOC](#table-of-contents)

A wrapper acting as an extension point to allow a cdif Codelist  to be documented as enumerated value domain.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, repeatable|array of string|
|`schema:description`|Required if no `cdif:references`|string|
|`cdif:references`|Required if no `schema:description`|[cdif:Codelist](#cdifcodelist) or object reference|
|`schema:identifier`|Optional|schema.org Identifier|
|`schema:name`|Optional|string|
|`cdif:purpose`|Optional|string|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** array of string
* **Description:** must contain cdif:EnumerationDomain.

### schema:identifier

* **Cardinality:** Optional
* **Content:** schema.org Identifier
* **Description:** Identifier for this enumerated (categorical) domain.

### schema:name

* **Cardinality:** Optional
* **Content:** string
* **Description:** Label to identify this domain in user interfaces, if different from the Codelist name.

### schema:description

* **Cardinality:** Required if no `cdif:references`
* **Content:** string
* **Description:** Prose statement of the values this domain admits, so that a domain naming no codelist still says what it enumerates.

### cdif:references

* **Cardinality:** Required if no `schema:description`
* **Content:** [cdif:Codelist](#cdifcodelist) or object reference
* **Description:** a CDIF codelist (skos:ConceptScheme) or link to a codelist whose notation values define the allowed values of this enumeration domain.

### cdif:purpose

* **Cardinality:** Optional
* **Content:** string
* **Description:** Intent or reason for the Enumerated Domain.

## cdif:Codelist

[^ Back to TOC](#table-of-contents)

See [cdifCodelistProfile](https://github.com/Cross-Domain-Interoperability-Framework/profile-codelist/blob/main/CDIFCodelistImplementationGuide.md).    A controlled-vocabulary codelist implemented as a skos:ConceptScheme constrained for CDIF use. The scheme must have a resolvable @id and identify its top concepts via skos:hasTopConcept; each concept (CdifCodelistConcept) must have a resolvable @id, skos:inScheme, skos:prefLabel, and skos:notation. Hierarchical concepts must declare both skos:narrower (for JSON tree traversal) and skos:broader (for upward navigation) where hierarchy exists.

## cdi:ValueAndConceptDescription

[^ Back to TOC](#table-of-contents)

A Formal description of a set of values.

|property|cardinality|content|
|-|-|-|
|`cdif:classificationLevel`|Optional|Enumeration {Continuous, Interval, Nominal, Ordinal, Ratio}|
|`cdif:description`|Optional|string|
|`cdif:formatPattern`|Optional|string|
|`cdif:logicalExpression`|Optional|string|
|`cdif:maximumValueExclusive`|Optional|string|
|`cdif:maximumValueInclusive`|Optional|string|
|`cdif:minimumValueExclusive`|Optional|string|
|`cdif:minimumValueInclusive`|Optional|string|
|`cdif:regularExpression`|Optional|string|

### cdif:classificationLevel

* **Cardinality:** Optional
* **Content:** Enumeration {Continuous, Interval, Nominal, Ordinal, Ratio}
* **Description:** Indicates the type of relationship, nominal, ordinal, interval, ratio, or continuous. Use where appropriate for the representation type.

### cdif:description

* **Cardinality:** Optional
* **Content:** string
* **Description:** A description of the value restrictions for this domain in human-readable language.

### cdif:formatPattern

* **Cardinality:** Optional
* **Content:** string
* **Description:** A pattern for a number as described in Unicode Locale Data Markup Language (LDML) (http://www.unicode.org/reports/tr35/tr35.html) Part 3: Numbers (http://www.unicode.org/reports/tr35/tr35-numbers.html#Number_Format_Patterns) and Part 4. Dates (http://www.unicode.org/reports/tr35/tr35-dates.html#Date_Format_Patterns). Examples would be #,##0.### to describe the pattern for a decimal number, or yyyy.MM.ddTHH:mm:ss zzz for a datetime pattern..

### cdif:logicalExpression

* **Cardinality:** Optional
* **Content:** string
* **Description:** A logical expression where the values of "x" making the expression true are the members of the set of valid values. For example, "(all reals x such that x > 0)" describes the real numbers greater than 0.

### cdif:maximumValueExclusive

* **Cardinality:** Optional
* **Content:** string
* **Description:** A string denoting the maximum possible value (excluding this value). From the W3C  Recommendation "Metadata Vocabulary for Tabular Data" section 5.11.2: "maxExclusive: An atomic property that contains a single number or string that is the maximum valid value (exclusive). The value of this property becomes the maximum exclusive annotation for the described datatype. See Value Constraints in [tabular-data-model](https://www.w3.org/TR/tabular-metadata/) for details."

### cdif:maximumValueInclusive

* **Cardinality:** Optional
* **Content:** string
* **Description:** A string denoting the maximum possible value (including this value). From the W3C  Recommendation "Metadata Vocabulary for Tabular Data" section 5.11.2: "maximum: An atomic property that contains a single number or string that is the maximum valid value (inclusive); equivalent to maxInclusive. The value of this property becomes the maximum annotation for the described datatype. See Value Constraints in [tabular-data-model](https://www.w3.org/TR/tabular-metadata/) for details."

### cdif:minimumValueExclusive

* **Cardinality:** Optional
* **Content:** string
* **Description:** A string denoting the minimum possible value (excluding this value) (see above for origin).

### cdif:minimumValueInclusive

* **Cardinality:** Optional
* **Content:** string
* **Description:** A string denoting the minimum possible value (including this value) (see above for origin).

### cdif:regularExpression

* **Cardinality:** Optional
* **Content:** string
* **Description:** A [regular expression](https://en.wikipedia.org/wiki/Regular_expression) that defines the valid syntax for valid value strings.

## cdi:Statistics

[^ Back to TOC](#table-of-contents)

A named bundle of one or more Statistic value objects for an instance      variable, optionally weighted. A per-category result is a [cdi:CategoryStatistics](#cdicategorystatistics), which sits beside the Statistics in the same [cdi:StatisticsCollection](#cdistatisticscollection).

|property|cardinality|content|
|-|-|-|
|`cdif:statistic`|**Required**, repeatable|array of Statistic value objects, at least one|
|`cdif:typeOfStatistic`|Optional|[cdifConceptOrTermOrString](#cdifconceptortermorstring)|
|`cdif:hasWeight`|Optional|object reference|
|`cdif:appliesTo`|Optional, repeatable|array of object reference, at least one|

### cdif:typeOfStatistic

* **Cardinality:** Optional
* **Content:** [cdifConceptOrTermOrString](#cdifconceptortermorstring)
* **Description:** Controlled-vocabulary entry naming the kind of statistic — e.g. mean, median, count, sum, stdDev. Value is a string, object reference, schema:DefinedTerm or skos:Concept ([cdifConceptOrTermOrString](#cdifconceptortermorstring)).

### cdif:statistic

* **Cardinality:** Required, Repeatable
* **Content:** array of Statistic value objects, at least one
* **Description:** Ordered list of Statistic value objects carried by this bundle. Order is significant — consumers MAY rely on array position. The Statistic value object represents a single computed value (mean, count, median, etc.), with optional computationBase and typeOfNumericValue.

### cdif:hasWeight

* **Cardinality:** Optional
* **Content:** object reference
* **Description:** The InstanceVariable whose values were used as weights when computing the Statistic entries: a single object reference (@id) to a variable declared in schema:variableMeasured. An inline variable is not permitted.

### cdif:appliesTo

* **Cardinality:** Optional, Repeatable
* **Content:** array of object reference, at least one
* **Description:** CDIF addition (not in canonical DDI-CDI): the InstanceVariable(s) this Statistics bundle summarises — the per-bundle "what these numbers describe" link. When a Statistics node sits inside a StatisticsCollection that indexes more than one variable, cdif:appliesTo disambiguates which variable each bundle describes. Value is an array (at least one item) of object references (@id) to InstanceVariables declared in schema:variableMeasured; inline variables are not permitted. 

## cdi:CategoryStatistics

[^ Back to TOC](#table-of-contents)

Statistics for a specific Category of an instance variable within a data set. A specialization of [cdi:Statistics](#cdistatistics): it has every Statistics property and adds `cdif:for`. It is a member of a [cdi:StatisticsCollection](#cdistatisticscollection), beside the Statistics bundles. Maps a **Statistic** value object to a category concept. The Statistic value object represents a single computed value (mean, count, median, etc.), with optional computationBase and typeOfNumericValue.

|property|cardinality|content|
|-|-|-|
|`cdif:for`|**Required**|string, schema:DefinedTerm, skos:Concept or object reference ([cdifConceptOrTermOrString](#cdifconceptortermorstring))|
|`cdif:statistic`|**Required**, repeatable|array of Statistic value objects, at least one|
|`cdif:typeOfStatistic`|Optional|[cdifConceptOrTermOrString](#cdifconceptortermorstring)|
|`cdif:hasWeight`|Optional|object reference|
|`cdif:appliesTo`|Optional, repeatable|array of object reference, at least one|

### cdif:for

* **Cardinality:** Required
* **Content:** string, schema:DefinedTerm, skos:Concept or object reference ([cdifConceptOrTermOrString](#cdifconceptortermorstring))
* **Description:** The category this CategoryStatistics is for: a string, a defined term, a `skos:Concept`, or an `@id` reference to one.

### cdif:typeOfStatistic

* **Cardinality:** Optional
* **Content:** [cdifConceptOrTermOrString](#cdifconceptortermorstring)
* **Description:** Controlled-vocabulary entry naming the kind of statistic. Value is a string, object reference, schema:DefinedTerm or skos:Concept ([cdifConceptOrTermOrString](#cdifconceptortermorstring)).

### cdif:statistic

* **Cardinality:** Required, Repeatable
* **Content:** array of Statistic value objects, at least one
* **Description:** Per-category Statistic value objects: an array (at least one item) of inline Statistic value objects. A Statistic has no identity, so it cannot be given as an object reference.

### cdif:hasWeight

* **Cardinality:** Optional
* **Content:** object reference
* **Description:** The InstanceVariable whose values were used as weights: a single object reference (@id) to a variable declared in schema:variableMeasured. An inline variable is not permitted.

### cdif:appliesTo

* **Cardinality:** Optional, Repeatable
* **Content:** array of object reference, at least one
* **Description:** CDIF addition (not in canonical DDI-CDI): the InstanceVariable(s) this CategoryStatistics summarises — the "what these numbers describe" link. When a Statistics node sits inside a StatisticsCollection that indexes more than one variable, cdif:appliesTo disambiguates which variable each bundle describes. Value is an array (at least one item) of object references (@id) to InstanceVariables declared in schema:variableMeasured; inline variables are not permitted. 

## cdi:StatisticsCollection

[^ Back to TOC](#table-of-contents)

Groups one or more Statistics or CategoryStatistics nodes for an instance variable. A typical use is a dataset-level collection holding row-count / mean / stddev Statistics for each measured variable.

|property|cardinality|content|
|-|-|-|
|`cdif:hasStatistics`|**Required**, repeatable|array of [cdi:Statistics](#cdistatistics), [cdi:CategoryStatistics](#cdicategorystatistics) or object reference, at least one|
|`cdif:hasWeight`|Optional|object reference|
|`cdif:indexedBy`|Optional, repeatable|array of object reference, at least one|

### cdif:hasStatistics

* **Cardinality:** Required, Repeatable
* **Content:** array of [cdi:Statistics](#cdistatistics), [cdi:CategoryStatistics](#cdicategorystatistics) or object reference, at least one
* **Description:** Array (at least one item) of [cdi:Statistics](#cdistatistics) bundles and [cdi:CategoryStatistics](#cdicategorystatistics) nodes carried by this collection, each inline or an object reference (@id). 

### cdif:hasWeight

* **Cardinality:** Optional
* **Content:** object reference
* **Description:** The InstanceVariable whose values were used as weights: a single object reference (@id) to a variable declared in schema:variableMeasured. An inline variable is not permitted.

### cdif:indexedBy

* **Cardinality:** Optional, Repeatable
* **Content:** array of object reference, at least one
* **Description:** CDIF addition (not in canonical DDI-CDI): the InstanceVariable(s) the contained Statistics index— the collection-level coordinate space. Array (at least one item) of object references (@id) to InstanceVariables declared in schema:variableMeasured; inline variables are not permitted.

## cdif:PhysicalMapping

[^ Back to TOC](#table-of-contents)

Defines implementation-specific properties for the representation of a variable in a dataset. Uses 2026 DDI-CDI update flat per-column mapping structure.

|property|cardinality|content|
|-|-|-|
|`@type`|**Required**, Repeatable|string.uri; the list must include `cdif:PhysicalMapping`, `cdif:TextMapping` or `cdif:LocatorMapping`|
|`cdif:index`|Required if `@type` contains `cdif:TextMapping`, otherwise Optional|integer, minimum 0|
|`cdif:format`|Optional|string|
|`cdif:physicalDataType`|Optional|[cdifConceptOrTermOrString](#cdifconceptortermorstring)|
|`cdif:numberPattern`|Optional|string|
|`cdif:nullSequence`|Optional|string|
|`cdif:defaultValue`|Optional|string|
|`cdif:scale`|Optional|integer|
|`cdif:decimalPositions`|Optional|integer|
|`cdif:minimumLength`|Optional|integer|
|`cdif:maximumLength`|Optional|integer|
|`cdif:isRequired`|Optional|boolean|
|`cdif:formatsInstanceVariable`|Optional|object reference|

### @type

* **Cardinality:** Required, Repeatable
* **Content:** string.uri; the list must include `cdif:PhysicalMapping`, `cdif:TextMapping` or `cdif:LocatorMapping`
* **Description:** Type of the mapping. A column of a delimited or fixed-width text file is a `cdif:TextMapping`; a field located by a path in a structured file is a `cdif:LocatorMapping`; any other mapping is a `cdif:PhysicalMapping`.

### cdif:index

* **Cardinality:** Required if `@type` contains `cdif:TextMapping`, otherwise Optional
* **Content:** integer, minimum 0
* **Description:** Non-negative integer that orders the fields in the data structure (column number).

### cdif:format

* **Cardinality:** Optional
* **Content:** string
* **Description:** A format for number expressed as a string, or date format like YYYY/MM or MM-DD-YY.

### cdif:physicalDataType

* **Cardinality:** Optional
* **Content:** [cdifConceptOrTermOrString](#cdifconceptortermorstring)
* **Description:** identifier or name for the data type concept; string, object reference or concept.

### cdif:numberPattern

* **Cardinality:** Optional
* **Content:** string
* **Description:** Number format pattern for the field. Note that text-format properties (column width, decimal/digit-group separators, display label) are specified in a TextMapping subclass instance.

### cdif:nullSequence

* **Cardinality:** Optional
* **Content:** string
* **Description:** character string that flags a null value for this variable.

### cdif:defaultValue

* **Cardinality:** Optional
* **Content:** string
* **Description:** A default string indicating the value to substitute for an empty string.

### cdif:scale

* **Cardinality:** Optional
* **Content:** integer
* **Description:** DDI-CDI PhysicalMapping.scale. Neither this guide nor the schema describes it further.

### cdif:decimalPositions

* **Cardinality:** Optional
* **Content:** integer
* **Description:** number of decimal positions in a decimal number value.

### cdif:minimumLength

* **Cardinality:** Optional
* **Content:** integer
* **Description:** minimum number of characters in a string value.

### cdif:maximumLength

* **Cardinality:** Optional
* **Content:** integer
* **Description:** maximum number of characters in a string value.

### cdif:isRequired

* **Cardinality:** Optional
* **Content:** boolean
* **Description:** flag to indicate if value is required.

### cdif:formatsInstanceVariable

* **Cardinality:** Optional
* **Content:** object reference
* **Description:** Object reference to a variable defined in schema:variableMeasured.

## cdif:TextMapping

[^ Back to TOC](#table-of-contents)

Physical mapping for a variable in a delimited or fixed-width text dataset. Extends cdifPhysicalMapping with text-format properties (column width and number formatting).

|property|cardinality|content|
|-|-|-|
|`cdif:length`|Optional|integer|
|`cdif:defaultDecimalSeparator`|Optional|string|
|`cdif:defaultDigitGroupSeparator`|Optional|string|
|`cdif:displayLabel`|Optional, repeatable|array of: string or language-tagged value (`@value` with `@language`)|

### cdif:length

* **Cardinality:** Optional
* **Content:** integer
* **Description:** The column width if the tabular text is fixed width (TextMapping.length).

### cdif:defaultDecimalSeparator

* **Cardinality:** Optional
* **Content:** string
* **Description:** Decimal separator used when not otherwise specified (TextMapping.defaultDecimalSeparator).

### cdif:defaultDigitGroupSeparator

* **Cardinality:** Optional
* **Content:** string
* **Description:** Digit-group (thousands) separator (TextMapping.defaultDigitGroupSeparator).

### cdif:displayLabel

* **Cardinality:** Optional, Repeatable
* **Content:** array of: string or language-tagged value (`@value` with `@language`)
* **Description:** Human-readable text string for display. CDIF simplification (plain string) of DDI-CDI TextMapping.displayLabel, whose model type is LabelForDisplay. Per the cdi/cdif namespace policy a structured-string type simplified to a plain string is in the cdif namespace.

## cdif:LocatorMapping

[^ Back to TOC](#table-of-contents)

extends cdif:PhysicalMapping. Locates a variable's value(s) within a structured (hierarchical) dataset such as XML or JSON, via a locator expression (e.g., XPath or JSONPath). DDI-CDI LocatorMapping. Used in place of column-index/text mappings for cdi:StructuredDataSet distributions.

|property|cardinality|content|
|-|-|-|
|`cdif:locator`|**Required**|string|

### cdif:locator

* **Cardinality:** Required
* **Content:** string
* **Description:** Expression locating the variable's value(s) in the structured document (XPath, JSONPath, pointer, etc.).

# Value types

[^ Back to TOC](#table-of-contents)

## cdifConceptOrTerm

[^ Back to TOC](#table-of-contents)

a data type that can be an object reference, a schema:DefinedTerm, or a skos:Concept as defined in the cdif ConceptScheme profile. A plain string is not permitted. Used by cdif:describedUnitOfMeasure.

## cdifConceptOrTermOrString

[^ Back to TOC](#table-of-contents)

a data type that can be a plain string or a [cdifConceptOrTerm](#cdifconceptorterm) (object reference, schema:DefinedTerm or skos:Concept). The plain string is for legacy or single-word labels not yet bound to a vocabulary. Used by cdif:usesConcept, cdif:function, cdif:platformType, cdif:physicalDataType and cdif:typeOfStatistic.

# Validation

[^ Back to TOC](#table-of-contents)

- **JSON Schema** — `cdifDataDescriptionStructuredSchema.json` (Draft 2020-12).
- **SHACL** — `dataDescriptionRules.shacl`, a self-contained shapes graph merged from every composing building block plus the profile-level shapes.

```bash
python FrameAndValidate.py examples/exampleCdifDataDescription.json --validate \
  --schema cdifDataDescriptionStructuredSchema.json --frame cdifDataDescription-frame.jsonld
```

Validation is **open-world**: properties beyond the profile are permitted.

# Provenance of the artefacts

[^ Back to TOC](#table-of-contents)

Generated from the canonical [metadataBuildingBlocks](https://github.com/Cross-Domain-Interoperability-Framework/metadataBuildingBlocks) register:

- `cdifDataDescriptionStructuredSchema.json` ← `tools/resolve_schema.py cdifDataDescription`
- `dataDescriptionRules.shacl` ← `tools/validate_shacl.py cdifDataDescription --emit-shapes`

Source profile directory: [_sources/profiles/cdifProfile/cdifDataDescription/](https://github.com/Cross-Domain-Interoperability-Framework/metadataBuildingBlocks/tree/main/_sources/profiles/cdifProfile/cdifDataDescription). Re-sync whenever the source register changes.
