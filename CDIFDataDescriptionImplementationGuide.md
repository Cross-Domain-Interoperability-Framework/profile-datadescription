# CDIF Data Description Profile — Implementation Guide

# Table of contents

  - [1. Purpose and scope](#1-purpose-and-scope)
  - [2. Conformance](#2-conformance)
- [Properties added to schema:Dataset](#properties-added-to-schemadataset)
  - [schema:Dataset](#schemadataset)
- [Properties added to schema:DataDownload](#properties-added-to-schemadatadownload)
- [Classes added by this profile](#classes-added-by-this-profile)
  - [cdi:InstanceVariable](#cdiinstancevariable)
  - [cdif:SentinelValueDomain, cdif:SubstantiveValueDomain](#cdifsentinelvaluedomain-cdifsubstantivevaluedomain)
  - [cdif:EnumerationDomain](#cdifenumerationdomain)
  - [cdif:Codelist](#cdifcodelist)
  - [cdi:ValueAndConceptDescription](#cdivalueandconceptdescription)
  - [cdi:Statistics](#cdistatistics)
  - [cdi:CategoryStatistics](#cdicategorystatistics)
  - [cdi:Category](#cdicategory)
  - [cdi:StatisticsCollection](#cdistatisticscollection)
  - [cdifConceptOrTerm](#cdifconceptorterm)
  - [cdifConceptOrTermOrString](#cdifconceptortermorstring)
  - [cdif:PhysicalMapping](#cdifphysicalmapping)
  - [cdif:TextMapping](#cdiftextmapping)
  - [cdif:LocatorMapping](#cdiflocatormapping)
- [Validation](#validation)
- [Provenance of the artifacts](#provenance-of-the-artifacts)

## 1. Purpose and scope

[^ Back to TOC](#table-of-contents)

The **CDIF Data Description profile** (`cdifDataDescription`) documents the *internal structure of a dataset's values* so that the data can be understood and integrated, not merely discovered. It builds on the CDIF discovery foundation and adds constraints that describe the variables a dataset measures, how those variables map to the physical file, the dataset's keys, and summary statistics. 

This profile is combined with core, discovery and data description profiles in these document specifications:

- **doc-discoverydatadescription** — core + discovery + data description.
- **doc-discoverydatadescriptionstructure** — core + discovery + data description + data-structure (keys, components, foreign keys).

This guide documents the profiles's added constraints; consult those repositories for end-to-end examples.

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
A record conforming to several profiles lists every profile IRI in dcterms:conformsTo.

schema:variableMeasured is required but may be an empty array. A record whose schema:variableMeasured is non-empty must declare data_description/2.0 conformance as shown above, and each variable must be typed cdi:InstanceVariable.

See also [graphical presentation of Data Description Profile](https://cross-domain-interoperability-framework.github.io/metadataBuildingBlocks/cdif-uml-model/CDIFDataDescription/index.html)

# Properties added to schema:Dataset

[^ Back to TOC](#table-of-contents)

## schema:Dataset

[^ Back to TOC](#table-of-contents)

A Data Description record adds the following properties on the root schema:Dataset class:

### cdif:has_PrimaryKey

- the value is an object reference to a cdif:Key, or an inline cdif:Key. The cdif:Key is an ordered set of cdi:InstanceVariables that uniquely identify a data instance. Each variable is named by a cdi:ComponentPosition wrapper carrying cdi:indexes (an `@id` reference to the variable -- an inline variable definition is **not** permitted) and cdi:value (the 1-based position in the key, default `1`). The cdif:Key object is a profile of the canonical DDI-CDI PrimaryKey structure. The DataStructure profile uses the same cdif:Key for its primary and foreign keys, but there the referenced variables are RepresentedVariables rather than InstanceVariables.

### cdif:statistics

- summary statistics for the dataset: each entry is a **cdi:Statistics** bundle, **cdi:CategoryStatistics**, or a **cdi:StatisticsCollection**, given inline or as an `@id` reference to a node declared elsewhere in the document.

### schema:variableMeasured

The DataDescription profile add **cdi:InstanceVariable** as a type for the schema:variableMeasured property. If the DataDescription profile is composed with the Discovery profile, the schema @type will include both schema:PropertyValue and cdi:InstanceVariable. 

# Properties added to schema:DataDownload

[^ Back to TOC](#table-of-contents)

### cdif:hasPhysicalMapping

Distribution-level characterization — properties describing the physical file(s) on `schema:distribution` (e.g. character set, content size). Per-field physical mappings linking the variable measured to the physical representation in the file - column index, format, physical data type, null sequence, etc. Each item is a cdifPhysicalMapping or one of its specializations (cdifTextMapping for tabular text, cdifLocatorMapping for structured data); the dataset-type branches below tighten the item type. **Note on file-size properties.** Earlier drafts defined `cdif:fileSize` / `cdif:fileSizeUofM`; these have been removed. Use `schema:contentSize` (a **string**) on the distribution instead.

### cdi:characterSet

- The character set used in the distribution (e.g., UTF-8, ASCII). type: string

A schema:DataDownload distribution should additionally be typed cdi:PhysicalDataSet or one of its subclasses, cdi:TabularTextDataSet or cdi:StructuredDataSet (not enforced by the JSON Schema). The two subclasses add the following.

### cdi:TabularTextDataSet

- A distribution whose @type also contains cdi:TabularTextDataSet is a delimited or fixed-width text file (CSV, TSV, fixed-width). It **requires** cdif:hasPhysicalMapping (per-field mappings are cdif:TextMapping), and exactly one of cdi:isDelimited / cdi:isFixedWidth must be present with the value true (if the other is present it must be false; the cdi:isDelimited default of true does not count, so a delimited file states `cdi:isDelimited: true`). Optional layout properties: cdi:arrayBase (integer, default 1), cdi:commentPrefix (string), cdi:delimiter (string), cdi:escapeCharacter (string), cdi:hasHeader (boolean, default true), cdi:headerIsCaseSensitive (boolean, default false), cdi:headerRowCount (integer, default 1), cdi:isDelimited (boolean), cdi:isFixedWidth (boolean), cdi:lineTerminator (array of string), cdi:nullSequence (string), cdi:quoteCharacter (string, default `"`), cdi:skipBlankRows (boolean, default false), cdi:skipDataColumns (integer, default 0), cdi:skipInitialSpace (boolean), cdi:skipRows (integer, default 0), cdi:tableDirection {Auto, Ltr, Rtl}, cdi:textDirection {Auto, Inherit, Ltr, Rtl}, cdi:treatConsecutiveDelimitersAsOne (boolean, default false), cdi:trim {Both, End, Neither, Start}.

### cdi:StructuredDataSet

- A distribution whose @type also contains cdi:StructuredDataSet is a structured (hierarchical) document such as XML or JSON. It may carry cdif:encoding, the character encoding / serialization of the document (e.g., utf-8, application/json; type: string). Its fields are located with cdif:LocatorMapping items in cdif:hasPhysicalMapping, or with index-based cdif:PhysicalMapping items.

# Classes added by this profile

[^ Back to TOC](#table-of-contents)

## cdi:InstanceVariable

[^ Back to TOC](#table-of-contents)

### @id

- (Required) URI identifier for the variable; the target of cdif:formats_InstanceVariable references in physical mappings and of cdi:indexes references in keys. type: string

### @type

- (Required) must contain cdi:InstanceVariable, and schema:PropertyValue or schema:PropertyValueSpecification. Additional types may be included. type: array of string

### schema:name

- (Required) string label associated with the variable in the dataset serialization. type: string. The other schema:PropertyValue properties of a variable are described in the [Core profile PropertyValue table](https://github.com/Cross-Domain-Interoperability-Framework/profile-core/blob/main/CDIFCoreImplementationGuide.md#polymorphism-of-propertyvalue).

### cdif:physicalDataType

- Identifier or name for the data type concept. A single value wherever it appears — on a variable(`cdi:InstanceVariable`) and on a physical mapping alike. The value may be a plain string (e.g. `"xsd:decimal"`)or a cdifConceptOrTerm. type: [cdifConceptOrTermOrString](#cdifconceptortermorstring)

### cdif:role

- Specifies the role this variable plays in a data structure. UnitIdentifier names the unit a row describes; Measure holds observed/derived values; Attribute qualifies an observation; Dimension addresses a cell in a multi-dimensional cube; Descriptor names the variable that a Reference column records values for (long format); ReferenceVariable holds those recorded values. Enumeration: {UnitIdentifier, Measure, Attribute, Dimension, Descriptor, ReferenceVariable} 

### cdif:simpleUnitOfMeasure

- The unit in which the data values are measured (kg, pound, euro), expressed as a simple string, in cases where no additional information is available (in the legacy system)or needed (as in the case of broad agreement within the community of use [i.e., ISOcountry codes, currencies, etc. in SDMX]). Use cdi:describedUnitOfMeasure if there is a unit of measure definition from a published vocabulary that can be cited.  type: string

### cdif:uses_Concept

- The concept(s) this variable measures or represents: a string, an @id reference, a schema:DefinedTerm or an inline skos:Concept. Narrower than schema:propertyID, which names the property a PropertyValue states. Not a link to a RepresentedVariable: to link the variable to a RepresentedVariable, use cdif:isDefinedBy_RepresentedVariable. Named cdif:uses until 2026-12-01. type: array of [cdifConceptOrTermOrString](#cdifconceptortermorstring)

### cdif:isDefinedBy_RepresentedVariable

- The RepresentedVariable this InstanceVariable instantiates, typically one defined for the CDIF Data Structure profile. An object reference only (`@id`, nothing else): the represented-variable-level properties are defined once on the RepresentedVariable, so when this property is present the InstanceVariable may **not** also declare cdi:takesSubstantiveValuesFrom, cdi:takesSentinelValuesFrom, cdif:hasIntendedDataType, cdif:describedUnitOfMeasure, cdif:unitOfMeasureKind, cdi:measures, cdif:externalDefinition, cdif:uses_Concept or cdif:definition. type: object reference

### cdif:function

- Immutable characteristic of the variable such as geographic designator, weight, temporal designation, etc. type: array of [cdifConceptOrTermOrString](#cdifconceptortermorstring)

### cdif:platformType

- The application or technical system context in which the variable has been realized, typically a statistical processing package or processing environment.type: [cdifConceptOrTermOrString](#cdifconceptortermorstring)

### cdif:source

- Reference capturing provenance information for this InstanceVariable, either a string citation or object reference to the source resource.

### cdif:isDescribedBy_StatisticsCollection

- A StatisticsCollection holding summary / category statistics for this InstanceVariable. type: **cdif:StatisticsCollection** or object reference

### cdif:describedUnitOfMeasure

- The unit in which the data values are measured, expressed as a controlled-vocabulary entry. For a plain-string unit, use cdif:simpleUnitOfMeasure instead. type: [cdifConceptOrTerm](#cdifconceptorterm) (no plain string)

### cdif:qualifies

- reference to an instance variable defined for this dataset. Required when cdif:role is 'Attribute'; should not be used otherwise. type: object reference 

### cdi:takesSentinelValuesFrom

- an enumerated domain that specifies possible sentinel values used by a variable. Sentinel values are special values used to indicate various invalid conditions for a variable, e.g. below detection, missing value.  type: array of SentinelValueDomain or object reference to a SentinelValue Domain

### cdi:takesSubstantiveValuesFrom

- Specification of the set of valid, meaningful values for a variable. Might be an enumeration/controlled vocabulary, a numeric limit, or constraints on strings - e.g. length, regular expressions. A single SubstantiveValueDomain or object reference to a SubstantiveValueDomain (not an array).

## cdif:SentinelValueDomain, cdif:SubstantiveValueDomain

[^ Back to TOC](#table-of-contents)

- value domain specifications are the same except for the @type values cdif:SentinelValueDomain and cdif:SubstantiveValueDomain respectively (@type is required)
- at least one of cdif:takesValuesFrom or cdif:recommendedDataType is required

### cdif:takesValuesFrom

- value is a **cdif:EnumerationDomain** or an object reference to an EnumerationDomain. The enumeration domain is  wrapper for a cdif codelist object.  

### cdif:displayLabel

- A human-readable display label for the value domain. type: array of string        

### cdif:recommendedDataType

- The data type(s) that are recommended for use with this domain. type: array of xsdDataTypes.

### cdi:isDescribedBy

- A **cdi:ValueAndConceptDescription** object or reference to a ValueAndConceptDescription. This is a formal description (ranges, patterns, classification level, expressions) of the values this domain admits.

## cdif:EnumerationDomain

[^ Back to TOC](#table-of-contents)

- A wrapper acting as an extension point to allow a cdif Codelist  to be documented as enumerated value domain.

### @type

- (Required) must contain cdif:EnumerationDomain. type: array of string

### schema:identifier

- Identifier for this enumerated (categorical) domain. Type: schema.org Identifier

### schema:name

- Label to identify this domain in user interfaces, if different from the Codelist name. type: string

### schema:description

- (Required if no cdif:references) Prose statement of the values this domain admits, so that a domain naming no codelist still says what it enumerates. type: string

### cdif:references

- (Required unless schema:description is given) a CDIF codelist (skos:ConceptScheme) or link to a codelist whose notation values define the allowed values of this enumeration domain.

### cdif:purpose

- Intent or reason for the Enumerated Domain.    type: string 

## cdif:Codelist

[^ Back to TOC](#table-of-contents)

See [cdifCodelistProfile](https://github.com/Cross-Domain-Interoperability-Framework/profile-codelist/blob/main/CDIFCodelistImplementationGuide.md).    A controlled-vocabulary codelist implemented as a skos:ConceptScheme constrained for CDIF use. The scheme must have a resolvable @id and identify its top concepts via skos:hasTopConcept; each concept (CdifCodelistConcept) must have a resolvable @id, skos:inScheme, skos:prefLabel, and skos:notation. Hierarchical concepts must declare both skos:narrower (for JSON tree traversal) and skos:broader (for upward navigation) where hierarchy exists.

## cdi:ValueAndConceptDescription

[^ Back to TOC](#table-of-contents)

- A Formal description of a set of values.

### cdi:classificationLevel

- Indicates the type of relationship, nominal, ordinal, interval, ratio, or continuous. Use where appropriate for the representation type. type: Enumeration {Continuous, Interval, Nominal, Ordinal, Ratio}

### cdi:description

- A description of the value restrictions for this domainin human-readable language. type: string

### cdif:formatPattern

- A pattern for a number as described in Unicode Locale Data Markup Language (LDML) (http://www.unicode.org/reports/tr35/tr35.html) Part 3: Numbers (http://www.unicode.org/reports/tr35/tr35-numbers.html#Number_Format_Patterns) and Part 4. Dates (http://www.unicode.org/reports/tr35/tr35-dates.html#Date_Format_Patterns). Examples would be #,##0.### to describe the pattern for a decimal number, or yyyy.MM.ddTHH:mm:ss zzz for a datetime pattern..  type: string

### cdif:logicalExpression

- A logical expression where the values of "x" making the expression true are the members of the set of valid values. For example, "(all reals x such that x > 0)" describes the real numbers greater than 0. type: string

### cdi:maximumValueExclusive

- A string denoting the maximum possible value (excluding this value). From the W3C  Recommendation "Metadata Vocabulary for Tabular Data" section 5.11.2: "maxExclusive: An atomic property that contains a single number or string that is the maximum valid value (exclusive). The value of this property becomes the maximum exclusive annotation for the described datatype. See Value Constraints in [tabular-data-model](https://www.w3.org/TR/tabular-metadata/) for details." type: string

### cdi:maximumValueInclusive

- A string denoting the maximum possible value (including this value). From the W3C  Recommendation "Metadata Vocabulary for Tabular Data" section 5.11.2: "maximum: An atomic property that contains a single number or string that is the maximum valid value (inclusive); equivalent to maxInclusive. The value of this property becomes the maximum annotation for the described datatype. See Value Constraints in [tabular-data-model](https://www.w3.org/TR/tabular-metadata/) for details." type: string

### cdi:minimumValueExclusive

- A string denoting the minimum possible value (excluding this value) (see above for origin). type: string

### cdi:minimumValueInclusive

- A string denoting the minimum possible value (including this value) (see above for origin). type: string

### cdif:regularExpression

- A [regular expression](https://en.wikipedia.org/wiki/Regular_expression) that defines the valid syntax for valid value strings. type: string

## cdi:Statistics

[^ Back to TOC](#table-of-contents)

A named bundle of one or more Statistic value objects for an instance      variable, optionally weighted, optionally broken down by Category.

### cdif:typeOfStatistic

Controlled-vocabulary entry naming the kind of statistic — e.g. mean, median, count, sum, stdDev. Value is a string, object reference, schema:DefinedTerm or skos:Concept ([cdifConceptOrTermOrString](#cdifconceptortermorstring)).

### cdi:statistic

Ordered list of Statistic value objects carried by this bundle. Order is significant — consumers MAY rely on array position. The Statistic value object represents a single computed value (mean, count, median, etc.), with optional computationBase and typeOfNumericValue.

### cdi:hasWeight

The InstanceVariable whose values were used as weights when computing the Statistic entries: a single object reference (@id) to a variable declared in schema:variableMeasured. An inline variable is not permitted.

### cdif:appliesTo

CDIF addition (not in canonical DDI-CDI): the InstanceVariable(s) this Statistics bundle summarizes — the per-bundle "what these numbers describe" link. When a Statistics node sits inside a StatisticsCollection that indexes more than one variable, cdif:appliesTo disambiguates which variable each bundle describes. Value is an array (at least one item) of object references (@id) to InstanceVariables declared in schema:variableMeasured; inline variables are not permitted. 

### cdif:has_CategoryStatistics

value is an array of inline **[cdi:CategoryStatistics](#cdicategorystatistics)** objects breaking this Statistics bundle down by Category. Each CategoryStatistics carries its own inline Statistic value objects in cdi:statistic; a Statistic value object has no identity, so it cannot be given as an object reference.

## cdi:CategoryStatistics

[^ Back to TOC](#table-of-contents)

Statistics for a specific Category of an instance variable within a data set. Maps a **Statistic** value object to a category concept. The Statistic value object represents a single computed value (mean, count, median, etc.), with optional computationBase and typeOfNumericValue.

### cdi:for

The Category this CategoryStatistics is for: an inline [cdi:Category](#cdicategory) (cdif:name, cdif:descriptiveText, cdif:definition, cdif:displayLabel) or an object reference.

### cdif:typeOfStatistic

Controlled-vocabulary entry naming the kind of statistic. Value is a string, object reference, schema:DefinedTerm or skos:Concept ([cdifConceptOrTermOrString](#cdifconceptortermorstring)).

### cdi:statistic

Per-category Statistic value objects: an array (at least one item) of inline Statistic value objects. A Statistic has no identity, so it cannot be given as an object reference.

### cdi:hasWeight

The InstanceVariable whose values were used as weights: a single object reference (@id) to a variable declared in schema:variableMeasured. An inline variable is not permitted.

## cdi:Category

[^ Back to TOC](#table-of-contents)

A minimal Category shape used as the target of a CategoryStatistics' cdi:for. CDIF simplifies the DDI-CDI InternationalString / LabelForDisplay / ObjectName valued properties to plain strings in the cdif: namespace.

### @id

- Identifier for this Category. type: string

### @type

- must contain cdi:Category. type: array of string

### cdif:name

- Human-understandable name(s) of the category. type: string or array of string

### cdif:descriptiveText

- Short natural-language account of the category. type: string

### cdif:definition

- Natural-language definition of the category. type: string

### cdif:displayLabel

- Human-readable display label(s). type: array of string

## cdi:StatisticsCollection

[^ Back to TOC](#table-of-contents)

Groups one or more Statistics nodes for an instance variable. A typical use is a dataset-level collection holding row-count / mean / stddev Statistics for each measured variable.

### cdif:has_Statistics

Array (at least one item) of [cdi:Statistics](#cdistatistics) bundles carried by this collection, each inline or an object reference (@id). 

### cdi:hasWeight

The InstanceVariable whose values were used as weights: a single object reference (@id) to a variable declared in schema:variableMeasured. An inline variable is not permitted.

### cdif:indexedBy

CDIF addition (not in canonical DDI-CDI): the InstanceVariable(s) the contained Statistics index— the collection-level coordinate space. Array (at least one item) of object references (@id) to InstanceVariables declared in schema:variableMeasured; inline variables are not permitted.

## cdifConceptOrTerm

[^ Back to TOC](#table-of-contents)

a data type that can be an object reference, a schema:DefinedTerm, or a skos:Concept as defined in the cdif ConceptScheme profile. A plain string is not permitted. Used by cdif:describedUnitOfMeasure.

## cdifConceptOrTermOrString

[^ Back to TOC](#table-of-contents)

a data type that can be a plain string or a [cdifConceptOrTerm](#cdifconceptorterm) (object reference, schema:DefinedTerm or skos:Concept). The plain string is for legacy or single-word labels not yet bound to a vocabulary. Used by cdif:uses_Concept, cdif:function, cdif:platformType, cdif:physicalDataType and cdif:typeOfStatistic.

## cdif:PhysicalMapping

[^ Back to TOC](#table-of-contents)

- Defines implementation-specific properties for the representation of a variable in a dataset. Uses 2026 DDI-CDI update flat per-column mapping structure.

### cdif:index:

   Non-negative integer that orders the fields in the data structure (column number). type: integer
    minimum: 0
    description: 

### cdif:format:

    type: string
    description: A format for number expressed as a string, or date format like YYYY/MM or MM-DD-YY.

### cdif:physicalDataType:

- identifier or name for the data type concept; string, object reference or concept. type: [cdifConceptOrTermOrString](#cdifconceptortermorstring)

### cdi:numberPattern:

- Number format pattern for the field. Note that text-format properties (column width, decimal/digit-group separators, display label) are specified in a TextMapping subclass instance. type: string

### cdi:nullSequence:

- character string that flags a null value for this variable. type: string

### cdi:defaultValue:

- A default string indicating the value to substitute for an empty string. type: string

### cdi:scale:

- type: integer

### cdi:decimalPositions:

- number of decimal positions in a decimal number value. type: integer

### cdi:minimumLength:

- minimum number of characters in a string value. type: integer

### cdi:maximumLength:

- maximum number of characters in a string value. type: integer

### cdi:isRequired:

- flag to indicate if value is required. type: boolean

### cdif:formats_InstanceVariable:

- Object reference to a variable defined in schema:variableMeasured. 

## cdif:TextMapping

[^ Back to TOC](#table-of-contents)

- Physical mapping for a variable in a delimited or fixed-width text dataset. Extends cdifPhysicalMapping with text-format properties (column width and number formatting).

### cdi:length:

- The column width if the tabular text is fixed width (TextMapping.length). type: integer

### cdi:defaultDecimalSeparator

- Decimal separator used when not otherwise specified (TextMapping.defaultDecimalSeparator). type: string

### cdi:defaultDigitGroupSeparator

- Digit-group (thousands) separator (TextMapping.defaultDigitGroupSeparator). type: string

### cdif:displayLabel

- Human-readable text string for display. CDIF simplification (plain string) of DDI-CDI TextMapping.displayLabel, whose model type is LabelForDisplay. Per the cdi/cdif namespace policy a structured-string type simplified to a plain string is in the cdif namespace. type: array of string

## cdif:LocatorMapping

[^ Back to TOC](#table-of-contents)

- extends cdif:PhysicalMapping. Locates a variable's value(s) within a structured (hierarchical) dataset such as XML or JSON, via a locator expression (e.g., XPath or JSONPath). DDI-CDI LocatorMapping. Used in place of column-index/text mappings for cdi:StructuredDataSet distributions.

### cdi:locator:

- Expression locating the variable's value(s) in the structured document (XPath, JSONPath, pointer, etc.). type: string

# Validation

[^ Back to TOC](#table-of-contents)

- **JSON Schema** — `cdifDataDescriptionStructuredSchema.json` (Draft 2020-12).
- **SHACL** — `dataDescriptionRules.shacl`, a self-contained shapes graph merged from every composing building block plus the profile-level shapes.

```bash
python FrameAndValidate.py examples/exampleCdifDataDescription.json --validate \
  --schema cdifDataDescriptionStructuredSchema.json --frame cdifDataDescription-frame.jsonld
```

Validation is **open-world**: properties beyond the profile are permitted.

# Provenance of the artifacts

[^ Back to TOC](#table-of-contents)

Generated from the canonical [metadataBuildingBlocks](https://github.com/Cross-Domain-Interoperability-Framework/metadataBuildingBlocks) register:

- `cdifDataDescriptionStructuredSchema.json` ← `tools/resolve_schema.py cdifDataDescription`
- `dataDescriptionRules.shacl` ← `tools/validate_shacl.py cdifDataDescription --emit-shapes`

Source profile directory: [_sources/profiles/cdifProfile/cdifDataDescription/](https://github.com/Cross-Domain-Interoperability-Framework/metadataBuildingBlocks/tree/main/_sources/profiles/cdifProfile/cdifDataDescription). Re-sync whenever the source register changes.
