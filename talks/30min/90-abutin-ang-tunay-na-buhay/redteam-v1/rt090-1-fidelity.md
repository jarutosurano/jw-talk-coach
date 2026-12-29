# Red team 1: Bible text and quotation fidelity, Blg. 90 "Abutin ang Tunay na Buhay!"

Script: `docs/talks/30min/90-abutin-ang-tunay-na-buhay/index.md` (lines below are that file's line numbers).
Evidence: `talks/30min/90-abutin-ang-tunay-na-buhay/bible-texts.md` (BT), `reference/articles/*` and fresh column crops from `reference/books/nwt-bagong-sanlibutang-salin.pdf`.

## What passed (verified, no action)

- **All 5 `!!! quote` blocks** match BT word for word: 1 Tim 6:19 (L42), Isa 48:17 (L63), 1 Juan 2:17 (L82), Mat 22:37, 38 (L99), Mat 16:24, 25 (L126).
- **All bold inline Bible phrases** are exact substrings of BT: 1 Tim 6:12, 17, 18; Aw 37:29; Ec 5:10 (both halves); 2 Pe 2:19; Isa 65:21, 22, 23; 1 Pe 3:21; Gawa 8:31; Juan 17:3; Heb 10:24; Heb 11:6; Gawa 3:19 (stops before the mid-sentence end at "Jehova", fine); Kaw 13:20; 2 Cor 10:5 (two pieces); 1 Pe 4:2; Mat 28:19; Gawa 8:36; Mat 13:22; Deu 30:11, 14; Mat 24:38, 39; Fil 2:13; 2 Pe 3:9.
- **Every verse quoted is cited by the outline** (Mat 24:37-39 is inside the outline's 24:36-42; 2 Cor 10:5 inside 10:4, 5). Outline texts not used (1 Tim 6:11, Gawa 8:12, 8:35, Mat 28:20) are optional.
- **Reference quotes match the stored articles exactly and sit inside the cited ranges:** bh ¶21 "gaya ng orihinal na nilayon ng Diyos para sa atin" (L46); bh ¶22 "“di-sana-nararapat na kabaitan” ng Diyos" and "Nais niyang makitang tinatamasa mo ang “tunay na buhay.”" (L48); w02 ¶21 paraphrase (L144); w06 ¶15 "likas lamang…" and the paslit sentence (L146); w06 ¶14 "may-kabaitan, magaan, at lubos na makapagpapaginhawa sa atin" (L150); w06 ¶13 "ang mga taong gustong magpaliban ay laging may maidadahilan" (L171).
- **No old-NWT wording is presented as Bible text.** The outline's old-NWT question ‘Ano ang nakapipigil sa akin upang mabautismuhan?’ (= w06 ¶3's Gawa 8:36 wording) was correctly replaced by the current NWT "ano ang nakahahadlang sa akin na magpabautismo?". 1 Tim 6:18 uses the new NWT, not bh's old "maging mayaman sa maiinam na gawa".
- **Formal readings** (L37, L58, L77, L94, L121) all use "Buksan po natin ang … kabanata X, bersikulo Y." plus what to look for.

## Findings

### 1. MUST-FIX: the lff "kasal" comparison is attributed to a publication that makes a different point (L132)

Current:
> _Sa isa sa mga publikasyon natin, ikinumpara ito sa kasal. Bago ang kasal, nagmamahalan na ang dalawa. Pero sa kasal, ipinapakita nila sa harap ng lahat na desidido na sila._

Evidence: no stored source (lff46, lff47, w02, w06, bh19) has a "private dedication vs public wedding" comparison (`grep -i kasal` finds none). The only marriage comparison is lff aralin 46 (`reference/articles/lff46-…md` line 17), and its point is love shown in action, not private vs public: "Halimbawa, kung talagang mahal ng isang magkasintahan ang isa’t isa, magpapakasal sila. Kaya kung talagang mahal din natin si Jehova, mapapakilos tayong mag-alay sa kaniya at magpabautismo." The script credits "isa sa mga publikasyon natin" with an idea it does not say.

Replacement (option A, keep the publication, use its real point):
> _Sa isa sa mga publikasyon natin, may simpleng paghahambing: kung talagang mahal ng magkasintahan ang isa't isa, magpapakasal sila. Ganiyan din, kung talagang mahal natin si Jehova, mapapakilos tayong mag-alay sa kaniya at magpabautismo._

(Fits better right after Mat 22:37, 38 at L101, since lff46 makes it right after quoting the same command from Mar 12:30.)

Option B, keep the private/public idea but as the speaker's own illustration, not italic and not credited: "Parang kasal. Bago ang kasal, nagmamahalan na ang dalawa. Pero sa kasal, ipinapakita nila sa harap ng lahat na desidido na sila."

### 2. SHOULD-FIX: Deuteronomio 30:11 is attributed to Jehovah speaking, but the speaker is Moises (L148)

Current: "At pakinggan ang sinabi ni Jehova sa Deuteronomio 30:11: **"Ang utos na ito na ibinibigay ko sa inyo ngayon…"**"

Evidence: BT L182: "30:11 opens a new paragraph of Moises' speech". The "ko" in "ibinibigay ko" is Moises.

Replacement: "At pakinggan ang sinabi ni Moises sa bayan ng Diyos sa Deuteronomio 30:11: **"Ang utos na ito na ibinibigay ko sa inyo ngayon ay hindi naman napakahirap sundin o napakalayo sa inyo."**"

### 3. SHOULD-FIX: Mat 24:37 retold as "ang panahon natin", which can be heard as Jesus' wording (L173)

Current: "Sinabi ni Jesus sa Mateo 24:37-39 na ang panahon natin ay magiging gaya noong panahon ni Noe."

Evidence: BT L188: "**37** Dahil ang presensiya ng Anak ng tao ay magiging gaya noong panahon ni Noe."

Replacement: "Sinabi ni Jesus sa Mateo 24:37-39 na **"ang presensiya ng Anak ng tao ay magiging gaya noong panahon ni Noe."** Iyan ang panahon natin ngayon."

### 4. SHOULD-FIX: fishermen line is a near-verbatim Mat 4:20 that is not in the outline, and it is inaccurate for Santiago and Juan (L150)

Current: "Ano ang ginawa nila? Agad nilang iniwan ang mga lambat nila at sumunod sa kaniya."

Evidence: current NWT Mat 4:20 (PDF p. 1488, left-column crop): "Agad nilang iniwan ang kanilang mga lambat at sumunod sa kaniya." The script line is one word off, so it sounds like a Bible quote but isn't exact. Mat 4 is not cited in the outline (only via w06 ¶14, which quotes the OLD wording "Karaka-rakang iniwan ang mga lambat"). Santiago and Juan left "ang bangka at ang kanilang ama" (Mat 4:22, same page), not their nets.

Replacement (plain narration, no Bible-sounding wording): "Ano ang ginawa nila? Hindi sila nag-atubili. Iniwan nila agad ang hanapbuhay nila at sumunod kay Jesus."

### 5. SHOULD-FIX: "Sabi ng Bibliya" introduces the outline paraphrase, which then sounds like a verse (L92)

Current: "Sabi ng Bibliya, **==para magkaroon ng tunay na buhay, kailangang mabautismuhan bilang lingkod ni Jehova==**. Sabi ng 1 Pedro 3:21: …"

Evidence: the highlighted clause is the outline point (outline §3 line 1), not Bible text; "Sabi ng Bibliya, …" followed by "Sabi ng 1 Pedro 3:21: …" makes both sound like quotations.

Replacement: "Ipinapakita ng Bibliya na **==para magkaroon ng tunay na buhay, kailangang mabautismuhan bilang lingkod ni Jehova==**. Sabi ng 1 Pedro 3:21: …"

### 6. SHOULD-FIX: 1 Pedro 3:21 ellipsis drops the basis of salvation; with bisita present it can sound like baptism saves by itself (L92)

Current: **"Ang bautismo... ay nagliligtas din ngayon sa inyo."**

Evidence: BT L81: "Ang bautismo, na katumbas nito, ay nagliligtas din ngayon sa inyo (… ), sa pamamagitan ng pagkabuhay-muli ni Jesu-Kristo."

Replacement: **"Ang bautismo… ay nagliligtas din ngayon sa inyo… sa pamamagitan ng pagkabuhay-muli ni Jesu-Kristo."**

### 7. SHOULD-FIX: 1 Timoteo 6 setup says Pablo is speaking to the rich (L37)

Current: "Ang kausap dito ni Pablo ay ang mayayaman."

Evidence: BT L22: v17 "Sabihan mo ang mayayaman…", v18 "Sabihan mo silang…": Pablo is writing to Timoteo, telling him what to say to the rich.

Replacement: "Dito, sinasabi ni Pablo kay Timoteo kung ano ang dapat niyang sabihin sa mayayaman."

### 8. SHOULD-FIX: the Ethiopian account is said to teach "apat na hakbang" (L103)

Current: "Tingnan natin ang halimbawa ng isang mataas na opisyal mula sa Etiopia … Matututo tayo ng apat na hakbang."

Evidence: Gawa 8:27-36 (PDF p. 1681 crop) shows learning (8:31) and baptism (8:36), but not repentance or a separate dedication. The four steps come from the outline (§3), not from the account. Saying the account teaches them overclaims the text.

Replacement: "… Sumagot siya: **"Ang totoo, hindi ko ito maiintindihan kung walang magtuturo sa akin."** Kaya anong mga hakbang ang kailangan? Apat po."

### 9. NICE: Ethiopian narration wording (L103)

Current: "binabasa niya ang aklat ng Isaias habang nakasakay sa karuwahe."
Evidence: Gawa 8:28 (p. 1681): "At habang nakaupo sa karwahe niya, binabasa niya nang malakas ang isinulat ni propeta Isaias." NWT spells it "karwahe".
Replacement: "binabasa niya nang malakas ang isinulat ni propeta Isaias habang nakaupo sa karwahe niya."

### 10. NICE: Heb 10:24, 25 is used for meetings, but the quoted phrase is from v24 (L107)

Current: "Sabi ng Hebreo 10:24, 25, sa mga pulong, **"mapasigla natin ang bawat isa."**"
Evidence: the meetings are in v25 (BT L115): "huwag nating pabayaan ang pagtitipon natin, … kundi patibayin natin ang isa’t isa".
Replacement: "Sabi ng Hebreo 10:24, 25, **"huwag nating pabayaan ang pagtitipon natin,"** para **"mapasigla natin ang bawat isa."**"

### 11. NICE: "may-kabaitan" in the w06 ¶14 quote is old-NWT wording of Mat 11:30 (L150)

Current: "tinitiyak sa atin ni Jesus na ang pagsunod sa kaniya ay "may-kabaitan, magaan, at lubos na makapagpapaginhawa sa atin.""
Evidence: the quote is exact to w06 ¶14 and attributed to "referensya natin", so it is allowed. But "tinitiyak … ni Jesus" makes "may-kabaitan" sound like his words; current NWT Mat 11:30 (p. 1501) reads "ang pamatok ko ay madaling dalhin, at ang pasan ko ay magaan." Also w06's subject is the baptism responsibility ("ito"), not "ang pagsunod sa kaniya".
Replacement: "At sabi ng referensya natin, kahit may pananagutan ang bautismo, tinitiyak sa atin ni Jesus na ito ay "may-kabaitan, magaan, at lubos na makapagpapaginhawa sa atin.""

### 12. NICE: quote blocks change the NWT's curly quotes to straight quotes (L63, L99, L126)

Evidence: BT L38, L88, L143 keep “ ‘ as printed. Published talks (e.g. `docs/talks/10min/1211-…/index.md` L74, `1106-…` L42) keep the curly inner marks inside the straight wrapper, so the reader can see where the speaker's words start.
Replacement (L63): `"Ito ang sinabi ni Jehova, ang iyong Manunubos, ang Banal ng Israel: “Ako, si Jehova, ang iyong Diyos, Ang nagtuturo sa iyo para makinabang ka, Ang pumapatnubay sa iyo sa daan na dapat mong lakaran."`
(L99: `… Sinabi niya rito: “‘Dapat mong ibigin … pag-iisip mo.’ Ito ang pinakamahalaga at unang utos."`; L126: `… sa mga alagad niya: “Kung gusto ng isa …`)

### 13. NICE: the L142 highlight is applied to Bible wording (Gawa 8:36)

Current: **==Ano ang nakahahadlang sa akin na magpabautismo?==**
Evidence: CLAUDE.md: Bible-text phrases are bold only; highlight is for the outline key phrase. Here the outline phrase and the NWT wording are the same question, so this can stay. If a strict reading is wanted, highlight the outline gist instead ("**==kung naniniwala ka sa mga pangako ng Diyos==**, itanong sa sarili: **"Ano ang nakahahadlang sa akin na magpabautismo?"**").

### 14. NICE: the return to Gawa 8 is missing "po" (L140)

Current: "Balikan natin ang opisyal na Etiope."
Gawa 8 was quoted, not opened, so the strict "Balikan po natin ang [Book] X:X" rule doesn't technically apply. Still, for consistency: "Balikan po natin ang opisyal na Etiope sa Gawa kabanata 8. Pansinin naman ang tanong niya sa bersikulo 36."
