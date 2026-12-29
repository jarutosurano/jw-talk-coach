# Red team 3: secular facts, numbers, neutrality (outline 162 script, DRAFT v1)

Reviewed 2026-12-29. Script: `talks/30min/162-kaligtasan-mula-sa-isang-sanlibutan-ng-kadiliman/index.md`.
Counts: MUST-FIX 0, SHOULD-FIX 6, NICE 6. Then a list of claims that passed.

No outright false statement was found. The six SHOULD-FIX items are claims that a skeptical or well-read listener in
Canada could challenge from the floor.

---

## SHOULD-FIX

### 1. Canada winter darkness at 4:30 pm (Section 5)

- **Current text:** "Dito sa Canada, kapag winter, alas-kuwatro y medya pa lang ng hapon, madilim na."
- **Verdict:** true only in some cities and only around December. I computed sunset and civil dusk with the NOAA
  algorithm (local standard time).

| City | Dec 21 sunset | Dec 21 dark | Jan 31 sunset |
|---|---|---|---|
| Montreal | 4:13 | 4:47 | 4:59 |
| Edmonton | 4:15 | 4:59 | 5:14 |
| Vancouver | 4:16 | 4:53 | 5:07 |
| Ottawa | 4:22 | 4:56 | 5:08 |
| Winnipeg | 4:29 | 5:07 | 5:21 |
| Calgary | 4:31 | 5:11 | 5:25 |
| Halifax | 4:36 | 5:10 | 5:21 |
| Toronto | 4:43 | 5:16 | 5:27 |

- In Toronto, Calgary, Winnipeg and Halifax the sun is still up at 4:30 even on the shortest day. In November, January
  and February it is light at 4:30 everywhere.
- Cross-check source: timeanddate.com/sun/canada/toronto (December). The table above is my own calculation.
- **Replacement (works in every city and every winter month):** "Dito sa Canada, kapag winter, hapon pa lang, madilim
  na."
- **Alternative if you want a clock time (true for Dec to early Jan):** "Dito sa Canada, kapag December, bago pa mag-alas-singko, lubog na ang araw."

### 2. "Sabi ng mga eksperto, wala pa tayo roon" (INTRO)

- **Current text:** "...gumawa ng tinatawag nilang 'superintelligence,' mga makina na mas matalino raw kaysa sa lahat ng
  tao. Pero sabi ng mga eksperto, wala pa tayo roon."
- **Verdict:** mostly right, but no longer uncontested. Since `intro-facts.md` was written:
  - Elon Musk posted on X, 22 Nov 2026: "Unequivocal super intelligence has arrived... Welcome to the Singularity."
  - On 25 Dec 2026 he said it "will exceed almost all (maybe all) humans at everything in 2027." He gave no
    definition or test.
  - Meta's Alexandr Wang has also said superintelligence is "arriving."
  - Sources: cellcog.ai/blog/elon-musk-superintelligence-singularity (read 2026-12-29); Forbes, 27 Dec 2026,
    forbes.com/sites/joemckendrick/2026/12/27/claim-ai-may-peak-in-the-next-three-years (skeptics); International AI
    Safety Report 2026 ("jagged" capability).
- A tech-savvy listener could say "pero may nagsabi nang nandiyan na." The bare "sabi ng mga eksperto" invites that.
- **Replacement:** "Pero sabi ng karamihan ng eksperto, wala pa tayo roon. Kahit sila, hindi magkasundo."

### 3. "Mula sa unang mga kotse" misquotes the reference (Section 1)

- **Current text:** "Base sa referensya natin, sa loob lang ng isang henerasyon, mula sa unang mga kotse ay umabot ang tao
  sa panonood sa TV ng mga taong lumalakad sa buwan."
- **Verdict:**
  - g93 6/8 p. 19 says "mula sa pagmamaneho ng kanilang sariling **Model T Ford**", not "the first cars" (`sources.md`
    lines 27-28).
  - The first cars were in 1886 (Benz), 83 years before the 1969 moon landing. That is not one generation.
  - The Model T came in 1908, 61 years before the landing. That is one lifetime, which is how "salinlahi" works there.
  - Because the sentence is attributed to "referensya natin", it should keep the reference's point.
- **Replacement:** "Base sa referensya natin, sa loob lang ng isang buhay, ang mga taong nagmamaneho noon ng mga unang
  Model T Ford ay nakapanood pa sa TV ng mga taong lumalakad sa buwan."

### 4. Military spending: "dollars" is ambiguous in Canada (Section 2)

- **Current text:** "At halos 2.9 trillion dollars ang ginastos ng mga bansa sa militar. Mga 8 billion dollars iyan
  araw-araw."
- **Verdict:**
  - The numbers are correct. SIPRI: "World military expenditure reached $2887 billion in 2025, an increase of 2.9 per
    cent in real terms over 2024." Released 27 Apr 2026.
  - Source: sipri.org/media/press-release/2026/global-military-spending-rise-continues-european-and-asian-expenditures-surge
    (fetched 2026-12-29).
  - 2,887 ÷ 365 = 7.9 billion a day.
  - These are US dollars. A Canadian audience will hear CAD, and the amount in CAD is about 4 trillion.
- **Replacement:** "At halos 2.9 trillion US dollars ang ginastos ng mga bansa sa militar. Mga 8 billion US dollars iyan
  araw-araw."

### 5. Publisher numbers compare a monthly average with a peak (Section 5)

- **Current text:** "noong 1918, wala pang 4,000 ang nangangaral bawat buwan. Pero noong 2025, umabot sa mahigit 9 na
  milyon ang mga mamamahayag sa buong mundo."
- **Verdict:**
  - 1918: ip-2 ch. 21 footnote, "Noong 1918, ang katamtamang bilang ng mga nakikibahagi sa pangangaral ng salita bawat
    buwan ay wala pang 4,000" (`sources.md` line 171). That figure is a **monthly average**.
  - 2025: Service Year Report peak 9,205,326; **average 9,047,083**.
  - Source: jw.org/en/library/books/2025-Service-Year-Report-of-Jehovahs-Witnesses-Worldwide/2025-Grand-Totals/
  - Both 2025 figures are above 9 million, so you can compare like with like and keep the same rounded number.
  - No 2026 Service Year Report was found online as of 2026-12-29. If it comes out before the talk date (still TBD),
    update the year and the number.
- **Replacement:** "Base sa referensya natin, noong 1918, wala pang 4,000 ang nangangaral bawat buwan. Pero noong 2025,
  mahigit 9 na milyon na ang nangangaral bawat buwan sa buong mundo."

### 6. "Every age is named after its technology" (INTRO)

- **Current text:** "Kapag pinag-aaralan ng mga historian ang kasaysayan ng tao, pinapangalanan nila ang bawat panahon
  ayon sa teknolohiya nito."
- **Verdict:** this is an overclaim, and the script contradicts it two sentences later.
  - Many periods are named for other things: the Middle Ages, the Renaissance, and the Enlightenment itself, which is
    named for an idea, not a technology.
  - The Stone, Bronze and Iron Age scheme is the archaeologists' "three-age system" (C. J. Thomsen, 1800s).
  - Source: en.wikipedia.org/wiki/Three-age_system.
- **Replacement:** "Kapag pinag-aaralan ng mga eksperto ang kasaysayan ng tao, may mga panahon na pinapangalanan nila ayon
  sa teknolohiya noon."

---

## NICE

### 7. Nobel Prize 2024 wording (Section 1)

- **Current text:** "...ang Nobel Prize sa Chemistry ay napunta sa mga scientist na gumamit ng AI para malaman ang hugis
  ng halos lahat ng protina."
- **Verdict:** essentially right, with two fine points.
  - The committee says AlphaFold2 lets them "predict the structure of virtually all the 200 million proteins that
    researchers have identified." So the AI *predicts* the shapes, and the claim covers the *known* proteins.
  - Only half the prize was for AlphaFold (Hassabis and Jumper). The other half went to David Baker for protein design.
  - Sources: nobelprize.org press release, 9 Oct 2024 (direct fetch returned 403; the text is confirmed through
    uu.nl/en/news/nobel-prize-in-chemistry-2024-for-alphafold2-and-protein-design).
- **Replacement:** "...napunta sa mga scientist na gumawa ng AI na nakaalam sa hugis ng halos lahat ng protina na kilala
  ng siyensiya."

### 8. "Pinakamataas na math competition sa mundo" (Section 1)

- **Verdict:** the 2025 claim is correct.
  - Gemini Deep Think scored 35/42. The IMO graded and certified it as gold-medal standard (21 Jul 2025).
  - Source: deepmind.google/discover/blog/advanced-version-of-gemini-with-deep-think-officially-achieves-gold-medal-standard-at-the-international-mathematical-olympiad/
  - The script names no company. Keep it that way, because naming one sounds like promotion.
  - The IMO is for pre-university students under 20, so "high school" is fine.
  - "Pinakamataas" is a judgement call. "Pinakakilala" is safer.
- **Replacement:** "...sa International Mathematical Olympiad, ang pinakakilalang math competition sa mundo para sa mga
  estudyante sa high school."

### 9. Vaccines and longer life (Section 1)

- **Current text:** "At mas mahaba na ang buhay ng tao dahil sa mga bakuna at gamot."
- **Verdict:**
  - This is true, but incomplete. Clean water and sanitation were also major causes of longer life.
  - "Bakuna" is still an emotional topic in Canada after the COVID mandates, and visitors may react to it.
  - The reference (g93) just says "pangangalaga sa kalusugan."
- **Replacement:** "At mas mahaba na ang buhay ng tao dahil sa pagsulong ng medisina."

### 10. Ship versus plane (Section 1)

- **Current text:** "Ang biyahe na dati ay inaabot ng ilang linggo sa barko, ilang oras na lang ngayon sa eroplano."
- **Verdict:** this is fine.
  - Trans-Pacific ships took about 3 weeks.
  - Manila to Vancouver is about 12 hours of flying; Manila to Toronto is about 16 to 20 hours with a connection.
  - A Filipino-Canadian listener may think "ilang oras? isang buong araw nga." Optional tweak below.
- **Replacement:** "Ang biyahe mula Pilipinas na dati ay inaabot ng ilang linggo sa barko, isang araw na lang ngayon sa
  eroplano."

### 11. The "65" callback (Section 4)

- **Current text:** "Naalala n'yo ang 65 na labanan kanina? Iyan mismo ang nakikita natin."
- **Verdict:** OK. "Iyan mismo" slightly suggests that a 2025 statistic is the fulfillment, but the sign has been seen
  since 1914.
- **Replacement:** "Naalala n'yo ang 65 na labanan kanina? Iyan ang patuloy nating nakikita."

### 12. Enlightenment wording (INTRO)

- **Current text:** "Naniniwala ang mga palaisip noon na ang talino ng tao ang maglalabas sa sangkatauhan mula sa
  kadiliman."
- **Verdict:** accurate.
  - Stanford Encyclopedia of Philosophy (plato.stanford.edu/entries/enlightenment/): "a great deal of confidence in
    humanity's intellectual powers."
  - "Sa Europa" correctly avoids confusion with the Philippine "Panahon ng Kaliwanagan" of 1872 to 1898.
  - Optional precision: they trusted reason ("katuwiran"), not intelligence in general.
- **Replacement (optional):** "...na ang katuwiran at talino ng tao ang maglalabas sa sangkatauhan mula sa kadiliman."

---

## Checked and OK (no change needed)

- **UCDP 2025.** "65 ang armadong labanan na may kinalaman sa mga bansa, ang pinakamarami mula nang magsimula ang record
  noong 1946" matches word for word. UU press release, 9 Jun 2026: "65 conflicts in which states were involved... highest
  since records began in 1946." Source: uu.se/en/press/press-releases/2026/2026-06-09-ucdp-record-number-of-conflicts-between-states.
  The script correctly says "labanan," not "digmaan."
- **Atomic Age 1945 and Space Age 1957.** Trinity test on 16 Jul 1945; Sputnik on 4 Oct 1957. The Industrial
  Revolution and the Information Age are given no dates, which is safe.
- **Weapons chronology.** The order is correct: bronze and iron swords, then gunpowder and guns, then the machine gun
  (Maxim, 1884), then poison gas in WWI (Ypres, 1915), then the atomic bomb (1945), then drones and computer-guided
  weapons. The earlier draft error (nuclear before chemical) is gone.
- **Bible chronology.** No BCE dates or "millions of years" for the Stone, Bronze and Iron Ages, and the ages are
  attributed to "mga historian." Pass. Optional extra caution: Gen 4:22 (Tubal-cain) shows that copper and iron were
  worked before the Flood, so keep the ages framed as the experts' labels, never as a history of human development.
- **Political neutrality.**
  - No country, leader or party is named.
  - No current war or side is named.
  - No government's "Super Intelligence" renaming is mentioned.
  - No AI company or product is named.
  - "Sa Europa" (Enlightenment) is historical and neutral.
  - "Terorismo" is general, with no group or religion named.
- **Promotion.** None. AI is shown as a real but limited achievement, and the script says "walang AI na makapagliligtas."
- **Numbers for the stage.** 65, 1946, "halos 2.9 trillion," "mga 8 billion," "wala pang 4,000" and "mahigit 9
  milyon" are all rounded enough to remember. Nothing is too precise.
- **Process note (not about facts).** The `!!! note` box says the sources "ay nasa outline.md." The intro sources are
  actually in `intro-facts.md`, which `outline.md` points to.
