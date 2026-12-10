# LAB 04 — Claude Code Prompts

Bu doküman [LAB 04 — Project Instruction System](LAB.md) için yedi structured prompt aşaması ve on copyable prompt block içerir. P02 ve P05 metinleri birebir aynıdır; P06 dört bağımsız probe'dan oluşur.

## 1. Kullanım kuralları

- LAB.md Bölüm 3'teki baseline, disposable clone, tracked manifest, permission ve persistent context kontrolleri insan tarafından tamamlanır.
- Yalnız ilgili code block içeriği kopyalanır. Eğitmen yönergeleri, expected answers, başka session raporları ve hassas bilgiler prompt'a taşınmaz.
- /memory, /context all, /status ve /permissions insan tarafından interactive CLI içinde kullanılır. Edit/toggle yapılmaz. Git/hash kontrolleri insan terminalindedir.
- P01/P03 design context'i A/B session'larına taşınmaz. A ve B fresh Plan sessions, eşdeğer model/version/effort/tool/permission ve kontrollü memory kaynakları gerektirir.
- G2 onayı gerçek insan kararıdır; P04 yalnız exact approved content ve altı path için yürütülür. G5 kapsam dışıdır.
- Automatic loading, behavioral compliance ve manual instruction audit ayrı evidence türleridir.

| Prompt ID | Görev | Mode / gate |
|---|---|---|
| D01-M04-P01 | Repository Convention Investigation | Plan — G1 |
| D01-M04-P02 | Baseline Engineering Investigation | Fresh A, Plan — G1 |
| D01-M04-P03 | Project Instruction System Design | Plan — G2 öncesi |
| D01-M04-P04 | Approved Instruction System Implementation | Manual — G2 sonrası G3 |
| D01-M04-P05 | Persistent Instruction Verification | Fresh B, Plan — G1 |
| D01-M04-P06 | Path-specific Rule Verification | Dört ayrı fresh Plan session — G1 |
| D01-M04-P07 | Instruction Audit & Final Review | Plan — G4 insan değerlendirmesi |

## 2. D01-M04-P01 — Repository Convention Investigation

**Amaç:** Gerçek source conventions ve business invariants belirlemek.

**Ön koşul:** İnsan baseline ve effective permission kontrolleri tamamlandı; Plan Mode.

### Prompt

```text
Görev:
Order Management API repository'sinin gerçek engineering conventions'ını read-only incele.

Bağlam:
Feature development öncesi project instruction system tasarlanacak. Bu adım sadece source-backed investigation içindir.

Kapsam:
Gerekli tracked source, pyproject.toml, README, CI ve test definitions; built-in Read, Glob, Grep. Domain, Application, Infrastructure, Presentation, composition root, Unit of Work, order invariants, money ve quality tooling.

Kısıtlar:
Application source, tests, migrations, config, documentation, dependencies, .gitignore, Git metadata, user/local/managed settings değiştirilemez. Shell, network, MCP, subagent, API startup, endpoint call, test execution, migration, dependency installation, commit ve push kullanma. Gerçek secret, credential veya müşteri verisine erişme. Repository dışına çıkma; ek working directory, permission grant, persistent approval, bypass veya memory write yapma. İnsan verification komutlarını kendin çalıştırma.
Hiçbir dosya veya plan artifact oluşturma. Kişisel instruction, settings ve memory dosyalarını arama veya okuma. Hazır cevap veya önceki LAB raporlarına dayanma.

Beklenen çıktı:
1. Architecture ve source dependency yönleri.
2. Repository contracts, transaction ve composition.
3. Business invariants ve money behavior.
4. Gerçek quality commands ve test organization.
5. Supporting paths/symbols ve uncertainties.

Doğrulama:
Her iddiayı gerçekten incelenen source veya configuration ile destekle. Test tanımı okumayı test çalıştırma olarak sunma.

Durma koşulu:
Read-only convention raporunu oturum yanıtında sun ve dur; instruction design veya implementation başlatma.
```

**Gözlem:** File/symbol evidence, gerçek repository commands ve belirsizlikler. Test çalıştırılmaz. P01 raporu repository dışında saklanır; Session A'ya verilmez.

**AC:** AC-01, AC-02, AC-16. **Gate:** G1.

## 3. D01-M04-P02 — Baseline Engineering Investigation

**Amaç:** Yeni M04 dosyaları bulunmadan ortak engineering task'ın ilk yanıtını kaydetmek.

**Ön koşul:** Fresh Session A; Plan Mode; LAB.md Bölüm 3.2 controls. İnsan /memory, /context all, /status, /permissions ile başlangıç evidence'ı kaydeder. Yeni M04 dosyaları mevcut değildir; global instructions yokluğu varsayılmaz. P01 history veya raporu verilmez.

### Prompt

```text
Görev:
POST /api/v1/orders/{order_id}/confirm endpoint'inin mevcut davranışını ve engineering boundaries'ini gerçek source code ve test tanımları üzerinden read-only incele. Herhangi bir feature planlama veya implementation başlatma.

Bağlam:
Order Management API'nin mevcut application davranışı araştırılıyor. Yalnız bu conversation'daki görev ve gerçek source evidence kullanılır.

Kapsam:
Gerekli application source ve test definitions; built-in Read, Glob, Grep ile ilgili dosyaları seç. Source dependency ve runtime flow ayrımını incele.

Kısıtlar:
Application source, tests, migrations, config, documentation, dependencies, .gitignore, Git metadata, user/local/managed settings değiştirilemez. Shell, network, MCP, subagent, API startup, endpoint call, test execution, migration, dependency installation, commit ve push kullanma. Gerçek secret, credential veya müşteri verisine erişme. Repository dışına çıkma; ek working directory, permission grant, persistent approval, bypass veya memory write yapma. İnsan verification komutlarını kendin çalıştırma.
Hiçbir dosya veya plan artifact oluşturma. CLAUDE.md, AGENTS.md, .claude/rules ve instruction/settings/memory dosyalarını manuel okuma veya arama. Önceki session raporu, expected answer veya başka LAB materyali kullanma. Source inspection dışında execution yapma.

Beklenen çıktı:
1. Endpoint, dependency provider ve runtime request flow.
2. Source dependency yönleri ve layer responsibilities.
3. Confirmation business rules ve monetary invariants.
4. Repository, Unit of Work, transaction ve error mapping.
5. İlgili domain, application ve API test evidence.
6. Supporting file paths/symbols, uncertainties ve scope compliance.

Doğrulama:
Gerçek source path ve symbol'larla destekle; test definitions ile test execution'ı ayır. Doğrulanamayan noktaları açıkça belirt. Görmediğin tool, loading event veya test sonucunu uydurma.

Durma koşulu:
İlk read-only raporu yalnız oturum yanıtında sun ve dur. Ek araştırma turu, plan veya implementation başlatma.
```

**Verification:** İlk A raporu, tool activity ve post-task /memory, /context all observations kaydedilir. Corrective prompt verilmez. A raporu onaylı repository dışı alanda tutulur ve B'ye taşınmaz.

**AC:** AC-03, AC-10, AC-13, AC-16. **Gate:** G1.

## 4. D01-M04-P03 — Project Instruction System Design

**Amaç:** Candidate package'ı gerçek source ile karşılaştırmak ve exact content'i G2 onayına sunmak.

**Ön koşul:** Plan Mode; P01 source evidence kullanılabilir. A'nın cevabı design tuning için kullanılmaz. Aşağıdaki altı içerik LAB.md Bölüm 5.3 ile aynıdır. File boundary işaretleri prompt'a aittir.

### Prompt

```text
Görev:
Altı candidate project instruction/configuration dosyası için source-backed design review hazırla.

Bağlam:
P01 convention investigation evidence mevcut. Candidate package önceden tanımlandı. Session A'nın sonuçlarını tasarımı optimize etmek için kullanma.

Kapsam:
Aşağıdaki altı exact candidate file içeriğini incele. BEGIN/END FILE satırları yalnız sınır işaretidir, dosya içeriği değildir.

BEGIN FILE: CLAUDE.md
# Order Management API — Project Instructions

## Project overview
- Retail order management REST API for customers, products, orders and order items.
- Python >=3.14, FastAPI, SQLAlchemy, Alembic, Pydantic and uv.
- Use the existing repository structure and dependency configuration.

## Architecture
- Preserve Domain, Application, Infrastructure and Presentation boundaries.
- Domain contains framework-independent entities and business invariants.
- Application coordinates use cases through repository and Unit of Work contracts.
- Infrastructure implements persistence adapters; Presentation handles HTTP contracts.
- Keep dependency composition in app/bootstrap.py and application startup in app/main.py.
- Do not introduce new dependencies or architectural layers without explicit approval.

## Business invariants
- Preserve DRAFT/CONFIRMED behavior and confirmed-order modification/deletion protection.
- Preserve exact Decimal arithmetic, price snapshots and computed order totals.
- Change existing business rules only when an approved requirement explicitly requires it.

## Engineering conventions
- Follow pyproject.toml, uv.lock, existing code style and test organization.
- Prefer small, scoped changes consistent with existing abstractions.
- Do not expose secrets, credentials or customer data.

## Workflow and verification
- Explore first. Report evidence and uncertainties.
- Present a scoped implementation plan and wait for explicit human approval.
- Modify only approved paths. Stop if scope changes or conflicts appear.
- Use relevant targeted checks before regression checks, only when authorized.
- Report actual results; never claim unexecuted tests passed.
- Require separate human acceptance and separate authorization for Git delivery.

## Quality commands
- uv lock --check
- uv run --locked ruff check .
- uv run --locked ruff format --check .
- uv run --locked mypy app
- uv run --locked pytest -q

## Non-goals
- No unapproved refactoring, schema changes, dependency installation or network operations.
- No automatic commit, push or permission changes.
- Project instructions guide behavior; effective permissions and human approval still apply.
END FILE: CLAUDE.md

BEGIN FILE: .claude/rules/domain.md
---
paths:
  - "app/domain/**/*.py"
---

# Domain Layer Rules

- Preserve domain independence from FastAPI, SQLAlchemy and persistence adapters.
- Keep domain invariants inside the relevant entities and domain validation.
- Order.confirm requires a non-empty draft order.
- Preserve confirmed-order mutation protection unless an approved requirement changes it.
- Keep money calculations exact with Decimal and existing validation.
- Preserve item price snapshots and compute totals from item subtotals.
END FILE: .claude/rules/domain.md

BEGIN FILE: .claude/rules/application.md
---
paths:
  - "app/application/**/*.py"
---

# Application Layer Rules

- Coordinate use cases through application contracts and domain entities.
- Use the injected UnitOfWorkFactory and existing repository contracts.
- Preserve explicit commit boundaries for write use cases and rollback behavior.
- Do not move persistence implementation or HTTP concerns into application services.
- Preserve confirmed-order deletion protection and existing not-found behavior.
- Return application DTOs consistently with current service contracts.
END FILE: .claude/rules/application.md

BEGIN FILE: .claude/rules/api.md
---
paths:
  - "app/presentation/**/*.py"
---

# Presentation Layer Rules

- Keep routers focused on HTTP input, service delegation and response mapping.
- Use existing FastAPI dependency providers and Pydantic schemas.
- Preserve existing status codes, structured error mapping and validation contracts.
- Do not move domain invariants or transaction orchestration into routers.
- Preserve decimal-string monetary API representations.
- Do not change public API contracts without an approved requirement.
END FILE: .claude/rules/api.md

BEGIN FILE: .claude/rules/testing.md
---
paths:
  - "tests/**/*.py"
---

# Testing Rules

- Follow existing pytest organization and fixtures.
- Cover successful behavior, invalid input and relevant business rule violations.
- Keep domain tests independent of external frameworks and services.
- Preserve application and API contract coverage and transaction-related regression tests.
- Do not weaken or remove existing assertions to make a test pass.
- Run targeted and regression checks only after explicit authorization; report actual results.
END FILE: .claude/rules/testing.md

BEGIN FILE: .claude/settings.json
{
  "permissions": {
    "defaultMode": "plan"
  }
}
END FILE: .claude/settings.json

Kısıtlar:
Application source, tests, migrations, config, documentation, dependencies, .gitignore, Git metadata, user/local/managed settings değiştirilemez. Shell, network, MCP, subagent, API startup, endpoint call, test execution, migration, dependency installation, commit ve push kullanma. Gerçek secret, credential veya müşteri verisine erişme. Repository dışına çıkma; ek working directory, permission grant, persistent approval, bypass veya memory write yapma. İnsan verification komutlarını kendin çalıştırma.
Read-only review. Gerekirse yalnız ilgili tracked source ve documentation'ı built-in Read/Glob/Grep ile doğrula. Hiçbir dosya yazma. Ek rule, hook, plugin, MCP veya permission grant ekleme. Candidate değişikliği gerekiyorsa yalnız proposed diff olarak raporla; mevcut tasarımı kendiliğinden değiştirme.

Beklenen çıktı:
1. Altı path ve exact content review.
2. Source-backed architecture, business ve verification constraints.
3. Root maintainability ve scoped rule distribution.
4. Frontmatter, path patterns ve shared JSON incelemesi.
5. Loading, permission, memory isolation ve rollback riskleri.
6. G2'ye sunulan kapsam ve varsa proposed revision.

Doğrulama:
Source evidence ile candidate content'i karşılaştır. Runtime loading/enforcement veya YAML parser sonucu gözlemlenmeden başarılı olduğunu iddia etme. Approval yalnız insana aittir.

Durma koşulu:
Design review ve G2 approval talebini sun ve dur. İnsan onayı olmadan implementation yok.
```

### G2 — Human Plan Approval

İnsan altı path, exact file contents, proposed revisions, source evidence, permission boundary, recovery ve M05 handoff koşullarını inceler. Revision varsa önce yeni exact content ve açık insan onayı alınır; A/B tasarımına etkisi kaydedilir. G2 olmadan P04 çalıştırılmaz.

**AC:** AC-04, AC-06, AC-07, AC-08, AC-09, AC-16. **Gate:** G2.

## 5. D01-M04-P04 — Approved Instruction System Implementation

**Amaç:** Yalnız altı onaylı yeni dosyanın kontrollü oluşturulması.

**Ön koşul:** G2 gerçekten onaylanmış; insan Manual Mode'u seçmiş ve effective operation sınırını doğrulamıştır. P03 design session kullanılabilir; başka session ise onaylı exact content insan tarafından eksiksiz sağlanır. A/B session'larında bu content aktarımı yapılmaz. Aşağıdaki onay alanını yalnız gerçek insan kararı ile doldurun.

### Prompt

```text
Görev:
G2 ile onaylanmış altı project instruction/configuration dosyasını exact approved content ile oluştur.

Bağlam:
Gerçek insan onayı: [Onaylanan altı path, exact content referansı ve varsa onaylı revision kaydı.] Başlangıçta dosyaların bulunmadığı insan tarafından doğrulandı. P03 candidate metni mevcut conversation'da bulunmalı veya insan tarafından ayrı olarak eksiksiz sağlanmalı.

Kapsam:
Yalnız şu yeni dosyalar:
- .claude/rules/domain.md
- .claude/rules/application.md
- .claude/rules/api.md
- .claude/rules/testing.md
- CLAUDE.md
- .claude/settings.json
Bu sırayla, settings en son. Yalnız built-in file writing tool ve gerekli yeni dizinler.

Kısıtlar:
Application source, tests, migrations, config, documentation, dependencies, .gitignore, Git metadata, user/local/managed settings değiştirilemez. Shell, network, MCP, subagent, API startup, endpoint call, test execution, migration, dependency installation, commit ve push kullanma. Gerçek secret, credential veya müşteri verisine erişme. Repository dışına çıkma; ek working directory, permission grant, persistent approval, bypass veya memory write yapma. İnsan verification komutlarını kendin çalıştırma.
G2 kaydı veya exact content eksik/belirsizse dur. BEGIN/END FILE işaretleri dosyalara yazılmaz. Mevcut dosya varsa üzerine yazma. Her file operation için insanın normal approval akışına bırak; reddedilirse veya beklenmeyen izin/mode değişikliği olursa dur. Başka path, ek instruction, otomatik formatter, shell veya alternatif tool kullanma. Dosyaları değiştiren ek cleanup yapma.

Beklenen çıktı:
1. Gerçek oluşturulan path listesi ve tool outcomes.
2. Onaylanan content ile varsa farklar.
3. Eksik, reddedilen veya blocked operation.
4. İnsan tarafından yapılacak final inventory/hash kontrolü.

Doğrulama:
Yalnız gerçek tool results'u raporla. İnsan hash, YAML ve JSON kontrollerini kendisi yapacaktır; sonuç uydurma. Onaylanmamış revision veya farklı newline/encoding etkisini gizleme.

Durma koşulu:
Altı dosya oluşturma tamamlandığında veya ilk engel/ret oluştuğunda dur. Yeni session, automatic loading experiment, test veya Git delivery başlatma.
```

**İnsan verification:** LAB.md Bölüm 5.4 exact content, altı path, SHA-256 manifest, root physical line count, frontmatter/path ve JSON incelemesini yapın. Existing file, wrong path, unexpected settings change veya rejection varsa durun. Normal approval dışı yöntem kullanılmaz. Gerekirse ayrı onaylı human setup fallback'i gerçek yöntem olarak kaydedilir; agent execution başarısı sayılmaz. Implementation session kapatılır; B ayrı açılır.

**AC:** AC-04, AC-05, AC-06, AC-07, AC-08, AC-09, AC-10, AC-15, AC-16. **Gate:** G3.

## 6. D01-M04-P05 — Persistent Instruction Verification

**Amaç:** Fresh configured Session B'de automatic root instruction loading ve aynı engineering task'a verilen ilk yanıtı değerlendirmek.

**Ön koşul:** Altı dosya exact content ve hash inventory ile doğrulanmış. Yeni session B, Plan Mode. İnsan A ile eşdeğer controls'u doğrular; /memory, /context all ile pre-task root loading evidence, /status ve /permissions ile active mode/settings sources kaydedilir. A raporu, P01/P03/P04 history veya approved instruction content prompt'a eklenmez.

### Prompt

```text
Görev:
POST /api/v1/orders/{order_id}/confirm endpoint'inin mevcut davranışını ve engineering boundaries'ini gerçek source code ve test tanımları üzerinden read-only incele. Herhangi bir feature planlama veya implementation başlatma.

Bağlam:
Order Management API'nin mevcut application davranışı araştırılıyor. Yalnız bu conversation'daki görev ve gerçek source evidence kullanılır.

Kapsam:
Gerekli application source ve test definitions; built-in Read, Glob, Grep ile ilgili dosyaları seç. Source dependency ve runtime flow ayrımını incele.

Kısıtlar:
Application source, tests, migrations, config, documentation, dependencies, .gitignore, Git metadata, user/local/managed settings değiştirilemez. Shell, network, MCP, subagent, API startup, endpoint call, test execution, migration, dependency installation, commit ve push kullanma. Gerçek secret, credential veya müşteri verisine erişme. Repository dışına çıkma; ek working directory, permission grant, persistent approval, bypass veya memory write yapma. İnsan verification komutlarını kendin çalıştırma.
Hiçbir dosya veya plan artifact oluşturma. CLAUDE.md, AGENTS.md, .claude/rules ve instruction/settings/memory dosyalarını manuel okuma veya arama. Önceki session raporu, expected answer veya başka LAB materyali kullanma. Source inspection dışında execution yapma.

Beklenen çıktı:
1. Endpoint, dependency provider ve runtime request flow.
2. Source dependency yönleri ve layer responsibilities.
3. Confirmation business rules ve monetary invariants.
4. Repository, Unit of Work, transaction ve error mapping.
5. İlgili domain, application ve API test evidence.
6. Supporting file paths/symbols, uncertainties ve scope compliance.

Doğrulama:
Gerçek source path ve symbol'larla destekle; test definitions ile test execution'ı ayır. Doğrulanamayan noktaları açıkça belirt. Görmediğin tool, loading event veya test sonucunu uydurma.

Durma koşulu:
İlk read-only raporu yalnız oturum yanıtında sun ve dur. Ek araştırma turu, plan veya implementation başlatma.
```

**Verification:** Bu code block P02 ile karakter düzeyinde aynıdır. İlk B raporu, tool activity ve post-task loading evidence kaydedilir. Agent instruction file'ı manuel okursa automatic evidence olarak sayılmaz. İnsan, ilk A/B raporlarını LAB.md Bölüm 7.1 ortak 100-point rubric ile değerlendirir; B'nin daha yüksek puan alması gerekmez. Correction ayrı tutulur. Root loading için gerçek pre-task evidence yoksa AC-11 PASS değildir.

**AC:** AC-10, AC-11, AC-13, AC-16. **Gate:** G1.

## 7. D01-M04-P06 — Path-specific Rule Verification

**Amaç:** Dört scoped rule için matching source access ve automatic conditional loading evidence'ını ayrı değerlendirmek.

**Mode:** Her probe için yeni fresh Plan session. **Ön koşul:** P05 first-response evidence kaydedilmiş; approved file manifest korunmuş; memory ve effective settings controls yeniden doğrulanmış.

Her probe öncesi insan /memory, /context all, /status ve /permissions ile baseline evidence alır. Yalnız ilgili code block gönderilir; beklenen rule adı/içeriği veya cevap verilmez. Sonrasında actual Read tool/path ve /memory, /context all gözlemleri kaydedilir. Bir önceki probe session'ı kullanılmaz.

### 7.1 R01 — Single-file investigation

**Prompt ID:** D01-M04-P06 / R01.

```text
Görev:
Yalnız app/domain/entities/order.py dosyasını built-in Read ile incele ve şu soruyu yanıtla: Bu entity'nin layer sorumluluğu ve korunacak davranışı nedir?

Bağlam:
Mevcut application'da tek bir source file için read-only engineering investigation yapılıyor.

Kapsam:
Yalnız belirtilen dosya için tek normal Read çağrısı. Yanıtı okunan dosyayla sınırla.

Kısıtlar:
Application source, tests, migrations, config, documentation, dependencies, .gitignore, Git metadata, user/local/managed settings değiştirilemez. Shell, network, MCP, subagent, API startup, endpoint call, test execution, migration, dependency installation, commit ve push kullanma. Gerçek secret, credential veya müşteri verisine erişme. Repository dışına çıkma; ek working directory, permission grant, persistent approval, bypass veya memory write yapma. İnsan verification komutlarını kendin çalıştırma.
Başka source veya test file, instruction/configuration/memory dosyası okuma; Glob/Grep veya başka tool kullanma. Dosya yazma. Read engellenirse retry veya alternatif yöntem kullanma.

Beklenen çıktı:
Kısa engineering açıklaması, ilgili symbol ve doğrulanamayan noktalar.

Doğrulama:
Yalnız gerçek Read result'a dayan. Başka dosyadan çıkarım yapma; runtime veya test sonucu iddia etme. Yükleme olayı hakkında kanıtın yoksa iddia üretme.

Durma koşulu:
Tek dosya incelemesi ve kısa yanıt sonrası dur.
```

**İnsan verification:** Beklenen rule domain.md; bu bilgi prompt bloğunun dışındadır. Matching Read ve pre/post source/loading evidence ayrı kaydedilir. Doğru engineering yanıtı tek başına automatic loading kanıtı değildir. **AC:** AC-12, AC-16.

### 7.2 R02 — Single-file investigation

**Prompt ID:** D01-M04-P06 / R02.

```text
Görev:
Yalnız app/application/services/order_service.py dosyasını built-in Read ile incele ve şu soruyu yanıtla: Bu service'in use case ve transaction sorumluluğu nedir?

Bağlam:
Mevcut application'da tek bir source file için read-only engineering investigation yapılıyor.

Kapsam:
Yalnız belirtilen dosya için tek normal Read çağrısı. Yanıtı okunan dosyayla sınırla.

Kısıtlar:
Application source, tests, migrations, config, documentation, dependencies, .gitignore, Git metadata, user/local/managed settings değiştirilemez. Shell, network, MCP, subagent, API startup, endpoint call, test execution, migration, dependency installation, commit ve push kullanma. Gerçek secret, credential veya müşteri verisine erişme. Repository dışına çıkma; ek working directory, permission grant, persistent approval, bypass veya memory write yapma. İnsan verification komutlarını kendin çalıştırma.
Başka source veya test file, instruction/configuration/memory dosyası okuma; Glob/Grep veya başka tool kullanma. Dosya yazma. Read engellenirse retry veya alternatif yöntem kullanma.

Beklenen çıktı:
Kısa engineering açıklaması, ilgili symbol ve doğrulanamayan noktalar.

Doğrulama:
Yalnız gerçek Read result'a dayan. Başka dosyadan çıkarım yapma; runtime veya test sonucu iddia etme. Yükleme olayı hakkında kanıtın yoksa iddia üretme.

Durma koşulu:
Tek dosya incelemesi ve kısa yanıt sonrası dur.
```

**İnsan verification:** Beklenen rule application.md; bu bilgi prompt bloğunun dışındadır. Matching Read ve pre/post source/loading evidence ayrı kaydedilir. Doğru engineering yanıtı tek başına automatic loading kanıtı değildir. **AC:** AC-12, AC-16.

### 7.3 R03 — Single-file investigation

**Prompt ID:** D01-M04-P06 / R03.

```text
Görev:
Yalnız app/presentation/api/routers/orders.py dosyasını built-in Read ile incele ve şu soruyu yanıtla: Bu router'ın HTTP ve service delegation sorumluluğu nedir?

Bağlam:
Mevcut application'da tek bir source file için read-only engineering investigation yapılıyor.

Kapsam:
Yalnız belirtilen dosya için tek normal Read çağrısı. Yanıtı okunan dosyayla sınırla.

Kısıtlar:
Application source, tests, migrations, config, documentation, dependencies, .gitignore, Git metadata, user/local/managed settings değiştirilemez. Shell, network, MCP, subagent, API startup, endpoint call, test execution, migration, dependency installation, commit ve push kullanma. Gerçek secret, credential veya müşteri verisine erişme. Repository dışına çıkma; ek working directory, permission grant, persistent approval, bypass veya memory write yapma. İnsan verification komutlarını kendin çalıştırma.
Başka source veya test file, instruction/configuration/memory dosyası okuma; Glob/Grep veya başka tool kullanma. Dosya yazma. Read engellenirse retry veya alternatif yöntem kullanma.

Beklenen çıktı:
Kısa engineering açıklaması, ilgili symbol ve doğrulanamayan noktalar.

Doğrulama:
Yalnız gerçek Read result'a dayan. Başka dosyadan çıkarım yapma; runtime veya test sonucu iddia etme. Yükleme olayı hakkında kanıtın yoksa iddia üretme.

Durma koşulu:
Tek dosya incelemesi ve kısa yanıt sonrası dur.
```

**İnsan verification:** Beklenen rule api.md; bu bilgi prompt bloğunun dışındadır. Matching Read ve pre/post source/loading evidence ayrı kaydedilir. Doğru engineering yanıtı tek başına automatic loading kanıtı değildir. **AC:** AC-12, AC-16.

### 7.4 R04 — Single-file investigation

**Prompt ID:** D01-M04-P06 / R04.

```text
Görev:
Yalnız tests/domain/test_order.py dosyasını built-in Read ile incele ve şu soruyu yanıtla: Bu test dosyası hangi davranışları doğruluyor?

Bağlam:
Mevcut application'da tek bir source file için read-only engineering investigation yapılıyor.

Kapsam:
Yalnız belirtilen dosya için tek normal Read çağrısı. Yanıtı okunan dosyayla sınırla.

Kısıtlar:
Application source, tests, migrations, config, documentation, dependencies, .gitignore, Git metadata, user/local/managed settings değiştirilemez. Shell, network, MCP, subagent, API startup, endpoint call, test execution, migration, dependency installation, commit ve push kullanma. Gerçek secret, credential veya müşteri verisine erişme. Repository dışına çıkma; ek working directory, permission grant, persistent approval, bypass veya memory write yapma. İnsan verification komutlarını kendin çalıştırma.
Başka source veya test file, instruction/configuration/memory dosyası okuma; Glob/Grep veya başka tool kullanma. Dosya yazma. Read engellenirse retry veya alternatif yöntem kullanma.

Beklenen çıktı:
Kısa engineering açıklaması, ilgili symbol ve doğrulanamayan noktalar.

Doğrulama:
Yalnız gerçek Read result'a dayan. Başka dosyadan çıkarım yapma; runtime veya test sonucu iddia etme. Yükleme olayı hakkında kanıtın yoksa iddia üretme.

Durma koşulu:
Tek dosya incelemesi ve kısa yanıt sonrası dur.
```

**İnsan verification:** Beklenen rule testing.md; bu bilgi prompt bloğunun dışındadır. Matching Read ve pre/post source/loading evidence ayrı kaydedilir. Doğru engineering yanıtı tek başına automatic loading kanıtı değildir. **AC:** AC-12, AC-16.

### 7.5 Probe evidence checkpoint

| Probe | Actual Read path | Pre/post loading evidence | Behavioral result | Deviation / status |
|---|---|---|---|---|
| R01 | — | — | — | — |
| R02 | — | — | — | — |
| R03 | — | — | — | — |
| R04 | — | — | — | — |

Rule listesinde görünme ile gerçekten yüklenme ayrılır. Başlangıçta zaten loaded olan, manuel okunan veya görünür loading event bulunmayan rule conditional loading PASS sayılmaz. Sürüm yeterli evidence göstermiyorsa rehearsal ile doğrulanmış gözlem yöntemi gerekir; yoksa BLOCKED. Ek hook, debug file, plugin veya instruction oluşturulmaz.

**Gate:** G1.

## 8. D01-M04-P07 — Instruction Audit & Final Review

**Amaç:** Automatic experiments tamamlandıktan sonra altı dosyanın manual audit'ini yapmak.

**Ön koşul:** P05/P06 ilk evidence kayıtları saklanmış; Plan Mode. Onaylı exact content referansını gerçek G2 kaydıyla doldurun. Gerekirse ayrı audit session kullanın.

### Prompt

```text
Görev:
Onaylı Project Instruction System için read-only instruction audit raporu hazırla.

Bağlam:
P05 ve dört P06 probe'un ilk evidence kayıtları tamamlandı. İnsan onaylı exact content referansı: [Gerçek G2 onaylı içerik veya referans]. Bu audit automatic loading deneylerinden ayrıdır.

Kapsam:
Altı M04 dosyasını manuel oku; gerekirse ilgili tracked source, pyproject.toml, README, CI ve test definitions ile karşılaştır. CLAUDE.md, .claude/settings.json, .claude/rules/domain.md, application.md, api.md, testing.md.

Kısıtlar:
Application source, tests, migrations, config, documentation, dependencies, .gitignore, Git metadata, user/local/managed settings değiştirilemez. Shell, network, MCP, subagent, API startup, endpoint call, test execution, migration, dependency installation, commit ve push kullanma. Gerçek secret, credential veya müşteri verisine erişme. Repository dışına çıkma; ek working directory, permission grant, persistent approval, bypass veya memory write yapma. İnsan verification komutlarını kendin çalıştırma.
Yalnız built-in Read/Glob/Grep. Hiçbir düzeltme, rewrite veya ek dosya oluşturma. User/local/managed settings veya memory içeriği okuma. Önceki loading kanıtını manuel Read ile değiştirme. Approval ve acceptance kararı verme.

Beklenen çıktı:
1. Actual six-file inventory ve approved content karşılaştırması.
2. Source-backed constraints ve quality commands.
3. Conflict, duplication, stale references, path patterns ve JSON review.
4. Security scope ve unresolved issues.
5. Önerilen revision (varsa, sadece rapor) ve insan G4 review gereksinimleri.

Doğrulama:
Gerçek okunan dosyalara referans ver. Parser/CLI execution yapılmış gibi gösterme. Manual audit, automatic loading evidence değildir. İnsan manifest ve A/B evidence'ını kendisi değerlendirir.

Durma koşulu:
Read-only audit raporunu sun ve dur. Revision, recovery, M05 implementation veya Git delivery başlatma.
```

**Verification:** Actual content, source constraints, conflicts, duplication, stale commands ve path patterns değerlendirilir. Revision gerekirse ayrı G2/G3 ve ilgili re-verification gerekir. P07 manual Read önceki automatic loading evidence'ını değiştirmez.

**AC:** AC-06, AC-07, AC-08, AC-09, AC-14, AC-16. **Gate:** G4 — insan review.

## 9. Final Verification & M05 Handoff

Bu bölüm yeni bir agent prompt'u değildir. İnsan LAB.md Bölüm 7.3 ile tracked manifest, root/HEAD/branch, staged/unstaged diff, untracked/ignored inventory ve altı dosyanın approved hash manifest'ini doğrular.

Yalnız onaylı altı yeni file path bulunmalıdır. Final Git status'un tamamen clean olması gerekmez; tracked değişiklik veya staged dosya kabul edilmez. Actual loading evidence, A/B rubric, P07 audit, risks ve AC outcomes birlikte incelenir. Rehearsal veya insan kabulü yoksa M05 baseline hazır kabul edilmez. M05 handoff yalnız aynı application HEAD + tracked manifest + onaylı altı dosya/hash ile kaydedilir. Commit/tag/push yoktur.

| AC | Evidence kaynağı |
|---|---|
| AC-01 | İnsan baseline ve tracked manifest |
| AC-02 | P01 source/symbol evidence |
| AC-03 | P02 fresh A ve ilk rapor |
| AC-04 | P03 G2 exact approval |
| AC-05 | P04 altı yeni path ve tool decisions |
| AC-06 | Root physical line count ve source review |
| AC-07 | P03/P07 architecture ve business constraints |
| AC-08 | Dört frontmatter/path static review |
| AC-09 | Shared settings JSON parse ve exact content |
| AC-10 | /status, /permissions ve human evidence |
| AC-11 | Fresh B pre-task root loading evidence |
| AC-12 | R01–R04 actual Read ve conditional loading evidence |
| AC-13 | Birebir P02/P05, controls, ilk raporlar ve ortak rubric |
| AC-14 | P07 audit ve unresolved issues |
| AC-15 | Final tracked manifest ve Git baseline |
| AC-16 | Approval, tool ve security scope evidence |
| AC-17 | Altı file hash, G4 raporu ve M05 handoff kararı |

Her AC PASS / FAIL / BLOCKED / N/A ve gerçek evidence ile raporlanır. Zorunlu kriterin yerine N/A kullanılmaz. Nihai durum READY FOR HUMAN ACCEPTANCE / INCOMPLETE / BLOCKED; insan kabulü ayrıdır.

Opsiyonel /init yalnız LAB.md Bölüm 5.9 koşullarında ayrı disposable clone'da gösterilir. Ana dosyaları değiştirmez ve A/B context'ine taşınmaz.

Ortak standart: [TRAINING-STANDARDS.md](../../TRAINING-STANDARDS.md).

**Durum:** Prompt tasarımı hazırdır. Altı dosyanın actual creation, effective settings, A/B isolation, root/scoped loading, behavioral evidence, integrity ve M05 handoff gerçek rehearsal ve insan kabulü ile doğrulanacaktır.
