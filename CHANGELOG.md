# Changelog

All notable changes to `laratickets` will be documented in this file.

## [Unreleased]

## [1.4.0] - 2026-12-11

### Changed

- **Laravel 12 is no longer supported: the package now requires `illuminate/contracts` `^13.46` and `orchestra/testbench` `^11.0`, and the Laravel 12 jobs are removed from the CI matrix (the MySQL integration job now runs on Laravel 13).** Reason: advisory PKSA-t3j2-z489-s8s7 (GHSA-4829-mfp9-g3rr, operator injection in `whereRelation()`, `wherePivot()` and `whereNot()`) affects `laravel/framework` `>=13.0.0,<13.46.0` and `<12.77.0`. Applications still on Laravel 12 keep resolving the last release with Laravel 12 support (1.3.0), which stays published unchanged. (AID-2550) *Correction (2026-12-13): this entry first said that the advisory had no fix on the 12.x line and that Composer 2.11 no longer resolved any Laravel 12 release. That was wrong: Laravel 12.77.0 (2026-12-10) carries the fix on the 12.x line. Only the stated reason is corrected; the published range (`^13.46`) does not change.*

## [1.3.0] - 2026-11-26

### Fixed

- **Deleting an attachment no longer leaves an orphan file when the storage fails silently (AID-2168).** `AttachmentService::delete()` ignored the boolean returned by `Storage::delete()` and removed the `TicketAttachment` row unconditionally, so a disk that failed without throwing kept the file with no row pointing to it. The row is now removed only once the file is gone; otherwise it is kept and a `TicketStateException` is thrown. A `false` return for a file that is already missing still removes the row.

- **Package-generated identifiers are now real UUID v7, not v4 COMBs
  (AID-1420).** `HasUuid` — the primary key generator of `Ticket`,
  `TicketMessage` and `TicketAttachment` — and `AttachmentService` (the
  stored attachment filename) built their identifiers with
  `Str::orderedUuid()`, under a comment claiming "UUID v7 (ordered)".
  `Str::orderedUuid()` is a **v4 COMB**: time-ordered bytes, but the version
  nibble reads 4. On MariaDB >= 10.7, whose native `uuid` column stores only
  version >= 6 identifiers in order, those keys were persisted with their
  segments reversed, so `ORDER BY id` compared the random tail first and the
  insertion locality that justifies an ordered id was lost (the flaky search
  ordering of AID-1020 was this bug surfacing in a consumer). Both call sites
  now use `Str::uuid7()`, and a test pins the version nibble so a regression
  to a v4 generator goes red.

### Changed

- **BEHAVIOUR CHANGE — read this before upgrading.** Only rows created after
  this release carry v7 keys. **Existing identifiers are not migrated and not
  touched**: they are primary keys referenced by foreign keys, and nothing in
  the package parses the version nibble. What changes is the ordering
  behaviour of NEW keys — a column mixing old v4 COMBs with new v7 keys does
  not share one monotonic sequence, so listings sorted by id may reorder once
  after the upgrade. Id ordering was never contractual (`created_at` is), but
  it is visible. Shipped as a minor, like v1.2.0: this restores a semantic
  the package already published (README, `docs/Laratickets.md` and ADR-001
  all promise UUID v7) rather than redefining one, but the default behaviour
  changes and that SemVer risk is not dissolved by the reasoning.

## [1.2.0] - 2026-08-24

### Fixed

- **Tickets can no longer be filed into, or moved into, a retired department
  (AID-1085).** `Department::scopeActive()` shipped with v1.0 and had **zero
  callers**: `TicketService::createTicket()` wrote `department_id` unchecked, and
  both `StoreTicketRequest` and `UpdateTicketRequest` validated it with a bare
  `exists:departments,id`. Every write path the package owns — including its own
  REST API at `POST /api/v1/laratickets/tickets` and `PATCH
  /api/v1/laratickets/tickets/{ticket}` — accepted a department the operator had
  taken out of service. `UpdateTicketRequest` was the sharper half: a ticket
  could be **moved into** a retired department. The service now throws
  `InactiveDepartmentException`; the requests fail validation on `department_id`.

### Changed

- **BEHAVIOUR CHANGE — read this before upgrading.** This release changes what
  the package does by default. It is a correction of an invariant the package
  always implied but never enforced, shipped with a reversible compatibility
  path rather than as a breaking release; the SemVer risk of changing a default
  is real and is not dissolved by that reasoning. If your application
  deliberately routes tickets into a department flagged `active = false` — to
  hide it from your own UI while still accepting traffic through the API, for
  instance — that flow **stops working on upgrade** until you switch enforcement
  off.

- **The escape hatch:** `laratickets.departments.enforce_active` (env
  `LARATICKETS_DEPARTMENTS_ENFORCE_ACTIVE`), default `true`. Setting it to
  `false` restores the pre-1.2.0 behaviour on every write path at once — create
  and update alike.

  **If you have published `config/laratickets.php`, read this paragraph.**
  `mergeConfigFrom()` is a shallow `array_merge`, so your published
  `departments` block replaces the package's entirely and the new key is simply
  absent for you. It is therefore read as
  `config('laratickets.departments.enforce_active', true)`, at the point of use:
  the safe default applies to you regardless, and an old published config will
  **not** silently disable the guard. The consequence runs the other way — to
  turn enforcement **off** you must add the key to your own published file by
  hand; re-publishing the package config is not required and copying ours over
  yours would overwrite your customisations.

- **Validation message.** `department_id.exists` now reads *"The selected
  department is not available"* instead of *"The selected department does not
  exist"*, which became a lie the moment the rule started rejecting departments
  that exist but are retired. The message key is unchanged, so an override in
  your own translations keeps working.

- **Update is deliberately narrower than create.** With enforcement on, an
  update rejects a **new** assignment to a retired department but still accepts
  a ticket that is **already in one**, so a historical ticket stays editable — a
  client resubmitting a whole form sends its current department back unchanged,
  and refusing it would block unrelated edits such as fixing the subject.
  Forbidding that permanence as well is a data question (inventory and
  migration), not a validation one, and is out of scope here.

### Added

- `AichaDigital\Laratickets\Exceptions\InactiveDepartmentException`, extending
  the existing `TicketException` (and therefore `RuntimeException`, so current
  `catch (\RuntimeException)` call sites keep working). Consumers typically map
  it to HTTP 422.
- `AichaDigital\Laratickets\Support\DepartmentEligibility`, the single place
  that answers whether a department may receive a ticket. Any future package
  service that writes `department_id` must go through it.

### Scope and limits — stated rather than glossed

- **Direct Eloquent writes are not intercepted.** The guard covers the write
  points the package owns and supports: `TicketService::createTicket()`,
  `StoreTicketRequest` and `UpdateTicketRequest`. A consumer calling
  `$ticket->update(['department_id' => ...])`, or a mass update by query, is
  outside the contract and stays its own responsibility. A model observer was
  considered and rejected: it would turn a contractual validation into a silent
  global restriction over seeders, imports and data repairs, and would still
  miss query-builder updates.
- **This is a check, not a lock.** A department disabled between the check and
  the write still lets that one ticket through. Closing that window is a
  separate concern from the contract fixed here.
- **The real-world impact of this change was not measured.** Whether any
  inactive department exists in any environment today, or receives traffic, was
  not established — the column defaults to `true`, so only a department
  deliberately deactivated is affected, but that is an argument about the likely
  blast radius, not evidence that it is empty.

## [1.1.0] - 2026-07-10

### Added

- **Model factories for every testable model (AID-362).** `TicketFactory`,
  `TicketLevelFactory`, `DepartmentFactory`, `TicketAssignmentFactory`,
  `TicketAttachmentFactory`, `TicketEvaluationFactory`, `AgentRatingFactory` and
  `EscalationRequestFactory`, each with an explicit `newFactory()` on its model
  so `Model::factory()` resolves in any consumer without configuring
  `Factory::guessFactoryNamesUsing()`. Package FK chains (`ticket_id`,
  `from_level_id`, `to_level_id`) auto-resolve via nested factories; user
  columns (UUID, no FK to the consumer's users table) default to a generated
  UUID v7. States: `TicketAssignment` `completed()`/`active()`;
  `TicketAttachment` `client()`/`staff()`/`image()`; `TicketEvaluation` &
  `AgentRating` `highRated()`/`lowRated()`; `EscalationRequest`
  `approved()`/`rejected()`/`automatic()`; `Ticket` `resolved()`/`closed()`;
  plus small ergonomic helpers. Consumers can now drop hand-rolled
  `Model::create([...])` in their test suites.

## [1.0.1] - 2026-07-01

### Fixed

- **Install path: retire the broken migration publishing (AID-290).** The
  install command published migrations into the consumer app via
  `$migrationOrder` + `publishMigrationsInOrder()`, but the ordered list was
  incomplete (8 of 13 migrations — it omitted `ticket_attachments`,
  `ticket_messages` and 3 alters), so the published schema was partial. The
  package already auto-loads its full schema via `loadMigrationsFrom()`, so
  publishing was a second, broken origin of schema that could also collide with
  auto-load (`table already exists`). Migrations are now **package-managed**:
  `laratickets:install` no longer copies migrations. See
  `docs/ADR-005-package-managed-migrations.md`.

### Changed

- `laratickets:install` keeps the preflight UUID check, config publish, optional
  `migrate` and seed — it just no longer publishes migrations.
- `LaraticketsServiceProvider` documents that it loads migrations in every
  console context, production included (no `production` guard — the package owns
  its schema and the consumer's `migrate` must discover it).

### Upgrade note

If you ran `laratickets:install` on v1.0.0 and it copied laratickets migrations
into your `database/migrations`, **delete those copies before migrating** —
migrations are now package-managed and auto-loaded; keeping the copies would
cause double execution (`table already exists`).

## [1.0.0] - 2026-06-27

First stability boundary — the public contract is frozen. v1.0 seals the parts
that would be breaking to change once a second consumer (aicha) relies on them;
purely additive ergonomics are deferred to v1.1. See
`docs/ADR-004-v1.0-contract.md`.

### Stability tiers

- **Core (stable, frozen):** open · assign · reassign · converse (messages) ·
  close · departments + routing · priority · attachments · statuses.
- **Optional-stable (frozen, ON by default):** level escalation
  (request/approve/reject).
- **Optional-experimental (`@experimental`, OFF by default):** evaluations,
  agent rating, risk assessment — outside the v1.0 semver promise; they may
  change or be removed without a major.

### Added

- Typed exception hierarchy rooted at `TicketException` (extends
  `\RuntimeException`): `TicketAuthorizationException`, `TicketStateException`,
  `TicketMessageRejected` (with `::empty()` / `::tooLong(int)` and an
  inspectable `maxLength()`).
- `Support\ActorId::of()` — single read of the configured user id column.
- `Support\SystemActor` — non-human actor (timeout auto-escalation, jobs);
  resolves to a null id, explicitly not notifiable.
- New core domain events: `TicketResolved`, `TicketCancelled`,
  `TicketMessageRedacted`. `resolveTicket`/`cancelTicket`/`redact` now emit them.
- Per-transition event contract test locking the anti-duplicate invariant.
- Migration making `escalation_requests.requester_id` nullable.

### Changed

- **Services throw typed exceptions** instead of generic `\RuntimeException`.
  Back-compatible: `catch (\RuntimeException)` still catches them.
- **Actor parameter unified to `by:`** across all mutating service signatures
  (positional call sites unaffected — no consumer used named args).
- **`Ticket::booted()` no longer reads `auth()`**: the domain is HTTP-agnostic;
  callers pass the actor explicitly.
- **`TicketAssigned` payload typed**: `mixed $user` → `$agent` + `$assignedBy`
  (the assigner; null for system/auto assignment).
- **`updateTicketStatus()` is now a dispatcher (D1)**: terminal targets delegate
  to dedicated `apply*` methods, emitting the specific terminal event (never
  `TicketStatusChanged`) and setting `closed_at`/`resolved_by`.
- **Experimental defaults flipped OFF** (D3): `evaluation.enabled`,
  `evaluation.agent_rating_enabled`, `risk_assessment.enabled`. Level
  auto-escalation stays ON. Config keys keep their names (D2).
- `EscalationRequest::approve()/reject()` widened `int` → `mixed` (UUID-first).

### Fixed

- Timeout auto-escalation could never insert (`escalation_requests.requester_id`
  was NOT NULL while the system actor has a null id). The column is now nullable.
- Closing a ticket via the generic `updateTicketStatus()` path now sets
  `closed_at`/`resolved_by` (previously left half-populated). `cancelTicket`
  now sets `resolved_by` too.

### Upgrade guide (v0.7.0 → v1.0.0)

- Run `php artisan migrate` after `composer update` (requester_id nullable). The
  migration is backward-compatible with existing rows; its `down()` cannot
  restore NOT NULL if system/auto-escalation rows with a null requester exist.
- No code changes required for consumers passing the actor positionally and
  catching `\RuntimeException`. Recommended: catch the specific subtypes for
  precise 403/422 handling, and add listeners for `TicketResolved` /
  `TicketCancelled` / `TicketMessageRedacted` where useful.
- If a consumer read `TicketAssigned::$user`, switch to `$agent`.
- Experimental features are now OFF by default; set the corresponding
  `LARATICKETS_*` env vars to re-enable. Level auto-escalation is unchanged (ON).
- The only contract point pending a product fact: whether castris wants level
  auto-escalation active (default stays ON until confirmed).

## [0.7.0] - 2026-05-25

### Added — Department head as primary routing target

- New column `departments.head_user_id` (UUID v7, nullable, indexed) — a soft FK to the consumer's users table emitted via `MigrationHelper::userIdColumn()` (no DB constraint, Core stays agnostic to the consumer's users schema).
- New migration `2026_05_25_000001_add_head_user_id_to_departments_table.php`.
- `Department` gains `head_user_id` (fillable + docblock).
- `DefaultRecipientResolver` now resolves the department recipient in priority order:
  1. `head_user_id` → `Recipient::user($head_user_id)` (User, notifiable by the consumer)
  2. `mailbox_email` → `Recipient::mailbox($email)` (plain email fallback)
  3. Neither set → `MissingDepartmentMailboxException`
- Private helper renamed `departmentMailbox()` → `departmentRecipient()` to reflect the widened semantics.

### Changed

- `MissingDepartmentMailboxException` message widened to mention both `head_user_id` and `mailbox_email`. Class name kept for backwards compatibility with v0.6.x consumers that catch this exception.

### Versioning note

- **Non-breaking for consumers on v0.6.x with `mailbox_email` populated.** The fallback behavior is preserved when `head_user_id` is null.
- Consumers must run migrations after `composer update` to add the new column.
- Closes the DECISIÓN ABIERTA #1 of the v0.6.0 wishlist (option b: dept head as User reference). Watchers (option c) remain out of scope; the `recipientsFor()` array shape allows a future additive migration if demand emerges.

## [0.6.0] - 2026-05-23

### Added — Core recipient routing

- New enum `TicketEvent` (`OPENED`, `STAFF_REPLIED`, `CLIENT_REPLIED`, `CLOSED`) — the routable-event dimension.
- New value object `Notifications\Recipient` — tagged union: `Recipient::user($id)` or `Recipient::mailbox($email)`. The Core never loads the consumer's User model; the consumer dispatches.
- New contract `Notifications\RecipientResolver` and default implementation `Notifications\DefaultRecipientResolver`. The default routing:
  - `OPENED` → `[creator, department mailbox]`
  - `STAFF_REPLIED` → `[creator]`
  - `CLIENT_REPLIED` → `[active agent]` if any, else `[department mailbox]`
  - `CLOSED` → `[creator]`
- New typed exception `Exceptions\MissingDepartmentMailboxException` — thrown when the resolver needs the mailbox but `Department.mailbox_email` is unset (no silent failure).
- New migration `2026_05_21_000001_add_mailbox_email_to_departments_table.php` — adds `string('mailbox_email')->nullable()` to `departments`.
- `Department` gains `mailbox_email` (fillable + docblock).
- `Ticket::recipientsFor(TicketEvent): array` — consumer-facing surface that delegates to the bound resolver, replacing the per-event listeners that re-derived recipients by hand.
- Config: `notifications.recipient_resolver` replaces the previous `notifications.handler` (and the orphan `notifications.enabled` / `notifications.channels`).

### Removed

- `Contracts\NotificationContract` and `Implementations\DefaultNotificationHandler`. Both were vestigial: no Service ever invoked the contract, and the handler only emitted `Log::info`. Routing now lives in `RecipientResolver`.

### Versioning note

- **Breaking for consumers that implemented `NotificationContract` directly.** None of the package's own Services depended on it, so behavior under the default config is unchanged.
- Consumers with a published `config/laratickets.php` must re-publish: the `notifications` block changed shape. The stale `DefaultNotificationHandler::class` reference left behind is inert (`::class` is a compile-time string and the package no longer reads `notifications.handler`).
- Consumers must run migrations after `composer update`.

### Note on prior version drift

- Git tags only go up to `v0.4.0`, but this CHANGELOG records untagged releases `0.5.0` (messages model) and `0.5.1` (messages API). Those tags are missing from the repository; left as observed drift, outside this refactor's scope.

## [0.5.1] - 2026-05-20

### Added — Ticket messages API

- Added `GET /api/v1/laratickets/tickets/{id}/messages` to list visible messages for the authenticated viewer.
- Added `POST /api/v1/laratickets/tickets/{id}/messages` to post a message.
- Added `POST /api/v1/laratickets/tickets/{id}/messages/{message_id}/redact` to redact message body.
- Added `StoreTicketMessageRequest`, `RedactTicketMessageRequest`, `TicketMessageResource`, and `TicketMessageController` to keep message concerns in package API surface.

## [0.5.0] - 2026-05-20

### Added — Ticket messages (ADR-003)

- New migration `2026_05_20_000001_create_ticket_messages_table.php`.
- New model `TicketMessage` (`ticket_messages` table) with `author_id`, `author_role`, `visibility`, `body`, redact fields.
- New enums `MessageAuthorRole` (`client` | `staff`) and `MessageVisibility` (`public` | `internal`).
- New service `TicketMessageService` with `post()`, `listFor()`, `redact()`.
- New event `TicketMessagePosted` dispatched after posting.
- `TicketAuthorizationContract` extended with `canPostMessage`, `canViewInternalMessages`, `canViewMessage`, `canRedactMessage`.
- `BasicTicketAuthorization` default implementation for message operations (conservative internal visibility).
- `Ticket` gains `messages()` and `publicMessages()` relations.
- Config `messages.*`: `enabled` and `max_body_length`.
- New test suite `tests/Unit/Services/TicketMessageServiceTest.php` covering happy path, validation, auth gating, visibility filter and redact idempotency.

### Versioning note

- This change adds 4 new methods to `TicketAuthorizationContract` and is source-incompatible with consumers that implement the contract directly without adding them. Consumers extending `BasicTicketAuthorization` keep compatibility.
- Consumers must run migrations after `composer update`.

## [0.4.0] - 2026-05-13

### Added — Ticket attachments (ADR-002)

- New table `ticket_attachments` (UUID PK, ticket FK cascade, uploader UUID + role string-backed).
- New model `TicketAttachment` (HasUuid + HasUserRelation + casts).
- New enum `AttachmentUploaderRole` (`client` | `staff`).
- New service `AttachmentService` (`attach`, `delete`, `listFor`, `totalSizeBytes`).
- New event `AttachmentUploaded` (extension point: email notifications, antivirus scan, S3 lifecycle…).
- `TicketAuthorizationContract` extended with `canAttachFile`, `canDownloadFile`, `canDeleteAttachment`.
- `BasicTicketAuthorization` implements defaults (creator-can-attach gated by status NEW/ASSIGNED/IN_PROGRESS; staff proxy permissive — apps con role system DEBEN rebindar).
- `Ticket::attachments()` relation (HasMany, ordered by created_at).
- Config `attachments.*`: `enabled`, `disk`, `path`, `max_file_size_kb` (default 5120 / 5 MB), `max_total_size_kb_per_ticket` (default 25600 / 25 MB), `allowed_mime_types` (pdf, png, jpg/jpeg, txt), `allowed_extensions` (pdf, png, jpg, jpeg, txt, log).
- Tests Pest (10 unit tests cubriendo happy path + 6 validaciones + auth gating + listFor filtering).

### Migration

- New migration `2026_05_13_000001_create_ticket_attachments_table.php`. Consumers deben correr `php artisan migrate` tras `composer update`.

### No-objetivos explícitos en esta versión

- Sin versionado de attachments (revisión del mismo archivo).
- Sin preview embed / image viewer (UI consumer-side).
- Sin antivirus scan default (extensión via event).
- Sin retention/purga programada (consumer-level decision).

Ver [ADR-002](docs/ADR-002-ticket-attachments.md) para rationale completo.

## [0.3.0] - 2026-05-10

### BREAKING CHANGES

Laratickets is now **UUID-first**. The agnostic `int|uuid|ulid` support promised by previous versions is removed.
The 9 user FK columns (`created_by`, `resolved_by`, `user_id`, `requester_id`, `approver_id`, `evaluator_id`,
`agent_id`, `rater_id`, `assessor_id`) are emitted as `char(36)` exclusively. Consumer apps **must** have
`users.id` as UUID v7 char(36).

See [ADR-001](docs/ADR-001-uuid-first.md) for rationale and [larabill setup-uuid.md](https://github.com/AichaDigital/larabill/blob/main/docs/setup-uuid.md) (shared) for consumer setup.

### Removed

- `config/laratickets.php`: key `user.id_type` and ENV `LARATICKETS_USER_ID_TYPE`.
- `MigrationHelper::getUserIdType()`, `detectUserIdType()`, `getIdTypeDescription()`, `isSupportedIdType()`.

### Added

- `MigrationHelper` simplified to `userIdColumn()` (UUID-only), `uuidPrimaryKey()`, `uuidForeignKey()`.
- `InstallCommand` preflight `verifyUsersTableUuid()`: aborts install if `users.id` is not char(36) UUID. Bypass with `--skip-uuid-check`.
- MySQL Integration test suite (`tests/Integration/Mysql/`): asserts the 9 user FK columns are CHAR(36) on a real MySQL 8 database via `larabill:install` equivalent flow.
- CI job `mysql-integration` running the new suite against MySQL 8 in GitHub Actions.

### Changed

- `tests/Unit/Services/TicketServiceTest.php`: int fixtures `'created_by' => 1`, `'user_id' => N` migrated to deterministic UUID constants `TestCase::USER_UUID_{1,2,3}`.
