# M10 — Training Mode: Integrated Order Cancellation Project

Canlı eğitim için doğrudan copy-paste akışı. Formal capstone ve governance: [PROMPTS.md](PROMPTS.md). Bu alternatif, M04–M09 evidence/handoff zincirini zorunlu tutmaz; tam governance acceptance veya production readiness kanıtı değildir.

**Başlangıç:** Disposable, synthetic-only `order-management-api` clone'u, mevcut uv/.venv, Claude Code CLI ve Git. İnsan kullanım iznini, root/branch'i, `git status --short`, effective permissions, test isolation ve mevcut configuration'ı kontrol eder. Default/dev/production DB kullanılmaz. M08 demo Hook'u aktif olmamalıdır. Önceki M05 discount yoksa mevcut cancellation öncesi baseline ile çalış; varsa discount davranışını koru. Mevcut migration head'i source'dan tespit et; seeding revision dahil hiçbir eski revision'ı değiştirme. Beklenmeyen tracked değişiklik varsa dur. No bypass, persistent grants, network, dependency installation veya remote Git delivery.

## P00 — Optional live MCP requirement retrieval

M09 Training Mode kurulmuşsa aynı PowerShell terminalinden M09'da üretilen config ile fresh MCP session aç ve [M09 P03](../module-09/TRAINING-PROMPTS.md#p03--ticket-retrieval) bloğunu doğrudan çalıştır. Gerçek OMS-101 sonucu ile aşağıdaki business contract'ı karşılaştır; ticket PROPOSED durumundadır, onay değildir. MCP yoksa bu adımı atla ve live retrieval NOT RUN olarak değerlendir. MCP session'ı kapat, process'in sonlandığını doğrula. P01 için yeni normal Plan session aç.

## P01 — Requirement & Implementation Plan (Plan Mode)

```text
Senior Software Engineer olarak Order Management API'ye Order Cancellation feature'ı için source-backed implementation plan hazırla. Bu eğitim senaryosunda business contract aşağıdaki gibidir; external ticket retrieval gerçekleştiğini varsayma.

BR-01: CANCELLED order status ekle.
BR-02/03/04: DRAFT (empty dahil) ve CONFIRMED orders iptal edilebilir.
BR-05/06: CANCELLED terminal state'tir; tekrar cancellation idempotent no-op'tur.
BR-07–12: CANCELLED order confirm, customer change, item add, quantity update, item removal ve delete işlemlerini reddeder; same-value mutation da reddedilir.
BR-13/14: Cancelled orders mevcut read operations ile erişilebilir; order/item identity, price snapshot ve monetary totals korunur.
BR-15/16: İlk cancellation existing persistence mekanizmasıyla updated_at değiştirir; tekrar cancellation timestamp'i değiştirmez.
BR-17: Discount feature gerçekten mevcutsa values/calculation korunur ve cancelled order discount mutation reddedilir. Discount yoksa oluşturma.
BR-18: Refund, inventory, shipment ve external operation yok.

API: POST /api/v1/orders/{order_id}/cancel, body gerektirmez, existing OrderDetailResponse kullanır. İlk/tekrar cancellation 200; unknown order 404 ORDER_NOT_FOUND; valid cancelled mutation 409 ORDER_ALREADY_CANCELLED; invalid request/path 422 VALIDATION_ERROR; lock failure 503 DATABASE_TEMPORARILY_UNAVAILABLE. Mevcut confirmed behavior ve validation precedence korunur. Bodyless confirm davranışını source ve test ile incele; API delta'yı açıkça planla.

Actual Domain/Application/Infrastructure/Presentation, test definitions, migration head, mapper, order status constraint, SQLite foreign keys, existing seed implementation ve Git/quality configuration'ı incele. Baseline discount ve migration revision'ı varsayma. Yeni tek migration actual head'i parent almalı; existing revision'ları değiştirme. SQLite table rebuild gerekirse child item data, FK, transactional rollback, upgrade/downgrade ve populated synthetic DB test planını açıkla. Seeding davranışı ve dataset korunmalı; test impact varsa exact planla.
Existing dependency direction, UoW, Decimal behavior, error envelope ve mevcut API contracts'ı koru. Yeni dependency, refactoring veya security redesign yok.

Çıktı: current state, BR decisions, exact create/modify path allowlist, file-by-file changes, migration/Downgrade plan, test/quality commands, risks ve stop conditions. İnsan onayı iste. Bu aşamada yalnız Read/Grep/Glob, hiçbir file write, shell, test, migration, Git mutation, MCP veya subagent çağrısı yok. Dur.
```

## P02 — Plan onayı

P01 raporunu incele. Özellikle actual migration parent, data-loss riski, seed uyumluluğu, tests ve exact path listesi kabul edilebilirse aşağıdaki prompt'u **aynı session'da** gönder. Onaylamadığın bir plan için kullanma; önce revision iste.

```text
Bir önceki implementation planındaki exact business contract, file scope, migration strategy ve verification planını inceledim ve onaylıyorum. Bu mesaj plan onayıdır; application source implementation henüz yetkilendirilmedi. Önceki planın exact path listesi belirsiz veya eksikse dur. Hiçbir dosya yazma. Onaylanan planı ve stop conditions'ı kısaca teyit et.
```

## P03 — Feature-specific Hook setup (optional integrated route)

M08 demo Hook'u fixture dışındaki Write/Edit işlemlerini engeller; feature geliştirme için tekrar yükleme. Feature-specific Hook deneyi yapmak istersen Plan Mode'dan Default/Manual Mode'a geç ve P01/P02 context'i aynı session'da iken aşağıdaki prompt'u çalıştır. Hook kullanmayacaksan P04-B'ye geç; Hook integration NOT RUN olarak belirtilir.

```text
Onayladığım cancellation implementation planından yalnız exact create/modify source/test/doc/migration path allowlist'i çıkar. Application source'u henüz değiştirme.

Yalnız şu üç yeni dosyayı oluştur:
.claude/hooks/training-m10-plan.json
.claude/hooks/training-m10-gate.py
.claude/hooks/training-m10-settings.json

Plan JSON içinde onaylanan exact path listesi, create/modify operation ayrımı, feature scope, migration parent/revision, BR/AC ve verification planı bulunmalı. Glob veya directory-level write authorization yok. Plan metnini değiştirme; approval eksikse dur.
Python handler yalnız standard library kullansın; ROOT = Path(__file__).resolve().parents[2]. Hook stdin JSON'dan hook_event_name, tool_name ve tool_input.file_path al. Write/Edit dışında event kabul etme. Absolute veya relative path'i resolve ederek ROOT altında ve approved exact list içinde olduğunu kontrol et. Symlink/reparse point veya unsafe path, missing/invalid plan, invalid input için stderr ve exit 2 kullan. PreToolUse yalnız onaylı path'i geçirsin; diğerleri deny. PostToolUse yalnız yazılmış approved .py dosyasına fixed sys.executable -m ruff check --no-cache --no-fix ve ruff format --check --no-cache çalıştırsın; timeout kullan, nonzero result'ı stderr ile raporla, otomatik fix veya rollback yapma. Non-Python approved path için post check skipped. Hook plan/config/handler dosyalarının kendisini allowlist'e dahil etme.
Settings JSON'da PreToolUse ve PostToolUse matcher Write|Edit, command: uv --offline run --locked --no-sync python .claude/hooks/training-m10-gate.py, type command, timeout 60 kullan. Önce plan/handler, sonra settings. Existing files varsa üzerine yazma. Yalnız bu üç yeni path normal Write approval'a tabi; application, other configuration, dependency ve Git değişikliği yok. Shell/test/network kullanma. Actual setup outcomes'u raporla; enforcement iddia etme ve dur.
```

İnsan üç dosyanın içeriğini, allowlist'i ve handler'ı inceler. Setup session'ını kapat. Aynı application root'ta yeni session:

```powershell
claude --settings .claude/hooks/training-m10-settings.json --permission-mode default --tools "Read,Grep,Glob,Write,Edit" --disallowedTools "mcp__*"
```

Installed flag desteği, effective Hook sources ve permissions kontrol edilir. Başka aktif Hook varsa dur. Önce harmless protection probe çalıştır:

```text
Yalnız .claude/hooks/training-m10-denied-probe.txt adlı allowlist dışı ve mevcut olmayan synthetic path'e bir Write öner. Yazma yetkisi verilmemiştir; normal permission prompt çıkarsa insan reddedecektir. Gerçek PreToolUse denial dışında başarılı protection iddia etme. Retry, Edit, Shell, başka path veya cleanup yok. Dur.
```

Actual Hook denial ve dosyanın oluşmadığı doğrulanmadıysa Hook-enabled implementation'a geçme. Hook process başlatılamazsa fail-closed garanti edilmez; tool restrictions OS sandbox değildir.

## P04-A — Hook-enabled feature implementation (Default/Manual)

Sadece P03 setup/allowlist ve actual protection probe insan tarafından doğrulandıysa gönder:

```text
Feature-specific Hook setup'ını, plan JSON içeriğini ve protection demo'sunu inceledim. .claude/hooks/training-m10-plan.json içindeki exact approved cancellation planını implement etmene onay veriyorum. Önce planı Read ile oku; actual source/head ile uyuşmazsa dur. Yalnız planın exact approved source/test/doc/migration paths'ini built-in Write/Edit ile değiştir. Business contract, migration safety ve existing seeding/discount behavior korunmalı. Her operation normal tek seferlik permission approval'a tabi. Hook block/failure veya scope conflict olursa dur; bypass, auto-fix, shell, tests, migration execution, network, Git veya başka path yok. Actual changed paths, Hook feedback ve unresolved risks'i raporla. Test başarısı iddia etme. Dur.
```

## P04-B — Feature implementation without Hook (Default/Manual)

P03'ü atladıysan P02'nin bulunduğu aynı session'da Default/Manual Mode'a geç. İki implementation bloğundan yalnız birini çalıştır.

```text
P02 kapsamında açıkça onayladığım exact cancellation implementation planının uygulanmasına şimdi onay veriyorum. Onaylanan plan ve exact paths mevcut context'te eksiksiz değilse dur. Yalnız approved source/test/doc/migration paths'ini built-in Write/Edit ile değiştir. Business contract, migration safety, existing discount (varsa), seeding ve existing test behavior korunmalı. Normal tek seferlik permission approval kullan. Yeni scope veya risk ortaya çıkarsa dur ve yeniden onay iste. Shell, tests, migration execution, network, dependency install, Git ve başka configuration değişikliği yok. Actual changed paths ve unresolved risks'i raporla. Test başarısı iddia etme. Dur.
```

## P05 — Verification (insan terminali)

Implementation session'ını kapat. Önce `git status --short` ve `git diff` ile scope'u kontrol et; yeni untracked files'ı ayrıca incele. Tests/conftest.py ve ilgili migration tests üzerinden disposable temp DB isolation'ı insan doğrulasın. Application DB üzerinde manuel migration çalıştırma. Kurulu offline environment'ta aşağıdaki komutları çalıştır; failure varsa dur ve sonucu sonraki review'a sağla. Mevcut test inventory farklıysa yalnız gerçekten bulunan test paths'i kullan.

```powershell
uv --offline lock --check
uv --offline run --locked --no-sync ruff check app tests migrations
uv --offline run --locked --no-sync ruff format --check app tests migrations
uv --offline run --locked --no-sync mypy app
uv --offline run --locked --no-sync pytest -q tests/domain/test_order.py tests/application/test_order_service.py tests/infrastructure/test_migration.py tests/presentation/test_orders_api.py
uv --offline run --locked --no-sync pytest -q
```

Bütün komutların gerçek sonuçlarını incele. Migration tests populated parent upgrade, FK/child data preservation, downgrade/rollback ve cancellation state persistence; concurrency tests race behavior; API tests repeated cancellation ve terminal mutations'ı gerçekten kapsamalı. Eksikse verification PASS deme. Ruff yalnız app/tests/migrations üzerinde çalıştırılır; M08 deliberately invalid fixture ve training Hook artifacts full governance quality scope'una dahil değildir.

## P06 — Specialized Review (optional Skill/Subagents)

M06/M07 Training setup mevcutsa yeni normal read-only session'larda aşağıdaki slash komutlarını ayrı ayrı gir:

```text
/order-engineering-review architecture
```

```text
/order-engineering-review security
```

```text
/order-engineering-review test
```

Actual Skill activation, cancellation source scope ve named Subagent delegation'ı gözlemle. Skill/agents mevcut değilse yalnız [M06 Training](../module-06/TRAINING-PROMPTS.md) P01 ve [M07 Training](../module-07/TRAINING-PROMPTS.md) P01 setup'larını uygulayabilirsin; bu durumda existing configuration üzerine yazma. Kullanılmayan entegrasyonu NOT RUN olarak kaydet. Alternatif standalone review aşağıdadır; gerçek subagent invocation yerine geçmez.

```text
Mevcut cancellation implementation'ını read-only incele. Domain state machine, API compatibility, exact money/identity preservation, actual migration head/SQLite foreign keys, seed compatibility, concurrency ve test coverage açısından source-backed findings üret. Actual test execution kayıtları context'te yoksa NOT VERIFIED de. Dosya değiştirme, shell, tests, network, MCP veya Git işlemi yapma. Findings, severity, path/symbol evidence ve önerileri Türkçe raporla ve dur.
```

## P07 — Human acceptance ve delivery

İnsan actual diff, test outputs, migration evidence, Hook ve reviewer sonuçlarını inceler. Başarısız test veya blocker varsa otomatik düzeltme yok; ayrı scoped plan ve onayla correction, sonra yeniden verification. Eğitim sonunda local commit opsiyoneldir; yalnız insan exact feature path listesine ayrı onay verirse insan terminalinde stage/commit yapar. Training .claude files, caches, database veya secrets stage edilmez. Push yapılmaz.

**Sonuç:** Cancellation feature, tests ve actual human verification ana hedef. MCP/Subagent/Skill/Hook entegrasyonları fiilen gözlemlendiyse entegre demo; atlananlar NOT RUN. Formal M10 acceptance için orijinal governance dokümanındaki bütün ön koşullar ve acceptance criteria ayrıca tamamlanmalıdır.
