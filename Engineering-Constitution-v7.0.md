# Satarstore Engineering Constitution v7.0 (Closed Edition)

## 1. الهدف

هذا الدستور هو المرجع الهندسي الأعلى لمنصة Satarstore، ويحدد قواعد تصميم وتوثيق وتطوير وتشغيل النظام. وهو مصمم خصيصًا ليكون المرجع الوحيد الذي تعتمد عليه أدوات الذكاء الاصطناعي (GitHub Copilot, Cursor, Codex, Claude) أثناء تطوير المنصة.

هذا الدستور يحكم جميع مكونات المشروع، بينما تبقى Domain Documentation (Level 3) هي المصدر الوحيد لتعريف عناصر المجال. يجب أن يلتزم به جميع المطورين وأدوات الذكاء الاصطناعي وأنظمة الأتمتة.

أي وثيقة أو كود أو تعديل يخالف هذا الدستور يعتبر غير صالح حتى يتم تصحيحه.

---

## 2. المبادئ الأساسية

يجب الالتزام دائمًا بالمبادئ التالية:

- Single Source of Truth (SSOT)
- Domain-Driven Design (DDD)
- Modular Monolith
- CQRS
- Event Sourcing
- Replay Determinism
- Clean Architecture
- Contracts First
- Documentation as Code
- AI-Native Documentation
- Security by Design
- Privacy by Design
- Deterministic Architecture

---

## 3. المصدر الوحيد للحقيقة (SSOT)

Engineering Constitution هو المرجع الحاكم (Governance Authority)، بينما Level 3 Domains هو المصدر الوحيد لتعريف عناصر المجال (Domain SSOT).

يعتبر Level 3 — Domains المصدر الرسمي الوحيد لتعريف:

- Aggregates
- Entities
- Value Objects
- Commands
- Events
- Business Rules
- Policies
- APIs
- Read Models
- Domain ADRs

ولا يجوز تكرار هذه التعريفات في أي مستوى آخر. أي مستوى آخر يستخدم فقط روابط أو فهارس أو مراجع.

### 3.1 Governance vs Domain Authority

يجب التمييز بين سلطة الحوكمة وسلطة المعرفة.

Governance Authority يمثلها Satarstore Engineering Constitution وتحدد:

- قواعد التوثيق
- قواعد التطوير
- قواعد الجودة
- قواعد التحقق
- قواعد الاعتماد

ولا تحتوي على تعريفات المجال الرسمية.

Domain Authority (SSOT) يمثلها Level 3 — Domain Documentation ويحتوي فقط على التعريف الرسمي لـ:

- Aggregates
- Commands
- Events
- APIs
- Business Rules
- Policies
- Read Models

ولا يجوز تعريف هذه العناصر في أي مستوى آخر.

### 3.2 SSOT for Decisions (ADR, BDR, ODR, AIDR)

- Level 2 — Decision Registry يحتوي النسخة الرسمية الوحيدة لأي قرار (ADR, BDR, ODR, AIDR).
- Level 3 — Domain ADR References يحتوي فقط على روابط تشير إلى تلك القرارات ولا يعيد تعريفها مطلقًا.

هذا يحافظ على SSOT ويمنع الازدواجية بين Level 2 و Level 3.

---

## 4. الهيكل الرسمي للمشروع

### Level 0 — Foundation
الرؤية والأهداف والمصطلحات والنطاق والقيود.

### Level 1 — Architecture Backbone
Context Map, Module Boundaries, Ownership, Dependency Rules, Cross Module Communication.

### Level 2 — Decision Registry
السجل المركزي للقرارات: ADR, BDR, ODR, AIDR. (النسخة الرسمية الوحيدة لكل قرار)

### Level 3 — Domains (SSOT)
كل Domain يحتوي دائمًا على: 01 Overview, 02 Responsibilities, 03 Ubiquitous Language, 04 Aggregates, 05 Entities, 06 Value Objects, 07 Commands, 08 Events, 09 State Machines, 10 Business Rules, 11 Policies, 12 Read Models, 13 APIs, 14 External Contracts, 15 Dependencies, 16 Security, 17 ADR References, 18 Diagrams, 19 Data Dictionary, 20 Testing Notes. ولا يجوز حذف أي عنصر.

### Level 4 — Executable Specifications
Gherkin, Acceptance Criteria, Replay Scenarios, Failure Scenarios, Recovery Scenarios.

### Level 5 — Cross-Cutting Architecture
CQRS, Event Sourcing, Saga, Projection, Event Store, Distributed Lock, Outbox, Inbox.

### Level 6 — Infrastructure
Database, PostgreSQL, Redis, Queue, Cache, Storage, Scheduler, Integrations.

### Level 7 — Operations
Deployment, CI/CD, Monitoring, Logging, Backup, Disaster Recovery, Capacity Planning.

### Level 8 — Verification & Quality
Architecture Validation, Quality Gates, Replay Validation, Security Validation, AI Governance Validation, Production Certification.

### Level 9 — Knowledge Graph (Generated Only)
يولد آليًا فقط. يمنع التعديل اليدوي. يحتوي على: Graph JSON, Mermaid, Dependency Matrix, Event Graph, API Graph.

### Level 10 — Indexes & Appendices (Generated Only)
يولد آليًا فقط. يحتوي على: Event Index, API Index, Business Rule Index, ADR Index, Data Dictionary, Glossary. ولا يحتوي على أي تعريف رسمي.

---

## 5. Documentation Meta Model

جميع الملفات تعتبر Artifacts. يجب أن ترث جميعها من: artifact.schema.json، ثم تتخصص إلى: Aggregate, Entity, Value Object, Command, Event, API, Policy, ADR, Business Rule, Projection, Saga, Read Model. ولا يسمح بإنشاء Artifact خارج هذا النظام.

---

## 6. YAML Frontmatter

كل ملف داخل المشروع يجب أن يبدأ بـ YAML Frontmatter مطابق للعقد (Schema). ويحتوي على الأقل على: schema_version, artifact_id, artifact_type, domain, owner, status, version, lifecycle, traceability. وأي ملف لا يطابق الـ Schema يرفض.

---

## 7. معرفات ثابتة (Immutable IDs)

كل Artifact يجب أن يمتلك معرفًا ثابتًا لا يتغير. أمثلة: AGR-COM-001, EVT-COM-001, CMD-COM-001, API-COM-001, BR-FIN-041, ADR-020. المعرف هو المرجع الرسمي، وليس الاسم.

---

## 8. العلاقات الرسمية

العلاقات تعرف بعقود رسمية فقط. مثل: Produces, Consumes, References, DependsOn, Uses, Owns, Publishes, Subscribes, Calls, Triggers, Protects, Validates. ولا تستخدم علاقات حرة.

---

## 9. AI Metadata

كل Artifact يحتوي Metadata خاصة بالذكاء الاصطناعي. مثل: ai_context_priority, embedding_tags, retrieval_keywords, related_domains, hallucination_risk, context_scope, llm_visibility.

---

## 10. Knowledge Graph

لا يكتب يدويًا. يبنى تلقائيًا من YAML Frontmatter. ويعتبر Generated Artifact.

---

## 11. Documentation Compiler Pipeline

أي تعديل يمر إجباريًا بالمراحل التالية: YAML Validation, JSON Schema Validation, Reference Validation, Relationship Validation, Architecture Linter, Knowledge Graph Builder, AI Context Builder, Documentation Compiler, Quality Gates, CI/CD Approval. وأي مرحلة تفشل تمنع الدمج.

### 11.1 Documentation Resolution Order

عند توليد الكود أو مراجعة التصميم، يجب اتباع ترتيب المصادر التالي:

1. Engineering Constitution (القواعد الحاكمة)
2. Approved ADRs (القرارات المعمارية)
3. Domain Documentation Level 3 (Business Rules, Policies, Aggregates)
4. Commands & Events Definitions
5. API Contracts
6. Executable Specifications (Gherkin, Acceptance Criteria)
7. Source Code

هذا الترتيب يضمن أن أي أداة ذكاء اصطناعي أو مطور يبدأ من القواعد العليا قبل الخوض في التفاصيل التنفيذية.

---

## 12. AI Engineering Rules

أي أداة ذكاء اصطناعي تعمل على المشروع يجب أن تلتزم بالقواعد التالية:

- تعتبر Satarstore Engineering Constitution المرجع الأعلى.
- تعتبر Level 3 المصدر الوحيد لتعريف Domain Artifacts.
- يمنع اختراع أي Aggregate أو Event أو API أو Business Rule غير موثق.
- يمنع تجاوز حدود Domains.
- عند غياب المواصفة يتم إصدار Missing Specification Report والتوقف.
- الحفاظ على Replay Determinism وCQRS وEvent Sourcing.
- جميع التغييرات يجب أن تكون قابلة للتتبع.
- استخدام Ubiquitous Language فقط.
- الاعتماد على Executable Specifications قبل توليد الكود.
- يمنع تعديل أي Generated Artifact يدويًا.

### 12.1 AI Execution Contract

أي أداة ذكاء اصطناعي تعمل على المشروع يجب أن تلتزم بسير العمل التالي:

1. **Read**: قراءة Engineering Constitution أولاً، ثم ADRs، ثم Domain Documentation.
2. **Understand**: تحديد النطاق (Domain) المعني، والـ Aggregates، والـ Business Rules، والـ Policies.
3. **Generate**: توليد الكود أو الوثيقة بناءً على المواصفات الموجودة فقط.
4. **Validate**: التحقق من أن المخرجات لا تخالف أي قاعدة حوكمة.
5. **Stop if Missing Spec**: إذا كانت المواصفة غير موجودة، يجب إصدار Missing Specification Report والتوقف. MUST NOT infer missing business behavior from similar domains, previous implementations, or assumptions.

### 12.2 AI Task Classification

قبل البدء في أي مهمة، يجب على الذكاء الاصطناعي تصنيف المهمة ضمن أحد الأنواع التالية وتطبيق القواعد الخاصة بكل نوع:

| Task Type | Description | Special Rules |
|-----------|-------------|---------------|
| **Generate** | إنشاء كود أو وثيقة جديدة | MUST reference existing Artifact |
| **Review** | مراجعة كود أو وثيقة موجودة | MUST check against all Invariants |
| **Refactor** | إعادة هيكلة كود بدون تغيير السلوك | MUST pass all existing tests |
| **Migration** | تغيير Schema أو هيكل قاعدة بيانات | MUST provide Upcaster & Rollback |
| **Bug Fix** | إصلاح خطأ | MUST add Regression Test |
| **Test** | كتابة اختبارات | MUST follow Executable Specifications |
| **Documentation** | كتابة أو تحديث وثائق | MUST update Traceability Matrix |
| **Analysis** | تحليل أداء أو تأثير | MUST produce Impact Report |

### 12.3 Prompt Execution Runtime Contract

قبل تنفيذ أي مهمة، يجب على الذكاء الاصطناعي اتباع سير التفكير التالي:

1. **Read**: قراءة جميع المصادر ذات الصلة (Constitution, ADR, Domain Docs).
2. **Resolve**: تحديد جميع التبعيات والعلاقات.
3. **Validate**: التحقق من أن المهمة لا تكسر أي Invariant.
4. **Generate**: توليد المخرجات بناءً على المواصفات فقط.
5. **Review**: مراجعة ذاتية للمخرجات مقابل جميع قواعد الحوكمة.
6. **Replay Validation**: إذا كان التغيير يؤثر على الأحداث، يجب التحقق من Replay.
7. **Stop**: إذا كانت أي خطوة تفشل، يجب التوقف وإصدار تقرير.

---

## 13. قواعد القبول

لا يعتمد أي تعديل حتى يحقق جميع الشروط التالية:

- لا يكسر المعمارية.
- لا يخرق SSOT.
- لا يسبب ازدواجية.
- لا يسبب Breaking Change غير موثق.
- يجتاز جميع اختبارات Replay.
- يجتاز جميع Quality Gates.
- يحدث جميع المراجع المطلوبة.
- يحافظ على التوافق مع جميع ADRs.
- يحافظ على الحتمية (Determinism).
- يحافظ على سلامة العلاقات المرجعية.

---

## 14. هرمية الوثائق (Document Hierarchy)

في حال وجود أي تعارض، تكون الأولوية وفق الترتيب التالي:

| الأولوية | المرجع |
|----------|--------|
| 1 (الأعلى) | Satarstore Engineering Constitution |
| 2 | Approved ADRs (سجلات القرارات المعمارية) |
| 3 | Satarstore Technical Reference |
| 4 | Domain Documentation (وثائق النطاقات) |
| 5 (الأدنى) | Generated Documentation (الوثائق المولدة آليًا) |

---

## 15. حوكمة التغييرات (Change Governance)

- يُمنع تعديل الدستور أو الوثيقة المرجعية إلا عبر ADR معتمد.
- أي تعديل يجب أن يجتاز جميع بوابات الجودة (Quality Gates).

---

## 16. Normative vs Informative

يجب أن يميز كل قسم بوضوح بين:

- Normative (إلزامي): يجب الالتزام به.
- Informative (إرشادي): يقدم توصيات ولا يفرض سلوكًا.

---

## 17. حوكمة الإصدارات (Version Governance)

كل وثيقة يجب أن تتضمن:

- Version (رقم الإصدار)
- Status (Draft, Approved, Deprecated)
- Effective Date (تاريخ السريان)
- Supersedes (الإصدار الذي حل محله)
- Compatibility (التوافق مع الإصدارات الأخرى)

---

## 18. سياسة الوثائق المولدة (Generated Artifacts Policy)

- أي ملفات أو رسوم أو فهارس يتم توليدها آليًا (Knowledge Graph، Mermaid، Indexes...) يحظر تعديلها يدويًا.
- يجب أن تُولد دائمًا من المصدر الرسمي (YAML Frontmatter أو الوثيقة المرجعية).
- Generated Artifact MUST NOT be referenced as the authoritative source of any business rule, event, API, aggregate or policy.

---

## 19. الكلمات المعيارية (Normative Keywords)

تستخدم الكلمات التالية في جميع وثائق المشروع وفق RFC 2119:

- MUST
- MUST NOT
- SHALL
- SHALL NOT
- SHOULD
- SHOULD NOT
- MAY

---

## 20. اصطلاحات التسمية (Canonical Naming Convention)

يجب تطبيق اصطلاح تسمية موحد على:

- Artifacts
- Modules
- Aggregates
- Events
- Commands
- Policies
- Read Models
- Indexes
- Queues
- Topics
- Feature Flags
- Environment Variables
- Database Objects

---

## 21. سياسة تطوير المخططات (Schema Evolution Policy)

كل تغيير في Schema يجب أن يكون:

- Backward Compatible، أو
- Forward Compatible، أو
- Versioned

مع تحديد سياسة Upcasters.

---

## 22. دورة حياة الـ Artifact (Artifact Lifecycle)

كل Artifact يجب أن يمر بالمراحل:

- Draft
- Review
- Approved
- Deprecated
- Archived
- Retired

ويمنع استخدام Artifact غير Approved داخل النظام الإنتاجي.

---

## 23. متطلبات التتبع (Traceability Requirements)

كل Artifact يحتوي:

- Parent
- Children
- References
- Related ADR
- Related Business Rules
- Related APIs
- Related Events
- Related Commands

---

## 24. سياسة سلامة الذكاء الاصطناعي (AI Safety Policy)

أي مخرجات AI لا تعتبر حقيقة. بل تعتبر Generated Content حتى يتم اعتمادها.

---

## 25. قواعد جودة التوثيق (Documentation Quality Rules)

كل ملف يجب أن يجتاز:

- Grammar
- Terminology
- Reference Validation
- Broken Links
- Duplicate Detection
- Dead References
- Circular References
- Orphan Artifacts

---

## 26. سياسة هيكل المستودع (Repository Layout Policy)

فرض هيكل موحد للمستودع:

```
docs/
  architecture/
  domains/
  adr/
  api/
  schemas/
  contracts/
  generated/
  appendices/
```

---

## 27. مصفوفة التوافق (Compatibility Matrix)

كل إصدار يجب أن يحدد:

- Compatible With
- Minimum Version
- Deprecated Since
- Removed In
- Migration Guide

---

## 28. قواعد الاعتماد (Certification Rules)

قبل إصدار أي نسخة Production يجب إصدار:

- Architecture Certificate
- Documentation Certificate
- Replay Certificate
- Security Certificate
- AI Governance Certificate
- Production Readiness Certificate

---

## 29. تقييم النضج (Maturity Assessment)

يتم تقييم النضج وفق المنهجية التالية (الدرجات الفعلية تصدر في تقرير تدقيق مستقل):

| الجانب | الوصف |
|--------|-------|
| Governance | اكتمال قواعد الحوكمة |
| Documentation | اكتمال وجودة التوثيق |
| DDD | الالتزام بمبادئ Domain-Driven Design |
| CQRS | الفصل بين الأوامر والاستعلامات |
| Event Sourcing | سلامة تخزين وإعادة الأحداث |
| Replay Determinism | إمكانية إعادة التشغيل الحتمية |
| AI Governance | حوكمة استخدام الذكاء الاصطناعي |
| SSOT | نقاء المصدر الوحيد للحقيقة |
| Traceability | اكتمال تتبع العلاقات |
| Documentation-as-Code | تحويل التوثيق إلى كود |

---

## 30. سياسة نقل ملكية الـ Artifact (Artifact Ownership Transfer)

عند تغيير مالك الـ Artifact:

- يجب توثيق المالك السابق والمالك الجديد.
- يجب الحصول على موافقة المالكين (السابق والجديد).
- يجب تسجيل تاريخ النقل.
- يجب الرجوع إلى ADR إذا كان النقل يؤثر على حدود النطاق.

---

## 31. سياسة الإهمال (Deprecation Policy)

لأي Artifact يتم إهماله:

- Deprecated: إعلان الإهمال مع تحديد البديل.
- Sunset: تاريخ آخر دعم للإصدار.
- Removal: تاريخ الحذف الفعلي.
- Grace Period: فترة السماح قبل الحذف (لا تقل عن 6 أشهر).
- Migration Window: فترة الترحيل للإصدار الجديد.

---

## 32. سياسة ترقيم الإصدارات (Version Numbering Policy)

يتم استخدام MAJOR.MINOR.PATCH:

- MAJOR: تغييرات غير متوافقة (Breaking Changes).
- MINOR: إضافة ميزات جديدة مع الحفاظ على التوافق.
- PATCH: إصلاحات وتحسينات متوافقة.

---

## 33. سياسة المراجعة البشرية (Human Review Policy)

لكل تعديل يجب توثيق:

- Required Reviewers: عدد المراجعين المطلوبين.
- Minimum Approvals: الحد الأدنى للموافقات.
- Architect Approval: موافقة المعماري.
- Security Approval: موافقة الأمن (إذا لزم).
- Financial Approval: موافقة الشؤون المالية (إذا لزم).

---

## 34. سياسة الاستثناءات (Exceptions Policy)

في الحالات التي تتطلب استثناءً:

- Exception Request: طلب الاستثناء.
- Expiration: تاريخ انتهاء الاستثناء.
- Risk Acceptance: قبول المخاطر.
- Owner: مالك الاستثناء.
- ADR Reference: رابط إلى ADR المبرر.

---

## 35. سياسة ديون التوثيق (Documentation Debt Policy)

يتم تتبع الأنواع التالية من الديون:

- Documentation Debt: وثائق مفقودة أو غير محدثة.
- Technical Debt: قرارات تقنية تحتاج إعادة هيكلة.
- Governance Debt: ثغرات في الحوكمة تحتاج معالجة.

---

## 36. سياسة التوقيع (Signature Policy)

كل وثيقة رسمية يجب أن تتضمن:

- Approved By: اسم المعتمد.
- Approval Date: تاريخ الاعتماد.
- Digital Signature: توقيع رقمي.
- Document Hash: تجزئة للتحقق من السلامة.

---

## 37. سياسة إصدارات الذكاء الاصطناعي (AI Version Policy)

بالإضافة إلى Governance الحالية، يجب تتبع:

- Prompt Version
- Model Version
- Embedding Version
- Knowledge Version
- Context Version

---

## 38. قالب تقرير المواصفات المفقودة (Missing Specification Report)

عند اكتشاف مواصفة مفقودة، يجب ملء النموذج التالي:

- ID: معرف فريد.
- Severity: درجة الخطورة.
- Owner: المالك المسؤول.
- Affected Artifact: العنصر المتأثر.
- Reason: سبب فقدان المواصفة.
- Blocking: هل يمنع التقدم؟
- Resolution: خطة الحل.

### 38.1 Missing Specification Governance

بناءً على درجة الخطورة (Severity)، يتم اتخاذ الإجراء التالي:

| Severity | الإجراء |
|----------|---------|
| Critical | يوقف الدمج (Block Merge) ولا يسمح بالنشر حتى يُعالج. |
| High | يتطلب ADR أو Exception للموافقة على تجاوزه، وإلا يمنع الدمج. |
| Medium | يسمح بالدمج مع تسجيل Technical Debt إلزامي وخطة معالجة خلال الإصدار التالي. |
| Low | يوثق فقط في سجل الديون ولا يمنع الدمج. |

---

## 39. سياسة التوافق مع الإصدارات السابقة (Backward Compatibility Policy)

عند إجراء تغييرات، يجب تحديد:

- Compatible: التغيير متوافق.
- Breaking: التغيير غير متوافق.
- Migration Required: هل يتطلب ترحيل بيانات؟
- Replay Required: هل يتطلب إعادة بناء الأحداث؟

---

## 40. مقياس الامتثال المعماري (Architecture Compliance Score)

كل مراجعة تنتج درجة:

- Architecture Compliance
- Documentation Compliance
- Governance Compliance
- Replay Compliance
- Security Compliance
- AI Compliance

---

## 41. دورة المراجعة المعمارية (Architecture Review Cycle)

يتم إجراء المراجعات وفق الآتي:

- Quarterly Review: مراجعة ربع سنوية.
- Annual Review: مراجعة سنوية شاملة.
- Emergency Review: مراجعة طارئة عند الحاجة.

---

## 42. حوكمة المصطلحات (Glossary Governance)

- المصطلحات يجب أن تكون مركزية.
- لا يسمح بإنشاء مصطلحين لنفس المفهوم.
- أي مصطلح جديد يجب أن يعتمد عبر ADR.

---

## 43. Immutable Source Rule

أي Artifact يتم توليده من مصدر أعلى لا يجوز تعديله يدويًا.

ويجب أن يكون لكل Generated Artifact:

- generated_from
- generated_at
- generator_version
- source_hash

---

## 44. Canonical Artifact Rule

أي مفهوم داخل المشروع يجب أن يمتلك Artifact رسمي واحد فقط.

مثلاً: حدث OrderPlaced يجب أن يكون له Artifact واحد فقط، ولا يجوز تكراره في ADR أو Appendix أو Domain آخر.

---

## 45. Repository Governance

داخل المستودع يجب منع أي ملفات خارج الهيكل الرسمي. الملفات المسموح بها حصراً ضمن:

```
docs/
domains/
adr/
schemas/
contracts/
generated/
```

وأي ملف خارج هذا الهيكل يفشل في CI.

---

## 46. Artifact Status Validation

لا يسمح لأي Artifact أن يكون Deprecated ويتم استخدامه داخل Production إلا إذا كان داخل Grace Period، وإلا يفشل البناء.

---

## 47. Cross Reference Integrity

كل Reference يجب أن يتحقق من:

- Artifact Exists
- Version Exists
- Status Approved
- Not Deprecated
- Not Archived

---

## 48. Domain Boundary Enforcement

أي علاقة بين Domainين يجب أن تكون فقط عبر:

- Contracts
- Events
- Public APIs

ولا يسمح بأي Reference مباشر.

---

## 49. Documentation Linter Rules

قبل الدمج يتم فحص:

- Duplicate IDs
- Duplicate Names
- Broken References
- Missing Parent
- Missing Owner
- Missing ADR
- Missing Schema
- Invalid Lifecycle
- Invalid Traceability
- Circular References

---

## 50. ADR Lifecycle

يمر كل ADR بالمراحل التالية:

- Draft
- Proposed
- Accepted
- Superseded
- Deprecated
- Rejected

الانتقال بين المراحل يتطلب موافقة Architect.

---

## 51. Artifact Ownership

يحدد مالك كل نوع من الـ Artifacts وفق التالي:

- Domain يملكه Domain Owner (المعماري المسؤول عن النطاق).
- ADR يملكه مهندس النظم أو المعماري.
- API يملكه مالك الخدمة (Service Owner).
- Business Rule يملكه محلل الأعمال أو مالك النطاق.
- Event يملكه الـ Domain الذي يصدره (Publisher).

---

## 52. Event Versioning Policy (Event Evolution)

في نظام Event Sourcing، أي تغيير على حدث يجب أن يلتزم:

- Additive changes only: إضافة حقول اختيارية (Optional) دون تعديل أو حذف حقول موجودة.
- Deprecated fields: الحقول المهملة تبقى في المخطط مع وضع علامة deprecated، ولا تحذف.
- Upcasters: عند الحاجة لتحويل هيكلي، يجب كتابة Upcaster يحول الإصدارات القديمة إلى الجديدة عند القراءة فقط، دون تغيير الأحداث المخزنة.
- Replay compatibility: أي إصدار جديد يجب أن يكون قابلاً لإعادة التشغيل (Replay) من الأحداث القديمة باستخدام Upcasters.

### 52.1 Replay Configuration Contract

لضمان إعادة التشغيل الحتمية (Replay Determinism)، يجب تثبيت جميع الإعدادات التالية وتسجيلها مع كل حدث:

- Algorithm Version
- Policy Version
- Prompt Version
- Feature Flag Version
- Configuration Version
- Snapshot Version
- Upcaster Version

يجب أن تكون هذه الإصدارات مخزنة في `ai_decision_log` أو `event_store.metadata_json` لتكون متاحة أثناء Replay. أي اختلاف في أي من هذه الإصدارات قد يؤدي إلى نتائج غير حتمية.

---

## 53. API Versioning Policy

- REST APIs: إصدار عبر المسار /api/v{major}/...، مع إصدار MAJOR فقط عند كسر التوافق.
- GraphQL: إدارة التغييرات عبر الإهمال (deprecation) وليس إصدارات منفصلة.
- Webhooks: الإصدار عبر X-Webhook-Version header. يجب أن تبقى الإصدارات القديمة مدعومة لمدة 12 شهرًا بعد إصدار الجديد.

---

## 54. Decision Hierarchy

عند وجود تعارض بين القرارات، تطبق الأولوية التالية:

1. ADR (Architecture Decision Record) – القرارات المعمارية العامة.
2. BDR (Business Decision Record) – قرارات الأعمال.
3. AIDR (AI Decision Record) – قرارات الذكاء الاصطناعي.
4. ODR (Operations Decision Record) – القرارات التشغيلية.

إذا تعارض قراران من نفس المستوى، يُعتمد الأحدث بعد المراجعة المعمارية.

---

## 55. Domain Ownership Matrix

يحدد هذا الفصل ملكية النطاقات الأساسية:

| Domain | Owner |
|--------|-------|
| Commerce | Commerce Domain Owner |
| Financial | Financial Domain Owner |
| Inventory | Inventory Domain Owner |
| Marketplace | Marketplace Domain Owner |
| Logistics | Logistics Domain Owner |
| Catalog | Catalog Domain Owner |
| Identity | Identity Domain Owner |
| Sellers | Sellers Domain Owner |
| Ambassadors | Ambassadors Domain Owner |
| Marketing | Marketing Domain Owner |
| Content | Content Domain Owner |
| Revenue | Revenue Domain Owner |
| AI Module | AI Domain Owner |
| Operations | Operations Domain Owner |

---

## 56. Performance Governance

تخضع جميع مكونات النظام لقيود الأداء التالية:

- Performance Budget: كل Aggregate أو Projection يجب أن يحدد ميزانية زمنية (Latency Budget) وعتبة Throughput.
- Projection SLA: أي Projection يجب أن يحقق زمن تحديث أقصى محدد.
- Replay SLA: عملية Replay كاملة يجب أن تكتمل خلال زمن أقصى محدد.
- Storage Budget: يجب تحديد حجم تخزين أقصى لكل Domain Event Store Partition.
- AI Inference Budget: يجب أن يكون لكل وكيل AI زمن استجابة أقصى (timeout_ms) وحد أقصى للاستهلاك اليومي (daily_budget_limit).

---

## 57. Security Classification

كل Artifact (سواء وثيقة أو Aggregate أو API أو Event) يجب أن يصنف ضمن أحد مستويات التصنيف الأمني:

| التصنيف | الوصف |
|---------|-------|
| Public | يمكن الوصول إليه دون قيود. |
| Internal | للاستخدام داخل المنصة فقط، لا يغادر حدود النظام. |
| Restricted | يقتصر الوصول إليه على أدوار محددة (مثلاً المشرفين). |
| Confidential | يتطلب حماية قصوى (بيانات مالية، PII). |

يمنع استخدام بيانات Confidential داخل أي نموذج AI خارجي دون المرور عبر Anonymization Gateway.

---

## 58. AI Prompt Governance

جميع الـ Prompts المستخدمة في وكلاء الذكاء الاصطناعي تخضع للحوكمة التالية:

- Prompt Review: كل Prompt يجب أن يراجع من قبل Architect أو Domain Owner قبل الاعتماد.
- Prompt Approval: لا ينشر Prompt إلى الإنتاج بدون حالة Approved.
- Prompt Version: أي تغيير في Prompt ينتج عنه إصدار جديد (MAJOR.MINOR) ويُسجل في ai_prompt_registry.
- Prompt Deprecation: الـ Prompts القديمة تبقى متاحة للقراءة فقط ولا تحذف، لضمان Replay Determinism.

---

## 59. Governance Enforcement Matrix

| القاعدة | آلية التنفيذ |
|---------|--------------|
| YAML Frontmatter Validation | GitHub Action (schema-validator) |
| Schema Validation | JSON Schema Validator |
| ADR Compliance | Architecture Review (Manual) |
| Artifact Ownership | CODEOWNERS file |
| Naming Convention | Linter (custom rule) |
| Cross Reference Integrity | Reference Validator (CI script) |
| AI Engineering Rules | AI Linter (CI script) |
| Documentation Linter Rules | Documentation Linter (CI script) |
| Domain Boundary Enforcement | Architecture Linter (CI script) |
| Repository Governance | GitHub Action (repo-structure-check) |
| Immutable Source Rule | GitHub Action (generated-file-check) |
| Performance Governance | Performance Tests (CI) |
| Security Classification | Security Scanner (CI) |

---

## 60. AI Code Generation Governance

أي أداة ذكاء اصطناعي تعمل على المشروع يجب أن تلتزم بقواعد توليد الكود التالية:

- MUST NOT create a new Repository without explicit approval.
- MUST NOT create a new Controller without a corresponding API Artifact.
- MUST NOT create a new Service without a corresponding Domain Artifact.
- MUST NOT create a new Aggregate without a corresponding Aggregate Artifact.
- MUST NOT create a new Event without a corresponding Event Artifact.
- MUST NOT create a new Command without a corresponding Command Artifact.
- MUST NOT create a new Policy without a corresponding Policy Artifact.
- MUST NOT create a new Database Table without a corresponding Data Dictionary Artifact.
- MUST NOT modify an existing Aggregate boundary without an approved ADR.
- MUST NOT introduce dependencies between Domains except via Contracts, Events, or Public APIs.
- MUST NOT create any executable software artifact (Repository Interface, Application Service, Specification Pattern, Factory, etc.) unless a corresponding Artifact Definition exists in the official documentation.

---

## 61. Canonical Folder & Artifact Mapping

يجب وضع كل Artifact في موقعه الصحيح وفق الخريطة التالية:

| Artifact Type | Path |
|---------------|------|
| Aggregate | `src/Domain/{Domain}/Aggregates/` |
| Entity | `src/Domain/{Domain}/Entities/` |
| Value Object | `src/Domain/{Domain}/ValueObjects/` |
| Command | `src/Application/{Domain}/Commands/` |
| Event | `src/Domain/{Domain}/Events/` |
| Policy | `src/Domain/{Domain}/Policies/` |
| Business Rule | `src/Domain/{Domain}/Rules/` |
| Read Model | `src/Infrastructure/{Domain}/ReadModels/` |
| Projection | `src/Infrastructure/{Domain}/Projections/` |
| Saga | `src/Application/{Domain}/Sagas/` |
| API Controller | `src/Infrastructure/{Domain}/Controllers/` |
| Repository Interface | `src/Domain/{Domain}/Contracts/` |
| Repository Implementation | `src/Infrastructure/{Domain}/Repositories/` |
| Domain Service | `src/Domain/{Domain}/Services/` |
| Application Service | `src/Application/{Domain}/Services/` |
| Specification | `src/Domain/{Domain}/Specifications/` |
| Factory | `src/Domain/{Domain}/Factories/` |

---

## 62. Architecture Invariants

القواعد التالية هي ثوابت معمارية لا يجوز كسرها تحت أي ظرف:

- Financial Module owns the Ledger forever. No other module may write to ledger tables directly.
- Order never writes to Inventory directly. All inventory changes go through Inventory Module commands.
- Read Models never write to Domain tables. Read Models are strictly read-only.
- AI outputs are always advisory. They never directly change system state.
- ShipmentDelivered is the sole authoritative financial trigger. No other event can create seller receivables.
- All financial calculations MUST use Money Value Objects. Floats are forbidden in financial contexts.
- Ledger is append-only. No ledger entry may be modified or deleted.
- Event Store is append-only. No event may be modified or deleted after it is written.

---

## 63. Traceability Impact Graph

عند تغيير أي Artifact، يجب تحليل الأثر على جميع العناصر المرتبطة به وفق الترتيب التالي:

```
Business Rule Changed
        ↓
Commands (may need update)
        ↓
Events (may need versioning)
        ↓
Projections (may need rebuild)
        ↓
Read Models (may need update)
        ↓
API Contracts (may need versioning)
        ↓
Tests (may need update)
        ↓
Documentation (must be updated)
```

يجب توثيق نتيجة تحليل الأثر في ADR أو ضمن تعليقات التعديل.

---

## 64. Generated Code Verification Pipeline

بعد أن ينتهي الذكاء الاصطناعي من كتابة الكود، يجب أن يمر عبر مراحل التحقق التالية:

1. **DDD Validation**: التحقق من أن الـ Aggregate boundaries صحيحة.
2. **CQRS Validation**: التحقق من عدم خلط الأوامر والاستعلامات.
3. **Naming Validation**: التحقق من التزام الكود باصطلاحات التسمية.
4. **Architecture Validation**: التحقق من عدم خرق Architecture Invariants.
5. **Boundary Validation**: التحقق من عدم اختراق حدود النطاقات.
6. **Security Validation**: التحقق من تطبيق Security Classification.
7. **Replay Validation**: التحقق من أن أي أحداث جديدة قابلة لإعادة التشغيل.
8. **Performance Validation**: التحقق من عدم تجاوز Performance Budget.

أي فشل في أي مرحلة يمنع الدمج.

---

## 65. Hallucination Prevention Contract

يعتبر الذكاء الاصطناعي أنه "يهلوس" (Hallucinating) في الحالات التالية، ويجب التوقف فورًا:

- Inventing an Event not defined in Level 3 Domain Documentation.
- Inventing a Database Table not defined in Data Dictionary.
- Inventing an API Endpoint not defined in API Contracts.
- Inventing a Policy not defined in Domain Policies.
- Inventing a Business Rule not defined in Business Rules Matrix.
- Changing an Aggregate ownership without an ADR.
- Adding a dependency between two Domains via direct reference instead of Contracts or Events.
- Using a float or primitive type for financial amounts.
- Inventing a Repository Interface without a corresponding Artifact.
- Inventing an Application Service without a corresponding Artifact.
- Inventing a Specification Pattern without a corresponding Artifact.
- Inventing a Factory without a corresponding Artifact.

---

## 66. AI Confidence Threshold Matrix

قبل تنفيذ أي اقتراح من الذكاء الاصطناعي، يجب التحقق من درجة الثقة وتطبيق الإجراء المناسب:

| Confidence | Action |
|------------|--------|
| ≥ 95% | Allowed to execute automatically (non-financial, non-security) |
| 85% – 94% | Requires Human Review before execution |
| 70% – 84% | Requires Architect Review before execution |
| < 70% | Stop. Must not execute. Issue Missing Specification Report. |

بالنسبة للعمليات المالية أو الأمنية، يجب الحصول على موافقة بشرية بغض النظر عن درجة الثقة.

---

## 67. Change Impact Analysis

عند تعديل أي Artifact، يجب الإجابة عن الأسئلة التالية:

1. Which Commands are affected?
2. Which Events are affected?
3. Which Projections need rebuild?
4. Which Read Models need update?
5. Which APIs need versioning?
6. Which Tests need update?
7. Which Documentation pages need update?
8. Is a Replay required?
9. Is a Migration required?
10. Does this change break Backward Compatibility?

يجب توثيق الإجابات في تعليق التعديل أو ADR المرتبط.

---

## 68. Aggregate Invariants Constitution

كل Aggregate في النظام يجب أن يمتلك قسم Invariants إلزاميًا ضمن Level 3 Domain Documentation. هذا القسم يحدد القواعد التي لا يجوز للـ Aggregate انتهاكها أبدًا.

مثال لـ Order Aggregate:
- total_amount > 0
- order_number UNIQUE
- status transition valid (placed → confirmed → shipped → delivered)
- لا يمكن الإلغاء بعد SHIPPED
- لا يمكن إضافة عناصر بعد PLACED

مثال لـ InventoryItem Aggregate:
- on_hand >= 0
- reserved >= 0
- available = on_hand - reserved (derived)
- warehouse_location_id + product_variant_id UNIQUE

يجب أن يتحقق أي Command Handler من هذه الـ Invariants قبل حفظ أي تغيير.

---

## 69. Event Immutability Contract

جميع الأحداث المخزنة في Event Store يجب أن تلتزم بالعقد التالي:

**Mandatory Event Metadata:**

| Field | Description |
|-------|-------------|
| event_uuid | Unique identifier for the event |
| event_name | Event name in Past Tense (e.g., OrderPlaced) |
| aggregate_id | ID of the Aggregate that emitted the event |
| aggregate_type | Type of the Aggregate |
| aggregate_version | Version of the Aggregate at the time of the event |
| event_version | Version of the event schema |
| occurred_at | Timestamp when the event occurred |
| correlation_id | ID linking this event to a broader process |
| causation_id | ID of the event that caused this event |
| schema_version | Version of the event schema |
| payload_json | Event data |
| metadata_json | Additional metadata |

**Immutability Rules:**
- Events MUST NOT be modified after they are written to the Event Store.
- Events MUST NOT be deleted from the Event Store.
- Any structural change to an event MUST result in a new event_version and an accompanying Upcaster.

---

## 70. Application Layer Constitution

طبقة التطبيق تخضع للقواعد التالية:

- **Application Services**: تنسق بين Domain Services و Repositories. لا تحتوي على Business Logic.
- **Command Handlers**: مسؤولة عن تنفيذ الأوامر. يجب أن تتحقق من Invariants قبل حفظ التغييرات.
- **Query Handlers**: مسؤولة عن الاستعلامات. تقرأ فقط من Read Models أو Projections.
- **Saga Orchestrators**: تدير Sagas وتنسق بين الخطوات والتعويضات.
- **DTOs**: كائنات نقل البيانات بين الطبقات. يجب أن تكون Immutable.

**MUST NOT:**
- MUST NOT put Business Logic in Application Services.
- MUST NOT access Domain tables directly from Application Services (use Repositories).
- MUST NOT bypass Command Handlers to change Aggregate state.

---

## 71. Repository & Persistence Constitution

الوصول إلى البيانات يخضع للقواعد التالية:

- **Repository Interfaces**: تُعرف في Domain Layer.
- **Repository Implementations**: تُعرف في Infrastructure Layer.
- **Aggregate Repositories**: كل Aggregate له Repository خاص به.
- **Read Model Repositories**: منفصلة عن Aggregate Repositories.

**MUST:**
- Repositories MUST return fully hydrated Aggregates.
- Repositories MUST save the entire Aggregate, not individual fields.
- Optimistic Locking MUST be used (aggregate_version check).

**MUST NOT:**
- MUST NOT expose IQueryable or raw SQL outside Infrastructure Layer.
- MUST NOT bypass Repository to access data directly.
- MUST NOT share Repository between two different Aggregates.

---

## 72. Transaction & Consistency Constitution

حدود المعاملات والاتساق تخضع للقواعد التالية:

- **Aggregate Transaction Boundary**: كل Aggregate هو حد معاملة. تغيير Aggregate واحد = معاملة واحدة.
- **Cross-Aggregate Operations**: تستخدم Sagas أو أحداث للاتساق النهائي (Eventual Consistency).
- **Distributed Locks**: تستخدم فقط للحماية من العمليات المتزامنة (BuyBox, Settlement, Payout).

**MUST:**
- One transaction per Aggregate modification.
- Use Idempotency Keys for all sensitive operations.
- Use Outbox Pattern for reliable event publishing.

**MUST NOT:**
- MUST NOT span a transaction across multiple Aggregates.
- MUST NOT rely on synchronous calls between Modules for data consistency.
- MUST NOT use distributed transactions (2PC).

---

## 73. Error & Exception Constitution

نظام الأخطاء والاستثناءات يخضع للقواعد التالية:

**Error Taxonomy:**

| Error Type | Description | HTTP Status |
|------------|-------------|-------------|
| DomainException | Business rule violation | 422 |
| NotFoundException | Aggregate not found | 404 |
| ConcurrencyException | Optimistic lock failure | 409 |
| ValidationException | Input validation failure | 400 |
| UnauthorizedException | Missing permissions | 403 |
| IdempotencyException | Duplicate request | 200 (return cached) |
| InfrastructureException | Database, Queue, Cache failure | 503 |

**MUST:**
- All exceptions MUST inherit from a base DomainException or InfrastructureException.
- Error codes MUST be unique and documented in Error Codes Catalog.
- Error messages MUST NOT expose internal implementation details.

**MUST NOT:**
- MUST NOT use generic exceptions (Exception, RuntimeException) in Domain or Application layers.
- MUST NOT expose stack traces in production responses.

---

## 74. Validation Constitution

التحقق من صحة البيانات يخضع للقواعد التالية:

- **Command Validation**: يتم في Command Handler قبل التنفيذ. يتحقق من صحة المدخلات ووجود الكيانات المرجعية.
- **Aggregate Invariants**: يتم في Aggregate قبل حفظ التغييرات.
- **API Validation**: يتم في Request Middleware أو FormRequest. يتحقق من Schema وصحة البيانات.
- **Business Rule Validation**: يتم في Domain Services أو Policies.

**MUST:**
- Validation MUST happen at the boundary of each layer.
- Validation errors MUST return specific error codes.
- Idempotency MUST be checked before any validation.

**MUST NOT:**
- MUST NOT rely solely on API validation for business rules.
- MUST NOT duplicate validation logic across layers unnecessarily.

---

## 75. Database Constitution

قاعدة البيانات تخضع للقواعد التالية:

**Naming Convention:**

| Object | Pattern | Example |
|--------|---------|---------|
| Tables | snake_case, plural | `orders`, `order_items` |
| Primary Keys | `id` UUID | `id UUID PRIMARY KEY` |
| Foreign Keys | `{table}_id` | `order_id`, `user_id` |
| Indexes | `idx_{table}_{column}` | `idx_orders_status` |
| Unique Constraints | `uq_{table}_{column}` | `uq_orders_order_number` |
| Check Constraints | `chk_{table}_{rule}` | `chk_orders_status` |

**Migration Policy:**
- Every schema change MUST be done via Migration.
- Migrations MUST be forward and backward compatible (Expand and Contract).
- Migrations MUST NOT lock tables for extended periods.

**Indexes Policy:**
- Every Foreign Key MUST have an index.
- Every frequently queried column MUST have an index.
- Composite indexes MUST be justified with query patterns.

**JSONB Rules:**
- JSONB MUST NOT be used for frequently queried fields (normalize them).
- JSONB MUST be used for flexible metadata only.

**Audit Columns:**
- Every table MUST have `created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`.
- Every mutable table MUST have `updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`.
- Audit tables (ledger, event_store) are append-only and MUST NOT have `updated_at`.

**Optimistic Locking:**
- Every Event Sourced Aggregate table MUST have `aggregate_version INTEGER NOT NULL DEFAULT 1`.
- Updates MUST check `aggregate_version` to prevent lost updates.

**Soft Delete Policy:**
- Operational tables MAY use soft delete (`deleted_at`).
- Financial and Audit tables MUST NOT use soft delete (immutable).
- Event Store MUST NOT use soft delete (immutable).

**Partition Policy:**
- Tables expected to grow beyond 10M rows SHOULD be partitioned.
- Default partition strategy is `RANGE BY created_at` monthly.
- A Default Partition MUST always exist.

---

## 76. API Behavioral Constitution

السلوك العام للـ APIs يخضع للقواعد التالية:

**Error Contract:**

```json
{
  "error": {
    "code": "ORDER_NOT_FOUND",
    "message": "Order does not exist",
    "details": {}
  }
}
```

**Pagination Contract:**

```json
{
  "data": [],
  "meta": {
    "current_page": 1,
    "per_page": 20,
    "total": 100,
    "last_page": 5
  }
}
```

**Filtering Contract:**
- Use query parameters: `?status=active&seller_id=uuid`.
- Multiple values: `?status[]=active&status[]=pending`.

**Sorting Contract:**
- Use `?sort=created_at&direction=desc`.
- Default sort MUST be defined per endpoint.

**Rate Limit Contract:**
- Rate limit headers MUST be included in responses: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`.
- 429 status code when exceeded.

**Idempotency Contract:**
- Use `Idempotency-Key` header for POST/PUT/PATCH.
- Same key returns same response without re-execution.
- Keys expire after 72 hours (configurable).

---

## 77. Testing Constitution

استراتيجية الاختبارات تخضع للقواعد التالية:

**Test Pyramid:**

| Level | Type | Coverage Target |
|-------|------|-----------------|
| Unit Tests | Domain Logic, Value Objects, Policies | 90% |
| Integration Tests | Repositories, Command Handlers, Sagas | 70% |
| API Tests | Endpoints, Contracts | 60% |
| E2E Tests | Critical User Journeys | 5-10 flows |

**Specialized Tests:**

| Test Type | Purpose |
|-----------|---------|
| Replay Tests | Verify Event Store replay produces same results |
| Property Tests | Verify invariants hold for random inputs |
| Mutation Tests | Verify test suite quality |
| Golden Tests | Snapshot comparison for critical outputs |
| Contract Tests | Verify API and Event contracts between modules |
| Chaos Tests | Verify system resilience under failures |

**MUST:**
- Every Business Rule MUST have at least one test.
- Every Command Handler MUST have a test for success and failure scenarios.
- Every Saga MUST have a test for normal flow and compensation flow.
- Replay tests MUST be run before every release.

**MUST NOT:**
- MUST NOT skip tests for generated code.
- MUST NOT deploy if any test at coverage target fails.

---

## 78. Security Operations Constitution

العمليات الأمنية تخضع للقواعد التالية:

**Secrets Governance:**
- All secrets MUST be stored in a Secrets Manager (Vault, AWS Secrets Manager).
- Secrets MUST NOT be committed to Git.
- Secrets MUST be rotated every 90 days.
- Secrets scanning MUST be part of CI/CD.

**Encryption Governance:**
- Data in transit: TLS 1.3 (minimum TLS 1.2).
- Data at rest: AES-256 encryption.
- PII: User-specific encryption keys (Crypto-shredding per ADR-016).

**Key Rotation Policy:**
- Master keys rotated every 6 months.
- Data encryption keys rotated every 90 days.
- Old keys remain available for decryption only until data is re-encrypted.

**Token Lifecycle:**
- Access tokens: 15 minutes.
- Refresh tokens: 7 days.
- Tokens MUST be revocable.
- Token revocation MUST be immediate.

**RBAC Contract:**
- Permissions defined in Permissions Matrix (Satarstore Technical Reference).
- Deny by default.
- Check ownership before granting access.
- All access MUST be logged in audit trail.

**Permission Matrix:**
- Every API endpoint MUST declare required permissions.
- Every Command MUST declare required permissions.
- AI Agents MUST have explicit permissions in `ai_permission_registry`.

---

## 79. Operational Governance Constitution

العمليات التشغيلية تخضع للقواعد التالية:

**SLO / SLI:**
يجب تحديد SLO/SLI لكل خدمة. الأمثلة التالية هي قيم مرجعية قابلة للتعديل حسب البيئة:

| Service | SLO | SLI |
|---------|-----|-----|
| Checkout API | 99.9% availability | p95 latency under defined threshold |
| Payment API | 99.95% availability | p95 latency under defined threshold |
| Search API | 99.5% availability | p95 latency under defined threshold |
| Dashboard | 99.9% availability | p95 latency under defined threshold |
| Event Processing | 99.99% durability | No event loss |
| Replay | 99.9% correctness | Deterministic results |

**Error Budget:**
- Error budget = 1 - SLO.
- When error budget is exhausted (e.g., 50% consumed), feature releases are paused.
- Error budget is tracked per service per month.

**Incident Policy:**
- Severity levels: Critical (P0), High (P1), Medium (P2), Low (P3).
- P0: Immediate escalation, war room, status page update within 5 minutes.
- P1: Response within 15 minutes, resolution within 4 hours.
- Post-incident: RCA within 48 hours, follow-up actions within 1 week.

**Release Governance:**
- Blue/Green deployment for all production changes.
- Canary releases for high-risk changes.
- Feature flags for gradual rollouts.
- Rollback plan MUST be documented and tested before every release.

**Rollback Governance:**
- Automatic rollback if error rate exceeds threshold.
- Manual rollback trigger documented.
- Rollback MUST be tested in staging.

**Canary Rules:**
- Canary starts at 5% traffic for 30 minutes.
- If no errors, increase to 25% for 1 hour.
- If no errors, increase to 100%.
- Automatic rollback if error rate > 1% during canary.

---

## 80. AI Context Assembly Constitution

قبل إرسال أي Prompt، يجب على النظام تجميع السياق وفق القواعد التالية:

1. **Context Ranking:** المصادر مرتبة حسب الأولوية: 1) الدستور، 2) ADRs، 3) Business Rules، 4) Policies، 5) APIs.
2. **Token Budget:** يجب تحديد حد أقصى للرموز (tokens) لكل Prompt وتوثيقه.
3. **Context Truncation:** إذا تجاوز السياق الميزانية، تُستبعد المصادر ذات الأولوية الأدنى أولاً.
4. **Conflict Resolution:** عند وجود تعارض بين المصادر، الأولوية للأعلى في الترتيب (ADR > Business Rule > Prompt > API > Generated Graph).
5. **Embedding Strategy:** يجب توثيق استراتيجية تضمين السياق (embedding) لضمان الاتساق.

---

## 81. Domain Evolution Constitution

عند تغيير أي Aggregate، يجب تحليل الأثر واتخاذ الإجراءات التالية:

1. **Commands:** تحديث الأوامر المتأثرة وإصدار إصدارات جديدة إذا لزم الأمر.
2. **Events:** تطبيق سياسة Event Versioning (البند 52) واستخدام Upcasters للتوافق.
3. **Policies:** مراجعة وتحديث السياسات المرتبطة بالـ Aggregate.
4. **APIs:** إصدار إصدارات API جديدة وفقًا لسياسة API Versioning (البند 53).
يجب توثيق التغيير في ADR.

---

## 82. AI Agent Constitution

كل وكيل ذكاء اصطناعي يجب أن يُعرّف رسميًا بالعناصر التالية:

- **Agent:** اسم فريد.
- **Role:** دوره المحدد (مثل `FraudAgent`).
- **Scope:** حدود صلاحياته (ما يمكنه وما لا يمكنه فعله).
- **Permissions:** قائمة الأذونات المصرح بها (مرتبطة بـ `ai_permission_registry`).
- **Memory:** نوع الذاكرة المستخدمة (قصيرة، طويلة، جلسة).
- **Allowed/Forbidden APIs:** قوائم صريحة.
- **Escalation:** مسار التصعيد عند الفشل.
- **Lifecycle:** دورة حياة الوكيل (Training, Shadow, Active, Deprecated).
- **Health Check & Heartbeat:** آلية للتحقق من سلامة الوكيل.

---

## 83. Engineering Laws (قوانين الهندسة)

هذه القوانين ثابتة وغير قابلة للكسر:

1. No Business Rule Exists Outside Domain Documentation.
2. Every Event Has One Publisher.
3. Every Aggregate Owns Its State.
4. AI Never Owns Domain Decisions.
5. Read Models Never Become Sources Of Truth.
6. Financial Ledger Is Immutable.
7. Every Decision Is Traceable.
8. Generated Artifacts Cannot Become Authoritative.

---

## 84. Architecture Metrics (مقاييس معمارية إلزامية)

يجب قياس المقاييس التالية بشكل دوري:

- **Module Coupling:** درجة الاقتران بين الوحدات.
- **Cohesion:** درجة التماسك داخل الوحدة.
- **Cyclic Dependencies:** وجود أي تبعيات دائرية.
- **Aggregate Size:** حجم الـ Aggregates.
- **Projection Lag:** زمن تأخر الإسقاطات عن الأحداث.
- **Replay Time:** زمن إعادة التشغيل الكامل.
- **Event Growth Rate:** معدل نمو الأحداث.
- **Documentation Coverage:** نسبة تغطية التوثيق للكود.
- **AI Coverage:** نسبة تغطية الذكاء الاصطناعي للعمليات.

---

## 85. Canonical Error Catalog (كتالوج الأخطاء الموحد)

كل خطأ يجب أن يكون له رمز موحد في الكتالوج:

- `ERR-001`: Aggregate Not Found
- `ERR-002`: Invalid State Transition
- `ERR-003`: Duplicate Event
- `ERR-004`: Business Rule Violation
- `ERR-005`: Missing Specification

---

## 86. Domain Certification (شهادة اعتماد النطاق)

قبل اعتماد أي نطاق (Domain)، يجب أن يجتاز الفحوصات التالية:

- ✅ جميع Business Rules موثقة.
- ✅ جميع Commands موثقة.
- ✅ جميع Events موثقة.
- ✅ اجتياز اختبارات Replay.
- ✅ جميع APIs موثقة.
- ✅ جميع الاختبارات مكتملة.

بعد الاجتياز، يصدر شهادة "Domain Certified".

---

## 87. AI Safety Levels (مستويات أمان الذكاء الاصطناعي)

يتم تصنيف قدرات الذكاء الاصطناعي إلى مستويات:

- **Level A (Documentation):** يقرأ ويولد الوثائق فقط.
- **Level B (Read Models):** يقرأ Read Models فقط.
- **Level C (Code Generation):** يولد كودًا غير إنتاجي.
- **Level D (Infrastructure):** يدير البنية التحتية.
- **Level E (Financial Decisions):** ممنوع منعًا باتًا.

كل مستوى له صلاحيات محددة.

---

## 88. Artifact Completeness Rules (قواعد اكتمال الـ Artifact)

لكل نوع من الـ Artifacts حد أدنى من الاكتمال:

- **Aggregate:** يجب أن يحتوي على Commands، Events، State Machine، Invariants، Tests، ADR References، APIs.
- **Event:** يجب أن يحتوي على Schema، Version، Upcaster (إذا لزم).
- **API:** يجب أن يحتوي على Request/Response Schema، Error Codes، Pagination Support.

أي Artifact لا يحقق هذه المتطلبات يفشل في التحقق.

---

## 89. Enterprise Readiness Gates (بوابات الجاهزية المؤسسية)

قبل أي إصدار، يجب اجتياز البوابات التالية بالترتيب:

1. **Architecture Ready:** ✅ اجتياز Architecture Linter.
2. **Documentation Ready:** ✅ اجتياز Documentation Quality Rules.
3. **Domain Ready:** ✅ حصول جميع النطاقات على Domain Certification.
4. **Security Ready:** ✅ اجتياز Security Scanner.
5. **AI Ready:** ✅ اجتياز AI Governance Validation.
6. **Production Ready:** ✅ اجتياز جميع ما سبق + Performance Tests.

---

## 90. Normative Artifact Templates (قوالب الـ Artifacts الإلزامية)

كل نوع من الـ Artifacts يجب أن يتبع قالبًا ثابتًا لا يتغير. هذا يضمن أن أي ذكاء اصطناعي أو مطور ينتج نفس الشكل دائمًا.

**Aggregate Template:**
```
- Purpose
- Responsibilities
- Commands
- Events
- State Machine
- Invariants
- Policies
- Business Rules
- Repositories
- Tests
- Dependencies
- ADR References
```

**Event Template:**
```
- Event Name (Past Tense)
- Publisher (Domain)
- Schema (Fields)
- Version
- Upcaster (if applicable)
- Consumers
```

**Command Template:**
```
- Command Name
- Handler
- Input Schema
- Output (Event emitted)
- Validation Rules
- Idempotency Key
```

**Policy Template:**
```
- Policy Name
- Scope (Domain)
- Rules
- Version
- Effective Date
- Dependencies
```

**API Template:**
```
- Endpoint
- Method
- Request Schema
- Response Schema
- Error Codes
- Pagination Support
- Rate Limit
- Idempotency Support
```

**ADR Template:**
```
- ADR ID
- Title
- Status
- Context
- Decision
- Consequences
- Related ADRs
```

**Business Rule Template:**
```
- Rule ID
- Description
- Domain
- Aggregate
- Enforcement Point
- Related Events
```

**Saga Template:**
```
- Saga Name
- Trigger Event
- Steps
- Compensations
- Timeout
- Retry Policy
- Correlation Key
```

**Projection Template:**
```
- Projection Name
- Source Events
- Owner Module
- Rebuild Policy
- Target Read Model
```

**Read Model Template:**
```
- Read Model Name
- Fields
- Source Projection
- Refresh Strategy
```

---

## 91. Uncertainty Contract (عقد عدم اليقين)

عندما لا يعرف الذكاء الاصطناعي شيئًا، يجب أن يلتزم بالعقد التالي:

When confidence is below threshold:

- MUST stop.
- MUST issue Missing Specification Report.
- MUST NOT guess.
- MUST NOT extrapolate.
- MUST NOT infer.
- MUST NOT assume.
- MUST request the missing specification.

هذا العقد يمنع أي نموذج مستقبلي من التخمين أو استنتاج سلوك غير موثق.

---

## 92. AI Memory Constitution (دستور ذاكرة الذكاء الاصطناعي)

كل وكيل ذكاء اصطناعي يجب أن يُعرّف أنواع الذاكرة التالية وسياساتها:

- **Working Memory:** بيانات الجلسة الحالية. TTL: مدة الجلسة.
- **Conversation Memory:** سجل المحادثة. TTL: 24 ساعة.
- **Replay Memory:** ذاكرة إعادة التشغيل. مرتبطة بـ `replay_input_set_id`.
- **Long Memory:** معرفة دائمة. تُخزن في `ai_decision_log` أو `ai_model_lifecycle`.
- **TTL:** لكل نوع ذاكرة مدة صلاحية محددة.
- **Snapshot:** لقطة دورية للذاكرة طويلة الأمد.
- **Synchronization:** آلية مزامنة بين أنواع الذاكرة.
- **Garbage Collection:** تنظيف دوري للذاكرة منتهية الصلاحية.
- **Memory Version:** إصدار هيكل الذاكرة.
- **Memory Isolation:** عزل ذاكرة كل وكيل عن الآخر.

---

## 93. Prompt Artifact Constitution (دستور الـ Prompt كـ Artifact)

كل Prompt يجب أن يكون Artifact رسميًا بالعناصر التالية:

- **Prompt ID:** معرف فريد (مثل `PRM-COM-001`).
- **Prompt Name:** اسم وصفي.
- **Version:** إصدار MAJOR.MINOR.
- **Owner:** مالك الـ Prompt.
- **Schema:** هيكل المتغيرات (`input_variables`).
- **Lifecycle:** Draft → Review → Approved → Deprecated.
- **Dependencies:** الـ Artifacts التي يعتمد عليها.
- **Tests:** اختبارات تقييم جودة المخرجات.
- **Evaluation:** نتائج التقييم (Accuracy, Hallucination Rate).
- **Replay:** إمكانية إعادة استخدام نفس الإصدار.

---

## 94. Knowledge Graph Schema (مخطط الرسم البياني المعرفي)

الرسم البياني المعرفي يجب أن يلتزم بالمخطط التالي:

**Node Types:**
- Aggregate
- Entity
- Value Object
- Command
- Event
- Policy
- Business Rule
- API
- Read Model
- Projection
- Saga
- Domain

**Edge Types:**
- Produces
- Consumes
- References
- DependsOn
- Owns
- Publishes
- Subscribes
- Calls
- Triggers

**Graph Rules:**
- **Graph Version:** إصدار المخطط.
- **Traversal Rules:** قواعد التنقل بين العقد (يُسمح فقط عبر Edges المعرفة).
- **Confidence:** درجة الثقة في كل علاقة.
- **Graph Validation:** التحقق من سلامة الرسم قبل الاعتماد.
- **Edge Constraints:** قيود على أنواع العلاقات المسموحة بين أنواع العقد.
- **Graph Serialization:** تنسيق التصدير (JSON, Mermaid).

---

## 95. AI Evaluation Constitution (دستور تقييم الذكاء الاصطناعي)

كل وكيل ذكاء اصطناعي يجب أن يخضع للتقييم وفق المعايير التالية:

- **Accuracy:** نسبة المخرجات الصحيحة.
- **Precision:** نسبة الإيجابيات الحقيقية من كل الإيجابيات المتوقعة.
- **Recall:** نسبة الإيجابيات الحقيقية من كل الإيجابيات الفعلية.
- **Hallucination Rate:** نسبة المخرجات المخترعة غير المستندة إلى مرجع.
- **Latency:** زمن الاستجابة.
- **Cost:** تكلفة التشغيل.
- **Confidence:** متوسط درجة الثقة.
- **Drift:** معدل انحراف الأداء عن المعيار.
- **Regression:** تراجع الأداء بعد التحديث.
- **Acceptance Threshold:** الحد الأدنى للقبول.
- **Benchmark Dataset:** مجموعة بيانات قياسية للتقييم.
- **Golden Dataset:** مجموعة بيانات ذهبية للمقارنة.
- **Evaluation Frequency:** دورية التقييم (أسبوعي، شهري، لكل إصدار).

---

## 96. Autonomous Execution Constitution (دستور التنفيذ الذاتي)

عند تنفيذ مهمة ذاتيًا، يجب على الوكيل اتباع الهيكل التالي:

- **Goal:** الهدف النهائي للمهمة.
- **Plan:** خطة التنفيذ.
- **Tasks:** المهام الفرعية.
- **Approval:** نقطة الموافقة قبل التنفيذ.
- **Checkpoint:** نقطة حفظ التقدم.
- **Rollback:** خطة التراجع عند الفشل.
- **Retry:** سياسة إعادة المحاولة.
- **Kill Switch:** آلية الإيقاف الطارئ.
- **Budget:** الميزانية الزمنية والمالية.
- **Timeout:** المهلة القصوى.
- **Human Override:** إمكانية التدخل البشري.
- **Execution Log:** سجل تنفيذ كامل.

---

## 97. Engineering Compiler Specification (مواصفات الـ Compiler الهندسي)

المشروع بالكامل يجب أن يعمل كأنه Compiler، بالمراحل التالية:

1. **Lexical Validation:** التحقق من صحة التنسيق (YAML, JSON, Markdown).
2. **Schema Validation:** التحقق من مطابقة كل Artifact للـ Schema.
3. **Semantic Validation:** التحقق من صحة العلاقات والمعاني.
4. **Reference Validation:** التحقق من سلامة المراجع (Cross Reference Integrity).
5. **Dependency Resolution:** تحليل التبعيات والتأكد من عدم وجود دائرية.
6. **Architecture Validation:** التحقق من عدم خرق Architecture Invariants و Domain Boundaries.
7. **Governance Validation:** التحقق من الالتزام بجميع قواعد الحوكمة.
8. **Replay Validation:** التحقق من إمكانية إعادة التشغيل.
9. **AI Validation:** التحقق من عدم وجود هلوسة أو اختراع.
10. **Code Generation:** توليد الكود (إذا طُلب).
11. **Code Validation:** التحقق من الكود المولد (Generated Code Verification Pipeline).
12. **Certification:** إصدار شهادات الاعتماد (Architecture, Documentation, Replay, Security, AI).
