# Pull request title and description conventions

Your PR title and description provide useful context to reviewers. Once a PR is merged, they determine its commit message, and this way help future users understand how mathlib is changed. To make the best use of them, we follow the following conventions.

## General comments

The PR description must be essentially human-written (see [our AI policy](contribute/index.html#use-of-ai) for details).

PR descriptions should provide a concise summary of the important changes (particularly so for large or complex PRs). There is no need to repeat every detail, that's what the diff is for.
However, more important is to explain the reasoning *behind* a change. (This can require explaining the change itself.)
This includes describing the motivation for it and elaborating on design decisions or trade-offs made.

Write for a reasonably expert mathlib contributor (not for a bot): minimise noise or excessive verbosity (such as "testing plan" sections).

## Specific format

Please format your PR description in line with the following format.

The PR title will become the first line of the commit message. It should have the following format:

```markdown
  <type>(<optional-scope>): <subject>
```

The PR description contains two parts, separated by `---`. Only the first part will be appended to the commit message when the PR is merged. The description should have the following format:
```markdown
  <body>
  <NEWLINE>
  <footer>
  <NEWLINE>
  ---
  <NEWLINE>
  <dependencies>
  <details>
  <AI disclosure>
```

`<type>` is:

 - feat (feature)
 - fix (bug fix)
 - doc (documentation)
 - style (formatting, missing semicolons, ...)
 - refactor
 - test (when adding missing tests)
 - chore (maintain)
 - perf (performance improvement, optimization, ...)
 - ci (for changes to github workflows, other automation)

`<optional-scope>` is a name of module or a directory which contains changed modules.
This is not necessary to include, but may be useful if the `<subject>` is insufficient.
The `Mathlib` directory prefix is always omitted.
For instance, it could be

- Data/Nat/Basic
- Algebra/Group/Defs
- Topology/Constructions

`<subject>` has the following constraints:

- use imperative, present tense: "change" not "changed" nor "changes"
- do not capitalize the first letter
- no dot(.) at the end

`<body>` has the following constraints:

- just as in ``<subject>``, use imperative, present tense
- include motivation for the change and contrast with previous
  behavior

`<footer>` is optional and may contain two items:

- Breaking changes: All breaking changes have to be mentioned in
  footer with the description of the change, justification and
  migration notes
- Referencing issues: Closed bugs should be listed on a separate line
  in the footer prefixed with "Closes" keyword like this: Closes #123, #456

`<dependencies>` if this PR depends on others, they should be listed 
in checkbox format, i.e., `- [ ] depends on: #XXXX`

<details> Can be any further information for reviewers, such as design questions deserving further scrutiny, or broader context that does not belong into a commit message.

`<AI disclosure>: if AI was used to produce this PR, the description should say so and specify how.

## Examples

An example where `<scope>` is not necessary might be:

```markdown
feat: have library search use the whole range for replacement

previously `apply? using h` would replace to `refine blah using h` rather than `refine blah`.

This also changes the diagnostic message to be on the whole syntax `apply? using h` rather than just the `apply?` bit, which seems fine to me.
```

And an example where including `<scope>` does add value:

```markdown
doc(CategoryTheory/EssentialImage): typo and punctuation

Fix a typo, add two periods.
```

An example with dependent PRs:

```markdown
feat: the norm on `Unitization` is a C⋆-norm

This shows that C⋆-algebras are always `RegularNormedAlgebra`s, so that their `Unitization` is equipped with a norm. Moreover, we show this norm is a C⋆-norm.

---

- [ ] depends on: #5330
- [ ] depends on: #5741
- [ ] depends on: #5742
- [ ] depends on: #5743
```
