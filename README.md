#
# ==========================================
# 1. الأسرار والمفاتيح والبيانات الحساسة (حرج)
# ==========================================
.env
.env.*
!.env.example
*.pem
*.key
*.crt
*.csr
*.pfx
*.p12
*.jks
*.keystore
secrets.json
credentials.json
config.local.py
local_settings.py
*.secret

# أنفاق التوصيل وإعدادات الخوادم
.cloudflared/
cloudflared.log
*.tunnel.yml

# ==========================================
# 2. قواعد البيانات والسجلات (Logs & DBs)
# ==========================================
*.db
*.sqlite
*.sqlite3
*.db-journal
*.db-wal
*.db-shm
instance/
logs/
*.log
*.out
*.err
audit_*.json
siem_raw_*.csv

# ==========================================
# 3. مشاريع Python & Flask
# ==========================================
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
build/
develop-eggs/
dist/
downloads/
eggs/
.eggs/
lib/
lib64/
parts/
sdist/
var/
wheels/
*.egg-info/
.installed.cfg
*.egg

# البيئات الافتراضية
venv/
.venv/
env/
ENV/
env.bak/
venv.bak/

# أدوات الاختبار والتغطية
.pytest_cache/
.coverage
htmlcov/
.mypy_cache/
.ruff_cache/

# ==========================================
# 4. مشاريع الأندرويد وأدوات سطر الأوامر (CLI Build)
# ==========================================
*.apk
*.ap_
*.aab
*.dex
*.class
*.idsig
*.hprof
*.pro
captures/
unpacked_*/
decompiled_*/
smali/
smali_classes*/
original/
build_out/
gen/
bin/
out/
local.properties
.gradle/
.idea/
*.iml

# ==========================================
# 5. بيئة Termux و Linux والملفات المؤقتة
# ==========================================
.termux/
.cache/
.local/
*.swp
*.swo
*~
*.bak
*.tmp
nohup.out
.DS_Store
Thumbs.db
desktop.ini
*.tar.gz
*.zip
*.7z
*.rar
# ناصر عبد الله مطهر المعرشي (Nasser Almaarshi)
**مختص أمن سيبراني | مطور برمجيات (Python / Flask & Android CLI)**  
صنعاء، اليمن • [البريد الإلكتروني] • [LinkedIn] • [GitHub]

---

## نبذة مختصرة
مختص في الأمن السيبراني ومطور برمجيات أمتلك خبرة عملية تتجاوز **3 سنوات و11 شهراً** في تأمين الخوادم والشبكات، واكتشاف ومعالجة الثغرات الأمنية، وتحسين أنظمة المراقبة والاستجابة للحوادث (**SIEM**). أركز على بناء حلول وأدوات عملية خفيفة الوزن في بيئات **Linux / Termux**، وتطوير تطبيقات **Flask** وربطها بنماذج الأندرويد المبنية من سطر الأوامر.

> **ملاحظة أمنية (Disclaimer):** جميع المستودعات والأكواد والبيانات المنشورة في هذا البورتفوليو هي نماذج تعليمية، أو أدوات مفتوحة المصدر، أو محاكاة ببيانات وهمية (`mock/synthetic`). لا يحتوي أي مستودع على بيانات عملاء أو أنظمة إنتاجية أو مفاتيح حقيقية.

---

## أبرز الإنجازات في الأمن السيبراني
* **تأمين البنية التحتية:** المساهمة في تأمين أكثر من **50 خادماً ونظام شبكة** ضد هجمات الاختراق والبرمجيات الضارة.
* **إدارة الثغرات:** اكتشاف ومعالجة أكثر من **25 ثغرة أمنية حرجة** وتحسين ضوابط الحماية.
* **تحسين الاستجابة (SIEM):** خفض زمن الاستجابة للحوادث الأمنية بنسبة **40%** عبر تطبيع السجلات، وتطوير قواعد الارتباط، وتقليل ضوضاء التنبيهات.

---

## المشاريع المختارة (Featured Projects)

| المشروع | التقنيات | الوصف والرابط |
| :--- | :--- | :--- |
| **`flask-wallet-ui-mock`** | Python, Flask, SQLite, HTML | نموذج محاكاة لواجهة محفظة رقمية ببيانات وهمية بالكامل (`seed_mock.py`)، مع فصل واضح بين المسارات والقوالب وإعدادات الأمان الأساسية. |
| **`android-cli-pipeline`** | `aapt2`, `javac`/`kotlinc`, `d8`, `apksigner` | خط أنابيب مؤتمت (Bash/Shell) لبناء وتجميع وتوقيع تطبيقات أندرويد تجريبية من سطر الأوامر في بيئات خفيفة (Termux / Linux) دون الحاجة لـ Android Studio. |
| **`siem-log-simulator`** | Python, JSON, Security Labs | أداة لتوليد سجلات أمنية مصطنعة (محاولات دخول فاشلة، فحص منافذ، شذوذ طلبات) لاختبار قواعد الكشف وتحليل الأداء. |
| **`telegram-ops-bot`** | Python (`python-telegram-bot`), Flask | بوت تيليجرام تفاعلي مربوط بلوحة تحكم ويب محلية لإدارة المهام ومراقبة الحالة الأساسية. |

---

## المهارات والأدوات التقنية

* **الأمن السيبراني:** SIEM & Log Analysis، Incident Response، Vulnerability Assessment & Remediation، Hardening، APK Security Analysis.
* **التطوير والويب:** Python (Flask, `python-telegram-bot`), PHP, HTML, SQLite, Git.
* **أدوات بناء الأندرويد (CLI):** `aapt2`, `javac`, `kotlinc`, `d8`, `apksigner`.
* **الأنظمة والشبكات:** Linux (Ubuntu / Debian), Termux & Termux-X11, PRoot-Distro, QEMU, `cloudflared`.

---

## كيفية تشغيل المشاريع محلياً (مثال سريع)

```bash
# 1. استنساخ المستودع
git clone [https://github.com/](https://github.com/)<USERNAME>/<REPO_NAME>.git
cd <REPO_NAME>

# 2. إنشاء بيئة افتراضية وتثبيت المتطلبات
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# 3. نسخ ملف الإعدادات التجريبي وتوليد البيانات الوهمية
cp .env.example .env
python3 seed_mock.py

# 4. تشغيل التطبيق
python3 app.py
```bash
git status --ignored
git grep -n -E "(API_KEY|SECRET|PASSWORD|TOKEN|BEGIN PRIVATE KEY)" || echo "No obvious secrets found"
