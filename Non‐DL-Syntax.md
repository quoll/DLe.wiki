## Predicate Definitions
Most useful systems require predicates to constrain values in the model. Most applications of this go beyond what Description Logic and OWL are capable of. DLe uses the "Equal To By Definition" ≝ character to define predicates like this:
<img width="62" height="65" alt="Equal To By Definition" src="https://github.com/user-attachments/assets/460638bb-54aa-443c-a728-07dfa72258ff" />

Predicates defined this way accept an argument list in parentheses, should use First Order Logic, and be easy to interpret without explanation. For instance:
```
greaterThan(x,y) ≝ x > y
afterNow(x) ≝ x > now()
```

## Class Definitions
Predicate definitions are the preferred extension to DL, as they can be used in "Predicate Restrictions", which _are_ a part of DL. However, classes can also be defined using a rule-like syntax:
```
StartAfterEnd ≝ ∃startDate.?s ⊓ ∃endDate.?e ⊓ gt(?s,?e)
```
This states that the `StartAfterEnd` class is defined by:
 * A class that has a `startDate` attribute (values of this attribute are referred to in the expression as `?s`)
 * Intersected with a class that has an `endDate` attribute (values of this attribute are referred to in the expression as `?e`)
 * Intersected with cases where `gt` applied to `?s` and `?e` will return `true`.

The operators `gt`, `lt`, `ge`, `le`, and `eq` are commonly interpreted to mean "greater than", "less than", "greater than or equal to", "less than or equal to", and "equals".

### Note
The above definition syntaxes are not formal, but instead will be understood in context by an LLM.

## Annotations
DLe accepts the following annotations:

_TODO_