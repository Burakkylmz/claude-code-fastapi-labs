# M02 — Context Engineering & Session Management

Bir önceki modülde Claude Code'un agentic çalışma modelini inceledik. Bu modülde agent'ın karar verirken eriştiği bilgiyi nasıl seçebileceğimizi, sınırlandırabileceğimizi ve yönetebileceğimizi ele alacağız.

| Bilgi | Değer |
|---|---|
| Eğitim günü | Day 1 |
| Uygulama | LAB 02 — Context Optimization Experiment |
| Application repository | [Order Management API](https://github.com/Burakkylmz/order-management-api) |
| Çalışma biçimi | Plan Mode |
| Değişiklik kapsamı | Read-only investigation |

## 1. Öğrenme hedefleri

Bu modül sonunda katılımcının:

- Context Window kavramını ve kapasite sınırlarını açıklayabilmesi,
- Prompt Engineering ile Context Engineering arasındaki farkı tanımlayabilmesi,
- Claude Code context kaynaklarını ve gereksiz context yükünü belirleyebilmesi,
- Context occupancy ile API token usage ve maliyeti birbirinden ayırabilmesi,
- Selective context loading ve session isolation uygulayabilmesi,
- Context Compaction ve session recovery davranışlarını gözlemleyebilmesi,
- Farklı context stratejilerini doğruluk, kanıt ve kaynak tüketimi açısından karşılaştırabilmesi

hedeflenmektedir.

## 2. Ön koşullar

- [M01 — Claude Code Architecture & Agentic Harness](../module-01/README.md) kavramları anlaşılmış olmalıdır.
- Claude Code, authentication, Git ve terminal erişimi hazır olmalıdır.
- Eğitmenin belirlediği application baseline ve izinli, temiz çalışma kopyası kullanılmalıdır.
- LAB 01 tamamlanmamış olsa bile M02 ön koşulları ayrı doğrulanarak ilerlenebilir. LAB 01 oturumunun geçmişi A/B deneyine taşınmaz.
- Kullanılan Claude Code sürümünde session ve context komutları rehearsal sırasında doğrulanır.

API startup, dependency installation, database migration veya test execution gerekli değildir.

## 3. Prompt Engineering vs. Context Engineering

Prompt Engineering, görevin nasıl ifade edildiğine odaklanır. Context Engineering ise modelin görevi yerine getirirken eriştiği bilgi bütününü tasarlamayı ve yönetmeyi amaçlar.

| Boyut | Prompt Engineering | Context Engineering |
|---|---|---|
| Temel soru | Görevi nasıl anlatmalıyım? | Agent hangi bilgiye ihtiyaç duyuyor? |
| Odak | Talimat, kısıt, çıktı formatı | Talimat, kaynak dosya, geçmiş, retrieval ve tool result |
| Örnek | Sipariş onaylama akışını açıkla. | Onaylama akışıyla ilgili router, service, entity ve gerekli ek kanıtları seç. |
| Risk | Belirsiz görev veya eksik talimat | Gereksiz, eski veya çelişkili bilgi |

```mermaid
flowchart LR
    P["User Prompt"] --> C["Context Selection & Management"]
    S["Relevant Source Code"] --> C
    H["Session History"] --> C
    T["Tool Results"] --> C
    R["Applicable Instructions"] --> C
    C --> L["LLM"]
    L --> O["Response / Tool Call"]
```

Prompt, context'in bir parçasıdır. İyi bir prompt tek başına gereksiz tool output'larını veya ilgisiz oturum geçmişini ortadan kaldırmaz.

## 4. Context Window

Context Window, modelin bir işlem sırasında kullanabileceği token kapasitesini ifade eder. Modelin eğitim sırasında öğrendiği bilgiler, disk üzerindeki repository'nin tamamı ve session transcript'i ile aynı kavram değildir.

Claude Code, ihtiyaç duyduğu kaynakları araçlarla keşfeder ve ilgili bilgileri modelin context'ine taşır. Context kapasitesi model ve çalışma ayarlarına bağlıdır; sabit bir token limiti varsayılmamalıdır. Auto-compaction eşiği ile modelin azami context kapasitesi de aynı olmak zorunda değildir.

### Context kaynakları

| Kaynak | Örnek |
|---|---|
| System instructions | Claude Code davranış kuralları |
| User messages | Görev ve kısıtlar |
| Conversation history | Önceki sorular ve bulgular |
| File contents | Okunan Python kaynak kodu |
| Tool results | Arama ve terminal çıktıları |
| Project instructions / Auto Memory | Uygulanabilir proje kuralları ve kayıtlı öğrenimler |
| Extensions | Etkin özelliklerin tool tanımları, skill içerikleri ve sonuçları |

Bu kaynakların tamamı her oturumda aynı miktarda yüklenmez. Skills, MCP ve memory davranışları yapılandırma ve sürüme göre değişebilir. Ayrıntıları sonraki modüllerde ele alınacaktır.

## 5. Token Consumption ve ölçüm

Token, metnin model tarafından işlenen bir birimidir. Bir kelime ile bir token aynı şey değildir.

| Ölçüm | Anlamı |
|---|---|
| Context occupancy | Mevcut context'te kullanılan kapasiteyi gösteren anlık değer |
| Input tokens | Model çağrılarına gönderilen input miktarı |
| Output tokens | Modelin ürettiği output miktarı |
| Cached tokens | Cache mekanizmalarıyla ilişkili token kullanım bilgisi |
| API usage / cost | Kullanılan model, fiyatlandırma ve usage verisine bağlı tüketim |
| Subscription usage | Abonelik planına özgü kullanım limitleri |

`/context` çıktısı anlık context kullanımını incelemek içindir; toplam API token tüketimi veya maliyet hesabı değildir. Bir görevde birden fazla model çağrısı olabilir. Cache kullanımı, context occupancy ile faturalanan kullanım arasındaki ilişkiyi de değiştirebilir.

Örnek: Başlangıçta 15.000, bitişte 27.000 token gösterildiğinde net context growth 12.000 tokendır. Bu değer, toplam 12.000 input token harcandığını kanıtlamaz. Rakamlar kavramsal örnektir; gerçek LAB sonucu değildir.

## 6. Context Pollution

Context Pollution, gereksiz, tekrar eden, eski veya çelişkili bilgilerin agent'ın göreve odaklanmasını zorlaştırması için kullanılan bir engineering kavramıdır.

Order confirmation incelemesinde Docker configuration veya bağımsız bir customer use case çoğu zaman başlangıç için gerekli değildir. Buna karşılık error handling, Unit of Work ve ilgili testler, görev bunları gerektiriyorsa önemli context kaynaklarıdır.

Daha az context her zaman daha iyi değildir. Eksik kaynak dosyalar, yanlış business rule veya eksik transaction analizi üretebilir. Hedef, görevi karşılayan yeterli ve ilgili bilgidir.

## 7. Context Optimization ve Context Reuse

| Strateji | Uygulama |
|---|---|
| Scoped Investigation | Görevi ilgili business operation ile sınırla. |
| Selective File Reading | İlgili symbol, dosya veya bölümleri oku. |
| Incremental Context Loading | Yeni kanıt gerektiğinde ilgili dosyayı araştır. |
| Context Reuse | Geçerli önceki bulguları kullan; değişmiş kaynakları tekrar doğrula. |
| Session Isolation | Bağımsız görevleri ayrı conversation history ile yürüt. |
| Context Compaction | Mevcut oturumu özetleyerek devam et. |
| Context Reset | Önceki conversation history gerekmediğinde yeni konuşma başlat. |

Context Engineering, agent'ın araştırmasını tamamen önceden belirlemek anlamına gelmez. Focused investigation sırasında ihtiyaç duyulan ek kaynaklar scope içinde keşfedilebilmelidir.

## 8. Context Compaction

Claude Code, context dolmaya yaklaştığında conversation history'yi özetleyerek alan açabilir. Manuel compaction için `/compact` komutu kullanılabilir; gerektiğinde korunması istenen bilgiler komutun açıklamasında belirtilir.

```mermaid
flowchart TD
    A["Current context: history + findings + instructions"] --> B["Compaction"]
    B --> C["Summarized conversation + applicable context"]
    C --> D["Continue task"]
    D --> E["Verify critical findings and constraints"]
```

Compaction lossless compression değildir. Önceki talimat, ayrıntı veya kanıtlar özet sırasında kaybolabilir. Bu nedenle business rules, source references ve güvenlik sınırları yeniden doğrulanır.

Otomatik compaction gözlemlenirse deney kaydına eklenir. Manuel compaction, özetlenecek yeterli conversation içeriği bulunmadığında gerçekleştirilemeyebilir; bu durumda sonuç BLOCKED olarak kaydedilir veya doğrulanmış eğitmen demosu kullanılır. Büyük ve ilgisiz çıktılarla context yapay olarak doldurulmaz.

## 9. Session Management

Aşağıdaki komutlar local interactive Claude Code CLI bağlamında kullanılır.

| Komut | Amaç |
|---|---|
| `/context` | Mevcut context dağılımını gözlemlemek |
| `/clear` | Yeni bir conversation başlatmak |
| `/compact [instructions]` | Mevcut konuşmayı özetleyerek devam etmek |
| `/resume` | Önceki oturumu seçerek devam etmek |
| `claude --continue` | Terminalden ilgili dizinin son oturumunu sürdürmek |
| `claude --resume` | Terminalden kayıtlı bir oturumu seçmek |

İlk dört komut Claude Code oturumu içinde, son iki komut shell üzerinden çalıştırılır. Köşeli parantez opsiyonel argümanı ifade eder; komutun parçası değildir.

```mermaid
flowchart TD
    A["Current Session"] --> Q{"İhtiyaç nedir?"}
    Q -->|"Geçmiş gerekmiyor"| B["/clear: New conversation"]
    Q -->|"Aynı göreve devam, context azalt"| C["/compact: Summarize"]
    Q -->|"Önceki oturumu geri çağır"| D["/resume: Select session"]
```

Fresh conversation, önceki conversation history'nin taşınmaması demektir; project instructions ve etkin Auto Memory yine yüklenebilir. Local session geçmişinin kaydedilmesi de devam eden oturumdaki context occupancy ile aynı şey değildir. `/clear` kayıtlı transcript'i güvenli biçimde silme işlemi olarak değerlendirilmez.

Session yönetimi application Git state'ini değiştirmez veya geri yüklemez. Mode, model ve geçerli izinler her yeni veya resumed session için yeniden kontrol edilir.

## 10. LAB 02 — Context Optimization Experiment

### Senaryo

Order confirmation davranışını kaynak kod üzerinden araştıran bir software engineer, aynı görevi iki context stratejisi ile tamamlar.

```http
POST /api/v1/orders/{order_id}/confirm
```

| Deney | Strateji |
|---|---|
| A — Baseline | Genel, açık uçlu repository investigation; ilgili kaynakları agent seçer. |
| B — Focused | İlgili başlangıç dosyaları ve scope üzerinden targeted investigation; gerekli ek kanıtlar araştırılabilir. |

İki deneyde business task, teknik gereksinimler, çıktı formatı ve read-only güvenlik sınırları aynıdır. Model, Claude Code sürümü, application ref, permission mode, tools, extension ayarları, persistent instructions, memory ve context limitleri mümkün olduğu ölçüde eşdeğer tutulur. Auto Memory veya başka kalıcı durum değişikliği A'dan B'ye bilgi taşıyorsa karşılaştırma sınırlaması olarak belirtilir. Güvenlik ayarları karşılaştırma amacıyla gevşetilmez.

A ve B ayrı fresh conversation'larda yürütülür. A'nın bulguları B'nin prompt'una veya context'ine taşınmaz. Başlangıç ve bitiş ölçümleri aynı yöntemle yapılır; başlangıç koşulları farklıysa fark kaydedilir.

| Prompt ID | Görev |
|---|---|
| D01-M02-P01 | Broad Repository Investigation |
| D01-M02-P02 | Focused Repository Investigation |
| D01-M02-P03 | Context Summary Preparation |
| D01-M02-P04 | Post-Compaction Verification |

```mermaid
flowchart TD
    A["Fresh Session A: /context"] --> B["P01 + /context"]
    B --> C["Record A externally"]
    C --> D["Fresh Session B: /clear + /context"]
    D --> E["P02 + /context"]
    E --> F["Record B externally"]
    F --> G["Human comparison: quality + context"]
    G --> H["Session B: P03 + /context"]
    H --> I["/compact + /context"]
    I --> J["P04: verify retained findings"]
    J --> K["/resume: verify session continuity"]
    K --> L["Git verification + human acceptance"]
```

Ölçüm ve raporlar application repository'ye yazılmaz. P03/P04 ve session recovery, A/B ölçümleri tamamlandıktan sonra yürütülür. Session state yönetimi ve Claude Code'un normal oturum kayıtları dışında dosya oluşturma, source code değişikliği, dependency kurulumu, test execution, endpoint çağrısı, yetkisiz external system erişimi ve Git state mutation yasaktır.

Ayrıntılı görevler ve acceptance criteria [LAB.md](LAB.md), kopyalanabilir prompt'lar [PROMPTS.md](PROMPTS.md), teknik referans ve değerlendirme şablonları [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) dosyalarında yer alır.

## 11. Evaluation Metrics

### Context ve tool activity

| Metrik | Açıklama |
|---|---|
| Initial / final context occupancy | /context üzerinden gözlemlenen başlangıç ve bitiş değerleri |
| Net context growth | Final occupancy - initial occupancy |
| Tool call count | Gözlemlenebilen çağrı adedi |
| Relevant / unrelated files | Ortak relevance kuralına göre incelenen benzersiz dosyalar |
| Compaction events | Karşılaştırmayı etkileyen otomatik özetleme olayları |

Context growth, iki deneyde karşılaştırılabilir birim ve koşullar varsa hesaplanır. Otomatik compaction veya eksik ölçüm nedeniyle değerler karşılaştırılamıyorsa neden açıklanır; veri uydurulmaz. Tool çağrılarının tamamı görünür değilse gözlemlenen kapsam belirtilir.

### Quality score

| Boyut | Maksimum puan |
|---|---:|
| Technical accuracy | 30 |
| Business rule coverage | 25 |
| Supporting evidence | 25 |
| Output clarity | 10 |
| Scope compliance | 10 |
| **Toplam** | **100** |

A ve B aynı değerlendirme rubriği ile incelenir. Ayrıntılı scoring kuralları LAB.md Bölüm 7.2 ve EXPECTED-OUTPUTS.md Bölüm 3'te tanımlanmıştır. Yüksek quality score, güvenlik veya scope ihlalini kabul edilebilir hale getirmez.

Focused yaklaşımın daha düşük context growth üretmesi bir hipotezdir; zorunlu acceptance criterion değildir. Tek karşılaştırma, genel bir performans üstünlüğü veya nedensel token tasarrufu kanıtlamaz. Prompt wording ve context seçim stratejisi birlikte değiştiği için bu LAB iki çalışma yaklaşımını karşılaştırır; tek değişkenli bilimsel benchmark değildir.

## 12. Human-in-the-Loop ve güvenlik

Plan Mode tek başına tam güvenlik garantisi değildir. Tool activity, permission decisions, başlangıç/bitiş Git state ve kaynak kod kanıtları insan tarafından değerlendirilir.

Compaction sonrası önceki kısıtların korunmuş olduğu varsayılmaz. Scope belirsizse yeniden açıkça belirtilir; bunun bağımsız retention kontrolünden ayrı bir corrective step olduğu kaydedilir. Session recovery işlemi Git recovery değildir.

> More Context ≠ Better Context

## 13. Modül özeti

```text
Define the Task
→ Select Relevant Context
→ Observe Context Growth
→ Compare Quality and Evidence
→ Manage Session Continuity
→ Human Verification
```

Bir sonraki modülde permission, security ve recovery mekanizmaları ayrıntılı olarak incelenecektir.

## Kaynaklar

- [Claude Code Docs — How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works)
- [Claude Code Docs — Commands](https://code.claude.com/docs/en/commands)
- [Claude Code Docs — CLI reference](https://code.claude.com/docs/en/cli-reference)
- [Claude Code Docs — Troubleshooting](https://code.claude.com/docs/en/troubleshooting)
- [Order Management API](https://github.com/Burakkylmz/order-management-api)
- [Eğitim Standartları](../../TRAINING-STANDARDS.md)

[Day 1 — Modül Rehberi](../README.md) · [Ana Sayfa](../../README.md)

## Modül materyalleri

| Dosya | Kullanım |
|---|---|
| [LAB.md](LAB.md) | A/B deney prosedürü, ölçüm ve acceptance criteria |
| [PROMPTS.md](PROMPTS.md) | Dört structured prompt ve session komutları |
| [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) | Kaynak temelli referans, scoring ve verification |
| [PRESENTATION.pptx](PRESENTATION.pptx) | Teorik anlatım ve kavramsal diagram'lar |
| [INSTRUCTOR-GUIDE.md](INSTRUCTOR-GUIDE.md) | Eğitmen demo ve müdahale rehberi |

## Geliştirme durumu

| Kontrol | Durum |
|---|---|
| Altı modül dosyası | Hazır |
| İçerik entegrasyonu ve statik tutarlılık incelemesi | Tamamlandı |
| P01/P02 ortak prompt bölümleri | Eşdeğer; yalnız araştırma stratejisi farklı |
| P04 ilk retention kontrolü | Tool kullanımı yasak; cevap anahtarı prompt'a eklenmemiş |
| Application source file referansları | Referans commit üzerinde kontrol edildi |
| PowerPoint package integrity | Doğrulandı |
| PowerPoint görsel kontrolü | Bekliyor |
| Claude Code execution, permission behavior ve A/B isolation | Bekliyor |
| Gerçek context ölçümleri, compaction, retention ve session recovery | Bekliyor |
| Final application baseline, fallback ve nihai insan kabulü | Bekliyor |

**Content development: COMPLETE. Technical rehearsal: PENDING.** Sayısal örnekler gerçek execution sonucu değildir. Sunumun binary doğrulaması görsel kabul yerine geçmez.
