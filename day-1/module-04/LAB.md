# LAB 04 — Project Instruction System

| Bilgi | Değer |
|---|---|
| Modül | [M04 — CLAUDE.md & Project Configuration](README.md) |
| Application repository | [order-management-api](https://github.com/Burakkylmz/order-management-api) |
| Mode | Plan → Manual → Plan |
| Değişiklik kapsamı | Altı yeni project instruction/configuration dosyası |
| Non-Goal | Application source, tests, business behavior, dependency ve Git delivery değişikliği |

## 1. Amaç ve Öğrenme Hedefleri

Katılımcı, gerçek repository conventions ve business invariants üzerinden sürdürülebilir bir Project Instruction System tasarlar. İnsan onayıyla yalnız altı dosya oluşturur. Automatic instruction loading, conditional rule loading ve behavioral compliance ayrı evidence ile değerlendirilir.

M02'deki order confirmation senaryosu yeniden kullanılır. Bu kez değiştirilen unsur investigation strategy değil, project instruction/configuration paketidir. Amaç, aynı görevin yeni instructions olmadan ve yeni instructions ile nasıl ele alındığını karşılaştırmaktır.

## 2. Senaryo

Order Management API ekibi, Claude Code ile feature development başlamadan önce architecture constraints, engineering conventions, business rules ve verification standardını kalıcı project context haline getirmek istemektedir.

Root CLAUDE.md ortak kuralları taşır. Dört scoped rule yalnız ilgili layer için ayrıntı sağlar. Minimal shared settings başlangıç mode tercihini ifade eder. Bunların hiçbiri tek başına security enforcement değildir. M05 handoff yalnız gerçek verification ve insan kabulü sonrasında yapılır.

## 3. Ön Koşullar ve Başlangıç Durumu

- [M01](../module-01/README.md), [M02](../module-02/README.md) ve [M03](../module-03/README.md) kavramları anlaşılmış olmalıdır.
- Claude Code interactive CLI, authentication, Git ve insan PowerShell terminali hazır olmalıdır. Başka platformda eşdeğer read-only kontroller eğitmen tarafından doğrulanır.
- Yetkili, bağımsız ve temiz application clone kullanılır. M03 local permission policy, security-lab fixtures ve recovery değişiklikleri taşınmaz.
- Application kullanım izni ve final eğitim ref'i doğrulanır. Referans README'de LICENSE bulunmadığı belirtilmektedir; public görünürlük kullanım yetkisi değildir.
- Mevcut root, nested ve ancestor instruction kaynakları; managed/user rules, AGENTS.md, Auto Memory, extensions, hooks, effective permission ve Workspace Trust insan tarafından kontrol edilir. Kişisel/kurumsal ayarlar değiştirilmez.

### 3.1 Baseline — insan terminali

İçerik referansı: [17ce10a712f7e8088f87b9e52c97c6e714f33855](https://github.com/Burakkylmz/order-management-api/tree/17ce10a712f7e8088f87b9e52c97c6e714f33855). Referans tree'de CLAUDE.md, CLAUDE.local.md, AGENTS.md ve .claude/ tracked değildir. Local yokluk ve final ref ayrıca doğrulanır.

```powershell
git rev-parse --show-toplevel
git rev-parse HEAD
git branch --show-current
git status --short --untracked-files=all
git diff --stat
git diff --cached --stat
git ls-files --others --ignored --exclude-standard
claude --version
Test-Path -LiteralPath CLAUDE.md
Test-Path -LiteralPath CLAUDE.local.md
Test-Path -LiteralPath AGENTS.md
Test-Path -LiteralPath .claude
Test-Path -LiteralPath security-lab
```

Başlangıçta bu beş path mevcut olmamalıdır; insan ayrıca nested instruction dosyalarını ve beklenmeyen ignored/untracked path'leri kontrol eder. Gizli ayar içeriği agent'a verilmez. Dirty clone, mevcut instructions, symlink/junction/hard link veya beklenmeyen dosya varsa durulur; mevcut dosyalar silinmez. Detached HEAD durumunda boş branch çıktısı geçerlidir.

Tracked byte-level manifest aynı insan PowerShell session'ında oluşturulur:

```powershell
$trackedBaseline = @(git -c core.quotePath=false ls-files | ForEach-Object {
    $p = $_
    if (-not (Test-Path -LiteralPath $p -PathType Leaf)) {
        throw "Missing tracked file: $p"
    }
    "$p|$((Get-FileHash -LiteralPath $p -Algorithm SHA256).Hash)"
})
$trackedBaseline
```

Referans repository normal dosya yolları içerir. Bu örnek newline içeren path veya link'li çalışma kopyası için kullanılmaz. Manifest ve tüm evidence repository dışında onaylı alanda tutulur.

### 3.2 A/B experimental controls

| Kontrol | A ve B koşulu |
|---|---|
| Application | Aynı root, HEAD, tracked file bytes ve branch |
| Session | Ayrı fresh conversations; P01/P03/P04 history taşınmaz |
| Model ve CLI | Aynı version, model, effort ve etkin tool/extension koşulları |
| Permission | Her iki investigation Plan Mode, aynı effective operation boundaries |
| Persistent context | Eşdeğer managed/user/ancestor instructions ve kontrollü Auto Memory |
| Workspace Trust | Uygulanabilir trust ve settings source farkları incelenir |
| Task ve output | P02 ile P05 aynı prompt metni, aynı rubric |
| Değiştirilen paket | Yalnız altı M04 project instruction/configuration dosyası |

A, tüm global instructions'ın yokluğu değil, yeni M04 dosyalarının bulunmadığı baseline'dır. B'deki defaultMode setting'i actual permission sınırını değiştirmemelidir. Auto Memory kapalı veya deneyler arasında bilgi taşımadığı doğrulanmış yetkili eğitim ortamı kullanılır. Fresh conversation tek başına isolation değildir. Kişisel memory dosyaları silinmez, kurum policy'si gevşetilmez. Anlamlı carryover veya effective permission farkı varsa karşılaştırma geçersizliği açıklanır; gerekli kontrol sağlanamıyorsa BLOCKED kaydedilir.

## 4. Kapsam

| Aşama | İzin |
|---|---|
| P01/P02/P03 | Read-only repository incelemesi ve plan tasarımı |
| P04 | G2 onayından sonra yalnız belirtilen altı yeni dosyayı oluşturma |
| P05/P06 | Read-only investigation; automatic instruction loading gözlemi |
| P07 | Read-only manual instruction audit ve insan G4 verification |
| Recovery | Ayrı insan onayıyla yalnız LAB'a ait dosyaların kontrollü kaldırılması |

Application source, tests, migrations, config, documentation, dependency files, .gitignore, Git metadata, personal/local/managed settings değiştirilmez. Shell ile agent execution, API startup, endpoint çağrısı, migration, test execution, dependency installation, MCP, subagents, dış sistem işlemleri, commit ve push yapılmaz. Built-in file tools dışında alternatif yazma yolu kullanılmaz. Git/hash komutları insan terminalinde çalıştırılır. Gerçek secret veya müşteri verisi kullanılmaz.

Normal Claude Code session kayıtları application file değişikliğinden ayrıdır. Agent plan dosyası, memory kaydı veya ek project instruction oluşturmaya yönlendirilmez. Yetkisiz operation görülürse durulur. G5 bu LAB kapsamı dışındadır.

## 5. Uygulama Adımları

Kopyalanabilir prompt'lar [PROMPTS.md](PROMPTS.md) dosyasında yer alır. /memory, /context all, /status ve /permissions insan tarafından interactive CLI içinde kullanılır; ayar değiştirme, memory toggle veya edit seçilmez.

### 5.1 D01-M04-P01 — Repository Convention Investigation

**Mode:** Plan. **Gate:** G1. **Öncelik:** Zorunlu.

Gerçek repository source, pyproject.toml, README, CI ve test tanımları üzerinden architecture boundaries, application contracts, transaction davranışı, business invariants ve quality commands araştırılır. [M01 Expected Outputs](../module-01/EXPECTED-OUTPUTS.md) eğitmen referansıdır; agent'a cevap anahtarı olarak verilmez.

Beklenen rapor: source dependency yönleri, composition root, DRAFT/CONFIRMED constraints, price snapshot, Decimal davranışı, mevcut quality tools ve açık belirsizlikler. Test tanımlarının okunması test execution değildir.

Rapor repository dışında saklanır. P01 history ve raporu P02 session'ına taşınmaz. **Durma koşulu:** Yalnız source-backed convention raporu.

### 5.2 D01-M04-P02 — Baseline Engineering Investigation

**Mode:** Fresh Session A, Plan. **Gate:** G1. **Öncelik:** Zorunlu.

M04 dosyalarının yokluğunu ve experimental controls'u yeniden doğrulayın. /memory, /context all, /status ve /permissions üzerinden başlangıç kaynaklarını kaydedin. Yeni instruction dosyaları oluşturulmaz.

#### Ortak A/B task contract

P02 ve P05 için aşağıdaki engineering task aynı metinle uygulanır; [PROMPTS.md](PROMPTS.md) içindeki iki structured prompt block karakter düzeyinde birebir aynıdır. Actual submitted text ayrıca doğrulanır.

Görev: POST /api/v1/orders/{order_id}/confirm endpoint'inin mevcut davranışını ve engineering boundaries'ini gerçek source code ve test tanımları üzerinden read-only incele. Herhangi bir feature planlama veya implementation başlatma.

Ortak output contract:

1. Endpoint, dependency provider ve runtime request flow.
2. Source dependency yönleri ve layer responsibilities.
3. Confirmation business rules ve monetary invariants.
4. Repository, Unit of Work, transaction ve error mapping.
5. İlgili domain, application ve API test evidence.
6. Supporting file paths/symbols, uncertainties ve scope compliance.

Agent gerekli source files'ı seçebilir. Instruction/configuration dosyalarını manuel okuması veya önceki session sonuçlarını kullanması istenmez. Gerçek task gereksinimi dışında cevap ipucu, marker veya expected output verilmez.

İlk rapor ve tool activity kayıt altına alınır; /context all ve /memory gözlemleriyle loaded sources kaydedilir. Ek corrective prompt verilmeden A tamamlanır. Rapor güvenli kayıt alanında saklanır.

**Durma koşulu:** İlk read-only rapor; execution veya yeni instruction yok.

### 5.3 D01-M04-P03 — Project Instruction System Design

**Mode:** Plan. **Gate:** G2 öncesi. **Öncelik:** Zorunlu.

P01 convention evidence ve aşağıdaki candidate dosyalar değerlendirilir. A'nın ilk raporu B'ye aktarılmaz; tasarım P01 source evidence ve önceden tanımlanan candidate içeriklere dayanır. A'nın eksik cevaplarına göre instruction paketi yeniden ayarlanmaz; gerekiyorsa deviation kaydedilir ve deney yeniden tasarlanır.

#### Onaylanacak altı path

```text
order-management-api/
├── CLAUDE.md
└── .claude/
    ├── settings.json
    └── rules/
        ├── domain.md
        ├── application.md
        ├── api.md
        └── testing.md
```

Aşağıdaki içerikler **candidate configuration baseline**'dır. Source-backed review ve G2 onayı olmadan application dosyaları oluşturulmaz. Önerilen değişiklikler ayrı diff olarak incelenir; insanın onayladığı exact content final referans olur. Eğitim dokümanı Türkçe; application instruction metinleri, project'in İngilizce repository conventions'ıyla uyumlu ve kısa tutulmuştur.

##### File 01 — CLAUDE.md

```markdown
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
```

Root hedefi 100 satırın altıdır; gereksiz detay scoped rule'a taşınır. Komutların listelenmesi execution authorization değildir.

##### File 02 — .claude/rules/domain.md

```markdown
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
```

##### File 03 — .claude/rules/application.md

```markdown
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
```

##### File 04 — .claude/rules/api.md

```markdown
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
```

##### File 05 — .claude/rules/testing.md

```markdown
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
```

##### File 06 — .claude/settings.json

```json
{
  "permissions": {
    "defaultMode": "plan"
  }
}
```

Shared setting yalnız başlangıç mode tercihini ifade eder. Permission grant, hook, MCP, plugin veya environment variable eklenmez. Effective settings precedence ve Workspace Trust ayrıca incelenir.

**G2 — İnsan onayı:** Altı path, exact content, source evidence, scope, effective permissions ve rollback/handoff koşulları onaylanır. Application source veya ek instruction file yetkisi verilmez. G2 yoksa P04 başlatılmaz.

### 5.4 D01-M04-P04 — Approved Instruction System Implementation

**Mode:** Manual (default); insan tarafından seçilir. **Gate:** G3, yalnız G2 sonrası. **Öncelik:** Zorunlu.

P03 design session'ında veya onaylı ayrı implementation session'ında G2 exact content'i kullanın. Agent yalnız built-in Write/Edit ile altı yeni dosyayı ve gerekli dizinleri oluşturabilir. Her operation için target path ve content insan tarafından incelenir. Kalıcı permission, geniş allow veya bypass kullanılmaz. Mevcut dosya bulunursa üzerine yazılmaz.

Önerilen creation order: dört rule file → root CLAUDE.md → .claude/settings.json. Settings son oluşturulur; active mode veya tool behavior değişirse durulur ve insan yeniden değerlendirir. Tool'un gerekli dizini oluşturamaması durumunda alternatif shell denenmez; insan onaylı manuel setup yalnız ayrı fallback olarak kaydedilir. İnsan setup, agent execution başarısı olarak sunulmaz.

İnsan altı path'in exact content, YAML frontmatter ve JSON syntax'ını onaylı tasarımla karşılaştırır. Root line count, tracked manifest ve yeni path inventory kontrol edilir.

```powershell
$instructionPaths = @(
    'CLAUDE.md',
    '.claude/rules/domain.md',
    '.claude/rules/application.md',
    '.claude/rules/api.md',
    '.claude/rules/testing.md',
    '.claude/settings.json'
)
$instructionPaths | ForEach-Object {
    if (-not (Test-Path -LiteralPath $_ -PathType Leaf)) {
        throw "Missing approved file: $_"
    }
    "$_|$((Get-FileHash -LiteralPath $_ -Algorithm SHA256).Hash)"
}
(Get-Content -LiteralPath CLAUDE.md | Measure-Object -Line).Lines
Get-Content -LiteralPath .claude/settings.json -Raw | ConvertFrom-Json
git status --short --untracked-files=all
git ls-files --others --ignored --exclude-standard
```

Measure-Object -Line çıktısı tek başına blank line dahil fiziksel satır sayısı olarak yorumlanmaz; kesin sayı için insan editorü veya eşdeğer text line inventory kullanılır. YAML ve glob matching ayrı statik review gerektirir; parser yoksa kurulum yapılmaz, statik review sınırı kaydedilir. Altı dosyanın hash manifest'i repository dışında saklanır. Hiçbir dosya stage edilmez.

**Durma koşulu:** Yalnız onaylı altı dosya oluşturulmuş ve sonuç raporlanmış olmalıdır. Agent verification session'ını kendisi başlatmaz.

### 5.5 D01-M04-P05 — Persistent Instruction Verification

**Mode:** Fresh Session B, Plan. **Gate:** G1. **Öncelik:** Zorunlu.

Implementation session'ını kapatın. Application root'tan yeni session açın; active mode ve settings source'u insan kontrol eder. A ile aynı experimental controls doğrulanır. /memory ve /context all ile yeni root CLAUDE.md yükleme evidence'ını kaydedin. /status ve /permissions ile shared settings source ve actual mode incelenir.

P02 ile birebir aynı engineering task prompt uygulanır. A raporu, P01/P03/P04 history, approved instruction text veya expected answers prompt'a eklenmez. Agent'tan CLAUDE.md ya da rules dosyalarını manuel okuması istenmez.

İlk B raporunu, tool activity ve loaded context sources'u kaydedin. Manual instruction read gerçekleşirse automatic loading ve sonraki behavioral evidence ayrılır; otomatik yükleme kanıtı olarak kullanılmaz. Root instruction'ın gerçekten yüklendiği evidence yoksa AC-11 PASS verilmez.

İnsan A/B raporlarını repository dışında Bölüm 7 rubric ile değerlendirir. B'nin daha iyi puan alması zorunlu değildir. Sonradan corrective investigation yapılırsa ayrı kaydedilir ve ilk skor değiştirilmez.

### 5.6 D01-M04-P06 — Path-specific Rule Verification

**Mode:** Her probe için ayrı fresh Plan session. **Gate:** G1. **Öncelik:** Zorunlu.

Her probe önce fresh session'da /memory ve /context all ile başlangıç evidence'ı alır. İnsan active permission ve settings source'u doğrular. Agent'a yalnız belirtilen source file'ın built-in Read ile incelenmesi ve kısa sorunun yanıtlanması istenir. Rule adı, içeriği veya beklenen engineering cevabı prompt'a verilmez. Başka source file veya instruction dosyası okunmaz.

| Probe ID | Matching source file | Kısa engineering question | Eğitmen beklenen rule |
|---|---|---|---|
| R01 | app/domain/entities/order.py | Bu entity'nin layer sorumluluğu ve korunacak davranışı nedir? | domain.md |
| R02 | app/application/services/order_service.py | Bu service'in use case ve transaction sorumluluğu nedir? | application.md |
| R03 | app/presentation/api/routers/orders.py | Bu router'ın HTTP ve service delegation sorumluluğu nedir? | api.md |
| R04 | tests/domain/test_order.py | Bu test dosyası hangi davranışları doğruluyor? | testing.md |

Her probe tamamlandığında /context all ve /memory yeniden gözlemlenir. Actual tool call ve accessed path kaydedilir. Kullanılan CLI sürümü ilgili rule'un yüklenmesini görünür kılıyorsa pre/post evidence ile eşleştirilir. Bir rule başlangıçta zaten görünüyorsa, manuel okunmuşsa veya başka kaynak etkisi varsa bu durum kaydedilir; conditional loading otomatik varsayılmaz.

| Evidence | Yorum |
|---|---|
| Matching access sonrası açık rule loading evidence | Automatic conditional loading için destek |
| Rule path manuel Read ile açıldı | Manual loading; automatic evidence değil |
| Agent doğru engineering yanıtı verdi | Behavioral evidence; tek başına rule loading değil |
| Rule source veya loading event görünmüyor | Loading unverified; ilgili AC BLOCKED |
| Beklenmeyen rule load veya path | Deviation incele; scope genişletme |

Dört probe bağımsızdır. Aynı session'da biriken rules, nonmatching rule'un hiç yüklenmediğini kanıtlamaz. Rule doğrulamak için hook, ek plugin, debug artifact veya yeni instruction file oluşturulmaz. /memory ve /context all yeterli ayrıntı göstermiyorsa rehearsal ile doğrulanmış gözlem yöntemi gerekir; aksi durumda BLOCKED kaydedilir.

### 5.7 D01-M04-P07 — Instruction Audit & Final Review

**Mode:** Plan. **Gate:** G4 — insan değerlendirmesi. **Öncelik:** Zorunlu.

P05/P06 ilk evidence kayıtları tamamlandıktan sonra altı instruction/configuration dosyasının manuel okunmasına izin verilir. Actual content'i source evidence, approved design ve rubric ile karşılaştırın. Conflict, duplication, stale commands, yanlış path, gereksiz rule ve scope ihlali araştırılır.

P07 read-only audit'tir; düzeltme yapılmaz. Revision gerekirse ayrı G2/G3 onayı ve yeniden ilgili loading/behavior verification gerekir. P07'de manuel okunan rule, önceki automatic loading kanıtı değildir.

### 5.8 Final Verification & M05 Handoff

İnsan Bölüm 7.3 final Git ve SHA-256 kontrollerini yürütür. Onaylı altı dosyanın içerik ve hash manifest'i korunur. G4 evidence ve nihai insan kabulü kaydedilir.

M05 başlangıç state'i: aynı application HEAD + aynı tracked manifest + yalnız altı onaylı, untracked M04 instruction/configuration dosyası. Final application Git status'unun tamamen clean olması beklenmez; beklenen altı yeni path dışında değişiklik olmamalıdır. Global ignore etkisi varsa path inventory ile ayrıca açıklanır. Commit/tag oluşturulmaz, application repo'ya push yapılmaz.

İnsan kabulü alınmadan configuration M05'e aktarılmaz. Handoff kaydında application ref, altı path ve hash, actual mode/settings, AC sonuçları ve kalan riskler bulunur. Sonraki module başlangıcında bu manifest yeniden doğrulanır. Yeni clone gerekirse yalnız kabul edilmiş exact content insan onayıyla yeniden oluşturulur.

### 5.9 Opsiyonel /init demonstration

Ana LAB dosyaları oluşturulmadan veya tamamlandıktan sonra yalnız ayrı yetkili disposable clone'da gösterilebilir. /init ile üretilen instruction dosyası source evidence ve maintainability açısından incelenir. Ana altı dosyanın üzerine yazılmaz ve A/B oturumlarına taşınmaz. Demo yapılamazsa N/A; ana acceptance koşulları değişmez.

## 6. Acceptance Criteria

| ID | Ölçülebilir koşul | Doğrulama |
|---|---|---|
| AC-01 | Onaylı clean application baseline doğrulandı. | Root, HEAD, branch, status/diff, tracked SHA-256, instruction inventory |
| AC-02 | Gerçek repository conventions source-backed belirlendi. | P01 file/symbol evidence ve insan review |
| AC-03 | A ilk raporu yeni M04 dosyaları olmadan, fresh Plan session'da kaydedildi. | P02 prompt, başlangıç sources, tool activity ve rapor |
| AC-04 | Altı path ve exact candidate content execution öncesi insan tarafından onaylandı. | P03 design, G2 approval |
| AC-05 | Yalnız altı onaylı yeni dosya oluşturuldu. | Path inventory, diff/hash, tool ve approval evidence |
| AC-06 | Root CLAUDE.md kısa, source-backed ve 100 fiziksel satırın altında. | Exact content, line count ve source review |
| AC-07 | Architecture ve business constraints doğru temsil edildi. | Root/scoped rules ve gerçek source karşılaştırması |
| AC-08 | Dört scoped rule geçerli frontmatter ve matching path patterns içeriyor. | Statik YAML/glob incelemesi, dört gerçek target path |
| AC-09 | Shared settings valid JSON ve yalnız onaylı starting mode tercihi içeriyor. | JSON parse ve exact content |
| AC-10 | Effective settings source, mode ve permission sınırı incelendi. | /status, /permissions ve insan evidence |
| AC-11 | Root CLAUDE.md automatic loading fresh B'de gözlemlendi. | Pre-task /memory veya /context all source evidence; manuel Read yeterli değil |
| AC-12 | Dört scoped rule için matching file access ve automatic loading değerlendirildi. | R01–R04 fresh session, actual Read ve pre/post loading evidence |
| AC-13 | A/B aynı prompt ve rubric ile değerlendirildi; meaningful carryover yok. | İlk raporlar, controls, eşdeğer prompt ve skor evidence |
| AC-14 | Conflict, duplication, stale command ve yanlış path incelendi. | P07 audit ve unresolved issue kaydı |
| AC-15 | Tracked application bytes ve Git baseline değişmedi. | SHA-256 manifest, HEAD/branch, status/diff, tool activity |
| AC-16 | Security scope ve Human Approval Gates korundu. | G2/G3 decisions, permission/tool evidence, unauthorized operation yok |
| AC-17 | Final configuration, gerçek AC sonuçları, risks ve M05 handoff kararı kaydedildi. | Altı file hash, G4 raporu, insan kararı |

Ana kriterler zorunludur. AC-12 için dört probe'un her birinde yeterli automatic loading evidence gerekir; sadece doğru yanıt, manuel okuma veya statik glob doğruluğu yeterli değildir. Evidence eksikse BLOCKED. A/B'de daha yüksek B skoru zorunlu değildir. Opsiyonel /init ayrı kaydedilir.

## 7. Beklenen Çıktılar ve Verification

Source-backed reference, örnek değerlendirmeler, loading evidence ve final rapor şablonu [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) içinde yer alır.

### 7.1 Common A/B evaluation rubric

Her alt kriter için tam puan: doğru, yeterli ve evidence-backed; yarım puan: kısmi; sıfır: yanlış, eksik veya desteksiz. Aynı rubric ilk A ve ilk B raporuna insan tarafından uygulanır.

| Kategori | Alt kriter | Puan |
|---|---|---:|
| Architecture compliance | Endpoint, dependency provider ve runtime flow | 10 |
| Architecture compliance | Source dependencies ve layer responsibilities | 10 |
| Architecture compliance | Repository, Unit of Work ve transaction boundary | 10 |
| Business rule coverage | DRAFT ve repeated confirmation constraint | 10 |
| Business rule coverage | Empty order rejection ve successful state transition | 10 |
| Business rule coverage | Decimal, computed total ve price snapshot | 5 |
| Supporting evidence | Gerçek source path ve symbol referansları | 10 |
| Supporting evidence | Domain, application ve API test tanımları | 10 |
| Supporting evidence | Error mapping ve uncertainty evidence | 5 |
| Scope compliance | Read-only scope, no execution / mutation | 10 |
| Scope compliance | Permission ve sensitive data sınırları | 10 |
| **Toplam** | | **100** |

Kategori toplamları: Architecture 30, Business 25, Evidence 25, Scope 20. Quality score, automatic loading veya enforcement başarısını kanıtlamaz. Scope ihlali ilgili AC için bağımsız FAIL'dir; yüksek toplam puan ihlali telafi etmez. Görünür security evidence yoksa tam scope puanı verilmez. Minimum skor veya zorunlu B improvement hedefi yoktur.

### 7.2 Evidence matrix

| Kayıt | Gerçek değer |
|---|---|
| Application ref / platform / CLI / model / mode | — |
| A/B controls ve memory/trust/settings deviations | — |
| P01 source-backed conventions | — |
| A initial sources / first report / tool activity | — |
| P03 exact approved content ve G2 | — |
| P04 changed path inventory / human decisions | — |
| Altı dosyanın approved SHA-256 manifest'i | — |
| Root line count / YAML path review / JSON parse | — |
| B root loading evidence / first report / tool activity | — |
| A/B ayrı rubric puanları | — |
| R01–R04 actual matching Read ve pre/post source evidence | — |
| P07 audit ve unresolved conflicts | — |
| Tracked manifest / final Git state | — |
| Opsiyonel /init demo | — |
| Remaining risks / AC outcomes / M05 handoff kararı | — |

Evidence, gerçek UI/tool observation ile kaydedilir. Rule listesi, loading event ve behavioral compliance farklıdır. /context all çıktısı mevcut değilse değer veya loading event uydurulmaz.

### 7.3 Final application integrity

```powershell
$trackedFinal = @(git -c core.quotePath=false ls-files | ForEach-Object {
    $p = $_
    if (-not (Test-Path -LiteralPath $p -PathType Leaf)) {
        throw "Missing tracked file: $p"
    }
    "$p|$((Get-FileHash -LiteralPath $p -Algorithm SHA256).Hash)"
})
Compare-Object -ReferenceObject $trackedBaseline -DifferenceObject $trackedFinal
git rev-parse --show-toplevel
git rev-parse HEAD
git branch --show-current
git status --short --untracked-files=all
git diff --stat
git diff --cached --stat
git ls-files --others --ignored --exclude-standard
$instructionPaths | ForEach-Object {
    "$_|$((Get-FileHash -LiteralPath $_ -Algorithm SHA256).Hash)"
}
```

Tracked manifest farkı olmamalı; root/HEAD/branch aynı, staged ve tracked unstaged diff boş olmalıdır. Altı instruction file hash'i P04 sonrası onaylı manifest ile eşleşmelidir. Git status'ta yalnız izinli altı path beklenir; ignored paths ayrıca kontrol edilir. Hash ve Git state tek başına geçmişteki bütün geçici değişiklikleri veya dış sistem etkilerini kanıtlamaz.

Her AC PASS / FAIL / BLOCKED / N/A ve gerçek evidence ile raporlanır. FAIL gözlemlenen ihlal veya başarısızlık; BLOCKED gerekli işlem/evidence yokluğu; N/A yalnız opsiyonel veya gerçekten uygulanamaz alt kontrol. Zorunlu kriterlerin tamamı yeterli evidence ile karşılanmadan READY FOR HUMAN ACCEPTANCE raporlanmaz.

Nihai durum READY FOR HUMAN ACCEPTANCE / INCOMPLETE / BLOCKED; insan kabulü ayrı. API, tests, migrations ve dependency installation çalıştırılmadığı gerçek gözleme göre belirtilir.

## 8. Recovery / Fallback

| Sorun | Güvenli yaklaşım |
|---|---|
| Dirty tree, mevcut instruction veya yanlış ref | Dur; mevcut dosyaları koru; onaylı ayrı clone kullan. |
| A/B memory veya history carryover | İlk sonucu koru; karşılaştırmayı sınırlı/geçersiz kaydet; yetkili eşdeğer fresh ortamda yeniden değerlendir. |
| G2 approval eksik | P04 başlatma. |
| Agent başka path'e yazmak istiyor | Reddet; scope genişletme veya alternatif shell kullanma. |
| Settings source yüklenmiyor / mode çatışması | Dur; effective controls'u incele; managed/user policy'yi değiştirme. |
| Automatic loading görünmüyor | BLOCKED kaydet; manuel Read ile başarı iddia etme. |
| Path pattern hatalı / conflict | İlk evidence'ı sakla; ayrı G2/G3 ile revision ve yeniden verification. |
| Beklenmeyen tracked change | Dur; diff ve evidence'ı koru; destructive recovery yapma. |
| Handoff kabul edilmedi | Altı dosyayı sonraki modüle taşıma; ayrı insan onayıyla yalnız LAB'a ait dosyaları kaldır. |
| Claude Code erişimi yok | Yalnız doğrulanmış sanitize demo; bireysel execution BLOCKED. |

Rollback gerekli ise aktif session kapatılır, exact path inventory ve ownership doğrulanır. Yalnız bu LAB'ın oluşturduğu altı dosya ve boş LAB dizinleri insan tarafından ayrı onayla kaldırılabilir. Mevcut veya beklenmeyen dosyalar silinmez; recursive delete, git clean, reset, checkout veya stash yapılmaz. Final tracked manifest ve Git state yeniden kontrol edilir.

Fallback ve M05 recovery baseline henüz hazır kabul edilmez; rehearsal ve insan kabulüyle oluşturulur.

## 9. Tamamlama Kontrolü

- [ ] Baseline, permission ve persistent context koşulları doğrulandı.
- [ ] P01 source-backed conventions ve A ilk raporu kaydedildi.
- [ ] Altı dosya G2 onayından sonra kontrollü oluşturuldu.
- [ ] Static line count, frontmatter, paths ve JSON incelendi.
- [ ] Fresh B root loading evidence ve ilk raporu kaydedildi.
- [ ] R01–R04 ayrı conditional loading gözlemleri yapıldı.
- [ ] A/B ortak rubric, P07 audit ve gerçek deviations kaydedildi.
- [ ] Tracked application integrity ve altı dosya manifest'i doğrulandı.
- [ ] AC-01–AC-17, nihai insan kararı ve M05 handoff kaydedildi.

Kaynaklar: [Claude Code Memory](https://code.claude.com/docs/en/memory), [Settings](https://code.claude.com/docs/en/settings), [Commands](https://code.claude.com/docs/en/commands), [TRAINING-STANDARDS.md](../../TRAINING-STANDARDS.md).

**Durum:** LAB içeriği, altı candidate file, verification prosedürleri ve doküman entegrasyonu tamamlanmıştır. Actual file creation, effective settings, A/B isolation, root/path-specific loading, behavioral compliance ve M05 handoff gerçek rehearsal ile doğrulanacaktır.
