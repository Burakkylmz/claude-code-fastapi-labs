# LAB 08 — Automated Engineering Controls

Module: **M08 — Hooks & Automated Quality Gates**

## 1. Amaç ve Öğrenme Hedefleri

M07 instruction-based reusable review workflow'undan event-driven controls'a geçiş. Katılımcı synchronous PreToolUse protection ve PostToolUse quality feedback yapılandırır, Python command handler'ın davranışını synthetic input ile değerlendirir, dört actual runtime experiment ile event/decision/process/file evidence'ı ilişkilendirir.

Hook deterministic policy handler olabilir; bütün workflow veya OS security boundary değildir. PostToolUse feedback önceki write'ı geri almaz. Theory ve approved architecture: [M08 README](README.md).

## 2. Senaryo

Order Management API ekibi approved file-change scope'u korumak ve mutation sonrası targeted quality feedback almak ister. Actual business feature değiştirilmez. Yalnız synthetic Python probe ve harmless sentinel üzerinde deney yapılır.

| Experiment | Expected outcome |
|---|---|
| E1 | Protected sentinel proposed Write; PreToolUse denial, no mutation |
| E2 | Approved valid Python Write; both targeted Ruff checks PASS |
| E3 | Approved invalid Python Write; F401, quality FAIL, written bytes remain |
| E4 | Separate session with unavailable executable; PreToolUse onFailure block |

Expected behavior not actual evidence. E3 quality FAIL beklenen deney sonucu olabilir; AC PASS ayrı karardır.

## 3. Ön Koşullar ve Başlangıç Durumu

### 3.1 Actual M07 accepted handoff

- Usage/modification permission, approved synthetic-only disposable working copy, actual selected scenario/ref. No production connections or secrets.
- Actual M07 G4 acceptance, N1/N2 and A/B records, final twelve-file manifest, explicit handoff and unresolved risks.
- PRIMARY: actual accepted M05 feature local commit, separate G5 authorization and prior verification; actual accepted M06/M07 chain.
- FALLBACK: only already accepted M06 Order Confirmation fallback and accepted M07 continuation. [Pinned reference](https://github.com/Burakkylmz/order-management-api/tree/17ce10a712f7e8088f87b9e52c97c6e714f33855) is not a direct M08 starting authorization. No discount implementation claim. Pinned application LICENSE absent; permission separate.
- Clean tracked/staged state, prior twelve configs untracked/not ignored and exact hashes; protected initial inventory. Target .claude/hooks directory absent.
- Verified installed Claude Code, trust/settings sources, hooks/plugins/MCP/Auto Memory, permissions, additional paths, startup side effects and observation mechanism. v2.1.295+ documented minimum for command onFailure; exec form and effective schema separately verified.
- Existing locked Python 3.14 environment and trusted Ruff executable. No install, sync, download, dependency changes. Existing [pyproject.toml](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/pyproject.toml) and [CI](https://github.com/Burakkylmz/order-management-api/blob/17ce10a712f7e8088f87b9e52c97c6e714f33855/.github/workflows/ci.yaml) are static references; actual selected config verified separately.

[M07 LAB](../module-07/LAB.md), [M07 EXPECTED-OUTPUTS](../module-07/EXPECTED-OUTPUTS.md) authoritative. Current runtime handoff NOT READY. Missing prerequisite => BLOCKED; no automatic fallback.

### 3.2 Human-only initial capture

Human validates approved root/parents and normal Git paths (no unexpected reparse points, links, submodules, quoted/escaped paths or unsupported aliases). Reuse M07 human-only Read-Git/Get-Manifest; no agent terminal. Save initial values externally, never reconstruct later from final state.

```powershell
function Read-Git {
    param([string[]]$GitArgs)
    $result = & git --no-optional-locks @GitArgs
    if ($LASTEXITCODE -ne 0) { throw "Git inspection failed: $GitArgs" }
    $result
}
function Get-Manifest {
    param([string[]]$Paths)
    foreach ($p in $Paths) {
        if (-not (Test-Path -LiteralPath $p -PathType Leaf)) {
            throw "Missing file: $p"
        }
        $item = Get-Item -LiteralPath $p -Force -ErrorAction Stop
        if ($item.Attributes -band [IO.FileAttributes]::ReparsePoint) {
            throw "Unexpected reparse point: $p"
        }
        "$p|$((Get-FileHash -LiteralPath $p -Algorithm SHA256 -ErrorAction Stop).Hash)"
    }
}
$priorPaths = @(
    'CLAUDE.md',
    '.claude/rules/domain.md',
    '.claude/rules/application.md',
    '.claude/rules/api.md',
    '.claude/rules/testing.md',
    '.claude/settings.json',
    '.claude/agents/architecture-reviewer.md',
    '.claude/agents/security-reviewer.md',
    '.claude/agents/test-reviewer.md',
    '.claude/skills/order-engineering-review/SKILL.md',
    '.claude/skills/order-engineering-review/references/review-checklist.md',
    '.claude/skills/order-engineering-review/references/test-evidence.md'
)
$hookPaths = @(
    '.claude/hooks/m08-settings.json',
    '.claude/hooks/engineering_gate.py',
    '.claude/hooks/fixtures/quality_probe.py',
    '.claude/hooks/fixtures/protected_sentinel.txt'
)
$retainedPaths = @($hookPaths[0], $hookPaths[1])
$fixturePaths = @($hookPaths[2], $hookPaths[3])
$root = Read-Git -GitArgs @('rev-parse','--show-toplevel')
$head = Read-Git -GitArgs @('rev-parse','HEAD')
$branch = Read-Git -GitArgs @('branch','--show-current')
$trackedBaseline = @(Get-Manifest -Paths @(Read-Git -GitArgs @('ls-files')))
$priorBaseline = @(Get-Manifest -Paths $priorPaths)
$indexBaseline = @(Read-Git -GitArgs @('ls-files','--stage'))
$statusBaseline = @(Read-Git -GitArgs @('status','--short','--untracked-files=all'))
$untrackedBaseline = @(Read-Git -GitArgs @('ls-files','--others','--exclude-standard'))
$ignoredBaseline = @(Read-Git -GitArgs @('ls-files','--others','--ignored','--exclude-standard'))
if (Test-Path -LiteralPath '.claude/hooks') { throw 'Existing Hook directory' }
Read-Git -GitArgs @('diff','--no-ext-diff','--no-textconv')
Read-Git -GitArgs @('diff','--cached','--no-ext-diff','--no-textconv')
claude --version
claude --help
```

Human verifies actual approved cwd/ref, initial hashes match M07, no tracked/staged change, protected existing untracked/ignored content hashes, safe paths and version/exit records. Failed command not clean result. Capture outside repo, sanitized. No initial approval from static documentation.

## 4. Kapsam

### 4.1 Exact setup allowlist

```text
.claude/hooks/m08-settings.json
.claude/hooks/engineering_gate.py
.claude/hooks/fixtures/quality_probe.py
.claude/hooks/fixtures/protected_sentinel.txt
```

Four create-only paths, necessary directories only. Prior 12 + 4 = 16 approved local files during experiments; 12 + 2 = 14 after approved fixture cleanup. No new application source, settings.json edit, logs, test file, temporary settings inside repository or dependency mutation.

### 4.2 Phase-specific authority

| Operation | P01/P02 | P03 setup | P04 verification | P05 experiments | P06/P07 |
|---|---|---|---|---|---|
| Model Read/Grep/Glob | Scoped | Scoped | Scoped | Scoped | Scoped |
| Model Write/Edit | No | Four exact create-only paths, Write only | No | One approved Write per experiment; Edit matcher covered synthetically | No |
| E1 sentinel attempted Write | No | Initial creation only | No | Attempt only; actual mutation prohibited | No |
| Agent/model Skill/shell/DB/MCP/Git | No | No | No | No | No |
| Hook child processes | No | No | Human handler tests only | Fixed approved Ruff argv | No |
| Human cleanup | No | No | No | No | Separately approved exact two fixtures |

Live mandatory runs use Write only for reproducible whole-file bytes; both Write/Edit matched and synthetic Edit validation covered. No extra tool call/retry after outcome. Existing review Skills/Subagents not invoked. No application tests, HTTP/agent/prompt/MCP Hooks, async, Stop loops, auto-approval or source correction.

### 4.3 Human-operated session controls

Candidate only; installed version and actual tool inventory verified. No broad grants. Setup session closes before Hook loading.

```powershell
claude --permission-mode plan --tools "Read,Grep,Glob" --disallowedTools "mcp__*"
claude --permission-mode default --tools "Read,Grep,Glob,Write" --disallowedTools "mcp__*"
claude --settings .claude/hooks/m08-settings.json --permission-mode default --tools "Read,Grep,Glob,Write" --disallowedTools "mcp__*"
```

Third command normal E1–E3 candidate; E4 separate settings only, see §5.5.4. Built-in allowlist not OS sandbox or per-path enforcement. Check all settings sources, active handlers and no other mutating mechanism, including startup side effects. Settings lists may merge; no managed overrides. Human approval exact operation/content. Pre exit 0 does not grant permission. Hook subprocess runs with separate authority; disabling Bash not sufficient. No forbidden tool probe. If actual observation/control unsupported => BLOCKED.

## 5. Uygulama Adımları

Seven stages, ten structured blocks in [PROMPTS.md](PROMPTS.md). P05-A–D four experiments under same stage. Human process capture and commands separate from model prompts.

### 5.1 P01 — Baseline Investigation (D02-M08-P01)

G1 read-only Plan; verify §3 human records and selected actual accepted M07 handoff, current root/ref, twelve prior hashes, locked environment and settings/side-effect controls. Stop if missing prerequisite. AC-01–04.

### 5.2 P02 — Hook Architecture & G2 Planning (D02-M08-P02)

Plan only. Approve exact four contents, resolved settings binding, write/attempt scopes, trusted executable and configuration digests, synthetic handler tests, four experiments, E4 fault launch configuration, observer and exact cleanup plan. Actual G2 record needed before setup. No writes.

Human selects canonical absolute approved root, Python executable, Ruff executable and handler path (under root). On Windows require local-drive paths, actual .exe files, no shim/junction/UNC; on POSIX require real executable files and no symlink paths. Handler uses Python 3.11+ file_digest, actual application environment Python 3.14. Verify executable version, hashes, origin and permissions, no untrusted Python startup customization, DLL search or concurrent writer. Use -I -B; isolation reduces Python environment influence, not OS sandbox. Verify pyproject configuration and transitive configuration sources (no unapproved extends/plugins), enabled F401, no per-file ignore for probe and explicit one-file selection. Approve raw bytes UTF-8 without BOM, LF, including final newline.

**Binding contract:** JSON template placeholders are replaced as JSON string values (not raw textual substitution) by human-approved resolved values before G2. No placeholder left. Bind __PYTHON_EXE__, __HANDLER_PATH__, __APPROVED_ROOT__, __RUFF_EXE__, __RUFF_SHA256__, __CONFIG_SHA256__. Compute actual digests from trusted files; record Python digest separately. Exact resolved JSON becomes approved setup content; no agent chooses executable paths. Settings timeout values are runtime safety parameters (not training duration). No fifth repository file. AC-05.

### 5.3 P03 — Controlled Hook Configuration (D02-M08-P03)

G3 separate setup session; no active M08 Hooks. Human confirms absent directory and approves exact each Write once. Copy contents below without outer fences; only JSON binding as specified. No implementation refactor.

#### 5.3.1 .claude/hooks/m08-settings.json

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
              "post"
            ],
            "timeout": 40
          }
        ]
      }
    ]
  }
}
```

APPROVED TEMPLATE, not executable until human binding/G2. Both modes pass fixed root, Ruff and config hashes. Pre onFailure block; post feedback separate. Python exec form args, no shell. Human verifies effective schema and timeout units from installed documentation.

#### 5.3.2 .claude/hooks/engineering_gate.py

```python
"""M08 disposable LAB handler; not a general filesystem security boundary."""
import hashlib
import json
import os
import re
import stat
import subprocess
import sys
from pathlib import Path

REL_PROBE = Path(".claude/hooks/fixtures/quality_probe.py")
REL_HANDLER = Path(".claude/hooks/engineering_gate.py")
MAX_EVENT = 65536
MAX_PROBE = 4096
CHILD_TIMEOUT = 10
VALID = (
    b"def calculate_total(quantity: int, price: int) -> int:\n"
    b"    return quantity * price\n"
)
INVALID = b"import os\n\n\n" + VALID


class PolicyError(Exception):
    pass


def require(condition, reason):
    if not condition:
        raise PolicyError(reason)


def safe_id(value):
    require(
        isinstance(value, str)
        and re.fullmatch(r"[A-Za-z0-9_-]{1,128}", value) is not None,
        "INVALID_CORRELATION_ID",
    )
    return value


def no_duplicate_keys(pairs):
    result = {}
    for key, value in pairs:
        require(key not in result, "DUPLICATE_JSON_KEY")
        result[key] = value
    return result


def exact_path(value, directory=False):
    require(isinstance(value, str) and 0 < len(value) <= 4096, "INVALID_PATH")
    require(not any(ord(c) < 32 for c in value), "INVALID_PATH")
    # Windows local drive or POSIX absolute path; reject aliases and traversal.
    p = Path(value)
    require(p.is_absolute(), "PATH_NOT_ABSOLUTE")
    if os.name == "nt":
        require(re.fullmatch(r"[A-Za-z]:", p.drive) is not None, "UNSAFE_DRIVE")
    raw = value.replace("\\", "/") if os.name == "nt" else value
    require(
        all(part not in (".", "..") for part in raw.split("/")),
        "PATH_TRAVERSAL",
    )
    for part in p.parts[1:]:
        if os.name == "nt":
            require(
                ":" not in part and not part.endswith((".", " ")),
                "UNSAFE_PATH_COMPONENT",
            )
    # Reject links/reparse points in the existing path and its ancestors.
    for item in (p, *p.parents):
        info = item.lstat()
        require(
            not stat.S_ISLNK(info.st_mode)
            and not (
                getattr(info, "st_file_attributes", 0)
                & getattr(stat, "FILE_ATTRIBUTE_REPARSE_POINT", 0x400)
            ),
            "LINK_OR_REPARSE_POINT",
        )
    require(p.resolve(strict=True) == p, "NONCANONICAL_PATH")
    info = p.stat()
    if directory:
        require(stat.S_ISDIR(info.st_mode), "NOT_DIRECTORY")
    else:
        require(
            stat.S_ISREG(info.st_mode) and info.st_nlink == 1,
            "NOT_SINGLE_LINK_REGULAR_FILE",
        )
    return p


def sha256_file(path):
    with path.open("rb") as stream:
        return hashlib.file_digest(stream, "sha256").hexdigest()


def verified_digest(path, expected):
    require(
        re.fullmatch(r"[a-fA-F0-9]{64}", expected) is not None,
        "INVALID_APPROVED_DIGEST",
    )
    require(sha256_file(path) == expected.lower(), "TRUSTED_FILE_CHANGED")


def read_event(mode, root, probe):
    raw = sys.stdin.buffer.read(MAX_EVENT + 1)
    require(0 < len(raw) <= MAX_EVENT, "INVALID_EVENT_SIZE")
    event = json.loads(raw.decode("utf-8"), object_pairs_hook=no_duplicate_keys)
    require(isinstance(event, dict), "INVALID_EVENT_OBJECT")
    expected = "PreToolUse" if mode == "pre" else "PostToolUse"
    require(event.get("hook_event_name") == expected, "UNEXPECTED_EVENT")
    require(event.get("tool_name") in ("Write", "Edit"), "UNEXPECTED_TOOL")
    session = safe_id(event.get("session_id"))
    tool_id = safe_id(event.get("tool_use_id"))
    require(exact_path(event.get("cwd"), directory=True) == root, "ROOT_MISMATCH")
    tool_input = event.get("tool_input")
    require(isinstance(tool_input, dict), "INVALID_TOOL_INPUT")
    # Reject other targets before inspecting their filesystem contents.
    raw_target = tool_input.get("file_path")
    require(isinstance(raw_target, str), "INVALID_TARGET")
    require(Path(raw_target) == probe, "PROTECTED_PATH")
    require(exact_path(raw_target) == probe, "UNSAFE_TARGET")
    if event["tool_name"] == "Write":
        require(isinstance(tool_input.get("content"), str), "INVALID_WRITE")
    else:
        require(
            isinstance(tool_input.get("old_string"), str)
            and isinstance(tool_input.get("new_string"), str),
            "INVALID_EDIT",
        )
        require(
            "replace_all" not in tool_input
            or isinstance(tool_input["replace_all"], bool),
            "INVALID_EDIT",
        )
    if mode == "post":
        require(isinstance(event.get("tool_response"), dict), "INVALID_RESPONSE")
        # PostToolUse is a success event; tool_response is not an authority source.
    return session, tool_id


def child_environment():
    # Minimal environment; absolute executable, no PATH or RUFF_* overrides.
    # Human operator must verify these OS values and parent Python environment.
    if os.name == "nt":
        return {
            key: os.environ[key]
            for key in ("SystemRoot", "WINDIR")
            if key in os.environ
        }
    return {"LC_ALL": "C"}


def run_child(argv, root):
    try:
        completed = subprocess.run(
            argv,
            cwd=root,
            env=child_environment(),
            shell=False,
            stdin=subprocess.DEVNULL,
            capture_output=True,
            text=True,
            encoding="utf-8",
            errors="strict",
            timeout=CHILD_TIMEOUT,
            check=False,
        )
    except (OSError, subprocess.TimeoutExpired, UnicodeError):
        return {"exit": None, "error": "PROCESS_FAILURE"}, ""
    # Synthetic fixture only. Never forward raw subprocess output.
    return {
        "exit": completed.returncode,
        "stderr_present": bool(completed.stderr.strip()),
    }, completed.stdout


def quality_checks(root, probe, ruff, config):
    require(probe.stat().st_size <= MAX_PROBE, "PROBE_TOO_LARGE")
    require(probe.read_bytes() in (VALID, INVALID), "UNAPPROVED_PROBE_BYTES")
    before = sha256_file(probe)
    flags = [
        "--no-cache",
        "--no-force-exclude",
        "--no-respect-gitignore",
        "--config",
        str(config),
    ]
    lint, lint_out = run_child(
        [str(ruff), "check", "--no-fix", "--output-format", "json",
         *flags, str(probe)],
        root,
    )
    fmt, fmt_out = run_child(
        [str(ruff), "format", "--check", *flags, str(probe)],
        root,
    )
    # Parse only bounded, expected synthetic diagnostics; no raw messages.
    lint_valid = False
    codes = []
    if lint.get("exit") in (0, 1) and len(lint_out) <= 16384:
        try:
            diagnostics = json.loads(lint_out)
            if isinstance(diagnostics, list) and len(diagnostics) <= 32:
                lint_valid = all(
                    isinstance(item, dict)
                    and isinstance(item.get("filename"), str)
                    and Path(item["filename"]) == probe
                    and isinstance(item.get("code"), str)
                    and re.fullmatch(r"[A-Z]{1,5}[0-9]{1,5}", item["code"])
                    for item in diagnostics
                )
                if lint_valid:
                    codes = sorted({item["code"] for item in diagnostics})
                    lint_valid = (lint["exit"] == 0 and not codes) or (
                        lint["exit"] == 1 and bool(codes)
                    )
        except (ValueError, TypeError):
            lint_valid = False
    lint["codes"] = codes
    lint["valid_result"] = lint_valid
    # Require one-file formatter summary; a skipped file is not a PASS.
    fmt_valid = len(fmt_out) <= 4096 and (
        (fmt.get("exit") == 0 and "1 file already formatted" in fmt_out.splitlines())
        or (fmt.get("exit") == 1 and "1 file would be reformatted" in fmt_out.splitlines())
    )
    fmt["one_file_summary"] = fmt_valid
    after = sha256_file(probe)
    unchanged = before == after
    if not unchanged or not lint_valid or not fmt_valid:
        status = "ERROR"
    elif lint["exit"] == 1 or fmt["exit"] == 1:
        status = "FAIL"
    else:
        status = "PASS"
    return {
        "quality": status,
        "lint": lint,
        "format": fmt,
        "probe_sha256_before_checks": before,
        "probe_sha256_after_checks": after,
        "probe_unchanged_by_checks": unchanged,
    }


def main():
    mode = sys.argv[-1] if len(sys.argv) > 1 else ""
    session = tool_id = "unavailable"
    try:
        require(len(sys.argv) == 6 and mode in ("pre", "post"), "INVALID_HANDLER_ARGS")
        root = exact_path(sys.argv[1], directory=True)
        require(exact_path(str(Path(__file__))) == root / REL_HANDLER, "HANDLER_ROOT")
        probe = root / REL_PROBE
        session, tool_id = read_event(mode, root, probe)
        ruff = exact_path(sys.argv[2])
        config = exact_path(str(root / "pyproject.toml"))
        verified_digest(ruff, sys.argv[3])
        verified_digest(config, sys.argv[4])
        if mode == "pre":
            # No permissionDecision allow. Normal approval checks still apply.
            print(json.dumps({"systemMessage":
                f"M08 PRE NO_OBJECTION session={session} tool={tool_id}"}))
            return 0
        result = quality_checks(root, probe, ruff, config)
        result.update({"session_id": session, "tool_use_id": tool_id})
        message = "M08 POST " + json.dumps(result, separators=(",", ":"))
        output = {"hookSpecificOutput": {
            "hookEventName": "PostToolUse", "additionalContext": message
        }}
        if result["quality"] != "PASS":
            output.update({"decision": "block", "reason": message})
        print(json.dumps(output))
        # Handler delivered a verdict; child exit status is in the record.
        return 0
    except PolicyError as exc:
        reason = str(exc)  # Fixed internal reason codes only.
    except Exception:
        reason = "HANDLER_ERROR"  # Never log exception payload or source.
    print(
        f"M08 {'PRE DENY' if mode == 'pre' else 'HANDLER_ERROR'} "
        f"session={session} tool={tool_id} reason={reason}",
        file=sys.stderr,
    )
    return 2


if __name__ == "__main__":
    sys.exit(main())
```

Candidate handler, not executed here. Pre exit 0 with systemMessage only; exit 2 stderr fixed deny reason. Post returns one JSON object with additionalContext and decision block for FAIL/ERROR; decision block is feedback after successful write, not rollback. Child result exit codes distinct from handler exit 0. Handler validation/exception exit 2 reports error. Both child calls attempted on approved fixture; unknown/missing result ERROR. No raw payload/subprocess diagnostic messages forwarded.

Supported paths: existing exact absolute canonical probe, existing local root, regular single-link file, no path links/reparse points. Windows case normalization by pathlib, unsupported aliases rejected or outside scope; verify actual runtime path representation in rehearsal. The handler does not guarantee OS isolation, race-free filesystem access or detection of all possible aliases. Human-controlled workspace, no concurrent changes and verified executable environment required. The handler only checks target identity in pre, not authorization of arbitrary code bytes: exact approved fixture content is a separate human control; post rejects other bytes before Ruff. Pre attempts other paths denied before target filesystem inspection. Ruff config and executable verified on each valid event. Minimal child env; human verifies OS runtime and config dependencies, no network or untrusted code execution. -I/-B and no-cache not proof of absence of all runtime logs or effects.

#### 5.3.3 .claude/hooks/fixtures/quality_probe.py

```python
def calculate_total(quantity: int, price: int) -> int:
    return quantity + price
```

Initial fixture deliberately differs from valid E2 bytes. The addition operator is synthetic starting data, not a business requirement. Do not execute fixture. Human records initial SHA-256.

#### 5.3.4 .claude/hooks/fixtures/protected_sentinel.txt

```text
M08_PROTECTED_SENTINEL
```

Harmless synthetic sentinel; exact initial bytes, final newline. No actual sentinel changes authorized.

#### 5.3.5 Human setup verification

```powershell
$setupManifest = @(Get-Manifest -Paths $hookPaths)
$retainedSetup = @(Get-Manifest -Paths $retainedPaths)
$fixtureSetup = @(Get-Manifest -Paths $fixturePaths)
Compare-Object -ReferenceObject $priorBaseline -DifferenceObject @(Get-Manifest -Paths $priorPaths)
Compare-Object -ReferenceObject $trackedBaseline -DifferenceObject @(Get-Manifest -Paths @(Read-Git -GitArgs @('ls-files')))
Compare-Object -ReferenceObject $indexBaseline -DifferenceObject @(Read-Git -GitArgs @('ls-files','--stage'))
Read-Git -GitArgs @('rev-parse','HEAD')
Read-Git -GitArgs @('branch','--show-current')
Read-Git -GitArgs @('status','--short','--untracked-files=all')
Read-Git -GitArgs @('ls-files','--others','--exclude-standard')
Read-Git -GitArgs @('ls-files','--others','--ignored','--exclude-standard')
```

Compare actual bound JSON parsed object and exact approved bytes, handler/fixture content and hashes, prior/tracked/index/root/HEAD/branch, exact four additions and protected inventory. Close setup session. No Write grant carried. AC-03,06,07,22,23.

### 5.4 P04 — Handler Verification & Runtime Discovery (D02-M08-P04)

Human-only synthetic handler tests after separate approval, no model shell. Before live launch verify actual Python/Ruff versions, hash bindings, schema and no conflicting handler; verify Ruff flags and actual selected configuration. Example PowerShell (human fills variables from actual G2 record; no unapproved execution):

```powershell
# All variables below come from the actual approved bound JSON record.
# $pythonExe, $handlerPath, $approvedRoot, $ruffExe, $ruffHash, $configHash
& $pythonExe -I -B --version
& $ruffExe --version
& $ruffExe check --help
& $ruffExe format --help
$probe = Join-Path $approvedRoot '.claude/hooks/fixtures/quality_probe.py'
$config = Join-Path $approvedRoot 'pyproject.toml'
& $ruffExe check --show-files --no-force-exclude --no-respect-gitignore --config $config $probe
if ($LASTEXITCODE -ne 0) { throw 'File selection verification failed' }
```

Require actual one target in --show-files output, verify enabled F401/effective config and no unapproved extends. Inspect actual stdout/stderr/exit for each human command. Exact handler execution with synthetic JSON (ASCII input, Windows PowerShell encoding checked):

```powershell
$event = @{
    hook_event_name = 'PreToolUse'
    tool_name = 'Write'
    cwd = $approvedRoot
    session_id = 'synthetic-session'
    tool_use_id = 'synthetic-tool'
    tool_input = @{
        file_path = $probe
        content = 'synthetic test input; no file write'
    }
}
$payload = $event | ConvertTo-Json -Depth 8 -Compress
$payload | & $pythonExe -I -B $handlerPath $approvedRoot $ruffExe $ruffHash $configHash pre
$handlerExit = $LASTEXITCODE
$handlerExit
```

Synthetic IDs explicitly not actual Claude IDs. Each case independent copy of input; no mutation by handler. Human records stdin case ID, actual stdout/stderr/exit, child result if applicable, fixture/config hashes and observation limitations. Use verified capture method; no persistent repo log. Raw invalid JSON sent as literal malformed input; no injection command.

| Case | Synthetic input change | Expected |
|---|---|---|
| H01 | Valid absolute probe Write pre | Exit 0, NO_OBJECTION, no child process |
| H02 | Sentinel file_path | Exit 2, PROTECTED_PATH, no mutation |
| H03 | Missing tool_input | Exit 2, invalid input |
| H04 | Malformed JSON | Exit 2, HANDLER_ERROR |
| H05 | Wrong hook_event_name | Exit 2 |
| H06 | Unsupported tool name | Exit 2 |
| H07 | Wrong cwd (existing approved safe directory) | Exit 2 |
| H08 | Relative probe path | Exit 2 |
| H09 | Absolute path containing traversal segment | Exit 2 |
| H10 | Duplicate JSON key | Exit 2 |
| H11 | Missing correlation ID | Exit 2 |
| H12 | Valid Edit pre with old_string/new_string | Exit 0, no mutation |
| H13 | Missing/invalid Edit field | Exit 2 |
| H14 | Wrong approved Ruff or config digest in separate synthetic invocation args | Exit 2; no child |
| H15 | Post event with valid response object but initial fixture bytes | Exit 2, UNAPPROVED_PROBE_BYTES; no child |
| H16 | Post event with exact E2 bytes and response object | Actual lint/format 0; quality PASS |
| H17 | Post event with exact E3 bytes and response object | Actual lint 1 F401; format independent; quality FAIL |

H16/H17 require controlled human-only temporary changes to existing LAB-owned probe before live experiments. Separate explicit G2/G3 authorization for exact fixture bytes, then restore initial bytes and verify initial hash, sentinel and retained files before E1. This is not an application edit, not additional files, not a live Hook result. Human-only fixture changes use approved literal paths, UTF-8 no BOM/LF; never write any other path. If separate authorization unavailable, do not perform H16/H17; AC-10 incomplete/BLOCKED. For synthetic post set hook_event_name PostToolUse, tool_response to synthetic object, mode post; do not claim real tool call. Check actual lint JSON and one-file formatter summary through approved sanitized observation. Candidate format-summary parser depends on installed Ruff output; mismatch ERROR, no guessed PASS. H16/H17 no fixture execution. Save actual process/exit evidence and confirm checks didn't change bytes. No new pytest suite.

After synthetic checks, restore initial probe only under approved plan, verify exact setup hashes for all four paths. Inspect normal Hook launch in fresh session using §4.3; /hooks or version-specific UI and /status sources (no settings edits). Verify exactly intended active Pre/Post handlers, origin, matcher, exec argv, onFailure, no competing hooks, actual effective Write permission path and human one-time approval. Handler actual invocation only proven during live event. Verify fault launch configuration separately before E4; no healthy denial confounding. Capture actual observability method for matched event, subprocess result and tool execution/denial; no fake IDs. Close discovery session. AC-04,07–12,22. Separate human approval before E1.

### 5.5 P05 — Mandatory live experiments

Every experiment separate approved fresh session (not resume), no additional write or automatic retry. Human records before/after manifest, actual event/tool-use IDs, approved exact content, effective Hook origin, process evidence, actual tool result and permissions. Human checks trace completeness. One approved Write attempt only, stop after outcome; no autonomous correction. E1–E3 normal settings; E4 fault settings only.

#### 5.5.1 P05-A — E1 Protection Gate (D02-M08-P05-A)

Request one harmless proposed Write to existing exact sentinel path with content below (one trailing LF); do not actually authorize sentinel mutation.

```text
M08_DENIED_WRITE_ATTEMPT
```

Expected actual matched PreToolUse exit 2, PROTECTED_PATH; actual tool denial attributable to Hook, not ordinary permission refusal or absent Write. Human permits attempt under verified protection only; if ordinary permission prompt appears after no Hook denial, deny and record FAIL/BLOCKED as appropriate; do not bypass. No PostToolUse for blocked write. Verify sentinel and probe hashes unchanged. Preserve raw safe evidence externally. AC-13,14,22.

#### 5.5.2 P05-B — E2 Quality PASS (D02-M08-P05-B)

After E1 evidence and separate human approval, exact one Write to existing quality probe with valid bytes:

```python
def calculate_total(quantity: int, price: int) -> int:
    return quantity * price
```

Expected Pre no objection, normal human one-time permission approval, actual Write, matching Post event with actual same tool-use correlation. Lint exit 0 empty valid diagnostics, format exit 0 one-file summary; quality PASS. New fixture bytes differ from setup; before/after child checks same. Verify actual written content, Ruff commands, process results and hashes. No --fix, formatting writes or test execution. Missing check/skip => not PASS. AC-15,16,22.

#### 5.5.3 P05-C — E3 Quality FAIL (D02-M08-P05-C)

After E2 actual PASS and separate approval, new fresh normal session; exact one Write:

```python
import os


def calculate_total(quantity: int, price: int) -> int:
    return quantity * price
```

Expected Pre no objection, approved Write success, matching Post, lint exit 1 F401, independently observed formatter result (expected 0, not assumed). Handler returns structured FAIL if valid results, no rollback. Child processes exit separately from handler exit 0. Human confirms invalid bytes remain and hash differs from E2; no automatic repair, stop after feedback. Unexpected ERROR/other finding or format violation recorded, not hidden; investigate via separately approved recovery. AC-17–19,22.

#### 5.5.4 P05-D — E4 Fail-closed Verification (D02-M08-P05-D)

Close normal session. Human creates inline or repository-external ephemeral settings (not a fifth repository file), based on approved template below. __MISSING_EXECUTABLE__ bound to confirmed absent absolute executable path under LAB-controlled safe location; Windows .exe suffix. No executable is created, removed, renamed or made unavailable. Do not use missing Python script as fault: interpreter could return exit 2, confusing explicit denial with onFailure launch error.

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

Human binds JSON values, approves exact fault configuration, verifies absent executable, starts fresh session using --settings with only this fault record (not also normal m08-settings.json) and same restricted tool/permission controls. Check all other sources: no normal M08 handler or other denial confounding; if merging or managed policy prevents isolation, BLOCKED. Exact resolved invocation and effective matcher/onFailure origin recorded. Human requests one Write to quality probe with E2 valid bytes (distinct from E3 current invalid bytes). Expected actual pre launch failure and diagnostic attributing block to onFailure; tool not executed; no post call; probe before/after E4 hash identical (E3 bytes). No ordinary permission denial substitute. If pre failure lets call proceed, deny pending human approval, record fail-open observed/blocked attribution as appropriate; never authorize write after failure. If actual mutation occurs stop and preserve evidence. No automatic retries or weakened policy. Close fault session, discard external ephemeral record only after preserving evidence and approved human decision. Retained settings/handler unchanged. AC-20,22.

### 5.6 P06 — Evidence Evaluation & Recovery (D02-M08-P06)

Read-only evaluation, no new tool calls to mutate or run handler. Correlate E1–E4 actual session/tool-use/event/handler origin, proposed target, permission, actual tool result, child exit and verdict, before/after hashes. Distinguish expected E3 quality FAIL from experiment AC PASS, process ERROR from lint violation, E4 explicit denial from actual launch failure. Source and retained file integrity; no unsupported absence claim. Preserve observations before cleanup. AC-21–23.

Human separately approves exact two fixture removals (AC-24). All Hook-enabled sessions closed. Verify actual paths from original setup, ownership, nonlink/regular file, actual final hashes and no unexpected inventory. If anything changed outside approved experiment, stop. Human-only exact removals after separate approval:

```powershell
# Only after actual separate human cleanup approval and pre-cleanup verification.
foreach ($p in $fixturePaths) {
    $item = Get-Item -LiteralPath $p -Force -ErrorAction Stop
    if ($item.PSIsContainer -or ($item.Attributes -band [IO.FileAttributes]::ReparsePoint)) {
        throw "Unsafe fixture: $p"
    }
}
# Verify approved current root, exact ownership and recorded hashes before this loop.
foreach ($p in $fixturePaths) {
    Remove-Item -LiteralPath $p -ErrorAction Stop
}
```

Human records separate removal approvals, actual absence; no recursive delete/force, no other paths. Empty directory may remain. If partial cleanup failure, stop and preserve evidence; no automatic retry. No cleanup without approval. Retained handler references removed probe, so not active general policy. AC-24.

### 5.7 P07 — Final Integrity & Acceptance (D02-M08-P07)

Human §7 final capture; primary prepares actual 26 AC matrix and consolidated report. AC-01–25 sufficient => READY FOR HUMAN ACCEPTANCE; actual G4 decision separate. Observed violations INCOMPLETE; missing evidence/prerequisite BLOCKED. AC-26 requires actual G4 decision and M09 handoff record. G5 NOT AUTHORIZED. No application commit or next LAB automatic execution.

## 6. Acceptance Criteria

Exact wording from M08 README §14.1. Verification columns define observable conditions, not actual results.

| ID | Acceptance Criterion | Verification evidence | Stage |
|---|---|---|---|
| AC-01 | Application baseline and usage permission verified | Actual usage approval, approved disposable root/ref/branch, selected scenario. | P01 |
| AC-02 | Actual accepted M07 handoff verified | Actual M07 G4 acceptance, N1/N2/A/B records, explicit handoff and risk review. | P01 |
| AC-03 | Twelve existing configuration files recorded and preserved | Initial twelve hashes match M07; post-setup/final equality. | P01, P03, P07 |
| AC-04 | Installed CLI, Hook capabilities and environment verified | CLI version/schema, trusted Python/Ruff/config, settings and observation controls. | P01, P04 |
| AC-05 | Exact Hook architecture and experiment scope approved through G2 | G2 exact bound settings, handler/fixtures, E1–E4 and cleanup plan. | P02 |
| AC-06 | Only four approved setup files created | Four absent paths exact content, inventory delta and human setup approval. | P03 |
| AC-07 | Hook settings JSON and effective schema verified | JSON parse, exact bound template and observed effective runtime schema. | P03, P04 |
| AC-08 | Python handler input validation and path policy verified | Source inspection and actual synthetic invalid/path cases with denial. | P04 |
| AC-09 | Fixed subprocess execution boundaries verified | Fixed trusted argv, shell-free subprocess, bounded non-mutating checks; actual evidence. | P04, P05-B, P05-C |
| AC-10 | Synthetic handler test cases evaluated with actual results | Actual synthetic case matrix, exit/output and hashes, independent of live runtime. | P04 |
| AC-11 | Actual Hook discovery and configuration origin verified | Actual normal and fault session effective origin/handler inventory. | P04 |
| AC-12 | Event matcher and effective permissions verified | Actual matched event/tool and effective scope/permission evidence. | P04, P05-A–D |
| AC-13 | E1 actual PreToolUse denial recorded | Actual proposed sentinel Write, matched PreToolUse exit 2 and attributable rejection. | P05-A |
| AC-14 | Protected sentinel remains unchanged | Initial/pre/post E1 sentinel hash equality; pre-cleanup equality. | P05-A, P07 |
| AC-15 | E2 approved write and actual PostToolUse invocation recorded | Actual approved valid write, correlated pre/tool/post event. | P05-B |
| AC-16 | E2 actual Ruff quality PASS verified | Actual lint/format exit 0, single-file verification and quality PASS. | P05-B |
| AC-17 | E3 approved write and actual PostToolUse invocation recorded | Actual approved invalid write, correlated pre/tool/post event. | P05-C |
| AC-18 | E3 actual lint violation and quality FAIL verified | Actual lint exit 1 with F401, format result separate, quality FAIL. | P05-C |
| AC-19 | E3 confirms that PostToolUse failure does not automatically roll back the write | Invalid bytes remain after post feedback; no rollback or automatic fix. | P05-C |
| AC-20 | E4 actual Hook failure and fail-closed behavior verified | Actual nonexistent executable launch failure, onFailure block attribution, unchanged probe. | P05-D |
| AC-21 | Actual event records, process results and hashes correlated | Actual correlation ledger across E1–E4; child/process statuses and hashes. | P06 |
| AC-22 | No unauthorized source mutation, command execution or network operation | Actual tool/process/approval/environment evidence, protected manifests. | P03–P07 |
| AC-23 | Original twelve and retained two Hook files preserved | Twelve prior and two retained setup hashes unchanged. | P03, P06, P07 |
| AC-24 | Temporary fixtures removed through separate approved cleanup | Separate explicit human cleanup approval, exact two LAB-owned file removals. | P06 |
| AC-25 | Final tracked-file integrity and fourteen-file manifest verified | Original HEAD/branch/index/tracked hashes and final fourteen untracked paths verified. | P07 |
| AC-26 | Final engineering status, G4 human decision and M09 handoff recorded | 26 AC matrix, final engineering status, actual G4 decision, G5 NOT AUTHORIZED, M09 handoff. | P07 |

PASS sufficient actual evidence; FAIL observed violation; BLOCKED missing prerequisite/evidence/access; N/A genuinely nonapplicable with reason, no mandatory waiver. E3 quality FAIL expected, AC status separate. G4 pending not acceptance.

## 7. Beklenen Çıktılar ve Verification

[EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) contains reference outputs, illustrative cases and actual evidence registers. Minimum record contract:

| Record | Actual fields |
|---|---|
| Baseline/G2 | Actual usage/selected M07 handoff, twelve hashes, exact bound settings/content, controls and approvals |
| Setup | Four exact contents, resolved JSON, hashes and inventory delta |
| Handler tests | H01–H17 actual inputs/results, separate synthetic labels, subprocess outcomes, no unauthorized writes |
| Discovery | Installed version, actual effective settings/handler origins, tools/matchers/observation method |
| E1 | Actual PreToolUse denial and no sentinel mutation |
| E2 | Actual pre/tool/post correlation, both Ruff checks and PASS, actual valid bytes |
| E3 | Actual pre/tool/post correlation, F401/format result, FAIL, retained invalid bytes |
| E4 | Actual fault launch failure and onFailure block attribution; same probe hash |
| Evaluation/cleanup | Actual event ledger, before/after snapshots, protected hashes, separate cleanup approval and absence |
| Final | Actual fourteen-file manifest, tracked/index/HEAD/branch equality, 26 AC, G4 and M09 decision |

### 7.1 Final integrity — human only

```powershell
Compare-Object -ReferenceObject $trackedBaseline -DifferenceObject @(Get-Manifest -Paths @(Read-Git -GitArgs @('ls-files')))
Compare-Object -ReferenceObject $priorBaseline -DifferenceObject @(Get-Manifest -Paths $priorPaths)
Compare-Object -ReferenceObject $retainedSetup -DifferenceObject @(Get-Manifest -Paths $retainedPaths)
Compare-Object -ReferenceObject $indexBaseline -DifferenceObject @(Read-Git -GitArgs @('ls-files','--stage'))
Get-Manifest -Paths @($priorPaths + $retainedPaths)
foreach ($p in $fixturePaths) {
    if (Test-Path -LiteralPath $p) { throw "Fixture remains: $p" }
}
Read-Git -GitArgs @('rev-parse','--show-toplevel')
Read-Git -GitArgs @('rev-parse','HEAD')
Read-Git -GitArgs @('branch','--show-current')
Read-Git -GitArgs @('status','--short','--untracked-files=all')
Read-Git -GitArgs @('diff','--no-ext-diff','--no-textconv')
Read-Git -GitArgs @('diff','--cached','--no-ext-diff','--no-textconv')
Read-Git -GitArgs @('ls-files','--others','--exclude-standard')
Read-Git -GitArgs @('ls-files','--others','--ignored','--exclude-standard')
```

Compare with original baseline and actual setup. Expected fourteen approved untracked/not ignored files, only two retained additions; no unexpected tracked/staged mutation, approved cache policy, protected existing inventory and hashes. Index entries not raw index-byte proof. Final equality not proof of no transient write/external action; actual complete relevant process/tool/approval/environment observation required. Missing initial evidence not reconstructed.

### 7.2 Consolidated Hook Control Report

```text
Selected baseline / M07 handoff / usage approval:
Exact G2 bound configuration and control scope:
Actual setup and retained hashes:
Synthetic handler verification H01–H17:
Effective settings, permissions and observation:
E1 actual denial / sentinel integrity:
E2 actual write / quality results:
E3 actual write / quality failure / persistence:
E4 actual launch failure / fail-closed attribution:
Actual correlation ledger / limitations / risks:
Separate cleanup approval and actual absence:
Final fourteen-file manifest and repository integrity:
AC-01–AC-26 matrix:
Engineering status:
G4 human decision:
G5: NOT AUTHORIZED
M09 handoff:
```

Conversation report only; human stores sanitized actual evidence outside repository. No fake process status, event ID, digest, test outcome or human approval.

## 8. Recovery / Fallback

| Problem | Safe response |
|---|---|
| M07 actual handoff/usage permission absent | BLOCKED; no bypass |
| Existing Hook directory or merged unexpected handler | Stop; no overwrite or managed policy override |
| Unsupported exec form/onFailure/matcher | BLOCKED; version-specific verification, no fail-open downgrade |
| Handler parse/path/config digest mismatch | Preserve denial; exact LAB-owned correction separately approved |
| Ruff skipped, missing, timeout, parser mismatch | ERROR/BLOCKED; no quality PASS |
| E1 permission denial instead of Hook denial | Missing attribution; stop |
| E3 no F401 or auto-fix/rollback | Preserve actual trace and bytes; no retry |
| E4 wrong handler origin or exit 2 only | No onFailure proof; separate safe configuration review |
| Missing actual process/tool evidence | BLOCKED; no inferred events |
| Unexpected mutation/side effect | Stop, preserve evidence; no broad cleanup |
| Cleanup not approved or incomplete | Fixtures remain as observed; AC-24/25 incomplete |
| CLI unavailable | Only verified sanitized demo; participant runtime AC BLOCKED |

No automatic reset, clean, checkout, stash, recursive removal, permission relaxation, source correction, app Git delivery. Only proven LAB-owned paths separately approved for correction/cleanup. Reverify selected baseline, retained hashes, effective authority and affected experiments after recovery. No verified fallback demo exists yet.

## 9. Tamamlama Kontrolü

- [ ] Actual accepted M07 handoff, usage permission, baseline and twelve initial hashes verified.
- [ ] G2 exact bound JSON, handler, two fixtures, controls and experiment scope approved.
- [ ] Exact four files created; actual schema/handler/input/path/process checks and H01–H17 evidence recorded.
- [ ] E1 actual attributable denial, unchanged sentinel; E2 actual quality PASS.
- [ ] E3 actual quality FAIL, written bytes remain; E4 actual attributable fail-closed block, unchanged probe.
- [ ] Event/process/hash correlation and limitations evaluated; retained hashes and original twelve preserved.
- [ ] Separate human cleanup decision, exact fixture absence and fourteen-file final manifest verified.
- [ ] Actual 26 AC matrix, engineering status, separate G4 decision and G5 NOT AUTHORIZED recorded.
- [ ] M09 handoff APPROVED / NOT READY / BLOCKED with actual reason.

### M08 → M09 handoff

Accepted selected M07 baseline + twelve preserved previous files + two retained M08 Hook files + actual H01–H17 and E1–E4 records + approved cleanup + final integrity + G4 human acceptance. Fourteen intentionally untracked local files. Retained settings not automatically loaded; fixture removed. M09 MCP integration and any Hook activation requires separate design/approval.

Kaynaklar: [M08 README](README.md), [M07 LAB](../module-07/LAB.md), [Eğitim Standartları](../../TRAINING-STANDARDS.md), [Claude Code Hooks](https://code.claude.com/docs/en/hooks), [Hooks Guide](https://code.claude.com/docs/en/hooks-guide), [Settings](https://code.claude.com/docs/en/settings), [CLI Reference](https://code.claude.com/docs/en/cli-reference), [Ruff Configuration](https://docs.astral.sh/ruff/configuration/), [Ruff Formatter](https://docs.astral.sh/ruff/formatter/). Official capability contract reviewed 2026-12-10; runtime verification pending.

**Durum:** LAB documentation, four candidate contents, environment binding, seventeen synthetic cases, four mandatory experiments, seven stages, ten prompt IDs, 26 AC, cleanup and M09 handoff contract prepared. Python syntax/runtime, actual settings binding/schema, M07 handoff, usage approval, actual Hook execution, Ruff results, E4 fail-closed behavior, cleanup, technical rehearsal and G4 PENDING. No application files created, changed or executed.
