# Red team 1: Bible text and quotation fidelity — Blg. 162 draft v1

Script: `talks/30min/162-kaligtasan-mula-sa-isang-sanlibutan-ng-kadiliman/index.md` (line numbers below = index.md).

**What passed.** I checked all 7 `!!! quote` blocks and 55 bold Bible fragments against `bible-texts.md`, word by word, programmatically. Every one matches. The only differences are sentence-initial capitals ("Makapal", l.105; "araw" vs the printed poetic-line "Araw", l.124) and the full stops covered in item 11.
- Read cues match their block titles.
- Every verse quoted or read is cited in the outline. No off-outline text is read.
- The "referensya natin" quotes match `reference/articles/` exactly:
  - g99 p.12 (l.57)
  - w93 ¶10 (l.67)
  - ip-2 ¶5 1919 (l.149)
  - ip-2 fn e, 1918 under 4,000 (l.175)
  - g93 Model T to the moon, paraphrased (l.41)
- The w24.07 material at l.147 is correctly in italics as "isa sa mga publikasyon natin".
- 2 Tim 3 uses NWT wording, not g99's old-edition wording. Good.

---

## MUST-FIX

**1. Genesis 3 retelling contradicts Gen 3:7.** (l.94)
- Current: "Pero ano ang nangyari? Hindi nabuksan ang mata nila. Nabulag sila."
- Problem: NWT Gen 3:7 says the opposite. I cropped p. 47, left column: "Pagkatapos, nabuksan ang mga mata nila at nakita nilang hubad sila." Anyone with the Bible open at Gen 3 (they are already at v. 4, 5) will see the contradiction. Gen 3:7 is not in the outline, so don't read or quote it. Fix the claim instead.
- Replacement: "Pero ano ang nangyari? Nabuksan nga ang mata nila, pero ang nakita nila ay ang sarili nilang kahihiyan. Ang ipinangakong "liwanag" ay nauwi sa takot, kahihiyan, at kamatayan. Huwad na liwanag pala."

## SHOULD-FIX

**2. 2 Corinto 4:4 widened from "unbelievers" to "people".** (l.96)
- Current: "Sabi ng 2 Corinto 4:4, ang isip ng mga tao ay **"binulag ng diyos ng sistemang ito para hindi makatagos ang liwanag."**"
- Problem: the verse (bible-texts.md l.60) says "ang mga di-sumasampalataya, na ang isip ay binulag…". The lead-in changes who is blinded.
- Replacement: "Sabi ng 2 Corinto 4:4, ang isip ng mga di-sumasampalataya ay **"binulag ng diyos ng sistemang ito para hindi makatagos ang liwanag."**"

**3. Unsourced w24.07 line right before "sabi ng referensya natin", and it contradicts that reference.** (l.149)
- Current: "Matagal na nasa espirituwal na kadiliman ang mga pinahiran, mula nang kumalat ang apostasya. Pero sabi ng referensya natin: "noong 1919, …""
- Problem: the first sentence comes from w24.07 p. 30-31, which is not an outline reference. As written it sounds like ip-2. But ip-2 ¶5, the very paragraph being quoted (`reference/articles/ip2-…` l.39), says "Sa loob ng maikling panahon sa pagsisimula ng mga taon ng 1900…". An elder following ip-2 would see "matagal… mula nang kumalat ang apostasya" presented as the reference's view. This breaks the italic rule (feedback_real-experiences-italic) and the red-team rule against unsourced lines placed right before "sabi ng referensya".
- Replacement: move the sentence into the italic block at l.147, or italicize it on its own: "_Ayon sa isa sa mga publikasyon natin, matagal na nasa espirituwal na kadiliman ang mga pinahiran, mula nang kumalat ang apostasya._ Pero sabi ng referensya natin: "noong 1919, …""

**4. What the script credits to the book of Job.** (l.107)
- Current: "Gaya ng makikita natin sa aklat ng Job, gusto niyang ilayo ang lahat kay Jehova at sa katotohanan. Sinisiraan niya ang pangalan ni Jehova, at sinasabi niyang hindi kailangan ng tao ang pamamahala ng Diyos."
- Problem: in Job 1-2, Satan questions the motive and integrity of God's servants ("Walang dahilan ba…", Job 1:9-11; 2:4, 5). The claim that humans don't need God's rule is the Eden challenge, not something Satan says in Job. "Gaya ng makikita natin sa aklat ng Job" puts words in Satan's mouth that Job doesn't record.
- Replacement: "Gaya ng makikita natin sa aklat ng Job, gusto niyang ilayo ang lahat kay Jehova at sa katotohanan. Sinasabi niyang naglilingkod lang ang tao sa Diyos dahil sa pansariling pakinabang. At mula pa sa Eden, sinisiraan niya ang pangalan ni Jehova at pinalalabas na hindi kailangan ng tao ang pamamahala ng Diyos."

**5. Zefanias reading skips v. 16-17, although the outline says to read 14-18.** (l.117-122)
- Current: the cue and block are "Zefanias 1:14, 15, 18", with "… " between v.15 and v.18.
- Problem: outline l.75 says "[Basahin at ipaliwanag sa maikli ang Zefanias 1:14-18]". The ellipsis doesn't distort the meaning, but it changes the outline's reading. It also drops v.17, "At lalakad sila na parang bulag", which fits the talk's blindness thread (2Co 4:4, 1Ju 2:11) exactly.
- Replacement (preferred): read all of 1:14-18. Use the cue `*[Basahin ang Zefanias 1:14-18]*`, the title `!!! quote "Zefanias 1:14-18"`, and the full text from bible-texts.md l.140 without the ellipsis. Change the intro to "Buksan po natin ang Zefanias kabanata 1, bersikulo 14 hanggang 18." Then add one line after the reading: "Pansinin ang bersikulo 17: **"lalakad sila na parang bulag."**" If time forbids, keep 14, 15, 18, but confirm the cut with Jayr.

**6. Return to Isaias 60 uses "Buksan… ulit" instead of "Balikan po natin".** (l.140)
- Current: "Buksan po natin ulit ang Isaias 60, at basahin natin ang bersikulo 1 at 2. Pansinin kung kanino sumisikat ang liwanag."
- Problem: CLAUDE.md and runbooks/talks.md l.184 require "Balikan po natin ang [Book] X:X, pansinin naman ang…" for a returning text.
- Replacement: "Balikan po natin ang Isaias kabanata 60, at basahin natin ngayon ang bersikulo 1 at 2. Pansinin naman kung kanino sumisikat ang liwanag."

**7. Third return to Isaias 60: wrong formula, no "po", nothing to look for.** (l.168)
- Current: "At tingnan po ninyo ang resulta. Buksan natin ang Isaias 60, bersikulo 22."
- Problem: same rule as item 6. It also gives the audience nothing to look for, which the runbook asks for before every reading.
- Replacement: "At tingnan po ninyo ang resulta. Balikan po natin ang Isaias kabanata 60, bersikulo 22. Pansinin naman kung gaano kalaki ang paglago, at kung sino ang gumagawa nito."

**8. Modern facts placed inside the "Base sa referensya natin" paragraph.** (l.41)
- Current: "Base sa referensya natin, sa loob lang ng isang henerasyon, … lumalakad sa buwan. Mas sensitibo … At tuloy-tuloy pa ang pagsasaliksik … Halimbawa, noong 2024, ang Nobel Prize … At noong 2025, … International Mathematical Olympiad…"
- Problem: the paragraph flows on from "Base sa referensya natin", so the 2024 Nobel and 2025 IMO facts sound sourced from a 1993 Awake!. They come from intro-facts.md (nobelprize.org, deepmind.google). This is the same red-team rule as item 3.
- Replacement: end the reference sentence, then start a new paragraph for the modern facts: "…lumalakad sa buwan." [new paragraph] "Mas sensitibo na rin ang mga tao ngayon sa karapatang pantao. At tuloy-tuloy pa ang pagsasaliksik sa medisina, agrikultura, siyensiya at teknolohiya. Sa panahon natin, halimbawa, noong 2024, …"

**9. Metaphor framed as the Bible's own answer.** (l.90)
- Current: "Ang sagot ng Bibliya: may nagpatay ng ilaw."
- Problem: the Bible has no "pinatay ang ilaw" statement. The colon makes the image sound like scripture.
- Replacement: "Ayon sa Bibliya, may nasa likod nito. Sa madaling salita, may nagpatay ng ilaw."

**10. Publisher figure for 2025 has no source in the research files.** (l.175)
- Current: "Pero noong 2025, umabot sa mahigit 9 na milyon ang mga mamamahayag sa buong mundo."
- Problem: the figure is not in sources.md or intro-facts.md. It sits right after a "Base sa referensya natin" sentence (1918), so it borrows that authority.
- Replacement: verify against the 2025 Service Year Report on jw.org (peak publishers) and record it in intro-facts.md. Then say, for example: "Pero sa nakaraang taon ng paglilingkod, mahigit [exact figure] ang mga mamamahayag sa buong mundo."

## NICE

**11. Full stops added inside fragment quotes where the verse continues.**
- Lines and fragments:
  - l.63 "…maibigin sa Diyos." (verse has ",")
  - l.71 "…mga ideya." (continues)
  - l.80 "Nasa dilim ang isip nila." (continues "at malayo…")
  - l.115 "…poot ng Diyos." (continues "dahil sa gayong mga bagay")
  - l.124 "…pilak o ginto." (continues)
  - l.149 "…para sa mga matuwid." (verse has ",")
  - l.164 "…lumalapit sa liwanag." (continues)
  - l.201 "…lupain mo." (continues "O ang pagkawasak")
  - l.211 "…walang-hanggang liwanag." (verse has ",")
- Problem: invisible when spoken, but the published page shows them as complete verses.
- Replacement: put the full stop outside the closing quote, e.g. `**"Nasa dilim ang isip nila"**.`

**12. Isaias 60:2a transition.** (l.98)
- Current: "Buksan po natin ang Isaias 60, bersikulo 2."
- Problem: the required formula is "[Book] kabanata X, bersikulo Y", and only 2a is read.
- Replacement: "Buksan po natin ang Isaias kabanata 60, unang bahagi ng bersikulo 2."

**13. Exodo 9:16 framing.** (l.109)
- Current: "Gaya ng sinabi niya kay Paraon sa Exodo 9:16, ginagawa niya ito **"para maipahayag ang pangalan ko sa buong lupa."**"
- Problem: "ginagawa niya ito" makes it sound as if the verse is about the present permission of time. The verse is about keeping Pharaoh alive ("Pero pinanatili kitang buháy sa dahilang ito"). The application is fine; label it as one.
- Replacement: "Gaya ng ginawa niya kay Paraon. Sabi niya sa Exodo 9:16, pinanatili niyang buháy si Paraon **"para maipahayag ang pangalan ko sa buong lupa."** Ganiyan din ngayon."

**14. Juan 17:3 cut drops Jesus.** (l.203)
- Current: "…kailangan nilang makilala ka, ang tanging tunay na Diyos."
- Problem: the verse continues "at ang isinugo mo, si Jesu-Kristo." The cut doesn't reverse the meaning, but it removes half of the condition the verse states.
- Replacement: quote the full verse from bible-texts.md l.255: "**"Para magkaroon sila ng buhay na walang hanggan, kailangan nilang makilala ka, ang tanging tunay na Diyos, at ang isinugo mo, si Jesu-Kristo."**"

**15. Colosas 2:8 lead-in.** (l.71)
- Current: "Ang sabi ng Colosas 2:8, may mga taong nabibihag ng **"mapanlinlang at walang-saysay na mga ideya."**"
- Problem: the verse is a warning ("Maging mapagbantay kayo para walang bumihag sa inyo…"), not a statement that some people are captured.
- Replacement: "Kaya nagbababala ang Colosas 2:8 na huwag tayong mabihag ng **"mapanlinlang at walang-saysay na mga ideya"**."

**16. Small ellipsis in Isaias 60:22.** (l.175)
- Current: **"Ako mismo... ang magpapabilis nito."**
- Problem: the ellipsis only removes ", si Jehova,". Quoting it in full is cleaner and stronger when spoken.
- Replacement: **"Ako mismo, si Jehova, ang magpapabilis nito"**.
