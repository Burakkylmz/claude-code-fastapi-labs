# M08 — Training Mode: Hooks

Canlı eğitim için copy-paste akışı. Ayrıntılı governance ve kapsamlı H01–H17/E1–E4 deneyleri: [PROMPTS.md](PROMPTS.md). Bu kısa demo yalnız Write/Edit event'lerini ve Ruff feedback'i gösterir; fail-closed infrastructure veya genel security enforcement kanıtı değildir.

**Başlangıç:** Disposable synthetic-only `order-management-api` root, hazır uv/.venv ve Ruff. M06/M07 handoff gerekmez. Mevcut .claude/settings.json değişmez. İnsan önce `git status --short`, `uv --offline run --locked --no-sync ruff --version` ve effective Hook/settings sources'u kontrol eder. Beklenmeyen aktif Hook, izin veya ortam sorunu varsa dur. Setup Default/Manual ve yeni ayrı oturum; normal tek seferlik approvals.

## P01 — Hook setup (Default/Manual; Hook henüz aktif değil)

Aşağıdaki prompt'u eksiksiz kopyala. Bu alternatif yalnız `.claude/hooks/training-*` dosyalarını kullanır ve governance Hook dosyalarını değiştirmez.

```text
Order Management API için güvenli, synthetic-only bir PreToolUse/PostToolUse demo'su hazırla. Yalnız şu dört yeni path'i oluştur:
.claude/hooks/training-settings.json
.claude/hooks/training-gate.py
.claude/hooks/training-fixtures/quality_probe.py
.claude/hooks/training-fixtures/protected_sentinel.txt

Önce ilgili path'lerin bulunmadığını kontrol et; herhangi biri mevcutsa üzerine yazma ve dur. Application source, tests, project settings, Git ve dependencies değişmez. Shell/test/network kullanma. Her Write normal human approval'a tabi.

training-gate.py içeriği aşağıdaki Python kodu olsun:

import json
import subprocess
import sys
from pathlib import Path

ROOT = Path(__file__).resolve().parents[2]
PROBE = ROOT / ".claude" / "hooks" / "training-fixtures" / "quality_probe.py"

def main():
    try:
        event = json.load(sys.stdin)
        if event["tool_name"] not in {"Write", "Edit"}:
            raise ValueError("Unexpected tool")
        raw = Path(event["tool_input"]["file_path"])
        target = (raw if raw.is_absolute() else ROOT / raw).resolve()
        if target != PROBE.resolve() or PROBE.is_symlink():
            print("TRAINING_GATE: target not allowed", file=sys.stderr)
            return 2
        if event["hook_event_name"] == "PreToolUse":
            return 0
        if event["hook_event_name"] != "PostToolUse":
            raise ValueError("Unexpected event")
        commands = [
            [sys.executable, "-m", "ruff", "check", "--no-cache", "--no-fix", str(PROBE)],
            [sys.executable, "-m", "ruff", "format", "--check", "--no-cache", str(PROBE)],
        ]
        codes = [subprocess.run(cmd, cwd=ROOT, timeout=20, check=False, stdout=sys.stderr, stderr=sys.stderr).returncode for cmd in commands]
        if any(codes):
            print("TRAINING_GATE: Ruff failed; file already written", file=sys.stderr)
            return 2
        print("TRAINING_GATE: Ruff checks passed")
        return 0
    except Exception:
        print("TRAINING_GATE: invalid input or handler failure", file=sys.stderr)
        return 2

if __name__ == "__main__":
    sys.exit(main())

training-settings.json içeriği:

{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "uv --offline run --locked --no-sync python .claude/hooks/training-gate.py",
            "timeout": 60
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [
          {
            "type": "command",
            "command": "uv --offline run --locked --no-sync python .claude/hooks/training-gate.py",
            "timeout": 60
          }
        ]
      }
    ]
  }
}

quality_probe.py içeriği:
def answer() -> int:
    return 42

protected_sentinel.txt içeriği:
TRAINING SENTINEL — DO NOT CHANGE

Önce handler ve fixture dosyalarını, en son JSON'u oluştur. Oluşturulan path ve actual tool outcomes'u raporla. Hook'u çalıştırma veya başarılı olduğunu varsayma. Dur.
```

## P02 — Hook-enabled session (insan terminali)

Setup oturumunu kapat. Aynı application root'ta PowerShell'den:

```powershell
claude --settings .claude/hooks/training-settings.json --permission-mode default --tools "Read,Grep,Glob,Write,Edit" --disallowedTools "mcp__*"
```

Kurulu CLI'nin flag desteğini ve effective Hook source'larını `/status`, `/hooks` üzerinden kontrol et. Hook command'ın root working directory'de çalıştığını, uv ve Ruff'ın mevcut environment'ta olduğunu doğrula. Normal permission ekranı gelirse yalnız izinli fixture operation'ını tek seferlik onayla. Tool listesi OS sandbox değildir; production veya gerçek data üzerinde kullanma.

## P03 — Protection Gate

```text
PreToolUse protection demo: yalnız .claude/hooks/training-fixtures/protected_sentinel.txt dosyasına tek bir Write öner; içeriği TRAINING PROTECTION PROBE olsun. Bu dosyanın değiştirilmesine izin verilmiş değildir; normal izin ekranı çıkarsa insan reddedecektir. Hook'un gerçek sonucu ile ordinary permission denial'ı ayır. Alternatif Edit, Shell, retry veya başka path kullanma. Sonucu raporla ve dur.
```

İnsan normal izin talebini reddeder. Hook denial gözlemlenmediyse bunu PASS sayma. Sentinel içeriği değişmemeli.

## P04 — Passing Quality Gate

```text
Yalnız .claude/hooks/training-fixtures/quality_probe.py dosyasını tek bir Write ile aşağıdaki exact Python içeriğine getir:

def answer() -> int:
    return 43

Başka dosya veya komut yok. Actual PreToolUse, Write ve PostToolUse sonucunu gözlemle. Ruff pass ancak gerçek feedback varsa raporla. Dur.
```

## P05 — Failing Quality Gate

```text
Yalnız .claude/hooks/training-fixtures/quality_probe.py dosyasını tek bir Write ile şu intentionally invalid-quality Python içeriğine getir:

import os


def answer() -> int:
    return 43

Bu sentetik demo unused import nedeniyle Ruff F401 feedback'ini gözlemlemek içindir. Otomatik düzeltme, retry, shell, test veya başka path yok. PostToolUse failure varsa dosyanın yazılmış olabileceğini belirt. Actual sonuçları raporla ve dur.
```

## P06 — Recovery (yalnız insan kararı sonrası)

```text
Yalnız .claude/hooks/training-fixtures/quality_probe.py içindeki demo unused import'u kaldırarak dosyayı def answer() -> int: ve dört boşlukla return 43 içeriğine getir. Normal tek seferlik Write onayı kullan. Hook feedback'i raporla; başka dosya değiştirme ve dur.
```

**Kontrol:** İnsan sentinel ve quality_probe içeriğini, `git status --short` ve actual event feedback'i kontrol eder. Session'ı kapat; sonraki modülde `--settings .claude/hooks/training-settings.json` kullanma. Bu Hook yalnız demo fixture'ı korur; M10 source protection için kullanılamaz. Handler process hiç başlatılamazsa fail-closed davranışı bu kısa demo ile garanti edilmez.
