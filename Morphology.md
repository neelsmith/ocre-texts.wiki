The directory `ocre-morphology` has a `tabulae` dataset: tabular files with stems and inflectional rules for building a morphological parser using `tabulae`.

To work simultaneously with the numismatic corpus and its morphological analysis, we first create a collection of `AnalyzedTokens` as follows:

1. generate a word list of unique forms in the corpus
2. parse the complete wordlist, and save the output (in SFST format)
3. use `tabulae`'s `FstFileReader` to read the SFST output, and create a complete collection of `AnalyzedTokens`
