# Genes

A Unity puzzle game for learning genetics, built for the Bulgarian IT olympiad (author is in 10th grade).
The user writes in Bulgarian and sometimes in English. Reply in the language of their message.

## Rules for Claude

- **Never commit, push, or create branches/PRs.** The user does all git operations themselves.
  Only edit files in the working tree.
- Don't design the puzzle/level structure until the user asks. They want the core idea settled first.

## Core idea

The player changes the genes of a flower and **immediately sees the result** on the flower.
Visualization is the heart of the project: genetics you can see, not letters in a table.

1. **Flower that reacts to genes.** A procedurally generated flower whose stem, leaves, petal color,
   pattern and petal count are driven by its genotype. Changing an allele updates the flower right away.
2. **Visible crossing.** Pick two parents and get real offspring flowers. Ratios show up as flowers
   (for example 3 red : 1 white), not as numbers.
3. **Explanations of mistakes.** The game explains *why* a result happened: which gene, which parent.
4. **Level editor.** Teachers and students create their own puzzles and share them.
5. **Teacher mode.** A class joins with a code, and the teacher sees progress and common mistakes.

Platform: Unity. A WebGL build (playable in the browser) is a nice-to-have, not a requirement.

Deferred / rejected for now: zoom from flower down to DNA, animations (maybe as polish at the end),
"your own DNA" mode (too complex).

## Flower traits

The flower is fictional, but each trait is modeled on a real example. Each trait teaches a different
inheritance type that 10th-grade genetics covers.

| # | Trait | Gene / alleles | Inheritance | Visual | Real-world example |
|---|---|---|---|---|---|
| 1 | Stem height | `T` tall / `t` short | Complete dominance | Long or short stem | Mendel's peas |
| 2 | Leaf shape | `L` smooth / `l` serrated | Complete dominance | Leaf shape | Classic Mendelian trait |
| 3 | Petal color | `R` / `r` | Incomplete dominance | `RR` red, `Rr` pink, `rr` white | Four o'clock flower, snapdragon |
| 4 | Pattern | `S` stripes, `D` dots, `o` none | Codominance + multiple alleles | `SD` shows both stripes and dots | ABO blood groups |
| 5 | Pigment | `C` present / `c` absent | Epistasis | `cc` makes the flower white regardless of `R` | Sweet pea (Bateson & Punnett) |
| 6 | Petal count | `A1`, `A2`, `A3` | Polygenic (additive) | Each dominant allele adds a petal: 4 to 10 | Human height, skin color |

Order of introduction (difficulty): 1–2 → 3 → 4 → 5 → 6.

Left out on purpose:
- **Sex-linked inheritance.** Most flowers have both sexes in one plant, so it would be biologically wrong.
  It could come later with a second organism (fruit fly, cat).
- **Linked genes / crossing over.** Possible later as an advanced level (for example height and leaf
  shape on the same chromosome).

## Architecture principle

Keep genetics and graphics separate:

**Genotype** (allele pairs) → **genetics module** (computes traits) → **phenotype** (plain values:
stem length, color, petal count, pattern type) → **flower renderer** (only draws those values).

- The renderer knows nothing about genetics. The genetics module knows nothing about graphics.
- The genetics module should be plain C#, independent of Unity scene objects, and covered by tests.
  It is also what generates explanations of mistakes, so user-made levels get explanations automatically.

## Open questions

- Olympiad deadline: unknown.
- Which inheritance types the user's textbook covers: to be checked.
