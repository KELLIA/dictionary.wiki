Brackets currently have multiple semantics: 

1) They mark orthographic variants, e.g. ⲁⲙⲏ(ⲉ)ⲓⲛ (CF303)
2) They mark collocated prepositions and adverbs, e.g. ⲁⲗⲉ (ⲉϩⲣⲁⲓ) (CF144)
3) They mark hypothetical st. absolutus of words attested in st. (pro)nominalis only: (ϩⲱϥⲧ) CF16097 for ϩⲉϥⲧ=, ϩⲟϥⲧ- 

We want to disambiguate 1) into two forms: ⲁⲙⲏⲉⲓⲛ and ⲁⲙⲏⲓⲛ. 2) remains unchanged, while 3) gets new marking with Asterisk: *ϩⲱϥⲧ 

There are the following parameters involved in this task: 

**A) Form spelling**  

* 1.1. Bracket at word beginning and at word end: (ⲕⲱⲧϣ) (CF4355) 
* 1.2. Bracket at word beginning but not at word end: (ⲉ)ⲣⲏⲃ (CF712)
* 2.1. Bracket NOT at word beginning and preceded by NOT a white space: ⲁⲙⲏ(ⲉ)ⲓⲛ (CF303), *(ⲑⲓϥⲓ) (CF2978), ⲉⲓ (ϩⲁ(ϩ)ⲧⲛ-) (CF3017), ⲉⲓ ((ⲛ)ⲛⲁϩⲣⲛ-) (CF3013) 
* 2.2. Bracket NOT at word beginning and preceded by white space: 
ⲁⲗⲉ (ⲉϩⲣⲁⲓ), ϭⲓ (ⲙⲡ)ⲁⲓⲕ (CF111), ϫⲓ (ⲙⲡ)ⲟⲩⲟ(ⲉ)ⲓ (CF11856)

**B) Form type**: 

1. Form is lemma-form (`<form type="lemma">`)
2. Form is NOT a lemma-form (`<form>`)

**C) Form location** (in XML tree): 

1. Form is in ``<form><orth>`` tag
2. Form is directly in ``<form>`` tag
3. Form is additionally in ``<oRef>`` tag (multiword) 

**Procedure (general):** 
- We decided not to remove the forms with brackets (in case someone used their CFs already), but add a label "obsolete" to them plus a pointer to the new, non-bracket forms:  ``<lbl type="time">obsolete</lbl>, <ptr type = "substitutedBy" target="#CF XXX #CF XXX"/>``. This 
- The new forms get a pointer to the obsolete form. 

**Procedure (detailed):** 

A1.1: Bracket at word beginning and at word end: [(42 cases)](https://github.com/KELLIA/dictionary/wiki/A1.1:-Bracket-at-word-beginning-and-at-word-end)

A1.2. Bracket at word beginning but not at word end: [37 cases](https://github.com/KELLIA/dictionary/wiki/A1.2.-Bracket-at-word-beginning-but-not-at-word-end)


P1. Non-lemma (A2), non-whitespace (B3) forms: [348 forms](https://github.com/KELLIA/dictionary/wiki/Non-lemma-(A2),-non-whitespace-(B3)-forms)
- insert ``<lbl type="time">obsolete</lbl>`` and ``<ptr type = "substitutedBy" target="#CF_newform1 #CF_newform2"/>`` in the existing form 
- insert ``<ptr>`` in the deepcopy pointing at the existing form
- insert a new orthographic value in the 1st copy of the deepcopy (ex. ⲁⲙⲏ(ⲉ)ⲓⲛ -> ⲁⲙⲏⲉⲓⲛ)
- insert a new orthographic value in the 2nd copy of the deepcopy (ex. ⲁⲙⲏⲓⲛ -> ⲁⲙⲏⲉⲓⲛ)
- insert both copies. 

P2. Debug P1
- insert CFs of the new forms and ``<ptr>`` to them (from the obsolete form) 
- proofread the results of P1 and P2  

P3. Non-lemma (A2), whitespace (B2) forms: [508 forms](https://github.com/KELLIA/dictionary/wiki/Non-lemma-(A2),-whitespace-(B2)-forms)
- these should 

