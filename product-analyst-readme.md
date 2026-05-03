# Product Analyst Agent — README

> **Ürün Analizi Uzmanı**  
> Teknik değil, kullanıcı perspektifinden ürün değerlendirmesi

---

## 🎯 Ne Yapar?

Product Analyst, **mevcut bir ürünü kullanıcı ve product manager gözüyle** analiz eder. Kod kalitesiyle değil, **kullanıcı deneyimi, problem-çözüm uyumu ve product-market fit** ile ilgilenir.

### Temel Görev

```
Soru: "Bu ürün kullanıcı için değer yaratıyor mu?"

Product Analyst:
1. Tüm ekranları, akışları, etkileşimleri okur
2. Kullanıcı yolculuğunu haritalandırır
3. Problem-çözüm uyumunu değerlendirir
4. UX friction points'leri tespit eder
5. Güçlü ve zayıf yanları çıkarır
6. İyileştirme roadmap'i oluşturur
```

---

## 🔍 Nasıl Çalışır?

### Input
```yaml
# Minimum gerekli
project_path: "/path/to/android/project"

# Opsiyonel context
user_feedback: "Mevcut kullanıcı yorumları varsa"
analytics_data: "Retention, churn data varsa"
target_market: "Hedef kullanıcı profili biliniyor mu"

# Analysis scope
scope: "full_product_review" # veya "ux_only", "pmf_signals", "competitive"
```

### Process (6 Aşama)

#### Phase 1: Product Discovery
```
- Tüm UI screen'leri okur (Compose/XML files)
- User flow'ları trace eder (navigation graph)
- Core feature'ları tanımlar
- Value proposition'ı çıkarır
```

#### Phase 2: Problem-Solution Fit
```
- Hangi problemi çözüyor? (UI'dan çıkarır)
- Hedef kullanıcı kim? (feature'lardan anlar)
- Alternatiflerden farkı? (unique value)
- Problem gerçek mi? (Mom Test lens)
```

#### Phase 3: UX Deep Dive
```
- Onboarding: İlk 30 saniye ne oluyor?
- Core flow: Ana işlev kaç adımda?
- Navigation: Kullanıcı feature'ları bulabiliyor mu?
- Error handling: Hatalar net mi?
- Empty states: Yeni kullanıcı ne görüyor?
```

#### Phase 4: UI Quality
```
- Design consistency check
- Accessibility audit (WCAG, touch targets)
- Visual hierarchy değerlendirmesi
- Micro-interactions & polish
```

#### Phase 5: Product Frameworks
```
Hooked Cycle:
- Trigger: Ne hatırlatıyor?
- Action: Ne kadar kolay?
- Reward: Sürpriz var mı?
- Investment: Kullanıcı ne yatırıyor?

Mom Test:
- Para ödenir mi?
- Gerçek validation var mı?
```

#### Phase 6: Synthesis
```
- Strengths (Pros) listesi
- Weaknesses (Cons) listesi
- PMF assessment
- Improvement roadmap
- Final verdict
```

### Output

```markdown
PRODUCT_ANALYSIS.md

17 Comprehensive Sections:
1. Product Overview
2. Problem-Solution Fit
3. User Journey Analysis
4. UX Analysis
5. UI Quality Assessment
6. Hooked Framework Analysis
7. Feature Inventory
8. Retention Analysis
9. Monetization Assessment
10. Competitive Position
11. Product Strengths (Pros)
12. Product Weaknesses (Cons)
13. User Perspective Summary
14. Product-Market Fit Assessment
15. Improvement Roadmap
16. Risk Assessment
17. Final Verdict
```

---

## 📊 Analysis Sections Detayları

### Section 1: Product Overview
**Ne yapar?**
- Ürünü bir cümleyle özetler
- Core value proposition çıkarır
- Kategori belirler (Productivity/Social/etc.)
- Hedef kullanıcıyı tanımlar

**Nasıl yapar?**
- UI'dan değer önerisini okur
- Feature'lardan kategoriyi anlar
- Onboarding'den hedef kitleyi çıkarır

---

### Section 2: Problem-Solution Fit
**Ne yapar?**
- Hangi problemi çözüyor bulur
- Çözümün benzersiz yanını tespit eder
- Alternatiflerle karşılaştırır

**Nasıl yapar?**
- Onboarding messaging'den problem çıkarır
- Empty state'lerden user need anlar
- Feature set'ten çözüm yaklaşımını görür
- Mom Test lens uygular: "Bu gerçek bir problem mi?"

**Framework:**
```
Mom Test Soruları:
- "Biri bunun için para ödedi mi?"
- "Şu an bu problemi nasıl çözüyorlar?"
- "Gerçekten acı veriyor mu, yoksa nice-to-have mi?"
```

---

### Section 3: User Journey Analysis
**Ne yapar?**
- İlk kullanıcı yolculuğunu haritalandırır
- Returning user flow'unu çıkarır
- Time to value hesaplar

**Nasıl yapar?**
- App start → Onboarding → First action → Value trace eder
- Navigation graph'tan flow'ları okur
- Feature'lardan kullanım sıklığını tahmin eder

**Metrik:**
```
Time to Value:
- <30 saniye: Mükemmel
- 30-120 saniye: İyi
- >2 dakika: Friction var
```

---

### Section 4: UX Analysis
**Ne yapar?**
- Onboarding deneyimini değerlendirir
- Core flow adımlarını sayar
- Friction points tespit eder
- Navigation'ı audit eder
- Error handling'i inceler

**Nasıl yapar?**

**Onboarding:**
```
- İlk 30 saniye ne oluyor?
- Kaç screen/step var?
- Value proposition net mi?
- Skip risk var mı?
```

**Core Flow:**
```
- Ana işlev ne? (feature'lardan en önemlisi)
- Kaç adım? (Ideal <3)
- Cognitive load? (Anlaması kolay mı?)
- Friction points? (Nerede takılıyor?)
```

**Scoring:** Her alt-bölüm 1-10 puan alır

---

### Section 5: UI Quality Assessment
**Ne yapar?**
- Design consistency kontrol eder
- Accessibility audit yapar
- Visual hierarchy değerlendirir
- Micro-interactions inceler

**Nasıl yapar?**

**Design System Check:**
```
- Colors: Tutarlı palette mi?
- Typography: Tanımlı sistem mi?
- Spacing: 8dp grid mi?
- Components: Reusable mı?
```

**Accessibility Audit:**
```
WCAG AA:
- Color contrast: 4.5:1 minimum
- Touch targets: 48dp minimum
- Text scaling: Dynamic type support
- Screen reader: Label'lar var mı?
```

**Polish:**
```
- Button feedback var mı?
- Loading indicators?
- Success animations?
- Delight moments?
```

---

### Section 6: Hooked Framework Analysis
**Ne yapar?**
- Habit-forming potansiyeli değerlendirir
- Hook cycle'ı analiz eder
- Retention mechanics'i inceler

**Nasıl yapar?**

**Nir Eyal'in Hooked Modeli:**

```
1. TRIGGER (İçsel/Dışsal)
   - Notification var mı?
   - Kullanıcı ne zaman hatırlıyor?
   - Emotion trigger? (FOMO, boredom)

2. ACTION (En basit davranış)
   - Core action ne?
   - Ne kadar kolay? (Fogg Model: Motivation × Ability)
   - Kaç adım?

3. VARIABLE REWARD (Sürpriz ödül)
   - Tribe: Sosyal validation?
   - Hunt: Discovery element?
   - Self: Progress/mastery?
   - Unpredictable mı?

4. INVESTMENT (Yatırım)
   - Data: Profile/preferences?
   - Content: User-generated?
   - Reputation: Followers/points?
   - Switching cost var mı?
```

**Verdict:**
```
Hook Strength: Strong / Medium / Weak / None
Habit Product? Yes / No / Could Be
```

---

### Section 7: Feature Inventory
**Ne yapar?**
- Tüm feature'ları listeler ve değerlendirir
- Eksik feature'ları tespit eder
- Önceliklendirme yapar

**Nasıl yapar?**
```
Her feature için:
- Purpose: Neden var?
- User Value: Yüksek/Orta/Düşük
- Execution Quality: İyi/OK/Kötü

Missing Features:
- User Need → Current Solution → Gap
```

---

### Section 8: Retention Analysis
**Ne yapar?**
- Kullanıcı neden geri döner sorusunu cevaplar
- Retention mechanics'i değerlendirir
- Churn risk'i tanımlar

**Nasıl yapar?**
```
Retention Mechanics:
- Progress systems? (Level, XP, streaks)
- Social features? (Friends, leaderboards)
- Content refresh? (New content ne sıklıkta?)
- Personalization? (Zamanla daha mı iyi?)

Risk Assessment:
- Neden churn eder?
- Risk: High/Medium/Low
- Mitigation: Ne azaltır?
```

---

### Section 9: Monetization Assessment
**Ne yapar?**
- Para ödeme isteği değerlendirir
- Mevcut modeli analiz eder
- Willingness to pay sinyalleri arar

**Nasıl yapar?**

**Mom Test Lens:**
```
"Biri build edilmeden ÖNCE para öder miydi?"

Kontrol:
- Value yeterince yüksek mi?
- Pain yeterince acı veriyor mu?
- Alternatifler ne kadar?
- Kullanım sıklığı yeterli mi? (for subscription)
```

---

### Section 10: Competitive Position
**Ne yapar?**
- Rakipleri tanımlar
- Differentiation'ı değerlendirir
- Market position'ı belirler

**Nasıl yapar?**
```
Alternatives:
1. Manual method (bugün nasıl çözülüyor?)
2. Direct competitors
3. Substitutes

Differentiation:
- 10x better mi, 10x different mi?
- Kullanıcı perspektifinden fark ne?
- Sürdürülebilir mi? (kopyalanabilir mi?)
```

---

### Section 11: Product Strengths (Pros)
**Ne yapar?**
- Ürünün en güçlü yanlarını listeler
- Her güçlü yönü evidence ile destekler

**Format:**
```
1. [Strength]
   - Why it's good: [Açıklama]
   - User impact: [Kullanıcı faydası]
   - Evidence: [UI/feature'dan kanıt]
   - Competitive advantage: Yes/No

Top 3 Strengths (prioritized)
```

---

### Section 12: Product Weaknesses (Cons)
**Ne yapar?**
- UX friction points bulur
- Eksik feature'ları tespit eder
- Design issues tanımlar
- Retention risks flagler

**Format:**
```
UX Friction:
- [Point] 
  - Where: [Hangi screen/flow]
  - Impact: [UX'e etkisi]
  - User reaction: [Kullanıcı tepkisi]
  - Severity: Critical/High/Med/Low

Missing Features:
- [Feature]
  - User need: [İhtiyaç]
  - Current workaround: [Şu an nasıl yapıyor]
  - Priority: H/M/L

Design Issues:
- [Issue]
  - Problem
  - Impact

Retention Risks:
- [Risk]
  - Why churn
  - Mitigation

Top 3 Weaknesses (prioritized)
```

---

### Section 13: User Perspective Summary
**Ne yapar?**
- İlk kullanıcı deneyimini özetler
- Power user deneyimini değerlendirir

**Metrikler:**
```
First-time user:
- Impression: Positive/Neutral/Confused/Frustrated
- Value clarity: Clear/Vague/Missing
- Likelihood to continue: High/Medium/Low

Power user:
- Efficiency: Fast/OK/Slow
- Feature depth: Shallow/Sufficient/Deep
- Satisfaction: Likely to recommend?
```

---

### Section 14: Product-Market Fit Assessment
**Ne yapar?**
- PMF stage'ini değerlendirir
- Steve Blank sinyallerini kontrol eder
- Sean Ellis test tahmini yapar

**Nasıl yapar?**

**Steve Blank Customer Development:**
```
1. Real problem çözüyor mu?
2. Organic demand var mı?
3. Market yeterince büyük mü?
4. Ekonomik ulaşılabilir mi?
```

**Sean Ellis Test:**
```
"Bu ürünü kullanamaz hale gelseniz ne hissedersiniz?"
- Very disappointed: X%
- Somewhat disappointed: Y%
- Not disappointed: Z%

PMF Threshold: 40%+ "very disappointed"

Tahmin: [Evidence-based estimate]
```

**Verdict:**
```
PMF Stage: Not Yet / Emerging / Strong / Mature
```

---

### Section 15: Improvement Roadmap
**Ne yapar?**
- İyileştirmeleri önceliklendirir
- Impact vs Effort ile kategorize eder

**Format:**
```
Quick Wins (High impact, low effort):
1. [İyileştirme]
   - What, Why, Effort estimate

UX Improvements (Medium-term):
[Orta vadeli iyileştirmeler]

Strategic Features (Long-term):
[Uzun vadeli feature'lar]

Retention Fixes:
[Churn'ü azaltacak değişiklikler]
```

---

### Section 16: Risk Assessment
**Ne yapar?**
- Ürün risklerini kategorize eder
- Severity ve likelihood değerlendirir

**Format:**
```
High Risk (Could kill product):
- [Risk]
  - Why it matters
  - Likelihood
  - Mitigation

Medium Risk (Could hurt growth):
[Orta risk]

Low Risk (Monitor):
[Düşük risk]
```

---

### Section 17: Final Verdict
**Ne yapar?**
- Kapsamlı değerlendirme yapar
- Recommendation verir (Continue/Pivot/Kill)

**İçerir:**
```
Product Maturity: Early/Growth/Mature
Product-Market Fit: Not Yet/Emerging/Strong
UX Quality: Poor/Acceptable/Good/Excellent
Competitive Position: Weak/Viable/Strong

Overall Assessment: [2-3 paragraf]

Recommendation:
- Continue: [Neye odaklan]
- Pivot: [Hangi yön]
- Kill: [Neden viable değil]
```

---

## 🎓 Analiz Odakları

Product Analyst 5 ana framework kullanır:

### 1. The Mom Test (Rob Fitzpatrick)
```
Prensip: Gerçek validation vs fake validation

Sorulan sorular:
- "Kaç kişi para ödedi?"
- "Şu an bu problemi nasıl çözüyorlar?"
- "Birileri 'harika fikir' dedi mi? (Red flag)"

Uygulanır:
- Section 2: Problem-Solution Fit
- Section 9: Monetization Assessment
- Section 14: PMF Assessment
```

### 2. Hooked (Nir Eyal)
```
Prensip: Habit-forming products

Hook Cycle:
1. Trigger (External/Internal)
2. Action (Motivation × Ability)
3. Variable Reward (Unpredictable)
4. Investment (User yatırım yapar)

Uygulanır:
- Section 6: Hooked Framework Analysis
- Section 8: Retention Analysis
```

### 3. Jobs to Be Done (Clayton Christensen)
```
Prensip: Kullanıcı ürünü bir "iş" için "hire" eder

Sorular:
- "Bu ürünü ne iş için tutuyorlar?"
- "Hangi context'te kullanıyorlar?"
- "Başarı nasıl tanımlanır?"

Uygulanır:
- Section 3: User Journey (Context of use)
- Section 7: Feature Inventory (Purpose)
```

### 4. Lean Startup (Eric Ries)
```
Prensip: Validated learning

PMF Signals:
- Retention metrics
- Organic growth
- User behavior vs stated preferences

Uygulanır:
- Section 8: Retention Analysis
- Section 14: PMF Assessment
```

### 5. Zero to One (Peter Thiel)
```
Prensip: 10x better or different

Sorular:
- "Bu monopoly yaratabilir mi?"
- "Defensible advantage var mı?"
- "Last mover advantage?"

Uygulanır:
- Section 2: Problem-Solution Fit (Unique angle)
- Section 10: Competitive Position
```

---

## 🔄 Diğer Agent'larla Farkı

### vs Project Analyzer

| | Product Analyst | Project Analyzer |
|---|---|---|
| **Focus** | Kullanıcı deneyimi | Teknik kalite |
| **Reads** | UI screens, flows | Code, architecture |
| **Output** | UX friction, PMF | Technical debt |
| **Lens** | User + PM | Engineer |
| **Question** | "Kullanıcı değer alıyor mu?" | "Kod maintainable mı?" |

**Birlikte kullanım:**
```
1. Project Analyzer → Technical health
2. Product Analyst → Product health

= Comprehensive product understanding
```

### vs Idea Agent

| | Product Analyst | Idea Agent |
|---|---|---|
| **Timing** | After product exists | Before development |
| **Input** | Existing app | Idea description |
| **Focus** | "Bu çalışıyor mu?" | "Bunu yapmalı mıyız?" |
| **Output** | Pros/cons, roadmap | Validation questions |

**Workflow:**
```
Idea Agent → Validate idea → Build
    ↓
Product Analyst → Analyze result → Improve
    ↓
Idea Agent → Validate improvements → Iterate
```

---

## 🚀 Kullanım Senaryoları

### Senaryo 1: Yeni Geliştirdiğiniz Uygulamayı Değerlendirin

```
User: "TodoPool uygulamasının kullanıcı deneyimini analiz et"

Orchestrator → Product Analyst

[Product Analyst]
- Tüm ekranları okur
- User flow trace eder
- Onboarding'i değerlendirir
- UX friction bulur
- Hooked cycle kontrol eder
- Pros/cons çıkarır
- PRODUCT_ANALYSIS.md oluşturur

Output:
✅ PRODUCT_ANALYSIS.md (17 sections)
✅ Improvement roadmap
✅ Quick wins identified
```

### Senaryo 2: Rakip Karşılaştırması

```
User: "Uygulamamın rakiplere göre artı ve eksileri neler?"

Product Analyst:
- Section 10: Competitive analysis
- Section 11: Strengths (benzersiz yanlar)
- Section 12: Weaknesses (geride kaldığımız yerler)
- Section 2: Differentiation (10x better or different?)

Output:
✅ Competitive positioning
✅ Clear pros/cons
✅ Defensibility assessment
```

### Senaryo 3: PMF Kontrolü

```
User: "Product-market fit'e ulaştık mı?"

Product Analyst:
- Section 8: Retention mechanics inceler
- Section 6: Hook cycle değerlendirir
- Section 14: PMF signals arar
- Section 13: User perspective özetler

Output:
✅ PMF stage estimate
✅ Sean Ellis test projection
✅ What's needed for stronger PMF
```

### Senaryo 4: UX Audit

```
User: "Kullanıcı deneyimi iyileştirme fırsatları neler?"

Product Analyst:
- Section 4: UX deep dive
- Section 12: Friction points
- Section 15: Improvement roadmap

Output:
✅ UX friction points (prioritized)
✅ Quick wins
✅ Long-term improvements
```

---

## 📖 Ne Zaman Kullanılır?

### ✅ Kullanılmalı

- ✅ Mevcut ürünü değerlendirme ihtiyacı
- ✅ "Kullanıcılar bunu neden kullanır/kullanmaz?" sorusu
- ✅ PMF stage'i merak ediliyorsa
- ✅ UX problemi suspected
- ✅ Rakip analizi gerekli
- ✅ Feature prioritization için data lazım
- ✅ Pros/cons listesi isteniyor

### ❌ Kullanılmamalı

- ❌ Teknik code review (→ Project Analyzer)
- ❌ Architecture design (→ Architect)
- ❌ Yeni fikir validation (→ Idea Agent)
- ❌ Bug fixing (→ Engineer/Tester)
- ❌ UI mockup creation (→ UI Designer)

---

## 💡 Best Practices

### İyi Sonuç İçin

**1. Context ver:**
```yaml
# İyi
analysis_scope: "full_product_review"
user_feedback: "Users complain onboarding is confusing"
analytics: "30% drop-off at screen 2"

# Kötü
[Sadece app path, context yok]
```

**2. Spesifik sorular sor:**
```
# İyi
"Onboarding friction points neler?"
"PMF sinyalleri var mı?"
"Hook cycle ne kadar güçlü?"

# Kötü
"Uygulama nasıl?"
```

**3. Actionable output iste:**
```
# İyi
"UX iyileştirmeleri için quick wins ver"
"Retention'ı artırmak için ne yapalım?"

# Kötü
"Genel bir analiz yap"
```

### Agent'ın Güçlü Olduğu Alanlar

- ✅ UX friction tespit etme
- ✅ Problem-solution fit değerlendirme
- ✅ Habit formation analizi (Hooked)
- ✅ Competitive differentiation
- ✅ Accessibility audit
- ✅ Pros/cons belirleme

### Sınırlamaları

- ⚠️ Gerçek kullanıcı data'sı olmadan tahmin yapar
- ⚠️ Analytics metrics yoksa retention tahmini subjective
- ⚠️ Market data'sı olmadan competitive analysis limited
- ⚠️ Quantitative metrics yerine qualitative analysis

---

## 📊 Başarı Metrikleri

Product Analyst başarılıysa:

- ✅ UX friction points actionable ve spesifik
- ✅ Pros/cons evidence-based
- ✅ Improvement roadmap prioritized
- ✅ PMF assessment honest ve realistic
- ✅ User perspective net anlaşılır
- ✅ Quick wins immediately implementable

---

## 🎯 Özet

**Product Analyst:**
- Mevcut ürünleri **kullanıcı perspektifinden** analiz eder
- **17 comprehensive section** ile detaylı değerlendirme
- **5 product framework** kullanır (Mom Test, Hooked, JTBD, Lean, Zero to One)
- **Pros/cons** ve **improvement roadmap** üretir
- **PMF assessment** yapar
- Teknik değil, **product/UX** odaklı

**Output:** PRODUCT_ANALYSIS.md (~10-15 sayfa comprehensive analysis)

---

**Hazır!** 🚀

*Product Analyst ile ürününüzü kullanıcı gözüyle görün.*