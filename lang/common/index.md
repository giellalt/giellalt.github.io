# Language models (transducers)

Working with LEXC, TWOLC and Constraint Grammar

## Overview over language models

- [Language model overview](LangModelOverview.html) — Overview of all language models grouped by maturity.

## Transducers

- [Transducer infrastructure](../../infra/Infrastructure.md)
- [Tutorials for lexc, twolc and constraint grammar](Tutorials.html)
- [Test scripts and routines for work on the language models](developingwork.html)
- [Handling morphological variation in lexc](Variation_in_lexc.html)
- [Principles for common (language-independent) lexicon entries](PrinciplesForCommonTagsAndLexiconEntries.html)

### Specialised transducers

There is machinery in place to handle systematic variation in things like **orthography**, **writing systems**, **dialectal** variation and **geographical** variation. The setup for each is documented here:

- [Alternative orthographies](ALtOrth.md)
- Alternative Writing system (TBW)
- Dialectal variation (TBW)
- Geographic variation (TBW)

## Constraint grammar

### Documentation to Nordplus course spring 2027

- [Short intro (Wikipedia)](https://en.wikipedia.org/wiki/Constraint_grammar)
- [Vislcg3-sida](https://edu.visl.dk/constraint_grammar.html)
- [Vislcg3 basic tutorial](https://edu.visl.dk/cg3_howto.pdf)
- [vislcg3-dokumentasjonen](https://edu.visl.dk/cg3/single/)
- [vislcg3 lab](https://edu.visl.dk/cglab.htm)

### Regression testing

Stand in `lang-xxx` (where xxx = your language) and do

`sh devtools/check_analysis_regressions.sh --help`

The command documents **regression testing**.



## Shared resources

Description of [how to set up](SharedResources.md) shared resources.

## Documentation of tags

These links document the different types of tags used in the grammar models.

- [How the different tags are interacting with the FSTs](DifferentFSTs.html)
- [Harmonising the most frekvent derivations in Saami languages](DerivationOverview.html)
- [Compoundtags](CompoundTags.html)
- [Morphological tags](MorphologicalTags.html)
- [Derivational tags](DerivationOverview.html)
- [Syntax](docu-sme-syntaxtags.html)
- [Dependency](docu-deptags.html)
- [Semantic tags](SemanticTags.html)

## Language-specific documentation

- [Work on each languages is documented on their respective pages](https://giellalt.github.io/LanguageModels.html)
- [Page for improving our linguistic analysis for the Saami languages](../smi/index.html)

## Obsolete documentation

Here we keep some documentation that _now is obsolete_, but that we
don't want to throw away. Sometimes looking at how things were before
help us understand the present situation, or it may support our memory.

- [The original sme flowchart over the old infra](../sme/docu-sme-flowchart.html)
- [The makefile setup in our old infra](../sme/docu-sme-makefile.html)
- [Our oldinfra system for flag diacritics"](../sme/docu-sme-flag-diacritics.html)
