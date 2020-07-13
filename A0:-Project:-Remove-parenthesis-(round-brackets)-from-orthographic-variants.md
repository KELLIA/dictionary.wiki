# Overview: 

* [1. Problem description](https://github.com/KELLIA/dictionary/wiki/A0%3A-Project%3A-Remove-parenthesis-%28round-brackets%29-from-orthographic-variants/_edit#brackets-currently-have-different-semantics)
* [2. Four parameters involved ](https://github.com/KELLIA/dictionary/wiki/A0%3A-Project%3A-Remove-parenthesis-%28round-brackets%29-from-orthographic-variants/_edit#there-are-the-following-parameters-involved-in-this-task)
* [3. Requirements and procedure: automation, preservation of the old forms](https://github.com/KELLIA/dictionary/wiki/A0%3A-Project%3A-Remove-parenthesis-%28round-brackets%29-from-orthographic-variants/_edit#procedure-general)


## 1. Problem description: 

* Parentheses cause problems in search queries ([#30](https://github.com/KELLIA/dictionary/issues/30), [#108](https://github.com/KELLIA/dictionary/issues/108))

* Parentheses currently have different semantics: 

1) They mark orthographic variants, e.g. ⲁⲙⲏ(ⲉ)ⲓⲛ (CF303), ⲡⲟⲟⲩ (ⲡϩⲟⲟⲩ) (CF15990)
2) They mark collocated prepositions and adverbs, e.g. ⲁⲗⲉ (ⲉϩⲣⲁⲓ) (CF144)
3) They mark a hypothetical st. absolutus of words attested in bound form only: (ϩⲱϥⲧ) CF16097 for ϩⲉϥⲧ=, ϩⲟϥⲧ- 

We want to disambiguate No.1 into two forms: ⲁⲙⲏⲉⲓⲛ and ⲁⲙⲏⲓⲛ. No.2 remains unchanged, while No.3 gets new marking with an asterisk: *ϩⲱϥⲧ 

## 2. There are the following parameters involved in this task: 

**A) Position of the brackets in the word**  

* 1.1. Bracket is at word beginning and at word end, e.g. (ⲕⲱⲧϣ) (CF4355): [82 cases](https://github.com/KELLIA/dictionary/wiki/A1.1:-Bracket-at-word-beginning-and-at-word-end) 
* 1.2. Bracket is at word beginning but not at word end, e.g. (ⲉ)ⲣⲏⲃ (CF712): [60 cases](https://github.com/KELLIA/dictionary/wiki/A1.2.-Bracket-at-word-beginning-but-not-at-word-end)
* 2.1. Bracket is NOT at word beginning and NOT preceded by the white space: ⲁⲙⲏ(ⲉ)ⲓⲛ (CF303), *(ⲑⲓϥⲓ) (CF2978), ⲉⲓ (ϩⲁ(ϩ)ⲧⲛ-) (CF3017), ⲉⲓ ((ⲛ)ⲛⲁϩⲣⲛ-) (CF3013): [616 cases](https://github.com/KELLIA/dictionary/wiki/A2.2:-Bracket-NOT-at-word-beginning-and-preceded-by-NOT-a-white-space)
* 2.2. Bracket is NOT at word beginning and is preceded by the white space, e.g. ⲱⲛϣ (ⲛⲥⲁ)- (CF12983), but also ϭⲓ (ⲙⲡ)ⲁⲓⲕ (CF111): [508 cases ](https://github.com/KELLIA/dictionary/wiki/A2.1.-Bracket-NOT-at-word-beginning-and-preceded-by-white-space)

**B) Form type**: 

*  Form is a lemma-form (`<form type="lemma">`). 
*  Form is NOT a lemma-form (`<form>`). 

**C) Form location** (in XML tree): 

*  Form is in ``<form><orth>`` tag
*  Form is directly in ``<form>`` tag
*  Form is additionally in ``<oRef>`` tag (multiword) 

**D) Collocated expressions**  

*  If substitution takes place in collocated expression (e.g. ⲉⲓ (ϩⲁ(ϩ)ⲧⲛ-)) the new form should also be correctly rendered in tag ``<gram type="collocPrep">ϩⲁ(ϩ)ⲧⲛ-</gram>`` -> ``<gram type="collocPrep">ϩⲁϩⲧⲛ-</gram>``


## 3. Requirements and procedure (general)

- Automated solution (Python) plus manual clean-up 
- Requirement 1: preserve the obsolete forms, but mark them as “deprecated”.
- Requirement 2: provide pointers from deprecated to the new forms and vice versa
- Requirement 3: don't display the deprecated form on Coptic Dictionary Online.  

**Procedure (detailed):**

- If the form is a lemma-form (``<form type="lemma">``): the old form should be deleted and substituted with the short variant of new form (i.e. "xxx" of "(y)xxx"); CF remains unchanged.
- If the form is not a lemma-form: the old form is NOT deleted for the case someone used its CF already; the status "deprecated" is added to it plus a pointer to the new, non-bracket forms: ``<form xml:id="CF75" status="deprecated" corresp="CF_newform1 CF_newform2">``. Two new non-bracket forms are created (e.g. ⲃⲁϫ(ⲏ)ⲓⲛⲓ ->	ⲃⲁϫⲏⲓⲛⲓ, ⲃⲁϫⲓⲛⲓ) with the status "added" and the reference to the old form ``<form status="added_V1.2" corresp="CF75">``. The new forms get new IDs. 
- NOTE: the newly created form might exist already with a unique ID, i.e. ⲃⲁϫ(ⲏ)ⲓⲛⲓ ->	ⲃⲁϫⲏⲓⲛⲓ, ⲃⲁϫⲓⲛⲓ, but ⲃⲁϫⲓⲛⲓ is already present; (ⲛ)ⲧⲣⲟⲙⲡⲉ -> ⲛⲧⲣⲟⲙⲡⲉ, ⲧⲣⲟⲙⲡⲉ, but ⲧⲣⲟⲙⲡⲉ exists already . Or, alternatively, the disambiguation of (ⲁ)ⲙⲉϩⲓ (F) and (ⲉ)ⲙⲉϩⲓ (F) creates two ⲙⲉϩⲓ (F). In that case one of the new forms should be removed. 

[Table](https://drive.google.com/file/d/13Z79nEOrw2epIRRwCr-Ib8BWY8lPsbCs/view?usp=sharing)

