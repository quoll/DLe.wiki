## Description Logic
Description Logic (DL) provides a formal notation and set of semantics for describing data. The following table provides the names and syntax for standard DL, as listed in ["Introduction to Description Logic"](https://www.cambridge.org/core/books/an-introduction-to-description-logic/6D329698AFC2E6C6C5C15801ED9B6D07 " by Baader, Horrocks, Lutz, and Sattler").

| Name   | Syntax |
|--------|:--------:|
| Top    |   ⊤      |
| Bottom |   ⊥      |
| Conjunction | $\mathcal{C \sqcap D}$ |
| Disjunction | $\mathcal{C \sqcup D}$ |
| Negation    | $\mathcal{\neg C}$    |
| Existential restriction | $\mathcal{\exists r.C}$ |
| Value restriction | $\mathcal{\forall r.C}$ |
| Self restriction | $\mathcal{\exists r.\text{Self}}$ |
| Unqualified number restriction | $\mathcal{(\leq n\ r)}$ <br> $\mathcal{(\geq n\ r)}$ |
| Qualified number restriction | $\mathcal{(\leq n\ r.C)}$ <br> $\mathcal{(\geq n\ r.C)}$ |
| Nominal | $\mathcal{\{a\}}$ |
| Role value map | $\mathcal{r ⊑ s}$ |
| Predicate restriction | $\mathcal{\exists c_1,\dots,c_k.P}$ |
| Role composition | $\mathcal{r\circ s}$ |
| Inverse role | $\mathcal{r^-}$ |
| Feature chain | $\mathcal{g_1\cdots g_n h}$ |
| General Concept Inclusion | $\mathcal{C ⊑ D}$ |
| Concept Definition | $\mathcal{A \equiv C}$ |
| Role inclusion | $\mathcal{r ⊑ s}$ |
| Role disjointness | Disj($\mathcal{r,s}$) |
| Role transitivity | Trans($\mathcal{r,s}$) |
| Role functionality | Func($\mathcal{r,s}$) |
| Role reflexivity | Ref($\mathcal{r,s}$) |
| Role irreflexivity | Irref($\mathcal{r,s}$) |
| Role symmetry | Sym($\mathcal{r,s}$) |
| Role antisymmetry | Asym($\mathcal{r,s}$) |
| Concept assertion | $\mathcal{a:C}$ |
| Role assertion    | $\mathcal{(a,b):r}$ |

All of the above notation is supported in DLe.