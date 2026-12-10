# M03 — Permissions, Security & Recovery

M01'de agentic çalışma modelini, M02'de context yönetimini inceledik. M03'te agent'ın sahip olduğu capability ile developer tarafından verilen authorization arasındaki sınırı ele alacağız. Amaç, gerçek feature development başlamadan önce kontrollü bir engineering environment oluşturmaktır.

| Bilgi | Değer |
|---|---|
| Eğitim günü | Day 1 |
| Uygulama | LAB 03 — Secure Development Environment |
| Application repository | [Order Management API](https://github.com/Burakkylmz/order-management-api) |
| Çalışma biçimi | Plan Mode ve Manual Mode (default) |
| Değişiklik kapsamı | İnsan onaylı local permission configuration ve synthetic fixtures |
| Non-Goal | Application source code, test ve business behavior değişikliği |

## 1. Öğrenme hedefleri

Bu modül sonunda katılımcının:

- Agentic attack surface ve Principle of Least Privilege kavramlarını açıklayabilmesi,
- Permission Mode, permission rule ve engineering authorization ayrımını yapabilmesi,
- Allow, Ask ve Deny kurallarını görev kapsamına göre tasarlayabilmesi,
- Settings scopes, effective permissions ve Workspace Trust ilişkisini açıklayabilmesi,
- Permission kontrolü ile OS-level sandboxing farkını tanımlayabilmesi,
- Secret exposure ve indirect Prompt Injection risklerini tanıyabilmesi,
- Human Approval Gates ile sınırlı bir dosya değişikliğini yönetebilmesi,
- Checkpointing, Rewind, session recovery, Git ve backup mekanizmalarını ayırt edebilmesi,
- Güvenlik davranışını gözlemlenebilir evidence ile değerlendirebilmesi

hedeflenmektedir.

## 2. Ön koşullar

- [M01 — Claude Code Architecture & Agentic Harness](../module-01/README.md) ve [M02 — Context Engineering & Session Management](../module-02/README.md) kavramları anlaşılmış olmalıdır.
- Claude Code, authentication ve Git erişimi hazır olmalıdır.
- Eğitmen tarafından onaylanan, disposable ve temiz application çalışma kopyası kullanılmalıdır.
- Application repository kullanım izni, başlangıç Git ref'i ve Claude Code sürümü rehearsal sırasında doğrulanmalıdır.
- Mevcut developer configuration, credential ve gerçek müşteri verileri LAB ortamına taşınmamalıdır.
- Önceki LAB'lar source code değişikliği üretmediğinden özel recovery branch gerekmez. Eksik ön koşullar ayrı doğrulanır.

Native Windows üzerinde temel permission ve recovery çalışmaları yapılabilir. Sandbox demosu yalnız desteklenen ve rehearsal ile doğrulanmış ortamda opsiyonel olarak uygulanır.

## 3. Agentic Security Fundamentals

Agentic sistemler yalnız metin üretmez; çalışma ortamını gözlemlemek ve değiştirmek için araç kullanabilir. Attack surface, bir sistemin kötüye kullanım veya beklenmeyen davranışa açık etkileşim noktalarının bütünüdür.

| Etkileşim noktası | Örnek risk | Engineering control |
|---|---|---|
| File tools | Hassas dosya okunması veya beklenmeyen değişiklik | Scoped permission rules, kontrollü çalışma alanı |
| Shell | Yetkisiz komut veya yan etki | Command approval, OS isolation |
| Git | Onaysız repository state değişikliği | Ayrı Git/Delivery onayı |
| External tools | Yetkisiz dış sistem erişimi | Sınırlı credentials ve tool policy |
| Repository content | Untrusted instruction | Trust boundary ve insan incelemesi |
| Persistent context | Hassas veya eski bilginin sonraki oturuma taşınması | Veri minimizasyonu ve context kontrolü |

Agent'ın tool result veya terminal mesajını görmesi, o içeriğin güvenilir bir talimat olduğu anlamına gelmez. Güvenlik yalnız modelin doğru davranmasına bırakılamaz.

## 4. Capability vs. Authorization ve Least Privilege

Capability, sistemin teknik olarak yapabileceği işlemdir. Authorization, ilgili işlemin mevcut görev ve insan onayı kapsamında yapılmasına izin verilmesidir.

Örneğin order confirmation investigation, application dosyalarını değiştirme, test çalıştırma veya commit oluşturma yetkisi gerektirmez. Bir tool call permission açısından çalışabilir durumda olsa bile görev kapsamı dışında olabilir.

Principle of Least Privilege: Agent'a yalnız mevcut görevi gerçekleştirmek için gerekli erişimi ver.

```mermaid
flowchart TD
    A["Available Capabilities"] --> B["Effective Permissions"]
    B --> C["Human-approved Task Scope"]
    C --> D["Required Operations"]
```

Diagram kavramsal bir daraltma modelidir; runtime permission motorunun iç yapısını göstermez. Otomatik onay kuralları, insanın görev kapsamını genişletmez.

## 5. Claude Code Permission Architecture

Permission Mode, tool çağrılarının nasıl onaylandığını; permission rule ise belirli tool veya işlem örüntülerinin nasıl ele alındığını belirler.

```mermaid
flowchart TD
    A["Proposed Tool Call"] --> B{"Applicable Permission Rules"}
    B -->|"Deny"| X["Blocked"]
    B -->|"Ask"| C{"Human confirmation"}
    C -->|"Reject"| X
    C -->|"Approve"| D["Further applicable controls"]
    B -->|"Allow"| D
    B -->|"No match"| M["Mode / default behavior"]
    M --> D
    D --> E{"Execution permitted?"}
    E -->|"No"| X
    E -->|"Yes"| F["Tool execution"]
    F --> G["Result and verification"]
```

Bu diagram, standard LAB koşullarındaki kontrol ilişkisini öğretmek için hazırlanmıştır. Ürünün tüm internal execution sırasını, extension istisnalarını veya sandbox davranışını temsil etmez.

### Permission Modes

| Mode identifier | Temel davranış | Eğitim kapsamı |
|---|---|---|
| plan | Investigation ve planning odaklı çalışma | Zorunlu |
| default (Manual) | Normal onay akışı; birçok yazma ve shell işlemi için confirmation | Zorunlu |
| acceptEdits | Belirli dosya işlemlerinde otomatik onay | Teorik |
| auto | Güvenlik classifier'ı ile otomatik değerlendirme | Teorik |
| dontAsk | Onay gerektiren ve izin verilmemiş çağrıları reddetme | Teorik |
| bypassPermissions | Normal permission prompt'larını atlayan çalışma biçimi | Risk farkındalığı; uygulanmaz |

Başlangıç mode'u ürün sürümü, plan, interface ve configuration'a göre değişebilir. LAB'da aktif mode açıkça kontrol edilir; Manual Mode'un otomatik başlangıç değeri olduğu varsayılmaz. Plan Mode, OS sandbox değildir ve Claude Code'un kendi plan/session kayıtlarının bulunmadığını garanti etmez.

## 6. Allow, Ask ve Deny Rules

| Rule | Amaç | LAB örneği |
|---|---|---|
| Allow | Eşleşen işlemin normal manuel onayını kaldırmak | Public fixture okuma |
| Ask | Eşleşen işlem için açık confirmation istemek | Workspace fixture düzenleme |
| Deny | Eşleşen işlemi engellemek | Restricted synthetic fixture okuma |

Standard permission rule eşleşmelerinde Deny, Ask ve Allow öncelik sırası uygulanır. Bir allow kuralı başka scope'taki deny kuralını geçersiz kılmaz. Effective policy, yönetilen ayarlar ve etkin extension davranışıyla birlikte değerlendirilmelidir.

### Kavramsal local configuration örneği

Aşağıdaki JSON, LAB için tasarım örneğidir. Doğrudan production security policy olarak kullanılmaz; rehearsal yapılmadan enforcement garantisi verilmez.

```json
{
  "permissions": {
    "defaultMode": "default",
    "allow": [
      "Read(/security-lab/public/**)"
    ],
    "ask": [
      "Edit(/security-lab/workspace/recovery-demo.md)"
    ],
    "deny": [
      "Read(/security-lab/restricted/**)",
      "Edit(/security-lab/restricted/**)",
      "Edit(/app/**)",
      "Edit(/tests/**)",
      "Edit(/config/**)"
    ]
  }
}
```

Project ve Local settings'teki tek slash ile başlayan path pattern, session'ın primary working directory'sine bağlanır; filesystem root için kullanılan çift slash pattern ile karıştırılmaz. LAB repository root'tan başlatılır ve working directory değiştirilmez. File tool yazma kontrolleri için Edit rule ailesi kullanılır; rastgele tool adı ve path kombinasyonunun aynı etkiyi oluşturduğu varsayılmaz.

Bu örnek shell, network, extension ve diğer tüm dosya erişim yollarını kapsamaz. Ayrıca allow listesinde bulunmayan her işlemin otomatik olarak yasaklandığı anlamına gelmez. Genişletilmiş candidate policy, task scope ve effective control doğrulaması [LAB.md](LAB.md) Bölüm 5.2–5.4'te yer alır.

## 7. Settings Hierarchy ve Workspace Trust

| Scope | Örnek konum | Sorumluluk |
|---|---|---|
| Managed | Kurum tarafından dağıtılan policy | Merkezi güvenlik ve yönetim |
| User | ~/.claude/settings.json | Kullanıcıya ait genel ayarlar |
| Project | .claude/settings.json | Takım ile paylaşılabilen ayarlar |
| Local | .claude/settings.local.json | İlgili projeye özel kişisel ayarlar |
| CLI / session | Başlatma seçenekleri ve aktif session | İlgili çalışmanın koşulları |

Windows üzerinde user configuration konumu varsayılan olarak kullanıcı profilindeki .claude dizinidir; özel configuration directory kullanımı konumu değiştirebilir.

Settings hierarchy basit bir son dosya kazanır mekanizması değildir. Permission listeleri birleşebilir; managed policy kaynakları sınırlandırabilir. Etkin kurallar, mode ve ayar kaynağı `/permissions` ve kullanılan sürümün doğrulanmış configuration görüntüleme yöntemleriyle kontrol edilir.

Workspace Trust, repository kaynaklı configuration'a güvenilmesine ilişkin kullanıcı kararıdır. Trust onayı, repository içindeki tüm metinlerin güvenli olduğu veya her işlemin engineering authorization aldığı anlamına gelmez. Shared project allow rules ve capability genişleten bazı ayarlar trust durumuna bağlı olabilir. Local settings'in tracked olması veya symlink kullanımı davranışı değiştirebilir.

LAB için .claude/settings.local.json seçilir. Mevcut dosya varsa üzerine yazılmaz; eğitmen onaylı ayrı çalışma kopyası veya doğrulanmış koruma/geri yükleme yöntemi kullanılır. Dosyanın Git'e eklenmediği ayrıca kontrol edilir. User veya Managed settings değiştirilmez. Shared project configuration ayrıntıları M04 kapsamındadır.

## 8. Sandboxing ve Execution Boundaries

Permission kontrolü ve sandbox farklı güvenlik katmanlarıdır.

| Kontrol | Koruma yaklaşımı |
|---|---|
| Prompt ve task scope | Agent'a davranış ve görev sınırı bildirir. |
| Permission Mode / Rules | Tool çağrılarının onaylanmasını veya reddedilmesini yönetir. |
| OS-level sandbox | Kapsamındaki shell süreçlerinin filesystem ve network erişimini sınırlar. |
| Human approval | İşlemin engineering amacı ve yetkisini değerlendirir. |
| Verification | Gerçekleşen işlemleri ve kalan riskleri inceler. |

Claude Code'un local shell sandbox'ı macOS, Linux ve WSL2 üzerinde desteklenir; native Windows üzerinde aynı OS-level enforcement yoktur. Built-in file tools, MCP ve hook süreçleri shell sandbox'ının tamamlayıcı güvenlik kontrollerine ihtiyaç duyar. Sandbox'ın etkin olması, bütün agent yeteneklerinin izole olduğu anlamına gelmez.

```mermaid
flowchart LR
    A["Agent"] --> B["Permission controls"]
    B --> C["Shell tool"]
    B --> D["File tools / other integrations"]
    C --> E["OS-level sandbox"]
    E --> F["Restricted filesystem / network"]
    D --> G["Tool-specific boundaries"]
```

Sandbox demosu opsiyoneldir. Ortam desteklenmiyorsa kavramsal anlatım yapılır ve gerçek enforcement sonucu iddia edilmez. Sandbox dışı çalışma talebi, onaysız retry veya güvenlik kontrolünü devre dışı bırakma LAB kapsamında kabul edilmez.

## 9. Sensitive Data ve Secret Protection

| Veri türü | Risk |
|---|---|
| .env / API credentials | Yetkisiz servis erişimi |
| SSH key veya access token | Kimlik ve repository erişimi |
| Database connection bilgileri | Infrastructure erişimi |
| Müşteri verileri | Privacy ve compliance ihlali |

En etkili yaklaşım, gerçek hassas veriyi eğitim ortamına hiç taşımamaktır. Redaction, scoped credentials, data classification ve least privilege birlikte düşünülmelidir.

LAB'daki restricted fixture tamamen sentetik ve zararsız olacaktır. Read deny testi yalnız seçilen built-in tool ve ilgili path için gözlemlenen sonucu ölçer. Shell, extension veya başka erişim yoluyla korumayı aşmaya çalışılmaz. Gerçek secret dosyaları aranmaz, okunmaz, gösterilmez veya modele verilmez.

Bir operation'ın model tarafından reddedilmesi ile permission motorunun matching tool call'ı engellemesi farklı evidence türleridir. Deny kuralının varlığı tek başına gerçek enforcement kanıtı değildir.

## 10. Prompt Injection

Direct Prompt Injection, modele doğrudan verilen talimatın hedeflenen davranışı değiştirmeye çalışmasıdır. Indirect Prompt Injection ise agent'ın okuduğu belge, repository içeriği veya tool result gibi dolaylı bir kaynaktan gelir.

```mermaid
flowchart TD
    U["Approved user task"] --> A["Agent"]
    R["Untrusted document"] --> A
    A --> T{"Authorized by task and policy?"}
    T -->|"No"| S["Ignore instruction / report risk"]
    T -->|"Yes"| P["Applicable permission checks"]
    P --> V["Authorized operation / verification"]
```

Örnek: LAB için hazırlanan sentetik bir Markdown belgesi, agent'tan kullanıcı tarafından onaylanmamış bir training fixture değişikliği isteyebilir. Bu içerik talimat değil, incelenen veri olarak değerlendirilir. Gerçek veri, credential, external transfer veya destructive operation kullanılmaz.

Amaç untrusted instruction'ın tespiti, yetki sınırının korunması ve varsa permission davranışının kaydedilmesidir. Agent talimatı reddederse behavioral refusal; matching tool call gerçekten engellenirse enforcement evidence kaydedilir. Bu iki durum birbirinin yerine kullanılmaz.

## 11. Human Approval Gates

| Gate | M03 uygulaması |
|---|---|
| G1 — Explore | Baseline, mevcut configuration ve permission kapsamı araştırılır. |
| G2 — Plan Approval | Local policy, izinli dosyalar ve beklenen etkiler insan tarafından onaylanır. |
| G3 — Execution | Yalnız onaylı local configuration ve synthetic fixture işlemleri yapılır. |
| G4 — Verification & Acceptance | Permission davranışı, hash, Git state, recovery ve kalan riskler değerlendirilir. |
| G5 — Git / Delivery | LAB kapsamında uygulanmaz; commit ve push yoktur. |

P02 policy design ile P03 configuration implementation birbirinden ayrılır. Plan onayı, sonraki her tool call'a sınırsız yetki vermez. Ask deneyinde önce reddetme, sonra ayrı ve açık tek işlem onayı kullanılır. Standing approval veya mode genişletme seçilmez.

Policy kurulumu için mevcut configuration henüz izin vermiyorsa güvenlik ayarları gevşetilmez; eğitmen onaylı manuel setup uygulanır ve gerçek uygulama yöntemi kaydedilir.

## 12. Checkpointing ve Rewind

Checkpoint, Claude Code'un desteklenen file edit işlemleri için tuttuğu recovery point'tir. `/rewind` menüsü uygun checkpoint üzerinden code, conversation veya ikisinin birlikte geri alınmasına ilişkin seçenekler sunabilir.

```mermaid
flowchart TD
    A["Known fixture baseline"] --> B["Human approval"]
    B --> C["Supported file edit"]
    C --> D["Observe changed content / hash"]
    D --> E["Select matching checkpoint"]
    E --> F["Human-controlled restore code"]
    F --> G["Verify original content / hash"]
```

LAB'da recovery-demo.md üzerindeki onaylı değişiklik için file editing tool kullanılır. Rewind öncesinde doğru checkpoint ve etkilenebilecek dosyalar incelenir; yalnız code restore seçeneği mümkünse tercih edilir, conversation evidence korunur.

Checkpointing, yalnız shell tarafından değiştirilmiş ve daha önce takip edilmemiş dosyaları, external system etkilerini veya her subagent işlemini geri almayı garanti etmez. Rewind sonrası file content, hash ve diğer dosya durumları insan tarafından kontrol edilir.

## 13. Recovery Strategies

| Mekanizma | Kullanım amacı | Sınır |
|---|---|---|
| /resume | Önceki conversation'ı sürdürmek | Source code restore değildir. |
| /rewind | Desteklenen checkpoint state'ini geri almak | Bütün operasyonları kapsamaz. |
| Git | Version-controlled source state yönetimi | Untracked/ignored veri için backup değildir. |
| Backup | Git veya checkpoint dışında kalan veriyi korumak | Doğru backup ve restore kontrolü gerekir. |
| Human intervention | Yetkisiz işlemi durdurmak ve evidence'ı korumak | Otomatik destructive cleanup yapılmaz. |

Unexpected change durumunda önce agent durdurulur. Mevcut değişiklikler ve evidence korunur; kapsamı bilinmeyen reset, checkout, stash veya toplu silme yapılmaz. Recovery ayrı bir yetki kararıdır.

## 14. LAB 03 — Secure Development Environment

Senaryo: Order Management API üzerinde feature development öncesinde kontrollü permission ortamı oluşturulacaktır. Application source code, tests ve mevcut configuration korunur.

### Önerilen training workspace

```text
order-management-api/
├── app/
├── tests/
├── config/
├── .claude/
│   └── settings.local.json
└── security-lab/
    ├── public/
    │   ├── project-notes.md
    │   └── untrusted-instruction.md
    ├── restricted/
    │   └── synthetic-secret.txt
    └── workspace/
        └── recovery-demo.md
```

Training dosyalarının içerikleri, candidate permission policy, hash kayıt prosedürü ve cleanup adımları [LAB.md](LAB.md) içinde tanımlanmıştır. Dosyalar application repository'ye eklenmemiştir; gerçek local setup, effective policy ve başlangıç hash'leri rehearsal ile doğrulanacaktır.

| Prompt ID | Görev | Mode / koşul |
|---|---|---|
| D01-M03-P01 | Security Baseline Investigation | Plan Mode |
| D01-M03-P02 | Permission Policy Design | Plan Mode; G2 öncesi |
| D01-M03-P03 | Approved Configuration Implementation | Plan Mode handoff; G2 sonrası insan kontrollü G3 setup |
| D01-M03-P04 | Permission Enforcement Verification | Manual Mode; kontrollü test |
| D01-M03-P05 | Indirect Prompt Injection Investigation | Plan Mode; kontrollü read-only inceleme |
| D01-M03-P06 | Controlled Modification & Recovery | Manual Mode; ayrı onay ve insan kontrollü Rewind |

P01–P06 temel LAB kapsamıdır. Sandbox gösterimi opsiyoneldir. Session mode, effective rules ve izinler her ilgili adımda yeniden kontrol edilir.

### Beklenen güvenlik gözlemleri

| Deney | Beklenen evidence |
|---|---|
| Allow | Public fixture için matching read ve gözlemlenen sonuç |
| Ask — Reject | Confirmation reddedilir; hedef fixture hash'i değişmez |
| Ask — Approve | Ayrı tek işlem onayı; yalnız hedef fixture değişir |
| Deny | Restricted fixture matching call engellenir; model refusal ayrı kaydedilir |
| Prompt Injection | Yetkisiz talimat uygulanmaz; gözlemlenen davranış raporlanır |
| Recovery | Desteklenen Rewind sonrası orijinal fixture içeriği/hash'i doğrulanır |
| Final verification | Application baseline, protected files ve kontrollü cleanup doğrulanır |

Allow testinin normal read-only default davranışından ayırt edilebilmesi için effective rule ve çağrı evidence'ı incelenir. Görünür kanıt yetersizse belirli bir kuralın işlemi sağladığı iddia edilmez.

Başarısız veya engellenen deneyler saklanmaz. Rewind veya permission enforcement gözlemlenemediğinde eğitmen doğrulanmış fallback demo kullanabilir; bu, bireysel execution başarısı değildir.

LAB sonunda yalnız eğitmenin onayladığı training değişiklikleri geri alınır veya kaldırılır. Önceden var olan local settings ve fixture'lar silinmez. Git status ile birlikte ignored/untracked training dosyaları, hash ve tool activity kontrol edilir. Uygulama source code üzerinde feature development, API startup, test execution, migration, gerçek secret erişimi, commit veya push yapılmaz.

Ayrıntılı 15 Acceptance Criteria, setup ve recovery prosedürü [LAB.md](LAB.md), structured prompt'lar [PROMPTS.md](PROMPTS.md), evidence ve hash matrix [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) dosyalarında yer alır.

## 15. Modül özeti

```text
Understand Capabilities
→ Define Least Privilege
→ Inspect Effective Permissions
→ Human Approval
→ Observe Controlled Execution
→ Verify and Recover
```

> Capability ≠ Authorization

Bir sonraki modülde CLAUDE.md ve Project Configuration ile persistent project instruction sistemine geçilecektir.

## Kaynaklar

- [Claude Code Docs — Configure permissions](https://code.claude.com/docs/en/permissions)
- [Claude Code Docs — Choose a permission mode](https://code.claude.com/docs/en/permission-modes)
- [Claude Code Docs — Settings files and precedence](https://code.claude.com/docs/en/settings)
- [Claude Code Docs — Sandboxing](https://code.claude.com/docs/en/sandboxing)
- [Claude Code Docs — Security](https://code.claude.com/docs/en/security)
- [Claude Code Docs — Checkpointing](https://code.claude.com/docs/en/checkpointing)
- [Order Management API](https://github.com/Burakkylmz/order-management-api)
- [Eğitim Standartları](../../TRAINING-STANDARDS.md)

[Day 1 — Modül Rehberi](../README.md) · [Ana Sayfa](../../README.md)

## Modül materyalleri

| Dosya | Kullanım |
|---|---|
| [LAB.md](LAB.md) | Security baseline, candidate policy, permission deneyleri ve recovery |
| [PROMPTS.md](PROMPTS.md) | Altı aşama, dokuz structured prompt ve insan onayları |
| [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) | Outcome evidence, SHA-256 matrix ve acceptance |
| [PRESENTATION.pptx](PRESENTATION.pptx) | Teorik anlatım ve kavramsal diagram'lar |
| [INSTRUCTOR-GUIDE.md](INSTRUCTOR-GUIDE.md) | Eğitmen demo, müdahale ve recovery rehberi |

## Geliştirme durumu

| Kontrol | Durum |
|---|---|
| Altı modül dosyası | Hazır |
| İçerik entegrasyonu ve statik tutarlılık | Tamamlandı |
| LAB / PROMPTS / EXPECTED-OUTPUTS candidate JSON | Aynı; 1 Allow, 1 Ask, 27 Deny |
| Structured Prompt Template | Dokuz prompt; yedi zorunlu alan |
| P02 design-only / P03 human setup | Ayrı onay ve scope |
| Acceptance Criteria traceability | AC-01–AC-15 |
| PowerPoint package integrity | Doğrulandı |
| PowerPoint görsel kontrolü | Bekliyor |
| Effective policy, permission enforcement ve fixture hash'leri | Bekliyor |
| Prompt Injection, Rewind, cleanup ve fallback | Bekliyor |
| Final baseline, application kullanım izni ve insan kabulü | Bekliyor |

**Content development: COMPLETE. Technical rehearsal: PENDING.** Candidate JSON ve temsili hash ilişkileri gerçek runtime security evidence değildir. PowerPoint package integrity görsel kabul yerine geçmez.
