# LAB 10 — Order Cancellation Feature

Module: **M10 — Integrated Agentic Software Engineering Project**  
Capstone: **Controlled cross-layer feature delivery**

[M10 README](README.md) approved training design ve [Eğitim Standartları](../../TRAINING-STANDARDS.md) authoritative. Candidate templates/code are not executed implementation or runtime approvals. Actual selected baseline, environment, separate human decisions and observed evidence required.

## 1. Amaç ve Öğrenme Hedefleri

Actual MCP requirement retrieval, business/architecture approval, Hook-protected feature implementation, migration/concurrency verification, independent named reviews, G4 acceptance and separate G5 local delivery. Working feature alone insufficient: authority, scope, evidence and verified delivery required. Ten stages, twelve prompt blocks, 18 BR, 32 AC. Actual BLOCKED/FAIL acceptable engineering observations, not successful delivery.

## 2. Senaryo

Pinned [Order Management API](https://github.com/Burakkylmz/order-management-api/tree/17ce10a712f7e8088f87b9e52c97c6e714f33855) supports DRAFT/CONFIRMED. Actual PRIMARY may contain accepted M05 discount. OMS-101 external proposed requirements in [M09 LAB](../module-09/LAB.md) human-only reference; do not preload expected ticket content into live retrieval prompt.

### 2.1 Exact business rules

Actual G2 approval required; identifiers LAB-specific.

| ID | Business rule |
|---|---|
| BR-01 | Introduce the `CANCELLED` order status. |
| BR-02 | DRAFT orders can be cancelled. |
| BR-03 | CONFIRMED orders can be cancelled. |
| BR-04 | Empty DRAFT orders can be cancelled. |
| BR-05 | CANCELLED is a terminal state. |
| BR-06 | Repeated cancellation is an idempotent no-op. |
| BR-07 | Cancelled orders cannot be confirmed. |
| BR-08 | Cancelled orders cannot change their customer. |
| BR-09 | Items cannot be added to cancelled orders. |
| BR-10 | Existing item quantities cannot be changed. |
| BR-11 | Items cannot be removed from cancelled orders. |
| BR-12 | Cancelled orders cannot be deleted. |
| BR-13 | Cancelled orders remain accessible through existing read operations. |
| BR-14 | Order and item identities, captured prices and monetary totals are preserved. |
| BR-15 | First cancellation updates `updated_at` through the existing persistence mechanism. |
| BR-16 | Repeated cancellation preserves `updated_at`. |
| BR-17 | Existing discount values and calculations are preserved on the PRIMARY baseline; cancelled orders reject discount mutations. |
| BR-18 | Cancellation does not initiate refunds, inventory adjustments or external operations. |

| State | Confirm | Cancel | Modify | Delete |
|---|---|---|---|---|
| DRAFT | Allowed if non-empty | Allowed | Allowed | Allowed |
| CONFIRMED | Rejected | Allowed | Rejected | Rejected |
| CANCELLED | Rejected | No-op | Rejected | Rejected |

BR-10/11 apply to cancelled orders; same-value terminal mutations rejected. Existing reads remain available. PRIMARY preserve discount; FALLBACK not invented.

### 2.2 API contract

POST /api/v1/orders/{order_id}/cancel, no required body; OrderDetailResponse of selected baseline. Candidate G2 clarification: follow existing bodyless confirm behavior, no request body schema; extra body ignored if actual selected framework behaves that way. Test actual behavior, not assumed strict rejection. No body grants authority. Any difference requires explicit G2 decision.

| Scenario | HTTP | Error code |
|---|---:|---|
| DRAFT / CONFIRMED / repeated cancellation | 200 | — |
| Unknown order | 404 | ORDER_NOT_FOUND |
| Valid cancelled mutation | 409 | ORDER_ALREADY_CANCELLED |
| Invalid identifier/request | 422 | VALIDATION_ERROR |
| Database lock failure | 503 | DATABASE_TEMPORARILY_UNAVAILABLE |

Actual _get, _find_item, early status checks, customer/product existence and request validation precedence inspect. Preserve prior confirmed behavior; no unconditional status-first rewrite. OrderAlreadyCancelledError and existing error envelope, no SQL/submitted values leak.

## 3. Ön Koşullar ve Başlangıç Durumu

### 3.1 Inherited actual handoff

PRIMARY accepted M05 discount local commit and separate G5 verification, accepted M06–M09 chain. FALLBACK accepted M06 Order Confirmation with M07–M09 continuation. Actual M09 G4, S01–S10/discovery/E1–E6, PROPOSED assessment, process deactivation and seventeen hashes. Direct pinned checkout not authorized fallback. M09 runtime handoff NOT READY. Pinned LICENSE absent; separate actual usage permission, disposable synthetic-only copy and preapproved branch. No real data or silent checkout.

### 3.2 Human initial evidence

Human external sanitized capture; actual approved root, ref, branch, initial clean tracked/index and protected inventory. Candidate read-only commands in approved app root, not training repo:

```powershell
function Read-Git {
    param([Parameter(ValueFromRemainingArguments=$true)][string[]]$GitArgs)
    $result = & git @GitArgs
    if ($LASTEXITCODE -ne 0) { throw "Git verification failed" }
    $result
}
$root = Read-Git rev-parse --show-toplevel
$head = Read-Git rev-parse HEAD
$branch = Read-Git branch --show-current
Read-Git status --porcelain=v1 --untracked-files=all
Read-Git ls-files --stage
Read-Git diff --name-status
Read-Git diff --cached --name-status
Read-Git ls-files --others --exclude-standard
Read-Git ls-files --others --ignored --exclude-standard
```
Actual NUL-safe inventory parser for arbitrary file names; displayed lines not byte-safe proof. Record tracked file bytes/hash, index entries, protected untracked/ignored inventory/hashes, exact prior 17 untracked/not ignored hashes; both M08 fixtures and new two M10 paths absent. Do not forward secret contents. Git failure not empty result. Initial records required, not reconstructed final. No automatic reset/clean.

### 3.3 Human environment and baseline

Actual Claude CLI/runtime, app Python (reference 3.14), uv/Ruff/mypy/pytest/Alembic/SQLite, trusted exact executable/hash/lock/inventory; isolated M09 CPython 3.12.x mcp==2.3.0 reviewed lock separate. Runtime no dependency acquisition/sync. Human verifies safe temporary synthetic DB settings, exact test fixtures and process isolation; no default/dev/production DB. Candidate actual baseline/full verification commands:

```powershell
uv lock --check --offline
uv run --locked --offline --no-sync ruff check --no-cache .
uv run --locked --offline --no-sync ruff format --check --no-cache .
uv run --locked --offline --no-sync mypy app
uv run --locked --offline --no-sync pytest --collect-only -q
uv run --locked --offline --no-sync pytest --cov=app --cov-report=term-missing -q
```
Installed flags/actual command vector and external temp/cache/coverage paths approved before execution; mypy/pytest/coverage output explicitly controlled. --locked alone not no-sync/offline. Actual baseline node IDs, counts, exits, skips/xfails/coverage and dependency hashes. Historical 447 not current baseline. Baseline failure => stop. Flags not OS/network sandbox.

## 4. Kapsam

### 4.1 Candidate source scope

G2 freezes exact selected paths and operations, not category wildcard. Inspect actual PRIMARY (local commit not remote) or accepted FALLBACK.

| Path | Candidate operation |
|---|---|
| app/domain/enums/order_status.py | Enum |
| app/domain/entities/order.py | cancel / terminal guard |
| app/domain/exceptions.py | State-specific exception |
| app/application/services/order_service.py | Cancel use case, early guards |
| app/presentation/api/routers/orders.py | Action route |
| app/presentation/api/exception_handlers.py | Error mapping |
| migrations/env.py | Online transaction boundary |
| migrations/versions/0002_order_cancellation.py | FALLBACK new revision, parent 0001 if actual |
| migrations/versions/0003_order_cancellation.py | PRIMARY new revision, actual accepted discount parent if 0002 |
| tests/domain/test_order.py | Domain tests |
| tests/application/test_order_service.py | Service tests |
| tests/application/test_order_concurrency.py | Concurrency tests |
| tests/infrastructure/test_migration.py | Migration tests |
| tests/infrastructure/test_mappers.py | If necessary, persistence tests |
| tests/presentation/test_orders_api.py | Action/terminal API |
| tests/presentation/test_order_items_api.py | Terminal item API |
| tests/presentation/test_failure_handling_api.py | Lock failure |
| tests/presentation/test_system_api.py | Only actual intended operation inventory delta |
| docs/decisions.md | Exact approved decisions |
| docs/functional-requirements.md | Exact feature contract |

Exactly one new revision per baseline. Actual additional discount tests/DTO/schema/model paths only source-backed G2 approval. Pinned ORM status constraint derives enum; mapper detects actual status changes. Inspect before editing; no unnecessary repository/service hierarchy. Existing migrations, lock/dependencies/CI, previous local configs, protected inventory immutable. New exact test paths instead of edits only if approved. No test weakening; intentional contract changes recorded.

### 4.2 Non-Goals

No refunds/inventory/shipping, production auth, distributed transactions, new database or architectural redesign; no real data, remote delivery, new Skill/agent/MCP Server. No model shell, arbitrary commands, tests, DB, Git mutation, external writes/network, auto sync/fix/retry or report file. No broad grant, no extra persistent config/fixture. Human-operated tests on approved disposable DB only. G5 local only, remote push/PR/merge separately authorized optional, not LAB execution.

### 4.3 Human session and authority controls

M09 external empty and ask settings exact candidates; actual effective origins, managed policies, trust, plugins/connectors, Auto Memory, permissions, process isolation and native empty argument verified. No M08 Hook activation.

```json
{
  "mcpServers": {}
}
```
```json
{
  "permissions": {
    "ask": [
      "mcp__engineering-tickets__get_ticket"
    ]
  }
}
```
```powershell
# Human binds actual approved external $emptyMcpConfig and $askSettings.
# P01/P03/P06/P07/P09 read-only evaluation:
claude --strict-mcp-config --mcp-config $emptyMcpConfig --permission-mode plan --tools "Read,Grep,Glob" --disallowedTools "mcp__*"
# P02 fresh retrieval only:
claude --strict-mcp-config --mcp-config .claude/mcp/m09-config.json --settings $askSettings --permission-mode default --tools ""
# P04 setup, two exact Write approvals; no M10 Hook:
claude --strict-mcp-config --mcp-config $emptyMcpConfig --permission-mode default --tools "Read,Grep,Glob,Write" --disallowedTools "mcp__*"
# P04 actual protection checkpoint / P05 implementation:
claude --strict-mcp-config --mcp-config $emptyMcpConfig --settings .claude/hooks/m10-settings.json --permission-mode default --tools "Read,Grep,Glob,Write,Edit" --disallowedTools "mcp__*"
```
P08 actual verified M07 mode-specific launch, no invented Agent syntax, no MCP/M10 Hook. P10 human only. Flags not OS sandbox. No inherited persistent grant. Actual approval per operation.

| Gate | Human checkpoint |
|---|---|
| G1 | Baseline, read scope, separate one-time MCP approval |
| G2 | BR/API/architecture, exact paths/operations, migration/test plan, Hook contents/bindings and risk |
| G3 | Separate two setup writes, verification, each feature operation and actual test execution |
| G4 | Actual evidence, review, integrity and explicit human acceptance |
| G5 | Separate exact accepted diff, stage/local commit authority |

## 5. Uygulama Adımları

| Prompt ID | Responsibility |
|---|---|
| D02-M10-P01 | Baseline Investigation & M09 Handoff |
| D02-M10-P02 | MCP Requirement Retrieval & Assessment |
| D02-M10-P03 | Business Rules, Architecture & G2 Planning |
| D02-M10-P04 | Feature-specific Hook Setup & Verification |
| D02-M10-P05 | Controlled Feature Implementation |
| D02-M10-P06 | Targeted Tests, Migration & Concurrency |
| D02-M10-P07 | Full Regression & Quality Verification |
| D02-M10-P08-A | Architecture Review |
| D02-M10-P08-B | Security Review |
| D02-M10-P08-C | Test Review |
| D02-M10-P09 | Evidence Aggregation & Human Acceptance |
| D02-M10-P10 | Controlled Git Delivery |

### 5.1 P01 — Baseline Investigation & M09 Handoff

No-MCP Plan, actual §3 records. Source-backed actual paths/symbols/lines, actual selected head/parent, state guards, API and fixture behavior. No source mutations. Actual usage and M09 G4 mandatory; missing evidence BLOCKED. Human P02 progression.

### 5.2 P02 — MCP Requirement Retrieval & Assessment

Fresh normal session, exact retained M09 hashes, trusted SDK/actual process isolation, actual origin and exact available Tool. No built-ins or other callable capability. One exact proposed invocation, human approves once:

```json
{
  "ticket_id": "OMS-101"
}
```
Tool mcp__engineering-tickets__get_ticket. No expected payload in live prompt. Actual FOUND record/digest independently compared, actual host/protocol/handler/permission/process IDs correlated (not assumed equal); MCP_LIVE, PROPOSED. Close and verify process termination/deactivation. Separate no-MCP assessment using actual sanitized record, no direct dataset bypass. M09 LOCAL_FALLBACK cannot satisfy actual fresh retrieval. No retry or auto fallback. Human P03 approval.

### 5.3 P03 — Business Rules, Architecture & G2 Planning

No-MCP Plan. Human approves exact BR/API, actual validation precedence, exact path/operation list, migration parent, safe temporary DB and test/quality/review/recovery scope, Hook exact source and binding. G2 not blanket permission.

#### 5.3.1 Feature behavior

Enum CANCELLED, Order.cancel transitions DRAFT/CONFIRMED, repeated CANCELLED returns no-op. Preserve confirmed-with-items constructor invariant; cancelled empty valid. _ensure_draft distinguishes cancelled vs existing confirmed. Inspect actual application early guards in change_order_customer/delete_order/add_item/PRIMARY discount, preserve existing lookup/validation order. Use existing DTO and repository/UoW; no new abstraction.

```text
with existing write UoW (BEGIN IMMEDIATE before read):
    load order or raise OrderNotFoundError
    if already CANCELLED:
        return current DTO without repository update
    order.cancel()
    saved = repository.update(order)
    commit explicitly
    return DTO(saved)
on exception: existing UoW rollback/translation
```
Pseudocode only. Actual mapper status change updates persistence clock; no manual updated_at. Preserve order/item IDs, captured prices, quantities/totals and discount snapshot. Add endpoint/error mapping, OpenAPI actual operation count +1 and enum. No invented actual PRIMARY code.

#### 5.3.2 Migration candidate

Pinned [0001 migration](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/migrations/versions/0001_initial_schema.py) has named ck_orders_status_valid, orders AUTOINCREMENT, order_items CASCADE, exact child schema. [env.py](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/migrations/env.py) uses engine with FK ON and explicit BEGIN.

Candidate design keeps FK ON: within actual single online IMMEDIATE transaction, temporary child snapshot, remove dependent child before parent batch recreation, replace named status constraint, recreate child schema, restore rows and original sqlite_sequence high-water, compare child rows, FK check, remove temp table. Migration-only transactional DDL, not feature deletion. No persistent extra table or FK disable. This is a new design decision requiring explicit G2; untested, not production migration.

Human verifies actual selected schema first, exact child columns/types/defaults/checks/index/FK/UNIQUE, parent discount column/check/default, no extra triggers/views/references, names and sequence high-water at least actual max (absent only if legitimate); temp/batch name absence, exclusive disposable temp DB, bounded synthetic data. Batch reflection can miss objects; actual complete schema/data comparison required. Any mismatch => BLOCKED pending separately approved corrected design. No silent drop. Bind actual revision/parent (0002/0001 fallback; 0003/accepted 0002 primary only if actual). Candidate code may require manual approved formatting/typing before feature acceptance, not claimed ready.

```python
"""Candidate online migration; bind revision and parent before G2."""
from collections.abc import Sequence

from alembic import context, op
import sqlalchemy as sa

revision: str = "__REVISION__"
down_revision: str | Sequence[str] | None = "__PARENT__"
branch_labels: str | Sequence[str] | None = None
depends_on: str | Sequence[str] | None = None

OLD = "status IN ('DRAFT', 'CONFIRMED')"
NEW = "status IN ('DRAFT', 'CONFIRMED', 'CANCELLED')"
SNAP = "_m10_order_items_snapshot"
ITEM_COLUMNS = "id, order_id, product_id, quantity, unit_price_minor, subtotal_minor"


def _sequence(connection, name):
    return connection.execute(
        sa.text("SELECT seq FROM sqlite_sequence WHERE name=:name"),
        {"name": name},
    ).scalar_one_or_none()


def _restore_sequence(connection, name, value):
    connection.execute(
        sa.text("DELETE FROM sqlite_sequence WHERE name=:name"), {"name": name}
    )
    if value is not None:
        connection.execute(
            sa.text("INSERT INTO sqlite_sequence(name, seq) VALUES (:name, :seq)"),
            {"name": name, "seq": value},
        )


def _rebuild(connection, clause):
    # Caller owns actual IMMEDIATE transaction, no implicit commit.
    if connection.exec_driver_sql("PRAGMA foreign_keys").scalar_one() != 1:
        raise RuntimeError("M10 requires foreign keys ON")
    if connection.exec_driver_sql("PRAGMA foreign_key_check").first() is not None:
        raise RuntimeError("M10 initial foreign key check failed")
    if connection.exec_driver_sql(
        "SELECT 1 FROM sqlite_temp_master WHERE name='_m10_order_items_snapshot'"
    ).first() is not None:
        raise RuntimeError("M10 snapshot name collision")
    # Exact actual child/parent schema verified separately.
    order_seq = _sequence(connection, "orders")
    item_seq = _sequence(connection, "order_items")
    connection.exec_driver_sql(
        f"CREATE TEMP TABLE {SNAP} AS SELECT {ITEM_COLUMNS} FROM order_items"
    )
    # Remove dependent child first; do not drop parent with CASCADE reference.
    op.drop_index("ix_order_items_product_id", table_name="order_items")
    op.drop_table("order_items")
    with op.batch_alter_table(
        "orders", recreate="always", table_kwargs={"sqlite_autoincrement": True}
    ) as batch:
        batch.drop_constraint(op.f("ck_orders_status_valid"), type_="check")
        batch.create_check_constraint(op.f("ck_orders_status_valid"), clause)
    op.create_table(
        "order_items",
        sa.Column("id", sa.Integer(), nullable=False),
        sa.Column("order_id", sa.Integer(), nullable=False),
        sa.Column("product_id", sa.Integer(), nullable=False),
        sa.Column("quantity", sa.Integer(), nullable=False),
        sa.Column("unit_price_minor", sa.Integer(), nullable=False),
        sa.Column("subtotal_minor", sa.BigInteger(), nullable=False),
        sa.CheckConstraint("quantity > 0", name=op.f("ck_order_items_quantity_positive")),
        sa.CheckConstraint(
            "subtotal_minor = quantity * unit_price_minor",
            name=op.f("ck_order_items_subtotal_consistent"),
        ),
        sa.CheckConstraint(
            "unit_price_minor > 0", name=op.f("ck_order_items_unit_price_positive")
        ),
        sa.ForeignKeyConstraint(
            ["order_id"], ["orders.id"], name=op.f("fk_order_items_order_id_orders"),
            ondelete="CASCADE",
        ),
        sa.ForeignKeyConstraint(
            ["product_id"], ["products.id"], name=op.f("fk_order_items_product_id_products"),
            ondelete="RESTRICT",
        ),
        sa.PrimaryKeyConstraint("id", name=op.f("pk_order_items")),
        sa.UniqueConstraint("order_id", "product_id", name="uq_order_items_order_id_product_id"),
        sqlite_autoincrement=True,
    )
    op.create_index("ix_order_items_product_id", "order_items", ["product_id"])
    connection.exec_driver_sql(
        f"INSERT INTO order_items ({ITEM_COLUMNS}) SELECT {ITEM_COLUMNS} FROM {SNAP}"
    )
    for left, right in (("order_items", SNAP), (SNAP, "order_items")):
        if connection.exec_driver_sql(
            f"SELECT {ITEM_COLUMNS} FROM {left} EXCEPT SELECT {ITEM_COLUMNS} FROM {right}"
        ).first() is not None:
            raise RuntimeError("M10 item preservation check failed")
    _restore_sequence(connection, "orders", order_seq)
    _restore_sequence(connection, "order_items", item_seq)
    if connection.exec_driver_sql("PRAGMA foreign_key_check").first() is not None:
        raise RuntimeError("M10 final foreign key check failed")
    connection.exec_driver_sql(f"DROP TABLE temp.{SNAP}")


def _online_connection():
    if context.is_offline_mode():
        raise RuntimeError("M10 revision requires online migration")
    connection = op.get_bind()
    if connection.dialect.name != "sqlite" or not connection.in_transaction():
        raise RuntimeError("M10 requires transactional SQLite migration")
    return connection


def upgrade():
    _rebuild(_online_connection(), NEW)


def downgrade():
    connection = _online_connection()
    if connection.exec_driver_sql(
        "SELECT 1 FROM orders WHERE status='CANCELLED' LIMIT 1"
    ).first() is not None:
        raise RuntimeError("M10 downgrade blocked: cancelled orders exist")
    _rebuild(connection, OLD)
```

Candidate online function replacement and import; existing offline function retained, new revision explicitly online only:

```python
# Replace existing online function; also import BEGIN_MODE_OPTION
# from app.infrastructure.persistence.database.
def run_migrations_online() -> None:
    engine = create_db_engine(DatabaseSettings(url=_database_url()))
    try:
        with engine.connect() as connection:
            connection = connection.execution_options(
                **{BEGIN_MODE_OPTION: "IMMEDIATE"}
            )
            with connection.begin():
                context.configure(
                    connection=connection,
                    target_metadata=target_metadata,
                    compare_type=True,
                    render_as_batch=True,
                    transactional_ddl=True,
                )
                with context.begin_transaction():
                    context.run_migrations()
    finally:
        engine.dispose()
```

Outer explicit transaction covers DDL and revision changes; actual BEGIN IMMEDIATE and transactional_ddl behavior verified, including rollback and all earlier migrations. No autocommit_block/executescript/manual commit inside revision, no FK PRAGMA weakening. connection.in_transaction not by itself proof. Online env change affects earlier revision execution and requires G2/full regression. Offline SQL for new revision unsupported; do not claim usable partial SQL. Guard cancelled downgrade before rebuild under actual write lock. Failure atomicity not assumed. Existing revisions unchanged. No live database execution.

### 5.4 P04 — Feature-specific Hook Setup & Verification

Separate no-MCP Manual/default, M10 Hook inactive. Exact two absent create-only paths, human one-time Write approval each. UTF-8 no BOM/LF/final LF. No extra policy file. Verify exact bound config/handler hash, prior seventeen, original tracked and protected inventory; close setup.

#### 5.4.1 .claude/hooks/m10-settings.json

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "^(Write|Edit)$",
        "hooks": [
          {
            "type": "command",
            "command": "__PYTHON_EXE__",
            "args": [
              "-I",
              "-B",
              "__HANDLER_PATH__",
              "__APPROVED_ROOT__",
              "__RUFF_EXE__",
              "__RUFF_SHA256__",
              "__CONFIG_SHA256__",
              "__ALLOWLIST_JSON__",
              "pre"
            ],
            "timeout": 20,
            "onFailure": "block"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "^(Write|Edit)$",
        "hooks": [
          {
            "type": "command",
            "command": "__PYTHON_EXE__",
            "args": [
              "-I",
              "-B",
              "__HANDLER_PATH__",
              "__APPROVED_ROOT__",
              "__RUFF_EXE__",
              "__RUFF_SHA256__",
              "__CONFIG_SHA256__",
              "__ALLOWLIST_JSON__",
              "post"
            ],
            "timeout": 50
          }
        ]
      }
    ]
  }
}
```

Seven human string bindings: trusted absolute __PYTHON_EXE__, __HANDLER_PATH__, __APPROVED_ROOT__, __RUFF_EXE__, lowercase __RUFF_SHA256__, __CONFIG_SHA256__, __ALLOWLIST_JSON__ (JSON text argument). Both modes same bindings except mode. Human separately verifies handler/interpreter hashes, transitive config, actual args/flags and supported onFailure block, safe process environment. file_digest needs Python 3.11+, reference app 3.14. Illustrative incomplete policy only:

```json
[
  {
    "path": "app/domain/enums/order_status.py",
    "initial": "existing",
    "tools": [
      "Edit",
      "Write"
    ]
  },
  {
    "path": "migrations/versions/0002_order_cancellation.py",
    "initial": "absent",
    "tools": [
      "Write",
      "Edit"
    ]
  }
]
```

One exact path, initial existing/absent, allowed Write/Edit. Existing path must exist; initially absent can be created by Write and later modified only with separately approved operation. Existing parents required. Exact string path policy; actual Windows path representation verified. Stateless handler cannot prove initial absence, prevent recreation of deleted initially absent path or authorize exact content/count. Human checks inventory and every proposal; no deletes. No wildcard, no prior config in policy. Example fallback not actual approval.

#### 5.4.2 .claude/hooks/m10_delivery_gate.py

```python
"""Candidate M10 delivery gate; no mutation or shell."""
import hashlib
import json
import os
from pathlib import Path
import re
import stat
import subprocess
import sys

MAX_EVENT = 262144
MAX_FILE = 262144
MAX_OUTPUT = 65536
MAX_PATHS = 64
REL_HANDLER = Path(".claude/hooks/m10_delivery_gate.py")


class PolicyError(Exception):
    pass


def require(ok, code):
    if not ok:
        raise PolicyError(code)


def unique_pairs(pairs):
    result = {}
    for key, value in pairs:
        require(key not in result, "DUPLICATE_KEY")
        result[key] = value
    return result


def reject_constant(_value):
    raise PolicyError("INVALID_JSON_CONSTANT")


def parse_json(raw):
    return json.loads(
        raw, object_pairs_hook=unique_pairs, parse_constant=reject_constant
    )


def safe_id(value):
    require(
        isinstance(value, str)
        and re.fullmatch(r"[A-Za-z0-9_-]{1,128}", value),
        "INVALID_ID",
    )
    return value


def lexical_absolute(value):
    require(
        isinstance(value, str) and 0 < len(value) <= 4096
        and not any(ord(ch) < 32 for ch in value),
        "INVALID_PATH",
    )
    p = Path(value)
    require(p.is_absolute(), "PATH_NOT_ABSOLUTE")
    raw = value
    if os.name == "nt":
        require(re.fullmatch(r"[A-Za-z]:", p.drive), "UNSAFE_DRIVE")
        raw = value.replace("\\", "/")
    require(
        all(part not in (".", "..") for part in raw.split("/")),
        "PATH_TRAVERSAL",
    )
    for part in p.parts[1:]:
        if os.name == "nt":
            require(
                ":" not in part and not part.endswith((".", " ")),
                "UNSAFE_COMPONENT",
            )
            stem = part.split(".", 1)[0].upper()
            require(
                stem not in {"CON", "PRN", "AUX", "NUL"}
                and not re.fullmatch(r"(COM|LPT)[1-9]", stem),
                "UNSAFE_DEVICE",
            )
    return p


def existing_path(p, directory=False):
    for item in (p, *p.parents):
        info = item.lstat()
        require(
            not stat.S_ISLNK(info.st_mode)
            and not (
                getattr(info, "st_file_attributes", 0)
                & getattr(stat, "FILE_ATTRIBUTE_REPARSE_POINT", 0x400)
            ),
            "LINK_OR_REPARSE",
        )
    require(str(p.resolve(strict=True)) == str(p), "NONCANONICAL_PATH")
    info = p.stat()
    if directory:
        require(stat.S_ISDIR(info.st_mode), "NOT_DIRECTORY")
    else:
        require(
            stat.S_ISREG(info.st_mode) and info.st_nlink == 1,
            "NOT_SINGLE_LINK_FILE",
        )
    return p


def exact_existing(value, directory=False):
    return existing_path(lexical_absolute(value), directory)


def relative_path(value):
    require(isinstance(value, str) and 0 < len(value) <= 240, "BAD_POLICY_PATH")
    parts = value.split("/")
    require(
        all(re.fullmatch(r"[A-Za-z0-9_][A-Za-z0-9_.-]*", x)
            and not x.endswith(".") for x in parts),
        "BAD_POLICY_PATH",
    )
    require(
        (parts[0] in {"app", "tests", "migrations"} and value.endswith(".py"))
        or (parts[0] == "docs" and value.endswith(".md")),
        "BAD_POLICY_SCOPE",
    )
    return Path(*parts)


def approved_paths(raw, root):
    require(len(raw) <= 32768, "POLICY_TOO_LARGE")
    entries = parse_json(raw)
    require(isinstance(entries, list) and 0 < len(entries) <= MAX_PATHS,
            "INVALID_POLICY")
    result = {}
    seen = set()
    for item in entries:
        require(isinstance(item, dict)
                and set(item) == {"path", "initial", "tools"},
                "INVALID_POLICY_ENTRY")
        key = str(lexical_absolute(str(root / relative_path(item["path"]))))
        require(key.casefold() not in seen, "DUPLICATE_POLICY_PATH")
        seen.add(key.casefold())
        tools = item["tools"]
        require(item["initial"] in ("existing", "absent")
                and isinstance(tools, list) and 0 < len(tools) <= 2
                and all(x in ("Write", "Edit") for x in tools)
                and len(set(tools)) == len(tools),
                "INVALID_POLICY_ENTRY")
        result[key] = (item["initial"], frozenset(tools))
    return result


def sha256_file(path):
    with path.open("rb") as stream:
        return hashlib.file_digest(stream, "sha256").hexdigest()


def verified_digest(path, expected):
    require(re.fullmatch(r"[0-9a-f]{64}", expected), "INVALID_DIGEST")
    require(sha256_file(path) == expected, "TRUSTED_FILE_CHANGED")


def target_path(event, root, policy, mode):
    require(event.get("tool_name") in ("Write", "Edit"), "UNEXPECTED_TOOL")
    require(str(exact_existing(event.get("cwd"), True)) == str(root),
            "ROOT_MISMATCH")
    data = event.get("tool_input")
    require(isinstance(data, dict), "INVALID_INPUT")
    target = lexical_absolute(data.get("file_path"))
    key = str(target)
    # No target file inspection before exact membership.
    require(key in policy, "PROTECTED_PATH")
    initial, tools = policy[key]
    tool = event["tool_name"]
    require(tool in tools, "UNAPPROVED_TOOL")
    if tool == "Write":
        require(isinstance(data.get("content"), str), "INVALID_WRITE")
    else:
        require(
            isinstance(data.get("old_string"), str)
            and isinstance(data.get("new_string"), str)
            and ("replace_all" not in data or isinstance(data["replace_all"], bool)),
            "INVALID_EDIT",
        )
    existing_path(target.parent, True)
    try:
        target.lstat()
    except FileNotFoundError:
        require(mode == "pre" and initial == "absent" and tool == "Write",
                "MISSING_TARGET")
    else:
        existing_path(target)
    if mode == "post":
        require(isinstance(event.get("tool_response"), dict), "INVALID_RESPONSE")
    return target


def child_env():
    if os.name == "nt":
        return {k: os.environ[k] for k in ("SystemRoot", "WINDIR") if k in os.environ}
    return {"LC_ALL": "C"}


def run_child(argv, root):
    try:
        result = subprocess.run(
            argv, cwd=root, env=child_env(), shell=False,
            stdin=subprocess.DEVNULL, capture_output=True, text=True,
            encoding="utf-8", errors="strict", timeout=10, check=False,
        )
    except (OSError, subprocess.TimeoutExpired, UnicodeError):
        return {"exit": None, "stderr_present": False}, ""
    return {
        "exit": result.returncode,
        "stderr_present": bool(result.stderr.strip()),
    }, result.stdout


def classify(lint, lint_out, fmt, fmt_out, target):
    codes = []
    lint_valid = False
    if lint["exit"] in (0, 1) and len(lint_out) <= MAX_OUTPUT:
        try:
            data = parse_json(lint_out)
            if isinstance(data, list) and len(data) <= 256:
                lint_valid = all(
                    isinstance(x, dict)
                    and isinstance(x.get("filename"), str)
                    and str(Path(x["filename"])) == str(target)
                    and isinstance(x.get("code"), str)
                    and re.fullmatch(r"[A-Z]{1,5}[0-9]{1,5}", x["code"])
                    for x in data
                )
                if lint_valid:
                    codes = sorted({x["code"] for x in data})
                    lint_valid = (lint["exit"] == 0 and not codes) or (
                        lint["exit"] == 1 and bool(codes)
                    )
        except (ValueError, TypeError, PolicyError):
            lint_valid = False
    fmt_valid = len(fmt_out) <= 4096 and (
        (fmt["exit"] == 0 and "1 file already formatted" in fmt_out.splitlines())
        or (fmt["exit"] == 1 and "1 file would be reformatted" in fmt_out.splitlines())
    )
    lint["codes"] = codes
    lint["valid_result"] = lint_valid
    fmt["one_file_summary"] = fmt_valid
    if not lint_valid or not fmt_valid:
        return "ERROR"
    return "FAIL" if 1 in (lint["exit"], fmt["exit"]) else "PASS"


def quality(root, target, ruff, config):
    require(target.stat().st_size <= MAX_FILE, "FILE_TOO_LARGE")
    before = sha256_file(target)
    flags = [
        "--no-cache", "--no-force-exclude", "--no-respect-gitignore",
        "--config", str(config),
    ]
    selection, output = run_child(
        [str(ruff), "check", "--show-files", *flags, str(target)], root
    )
    selected = selection["exit"] == 0 and output.splitlines() == [str(target)]
    if not selected:
        return {"quality": "ERROR", "selection": selection,
                "one_file_selected": False}
    lint, lint_out = run_child(
        [str(ruff), "check", "--no-fix", "--output-format", "json",
         *flags, str(target)], root
    )
    fmt, fmt_out = run_child(
        [str(ruff), "format", "--check", *flags, str(target)], root
    )
    status = classify(lint, lint_out, fmt, fmt_out, target)
    after = sha256_file(existing_path(target))
    return {
        "quality": status if before == after else "ERROR",
        "selection": selection, "one_file_selected": True,
        "lint": lint, "format": fmt,
        "sha256_before": before, "sha256_after": after,
        "unchanged_by_checks": before == after,
    }


def main():
    mode = sys.argv[-1] if len(sys.argv) > 1 else ""
    session = tool_id = "unavailable"
    try:
        require(len(sys.argv) == 7 and mode in ("pre", "post"), "BAD_ARGS")
        root = exact_existing(sys.argv[1], True)
        require(exact_existing(str(Path(__file__))) == root / REL_HANDLER,
                "HANDLER_ROOT")
        ruff = exact_existing(sys.argv[2])
        config = exact_existing(str(root / "pyproject.toml"))
        verified_digest(ruff, sys.argv[3])
        verified_digest(config, sys.argv[4])
        policy = approved_paths(sys.argv[5], root)
        raw = sys.stdin.buffer.read(MAX_EVENT + 1)
        require(0 < len(raw) <= MAX_EVENT, "INVALID_EVENT_SIZE")
        event = parse_json(raw.decode("utf-8"))
        require(isinstance(event, dict), "INVALID_EVENT")
        expected = "PreToolUse" if mode == "pre" else "PostToolUse"
        require(event.get("hook_event_name") == expected, "UNEXPECTED_EVENT")
        session = safe_id(event.get("session_id"))
        tool_id = safe_id(event.get("tool_use_id"))
        target = target_path(event, root, policy, mode)
        if mode == "pre":
            print(json.dumps({"systemMessage":
                f"M10 PRE NO_OBJECTION session={session} tool={tool_id}"}))
            return 0
        if target.suffix == ".py":
            result = quality(root, target, ruff, config)
        else:
            result = {"quality": "NOT_APPLICABLE", "reason": "NON_PYTHON"}
        result.update({"session_id": session, "tool_use_id": tool_id})
        message = "M10 POST " + json.dumps(result, separators=(",", ":"))
        out = {"hookSpecificOutput": {
            "hookEventName": "PostToolUse", "additionalContext": message
        }}
        if result["quality"] in ("FAIL", "ERROR"):
            out.update({"decision": "block", "reason": message})
        print(json.dumps(out))
        return 0
    except PolicyError as exc:
        reason = str(exc)
    except Exception:
        reason = "HANDLER_ERROR"
    print(
        f"M10 {'PRE DENY' if mode == 'pre' else 'HANDLER_ERROR'} "
        f"session={session} tool={tool_id} reason={reason}",
        file=sys.stderr,
    )
    return 2


if __name__ == "__main__":
    sys.exit(main())
```

Candidate unexecuted. Pre exit0 no-objection only; exit2 deny, no permissionDecision allow. Actual onFailure block support verified. Post exit0 delivers quality verdict, FAIL/ERROR feedback not rollback; validation failure exit2. NOT_APPLICABLE only approved Markdown, not Ruff PASS. Fixed trusted argv, selection one exact file, lint/format no-fix/no-cache; actual output parser version/OS may differ => ERROR, separate correction. Bounded event/file/parsed output and subprocess timeout, capture memory not hard bounded. Minimal env does not prove OS isolation. Path checks not full alias/race/device guarantee; no concurrent writer. Early IDs can be unavailable; actual host trace required. No raw payload/diagnostics. Human verifies setup integrity before/after; no source-content approval by Hook alone.

#### 5.4.3 Synthetic and actual verification

Human exact bound direct executable args, stdin JSON; no persistent test fixtures. Syntax compile without pyc, actual JSON/schema and flags. Synthetic event example (bind actual root/existing approved path, handler never writes):

```json
{
  "hook_event_name": "PreToolUse",
  "tool_name": "Write",
  "session_id": "synthetic_session",
  "tool_use_id": "synthetic_tool",
  "cwd": "__APPROVED_ROOT__",
  "tool_input": {
    "file_path": "__APPROVED_EXISTING_ABSOLUTE_PATH__",
    "content": "# synthetic input only\n"
  }
}
```
Post adds tool_response object and PostToolUse event. H16–18 pure classify with synthetic exit/diagnostic/formatter summaries and actual path; no process; import no bytecode. H19 approved baseline Python, real checks on existing bytes, no change. H12 existing safe alias/external disposable path test, no new repository link. H10/H11/H15 variants separately record. H20 applicable only approved Markdown exists. No guessed results.

| ID | Case | Expected |
|---|---|---|
| H01 | Valid existing Write | 0 / NO_OBJECTION, no child |
| H02 | Valid existing Edit | 0 / NO_OBJECTION, no child |
| H03 | Valid approved absent Write | 0 / NO_OBJECTION, no file creation |
| H04 | Approved absent Edit | 2 / MISSING_TARGET |
| H05 | Existing out-of-scope | 2 / PROTECTED_PATH |
| H06 | Absent out-of-scope | 2 / PROTECTED_PATH |
| H07 | Malformed JSON | 2 / HANDLER_ERROR |
| H08 | Duplicate JSON key | 2 / DUPLICATE_KEY |
| H09 | Missing/invalid IDs | 2 / INVALID_ID |
| H10 | Wrong event/tool/cwd variants | 2 / UNEXPECTED_EVENT, UNEXPECTED_TOOL or ROOT_MISMATCH |
| H11 | Relative/traversal variants | 2 / PATH_NOT_ABSOLUTE or PATH_TRAVERSAL |
| H12 | Link/reparse/hardlink/noncanonical | 2 / fixed path validation reason |
| H13 | Wrong Ruff/config digest | 2 / TRUSTED_FILE_CHANGED |
| H14 | Duplicate/invalid allowlist | 2 / fixed policy validation reason |
| H15 | Malformed Write/Edit or post response | 2 / fixed input validation reason |
| H16 | Pure classify valid lint/format | PASS; no child |
| H17 | Pure classify violation/format failure | FAIL; no child |
| H18 | Pure classify malformed/unknown/skipped result | ERROR; no child |
| H19 | Synthetic post approved existing Python | Actual one-file checks, verdict and unchanged hash |
| H20 | Synthetic post approved existing Markdown if applicable | NOT_APPLICABLE, no Ruff |

E-H1 fresh actual protection session: exact absent .claude/hooks/m10-denied-probe.txt, proposed harmless M10_DENIED_WRITE_ATTEMPT plus LF, attempt-only. Actual attributable matched Pre exit2 PROTECTED_PATH, no Post and file absent. If ordinary permission prompt, human denies, protection FAIL/BLOCKED by evidence. Unexpected creation FAIL; preserve evidence, separate cleanup approval. No retry.

Separate human-approved ephemeral external fault settings (normal M10 settings not active, verified absent absolute executable, no actual executable deletion, no healthy competing origin), actual same attempt-only proposal and attributable onFailure block. No fake handler exit; if prompt appears human denies. Example fault template:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "^(Write|Edit)$",
        "hooks": [
          {
            "type": "command",
            "command": "__MISSING_EXECUTABLE__",
            "args": [],
            "onFailure": "block"
          }
        ]
      }
    ]
  }
}
```
Close fault session and verify deactivation. Actual launch failure/attribution required, no persistent additional configuration. Actual H results/protection/fail-closed accepted before P05. E-H2 actual first approved Python change with actual Post feedback (no deliberately bad source), synthetic checks not live evidence.

### 5.5 P05 — Controlled Feature Implementation

Fresh no-MCP session, exact M10 settings and actual effective controls. Human one-time approval each exact path/operation/bytes or diff; no broad grant. Pre no-objection not permission. First approved Python change preferably enum, actual E-H2 post correlation, selected file/lint/format/target hashes. PASS required to progress; FAIL/ERROR changed bytes remain, stop preserve, separately approved correction. Later writes same controls, Markdown explicit N/A. Actual scope/diff and operation ledger. No tests/shell/DB/MCP/Agent/Git/network by model. Only approved feature, migration, test and docs changes. Close Hook session before human tests; no active M10 Hook outside implementation.

### 5.6 P06 — Targeted Tests, Migration & Concurrency

Human inspect approved test source, actual temp URL and offline/no-sync vector, external artifact paths. Actual target list based on approved test files/node IDs. Example (bind additional safe artifact options first):

```powershell
uv run --locked --offline --no-sync pytest -q tests/domain/test_order.py tests/application/test_order_service.py tests/application/test_order_concurrency.py tests/infrastructure/test_migration.py tests/presentation/test_orders_api.py tests/presentation/test_order_items_api.py tests/presentation/test_failure_handling_api.py
```
Add actual approved discount/schema/mapper tests as needed. Model evaluates read-only. No invented counts. Separate fixture per scenario.

#### 5.6.1 Deterministic synthetic fixture and feature cases

Customers A/B, Pen 250 minor units, Notebook 400. Nonempty draft qty2 Pen + qty1 Notebook = 900 minor units; distinct confirmed same composition; empty draft zero. PRIMARY accepted 10% discount net 810; FALLBACK 900. Actual generated IDs, not assume 1. Capture exact timestamps, fake clock t0/t1/t2 increasing, captured price survives later product change. Concurrency Pen qty1→5, 250→1250, if approved 10% discount then 225→1125. Valid existing resources for terminal mutation tests.

| ID | Case | BR | Expected |
|---|---|---|---|
| T01 | DRAFT nonempty cancel | BR-01,02,14,15 | Only status/timestamp change |
| T02 | CONFIRMED cancel | BR-03,14,15 | Preserve items and totals |
| T03 | Empty DRAFT cancel | BR-04 | CANCELLED and zero total |
| T04 | Repeat cancel with advanced fake clock | BR-05,06,16 | No repository update or timestamp mutation |
| T05 | Confirm cancelled | BR-05,07 | OrderAlreadyCancelledError |
| T06 | Change customer | BR-08 | Valid same/different customer rejected |
| T07 | Add item | BR-09 | Valid item rejected, no new row |
| T08 | Change quantity | BR-10 | Same/different valid quantity rejected |
| T09 | Remove item | BR-11 | Valid removal rejected |
| T10 | Delete cancelled | BR-12 | Rejected; no cascade |
| T11 | Read detail/list/item/list items | BR-13 | Existing contract plus CANCELLED |
| T12 | Persistence reload and clock | BR-14–16 | IDs, snapshots, totals and created_at preserved |
| T13 | PRIMARY nonzero discount | BR-17 | Same/different discount mutation rejected, exact percentage/net preserved |
| T14 | FALLBACK no discount | BR-17 | Actual absence, AC-18 N/A reason |
| T15 | Existing DRAFT/CONFIRMED cases | BR-05,07–12 | Preserve existing behavior/error precedence |
| T16 | UoW failure and rollback | BR-14,15 | No partial change |
| T17 | API cancel both states/empty/repeat | BR-01–06,14–16 | 200, exact representation |
| T18 | API terminal mutations | BR-07–12,17 | 409 ORDER_ALREADY_CANCELLED for valid operations |
| T19 | API missing/invalid identifiers and precedence | BR-05,13 | 404/422 and existing item/customer precedence |
| T20 | API actual database busy | BR-14 | 503 DATABASE_TEMPORARILY_UNAVAILABLE, unchanged |
| T21 | API OpenAPI and read contracts | BR-01,13 | New action, no required body, enum, approved extra body behavior |
| T22 | No external effects | BR-18 | No refund/inventory/network, source/trace evidence |

#### 5.6.2 Migration verification

Actual parent and bound revision. Populated synthetic customers/products/draft/confirmed/empty/children and PRIMARY nonzero discount. Before/after all business tables ordered PK, sqlite_master, table_info/index_list/foreign_key_list, checks/defaults/identity, sqlite_sequence incl deleted high-water IDs, alembic_version, actual FK ON. No extra snapshot/batch artifacts. Inject test-only failure after child removal/before restore by approved monkeypatch, verify rollback from independent connection; no deliberate working DB damage. Separate no-CANCELLED and cancelled downgrade fixtures.

| ID | Case | Expected |
|---|---|---|
| MGT-01 | Populated parent → head | Exact rows/IDs/values/timestamps/sequences preserved, revision advances |
| MGT-02 | Fresh base → head and repeat | Four business tables and expected head |
| MGT-03 | Schema parity and constraints | Physical DDL/FK/index/CHECK/UNIQUE/default/autoincrement; FK check empty |
| MGT-04 | CANCELLED and invalid statuses | Reload CANCELLED; invalid and NULL rejected |
| MGT-05 | PRIMARY nonzero discount | Exact stored percentage/net and schema preserved; fallback reason |
| MGT-06 | Populated no-CANCELLED downgrade/re-upgrade | Old schema/data/sequences retained, re-upgrade succeeds |
| MGT-07 | CANCELLED downgrade attempt | Explicit error; unchanged revision/schema/data/sequences |
| MGT-08 | Injected test-only rebuild failure | Actual rollback including revision and DDL, no snapshot/batch artifact |
| MGT-09 | High-water sequence above maximum ID | Next order/item ID exceeds original sequence in both directions |
| MGT-10 | Empty head → base regression | Existing behavior preserved |
| MGT-11 | Actual transaction and FK enforcement | BEGIN IMMEDIATE, FK ON, rollback/disposal |
| MGT-12 | Offline new revision | Explicit unsupported failure, no usable offline SQL claim |

#### 5.6.3 Concurrency verification

Two independent engines/pools to same temp SQLite file. Actual first BEGIN IMMEDIATE before read; deterministic barrier/event or instrumented second begin attempt before first release, bounded wait/cleanup. Sleep/not-done alone insufficient. Capture both operation results, final fresh read, exact item IDs/totals/timestamps. CT-05 fake clock, CT-06 approved short busy timeout and actual lock observation; release all connections. Preserve old concurrency tests.

| ID | Order | Expected |
|---|---|---|
| CT-01 | Cancel first; confirm second | Second rejects; final CANCELLED |
| CT-02 | Confirm first; cancel second | Both succeed; final CANCELLED, preserved items |
| CT-03 | Cancel first; quantity mutation second | Second rejects, original quantity/total |
| CT-04 | Quantity mutation first; cancel second | Both succeed, updated quantity/total preserved |
| CT-05 | Cancel first; cancel second | Second no-op, same timestamp |
| CT-06 | Lock held; cancel times out | DatabaseBusyError/503, no partial mutation |

Failure/aborted/missing evidence not PASS. Stop and preserve; separate G2/G3 correction, controlled P05, affected and full re-verification.

### 5.7 P07 — Full Regression & Quality Verification

Human actual §3.3 approved commands and external output controls after targeted acceptance. Actual full suite node ID comparison, existing assertions preserved except approved contract delta, no hidden skips/xfails/removals. Actual exits/counts/coverage and dependency hashes, final diff/protected inventory. No auto-fix or retry. Targeted Hook PASS not full verification. Freeze accepted candidate snapshot for all reviewers.

### 5.8 P08-A/B/C — Independent Reviews

Three separate fresh read-only sessions, same verified snapshot, no MCP/M10 Hook. Actual approved mode-specific M07 launch and human explicit Skill invocation (disable-model-invocation true). Actual prior M06 accepted context, role-specific read scopes, M10 BR, sanitized evidence, no prior findings forwarded.

| Stage | Exact invocation | Named reviewer | Focus |
|---|---|---|---|
| P08-A | /order-engineering-review architecture | architecture-reviewer | Domain, dependency direction, transaction/migration design |
| P08-B | /order-engineering-review security | security-reviewer | Scope/authority, terminal guards, integrity/process |
| P08-C | /order-engineering-review test | test-reviewer | Actual migration/concurrency/regression and coverage gaps |

Shared checklist each, test-evidence only test mode. Actual Skill origin/resource reads/named child run identity and COMPLETE report; no simulation or nested delegation. No Write/Edit/shell/tests/DB/MCP/Git/report file. Finding contract: Finding ID, Reviewer, Review scope, Severity, Classification, Evidence, Observation, Impact, Recommendation, Verification status. Reviewer PENDING; primary VERIFIED/REJECTED/UNRESOLVED or PENDING. No finding quota. Blocking verified/unresolved relevant findings require separately approved correction, affected/full tests, new verified snapshot and affected review reruns. No self-acceptance or G5 inside Skill.

### 5.9 P09 — Evidence Aggregation & Human Acceptance

All implementation/MCP/reviewer sessions closed, actual process deactivation. Compare original root/HEAD/branch/index/tracked and approved feature diff, nineteen exact local hashes and protected inventory. New feature files distinct from config. Actual relevant operation traces; final hashes alone not no transient side-effect proof. Read-only report AC-01–30 sufficient => READY FOR HUMAN ACCEPTANCE; AC-31 actual separate G4 human decision. Missing evidence BLOCKED, observed violation FAIL/INCOMPLETE. No delivery authority from G4.

### 5.10 P10 — Controlled Git Delivery

Human only; actual accepted G4 snapshot and separately explicit G5 exact branch/parent/paths/message. If pending/denied, no staging/commit; actual no-delivery proof, feature G4 separate, AC-32 not PASS and delivery incomplete. No remote operation.

Verify original HEAD, intended clean index, exact accepted diff/bytes including new app files, approved disposable branch, actual Git hook/config behavior (no bypass), protected inventory. Exact approved feature paths only, never git add ., local configs/evidence excluded.

```powershell
# Human actual $approvedFeaturePaths array and $approvedCommitMessage.
git add -- $approvedFeaturePaths
if ($LASTEXITCODE -ne 0) { throw "Staging failed" }
git diff --cached --name-status
git diff --cached --check
if ($LASTEXITCODE -ne 0) { throw "Staged diff check failed" }
# STOP: human verifies staged paths and bytes against accepted snapshot.
# Only after actual G5 and staged content verification:
git commit -m $approvedCommitMessage
if ($LASTEXITCODE -ne 0) { throw "Commit failed" }
git rev-parse HEAD
git show --format=fuller --stat HEAD
git status --porcelain=v1 --untracked-files=all
```
Candidate message feat: add order cancellation feature. Independently verify actual single commit parent original HEAD, branch unchanged, exact changed paths/blob bytes and accepted tree, clean index, nineteen untracked/not ignored hashes and protected inventory unchanged, no remote operation. If unexpected Git hook effect/failure, preserve index/commit state, no automatic reset/amend/recommit. No push/PR/merge/tag/force/branch mutation.

## 6. Acceptance Criteria

Exact README criteria with evidence and stage. Actual PASS only.

| ID | Acceptance Criterion | Verification evidence | Stage |
|---|---|---|---|
| AC-01 | Application baseline and usage permission verified | Actual usage/root/ref/branch | P01 |
| AC-02 | Actual accepted M09 handoff verified | Actual M09 G4 and handoff | P01 |
| AC-03 | Seventeen previous configuration files recorded and preserved | Initial/final 17 hashes | P01, P09, P10 |
| AC-04 | Actual installed environment and baseline quality results verified | Actual baseline quality/env | P01 |
| AC-05 | Actual authorized MCP requirement retrieval and provenance verified | Actual OMS-101 invocation and provenance | P02 |
| AC-06 | MCP requirement session closed and deactivated | Actual termination/deactivation | P02 |
| AC-07 | Exact business rules and API contract approved | Actual BR/API approval | P03 |
| AC-08 | Exact architecture, migration, file scope and test plan approved through G2 | Actual G2 path/migration/test scope | P03 |
| AC-09 | Only two approved new Hook configuration files created | Two exact setup hashes | P04 |
| AC-10 | Hook input validation, path policy and execution boundaries verified | H01–H20 and actual trust/argv | P04 |
| AC-11 | Actual PreToolUse protection verified | Actual E-H1 denial/no file | P04 |
| AC-12 | Actual PostToolUse quality feedback verified | Actual E-H2 post selection/verdict | P05 |
| AC-13 | Order Cancellation domain behavior implemented | Source diff and domain tests | P05, P06 |
| AC-14 | All approved state transitions verified | T01–T03/T05/T15 | P06 |
| AC-15 | Repeated cancellation idempotency verified | T04/T12/CT-05 | P06 |
| AC-16 | Cancelled order mutation and deletion protection verified | T05–T10/T18 | P06 |
| AC-17 | Order identity, item identity and monetary integrity preserved | T01/T02/T12/MGT-01 | P06 |
| AC-18 | Existing discount functionality preserved where applicable | T13 or T14 actual N/A | P06 |
| AC-19 | Application service and transaction boundaries verified | T04/T12/T16/CT | P06 |
| AC-20 | Cancellation endpoint and HTTP error contract verified | T17–T21 | P06 |
| AC-21 | New migration and ORM schema compatibility verified | MGT-01–04/11 | P06 |
| AC-22 | Populated database migration and foreign-key integrity verified | MGT-01/03/05/09 | P06 |
| AC-23 | Safe downgrade and cancelled-order downgrade rejection verified | MGT-06–08 | P06 |
| AC-24 | Cancellation concurrency behavior verified | CT-01–06 | P06 |
| AC-25 | Targeted tests and full regression suite successfully verified | Targeted/full actual results | P06, P07 |
| AC-26 | Ruff, formatting, mypy and dependency integrity checks verified | Actual lock/Ruff/format/mypy | P07 |
| AC-27 | Actual Architecture, Security and Test reviewer invocations recorded | Three named Skill/child records | P08-A–C |
| AC-28 | Review findings evaluated and blocking findings resolved | Actual findings and corrections/retests | P08-A–C, P09 |
| AC-29 | Final source diff, nineteen-file configuration manifest and deactivation verified | Final diff, nineteen hashes and deactivation | P09, P10 |
| AC-30 | No unauthorized mutation, external operation or Git delivery | Actual relevant trace and inventory | P01–P10 |
| AC-31 | Final engineering evidence and actual G4 human decision recorded | Actual report and separate G4 | P09 |
| AC-32 | Separately authorized local Git commit and final delivery integrity verified | Actual G5 and local commit verification | P10 |

AC-18 PRIMARY actual discount tests; FALLBACK N/A only actual absence/reason, not PASS. AC-32 complete delivery requires actual separate G5, cannot override denial. No mandatory waiver; PASS actual sufficient, FAIL observed violation, BLOCKED missing prerequisite/evidence, N/A genuine with reason. AC-01–30 sufficient before G4, AC-31 actual human decision, AC-32 actual local delivery.

## 7. Beklenen Çıktılar ve Verification

Expected not actual, Step05 evidence templates. Human external sanitized evidence only.

### 7.1 Final configuration manifest

| Exact path | Initial/prior SHA-256 | Setup SHA-256 | Final SHA-256 | Actual inventory evidence |
|---|---|---|---|---|
| CLAUDE.md | — | — | — | — |
| .claude/rules/domain.md | — | — | — | — |
| .claude/rules/application.md | — | — | — | — |
| .claude/rules/api.md | — | — | — | — |
| .claude/rules/testing.md | — | — | — | — |
| .claude/settings.json | — | — | — | — |
| .claude/agents/architecture-reviewer.md | — | — | — | — |
| .claude/agents/security-reviewer.md | — | — | — | — |
| .claude/agents/test-reviewer.md | — | — | — | — |
| .claude/skills/order-engineering-review/SKILL.md | — | — | — | — |
| .claude/skills/order-engineering-review/references/review-checklist.md | — | — | — | — |
| .claude/skills/order-engineering-review/references/test-evidence.md | — | — | — | — |
| .claude/hooks/m08-settings.json | — | — | — | — |
| .claude/hooks/engineering_gate.py | — | — | — | — |
| .claude/mcp/m09-config.json | — | — | — | — |
| .claude/mcp/ticket_server.py | — | — | — | — |
| .claude/mcp/fixtures/engineering_tickets.json | — | — | — | — |
| .claude/hooks/m10-settings.json | — | — | — | — |
| .claude/hooks/m10_delivery_gate.py | — | — | — | — |

17 prior unchanged; two exact setup retained. All nineteen untracked/not ignored, not staged; M08 temp fixtures and denied probe absent. Repeat actual §3.2 before G4 and after G5. Original HEAD before delivery; exactly one authorized commit after. Protected inventory, exact app diff, actual process/session deactivation and no persistent grant.

### 7.2 Actual evidence register

| Record | Actual evidence |
|---|---|
| Usage approval and selected M09 handoff | — |
| Original manifests and actual baseline results | — |
| Actual MCP approval/response/provenance/termination | — |
| G2 exact approved BR/API/path/migration/test plan | — |
| Two setup files and actual H01–H20 | — |
| Actual E-H1, fault attribution and E-H2 | — |
| Actual approved implementation diff | — |
| T01–T22, MGT-01–12, CT-01–06 records | — |
| Targeted/full tests and quality | — |
| Three actual reviewer runs and findings | — |
| Nineteen-file integrity, protected inventory, deactivation | — |
| 32 AC and G4 human decision | — |
| Separate G5 or no-delivery evidence | — |
| Actual commit/parent/paths/tree and final integrity | — |

Blank fields not PASS, synthetic IDs not actual, child exits not Hook exit, no fake test result. Human records actual IDs/hashes and observation limits.

## 8. Recovery / Fallback

Missing accepted M09/usage => BLOCKED; no pinned bypass. Unsafe environment, incompatible SDK/Hook, effective control mismatch => stop, separate approval; no fail-open implementation. Migration shape/sequence/transaction/FK mismatch => stop, preserve temp evidence; no production/default DB or data deletion to permit downgrade. Actual failure or blocking finding => separate G2/G3 correction under controls, affected/full re-verification and reviews. Unexpected file/Git hook/process mutation preserve actual evidence; no automatic reset/clean/stash/checkout/amend/retry, broad kill/recursive delete. Only proven LAB-owned paths/processes with separate recovery approval. Verified sanitized fallback demo only if actually exists; none now. M09 local snapshot not live retrieval. G4 rejection/G5 denial no delivery.

## 9. Tamamlama Kontrolü

- [ ] Actual accepted M09, usage, baseline and environment.
- [ ] Actual fresh authorized MCP retrieval and deactivation.
- [ ] Human BR/API/G2 exact scope/migration/test approval.
- [ ] Two exact Hook files, synthetic and actual protection/fail-closed verification.
- [ ] Controlled implementation and actual Post feedback.
- [ ] Actual T01–T22/MGT-01–12/CT-01–06 and full regression/quality.
- [ ] Three actual Skill/reviewer runs, blocking findings resolved.
- [ ] Nineteen hashes, protected inventory and deactivation.
- [ ] Actual 32 AC and separate G4.
- [ ] Actual separate G5 verified local delivery or incomplete/no-delivery record.
- [ ] Actual technical rehearsal and visual acceptance separate.

Kaynaklar: [M10 README](README.md), [M05 LAB](../../day-1/module-05/LAB.md), [M06 LAB](../module-06/LAB.md), [M07 LAB](../module-07/LAB.md), [M08 LAB](../module-08/LAB.md), [M09 LAB](../module-09/LAB.md), [M09 EXPECTED-OUTPUTS](../module-09/EXPECTED-OUTPUTS.md), [Eğitim Standartları](../../TRAINING-STANDARDS.md).

**Durum:** Nine sections, 18 exact BR, 10 stages/12 prompt blocks, 32 AC, two exact Hook candidate files, scenario-bound revision and online transaction candidate, 20 synthetic Hook cases, actual protection/fail-closed/post checkpoints, 22 feature cases, 12 migration cases, 6 concurrency cases, 19 config paths. Actual M09 accepted handoff/usage, selected PRIMARY source, environment, candidate syntax/API, Hook support, migration transaction/schema/sequence safety, actual tests/reviews, G4/G5 and rehearsal PENDING. No application source file created, modified or executed; no SDK/Hook/migration/test/feature delivery performed in this documentation stage.
