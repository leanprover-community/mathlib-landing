# Documentation style

All pull requests must meet the following documentation standards. See
[the `doc-gen` repo](https://github.com/leanprover/doc-gen4) for information about the
[automatically generated doc pages](https://leanprover-community.github.io/mathlib4_docs/).

## Header comment

Each mathlib file should start with (in order):

* a header comment with copyright information (see the [recommendations in our style guidelines](style.html#copyright-header))
* the `module` token
* the list of imports ([grouped and sorted](style.html#imports))
* a [module docstring](style.html#module-docstrings) containing general documentation, written
  in [Verso](#verso)

(See the example below.)

Headers use atx-style headers (with hash signs, no underlying dash).
The open and close delimiters `/-!` and `-/` should appear on their own lines.

The mandatory title of the file is a first level header. It is followed by a summary of the content
of the file.

The other sections, with second level headers are (in this order):
* *Main definitions* (optional, can be covered in the summary)
* *Main statements* (optional, can be covered in the summary)
* *Notation* (omitted only if no notation is introduced in this file)
* *Implementation notes* (description of important design decisions or interface features,
  including use of type classes and `simp` canonical form for new definitions)
* *References* (references to textbooks or papers, or Wikipedia pages)
* *Tags* (a list of keywords that could be useful when doing text search in mathlib to find where
  something is covered)

References should refer to bibtex entries in [the mathlib citations file](https://github.com/leanprover-community/mathlib4/blob/master/docs/references.bib).
See the [Citing other works](#citing-other-works) section below.

The following code block is an example of a file header.

```lean
/-
Copyright (c) 2018 Robert Y. Lewis. All rights reserved.
Released under Apache 2.0 license as described in the file LICENSE.
Authors: Robert Y. Lewis
-/
module

public import Mathlib.Algebra.Order.AbsoluteValue.Basic
public import Mathlib.NumberTheory.Padics.PadicVal.Basic

/-!
# p-adic norm

This file defines the `p`-adic norm on `ℚ`.

The `p`-adic valuation on `ℚ` is the difference of the multiplicities of `p` in the numerator and
denominator of `q`. This function obeys the standard properties of a valuation, with the appropriate
assumptions on `p`.

The valuation induces a norm on `ℚ`. This norm is a nonarchimedean absolute value.
It takes values in `{0} ∪ {1/p^k | k ∈ ℤ}`.

## Implementation notes

Much, but not all, of this file assumes that `p` is prime. This assumption is inferred automatically
by taking `[Fact p.Prime]` as a type class argument.

## References

* {cite "gouvea1997"}[F. Q. Gouvêa, _p-adic numbers_]
* {cite "lewis2019"}[R. Y. Lewis, _A formal proof of Hensel's lemma over the p-adic integers_]
* [Wikipedia: P-adic number](https://en.wikipedia.org/wiki/P-adic_number)

## Tags

p-adic, p adic, padic, norm, valuation
-/
```

## Doc strings

Every definition and major theorem is required to have a doc string.
(Doc strings on lemmas are also encouraged, particularly if the lemma has any mathematical content
or might be useful in another file.)
These are introduced using `/--` and closed by `-/` above the definition, with either newlines or
single spaces between the markers and the text.
Subsequent lines in a doc-string should not be indented.
They are written in Verso and can contain LaTeX: see [below](#verso). If a doc string is a complete
sentence, then it should end in a period. Named theorems, such as the **mean value theorem**, should
be bold faced (i.e., with one asterisk before and after: `*mean value theorem*`).

Doc strings should convey the mathematical meaning of the definition. They are allowed to lie
slightly about the actual implementation. The following is a doc string example:

```lean
/-- If `q ≠ 0`, the `p`-adic norm of a rational `q` is `p ^ (-padicValRat p q)`.
If `q = 0`, the `p`-adic norm of `q` is `0`. -/
noncomputable def padicNorm (p : ℕ) (q : ℚ) : ℚ :=
  if q = 0 then 0 else (p : ℚ) ^ (-padicValRat p q)
```

An example that is slightly lying but still describes the mathematical content would be:

```lean
/-- `padicValRat` defines the valuation of a rational `q` to be the valuation of `q.num` minus the
valuation of `q.den`. If `q = 0` or `p = 1`, then `padicValRat p q` defaults to `0`. -/
noncomputable def padicValRat (p : ℕ) (q : ℚ) : ℤ :=
  padicValInt p q.num - multiplicity p q.den
```

### Tactic documentation

Tactics should have a docstring that matches the [Lean documentation style guide](https://github.com/leanprover/lean4/blob/master/doc/style.md#tactics).
Key points are: Be complete and self-contained but brief. The docstring should start with a full
sentence that has the tactic as the subject. (Example: "`rewrite [e]` uses the expression `e` as a
rewrite rule on the main goal.") All different options and forms of the tactic should appear in a
bulleted list. The "Examples:" section, if any, should be a sequence of code blocks.

### Linting

The `docBlame` linter lists all definitions that do not have doc strings. The `docBlameThm`
linter will list theorems and lemmas that do not have doc strings. The `tacticDocs` linter lists
all tactics that do not have docstrings.

To run only the `docBlame` linter, add the following to the end of your lean file:
```
#lint only docBlame
```
To run only the `docBlame` and `docBlameThm` linters, add the following to the end of your lean
file:
```
#lint only docBlame docBlameThm
```
To run the all default linters, including `docBlame` and `tacticDocs`, add the following to the end
of your lean file:
```
#lint
```
To run all the default linters, including `docBlame` and run `docBlameThm`, add the following to
the end of your lean file:
```
#lint docBlameThm
```

## Verso

Doc strings and module docstrings in mathlib are written in
[Verso](https://github.com/leanprover/verso). In practice, writing Verso is similar to writing Markdown.

As of late 2026, Verso suggestions are turned off and several Verso features are not widely used yet. The following sections only describe patterns which are currently common in mathlib.

### Text

* Emphasis is written with underscores (`_emphasis_`), and bold with single asterisks (`*bold*`).
* Lists use `*` as the bullet, or `1.` if they are numbered. Leave a blank line after a list, since
  the text that follows otherwise becomes part of the last item.
* To use `*`, `_`, `[`, `]`, `{` or `}` literally, put the expression in backticks or escape the
  character with a backslash, as in `\[`.

### Code

We generally put references to Lean declarations or variables in between backticks, e.g. `Finset.card_pos`.

For longer non-text passages, code blocks are common.
There are three common kinds of code blocks:

* ```` ```lean ```` blocks are compiled together with the file, and have to compile without errors.
* ```` ```code lean ```` blocks are for Lean code that cannot be compiled where it stands, such as
  sketches or code using later declarations. They are not checked.
* ```` ``` ```` blocks without a language are for everything that is not Lean code.

### LaTeX

For simple expressions, prefer Unicode in backticks, such as `n` or `a ∈ s`. When LaTeX is more
readable, it can be included in two ways:

* `` $`2^n - 1` `` renders math inline,
* `` $$`\sum_{i \in s} w_i z_i` `` renders math in "display mode".

### Links

Links are written `[text](https://example.org)`. To show the URL itself, use the `url` role:

```text
{url}`https://example.org`
```

Parentheses inside the target of a `[text](...)` link have to be escaped, as in
`https://en.wikipedia.org/wiki/Ideal_\(order_theory\)`.

To refer to a library note, use the `library_note` role, which warns if the note does not exist:

```text
See {library_note}`reducible non-instances`.
```

## Sectioning comments

It is common to structure a file in sections, where each section contains related declarations.
By describing the sections with module documentation `/-! ... -/` at the beginning,
these sections can be seen in the documentation.

While these sectioning comments will often correspond to `section` or `namespace` commands,
this is not required. You can use sectioning comments inside of a section or namespace, and you can
have multiple sections or namespaces following one sectioning comment.

Sectioning comments are for display and readability only. They have no semantic meaning.

Titles inside sectioning comments should be third-level headers `###` if the module docstring of the
file contains second-level headers (such as `## Main definitions`), and second-level headers `##` if
it only has a title. Titles of subsections are one level deeper.

If the comment is more than one line long, the delimiters `/-!` and `-/` should appear on their own
lines.

See [Lean/Expr/Basic.lean](https://github.com/leanprover-community/mathlib4/blob/master/Mathlib/Lean/Expr/Basic.lean) for an example in practice.

```lean
namespace BinderInfo

/-! ## Declarations about `BinderInfo` -/

/-- The brackets corresponding to a given `BinderInfo`. -/
def brackets : BinderInfo → String × String
  | BinderInfo.implicit => ("{", "}")
  | BinderInfo.strictImplicit => ("{{", "}}")
  | BinderInfo.instImplicit => ("[", "]")
  | _ => ("(", ")")

end BinderInfo

namespace Name

/-! ## Declarations about `name` -/

/-- Find the largest prefix `n` of a `Name` such that `f n != none`, then replace this prefix
with the value of `f n`. -/
def mapPrefix (f : Name → Option Name) (n : Name) : Name := Id.run do
  if let some n' := f n then return n'
  match n with
  | anonymous => anonymous
  | str n' s => mkStr (mapPrefix f n') s
  | num n' i => mkNum (mapPrefix f n') i
```

## Theories documentation

In addition to documentation living in Lean files, we have [theories documentation](../theories.html)
where we give overviews spanning several Lean files, and
more mathematical explanations in cases where formalization requires slightly exotic points of view,
see for instance the [topology documentation](../theories/topology.html).

## Citing other works

To cite papers and books in doc strings, the references should first be added
to the BibTeX file: `docs/references.bib`. To normalize the file with `bibtool`, you
can run:

```text
bibtool --preserve.key.case=on --preserve.keys=on --print.use.tab=off --pass.comments=on -s -i docs/references.bib -o docs/references.bib
```

Works are then cited with the `cite` role, which takes the citation key used in
`docs/references.bib`, followed by the text to display in square brackets. In the online docs, this
text becomes a link to the
[References page](https://leanprover-community.github.io/mathlib4_docs/references.html).

### In the list of references

Every work cited in a file should be listed in the *References* section of its module docstring. The
entries have the following format:

```text
## References

* {cite "axler2024"}[S. Axler, _Linear Algebra Done Right_]
* {cite "simon2011"}[B. Simon, _Convexity_], Chapter 8
* {cite "Tent_Ziegler"}[K. Tent, M. Ziegler, _A Course in Model Theory_]
* [Wikipedia: P-adic number](https://en.wikipedia.org/wiki/P-adic_number)
```

That is:

* Give the initials and last name of each author, followed by the title in underscores, all separated
  by commas.
* Chapters, sections, theorem numbers and the like go after the closing bracket.
* Websites without a BibTeX entry are given as a link with a descriptive name, not as a bare URL.

### In running text

Everywhere else, use the last name of the author and the year:

```text
This is Theorem 7.68(a) from {cite "axler2024"}[Axler 2024].
```

Join the names of several authors with an en dash, as in
`{cite "avigad-carneiro-hudon2019"}[Avigad–Carneiro–Hudon 2019]`. For more than three authors, use
"et al.", as in `{cite "egno15"}[Etingof et al. 2015]`.

## Cross-references to external mathematical databases

Declarations that appear in an external database can be tagged with a cross-reference
attribute, such as `@[stacks 0123]` or `@[wikidata Q12345]`, which is then rendered as a link to the database item in the declaration's auto-generated documentation entry. Attributes also accept an optional comment, as in
`@[stacks 0123 "only the first part is formalized"]`. See
[the cross-reference attributes docs page](https://leanprover-community.github.io/mathlib4_docs/Mathlib/Tactic/CrossRefAttribute.html#Cross-reference-attributes)
for the databases currently supported and the identifier format each one expects. 

## Language

Documentation should be written in English.
Any common spelling (e.g. British, American or Australian English) is acceptable.
Pull requests should not be made that only change which of these spellings are used,
but it is acceptable to change the spelling
as part of a PR that substantially enhances the documentation.
Contrast this with the rule for [declaration names](naming.html#spelling),
which should use American English spelling.

## Examples

The following files are maintained as examples of good documentation style:

* [Mathlib.NumberTheory.Padics.PadicNorm](https://github.com/leanprover-community/mathlib4/blob/master/Mathlib/NumberTheory/Padics/PadicNorm.lean)
* [Mathlib.Topology.Basic](https://github.com/leanprover-community/mathlib4/blob/master/Mathlib/Topology/Basic.lean)
* [Analysis.Calculus.ContDiff.Basic](https://github.com/leanprover-community/mathlib4/blob/master/Mathlib/Analysis/Calculus/ContDiff/Basic.lean)
