# Reference Library — books, exact NWT text, stored articles

> Moved verbatim from `CLAUDE.md` on 2026-10-30 (instruction-budget fix). The hard rules (never/must) are also kept in `CLAUDE.md`; if the two ever differ, `CLAUDE.md` wins. Add new procedures, templates and lookup rows here, not in `CLAUDE.md`.

---

### Reference Books (`reference/books/`)

Full copyrighted JW publication PDFs are stored here for research/citation. This folder is **git-ignored** (`.gitignore`: `reference/books/`) so the PDFs stay local and are **never committed or published**. When the user downloads a publication PDF and asks to store it, copy it here.

**Naming convention:** `[publication-symbol]-[title-slug].pdf` (e.g., `lmd-mahalin-ang-mga-tao-gumawa-ng-mga-alagad.pdf`, `jr-mensahe-ng-diyos-sa-pamamagitan-ni-jeremias.pdf`). Periodicals keep the jw.org filename: `w_TG_YYYYMM.pdf`, `mwb_TG_YYYYMM.pdf`. A study-edition issue is studied ~2 months later (Hunyo → Ago 10–Set 6); put the study-week range in the row. Download: `https://b.jw-cdn.org/apis/pub-media/GETPUBMEDIALINKS?pub=w&issue=YYYYMM&fileformat=PDF&langwritten=TG&output=json` → the `w_TG_YYYYMM.pdf` URL.

**Currently stored:**
| Symbol | Title | File |
|--------|-------|------|
| lmd | Mahalin ang mga Tao—Gumawa ng mga Alagad (Love People, Make Disciples) | `lmd-mahalin-ang-mga-tao-gumawa-ng-mga-alagad.pdf` |
| jr | Mensahe ng Diyos sa Pamamagitan ni Jeremias | `jr-mensahe-ng-diyos-sa-pamamagitan-ni-jeremias.pdf` |
| w | Ang Bantayan (Pag-aaral) Enero 2026 | `w_TG_202601.pdf` |
| w | Ang Bantayan (Pag-aaral) Hunyo 2026 | `w_TG_202606.pdf` |
| w | Ang Bantayan (Pag-aaral) Hulyo 2026 — study articles Setyembre 7–Oktubre 4, 2026 | `w_TG_202607.pdf` |
| w | Ang Bantayan (Pag-aaral) Agosto 2026 — study articles Oktubre 5–Nobyembre 1, 2026 (downloaded Oct 30 via jw.org pub-media API) | `w_TG_202608.pdf` |
| w | Ang Bantayan (Pag-aaral) Setyembre 2026 — study articles Nobyembre 2–Disyembre 6, 2026 (downloaded Nov 6 via jw.org pub-media API) | `w_TG_202609.pdf` |
| w | Ang Bantayan (Pag-aaral) Oktubre 2026 — study articles Disyembre 7, 2026–Enero 3, 2027 (downloaded Dec 10 via jw.org pub-media API) | `w_TG_202610.pdf` |
| w | Ang Bantayan (Pag-aaral) Pebrero 2018 — p. 18-22 "Ano ang Ibig Sabihin ng Pagiging Taong Espirituwal?" (outline 11, pt14 Yunit 7 (B) ref; downloaded Dec 3 via pub-media API) | `w_TG_201802.pdf` |
| w | Ang Bantayan (Pag-aaral) Agosto 2020 — Araling Artikulo 33 "Pagkabuhay-Muli—Patunay ng Pag-ibig, Karunungan, at Pagtitiis ng Diyos" (Blg. 184 research) | `w_TG_202008.pdf` |
| wcg | Lakas-Loob na Lumakad Kasama ng Diyos (Walk Courageously With God) — **current CBS book**, 54 kabanata | `wcg-lakas-loob-na-lumakad-kasama-ng-diyos.pdf` |
| nwt | Bagong Sanlibutang Salin ng Banal na Kasulatan (makabagong-wika) — source for exact NWT Tagalog Bible text | `nwt-bagong-sanlibutang-salin.pdf` |
| mwb | Workbook Para sa Pulong — Setyembre-Oktubre 2026 (Sep 7–Nov 1; Jeremias 32-48) | `mwb_TG_202609.pdf` + `mwb-rtf/202609/*.rtf` |
| mwb | Workbook Para sa Pulong — Nobyembre-Disyembre 2026 (Nov 2–Ene 3; Jeremias 49–Ezekiel 10) | `mwb_TG_202611.pdf` + `mwb-rtf/202611/*.rtf` |
| S-34 | Public talk outline Blg. 21 "Pahalagahan ang Papel Mo Bilang Sakop ng Kaharian" (30 min, 4/18). Speaker outline, not on jw.org; stored Nov 2, 2026. Its first point uses the same Dan 2:44 + Mat 6:9, 10 as lmd apendise A #21 | `s34/S-34_TG_021.docx` + `.txt` |
| pt14 | ‘Lubusang Isagawa ang Iyong Ministeryo’—2 Timoteo 4:5 (Pioneer Service School textbook; 39 documents). Copied Dec 3, 2026 from the JW Library app's data folder (`~/Library/Containers/<uuid>/Data/Library/Publications/pt14_TG`; the app needs Full Disk Access). Text decoded with the jwpub key (SHA-256 of `231_pt14_2023` XOR the known mask, AES-128-CBC, zlib) | `pt14_TG/pt14_TG.db` (encrypted) + `pt14_TG/pt14_TG.txt` (~26,500 words) |

**Workbook (mwb) tip:** `_00` is the first week, not a cover file (`202609_00` = Sep 7-13, `202611_00` = Nov 2-8).
Read text from the RTF conversions in `reference/books/mwb-rtf/txt/`
(one file per week, e.g. `mwb_TG_202609_04.txt` = Okt 5-11). They include every quoted Bible
text and reference paragraph verbatim. To regenerate:
`textutil -convert txt -output txt/NAME.txt 202609/NAME.rtf`. Use the PDF only to pull
pictures (`pdfimages -j -f PAGE -l PAGE`). The PDF pictures are small (~356 px wide); for a talk picture,
take the 1200 px copy from wol instead: find the week's page by phrase search (Nov 2-8, 2026 = doc `202026401`; the docids run in week order, so Nov 9-15 = `202026402`, Nov 23-29 = `202026404`, Nov 30–Dec 6 = `202026405`; its `/tl/wol/pc/r27/lp-tg/<docid>/N/0` links resolve each printed reference to its article),
grep its HTML for `/tl/wol/mp/r27/lp-tg/mwb26/2026/NNN` links, and download them (the larger file is the picture).

### Reading Exact Bible Text (`nwt-bagong-sanlibutang-salin.pdf`)

**The full NWT Tagalog Bible is stored locally, so exact Bible text can be READ directly —
no need to ask the user for it, and never paraphrase from memory.**

File: `reference/books/nwt-bagong-sanlibutang-salin.pdf` (git-ignored, local only).
Edition: **makabagong-wika** — the same edition the wcg book and current publications quote.
Verified: Gen. 22:2 matches the wcg book word-for-word.

**IMPORTANT — this PDF needs column-cropped extraction.** The page layout is three columns
(text | cross-references | text). A plain `pdftotext` or `pdftotext -layout` interleaves the
verse text with cross-reference fragments and produces unusable output. Crop by column
geometry instead:

```bash
# Left text column
pdftotext -f PAGE -l PAGE -x 8   -y 0 -W 128 -H 520 reference/books/nwt-bagong-sanlibutang-salin.pdf -
# Right text column
pdftotext -f PAGE -l PAGE -x 164 -y 0 -W 145 -H 520 reference/books/nwt-bagong-sanlibutang-salin.pdf -
```

Read the left column first, then the right, then concatenate. Printed page number == PDF page
number, so to find a passage: `pdftotext -layout` the whole file once, grep for a distinctive
phrase, then locate the page via its running header (e.g. `GENESIS 21:32-22:14`).

**Known page locations** (add to this as they are found):

| Passage | Page(s) |
|---------|---------|
| Genesis 22:1-19 | 71-72 |
| Exodo 1:1-16 | 125 |
| Exodo 1:17–2:11 | 126 |
| Exodo 15:16–16:3 | 148 |
| Gawa 7:5-24 | 1677 |
| Mikas 6:3-14 | 1441 |
| Hebreo 11 (v. 8-25) | 1847 |
| Jeremias 39:10–41:18 | 1249-1251 |
| Jeremias 23:25–24:1 | 1221 |
| Deuteronomio 8:1-18 | 325 |
| Exodo 3:6–4:16 | 128-129 |
| Exodo 7:10–8:2 (7:6, 7 sa p. 133) | 133-134 |
| Hebreo 11:26–12:1 | 1848 |
| Mateo 4:10 / 11:19 | 1488 / 1500-1501 |
| Juan 10:29 / 15:13 | 1645 / 1654 |
| Awit 118:2-22 | 966 |
| Kawikaan 4 / 13:20 / 19:3 | 1001 / 1015 / 1023 |
| Isaias 5:20 | 1080 |
| 1 Tesalonica 5:5-28 | 1813 |
| Santiago 4:8 | 1856 |
| 1 Hari 15:10-26 | 576 |
| Jeremias 42:1–44:30 | 1252-1256 |
| Bilang 13:23–14:31 | 269-271 |
| Exodo 23:2 | 159 |
| Josue 14:7-15 | 389 |
| Josue 6:10 | 375 |
| Jeremias 46:14-28 | 1258-1259 |
| Jeremias 46:27–49:7 (Jer 47-48) / 16:16–17:18 | 1259-1263 / 1209-1210 |
| Josue 1:17–3:9 / 4:10–5:4 / 6:6–7:6 | 370-371 / 373 / 375-376 |
| Daniel 2:41–3:3 / 6:28–7:20 | 1375 / 1384-1385 |
| Mateo 6:8-25 / Lucas 1:54-79 (1:79 sa 1573) | 1492 / 1572 |
| Isaias 60:21–61:9 / Apocalipsis 10:11–11:15 | 1165 / 1893 |
| Santiago 2:21–3:12 / Kawikaan 11:5-20 / Eclesiastes 3:4-22 / Efeso 4:24–5:12 | 1855 / 1011 / 1049 / 1794 |
| Jeremias 48:45–50:40 (Jer 49-50) / Lucas 21:34–22:19 | 1263-1269 / 1616 |
| Ruth 1:1–4:22 / Levitico 19:3-19 / Deuteronomio 24:13–25:6 | 444-449 / 225 / 348 |
| Awit 91:1–92:3 / Mateo 4:1-23 / Mateo 5:20-36 | 941 / 1488 / 1490 |
| Jeremias 50:41–52:34 (Jer 51-52) | 1270-1277 |
| Hukom 3:25–6:11 (Huk 4-5) | 411-415 |
| Awit 106:1-7 / Jeremias 23:1-13 / 2 Cronica 19:3–20:20 / 1 Hari 3:2-17 | 954 / 1219 / 710-711 / 550 |
| Panaghoy 1:1–3:10 (Pan 1-2) / Isaias 54:16–55:10 / Awit 132:7 | 1278-1283 / 1156 / 979 |
| Hukom 4:9 / 4:10-24 / 5:19-27 / 5:28-31 / Awit 83:9, 10 / Apocalipsis 16:13-16 / 1 Pedro 3:1, 2 | 411 / 412 / 414 / 415 / 933 / 1899 / 1861-1862 |
| Roma 10:13, 14 / Isaias 2:2-4 / Apocalipsis 14:6 / Juan 17:3 / 17:26 / Zacarias 2:11 / 8:23 | 1733 / 1075 / 1896 / 1656 / 1657 / 1464 / 1469 |
| Gawa 2:11 / Ezekiel 38:23 / Kawikaan 18:10 / Awit 135:1 / 110:3 / Apocalipsis 7:9 | 1668 / 1351 / 1023 / 980 / 961 / 1889-1890 |
| Panaghoy 2:18–3:10 / 3:11-35 / 3:36-62 / 3:63–4:11 / 4:12-22 / 5:1-22 | 1283 / 1284 / 1285 / 1286 / 1287 / 1288 |
| Mateo 6:26-34 / Deuteronomio 6:2-20 / Awit 37:15-32 / Lucas 2:24-46 | 1493 / 322 / 888 / 1574 |
| Hukom 5:28–9:3 (6:12-25 / 6:26-40 / 7:1-15 / 7:16–8:4 / 8:5-22 / 8:23–9:3) / Hebreo 11:32-34 | 415-421 (416 / 417 / 418 / 419 / 420 / 421) / 1848 |
| Hebreo 4:8–5:9 / 5:10–7:11 / 7:12–8:3 / Malakias 1:13–2:11 / Awit 85:13–86:17 / 103:13–104:9 | 1838 / 1839-1840 / 1841 / 1478 / 935 / 950 |
| Ezekiel 33:6-19 / Roma 8:16-33 / 1 Juan 1:10–2:17 / 3:8–4:1 / 4:2-19 | 1342 / 1730 / 1871 / 1873 / 1874 |
| Ezekiel 1:1-20 / 1:21–2:8 / 2:9–3:18 | 1292 / 1293 / 1294 |
| Hukom 10:1–11:1 / 11:2-19 / 11:20-36 / 11:37–12:11 / Genesis 28:20–29:16 / Deuteronomio 23:21–24:12 / Awit 14:6–16:10 | 425 / 426 / 427 / 428 / 84 / 347 / 866 |
| Efeso 1:12–2:7 / Colosas 2:17–3:12 | 1790 / 1806 |
| Ezekiel 3:19–4:8 / 4:9–5:7 / 1 Timoteo 4:11–5:12 | 1295 / 1296 / 1821 |
| Hukom 12:12–17:10 (Huk 13-16: 429 / 430 / 431 / 432 / 433 / 434 / 435) / Awit 103:8-10 / Kawikaan 28:13 | 429-435 / 949 / 1038 |
| Filipos 4:6, 7 / Santiago 1:17 / 2 Corinto 4:7 / Roma 12:1 / Colosas 3:15 | 1802 / 1853 / 1769 / 1735 / 1807 |
| Ezekiel 5:8–6:4 / 6:5–7:6 (talababa 6:4, 6:9 sa 1298) / 1 Corinto 9:26–10:18 | 1297 / 1298 / 1754 |
| 1 Corinto 3:9 / Mikas 2:12 / Juan 13:35 | 1746 / 1437 / 1652 |
| 1 Samuel 1:1–4:21 (1:1-11 / 1:12–2:1 / 2:2-13 / 2:14-28 / 2:29–3:8 / 3:9–4:4 / 4:5-21) / 1 Samuel 16:4-19 / 24:16–25:13 / 1 Hari 2:14-30 | 451-457 / 475 / 490 / 548 |
| Ezekiel 6:5–7:6 / 7:7-22 / 7:23–8:10 / 8:11–9:7 | 1298 / 1299 / 1300 / 1301 |
| 1 Samuel 13:13–14:5 / 14:6-23 / 17:48–18:7 / 18:27–19:13 / 20:6-25 / 20:26-42 / 23:11-26 / 30:25–31:13 | 469 / 470 / 479 / 481 / 483 / 484 / 488 / 499 |
| 2 Samuel 1:15–2:2 / 4:3–5:5 / 8:15–10:1 / Lucas 1:32, 33 | 502 / 507 / 513 / 1571 |
| Eclesiastes 4:1–5:1 / Daniel 6:13-27 / Galacia 5:13–6:6 / 1 Tesalonica 4:3–5:4 | 1050 / 1383 / 1787 / 1812 |
| Isaias 60:1, 2 / 60:18-20 / Efeso 4:17-19 / 6:12 / 2 Timoteo 3:1-5 / Colosas 2:8 | 1163 / 1164 / 1793 / 1796 / 1827 / 1805 |
| 2 Corinto 4:4 / 11:14 / Apocalipsis 12:9 / 18:21 / 19:19-21 / 20:1, 2 / Genesis 3:4, 5 / Exodo 9:16 ("buháy" may accent) | 1769 / 1777 / 1894 / 1902 / 1903 / 1904 / 46-47 / 137 |
| 1 Juan 1:5-7 (book-intro page) / 5:19 / Zefanias 1:14-18 / Mateo 5:14-16 / 24:7-12 / 24:12-21 / 24:36-47 | 1870 / 1876 / 1454-1455 / 1489 / 1523 / 1524 / 1525 |
| Galacia 4:26 / Awit 97:11 / 37:11 / Filipos 2:13-15 / Juan 3:19-21 / Hebreo 10:24, 25 / 11:6 / 2 Pedro 2:19 / 3:9, 10 (crop shows "Jehovah") / 1 Corinto 6:9, 10 | 1786 / 945-946 / 887 / 1799 / 1629 / 1845 / 1846 / 1868 / 1869 / 1748-1749 |
| 1 Timoteo 6:11-19 (6:19 ends on 1824) / Isaias 48:17 / 65:21-23 / Eclesiastes 5:10 / Gawa 3:19 / 8:12 / 8:31-36 / 1 Pedro 3:21; 4:2 | 1823-1824 / 1146 / 1171 / 1051 / 1671 / 1680 / 1681 / 1863 |
| Mateo 13:22 / 16:24, 25 / 22:37, 38 / 28:19, 20 / 2 Corinto 10:4, 5 / Deuteronomio 30:11-14 | 1504 / 1511 / 1521 / 1534 / 1775 / 358 |

**Always still strip footnote markers** — single lowercase letters trailing a word
(`bisiga` → `bisig`, `kami.c` → `kami.`) — and drop any stray cross-reference digits that
leak into the crop. Keep every actual word exact.

### Article Texts (`reference/articles/`)

Full text of individual articles the speaker supplies (pasted from JW Library, typed up, or
copied from a publication). This folder is **git-ignored** (`.gitignore`: `reference/articles/`)
for the same reason as `reference/books/` — the repo is public, so full copyrighted article
text stays local. Only short cited excerpts go into committed research/outline files.

**Naming:** `[publication-symbol][year]-[title-slug].md` (e.g. `w91-kayoy-binili-sa-halaga.md`).

**Currently stored:**
| Symbol | Title | Why |
|--------|-------|-----|
| w91 | Isang Katumbas na Pantubos Para sa Lahat | Blg. 184 Sek. 3 — "bakit hindi anghel," katumbas na pantubos, ilustrasyon ng pabrika |
| w91 | "Kayo'y Binili sa Halaga" | Blg. 184 Sek. 3 — **the verbatim "legal na karapatan sa buhay"**, and why the value had to be presented in heaven |
| w90 | Ano ba ang Kabuluhan sa Iyo ng Kamatayan ni Jesus? | Blg. 184 Sek. 3 — the rights attached to the life Adam lost; why "binuhay bilang espiritu" matters |
| wcg09 | wcg Kabanata 9 (Sipra, Pua, Amram, Jokebed, Miriam) — "Alamin" references (g04 4/8, it "Komadrona", w03 11/1, ijwia artikulo 7) | CBS Sep 21-27, 2026 — fetched from wol.jw.org Tagalog |
| wcg05 | wcg Kabanata 5 (Abraham) — "Alamin" references (g 5/12, it "Abraham", ia 26, rr 20, g88 4/8) | CBS Aug 24-30, 2026 — the four Alamin research answers |
| cl07 | cl kab. 7 "Pagbibigay ng Proteksiyon" (¶13-20) | 10-min talk Oct 9 — "Lagi Ba Tayong Pinoprotektahan ni Jehova sa Pisikal?" |
| jr | jr kab. 15 "Hindi Magawang Manahimik ni Jeremias" (¶16) | 10-min talk Oct 9 |
| w06 | "'Alagaan Mo ang Punong Ubas na Ito'!" (w06 6/15) | Hiyas Oct 9 Tanong 1 (Jer 40:12) |
| w26.08 | "Labanan si Satanas—Magtiwala kay Jehova at kay Jesus" | Watchtower Oct 5–11 |
| wcg11 | wcg Kabanata 11 (Moises) — Alamin + Tingnan Din references + chapter text | CBS Oct 5-11 |
| w25.07 | Araling Artikulo 28 "Bakit Kailangan Nating Humingi ng Payo?" | 10-min talk Oct 16 — "Humingi Sila ng Payo, Pero Hindi Sila Sumunod" (¶14 + context) |
| wcg12 | wcg Kabanata 12 (Caleb) — Alamin + Tingnan Din references | CBS Oct 12-18 |
| w25.07 | "Natutuhan Mo Na Ba ang 'Sekreto Kung Paano Maging Kontento'?" (p. 20-25) | 10-min talk Oct 23 — "Tinutulungan Tayo ng Pag-asa Natin Para Maging Kontento" (¶2, 8-9, 13-14) |
| wcg13 | wcg Kabanata 13 (Josue) — Alamin + Tingnan Din references | CBS Oct 19-25 |
| it / w24.05 | it "Moab, Mga Moabita" (full) + "Patuloy Tayong Nangangaral Dahil sa Pag-ibig!" | 10-min talk Oct 30 "Matuwid at Maawaing Hukom si Jehova" |
| wcg14 | wcg Kabanata 14 (Rahab) — Alamin + Tingnan Din references | CBS Oct 26–Nov 1 |
| w26.08 | "Pahalagahan ang 'Pribilehiyong Gumawa ng Sagradong Paglilingkod'" (p. 20-25) | Watchtower Oct 26–Nov 1 |
| lff/wp20/bhs | lff aralin 31, wp20 Blg. 1 p. 12-13, bhs kab. 8 — "Ano ang Kaharian ng Diyos?" | Pahayag Nov 13 (apendise A #21) |
| it / w08 | it "Kapangahasan" (full) + w08 6/15 p. 7-11 "Mga Bagay na Dapat Nating Takasan" | 10-min talk Nov 6 "Tulungan ang Iba na Makinabang sa Awa ni Jehova" |
| it | it "Bitag" (full) | Hiyas Nov 6 Tanong 1 (Jer 50:24) |
| wcg15 | wcg Kabanata 15 (Noemi at Ruth) — Alamin + Tingnan Din references (ia 39 ¶23 tlb., ia 47 ¶17-18, w16.11 3, w23.03 14, w21.11 8-13, ijwis artikulo 12) | CBS Nov 2-8 |
| w26.09 | "Magtiwalang Poprotektahan Ka ni Jehova" (p. 2-7) | Watchtower Nov 2-8 |
| wcg16 | wcg Kabanata 16 (Barak at Debora) — Alamin + Tingnan Din references (w15 8/1 12-13, w86 6/1 31, w05 1/15 25, w17.04 28-32, w03 11/15 28-31) | CBS Nov 9-15 |
| w26.09 | "Kung Paano Magkakaroon ng 'Masunuring Puso'" (p. 8-13) | Watchtower Nov 9-15 |
| w07 | "Mga Tampok na Bahagi sa Aklat ng mga Panaghoy" (w07 6/1 p. 8-11; wol docid 2007402) | Hiyas Nov 20 Tanong 1 (Pan 2:1) |
| wcg17 | wcg Kabanata 17 (Jael) — Alamin + Tingnan Din references (w19.09 8-9 ¶3-6, it "Heber" Blg. 2, w08 10/15 14-15 ¶12-15, w15 8/1 15 ¶2, ijwbq artikulo 161) | CBS Nov 16-22 |
| w26.09 | "Pangangaral sa 'Lahat ng Wika ng mga Bansa'" (p. 14-19) | Watchtower Nov 16-22 |
| w24.01 / w21.08 / w11 | "Mahal na Mahal Ka ni Jehova" (p. 26-31; wol 2024245) + "Maghihintay Ka Ba kay Jehova?" (p. 8-13; wol 2021520) + w11 9/15 "Si Jehova ang Aking Bahagi" (p. 7-11; wol 2011682, ¶12: Jeremias "patuloy siyang naglingkod") | 10-min talk Nov 27 "Huwag Huminto sa Paglilingkod kay Jehova Kapag May Problema" |
| wcg18 | wcg Kabanata 18 (Gideon) — Alamin + Tingnan Din references (it "Sebada" ¶7, it "Sungay, Tambuli" ¶4, w04 10/15 16 ¶9-10, w05 4/15 32, w00 8/1 16-18 ¶11-15, ijwis artikulo 13) | CBS Nov 23-29 |
| w26.09 | "Ipinapakita ng Kaayusan sa Pagkasaserdote ang Pag-ibig ni Jehova" (p. 20-25) | Watchtower Nov 23-29 |
| wcg19 | wcg Kabanata 19 (Jepte at anak niyang babae) — Alamin + Tingnan Din references (it "Jepte", w17.04 4 ¶6, w16.04 5-9) | CBS Nov 30–Dec 6 |
| w26.09 | "Huwag Magpaimpluwensiya sa 'Espiritu ng Sanlibutan'" (p. 26-31) | Watchtower Nov 30–Dec 6 |
| w12.10.15 | "Anong Uri ng Espiritu ang Ipinakikita Mo?" (p. 12-16; wol 2012765) | Outline 11: pt14 Yunit 7 (B) ref, ¶4 "hangin" |
| w13.01.15 | "Huwag Hayaan ang Anuman na Mailayo Ka kay Jehova" (decoded from JW Library) | Outline 11: pt14 Yunit 7 (B) ref, ¶11-15 libangan |
| w22.11 / bt / w18.05 | "Tinutulungan Tayo ni Jehova na Magawa ang Ministeryo Natin" (wol 2022643) + bt kab. 17 "Siya ay 'Nangatuwiran sa Kanila Mula sa Kasulatan'" (wol 1102009060) + "Kung Bakit 'Patuloy Tayong Namumunga ng Marami'" (wol 2018403) | 10-min talk Dec 11 "Kung Bakit Hindi Tayo Natatakot Mangaral" |
| w94 | "Si Jehova ay Makatuwiran!" (w94 8/1, ¶14-15 on p. 13; wol 1994562) | Hiyas Dec 11 Tanong 1 (Ezek 4:12-15) |
| wcg20 | wcg Kabanata 20 (Samson) — Alamin + Tingnan Din references (w05 1/15 30-31, w04 10/15 15 ¶7-8, w05 3/15 28 ¶2, it "Samson" ¶10, ijwis artikulo 14, w23.09 2-7) | CBS Dec 7-13 |
| w26.10 | "Maging Mapagpasalamat—Bakit at Paano?" (p. 6-11; wol 2026601) | Watchtower Dec 7-13 |
| w04 / rr | w04 5/15 p. 4-7 "Mapasasaya Mo ang Diyos" + rr kab. 5 "“Tingnan Mo ang Masama at Kasuklam-suklam na mga Bagay na Ginagawa Nila”" (¶9 sa p. 54) | 10-min talk Dec 18 "Nalulungkot si Jehova sa mga Sumasamba sa Idolo" |
| rr | rr kab. 6 "“Dumating Na ang Kawakasan Mo”" (¶6 sa p. 63) | Hiyas Dec 18 Tanong 1 (Ezek 5:1, 2) |
| wcg21 | wcg Kabanata 21 (Samuel) — Alamin + Tingnan Din references (w92 11/1 8-9, ia kab. 7 p. 61-62 ¶9-13 + full chapter wol 1102013253, w02 12/15 8 ¶5-6, it "Eli, I" ¶5-7, ijwis artikulo 15) | CBS Dec 14-20 |
| w26.10 | "Pahalagahan ang Bahagi Mo sa mga Himala Ngayon" (p. 12-17; wol 2026602) | Watchtower Dec 14-20 |
| rr | rr kab. 6 (¶13-16, 19, talababa c; naka-store na) | 10-min talk Dec 25 "Darating ang Araw ni Jehova sa Itinakda Niyang Panahon" |
| w24.09 | "Liham na Makakatulong sa Atin na Makapagtiis Hanggang Wakas" (p. 8-13, ¶14; wol 2024561) | Hiyas Dec 25 Tanong 1 (Ezek 7:19) |
| wcg22 | wcg Kabanata 22 (Jonatan) — Alamin + Tingnan Din references (w95 2/1 31, w05 3/15 29, it "Micmas(h)" ¶4, it "Mepiboset" Blg. 2 ¶1, w21.01 20-25, Bible card 23). Lahat ng reference ng Seksiyon 2: wol `1102025997`; Seksiyon 3: `1102025996` | CBS Dec 21-27 |
| w26.10 | "Mga Tunay na Kaibigan—Tutulong sa Iyo na Manatiling Tapat" (p. 18-23; wol 2026604) | Watchtower Dec 21-27 |
| g93 / w99 / g89 / g99 / w93 / ip2 / w24.07 / w13 / w25.08 / w24.05 / w23.08 / w24.03 / mrt80 / wp26.1 / jw | Outline 162 references (g93 6/8 19-22, w99 10/15 3-7, g89 7/22 10-13, g99 12/8 3-12, w93 3/1 8-18, ip-2 kab. 21) + current-understanding articles (w13 7/15 alipin, w24.07 Isa 60:1 babae, w25.08, w24.05, w23.08, w24.03) + intro material (jw.org AI article, wp26 Blg. 1, cybercrime) | Blg. 162 (local only; research in its git-ignored folder) |
| bh19 / bhs19 / w02 / w06 / lff46 / lff47 | bh kab. 19 (wol 1102005149) + bhs kab. 19 (1102015159) + w02 4/1 "Bakit ba Magpapabautismo?" (2002243) + w06 4/1 "Pag-abot sa mga Kahilingan sa Kristiyanong Bautismo" (2006245) + lff aralin 46, 47 | Blg. 90 "Abutin ang Tunay na Buhay!" |

**Note:** `lmd apendise A` (used for 5/10-min talk assignments) is the sample-presentation topic list in the lmd book — each numbered item is a one-line theme + cited scriptures (not a paragraph). E.g., `#18. Inihula ni Jesus ang mga pangyayaring nakikita natin ngayon.—Mat. 24:3, 7, 8, 14; Luc. 21:10, 11.`
