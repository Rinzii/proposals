---
title: "Require the comma before C varargs"
document: D4494R0
status: progress
date: 2026-12-13
audience:
  - EWG
  - CWG
author:
  - name: Ian Pike
    email: <ianpike98cs@gmail.com>
  - name: Jan Schultke
    email: <janschultke@gmail.com>
intent: Forward to CWG for C++29
references:
  - id: "CPP-DRAFT"
    citation-label: "N5054"
    title: "N5054: Working Draft, Programming Languages - C++"
    URL: "https://wg21.link/N5054"
  - id: "N3096"
    citation-label: "N3096"
    title: "Programming languages - C"
    URL: "https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3096.pdf"
    issued:
      literal: "1 April 2023"
  - id: "P1219R3"
    citation-label: "P1219R3"
    title: "Homogeneous variadic function parameters"
    URL: "https://wg21.link/p1219r3"
    author:
      - literal: "Ian Pike"
      - literal: "Eczbek"
      - literal: "Jan Schultke"
      - literal: "James Touton"
    issued:
      literal: "22 October 2026"
  - id: "P3176R1"
    citation-label: "P3176R1"
    title: "The Oxford variadic comma"
    URL: "https://wg21.link/p3176r1"
    author:
      - literal: "Jan Schultke"
    issued:
      literal: "22 November 2024"
---

# Abstract {.unnumbered .unlisted}

In C++26, `void f(int...);` is a deprecated spelling of `void f(int, ...);` ([[depr.ellipsis.comma]](https://wg21.link/N5050#page=2452)). We propose requiring the comma in C++29 whenever C varargs follow a parameter list. This would make `void f(int...);` ill-formed. Some declarations would remain well-formed with a different function type.

```{=latex}
\clearpage
```

# EWG direction {#direction}

In Búzios, EWG supported making the missing comma ill-formed in C++29. Removing the deprecated spelling would let EWG consider using `int...` for an unnamed pack of `int` parameters, as proposed in [@P1219R3]. We propose requiring the comma independently of that decision.

This would also bring C++ in line with C23 ([@N3096], 6.7.6). C has never allowed the comma to be omitted between a parameter list and the C varargs ellipsis ([@P3176R1], section 2.1).

::: {.recorded-poll label="Recorded EWG poll" source="https://github.com/cplusplus/papers/issues/297#issuecomment-7049311768" result="Consensus."}

P1219R3: Homogeneous variadic function parameters. EWG Is ok with making a missing-comma before a C varargs ill-formed in C++29

| SF  |  F  |  N  |  A  | SA  |
| :-: | :-: | :-: | :-: | :-: |
|  9  | 13  |  2  |  3  |  0  |

:::

::: {.proposed-poll label="Proposed EWG poll"}
Forward D4494R0 to CWG for inclusion in C++29.
:::

# Migration {#migration}

Some valid C++26 programs would become ill-formed because they use the deprecated spelling. For example, suppose an otherwise valid program declares `void f(int...);` at namespace scope. Under the proposed wording, a conforming implementation would have to issue at least one diagnostic message ([[intro.compliance.general]/2](https://wg21.link/N5054#page=21)).

As Table 1 shows, the comma goes between the parameter list and the C varargs ellipsis. We can insert it before switching to C++29 because the two spellings give the same function type in C++26 ([[dcl.fct]/2](https://wg21.link/N5050#page=246)).

:::: {#migration-spellings}

| Deprecated in C++26                       | With the comma                              |
| ----------------------------------------- | ------------------------------------------- |
| `int print_log(const char* fmt...);`      | `int print_log(const char* fmt, ...);`      |
| `using F = void(int...);`                 | `using F = void(int, ...);`                 |
| `template<class... Ts> void g(Ts......);` | `template<class... Ts> void g(Ts..., ...);` |

: [`Table 1:`{=html} Deprecated spellings and the same declarations with the comma.]{#migration-spellings-caption}

::::

In the last row, the comma separates the pack expansion `Ts...` from the `...` for C varargs. The declaration `template<class... Ts> void g(Ts...);`{.nobreak} has only the pack expansion and `void f(...);` has only C varargs. Neither needs a separator so both remain valid as written.

A declaration can also change meaning without a diagnostic. In the [example below](#wording-pack-expansion), `v` is a structured binding pack. C++26 treats the ellipsis in `decltype(v)...` as C varargs ([[dcl.fct]/25](https://wg21.link/N5050#page=250)). Under this proposal it would expand `v`. Inserting the comma preserves the C++26 meaning.

We could make this case ill-formed too. That would allow `decltype(v)... args` to expand `v` but reject the same expansion if we omit `args`. We propose allowing both.

```{=latex}
\clearpage
```

# Wording {#wording}

Wording is relative to [@CPP-DRAFT].

## Functions [[dcl.fct]](https://wg21.link/N5054#page=249 "9.3.4.6 Functions") {#wording-functions}

::: {#wording-pack-expansion .draftnote}

When a trailing ellipsis without a preceding comma can be parsed either as C varargs or as part of an unnamed parameter's declarator, [[dcl.fct]/26](https://wg21.link/N5054#page=254) decides which. For example, it makes the ellipsis in `Ts...` part of the declarator when `Ts` is a template parameter pack.

Removing the [parameter-declaration-list]{.grammar-term} `...` alternative leaves only the declarator parse. We therefore remove the disambiguation rule and its footnote.

The deprecated spellings below become ill-formed without a new rule.

```cpp
void f(int...);      // ill-formed: declares a pack but int names no pack
void f(int x...);    // ill-formed: no longer matches the grammar
void g(auto......);  // ill-formed: no longer matches the grammar
```

In the first declaration, `int...` now declares a function parameter pack. A function parameter pack is a pack expansion ([[dcl.fct]/25](https://wg21.link/N5054#page=253)) and its pattern has to name an unexpanded pack ([[temp.variadic]/8](https://wg21.link/N5054#page=459)). As `int` names no pack, the declaration is ill-formed for the same reason that `void f(int... x);` is ill-formed in C++26.

Consider a structured binding pack `v` whose elements are an `int` followed by a `double`. A structured binding pack is a different kind of pack from a template parameter pack ([[temp.variadic]/5](https://wg21.link/N5054#page=458)). The type `decltype(v)` neither names an unexpanded template parameter pack nor contains `auto`.

```cpp
template<class...> struct Types {};

template<class T> void inspect(T x) {
  auto [...v] = x;
  using R = Types<decltype(v)(decltype(v)...)...>;
  // [dcl.fct]/26 as written: Types<int(int, ...), double(double, ...)>
  // proposed wording:        Types<int(int, double), double(int, double)>
}
```

Under [[dcl.fct]/26](https://wg21.link/N5054#page=254) as written, the inner `...` is C varargs and the outer `...` expands both occurrences of `v`. With the proposed wording, the inner `...` expands `v` in the parameter type. The outer `...` still expands `v` in the return type ([[temp.variadic]/8](https://wg21.link/N5054#page=459)). Writing `decltype(v)(decltype(v), ...)`{.nobreak} with the comma gives the first result with either wording.

:::

```{=latex}
\clearpage
```

Modify [[dcl.fct]/1](https://wg21.link/N5054#page=249) and [[dcl.fct]/3](https://wg21.link/N5054#page=250) as follows and remove [[dcl.fct]/26](https://wg21.link/N5054#page=254) with its footnote:

:::: {#wording-comma-requirement .wording}

[[1]{.pnum}](https://wg21.link/N5054#page=249) [...]

```diff
  @*parameter-declaration-clause*@:
      ...
      @*parameter-declaration-list~opt~*@
      @*parameter-declaration-list*@ , ...
-     @*parameter-declaration-list*@ ...
```

[...]

[[3]{.pnum}](https://wg21.link/N5054#page=250) [...]
[Where syntactically correct and where "`...`" is not part of an *abstract-declarator*, "`...`" is synonymous with "`, ...`". A *parameter-declaration-clause* of the form `$parameter-declaration-list$ ...`{.default} is deprecated ([depr.ellipsis.comma]).]{.rm}
[...]

[[26]{.pnum}](https://wg21.link/N5054#page=254) [There is a syntactic ambiguity when an ellipsis occurs at the end of a *parameter-declaration-clause* without a preceding comma. In this case, the ellipsis is parsed as part of the *abstract-declarator* if the type of the parameter either names a template parameter pack that has not been expanded or contains `auto`; otherwise, it is parsed as part of the *parameter-declaration-clause*.]{.rm}

[[69)]{.pnum}](https://wg21.link/N5054#page=254) [One can explicitly disambiguate the parse either by introducing a comma (so the ellipsis will be parsed as part of the *parameter-declaration-clause*) or by introducing a name for the parameter (so the ellipsis will be parsed as part of the *declarator-id*).]{.rm}

::::

## Annex D (normative) Compatibility features [[depr]](https://wg21.link/N5054#page=2466 "Annex D Compatibility features") {#wording-deprecation}

Remove [[depr.ellipsis.comma]](https://wg21.link/N5054#page=2467):

:::: {#wording-removed-ellipsis-clause .wording}

::::: {.rm}

[[D.5]{.pnum}](https://wg21.link/N5054#page=2467)
[**Non-comma-separated ellipsis parameters [depr.ellipsis.comma]**]{.rm}

[A *parameter-declaration-clause* of the form `$parameter-declaration-list$ ...`{.default} is deprecated ([dcl.fct]).]{.rm}

:::::: {.example num=1}

```cpp
void f(int...);         // deprecated
void g(auto...);        // OK, declares a function parameter pack
void h(auto......);     // deprecated
```

::::::

:::::

::::

```{=latex}
\clearpage
```

## Annex C (informative) Compatibility [[diff]](https://wg21.link/N5054#page=2424 "Annex C Compatibility") {#wording-compatibility}

Add a new entry to [[diff.cpp26.dcl]](https://wg21.link/N5054#page=2424) before the [[dcl.init]](https://wg21.link/N5054#page=260 "9.5 Initializers") entry:

:::: {.wording}

::::: {.add}

[]{#wording-compatibility-entry}[**Affected subclause:** [dcl.fct]]{.add}

[**Change:** A comma is required between a *parameter-declaration-list* and a following ellipsis.]{.add}

[**Rationale:** Distinguish a vararg function from a function with a trailing function parameter pack.]{.add}

[**Effect on original feature:** A valid C++ 2026 declaration that omits this comma is ill-formed if the ellipsis cannot be parsed as part of the *abstract-declarator* of the last *parameter-declaration*. If it can, that *parameter-declaration* now declares a function parameter pack. The resulting pack expansion can change the function type or make the declaration ill-formed ([temp.variadic]). Inserting the comma preserves the original function type.]{.add}

:::::: {.example num=1}

```cpp
template<class... Ts> void a(Ts...);   // OK, declares a function parameter pack
void b(auto...);                       // OK, declares a function parameter pack
void c(int, ...);                      // OK, declares a vararg function
void d(...);                           // OK, declares a vararg function
void e(int...);                        // ill-formed; previously well-formed
void f(int x...);                      // ill-formed; previously well-formed
void g(auto......);                    // ill-formed; previously well-formed
void h(auto..., ...);                  // OK, declares a vararg function
```

::::::

:::::

::::

# Acknowledgments {#acknowledgments}

Thanks to Eczbek and James Touton for their work on [@P1219R3], which this paper grew out of.

