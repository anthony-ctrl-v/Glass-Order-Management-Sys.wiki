# Weekly Log

Use one dated entry for each weekly update.

## YYYY-MM-DD — Week or Entry Title

### What We Tried

Describe the work, experiment, or investigation.

### What Happened

Describe the result, including problems or unexpected findings.

### What We Decided

Record the decision and why it was made.

### Related Work

- Issue:
- Commit or tag:
- Pull request:

## 2026-09-21 — Repository Wiki Documentation Setup

### What We Tried

Created a private repository-based wiki template under `docs/` and added an agent instruction requiring weekly log updates.

### What Happened

The repository now has linked templates for Home, Log, Design, Results, Reading, and Appendix pages. The weekly logging format is documented for future agent-assisted work.

### What We Decided

Material repository work should be summarized in the current week’s entry in this file. Small actions should be grouped into the existing weekly entry rather than creating duplicate entries.

### Related Work

- Issue: #007 — Agent Weekly Log Instruction
- Commit or tag: `be504f5`
- Pull request: None

## 2026-10-31 — Order and Production Tracking Requirements

### What We Tried

Captured initial requirements for a PostgreSQL relational model covering customers, orders, glass specifications, pane-level production, and department handoffs.

### What Happened

This was the first day of a two-day requirements-definition effort (October 31–November 1). The user described order items as a specific glass make plus quantity, with individually tracked physical units and panes. Pane checklists and timestamped department events should drive readiness, pickup queues, and readable production status.

### What We Decided

Continue clarifying the schema before implementation. See the November 1 entry for the completed working baseline and explicitly deferred features.

### Related Work

- Issue: `AGENT-LOG.md` Issue #009 — Order and Production Tracking Requirements
- Commit or tag: None
- Pull request: None

## 2026-11-01 — Relational Schema Requirements Review

### What We Tried

Completed the second day of requirements clarification and consolidated the proposed PostgreSQL relational schema and production workflow with the user.

### What Happened

Confirmed the following implementation baseline:

- **Customer and Order:** A business Customer stores its legal name, general phone/email, default billing/shipping addresses, and one default contact (name, phone, email, optional role/title and notes). An Order references the Customer, has an automatically generated order number, created/due dates, and lifecycle status separate from production. Orders snapshot both addresses and copy the default contact into editable order-specific shipping-contact fields.
- **Order Item:** One glass make/specification per line, with a stable line number, finished-unit quantity, saved unit price, calculated line total, and order total derived from lines.
- **Glass specifications:** One Glass Unit specification per Order Item stores overall width/height in inches, construction type (monolithic, insulated, laminated, or laminated-insulated), and optional notes. A changeable 12 × 12-inch form prefill is acceptable. Pane specifications are positioned exterior-to-interior and store glass product, numeric-inch thickness/dimensions displayed as fractions, heat treatment (none/tempered/heat strengthened), holes yes/no, and edge work (none/flat polish/bevel, with both work types selectable). Glass products come from an editable catalog with name, optional manufacturer/description, and active flag.
- **Surfaces and treatments:** Pane Side A faces exterior and Side B faces interior; unit-wide surface numbers are calculated. Surfaces may have multiple treatments from an editable catalog. Treatment catalog entries have active and facility-work-required flags; each required treatment produces a separate checklist step.
- **Interlayers and cavities:** Interlayers belong to the Glass Unit specification and link the two adjacent pane specifications. Multiple interlayer sheets per gap are allowed and sequenced; each stores editable material/color, decimal-inch thickness, and optional free-text brand. There is exactly one Insulating Cavity per adjacent-pane gap, linked to its bordering panes, with editable spacer type/color, numeric-inch width displayed as a fraction, and gas-filled yes/no. Spacer and interlayer colors have separate catalogs.
- **Physical units and panes:** One Physical Glass Unit is created per unit in the ordered quantity, with barcode `order_number-item_line_number-unit_number`. One Physical Pane per position in each physical unit links to the pane specification and physical unit; its barcode is `order_number-item_line_number-unit_number-pane_position`. Panes in identical units are tracked independently. The unit view shows overall readiness and every pane’s current status/department.
- **Departments and checklist steps:** Editable departments are Cutting, Tempering/Heatstrength, Edge Work, Drilling for Holes, Sandblast, Painting, Lamination, and Insulation. Step types have a default department and configurable delay threshold. Checklists are generated from order specifications before production and preserved when setup defaults change; pane steps and unit-level lamination/insulation steps are separate. No configurable rule-builder is needed initially. Pane sequence: cutting; optional heat treatment; optional holes; required non-paint surface treatments; selected edge work; optional painting. Unit assembly follows pane work; laminated-insulated units laminate before insulation.
- **Production scans and readiness:** Each checklist step has timestamped `staged`, `in_progress`, and `ready` scans that reference an employee. The next department’s queue shows ready work; the receiving department scans it staged at pickup. Delay flags appear on department queues when a step remains staged/in progress past its threshold, counted in Monday–Friday working days (holidays ignored initially), with the timer reset on every status scan. Required pane and unit steps determine displayed progress and “ready to ship.”
- **Checklist audit and staff:** Authorized checklist edits are allowed at any time and record who, when, reason, action, affected step, and old/new values. Staff have display name, unique work login/email, active status, one role (Administrator, Production Staff, or Supervisor), and may be associated with multiple departments. Scans and audit records reference staff IDs.
- **Deferred:** Actual packing/shipping records and shipped status, order-completion records, backorders, and notification recipients require later requirements work. The initial scope does include department queues, delay flags, and calculated “ready to ship.”

The first implementation milestone was completed on a dedicated branch with the agreed React/TypeScript, Express/TypeScript, PostgreSQL, and Prisma stack. It delivers customer/default-contact management and order/order-item entry, including editable customer defaults, per-order address and shipping-contact snapshots, generated order numbers, saved prices, calculated totals, and order status updates.

Work then began on milestone 2 on `milestone/02-glass-specifications`, linked to GitHub issues #5–#9 in the “Glass Products and Specifications” milestone. Added PostgreSQL/Prisma models and a migration for categorized glass catalogs, glass units, ordered panes, two surfaces per pane, surface treatments, sequenced interlayers, and insulating cavities. Added catalog and specification APIs, relationship validation, a catalog manager, and order-item specification views/editors. Pane dimensions, thickness, and cavity width retain numeric-inch values and display approximate inch fractions. After user UI feedback, each shaded gap panel is displayed between its two adjacent panes. In laminated-insulated construction, a gap is exclusively laminated or insulated; all gaps must be specified, with at least one of each type, before the unit can be saved. Added Low-E product flags and require a Side A/Side B orientation on every pane using a Low-E product, with server-side validation. The Low-E migration and live PostgreSQL API checks passed, including rejection of a missing orientation and persistence of Side B; temporary test data was removed. PR #10 was opened by the user, assigned the “Glass Products and Specifications” milestone, reviewed, and merged into `main`; GitHub closed issues #5–#9, and the user closed the milestone. The user tested the app hands-on, entered catalog data, exercised order/specification workflows, identified the preview sample-order mismatch, verified customer creation in their own browser, and drove the PR and merge workflow. Production tracking and per-pane checklists remain out of scope for this milestone.

The current relational tables in `apps/api/prisma/schema.prisma` are: `Customer` (company identity and default addresses); `CustomerContact` (one default contact per customer); `Order` (customer, generated number, due date/status, and order-specific address/contact snapshots); `OrderItem` (line number, description, quantity, unit price); `GlassCatalogEntry` (typed catalog rows for glass products, surface treatments, interlayer materials/colors, and spacer types/colors); `GlassUnit` (one order-item glass specification with overall dimensions, construction, and notes); `PaneSpecification` (ordered pane product, dimensions, thickness, Low-E side, heat treatment, holes, and edge work); `PaneSurface` (Side A/B); `PaneSurfaceTreatment` (sequenced treatment links to surfaces); `GlassInterlayer` (sequenced laminated sheets and their gap, adjacent panes, material/color, thickness, and brand); and `InsulatingCavity` (gap, adjacent panes, spacer type/color, width, and gas-fill status). Physical glass units/panes, departments, production checklist steps/scans/audits, and staff are not implemented as database tables yet.

### What We Decided

The requirements-definition process took two calendar days, October 31 and November 1, to reach this agreed working structure. Milestone 1 passed the TypeScript builds, five unit tests, Prisma schema validation, migration comparison, and dependency audit (zero reported vulnerabilities). After setting up local PostgreSQL 16, the initial migration and live customer/order CRUD were verified, including address/contact snapshots and calculated totals; temporary test records were removed. Milestone 2 is merged into `main`; its API and frontend builds pass, the API test suite has 19 passing tests, and Low-E orientation was verified against PostgreSQL. The user actively shaped requirements and UI behavior, populated catalogs, tested customer/order/specification workflows, and personally created, milestone-linked, and merged PR #10. Local `main` is synchronized with GitHub. Milestone 3 is the next step, but its scope has not yet been agreed; resume with collaborative scope definition. Deferred production and fulfillment workflows remain to be designed and implemented in later milestones.

### Related Work

- Issue: `AGENT-LOG.md` Issue #011 — Milestone 1: Customers and Orders
- Issue: GitHub #5–#9 — Milestone 2: Glass Products and Specifications (closed)
- Commit or tag: `5f48051` — Milestone 1 implementation; `714a81a` — Ignore generated TypeScript metadata; `b734077` — merge commit for Milestone 2
- Pull request: #10 — Add Glass Products and Specifications (merged)

## 2026-11-26 — Customer and Order Workflow Follow-ups

### What We Tried

The user tested the current website and identified follow-up improvements across customer management, order creation, and order items.

### What Happened

The user decided not to add a customer-delete button. The current Prisma schema restricts deleting a customer referenced by an order; orders also store address and shipping-contact snapshots. The requested enhancements are to require glass specifications during initial order creation and add order-item pricing/quantity management.

Implemented the first enhancement on `feature/order-create-requires-glass-spec`: each order-item draft now requires an applied glass specification, the create-order API rejects missing specifications, and order items plus their specifications are persisted atomically. The existing glass-unit persistence/catalog validation is shared with the post-creation editor. API tests (20), API/web builds, and `git diff --check` passed. The user created issue #14 and verified the feature. PR #15 was merged into `main`, closing issue #14.

Implemented the second enhancement on `feature/edit-order-item-quantity-pricing`: users can edit quantity and unit price on saved order items, and line/order totals recalculate after saving. The API validates updates and checks item/order ownership. Per user decision, editing is locked for cancelled orders. API tests (22), API/web builds, and `git diff --check` passed; the user confirmed the behavior in the browser. PR #16 was merged into `main`, which closed issue #13.

### What We Decided

The user chose to expand the issue criteria: customer/default-contact management can be recorded as completed, and issues #14 and #13 for initial-order glass specifications and order-item pricing/quantity editing are now merged and closed. The user confirmed the Customers and Orders milestone is at 100%. Editing cancelled orders is not allowed. Physical Tracking issues #18–#20 are now merged, including PR #23. The Production Workflow milestone issues are #24–#30; the user selected #24 as the first implementation issue.

Defined Physical Tracking scope and created issues #18–#20 in that milestone. Physical unit and pane records will be generated only when an OPEN order is explicitly released. Releasing locks all order contents; cancellation remains allowed and keeps tracking records for history. Issue #18 adds the records, issue #19 handles release/generation/locking, and issue #20 displays tracking from order details.

For issue #24, the app now requires staff sign-in. The initial Administrator is created by running `npm run staff:create-admin` once after database migration; the password prompt is hidden and no public registration page exists. Administrator is the manager role. Supervisors can manage non-Administrator staff accounts and will receive production-workflow permissions in later issues; Production Staff can sign in but cannot edit orders. Administrators alone can edit customers, orders, catalogs, and glass specifications. Existing customer/order data is unaffected by the staff migration. No permanent Administrator account is created automatically, so the local bootstrap command must be run before using the website.

Implemented issue #18 on `feature/issue-18-physical-unit-pane-records`. Added `PhysicalGlassUnit` and `PhysicalPane` Prisma models and migration `20261127035553_physical_tracking_records`; the migration was applied to the local PostgreSQL database. Prisma validation/client generation, 22 API tests, API/web builds, and `git diff --check` passed. PR #21 was merged into `main`, closing issue #18.

Implemented issue #19 on `feature/issue-19-order-release`. Added explicit release for unreleased OPEN orders; release requires at least one item with a saved pane specification and atomically records `releasedAt` while generating the physical units and panes. Identifiers are deterministic from the order number, item line, unit number, and pane position. Order, item, and specification edits are rejected after release, while cancellation remains allowed and preserves tracking records. Released orders cannot be reopened. Prisma validation/client generation, the migration, 26 API tests, API/web builds, and `git diff --check` passed. A direct local API/database check verified release, generated identifiers, duplicate-release rejection, edit locks, cancellation, and retained units; temporary test data and code were removed. PR #22 was merged into `main`, closing issue #19.

Implemented issue #20 on `feature/issue-20-view-tracking`. Added a per-order API endpoint and lazy-loaded physical tracking records when the order details expand. The UI displays physical units grouped under each order item, with unit identifiers and pane positions/identifiers, including for cancelled released orders. API tests (26), API/web builds, and `git diff --check` passed. A direct local API/database check verified tracking remains available after cancellation; browser checks confirmed the tracking details render. Temporary test records and runner were removed. The user verified the tracking UI, and PR #23 was merged into `main`, closing issue #20.

Started issue #24, “Staff accounts and sign-in,” on `feature/issue-24-staff-accounts`. Added staff roles and expiring sessions, scrypt password hashes, protected sign-in/session/logout APIs, server-side role checks, a hidden-password first-Administrator terminal command, and sign-in/account-management screens. Administrators can manage orders, customers, and catalogs. Administrators and Supervisors can manage non-Administrator staff accounts; only Administrators can manage Administrator accounts. Production Staff can sign in and view records, while order/customer/catalog/specification writes remain Administrator-only. The user confirmed these permission defaults before implementation. The additive staff migration was applied locally; API tests (33), API/web builds, live API role/session checks, browser checks for all three roles, and the hidden-password bootstrap check passed. All temporary accounts were removed; creating the local first Administrator and user verification are still pending. The user later requested no password length requirement; account creation, resets, and the bootstrap command now accept any non-empty password up to 128 characters. Self-service password changes now verify the current password, retain the current session, and revoke other sessions; the form is in the top-right account menu. Account creation is an optional action in the Staff directory. The user declined an online-presence tracker. The revised API suite, API/web builds, and whitespace checks passed.

### Related Work

- Issue: `AGENT-LOG.md` Issue #015 — Customer and Order Workflow Follow-ups
- Issue: #14 — Require glass specifications during initial order creation
- Issue: #13 — Manage order items and calculating pricing (Customers and Orders milestone)
- Issues: #18–#20 — Physical Tracking
- Issue: #24 — Staff accounts and sign-in (Production Workflow milestone, merged)
- Issue: #25 — Departments and production steps (Production Workflow milestone, in progress)
- Commit or tag: `bb61ef4` (required initial specifications); `feac237` (saved order-item quantity/pricing editing)
- Pull request: #15 (initial specifications), #16 (saved order-item editing), #21 (physical tracking records), #22 (order release), and #23 (tracking display), all merged; issue #24 merged, and issue #25 is in progress on `feature/issue-25-departments-production-steps`

#### Issue #25 update

Implemented department management, staff assignments to multiple departments, and configuration for eight stable standard production-step types. The additive migration seeds the agreed departments and gives each step a one-working-day delay target. Administrators and Supervisors can configure departments and step defaults in the new Production setup view; checklist generation, scans, audits, queues, and readiness remain out of scope for this issue. API tests (35), API/web builds, local migration status, seeded-row counts, and a live API integration check passed. The integration check verified department CRUD, assignments, step updates, reference guards, and Production Staff role denial; temporary accounts/data were removed and the seeded step was restored. Browser and user verification are pending.

The standard step codes remain fixed so later checklist generation can rely on stable codes; names, default departments, and delay targets are editable. Arbitrary step-type creation is not included.

- Branch: `feature/issue-25-departments-production-steps`
- Migration: `20261129114007_departments_production_setup`
- Pull request: None

## 2026-12-03 — Production Steps and Checklists

### What We Tried

The user reviewed the Production setup screen and asked to create custom production steps, then specified that each new step should be placed in the standard workflow order.

### What Happened

Added custom-step creation for Administrators and Supervisors. A custom step has a name, default department, delay target, and insertion position (at the beginning or after an existing step). Steps have stable generated codes and a persisted sequence position. Newly created steps join the standard workflow for all future orders. Applied additive migration `20261204001645_add_custom_production_steps`, preserving the eight initial standard steps and assigning their agreed order. API tests (35), API/web builds, migration checks, and live API checks passed. The integration check verified insertion at the beginning and after an existing step, contiguous ordering, and Production Staff role denial; temporary accounts/steps were removed and the initial sequence restored.

### What We Decided

Custom steps are facility-wide defaults included on every future order, not optional per-order selections. When creating one, a manager chooses where it belongs in the standard order. For issue #26, an order-specific workflow can reorder generated steps before production starts, but cannot add or remove steps. The existing eight steps remain the initial defaults.

### Related Work

- Issue: #25 — Departments and production steps (Production Workflow milestone)
- Branch: `feature/issue-25-departments-production-steps`
- Migrations: `20261129114007_departments_production_setup`, `20261204001645_add_custom_production_steps`
- Commit or tag: `d6ae35c`
- Pull request: #32 (merged)

### Issue #26 update — Automatically Create Checklists

#### What We Tried

Implemented checklist generation during order release, including a focused local API/database verification for pane and unit tasks, order-specific reordering, and preserved setup defaults.

#### What Happened

Release now creates pane tasks for cutting, heat treatment, holes, facility-work treatments, edge work, and painting. Each physical unit gets one Lamination and/or Insulation task when applicable, with all associated gap numbers in the task details. Each order snapshots step name, department, delay target, task scope, and sequence. A marked paint treatment generates a separate Painting task whose detail names the treatment and Side A or Side B. Order details display the generated workflow and individual tasks. Administrators may reorder the existing workflow before production starts; adding/removing steps is disallowed, and pane work remains before assembly with lamination before insulation. The checklist is read-only until an administrator selects Edit workflow; reorder controls then appear, Save appears after a change, and Cancel discards edits. The migration was applied locally; 44 API tests, both production builds, schema checks, and the local integration check passed. The web production build and `git diff --check` also passed after this UI follow-up. All temporary records were removed and the global step default was restored.

#### What We Decided

The user chose an explicit catalog flag for identifying painting treatments and preserving their selected pane side on generated tasks. Order-specific reordering preserves the dependency that pane work precedes unit assembly and that lamination precedes insulation. Issue #27 must set the generated task’s `startedAt` timestamp on the first production scan so reordering locks at production start.

#### Related Work

- Issue: #26 — Automatically create checklists (Production Workflow milestone)
- Branch: `feature/issue-26-automatically-create-checklists`
- Migration: `20261204004407_automatically_create_checklists`
- Commit or tag: None
- Pull request: None

### Issue #27 update — Record Scans and Handoffs

#### What We Tried

Implemented authenticated scans for existing pane and unit identifiers, task status transitions, department permissions, receiving handoffs, persistent scan history, and live updates through Server-Sent Events (SSE). Ran a temporary API/database integration check against the local development database.

#### What Happened

The scan API records the actor, action, identifier, and timestamp, and sets `startedAt` on the task's first scan so order-specific checklist reordering locks once production begins. Production Staff can update only assigned departments; Administrators and Supervisors can update across departments. After prior applicable work is Ready, the previous department may optionally stage the item at the next department; that department confirms Received when ready to work. The existing receive-first path remains available. An authenticated SSE stream broadcasts the order ID after each scan, and connected clients refetch authoritative tracking data; reconnects refresh open tracking views. All 54 API tests, API/web builds, Prisma validation, migration status (11 migrations up to date), `git diff --check`, and integration checks passed. Live API/database integration verified scan attribution, persisted status, department enforcement, both handoff paths, reorder locking, and one scan notifying two separately authenticated SSE clients; temporary records and accounts were removed. Signed-in browser UI testing remains pending.

#### What We Decided

The user chose SSE so scans made from one signed-in account can appear live in other connected tabs/accounts. Notifications carry only an order ID; clients retrieve current data through the authenticated API. The current in-process event hub supports clients connected to one API process; a multi-instance deployment will require shared pub/sub. The user clarified the handoff: the outgoing department can stage an item at the next department, and the receiving department marks it Received when ready to work.

#### Related Work

- Issue: #27 — Record scans and handoffs (Production Workflow milestone)
- Branch: `feature/issue-27-record-scans-and-handoffs`
- Migrations: `20261204014217_record_production_scans`, `20261204020534_add_outgoing_handoff_staging`
- Commit: `5ec985e`
- Pull request: #34 (merged)

### Issue #28 update — Audited Checklist Changes

#### What We Tried

Implemented the authorized checklist edits requested for issue #28 and added the existing Glass make / description to the collapsed order list.

#### What Happened

Administrators and Supervisors can update pending task details, change the department assigned to a checklist step, and add or remove checklist tasks. Each edit requires a reason and writes an audit record with the actor, timestamp, target, and before/after values. Administrator-only checklist reordering remains available before production starts and now also requires a reason and creates an audit record. Task details and removals are blocked after production activity; a step's department is locked once any task in that step starts. Scan events remain separate from checklist-content audit records. The order list now displays up to two existing line-item descriptions while collapsed, with additional lines indicated.

All 59 API tests passed, both API and web production builds passed, Prisma validation passed, both additive migrations were applied locally, all 13 migrations are up to date, and `git diff --check` passed. The Orders register now spans the workspace width for every staff role; the Administrator-only Create an order and Add a customer forms are collapsed below it and can be expanded. Selecting a saved customer to edit automatically expands the customer form. The web build and whitespace check passed after these layout changes. Signed-in browser verification remains pending.

#### What We Decided

Checklist content editing is limited to Administrators and Supervisors; Production Staff continue to record production scans but cannot edit checklist content. Department changes apply at the checklist-step level, matching the existing data model, and are blocked after any work in that step starts. Started or scanned tasks cannot be modified or removed, preserving scan history. No checklist backfill is performed for previously released orders that do not already have generated checklists.

#### Related Work

- Issue: #28 — Allow authorized checklist changes with reasons and audit history
- Branch: `feature/issue-28-edit-checklists`
- Migrations: `20261206104846_checklist_content_audit`, `20261206112200_audit_checklist_reordering`
- Commit or tag: None
- Pull request: None

### Heat-Treatment Alternatives Follow-up

#### What We Tried

The user clarified that Tempering and Heat Strength are alternative treatments handled by the same department, not sequential work that every pane receives.

#### What Happened

Production steps can now be assigned to tempered or heat-strengthened panes. A uniform-treatment order gets only its matching step with a task for each pane; a mixed-treatment order gets separate Tempering and Heat Strength steps, each with matching pane tasks. Generic Heat Treatment steps remain a fallback for treatment types without a dedicated step. The production setup UI exposes this applicability, and migration `20261206120000_heat_treatment_step_alternatives` marks the existing custom Tempering and standard Heat Strength steps accordingly.

All 61 API tests passed; API and web production builds passed; Prisma validation passed; the new migration was applied locally and Prisma reports 14 migrations up to date. A read-only database check confirmed the two existing steps have the expected treatment types. Existing released checklists retain their snapshots and are not rewritten.

#### What We Decided

Show one treatment step when all treated panes use the same treatment. For mixed orders, show separate steps for each treatment, with tasks only for matching panes. Both steps may route to the same department.

#### Related Work

- Issue: None; follow-up to issue #28
- Commit or tag: None
- Pull request: None

### Issue #29 update — Department Queues and Delays

#### What We Tried

Implemented authenticated department queues by reusing the existing production-scan eligibility rules, and added weekday-based delay calculations and a queue workspace.

#### What Happened

Production Staff see queues only for assigned departments; Administrators and Supervisors see all departments. Queues include work that can be acted on under the existing sequential workflow rules, with order and physical-item details, current status, due date, and configured delay target. Staged and in-progress tasks are flagged late only after the target is exceeded; elapsed weekdays skip weekends and the delay clock restarts on each scan. The workspace refreshes after scan updates, SSE reconnection, manual refresh, and once per minute.

Orders past their due calendar date are also flagged and sorted ahead of other work, with the oldest due orders first. Department summaries count unique late orders. Existing task-delay flags remain in place.

Added a small clipboard button beside each pane or unit barcode so staff can copy the identifier directly from the queue.

All 66 API tests passed, both API and web production builds passed, and `git diff --check` passed. Live role-based browser and database integration checks remain pending.

A spacing follow-up gives the queue guidance and production-scan task guidance separate vertical space. The queue page now places its refreshed date beside “Your Department Queues” in the main title instead of showing a separate update line. Web builds and whitespace checks passed after these adjustments.

#### What We Decided

The queue follows existing scan eligibility rather than introducing a second definition of actionable work. Delay targets count Monday through Friday, ignore holidays, and restart on every scan, consistent with the existing delay requirement. An order becomes overdue the calendar day after its due date; overdue orders sort before tasks flagged only by their work-delay target.

#### Related Work

- Issue: #29 — Show departments queues and delays (Production Workflow milestone)
- Branch: `feature/issue-29-department-queues`
- Migration: None
- Commit or tag: None
- Pull request: None

### Issue #30 update — Show Overall Readiness

#### What We Tried

Added a derived production-readiness summary to order API responses and the order register, based on the status of pane- and unit-level checklist tasks.

#### What Happened

An order is marked Ready to ship only after release, when it has a generated checklist and every task is Ready. Incomplete orders show completed and total production-task counts. Unreleased and cancelled orders are distinguished, and previously released orders without generated checklists show Checklist unavailable rather than being incorrectly marked ready. Readiness refreshes after production scans, SSE reconnection, and checklist task additions/removals.

All 69 API tests passed; API and web production builds passed; `git diff --check` passed. A read-only query against the local database confirmed the new checklist aggregation and response serialization. No database migration was needed.

#### What We Decided

The user confirmed production readiness is reached before packing. Packing and shipping records are not included in this issue.

#### Related Work

- Issue: #30 — Show overall readiness (Production Workflow milestone)
- Branch: `feature/issue-30-overall-readiness`
- Migration: None
- Commit or tag: None
- Pull request: None
