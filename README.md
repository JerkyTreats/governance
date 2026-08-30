# Governance

Research notes on professional governance for AI research and engineering.

**Status:** initial synthesis  
**Date:** 2026-08-30

## Thesis

A "Hippocratic Oath for AI researchers" is not, by itself, an AI-governance system. It is best understood as the constitutional layer of a professional regime that does not yet fully exist.

The evidence points to a recurring distinction between:

1. **Moral commitments** — what obligations practitioners accept by virtue of building consequential AI.
2. **Professional duties** — concrete obligations derived from those principles.
3. **Operational controls** — evidence, review, release gates, monitoring, and audit mechanisms that make those duties observable.
4. **Institutional duties** — reciprocal obligations imposed on employers, laboratories, universities, funders, and deployers.
5. **Enforcement and remedy** — independent investigation, adjudication, sanctions, and rights held by affected parties.

The useful form of the medical analogy is therefore not "researchers should swear an oath." Medicine functions because an oath sits inside a broader system of education, licensing, fiduciary duties, institutional credentialing, documentation, peer review, professional discipline, regulation, and liability.

AI has fragments of that system but no unified equivalent.

---

## 1. What an AI oath actually does

The Oxford Oath for AI Practitioners is a voluntary professional commitment oriented around themes including:

- human dignity and agency;
- truthfulness and integrity;
- humility and restraint;
- governability and human judgment;
- justice and the common good;
- environmental responsibility;
- creativity and dignified work.

Its function is normative. It attempts to answer:

> What obligations should someone accept because they choose to build AI?

That is different from asking what is legal, what an employer permits, or what maximizes system performance.

This is the strongest part of the Hippocratic analogy. A mature profession can impose duties on a practitioner that exist independently of the immediate interests of the organization paying that practitioner.

The oath itself, however, is not a licence, regulatory instrument, disciplinary code, or adjudication system.

---

## 2. Moral architecture

The oath combines several ethical traditions rather than adopting a single decision theory.

| Commitment | Ethical structure | Practical consequence | Gap |
| --- | --- | --- | --- |
| Humility, restraint, integrity | Virtue ethics | Practitioner character and judgment matter | No objective test for humility or restraint |
| Dignity, honesty, truthfulness | Duty/rights ethics | Some conduct can remain impermissible despite aggregate benefit | Conflicts with secrecy, security, privacy, or dual use remain unresolved |
| Common good, justice, peace, environment | Consequential/public-good ethics | Externalities and affected populations must be considered | No agreed method for aggregating or distributing harms and benefits |
| Human judgment and governability | Agency-oriented ethics | Systems should remain attributable, contestable, auditable, and interruptible | "Proper human judgment" and "governable" are underspecified |
| Public commitment and conscience | Professional ethics | Ethical refusal and escalation can become part of professional identity | No corresponding protection against retaliation |

### Human moral priority

The Oxford companion material explicitly gives natural human persons moral priority over AI systems and rejects the idea that intelligence alone establishes equivalent moral standing.

Operational consequences include:

- responsibility cannot simply be transferred to a model by calling it autonomous;
- human dignity and agency remain primary design constraints;
- anthropomorphic systems require scrutiny where they can create deception, dependency, or misplaced trust.

A remaining gap is future moral patienthood: the framework does not specify what evidence, if any, could establish that an artificial system warrants independent moral consideration.

### Technology as a formative force

The framework also treats AI as more than a tool whose effects end at task completion. AI systems can reshape:

- attention and cognition;
- epistemic environments;
- institutional decision authority;
- labour and skill formation;
- dependency on automated systems;
- energy, water, material, and infrastructure use.

This implies that accuracy and capability evaluations alone are insufficient for governance.

### Unresolved value conflicts

The oath does not provide precedence rules for recurring conflicts such as:

- truthfulness vs. confidentiality or security;
- open science vs. dual-use risk;
- productivity vs. dignified work;
- capability gains vs. environmental cost;
- automation benefits vs. human agency;
- national-security objectives vs. peace;
- individual autonomy vs. collective welfare;
- global principles vs. political and cultural pluralism;
- immediate benefit vs. low-probability irreversible harm.

Two practitioners can therefore accept the same principles and reach opposing decisions while both claiming compliance.

---

## 3. The central accountability problem

Modern AI is predominantly produced by organizations, while an oath binds individuals.

A researcher may identify a material risk while lacking authority over:

- training;
- publication;
- productization;
- deployment;
- access policy;
- customer selection;
- monitoring;
- commercialization;
- continued operation after an incident.

This creates an asymmetry:

```text
individual moral responsibility != individual decision authority
```

Without institutional obligations, an oath can shift responsibility downward: the practitioner becomes morally accountable for decisions whose incentives and authority reside elsewhere.

A complete regime therefore requires reciprocal commitments.

**Practitioner:**

> I will not knowingly violate these professional duties.

**Institution:**

> We will provide the authority, evidence, review mechanisms, resources, and protections necessary for practitioners to satisfy those duties.

This institutional compact is currently missing from most oath proposals.

---

## 4. Translation: principle -> duty -> evidence -> decision

Broad values such as dignity, justice, restraint, or the common good are suitable as constitutional principles. They are poor direct grounds for punishment because they are not sufficiently determinate.

Governance therefore requires intermediate layers:

```text
Principle
    -> Duty
        -> Required evidence
            -> Decision rule
                -> Enforcement
```

### Example: truthfulness

**Principle:** truthfulness.

**Duty:** disclose material limitations and do not knowingly misrepresent evaluation results.

**Evidence:** evaluation reports, experimental records, uncertainty estimates, known-failure documentation.

**Decision rule:** release claims cannot materially exceed what recorded evidence supports.

**Enforcement:** falsification or intentional concealment becomes investigable conduct.

### Example: governability

```text
Governability
    -> named accountable owner
    -> monitoring + incident response + rollback/shutdown mechanism
    -> deployment cannot proceed without those controls
```

### Example: data rights

```text
Respect for persons
    -> provenance / authorization duties
    -> auditable dataset records
    -> training cannot proceed when mandatory provenance requirements fail
```

Machines can enforce predicates. Institutions must adjudicate judgment.

---

## 5. Strengths of an oath-based constitutional layer

### Broad normative coverage

The Oxford formulation spans areas that are frequently separated into different governance programs:

- research integrity;
- human agency;
- justice;
- labour;
- environmental effects;
- professional character;
- system governability;
- institutional and social consequences.

This resists reducing "responsible AI" to accuracy, bias metrics, or minimum legal compliance.

### Technology independence

A short constitutional layer can remain comparatively stable while subordinate technical standards change.

### Professional identity

A shared public commitment can provide a vocabulary for:

- professional education;
- ethical objection;
- refusal and escalation;
- expectations exceeding minimum legal compliance;
- interpretation of more detailed rules.

### Judgment under uncertainty

Humility and restraint acknowledge that not every governance question can be reduced to a risk score or benchmark.

---

## 6. Weaknesses and gaps

### Indeterminate concepts

Terms such as these lack operational definitions:

- appropriate truthfulness;
- worthy motivations;
- proper human judgment;
- common good;
- restraint;
- dignified work;
- integrity of the oath.

They can guide interpretation but should not directly define sanctionable offences.

### Undefined professional boundary

No general consensus establishes who counts as an "AI practitioner":

- researchers;
- ML engineers;
- data workers;
- product managers;
- executives;
- deployers;
- procurement staff;
- investors;
- infrastructure providers;
- downstream integrators.

Responsibility also has no agreed terminal point: publication, model release, deployment, decommissioning, or some continuing duty.

### Missing evidence obligations

An oath alone generally does not require production of:

- risk or impact assessments;
- data-provenance records;
- consent or legal-basis records;
- model/system documentation;
- safety evaluations;
- fairness/accessibility analysis;
- environmental measurements;
- release decisions;
- monitoring plans;
- incident reports.

### Missing institutional counterparty

Typical oath proposals do not require organizations to provide:

- independent review;
- time and resources for safety work;
- protected refusal;
- whistleblower protection;
- stop-work authority;
- record preservation;
- external reporting;
- remediation for affected parties.

### Missing process

There is usually no:

- complaint mechanism;
- investigatory authority;
- evidentiary standard;
- conflict-of-interest rule;
- hearing;
- appeal;
- sanction ladder;
- affected-party remedy.

---

## 7. What should be enforceable

The oath itself should not be the offence definition.

There is a material distinction between **ethical disagreement** and **professional misconduct**.

It is difficult to justify professional sanctions because an adjudicator concludes that a practitioner insufficiently advanced the "common good." The concept is too indeterminate.

Enforcement becomes more defensible when principles are translated into observable conduct, for example:

- fabrication or falsification of research;
- knowingly concealing a material safety result;
- materially misrepresenting system capability or limitations;
- bypassing mandatory review;
- using data without required authorization;
- releasing despite a defined failed safety threshold;
- failing to report a defined serious incident;
- destroying required records;
- retaliating against protected safety escalation;
- knowingly defeating required monitoring or rollback controls.

The intended relation is:

```text
Oath -> Code -> Control standard -> Evidence -> Adjudication
```

---

## 8. Existing legal and institutional grounding

No single existing framework supplies a universal AI profession, but several mechanisms already implement parts of the architecture.

### European Union: AI Act

The EU AI Act creates legally defined duties for specific actors such as providers and deployers, with regulatory investigation, corrective measures, restrictions, and financial penalties. Its staged implementation demonstrates statutory AI governance, but it regulates roles and conduct rather than creating a universal licensed profession of AI researcher.

### Canada: proposed AIDA did not become law

The proposed Artificial Intelligence and Data Act was part of Bill C-27. The 44th Parliament ended before the bill completed the legislative process, so AIDA did not become Canadian federal law.

### Canada: federal automated decision systems

The federal Directive on Automated Decision-Making and Algorithmic Impact Assessment provide a realized deployment-oriented governance harness for covered federal administrative systems.

The model includes:

- structured impact assessment;
- risk classification;
- prescribed mitigations;
- public-facing accountability requirements.

This attaches governance obligations to deployment rather than to a researcher's personal oath.

### Canada: human-participant research

The Tri-Council Policy Statement and Research Ethics Board system provide a mature governance structure for covered research involving human participants, their data, or biological materials.

Relevant mechanisms include:

- prior review;
- consent;
- risk/benefit analysis;
- privacy requirements;
- conflict-of-interest review;
- fairness considerations;
- continuing oversight.

Its scope is narrower than general AI governance. Population-level downstream harms or purely computational research can fall outside the human-subject model.

### British Columbia: regulated engineering

Engineers and Geoscientists BC has stated that professional responsibility continues when AI is used in professional engineering work. Existing duties concerning competence, checking, supervision, records, and independent review continue to apply.

This demonstrates one legal path: AI duties can be incorporated into an existing regulated profession without first creating a universal AI licence.

### ISO/IEC 42001 and 42006

ISO/IEC 42001 specifies an organizational AI management system. ISO/IEC 42006 specifies requirements for bodies auditing and certifying such systems.

These provide process assurance. Certification does not logically establish that every resulting system is safe, just, accurate, or morally acceptable.

### NIST AI Risk Management Framework

The NIST AI RMF provides a voluntary governance structure organized around Govern, Map, Measure, and Manage. It is a practical risk-management framework, not a professional disciplinary system.

### Publication governance

Major research venues increasingly require responsible-research disclosures, checklists, or ethics review. These mechanisms can gate publication, but they do not prevent research or deployment outside participating venues.

### Professional associations

Organizations such as ACM have ethics codes and enforcement procedures affecting membership and association privileges. They do not generally possess a legal monopoly on AI practice.

---

## 9. Enforcement harnesses

### Realized

| Harness | Mechanism | Limitation |
| --- | --- | --- |
| Public oath | Identity, reputation, public commitment | No investigation or sanction by itself |
| Professional-association discipline | Complaints and association sanctions | Usually cannot prevent nonmembers from practising |
| Publication gate | Checklists, ethics review, rejection/retraction | Researchers can publish or release elsewhere |
| REB/IRB review | Prior approval, consent, privacy, risk/benefit review | Limited to covered research |
| Existing professional regulation | Competence, supervision, records, licence discipline | Applies only to regulated practitioners/work |
| Organizational risk frameworks | Governance, mapping, measurement, management | Frequently voluntary or internally controlled |
| Management-system certification | External process audit | Process conformity is not outcome safety |
| Mandatory impact assessment | Risk classification and required mitigations | Jurisdiction and deployment scope are limited |
| Statutory regulation | Investigation, orders, penalties | Role- and jurisdiction-specific |

### Partially realized: release gates

Organizations can condition release on passing:

- capability evaluations;
- misuse evaluations;
- security review;
- privacy review;
- fairness/accessibility review;
- provenance requirements;
- independent approval.

The principal limitation is independence: the organization developing the system may also control evaluation, interpretation, and release.

### Partially realized: policy as code

Professional obligations can be embedded in:

- model registries;
- CI/CD pipelines;
- dataset-access systems;
- compute schedulers;
- deployment controllers;
- feature-flag systems;
- approval services.

Possible enforceable predicates:

- required documentation exists;
- evaluation thresholds are satisfied;
- an independent approver has signed;
- dataset rights/provenance are recorded;
- monitoring and rollback are configured;
- restricted capabilities are not enabled for unauthorized classes of users.

This yields a potentially important AI-specific governance property: significant parts of professional procedure can be enforced **ex ante**, before deployment, rather than relying only on punishment after harm.

---

## 10. Theoretical or incompletely realized mechanisms

### Universal professional licensure

A protected designation such as "Licensed AI Professional" could require:

- formal education or demonstrated competence;
- examination;
- continuing professional development;
- disciplinary jurisdiction;
- insurance;
- defined reserved activities.

Problems include:

- no settled boundary around the profession;
- multidisciplinary teams;
- international development;
- open-source participation;
- regulatory capture;
- concentration of access;
- many consequential decisions being made by managers, deployers, customers, or institutions rather than researchers.

### Credential-gated compute

Specified large-scale training resources could require:

- credentialed accountable investigators;
- registered projects;
- risk classification;
- evaluation plans;
- incident reporting;
- auditable model custody.

This could create leverage over compute-intensive frontier development while having weaker reach over smaller models, algorithmic research, foreign infrastructure, leaked weights, or downstream misuse.

### Portable sanctions registry

Cross-institution disciplinary findings could follow practitioners between employers, conferences, or jurisdictions.

Such a system would require substantial procedural safeguards:

- precise offence definitions;
- evidentiary standards;
- independent adjudication;
- appeal and correction;
- expiration/reinstatement rules;
- privacy controls;
- protection against retaliatory or politically motivated complaints.

### Mandatory liability insurance

Insurance could add external underwriting and audit pressure, with premiums reflecting risk, governance controls, incident history, and system class.

Limitations include uncertain causality, correlated systemic losses, long-tail effects, rights violations that are difficult to price, and exclusion of low-capital actors.

### Protected safety refusal

Practitioners could receive a legally protected right to stop, pause, refuse, or escalate work that meets defined risk conditions.

A credible regime would require:

- objective trigger conditions;
- independent review;
- anti-retaliation protection;
- continuity of compensation and, where applicable, immigration status;
- penalties for knowingly malicious abuse;
- external appeal.

### Affected-party standing

People or communities affected by a system could receive enforceable rights to seek:

- explanation;
- correction;
- independent review;
- suspension;
- data removal where technically and legally possible;
- compensation;
- collective remedies.

This moves governance beyond professional self-regulation by giving rights directly to those exposed to the system.

---

## 11. Minimum enforceable architecture

### Layer 1 — Oath

Stable moral commitments:

- human dignity;
- human agency;
- truthfulness;
- restraint;
- justice;
- governability;
- environmental responsibility;
- professional integrity.

### Layer 2 — Professional code

Concrete duties and prohibitions:

- do not fabricate or materially misrepresent evidence;
- disclose known material limitations and uncertainty;
- establish required data provenance and authorization;
- perform required risk and safety evaluations;
- do not bypass mandatory review;
- report defined serious incidents;
- preserve required records;
- cooperate with legitimate investigations;
- refuse explicitly prohibited work.

### Layer 3 — Control standard

Required artifacts for higher-risk work:

- named owner and accountable release authority;
- purpose and affected-population statement;
- data-rights and provenance record;
- risk and impact assessment;
- model/system documentation;
- safety, misuse, security, fairness, and accessibility evaluations;
- explicit evaluation thresholds and failure criteria;
- environmental accounting;
- monitoring and incident-response plan;
- rollback or withdrawal mechanism;
- signed release decision.

### Layer 4 — Institutional charter

Reciprocal organizational duties:

- fund required safety work;
- maintain independent review;
- protect dissent and whistleblowing;
- prohibit retaliation;
- preserve evidence;
- separate development and final approval for higher-risk systems;
- report serious incidents externally where required;
- provide remediation;
- attach accountability to executives and governing bodies where decision authority resides.

### Layer 5 — Independent adjudication and remedy

- defined standing to complain;
- independent investigators;
- published offence definitions;
- evidentiary standards;
- conflict-of-interest rules;
- proportionate interim measures;
- reasoned decisions;
- appeal;
- graduated sanctions;
- corrective action and affected-party remedies;
- aggregate transparency reporting.

---

## 12. Graduated sanctions

Sanctions should attach to defined conduct rather than disagreement over broad moral concepts.

Possible escalation:

1. required education or supervision;
2. corrective documentation or evaluation;
3. removal of system or compute access;
4. loss of release authority;
5. retraction or publication restrictions;
6. suspension of funding;
7. employment discipline;
8. professional censure or licence action where applicable;
9. regulatory referral;
10. financial penalties or civil remedies where authorized by law.

---

## 13. Core synthesis

The governance stack can be represented as:

```text
Oath
  -> Professional code
    -> Operational controls
      -> Independent review
        -> Evidence and audit
          -> Adjudication
            -> Sanctions and remedies
```

An oath alone produces a **norm**.

An oath plus a code produces **professional guidance**.

An oath plus auditable controls produces **assurance**.

Independent adjudication, protected dissent, sanctions, institutional accountability, and affected-party remedies produce **enforcement**.

The primary design requirement is therefore not a longer oath. It is a reciprocal professional regime in which individual commitments are matched by institutional duties, objective release controls, independent review, and rights held by affected persons.

The underlying proposition is:

> Building consequential AI creates professional duties that exist independently of the immediate interests of the person or organization paying for the work.

Whether those duties remain aspirational or become institutionally enforceable is the central governance question.

---

## 14. Open research questions

1. **Professional boundary:** Which roles should fall within an AI professional regime?
2. **Reserved activities:** Are there classes of AI work that should require licensed or independently accountable sign-off?
3. **Risk threshold:** What objective characteristics trigger stronger governance requirements?
4. **Institutional reciprocity:** What duties must an employer accept before it can demand practitioner accountability?
5. **Independence:** How should safety review be separated from the organization benefiting from release?
6. **Protected refusal:** What conditions justify a professional stop-work right?
7. **Evidence standard:** What artifacts must exist before higher-risk AI can be trained, released, or deployed?
8. **Auditability:** Which governance predicates can be enforced in technical infrastructure?
9. **Standing:** Which affected parties can initiate review or seek remedies?
10. **Cross-border governance:** How can professional duties follow practitioners and systems across jurisdictions without creating an unaccountable global licensing cartel?
11. **Open source:** How should obligations differ between research publication, model-weight release, hosted deployment, and downstream modification?
12. **Machine moral status:** What evidence, if any, could alter the presumption that human persons retain moral priority?
13. **Value conflict:** What decision procedure resolves conflicts among truthfulness, openness, safety, justice, autonomy, environmental effects, and public benefit?
14. **Measurement limits:** Which governance questions should remain matters of human adjudication rather than automated scoring?

---

## Evidence and starting references

- Oxford Oath for AI / companion open letter — Oxford Collaboration on Theology and Artificial Intelligence: https://open-letter-tool.pages.dev/oxford-oath and https://open-letter-tool.pages.dev/open-letter
- Oren Etzioni, "A Hippocratic Oath for Artificial Intelligence Practitioners" (2018): https://techcrunch.com/2018/03/14/a-hippocratic-oath-for-artificial-intelligence-practitioners/
- McNamara et al., study of the ACM Code of Ethics and developer decisions (FSE 2018): https://jssmith1.github.io/assets/pdf/FSE18_NIER.pdf
- Nature Machine Intelligence, discussion of limitations of the Hippocratic analogy for AI: https://www.nature.com/articles/s42256-019-0114-4
- EU AI Act overview and implementation: https://digital-strategy.ec.europa.eu/en/policies/regulatory-framework-ai
- Parliament of Canada, Bill C-27 legislative history: https://www.parl.ca/legisinfo/en/bill/44-1/c-27
- Government of Canada, Algorithmic Impact Assessment: https://www.canada.ca/en/government/system/digital-government/digital-government-innovations/responsible-use-ai/algorithmic-impact-assessment.html
- TCPS 2 CORE / Canadian research ethics: https://tcps2core.ca/welcome
- Engineers and Geoscientists BC, use of AI in professional work: https://tools.egbc.ca/registrants/practice-resources/guidelines-advisories/
- ISO/IEC 42001, AI management systems: https://www.iso.org/standard/42001
- NIST AI Risk Management Framework Playbook: https://airc.nist.gov/airmf-resources/playbook/
- ACM Code of Ethics enforcement procedures: https://www.acm.org/code-of-ethics/enforcement-procedures
- NeurIPS 2026 Main Track Handbook / responsible research requirements: https://neurips.cc/Conferences/2026/MainTrackHandbook

## Scope note

This repository currently contains a research synthesis, not a proposed statute, professional code, certification scheme, or legal opinion. Legal statements should be revalidated against the relevant jurisdiction and date before being relied upon for implementation.
