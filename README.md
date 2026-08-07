# نظام الذكاء الاصطناعي لمركز الاتصال - دليل التشغيل
# Call Center AI System - Deployment Guide

## نظرة عامة (Overview)

هذا النظام عبارة عن وكيل ذكي لمركز اتصال يعمل بالكامل باللغة العربية، مصمم للعمل مع Gemini CLI. يمكنه التعامل مع المكالمات من البداية إلى النهاية بشكل مستقل، بما في ذلك:

- الترحيب بالعملاء وجمع معلوماتهم
- تحديد نوع الاستفسار والتفرع حسب الحاجة
- التعامل مع الشكاوى والاستفسارات والطلبات
- التصعيد عند الضرورة
- توليد ملخصات JSON للمكالمات

---

## 📁 ملفات النظام (System Files)

1. **call_center_system_prompt.md** - الموجه النظامي الرئيسي (التعليمات والقواعد)
2. **conversation_flow.yaml** - شجرة المحادثة الكاملة مع التفرعات
3. **README.md** - هذا الملف (دليل التشغيل)

---

## 🚀 طريقة التشغيل (Deployment Steps)

### الخطوة 1: التثبيت

تأكد من تثبيت Gemini CLI:

```bash
# إذا لم تكن قد ثبت Gemini CLI بعد
pip install google-generativeai
# أو
npm install -g @google/generative-ai
```

### الخطوة 2: إعداد المفتاح (API Key Setup)

```bash
export GEMINI_API_KEY="your-api-key-here"
```

### الخطوة 3: تشغيل النظام

#### طريقة التشغيل التفاعلية (Interactive Mode)

```bash
gemini chat \
  --model gemini-2.0-flash-exp \
  --system "$(cat call_center_system_prompt.md)" \
  --stream
```

أو بطريقة أخرى:

```bash
# إنشاء ملف config مؤقت
cat call_center_system_prompt.md > /tmp/system_prompt.txt

# تشغيل الوكيل
gemini -p /tmp/system_prompt.txt chat --model gemini-2.0-flash-exp
```

#### للتشغيل مع ملف محادثة محفوظ:

```bash
gemini chat \
  --model gemini-2.0-flash-exp \
  --system "$(cat call_center_system_prompt.md)" \
  --history conversation_history.json \
  --stream
```

---

## 🧪 اختبار النظام (Testing)

### سيناريو اختبار 1: استفسار عن طلب

```
المستخدم: السلام عليكم
الوكيل: [سيرحب ويطلب الاسم]
المستخدم: أحمد محمد
الوكيل: [سيطلب رقم الهاتف]
المستخدم: 0501234567
الوكيل: [سيطلب البريد الإلكتروني]
المستخدم: ahmed@example.com
الوكيل: [سيسأل عن نوع الاستفسار]
المستخدم: أريد الاستفسار عن طلبي
الوكيل: [سيطلب رقم الطلب]
المستخدم: ORD123456
```

### سيناريو اختبار 2: شكوى

```
المستخدم: السلام عليكم، لدي شكوى
الوكيل: [سيرحب ويطلب التفاصيل]
المستخدم: فاطمة علي
[... جمع معلومات الاتصال]
المستخدم: الطلب وصل متأخر وتالف
الوكيل: [سيعتذر ويعرض حلول]
```

### سيناريو اختبار 3: استفسار عام

```
المستخدم: مرحباً، ما هي أوقات التوصيل؟
الوكيل: [سيجمع المعلومات الأساسية ويجيب]
```

---

## 📊 فهم تدفق المحادثة (Understanding the Flow)

النظام يتبع هيكل حالات (State Machine):

```
GREETING → IDENTIFY_CALLER → GET_CONTACT_INFO → GET_EMAIL 
    → IDENTIFY_ISSUE_TYPE → [فرع حسب النوع]
    
الفروع المتاحة:
├── GET_ORDER_ID → CHECK_ORDER_STATUS
├── HANDLE_COMPLAINT → OFFER_COMPLAINT_SOLUTION
├── GENERAL_INQUIRY → PROVIDE_INFORMATION
├── NEW_ORDER → ORDER_DETAILS
└── OTHER_INQUIRY → HANDLE_OTHER

النهاية:
→ ASK_SATISFACTION → ADDITIONAL_HELP → SUMMARY_AND_CLOSE → CLOSING
```

---

## ⚙️ التخصيص (Customization)

### تعديل الرسائل

افتح ملف `conversation_flow.yaml` وعدل حقل `agent_message` في أي حالة:

```yaml
GREETING:
  agent_message: "رسالتك المخصصة هنا"
```

### إضافة حالة جديدة

```yaml
STATE_NAME:
  agent_message: "الرسالة"
  wait_for: نوع_الرد
  next_state: الحالة_التالية
  branches:
    branch_name:
      triggers: ["كلمة1", "كلمة2"]
      next_state: حالة_الفرع
```

### تعديل شروط التصعيد

في ملف `call_center_system_prompt.md`، ابحث عن قسم "شروط التصعيد" وعدل:

```markdown
### 5. شروط التصعيد
قم بتحويل المكالمة للمشرف في الحالات التالية:
- [أضف شروطك هنا]
```

---

## 🔍 التحقق من الصحة (Validation)

### التحقق من صحة YAML:

```bash
python3 -c "import yaml; yaml.safe_load(open('conversation_flow.yaml'))"
```

إذا لم يكن هناك خطأ، الملف صحيح.

### التحقق من المتغيرات:

المتغيرات المستخدمة في النظام:
- `{{customer_name}}` - اسم العميل
- `{{phone}}` - رقم الهاتف
- `{{email}}` - البريد الإلكتروني
- `{{order_id}}` - رقم الطلب
- `{{reference_number}}` - الرقم المرجعي
- `{{timestamp}}` - الوقت الحالي
- `{{issue_summary}}` - ملخص المشكلة
- `{{resolution}}` - الحل المقدم

---

## 📝 ملخص المكالمة JSON (Call Summary)

في نهاية كل محادثة، سيتم توليد JSON بهذا الشكل:

```json
{
  "call_id": "CALL_1723456789",
  "customer_name": "أحمد محمد",
  "customer_phone": "0501234567",
  "customer_email": "ahmed@example.com",
  "order_id": "ORD123456",
  "call_type": "inquiry",
  "issue_summary": "استفسار عن حالة الطلب",
  "resolution": "تم توضيح حالة الطلب والموعد المتوقع للتسليم",
  "escalated": false,
  "follow_up_required": false,
  "follow_up_date": null,
  "customer_satisfaction": "satisfied",
  "call_duration_seconds": 180,
  "notes": "عميل راضٍ عن الخدمة"
}
```

---

## 🛠️ استكشاف الأخطاء (Troubleshooting)

### المشكلة: الوكيل لا يتبع التدفق

**الحل**: تأكد من تحميل الموجه النظامي بشكل صحيح:
```bash
cat call_center_system_prompt.md
# يجب أن ترى محتوى الملف كاملاً
```

### المشكلة: اللغة العربية لا تظهر بشكل صحيح

**الحل**: تأكد من أن Terminal يدعم UTF-8:
```bash
export LANG=en_US.UTF-8
export LC_ALL=en_US.UTF-8
```

### المشكلة: الوكيل لا يتذكر المعلومات

**الحل**: استخدم خيار `--history` لحفظ سياق المحادثة:
```bash
gemini chat --history session.json --system "$(cat call_center_system_prompt.md)"
```

### المشكلة: لا يتم توليد JSON في النهاية

**الحل**: ذكّر الوكيل صراحة:
```
المستخدم: شكراً، انتهينا. من فضلك قدم ملخص JSON
```

---

## 📌 ملاحظات مهمة (Important Notes)

1. **الموديل الموصى به**: `gemini-2.0-flash-exp` أو `gemini-1.5-pro`
2. **الحد الأقصى لمدة المكالمة**: 15 دقيقة (قابل للتعديل)
3. **اللغة**: النظام مصمم للعمل بالعربية الفصحى الحديثة
4. **التصعيد**: يتم تلقائياً عند فشل المحاولات أو طلب العميل
5. **الخصوصية**: لا تخترع معلومات، اطلبها دائماً من العميل

---

## 🔐 الأمان (Security)

- **لا تخزن معلومات بطاقات الائتمان** في ملخص JSON
- **استخدم HTTPS** لجميع الاتصالات
- **قم بتشفير** سجلات المكالمات
- **امتثل لقوانين حماية البيانات** (GDPR، PDPL، إلخ)

---

## 📚 مصادر إضافية (Additional Resources)

- [Gemini API Documentation](https://ai.google.dev/docs)
- [YAML Syntax Guide](https://yaml.org/spec/)
- [Arabic NLP Best Practices](https://github.com/topics/arabic-nlp)

---

## 🤝 الدعم (Support)

لأي استفسارات أو مشاكل، يرجى:
1. التحقق من أن جميع الملفات موجودة
2. التأكد من صحة YAML
3. قراءة رسائل الخطأ بعناية
4. مراجعة ملف السجل (إن وجد)

---

**تاريخ الإصدار**: 2026-08-07  
**الإصدار**: 1.0.0  
**الترخيص**: MIT  
**اللغة**: العربية (Arabic)

---

## نموذج أمر بسيط للتشغيل الفوري

```bash
# الطريقة الأسهل - نسخ ولصق
gemini chat --model gemini-2.0-flash-exp --system "$(cat call_center_system_prompt.md)"
```

**الآن النظام جاهز للاختبار!** 🚀
