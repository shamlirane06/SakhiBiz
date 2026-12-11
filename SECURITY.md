# SakhiBiz Security Standards

**Document ID:** SAK-DOC-DEV-008  
**Revision:** 1.0  
**Status:** Approved Development Standard  
**Applies to:** Claude Code, Cursor, authorised contributors and all application components  
**Project:** SakhiBiz

---

## 1. Purpose

This document establishes mandatory security and privacy requirements for SakhiBiz.

SakhiBiz handles sensitive business information, including:

- Business profiles and employee information.
- Product catalogues and inventory.
- Supplier and purchase records.
- Customer information.
- Sales, payments and refunds.
- Expenses, costs and profit margins.
- Financial reports.
- Uploaded invoices and business documents.
- AI-generated business insights.

All development must follow secure-by-default principles.

Security must be considered during design, implementation, testing and deployment, not added after development.

## 2. Security Principles

Every contributor must follow these principles:

1. Least privilege: Grant only the permissions necessary.
2. Defence in depth: Use multiple security layers.
3. Secure by default: New resources must not be publicly accessible without approval.
4. Zero trust: Never trust client-supplied identity, business IDs or permission claims without server-side verification.
5. Tenant isolation: One business must not access another business's data.
6. Data minimisation: Collect and expose only necessary information.
7. Fail securely: Errors must not expose sensitive information.
8. Auditability: Important operations must be traceable.
9. Privacy by design: Protect personal and business information throughout its lifecycle.
10. Explicit authorisation: Sensitive operations require verified permissions.

## 3. Approved Security Architecture

SakhiBiz uses the approved Supabase-native architecture:

- Supabase Auth for authentication.
- Supabase PostgreSQL for persistent data.
- PostgreSQL Row Level Security (RLS) for data access control.
- PostgreSQL functions for atomic database workflows.
- Supabase Edge Functions for secure server-side operations.
- Supabase Storage with private buckets and access policies.
- Selective Supabase Realtime.
- Client applications must use authenticated sessions and authorised access.

The architecture must not introduce an alternative authentication or backend system without an approved architecture decision.

## 4. Authentication Security

### 4.1 Authentication Requirements

- Users must authenticate before accessing protected business information.
- Use Supabase Auth.
- Support approved authentication methods.
- Verify user identity on trusted server-side boundaries.
- Protect authentication tokens.
- Use secure session handling.
- Handle expired and revoked sessions.
- Provide secure logout.
- Prevent unauthorised account access.

### 4.2 Password and Credential Protection

- Never store plaintext passwords.
- Never log passwords or authentication tokens.
- Never expose service-role keys.
- Do not hardcode credentials in source code.
- Use environment variables and approved secret management.
- Do not commit `.env` files containing real secrets.
- Provide safe environment variable examples without real credentials.

### 4.3 Session Security

- Validate authentication for protected operations.
- Respect token expiry and revocation.
- Avoid storing sensitive credentials in insecure browser storage.
- Use appropriate secure storage on mobile.
- Do not assume that hiding a UI element provides security.

## 5. Business and Tenant Isolation

Tenant isolation is a critical security requirement.

Every business-owned record must be associated with an authorised business context.

### Mandatory rules

- Users may access only businesses in which they have an active authorised membership.
- Business membership must be verified server-side.
- Client-supplied `business_id` must never be trusted by itself.
- Database queries must enforce business isolation.
- RLS must protect exposed business tables.
- Related records must not bypass tenant restrictions.
- Storage access must enforce business ownership and membership.
- Realtime subscriptions must respect the same access boundaries.
- Cross-business access must be explicitly tested.

### Prohibited behaviour

- Fetching all businesses' records and filtering them only in the frontend.
- Allowing users to change business IDs to access another business.
- Relying only on hidden navigation or disabled buttons.
- Disabling RLS to make application development easier.
- Using unrestricted database policies in production.

## 6. PostgreSQL Row Level Security

RLS is mandatory for exposed tables containing protected data.

### Policy requirements

Every applicable table must have reviewed policies for:

- SELECT
- INSERT
- UPDATE
- DELETE

Policies must verify:

- Authenticated user identity.
- Active business membership.
- Business ownership or authorised membership.
- Relevant role permissions.
- Individual permission overrides where applicable.
- Record ownership or business association.
- Valid state transitions for sensitive workflows.

### Important safeguards

- Enable RLS on protected tables.
- Use restrictive policies where appropriate.
- Review policy interactions and default-deny behaviour.
- Avoid broad `USING (true)` or `WITH CHECK (true)` policies.
- Prevent privilege escalation.
- Test access using multiple users and multiple businesses.
- Verify that database functions do not accidentally bypass required access checks.

Security-definer functions must use a controlled `search_path`, explicit authorisation checks and minimum privileges.

No production table may be considered secure merely because an RLS policy exists. Its actual behaviour must be tested.

## 7. Role-Based and Individual Permissions

SakhiBiz has these predefined roles:

- Owner
- Manager
- Sales Staff
- Inventory Staff
- Finance Staff

### Permission requirements

- Permissions must be granular.
- Role defaults must be configurable by the owner.
- Individual employee overrides must be respected.
- Sensitive financial information must be restricted.
- Users cannot grant themselves permissions.
- Users cannot bypass approval workflows.
- Owner protections must be maintained.
- Permission changes must be audited.

Actions such as approve, archive and export must be authorised through trusted business logic.

Frontend permission checks are supplementary, not authoritative.

## 8. API and Server-Side Security

### 8.1 Edge Functions

Edge Functions must:

- Validate authentication.
- Verify business membership.
- Verify permissions.
- Validate all inputs.
- Enforce business rules.
- Use secure environment secrets.
- Apply safe error handling.
- Log important operations without exposing sensitive data.
- Implement idempotency for operations requiring safe retries.
- Apply appropriate request limits and abuse protection.

### 8.2 PostgreSQL Functions

Critical multi-record operations must use appropriately designed database transactions or PostgreSQL functions.

Examples:

- Completing a sale.
- Recording payments.
- Updating inventory.
- Processing returns.
- Issuing refunds.
- Applying purchase receipts.
- Calculating and recording financial changes.

Functions must enforce authorised access and preserve transaction integrity.

### 8.3 Client Applications

- Never expose the Supabase service-role key.
- Never rely on client-side authorisation alone.
- Never trust client-supplied calculated totals for authoritative financial operations.
- Validate important values on trusted server-side boundaries.
- Avoid exposing internal database errors to end users.

## 9. Financial and Inventory Security

Financial and inventory records require additional protection.

### Financial records

- Restrict access to costs, margins, expenses and financial reports.
- Protect payment and refund operations.
- Prevent unauthorised changes to historical financial records.
- Record important corrections and reversals.
- Preserve audit history.
- Prevent duplicate payment and refund processing.

### Inventory records

- Restrict sensitive inventory operations by permission.
- Preserve purchase cost history.
- Prevent duplicate stock deductions.
- Prevent unauthorised stock adjustments.
- Record inventory movements.
- Preserve traceability between purchases, receipts, sales and returns.

### Critical principle

Financial and inventory calculations must be authoritative application/database operations, not unverified AI outputs.

## 10. Input Validation and Injection Protection

All untrusted inputs must be validated.

Examples include:

- Names and contact information.
- Product descriptions.
- SKU and variant information.
- Prices and quantities.
- Tax values.
- Uploaded file metadata.
- Search and filter parameters.
- Imported CSV and Excel content.
- API request payloads.

Requirements:

- Validate input types and ranges.
- Apply appropriate length limits.
- Reject invalid or unexpected values.
- Use parameterised database queries.
- Avoid unsafe dynamic SQL.
- Protect against SQL injection.
- Protect against cross-site scripting (XSS).
- Apply appropriate output encoding.
- Protect against CSRF where the authentication and request architecture requires it.
- Never rely on frontend validation alone.

## 11. File and Storage Security

Business documents may include invoices, purchase records, product images and attachments.

Requirements:

- Use private Storage buckets by default.
- Validate file type and size.
- Do not trust file extensions alone.
- Restrict file access to authorised business members.
- Generate access links with appropriate restrictions and expiry.
- Prevent path traversal and unauthorised file replacement.
- Avoid publicly exposing invoices or financial documents.
- Preserve attachment relationships.
- Audit sensitive file operations where appropriate.

Malware scanning and advanced file inspection must be evaluated before production deployment.

## 12. Offline and Synchronisation Security

Offline functionality must preserve security when devices are disconnected.

Requirements:

- Protect locally persisted business information.
- Use appropriate secure storage for sensitive mobile credentials.
- Enforce permissions during synchronisation.
- Revalidate membership and authorisation on the server.
- Never trust an offline permission decision as permanent.
- Preserve pending transactions safely.
- Prevent duplicate submissions using idempotency.
- Detect stale and conflicting records.
- Preserve both versions for important conflicts.
- Require authorised review for important conflicts.
- Record conflict resolution.
- Avoid exposing one user's local business data to another user on a shared device.

Logout and account switching must handle locally cached data safely.

Exact local database encryption and synchronisation implementation must be finalised in the approved offline architecture.

## 13. AI Security and Data Privacy

AI features must follow strict access and transparency rules.

- AI may access only data the requesting user is authorised to access.
- Do not send unnecessary customer or business information to AI providers.
- Never expose one business's information in another business's AI response.
- Apply provider-specific privacy and retention reviews before integration.
- Do not place credentials or secrets in prompts.
- Treat imported content and external documents as untrusted input.
- Protect against prompt injection.
- Separate instructions from untrusted business data.
- Do not let AI execute unrestricted database operations.
- Do not allow AI to silently change financial, inventory or customer records.
- Show supporting evidence and limitations for AI-generated insights.

AI recommendations must remain advisory unless an explicitly authorised and controlled workflow is approved.

## 14. Audit Logging and Monitoring

Important operations must generate appropriate audit records.

Examples:

- Login and security-sensitive account events.
- Business membership changes.
- Employee permission changes.
- Financial record changes.
- Stock adjustments.
- Purchase and sales changes.
- Refund approvals.
- Data exports.
- Sensitive document access where appropriate.
- Administrative actions.
- Security-related failures.

Audit records should include relevant actor, action, resource, business context and timestamp.

Requirements:

- Restrict audit-log access.
- Prevent unauthorised modification.
- Avoid storing passwords, tokens and unnecessary personal information.
- Monitor suspicious access patterns.
- Monitor repeated authentication failures.
- Review critical security events.
- Define alerting and incident escalation procedures.

## 15. Data Protection and Retention

- Collect only required personal information.
- Restrict access to customer and employee data.
- Protect data in transit using HTTPS/TLS.
- Use appropriate encryption at rest through managed infrastructure and storage.
- Apply retention policies according to approved legal requirements.
- Support authorised data export and account closure workflows.
- Restrict retained records after account closure.
- Delete eligible data according to approved retention and backup-expiry policies.
- Do not use production customer data in development or testing without explicit authorisation and appropriate safeguards.

Applicable Indian privacy and data protection requirements must be reviewed before production release.

## 16. Environment and Deployment Security

Maintain separate environments:

1. Development
2. Staging
3. Production

Requirements:

- Use separate environment credentials.
- Never use production secrets in local development.
- Restrict production access.
- Review database migrations before production execution.
- Protect deployment credentials.
- Use secure CI/CD secrets.
- Enable appropriate monitoring.
- Maintain backup and recovery procedures.
- Avoid exposing development tools or debugging endpoints publicly.
- Review security settings before each release.

## 17. Dependency and Supply Chain Security

- Use approved dependencies.
- Prefer maintained and reputable packages.
- Review new packages before adoption.
- Avoid unnecessary dependencies.
- Monitor known vulnerabilities.
- Update vulnerable packages through controlled changes.
- Use lockfiles.
- Avoid installing unknown scripts or tools without review.
- Review dependency permissions and lifecycle scripts where appropriate.

## 18. Security Testing

Security testing is mandatory before production release.

### Authentication tests

- Unauthenticated users cannot access protected records.
- Expired or revoked sessions are rejected.
- Account switching does not expose previous user data.

### Tenant isolation tests

- Business A cannot access Business B's data.
- Changing client-supplied business IDs does not bypass access restrictions.
- Related records cannot leak across businesses.
- Storage and Realtime respect tenant isolation.

### Permission tests

- Sales Staff cannot access restricted financial information.
- Inventory Staff cannot perform unauthorised financial actions.
- Finance Staff cannot perform unauthorised inventory operations.
- Users cannot grant themselves permissions.
- Approval workflows enforce authorised roles.

### API and database tests

- Invalid input is rejected.
- SQL injection attempts do not succeed.
- Unauthorised function calls are rejected.
- Duplicate submissions do not duplicate financial or inventory operations.
- Transactions preserve consistency after failures.

### Offline tests

- Offline data does not leak across accounts.
- Reconnection does not duplicate transactions.
- Important conflicts require authorised resolution.
- Revoked access is enforced during subsequent synchronisation.

### Release checks

- [ ] RLS policies reviewed and tested.
- [ ] Authentication tested.
- [ ] Tenant isolation tested.
- [ ] Permission matrix tested.
- [ ] Sensitive workflows tested.
- [ ] Storage policies tested.
- [ ] Secrets scanned.
- [ ] Dependencies checked.
- [ ] Security logging reviewed.
- [ ] Backup and recovery procedures verified.

## 19. Prohibited Practices

The following are prohibited:

- Committing real credentials or secrets.
- Exposing service-role keys in client code.
- Disabling RLS to make features work.
- Granting unrestricted database access.
- Trusting client-side permission checks.
- Allowing arbitrary cross-business queries.
- Logging passwords or authentication tokens.
- Using production data casually in test environments.
- Bypassing payment, refund or inventory validation.
- Allowing AI to make silent financial changes.
- Ignoring critical security vulnerabilities.
- Claiming security testing passed without execution.
- Deploying known critical vulnerabilities without explicit security approval and documented mitigation.

## 20. Security Incident Response

If a security incident or suspected vulnerability is discovered:

1. Stop the affected operation or deployment when necessary.
2. Preserve relevant logs and evidence.
3. Identify affected systems and business data.
4. Notify the authorised project/security owner.
5. Revoke compromised credentials or sessions where appropriate.
6. Contain the vulnerability.
7. Investigate the root cause.
8. Implement and test the fix.
9. Assess potential data exposure.
10. Follow applicable notification and legal obligations.
11. Document the incident and preventive actions.

Do not hide, silently dismiss or independently disclose security incidents.

## 21. Security Approval Gates

### Development gate
No feature may proceed without appropriate authentication, validation and authorisation design.

### Integration gate
Database policies, server-side workflows and cross-business isolation must be tested.

### Staging gate
Security tests, dependency review and sensitive workflow verification must be completed.

### Production gate
Critical security issues must be resolved, deployment secrets secured, monitoring configured and recovery procedures verified.

Any exception requires explicit approval and documented risk acceptance.

## 22. Open Security Decisions

The following must be finalised before production:

- Authentication methods and account recovery.
- Exact RLS policy matrix.
- Security-definer function review process.
- Mobile local database encryption.
- Offline cache retention and logout behaviour.
- AI provider privacy and data processing terms.
- File malware scanning strategy.
- Rate limits and abuse protection thresholds.
- Security monitoring and alerting.
- Backup encryption and recovery validation.
- Incident response ownership.
- Applicable legal retention and notification requirements.
- Independent security assessment requirements.

Do not invent or silently finalise these decisions.

## 23. Governing Principle

**Every SakhiBiz business must be isolated, every sensitive action must be authorised, every critical operation must preserve data integrity, and every security claim must be supported by verification.**

Security is a mandatory product requirement, not an optional development enhancement.