# Architecture

## Status

This is a conceptual architecture based only on the supplied design. It does
not select implementation technologies, providers, cryptographic parameters,
or legal interpretations. Named standards and legal references are listed in
[Requirements](requirements.md#research-and-references) as unverified.

## Design boundaries

### Transparency records

The design uses a tokenless Merkle transparency log to make records
independently verifiable without making tradable-token issuance an early
dependency. The choice of Merkle tree format, hash function, record encoding,
proof format, and verification interface is pending.

RFC 3161 timestamping and WORM storage are intended for early approval gates.
The timestamp authority, WORM service, retention period, access controls,
availability objectives, and failure handling are pending. The design does not
yet define how timestamp evidence is associated with a log checkpoint.

### Personal-data boundary

Personal data stays outside append-only ledgers. The architecture must define
which components may hold personal data, how records refer to any off-ledger
material without exposing it, and how correction or erasure requests are
handled. Those details are pending and must be reviewed before implementation.
No personal-data field is proposed for a transparency record. Strict schemas
can reject undeclared fields, but cannot detect personal data embedded in an
allowed string; value-level controls remain pending.

### Digital objects and rights

The system keeps digital-object ownership separate from copyright and license
terms. The storage model, written-transfer evidence, permitted-use controls,
and review process are pending. The architecture does not make a legal
determination about whether a particular transaction transfers rights.

### Validation and approval

Structured schema validation and human approval are gates before execution.
Each step requires its own recorded approval before that step proceeds. The
identity and access-control model, approval evidence format, revocation
behavior, and code-generation gate are pending.

Cryptographic controls must use a documented OWASP/NIST baseline. The selected
publications and versions, key lifecycle, algorithms, parameter values, and
rotation process are pending. No cryptographic configuration is prescribed by
this conceptual document.

## Conceptual modules

These module boundaries describe responsibilities, not selected software
components or interfaces.

| Module | Responsibility | Open decisions |
| --- | --- | --- |
| Record validation | Check proposed record structures against an approved schema before recording or execution. | Schema format, validation implementation, rejection handling, numeric thresholds. |
| Transparency log | Maintain tokenless Merkle records and support verification. | Tree format, hashes, event encoding, proof interface, storage layout. |
| Timestamp evidence | Associate RFC 3161 timestamp evidence with approved gates. | Timestamp authority, request policy, evidence format, renewal or expiry handling. |
| WORM evidence | Preserve early-gate evidence in write-once, read-many storage. | Provider, retention, access controls, availability and recovery requirements. |
| Personal-data boundary | Keep personal data outside append-only ledgers and control references to off-ledger data. | Data inventory, permitted stores, reference design, erasure and correction process. |
| Rights records | Represent object ownership separately from copyright and license terms. | Record types, written-transfer evidence, review and dispute process. |
| Human approval | Require human approval for each defined implementation or automation step. | Approver roles, approval evidence, refusal and revocation behavior. |
| Cryptographic baseline | Apply the selected and documented OWASP/NIST guidance. | Source publications, versions, algorithms, parameters, key management. |

## Data flow

1. A proposed record is checked against the approved schema.
2. The approval gate checks for the required human approval before execution.
3. An approved event is prepared for the transparency log without personal data.
4. Timestamp and WORM evidence are produced for the applicable early gate.
5. Verification checks are performed using the approved log and evidence formats.

This sequence captures the supplied design intent. The exact event lifecycle,
failure behavior, ordering guarantees, and evidence relationships remain
unresolved. No step may execute until its specific approval requirements are
defined and approved.

## Configuration and operational controls

The following configuration must be decided and documented before
implementation:

- Selected timestamp and WORM providers, if any
- Log format, hash function, proof format, and verification method
- Cryptographic baseline publications, versions, algorithms, and parameters
- Data retention, access control, recovery, and availability requirements
- Approval roles, evidence, refusal, and revocation handling
- Numeric acceptance thresholds and applicable safety or public engineering
  standards

The required “assets-driven architecture standard” is not defined in the
supplied material; its source and application are pending. The project,
publication, modification, and administrator-continuity processes are also
pending specification.

## Safety and public engineering standards

Before implementation or public technical publication, the project must identify
the applicable safety and public engineering standards and explain their
relevance to personal and collective safety using verified sources. The
standards and required assessment are pending. No safety or compliance outcome
is claimed by this document.
