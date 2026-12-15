# M07 — Training Mode: Skills

Canlı eğitim için copy-paste akışı. Ayrıntılı governance akışı: [PROMPTS.md](PROMPTS.md).

**Başlangıç:** Disposable, synthetic-only Order Management API root. M06'daki üç agent definition mevcut olmalı. Eksikse yalnız [M06 Training P01](../module-06/TRAINING-PROMPTS.md#p01--üç-custom-subagent-oluştur-defaultmanual) setup'ını çalıştır ve `/agents` ile doğrula; M05 feature veya formal handoff gerekmez. Mevcut application/configuration korunur. Normal one-time approvals kullan; bypass veya persistent grants yok.

## P01 — Skill oluştur (Default/Manual)

```text
Mevcut .claude/agents/architecture-reviewer.md, security-reviewer.md ve test-reviewer.md tanımlarını kontrol et. Eksik veya uygunsuz agent varsa dur; agent oluşturma/değiştirme.

Yalnız şu üç yeni dosyadan oluşan project Skill'i oluştur:
.claude/skills/order-engineering-review/SKILL.md
.claude/skills/order-engineering-review/references/review-checklist.md
.claude/skills/order-engineering-review/references/test-evidence.md

SKILL.md frontmatter: name: order-engineering-review, description: Review the current Order Management API feature using specialized reviewers, disable-model-invocation: true, argument-hint: "[architecture|security|test|full]".
Body İngilizce, $ARGUMENTS üzerinden tam olarak tek mode kabul et; geçersiz veya eksik mode için INVALID_ARGUMENT döndür ve hiçbir reviewer/resource çağırmadan dur.
architecture mode: shared review-checklist'i oku, yalnız architecture-reviewer çağır.
security mode: shared checklist'i oku, yalnız security-reviewer çağır.
test mode: shared checklist ve test-evidence referansını oku, yalnız test-reviewer çağır.
full mode: iki reference'ı oku; architecture, security ve test reviewer'ı sırayla çağır, sonuçları birleştir.
Reference path'lerini Skill dizinine göre açıkça tanımla. Review hedefi mevcut source ile doğrulanan cancellation feature, o yoksa discount feature, o da yoksa Order Confirmation olsun. Source-backed path/symbol, severity, evidence gaps ve gerçek delegation sonucu zorunlu. Actual invocation yoksa BLOCKED; rol taklidi yok.
Shared checklist architecture, domain, validation, transaction ve API compatibility; test-evidence reference requirement mapping, negative/regression cases ve definition/execution ayrımı içersin.
Mevcut dosyaların üzerine yazma. Yalnız eksik üç exact path'i normal Write approval ile oluştur; mevcut içerik farklıysa dur. Application, agent definitions, settings ve dependencies değişmez. Shell, tests, network ve Git yok. Türkçe raporla ve dur.
```

## P02 — Discovery ve invalid input (insan işlemi)

Yeni read-only oturum aç. `/order-engineering-review` komutunun gerçekten discover edildiğini kontrol et. Aşağıdaki komutu doğrudan Claude Code'a gir:

```text
/order-engineering-review invalid
```

Beklenen: INVALID_ARGUMENT, reviewer çağrısı yok. Gerçek trace'i gözlemle; slash komutu çalışmadıysa PASS deme.

## P03 — Architecture mode

Yeni read-only oturumda doğrudan gir:

```text
/order-engineering-review architecture
```

Beklenen: shared checklist okunur ve gerçek architecture-reviewer çağrılır. Test reference okunmamalı. Invocation/tool trace'i kontrol et.

## P04 — Test mode

Ayrı fresh read-only oturumda doğrudan gir:

```text
/order-engineering-review test
```

Beklenen: iki reference okunur, gerçek test-reviewer çağrılır. Önceki review sonucunu bu oturuma taşıma.

## P05 — Optional full mode

```text
/order-engineering-review full
```

İnsan yalnız read-only reviewer çağrılarına izin verir. Üç agent çağrısı gözlemlenmelidir; actual invocation yoksa başarısızlığı kaydet.

**Kontrol:** `git status --short` ile yalnız beklenen setup değişikliklerini incele. Skill, permission mekanizması veya deterministik workflow değildir. M07 Training Mode, formal A/B ve handoff acceptance yerine geçmez.
