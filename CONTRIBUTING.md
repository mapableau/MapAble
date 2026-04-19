# Contributing to MapAble

## Philosophy
MapAble is built as a participant-led platform for care, transport, and employment.

Every contribution should answer:
**Does this make the platform more usable, accessible, and empowering for people with disabilities?**

---

## Development Principles

### 1. Accessibility-first
- All UI must consider diverse physical and communication needs
- Avoid complex interactions where simpler ones exist

### 2. Modular design
- Features must live in clearly defined domains (core, transport, care, jobs, orchestration, compliance)
- Avoid cross-module coupling

### 3. Reusability
- If multiple modules need it → belongs in Core
- If only one module needs it → keep it local

### 4. Auditability
- Sensitive actions must be traceable
- Avoid silent side effects

---

## Branching

Use prefixes:
- core/
- transport/
- care/
- jobs/
- orchestration/
- compliance/
- infra/

Example:
`transport/trip-request-flow`

---

## Pull Requests

Each PR should:
- Reference a roadmap issue
- Clearly state impact and scope
- Include acceptance checks

---

## Acceptance Checklist

- [ ] Works across desktop and mobile
- [ ] Accessibility reviewed
- [ ] Permissions enforced
- [ ] No breaking changes without note
- [ ] Documentation updated

---

## Roadmap Alignment

Contributors should align work to one of the following phases:
- Phase 0: Foundation
- Phase 1: Managed Marketplace
- Phase 2: Orchestration + Governance
- Phase 3: Compliance + Scale

---

## Final Note

MapAble is not just software.
It is infrastructure for independent living.
