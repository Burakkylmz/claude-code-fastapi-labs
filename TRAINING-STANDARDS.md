# Eğitim Standartları ve LAB Şablonu

Bu doküman, on modülün ortak geliştirme ve doğrulama standardıdır. Eğitim içeriğinin amacı Claude Code ile kontrollü, güvenli ve kanıta dayalı yazılım geliştirmeyi öğretmektir. Order Management API bu amaç için kullanılan uygulamadır.

## 1. Dil ve kapsam

- Anlatım, prompt'lar, LAB yönergeleri ve sunumlar Türkçe hazırlanır.
- Software engineering terimleri, dosya yolları, komutlar ve code identifier'lar İngilizce kalır. Yeni teknik terimler ilk kullanımda kısa bir Türkçe açıklamayla tanıtılır.
- Katılımcıların teknik seviyesi henüz bilinmediği için ileri Python, FastAPI veya Claude Code bilgisi varsayılmaz. Gerekli ön bilgiler modül başında kısa biçimde verilir; eğitim ayrı bir Python kursuna dönüşmez.
- On modül, on LAB ve Day 1 / Day 2 organizasyonu korunur. Eğitim materyallerine süre bilgisi, dakika/saat değerleri veya süre planı eklenmez.
- Her modülde zorunlu uygulama ile opsiyonel demo ayrılır. Gereksiz teorik tekrar, belge ve dosya oluşturulmaz.
- Claude Code sürümüne bağlı komutlar, permission mode'ları ve configuration seçenekleri eğitimde seçilen sürüm üzerinde doğrulanır.

## 2. Modül dosya standardı

| Dosya | Zorunlu içerik |
|---|---|
| `README.md` | Modül amacı, öğrenme hedefleri, ön koşullar, kavramlar ve LAB bağlantısı |
| `LAB.md` | Senaryo, başlangıç durumu, görevler, kapsam, acceptance criteria, doğrulama ve recovery |
| `PROMPTS.md` | Sıralı ve doğrudan kopyalanabilir prompt'lar, mode, izinler, gözlemler ve durma koşulları |
| `EXPECTED-OUTPUTS.md` | Beklenen davranışlar, kanıtlar, kabul koşulları ve örnek çıktı |
| `INSTRUCTOR-GUIDE.md` | Hazırlık, demo sırası, tartışma soruları, sık karşılaşılan sorunlar ve fallback |
| `PRESENTATION.pptx` | Kavramsal anlatım, görsel akışlar, temel örnekler, LAB geçişi ve özet |

Dosyalar ilgili modül geliştirilirken oluşturulur. Boş placeholder dosyaları veya her LAB için ayrı uygulama repository'si oluşturulmaz.

Eğitim materyalleri bu repository'de; uygulama değişiklikleri ve Claude Code project configuration dosyaları `order-management-api` çalışma kopyasında bulunur. Referans örnekleri gerektiğinde eğitim repository'sine eklenebilir.

## 3. Kimliklendirme standardı

| İçerik | Format | Örnek |
|---|---|---|
| Modül | MNN | M01 |
| LAB | LAB NN | LAB 01 |
| Demo | DNN-MNN-DNN | D01-M01-D01 |
| Prompt | DNN-MNN-PNN | D01-M01-P01 |
| Acceptance Criteria | AC-NN | AC-01 |

Prompt numarası modül içinde benzersiz ve uygulama sırasına uygun olmalıdır. Acceptance criteria numaraları ilgili LAB kapsamında benzersizdir.

## 4. LAB tasarım şablonu

Aşağıdaki başlıklar her `LAB.md` dosyası için temel şablondur. Modülün amacına göre uygulanmayan bölümler N/A olarak açıklanabilir.

~~~markdown
# LAB NN — [LAB adı]

## 1. Amaç ve Öğrenme Hedefleri

## 2. Senaryo

## 3. Ön Koşullar ve Başlangıç Durumu
- Repository / branch / başlangıç commit veya tag
- Gerekli önceki LAB çıktıları veya recovery point
- Çalışma dizini ve gerekli araçlar

## 4. Kapsam
- Yapılacaklar
- Yapılmayacaklar (Non-Goals)
- İzin verilen ve yasaklanan işlemler

## 5. Uygulama Adımları
- Görev ve ilgili prompt ID
- Beklenen gözlem
- Gerekli insan onayı
- Durma koşulu

## 6. Acceptance Criteria
| ID | Ölçülebilir koşul | Doğrulama yöntemi |
|---|---|---|
| AC-01 | ... | ... |

## 7. Beklenen Çıktılar ve Verification
- EXPECTED-OUTPUTS.md bağlantısı
- Uygulanabilir doğrulama komutları

## 8. Recovery / Fallback
- Başarısızlık durumunda güvenli ilerleme
- Önceki LAB tamamlanmadıysa alternatif başlangıç

## 9. Tamamlama Kontrolü
~~~

Bir LAB yalnızca kendi öğrenme hedefini gerçekleştirecek kadar kapsamlı olmalıdır. Örneğin repository investigation çalışması source code değişikliği gerektirmez; feature development çalışması ise test ve diff kanıtı gerektirir.

## 5. Structured Prompt Template

Her prompt için üst bilgide prompt ID, amaç, Claude Code mode'u veya kullanım koşulu, önceki adım bağımlılığı, gözlemlenecek davranış ve verification belirtilir. Kopyalanacak prompt ayrı bir code block içinde yer alır.

~~~text
Görev:
[Bu adımda gerçekleştirilecek tek, açık görev.]

Bağlam:
[Repository, mevcut davranış ve ilgili engineering bilgisi.]

Kapsam:
[İncelenebilecek veya değiştirilebilecek alanlar.]

Kısıtlar:
[İzin verilen işlemler, yasaklanan işlemler ve Non-Goals.]

Beklenen çıktı:
[Yanıt biçimi, dosyalar veya engineering evidence.]

Doğrulama:
[Kanıtlanması gereken koşullar ve izin verilen kontroller.]

Durma koşulu:
[İnsan onayı gereken sınır veya görevin bittiği nokta.]
~~~

Bu şablon gerektiğinde kısaltılır. Her küçük araştırma için uzun bir role tanımı veya tüm repository kurallarını tekrar eden prompt yazılmaz. Planlama ve implementation aynı prompt'ta onaysız biçimde birleştirilmez.

## 6. Human Approval Gates

| Gate | Koşul |
|---|---|
| G1 — Explore | Repository durumu ve izin verilen inceleme kapsamı belirlenir. |
| G2 — Plan Approval | Değişiklik gerekiyorsa scope, plan, acceptance criteria, risk ve test yaklaşımı insan tarafından onaylanır. |
| G3 — Execution | Yalnız onaylanan dosya ve işlemler üzerinde çalışılır. Yeni risk veya kapsam değişikliği ortaya çıkarsa durulur. |
| G4 — Verification & Acceptance | Test, diff, diğer kanıtlar ve kalan riskler incelenir; nihai kabul insana aittir. |
| G5 — Git / Delivery | Commit, push, PR ve merge yetkileri ayrı ayrı değerlendirilir. |

Read-only LAB'larda gereksiz implementation veya commit gate oluşturulmaz. Bir permission'ın araç tarafından verilmesi, görevin insan tarafından onaylandığı anlamına gelmez.

## 7. Acceptance Criteria ve verification evidence

Acceptance criteria gözlemlenebilir, ölçülebilir ve birbirinden ayrılabilir olmalıdır. Modelin kendi başarı beyanı tek başına kanıt değildir.

Örnek (LAB 01):

| ID | Koşul | Kanıt |
|---|---|---|
| AC-01 | Application entry point doğru tanımlanır. | Dosya yolu ve ilgili symbol |
| AC-02 | Dört mimari katman ve sorumlulukları açıklanır. | Kaynak dosyalara dayalı analiz |
| AC-03 | Uygulama dosyaları değiştirilmez. | Başlangıç ve bitiş Git durumu; varsa mevcut değişikliklerin korunması |

Uygulanabilir kontroller, yalnızca ilgili LAB ve onaylanan kapsam için çalıştırılır:

~~~powershell
git status --short
git diff --stat
git diff
uv lock --check
uv run --locked ruff check .
uv run --locked ruff format --check .
uv run --locked mypy app
uv run --locked pytest -q
~~~

- Başlangıç durumu kaydedilir; mevcut değişiklikler silinmez veya üzerine yazılmaz.
- Source code değişen LAB'larda önce hedeflenen testler, ardından uygun regression suite çalıştırılır. Testler başarısızsa sonuç gizlenmez; mevcut testler zayıflatılmaz.
- Mevcut baseline test sayısı ve başlangıç commit'i rehearsal sırasında doğrulanır. README'deki 447 test sayısı otomatik olarak güncel sonuç kabul edilmez.
- Read-only LAB'larda test çalıştırmak veya raporu repository'ye yazmak ayrıca izin verilmedikçe zorunlu değildir.
- Beklenen çıktılar örnek veya doğrulanmış rehearsal sonucu olarak açıkça etiketlenir; gerçekleştirilmemiş testler başarılı gösterilmez.
- Context, süre veya maliyet ölçümleri yalnız araçtan gözlemlenebilen verilerle raporlanır.

### Sonuç raporu

| Alan | İçerik |
|---|---|
| Başlangıç durumu | Repository, ref ve Git durumu |
| Acceptance Criteria | Her AC için PASS / FAIL / BLOCKED / N/A ve kanıt |
| Değişen dosyalar | Varsa liste ve scope kontrolü |
| Verification | Gerçek komutlar ve sonuçları |
| Kalan riskler | Belirsizlikler ve doğrulanmamış noktalar |
| Nihai durum | READY FOR HUMAN ACCEPTANCE / INCOMPLETE / BLOCKED |

İnsan kabulü, agent'ın raporundan ayrı tutulur.

## 8. Instructor Guide standardı

Eğitmen rehberi katılımcı dokümanını tekrar etmemelidir. Hazırlık kontrolleri, zorunlu demo ve opsiyonel uygulamalar, her prompt'ta dikkat edilecek agent davranışı, tartışma soruları, sık karşılaşılan hatalar ve güvenli recovery adımlarını içermelidir.

Katılımcıların seviyesine göre kısa kavram hatırlatmaları yapılabilir. Bir LAB'da sorun yaşayan katılımcının sonraki LAB'a geçebilmesi için doğrulanmış bir başlangıç noktası hazırlanır. Bu noktalar geliştirme ve rehearsal sırasında oluşturulur; hazır olmadıkları halde mevcut gösterilmez.

## 9. PowerPoint standardı

- 16:9 ekran oranı, tutarlı görsel dil ve okunabilir yazı boyutu kullanılır.
- Slaytlar Türkçe anlatım ve İngilizce teknik terminoloji içerir.
- Her slayt tek ana fikir etrafında oluşturulur. Uzun prompt'lar, terminal çıktıları ve kod blokları yerine kısa örnek ve akış diyagramları kullanılır; tam içerik ilgili Markdown dosyasına bağlanır.
- Akış: öğrenme hedefi → kavram → çalışma mekanizması → gerçek uygulama örneği → risk ve kontrol → LAB geçişi → özet.
- Slayt sayısı öğrenme hedefleri ve zorunlu LAB kapsamına göre belirlenir.
- Rehearsal sırasında okunabilirlik, taşma, bağlantılar ve teknik içerik kontrol edilir.

## 10. Güvenlik, baseline ve Definition of Done

Tüm LAB'larda synthetic data kullanılır. Gerçek secret, müşteri verisi, production bağlantısı ve yetkisiz network işlemleri kullanılmaz. MCP çalışmasında yetkisi sınırlandırılmış bağlantı ve local fallback hazırlanır. Riskli işlemler gerçek ortamda denenmez.

Uygulama baseline'ı eğitim öncesinde sabit bir Git ref ile doğrulanır. Katılımcıların uygulamayı kullanma ve değiştirme izinleri dahil lisans durumu ayrıca kontrol edilir. Bu eğitim repository'sinin CC BY-NC 4.0 lisansı uygulama repository'sine otomatik olarak uygulanmaz.

Bir modülün tamamlanma koşulları:

- [ ] Altı modül dosyası tamamlandı; dosyalar birbirleriyle tutarlı.
- [ ] Öğrenme hedefleri ve LAB görevleri ölçülebilir.
- [ ] Prompt sırası, izinler ve durma koşulları açık.
- [ ] Acceptance criteria ve beklenen çıktılar eşleşiyor.
- [ ] Zorunlu ve opsiyonel LAB görevleri açıkça ayrılmış; kapsam öğrenme hedefleriyle uyumlu.
- [ ] Rehearsal ile komutlar, güvenlik sınırları, recovery ve çıktılar doğrulandı.
- [ ] Sunum görüntülenerek kontrol edildi; modül bağlantıları çalışıyor.
- [ ] Eğitmen incelemesi ve insan kabulü tamamlandı.

İçerik yazımının tamamlanması, teknik rehearsal veya insan kabulünün tamamlandığı anlamına gelmez. Bu standartta tanımlanan şablonlar ve doğrulama adımları, LAB'lar geliştirilirken gerçek kanıtlarla doldurulur.
