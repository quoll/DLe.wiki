## Description Logic
Description Logic (DL) provides a formal notation and set of semantics for describing data. The following table provides the names and syntax for standard DL, as listed in ["Introduction to Description Logic"](https://www.cambridge.org/core/books/an-introduction-to-description-logic/6D329698AFC2E6C6C5C15801ED9B6D07 " by Baader, Horrocks, Lutz, and Sattler").

| Name   | Syntax |
|--------|:--------:|
| Top    |   ⊤      |
| Bottom |   ⊥      |
| Conjunction | _C_ ⊓ _D_ |
| Disjunction | _C_ ⊔ _D_ |
| Negation    | ¬<i>C</i>    |
| Existential restriction | ∃<i>r.C</i> |
| Value restriction | ∀<i>r.C</i> |
| Self restriction | ∃<i>r</i>.Self |
| Unqualified number restriction | (≤<i>n r</i>) <br> (≥<i>n r</i>) <br> (=<i>n r</i>) |
| Qualified number restriction | (≤<i>n r.C</i>) <br> (≥<i>n r.C</i>) <br> (=<i>n r.C</i>) |
| Nominal | {<i>a</i>} |
| Role value map | _r_ ⊑ _s_ |
| Predicate restriction | ∃<i>c<sub>1</sub></i>,…,<i>c<sub>k</sub>.P</i> |
| Role composition | _r_ ∘ _s_ |
| Inverse role | <i>r⁻</i> |
| Feature chain | <i>g<sub>1</sub>⋯g<sub>n</sub>h</i> &nbsp; &nbsp; <sup>❇︎</sup> |
| General Concept Inclusion | _C_ ⊑ _D_ |
| Concept Definition | _A_ ≡ _C_ |
| Role inclusion | _r_ ⊑ _s_ |
| Role disjointness | Disj(<i>r,s</i>) |
| Role transitivity | Trans(<i>r</i>) |
| Role functionality | Func(<i>r</i>) |
| Role reflexivity | Ref(<i>r</i>) |
| Role irreflexivity | Irref(<i>r</i>) |
| Role symmetry | Sym(<i>r</i>) |
| Role antisymmetry | Asym(<i>r</i>) |
| Concept assertion | <i>a</i>:<i>C</i> |
| Role assertion    | (<i>a,b</i>):<i>r</i> |

All of the above notation is supported in DLe.

<sup>❇︎</sup> The default feature chain syntax simply concatenates properties. This won't work for general properties:  
e.g. `parentsiblingchildname ⊑ cousinName`

Instead, the composition character `∘` is also used for chains:  
`parent ∘ sibling ∘ child ∘ name ⊑ cousinName`

