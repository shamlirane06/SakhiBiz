# SakhiBiz Quality Checklist

**Document ID:** SAK-DOC-DEV-007  
**Revision:** 1.0  
**Status:** Approved Development Standard  
**Applies to:** Claude Code, Cursor and all authorised contributors  
**Project:** SakhiBiz

---

## 1. Purpose

This document defines the mandatory quality checks for all SakhiBiz development work.

Every feature, bug fix, refactor, database change and release must satisfy the applicable checks before being considered complete.

Quality must not be sacrificed for speed.

## 2. Source-of-Truth Documents

Before implementing a feature, contributors must consult the relevant approved documents:

1. `AGENTS.md` – Shared project-wide development rules.
2. `CLAUDE.md` – Claude Code operating instructions.
3. `DESIGN.md` – UI/UX and design standards.
4. `SKILLS-REGISTRY.md` – Approved tools and skills.
5. Master FRS Revision 2 – Functional requirements.
6. Master NFRS Revision 1 – Non-functional requirements.
7. System Architecture Revision 3 – Technical architecture.
8. API Specification Revision 2 – API and backend contracts.
9. Physical Database Design Revision 1 – Proposed database design.
10. RLS and Permission Matrix Revision 1.
11. Offline-First Architecture Revision 1.

If requirements conflict, do not silently choose one. Identify the conflict and request clarification.

## 3. Requirements Quality

Before coding, verify:

- [ ] Requirement has a unique identifier where applicable.
- [ ] User story and business purpose are understood.
- [ ] Acceptance criteria are defined.
- [ ] Relevant business decisions are respected.
- [ ] Permissions and authorised actors are identified.
- [ ] Validation rules are defined.
- [ ] Error and exception cases are considered.
- [ ] Data requirements and relationships are understood.
- [ ] Offline behaviour is considered where relevant.
- [ ] Dependencies and affected modules are identified.

Do not invent missing business rules.

## 4. Code Quality

- [ ] TypeScript strict mode is enabled.
- [ ] Avoid `any` unless justified and documented.
- [ ] Use meaningful variable, function and component names.
- [ ] Keep functions focused and maintainable.
- [ ] Avoid unnecessary code duplication.
- [ ] Separate UI, business logic and data access.
- [ ] Reuse shared types and validation schemas.
- [ ] Handle errors explicitly.
- [ ] Avoid hardcoded secrets, credentials and environment-specific values.
- [ ] Remove unused imports, variables and debugging statements.
- [ ] Avoid unnecessary dependencies.
- [ ] Follow established project formatting and linting rules.

## 5. Frontend Quality

- [ ] Follow `DESIGN.md`.
- [ ] Support desktop, tablet and mobile layouts.
- [ ] Provide loading, empty, success and error states.
- [ ] Provide disabled and validation states where applicable.
- [ ] Prevent accidental duplicate submissions.
- [ ] Use accessible labels and semantic elements.
- [ ] Support keyboard navigation.
- [ ] Maintain sufficient colour contrast.
- [ ] Avoid colour-only communication.
- [ ] Respect reduced-motion preferences.
- [ ] Provide understandable user feedback.
- [ ] Verify all interactive controls actually work.

## 6. Database and Supabase Quality

- [ ] Database changes use version-controlled migrations.
- [ ] Migrations are reviewed before execution.
- [ ] Foreign keys and constraints are appropriate.
- [ ] Tenant isolation is enforced.
- [ ] RLS is enabled and tested for exposed business data.
- [ ] Users cannot access another business's records without explicit authorisation.
- [ ] Sensitive operations use secure server-side workflows.
- [ ] Financial and inventory transactions preserve integrity.
- [ ] Monetary calculations use appropriate decimal/numeric types.
- [ ] Duplicate submissions are safely handled.
- [ ] Important operations are auditable.
- [ ] Database types are regenerated or updated when schema changes.
- [ ] No service-role credentials are exposed to client applications.

## 7. Business Rule Quality

Every relevant implementation must respect these approved decisions:

### Inventory
- Moving Weighted Average Cost at product-variant level.
- Historical purchase costs are preserved.
- Sellable and unsellable returns are handled differently.

### Finance
- Cash and Accrual views remain separate.
- Partial payments and outstanding amounts are represented correctly.
- GST classifications are not guessed.

### Stock and Orders
- Stock deduction follows the approved payment and reservation rules.
- No duplicate stock deduction.
- Unresolved payment-state rules must be clarified before implementation.

### Returns
- Returns link to original sales.
- Refund and stock restoration must not be duplicated.

### Permissions
- Role permissions and individual overrides are respected.
- Users cannot grant themselves additional permissions.

### Offline
- Non-conflicting changes may sync automatically.
- Important conflicts preserve both versions for authorised review.
- Pending transactions must never be silently discarded.

### AI
- AI recommendations show supporting evidence and uncertainty.
- Deterministic application logic remains authoritative for financial, inventory and tax calculations.
- AI must not silently modify business records.

## 8. Security and Privacy Quality

- [ ] Authentication and authorisation are verified.
- [ ] RLS policies are tested.
- [ ] Input validation is applied at trusted boundaries.
- [ ] Secrets are stored securely.
- [ ] Sensitive information is not unnecessarily logged.
- [ ] File uploads are validated and access-controlled.
- [ ] API and database permissions follow least privilege.
- [ ] Cross-business access tests are included.
- [ ] Important administrative operations are audited.
- [ ] No insecure test bypass remains in production code.

See `SECURITY.md` for detailed security requirements.

## 9. Testing Requirements

Applicable tests must be implemented and executed.

### Unit tests
- Business logic.
- Calculations.
- Validation.
- Utility functions.
- State transformations.

### Integration tests
- Database operations.
- Authentication and authorisation.
- RLS policies.
- PostgreSQL functions.
- Edge Functions.
- Transaction integrity.

### UI tests
- Rendering.
- User interactions.
- Form validation.
- Loading and error states.
- Responsive behaviour where practical.

### End-to-end tests
- Critical user workflows.
- Business creation.
- Product creation.
- Inventory updates.
- Sales and payments.
- Permission restrictions.

### Offline tests
- Local persistence.
- Retry behaviour.
- Duplicate prevention.
- Conflict detection and resolution.
- Recovery after interrupted sync.

Do not claim a test passed unless it was actually executed.

## 10. Performance and Reliability

- [ ] Avoid unnecessary database queries.
- [ ] Use pagination for large collections.
- [ ] Avoid unnecessary re-rendering.
- [ ] Load expensive features only when required.
- [ ] Handle network failures.
- [ ] Handle empty and large datasets.
- [ ] Ensure safe retry behaviour.
- [ ] Preserve user data during failures.
- [ ] Avoid blocking the interface during long operations.

## 11. Documentation Quality

- [ ] Public functions and complex logic are documented where necessary.
- [ ] Database migrations include clear intent.
- [ ] API contracts are updated when changed.
- [ ] Relevant architecture decisions are recorded.
- [ ] Environment variables are documented without exposing secrets.
- [ ] Setup instructions remain accurate.
- [ ] Known limitations are disclosed.

## 12. Git Quality

- [ ] Changes are reviewed before committing.
- [ ] Commit messages explain the change.
- [ ] Unrelated changes are not bundled.
- [ ] Secrets and generated sensitive files are excluded.
- [ ] No accidental deletion of important files.
- [ ] No unreviewed dependency changes.
- [ ] Existing user changes are preserved.

## 13. Definition of Done

A feature is complete only when:

1. Approved requirements are implemented.
2. Applicable business rules are respected.
3. Security and permissions are implemented.
4. Validation and error handling are complete.
5. Relevant tests pass.
6. No critical or high-severity known defect remains unresolved without explicit approval.
7. UI meets the design and accessibility standards.
8. Documentation is updated.
9. Changes are reviewed.
10. Results and remaining limitations are reported accurately.

## 14. Development Agent Completion Report

Every substantial development task must conclude with:

- Feature or issue implemented.
- Files created or modified.
- Requirements addressed.
- Database changes and migrations.
- Security and permission changes.
- Tests executed and results.
- Build and lint results.
- Known limitations.
- Outstanding decisions or risks.
- Recommended next step.

Never report unexecuted tests, unverified installations or incomplete features as completed.

## 15. Governing Principle

**A feature is not complete merely because it works once. It must be secure, tested, understandable, maintainable and consistent with SakhiBiz's approved requirements.**