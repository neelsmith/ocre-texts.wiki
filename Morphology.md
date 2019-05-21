The directory `ocre-morphology` has a `tabulae` dataset, that is, tabular files with stems and inflectional rules for building a morphological parser using `[tabulae](https://github.com/neelsmith/tabulae)`.

To work simultaneously with the numismatic corpus and its morphological analysis, we first create a collection of `AnalyzedTokens` as follows:

1. generate a word list of unique forms in the corpus
2. parse the complete wordlist, and save the output (in SFST format)
3. use `tabulae`'s `FstFileReader` to read the SFST output, and create a complete collection of `AnalyzedTokens`

We can easily work with the corpus in relation to this collection, because the `AnalyzedToken` includes a `literalToken` member that gives the surface form.  If we parse the corpus into a series of tokens, say `analyses`, using the `NormalizedLegendOrthography` object, then for any token `tkn` of type `LexicalToken`, we can find its parses with 

    analyses.filter(_.literalToken == tkn.string)