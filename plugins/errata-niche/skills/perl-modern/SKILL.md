---
name: perl-modern
description: Use when writing or reviewing Perl 5.32+ code and unsure which feature is available in which version, or when porting legacy Perl idioms forward. Covers the version-gated feature table (5.32/5.36/5.38/5.40/5.42/5.44) and the legacy-to-modern anti-pattern mapping.
---

# Modern Perl

## Version-gated features

| Feature | Since | Notes |
|---|---|---|
| `isa` infix operator | 5.32 | replaces `blessed($o) && $o->isa('X')` |
| `use v5.36` baseline | 5.36 | enables strict, warnings, signatures, `say` |
| `builtin 'true', 'false'` | 5.36 | experimental in 5.36, stable in 5.40 |
| `for_list` (multi-var for) | 5.36 | experimental in 5.36, stable in 5.40 |
| `class`/`field`/`method` (Corinna) | 5.38 | `use feature 'class'; no warnings 'experimental::class';` |
| native `try`/`catch` | 5.40 | stable; earlier versions use Try::Tiny |
| `any` / `all` operators | 5.42 | experimental; `use feature 'keyword_any'` / `'keyword_all'` |
| `:writer` field attribute, `my method`, `->&` | 5.42 | part of the experimental `class` feature |
| named parameters in signatures (`:$x`) | 5.44 | experimental |

## Legacy-to-modern conversion

| Legacy | Modern |
|---|---|
| `use strict; use warnings;` | `use v5.36;` |
| `my ($x, $y) = @_;` | `sub foo($x, $y) { ... }` |
| `@{ $ref }` / `%{ $ref }` | `$ref->@*` / `$ref->%*` |
| `open FH, "< $file"` | `open my $fh, '<:encoding(UTF-8)', $file` |
| blessed hashref | Moo class with types |
| `$1, $2, $3` | `$+{name}` named captures |
| `eval { }; if ($@)` | Try::Tiny or native try/catch (5.40+) |
| `BEGIN { require Exporter }` | `use Exporter 'import';` |
| manual file ops | Path::Tiny |
| `blessed($o) && $o->isa('X')` | `$o isa 'X'` (5.32+) |

## Gotcha

Deep reads autovivify every intermediate level: `my $x = $config->{cache}{host}` creates `$config->{cache} = {}` even though it returns `undef` (only the final key stays absent). Guard with `exists $config->{cache} && exists $config->{cache}{host}`, or add `no autovivification;` (CPAN pragma) in the lexical scope.
