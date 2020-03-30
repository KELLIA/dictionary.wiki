There are three types of possessives in CCL: 
* Possessive pronouns (e.g. ⲡⲱ⸗)
* Possessive articles (e.g. ⲡⲉ⸗)
* Possessive prefixes (e.g. ⲡⲁ-)

(These are not differentiated by Coptic Scriptorium, all are tagged as PPOS)  

Possessive articles include so-called **portmanteau** or **layered** forms, where one indivisible form corresponds to what normally constitutes two categories - possessive prefix, designating the possessed, and possessive suffix, designating the possessor. These are the 1 person sg. and 2 person sg. f.: 

| ...  | Possessed prefix | Possessor suffix |... |
| --- |--- |--- |--------- |
| **1 sg.** |**ⲡⲁ-/ⲧⲁ-/ⲛⲁ-** |**?** |--------- | 
| 2 sg. m. |ⲡⲉ⸗/ⲧⲉ⸗/ⲛⲉ⸗ |⸗ⲕ |--------- | 
| **2 sg. f.** |**ⲡⲟⲩ-/ⲧⲟⲩ-/ⲛⲟⲩ-** |**?**|--------- |
| 3 sg. m. |ⲡⲉ⸗/ⲧⲉ⸗/ⲛⲉ⸗ |⸗ϥ |--------- |
| 3 sg. f.  |ⲡⲉ⸗/ⲧⲉ⸗/ⲛⲉ⸗ |⸗ⲥ |--------- |
| 1 pl. |ⲡⲉ⸗/ⲧⲉ⸗/ⲛⲉ⸗|⸗ⲛ |--------- |
| 2 pl. |ⲡⲉ⸗/ⲧⲉ⸗/ⲛⲉ⸗|⸗ⲧⲛ |--------- |
| 3 pl. |ⲡⲉ⸗/ⲧⲉ⸗/ⲛⲉ⸗|⸗ⲩ |--------- |

To encode both types of grammatical information contained in possessive articles ⲡⲁ-/ⲧⲁ-/ⲛⲁ-and ⲡⲟⲩ-/ⲧⲟⲩ-/ⲛⲟⲩ- two options have been suggested: 

A) Create nested `<gramGrp>` tags: 
`<gramGrp>`
`<gramGrp>Possessum</gramGrp>`
`<gramGrp>Possessor</gramGrp>`
`</gramGrp>`

B) Create additional values, containing [psor] suffix, which would refer to the grammatical categories of the possessor, e.g. <subc>1. Pers.[psor]</subc>. The table below shows both options


| ...  | NESTED | NESTED |[PSOR] |
| --- |--- |--- |--------- |
| ...  | Possessum | Possessor |... |
| --- |(pos, number, gender)|(pos, _person_, number, gender)|--- |
| **Possessive articles** |---| ---  |--- |
| ⲡⲁ- C2784 |`<gramGrp><pos>Possessivartikel</pos><gen>m.</gen><number>sg.</number></gramGrp>`|`<gramGrp><pos>Suffixpronomen</pos><subc>1. Pers.</subc><number>sg.</number></gramGrp>`| `<pos>Possessivartikel</pos><gen>m.</gen><subc>1. Pers.[psor]</subc><number>sg.; sg.[psor]</number>`|
| ⲧⲁ- C4005|`<gramGrp><pos>Possessivartikel</pos><gen>f.</gen><number>sg.</number></gramGrp>`| `<gramGrp><pos>Suffixpronomen</pos><subc>1. Pers.</subc><number>sg.</number></gramGrp>`|`<pos>Possessivartikel</pos><gen>f.</gen><subc>1. Pers.[psor]</subc><number>sg.; sg.[psor]</number>`|
| ⲛⲁ- C2353 |`<gramGrp><pos>Possessivartikel</pos><number>pl.</number></gramGrp>`| `<gramGrp><pos>Suffixpronomen</pos><subc>1. Pers.</subc><number>sg.</number></gramGrp>`   |`<pos>Possessivartikel</pos><subc>1. Pers.[psor]</subc><number>pl.; sg.[psor]</number>`|
| ⲡⲟⲩ- C2787 |`gramGrp><pos>Possessivartikel</pos><gen>m.</gen><number>sg.</number></gramGrp>`| `<gramGrp><pos>Suffixpronomen</pos><subc>2. Pers.</subc><gen>f.</gen><number>sg.</number></gramGrp>`|`<pos>Possessivartikel</pos><gen>m.; f. [psor]</gen><subc>2. Pers.[psor]</subc><number>sg.; sg.[psor]</number>`|
| ⲧⲟⲩ- None |`<gramGrp><pos>Possessivartikel</pos><gen>f.</gen><number>sg.</number></gramGrp>`| `<gramGrp><pos>Suffixpronomen</pos><subc>2. Pers.</subc><gen>f.</gen><number>sg.</number></gramGrp>`|`<pos>Possessivartikel</pos><gen>f.; f. [psor]</gen><subc>2. Pers.[psor]</subc><number>sg.; sg.[psor]</number>`|
| ⲛⲟⲩ- C2388 |`<gramGrp><pos>Possessivartikel</pos><number>pl.</number></gramGrp>`| `<gramGrp><pos>Suffixpronomen</pos><subc>2. Pers.</subc><gen>f.</gen><number>sg.</number></gramGrp>`   |`<pos>Possessivartikel</pos><gen>f.[psor]</gen><subc>2. Pers.[psor]</subc><number>pl.; sg.[psor]</number>`|

Th encoding of other forms remains unchanged

| ...  | NESTED | NESTED |[PSOR] |
| --- |--- |--- |--------- |
| ...  | Possessum | Possessor |... |
| --- |--- |--- |--------- |
| --- |(pos, number, gender)|(pos, _person_, number, gender)|--- |
| **Possessive Pronouns** |---| ---  |--- |
| ⲛⲟⲩ⸗ C2394 |`<gramGrp><pos>Poss. Pron.</pos><number>pl.</number></gramGrp>`| ---   |---|
| ⲡⲱ⸗ C2798 |`<gramGrp><pos>Poss.Pron.</pos><gen>m.</gen><number>sg.</number></gramGrp>`| ---   |---|
| ⲧⲱ⸗ C4073 |`<gramGrp><pos>Poss. Pron.</pos><gen>f.</gen><number>sg.</number></gramGrp>`| ---   |---|
| **Possessive articles** |---| ---  |--- |
| ⲛⲉ⸗ C2384 |`<gramGrp><pos>Possessivartikel</pos><number>pl.</number></gramGrp>`| ---   |---|
| ⲛⲁ- C2353 |`<gramGrp><pos>Possessivartikel</pos><number>pl.</number></gramGrp>`| `<gramGrp><pos>Suffixpronomen</pos><subc>1. Pers.</subc><number>sg.</number></gramGrp>`   |---|
| ⲛⲟⲩ- C2388 |`<gramGrp><pos>Possessivartikel</pos><number>pl.</number></gramGrp>`| `<gramGrp><pos>Suffixpronomen</pos><subc>2. Pers.</subc><gen>f.</gen><number>sg.</number></gramGrp>`   |---|
| ⲡⲉ⸗ C2786 |`<gramGrp><pos>Possessivartikel</pos><gen>m.</gen><number>sg.</number></gramGrp>`| ---   |---|
| ⲡⲁ- C2784 |`<gramGrp><pos>Possessivartikel</pos><gen>m.</gen><number>sg.</number></gramGrp>`| `<gramGrp><pos>Suffixpronomen</pos><subc>1. Pers.</subc><number>sg.</number></gramGrp>`|---|
| ⲡⲟⲩ- C2787 |`gramGrp><pos>Possessivartikel</pos><gen>m.</gen><number>sg.</number></gramGrp>`| `<gramGrp><pos>Suffixpronomen</pos><subc>2. Pers.</subc><gen>f.</gen><number>sg.</number></gramGrp>`|---|
| ⲧⲉ⸗  None |`<gramGrp><pos>Possessivartikel</pos><gen>f.</gen><number>sg.</number></gramGrp>`| ---  |---|
| ⲧⲁ- C4005|`<gramGrp><pos>Possessivartikel</pos><gen>f.</gen><number>sg.</number></gramGrp>`| `<gramGrp><pos>Suffixpronomen</pos><subc>1. Pers.</subc><number>sg.</number></gramGrp>`|---|
| ⲧⲟⲩ- None |`<gramGrp><pos>Possessivartikel</pos><gen>f.</gen><number>sg.</number></gramGrp>`| `<gramGrp><pos>Suffixpronomen</pos><subc>2. Pers.</subc><gen>f.</gen><number>sg.</number></gramGrp>`|---|
| **Possessive Prefixes** |---| ---  |--- |
| ⲛⲁ- C2354 |`<gramGrp><pos>Possessivpräfix</pos><number>pl.</number></gramGrp>`|  --- |---|
| ⲡⲁ- C2785 |`<gramGrp><pos>Possessivpräfix</pos><gen>m.</gen><number>sg.</number></gramGrp>`|  --- |---|
| ⲧⲁ- C4006 |`<gramGrp><pos>Possessivpräfix</pos><gen>f.</gen><number>sg.</number></gramGrp>`|  --- |---| 
