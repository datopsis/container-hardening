# 2026-11 owner decision worksheet

Draft reference for [PR #25](https://github.com/datopsis/container-hardening/pull/25),
prepared 2026-11-29 following the owner's direction to proceed. **Owner decisions are recorded under questions 1–14; all rule-level
determinations remain proposals. No review metadata or approvals are supplied.**
Ask one numbered question at a time. CAT I items come first; later dependencies
may remain open. Source adoption is already directed; the historical drift
report's RHEL hold recommendation is superseded by the adoption record.

There are **24 topic decisions and 57 existing control decisions: 81 decision
units**. Topic decisions organize the work; they do not replace the 263 separate
rule determinations needed in the two applicability worksheets, the 125 baseline
determinations, or individual host assessments. Controls discussed in topic
questions also appear in the 57-row inventory; do not count those twice as new
control decisions. Implementation-only roadmap tasks remain follow-up work.

Current evidence: [adoption](2026-11-disa-adoption.md),
[per-rule drift](2026-11-disa-refresh.md), [roadmap](../ROADMAP.md),
[profile](../../examples/reference-web-server/hardening-profile.json),
[control decisions](../../examples/reference-web-server/decisions.json).
Options remain historical recommendations unless an owner decision explicitly
selects them. This update adds draft worksheets and a batch summary, without
changing the profile, standard, baseline or existing control decisions.

## What can turn the five tests green

All five current failures come from missing reviews in the reference profile's
two `applicability` entries, not from the 57 control decisions:

- `test_the_profile_refuses_a_scope_it_does_not_declare_or_a_generic_criterion`
- `test_a_valid_deviation_passes`
- `test_an_optional_determination_still_checks_the_pin`
- `test_reference_only_sources_do_not_require_a_determination`
- `test_the_worked_example_passes_against_the_live_register`

Call these **F5** below. A completed owner reassessment of **both** guide entries,
with genuine owner-supplied review metadata, can clear these missing-review
failures (assuming no other data changes or expired deviations). Reviewing just
one removes its two profile violations but leaves F5 failing on the other. The
optional-source fixture copies the Application Server entry, so that copy also
needs its missing-review errors resolved through the real source review.
Control reviews affect release eligibility separately. Neither documentation,
source adoption, a successful test, nor an SRG applicability decision establishes
compliance. Leave F5 failing until the owner decides; never alter checkers,
assertions, or review metadata to make this worksheet pass.

## 1. CAT I: Application Server log off-loading

Owner decision 2026-11-29: PLATFORM owns V-204833 log off-loading. Keep the existing profile value. Strengthen the PLT-09 handoff to identify the platform log collector and require proof of the transfer interval. IMG-19 stdout is never off-loading evidence.

V-204833 was promoted from CAT II to CAT I. It requires real-time off-loading for interconnected systems and weekly off-loading for standalone systems. An image emitting logs to stdout does not prove that its platform collects and transfers them; the application assessment and platform handoff must agree.

**Recorded state:** V4R6 has 137 rules; PLT-09 already records the priority. The reference profile records Application Server `applies: false`, with both review fields null. AU-4(1) remains a platform handoff.

| Group ID / exact rule ID | CCI → current control join | Current severity |
| --- | --- | --- |
| [V-204833](../srg/application-server-srg/rules/V-204833.md) / `SV-204833r1265166_rule` | CCI-001851 → AU-4 (1) | high |

**Options and consequences:**

1. Keep the application-server exclusion only after rule-level comparison: retain the profile value and add off-loading evidence to the PLT-09 handoff; F5 remain pending question 5.
2. If the application runtime actually meets this scope, later set that profile entry’s `applies` and `basis` from a completed worksheet and document the collection/transfer service. F5 still need both genuine applicability reviews.
3. Defer for missing collector evidence: record an evidence request in the package; F5 stay red.

**Recommendation (not a review):** Ask first who operates the collector and what proves the transfer interval. Retain the ownership boundary; do not treat IMG-19 output as off-loading evidence.


### Owner-directed PLT-09 evidence handoff

This draft handoff implements the owner’s decision for assessment planning;
`docs/standard/platform.md` and the pinned profile remain unchanged. It is not
a new universal image gate or a completed applicability review.

The platform owner must identify the collector/service, central destination,
and responsible operator; provide configuration and timestamped marker evidence
showing real-time transfer for interconnected systems or at least weekly transfer
for standalone systems; and demonstrate protection of the collected copy from
workload modification. Record collection time and destination receipt time,
clock basis, relevant interval configuration and any failures. IMG-19 stdout is
only input to the collector and is never proof of off-loading or its interval.
Missing collector/interval evidence remains an assessment gap.

## 2. CAT I: Web Server password, storage and supported software

Owner decision 2026-11-29: Assess V-206387, V-206431 and V-279029 separately. For V-206387, use no-password scope with evidence of absent authentication. Assign V-206431 to the storage/keystore layer, backed by a data and secret inventory, not an inference from anonymous HTTP. Assess V-279029 against the component inventory and support lifecycle.

V-206387 and V-206431 need CAT I attention in the new Web Server assessment. The former concerns password transmission; the latter specifically protects stored user identifiers and passwords, with an explicit NA condition when the server does not authorize/manage users. Anonymous service may remove a password store, but it does not prove that every mounted secret or served dataset is outside encryption scope. New CAT I V-279029 also requires supported components; IMG-01/IMG-29 are relevant image evidence, not proof for every deployed component.

**Recorded state:** Web Server V4R5 records `applies: true`, unreviewed. IA-5(1) is `not-applicable` in the reference decisions; SC-28(1) is `deployment-configured` in the baseline. Neither is newly reviewed.

| Group ID / exact rule ID | CCI → current control join | Current severity |
| --- | --- | --- |
| [V-206387](../srg/web-server-srg/rules/V-206387.md) / `SV-206387r1207727_rule` | CCI-000197 → IA-5 (1) (c) | high |
| [V-206431](../srg/web-server-srg/rules/V-206431.md) / `SV-206431r1022705_rule` | CCI-002476 → SC-28 (1) | high |
| [V-279029](../srg/web-server-srg/rules/V-279029.md) / `SV-279029r1138083_rule` | CCI-003376 → SA-22 a | high |

**Options and consequences:**

1. Retain no-password scope for V-206387 with evidence of absent authentication; assign V-206431 to the actual storage/keystore layer with evidence in a new Web Server rule worksheet; assess V-279029 against the component inventory and support lifecycle. No F5 change.
2. If passwords or protected data are present, mark the affected worksheet rows `applies`, then specify image configuration and platform encryption evidence; amend affected control statements later. No F5 change until both source reviews.
3. Defer these three rows for a data/secret inventory; the worksheet remains incomplete and F5 remain red.

**Recommendation (not a review):** Review these three rules separately before lower-severity Web Server additions. Require a data inventory for at-rest protection, not a blanket inference from anonymous HTTP.

## 3. CAT I: RHEL host crypto, tunnels, and UBI boundary

Owner decision 2026-11-29: Build a per-rule host/UBI matrix starting with the eight RHEL CAT I promotions and V-288833. Keep package presence, effective policy and module validation evidence separate; host checks never become blanket container checks.

Eight host requirements move from CAT II to CAT I, and V-288833 adds a CAT I OpenSSL configuration rule. SSH services, tunnels, system crypto policy and DNS encryption primarily belong to the host. A UBI-based image can still contain cryptographic libraries, so host exclusion cannot settle its own crypto behavior.

**Recorded state:** RHEL V2R10 is adopted and rendered (445 rules), as host reference only. No image criterion or origination changed; there is no completed host/UBI assessment.

| Group ID / exact rule ID | CCI → current control join | Current severity |
| --- | --- | --- |
| [V-257989](../srg/red-hat-enterprise-linux-9-stig/rules/V-257989.md) / `SV-257989r1268237_rule` | CCI-001453 → AC-17 (2) | high |
| [V-257991](../srg/red-hat-enterprise-linux-9-stig/rules/V-257991.md) / `SV-257991r1268237_rule` | CCI-001453 → AC-17 (2) | high |
| [V-258232](../srg/red-hat-enterprise-linux-9-stig/rules/V-258232.md) / `SV-258232r1268222_rule` | CCI-000068 → AC-17 (2) | high |
| [V-258234](../srg/red-hat-enterprise-linux-9-stig/rules/V-258234.md) / `SV-258234r1184292_rule` | CCI-002450 → SC-13 b; CCI-002890 → MA-4 (6); CCI-003123 → MA-4 (6) | high |
| [V-258241](../srg/red-hat-enterprise-linux-9-stig/rules/V-258241.md) / `SV-258241r1262108_rule` | CCI-002450 → SC-13 b; CCI-002890 → MA-4 (6); CCI-003123 → MA-4 (6) | high |
| [V-258242](../srg/red-hat-enterprise-linux-9-stig/rules/V-258242.md) / `SV-258242r1262158_rule` | CCI-002418 → SC-8; CCI-002422 → SC-8 (2) | high |
| [V-270177](../srg/red-hat-enterprise-linux-9-stig/rules/V-270177.md) / `SV-270177r1268237_rule` | CCI-001453 → AC-17 (2) | high |
| [V-270178](../srg/red-hat-enterprise-linux-9-stig/rules/V-270178.md) / `SV-270178r1268237_rule` | CCI-001453 → AC-17 (2) | high |
| [V-288833](../srg/red-hat-enterprise-linux-9-stig/rules/V-288833.md) / `SV-288833r1268237_rule` | CCI-001453 → AC-17 (2) | high |

**Options and consequences:**

1. Assign all eight promotions to the host owner and separately assess image OpenSSL/configuration under V-288833; record scope and evidence under host expectations and the reference package. No F5 change.
2. Create a per-rule host/UBI applicability matrix before changing any criterion: evidence may justify later image requirements, but never wholesale host checks in a container. No F5 change.
3. Defer deployment claims while the host owner supplies evidence; keep the rendered reference and open roadmap items. No tests become green.

**Recommendation (not a review):** Use a host/UBI matrix, starting with these nine CAT I rules. Separate package presence, effective policy, and module validation evidence.


### Draft host/UBI evidence matrix

Every cell below is an evidence request, not a host/UBI applicability approval.
No package, effective policy or validated module was verified in this task.
Host/service rows are not blanket container requirements.

| Rule | Host/UBI scope proposal | Package presence evidence needed | Effective policy evidence needed | Module validation evidence needed |
| --- | --- | --- | --- | --- |
| V-257989 | Host SSH server; image only if it actually runs sshd | openssh-server inventory and service exposure | Effective sshd cipher configuration | Exact active crypto module/version/environment, if validation is claimed |
| V-257991 | Host SSH server; image only if it actually runs sshd | openssh-server inventory | Effective sshd MAC configuration | Exact active crypto module/version/environment |
| V-258232 | Host tunnel/network stack; image only for an explicitly assigned tunnel function | Tunnel tools/services and kernel ownership | Enabled tunnels and effective encryption policy | Actual tunnel crypto module/version/environment |
| V-258234 | Host crypto-policies; UBI package presence assessed independently | crypto-policies package inventory | Installed package is not proof of applied policy | Policy package is not a module validation certificate |
| V-258241 | Host system policy; image policy only if that runtime consumes it | crypto-policies and runtime library inventory | Selected policy and effective consumer configuration | Consumer module/version/environment evidence |
| V-258242 | Host bind service; image only if bind is actually its function | bind package/service inventory | Effective bind encryption configuration | Active crypto module/version/environment |
| V-270177 | Host SSH client; image only if SSH client use exists | openssh-clients inventory and actual use | Effective client cipher configuration | Active client crypto module/version/environment |
| V-270178 | Host SSH client; image only if SSH client use exists | openssh-clients inventory and actual use | Effective client MAC configuration | Active client crypto module/version/environment |
| V-288833 | Host and UBI OpenSSL consumers assessed separately | OpenSSL library/package inventory | openssl.cnf inclusion of crypto-policy backend and actual consumer behavior | Exact module/version/environment and applicable validation boundary |

The decision-3 matrix also includes the [removed-rule disposition register](#decision-3-matrix-extension-removed-rhel-rules)
and changed/new audit-rule rows under question 11. These are one evidence plan,
not a new host assessment or a claim that old requirements disappeared.

## 4. CAT I-linked FIPS position: IA-7, SC-13 and images protecting CUI

Owner decision 2026-11-29: Keep the FIPS claim OPEN until module/version/environment validation evidence exists. Keep SC-13 research-required. Re-check IA-7 on its own merits: absence of a claim is not proof of inapplicability. Retain the GPOS FIPS 140-3 versus Application Server FIPS 140-2 wording inconsistency as unresolved.

GPOS V-203649 now discusses only FIPS 140-3, while Application Server V-204758 still names FIPS 140-2. A cipher name, TLS handshake or configuration flag does not establish validated-module use in its allowed environment. Images performing their own CUI encryption need a position distinct from the platform secret store.

**Recorded state:** Baseline IA-7 and SC-13 remain `research-required`; reference IA-7 is `not-applicable`, SC-13 `research-required`, both unreviewed. No FIPS claim exists. SC-13’s relevant RHEL CCI is CCI-002450 (question 3).

| Group ID / exact rule ID | CCI → current control join | Current severity |
| --- | --- | --- |
| [V-204758](../srg/application-server-srg/rules/V-204758.md) / `SV-204758r1265176_rule` | CCI-000803 → IA-7 | high |

**Options and consequences:**

1. Keep SC-13 unresolved and reconsider IA-7’s rationale pending a module/version/environment evidence inventory; later amend `decisions.json` rationale/statement if directed. No F5 change.
2. Require validated image cryptography for the applicable CUI use case; later amend `docs/standard/criteria.md`, related determinations and package evidence only after documenting the validation boundary. No F5 automatically clears.
3. Use a documented platform encryption boundary if the image does not perform the protected function; update package/control handoffs based on actual deployment evidence. No F5 change.

**Recommendation (not a review):** Keep the FIPS claim open until validation evidence exists. Reassess IA-7 independently; absence of a claim is not by itself proof of inapplicability.

GPOS counterpart:


| Group ID / exact rule ID | CCI → current control join | Current severity |
| --- | --- | --- |
| [V-203649](../srg/general-purpose-operating-system-srg/rules/V-203649.md) / `SV-203649r1268232_rule` | CCI-000803 → IA-7 | medium |

## 5. Application Server V4R6 applicability re-review

Owner decision 2026-11-29: Generate the Application Server V4R6 rule-level draft using the repository tool with Web Server as the other source. Propose every row with a one-line reason, mark all proposals as proposals, and group them for owner batch confirmation. A shared CCI is only a suggestion. Preserve null profile reviews and the five failures; this instruction is not a source applicability review.

The old review did not cover the newly pinned guide digest. Counts and a repin are mechanical; a fresh review must decide whether each rule fits an HTTP-only image, another layer, or an exact Web Server requirement sharing a CCI. The logging and crypto CAT I rules make a blanket exclusion unsafe.

**Recorded state:** `disa-application-server-srg`: release V4R6; ZIP SHA-256 `7527c3b2b42a8608650c27b3db7be2bcfbf39512859b814076eefe29f1c87aaa`; `applies: false`; both review fields null. `basis` says 27 of 137 rules govern absent management/hosted applications/accounts; `evidence` is `docs/applicability/application-server-srg.md`. Rule identities and CCIs are in the [137-rule catalogue](../srg/application-server-srg/README.md); priority IDs include V-204833/CCI-001851 and V-204758/CCI-000803.

**Options and consequences:**

1. After owner reassessment, retain `applies: false` only if all 137 worksheet rows justify exclusion, other-layer or exact `covered_by` references; later cite that worksheet in profile `evidence`/`basis`. Its review removes only this entry’s errors; F5 still await question 6.
2. If any worksheet row is `applies`, later update profile `applies: true`, `basis` and `evidence`, and reassess affected requirements. A correct amended determination plus both real reviews can clear F5; it does not satisfy the rules.
3. Keep the present entry unreviewed while generating and deciding the worksheet. F5 remain red.

**Recommendation (not a review):** Generate a fresh draft with `python3 scripts/worksheets.py applicability new --source disa-application-server-srg --image reference-web-server --also disa-web-server-srg --out examples/reference-web-server/applicability/application-server-v4r6.json`. Decide each row; a shared CCI is only a suggestion, not proof of equivalent scope.

## 6. Web Server V4R5 applicability re-review and Group-ID migration

Owner decision 2026-11-29: Generate the Web Server V4R5 rule-level draft using the repository tool with Application Server as the other source. Propose every row with a one-line reason, mark all proposals as proposals, and group them for owner batch confirmation. A shared CCI is only a suggestion. Preserve null profile reviews and the five failures; this instruction is not a source applicability review.

The image serves HTTP, so the source remains a strong functional fit. The new release has 126 rules versus 102: seven HTTP/session rekeys, 25 other additions and one unrelated removal. V-206372/V-206373 already join CCI-003992 to CM-14, repairing the former CCI-001749 mapping; that mechanical repair does not assess applicability. Rule decisions must follow Group IDs and actual behavior; a source-level yes does not assess every obligation.

**Recorded state:** `disa-web-server-srg`: V4R5; ZIP SHA-256 `e7936ed668282a5536b1be9713fc6d69d2be3338c7728e8c2e701c5e5f64d4bd`; `applies: true`; both review fields null. `basis` says serving/proxying HTTP; `evidence` currently names the catalogue, not a completed worksheet. V-260896–V-260902 rekey in order to V-264360–V-264366. V-206420 is removed without a same-STIG-ID replacement.

**Options and consequences:**

1. Retain `applies: true` after a fresh 126-row worksheet; later set profile `evidence`/`basis` to the actual assessment and obtain the owner’s real review. Along with question 5, this can clear F5.
2. Narrow individual rules using `not-applicable`, `other-layer` or exact `covered_by` evidence in the worksheet; source `applies` stays true whenever any rule applies. Both source reviews are still needed for F5.
3. Defer the review while individual rows remain undecided. Preserve the present applicability and F5 failures.

**Recommendation (not a review):** Retain the source-level yes as the proposed outcome, subject to the owner’s rule review. Generate with `python3 scripts/worksheets.py applicability new --source disa-web-server-srg --image reference-web-server --also disa-application-server-srg --out examples/reference-web-server/applicability/web-server-v4r5.json`. Check it using the existing `applicability check` command; do not copy old signatures.

Exact new/rekeyed Web Server identities and CCIs for question 6 (all currently await rule-level owner assessment):


| Group ID / exact rule ID | CCI → current control join | Current severity |
| --- | --- | --- |
| [V-264337](../srg/web-server-srg/rules/V-264337.md) / `SV-264337r984356_rule` | CCI-003627 → AC-2 (3) (a) | medium |
| [V-264338](../srg/web-server-srg/rules/V-264338.md) / `SV-264338r984359_rule` | CCI-003628 → AC-2 (3) (b) | medium |
| [V-264339](../srg/web-server-srg/rules/V-264339.md) / `SV-264339r984362_rule` | CCI-003821 → AU-6 (4) | medium |
| [V-264340](../srg/web-server-srg/rules/V-264340.md) / `SV-264340r984365_rule` | CCI-003831 → AU-9 b | medium |
| [V-264341](../srg/web-server-srg/rules/V-264341.md) / `SV-264341r984368_rule` | CCI-003938 → CM-5 (1) (b) | medium |
| [V-264342](../srg/web-server-srg/rules/V-264342.md) / `SV-264342r984371_rule` | CCI-004045 → IA-2 (5) | medium |
| [V-264343](../srg/web-server-srg/rules/V-264343.md) / `SV-264343r984374_rule` | CCI-004046 → IA-2 (6) (a) | medium |
| [V-264344](../srg/web-server-srg/rules/V-264344.md) / `SV-264344r984377_rule` | CCI-004047 → IA-2 (6) (b) | medium |
| [V-264345](../srg/web-server-srg/rules/V-264345.md) / `SV-264345r984380_rule` | CCI-004058 → IA-5 (1) (a) | medium |
| [V-264346](../srg/web-server-srg/rules/V-264346.md) / `SV-264346r984383_rule` | CCI-004059 → IA-5 (1) (a) | medium |
| [V-264347](../srg/web-server-srg/rules/V-264347.md) / `SV-264347r984386_rule` | CCI-004060 → IA-5 (1) (a) | medium |
| [V-264348](../srg/web-server-srg/rules/V-264348.md) / `SV-264348r984389_rule` | CCI-004061 → IA-5 (1) (b) | medium |
| [V-264349](../srg/web-server-srg/rules/V-264349.md) / `SV-264349r984392_rule` | CCI-004062 → IA-5 (1) (d) | medium |
| [V-264350](../srg/web-server-srg/rules/V-264350.md) / `SV-264350r984395_rule` | CCI-004063 → IA-5 (1) (e) | medium |
| [V-264351](../srg/web-server-srg/rules/V-264351.md) / `SV-264351r984398_rule` | CCI-004064 → IA-5 (1) (f) | medium |
| [V-264352](../srg/web-server-srg/rules/V-264352.md) / `SV-264352r984401_rule` | CCI-004065 → IA-5 (1) (g) | medium |
| [V-264353](../srg/web-server-srg/rules/V-264353.md) / `SV-264353r984404_rule` | CCI-004066 → IA-5 (1) (h) | medium |
| [V-264354](../srg/web-server-srg/rules/V-264354.md) / `SV-264354r984407_rule` | CCI-004068 → IA-5 (2) (b) (2) | medium |
| [V-264355](../srg/web-server-srg/rules/V-264355.md) / `SV-264355r984410_rule` | CCI-004192 → MA-4 (4) (b) (2) | medium |
| [V-264356](../srg/web-server-srg/rules/V-264356.md) / `SV-264356r984413_rule` | CCI-004909 → SC-17 b | medium |
| [V-264357](../srg/web-server-srg/rules/V-264357.md) / `SV-264357r984416_rule` | CCI-004910 → SC-28 (3) | medium |
| [V-264358](../srg/web-server-srg/rules/V-264358.md) / `SV-264358r984419_rule` | CCI-004922 → SC-45 | medium |
| [V-264359](../srg/web-server-srg/rules/V-264359.md) / `SV-264359r984422_rule` | CCI-004923 → SC-45 (1) (a) | medium |
| [V-264360](../srg/web-server-srg/rules/V-264360.md) / `SV-264360r1043178_rule` | CCI-001184 → SC-23 | medium |
| [V-264361](../srg/web-server-srg/rules/V-264361.md) / `SV-264361r1067566_rule` | CCI-001184 → SC-23 | medium |
| [V-264362](../srg/web-server-srg/rules/V-264362.md) / `SV-264362r984431_rule` | CCI-002418 → SC-8 | medium |
| [V-264363](../srg/web-server-srg/rules/V-264363.md) / `SV-264363r984434_rule` | CCI-002418 → SC-8 | medium |
| [V-264364](../srg/web-server-srg/rules/V-264364.md) / `SV-264364r984437_rule` | CCI-001310 → SI-10 | medium |
| [V-264365](../srg/web-server-srg/rules/V-264365.md) / `SV-264365r984440_rule` | CCI-001310 → SI-10 | medium |
| [V-264366](../srg/web-server-srg/rules/V-264366.md) / `SV-264366r984443_rule` | CCI-002418 → SC-8 | medium |
| [V-279028](../srg/web-server-srg/rules/V-279028.md) / `SV-279028r1138077_rule` | CCI-002205 → AC-4 (17); CCI-000366 → CM-6 b | medium |
| [V-279029](../srg/web-server-srg/rules/V-279029.md) / `SV-279029r1138083_rule` | CCI-003376 → SA-22 a | high |

Both generated draft worksheets and the per-row batch reasons are linked in
[applicability batches](2026-11-applicability-batches.md). Source-level profile
values remain unchanged even where conservative proposals would require a later
owner-directed reassessment.

## 7. Password maximum: retain or change local policy

Owner decision 2026-11-29: KEEP the current stricter local password maximum for V-203632 and V-233098 until identity owners explicitly choose otherwise. Record this as an identity-owner handoff, not an image setting. Separately validate the image’s no-password scope.

GPOS and Container Platform change the maximum password lifetime from 60 to 180 days. This permits a longer maximum but does not force local policy to relax. The static image has no password accounts; platform and organization identities still need their owners’ decision.

**Recorded state:** IA-5(1) remains `research-required` in the baseline and `not-applicable` in the reference decisions. No image criterion sets a password lifetime; no local policy change is recorded.

| Group ID / exact rule ID | CCI → current control join | Current severity |
| --- | --- | --- |
| [V-203632](../srg/general-purpose-operating-system-srg/rules/V-203632.md) / `SV-203632r1268211_rule` | CCI-004066 → IA-5 (1) (h) | medium |

**Options and consequences:**

1. Retain the stricter existing local maximum; document that decision and identity-owner handoff in the adoption/package evidence, leaving image criteria unchanged. No F5 change.
2. Identity owners adopt a maximum no longer than 180 days for identified systems; update their policy and deployment evidence, not a generic image setting. No F5 change.
3. Defer policy change and retain current policy while requesting its authoritative value. No tests change.

**Recommendation (not a review):** Retain the current stricter policy until identity owners explicitly choose otherwise; separately validate the image’s no-password scope.

Platform counterpart:


| Group ID / exact rule ID | CCI → current control join | Current severity |
| --- | --- | --- |
| [V-233098](../srg/container-platform-srg/rules/V-233098.md) / `SV-233098r1268077_rule` | CCI-004066 → IA-5 (1) (h) | medium |


### Identity-owner handoff

The identity owner must identify the authoritative local maximum, covered
identity systems and policy version, retain the stricter maximum, and record
any later explicit policy choice. This document does not invent the existing
number or relax it to 180 days. The image owner separately supplies the
configuration/account/authenticator inventory demonstrating no password
processing; account-free scope is not established by this policy decision.
No image lifetime setting or applicability value changes here.

## 8. Install security updates within 30 days

Owner decision 2026-11-29: V-206443 is applicable and UNMET until rollout evidence exists, with the deployment owner responsible. Define a dated evidence chain discovery → build → release → rollout, including the installed/running image digest and rollout date alongside release evidence. IMG-04/IMG-22 gain no compliance claim.

V-206443 now requires installation within 30 days rather than just checking. Refreshing a lock, scanning an image or signing a release proves neither timely deployment nor replacement of running containers. IMG-04 and IMG-22 cover parts of the supply chain, while rollout needs a deployment owner.

**Recorded state:** V-206443/CCI-002605 joins SI-2; IMG-04/IMG-22 do not gain a compliance claim. The roadmap still asks for attested refresh evidence for IMG-04.

| Group ID / exact rule ID | CCI → current control join | Current severity |
| --- | --- | --- |
| [V-206443](../srg/web-server-srg/rules/V-206443.md) / `SV-206443r1138080_rule` | CCI-002605 → SI-2 c | medium |

**Options and consequences:**

1. Define a dated discovery-to-build-to-release-to-rollout evidence chain; later update IMG-04 guidance and package SI-2 evidence with deployment responsibility. No F5 change.
2. Document an applicable unmet installation obligation and its owner until rollout evidence exists; do not label checks or publication as installation. No F5 change.
3. If a specific rule is genuinely outside scope, justify that row in the Web worksheet with the responsible layer; source applicability remains true. F5 still need both reviews.

**Recommendation (not a review):** Require installed/running digest and rollout date alongside release evidence; retain the gap until those exist.


### Applicable, UNMET: installation evidence handoff

Responsible role: **deployment owner** (named operator and target environment
must be supplied in the actual deployment record; none is fabricated here).
For each affected update, retain discovery/advisory date and required deadline,
build time and candidate digest, release time with signature/provenance evidence,
then rollout completion date and the digest actually installed/running on every
in-scope workload. Link each stage to the same update, architecture manifests
and release index; a mutable tag is insufficient. Record superseded workloads,
failed/partial rollouts and deadline misses. Installation remains **UNMET** until
this chain reaches verified rollout; rebuilding, checking, signing or publishing
alone cannot close it. This is a deployment obligation record, not a new claim
for IMG-04/IMG-22, a profile review, or an implemented checker change.

## 9. Platform-neutral node module audit evidence

Owner decision 2026-11-29: Establish a PLATFORM-NEUTRAL standing PLT-13 handoff: every deployment platform (OpenShift, Podman/Compose hosts, Kubernetes and others) must have its own evidence workflow proving node kernel-module load/unload audit rules or platform equivalents are applied to the same required coverage, before release on that platform. The image makes no node claim. Current real hosts are in scope through the decision-3 RHEL host/UBI matrix; the matrix is not itself proof that rules are installed.

V-257580 now retains four module load/unload audit rules covering b32 and b64. These are node kernel/audit configuration, not image stdout logging; copying them into the image would misplace responsibility.

**Recorded state:** OpenShift V2R7 is rendered; V-257580/CCI-000172 joins AU-12. Reference AU-12 is unreviewed `image-owned` for HTTP logs only; node evidence is not refreshed by adoption.

| Group ID / exact rule ID | CCI → current control join | Current severity |
| --- | --- | --- |
| [V-257580](../srg/red-hat-openshift-container-platform-4-x-stig/rules/V-257580.md) / `SV-257580r1262592_rule` | CCI-000172 → AU-12 c | medium |

**Options and consequences:**

1. Have the platform owner update node audit evidence for the four rules and cite it in the deployment package/PLT-13 handoff. No F5 change.
2. Record OpenShift as outside a particular deployment with explicit platform evidence and retain requirements for deployments using it. No F5 change.
3. Defer pending node evidence and leave that assessment open. No tests become green.

**Recommendation (not a review):** Request node evidence from the platform owner; do not expand IMG-19 or reference AU-12 to claim node coverage.


### Standing PLT-13 workflow concept: prerequisite per deployment platform

This is the owner’s standing platform handoff recorded in the worksheet; no
normative file, checker, profile or CI job is changed in this documentation task.
Release **on a given platform** requires that platform’s evidence, not a pass
borrowed from another runtime or from an image build. Platform owners must:

1. Inventory every eligible worker/host and node pool, OS/kernel, architecture,
   audit subsystem and configuration revision. Connect current RHEL/UBI hosts to
   decision 3’s matrix; include newly added nodes and pools before admission.
2. Configure persistent and loaded kernel-module auditing through that platform’s
   supported management path. For OpenShift use reviewed node/MachineConfig
   rollout; for Kubernetes use its node provisioning/configuration management;
   for Podman/Compose apply the host audit policy. Containers share the host
   kernel: no workload container config can establish these host rules.
3. Collect read-only evidence of persisted policy, loaded/effective rules,
   enabled audit service, node coverage and a timestamped audit-to-collector
   handoff. V-257580 checks b64 and b32 `init_module,finit_module` load coverage
   and `delete_module` unload coverage with the relevant keys. On a different
   kernel/architecture, document supported syscall/ABI equivalents and their
   coverage; never omit one silently or call b32 synonymous with arm64.
4. Validate behavioral event coverage only on dedicated qualification hosts or
   isolated hosted CI fixtures. Never load/unload kernel modules, mutate host
   audit policy, or run destructive failure tests on a live service. Read-only
   production collection can bind an already-qualified configuration to actual
   nodes, but a config grep alone does not prove event delivery.
5. Publish a platform-specific evidence bundle keyed by platform/environment,
   host/pool IDs, policy revision, timestamp and image release digest. Include
   the collector receipt/interval evidence from decision 1. Missing nodes,
   unsupported unexplained coverage, drift, failed rollout or missing event
   evidence leave release on that platform ineligible under this owner handoff.
   Recollect after node/kernel/policy/runtime changes and before the platform’s
   next release; reuse qualifying unchanged evidence with explicit scope.

OpenShift completion proves only the assessed OpenShift nodes; Podman/Compose
host evidence proves only those hosts; Kubernetes pools need their own evidence.
The image and IMG-19 make no node-kernel audit claim. Current-host inclusion in
the RHEL matrix is an inventory/ownership link, not completed host qualification.

## 10. OpenShift keystore and Web at-rest encryption

Owner decision 2026-11-29: DEFERRED pending research. The owner needs more information and described workflows for V-257564 and V-206407 before deciding keystore/at-rest protection. Prepare per-platform and per-image research and proposed evidence workflows; keep FIPS validation separate under decision 4.

V-257564 replaces a version-specific documentation link with an instruction to use appropriate product documentation; its encryption requirement is unchanged. V-206407 changes its at-rest example from SHA1 to AES-256. Mounted secret support in IMG-16/IMG-17 does not demonstrate keystore encryption or encrypted storage.

**Recorded state:** PLT-06 retains keystore responsibility; SC-28(1) remains deployment-configured. No new image encryption criterion or validation claim was adopted.

| Group ID / exact rule ID | CCI → current control join | Current severity |
| --- | --- | --- |
| [V-257564](../srg/red-hat-openshift-container-platform-4-x-stig/rules/V-257564.md) / `SV-257564r1262594_rule` | CCI-002476 → SC-28 (1) | medium |

**Options and consequences:**

1. Platform owner supplies documentation for the deployed OpenShift version and keystore configuration evidence; record it in PLT-06/package handoffs. Keep image criteria scoped to mounts. No F5 change.
2. If the image stores protected information itself, separately assess V-206407 and question 2 and amend the affected package/control statement after evidence review. No F5 change.
3. Defer at-rest claims until the storage and secret boundaries are known. No tests become green.

**Recommendation (not a review):** Update version-appropriate evidence, keeping module validation (question 4) separate from an encryption algorithm example.

Web counterpart:


| Group ID / exact rule ID | CCI → current control join | Current severity |
| --- | --- | --- |
| [V-206407](../srg/web-server-srg/rules/V-206407.md) / `SV-206407r1029555_rule` | CCI-001199 → SC-28 | medium |


### Research handoff — decision deferred

See [at-rest research](2026-11-at-rest-research.md) for vendor-supported
mechanisms, pinned repository documentation, protected-data/secret boundaries,
and three **proposed** evidence workflows. The research does not select a
platform encryption configuration, approve the earlier at-rest proposals,
close SC-13, change applicability, or establish FIPS validation. The earlier
recommendation is retained for context and is superseded by the owner’s deferral.

## 11. RHEL removed rules, audit changes and replacements

Owner decision 2026-11-29: Fold RHEL removed/changed audit rules into the decision-3 per-rule host/UBI matrix. Track each removed rule’s old Group ID and CCI, and classify it as obsolete, replaced by an exact new rule, or absent function. Surviving controls require host evidence through the decision-9 platform-neutral workflow; a rule’s removal is not a waiver.

RHEL adds cron/useradd auditing, changes many audit commands and removes ten rules. Removal from a product release does not waive the underlying control, and a container without cron or useradd cannot provide host audit evidence.

**Recorded state:** V-279936/CCI-000172 and V-288832/CCI-000130 are new audit rules. Removed: V-257829, V-257836, V-257987, V-257988, V-258002, V-258062, V-258076, V-258172, V-258226, V-258237. Their old exact rule IDs/CCIs and text remain in the [RHEL removed-rule diff](2026-11-disa-refresh.md#disa-rhel9-stig); current catalogue correctly has no entries for them.

| Group ID / exact rule ID | CCI → current control join | Current severity |
| --- | --- | --- |
| [V-279936](../srg/red-hat-enterprise-linux-9-stig/rules/V-279936.md) / `SV-279936r1210929_rule` | CCI-000172 → AU-12 c | medium |
| [V-288832](../srg/red-hat-enterprise-linux-9-stig/rules/V-288832.md) / `SV-288832r1262053_rule` | CCI-000130 → AU-3 a | medium |

**Options and consequences:**

1. Host owner builds a replacement/disposition matrix using each old Group ID and CCI; record surviving-control evidence under host expectations/package. No F5 change.
2. Defer affected host conclusions while retaining baseline controls and findings; leave the roadmap item open. No tests change.

**Recommendation (not a review):** Use the matrix, explicitly distinguishing product obsolescence from a replacement requirement and from a genuinely absent function.


### Decision-3 matrix extension: removed RHEL rules

This is the removed-rule part of the same host/UBI matrix as question 3.
The **owner has decided the disposition process**, not approved a classification
for any real host. Each classification below is a **proposal** with its boundary
and required proof. The reference image is the anonymous nginx example in this
repository, not every Datopsis image. An absent function in that image never
establishes absence on its host, in a database image, or in another deployment.

Host owners must maintain a separate disposition per actual host/platform:
`obsolete` requires authoritative product/version evidence; `replaced by <rule>`
requires exact rule comparison and evidence covering residual requirements;
`absent function` requires inventory/effective-configuration proof. None is a
waiver of surviving controls. No obsolete-host conclusion is established here.
The [historical diff](2026-11-disa-refresh.md#disa-rhel9-stig) preserves old checks
and fixes even though the old pages are absent from the current catalogue.

| Old Group ID / exact old rule ID | Old CCI(s) | Proposed classification and boundary | Host/UBI evidence still required through decision 9 |
| --- | --- | --- | --- |
| V-257829 / `SV-257829r1044896_rule` | CCI-000381 | PROPOSAL: absent function — no NIS server in the reference HTTP image; package prohibition is still a minimal-software check. | Verify ypserv/package and service inventory on each host/image; retain CM-7 evidence even when the old product rule is gone. |
| V-257836 / `SV-257836r1044908_rule` | CCI-000366 | PROPOSAL: absent function — no routing-daemon function in the reference HTTP image. | Verify quagga/routing package and service inventory per host; do not infer package obsolescence from removal. Retain CM-6 scope. |
| V-257987 / `SV-257987r1014852_rule` | CCI-001453 | PROPOSAL: absent function — no sshd in the reference image; host SSH remains in scope separately. | Host owner must assess system-policy inclusion and actual SSH policy consumption, alongside V-257989/V-257991/V-258241; these are related current checks, not an asserted exact replacement. |
| V-257988 / `SV-257988r1051234_rule` | CCI-001453 | PROPOSAL: absent function — no SSH server connections originate as a service of the reference image. | Verify host sshd scope and effective approved ciphers under V-257989, preserving proof that policy is consumed; do not infer a one-to-one replacement from shared CCI. |
| V-258002 / `SV-258002r991589_rule` | CCI-000366 | PROPOSAL: absent function — no sshd compression configuration in the reference image. | Host owner supplies effective SSH compression policy or authoritative obsolete/replacement rationale; related cipher rules do not cover compression. |
| V-258062 / `SV-258062r991589_rule` | CCI-000366 | PROPOSAL: absent function — no interactive user initialization workflow in the reference image. | Inventory actual host interactive-user initialization files and executable permissions; preserve CM-6 evidence, including service initialization where relevant. |
| V-258076 / `SV-258076r991589_rule` | CCI-000366 | PROPOSAL: absent function — no interactive account login in the reference image. | Host owner identifies actual PAM/login mechanisms and last-login behavior; removal alone does not establish obsolete functionality. |
| V-258172 / `SV-258172r958444_rule` | CCI-000171 | PROPOSAL: replaced by V-258171 for host audit-configuration file permissions; the new check explicitly includes auditd.conf at 0600 or less permissive. | Verify /etc/audit/rules.d/*.rules, /etc/audit/audit.rules and /etc/audit/auditd.conf under V-258171; preserve restricted audit-event selection. No image auditd claim. |
| V-258226 / `SV-258226r958846_rule` | CCI-000172, CCI-002884 | PROPOSAL: absent function — no tallylog/account-login audit facility in the reference image. | Host owner proves whether tallylog exists/is used; if absent, identify current account-audit mechanisms and retain their evidence. Do not call faillock an exact replacement without a scope comparison; retain both historical CCIs. |
| V-258237 / `SV-258237r1051256_rule` | CCI-000803 | PROPOSAL: absent function — no Kerberos authentication-to-module workflow in the reference HTTP image; IA-7 itself remains separately open. | Host/crypto owner inventories actual Kerberos and module use plus effective policy and validation evidence under decision 4; do not infer IA-7 NA from an absent FIPS claim. |

The V-258172 → [V-258171](../srg/red-hat-enterprise-linux-9-stig/rules/V-258171.md)
comparison uses the actual new file list and stricter mode, not just its shared
CCI-000171. Its exact current rule is `SV-258171r1262122_rule`. All other host
classifications remain evidence requests even where the image proposal says
absent function. No current finding or control is removed by this table.

### Decision-3 matrix extension: changed and added audit rules

The following rows identify changed RHEL audit rules from the committed per-rule
diff plus the two new audit rules. Each needs a host-owned row keyed by node/pool,
OS/kernel/architecture, exact source rule/CCI, configuration revision, persisted
and effective settings, event/collector proof and status. Use decision 9’s
platform-specific workflow; classify absent daemons/commands only with evidence.
No current setting is asserted for a live host. Audit-command changes require
checking the current check/fix text, not replaying an old command blindly.

| Current Group ID / exact rule ID | Current CCI(s), including unmapped findings | Required host-owned evidence focus |
| --- | --- | --- |
| [V-258037](../srg/red-hat-enterprise-linux-9-stig/rules/V-258037.md) / `SV-258037r1268225_rule` | CCI-000169 | RHEL 9 must enable Linux audit logging for the USBGuard daemon. Verify current persisted/effective settings and applicable event/collector behavior. |
| [V-258137](../srg/red-hat-enterprise-linux-9-stig/rules/V-258137.md) / `SV-258137r1102081_rule` | CCI-001493, CCI-001494, CCI-001495, CCI-001496 | RHEL 9 must use cryptographic mechanisms to protect the integrity of audit tools. Verify current persisted/effective settings and applicable event/collector behavior. |
| [V-258149](../srg/red-hat-enterprise-linux-9-stig/rules/V-258149.md) / `SV-258149r1155580_rule` | CCI-001851 | RHEL 9 must be configured to forward audit records via TCP to a different system or media from the system being audited via rsyslog. Verify current persisted/effective settings and applicable event/collector behavior. |
| [V-258156](../srg/red-hat-enterprise-linux-9-stig/rules/V-258156.md) / `SV-258156r1106364_rule` | CCI-001855 | RHEL 9 must take action when allocated audit record storage volume reaches 75 percent of the repository maximum audit record storage capacity. Verify current persisted/effective settings and applicable event/collector behavior. |
| [V-258157](../srg/red-hat-enterprise-linux-9-stig/rules/V-258157.md) / `SV-258157r1134932_rule` | CCI-001855 | RHEL 9 must notify the system administrator (SA) and information system security officer (ISSO) (at a minimum) when allocated audit record storage volume reaches 75 percent utilization. Verify current persisted/effective settings and applicable event/collector behavior. |
| [V-258158](../srg/red-hat-enterprise-linux-9-stig/rules/V-258158.md) / `SV-258158r1263516_rule` | CCI-001855 | RHEL 9 must take action when allocated audit record storage volume reaches 95 percent of the audit record storage capacity. Verify current persisted/effective settings and applicable event/collector behavior. |
| [V-258167](../srg/red-hat-enterprise-linux-9-stig/rules/V-258167.md) / `SV-258167r1155630_rule` | CCI-000162, CCI-000163, CCI-000164, CCI-001314 | RHEL 9 audit logs file must have mode 0600 or less permissive to prevent unauthorized access to the audit log. Verify current persisted/effective settings and applicable event/collector behavior. |
| [V-258171](../srg/red-hat-enterprise-linux-9-stig/rules/V-258171.md) / `SV-258171r1262122_rule` | CCI-000171 | RHEL 9 must allow only the information system security manager (ISSM) (or individuals or roles appointed by the ISSM) to select which auditable events are to be audited. Verify current persisted/effective settings and applicable event/collector behavior. |
| [V-258173](../srg/red-hat-enterprise-linux-9-stig/rules/V-258173.md) / `SV-258173r1101933_rule` | CCI-001464, CCI-001849 | RHEL 9 must allocate an audit_backlog_limit of sufficient size to capture processes that start prior to the audit daemon. Verify current persisted/effective settings and applicable event/collector behavior. |
| [V-258176](../srg/red-hat-enterprise-linux-9-stig/rules/V-258176.md) / `SV-258176r1155595_rule` | CCI-002233, CCI-002234 | RHEL 9 must audit uses of the "execve" system call. Verify current persisted/effective settings and applicable event/collector behavior. |
| [V-258177](../srg/red-hat-enterprise-linux-9-stig/rules/V-258177.md) / `SV-258177r1155597_rule` | CCI-000130, CCI-000135, CCI-000169, CCI-000172, CCI-002884 | RHEL 9 must audit all uses of the chmod, fchmod, and fchmodat system calls. Verify current persisted/effective settings and applicable event/collector behavior. |
| [V-258178](../srg/red-hat-enterprise-linux-9-stig/rules/V-258178.md) / `SV-258178r1155599_rule` | CCI-000130, CCI-000135, CCI-000169, CCI-000172, CCI-002884 | RHEL 9 must audit all uses of the chown, fchown, fchownat, and lchown system calls. Verify current persisted/effective settings and applicable event/collector behavior. |
| [V-258187](../srg/red-hat-enterprise-linux-9-stig/rules/V-258187.md) / `SV-258187r1155603_rule` | CCI-000130, CCI-000135, CCI-000169, CCI-000172, CCI-002884 | RHEL 9 must audit all uses of the rename, unlink, rmdir, renameat, and unlinkat system calls. Verify current persisted/effective settings and applicable event/collector behavior. |
| [V-258188](../srg/red-hat-enterprise-linux-9-stig/rules/V-258188.md) / `SV-258188r1155605_rule` | CCI-000130, CCI-000135, CCI-000169, CCI-000172, CCI-002884 | RHEL 9 must audit all uses of the truncate, ftruncate, creat, open, openat, and open_by_handle_at system calls. Verify current persisted/effective settings and applicable event/collector behavior. |
| [V-258189](../srg/red-hat-enterprise-linux-9-stig/rules/V-258189.md) / `SV-258189r1155607_rule` | CCI-000130, CCI-000135, CCI-000169, CCI-000172, CCI-002884 | RHEL 9 must audit all uses of the delete_module system call. Verify current persisted/effective settings and applicable event/collector behavior. |
| [V-258190](../srg/red-hat-enterprise-linux-9-stig/rules/V-258190.md) / `SV-258190r1155609_rule` | CCI-000130, CCI-000135, CCI-000169, CCI-000172, CCI-002884 | RHEL 9 must audit all uses of the init_module and finit_module system calls. Verify current persisted/effective settings and applicable event/collector behavior. |
| [V-258194](../srg/red-hat-enterprise-linux-9-stig/rules/V-258194.md) / `SV-258194r1262123_rule` | CCI-000130, CCI-000135, CCI-000169, CCI-000172, CCI-002884 | RHEL 9 must audit all uses of the gpasswd command. Verify current persisted/effective settings and applicable event/collector behavior. |
| [V-258198](../srg/red-hat-enterprise-linux-9-stig/rules/V-258198.md) / `SV-258198r1262124_rule` | CCI-000130, CCI-000135, CCI-000169, CCI-000172, CCI-002884 | RHEL 9 must audit all uses of the passwd command. Verify current persisted/effective settings and applicable event/collector behavior. |
| [V-258215](../srg/red-hat-enterprise-linux-9-stig/rules/V-258215.md) / `SV-258215r1155611_rule` | CCI-000130, CCI-000169, CCI-000172, CCI-002884 | Successful/unsuccessful uses of the umount system call in RHEL 9 must generate an audit record. Verify current persisted/effective settings and applicable event/collector behavior. |
| [V-258217](../srg/red-hat-enterprise-linux-9-stig/rules/V-258217.md) / `SV-258217r1210919_rule` | CCI-000018, CCI-000130, CCI-000135, CCI-000169, CCI-000172, CCI-001403, CCI-001404, CCI-001405, CCI-002130, CCI-000015, CCI-002884, CCI-002132 (unmapped) | RHEL 9 must generate audit records for all account creations, modifications, disabling, and termination events that affect /etc/sudoers. Verify current persisted/effective settings and applicable event/collector behavior. |
| [V-258218](../srg/red-hat-enterprise-linux-9-stig/rules/V-258218.md) / `SV-258218r1210920_rule` | CCI-000018, CCI-000130, CCI-000135, CCI-000169, CCI-000172, CCI-001403, CCI-001404, CCI-001405, CCI-002130, CCI-000015, CCI-002884, CCI-002132 (unmapped) | RHEL 9 must generate audit records for all account creations, modifications, disabling, and termination events that affect /etc/sudoers.d/directory. Verify current persisted/effective settings and applicable event/collector behavior. |
| [V-258219](../srg/red-hat-enterprise-linux-9-stig/rules/V-258219.md) / `SV-258219r1210921_rule` | CCI-000018, CCI-000130, CCI-000135, CCI-000169, CCI-000172, CCI-001403, CCI-001404, CCI-001405, CCI-002130, CCI-000015, CCI-002884, CCI-002132 (unmapped) | RHEL 9 must generate audit records for all account creations, modifications, disabling, and termination events that affect /etc/group. Verify current persisted/effective settings and applicable event/collector behavior. |
| [V-258220](../srg/red-hat-enterprise-linux-9-stig/rules/V-258220.md) / `SV-258220r1210922_rule` | CCI-000018, CCI-000130, CCI-000135, CCI-000169, CCI-000172, CCI-001403, CCI-001404, CCI-001405, CCI-002130, CCI-000015, CCI-002884, CCI-002132 (unmapped) | RHEL 9 must generate audit records for all account creations, modifications, disabling, and termination events that affect /etc/gshadow. Verify current persisted/effective settings and applicable event/collector behavior. |
| [V-258221](../srg/red-hat-enterprise-linux-9-stig/rules/V-258221.md) / `SV-258221r1262128_rule` | CCI-000018, CCI-000130, CCI-000135, CCI-000169, CCI-000172, CCI-001403, CCI-001404, CCI-001405, CCI-002130, CCI-000015, CCI-002884, CCI-002132 (unmapped) | RHEL 9 must generate audit records for all account creations, modifications, disabling, and termination events that affect /etc/security/opasswd. Verify current persisted/effective settings and applicable event/collector behavior. |
| [V-258222](../srg/red-hat-enterprise-linux-9-stig/rules/V-258222.md) / `SV-258222r1210924_rule` | CCI-000015, CCI-000018, CCI-000130, CCI-000135, CCI-000169, CCI-000172, CCI-001403, CCI-001404, CCI-001405, CCI-002130, CCI-002884, CCI-001683 (unmapped), CCI-001684 (unmapped), CCI-001685 (unmapped), CCI-001686 (unmapped), CCI-002132 (unmapped) | RHEL 9 must generate audit records for all account creations, modifications, disabling, and termination events that affect /etc/passwd. Verify current persisted/effective settings and applicable event/collector behavior. |
| [V-258223](../srg/red-hat-enterprise-linux-9-stig/rules/V-258223.md) / `SV-258223r1210925_rule` | CCI-000018, CCI-000130, CCI-000135, CCI-000169, CCI-000172, CCI-001403, CCI-001404, CCI-001405, CCI-002130, CCI-000015, CCI-002884, CCI-002132 (unmapped) | RHEL 9 must generate audit records for all account creations, modifications, disabling, and termination events that affect /etc/shadow. Verify current persisted/effective settings and applicable event/collector behavior. |
| [V-258224](../srg/red-hat-enterprise-linux-9-stig/rules/V-258224.md) / `SV-258224r1210926_rule` | CCI-000172, CCI-002884 | RHEL 9 must generate audit records for all account creations, modifications, disabling, and termination events that affect /var/log/faillock. Verify current persisted/effective settings and applicable event/collector behavior. |
| [V-258225](../srg/red-hat-enterprise-linux-9-stig/rules/V-258225.md) / `SV-258225r1210927_rule` | CCI-000130, CCI-000135, CCI-000169, CCI-000172, CCI-002884 | RHEL 9 must generate audit records for all account creations, modifications, disabling, and termination events that affect /var/log/lastlog. Verify current persisted/effective settings and applicable event/collector behavior. |
| [V-279936](../srg/red-hat-enterprise-linux-9-stig/rules/V-279936.md) / `SV-279936r1210929_rule` | CCI-000172 | RHEL 9 must audit any script or executable called by cron as root or by any privileged user. Verify current persisted/effective settings and applicable event/collector behavior. |
| [V-288832](../srg/red-hat-enterprise-linux-9-stig/rules/V-288832.md) / `SV-288832r1262053_rule` | CCI-000130 | RHEL 9 must audit all uses of the useradd command. Verify current persisted/effective settings and applicable event/collector behavior. |

For V-258189/V-258190, connect the host module unload/load evidence directly to
decision 9. For V-258171, also close the proposed V-258172 replacement comparison.
For command/path watches, prove path/function presence or absence; an absent
image command does not exclude the host command. For thresholds and file modes,
collect effective settings and use isolated fixtures for behavioral failure
checks; never fill a live audit filesystem to test a threshold. Preserve all
unmapped CCIs and limitations under question 12. This table records scope and
proof obligations, not completed host results.

## 12. RHEL CCIs without Rev 5 mappings

Owner decision 2026-11-29: KEEP all 26 unmapped RHEL CCI findings visible. Record an explicit source-mapping limitation in adoption evidence. Never infer a mapping from wording. Any later adoption of a newer authoritative CCI release must be a separately reviewed source update.

Twenty-six distinct CCIs have no Rev 5 mapping in the pinned CCI source. The crosswalk retains those findings. They are a source mapping problem, not permission to delete rules or invent mappings for the image or host.

**Recorded state:** Unmapped CCIs: CCI-000058, CCI-000192, CCI-000193, CCI-000194, CCI-000195, CCI-000196, CCI-000198, CCI-000199, CCI-000205, CCI-000767, CCI-000768, CCI-000770, CCI-000795, CCI-001619, CCI-001683, CCI-001684, CCI-001685, CCI-001686, CCI-001749, CCI-001814, CCI-001891, CCI-001942, CCI-001948, CCI-001991, CCI-002046, CCI-002132. Every affected Group ID is retained in `artifacts/crosswalk.json` and the generated finding index below.

**Options and consequences:**

1. Retain findings and record an explicit source limitation in the adoption/package evidence; no mapping override or test change.
2. Investigate a later authoritative CCI release as a separately reviewed source update in `artifacts/sources.json`; regenerate only if its verified data resolves mappings. No F5 change.

**Recommendation (not a review):** Retain and explicitly disposition the source limitation. Do not infer a control mapping from similar wording.

Exact RHEL unmapped-CCI finding index (current state: unresolved source mapping):

| CCI | Affected Group IDs |
| --- | --- |
| CCI-000058 | V-258019, V-258020, V-258021, V-258022 |
| CCI-000192 | V-258091, V-258097, V-258101, V-258111 |
| CCI-000193 | V-258097, V-258101, V-258102 |
| CCI-000194 | V-258101, V-258103 |
| CCI-000195 | V-258101, V-258112, V-258113, V-258114, V-258115 |
| CCI-000196 | V-258099, V-258100, V-258116, V-258117, V-258231, V-258233 |
| CCI-000198 | V-258104, V-258105 |
| CCI-000199 | V-258041, V-258042 |
| CCI-000205 | V-258101, V-258107 |
| CCI-000767 | V-257983, V-258121 |
| CCI-000768 | V-257983, V-258121 |
| CCI-000770 | V-257985, V-258121 |
| CCI-000795 | V-258049 |
| CCI-001619 | V-258101, V-258109 |
| CCI-001683 | V-258222 |
| CCI-001684 | V-258222 |
| CCI-001685 | V-258222 |
| CCI-001686 | V-258222 |
| CCI-001749 | V-257799, V-257819, V-257820, V-257821, V-257822, V-257825 |
| CCI-001814 | V-258151, V-258152 |
| CCI-001891 | V-257943, V-257944, V-257945 |
| CCI-001942 | V-258121 |
| CCI-001948 | V-257838, V-258122, V-258123, V-258124, V-258125, V-258126 |
| CCI-001991 | V-258131 |
| CCI-002046 | V-257945 |
| CCI-002132 | V-258217, V-258218, V-258219, V-258220, V-258221, V-258222, V-258223 |

## 13. IMG-T3 and RHEL/GPOS SCAP tailoring

Owner decision 2026-11-29: Build the pinned per-rule selection from the full GPOS V3R4 catalogue first, with justified host exclusions and Group IDs/CCIs attached. Decide any required IMG-T3 status only after reviewable image evidence. SCAP execution belongs only in hosted CI.

IMG-T3 remains a target. A RHEL host SCAP profile must be tailored against image functions and mapped back to GPOS; host-only tests cannot become image obligations through a source refresh. This also affects unresolved CM-6 and CM-6(1).

**Recorded state:** No agreed GPOS-derived selection; no benchmark evidence closing reference CM-6/CM-6(1). IMG-T3 is not required. Full GPOS V3R4 catalogue is the selection universe, not merely changed IDs.

**Options and consequences:**

1. Build a pinned per-rule selection with host exclusions justified and GPOS Group IDs/CCIs attached; later document it in reference SCAP tailoring and IMG-T3 guidance. No F5 change.
2. Keep IMG-T3 optional and CM-6/CM-6(1) research-required until that evidence is available. No tests change.

**Recommendation (not a review):** Prepare the selection first; decide any future required status only after reviewable image evidence. Run actual SCAP/image checks in existing hosted CI only.


### Pinned selection work order — not an executed SCAP assessment

Start from **all 202 GPOS V3R4 rules**, not just the changed rules. Register pin:
ZIP SHA-256 `2f39169c6e6640972eeee82c046f4af81c2c87c4134cc6cc57e8d46c864967e2`;
XCCDF `U_GPOS_SRG_V3R4_Manual-xccdf.xml`, SHA-256
`e554d4278ddaea582343bee66185fa9e47da71f97e49c027e4fd5e01e8abcd4f`.
The [rendered catalogue](../srg/general-purpose-operating-system-srg/README.md)
and `artifacts/crosswalk.json` supply exact Group IDs and CCIs for the ledger.

For each row, record Group ID, rule ID, CCIs, proposed image/host scope and
reason, retained requirement or justified host exclusion, exact candidate SCAP
rule/profile ID and benchmark/content digest, evidence method, and any mapping
gap. Pin the selected SCAP Security Guide/RHEL profile independently before
execution; a product rule with similar text is not an established GPOS mapping.
Host exclusions must point to decision 3/9 evidence ownership, not be copied
from a host profile into an image exemption. Preserve requirements with no
available automated SCAP rule as explicit evidence gaps.

This decision records the selection-first work order, not a completed 202-row
selection or unavailable SCAP identifiers. No benchmark is acquired and no SCAP
scan runs here. Build and review the ledger before changing IMG-T3 status;
execute any later image/SCAP qualification only in hosted CI, with the applicable
native amd64/arm64 evidence. IMG-T3 stays a target and CM-6/CM-6(1) remain open.

## 14. AU-10 non-repudiation

Owner decision 2026-11-29: DEFERRED. Break AU-10 down into separate questions for every associated rule/CCI and boundary, stating current reference-image behavior, evidence needed, options and recommendations clearly marked as proposals. This is not a review or an origination change.

Anonymous HTTP does not automatically settle all non-repudiation needs. Release signing concerns the produced image; it does not identify the actor behind a request. The current statement combines these two boundaries and needs a deliberate reading.

**Recorded state:** Reference AU-10 is unreviewed `not-applicable`; its statement cites IMG-22 for release non-repudiation. Exact associated rules/CCIs are on [AU-10](../crosswalk/controls/au-10.md).

**Options and consequences:**

1. Retain `not-applicable` for the anonymous runtime with a narrowly scoped rationale; later clarify `decisions.json` statement to distinguish signed release evidence. No F5 change.
2. If application actions require attributable proof, later change AU-10 origination/rationale/statement to the responsible image or inherited service and supply evidence. No F5 change.
3. Leave this decision unreviewed pending the application owner’s requirements. F5 unchanged.

**Recommendation (not a review):** Confirm whether any runtime action requires attribution before retaining the current determination. Release provenance alone cannot answer that question.


### AU-10 granular questions — all DEFERRED, recommendations are proposals

The current [AU-10 crosswalk](../crosswalk/controls/au-10.md) contains exactly
**three Group IDs, each with CCI-000166**, reaching AU-10. The rows below keep
their source-specific questions separate. ASD and Database are conditional
reference-only sources; listing their rules does not newly adopt them for the
reference image. The Application Server draft conservatively proposes `applies`
for V-204715, but that is not an owner-confirmed rule or source determination.

The evidence baseline is the reference image in this repository, not the
separate Datopsis application images. Its
[nginx configuration](../../examples/reference-web-server/rootfs/etc/nginx/nginx.conf)
serves static content via `try_files`, exposes no application login/admin
endpoint, and sends access/error output to stdout/stderr. It provides no
configured authenticated actor identifier, signed request/receipt, or per-record
signature. No collected-log integrity or actor-attribution evidence was supplied
by this documentation task.

| Sub-question / exact associated rule | CCI / boundary | What the reference image does today | Evidence that would answer this question |
| --- | --- | --- | --- |
| 14A — [V-222438](../srg/application-security-and-development-stig/rules/V-222438.md), `SV-222438r1263542_rule`, APSC-DV-000590: which application actions require non-repudiation, and are digital signatures required for them? | CCI-000166 / AU-10; **request/actor attribution** and organization-defined application actions. Release provenance is only relevant if release actions are explicitly part of this application requirement. | Static anonymous HTTP; no application-user signing or receipt workflow. The current control rationale says no individual actor exists, but that is not an explicit organization-approved definition of required actions. | Application design/mission/data-sensitivity statement defining required services/commands, or explicitly stating that user non-repudiation services are not part of the design as the rule’s check permits; administrator explanation and isolated signature demonstration if required. |
| 14B — [V-204715](../srg/application-server-srg/rules/V-204715.md), `SV-204715r960864_rule`, SRG-APP-000080-AS-000045: how are application deployment/admin and other defined actor actions attributable? | CCI-000166 / AU-10; **request/actor attribution**, including deployment/administrative actions described by this source. **Release provenance** may contribute to a specifically defined deployment action; it does not cover every actor action. | No in-image management interface or hosted application runtime. Platform administrators perform deployments outside the image. The source profile remains `applies: false`, unreviewed; the V-204715 `applies` row is only a conservative draft. | Named action/actor inventory, exact image/platform boundary, identity-to-action binding and protected records for deployment/admin actions; where release evidence is used, verify the exact digest, workflow identity and its link to the relevant actor/action. Resolve source-level scope explicitly rather than borrowing the ASD rule’s NA wording. |
| 14C — [V-206522](../srg/database-srg/rules/V-206522.md), `SV-206522r960864_rule`, SRG-APP-000080-DB-000063: can each defined database action be bound to an individual, including behind shared application logins? | CCI-000166 / AU-10; **request/actor attribution** for data create/modify/delete and **audit-record integrity** as supporting evidence. A shared service credential alone does not identify the individual. | This reference image contains no DBMS, application data tables, or database audit configuration; it cannot pass end-user identity into a database it does not use. External log storage is platform scope and is not an in-image DBMS. | Component/data-flow inventory establishing no DBMS function for this component, or (for a real database/application path) defined protected actions, propagated user identity, table audit fields, effective DBMS auditing and an isolated shared-account trace from actor through commit to retained record. |

#### 14A options — application services and commands

1. **Proposal:** document a design with no application-user non-repudiation
   service, backed by explicit organization/application scope. If confirmed by
   the owner, that can support this rule’s stated NA condition; anonymous traffic
   alone is not the required design record.
2. **Proposal:** identify specific commands/messages/receipts requiring
   non-repudiation, implement the necessary actor binding/signature service in
   the application or a documented upstream layer, and demonstrate it in an
   isolated fixture. Logging a request does not itself supply that service.
3. **Proposal:** leave scope and this rule undecided until the design authority
   defines the actions. No source/profile/control value changes in this task.

**Recommendation — proposal only:** ask the design authority to enumerate
required application actions first, or explicitly document their absence under
the rule’s own check. Retain the deferral until that answer is evidenced; do not
batch-confirm AU-10 from the current no-account rationale.

#### 14B options — application-server and deployment actors

1. **Proposal:** document the absent in-image management/runtime function and
   assign actual deployment/admin attribution to the platform and release
   owners, with action-specific evidence; resolve whether the Application Server
   source/rule fits this component rather than claiming a universal exclusion.
2. **Proposal:** if the component performs an applicable actor action, retain
   it as an image/application obligation and demonstrate identity/action binding,
   protected record retention and any required signatures across its boundary.
3. **Proposal:** leave the current conservative draft unresolved while asking
   which deployment/admin events must be protected against repudiation.

**Recommendation — proposal only:** distinguish the platform deployment actor
from an anonymous HTTP client. Ask for the platform action/identity evidence and
resolve V-204715 on its own wording; a similar CCI or a release signature cannot
supply a blanket `covered-by` or a completed source exclusion.

#### 14C options — database actors and shared logins

1. **Proposal:** document absent DBMS function for this static component only;
   retain database obligations with actual database/application components.
2. **Proposal:** where a real request-to-database path exists, require individual
   identity propagation through shared service logins, audit fields and protected
   retained records; demonstrate representative create/modify/delete operations
   in an isolated fixture. A database service account identifies the service,
   not automatically the person making the request.
3. **Proposal:** defer where the component/data-flow inventory is incomplete;
   never copy the static server’s conclusion into PostgreSQL or another image.

**Recommendation — proposal only:** pursue the absent-function evidence for this
reference component, while explicitly assigning any real DB path to its owners.
This does not decide the overall AU-10 control or approve the Database source.

### Supporting boundary questions — not additional AU-10 crosswalk rules

The three associated rules above are the complete crosswalk set. The following
two questions clarify evidence that the existing reference decision mixes into
AU-10; they do **not** invent extra rule IDs or CCI mappings.

| Sub-question | Boundary | What exists today | Evidence needed |
| --- | --- | --- | --- |
| 14D — what does release signing actually establish? | **Release provenance**, separate from runtime request attribution. No separate AU-10 rule/CCI is asserted for IMG-22. | The unreviewed AU-10 statement says non-repudiation of image production is met at release. The [release workflow](../../.github/workflows/reference-image.yml) contains recursive index/manifest signing, SBOM attestation and build-provenance steps; their presence is not evidence of a successful, verified release. | Actual release index and architecture digests, signature/attestation verification against intended issuer/workflow identity, repository/source/run binding, and any required link to an individual authorizer. A workflow identity must not be presented as proof of a particular human’s runtime action. |
| 14E — can an attributed event be altered, removed or detached from its actor? | **Audit-record integrity**, supporting any required attribution; separate from proving who acted. No additional AU-10 CCI join is introduced. | Request/error streams are generated; no per-event cryptographic binding or protected central-store evidence is established here. PLT-09 defines central collection; decision 1 requires collector/interval proof and decision 9 requires platform-specific evidence. | Effective collection path, actor/event identifiers and timestamps, controlled write/read/admin access, retention/change evidence and any design-required integrity/signature mechanism; demonstrate alteration/deletion detection or prevention in an isolated fixture. An immutable anonymous record still lacks an authenticated individual. |

#### 14D options — release provenance

1. **Proposal:** scope IMG-22 evidence to artifact origin/integrity and maintain
   it separately from runtime AU-10 attribution; later correct the mixed control
   statement only after the owner chooses its intended scope.
2. **Proposal:** if a defined deployment/release action itself needs
   non-repudiation, connect its verified artifact provenance to the required
   individual authorization/action records; record the exact claim boundary.
3. **Proposal:** defer that claim until actual release artifacts and the intended
   actor assurance are available; workflow code alone is not a passing result.

**Recommendation — proposal only:** use option 1 as the evidence boundary,
adding option 2 only for explicitly defined actions. Do not treat the existing
unreviewed “met at release” wording as a settled AU-10 result.

#### 14E options — audit integrity

1. **Proposal:** use platform-owned protected collection/retention with explicit
   identity/event binding where required; retain the decision-1 and decision-9
   evidence links without claiming stdout completes them.
2. **Proposal:** where the design requires stronger event-level proof, specify
   cryptographic record binding or signatures and controlled key ownership, then
   verify them independently of storage permissions in an isolated fixture.
3. **Proposal:** leave the integrity evidence gap open until the actual collector
   and retention design are known; do not infer it from TLS or image signing.

**Recommendation — proposal only:** obtain the platform’s concrete event,
identity and integrity evidence first. Apply stronger cryptographic mechanisms
only when required by the chosen design, and keep any module-validation claim
under decision 4. Integrity supports attribution; neither alone settles AU-10.

**Decision status after this breakdown:** AU-10 remains **DEFERRED**. Its
`not-applicable` origination and statement in the existing control decisions are
unchanged and unreviewed. The owner must decide 14A–14E separately before any
later control statement or determination is amended. No review metadata is
recorded, no applicability proposal is promoted, and no failing test is cleared.

## 15. TLS-dependent control readings

SC-8, SC-8(1), SC-23 and AC-17(2) rest on a deployment mounting TLS configuration, certificates and keys. Plain HTTP on 8080 is the default; support for TLS does not prove an actual deployment uses it. Platform termination also needs an explicit trust boundary.

**Recorded state:** All four reference entries are unreviewed `deployment-configured`. IMG-16/IMG-17 cover mount behavior, with an open IMG-16 key-permission deviation. See their control pages for exact crosswalk rule/CCI sets.

**Options and consequences:**

1. Retain deployment-configured with named termination boundary and mounted-TLS or ingress evidence in package and decision statements; no F5 change.
2. Require TLS in the selected deployment and update configuration/requirements/evidence after owner direction; do not claim that optional smoke coverage alone proves it. No F5 change.
3. Keep the four reviews pending until deployment is specified. No tests become green.

**Recommendation (not a review):** Retain only with explicit deployment conditions and owner responsibility. Revisit AC-17(2)’s remote-access scope separately from ordinary HTTP transmission.

## 16. SC-10 connection timeout

The shipped nginx configuration sets no keepalive timeout, while the reference SC-10 statement assumes idle connections close at nginx’s timeout. An inherited default is not a recorded deployment setting, and HTTP connections differ from authenticated user sessions.

**Recorded state:** Reference SC-10 is unreviewed `deployment-configured`; AC-12 also mentions that timeout. `examples/reference-web-server/rootfs/etc/nginx/nginx.conf` has no explicit keepalive timeout. [SC-10 crosswalk](../crosswalk/controls/sc-10.md) provides rule/CCI scope.

**Options and consequences:**

1. Keep deployment-configured only after documenting and evidencing an effective timeout; later correct SC-10/AC-12 statements as needed. No F5 change.
2. Choose an explicit timeout in nginx configuration and verify it in the existing hosted runtime tests; later update statements and requirements to match. No F5 change.
3. Leave SC-10 unreviewed pending a justified timeout choice. No tests become green.

**Recommendation (not a review):** Do not review the existing claim unchanged without effective-configuration evidence. Ask for the timeout requirement before picking a value.

## 17. Review the 57 existing reference decisions in batches

These control answers were already unreviewed before the DISA refresh. They describe a static anonymous server, not a template determination for every application. Reusing a no-accounts answer for token validation, API keys or authorization would give the wrong ownership.

**Recorded state:** All 57 entries in `examples/reference-web-server/decisions.json` have null review fields. The inventory below preserves exact current originations: 38 not-applicable, 11 deployment-configured, 3 image-owned, 5 research-required. Grouping here follows the actual data, not the older roadmap’s approximate category counts.

**Options and consequences:**

1. Owner confirms individual existing determinations after examining evidence; later records genuine reviews through the normal process. This addresses review-based release eligibility, not F5.
2. Owner amends selected origination/rationale/statement/criteria fields in `decisions.json`, then regenerates component/control statements and inspection material with existing tooling as needed. No F5 change.
3. Keep selected rows open rather than invent evidence; research-required remains unresolved even if its description is reviewed. No tests become green.

**Recommendation (not a review):** Use the table batches after the CAT I and source questions. Pull AU-10, TLS, SC-10 and IA-7 out for their individual questions first; confirm only the remainder in batches.

### Batch A: account and identity exclusions (33)

| Control | Current determination | Recommendation (not a review) |
| --- | --- | --- |
| [AC-2](../crosswalk/controls/ac-2.md) | `not-applicable`; unreviewed | Retain only after confirming no accounts, credential verification or authorization; runtime UID belongs to platform. |
| [AC-2(1)](../crosswalk/controls/ac-2.1.md) | `not-applicable`; unreviewed | Retain only after confirming no accounts, credential verification or authorization; runtime UID belongs to platform. |
| [AC-2(2)](../crosswalk/controls/ac-2.2.md) | `not-applicable`; unreviewed | Retain only after confirming no accounts, credential verification or authorization; runtime UID belongs to platform. |
| [AC-2(3)](../crosswalk/controls/ac-2.3.md) | `not-applicable`; unreviewed | Retain only after confirming no accounts, credential verification or authorization; runtime UID belongs to platform. |
| [AC-2(4)](../crosswalk/controls/ac-2.4.md) | `not-applicable`; unreviewed | Retain only after confirming no accounts, credential verification or authorization; runtime UID belongs to platform. |
| AC-2(5) | `not-applicable`; unreviewed | Retain only after confirming no accounts, credential verification or authorization; runtime UID belongs to platform. |
| [AC-2(11)](../crosswalk/controls/ac-2.11.md) | `not-applicable`; unreviewed | Retain only after confirming no accounts, credential verification or authorization; runtime UID belongs to platform. |
| AC-2(12) | `not-applicable`; unreviewed | Retain only after confirming no accounts, credential verification or authorization; runtime UID belongs to platform. |
| AC-6(1) | `not-applicable`; unreviewed | Retain only after confirming no accounts, credential verification or authorization; runtime UID belongs to platform. |
| AC-6(2) | `not-applicable`; unreviewed | Retain only after confirming no accounts, credential verification or authorization; runtime UID belongs to platform. |
| AC-6(3) | `not-applicable`; unreviewed | Retain only after confirming no accounts, credential verification or authorization; runtime UID belongs to platform. |
| AC-6(5) | `not-applicable`; unreviewed | Retain only after confirming no accounts, credential verification or authorization; runtime UID belongs to platform. |
| [AC-6(9)](../crosswalk/controls/ac-6.9.md) | `not-applicable`; unreviewed | Retain only after confirming no accounts, credential verification or authorization; runtime UID belongs to platform. |
| [AC-7](../crosswalk/controls/ac-7.md) | `not-applicable`; unreviewed | Retain only after confirming no accounts, credential verification or authorization; runtime UID belongs to platform. |
| [AC-8](../crosswalk/controls/ac-8.md) | `not-applicable`; unreviewed | Retain only after confirming no accounts, credential verification or authorization; runtime UID belongs to platform. |
| [AC-10](../crosswalk/controls/ac-10.md) | `not-applicable`; unreviewed | Retain only after confirming no accounts, credential verification or authorization; runtime UID belongs to platform. |
| [AC-12](../crosswalk/controls/ac-12.md) | `not-applicable`; unreviewed | Confirm absent user sessions; reconcile timeout wording (question 16). |
| [IA-2](../crosswalk/controls/ia-2.md) | `not-applicable`; unreviewed | Retain only after confirming no accounts, credential verification or authorization; runtime UID belongs to platform. |
| [IA-2(1)](../crosswalk/controls/ia-2.1.md) | `not-applicable`; unreviewed | Retain only after confirming no accounts, credential verification or authorization; runtime UID belongs to platform. |
| [IA-2(2)](../crosswalk/controls/ia-2.2.md) | `not-applicable`; unreviewed | Retain only after confirming no accounts, credential verification or authorization; runtime UID belongs to platform. |
| [IA-2(5)](../crosswalk/controls/ia-2.5.md) | `not-applicable`; unreviewed | Retain only after confirming no accounts, credential verification or authorization; runtime UID belongs to platform. |
| [IA-2(8)](../crosswalk/controls/ia-2.8.md) | `not-applicable`; unreviewed | Retain only after confirming no accounts, credential verification or authorization; runtime UID belongs to platform. |
| [IA-2(12)](../crosswalk/controls/ia-2.12.md) | `not-applicable`; unreviewed | Retain only after confirming no accounts, credential verification or authorization; runtime UID belongs to platform. |
| IA-4 | `not-applicable`; unreviewed | Retain only after confirming no accounts, credential verification or authorization; runtime UID belongs to platform. |
| IA-4(4) | `not-applicable`; unreviewed | Retain only after confirming no accounts, credential verification or authorization; runtime UID belongs to platform. |
| [IA-5(1)](../crosswalk/controls/ia-5.1.md) | `not-applicable`; unreviewed | Retain only after confirming no accounts, credential verification or authorization; runtime UID belongs to platform. |
| [IA-5(2)](../crosswalk/controls/ia-5.2.md) | `not-applicable`; unreviewed | Retain only after confirming no accounts, credential verification or authorization; runtime UID belongs to platform. |
| [IA-6](../crosswalk/controls/ia-6.md) | `not-applicable`; unreviewed | Retain only after confirming no accounts, credential verification or authorization; runtime UID belongs to platform. |
| [IA-8](../crosswalk/controls/ia-8.md) | `not-applicable`; unreviewed | Retain only after confirming no accounts, credential verification or authorization; runtime UID belongs to platform. |
| [IA-8(1)](../crosswalk/controls/ia-8.1.md) | `not-applicable`; unreviewed | Retain only after confirming no accounts, credential verification or authorization; runtime UID belongs to platform. |
| [IA-8(2)](../crosswalk/controls/ia-8.2.md) | `not-applicable`; unreviewed | Retain only after confirming no accounts, credential verification or authorization; runtime UID belongs to platform. |
| [IA-8(4)](../crosswalk/controls/ia-8.4.md) | `not-applicable`; unreviewed | Retain only after confirming no accounts, credential verification or authorization; runtime UID belongs to platform. |
| [IA-11](../crosswalk/controls/ia-11.md) | `not-applicable`; unreviewed | Retain only after confirming no accounts, credential verification or authorization; runtime UID belongs to platform. |

### Batch B: deployment choices (11)

| Control | Current determination | Recommendation (not a review) |
| --- | --- | --- |
| [AC-3](../crosswalk/controls/ac-3.md) | `deployment-configured`; unreviewed | Retain with named deployment responsibility and configuration evidence. |
| AC-14 | `deployment-configured`; unreviewed | Retain with named deployment responsibility and configuration evidence. |
| [AC-17(2)](../crosswalk/controls/ac-17.2.md) | `deployment-configured`; unreviewed | Confirm remote-access scope and TLS boundary (question 15). |
| [AU-3(1)](../crosswalk/controls/au-3.1.md) | `deployment-configured`; unreviewed | Retain with named deployment responsibility and configuration evidence. |
| [IA-5](../crosswalk/controls/ia-5.md) | `deployment-configured`; unreviewed | Retain with named deployment responsibility and configuration evidence. |
| [IA-5(6)](../crosswalk/controls/ia-5.6.md) | `deployment-configured`; unreviewed | Retain with named deployment responsibility and configuration evidence. |
| [SC-8](../crosswalk/controls/sc-8.md) | `deployment-configured`; unreviewed | Require actual deployment TLS/termination evidence (question 15). |
| [SC-8(1)](../crosswalk/controls/sc-8.1.md) | `deployment-configured`; unreviewed | Require actual deployment TLS/termination evidence (question 15). |
| [SC-10](../crosswalk/controls/sc-10.md) | `deployment-configured`; unreviewed | Resolve effective timeout in question 16. |
| SC-18 | `deployment-configured`; unreviewed | Retain with named deployment responsibility and configuration evidence. |
| [SC-23](../crosswalk/controls/sc-23.md) | `deployment-configured`; unreviewed | Confirm TLS/session authenticity boundary (question 15). |

### Batch C: image logging (3)

| Control | Current determination | Recommendation (not a review) |
| --- | --- | --- |
| AU-2 | `image-owned`; unreviewed | Retain IMG-19 scope; verify request/error output and required fields in hosted evidence. |
| [AU-3](../crosswalk/controls/au-3.md) | `image-owned`; unreviewed | Retain IMG-19 scope; verify request/error output and required fields in hosted evidence. |
| [AU-12](../crosswalk/controls/au-12.md) | `image-owned`; unreviewed | Retain IMG-19 scope; verify request/error output and required fields in hosted evidence. |

### Batch D: deliberately unresolved (5)

| Control | Current determination | Recommendation (not a review) |
| --- | --- | --- |
| [CM-6](../crosswalk/controls/cm-6.md) | `research-required`; unreviewed | Retain research-required until evidence exists; review is not closure. |
| CM-6(1) | `research-required`; unreviewed | Retain research-required until evidence exists; review is not closure. |
| [SC-13](../crosswalk/controls/sc-13.md) | `research-required`; unreviewed | Retain research-required until evidence exists; review is not closure. |
| [SI-10](../crosswalk/controls/si-10.md) | `research-required`; unreviewed | Retain research-required until evidence exists; review is not closure. |
| [SI-11](../crosswalk/controls/si-11.md) | `research-required`; unreviewed | Retain research-required until evidence exists; review is not closure. |

### Batch E: remaining exclusions (5)

| Control | Current determination | Recommendation (not a review) |
| --- | --- | --- |
| [AU-10](../crosswalk/controls/au-10.md) | `not-applicable`; unreviewed | Decide question 14 before confirming. |
| [IA-7](../crosswalk/controls/ia-7.md) | `not-applicable`; unreviewed | Reassess module boundary and question 4; do not batch-confirm. |
| SI-4(10) | `not-applicable`; unreviewed | Reconsider inherited platform monitoring versus not-applicable; cite PLT-16. |
| SI-8 | `not-applicable`; unreviewed | Retain only for this image’s documented absent function. |
| SI-8(2) | `not-applicable`; unreviewed | Retain only for this image’s documented absent function. |

For exact control-to-rule/CCI sets, each linked control page is the generated
join. A control without a linked page has no current DISA crosswalk page;
its decision still exists. `decisions.json` stores a control ID rather than
an individual CCI.
Batch counts describe this inventory only. In particular, IA-7 is not part of
the no-account batch and SI-4(10) needs its inheritance wording reconsidered.

## 18. Second reading of 125 baseline determinations

Baseline determinations affect every adopting image; they are distinct from the 57 reference-image answers. Nine controls are image-owned by judgment rather than mechanical derivation, making their evidence and boundaries a useful first batch.

**Recorded state:** `artifacts/control-determinations.json` contains 125 judgments awaiting a second reader. Start AC-6, CM-2, CM-2(2), CM-2(3), CM-8, CM-8(1), CM-8(2), CM-11, SI-7(15); exact rules/CCIs are in their crosswalk pages.

**Options and consequences:**

1. Review the nine first, then the other 116, retaining justified determinations; record owner findings in the normal baseline review artifact. No F5 change.
2. Amend a disputed determination only after tracing affected baseline/standard/component evidence and regenerate dependent material. Existing consistency checks must remain intact; no F5 change.

**Recommendation (not a review):** Review the nine first; do not let adoption or reference-image decisions substitute for a baseline second reading.

## 19. ADR-0008 and tightened supply-chain criteria

ADR-0008 remains proposed although its implementation is merged. It tightens locked retrieval, independent signing-key fingerprints, acquisition-material exclusion, architecture-specific exceptions and pipeline policy. Those choices apply to image supply chains, not host STIG compliance.

**Recorded state:** `docs/adr/0008-retrieve-by-locked-location-and-hold-the-pipeline-to-the-standard.md` is proposed. IMG-02/03/05/26 are tightened and IMG-35 added; no new CCI or DISA Group ID is introduced by the ADR.

**Options and consequences:**

1. Owner accepts the proposal through the normal ADR process; later update ADR status only following that decision, keeping security gates. No F5 change.
2. Owner requests specific amendments; document them and assess affected criteria and evidence before implementation, preserving all gates. No F5 change.
3. Leave proposed while retaining existing implementation and list the unresolved rationale. No tests become green.

**Recommendation (not a review):** Ask whether the owner accepts the documented supply-chain rationale; do not infer acceptance from merged code or green tests.

## 20. Release-upgrade review process and adjacent-release probes

Pinned-byte verification detects changed bytes, not a newer package served alongside an old one. The per-rule diff is useful because it separates mechanical adoption from applicability judgment. This is draft maintenance guidance, not a new adoption gate.

**Recorded state:** The roadmap leaves upgrade review and adjacent-release discovery open. Existing verifier checks pins; this worksheet adds no jobs, requirements, or CCI mappings.

**Options and consequences:**

1. Use the existing per-rule diff, a source decision and a separate owner applicability review for future upgrades; later document that process in adoption guidance. No F5 change.
2. Add an informational adjacent-release report to the existing weekly workflow after designing bounded probes; retain digest verification and avoid automatic adoption. No F5 change.
3. Defer automation and keep manual reports with explicit search limits. No tests become green.

**Recommendation (not a review):** Document the separate source and applicability decisions first; treat any future probe as informational and preserve the draft-reference posture.

## 21. Additional references: CIS, Kubernetes and prose mappings

The roadmap seeks licensed CIS references, rendering of the pinned Kubernetes STIG and countermeasure mappings for three prose guides. These extend reference coverage; they do not make platform checks universal image obligations.

**Recorded state:** CIS benchmarks are not obtained/rendered; Kubernetes V2R6 is pinned but not rendered. NIST IR 8176, DISA Container Image Creation and Deployment Guide, and NSA/CISA Kubernetes Hardening Guide lack the proposed complete mappings. No new local rule/CCI determination exists.

**Options and consequences:**

1. Prioritize Kubernetes rendering and prose mappings as later reference work; retain exact source IDs and ownership and use existing generators. No F5 change.
2. Obtain CIS identifiers/digests through a licensed account holder and cite only as permitted; never render restricted benchmark text. No F5 change.
3. Defer these optional coverage tasks without changing current determinations. No tests become green.

**Recommendation (not a review):** Prioritize freely renderable pinned references; obtain CIS only through an authorized holder. This worksheet does not request downloads or impose new tests.

## 22. Publication choices

The package and catalogues can be consumed in repositories or published. Publishing does not change the image/host responsibility boundary or provide compliance evidence, but it determines where owners read versioned assessments.

**Recorded state:** Package 6 leaves both cyber-package publication and catalogue/site publication open. Current reference package is committed; badges publish from a branch. No Group ID/CCI is introduced.

**Options and consequences:**

1. Keep the repository as the versioned reference for both; document that choice in adoption/publication guidance. No F5 change.
2. Publish one or both as versioned artifacts/site after owner chooses audience and maintenance; retain digest/revision binding and existing checks. No F5 change.

**Recommendation (not a review):** Keep repository consumption until the owner identifies an audience needing publication; decide package and catalogue destinations independently.

## 23. Optional adoption improvements and deployment evidence

The roadmap lists input/lock separation, scheduled candidate locks, reproducibility, Restricted Pod Security/OpenShift execution, key-permission refusal, hooks, Scorecard, published-digest scans and a control-coverage badge. These are future work choices; several would produce missing image/platform evidence, but documentation cannot make them complete.

**Recorded state:** IMG-04 evidence, IMG-16 key-permission handling, IMG-31 deployments, IMG-T2 reproducibility and future IMG-T3 remain open as documented. No new SRG applicability or review state follows from adoption.

**Options and consequences:**

1. Prioritize existing evidence gaps (IMG-04, IMG-16, IMG-31) in separate implementation work; use existing hosted jobs for builds/scans/runtime/both architectures. No F5 change.
2. Prioritize reproducibility or lock generation if that is the owner’s next objective; preserve lock verification, signing, architecture gates and reproducibility claims only after evidence. No F5 change.
3. Defer optional hooks, badges and extra tooling while resolving owner reviews first. No tests become green.

**Recommendation (not a review):** Finish the present owner decisions first, then choose one evidence gap. Do not add dependencies, rerun expensive checks or modify download code for this documentation-only task; acquisition already has bounded retries.

## 24. Repository guardrails and documentation tooling

The remaining roadmap choices include branch protection, link checking and Markdown linting. They concern repository maintenance, not applicability or compliance. This task explicitly forbids GitHub settings changes and weakening gates.

**Recorded state:** The roadmap lists these as open; no policy or setting is changed here. There are no rule IDs/CCIs for these maintenance choices.

**Options and consequences:**

1. Keep current settings and checks; later propose documentation-only tooling using existing dependencies where possible. No F5 change.
2. Owner handles any future settings decision separately; do not change GitHub settings, secrets or permissions in this task. No tests become green.

**Recommendation (not a review):** Leave settings untouched and consider link/lint tooling only in a separately scoped change. None is a condition for using this draft reference.

## Exact rule/CCI index for control interpretation questions

These are current catalogue joins, not additional determinations. A control
may have no rule in one source; absence of a join does not waive that control.

| Source | Control | Group ID / exact rule ID | CCI |
| --- | --- | --- | --- |
| disa-application-server-srg | ac-17.2 | V-204709 / `SV-204709r960759_rule` | CCI-000068 |
| disa-application-server-srg | ac-17.2 | V-204710 / `SV-204710r960762_rule` | CCI-001453 |
| disa-application-server-srg | au-10 | V-204715 / `SV-204715r960864_rule` | CCI-000166 |
| disa-application-server-srg | ia-7 | V-204758 / `SV-204758r1265176_rule` | CCI-000803 |
| disa-application-server-srg | sc-23 | V-204762 / `SV-204762r1043178_rule` | CCI-001184 |
| disa-application-server-srg | sc-8 | V-204816 / `SV-204816r961632_rule` | CCI-002418 |
| disa-application-server-srg | sc-8 | V-204817 / `SV-204817r961632_rule` | CCI-002418 |
| disa-application-server-srg | sc-8.1 | V-204818 / `SV-204818r1137581_rule` | CCI-002421 |
| disa-application-server-srg | sc-13 | V-204831 / `SV-204831r1137582_rule` | CCI-002450 |
| disa-application-server-srg | sc-13 | V-204832 / `SV-204832r1265188_rule` | CCI-002450 |
| disa-application-server-srg | sc-13 | V-240925 / `SV-240925r1117186_rule` | CCI-002450 |
| disa-gpos-srg | ac-17.2 | V-203603 / `SV-203603r1268222_rule` | CCI-000068 |
| disa-gpos-srg | ia-7 | V-203649 / `SV-203649r1268232_rule` | CCI-000803 |
| disa-gpos-srg | sc-10 | V-203659 / `SV-203659r970703_rule` | CCI-001133 |
| disa-gpos-srg | ac-17.2 | V-203669 / `SV-203669r1268237_rule` | CCI-001453 |
| disa-gpos-srg | sc-13 | V-203739 / `SV-203739r987791_rule` | CCI-002450 |
| disa-gpos-srg | sc-8 | V-203748 / `SV-203748r958908_rule` | CCI-002418 |
| disa-gpos-srg | sc-8.1 | V-203749 / `SV-203749r1117271_rule` | CCI-002421 |
| disa-gpos-srg | sc-13 | V-203776 / `SV-203776r1137699_rule` | CCI-002450 |
| disa-gpos-srg | sc-8 | V-252688 / `SV-252688r1268254_rule` | CCI-002418 |
| disa-gpos-srg | sc-13 | V-278975 / `SV-278975r1137702_rule` | CCI-002450 |
| disa-web-server-srg | ac-17.2 | V-206352 / `SV-206352r960759_rule` | CCI-000068 |
| disa-web-server-srg | ac-17.2 | V-206353 / `SV-206353r960762_rule` | CCI-001453 |
| disa-web-server-srg | ia-7 | V-206390 / `SV-206390r961050_rule` | CCI-000803 |
| disa-web-server-srg | ia-7 | V-206391 / `SV-206391r961050_rule` | CCI-000803 |
| disa-web-server-srg | sc-8 | V-206434 / `SV-206434r961632_rule` | CCI-002418 |
| disa-web-server-srg | sc-8 | V-206435 / `SV-206435r961632_rule` | CCI-002418 |
| disa-web-server-srg | sc-8 | V-206436 / `SV-206436r961632_rule` | CCI-002418 |
| disa-web-server-srg | sc-8 | V-206437 / `SV-206437r961632_rule` | CCI-002418 |
| disa-web-server-srg | sc-8 | V-206438 / `SV-206438r961632_rule` | CCI-002418 |
| disa-web-server-srg | sc-8 | V-206439 / `SV-206439r961632_rule` | CCI-002418 |
| disa-web-server-srg | sc-8 | V-206440 / `SV-206440r961632_rule` | CCI-002418 |
| disa-web-server-srg | sc-13 | V-239371 / `SV-239371r1117186_rule` | CCI-002450 |
| disa-web-server-srg | sc-23 | V-264360 / `SV-264360r1043178_rule` | CCI-001184 |
| disa-web-server-srg | sc-23 | V-264361 / `SV-264361r1067566_rule` | CCI-001184 |
| disa-web-server-srg | sc-8 | V-264362 / `SV-264362r984431_rule` | CCI-002418 |
| disa-web-server-srg | sc-8 | V-264363 / `SV-264363r984434_rule` | CCI-002418 |
| disa-web-server-srg | sc-8 | V-264366 / `SV-264366r984443_rule` | CCI-002418 |

## Validation and limits

This update changes this decision record and adds data/documentation drafts.
No profile values, existing control decisions, review metadata, checkers, tests,
pins, workflow gates or approvals are changed.
Validation uses `python3 -m unittest discover -s tests` (176 run,
171 passed, the same F5 failed), every tracked YAML file parsed with
`yaml.safe_load`, tracked text checked for CR bytes, and `git diff --check`.

Existing hosted evidence is historical, not validation of new runtime behavior:
[CI correction run](https://github.com/datopsis/container-hardening/actions/runs/42512856342)
fails the expected tests. The earlier
[reference image run](https://github.com/datopsis/container-hardening/actions/runs/42432820731)
reports IMG-25/CVE-2026-89161 on both amd64 and arm64. The later
[reference run](https://github.com/datopsis/container-hardening/actions/runs/42512856346)
failed both architecture jobs at profile validation with the same four
missing-review violations, before builds or scans. No image build, acquisition,
scanner, runtime test, architecture validation, new source retrieval, module
validation or deployment evidence is performed locally for this document.

First owner questions, in order: **1** log off-loading responsibility/evidence;
**2** Web Server CAT I password and at-rest scope (take its three rules one at a
time); **3** RHEL CAT I host/UBI responsibility (take its rules one at a time).
The owner has now answered questions 1–14 as recorded above (10 and 14 deferred); the remaining
questions and all rule proposals still await owner decisions/reviews.
