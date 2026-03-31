## Description Logic Semantics
The following provides the formal set-based semantics of the Description Logic table:

| Name   | Syntax | Semantics |
|--------|:--------:|:--------:|
| Top    |   ⊤      | 𝚫<sup>ℐ</sup> |
| Bottom |   ⊥      | ∅ |
| Conjunction | _C_ ⊓ _D_ | <i>C</i><sup>ℐ</sup> ⋂ <i>D</i><sup>ℐ</sup> |
| Disjunction | _C_ ⊔ _D_ | <i>C</i><sup>ℐ</sup> ⋃ <i>D</i><sup>ℐ</sup> |
| Negation    | ¬<i>C</i> | 𝚫<sup>ℐ</sup> \ <i>D</i><sup>ℐ</sup> |
| Existential restriction | ∃<i>r.C</i> | {_d_ ∈ 𝚫<sup>ℐ</sup> \| ∃<i>e</i> ∈ 𝚫<sup>ℐ</sup>.(<i>d</i>,<i>e</i>) ∈ <i>r</i><sup>ℐ</sup> ⋀ _e_ ∈ <i>C</i><sup>ℐ</sup>} |
| Value restriction | ∀<i>r.C</i> | {_d_ ∈ 𝚫<sup>ℐ</sup> \| ∀<i>e</i> ∈ 𝚫<sup>ℐ</sup>.(<i>d</i>,<i>e</i>) ∈ <i>r</i><sup>ℐ</sup> → _e_ ∈ <i>C</i><sup>ℐ</sup>} |
| Self restriction | ∃<i>r</i>.Self | {_d_ ∈ 𝚫<sup>ℐ</sup> \| (<i>d</i>,<i>d</i>) ∈ <i>r</i><sup>ℐ</sup>} |
| Unqualified number restriction | (≤<i>n r</i>) <br> (≥<i>n r</i>) <br> (=<i>n r</i>) | {_d_ ∈ 𝚫<sup>ℐ</sup> \| #{_e_ \| (<i>d</i>,<i>e</i>) ∈ <i>r</i><sup>ℐ</sup>} ≤ _n_} <br> {_d_ ∈ 𝚫<sup>ℐ</sup> \| #{_e_ \| (<i>d</i>,<i>e</i>) ∈ <i>r</i><sup>ℐ</sup>} ≥ _n_} <br> {_d_ ∈ 𝚫<sup>ℐ</sup> \| #{_e_ \| (<i>d</i>,<i>e</i>) ∈ <i>r</i><sup>ℐ</sup>} = _n_} |
| Qualified number restriction | (≤<i>n r.C</i>) <br> (≥<i>n r.C</i>) <br> (=<i>n r.C</i>) | {_d_ ∈ 𝚫<sup>ℐ</sup> \| #{_e_ \| (<i>d</i>,<i>e</i>) ∈ <i>r</i><sup>ℐ</sup> ⋀ _e_ ∈ <i>C</i><sup>ℐ</sup>} ≤ _n_} <br> {_d_ ∈ 𝚫<sup>ℐ</sup> \| #{_e_ \| (<i>d</i>,<i>e</i>) ∈ <i>r</i><sup>ℐ</sup> ⋀ _e_ ∈ <i>C</i><sup>ℐ</sup>} ≥ _n_} <br> {_d_ ∈ 𝚫<sup>ℐ</sup> \| #{_e_ \| (<i>d</i>,<i>e</i>) ∈ <i>r</i><sup>ℐ</sup> ⋀ _e_ ∈ <i>C</i><sup>ℐ</sup>} = _n_} |
| Nominal | {<i>a</i>} | {<i>a</i><sup>ℐ</sup>} |
| Role value map | _r_ ⊑ _s_ | {_d_ ∈ 𝚫<sup>ℐ</sup> \| {_e_ \| (<i>d</i>,<i>e</i>) ∈ <i>r</i><sup>ℐ</sup>} = {_e_ \| (<i>d</i>,<i>e</i>) ∈ <i>r</i><sup>ℐ</sup>}} |
| Predicate restriction | ∃<i>c<sub>1</sub></i>,…,<i>c<sub>k</sub>.P</i> | {_d_ ∈ 𝚫<sup>ℐ</sup> \| (<i>c<sub>1</sub></i><sup>ℐ</sup>(_d_),…,<i>c</i><sub><i>k</i></sub><sup>ℐ</sup>(_d_)) ∈ <i>P</i><sup>𝔻</sup>} |
| Role composition | _r_ ∘ _s_ | {(_d_,_f_) ∈ 𝚫<sup>ℐ</sup> × 𝚫<sup>ℐ</sup> \| ∃<i>e</i> ∈ 𝚫<sup>ℐ</sup>.(_d_,_e_) ∈ <i>r</i><sup>ℐ</sup> ⋀ (_e_,_f_) ∈ <i>s</i><sup>ℐ</sup>} |
| Inverse role | <i>r⁻</i> | {(_e_,_d_) ∈ 𝚫<sup>ℐ</sup> × 𝚫<sup>ℐ</sup> \| (_d_,_e_) ∈ <i>r</i><sup>ℐ</sup>} |
| Feature chain | <i>g<sub>1</sub>⋯g<sub>n</sub>h</i> | (<i>g<sub>1</sub>⋯g<sub>n</sub>h</i>)<sup>ℐ</sup>(_d_) = <i>h</i><sup>ℐ</sup>(<i>g<sub>n</sub></i><sup>ℐ</sup>(⋯(<i>g<sub>i</sub></i><sup>ℐ</sup>(_d_))⋯)) |
| General Concept Inclusion | _C_ ⊑ _D_ | <i>C</i><sup>ℐ</sup> ⊆ <i>D</i><sup>ℐ</sup> |
| Concept Definition | _A_ ≡ _C_ | <i>A</i><sup>ℐ</sup> ≡ <i>C</i><sup>ℐ</sup> |
| Role inclusion | _r_ ⊑ _s_ | <i>r</i><sup>ℐ</sup> ⊆ <i>s</i><sup>ℐ</sup> |
| Role disjointness | Disj(<i>r,s</i>) | <i>r</i><sup>ℐ</sup> ⋂ <i>s</i><sup>ℐ</sup> = ∅ |
| Role transitivity | Trans(<i>r</i>) | ∀<i>d,e,f</i> ∈ 𝚫<sup>ℐ</sup> ((_d,e_) ∈ <i>r</i><sup>ℐ</sup> ⋀ (_e,f_) ∈ <i>r</i><sup>ℐ</sup> → (_d,f_) ∈ <i>r</i><sup>ℐ</sup>) |
| Role functionality | Func(<i>r</i>) | ∀<i>d</i> ∈ 𝚫<sup>ℐ</sup> #{_e_ ∈ 𝚫<sup>ℐ</sup> | (_d,e_) ∈ <i>r</i><sup>ℐ</sup>} ≤1 |
| Role reflexivity | Ref(<i>r</i>) | {(_d,d_) | _d_ ∈ 𝚫<sup>ℐ</sup>} ⊆ <i>r</i><sup>ℐ</sup> |
| Role irreflexivity | Irref(<i>r</i>) | <i>r</i><sup>ℐ</sup> ⊆ {(_d,e) ∈ 𝚫<sup>ℐ</sup> × 𝚫<sup>ℐ</sup> | _d_ ≠ _e_} |
| Role symmetry | Sym(<i>r</i>) | {(_e,d_) | (_d,e_) ∈ <i>r</i><sup>ℐ</sup>} ⊆ (<i>r</i><sup>ℐ</sup>)<sup>-</sup> |
| Role antisymmetry | Asym(<i>r</i>) | <i>r</i><sup>ℐ</sup> ⋂ (<i>r</i><sup>ℐ</sup>)<sup>-</sup> ⊆ {(_d,d_) | _d_ ∈ 𝚫<sup>ℐ</sup>} |
| Concept assertion | <i>a</i>:<i>C</i> | <i>r</i><sup>ℐ</sup> ∈ <i>C</i><sup>ℐ</sup> |
| Role assertion    | (<i>a,b</i>):<i>r</i> | (<i>a</i><sup>ℐ</sup>,<i>b</i><sup>ℐ</sup>) ∈ <i>r</i><sup>ℐ</sup> |

## Description Logic and Sets
Description Logic (DL) is used to "describe" concepts and roles (or classes, and relationships/properties). However, these descriptions are an abstract concept over data, rather than specifying particular data.

On the other hand, Sets describe a specific group of instances that are members of the set. This is a concrete representation of the data.

When a Concept (from DL) is applied to a particular context, then a set can be derived. For instance, when the concept "Employee" is considered in the context of a particular company, then the resulting set will contain all of the employees of that company. But when the concept is applied in the context of a different company, then this will result in a completely different set of employees. This is clearer when we combine expressions. For instance, we may want to consider nurses who are employees, and so we create the conjunction of `Nurse ⊓ Employee`. In the concept of a legal firm, the set of people who are described by this concept is likely to be an empty set, but in a healthcare company the set might be the majority of the workforce. Similarly, when roles are applied in a particular context, this creates a set of specific relationships in that context.

When Concepts and Roles are defined together in relation to one another, they form a _Model_. When a Model is applied within a context to create sets, this is referred to as _Interpreting_ the model in that context. For our Employees, we may have a role for "reportsTo" which connects most employees to their manager, and when we interpret this in the context of a specific company, we can get a set of everyone who works there, and the reporting structure of that company's Org Chart.

Because the Concepts and Roles in a model can be used to define sets in a particular context, but are not themselves sets, they are not manipulated or combined using the syntax of set operations. Instead, we have similar, related operators, that are specific to Description Logic. This is why DL has ⊓ when set theory uses ⋂, ⊔ when sets use ⋃,and ⊑ when sets use ⊆. These operators are distinct from the set operators, but are visually similar.

## Interpretations
An Interpretation ℐ=(𝚫<sup>ℐ</sup>,⋅<sup>ℐ</sup>) is defined as a set of a instances 𝚫<sup>ℐ</sup>, along with an operator ⋅<sup>ℐ</sup> that maps concepts to a subset of 𝚫<sup>ℐ</sup>, and maps roles to a subset of binary relations defined by 𝚫<sup>ℐ</sup> × 𝚫<sup>ℐ</sup>. For instance, in the context of a particular company, 𝚫<sup>ℐ</sup> could contain all the employees, contractors, business units, assets, and contracts. The ⋅<sup>ℐ</sup> mapping then maps this complete set of elements to the appropriate concepts, while also mapping relationships between elements to appropriate roles.

So in a hypothetical company "Peter", "Mary", and "Accounting" may appear within 𝚫<sup>ℐ</sup>. This company, that may both be part of the "Employee" class, with ("Mary","Accounting") and ("Peter","Accounting") being part of the "worksIn" role, and ("Peter","Mary") being an element of the "reportsTo" role.

Some roles may also connect entities to elements of a concrete domain 𝔻, where 𝔻 contains values such as strings and numbers. These sorts of roles are often referred to as _attributes_.

### Feature Chains
In the above table we can see "Feature chain" defining a composition of roles to a specific attribute. "Abstract features" describe roles that connect one entity in 𝚫<sup>ℐ</sup> to another, such as <i>g</i><sup>ℐ</sup>:𝚫<sup>ℐ</sup>→𝚫<sup>ℐ</sup> while "concrete features" describe roles that connect entities to concrete values, as in <i>h</i><sup>ℐ</sup>:𝚫<sup>ℐ</sup>→𝚫<sup>𝔻</sup>.

### Predicate Restrictions
In the "Predicate restriction" entry of the table, a set of attributes (which may be abstract roles referencing elements of 𝚫<sup>ℐ</sup>, but will typically be values in 𝚫<sup>𝔻</sup>) on an entity is referenced, where some predicate <i>P</i><sup>𝔻</sup> can be applied to these values to determine a true/false value.

For example, consider the attributes `startDate` and `endDate`. The predicate `greaterThan` can be defined as a binary predicate that returns `true` when the first argument is larger than the second, and `false` otherwise. Consequently, the expression `∃startDate,endDate.greaterThan` references a class of all elements which have `startDate` and `endDate` values where the startDate comes after the endDate (we probably want to report all instances of this class as erroneous).

Note that predicates <i>P</i><sup>𝔻</sup> are not defined by DL, and are expected to be defined elsewhere.