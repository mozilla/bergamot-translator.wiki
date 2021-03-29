### Goal
[translate](https://github.com/browsermt/bergamot-translator/blob/main/src/AbstractTranslationModel.h#L61) API input/output examples:

    std::vector<TranslationResult> translate(std::vector<std::string> &&texts, TranslationRequest request)

### Cases
For brevity and simplicity, all the `views` are represented as strings and use following nomenclature for easy referencing:

- TEXTn_SENTENCEm = mth Sentence of `texts[n-1]` (e.g. TEXT1_SENTENCE1 = 1st Sentence of `texts[0]`)

- TEXTn_SENTENCE-TRANSLATEDi = Translation of ith Sentence of nth entry of `texts`
    - e.g. TEXT1_SENTENCE-TRANSLATED1 = Translation of 1st Sentence of nth entry of `texts`)

- Response = `std::vector<TranslationResult>`

**Case 1**: `texts` contains only 1 entry (i.e. `texts.size() = 1`) and `texts[0]` contains 2 sentences

```
    texts     : ["abc def. ghi jkl."]         // Single entry in texts that contains 2 sentences

    request   : {
                    qualityScoreGranularity : QualityScoreGranularity::WORD
                    includeSentenceMapping  : true;
                    includeAlignment        : true;
                    includeQualityScores    : true;
                }

    Response  : [
                    {// TranslationResult corresponding to `texts[0]`

                        originalText       : "abc def. ghi jkl."

                        translatedText     : "ABC DEF. GHI JKL."

                        qualityScores      : [
                                                 {// Quality Score for translated sentence1 ("ABC DEF.")
                                                    translatedTextViews       : ["AB", "C ", "DE", "F", "."]
                                                    translatedTextScores      : [0.xx, 0.xx, 0.xx, 0.x, 0.x]
                                                    textGranularity           : QualityScoreGranularity::WORD
                                                 },

                                                 {// Quality Score for translated sentence2 (i.e. "GHI JKL.")
                                                    translatedTextViews       : ["GHI", "JKL", "."]
                                                    translatedTextScores      : [0.xxx, 0.xxx, 0.x]
                                                    textGranularity           : QualityScoreGranularity::WORD
                                                 }
                                             ]

                        sentenceMappings  : [  
                                               {"abc def.", "ABC DEF."},
                                               {"ghi jkl.", "GHI JKL."}
                                            ]

                        alignments        : [
                                                {// Alignment b/w original Sentence 1 and corresponding translated sentence
                                                    originalTextViews               : [ "abc", " de", "f", "."]
                                                    translatedTextViews             : [ "AB", "C ", "DE", "F", "."]
                                                    alignmentsOriginalToTranslated  : [
                                                                                          [0.xx, 0.xx, 0.xx, 0.x, 0.x],
                                                                                          [0.xx, 0.xx, 0.xx, 0.x, 0.x],
                                                                                          [0.xx, 0.xx, 0.xx, 0.x, 0.x],
                                                                                          [0.xx, 0.xx, 0.xx, 0.x, 0.x],
                                                                                      ]
                                                },
                                                {// Alignment b/w original Sentence 2 and corresponding translated sentence
                                                    originalTextViews               : [ "ghi", "jkl", "."]
                                                    translatedTextViews             : [ "GHI", "JKL", "."]
                                                    alignmentsOriginalToTranslated  : [
                                                                                          [0.xx, 0.xx, 0.xx],
                                                                                          [0.xx, 0.xx, 0.xx],
                                                                                          [0.xx, 0.xx, 0.xx],
                                                                                      ]
                                                 }    
                                            ]
                    }
                ]
                         
```

