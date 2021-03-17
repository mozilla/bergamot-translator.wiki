### Goal
The document explains different use case scenarios for [translate](https://github.com/browsermt/bergamot-translator/blob/main/src/AbstractTranslationModel.h#L61) API

    std::vector<TranslationResult> translate(std::vector<std::string> &&texts, TranslationRequest request)

### Cases
For brevity and simplicity, the examples below assume that `texts` contains only 1 entry (i.e. `texts.size() = 1`) and uses following nomenclature for easy referencing:

- TEXTn = nth entry of `texts` (e.g. TEXT1 = 1st entry of `texts`)

- TEXTn_SENTENCEm = mth Sentence of nth entry of `texts` (e.g. TEXT1_SENTENCE1 = 1st Sentence of first entry of `texts`)

- TEXTn_SENTENCE-TRANSLATEDi = Translation of ith Sentence of nth entry of `texts`
    - e.g. TEXT1_SENTENCE-TRANSLATED1 = Translation of 1st Sentence of nth entry of `texts`)

- Response = `std::vector<TranslationResult>`

**Case 1**: `texts` contains only 1 entry (i.e. `texts.size() = 1`) and this entry contains 2 sentences

```
    texts     : ["abc def. ghi jkl."]         // Single entry in texts that contains 2 sentences

    request   : {
                    qualityScoreGranularity : QualityScoreGranularity::WORD
                    includeSentenceMapping  : true;
                    includeAlignment        : true;
                    includeQualityScores    : true;
                }

    Response  : [
                    {// TranslationResult corresponding to TEXT1
                        originalText       : "abc def. ghi jkl."

                        translatedText     : "ABC DEF. GHI JKL."

                        qualityScores      : [
                                                 {// Quality Score for TEXT1_ST1
                                                    translatedTextViews       : ["AB", "C ", "DE", "F", "."]
                                                    translatedTextScores      : [0.xx, 0.xx, 0.xx, 0.x, 0.x]
                                                    textGranularity           : QualityScoreGranularity::WORD
                                                 },

                                                 {// Quality Score for TEXT1_ST2
                                                    translatedTextViews       : ["GHI", "JKL", "."]
                                                    translatedTextScores      : [0.xxx, 0.xxx, 0.x]
                                                    textGranularity           : QualityScoreGranularity::WORD
                                                 }
                                             ]

                        sentenceMappings  : [  
                                               {"abc def.", "ABC DEF."},   // Mapping b/w TEXT1_S1 and TEXT1_ST1
                                               {"ghi jkl.", "GHI JKL."}    // Mapping b/w TEXT1_S2 and TEXT1_ST2
                                            ]

                        alignments        : [
                                                {// Alignment b/w                                                         
                                                    originalTextViews               : [ "abc", " de", "f", "."]
                                                    translatedTextViews             : [ "AB", "C ", "DE", "F", "."]
                                                    alignmentsOriginalToTranslated  : [
                                                                                          [0.xx, 0.xx, 0.xx, 0.x, 0.x],
                                                                                          [0.xx, 0.xx, 0.xx, 0.x, 0.x],
                                                                                          [0.xx, 0.xx, 0.xx, 0.x, 0.x],
                                                                                          [0.xx, 0.xx, 0.xx, 0.x, 0.x],
                                                                                      ]
                                                },
                                                {// Alignment b/w 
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

