# M01 — Claude Code Architecture & Agentic Harness

Claude Code'un bir developer görevini nasıl analiz ettiğini, araçları nasıl kullandığını ve elde ettiği sonuçlara göre nasıl ilerlediğini inceleyeceğiz. Bu modülde amaç kod üretmek değil, agent davranışını anlamaktır.

| Bilgi | Değer |
|---|---|
| Eğitim günü | Day 1 |
| Uygulama | LAB 01 — Repository Investigation |
| Application repository | [Order Management API](https://github.com/Burakkylmz/order-management-api) |
| Çalışma modu | Plan Mode |
| Değişiklik kapsamı | Read-only investigation |

## 1. Öğrenme hedefleri

Bu modül sonunda katılımcının:

- AI Coding Assistant ve agentic coding system arasındaki çalışma farkını açıklayabilmesi,
- LLM, Agent ve Agentic Harness kavramlarını ayırt edebilmesi,
- Agentic Loop içindeki context gathering, action ve verification adımlarını açıklayabilmesi,
- Tool Calling, Tool Execution ve Tool Result ilişkisini tanımlayabilmesi,
- Claude Code'un bir repository'yi nasıl keşfettiğini gözlemleyebilmesi,
- Developer'ın yetkilendirme ve doğrulama sorumluluğunu açıklayabilmesi

hedeflenmektedir.

## 2. Ön koşullar

- Claude Code kurulmuş ve authentication tamamlanmış olmalıdır.
- Git ve terminal erişimi hazır olmalıdır.
- `order-management-api` ayrı bir çalışma dizininde, eğitim için belirlenen Git ref üzerinde bulunmalıdır. Başlangıç ref'i rehearsal sırasında doğrulanacaktır.
- Claude Code oturumu açılmadan önce doğru repository dizininde bulunulduğu kontrol edilmelidir.

İleri Python veya FastAPI bilgisi varsayılmaz. Bu LAB için API'yi başlatmak, veritabanı oluşturmak veya dependency yüklemek gerekli değildir. Kurulum ve kullanım izinleri eğitim öncesinde kontrol edilir.

## 3. AI Coding Assistant vs. Agentic Coding System

Bir LLM'e kod örneği sormak ile bir agent'a repository üzerinde görev vermek aynı çalışma biçimi değildir.

| Özellik | Temel LLM sohbeti | Agentic coding system |
|---|---|---|
| Girdi | Soru ve verilen context | Engineering task ve erişilebilir çalışma ortamı |
| Çalışma | Yanıt üretimi | Araştırma, araç kullanımı ve sonuç değerlendirme |
| Repository | Kullanıcının sağladığı bilgiler | Yetkili araçlarla ilgili dosyaların keşfi |
| Çıktı | Açıklama veya kod önerisi | Göreve göre analiz, değişiklik veya verification evidence |

Bu karşılaştırma çalışma biçimlerini anlatır; modern AI coding assistant ürünleri de agentic özellikler sunabilir.

## 4. LLM vs. Agent vs. Agentic Harness

| Kavram | Sorumluluk |
|---|---|
| LLM (Large Language Model) | Verilen context'i yorumlar, yanıt ve araç kullanımı için karar üretir. |
| Agent | Belirli bir hedef doğrultusunda model, araç ve geri bildirim kullanan sistem davranışıdır. |
| Agentic Harness | Modeli çalışma ortamına bağlayan; araçları, context akışını, execution ve yapılandırılmış kontrolleri yöneten katmandır. |

Claude Code, Claude modelini yazılım geliştirme ortamıyla buluşturan agentic harness olarak ele alınabilir. Agent kavramı burada ayrı bir model veya bağımsız bir process anlamına gelmez.

## 5. Claude Code Architecture

Aşağıdaki diagram, eğitim amaçlı kavramsal bir modeldir. Claude Code'un özel internal implementation'ını veya fiziksel deployment mimarisini göstermez.

```mermaid
flowchart TD
    DEV["Developer: görev ve onay"] <-->|"İstek / sonuç"| H
    subgraph CC["Claude Code — Agentic Harness"]
        H["Orchestration / Agentic Loop"]
        C["Context Management"]
        P["Permission Controls"]
        T["Tool Execution"]
        H <--> C
        H --> P
        P -->|"İzin verilen işlem"| T
        T -->|"Tool Result"| H
    end
    H <-->|"Context / model yanıtı"| L["Claude LLM"]
    T <-->|"Yetkili erişim"| W["Repository / File System / Terminal / Git"]
```

Model ile harness farklı sorumluluklara sahiptir. Model bir işlem önerebilir; işlemin gerçekten yürütülmesi mevcut araçlara, permission ayarlarına ve çalışma ortamına bağlıdır. Context ve permission detayları M02 ve M03'te incelenecektir.

## 6. Agentic Loop

Agentic Loop, bir görevin ilerleyişini araçlardan elde edilen yeni bilgilerle şekillendiren döngüdür.

```mermaid
flowchart TD
    A["Developer Task"] --> B["Gather Context"]
    B --> C["Take Action"]
    C --> D["Verify Results"]
    D --> E{"Ek işlem gerekli mi?"}
    E -->|"Evet"| B
    E -->|"Hayır"| F["Result & Human Review"]
```

Bu aşamalar her görevde aynı sırada gerçekleşmek zorunda değildir. Read-only bir araştırmada dosya okuma ve arama da birer action'dır; kaynak kodu değiştirmek gerekmez. Bir bug fix ise test sonuçlarına göre birden fazla döngü gerektirebilir.

Örneğin, sipariş onaylama sürecinin nasıl çalıştığı sorulduğunda Claude Code ilgili endpoint'i arayabilir, service ve domain kodunu okuyabilir, testlerdeki beklentileri inceleyebilir ve bulgularını karşılaştırabilir.

## 7. Tool Calling, Tool Execution ve Feedback

| Aşama | Açıklama |
|---|---|
| Tool Selection | Model, göreve uygun aracı seçer. |
| Tool Call | Yapılması istenen işlem ve parametreler tanımlanır. |
| Permission Check | Harness, işlemi geçerli yetki sınırlarına göre değerlendirir. |
| Tool Execution | İzin verilen işlem yürütülür. |
| Tool Result | Dosya içeriği, arama sonucu veya command output modele geri iletilir. |
| Feedback | Model yeni bilgiyi değerlendirir ve sonraki adımı belirler. |

Dosya okuma, içerik arama, dosya düzenleme ve terminal komutları farklı tool capability'leridir. LAB 01 yalnızca araştırma için gerekli read-only capability'leri kullanır.

Bir tool result, işlemin gerçekten ne döndürdüğünü gösterir; modelin bu sonucu doğru yorumladığını tek başına garanti etmez.

## 8. Repository Awareness

Repository Awareness, agent'ın proje hakkında gerekli bilgiyi dosyalar, symbols, yapılandırma ve testler üzerinden edinmesidir. Tüm repository'nin eksiksiz şekilde model context'ine yüklendiği anlamına gelmez.

Order Management API üzerinde incelenecek başlıca alanlar:

| Konum | İnceleme amacı |
|---|---|
| `app/main.py` | Application entry point ve application factory |
| `app/bootstrap.py` | Composition root ve bağımlılıkların bağlanması |
| `app/presentation/` | REST API ve request/response sözleşmeleri |
| `app/application/` | Use case'ler ve application contracts |
| `app/domain/` | Business rules ve domain invariants |
| `app/infrastructure/` | Persistence ve configuration |
| `tests/` | Mevcut davranışı koruyan testler |
| `pyproject.toml`, `uv.lock` | Teknolojiler ve dependency management |

README ve mimari dokümanlar araştırmanın başlangıç noktası olabilir. Ancak teknik bulgular source code ve testlerle karşılaştırılmalıdır; eski dokümantasyon tek başına güncel davranışın kanıtı değildir.

## 9. Human-in-the-Loop

Developer görevi tanımlar, izin verilen kapsamı belirler, bulguları kontrol eder ve sonraki adıma karar verir.

- Araç erişimi, işlem yapma yetkisiyle aynı şey değildir.
- Plan Mode, bu LAB için seçilen çalışma biçimidir; tek başına eksiksiz bir güvenlik sınırı olarak görülmemelidir.
- Agent beklenmeyen bir değişiklik veya riskli işlem önerirse ilerlemeden önce durulur.
- Modelin açıklamaları kaynak dosyalar ve testler üzerinden kontrol edilir.

> Agentic ≠ Autonomous

## 10. LAB 01 — Repository Investigation

Senaryo: Yeni bir software engineer, Order Management API repository'sine katılır. İlk görevi yeni bir feature geliştirmek değil, mevcut sistemi anlamaktır.

| Prompt ID | Görev | Öncelik |
|---|---|---|
| D01-M01-P01 | Repository Discovery — high-level working map | Zorunlu |
| D01-M01-P02 | Architecture Discovery — katmanlar ve dependency yönleri | Zorunlu |
| D01-M01-P03 | Request Flow Investigation — order confirmation akışı | Opsiyonel |

Odaklanılacak endpoint: `POST /api/v1/orders/{order_id}/confirm`.

Beklenen çıktı, dosya yolları ve ilgili symbols ile desteklenen bir investigation report'tur. Rapor başlangıçta oturum yanıtı olarak üretilir; application repository'ye yazılmaz.

Source code veya configuration değiştirilmez; dependency kurulmaz, test çalıştırılmaz, harici sistemlere erişilmez (Claude hizmetinin normal çalışması hariç), commit veya push yapılmaz. Yalnızca izin verilen read-only inceleme ve Git durum kontrolü gerçekleştirilir.

Ayrıntılı görevler, acceptance criteria ve recovery adımları [LAB.md](LAB.md) dosyasında yer alır. Prompt'lar [PROMPTS.md](PROMPTS.md), doğrulama örnekleri [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) içinde yer alır.

## 11. Modül özeti

```text
Developer Task
→ Repository Discovery
→ Tool Selection
→ Observation
→ Evidence-Based Findings
→ Human Review
```

Claude Code'un ürettiği sonucun yanında hangi bilgiyi nasıl bulduğunu ve hangi kanıta dayandığını değerlendirmek önemlidir. Bir sonraki modülde context ve session yönetimi ele alınacaktır.

## Kaynaklar

- [Claude Code Docs — How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works)
- [Claude Code Docs — Overview](https://code.claude.com/docs/en/overview)
- [Order Management API](https://github.com/Burakkylmz/order-management-api)
- [Eğitim Standartları](../../TRAINING-STANDARDS.md)

## Modül materyalleri

| Dosya | Kullanım |
|---|---|
| [LAB.md](LAB.md) | Uygulama senaryosu, görevler ve acceptance criteria |
| [PROMPTS.md](PROMPTS.md) | Kopyalanabilir prompt'lar |
| [EXPECTED-OUTPUTS.md](EXPECTED-OUTPUTS.md) | Kaynak temelli referans ve verification |
| [PRESENTATION.pptx](PRESENTATION.pptx) | Teorik anlatım |
| [INSTRUCTOR-GUIDE.md](INSTRUCTOR-GUIDE.md) | Eğitmen rehberi |

[Day 1 — Modül Rehberi](../README.md) · [Ana Sayfa](../../README.md)

## Geliştirme durumu

| Kontrol | Durum |
|---|---|
| Altı modül dosyası | Hazır |
| İçerik entegrasyonu ve statik tutarlılık incelemesi | Tamamlandı |
| PowerPoint package integrity | Doğrulandı |
| PowerPoint görsel kontrolü | Eğitmen onayladı — 2026-12-10 |
| Claude Code execution ve permission behavior | Bekliyor |
| Final application baseline ve recovery | Bekliyor |
| Teknik rehearsal ve nihai modül kabulü | Bekliyor |

**Content development: COMPLETE. Technical rehearsal: PENDING.** Görsel kontrol eğitmenin bildirimine dayanır; Claude Code LAB execution sonucu olarak değerlendirilmez.
