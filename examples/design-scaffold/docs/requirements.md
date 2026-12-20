# Requirements

## Status and scope

This document records the supplied design direction. It is not a legal
assessment, compliance certification, or final implementation specification.
The project name, product scope, numeric benchmarks, and applicable constraints
have not been supplied.

The terms **MUST**, **MUST NOT**, and **SHOULD** express requirement strength.
The meaning of these terms follows [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119);
the source could not be reached from this environment, so this reference is
pending verification.

## Functional requirements

### Proof records

- The system MUST use a tokenless Merkle transparency log for verifiable
  records. It MUST NOT require issuance of a tradable token as an early gate.
- The system MUST support RFC 3161 timestamping and WORM storage for early
  approval gates. The timestamping and storage providers, configuration, and
  retention periods are pending.
- Append-only ledger records MUST NOT contain personal data. Personal data MUST
  remain outside append-only ledgers. The method for detecting, preventing,
  and handling attempted submission of personal data is pending.
- A record schema MUST reject undeclared fields. This structural check does not
  detect personal data embedded in an otherwise allowed string; value-level
  review and handling remain pending.

### Digital objects and rights

- Records MUST distinguish ownership of a digital object from copyright and
  license terms.
- The system MUST NOT imply that purchasing or using a digital object transfers
  copyright or license rights unless those rights are explicitly transferred
  in writing. The required record format and legal review process are pending.

### Validation and approval

- Structured schema validation and human approval MUST occur before execution.
- Cryptographic controls MUST follow an OWASP/NIST baseline selected and
  documented before implementation. The exact publications, versions, and
  configuration requirements are pending.
- Each implementation or automation step MUST be reviewed and approved by the
  designated human approver before that step is executed.
- The assistant MUST remain advisory. Final design and approval authority
  belongs to the designated human approver.

## Acceptance scenarios

These are draft behavior descriptions. Numeric pass/fail thresholds, test
fixtures, and the final approval workflow are pending; no thresholds have been
inferred.

```gherkin
Feature: Append-only record privacy

  Scenario: A record contains only approved non-personal fields
    Given a proposed append-only record
    When the record is checked against the approved record schema
    Then a record containing an undeclared field is rejected
    And the rejected record is not written to an append-only ledger

Feature: Rights are represented separately

  Scenario: Object ownership is recorded separately from copyright and license
    Given a digital object with ownership, copyright, and license information
    When its records are prepared
    Then ownership is represented separately from copyright and license terms
    And no rights transfer is implied unless explicitly recorded in writing

Feature: Human approval gates execution

  Scenario: A step without approval is not executed
    Given a defined implementation or automation step
    When the designated human approver has not approved that step
    Then the step is not executed
```

## Documentation and project information

The project documentation is expected to cover repository layout, architecture,
modules, technical specifications, configuration, requirements, dependencies,
setup, code examples, implementation patterns, a glossary, and role-based
guidance for users, customers, engineers, and administrators. Project,
publication, modification, and administrative continuity processes are also
required. Detailed content and owner assignments are pending.

The project README, all project tasks, qualifications, benchmarks, required
documents, approval process, code-generation gate, and applicable constraints
are pending confirmation.

The JSON Schema drafts in `schemas/` are initial structures based only on the
supplied concepts. They do not define every project field, validate legal
rights, or detect personal data within allowed string values.

The meaning and source of the requested “assets-driven architecture standard”
are not supplied. Its application to the design remains pending clarification.
Technical documentation and any future public articles MUST apply that
standard after its definition and authoritative source are provided.

The design MUST identify applicable safety and public engineering standards
before implementation and explain their relevance to personal and collective
safety using verified sources. The applicable standards and assessment are
pending; no safety claim is made here.

## Research and references

Primary sources were not reachable during preparation because external DNS
resolution failed. The links below identify the source locations for later
verification; their contents, versions, and applicability have not been checked
in this environment.

| Supplied reference | Source location | Verification status |
| --- | --- | --- |
| RFC 3161, Time-Stamp Protocol | [RFC Editor](https://www.rfc-editor.org/rfc/rfc3161) | Not verified here; RFC Editor is the standards publication source. |
| RFC 2119, requirement keywords | [RFC Editor](https://www.rfc-editor.org/rfc/rfc2119) | Not verified here; RFC Editor is the standards publication source. |
| EDPB Guidelines 02/2025 v2.0 | [EDPB guidelines index](https://www.edpb.europa.eu/our-work-tools/our-documents/guidelines_en) | Title, version, existence, and applicability not verified; confirm against the EDPB publication. |
| 17 U.S.C. §§ 202 and 204 | [U.S. House Office of the Law Revision Counsel](https://uscode.house.gov/) | Sections and applicability not verified here; this is the official U.S. Code publisher. |
| OWASP cryptographic guidance | [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/cheatsheets/Cryptographic_Storage_Cheat_Sheet.html) | Publication and version not verified here; select a specific baseline before implementation. |
| NIST cryptographic guidance | [NIST Computer Security Resource Center](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final) | Publication and applicability not verified here; select a specific baseline before implementation. |

No product or service provider has been selected. Provider-specific customer
feedback and provider-hosted Q&A therefore remain out of scope until a provider
is identified. No customer feedback was supplied.
