# 2026-11 applicability proposal batches

Draft proposals for [PR #25](https://github.com/datopsis/container-hardening/pull/25),
prepared 2026-11-29 following the owner’s instructions in the
[decision worksheet](2026-11-owner-worksheet.md). **No row is reviewed or approved.**
Confirm or amend one batch at a time; pull disputed rows out individually.
The same Group ID in different sources is never treated as interchangeable.

The JSON `decision` field holds a **proposal**, labeled by `proposal_status`,
`basis` beginning `PROPOSAL:`, and top-level `status: draft`. `covered-by` is the
repo tool’s decision value; `covered_by` contains exact source:Group-ID targets.
All 263 source rows are retained with generated titles, severities and shared-CCI
suggestions. Shared CCIs alone never select a target. No review fields are added;
the existing profile’s review fields remain null and its values are untouched.

`applies` means the requirement needs assessment, not that it passes. Conservative
`applies` proposals flag unresolved topology, data classification, authentication,
FIPS or policy scope rather than claiming inapplicability from missing evidence.
`other-layer` needs the stated owner/evidence and is not a waiver. TLS/key rows
include deployment variants; confirm actual mounted configuration before narrowing
scope. Authentication exclusions concern the shipped static configuration and
must be revisited if deployment content/configuration introduces identity.

Application Server has direct `applies` proposals, so accepting this entire draft
would conflict with the existing profile’s `applies: false`. Do not silently
promote these proposals or change the profile. Resolve those rows, then have the
owner decide the source-level result. A checker’s source summary is a mechanical
count, not an owner review or a mandate to update the profile.

V-206431’s exact check concerns stored user identifiers/passwords and explicitly
allows NA if the server does not authorize/manage users. The owner’s chosen
storage/keystore assignment is retained as an `other-layer` proposal pending a
data/secret inventory; it is not a broad assertion that all at-rest information
is covered, nor an inference that anonymous HTTP establishes that NA condition.
V-206387 is password transmission, not password hashing. V-279029 needs actual
component inventory/support-lifecycle evidence. FIPS claims remain OPEN.

## Draft files and generation

- [Application Server V4R6](../../examples/reference-web-server/applicability/application-server-v4r6.json): 137 rows.
- [Web Server V4R5](../../examples/reference-web-server/applicability/web-server-v4r5.json): 126 rows.

Generated without changing the tool, then populated with explicit per-row proposals:

```sh
python3 scripts/worksheets.py applicability new --source disa-application-server-srg --image reference-web-server --also disa-web-server-srg --out examples/reference-web-server/applicability/application-server-v4r6.json
python3 scripts/worksheets.py applicability new --source disa-web-server-srg --image reference-web-server --also disa-application-server-srg --out examples/reference-web-server/applicability/web-server-v4r5.json
```

## Counts

**15 batches; 263 rows; 0 rows without a proposal.** Batches contain 11–25 rows, grouped by source, proposal type and theme.

| Source | applies | not-applicable | other-layer | covered-by | Total |
| --- | ---: | ---: | ---: | ---: | ---: |
| disa-application-server-srg | 28 | 50 | 35 | 24 | 137 |
| disa-web-server-srg | 66 | 37 | 23 | 0 | 126 |
| Total | 94 | 87 | 58 | 24 | 263 |

Review CAT I rows first within the relevant batches: Application Server V-204758
(FIPS) and V-204833 (platform off-loading); Web Server V-206387 (no passwords),
V-206431 (storage/keystore inventory), V-279029 (vendor support). Other source
CAT I rules retain their generated severity in JSON; each row is still separately
confirmable. Batch order groups themes, not a substitute for severity priority.

## B01: disa-application-server-srg — not-applicable — Absent management, identity and application functions (25 rows)

All rows below are **PROPOSALS**, pending owner confirmation.

| Row ID | Proposed determination / exact target | One-line reason |
| --- | --- | --- |
| [V-204708](../srg/application-server-srg/rules/V-204708.md) | not-applicable | PROPOSAL: No user accounts or authenticated sessions exist to limit by account type; connection limits are separately assessed under Web Server. |
| [V-204709](../srg/application-server-srg/rules/V-204709.md) | not-applicable | PROPOSAL: No application-server remote management session exists; platform management remains separate. |
| [V-204711](../srg/application-server-srg/rules/V-204711.md) | not-applicable | PROPOSAL: No image security-management remote session exists to log; ordinary access logging is still assessed. |
| [V-204713](../srg/application-server-srg/rules/V-204713.md) | not-applicable | PROPOSAL: No application-server management login interface exists to display a banner. |
| [V-204714](../srg/application-server-srg/rules/V-204714.md) | not-applicable | PROPOSAL: No application-server management login interface exists to retain an acknowledgment banner. |
| [V-204719](../srg/application-server-srg/rules/V-204719.md) | not-applicable | PROPOSAL: No subject-privilege acquisition/access operation exists in this static anonymous runtime. |
| [V-204727](../srg/application-server-srg/rules/V-204727.md) | not-applicable | PROPOSAL: No privileged command endpoint or group-account user exists; platform administration logs belong to its owner. |
| [V-204745](../srg/application-server-srg/rules/V-204745.md) | not-applicable | PROPOSAL: No user/process authentication on behalf of organizational users is implemented in the static HTTP service. |
| [V-204746](../srg/application-server-srg/rules/V-204746.md) | not-applicable | PROPOSAL: No network logon to privileged application accounts exists; platform administrative MFA remains separate. |
| [V-204747](../srg/application-server-srg/rules/V-204747.md) | not-applicable | PROPOSAL: No local application account logon exists for MFA. |
| [V-204748](../srg/application-server-srg/rules/V-204748.md) | not-applicable | PROPOSAL: No application group authenticator exists to require individual authentication first. |
| [V-204749](../srg/application-server-srg/rules/V-204749.md) | not-applicable | PROPOSAL: No SOAP endpoint or SOAP authentication is implemented by the static file server. |
| [V-204750](../srg/application-server-srg/rules/V-204750.md) | not-applicable | PROPOSAL: No application identifiers are issued or managed to disable after inactivity. |
| [V-204751](../srg/application-server-srg/rules/V-204751.md) | not-applicable | PROPOSAL: No password-based application authentication or password store exists. |
| [V-204752](../srg/application-server-srg/rules/V-204752.md) | not-applicable | PROPOSAL: No application passwords are exchanged by the shipped configuration; require absence evidence. |
| [V-204753](../srg/application-server-srg/rules/V-204753.md) | not-applicable | PROPOSAL: No LDAP authentication client is configured in the runtime. |
| [V-204756](../srg/application-server-srg/rules/V-204756.md) | not-applicable | PROPOSAL: No PKI-based user authentication maps identities to application accounts. |
| [V-204757](../srg/application-server-srg/rules/V-204757.md) | not-applicable | PROPOSAL: No authentication prompt/workflow exists whose feedback must be obscured. |
| [V-204761](../srg/application-server-srg/rules/V-204761.md) | not-applicable | PROPOSAL: No hosted application runtime or application-server management interface exists to separate. |
| [V-204763](../srg/application-server-srg/rules/V-204763.md) | not-applicable | PROPOSAL: No application login session identifier or logout flow exists. |
| [V-204764](../srg/application-server-srg/rules/V-204764.md) | not-applicable | PROPOSAL: No application session identifier generator exists. |
| [V-204765](../srg/application-server-srg/rules/V-204765.md) | not-applicable | PROPOSAL: No application session identifiers are accepted by the shipped static configuration. |
| [V-204766](../srg/application-server-srg/rules/V-204766.md) | not-applicable | PROPOSAL: No application session identifier RNG exists; do not treat this as a general FIPS determination. |
| [V-204767](../srg/application-server-srg/rules/V-204767.md) | not-applicable | PROPOSAL: No hosted application deployment service exists; immutable image rollout belongs to the platform. |
| [V-204772](../srg/application-server-srg/rules/V-204772.md) | not-applicable | PROPOSAL: No application-server management input interface exists; ordinary HTTP request parsing is separately assessed. |
## B02: disa-application-server-srg — not-applicable — Absent management, identity and application functions (25 rows)

All rows below are **PROPOSALS**, pending owner confirmation.

| Row ID | Proposed determination / exact target | One-line reason |
| --- | --- | --- |
| [V-204777](../srg/application-server-srg/rules/V-204777.md) | not-applicable | PROPOSAL: No authenticated application user session exists to terminate; Web connection timeouts still require assessment. |
| [V-204778](../srg/application-server-srg/rules/V-204778.md) | not-applicable | PROPOSAL: No application-server management interface exists to expose a logout function. |
| [V-204779](../srg/application-server-srg/rules/V-204779.md) | not-applicable | PROPOSAL: No authenticated management session exists for a logout confirmation message. |
| [V-204783](../srg/application-server-srg/rules/V-204783.md) | not-applicable | PROPOSAL: No image management interface exists to disconnect; platform management paths remain its responsibility. |
| [V-204784](../srg/application-server-srg/rules/V-204784.md) | not-applicable | PROPOSAL: No application nonprivileged account or privilege-switching function exists; runtime least privilege remains applicable elsewhere. |
| [V-204785](../srg/application-server-srg/rules/V-204785.md) | not-applicable | PROPOSAL: No application privileged-role activity exists; distinguish platform administration and ordinary HTTP access. |
| [V-204798](../srg/application-server-srg/rules/V-204798.md) | not-applicable | PROPOSAL: No application user authentication session exists requiring reauthentication. |
| [V-204800](../srg/application-server-srg/rules/V-204800.md) | not-applicable | PROPOSAL: No application management interface accepts PIV credentials. |
| [V-204801](../srg/application-server-srg/rules/V-204801.md) | not-applicable | PROPOSAL: No application management interface validates PIV credentials. |
| [V-204804](../srg/application-server-srg/rules/V-204804.md) | not-applicable | PROPOSAL: No cached user authenticator exists in the runtime. |
| [V-204805](../srg/application-server-srg/rules/V-204805.md) | not-applicable | PROPOSAL: No public-key user-authentication function performs revocation-data caching. |
| [V-204806](../srg/application-server-srg/rules/V-204806.md) | not-applicable | PROPOSAL: No application management interface accepts other-agency PIV credentials. |
| [V-204807](../srg/application-server-srg/rules/V-204807.md) | not-applicable | PROPOSAL: No application management interface validates other-agency PIV credentials. |
| [V-204808](../srg/application-server-srg/rules/V-204808.md) | not-applicable | PROPOSAL: No application user authentication consumes third-party FICAM credentials. |
| [V-204809](../srg/application-server-srg/rules/V-204809.md) | not-applicable | PROPOSAL: No FICAM identity exchange is implemented by this static anonymous server. |
| [V-204824](../srg/application-server-srg/rules/V-204824.md) | not-applicable | PROPOSAL: No operation modifies application subject privileges. |
| [V-204825](../srg/application-server-srg/rules/V-204825.md) | not-applicable | PROPOSAL: No operation deletes application subject privileges. |
| [V-204826](../srg/application-server-srg/rules/V-204826.md) | not-applicable | PROPOSAL: No application logon attempt exists to audit. |
| [V-204827](../srg/application-server-srg/rules/V-204827.md) | not-applicable | PROPOSAL: No application privileged activity endpoint exists; platform privileged operations remain separate. |
| [V-204828](../srg/application-server-srg/rules/V-204828.md) | not-applicable | PROPOSAL: No management-interface user session exists with start/end events. |
| [V-204829](../srg/application-server-srg/rules/V-204829.md) | not-applicable | PROPOSAL: No management-interface account logon exists with concurrent workstation events. |
| [V-204830](../srg/application-server-srg/rules/V-204830.md) | not-applicable | PROPOSAL: No application account lifecycle exists for create/modify/disable/delete logging. |
| [V-263549](../srg/application-server-srg/rules/V-263549.md) | not-applicable | PROPOSAL: No user-associated application account exists to disable. |
| [V-263551](../srg/application-server-srg/rules/V-263551.md) | not-applicable | PROPOSAL: No application account logon/MFA flow exists requiring a separate factor device. |
| [V-263552](../srg/application-server-srg/rules/V-263552.md) | not-applicable | PROPOSAL: No application MFA factor/device exists whose strength can be configured. |
## B03: disa-application-server-srg — covered-by — HTTP-specific audit, runtime and crypto equivalents (24 rows)

All rows below are **PROPOSALS**, pending owner confirmation.

| Row ID | Proposed determination / exact target | One-line reason |
| --- | --- | --- |
| [V-204710](../srg/application-server-srg/rules/V-204710.md) | covered-by disa-web-server-srg:V-206353 | PROPOSAL: Both govern cryptographic integrity of remote sessions; assess the actual HTTP/TLS session under the Web rule. |
| [V-204712](../srg/application-server-srg/rules/V-204712.md) | covered-by disa-web-server-srg:V-206355 | PROPOSAL: Both govern logical access authorization to served resources; Web wording fits document-root access. |
| [V-204717](../srg/application-server-srg/rules/V-204717.md) | covered-by disa-web-server-srg:V-206356 | PROPOSAL: Both require access/authentication event generation; Web assessment must retain lifecycle and event-coverage gaps. |
| [V-204720](../srg/application-server-srg/rules/V-204720.md) | covered-by disa-web-server-srg:V-206357 | PROPOSAL: Both require logging to begin at server startup; assess startup output under the Web rule. |
| [V-204721](../srg/application-server-srg/rules/V-204721.md) | covered-by disa-web-server-srg:V-206359 | PROPOSAL: Both require log records identifying event type; verify the actual HTTP log format. |
| [V-204722](../srg/application-server-srg/rules/V-204722.md) | covered-by disa-web-server-srg:V-206360 | PROPOSAL: Both require event date/time in audit records; verify the actual HTTP log format. |
| [V-204723](../srg/application-server-srg/rules/V-204723.md) | covered-by disa-web-server-srg:V-206361 | PROPOSAL: Both require event location in audit records; Web evidence must identify the service location. |
| [V-204724](../srg/application-server-srg/rules/V-204724.md) | covered-by disa-web-server-srg:V-206362 | PROPOSAL: Both require originating event source in audit records; verify actual source fields. |
| [V-204725](../srg/application-server-srg/rules/V-204725.md) | covered-by disa-web-server-srg:V-206364 | PROPOSAL: Both require event outcome in audit records; verify status and error output. |
| [V-204726](../srg/application-server-srg/rules/V-204726.md) | covered-by disa-web-server-srg:V-206365 | PROPOSAL: Both require subject/process identification in audit records; anonymous access does not waive process fields. |
| [V-204731](../srg/application-server-srg/rules/V-204731.md) | covered-by disa-web-server-srg:V-206367 | PROPOSAL: Both require internal-system-clock log timestamps; synchronization remains host evidence. |
| [V-204743](../srg/application-server-srg/rules/V-204743.md) | covered-by disa-web-server-srg:V-206375 | PROPOSAL: Both require only essential functionality; the final HTTP component inventory provides the assessment scope. |
| [V-204744](../srg/application-server-srg/rules/V-204744.md) | covered-by disa-web-server-srg:V-206428 | PROPOSAL: Both restrict unnecessary/nonsecure ports, protocols, modules and services; preserve policy-specific constraints. |
| [V-204754](../srg/application-server-srg/rules/V-204754.md) | covered-by disa-web-server-srg:V-206388 | PROPOSAL: Both explicitly require RFC 5280 certificate-path validation and allow NA if PKI is unused; deployed PKI scope still needs assessment. |
| [V-204769](../srg/application-server-srg/rules/V-204769.md) | covered-by disa-web-server-srg:V-206405 | PROPOSAL: Both require safe behavior on initialization/shutdown/abort failure; Web evidence must test those states. |
| [V-204794](../srg/application-server-srg/rules/V-204794.md) | covered-by disa-web-server-srg:V-206425 | PROPOSAL: Both require timestamp mapping to UTC/GMT; verify actual offset/zone formatting. |
| [V-204795](../srg/application-server-srg/rules/V-204795.md) | covered-by disa-web-server-srg:V-206426 | PROPOSAL: Both require at least one-second timestamp precision; verify actual output. |
| [V-204817](../srg/application-server-srg/rules/V-204817.md) | covered-by disa-web-server-srg:V-206440 | PROPOSAL: Both require export-cipher removal; verify effective TLS cipher configuration. |
| [V-204819](../srg/application-server-srg/rules/V-204819.md) | covered-by disa-web-server-srg:V-206441 | PROPOSAL: Both protect information while preparing transmission; assess the actual HTTP/TLS processing boundary. |
| [V-204820](../srg/application-server-srg/rules/V-204820.md) | covered-by disa-web-server-srg:V-206442 | PROPOSAL: Both protect information during reception; assess the actual HTTP/TLS processing boundary. |
| [V-204823](../srg/application-server-srg/rules/V-204823.md) | covered-by disa-web-server-srg:V-206443 | PROPOSAL: Both require installation of security updates within 30 days unless authoritative direction differs; include rollout evidence. |
| [V-204834](../srg/application-server-srg/rules/V-204834.md) | covered-by disa-web-server-srg:V-206445 | PROPOSAL: Both require applicable security configuration guidance; retain the open SCAP/configuration evidence gap. |
| [V-263554](../srg/application-server-srg/rules/V-263554.md) | covered-by disa-web-server-srg:V-264356 | PROPOSAL: Both require approved organizational trust anchors; inventory shipped and mounted trust stores. |
| [V-278967](../srg/application-server-srg/rules/V-278967.md) | covered-by disa-web-server-srg:V-279029 | PROPOSAL: Both require vendor-supported server versions; assess actual component inventory and support lifecycle. |
## B04: disa-application-server-srg — applies — Conservative scope: policy, crypto and input requirements (14 rows)

All rows below are **PROPOSALS**, pending owner confirmation.

| Row ID | Proposed determination / exact target | One-line reason |
| --- | --- | --- |
| [V-204715](../srg/application-server-srg/rules/V-204715.md) | applies | PROPOSAL: Non-repudiation scope is an open owner question; anonymous HTTP and release signatures alone do not justify exclusion. |
| [V-204740](../srg/application-server-srg/rules/V-204740.md) | applies | PROPOSAL: Signed-input verification remains applicable to assembled server components; assess approved signer/certificate policy without equating digests to signatures. |
| [V-204741](../srg/application-server-srg/rules/V-204741.md) | applies | PROPOSAL: Software-library change privileges require explicit image/deployment access evidence; Web file-access wording is not assumed equivalent. |
| [V-204758](../srg/application-server-srg/rules/V-204758.md) | applies | PROPOSAL: Keep cryptographic authentication scope open for independent IA-7 assessment; note FIPS 140-2 title versus GPOS 140-3 wording and require module/version/environment evidence. |
| [V-204760](../srg/application-server-srg/rules/V-204760.md) | applies | PROPOSAL: Served content can contain prohibited mobile code; require content inventory and organizational policy before exclusion. |
| [V-204762](../srg/application-server-srg/rules/V-204762.md) | applies | PROPOSAL: Proxy/gateway mutual-authentication conditions need deployment topology and data-protection requirements; no exclusion is assumed from default config alone. |
| [V-204773](../srg/application-server-srg/rules/V-204773.md) | applies | PROPOSAL: Security-relevant error detection applies to runtime input/failure behavior; require actual nginx error coverage evidence. |
| [V-204774](../srg/application-server-srg/rules/V-204774.md) | applies | PROPOSAL: Error disclosure includes administrative messages and error logs, beyond client responses in V-206412; assess both boundaries. |
| [V-204780](../srg/application-server-srg/rules/V-204780.md) | applies | PROPOSAL: In-process security-attribute requirements need organizational data policy; do not infer no applicable attributes from anonymous serving. |
| [V-204781](../srg/application-server-srg/rules/V-204781.md) | applies | PROPOSAL: In-transmission security-attribute requirements need data policy and boundary evidence; a shared CCI does not establish equivalence. |
| [V-204796](../srg/application-server-srg/rules/V-204796.md) | applies | PROPOSAL: Restricting changes to application-server configuration remains an image/deployment responsibility; verify root ownership and mounted-config controls. |
| [V-204811](../srg/application-server-srg/rules/V-204811.md) | applies | PROPOSAL: Approved CA restrictions need a deployed PKI inventory and policy; do not assume optional TLS establishes scope or compliance. |
| [V-204815](../srg/application-server-srg/rules/V-204815.md) | applies | PROPOSAL: DoS safeguards need workload/network/resource evidence; Web outbound-DoS wording is not an exact equivalent to inbound protection. |
| [V-204816](../srg/application-server-srg/rules/V-204816.md) | applies | PROPOSAL: Approved TLS must protect all transmitted information here; Web controlled-information wording is not assumed equivalent in full scope. |
## B05: disa-application-server-srg — applies — Conservative scope: policy, crypto and input requirements (14 rows)

All rows below are **PROPOSALS**, pending owner confirmation.

| Row ID | Proposed determination / exact target | One-line reason |
| --- | --- | --- |
| [V-204818](../srg/application-server-srg/rules/V-204818.md) | applies | PROPOSAL: Transmission protection includes detecting changes as well as disclosure; the Web transmission rule is not assumed to cover the entire integrity requirement. |
| [V-204821](../srg/application-server-srg/rules/V-204821.md) | applies | PROPOSAL: Invalid-input behavior needs documented nginx parser/error evidence; Web character-set rules do not cover every invalid-input behavior. |
| [V-204822](../srg/application-server-srg/rules/V-204822.md) | applies | PROPOSAL: Old software components must be removed from the assembled image after updates; require inventory/layer evidence, not just a new tag. |
| [V-204831](../srg/application-server-srg/rules/V-204831.md) | applies | PROPOSAL: Key-management technologies/processes need an actual key and validation inventory; leave FIPS compliance open. |
| [V-204832](../srg/application-server-srg/rules/V-204832.md) | applies | PROPOSAL: Certificate-class requirements need deployed certificate inventory and policy; optional TLS mount support is not sufficient evidence. |
| [V-240925](../srg/application-server-srg/rules/V-240925.md) | applies | PROPOSAL: Classified-information cryptography remains conditionally in scope pending data categorization and module evidence; do not invent an unclassified designation. |
| [V-278959](../srg/application-server-srg/rules/V-278959.md) | applies | PROPOSAL: Dynamic subject security attributes need organizational policy analysis; no-account scope alone does not waive possible process subjects. |
| [V-278960](../srg/application-server-srg/rules/V-278960.md) | applies | PROPOSAL: Source identification/authentication needs data-flow policy assessment; anonymous transfers expose a potential gap, not automatic inapplicability. |
| [V-278961](../srg/application-server-srg/rules/V-278961.md) | applies | PROPOSAL: Attribute-based access policy needs organizational subject/object requirements; default file access is not proof of ABAC or an exemption. |
| [V-278962](../srg/application-server-srg/rules/V-278962.md) | applies | PROPOSAL: PII processing tags require a data inventory before claiming no PII; retain scope conservatively until known. |
| [V-278963](../srg/application-server-srg/rules/V-278963.md) | applies | PROPOSAL: PII purpose tags require data/purpose inventory before claiming no applicable information. |
| [V-278964](../srg/application-server-srg/rules/V-278964.md) | applies | PROPOSAL: IDS integration into access control needs platform/image boundary and policy evidence; lack of implementation is not inapplicability. |
| [V-278965](../srg/application-server-srg/rules/V-278965.md) | applies | PROPOSAL: Dynamic object security attributes need data-policy assessment; static content does not itself establish an exemption. |
| [V-278966](../srg/application-server-srg/rules/V-278966.md) | applies | PROPOSAL: RBAC requirements need defined subject/object policy; anonymous file service alone is not sufficient exclusion evidence. |
## B06: disa-application-server-srg — other-layer — Platform logging and clocks (24 rows)

All rows below are **PROPOSALS**, pending owner confirmation.

| Row ID | Proposed determination / exact target | One-line reason |
| --- | --- | --- |
| [V-204716](../srg/application-server-srg/rules/V-204716.md) | other-layer | PROPOSAL: Platform SIEM supplies multi-component log aggregation and correlation; the image is not a log aggregator. |
| [V-204718](../srg/application-server-srg/rules/V-204718.md) | other-layer | PROPOSAL: Platform/deployment administrators restrict changes to log-selection configuration to ISSM-appointed roles; require role and configuration evidence. |
| [V-204728](../srg/application-server-srg/rules/V-204728.md) | other-layer | PROPOSAL: Platform collector alerts SA/ISSO on log processing failure; stdout is not alert evidence. |
| [V-204732](../srg/application-server-srg/rules/V-204732.md) | other-layer | PROPOSAL: Platform log store controls unauthorized read access to collected streams. |
| [V-204733](../srg/application-server-srg/rules/V-204733.md) | other-layer | PROPOSAL: Platform log store protects collected records from unauthorized modification. |
| [V-204734](../srg/application-server-srg/rules/V-204734.md) | other-layer | PROPOSAL: Platform log store protects collected records from unauthorized deletion. |
| [V-204735](../srg/application-server-srg/rules/V-204735.md) | other-layer | PROPOSAL: Platform logging service protects administrative access to its log tools. |
| [V-204736](../srg/application-server-srg/rules/V-204736.md) | other-layer | PROPOSAL: Platform logging service protects its log tools against modification. |
| [V-204737](../srg/application-server-srg/rules/V-204737.md) | other-layer | PROPOSAL: Platform logging service protects its log tools against deletion. |
| [V-204738](../srg/application-server-srg/rules/V-204738.md) | other-layer | PROPOSAL: Platform log service backs up records at least weekly to separate system/component and supplies dated evidence. |
| [V-204739](../srg/application-server-srg/rules/V-204739.md) | other-layer | PROPOSAL: Platform log store protects collected-log integrity cryptographically; require mechanism and validation evidence. |
| [V-204759](../srg/application-server-srg/rules/V-204759.md) | other-layer | PROPOSAL: Platform SIEM provides log reduction and on-demand reporting rather than image request output. |
| [V-204775](../srg/application-server-srg/rules/V-204775.md) | other-layer | PROPOSAL: Platform collector/store restricts detailed error-log access; public error response content remains an image/Web rule. |
| [V-204776](../srg/application-server-srg/rules/V-204776.md) | other-layer | PROPOSAL: Platform logging service protects log-tool integrity cryptographically; image stdout cannot demonstrate it. |
| [V-204788](../srg/application-server-srg/rules/V-204788.md) | other-layer | PROPOSAL: Platform collector/store sizes storage against documented log retention/volume requirements. |
| [V-204789](../srg/application-server-srg/rules/V-204789.md) | other-layer | PROPOSAL: Platform collector off-loads records to separate system/media; require destination and collection evidence. |
| [V-204790](../srg/application-server-srg/rules/V-204790.md) | other-layer | PROPOSAL: Platform log store warns SA/ISSO when storage reaches 75 percent capacity. |
| [V-204791](../srg/application-server-srg/rules/V-204791.md) | other-layer | PROPOSAL: Platform collector delivers required real-time log-failure alerts to authorized roles. |
| [V-204792](../srg/application-server-srg/rules/V-204792.md) | other-layer | PROPOSAL: Host/platform compares the shared clock with an authoritative source at least daily. |
| [V-204793](../srg/application-server-srg/rules/V-204793.md) | other-layer | PROPOSAL: Host/platform synchronizes the shared clock when drift exceeds the defined limit. |
| [V-204797](../srg/application-server-srg/rules/V-204797.md) | other-layer | PROPOSAL: Deployment control-plane auditing must log enforcement of configuration-change access restrictions. |
| [V-204833](../srg/application-server-srg/rules/V-204833.md) | other-layer | PROPOSAL: PLATFORM owns the collector and real-time interconnected/weekly standalone transfer evidence; IMG-19 stdout is never off-loading evidence. |
| [V-263550](../srg/application-server-srg/rules/V-263550.md) | other-layer | PROPOSAL: Platform audit storage/monitor alerts on unauthorized audit access, modification or deletion. |
| [V-263556](../srg/application-server-srg/rules/V-263556.md) | other-layer | PROPOSAL: Host/platform synchronizes clocks within/between systems and supplies time-service evidence. |
## B07: disa-application-server-srg — other-layer — Storage, deployment and administrative boundaries (11 rows)

All rows below are **PROPOSALS**, pending owner confirmation.

| Row ID | Proposed determination / exact target | One-line reason |
| --- | --- | --- |
| [V-204742](../srg/application-server-srg/rules/V-204742.md) | other-layer | PROPOSAL: Platform deployment controller must provide automatic rollback to known-good configuration on failed upgrades; pinned image storage alone is insufficient. |
| [V-204755](../srg/application-server-srg/rules/V-204755.md) | other-layer | PROPOSAL: Platform secret service and administrators protect private-key access; verify the image/deployment's read permissions separately. |
| [V-204768](../srg/application-server-srg/rules/V-204768.md) | other-layer | PROPOSAL: Platform orchestrator supplies clustering/failover when MAC/confidentiality levels require it; do not assume the conditional NA. |
| [V-204770](../srg/application-server-srg/rules/V-204770.md) | other-layer | PROPOSAL: Storage/deployment owner protects information at rest after data/secret inventory; anonymous HTTP is not an encryption exclusion. |
| [V-204771](../srg/application-server-srg/rules/V-204771.md) | other-layer | PROPOSAL: Storage/backup layer encrypts offline information; require inventory and actual protection evidence. |
| [V-204782](../srg/application-server-srg/rules/V-204782.md) | other-layer | PROPOSAL: Platform ingress/control plane controls permitted remote access methods; document the boundary and evidence. |
| [V-204812](../srg/application-server-srg/rules/V-204812.md) | other-layer | PROPOSAL: Storage layer provides integrity mechanisms for in-scope information at rest; require inventory and cryptographic evidence. |
| [V-204813](../srg/application-server-srg/rules/V-204813.md) | other-layer | PROPOSAL: Storage layer provides confidentiality mechanisms for in-scope information at rest; require inventory and cryptographic evidence. |
| [V-204814](../srg/application-server-srg/rules/V-204814.md) | other-layer | PROPOSAL: Platform HA configuration must address MAC I requirements if applicable; categorization is not known well enough to claim NA. |
| [V-263553](../srg/application-server-srg/rules/V-263553.md) | other-layer | PROPOSAL: Platform maintenance paths must be logically separated; no maintenance endpoint is installed in the image. |
| [V-263555](../srg/application-server-srg/rules/V-263555.md) | other-layer | PROPOSAL: Platform keystore/secret service provides protected key storage with documented safeguards; mounted-file behavior remains separately assessed. |
## B08: disa-web-server-srg — applies — Runtime surface and request handling (16 rows)

All rows below are **PROPOSALS**, pending owner confirmation.

| Row ID | Proposed determination / exact target | One-line reason |
| --- | --- | --- |
| [V-206350](../srg/web-server-srg/rules/V-206350.md) | applies | PROPOSAL: Connection/session request limits apply even without login sessions; assess worker_connections and deployment limits. |
| [V-206355](../srg/web-server-srg/rules/V-206355.md) | applies | PROPOSAL: Document-root access enforcement applies to served resources; assess try_files, mounts and deployment access policy. |
| [V-206374](../srg/web-server-srg/rules/V-206374.md) | applies | PROPOSAL: The prohibition on hosted-application user management is applicable and can be evidenced by the static configuration. |
| [V-206375](../srg/web-server-srg/rules/V-206375.md) | applies | PROPOSAL: Minimal services/functionality must be checked against the assembled component inventory. |
| [V-206376](../srg/web-server-srg/rules/V-206376.md) | applies | PROPOSAL: The no-proxy requirement applies; inspect compiled proxy modules and mounted configuration, not only the default try_files location. |
| [V-206377](../srg/web-server-srg/rules/V-206377.md) | applies | PROPOSAL: Image assembly must exclude documentation, samples and tutorials; verify final content rather than assuming package defaults. |
| [V-206379](../srg/web-server-srg/rules/V-206379.md) | applies | PROPOSAL: Image assembly must exclude unnecessary utilities/modules/services; inspect the final component inventory. |
| [V-206380](../srg/web-server-srg/rules/V-206380.md) | applies | PROPOSAL: Shell-invoking MIME mappings must be disabled; inspect mime.types and handler configuration. |
| [V-206381](../srg/web-server-srg/rules/V-206381.md) | applies | PROPOSAL: Unused/vulnerable script mappings must be removable or absent; verify complete deployed handlers. |
| [V-206382](../srg/web-server-srg/rules/V-206382.md) | applies | PROPOSAL: Disallowed file types require explicit mapping/serving policy; the default file-serving behavior is not sufficient evidence. |
| [V-206383](../srg/web-server-srg/rules/V-206383.md) | applies | PROPOSAL: WebDAV must be disabled or absent; assess compiled modules and effective configuration. |
| [V-206384](../srg/web-server-srg/rules/V-206384.md) | applies | PROPOSAL: Privileged/system resources must be protected from any hosted execution; verify permissions and dropped privilege boundaries. |
| [V-206385](../srg/web-server-srg/rules/V-206385.md) | applies | PROPOSAL: Static file requests must remain within document root; verify path normalization, symlinks and mounted content. |
| [V-206386](../srg/web-server-srg/rules/V-206386.md) | applies | PROPOSAL: Explicit address and port configuration must be assessed; listen 8080 alone does not prove a specified IP binding. |
| [V-206394](../srg/web-server-srg/rules/V-206394.md) | applies | PROPOSAL: The check forbids anonymous modification, not anonymous reads; verify read-only serving and permissions. |
| [V-206405](../srg/web-server-srg/rules/V-206405.md) | applies | PROPOSAL: Startup/shutdown/abort must fail safely; require failure-behavior evidence without inferring it from minimal configuration. |
## B09: disa-web-server-srg — applies — Runtime surface and request handling (15 rows)

All rows below are **PROPOSALS**, pending owner confirmation.

| Row ID | Proposed determination / exact target | One-line reason |
| --- | --- | --- |
| [V-206409](../srg/web-server-srg/rules/V-206409.md) | applies | PROPOSAL: Assess outgoing DoS restrictions against resource/network policy and image capabilities; no benign-server exemption is assumed. |
| [V-206410](../srg/web-server-srg/rules/V-206410.md) | applies | PROPOSAL: Request data character-set handling applies; verify parser/normalization policy rather than claiming no input exists. |
| [V-206411](../srg/web-server-srg/rules/V-206411.md) | applies | PROPOSAL: Missing pages must avoid directory listings and meet default-page behavior; try_files returning 404 requires assessment against this rule. |
| [V-206412](../srg/web-server-srg/rules/V-206412.md) | applies | PROPOSAL: Client errors must avoid leaking server/module/path details; server_tokens off alone is partial evidence. |
| [V-206413](../srg/web-server-srg/rules/V-206413.md) | applies | PROPOSAL: Debug/trace output must be disabled in the effective deployed configuration. |
| [V-206414](../srg/web-server-srg/rules/V-206414.md) | applies | PROPOSAL: Conservatively assess maximum session/connection duration of eight hours; no-login scope alone does not resolve this wording. |
| [V-206415](../srg/web-server-srg/rules/V-206415.md) | applies | PROPOSAL: Inactivity timeouts require risk-tier settings; the shipped configuration has no explicit keepalive timeout evidence. |
| [V-206428](../srg/web-server-srg/rules/V-206428.md) | applies | PROPOSAL: Assess unnecessary/insecure protocols, ports and modules against deployed policy; HTTP 8080 is not automatically acceptable. |
| [V-206432](../srg/web-server-srg/rules/V-206432.md) | applies | PROPOSAL: Nonprivileged users must not stop the service; assess process identity, signal access and platform management controls together. |
| [V-206433](../srg/web-server-srg/rules/V-206433.md) | applies | PROPOSAL: Worker/resource settings must match documented workload requirements; auto workers and fixed connections are not capacity evidence. |
| [V-264362](../srg/web-server-srg/rules/V-264362.md) | applies | PROPOSAL: HTTP/2 is required; inspect compiled support and effective listeners without assuming plain HTTP/8080 meets it. |
| [V-264363](../srg/web-server-srg/rules/V-264363.md) | applies | PROPOSAL: HTTP/1.x downgrading must be disabled; current configuration needs protocol evidence and may have a gap. |
| [V-264364](../srg/web-server-srg/rules/V-264364.md) | applies | PROPOSAL: Ambiguous requests must be normalized or connections terminated; require nginx parser/runtime evidence. |
| [V-264365](../srg/web-server-srg/rules/V-264365.md) | applies | PROPOSAL: Server exceptions must terminate connections to prevent smuggling; require protocol/error-path evidence. |
| [V-279028](../srg/web-server-srg/rules/V-279028.md) | applies | PROPOSAL: Source authentication is expressly required; anonymous service presents an unresolved requirement, not an automatic NA. |
## B10: disa-web-server-srg — not-applicable — Absent authentication and user sessions (19 rows)

All rows below are **PROPOSALS**, pending owner confirmation.

| Row ID | Proposed determination / exact target | One-line reason |
| --- | --- | --- |
| [V-206351](../srg/web-server-srg/rules/V-206351.md) | not-applicable | PROPOSAL: No application session store or server-side login-session manager exists in the static anonymous configuration; revisit if sessions are added. |
| [V-206378](../srg/web-server-srg/rules/V-206378.md) | not-applicable | PROPOSAL: No feature-specific login accounts are created by the assembled runtime; verify the component and account inventory. |
| [V-206387](../srg/web-server-srg/rules/V-206387.md) | not-applicable | PROPOSAL: No password authentication or password-bearing application exchange is configured; require configuration evidence of that absence. |
| [V-206391](../srg/web-server-srg/rules/V-206391.md) | not-applicable | PROPOSAL: The shipped server authenticates no users or processes; reassess cryptographic authentication separately if client authentication is enabled. |
| [V-206393](../srg/web-server-srg/rules/V-206393.md) | not-applicable | PROPOSAL: There are no interactive web user accounts or scripts invoking shell/OS utilities; distinguish the numeric service UID from a login account. |
| [V-206395](../srg/web-server-srg/rules/V-206395.md) | not-applicable | PROPOSAL: There is no hosted application runtime or web management interface to separate; static file serving alone does not introduce either. |
| [V-206396](../srg/web-server-srg/rules/V-206396.md) | not-applicable | PROPOSAL: No application session identifiers or logout workflow are issued; anonymous HTTP connections are assessed separately. |
| [V-206397](../srg/web-server-srg/rules/V-206397.md) | not-applicable | PROPOSAL: No application session cookies are issued by the shipped configuration; reassess if mounted configuration or content introduces cookies. |
| [V-206398](../srg/web-server-srg/rules/V-206398.md) | not-applicable | PROPOSAL: No application session identifiers are accepted or generated by the shipped static server. |
| [V-206399](../srg/web-server-srg/rules/V-206399.md) | not-applicable | PROPOSAL: No application session identifier generator exists; this exclusion does not settle TLS/FIPS validation. |
| [V-206400](../srg/web-server-srg/rules/V-206400.md) | not-applicable | PROPOSAL: No application session identifiers are generated; verify mounted applications do not introduce them. |
| [V-206401](../srg/web-server-srg/rules/V-206401.md) | not-applicable | PROPOSAL: No application session identifier exists to size against brute force; connection timeouts remain separate. |
| [V-206402](../srg/web-server-srg/rules/V-206402.md) | not-applicable | PROPOSAL: No application session identifier character set is selected by this image. |
| [V-206403](../srg/web-server-srg/rules/V-206403.md) | not-applicable | PROPOSAL: No application session identifier generator exists whose entropy can be assessed. |
| [V-206435](../srg/web-server-srg/rules/V-206435.md) | not-applicable | PROPOSAL: No application session IDs are sent to clients; assess ordinary transmission TLS separately. |
| [V-206436](../srg/web-server-srg/rules/V-206436.md) | not-applicable | PROPOSAL: No session cookies are issued or compressed by the shipped server. |
| [V-206437](../srg/web-server-srg/rules/V-206437.md) | not-applicable | PROPOSAL: No application cookies are issued with client-script access; revisit if deployment content/configuration adds them. |
| [V-206438](../srg/web-server-srg/rules/V-206438.md) | not-applicable | PROPOSAL: No application cookies are issued whose Secure property could be configured. |
| [V-206444](../srg/web-server-srg/rules/V-206444.md) | not-applicable | PROPOSAL: No web-software login accounts or default passwords are installed; verify the assembled account/authenticator inventory. |
## B11: disa-web-server-srg — not-applicable — Absent authentication and user sessions (18 rows)

All rows below are **PROPOSALS**, pending owner confirmation.

| Row ID | Proposed determination / exact target | One-line reason |
| --- | --- | --- |
| [V-264337](../srg/web-server-srg/rules/V-264337.md) | not-applicable | PROPOSAL: No expiring application accounts exist in this anonymous server; require absent-authentication evidence. |
| [V-264338](../srg/web-server-srg/rules/V-264338.md) | not-applicable | PROPOSAL: No user-associated application accounts exist to disable; the platform manages the runtime identity. |
| [V-264342](../srg/web-server-srg/rules/V-264342.md) | not-applicable | PROPOSAL: No shared application account or authenticated shared resource is configured; revisit any mounted authentication setup. |
| [V-264343](../srg/web-server-srg/rules/V-264343.md) | not-applicable | PROPOSAL: No local, network or remote application logon exists for MFA; platform administration is separately assessed. |
| [V-264344](../srg/web-server-srg/rules/V-264344.md) | not-applicable | PROPOSAL: No application MFA device is used because the image has no user authentication function. |
| [V-264345](../srg/web-server-srg/rules/V-264345.md) | not-applicable | PROPOSAL: No password-based authentication exists, so no compromised-password list is maintained here. |
| [V-264346](../srg/web-server-srg/rules/V-264346.md) | not-applicable | PROPOSAL: No password-based authentication exists, so no password-list refresh function is present. |
| [V-264347](../srg/web-server-srg/rules/V-264347.md) | not-applicable | PROPOSAL: No password-based authentication exists, so no organizational password list is consumed here. |
| [V-264348](../srg/web-server-srg/rules/V-264348.md) | not-applicable | PROPOSAL: No password creation or update workflow exists against which to check a password list. |
| [V-264349](../srg/web-server-srg/rules/V-264349.md) | not-applicable | PROPOSAL: No application password store exists requiring a salted key derivation function. |
| [V-264350](../srg/web-server-srg/rules/V-264350.md) | not-applicable | PROPOSAL: No password recovery workflow exists requiring immediate password replacement. |
| [V-264351](../srg/web-server-srg/rules/V-264351.md) | not-applicable | PROPOSAL: No password selection workflow exists; this does not constrain platform identity policy. |
| [V-264352](../srg/web-server-srg/rules/V-264352.md) | not-applicable | PROPOSAL: No password selection workflow exists in which to provide strength-assistance tools. |
| [V-264353](../srg/web-server-srg/rules/V-264353.md) | not-applicable | PROPOSAL: No password authenticator is created here to enforce composition rules. |
| [V-264354](../srg/web-server-srg/rules/V-264354.md) | not-applicable | PROPOSAL: No public-key user-authentication/path-discovery function is configured; revisit if client-certificate authentication is enabled. |
| [V-264360](../srg/web-server-srg/rules/V-264360.md) | not-applicable | PROPOSAL: No web management session exists whose inbound IP can be bound; platform administration remains separate. |
| [V-264361](../srg/web-server-srg/rules/V-264361.md) | not-applicable | PROPOSAL: No authenticated user session exists whose inbound IP can be bound; HTTP connection security is still assessed. |
| [V-264366](../srg/web-server-srg/rules/V-264366.md) | not-applicable | PROPOSAL: No forward proxy is configured in the shipped static-server deployment; the rule explicitly permits NA when no forward proxy is used. |
## B12: disa-web-server-srg — applies — Cryptography, updates and deployment evidence (17 rows)

All rows below are **PROPOSALS**, pending owner confirmation.

| Row ID | Proposed determination / exact target | One-line reason |
| --- | --- | --- |
| [V-206352](../srg/web-server-srg/rules/V-206352.md) | applies | PROPOSAL: Classify hosted data and assess encryption strength for remote connections; optional mounted TLS is not automatic compliance. |
| [V-206353](../srg/web-server-srg/rules/V-206353.md) | applies | PROPOSAL: Remote HTTP session integrity must be assessed for actual TLS/termination configuration. |
| [V-206388](../srg/web-server-srg/rules/V-206388.md) | applies | PROPOSAL: PKI path-validation scope must be checked for deployed TLS/client validation; do not assume optional TLS makes all PKI absent. |
| [V-206390](../srg/web-server-srg/rules/V-206390.md) | applies | PROPOSAL: Cryptographic module requirements for stored-data encryption remain assessable pending the data/storage boundary inventory and FIPS evidence. |
| [V-206392](../srg/web-server-srg/rules/V-206392.md) | applies | PROPOSAL: Served content can carry mobile code; inspect the content inventory before claiming the static server has none. |
| [V-206404](../srg/web-server-srg/rules/V-206404.md) | applies | PROPOSAL: Known-baseline recreation must be supported by pinned image/configuration and deployment recovery evidence. |
| [V-206430](../srg/web-server-srg/rules/V-206430.md) | applies | PROPOSAL: If deployed client-certificate validation is used, approved issuers must be enforced; retain conservative scope until deployed PKI is inventoried. |
| [V-206434](../srg/web-server-srg/rules/V-206434.md) | applies | PROPOSAL: Assess actual transmission protection and termination boundaries; TLS mount capability is not deployed encryption evidence. |
| [V-206439](../srg/web-server-srg/rules/V-206439.md) | applies | PROPOSAL: Controlled-information classification and approved TLS use require a deployment assessment; cleartext default is not a waiver. |
| [V-206440](../srg/web-server-srg/rules/V-206440.md) | applies | PROPOSAL: Export ciphers must be absent from the effective crypto configuration; verify the selected TLS configuration. |
| [V-206441](../srg/web-server-srg/rules/V-206441.md) | applies | PROPOSAL: Information confidentiality/integrity during preparation for transmission needs explicit image/TLS boundary evidence. |
| [V-206442](../srg/web-server-srg/rules/V-206442.md) | applies | PROPOSAL: Information confidentiality/integrity during reception needs explicit image/TLS boundary evidence. |
| [V-206443](../srg/web-server-srg/rules/V-206443.md) | applies | PROPOSAL: Installation within 30 days needs build, release and running-digest/rollout dates; checking or publishing alone is insufficient. |
| [V-206445](../srg/web-server-srg/rules/V-206445.md) | applies | PROPOSAL: Assess effective configuration against applicable security guidance; no completed SCAP selection is implied. |
| [V-239371](../srg/web-server-srg/rules/V-239371.md) | applies | PROPOSAL: Compartmentalized-data crypto scope remains open until data classification and module evidence are known; do not invent an exclusion. |
| [V-264356](../srg/web-server-srg/rules/V-264356.md) | applies | PROPOSAL: Mounted or shipped trust anchors must be inventoried and approved; optional TLS support does not establish the active trust store. |
| [V-279029](../srg/web-server-srg/rules/V-279029.md) | applies | PROPOSAL: Assess every relevant component against its inventory and vendor support lifecycle; source adoption is not support evidence. |
## B13: disa-web-server-srg — applies — Audit production and configuration integrity (18 rows)

All rows below are **PROPOSALS**, pending owner confirmation.

| Row ID | Proposed determination / exact target | One-line reason |
| --- | --- | --- |
| [V-206354](../srg/web-server-srg/rules/V-206354.md) | applies | PROPOSAL: Access/error output must provide usable monitoring information to external consumers; verify the deployed log fields. |
| [V-206356](../srg/web-server-srg/rules/V-206356.md) | applies | PROPOSAL: Access and lifecycle logging requirements must be assessed explicitly; current request logging alone does not prove startup/shutdown coverage. |
| [V-206357](../srg/web-server-srg/rules/V-206357.md) | applies | PROPOSAL: Logging must start with the server; verify startup configuration and output evidence. |
| [V-206359](../srg/web-server-srg/rules/V-206359.md) | applies | PROPOSAL: Request/error records must identify event type; verify actual formats against required events. |
| [V-206360](../srg/web-server-srg/rules/V-206360.md) | applies | PROPOSAL: Records must identify event date/time; verify emitted formats. |
| [V-206361](../srg/web-server-srg/rules/V-206361.md) | applies | PROPOSAL: Records must identify event location within the service; check fields rather than assuming combined logs suffice. |
| [V-206362](../srg/web-server-srg/rules/V-206362.md) | applies | PROPOSAL: Records must identify the originating source; verify client/process fields. |
| [V-206363](../srg/web-server-srg/rules/V-206363.md) | applies | PROPOSAL: Proxy/load-balancer deployments must preserve actual client IP; no exclusion is assumed without a deployment topology. |
| [V-206364](../srg/web-server-srg/rules/V-206364.md) | applies | PROPOSAL: Records must state event success/failure; verify status/error output. |
| [V-206365](../srg/web-server-srg/rules/V-206365.md) | applies | PROPOSAL: Records must identify the relevant subject/process; anonymous clients do not waive process-identification requirements. |
| [V-206367](../srg/web-server-srg/rules/V-206367.md) | applies | PROPOSAL: nginx uses the shared system clock for log timestamps; verify emitted timestamps, with synchronization inherited separately. |
| [V-206372](../srg/web-server-srg/rules/V-206372.md) | applies | PROPOSAL: Image files must have verified integrity before deployment; assess locked digests and release verification evidence. |
| [V-206373](../srg/web-server-srg/rules/V-206373.md) | applies | PROPOSAL: Assess expansion-module inventory, review/testing and signatures; absence or fixed compilation needs explicit evidence. |
| [V-206422](../srg/web-server-srg/rules/V-206422.md) | applies | PROPOSAL: Image stream logging must permit forwarding required content to the audit server; verify collector compatibility. |
| [V-206425](../srg/web-server-srg/rules/V-206425.md) | applies | PROPOSAL: Timestamp format must map to UTC/GMT; verify offsets or UTC output rather than presuming host zone. |
| [V-206426](../srg/web-server-srg/rules/V-206426.md) | applies | PROPOSAL: Timestamp precision must reach at least one second; verify emitted record granularity. |
| [V-206427](../srg/web-server-srg/rules/V-206427.md) | applies | PROPOSAL: Image libraries/configuration must resist unauthorized access/change; assess read access versus runtime execution needs explicitly. |
| [V-264341](../srg/web-server-srg/rules/V-264341.md) | applies | PROPOSAL: Configuration enforcement actions require audit evidence; do not equate ordinary request logs with configuration-change auditing. |
## B14: disa-web-server-srg — other-layer — Platform logging and clocks (11 rows)

All rows below are **PROPOSALS**, pending owner confirmation.

| Row ID | Proposed determination / exact target | One-line reason |
| --- | --- | --- |
| [V-206366](../srg/web-server-srg/rules/V-206366.md) | other-layer | PROPOSAL: Platform collector must alert SA/ISSO on processing failure; stdout generation does not prove alert delivery. |
| [V-206368](../srg/web-server-srg/rules/V-206368.md) | other-layer | PROPOSAL: Stored log access is controlled by the platform collector/store; the image emits streams and holds no log files. |
| [V-206369](../srg/web-server-srg/rules/V-206369.md) | other-layer | PROPOSAL: Platform store must protect collected records against modification; image stream output is not protection evidence. |
| [V-206370](../srg/web-server-srg/rules/V-206370.md) | other-layer | PROPOSAL: Platform store must protect collected records against deletion and supply retention evidence. |
| [V-206371](../srg/web-server-srg/rules/V-206371.md) | other-layer | PROPOSAL: Platform logging service must back up records to separate system/media and supply destination evidence. |
| [V-206421](../srg/web-server-srg/rules/V-206421.md) | other-layer | PROPOSAL: Platform collector/store owns log capacity sizing against documented logging requirements. |
| [V-206424](../srg/web-server-srg/rules/V-206424.md) | other-layer | PROPOSAL: Platform log store must alert SA/ISSO at the 75-percent threshold; require configuration and alert evidence. |
| [V-264339](../srg/web-server-srg/rules/V-264339.md) | other-layer | PROPOSAL: Platform SIEM/collector performs central multi-component audit review and analysis; require that integration evidence. |
| [V-264340](../srg/web-server-srg/rules/V-264340.md) | other-layer | PROPOSAL: Platform audit store/monitor must detect and alert on unauthorized audit access/modification/deletion. |
| [V-264358](../srg/web-server-srg/rules/V-264358.md) | other-layer | PROPOSAL: Host/platform synchronizes the clock shared by containers; require its time-service evidence. |
| [V-264359](../srg/web-server-srg/rules/V-264359.md) | other-layer | PROPOSAL: Host/platform compares its shared clock with authoritative time sources at the defined frequency. |
## B15: disa-web-server-srg — other-layer — Storage, keys and deployment boundaries (12 rows)

All rows below are **PROPOSALS**, pending owner confirmation.

| Row ID | Proposed determination / exact target | One-line reason |
| --- | --- | --- |
| [V-206389](../srg/web-server-srg/rules/V-206389.md) | other-layer | PROPOSAL: Platform secret delivery and administrative access controls protect the mounted private key; verify image read access separately under IMG-16. |
| [V-206406](../srg/web-server-srg/rules/V-206406.md) | other-layer | PROPOSAL: Platform orchestrator supplies replica/failover capability when system categorization requires clustering. |
| [V-206407](../srg/web-server-srg/rules/V-206407.md) | other-layer | PROPOSAL: Storage layer must encrypt in-scope information at rest; require data inventory and storage evidence rather than assuming anonymous content is exempt. |
| [V-206408](../srg/web-server-srg/rules/V-206408.md) | other-layer | PROPOSAL: Platform mount/storage layout must separate document data from system files; a directory name alone is not partition evidence. |
| [V-206416](../srg/web-server-srg/rules/V-206416.md) | other-layer | PROPOSAL: Platform ingress/enterprise access controls enforce remote-access policy; require deployed policy evidence. |
| [V-206417](../srg/web-server-srg/rules/V-206417.md) | other-layer | PROPOSAL: Platform network policy/firewall restricts inbound nonsecure zones; require actual deployment boundary evidence. |
| [V-206418](../srg/web-server-srg/rules/V-206418.md) | other-layer | PROPOSAL: Platform ingress/orchestrator can disconnect remote access to served content; require an operational procedure and evidence. |
| [V-206419](../srg/web-server-srg/rules/V-206419.md) | other-layer | PROPOSAL: Host/platform controls distinct administrative identities for security information; this runtime has no local administration endpoint. |
| [V-206423](../srg/web-server-srg/rules/V-206423.md) | other-layer | PROPOSAL: Platform owner integrates the deployed service with organizational security infrastructure and documents the connections. |
| [V-206431](../srg/web-server-srg/rules/V-206431.md) | other-layer | PROPOSAL: Owner assigns stored-user-identifier/password protection to storage/keystore; require a data/secret inventory and assess the rule's explicit no-user-manager NA condition separately. |
| [V-264355](../srg/web-server-srg/rules/V-264355.md) | other-layer | PROPOSAL: Platform controls separated nonlocal maintenance paths; no remote maintenance endpoint exists inside the image. |
| [V-264357](../srg/web-server-srg/rules/V-264357.md) | other-layer | PROPOSAL: Platform secret/keystore service supplies protected key storage with documented safeguards; mounted-key permissions remain an image/deployment check. |

## Exact checker output

The applicability checker validates row structure/pins, not review completion.
It has no missing-review check for applicability worksheets. A successful result
does not authorize adoption or change the profile. Exact outputs are recorded
below after validation.

`python3 scripts/worksheets.py applicability check examples/reference-web-server/applicability/application-server-v4r6.json` — exit 0

```text
applies 28, not-applicable 50, other-layer 35, covered-by 24, undecided 0; the source applies
```

`python3 scripts/worksheets.py applicability check examples/reference-web-server/applicability/web-server-v4r5.json` — exit 0

```text
applies 66, not-applicable 37, other-layer 23, covered-by 0, undecided 0; the source applies
```

The profile checker remains separate:

`python3 scripts/check-profile.py examples/reference-web-server/hardening-profile.json` — exit 1

```text
violation: applicability disa-application-server-srg: reviewed_by is required
violation: applicability disa-application-server-srg reviewed_on: None is not an ISO date
violation: applicability disa-web-server-srg: reviewed_by is required
violation: applicability disa-web-server-srg reviewed_on: None is not an ISO date
2 applicability determinations, 3 deviations; 4 violations, 0 warnings
```

## Validation limits

`python3 -m unittest discover -s tests`: 176 run, 171 passed, exactly the same
five missing-applicability-review failures listed in the owner worksheet.
YAML files parse with `yaml.safe_load`; LF, local links, proposal completeness,
exact batch coverage and `git diff --check` pass. No existing decision file,
profile, checker, test, normative standard, source pin or workflow changed.
No builds, downloads, scanners, runtime tests or architecture validation were
run locally. Existing hosted amd64/arm64 profile failures remain described in
the owner worksheet; this draft does not supply missing platform evidence.
