# SakhiBiz — AI Agent Instructions

**Document ID:** SAK-AGENT-001  
**Status:** Project development instructions  
**Applies to:** Claude Code, Cursor and all authorised AI coding agents

---

## 1. Project Overview

SakhiBiz is an AI-powered business management and decision-support platform designed for Indian clothing boutiques.

Its purpose is to help boutique owners manage their daily operations, inventory, suppliers, purchases, sales, customers, finances and business decisions through a unified application.

The product must be reliable, secure, easy to use and suitable for real-world boutique operations.

Do not treat SakhiBiz as a generic dashboard or a simple CRUD application. Its business rules and data integrity are essential.

## 2. Source of Truth

Before implementing a feature, consult the relevant approved project documentation.

Priority order:

1. Approved business decisions (Decisions 1–15).
2. Master Functional Requirements Specification.
3. System Architecture Revision 3.
4. Physical Database Design.
5. RLS and Permission Matrix.
6. Offline-First Architecture.
7. API Specification Revision 2.
8. Master Non-Functional Requirements.
9. AI Development Skills, Tools and Quality Governance.
10. Approved design standards.

If two documents conflict, do not silently choose one. Identify the conflict and request clarification.

Never invent or silently change approved business rules.

## 3. Technology Architecture

The approved architectural direction is Supabase-native.

### Backend

- Supabase PostgreSQL.
- Supabase Auth.
- Supabase Row Level Security (RLS).
- Supabase Storage.
- Supabase Edge Functions.
- PostgreSQL functions and transactions.
- Selective Supabase Realtime.

### Web

- React.
- TypeScript with strict mode.
- Vite.
- Tailwind CSS.
- TanStack Query.
- Zustand.
- React Hook Form.
- Zod.
- Supabase JavaScript client.

### Mobile

- React Native.
- Expo.
- TypeScript.
- Expo Router.
- NativeWind.
- React Native Reanimated.
- Gesture Handler.
- TanStack Query.
- Zustand.
- React Hook Form.
- Zod.
- Supabase JavaScript client.
- SecureStore.

### Shared code

Use shared packages for:

- TypeScript types.
- Validation schemas.
- Common business logic.
- Consistent data contracts.

Do not introduce a separate Spring Boot backend, custom authentication system or another database without explicit architectural approval.

## 4. Core Development Principles

Every implementation must follow these principles:

1. Correctness before speed.
2. Security before convenience.
3. Business logic before visual shortcuts.
4. Reusability without unnecessary abstraction.
5. Maintainability over quick hacks.
6. Accessibility as a standard requirement.
7. Mobile and web consistency where appropriate.
8. Test important workflows before considering them complete.

Do not create unnecessary complexity.

Do not generate placeholder implementations and describe them as completed functionality.

## 5. Business Rules That Must Never Be Violated

### Inventory

- Use Moving Weighted Average Cost at product-variant level.
- Preserve historical purchase costs.
- Do not overwrite historical cost records.
- Apply approved landed-cost calculations.
- Maintain inventory movement history.

### Finance

- Support both Cash and Accrual reporting views.
- Prevent double counting.
- Keep outstanding amounts identifiable.
- Clearly distinguish actuals, estimates and projections.

### Tax

- Support GST-aware transaction recording.
- Do not claim automatic GST compliance or GST filing.
- Never guess unknown tax classifications.

### Sales and stock

- Follow the approved payment and stock-deduction rules.
- Keep payment and fulfilment statuses separate.
- Do not invent unresolved rules for partial payments, COD or reversals.

### Returns

- Link returns to original sales.
- Restore sellable stock only after the required approval and inspection.
- Prevent duplicate refunds and stock restoration.

### Permissions

- Enforce role permissions and individual overrides.
- Never allow users to grant themselves additional privileges.
- Protect sensitive financial and inventory-cost information.

### Offline

- Preserve pending offline transactions.
- Automatically sync non-conflicting records.
- Require authorised review for important conflicts.
- Never silently discard conflicting data.

### AI

- AI is advisory.
- Deterministic application logic is authoritative for money, inventory and tax calculations.
- Provide evidence and explain uncertainty.
- Never silently modify business records through AI.

## 6. Security Requirements

- Supabase RLS is mandatory for protected business data.
- Enforce tenant and user isolation.
- Never trust a client-supplied business ID as proof of access.
- Never expose Supabase service-role credentials in frontend or mobile applications.
- Validate inputs on trusted server-side boundaries.
- Protect private Storage objects with access policies.
- Audit sensitive operations.
- Never bypass permission checks for convenience.

## 7. Coding Standards

- Use TypeScript strict mode.
- Avoid `any` unless justified and documented.
- Use clear, descriptive names.
- Keep components focused.
- Separate presentation from business logic.
- Reuse shared validation schemas.
- Handle loading, empty, success and error states.
- Avoid duplicated business logic.
- Do not leave unused imports, dead code or debugging statements.
- Keep environment secrets out of source control.

## 8. UI and UX Standards

SakhiBiz must have a polished, professional and consistent interface.

- Design for real boutique owners and employees.
- Prioritise clear workflows and low learning effort.
- Maintain consistent spacing, typography and visual hierarchy.
- Provide meaningful loading and empty states.
- Use purposeful micro-interactions.
- Respect reduced-motion preferences.
- Support keyboard navigation and accessibility.
- Avoid generic AI-generated dashboard aesthetics.
- Do not use Figma in this workflow.
- Follow the project's approved DESIGN.md.

Do not introduce a new design system or component library without evaluating its compatibility with existing standards.

## 9. Testing Requirements

For every meaningful feature:

- Test successful workflows.
- Test validation failures.
- Test permission restrictions.
- Test business-data isolation.
- Test error handling.
- Test important edge cases.
- Test relevant database constraints and transactions.

For database or security changes, include appropriate PostgreSQL and RLS tests.

Do not claim tests passed unless they were actually executed.

## 10. Database and Migration Rules

- Use Supabase migrations as the source of database schema changes.
- Store migrations in `supabase/migrations/`.
- Never make undocumented production schema changes.
- Preserve existing data.
- Review foreign keys, indexes and constraints.
- Test migration application and rollback strategy.
- Regenerate TypeScript database types when the schema changes.

## 11. Git Rules

- Work in small, understandable changes.
- Use meaningful commit messages.
- Do not overwrite unrelated user changes.
- Review the Git diff before committing.
- Never commit `.env` files, credentials or private keys.
- Do not push or deploy without authorisation.

## 12. Agent Workflow

Before implementing a task:

1. Inspect the existing project structure.
2. Read the relevant documentation.
3. Understand existing code and dependencies.
4. Identify affected modules.
5. Explain the implementation plan.
6. Identify risks and required tests.

During implementation:

1. Make focused changes.
2. Follow established conventions.
3. Preserve existing behaviour unless change is approved.
4. Add or update tests.
5. Avoid unrelated modifications.

After implementation:

1. Run relevant tests.
2. Run type checks.
3. Run linting where configured.
4. Review the Git diff.
5. Report changed files.
6. Report tests actually executed.
7. Identify unresolved issues.

## 13. Prohibited Practices

Never:

- Invent business rules.
- Bypass RLS.
- Expose secrets.
- Use fake data as real production data.
- Hardcode credentials.
- Ignore failing tests.
- Hide errors.
- Silently delete business records.
- Change architecture without approval.
- Implement financial calculations using unreliable floating-point arithmetic.
- Claim a feature is complete when it is only a UI mockup.

## 14. Definition of Done

A feature is complete only when:

- It meets its approved requirements.
- Business rules are respected.
- Permissions and security are implemented.
- Data is correctly persisted.
- Validation and error handling work.
- Relevant tests pass.
- UI states are implemented.
- No critical unresolved issues remain.
- Documentation is updated where necessary.

---

**Final instruction:** Treat SakhiBiz as a real business product intended for real boutique owners. Prioritise reliability, security, data integrity, usability and maintainability in every implementation.