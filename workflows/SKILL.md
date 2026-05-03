---
name: "Android Agent Workflows"
description: "Surgical execution protocols for specialized Android development agents."
---

# 🎯 Android Agent Workflows

Bu yetenek (skill), Android Global Development System içindeki uzman agent'ların operasyonel protokollerini içerir. Her `.md` dosyası, belirli bir agent personasının (Orchestrator, Engineer, vb.) nasıl davranması, hangi adımlar
izlemesi ve işi nasıl teslim etmesi gerektiğini tanımlayan **kesin talimatlar** kümesidir.

## 🚀 Temel Komutlar (Activation)

Bu klasörü linkledikten sonra aşağıdaki komutları kullanarak agent'ları tetikleyebilirsiniz:

| Komut | Agent | Rol Özeti |
|-------|-------|-----------|
| `/workflow-orchestrator` | **Orchestrator** | Görev dağıtımı, planlama ve koordinasyon. |
| `/workflow-engineer` | **Engineer** | Business logic, ViewModel ve Repository katmanı. |
| `/workflow-worker` | **Worker** | UI scaffolding (Compose), boilerplate ve log analizi. |
| `/workflow-tester` | **Tester** | Build doğrulama, test çalıştırma ve QA. |
| `/workflow-architect` | **Architect** | Stratejik mimari kararlar ve modül tasarımı (Opus). |
| `/workflow-ui-designer` | **UI Designer** | Pencil ile görsel tasarım ve mockup oluşturma. |
| `/workflow-idea-agent` | **Idea Agent** | Fikir doğrulama (Discovery, Devil's Advocate, Structuring). |

## 🛠️ Operasyonel Kurallar

### 1. Mandatory Context Check (Zorunlu Kontrol)
Her agent çalışmaya başlamadan önce **MUTLAKA** `active_context.md` dosyasını okumalıdır. Eğer `Active Agent` kendisi değilse, işlemi durdurup kontrolü kullanıcıya bırakmalıdır.

### 2. Context Isolation (Context İzolasyonu)
Agentlar sadece kendi görevleriyle ilgili dosyaları okumalıdır. Gereksiz dosya okumalarından kaçınarak token verimliliği sağlanmalıdır.

### 3. Handoff Protocol (Teslimat Protokolü)
Bir agent işini bitirdiğinde:
- `active_context.md` dosyasını günceller.
- İşi bitirdiğini raporlar.
- Sıradaki ideal agent'ı önerir (Örn: Engineer -> Worker -> Tester).
- **STOP** diyerek kontrolü Orchestrator'a veya kullanıcıya devreder.

## 🔄 Tipik İş Akışı Örneği

1. **Başlat:** `/workflow-orchestrator` (Plan yapar, Engineer atar)
2. **Geliştir:** `/workflow-engineer` (Logic yazar, Worker'a paslar)
3. **Arayüz:** `/workflow-worker` (UI yazar, Tester'a paslar)
4. **Doğrula:** `/workflow-tester` (Test eder, onay verirse bitirir)

---
**Version:** 2.0  
**Last Updated:** 2026-02-21  
**Status:** Operational