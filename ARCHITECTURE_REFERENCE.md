# DRAGON – System Architecture Overview

**المنتج الأساسي:** `index.html` — خريطة معمارية تفاعلية مستقلة تعمل محليًا في المتصفح بدون أي اتصال بالإنترنت أو مكتبات خارجية.

هذا الملف مرجع تفصيلي إضافي فقط. كل مرحلة وكل ملف وكل علاقة في الخريطة استُخرجت من ملفات المشروع الفعلية في `/home/antarrr/opencode_project`، ولم يُعدّل أي كود من كود DRAGON الأصلي.

---

## 1. محتويات المجلد

| الملف | الغرض |
|---|---|
| `index.html` | الواجهة التفاعلية الرئيسية (الخريطة + Presentation Mode + مفتاح الألوان + دورة العمل + التصدير + خط Cairo مدمج). |
| `dragon_architecture_map.svg` | تصدير متجهي للخريطة، مناسب للإدراج في PowerPoint وحجمه قابل للتكبير بلا فقدان جودة. |
| `dragon_architecture_map.png` | تصدير صورة بدقة 6284×2300 بكسل. |
| `dragon_architecture_map.pdf` | تصدير PDF بمقاس A3 أفقي. |
| `ARCHITECTURE_REFERENCE.md` | هذا الملف، مرجع تفصيلي بالأدلة من الكود. |
| `preview_*.png` | لقطات من اختبار الواجهة محليًا (تفاصيل ملف، عرض كامل، وضع العرض). |

---

## 2. طريقة الاستخدام

1. افتح `index.html` بالنقر المزدوج أو من المتصفح عبر `file://`.
2. **الخريطة:** اسحب للتحريك، استخدم عجلة الفأرة أو الأزرار `+ / −` للتكبير والتصغير، واضغط `عرض كامل` للعودة.
3. **المراحل:** الضغط على أي مرحلة يركّز الخريطة عليها ويعرض شرحها؛ زر `↩ العرض الكامل` يعيد الخريطة كاملة.
4. **الملفات:** الضغط على أي بطاقة يعرض: الوظيفة، الدور، المرحلة، والملفات التي يتواصل معها. الأسهم المتقطعة المضاءة تُظهر مسار التواصل.
5. **العلاقات:** زر `العلاقات` يُظهر كل أسهم الاستدعاء بين الملفات.
6. **Presentation Mode:** يبدأ من الزر العلوي، ويشمل شرح المرحلة، قائمة ملفاتها، تنقل `السابق/التالي` أو المفاتيح `← / →`، وزر `الخريطة كاملة` لعرض المنظومة كلها على شاشة واحدة.
7. **التصدير:** زر `تصدير` يوفر SVG وPNG وPDF. صيغة SVG هي الأنسب لـ PowerPoint لأنها متجهة وقابلة للتكبير.
8. **مفتاح الألوان:** أربع فئات مميزة: المكونات الأساسية، أدوات التكامل الخارجية، محركات التنفيذ، التحقق والتقارير. البطاقات القديمة أو غير المستخدمة تحمل وسم `غير مستخدم` وحدودًا متقطعة.
9. **دورة العمل:** زر `دورة العمل` يفتح مثالًا كاملًا: إدخال URL مختبر PortSwigger ← اختيار Playbook ← التخطيط والتنفيذ ← التحقق الرسمي ← التقرير والإشعار.

---

## 3. البنية العامة المستخرجة من الكود

المنظومة لها مساران حقيقيان للدخول:

- **مسار مختبرات PortSwigger الموجّه بالخطة:** `dragon.py lab solve` → `auto_exploit_dispatcher.dispatch()` → `portswigger_playbook.plan_execution()` → `playbook_adapters.execute_plan()` → `autonomous_lab_engine` → محوّلات HTTP/المتصفح → `lab_verification` → `lab_solve_result.json`.
  - الأدلة: `dragon.py:247-279`، `auto_exploit_dispatcher.py:436-642`، `playbook_adapters.py:80-226`، `autonomous_lab_engine.py:744-907`.
- **مسار خط الأنابيب العام:** `main_pipeline.py` → مصفوفة فحص واسعة عبر `run_script()` → مرحلة هجوم عبر المُوزّع → `intel_correlator` → `db_tracker` → `report_builder` → إشعارات.
  - الأدلة: `main_pipeline.py:948-1184`.
- يوجد كذلك `main_pipelin` (بدون امتداد) كنسخة تفاعلية قديمة ما زالت موجودة وتستدعي سكربتات ثابتة (`main_pipelin:45-145`).

---

## 4. المراحل العشر في الخريطة

| # | المرحلة | أهم الملفات | دليل من الكود |
|---|---|---|---|
| 01 | User Input & CLI | `dragon.py`, `main_pipeline.py`, `main_pipelin` (قديم), `pipeline_runtime.py` (غير مستخدم) | `dragon.py:60-121`; `main_pipeline.py:160-267`; `main_pipelin:45-145`; لا يوجد import لـ `pipeline_runtime.py` |
| 02 | Target Validation & Scope Control | `lab_scope.py`, `authorization.py`, `runtime_context.py`, `secret_redaction.py` | `lab_scope.py:15-116`; `authorization.py:5-67`; `runtime_context.py:23-255` |
| 03 | Recon & Scan Matrix | `api_intel_bridge.py`, `nuclei_bridge.py`, `ffuf_bridge.py`, `sqlmap_bridge.py`, `wp_cve_scanner.py`, `deep_audit_runner.py` | `main_pipeline.py:980-1067`, `418-476` |
| 04 | Intelligence & Playbook Selection | `portswigger_kb_lookup.py`, `portswigger_playbook.py`, `portswigger_catalog.json`, `portswigger_guidance.json` | `portswigger_kb_lookup.py:323-481`; `portswigger_playbook.py:477-1001`; `knowledge_base/portswigger_catalog.json:1-5` |
| 05 | Analysis & AI Decision Engine | `ai_decision_policy.py`, `opencode_bridge_runner.py`, `ai_logic_auditor.py` | `ai_decision_policy.py:124-237`; `opencode_bridge_runner.py:966-982`; `main_pipeline.py:632-735` |
| 06 | Planning & Orchestration | `auto_exploit_dispatcher.py`, `lab_actions.py`, `playbook_adapters.py` | `auto_exploit_dispatcher.py:436-716`; `lab_actions.py:16-196`; `playbook_adapters.py:80-226` |
| 07 | Execution Layer | `autonomous_lab_engine.py`, `universal_offensive_engine.py`, `portswigger_csrf_solver.py`, `auth_session_injector.py` | `autonomous_lab_engine.py:744-907`; `universal_offensive_engine.py:347-557`; `portswigger_csrf_solver.py:380-588` |
| 08 | Browser & HTTP Interaction | `dragon_browser_adapter.py`, `lab_http_adapter.py` | `dragon_browser_adapter.py:97-348`; `lab_http_adapter.py:56-141` |
| 09 | Verification Engine | `lab_verification.py`, `poc_verifier.py`, `attack_chain_engine.py`, `flag_extractor.py` | `lab_verification.py:18-289`; `poc_verifier.py:8-42`; `attack_chain_engine.py:5-17` |
| 10 | Reporting & Results | `report_builder.py`, `intel_correlator.py`, `universal_extractor.py`, `db_tracker.py`, `web_dashboard.py`, `telegram_bridge.py`, `whatsapp_bridge.py` | `report_builder.py:1227-1369`; `intel_correlator.py:662-692`; `db_tracker.py:228-321` |

> الإعدادات الافتراضية لقاعدة البيانات: `pentest_labs.db` (`db_tracker.py:13-19`). لوحة الحالة تعمل على `127.0.0.1:8081` افتراضيًا (`web_dashboard.py:9-11`).

---

## 5. الملفات ووظائفها المبسطة

| الملف | المرحلة | الوظيفة المبسطة | دليل |
|---|---|---|---|
| `dragon.py` | 01 | واجهة أوامر `lab solve`؛ تتحقق من النطاق وتستدعي المُوزّع وتكتب `lab_solve_result.json`. | `dragon.py:247-279,336-338` |
| `main_pipeline.py` | 01 | منسّق خط الأنابيب الكامل: وسائط، مجلد تشغيل، فحص، هجوم، ربط، تقرير، إشعارات. | `main_pipeline.py:857-1184` |
| `main_pipelin` | 01 | نسخة قديمة تفاعلية بسلسلة سكربتات ثابتة (مُوسومة «غير مستخدم»). | `main_pipelin:45-145` |
| `pipeline_runtime.py` | 01 | ملف موجود لكنه غير مستخدم؛ لا استدعاء له في الوحدات النشطة (مُوسوم «غير مستخدم»). | لا يوجد import في `main_pipeline.py`أو أي وحدة نشطة |
| `lab_scope.py` | 02 | يسمح فقط بـ HTTPS ونطاقات `web-security-academy.net` و `exploit-server.net`، ويرفض العناوين الخاصة. | `lab_scope.py:15-75` |
| `authorization.py` | 02 | يقرأ أعلام السماح بالتنفيذ الفعّال كبوابة قبل الإجراءات الهجومية. | `authorization.py:5-23` |
| `runtime_context.py` | 02 | يعيد ربط مسارات الخطة القديمة بأصل المختبر الحالي ويرفض الروابط غير الآمنة. | `runtime_context.py:55-107,230-255` |
| `secret_redaction.py` | 02 | يخفي التوكنات والكوكيز قبل الطباعة أو الحفظ. | `secret_redaction.py:8-40` |
| `api_intel_bridge.py` | 03 | يجمع معلومات واجهات API ضمن الهدف. | `main_pipeline.py:997-1001` |
| `nuclei_bridge.py` | 03 | يشغّل Nuclei وينتج `nuclei_results.json`. | `main_pipeline.py:1027` |
| `ffuf_bridge.py` | 03 | يخمن المسارات والمعاملات وينتج `ffuf_results.json`. | `main_pipeline.py:1029` |
| `sqlmap_bridge.py` | 03 | جسر فحص حقن SQL في المسار العام. | `main_pipeline.py:1045` |
| `wp_cve_scanner.py` | 03 | فحص ثغرات WordPress وينتج `wp_cve_results.json`. | `main_pipeline.py:983` |
| `deep_audit_runner.py` | 03 | تشغيل التدقيق العميق للملفات والكود. | `main_pipeline.py:1067` |
| `portswigger_kb_lookup.py` | 04 | يبني فهرسًا من 226 مقالة ويقيّم تطابقها مع وصف المختبر. | `portswigger_kb_lookup.py:237-297,323-441` |
| `portswigger_playbook.py` | 04 | يصنّف الثغرة، يختار المحرك، يكتشف المتطلبات ويبني `plan_execution`. | `portswigger_playbook.py:133-196,787-1001` |
| `portswigger_catalog.json` | 04 | فهرس بيانات: 25 فئة و226 مختبرًا ومسار مقالة لكل واحد. | `knowledge_base/portswigger_catalog.json:1-5` |
| `portswigger_guidance.json` | 04 | مخرج مرحلي يحمل المراجع وخطط اللعب المختارة. | `main_pipeline.py:815-854` |
| `ai_decision_policy.py` | 05 | يتحقق من قرار AI.schema والأدلة والصلاحيات ويسجّل النتيجة. | `ai_decision_policy.py:124-237` |
| `opencode_bridge_runner.py` | 05 | يشغّل مرحلة الاستدلال ويكتب `opencode_analysis.json` و `opencode_decision.json`. | `opencode_bridge_runner.py:966-982` |
| `ai_logic_auditor.py` | 05 | ملاحظات المنطق التجاري في `ai_logic_audit_results.json`. | `ai_logic_auditor.py:6-29` |
| `auto_exploit_dispatcher.py` | 06 | قلب التنفيذ: يختار بين مسار الخطة والمحرك العام، ثم ينفّذ ويتحقق ويكتب المخرجات. | `auto_exploit_dispatcher.py:486-716` |
| `lab_actions.py` | 06 | مصرف 15 إجراء مسموحًا، يرفض shell/python، ويرسم إعادة تخطيط محدودة. | `lab_actions.py:16-196,758-815` |
| `playbook_adapters.py` | 06 | يحوّل الخطة إلى محركات، يتحقق من الحالة الرسمية ويكتب ملفات التنفيذ. | `playbook_adapters.py:80-226,355-489` |
| `autonomous_lab_engine.py` | 07 | ينفّذ الإجراءات خطوة بخطوة مع دليل لكل خطوة وإعادة تخطيط عند الفشل. | `autonomous_lab_engine.py:744-907` |
| `universal_offensive_engine.py` | 07 | مصفوفة `sqli/xss/lfi/cmdi` والمسار البديل عند غياب خطة. | `universal_offensive_engine.py:347-557` |
| `portswigger_csrf_solver.py` | 07 | يبني PoC ويخزّنه على exploit server ويسلّمه ويقرأ حالة المختبر. | `portswigger_csrf_solver.py:158-265,380-588` |
| `auth_session_injector.py` | 07 | يحمّل الكوكيز وينشئ جلسة موثّقة. | `auth_session_injector.py:100-157` |
| `dragon_browser_adapter.py` | 08 | متصفح Playwright مقصود بالنطاق: تنقل، DOM، نماذج، لقطات، منع طلبات خارج النطاق. | `dragon_browser_adapter.py:97-348` |
| `lab_http_adapter.py` | 08 | جلسة requests مقصودة بالنطاق مع TLS وإعادة توجيه آمنة و `http_last.json`. | `lab_http_adapter.py:56-141` |
| `lab_verification.py` | 09 | يوحّد الحالات؛ `lab_solved` فقط بعلامة النجاح الرسمية. | `lab_verification.py:18-223,238-289` |
| `poc_verifier.py` | 09 | فحص رؤوس الأمان وحيوية النقطة في المسار العام. | `poc_verifier.py:8-42` |
| `attack_chain_engine.py` | 09 | ينتج سلاسل النتائج في `attack_chains_results.json`. | `attack_chain_engine.py:5-17` |
| `flag_extractor.py` | 09 | `extract_flag_details` و `is_solved` للتعرف على علامات النجاح. | `auto_exploit_dispatcher.py:22,198` |
| `report_builder.py` | 10 | يبني `pentest_report.md` من الفحص والربط والمعرفة وقرارات AI. | `report_builder.py:1227-1369` |
| `intel_correlator.py` | 10 | يوحّد الأصول والنتائج ويكتب `correlated_findings.json` وغيرها. | `intel_correlator.py:662-692` |
| `universal_extractor.py` | 10 | يستخرج الأدلة والأعلام داخل `loot_extracted`. | `universal_extractor.py:15-35,769-802` |
| `db_tracker.py` | 10 | جداول `labs/runs/findings` في SQLite و `ingest_run`. | `db_tracker.py:37-93,228-321` |
| `web_dashboard.py` | 10 | لوحة حالة محلية يشغّلها خط الأنابيب كخفي. | `web_dashboard.py:62-91` |
| `telegram_bridge.py` | 10 | إرسال الخلاصة بعد التقرير. | `main_pipeline.py:785-794` |
| `whatsapp_bridge.py` | 10 | إرسال الخلاصة عند التفعيل. | `main_pipeline.py:763-776` |

---

## 6. سلاسل الاتصال الرئيسية

1. **سلسلة المختبر الموجّهة بالخطة (الأهم للعرض):**
   `dragon.py` → `lab_scope.py` → `auto_exploit_dispatcher.py` → `portswigger_kb_lookup.py` → `portswigger_playbook.py` → `runtime_context.py` → `lab_actions.py` → `playbook_adapters.py` → `autonomous_lab_engine.py` → (`dragon_browser_adapter.py` | `lab_http_adapter.py` | `portswigger_csrf_solver.py` | `universal_offensive_engine.py`) → `lab_verification.py` → `report_builder.py`.

2. **سلسلة خط الأنابيب العام:**
   `main_pipeline.py` → سكربتات الفحص → `auto_exploit_dispatcher.py` → `intel_correlator.py` → `db_tracker.py` → `opencode_bridge_runner.py` → `ai_decision_policy.py` → `report_builder.py` → قنوات الإشعار.

3. **قاعدة النطاق:** `lab_scope.py` تستدعى من `dragon.py` و `autonomous_lab_engine.py` و `lab_actions.py` و `dragon_browser_adapter.py` و `lab_http_adapter.py` و `portswigger_csrf_solver.py` (`lab_scope.py:93-116`).

4. **قاعدة التحقق:** `lab_verification.py` تعتمد على `portswigger_csrf_solver.lab_state()` كمصدر للحالة، ولا تعتبر أي أثر آخر نجاحًا رسميًا (`lab_verification.py:244-289`).

الخريطة تعرض **87 علاقة** بين الملفات كأسهم متقطعة عند تحديد ملف، إضافة إلى أسهم التدفق بين المراحل العشر.

---

## 7. حقوق التحقق والدقة

- لم يُفتح أي ملف Python للتعديل؛ كل المعلومات قراءة فقط.
- لم تُعرض مكونات غير موجودة: كل بطاقة تقابل ملفًا أو بيانات حقيقية على القرص.
- الملفات التي تظهر في مرحلة الفحص هي سكربتات يتم استدعاؤها فعليًا عبر `run_script()` في `main_pipeline.py`، وليست مجرد أسماء موحية.
- `portswigger_catalog.json` يحتوي فعليًا على `categories_count: 25` و `labs_count: 226` (`knowledge_base/portswigger_catalog.json:3-5`).
- تظهر نسخة `main_pipelin` القديمة لأنها موجودة فعليًا وتعمل، مع وسم «غير مستخدم».
- `pipeline_runtime.py` مُضاف كبطاقة منفصلة وموسومة «غير مستخدم» لأن البحث لم يجد أي import أو استدعاء له في الوحدات النشطة؛ لم يُدعَ نشطًا.
- كل بطاقة مصنّفة في إحدى أربع فئات ملونة، والفئة ظاهرة داخل بطاقة التفاصيل وأسهم التدفق مفسّرة في مفتاح الألوان.
- خط Cairo مضمّن داخل `index.html` وداخل SVG المُصدَّر كـ base64، لذلك لا تحتاج الصفحة إلى إنترنت أو خط مثبت مسبقًا.

---

## 8. نتيجة الاختبار المحلي

تم فتح الواجهة في Chromium محليًا على مقاس 1920×1080 والتحقق من:

| الفحص | النتيجة |
|---|---|
| تحميل الصفحة بدون أخطاء JavaScript | ✅ لا توجد أخطاء console/page |
| عدد المراحل / البطاقات / العلاقات | 10 / 41 / 87 — مطابق للبيانات (بما فيها بطاقة `pipeline_runtime.py` غير المستخدمة) |
| ظهور كل البطاقات داخل مساحة الخريطة عند `عرض كامل` | 41 من 41 |
| تحديد ملف وعرض الوظيفة والدور والعلاقات | ✅ 6 علاقات مضاءة لـ `dragon.py` |
| التركيز على مرحلة + زر العرض الكامل | ✅ |
| Presentation Mode والتنقل والخريطة الكاملة والخروج | ✅ |
| صحة SVG المُصدَّر (DOMParser) وعدم خروج النصوص عن الحدود | ✅ |
| توليد SVG و PNG (6284×2300) و PDF (A3) | ✅ |
| قياس تجاوز النصوص داخل البطاقات | لا يوجد |
| اتجاه Page وHTML واسم الملفات الإنجليزية معزول `unicode-bidi:isolate` | ✅ `htmlDir=rtl` و `isolatedEnglish=true` |
| تحميل خط Cairo محليًا وعدم وجود LINEAR/تقطيع | ✅ `cairoLoaded=true` و `textOverflow=[]` |
| مفتاح الألوان (4 فئات) + وسما «غير مستخدم» (2) + نافذة دورة العمل (5 خطوات) | ✅ |
| تداخل عناصر البطاقات أو المراحل | لا يوجد |

---

## 9. ملاحظات علمية مفيدة أثناء الشرح

- **`pipeline_runtime.py` موجود لكنه غير موصول** بـ `main_pipeline.py`؛ خط الأنابيب يستخدم `run_script()` الخاص به (`main_pipeline.py:418-476`). لذلك يظهر الآن كبطاقة موسومة «غير مستخدم» لا كمرحلة نشطة.
- **`runtime_context.py` آلية أمان مهمة**: تمنع استخدام عنوان مختبر قديم من قائمة معرفة محفوظة داخل جلسة جديدة (`runtime_context.py:55-107`).
- **النجاح الرسمي ليس تنفيذ payload**: هناك حالات وسيطة مثل `payload_executed` و `exploit_delivered` لا ترقى إلى `lab_solved` (`lab_verification.py:20-46`).
- **المعرفة محلية بالكامل**؛ لا يوجد اعتماد على خدمة خارجية لاختيار خطة اللعب (`portswigger_kb_lookup.py:12-13`).

---

---

## 10. تحسينات النسخة النهائية

- RTL كامل للواجهة العربية مع بقاء أسماء الملفات والدوال والمسارات بالإنجليزية داخل `<bdi dir="ltr">` أو `unicode-bidi:isolate`.
- خط Cairo مضمّن محليًا (لا إنترنت، لا تبعية خارجية) ومطبّق على HTML وSVG المُصدَّر.
- بطاقات مراحل أكبر وأوضح للعرض الأكاديمي على شاشة كبيرة مع وصف إنجليزي ثابت تحتها.
- مفتاح ألوان رباعي للفئات + وسم «غير مستخدم» للملفات القديمة و«اختياري» للإشعارات المشروطة.
- أسهم التدفق مفسّرة صراحة: انتقال المراحل ←، تدفق تحكّم/بيانات ←، واستدعاء بين الملفات ⇢.
- نافذة «دورة العمل» بمثال كامل كامل يبدأ من `dragon.py lab solve --url ...` وينتهي بـ `pentest_report.md` والتحقق الرسمي.
- إعادة فحص Chromium: صفر أخطاء JavaScript، 41/41 بطاقة ظاهرة، صفر تجاوز أو تداخل نصي، وصفر خروج لنصوص SVG عن الحدود.

---

*تم إنشاء هذه الواجهة والمرجع لأغراض العرض الأكاديمي لمنظومة DRAGON كما هي موجودة على القرص.*
