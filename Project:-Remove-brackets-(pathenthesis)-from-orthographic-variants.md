Brackets currently have double semantics: 

1) They mark orthographic variants, e.g. ⲁⲙⲏ(ⲉ)ⲓⲛ (CF303)
2) They mark collocated prepositions and adverbs, e.g. ⲁⲗⲉ (ⲉϩⲣⲁⲓ) (CF144)

We intend to remove 1) splitting it into two forms: ⲁⲙⲏⲉⲓⲛ and ⲁⲙⲏⲓⲛ. 

A) **Form type** parameters: 

1. Form is lemma-form (`<form type="lemma">`)
2. Form is NOT a lemma-form (`<form>`)

B) **Form orthography** parameters: 

1. Bracket preceded by whitespace at word beginning: (ⲉ)ⲣⲏⲃ (CF712)
2. Bracket preceded by whitespace NOT at word beginning: ⲁⲗⲉ (ⲉϩⲣⲁⲓ) (CF144), ϭⲓ (ⲙⲡ)ⲁⲓⲕ (CF111), 
3. Bracket preceded by NOT a whitespace: ⲁⲙⲏ(ⲉ)ⲓⲛ (CF303)

C) **Form location** parameters: 

1. Form is in ``<form><orth>`` tag
2. Form is directly in ``<form>`` tag
3. Form is additionally in ``<oRef>`` tag (multiword) 

**Procedure (general):** 
- We decided not to remove the forms with brackets (in case someone used their CFs already), but add a label "obsolete" to them plus a pointer to the new, non-bracket forms:  ``<lbl type="time">obsolete</lbl>, <ptr type = "substitutedBy" target="#CF XXX #CF XXX"/>``. This 
- The new forms get a pointer to the obsolete form. 

**Procedure (detailed):** 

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

