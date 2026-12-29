# NWT Tagalog (makabagong-wika) — Outline 90 Bible texts

S-34-TG Blg. 90 "Abutin ang Tunay na Buhay!" (8/18, 30 min). Texts in outline order.

Source: `reference/books/nwt-bagong-sanlibutang-salin.pdf`, column-cropped extraction (runbook method), printed page = PDF page.

Notes for using this file:

- Poetic books (Awit, Isaias, Kawikaan) are printed in poetic lines. Here the lines are joined with spaces, so a capital letter after a word with no punctuation (e.g. "lupa, At titira", "inapo nila Ang mga supling") marks the start of a new printed poetic line.
- Footnote asterisks, cross-reference letters and margin digits are removed. Line-end hyphens were checked against the whole Bible text (e.g. `Jesu-Kristo`, `pag-ibig`, `magmamay-ari`, `pagkabuhay-muli` keep the hyphen; `pananampalataya`, `nadaraig`, `kagustuhan` do not).
- This edition prints stress marks (buháy, punô, taóng, gisíng) as separate glyphs. I checked every page used here: **none of the requested verses has one.** The nearest ones are just outside the cited ranges (1 Tim 6:13 "buháy", Mat 22:32 "buháy", Heb 10:31 "buháy", Isa 65:20 "taóng", 1 Pe 4:5 "buháy", Mat 24:43 "gisíng").
- The right-hand column of every page carries a stray label glyph "Kolum" (x≈155-170, mid-page). It is not Bible text; it leaks into the crop as "um" (Fil 2:13 "kagusum") or into the bbox text as "Kolum" (Isa 65:22). Removed.
- Opening and closing quotation marks are kept as printed, even when the quotation opens or closes outside the cited verses (noted per passage).
- Verification: every verse was read from the runbook crop AND from an independent word-bounding-box extraction (`pdftotext -bbox`, superscript markers dropped by glyph height); see "Verification" at the end.

## ANO ANG TUNAY NA BUHAY?

### 1 Timoteo 6:11, 12, 17, 18, 19 (p. 1823-1824)

**11** Pero, ikaw, O lingkod ng Diyos, layuan mo ang mga ito. Itaguyod mo ang katuwiran, makadiyos na debosyon, pananampalataya, pag-ibig, pagtitiis, at kahinahunan. **12** Ipagpatuloy mo ang marangal na pakikipaglaban para sa pananampalataya; manghawakan kang mahigpit sa buhay na walang hanggan, dahil tinawag ka ng Diyos para sa buhay na ito at nagbigay ka ng mahusay na patotoo tungkol dito sa harap ng maraming saksi.

**17** Sabihan mo ang mayayaman sa sistemang ito na huwag maging mayabang at huwag umasa sa kayamanan na walang katiyakan kundi sa Diyos, na saganang naglalaan sa atin ng lahat ng bagay na nagpapasaya sa atin. **18** Sabihan mo silang gumawa ng mabuti, oo, ng maraming mabubuting bagay, at maging mapagbigay at handang mamahagi. **19** Sa paggawa nito, makapag-iipon sila ng kayamanan na magsisilbing mahusay na pundasyon para sa hinaharap, nang sa gayon ay makapanghawakan silang mahigpit sa tunay na buhay.

Source: PDF p. 1823, left column (6:11 "Pero, ikaw … mga ito."), p. 1823, right column (6:11 "Itaguyod mo …" to 6:19 "makapag-iipon sila ng"), p. 1824, left column (6:19 "kayamanan … tunay na buhay.").
Notes: 6:11 is split across the two columns; 6:19 is split across pages 1823-1824 (rejoined). "makapag-iipon" is printed with its hyphen mid-line. Footnotes not included: 6:17 "Sabihan" (O "Utusan."), "sistemang" (O "panahong."; Glosari "Sistema"), "mayabang" (O "mapagmataas."). The right-column crop leaks many cross-reference digits into 6:13-6:18 (", 16", "6, 17", "2", "3"); all removed, and the bbox extraction confirms none of them is a word.

### Awit 37:29 (p. 888)

Ang mga matuwid ang magmamay-ari ng lupa, At titira sila roon magpakailanman.

Source: PDF p. 888, right column.
Notes: two poetic lines. "mag-/mamay-ari" is split at the line end; the whole word is `magmamay-ari` (as printed in 37:11 and throughout).

## BAKIT KAILANGAN NATING ABUTIN ANG TUNAY NA BUHAY?

### Isaias 48:17 (p. 1146)

Ito ang sinabi ni Jehova, ang iyong Manunubos, ang Banal ng Israel: “Ako, si Jehova, ang iyong Diyos, Ang nagtuturo sa iyo para makinabang ka, Ang pumapatnubay sa iyo sa daan na dapat mong lakaran.

Source: PDF p. 1146, left column.
Notes: the opening “ starts Jehovah's words, which continue into 48:18 ("Kung magbibigay-pansin ka lang sa mga utos ko, …"), so there is no closing ” in 48:17. Printed as the introduction ("Ito ang sinabi ni Jehova, / ang iyong Manunubos, / ang Banal ng Israel:", lowercase continuation lines) and then three poetic lines ("“Ako, si Jehova, ang iyong Diyos," / "Ang nagtuturo sa iyo para makinabang ka," / "Ang pumapatnubay sa iyo sa daan na dapat mong lakaran.").

### Eclesiastes 5:10 (p. 1051)

Ang maibigin sa pilak ay hindi makokontento sa pilak, at ang maibigin sa kayamanan ay hindi makokontento sa kita. Ito rin ay walang kabuluhan.

Source: PDF p. 1051 (5:2-19).
Notes: no footnote, no stress mark in this verse (the "alalahanín" marks on this page are in 5:3 and 5:7).

### 2 Pedro 2:19 (p. 1868)

Pinapangakuan nila ang mga ito ng kalayaan, pero sila mismo ay alipin ng kasiraan; dahil kung ang sinuman ay nadaraig ng iba, siya ay alipin nito.

Source: PDF p. 1868 (2:13–3:4).
Notes: "nada-/raig" = `nadaraig` (no hyphen). The "punô" stress mark on this page is in 2:14, not 2:19.

### Isaias 65:21-23 (p. 1171)

**21** Magtatayo sila ng mga bahay at titira sa mga iyon, At magtatanim sila ng ubas at kakainin ang bunga nito. **22** Hindi sila magtatayo pero iba ang titira, At hindi sila magtatanim pero iba ang kakain. Dahil ang mga araw ng bayan ko ay magiging gaya ng mga araw ng isang puno, At lubusan silang masisiyahan sa mga gawa ng kanilang mga kamay. **23** Hindi sila magpapagod nang walang saysay, At hindi sila magsisilang ng mga anak na magdurusa, Dahil sila at ang mga inapo nila Ang mga supling na pinagpala ni Jehova.

Source: PDF p. 1171, right column.
Notes: poetic lines. 65:23 reads exactly "Dahil sila at ang mga inapo nila / Ang mga supling na pinagpala ni Jehova." (both extractions agree; it is not a crop error). Footnotes not included: 65:23 "magpapagod" (O "magtatrabahong mabuti."), "mga supling" (Lit., "Ang binhi."). The "taóng" stress marks on this page are in 65:20.

### 1 Juan 2:17 (p. 1871)

Isa pa, ang sanlibutan ay lumilipas, pati ang pagnanasa nito, pero ang gumagawa ng kalooban ng Diyos ay mananatili magpakailanman.

Source: PDF p. 1871, right column.

## PAANO KA MANGHAHAWAKANG MAHIGPIT SA TUNAY NA BUHAY?

### Gawa 8:12 (p. 1680)

Pero nang maniwala sila kay Felipe, na naghahayag ng mabuting balita tungkol sa Kaharian ng Diyos at tungkol sa pangalan ni Jesu-Kristo, ang mga lalaki at babae ay nagpabautismo.

Source: PDF p. 1680 (8:6-26).
Notes: "Jesu-/Kristo" split at the line end; keeps the hyphen.

### 1 Pedro 3:21 (p. 1863)

Ang bautismo, na katumbas nito, ay nagliligtas din ngayon sa inyo (hindi sa pamamagitan ng pag-aalis ng karumihan ng laman, kundi sa paghiling sa Diyos ng isang malinis na konsensiya), sa pamamagitan ng pagkabuhay-muli ni Jesu-Kristo.

Source: PDF p. 1863 (3:19–4:12).
Notes: "pagkabu-/hay-muli" = `pagkabuhay-muli`. "na katumbas nito" refers back to Noe's ark in 3:20.

### Mateo 22:37, 38 (p. 1521)

**37** Sinabi niya rito: “‘Dapat mong ibigin si Jehova na iyong Diyos nang buong puso mo at nang buong kaluluwa mo at nang buong pag-iisip mo.’ **38** Ito ang pinakamahalaga at unang utos.

Source: PDF p. 1521 (22:31–23:12).
Notes: Jesus' answer opens with “ and the quoted command is inside single quotes ‘…’. The double quote closes only at the end of 22:40 ("… buong Kautusan at mga Propeta.”"), so 22:38 has no closing ”. "rito" = the Pharisee lawyer of 22:35.

### Juan 17:3 (p. 1656)

Para magkaroon sila ng buhay na walang hanggan, kailangan nilang makilala ka, ang tanging tunay na Diyos, at ang isinugo mo, si Jesu-Kristo.

Source: PDF p. 1656, right column.
Notes: footnote on "makilala ka" (O "kumuha ng kaalaman tungkol sa iyo") not included. Same text as in the outline-162 research file.

### Hebreo 11:6 (p. 1846)

Bukod diyan, kung walang pananampalataya, imposibleng mapalugdan nang lubos ang Diyos, dahil ang sinumang lumalapit sa Diyos ay dapat na maniwala na siya ay umiiral at nagbibigay ng gantimpala sa mga humahanap sa kaniya nang buong puso.

Source: PDF p. 1846 (10:32–11:7).

### Gawa 8:31 (p. 1681)

Sumagot ang Etiope: “Ang totoo, hindi ko ito maiintindihan kung walang magtuturo sa akin.” Kaya pinasakay niya si Felipe at pinaupo sa tabi niya.

Source: PDF p. 1681 (8:27–9:7).
Notes: answers Felipe's question in 8:30 ("Naiintindihan mo ba ang lahat ng binabasa mo?").

### Hebreo 10:24, 25 (p. 1845)

**24** At isipin natin ang isa’t isa para mapasigla natin ang bawat isa na magpakita ng pag-ibig at gumawa ng mabuti, **25** at huwag nating pabayaan ang pagtitipon natin, gaya ng nakaugalian ng iba, kundi patibayin natin ang isa’t isa, at gawin natin ito nang higit pa habang nakikita nating papalapit na ang araw.

Source: PDF p. 1845, right column.
Notes: "isa’t isa" uses a curly apostrophe (’) as printed.

### Gawa 3:19 (p. 1671)

“Kaya magsisi kayo at manumbalik para mapatawad ang inyong mga kasalanan, para dumating ang mga panahon ng pagpapaginhawa mula mismo kay Jehova

Source: PDF p. 1671 (3:11–4:2).
Notes: **the verse ends mid-sentence with no punctuation**; the sentence continues in 3:20 ("at isugo niya ang Kristo na inatasan para sa inyo, si Jesus."). If quoting 3:19 alone, read it as printed and stop at "Jehova". The opening “ is printed because 3:19 starts a new paragraph of Pedro's speech (begun in 3:12); there is no closing ” in this verse.

### Kawikaan 13:20 (p. 1015)

Ang lumalakad na kasama ng marurunong ay magiging marunong, Pero ang sumasama sa mga mangmang ay mapapahamak.

Source: PDF p. 1015 (13:18–14:9), already in the runbook table.
Notes: two poetic lines.

### 2 Corinto 10:4, 5 (p. 1775)

**4** Dahil ang mga sandata namin sa pakikipagdigma ay hindi mula sa mga tao; ang malalakas na sandatang ito ay mula sa Diyos at magagamit para pabagsakin ang mga bagay na matibay ang pagkakatatag. **5** Dahil ibinabagsak namin ang maling mga pangangatuwiran at bawat bagay na humahadlang sa mga tao na magkaroon ng kaalaman sa Diyos, at binibihag namin ang bawat kaisipan para maging masunurin ito sa Kristo;

Source: PDF p. 1775 (9:9–10:9).
Notes: 10:5 ends with a semicolon; the sentence continues in 10:6 ("at handa kaming maglapat ng parusa sa sinumang sumusuway, …").

### Mateo 16:24, 25 (p. 1511)

**24** Pagkatapos, sinabi ni Jesus sa mga alagad niya: “Kung gusto ng isa na sumunod sa akin, dapat niyang itakwil ang kaniyang sarili at buhatin ang kaniyang pahirapang tulos at patuloy akong sundan. **25** Dahil ang sinumang gustong magligtas ng buhay niya ay mamamatay; pero ang sinumang mamatay alang-alang sa akin ay muling mabubuhay.

Source: PDF p. 1511 (16:23–17:14).
Notes: Jesus' words open with “ in 16:24 and close only at the end of 16:28, so 16:25 has no closing ”.

### 1 Pedro 4:2 (p. 1863)

para magamit niya ang natitira niyang panahon bilang tao, hindi na para sa mga pagnanasa ng tao, kundi para sa kalooban ng Diyos.

Source: PDF p. 1863 (3:19–4:12).
Notes: starts lowercase because it finishes the sentence of 4:1 ("… dahil ang taong nagdusa sa laman ay huminto na sa paggawa ng kasalanan,").

### Mateo 28:19, 20 (p. 1534)

**19** Kaya humayo kayo at gumawa ng mga alagad mula sa mga tao ng lahat ng bansa, na binabautismuhan sila sa pangalan ng Ama at ng Anak at ng banal na espiritu, **20** at itinuturo sa kanila na tuparin ang lahat ng iniutos ko sa inyo. At makakasama ninyo ako sa lahat ng araw hanggang sa katapusan ng sistemang ito.”

Source: PDF p. 1534 (27:65–28:20).
Notes: the closing ” ends Jesus' words that open in 28:18. Footnote 28:20 "sistemang" (O "panahong."; Glosari "Sistema") not included.

## MADALING ABUTIN ANG TUNAY NA BUHAY

### Gawa 8:35, 36 (p. 1681)

**35** Kaya gamit ang bahaging iyon ng Kasulatan, pinasimulan ni Felipe na ihayag sa kaniya ang mabuting balita tungkol kay Jesus. **36** At habang nagpapatuloy sila sa paglalakbay, nakarating sila sa isang lugar na may tubig, at sinabi ng mataas na opisyal: “Tingnan mo, may tubig dito; ano ang nakahahadlang sa akin na magpabautismo?”

Source: PDF p. 1681, left column (8:35 to 8:36 "nagpapatuloy sila sa") and right column (8:36 "paglalakbay, … magpabautismo?”").
Notes: 8:36 is split across the two columns (rejoined; footnotes and the running header in between removed).

### Mateo 13:22 (p. 1504)

Kung tungkol sa isa na naihasik sa may matitinik na halaman, ito ang nakikinig sa mensahe, pero ang mga kabalisahan sa sistemang ito at ang mapandayang kapangyarihan ng kayamanan ay sumasakal sa mensahe, at ito ay nagiging di-mabunga.

Source: PDF p. 1504 (13:3-23).

### Deuteronomio 30:11-14 (p. 358)

**11** “Ang utos na ito na ibinibigay ko sa inyo ngayon ay hindi naman napakahirap sundin o napakalayo sa inyo. **12** Wala ito sa langit, kaya hindi ninyo sasabihin, ‘Sino ang aakyat sa langit at kukuha nito para sa amin, para marinig namin ito at maisagawa?’ **13** Wala rin ito sa kabilang ibayo ng dagat, kaya hindi ninyo sasabihin, ‘Sino ang tatawid sa kabilang ibayo ng dagat at kukuha nito para sa amin, para marinig namin ito at maisagawa?’ **14** Dahil ang salitang ito ay napakalapit sa inyo, nasa mismong bibig ninyo at puso, para maisagawa ninyo ito.

Source: PDF p. 358 (30:7–31:4).
Notes: 30:11 opens a new paragraph of Moises' speech with “; there is no closing ” in 30:14 (30:15 opens the next paragraph with “). The "buháy"/"taóng" stress marks on this page are in 30:16, 30:19 and 31:2, not in 30:11-14.

## ABUTIN NA NGAYON ANG TUNAY NA BUHAY

### Mateo 24:36-42 (p. 1525)

**36** “Tungkol sa araw at oras na iyon ay walang sinuman ang nakaaalam, kahit ang mga anghel sa langit o kahit ang Anak, kundi ang Ama lang. **37** Dahil ang presensiya ng Anak ng tao ay magiging gaya noong panahon ni Noe. **38** Noong panahong iyon bago ang Baha, ang mga tao ay kumakain at umiinom, ang mga lalaki at babae ay nag-aasawa, hanggang sa araw na pumasok si Noe sa arka, **39** at hindi sila nagbigay-pansin hanggang sa dumating ang Baha at tinangay silang lahat. Magiging gayon ang presensiya ng Anak ng tao. **40** Sa panahong iyon, dalawang lalaki ang magtatrabaho sa bukid; ang isa ay isasama at ang isa naman ay iiwan. **41** Dalawang babae ang maggigiling ng trigo; ang isa ay isasama at ang isa naman ay iiwan. **42** Kaya patuloy kayong magbantay, dahil hindi ninyo alam kung anong araw darating ang inyong Panginoon.

Source: PDF p. 1525, left column.
Notes: 24:36 opens a new paragraph of Jesus' discourse with “; the discourse continues past 24:42 (no closing ”). The "gisíng" stress mark on this page is in 24:43.

### Filipos 2:13 (p. 1799)

Dahil pinasisigla kayo ng Diyos at ibinibigay sa inyo ang pagnanais at lakas para kumilos kayo ayon sa kagustuhan niya.

Source: PDF p. 1799, right column.
Notes: "kagus-/tuhan" = `kagustuhan`. The crop prints this line as "kagusum" because the "Kolum" label glyph leaks into it; the bbox extraction shows the real word is split "kagus-" / "tuhan niya." Footnote 2:13 "kagustuhan" (O "ikinalulugod.") not included.

### 2 Pedro 3:9 (p. 1869)

Si Jehova ay hindi mabagal sa pagtupad sa pangako niya, gaya ng iniisip ng iba; ang totoo, matiisin siya sa inyo dahil hindi niya gustong mapuksa ang sinuman kundi gusto niya na ang lahat ay magsisi.

Source: PDF p. 1869 (3:5-18).

## Verification

- **Second extraction for every passage (26/26):** each verse chunk above was checked as an exact substring of an independent `pdftotext -bbox` rebuild of the same column (words kept by x-centre, superscript cross-reference letters and margin references dropped by glyph height, PDF footnote-asterisk glyphs removed, line-end hyphens decided by whole-Bible counts). 25 passages match exactly (1 Tim 6:11, 6:19 and Gawa 8:36 match as two in-order halves, because footnotes or the running header sit between the columns/pages). Filipos 2:13 is the one explained exception: the bbox geometry puts the verse number "14" on the "Kolum" label line, so it reads "kagus14 tuhan niya."; the crop has "kagusum / tuhan niya. 14 Patuloy". Both give `kagustuhan niya.`
- **Word diff against the runbook crop:** every remaining difference is a crop leak, not a text difference: margin digits inside words (`mayaya4 man`, `kaila22 ngan`, `ibina9, bagsak`, `ba8 nal`, `ma20 kakasama`), the label fragment "um", glued marker letters (`itoh`, `inyo.f`), one superscript "o" after "tao," in 1 Pe 4:2 (glyph height 3.9 vs 6.4 for text, so a marker, not the word "o"), and one wrong de-hyphenation by plain pdftotext (`JesuKristo` in Gawa 8:12; the Bible has `Jesu-Kristo` 119× and the joined form 0×).
- **Re-crop and diff:** the runbook crop command was run a second time on 9 pages (18 columns) covering 7 passages: 1 Tim 6:11-19 (1823, 1824), Isa 65:21-23 (1171), Mat 24:36-42 (1525), Gawa 8:31-36 (1681), Deu 30:11-14 (358), Fil 2:13 (1799), 1 Pe 3:21 + 4:2 (1863), Mat 22:37, 38 (1521). All 18 re-crops are byte-identical to the first run. A third crop with shifted geometry (left `-x 4 -W 134`, right `-x 168 -W 150`) gave word-identical left columns on all 9 pages; the right columns differ only in leaked cross-reference digits and the "um" fragment, never in a Bible word.

## Pages not yet in the runbook's "Known page locations" table

| Passage | Page |
|---|---|
| 1 Timoteo 6:4-19 / 6:20 (6:11-19 = 1823; end of 6:19 on 1824) | 1823 / 1824 |
| Isaias 48:14–49:3 (48:17) | 1146 |
| Isaias 65:14-24 (65:21-23) | 1171 |
| Eclesiastes 5:2-19 (5:10) | 1051 |
| 2 Pedro 2:13–3:4 (2:19) / 3:5-18 (3:9) | 1868 / 1869 |
| Gawa 3:11–4:2 (3:19) | 1671 |
| Gawa 8:6-26 (8:12) / 8:27–9:7 (8:31, 35, 36) | 1680 / 1681 |
| 1 Pedro 3:19–4:12 (3:21, 4:2) | 1863 |
| Mateo 13:3-23 (13:22) | 1504 |
| Mateo 16:23–17:14 (16:24, 25) | 1511 |
| Mateo 22:31–23:12 (22:37, 38) | 1521 |
| Mateo 24:35–25:9 (24:36-42) | 1525 |
| Mateo 27:65–28:20 (28:19, 20) | 1534 |
| Hebreo 10:12-31 (10:24, 25) / 10:32–11:7 (11:6) | 1845 / 1846 |
| 2 Corinto 9:9–10:9 (10:4, 5) | 1775 |
| Deuteronomio 29:20–30:6 / 30:7–31:4 (30:11-14) | 357 / 358 |
| Filipos 1:28–2:17 (2:13) | 1799 |

Already in the runbook table (no new row needed): Awit 37:29 (888, row "Awit 37:15-32"), 1 Juan 2:17 (1871, row "1 Juan 1:10–2:17"), Juan 17:3 (1656), Kawikaan 13:20 (1015).
Overlap with the outline-162 research (`nwt-162.md`, not yet added to the runbook either): Hebreo 10:25 (1845), Mateo 24 (1525), Filipos 2 (1799), 2 Pedro 3 (1869). Add each page only once.
