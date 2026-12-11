# SakhiBiz — AI Skills, Tools and Development Registry

**Document ID:** SAK-REG-001  
**Revision:** 1.0  
**Status:** Initial development registry  
**Project:** SakhiBiz  
**Applies to:** Claude Code, Cursor and authorised development agents

---

# 1. Purpose

This registry maintains an organised record of skills, tools, libraries, frameworks, design references and development utilities considered for SakhiBiz.

Its purpose is to:

- Improve development quality.
- Avoid unnecessary tool installation.
- Prevent duplicate capabilities.
- Maintain consistency across AI coding agents.
- Track approved and evaluated tools.
- Support frontend, backend, testing and security workflows.
- Ensure all tools align with the approved SakhiBiz architecture.

This registry is not a declaration that every listed item is installed.

# 2. Registry Status Definitions

Every item must have one of the following statuses.

| Status | Meaning |
|---|---|
| Approved | Selected for a defined project purpose |
| Evaluation | Needs technical evaluation before adoption |
| Deferred | Useful later, but not currently required |
| Rejected | Not suitable for the project |
| Installed and verified | Installation and functionality have been checked |
| Not verified | Availability, source or installation has not been confirmed |

Never change an item's status to Installed and verified without checking it.

# 3. Core Development Stack

These technologies follow the current System Architecture Revision 3.

## 3.1 Web

| Technology | Purpose | Status |
|---|---|---|
| React | Web application | Approved |
| TypeScript | Type safety | Approved |
| Vite | Web build tooling | Approved |
| Tailwind CSS | Styling | Approved |
| TanStack Query | Server state | Approved |
| Zustand | Client state | Approved |
| React Hook Form | Forms | Approved |
| Zod | Validation | Approved |

## 3.2 Mobile

| Technology | Purpose | Status |
|---|---|---|
| React Native | Mobile application | Approved |
| Expo | Mobile development platform | Approved |
| Expo Router | Navigation | Approved |
| NativeWind | Styling | Approved |
| Reanimated | Animations | Approved |
| Gesture Handler | Gestures | Approved |
| SecureStore | Secure local storage | Approved |

## 3.3 Backend and Infrastructure

| Technology | Purpose | Status |
|---|---|---|
| Supabase PostgreSQL | Primary database | Approved |
| Supabase Auth | Authentication | Approved |
| Supabase RLS | Data access control | Approved |
| Supabase Storage | File storage | Approved |
| Supabase Edge Functions | Server-side operations | Approved |
| PostgreSQL functions | Atomic database workflows | Approved |
| Supabase Realtime | Selective live updates | Approved |
| Git | Version control | Approved |
| GitHub | Source repository | Evaluation |
| Node.js | JavaScript runtime | Approved |

The approved backend architecture is Supabase-native. Do not introduce another backend or database without architectural approval.

# 4. Design and UI/UX Skills

The following items are candidates for improving design quality.

| Skill or reference | Intended use | Status |
|---|---|---|
| Reverse Taste | Design exploration and visual references | Evaluation |
| Emil Kowalski Motion Skills | High-quality interaction and motion principles | Evaluation |
| Impeccable | UI design refinement and critique | Evaluation |
| Polish | Interface quality and refinement | Evaluation |
| Frontend Design | Frontend design guidance | Evaluation |
| UI UX Pro Max | Design intelligence and UI guidance | Evaluation |
| Awesome DESIGN.md | Design documentation references | Evaluation |
| Apple Design Skills | Apple platform design guidance | Evaluation |
| Apple Human Interface Guidelines | iOS design reference | Approved reference |
| Material Design | Android and accessibility reference | Approved reference |
| Design Guidelines | General interface standards | Evaluation |
| Web Design Guidelines | Web interface quality | Evaluation |
| App Design Guidelines | Mobile interface quality | Evaluation |
| Redesign Screen | Screen redesign assistance | Evaluation |
| Pick UI Library | Component-library selection assistance | Evaluation |
| Benji Taylor | Design inspiration and workflow reference | Evaluation |
| BoardUI | UI inspiration and resources | Evaluation |
| Motion Sites | Motion and interaction inspiration | Evaluation |

## Design rules

- Follow `DESIGN.md`.
- Evaluate design references before adopting them.
- Do not copy protected interfaces or proprietary assets.
- Do not introduce inconsistent design systems.
- Prioritise real boutique workflows over decorative effects.
- Do not use Figma in the SakhiBiz workflow.

# 5. Frontend Component and Animation Ecosystem

These are candidates, not automatically approved dependencies.

| Library or resource | Intended use | Status |
|---|---|---|
| shadcn/ui | Reusable web components | Evaluation |
| Base UI | Accessible component primitives | Evaluation |
| Radix UI | Accessible UI primitives | Evaluation |
| React Bits | React interface components and effects | Evaluation |
| Animate UI | Animated React components | Evaluation |
| Magic UI | Animated interface components | Evaluation |
| Smooth UI | Interface components | Evaluation |
| Retro UI | Alternative visual components | Deferred |
| Liquid Class UI | Visual effects and interaction components | Evaluation |
| Skiper UI | UI components and sections | Evaluation |
| AffectUI | UI effects and components | Evaluation |
| Beautiful UI | Interface components | Evaluation |
| RareUI | Interface components | Evaluation |
| Aceternity UI | Advanced visual components | Evaluation |
| 21st.dev | UI component discovery and generation | Evaluation |
| NumberFlow | Animated numeric transitions | Evaluation |
| Sonner | Toast notifications | Evaluation |
| Vaul | Drawer interactions | Evaluation |
| cmdk | Command menu interface | Evaluation |
| Kubai Icons | Icon resource | Not verified |
| Limora AI Skills | AI development resource | Not verified |
| Ponytail | Frontend or design resource | Not verified |

## Component adoption rules

Before adding a UI library:

1. Check whether the project already has a suitable component.
2. Verify compatibility with React, TypeScript and the approved stack.
3. Check accessibility.
4. Check maintenance and documentation.
5. Evaluate bundle size and dependency count.
6. Check licensing.
7. Record the adoption decision.

Do not install multiple libraries that provide the same component functionality without a clear reason.

# 6. AI Coding and Agent Skills

| Skill or tool | Intended use | Status |
|---|---|---|
| Claude Code | Primary coding agent | Approved |
| Cursor | Code editor and secondary AI environment | Approved |
| Anthropic Skills | Claude-compatible development workflows | Evaluation |
| Superpowers | Structured software development workflows | Evaluation |
| Claude Memory | Persistent coding context | Evaluation |
| Find Skills | Discover relevant agent skills | Evaluation |
| Graphify | Codebase relationship and graph analysis | Evaluation |
| Humanizer | Improve naturalness of user-facing content | Evaluation |
| Clone Any Site from a URL | Website reference analysis and implementation assistance | Evaluation |
| Awesome Skills | Discover useful agent skills | Evaluation |
| Checks Reality | Verification and quality-assurance resource | Not verified |
| Allo | Development resource | Not verified |
| Stitch Skills | UI generation and design workflow resource | Evaluation |

## Agent rules

- Claude Code is the primary implementation agent.
- Cursor is the secondary development environment.
- Both must follow `AGENTS.md`.
- Claude Code must follow `CLAUDE.md`.
- Every agent must follow the approved architecture.
- Do not allow two agents to edit the same files simultaneously.
- Verify external skills before installing them.
- Never treat skill-generated output as automatically correct.

# 7. Testing and Browser Automation

| Tool | Intended use | Status |
|---|---|---|
| Playwright | End-to-end browser testing | Evaluation |
| Playwright CLI | Browser testing and automation | Evaluation |
| Chrome DevTools | Browser debugging and performance analysis | Evaluation |
| Agent Browser | AI-driven browser interaction | Evaluation |
| Vitest | Web unit testing | Approved |
| React Testing Library | Web component testing | Approved |
| Jest | Mobile unit testing | Approved |
| React Native Testing Library | Mobile component testing | Approved |
| Maestro | Mobile end-to-end testing | Approved |
| PostgreSQL tests | Database and transaction testing | Approved |
| Supabase RLS tests | Tenant and permission testing | Approved |

Testing tools must be selected according to the approved testing architecture.

Do not rely solely on screenshots or visual inspection for application correctness.

# 8. Security and Authentication Tools

| Tool or resource | Intended use | Status |
|---|---|---|
| Security Audit Skills | Security review assistance | Evaluation |
| Better Auth | Authentication technology evaluation only | Deferred |
| Supabase RLS | Tenant and permission security | Approved |
| Supabase Auth | Authentication | Approved |
| Supabase Storage policies | Private file access | Approved |
| Dependency auditing | Vulnerability detection | Approved |
| Secret scanning | Credential protection | Approved |

## Security rules

- Supabase Auth remains the approved authentication system.
- Better Auth must not replace Supabase Auth without an architecture decision.
- Never bypass RLS.
- Never expose service-role keys to clients.
- Review every security-sensitive generated change.
- Test tenant isolation and employee permissions.
- Do not install unverified security tools on production systems.

# 9. Infrastructure, Monitoring and Deployment

| Tool | Intended use | Status |
|---|---|---|
| Coolify | Deployment and infrastructure management | Evaluation |
| GlitchTip | Error tracking and monitoring | Evaluation |
| Context7 | Current library documentation retrieval | Evaluation |
| GitHub Actions | CI/CD workflows | Evaluation |
| Expo Application Services | Mobile build and release workflows | Evaluation |
| Supabase CLI | Local development and database migrations | Evaluation |

Infrastructure choices must remain consistent with the approved Supabase and Expo architecture.

Do not deploy production services without approval.

# 10. Development Resource Discovery

Use these resources to discover and evaluate additional skills:

- Official framework documentation.
- Official library repositories.
- Official skill repositories.
- Maintainer documentation.
- Security advisories.
- Package registries.
- Verified community resources.

Do not install a skill simply because it appears in a recommendation list.

For every new skill, record:

1. Name.
2. Official source.
3. Purpose.
4. Installation method.
5. Dependencies.
6. Security considerations.
7. License.
8. Compatibility.
9. Verification result.
10. Approval status.

# 11. Installation Strategy

Adopt skills in stages.

## Stage 1 — Project foundation

Prioritise:

- Claude Code.
- Cursor.
- Git.
- Node.js.
- Supabase CLI.
- TypeScript tooling.
- Basic testing tools.

## Stage 2 — Frontend implementation

Evaluate:

- Frontend Design.
- UI UX Pro Max.
- Impeccable.
- Polish.
- shadcn/ui or another suitable component system.
- React Bits where useful.

## Stage 3 — Motion and visual refinement

Evaluate:

- Emil Kowalski Motion Skills.
- Reanimated.
- Animate UI.
- Motion.
- NumberFlow.

Avoid unnecessary animation dependencies.

## Stage 4 — Testing and quality

Evaluate and configure:

- Playwright.
- Playwright CLI.
- Chrome DevTools.
- Agent Browser.
- RLS tests.
- Automated security checks.

## Stage 5 — Advanced development

Evaluate:

- Graphify.
- Superpowers.
- Context7.
- Claude Memory.
- Monitoring tools.
- Deployment tools.

Only add tools when an actual development need exists.

# 12. Prohibited Adoption Practices

Agents must not:

- Install every listed skill at once.
- Assume a listed skill is already installed.
- Install unverified scripts without inspection.
- Run unknown shell commands with elevated privileges.
- Add duplicate component libraries.
- Introduce incompatible frameworks.
- Replace the approved backend architecture.
- Add unnecessary dependencies.
- Copy proprietary website designs or assets.
- Change approved project standards without recording the decision.

# 13. Registry Maintenance

Update this file whenever:

- A new skill is evaluated.
- A dependency is approved.
- A skill is installed.
- A skill is removed.
- A tool is rejected.
- A compatibility issue is identified.
- A development workflow changes.

Record the reason for important changes.

Do not mark an item as installed merely because it appears in this registry.

# 14. Current Adoption Policy

The current priority is to build a reliable SakhiBiz foundation.

Do not spend excessive time collecting skills or experimenting with tools before starting implementation.

The immediate development priorities are:

1. Complete permanent project instruction files.
2. Establish the repository structure.
3. Configure Supabase.
4. Configure web and mobile foundations.
5. Implement authentication.
6. Implement business creation.
7. Implement owner setup.
8. Implement the product catalogue.
9. Verify database persistence and access security.

---

**Final instruction:** Use the smallest reliable set of verified tools that achieves the required quality. Skills should improve development, not become a substitute for engineering judgement.