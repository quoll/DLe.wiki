## OWL
The Web Ontology Language (OWL - the reason for the unexpected acronym is [described here](https://www.w3.org/press-releases/2003/owl/#:~:text=We%20decided%20to,it%20wasn%27t%20Wednesday...%22)) implements a portion of Description Logic (DL) in a machine-readable way. Rather than having a single syntax, OWL describes a data model, which can be represented in various formats.

OWL is built on a set of design principles that makes it compatible with the [Resource Description Framework (RDF)](https://www.w3.org/TR/rdf12-concepts/): a graph-based representation of data that is constructed around Internationalized Resource Identifiers (IRI)<sup>*</sup>. However, the Description Logic basis of OWL is general, making it applicable to other data structures, including non-RDF graphs or Relational Database Management Systems (RDBMS). OWL includes the ability to annotate each of its structural elements, and these annotations can provide metadata for explain any mapping choices to a non-RDF system.

<sup>*</sup>_IRIs are a more generalized form of Uniform Resource Identifiers (URI), which also allow non-ASCII characters. URIs and URLs are restricted to only using letters and numbers, plus a small set of ASCII characters (`-._~:/?#[]@!$&'()*+,;=`). Anything else has to be "percent-encoded". In contrast, IRIs can use the entire Unicode set._

## OWL Syntax
OWL is defined using the [OWL Functional-Style Syntax](https://www.w3.org/TR/owl-syntax/), which is the syntax used for formally specifying OWL and its data model. This syntax was not designed for machine interaction, though it is often implemented to make it easier for humans to read and write OWL. The recognized syntaxes for writing OWL are:
 * RDF/XML: A [graph representation](https://www.w3.org/TR/owl-mapping-to-rdf) of the ontology, in [RDF/XML format](https://www.w3.org/TR/rdf-syntax-grammar/). This is the original format for OWL documents, and the only one that OWL-compliant systems are required to support.
 * [OWL/XML](https://www.w3.org/TR/owl-xml-serialization): A direct XML representation of the ontology.
 * [Functional Syntax](https://www.w3.org/TR/owl-syntax/): The specification language.
 * [Manchester Syntax](https://www.w3.org/TR/owl2-manchester-syntax/): A format designed specifically for human readability. Some unusual constructs cannot be expressed in Manchester syntax, but this is where properties and classes are used in multiple ways, such as overloading properties between object/data/annotation properties, or between Classes and Datatypes.
 * Turtle: A direct [graph representation](https://www.w3.org/TR/owl-mapping-to-rdf) using the [Turtle format](https://www.w3.org/TR/turtle/). Turtle maps the triples of a graph directly to syntax, using a compact representation. As the formal mapping of OWL to RDF is specified in triples, this is an easier format to connect to that standard.

## Non-DL Elements of OWL
OWL provides representations for almost all the elements of DL, with a number of pragmatic extensions:
 * **Annotations:** each element of a model can be annotated, including annotations themselves. Annotations include both the property (for instance, "label", "comment", "version") and the value (usually text).
 * **Distinction between Object Properties and Data Properties:** while the semantics of DL discuss "abstract features" and "concrete features", the syntax of DL does not distinguish between the two. OWL maintains a strict separation between entities in the object domain and values in the data domain. An "abstract feature" in DL is referred to as an `ObjectProperty` in OWL (a reference to another entity), and a "concrete feature" becomes a `DataProperty` (an RDF literal value, such as a string, date, or number).
 * **Datatypes:** DL has little to say about "concrete" values, mostly treating them as a data domain like other categories. OWL has a [list](https://www.w3.org/TR/owl2-quick-reference/#Built-in_Datatypes) of recognized datatypes borrowed from the [XML Schema Definition Language (XSD)](https://www.w3.org/TR/xmlschema11-2/#built-in-datatypes), along with a couple of extensions: rationals, reals, `rdfs:Literal`, `rdf:PlainLiteral`, and `rdf:XMLLiteral`. OWL also has a ["Facets"](https://www.w3.org/TR/owl2-quick-reference/#Facets) facility for constraining datatypes by value.
 * **Keys**: OWL provides the `HasKey` mechanism for specifying a collection of object and data properties, which, taken together, can uniquely identify an entity. This is similar to an Inverse Functional property (a single property that can uniquely identify an entity), but can require multiple properties to specify the individual entity. Also, Inverse Functional properties are defined in terms of an inverse property, which is only applicable to object properties, while `HasKey` can specify data properties that uniquely identify entities.

## OWL ↔︎ DL
The following table shows the translation of DL to OWL:
| OWL | DL |
|:----|:--:|
| `owl:Thing` | ⊤ |
| `owl:Nothing` | ⊥ |
| `owl:topObjectProperty` | _U_ |
| `owl:bottomObjectProperty` | _B_ |
| `ObjectIntersectionOf(`_C₁ … C<sub>n</sub>_`)` | _C₁_ ⊓ … ⊓ _C<sub>n</sub>_ |
| `ObjectUnionOf(`_C₁ … C<sub>n</sub>_`)` | _C₁_ ⊔ … ⊔ _C<sub>n</sub>_ |
| `ObjectComplementOf(`_C_`)` | ¬<i>C</i> |
| `ObjectOneOf(`_x₁ … x<sub>n</sub>_`)` | {_x₁_} ⊔ … ⊔ {_x<sub>n</sub>_} |
| `ObjectSomeValuesFrom(`_r C_`)` | ∃<i>r.C</i> |
| `DataSomeValuesFrom(`_d C_`)` | ∃<i>d.C</i> |
| `ObjectAllValuesFrom(`_r C_`)` | ∀<i>r.C</i> |
| `DataAllValuesFrom(`_d C_`)` | ∀<i>d.C</i> |
| `ObjectHasValue(`_r x_`)` | ∃<i>r.</i>{_x_} |
| `DataHasValue(`_d v_`)` | ∃<i>d.</i>{_x_} |
| `ObjectHasSelf(`_r_`)` | ∃<i>r</i>.Self |
| `ObjectMinCardinality(`_n r_`)` | (≥<i>n r</i>) |
| `ObjectMaxCardinality(`_n r_`)` | (≤<i>n r</i>) |
| `ObjectExactCardinality(`_n r_`)` | (=<i>n r</i>) |
| `DataMinCardinality(`_n d_`)` | (≥<i>n d</i>) |
| `DataMaxCardinality(`_n d_`)` | (≤<i>n d</i>) |
| `DataExactCardinality(`_n d_`)` | (=<i>n d</i>) |
| `ObjectMinCardinality(`_n r C_`)` | (≥<i>n r.C</i>) |
| `ObjectMaxCardinality(`_n r C_`)` | (≤<i>n r.C</i>) |
| `ObjectExactCardinality(`_n r C_`)` | (=<i>n r.C</i>) |
| `DataMinCardinality(`_n d D_`)` | (≥<i>n d.D</i>) |
| `DataMaxCardinality(`_n d D_`)` | (≤<i>n d.D</i>) |
| `DataExactCardinality(`_n d D_`)` | (=<i>n d.D</i>) |
| `SubObjectPropertyOf(`_r s_`)` | _r_ ⊑ _s_ |
| `SubDataPropertyOf(`_d e_`)` | _d_ ⊑ _e_ |
| `ObjectPropertyChain(`_p₁ … p<sub>n</sub>_`)` | _p₁_ ∘ … ∘ _p<sub>n</sub>_ |
| `ObjectInverseOf(`_r_`)` | <i>r⁻</i> |
| `SubClassOf(`_C D_`)` | _C_ ⊑ _D_ |
| `EquivalentClasses(`_A C_`)` | _A_ ≡ _C_ |
| `EquivalentClasses(`_C₁ … C<sub>n</sub>_`)` | ⋃<sub><i>i≠j</i></sub>{_C<sub>i</sub>_ ⊑ _C<sub>j</sub>_} |
| `DisjointClasses(`_A C_`)` | _A_ ≡ ¬<i>C</i> |
| `DisjointClasses(`_C₁ … C<sub>n</sub>_`)` | ⋃<sub><i>i≠j</i></sub>{_C<sub>i</sub>_ ⊑ ¬<i>C<sub>j</sub></i>} |
| `DisjointUnion(`_A C_`)` | _A_ ≡ ¬<i>C</i> |
| `DisjointUnion(`_C₁ … C<sub>n</sub>_`)` | ⋃<sub><i>i≠j</i></sub>{_C<sub>i</sub>_ ⊑ ¬<i>C<sub>j</sub></i>} ⋃ {_C₁_ ⊔ … ⊔ _C<sub>n</sub>_} |
| `SubObjectPropertyOf(`_r s_`)` | _r_ ⊑ _s_ |
| `SubDataPropertyOf(`_d e_`)` | _d_ ⊑ _e_ |
| `EquivalentObjectProperties(`_p₁ … p<sub>n</sub>_`)` | ⋃<sub><i>i≠j</i></sub>{_p<sub>i</sub>_ ⊑ _p<sub>j</sub>_} |
| `EquivalentDataProperties(`_d₁ … d<sub>n</sub>_`)` | ⋃<sub><i>i≠j</i></sub>{_d<sub>i</sub>_ ⊑ _d<sub>j</sub>_} |
| `DisjointObjectProperties(`_r s_`)` | Disj(<i>r,s</i>) |
| `DisjointObjectProperties(`_r₁ … r<sub>n</sub>_`)` | ⋃<sub><i>i≠j</i></sub>{_r<sub>i</sub>_ ⊑ ¬<i>r<sub>j</sub></i>} |
| `DisjointDataProperties(`_d₁ … d<sub>n</sub>_`)` | ⋃<sub><i>i≠j</i></sub>{_d<sub>i</sub>_ ⊑ ¬<i>d<sub>j</sub></i>} |
| `InverseObjectProperties(`_r s_`)` | _r_ ≡ <i>s</i>⁻ |
| `ObjectPropertyDomain(`_r C_`)` | ∃<i>r</i>.⊤ ⊑ _C_ |
| `DataPropertyDomain(`_d D_`)` | (≥1 <i>d</i>) ⊑ _D_ |
| `ObjectPropertyRange(`_r C_`)` | ⊤ ⊑ ∀<i>r</i>.<i>C</i> |
| `DataPropertyRange(`_d D_`)` | ⊤ ⊑ ∀<i>d</i>.<i>D</i> |
| `TransitiveObjectProperty(`r`)` | Trans(<i>r</i>) |
| `FunctionalObjectProperty(`_r_`)` | Func(<i>r</i>) _or_ ⊤ ⊑ (≤1 _r_) |
| `FunctionalDataProperty(`_d_`)` | Func(<i>d</i>) _or_ ⊤ ⊑ (≤1 _d_) |
| `ReflexiveObjectProperty(`_r_`)` | Ref(<i>r</i>) |
| `IrreflexiveObjectProperty(`_r_`)` | Irref(<i>r</i>) |
| `SymmetricObjectProperty(`_r_`) | Sym(<i>r</i>) |
| `AsymmetricObjectProperty(`_r_`)` | Asym(<i>r</i>) |
| `SameIndividual(`_a₁ … a<sub>n</sub>_`)` | ⋃<sub><i>i≠j</i></sub>{_a<sub>i</sub>_ = ¬<i>a<sub>j</sub></i>} |
| `DifferentIndividuals(`_a₁ … a<sub>n</sub>_`)` | ⋃<sub><i>i≠j</i></sub>{_a<sub>i</sub>_ ≠ ¬<i>a<sub>j</sub></i>} |
| `ClassAssertion(`_C a_`)` | <i>a</i>:<i>C</i> |
| `ObjectPropertyAssertion(`_r a b_`)` | (<i>a,b</i>):<i>r</i> |
| `NegativeObjectPropertyAssertion(`_r a b_`)` | ¬(<i>a,b</i>):<i>r</i> |
| `DataPropertyAssertion(`_d a v_`)` | (<i>a,v</i>):<i>d</i> |
| `NegativeDataPropertyAssertion(`_d a v_`)` | ¬(<i>a,v</i>):<i>d</i> |

The so-called DL expressions that use ⋃ are using an informal meta-syntax saying that all of the constraints described in the braces hold.