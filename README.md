# Agentic Software Engineering with Claude Code

Bu repository, **Claude Code ile Agentic Software Engineering Eğitimi** kapsamında kullanılan eğitim materyallerini, demo senaryolarını, prompt'ları ve uygulamalı LAB çalışmalarını içerir.

Eğitimin temel amacı, Claude Code'u yalnızca bir kod üretme aracı olarak değil; kontrollü, güvenli, doğrulanabilir ve sürdürülebilir bir yazılım geliştirme sürecinin parçası olarak kullanmayı öğretmektir.

Bu repository bir uygulama geliştirme projesi değildir. Eğitim materyallerini ve uygulama senaryolarını içeren bir **Training Companion Repository** olarak tasarlanmıştır.

## Eğitim Bilgileri

| Özellik | Açıklama |
|---|---|
| Modül sayısı | 10 |
| LAB sayısı | 10 |
| Eğitim dili | Türkçe |
| Eğitim yöntemi | Teorik anlatım, canlı demo ve uygulamalı LAB |
| Eğitim uygulaması | Order Management API |

## Eğitim Hedefleri

Eğitim sonunda katılımcıların aşağıdaki konularda bilgi ve uygulama deneyimi kazanması hedeflenmektedir:

- Claude Code Architecture ve Agentic Harness çalışma prensiplerini anlamak.
- Agentic Loop ve Tool Calling mekanizmalarını anlamak.
- Context Window ve Session Management süreçlerini yönetmek.
- Permission ve Security sınırlarını belirlemek.
- `CLAUDE.md` ve project-level rules oluşturmak.
- Kontrollü bir Agentic Software Engineering Workflow uygulamak.
- Subagents ile görev delegasyonu gerçekleştirmek.
- Skills ile tekrar kullanılabilir engineering workflow'ları geliştirmek.
- Hooks ile otomatik engineering kontrolleri oluşturmak.
- Model Context Protocol (MCP) üzerinden harici sistemlerle kontrollü şekilde etkileşim kurmak.
- Test, debugging, code review ve Git süreçlerini Claude Code ile yönetmek.

## Eğitim Yapısı

```text
Understand the Agent
         ↓
Control the Agent
         ↓
Control the Engineering Change
         ↓
Control the Delivery System
```

Eğitim boyunca birbirinden bağımsız uygulamalar yerine tek bir application repository kullanılmaktadır.

Her modül, önceki modüllerde kazanılan bilgi ve engineering capability'leri kullanarak ilerler.

## Day 1 — Claude Code Foundations and Engineering Workflow

Birinci günün amacı Claude Code'un çalışma prensiplerini anlamak, agent davranışını kontrol etmek ve güvenli bir yazılım geliştirme workflow'u oluşturmaktır.

| Module | Konu | LAB |
|---|---|---|
| [M01](day-1/module-01/README.md) | Claude Code Architecture & Agentic Harness | [Repository Investigation](day-1/module-01/LAB.md) |
| [M02](day-1/module-02/README.md) | Context Engineering & Session Management | [Context Optimization Experiment](day-1/module-02/LAB.md) |
| [M03](day-1/module-03/README.md) | Permissions, Security & Recovery | [Secure Development Environment](day-1/module-03/LAB.md) |
| [M04](day-1/module-04/README.md) | CLAUDE.md & Project Configuration | [Project Instruction System](day-1/module-04/LAB.md) |
| [M05](day-1/module-05/README.md) | Agentic Software Engineering Workflow | [Controlled Feature Development](day-1/module-05/LAB.md) |

[Day 1 — Modül Rehberi](day-1/README.md)

### Day 1 Mental Model

```text
M01 → Understand the Agent
M02 → Control its Context
M03 → Control its Boundaries
M04 → Define Project Instructions
M05 → Control the Engineering Change
```

## Day 2 — Advanced Claude Code Engineering Capabilities

İkinci günün amacı Claude Code'un genişletilebilir yapısını kullanarak tekrar kullanılabilir, otomatik ve kontrollü engineering workflow'ları oluşturmaktır.

| Module | Konu | LAB |
|---|---|---|
| [M06](day-2/module-06/README.md) | Subagents & Task Delegation | [Specialized Engineering Agents](day-2/module-06/LAB.md) |
| [M07](day-2/module-07/README.md) | Skills & Reusable Engineering Workflows | [Reusable Code Review Skill](day-2/module-07/LAB.md) |
| [M08](day-2/module-08/README.md) | Hooks & Automated Quality Gates | [Automated Engineering Controls](day-2/module-08/LAB.md) |
| [M09](day-2/module-09/README.md) | Model Context Protocol (MCP) | [External System Integration](day-2/module-09/LAB.md) |
| M10 | Integrated Agentic Software Engineering Project | Order Cancellation Feature |

[Day 2 — Modül Rehberi](day-2/README.md)

### Day 2 Mental Model

```text
M06 → Delegate Engineering Tasks
M07 → Reuse Engineering Knowledge
M08 → Automate Engineering Controls
M09 → Integrate External Systems
M10 → Deliver a Verified Engineering Change
```

## Training Application

Eğitim boyunca aşağıdaki application repository kullanılmaktadır:

[Order Management API](https://github.com/Burakkylmz/order-management-api)

Order Management API, perakende sektöründeki sipariş yönetimi süreçlerini modelleyen FastAPI tabanlı bir REST API uygulamasıdır.

Uygulama aşağıdaki business domain'leri içerir:

- Customer Management
- Product Management
- Order Management
- Order Item Management

### Technology Stack

| Alan | Teknoloji |
|---|---|
| Programming Language | Python 3.14 |
| Web Framework | FastAPI |
| Validation | Pydantic |
| ORM | SQLAlchemy |
| Database | SQLite |
| Database Migration | Alembic |
| Testing | Pytest |
| Code Quality | Ruff |
| Static Type Checking | mypy |
| Dependency Management | uv |
| Containerization | Docker |
| Version Control | Git / GitHub |
| Continuous Integration | GitHub Actions |

### Application Architecture

```text
Presentation Layer
        ↓
Application Layer
        ↓
Domain Layer

Infrastructure Layer
        ↓
Application Contracts / Domain Layer
```

Order Management API, Layered Architecture yaklaşımını ve aşağıdaki software engineering pattern'lerini kullanmaktadır:

- Repository Pattern
- Unit of Work Pattern
- Data Mapper Pattern
- Service Layer Pattern
- Aggregate Root Pattern
- Dependency Injection

Bu mimari, Claude Code ile gerçekçi repository investigation, implementation planning, feature development, testing ve code review çalışmaları gerçekleştirmek için kullanılmaktadır.

**Eğitimin ana konusu FastAPI veya Python değildir. Order Management API, Claude Code yeteneklerini uygulamalı olarak incelemek için kullanılan eğitim aracıdır.**

## Repository Structure

Repository'nin hedeflenen yapısı aşağıdaki gibidir:

```text
claude-code-fastapi-labs/
├── README.md
├── day-1/
│   ├── README.md
│   ├── module-01/
│   ├── module-02/
│   ├── module-03/
│   ├── module-04/
│   └── module-05/
├── day-2/
│   ├── README.md
│   ├── module-06/
│   ├── module-07/
│   ├── module-08/
│   ├── module-09/
│   └── module-10/
└── assets/
```

## Module Structure

Her modül aşağıdaki standart yapıyı takip eder:

| Dosya | Amaç |
|---|---|
| `README.md` | Modül içeriği ve öğrenme hedefleri |
| `LAB.md` | Uygulama senaryosu, görevler ve acceptance criteria |
| `PROMPTS.md` | Claude Code ile kullanılacak prompt'lar |
| `EXPECTED-OUTPUTS.md` | Beklenen davranışlar ve verification evidence |
| `INSTRUCTOR-GUIDE.md` | Eğitmen uygulama rehberi |
| `PRESENTATION.pptx` | Teorik eğitim sunumu |

Modülün ihtiyaçlarına göre ek fixture, script ve reference dosyaları bulunabilir.

## Recommended Environment

Uygulamalı çalışmalar için aşağıdaki geliştirme ortamının hazırlanması önerilmektedir:

- Claude Code
- Python 3.14
- uv
- Git
- GitHub Account
- Visual Studio Code veya tercih edilen bir IDE
- Terminal / PowerShell
- Docker ve Docker Compose — ilgili container çalışmaları için

Claude Code kurulumu, authentication işlemleri ve uygulama ortamı kontrolleri eğitim öncesinde tamamlanmalıdır.

Gerekli Claude Code sürümü ve desteklenen özellikler eğitim öncesinde doğrulanacaktır.

## Engineering Workflow

Eğitim boyunca aşağıdaki temel engineering workflow uygulanmaktadır:

```text
Requirements
     ↓
Explore
     ↓
Plan
     ↓
Human Approval
     ↓
Implement
     ↓
Verify
     ↓
Review
     ↓
Human Acceptance
     ↓
Commit
```

Claude Code tarafından oluşturulan planlar, kodlar ve engineering kararları otomatik olarak doğru kabul edilmez.

Her engineering change aşağıdaki kanıtlarla değerlendirilir:

- Acceptance Criteria
- Automated Test Results
- Regression Test Results
- Static Analysis Results
- Git Diff
- Code Review Findings
- Human Acceptance

## Core Principles

```text
Agentic ≠ Autonomous

LLM ≠ Agent

Agent ≠ Harness

More Context ≠ Better Context

Capability ≠ Authorization

Accessible ≠ Authorized

Plan Ready ≠ Execution Approved

Working Code ≠ Verified Code

Passing Tests ≠ Complete Verification

Task Completed ≠ Human Accepted
```

Eğitim boyunca temel yaklaşım:

```text
Understand before changing.

Plan before implementing.

Verify before accepting.

Review before committing.
```

## Security and Governance

Eğitim kapsamında gerçekleştirilen bütün uygulamalarda aşağıdaki kurallar geçerlidir:

- Yalnızca synthetic data kullanılır.
- Gerçek müşteri verileri kullanılmaz.
- API key, access token, credential veya secret değerleri paylaşılmaz.
- Production sistemlerine bağlantı kurulmaz.
- Harici sistemlerle etkileşim kontrollü ve yetkilendirilmiş şekilde gerçekleştirilir.
- Destructive command'lar ve riskli Git işlemleri açık insan onayı olmadan gerçekleştirilmez.
- Mevcut testler, yalnızca başarılı sonuç elde etmek amacıyla devre dışı bırakılmaz.
- Application repository üzerinde yapılan değişiklikler belirlenen scope içerisinde tutulur.
- Commit, push ve merge gibi işlemler ilgili yetki ve approval sınırlarına tabidir.

## How to Use This Repository

Eğitim materyalleri modül sırasına göre takip edilmelidir.

Her modül için:

1. Modülün `README.md` dosyasını inceleyin.
2. Teorik eğitim içeriğini takip edin.
3. `LAB.md` dosyasındaki uygulama senaryosunu okuyun.
4. `PROMPTS.md` içerisindeki prompt'ları ilgili sırayla kullanın.
5. Claude Code'un davranışlarını ve ürettiği sonuçları gözlemleyin.
6. Sonuçları `EXPECTED-OUTPUTS.md` ile karşılaştırın.
7. Verification adımlarını tamamlayın.

Claude Code, model version, context, configuration ve repository state gibi faktörlere bağlı olarak farklı sonuçlar üretebilir.

Bu nedenle üretilen çıktıların birebir aynı olması beklenmez. Önemli olan doğru engineering behavior, scope control ve verification evidence'ın sağlanmasıdır.

## Repository Status

```text
Day 1 — M01–M05 içerik hazır; technical rehearsal bekliyor
Day 2 — M06–M09 içerik hazır; M10 planlandı
Integrated LAB — M10 kapsamında planlandı
Technical Rehearsal — Pending
```

M01–M05 için altışar modül dosyası hazırdır; Day 1 içerik geliştirme ve GitHub entegrasyonu tamamlanmıştır (30 materyal). M01 PowerPoint görsel kontrolü eğitmen tarafından kabul edilmiştir. M02–M05 PowerPoint görsel kontrolü beklemektedir. Beş modül için Claude Code rehearsal, final application baseline ve nihai teknik kabul beklemektedir. M04 → M05 instruction handoff ve M05 → M06 committed feature handoff gerçek verification ve ayrı insan kararları gerektirir. M06 için altı modül materyali ve Day 2 navigation hazırdır; M09 ile birlikte toplam 54 modül materyali mevcuttur. M06 static cross-document ve PowerPoint package integrity doğrulanmıştır. M06 PowerPoint visual acceptance, actual M05 committed baseline veya ayrı approved fallback, effective permissions, actual reviewer invocation, technical rehearsal, G4 human acceptance ve M07 handoff beklemektedir. M07 için altı modül materyali, navigation, static cross-document review ve PowerPoint package integrity doğrulanmıştır. Actual accepted M06 handoff, effective Skill/reviewer permissions, N1/N2 ve A/B experiment records, technical rehearsal, PowerPoint visual acceptance, G4 human decision ve M08 handoff beklemektedir. M08 için altı modül materyali, navigation, static cross-document review ve PowerPoint package integrity doğrulanmıştır. Actual accepted M07 handoff, candidate Python handler syntax/runtime, effective Hook controls, H01–H17 ve E1–E4 actual evidence, Ruff results, fail-closed enforcement, fixture cleanup, technical rehearsal, PowerPoint visual acceptance, G4 human decision ve M09 handoff beklemektedir. M09 için altı modül materyali, navigation, static cross-document review ve PowerPoint package integrity doğrulanmıştır. Actual accepted M08 handoff, application usage permission, isolated SDK lock/environment, candidate Python syntax/API, actual standalone S01–S10, Claude discovery, effective permissions/isolation, E1–E6 evidence, process deactivation, seventeen-file integrity, technical rehearsal, PowerPoint visual acceptance, G4 human decision ve M10 handoff beklemektedir. M10 içerik geliştirmesi plan aşamasındadır. Content completion, runtime readiness veya nihai teknik kabul değildir.

## Final Principle

> Claude Code engineering süreçlerini hızlandırır. İnsanlar gereksinimleri tanımlar, yetki sınırlarını belirler, engineering evidence'ı değerlendirir ve nihai kararların sorumluluğunu taşır.

## Lisans

Copyright © 2026 Burak Yılmaz.

Bu repository'deki özgün eğitim materyalleri, aksi açıkça belirtilmedikçe, [Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/) lisansı kapsamında sunulmaktadır.

- Eğitim materyalleri, lisans koşullarına uygun olarak ticari olmayan amaçlarla kullanılabilir, paylaşılabilir ve uyarlanabilir.
- Paylaşım sırasında uygun atıf yapılmalı, lisans bağlantısı belirtilmeli ve varsa yapılan değişiklikler açıklanmalıdır.
- Lisansın izin vermediği ticari kullanımlar için hak sahibinden ayrıca izin alınmalıdır.

Bu lisans, ayrı bir repository olan `order-management-api` uygulamasının kaynak koduna otomatik olarak uygulanmaz. Üçüncü taraf içerikleri kendi lisans koşullarına tabidir.

Lisansın tam metni için [LICENSE](LICENSE) dosyasını ve [Creative Commons resmî lisans metnini](https://creativecommons.org/licenses/by-nc/4.0/legalcode) inceleyebilirsiniz.
