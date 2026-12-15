# M06 — Training Mode: Subagents

Canlı eğitim için copy-paste akışı. Ayrıntılı governance akışı: [PROMPTS.md](PROMPTS.md). Bu alternatif, formal G4/G5 veya önceki modül acceptance kanıtı üretmez.

**Başlangıç:** Eğitim amaçlı disposable `order-management-api` clone'unun root dizininde Claude Code aç. Gerçek müşteri verisi/secret bulunmamalı. Application kullanma izni ve effective permissions insan tarafından kontrol edilir. Mevcut M04 dosyalarını koru; M05 discount implementation yoksa mevcut Order Confirmation akışını kullan. Önceki LAB'ları yeniden çalıştırmak gerekmez. Setup için Default/Manual, review için Plan veya read-only tool kısıtları kullan. Kalıcı izin verme, bypass kullanma.

## P01 — Üç custom Subagent oluştur (Default/Manual)

Aşağıdaki bloğu doğrudan gönder; yalnız üç yeni dosyanın yazılmasını onayla.

```text
Senior Software Engineer olarak mevcut Order Management API repository'sini incele. Application source ve ilgili test definitions üzerinden order confirmation akışını belirle; M05 discount feature gerçekten varsa onu da tespit et, yoksa varsayma.

Yalnız şu üç project-level custom Subagent dosyasını oluştur:
.claude/agents/architecture-reviewer.md
.claude/agents/security-reviewer.md
.claude/agents/test-reviewer.md

Her dosyada valid YAML frontmatter kullan: name dosya adıyla aynı (uzantısız), description göreve özgü, tools: Read, Grep, Glob ve model: inherit. Markdown body İngilizce olsun.
Architecture Reviewer layer boundaries, domain invariants, repository/Unit of Work ve transaction akışını incelesin.
Security Reviewer input validation, state bypass, error disclosure ve persistence/concurrency risklerini incelesin.
Test Reviewer requirement-to-test mapping, negative cases ve coverage gaps'i incelesin; test tanımını execution kanıtı saymasın.
Üçü de yalnız source-backed bulgu, path/symbol, severity, belirsizlik ve öneri raporlasın; file write, shell, nested delegation veya external access yapmasın.
Var olan dosyaları değiştirme. Aynı path mevcutsa içeriğini değerlendir, uygun değilse dur ve insan kararı iste. Yalnız eksik üç path kapsamındaki dosyaları normal Write approval ile oluştur. Git, test execution, dependency installation ve settings değişikliği yok. Türkçe sonuç raporu ver ve dur.
```

## P02 — Discovery (insan işlemi)

Yeni Claude Code oturumu aç; `/agents` ile üç agent'ın project origin ve tool listesini kontrol et. Görünmüyorsa dur, session/configuration sorununu incele. Agent tanımları güvenlik sandbox'ı değildir; effective permissions ayrıca geçerlidir.

## P03 — Architecture Review (read-only)

```text
Gerçek architecture-reviewer Subagent'ını çağır ve yalnız ona Order Management API'nin mevcut Order Confirmation akışının architecture review görevini delege et. DRAFT/CONFIRMED, layer boundaries, dependency direction, repository ve transaction akışını source path/symbol evidence ile incelemesini iste. Discount feature mevcutsa onun etkisini ayrıca belirtmesini iste. Başka agent çağırma, dosya değiştirme veya komut çalıştırma. Actual delegation gerçekleşmezse BLOCKED olarak raporla; reviewer rolünü kendin taklit etme. Gerçek sonuç geldikten sonra Türkçe özetle ve dur.
```

## P04 — Security Review (read-only)

```text
Yalnız gerçek security-reviewer Subagent'ını çağır. Order Confirmation ve mevcut order mutation akışlarında input validation, invalid state transition, error disclosure ve transaction/concurrency risklerini inceletsin. Her bulgu source path/symbol ve severity içersin. Gerçek secret veya veri okumadan, shell/test/network/file write yapmadan çalış. Başka agent çağırma. Gerçek delegation yoksa BLOCKED; agent sonucunu taklit etme. Sonucu Türkçe raporla ve dur.
```

## P05 — Test Review (read-only)

```text
Yalnız gerçek test-reviewer Subagent'ını çağır. Order Confirmation için success, empty order, repeated confirmation, confirmed mutation protection ve service/API error mapping test definitions'ını inceletsin. Mevcut test ile eksik test ayrımını path/symbol evidence ile raporlasın. Test çalıştırma, dosya değiştirme, shell/network veya başka agent çağrısı yapma. Gerçek delegation yoksa BLOCKED. Sonucu Türkçe raporla ve dur.
```

Bağımsız review için P03–P05'i ayrı fresh session'larda çalıştırabilirsin; önceki reviewer bulgularını yeni review'a verme.

## P06 — Review sonuçları

Aynı oturumda sonuçlar mevcutsa aşağıdaki prompt'u kullan. Ayrı oturumlarda çalıştıysan üç gerçek raporu conversation'a ekle, özet uydurma.

```text
Mevcut conversation'daki gerçek architecture, security ve test reviewer raporlarını birleştir. Duplicate/conflicting findings, source evidence, severity ve önerileri tablo halinde sun. Eksik gerçek rapor varsa hangi reviewer'ın eksik olduğunu belirt; sonuç uydurma. Review sonucu ile application readiness'i ayır. Dosya değişikliği, yeni delegation, test veya Git işlemi yapma. Dur.
```

**Kontrol:** Üç agent dosyası, gerçek üç invocation ve kaynak referansları. İnsan `git status --short` ile scope'u kontrol eder. Application source değişmemeli. M07 için agent dosyaları kullanılabilir; formal M06 acceptance değildir.
