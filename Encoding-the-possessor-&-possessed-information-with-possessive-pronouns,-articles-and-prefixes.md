There are three types of possessives in CCL: 
* Possessive pronouns (e.g. ⲡⲱ⸗)
* Possessive articles (e.g. ⲡⲉ⸗)
* Possessive prefixes (e.g. ⲡⲁ-)

Possessive articles include so-called **portmanteau** or **layered** forms, where one indivisible form corresponds to what normally constitutes two categories - possessive prefix, designating the possessed item, and possessive suffix, designating the possessor. Layered are the 1 person sg. and 2 person sg. f.: 

| ...  | Possessed prefix | Possessor suffix |... |
| --- |--- |--- |--------- |
| **1 sg.** |**ⲡⲁ-/ⲧⲁ-/ⲛⲁ-** |**Ø** |--------- | 
| 2 sg. m. |ⲡⲉ⸗/ⲧⲉ⸗/ⲛⲉ⸗ |⸗ⲕ |--------- | 
| **2 sg. f.** |**ⲡⲟⲩ-/ⲧⲟⲩ-/ⲛⲟⲩ-** |**Ø**|--------- |
| 3 sg. m. |ⲡⲉ⸗/ⲧⲉ⸗/ⲛⲉ⸗ |⸗ϥ |--------- |
| 3 sg. f.  |ⲡⲉ⸗/ⲧⲉ⸗/ⲛⲉ⸗ |⸗ⲥ |--------- |
| 1 pl. |ⲡⲉ⸗/ⲧⲉ⸗/ⲛⲉ⸗|⸗ⲛ |--------- |
| 2 pl. |ⲡⲉ⸗/ⲧⲉ⸗/ⲛⲉ⸗|⸗ⲧⲛ |--------- |
| 3 pl. |ⲡⲉ⸗/ⲧⲉ⸗/ⲛⲉ⸗|⸗ⲩ |--------- |

To encode both types of grammatical information contained in possessive articles ⲡⲁ-/ⲧⲁ-/ⲛⲁ-and ⲡⲟⲩ-/ⲧⲟⲩ-/ⲛⲟⲩ- four options are possible: 

* A) Create nested `<gramGrp>` tags: 
`<gramGrp>`
`<gramGrp>Possessum</gramGrp>`
`<gramGrp>Possessor</gramGrp>`
`</gramGrp>`
(https://github.com/DARIAH-ERIC/lexicalresources/issues/78)

* B) Leave a single `<gramGrp>` tag, but create additional values, containing [possessor] suffix, which would refer to the grammatical categories of the possessor, e.g. <subc>1. Pers.[possessor]</subc>. This follows the logic of universal dependencies: https://universaldependencies.org/u/overview/feat-layers.html

* C) Relegate the possessor information to the definition text in tag `<sense>`.

* D) Encode all grammatical information with `<gram type="xxx">` tag. This corresponds to LEX-0 conventions and allows including possessor gender, number and person as follows: 

```
<gram type="pos">Possessivartikel</gram>
<gram type="gen">m.</gram>
<gram type="gen[psor]">f.</gram>
<gram type="number">sg.</gram>
<gram type="number[psor]">sg.</gram>
<gram type="person">2.</gram>
<gram type="person[psor]">2.</gram>
```

The table below presents the four options:

| ...  | (A) NESTED GramGrp | (A) NESTED GramGrp | (B) UD  |(C) RELEGATED | (C) RELEGATED |(D) LEX-0 |
| --- |--- |--- |--------- |--- |--------- |--- |
| ...  | Possessed | Possessor | Possessed & Possessor  |Possessed|Possessed & Possessor  |Possessed & Possessor  |
| --- |POS, Gender, Number|POS, _Person_, Gender, Number|GramGrp: Values with [psor]-suffix|GramGrp: Possessed|Sense: Possessed & Possessor|--- |
| **Possessive articles** |---| ---  |--- |--- |--- |--- |
| ⲡⲁ- C2784 |`<gramGrp><pos>Possessivartikel</pos><gen>m.</gen><number>sg.</number></gramGrp>`|`<gramGrp><pos>Suffixpronomen</pos><subc>1. Pers.</subc><number>sg.</number></gramGrp>`| `<pos>Possessivartikel</pos><gen>m.</gen><subc>1. Pers.[psor]</subc><number>sg.; sg.[psor]</number>`|`<gramGrp><pos>Possessivartikel</pos><gen>m.</gen><number>sg.</number></gramGrp>` |`<cit type="translation"><quote>mein</quote><def>Possessivartikel; [possessed]: m. sg. [possessor]: 1 p. sg. </def></cit>`|`<gram type="gen">m.</gram><gram type="number">sg.</gram><gram type="person[psor]">1.</gram><gram type="number[psor]">sg.</gram>`|
| ⲧⲁ- C4005|`<gramGrp><pos>Possessivartikel</pos><gen>f.</gen><number>sg.</number></gramGrp>`| `<gramGrp><pos>Suffixpronomen</pos><subc>1. Pers.</subc><number>sg.</number></gramGrp>`|`<pos>Possessivartikel</pos><gen>f.</gen><subc>1. Pers.[psor]</subc><number>sg.; sg.[psor]</number>`|`<gramGrp><pos>Possessivartikel</pos><gen>f.</gen><number>sg.</number></gramGrp>`|`<cit type="translation"><quote>meine</quote><def>Possessivartikel; [possessed]: f. sg. [possessor]: 1 p. sg. </def></cit>`|`<gram type="gen">f.</gram><gram type="number">sg.</gram><gram type="person[psor]">1.</gram><gram type="number[psor]">sg.</gram>`|
| ⲛⲁ- C2353 |`<gramGrp><pos>Possessivartikel</pos><number>pl.</number></gramGrp>`| `<gramGrp><pos>Suffixpronomen</pos><subc>1. Pers.</subc><number>sg.</number></gramGrp>`   |`<pos>Possessivartikel</pos><subc>1. Pers.[psor]</subc><number>pl.; sg.[psor]</number>`|`<gramGrp><pos>Possessivartikel</pos><number>pl.</number></gramGrp>`  |`<cit type="translation"><quote>meine</quote><def>Possessivartikel; [possessed]: pl. [possessor]: 1 p. sg. </def></cit>` |`<gram type="number">pl.</gram><gram type="person[psor]">1.</gram><gram type="number[psor]">sg.</gram>`|
| ⲡⲟⲩ- C2787 |`gramGrp><pos>Possessivartikel</pos><gen>m.</gen><number>sg.</number></gramGrp>`| `<gramGrp><pos>Suffixpronomen</pos><subc>2. Pers.</subc><gen>f.</gen><number>sg.</number></gramGrp>`|`<pos>Possessivartikel</pos><gen>m.; f. [psor]</gen><subc>2. Pers.[psor]</subc><number>sg.; sg.[psor]</number>`|`<pos>Possessivartikel</pos><gen>m.</gen><number>sg.</number>`|`<cit type="translation"><quote>dein</quote><def>Possessivartikel; [possessed]: m. sg. [possessor]: 2 p. f. sg. </def></cit>` |`<gram type="gen">m.</gram><gram type="number">sg.</gram><gram type="person[psor]">2.</gram><gram type="gen[psor]">f.</gram><gram type="number[psor]">sg.</gram>`|
| ⲧⲟⲩ- None |`<gramGrp><pos>Possessivartikel</pos><gen>f.</gen><number>sg.</number></gramGrp>`| `<gramGrp><pos>Suffixpronomen</pos><subc>2. Pers.</subc><gen>f.</gen><number>sg.</number></gramGrp>`|`<pos>Possessivartikel</pos><gen>f.; f. [psor]</gen><subc>2. Pers.[psor]</subc><number>sg.; sg.[psor]</number>`|`<pos>Possessivartikel</pos><gen>f.</gen><number>sg.</number>` |`<cit type="translation"><quote>deine</quote><def>Possessivartikel; [possessed]: f. sg. [possessor]: 2 p. f. sg. </def></cit>` |`<gram type="gen">f.</gram><gram type="number">sg.</gram><gram type="person[psor]">2.</gram><gram type="gen[psor]">f.</gram><gram type="number[psor]">sg.</gram>`|
| ⲛⲟⲩ- C2388 |`<gramGrp><pos>Possessivartikel</pos><number>pl.</number></gramGrp>`| `<gramGrp><pos>Suffixpronomen</pos><subc>2. Pers.</subc><gen>f.</gen><number>sg.</number></gramGrp>`   |`<pos>Possessivartikel</pos><gen>f.[psor]</gen><subc>2. Pers.[psor]</subc><number>pl.; sg.[psor]</number>`|`<gramGrp><pos>Possessivartikel</pos><number>pl.</number></gramGrp>` |`<cit type="translation"><quote>deine</quote><def>Possessivartikel;[possessed]: pl. [possessor]: 2 p. f. sg. </def></cit>`|`<gram type="number">pl.</gram><gram type="person[psor]">2.</gram><gram type="gen[psor]">f.</gram><gram type="number[psor]">sg.</gram>`|

========

Option (A) creates confusion for parsers and disagrees with the TLA datamodel, where lemma allows one POS value only. Option B is not user friendly and also disagree with TLA, where single values for tags `<gen>`, `<number>`, `<person>` are allowed. For now (CCL V 1.2) the option (C) will be implemented, with (D) in the comment section of the relevant lemmata. Option (D) will be implemented with the next update, a a part of the LEX-0 alignment: https://github.com/KELLIA/dictionary/projects/4   

The encoding of other possessives remains unchanged

| ...  | Possessum | Possessor |... |
| --- |--- |--- |--------- |
| --- |(pos, number, gender)|(pos, _person_, number, gender)|--- |
| **Possessive Pronouns** |---| ---  |--- |
| ⲛⲟⲩ⸗ C2394 |`<gramGrp><pos>Poss. Pron.</pos><number>pl.</number></gramGrp>`| ---   |---|
| ⲡⲱ⸗ C2798 |`<gramGrp><pos>Poss.Pron.</pos><gen>m.</gen><number>sg.</number></gramGrp>`| ---   |---|
| ⲧⲱ⸗ C4073 |`<gramGrp><pos>Poss. Pron.</pos><gen>f.</gen><number>sg.</number></gramGrp>`| ---   |---|
| **Possessive articles** |---| ---  |--- |
| ⲛⲉ⸗ C2384 |`<gramGrp><pos>Possessivartikel</pos><number>pl.</number></gramGrp>`| ---   |---|
| ⲡⲉ⸗ C2786 |`<gramGrp><pos>Possessivartikel</pos><gen>m.</gen><number>sg.</number></gramGrp>`| ---   |---|
| ⲧⲉ⸗  None |`<gramGrp><pos>Possessivartikel</pos><gen>f.</gen><number>sg.</number></gramGrp>`| ---  |---|
| **Possessive Prefixes** |---| ---  |--- |
| ⲛⲁ- C2354 |`<gramGrp><pos>Possessivpräfix</pos><number>pl.</number></gramGrp>`|  --- |---|
| ⲡⲁ- C2785 |`<gramGrp><pos>Possessivpräfix</pos><gen>m.</gen><number>sg.</number></gramGrp>`|  --- |---|
| ⲧⲁ- C4006 |`<gramGrp><pos>Possessivpräfix</pos><gen>f.</gen><number>sg.</number></gramGrp>`|  --- |---| 
