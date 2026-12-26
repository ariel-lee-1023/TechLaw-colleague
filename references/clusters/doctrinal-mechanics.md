# Move 3 — doctrinal-mechanics diagnosis

**Sources**: Dan L. Burk & Mark A. Lemley, *The Patent Crisis and How the Courts Can Solve It* (2009); Mark A. Lemley & Eugene Volokh, “Law, Virtual Reality, and Augmented Reality” (2018). Daniel J. Solove & Paul M. Schwartz, *Privacy Law Fundamentals* (2017), and Patricia Aufderheide & Peter Jaszi, *Reclaiming Fair Use* (2nd ed., 2018).
**Coverage basis**: 44 source chapters/major sections | **Depth**: reference | **Budget**: 7,750 tokens (±10%)
**Load when**: novel facts strain an existing legal category; a technology-specific statute is proposed; a court must choose among analogies or rationales; platform liability, virtual conduct, consent, privacy, or patent tailoring is at issue. Map a privacy dispute or assess a specific reuse. The 2017 privacy taxonomy supplies no current authority.

## Mental model: find the joint before designing a new building

Start with the nearest existing doctrine. Break it into elements, rationales, administrability assumptions, and remedial consequences. Then identify the technical fact that changes one of those components. The central question is not whether the technology is unprecedented. It is whether the doctrine's **load-bearing rationale** still supports the same result.

Novel technology usually presents several plausible analogies. Compare what each makes legally relevant, where it fits, where it breaks, and what consequence follows. Prefer an existing **policy lever** when a standard permits fact-sensitive tailoring. New legislation is justified only after showing that the doctrinal toolkit lacks an adequate lever.

## I. General diagnostic method

### 1. Frame at the right level

Avoid “How should the law regulate VR/AI/software?” Identify actor, act, object, injury, jurisdiction, existing claim or defense, and requested remedy. Separate:

- conduct from representation of conduct;
- direct actor from intermediary;
- physical injury from dignitary, informational, economic, and experiential harm;
- factual impossibility from absence of intent;
- legal scope from practical enforceability;
- liability from remedy.

### 2. Decompose the doctrine

For each candidate rule, write:

`elements → underlying rationales → assumptions about the world → institutional competence → remedy`

An element may textually apply while its rationale does not; a rationale may survive while proof or remedy becomes impractical. State which problem exists. “The doctrine does not fit” is too coarse.

### 3. Identify the load-bearing rationale

A rule often rests on several stories. Determine which one actually explains the boundary at issue.

Example: virtual indecent exposure. If the rule principally responds to observers' unwilling exposure and resulting unease, immersive presence can preserve the rationale. If public nudity functions chiefly as a proxy for feared physical attack, a remote avatar weakens it. The same statutory words can produce different results depending on the rationale carrying the weight.

Use legislative text and history, precedent, protected interest, element structure, and remedial design. Do not invent a rationale solely to obtain the desired outcome.

### 4. Build an analogy matrix

For each candidate analogue, compare:

| Dimension | Questions |
| --- | --- |
| actor and control | Who initiated, designed, selected, transmitted, or could stop the event? |
| causal pathway | Does information persuade a person, directly control a device, alter perception, or make physical contact? |
| protected interest | bodily security, autonomy, reputation, property, privacy, speech, competition, or expectation? |
| user choice | informed opt-in, default exposure, ability to filter, ability to withdraw, coercion? |
| scale and persistence | one-to-one, public, replicated, searchable, recorded, or continuous? |
| territorial connection | where are actor, target, server, device, and effect? |
| institutional consequence | what duties, defenses, remedies, and error costs follow from classification? |

The **aeronautical chart versus Mushroom Encyclopedia** contrast illustrates causal pathway. Both are information. A defective chart is integrated into physical navigation and resembles a product “composed in large part of information”; an encyclopedia's erroneous mushroom description communicates ideas that a reader independently acts upon. The analogy turns on functional integration and causation, not the physicality of ink or headset.

### 5. Locate the factual switch

State the smallest fact that changes the result: haptic feedback rather than audiovisual display; default exposure rather than chosen content; platform creation rather than user content; technical indivisibility rather than cheap geofencing; a product containing one patent rather than thousands. A useful analysis tells the reader what additional fact to investigate.

### 6. Separate first exposure from future avoidance

Filtering can prevent repeat harm without erasing an initial intrusion. A user may be able to block an avatar after an encounter, just as a recipient can hang up an indecent call; that does not establish consent to the first event. Analyze defaults, notice, opt-in, speed of self-protection, and whether avoidance imposes the burden on the target.

### 7. Separate doctrinal availability from practical remedy

A claim may exist but be unusable because the offender is anonymous, foreign, judgment-proof, or costly to identify. Lemley and Volokh's **Bangladesh problem** captures cross-border enforcement for low-level virtual harms: jurisdiction and extradition may be theoretically imaginable but practically disproportionate. That gap explains pressure to regulate platforms or build technical self-protection; it does not itself establish intermediary liability.

## II. VR/AR legal map

### 1. Technology changes four legally relevant features

- **Distraction**: AR information competes with physical-world attention and can contribute to collision or injury.
- **Immersion**: VR can produce physiological and emotional effects more like presence than observation, while remaining mediated representation.
- **Image**: avatars separate displayed identity from physical appearance and permit alteration, impersonation, anonymity, and selective perception.
- **Data**: systems must capture motion, gaze, voice, surroundings, interaction, and inferred reaction; the environment is simultaneously an experience and a record controlled by private entities.

Never reason from “virtual” alone. Identify which feature changes the doctrinal analysis.

### 2. Street crimes: harm, self-protection, and sensescape

**Disturbing the peace** raises enforcement and choice questions. Users may technically block disruptive actors, but policing every unwanted stimulus through private filters can burden victims and normalize impunity. The strength of state interest depends on the harm, initial intrusion, available controls, and practical reach over the offender.

**Indecent exposure** sits on the speech/conduct fork. A nude avatar is visual expression like nudity on a screen and also an attempt to simulate bodily presence. Analyze statutory terms, communicative purpose, unwilling audience, immersion, and rationale. Do not let vividness answer the constitutional question.

**Virtual intrusion** challenges property-based categories. Entry into a virtual representation of a place is not automatically physical trespass, yet unauthorized access, circumvention, stalking, privacy invasion, or interference with a system can supply other doctrines. Identify the protected resource and access boundary.

**Strobe-light assault** shows why information/product labels are unstable. Visual output deliberately designed to trigger a seizure has a direct physiological pathway. Intent, knowledge of susceptibility, causation, attempt, and technical control matter more than calling the stimulus “speech.”

**Virtual groping and haptic assault** require separating audiovisual simulation from induced touch. Without haptics there may be no conventional bodily contact, but intentional infliction of emotional distress, harassment, threats, or platform rules may still address harm. With haptics, device-mediated bodily sensation strengthens battery and assault analogies; determine who caused the device to act and what consent covered.

**Extortion and threats** cannot be filtered away when they refer to real-world consequences. Technical avoidance is not a general answer to coercive communication.

**AR startling** creates physical-world risk: an intentionally placed dragon, obstruction, or false direction in a driver's visual field can cause a crash. Analyze intent, foreseeability, product design, user negligence, and causal integration with the physical task.

### 3. Diversity of sensescape

A **sensescape** is the perceptual environment a system presents to a user. Personal filtering can let different users inhabit different versions of a shared space and can support plural norms without one universal prohibition. Its legal promise depends on meaningful choice.

Test:

- Was the relevant environment or stimulus affirmatively selected or merely defaulted?
- Could the user understand the range of expected conduct?
- Could protection be configured before first exposure?
- Does personalization protect the target without falsely representing them to others?
- Are some harms—threats, fraud, real-world coordination, physical injury—unaffected by filtering?
- Does reliance on private controls exclude users who lack skill, information, disability access, or bargaining power?

Sensescape diversity can supplement law; it is not a universal substitute.

### 4. Consent and the magic circle

The **magic circle** describes the bounded play context in which participants accept acts that would be wrongful outside the game. Treat it as evidence of scoped consent, not immunity for anything labeled play.

Consent varies by environment, rules, role, identity, sensation, and time. Entering a combat game may authorize simulated attack under known mechanics; it does not necessarily authorize sexualized contact, undisclosed haptics, doxxing, theft of externally valuable assets, or harm after withdrawal. When play produces real financial, bodily, or reputational consequences, distinguish consent to game mechanics from consent to those consequences.

Impersonation can vitiate or alter consent when identity is material to the interaction. Ask what representation was false, whether the law treats that fact as material, who created it, and whether the participant reasonably relied.

### 5. Direct tort and criminal liability

Candidate causes include assault, battery, intentional infliction of emotional distress, negligence, fraud, defamation, privacy torts, trespass to systems, and specific harassment or cybercrime statutes. Map facts to elements; do not stack labels.

Practical barriers—identity, jurisdiction, proof, damages, and collection—may dominate. Digital records may improve proof while platform control over them creates discovery and privacy problems.

### 6. Operator liability

Pressure to sue identifiable, solvent operators arises when direct actors are unreachable. Keep theories distinct:

- **product/design defect**: the system itself creates unreasonable physical risk, defective warnings, or unsafe defaults;
- **negligent design or undertaking**: operator controls could foreseeably reduce harm, subject to burden and liberty costs;
- **negligent entrustment/supervision**: operator gives access or fails to respond despite relevant knowledge, where doctrine recognizes a duty;
- **vicarious or direct content liability**: depends on operator participation and intermediary-immunity rules;
- **contract**: terms may allocate risk but face assent, unconscionability, public-policy, and necessity limits.

Under the law discussed in the source, **47 U.S.C. § 230** generally limits claims that treat an interactive computer service as publisher or speaker of user-provided information. Do not state current scope without checking current law. Intellectual-property claims have distinct statutory treatment. Ask whether the operator materially created the actionable content, whether the duty is independent of publication, and what relief is sought.

Drafting operators into policing can reduce harm and also expand surveillance, censorship, data retention, and centralized control. Compare technical feasibility, false positives, privacy cost, and less restrictive design.

### 7. Avatars, display, and impersonation

Distinguish private perception from communication to others. A user's private replacement of another person's avatar may resemble private thought or possession. Sharing that representation can trigger defamation, false light, publicity, harassment, or trademark concerns. A user's adoption of another person's identity raises impersonation and source-confusion questions.

For each claim ask: publication to whom, assertion of fact, identifiability, commercial use, consent, parody, confusion, harm, and constitutional protection. The fact that the represented person cannot see the alteration does not mean no legally relevant display occurred.

### 8. Pervasive information capture

Immersive systems can record intimate behavioral and biometric signals: movement, gaze, voice, spatial maps, reactions, associations, and inferred traits. Analyze collection, inference, retention, secondary use, access, security, compelled disclosure, and deletion separately. Terms of use do not exhaust statutory, fiduciary, consumer-protection, employment, or constitutional questions.

### 9. Compulsory VR and privatization

Government-required immersive experiences can be powerful training and also compelled exposure or ideological intervention. Examine purpose, tailoring, bodily and psychological effects, speech and religious objections, alternatives, and evidence.

Most virtual streets will be privately governed. Operators can set speech rules without ordinary First Amendment constraints, subject to specific statutes and possible state constitutional doctrines. Concentration magnifies the consequence of private exclusion. Separate state-action doctrine from the normative question whether dominant environments should bear public-access, competition, due-process, or interoperability duties.

### 10. Order without much law

Private rules, filtering, reputation, technical architecture, and social norms may supply order when public enforcement is costly. Delay can be sensible while technology and norms evolve; premature rules may freeze design. But hands-off governance is itself a distribution of authority to operators and technically sophisticated users. Ask who writes defaults, who lacks exit, which harms remain external, and when experimentation becomes entrenched private government.

## III. Patent-system diagnosis

### 1. The crisis mechanism

Patents address a public-goods problem: invention can be costly to create and cheap to copy. Exclusive rights may encourage investment and disclosure. The same rights can impose search, licensing, litigation, and exclusion costs. The crisis emerges when high volume, uncertain boundaries, uneven examination, expensive litigation, and injunction leverage allow low-quality or obscure rights to tax productive activity.

Key mechanisms:

- **patent flood and overburdened PTO** — limited examination time and incomplete prior art increase error;
- **continuation/do-over dynamics** — applicants can persist and reshape claims while industries evolve;
- **litigation uncertainty** — validity, construction, infringement, damages, and injunction risk are costly to predict;
- **patent holdup** — a right discovered after investment can extract value created by switching costs or product integration rather than by the invention;
- **rational ignorance** — firms in dense patent fields may innovate first because clearance is infeasible, then bargain or litigate later.

Do not conclude that patents are uniformly harmful. Compare benefits and costs within the relevant innovation ecology.

### 2. Diversity of innovation

The unitary statute governs industries that differ along variables directly relevant to patent policy:

- R&D cost and time;
- firm size and financing;
- ease of copying and availability of secrecy, lead time, complementary assets, or regulation as alternative appropriation;
- spillovers and disclosure value;
- discrete versus cumulative innovation;
- number of patents per product;
- product lifecycle relative to patent term and litigation time;
- technical and market risk;
- role of portfolios, cross-licensing, standards, and interoperability.

Build an **industry profile** before selecting doctrine. The relevant category is not merely “software” or “biotech”; identify how these variables operate for the technology and business model at issue.

### 3. Industry-specific patent operation

Patent law is already heterogeneous in practice. Industries differ in propensity to patent, prosecution duration, prior-art sources, claim form, patent-to-product ratio, portfolio strategy, enforcement, and bargaining.

Chemical, pharmaceutical, and biotechnology products may rely on a smaller number of patents tied to expensive development and regulatory processes. Software, electronics, and semiconductors often involve cumulative design, short cycles, and products covered by many overlapping patents. These are tendencies to test, not permanent legal facts.

Intentionality is secondary. Even if courts describe decisions as fact-specific rather than industry-specific, repeated application of standards to recurring industry facts can systematically tailor outcomes. The professional question is whether the tailoring tracks relevant innovation variables and remains transparent and reviewable.

### 4. Competing patent theories as partial industry models

- **classic incentive theory**: exclusion permits inventors to recover investment where copying would otherwise undercut creation.
- **prospect theory**: an early, broad right allows one owner to coordinate development and prevent wasteful rivalry.
- **competitive innovation**: rivalry rather than monopoly drives firms to innovate; strong rights can suppress that pressure.
- **cumulative innovation**: later advances build on earlier ones, requiring a division of value and access between pioneers and improvers.
- **anticommons**: fragmented rights over complementary inputs create transaction and holdout barriers.
- **patent thickets**: overlapping rights around products create clearance, bargaining, and litigation costs.

The theories conflict when treated as universal accounts. Treat each as a model whose factual predicates fit some industries better than others. Ask whether invention is discrete or cumulative, centralized or distributed, capital-intensive or rapid and incremental, and whether coordination problems arise from too little control or too many rights.

## IV. Courts, Congress, and policy levers

### 1. Why not specialty statutes by default

Industry-specific legislation appears direct but invites boundary disputes, lobbying, rent-seeking, ossification, and **balkanization** of a nominally general system. Technological categories change faster than statutes and firms can characterize inventions strategically to enter favorable regimes. Broad legislative reform can also stall because industries need opposing prescriptions.

This does not mean courts are always superior. Congress should set distributional choices, create new institutions, or alter clear statutory commands. The narrower claim is that flexible standards often already authorize courts to respond to technology-specific facts without separate codes.

### 2. Rules, standards, and institutional competence

Standards permit contextual adjustment but can reduce notice and consistency. Courts see concrete disputes and can update incrementally; they also depend on party records, face technical complexity, and may generate path dependence. Use a lever only when its text and rationale support the adjustment. Explain the relevant fact so tailoring does not become unreviewable intuition.

### 3. Existing acquisition and validity levers

- **PHOSITA / level of ordinary skill in the art**: calibrates what knowledge and capability doctrine attributes to the field. It affects obviousness, enablement, and interpretation. Define education, experience, tools, collaboration, and pace; do not use “skilled artisan” as a conclusion.
- **nonobviousness**: tests whether the claimed advance exceeds what the field would have produced from prior art. Account for field predictability, motivations to combine, simultaneous invention, and secondary considerations without mechanically rewarding hindsight.
- **enablement**: calibrates how much teaching the patent must provide across claim scope. Unpredictable arts may require more examples and narrower claims; predictable arts may require less, but functional breadth can still outrun disclosure.
- **written description**: asks whether the application shows possession of the claimed invention, constraining later claims that capture developments not actually disclosed.
- **experimental use and statutory bars**: definitions can distinguish development practices and timing; avoid punishing necessary experimentation.
- **presumption of validity**: evidentiary weight can respond to whether the PTO considered the most relevant prior art, if doctrine permits.

### 4. Scope levers

- **claim construction and abstract ideas**: prevent claims from capturing a principle at a level untethered to a disclosed implementation, while avoiding categorical hostility to a field.
- **reasonable interchangeability and doctrine of equivalents**: calibrate whether substitutes count as equivalents in light of predictability and what a skilled person would understand.
- **element-by-element analysis**: prevents overall similarity from erasing claim limits.
- **pioneering patents**: scope may reflect the nature of the contribution, but “pioneer” requires evidence and cannot excuse disclosure limits.
- **reverse doctrine of equivalents**: conceptually limits literal coverage when an accused technology operates on a substantially different principle; its rarity makes it a cautious lever, not a routine escape.
- **patent misuse**: can police attempts to extend leverage beyond the patent's legitimate scope, subject to current statutory and doctrinal limits.

### 5. Remedy levers

- **injunction**: test irreparable harm, adequacy of damages, equities, and public interest; avoid allowing a small component patent to hold up an entire complex product merely because exclusion is the formal right.
- **reasonable royalty**: isolate the patented contribution from value created by standardization, switching costs, complementary features, and litigation leverage. Choose an appropriate royalty base and bargaining frame.
- **property versus liability rule**: exclusion and payment-only remedies create different bargaining positions. Select through governing doctrine, not a general preference for ownership.

Remedy tailoring can address holdup without denying validity. Keep the liability finding, scope determination, and remedy analysis distinct.

### 6. A choice of levers, even at similar development cost

**Burk & Lemley, chs. 9–12.** A micro lever can vary with individual facts across industries. A macro lever addresses a recurring feature of a class of technologies. The following prescriptions belong to the authors’ reform program. Their use in a case requires separate authority.

**Biotechnology** (ch. 11, pp. 147–155). Separate the skill imputed to a person comparing the prior art for obviousness from the skill needed to carry out what the application teaches. These standards perform different jobs. Uncertainty in development and regulatory approval alone gives no reason to demand more disclosure of a readily reproducible invention. Extending equivalents too far can also obstruct substantial follow-on advances. A highly capable reader can supply missing implementation details yet also find the advance routine. For a field with expensive, uncertain commercialization and crowding around promising targets, simply making patents easier to obtain can create many narrow claims on marginal advances. A higher inventive threshold paired with broader protection for substantial advances can instead yield fewer, more valuable rights. Potential levers include calibrating written description, enablement and equivalents while screening speculative upstream claims for utility. Evidence of informal nonenforcement can mask an anticommons that emerges if owners change strategy.

**Software** (ch. 12, pp. 156–162). Incremental advances may reflect real ingenuity. Ground ordinary skill in actual practice while tying claim breadth to what was taught. Stronger disclosure and limits on equivalents can restrain functional overclaiming. Where improvement requires intermediate copies, the proposed reverse-engineering protection addresses a distinctive obstacle. It is a proposal for a defense, separate from whether a copyright exception applies. For a small component, denial of an injunction can fail to relieve holdup if an inflated royalty recreates the same leverage. Apportionment and equitable discretion work together.

**Semiconductors** (pp. 162–165). Capital intensity resembles biotechnology. Many overlapping component rights reverse the case for broad protection. A lower obviousness hurdle could support financing only alongside narrow scope, design-around opportunities and ways to clear blocking rights. Standards bodies, pools and cross-licenses may reduce holdouts. Whether participants are clearing complements or combining competing alternatives changes the economic case.

**The disagreement over prospects.** The biotech prescription gives real weight to coordination after invention. In the economic critique, broader control can intensify the race for first position and suppress rival development paths. The decisive facts include who can finance development, how many independent paths remain viable and whether fragmented permissions actually obstruct them. Compare Landes & Posner, ch. 11, pp. 319–320 and ch. 14, pp. 382–384.

## V. Privacy issue map · Solove & Schwartz, 2017

**Historical taxonomy only.** Chapters 1–2 distinguish developments in the survey year from the underlying branches of law. Even chapter 13 discusses GDPR application as prospective and describes Privacy Shield in its historical setting. The 2017 edition cannot establish a present transfer mechanism, duty, deadline, private action or remedy. For each plausible branch verify the operative text, jurisdiction, time, actor, data, act, exception, enforcement route and relief.

| Setting | Distinction that changes the research path |
| --- | --- |
| Media, ch. 3 | Intrusion concerns obtaining information. Publication of private facts, false light and appropriation raise different questions about dissemination, impression and use of identity. Test speech protections separately. |
| State access, chs. 4–5, 7 | Separate domestic investigation from foreign intelligence and public-records access. Distinguish a constitutional search, interception, stored material and dialing or routing data. A disclosure request raises exemptions distinct from obligations governing an agency’s own record system. |
| Health, ch. 6 | Identify the covered entity or business associate, the information and the relationship. Health content alone leaves coverage open. Separate confidentiality, legally compelled disclosures, warning duties, breach response and state protections. Regulatory enforcement does not itself give a patient a private claim. |
| Financial and consumer data, chs. 8–9 | Distinguish the role of a consumer reporting agency furnishing a consumer report from the status of a financial institution. For FTC theories, compare a material misleading practice with substantial injury that a consumer cannot reasonably avoid and that countervailing benefits do not outweigh. The two can overlap. |
| Education and work, chs. 11–12 | Identify who maintains a record and why. Treatment and law-enforcement records can raise different coverage questions from ordinary education records. Distinguish public from private employers, then test monitoring, consent and protections for collective activity separately. |
| International flows, ch. 13 | Distinguish general information principles, territorial coverage and a legal basis for transfer. A country list or an old adequacy or contractual mechanism cannot establish a present route. |

**Enforcement and preemption matrices** (ch. 9, pp. 185–192). Test private standing and a statutory cause of action separately. Identify the authorized enforcer, monetary or equitable relief, fee provisions, possible criminal exposure and the reach of any preemption clause. Federal coverage alone cannot resolve overlapping state protections.

**Breach chart** (ch. 10, pp. 205–207). Keep safeguards and notice apart. Compare access, acquisition, misuse and risk of harm as possible triggers. A threshold for notice differs from an exception based on an assessment of harm. Check required consultations, then distinguish notices to people, data owners, regulators and reporting agencies. The chart’s private-action column is independent of the recipient column. Rebuild the affected jurisdictions’ rows from current primary sources before relying on any of them.

## VI. Copyright practice · Aufderheide & Jaszi, 2nd ed.

**Fair use in the US.** A clearance custom can reflect fear and intermediary demands. The availability of a license and the absence of challenges to similar uses each leave the justification unresolved. Separate rights already held or licensed and applicable contract restrictions from the fair-use inquiry. Fair dealing elsewhere may restrict eligible purposes. (Chs. 1–5, 10–11 and appendix C.)

1. Describe the source’s purpose and what this use actually does. Criticism, illustration, incidental capture and historical evidence can do different work. A change of medium or a gesture of credit by itself does little to explain a new purpose.
2. Justify how much the purpose requires, including the importance of what was taken. Proportionality is relative to that use and the practices of the field. A short excerpt can supply the main attraction. A longer use can be necessary to make a point.
3. Test the explanation against purpose and character, the nature of the source, amount and substantiality, and effects on markets for the work and derivatives. Distinguish the practical two-question heuristic from the analysis of all four factors. A community code supplies reasons and limits grounded in practice. It creates no safe harbor. (Chs. 6–10, especially pp. 91–92, 165–166.)

**Documentary limits** (appendix B, pp. 188–195). Incidental material should be integral to the recorded scene, credited and undirected. Editing to the beat of captured music or carrying it over a cut can turn environmental sound into a substitute soundtrack. For indispensable historical illustration, the statement separately considers suitable substitutes, licensing availability on reasonable terms, necessity and disproportionate reliance on one source. Those conditions belong to that category. They do not impose a universal duty to ask first.

The practical account allows a different critical or illustrative purpose to matter beyond parody, including some satire. The narrower economic case asks why this particular target had to be borrowed and whether amusement substitutes for the original. Identify what each account treats as the cost of insisting on permission. Both are analytical aids. Verify the governing law for the specific use. (Ch. 10 and Landes & Posner, ch. 6.)

## VII. Decision rules

- When a novel artifact carries information into physical action, compare its causal integration with a chart and with an encyclopedia.
- When immersive conduct is vivid, identify whether the claimed harm is bodily, experiential, dignitary, informational, economic, or reputational before classifying it.
- When filtering is offered as the answer, test default settings, first exposure, informed choice, unequal burden, and harms filtering cannot prevent.
- When game participation is called consent, define the magic circle's scope, rules, identity conditions, exit, and real-world spillovers.
- When a direct wrongdoer is hard to reach, do not leap to platform liability; map duty, control, knowledge, immunity, privacy, speech, and design alternatives.
- When digital identity is altered, separate private perception, publication, impersonation, commercial use, and source confusion.
- When a patent dispute is framed as industry-specific, replace the label with an innovation profile.
- When patent theories conflict, test their factual predicates rather than selecting one as universally correct.
- When a general standard contains a policy lever, tailor transparently through the relevant fact and limiting principle before seeking a specialty statute.
- When holdup drives concern, keep validity, scope, injunction, royalty base, and apportionment analytically separate.
- When current law matters, verify statutes and precedent; these sources supply analytical structure, not a 2026 authority update.
