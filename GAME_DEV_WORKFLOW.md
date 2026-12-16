# GAME_DEV_WORKFLOW — سير العمل الإلزامي لكل لعبة (مشتق من قواعد v2)

## 0) قبل أي شيء — جرد المستودعات (قاعدة 7)
```bash
export GH_TOKEN=...        # توكن المستخدم (يحفظ خارج git)
python3 scripts/audit_repos.py            # يفحص كل مستودعات lya171280-cmd ويحفظ reports/REPO_AUDIT.md
```
الأصول المتاحة حالياً (تُحدَّث تلقائياً من الجرد):
| المستودع | ملاحظات من الجرد السابق |
|---|---|
| FAB_ASSETS_VAULT | ضخم (~19 GB) — أصول FAB |
| GODOT_UNIVERSAL_TOOLKIT | ضخم (~4.9 GB) — عدة أدوات/إضافات |
| 3d-character-library | ~900 MB — شخصيات 3D |
| godot-4.8-mirror | المحرك 4.8 + 3458 إضافة + فهارس |
| apk / game / neon-drive / open-city / starfall-protocol / void-runner / echoes-of-the-engine / dragon_slayer | مشاريع/أصول أخرى — تُفحص في كل جرد |

## 1) التخطيط (قواعد 14/15/16)
- اختر أفضل الإضافات من `index/plugins_index.json` (بحث: `reports/dashboard.html`) واستخدمها فعلياً (قاعدة 8).
- اختر أفضل منهج فني (شخصيات/بيئات/إضاءة/أنيميشن) لجودة AAA (قاعدة 9) بلا Low-Poly/كرتوني (قاعدة 10).
- لا قيود على العدد/الحجم (14).

## 2) التنفيذ
- مشروع Godot 4.8 (`project.godot` → config_version=5, features=("4.8","GL Compatibility" أو Forward+)).
- Blender: نمذجة/ريجينغ/أنيميشن → تصدير `.glb` → استيراد Godot (قاعدة 3).
- الأصول من المستودعات أولاً (قاعدة 4) ثم إنترنت (قاعدة 6).

## 3) الاختبارات (قاعدة 11) — Checklist إجبارية
- [ ] الحركة والتحكم (كيبورد + لمس للهاتف)
- [ ] الأنيميشن (AnimationTree/blend، لا انزلاق)
- [ ] الكاميرا (سلسة، تصادم)
- [ ] الاصطدامات والفيزياء
- [ ] الذكاء الاصطناعي (NavigationAgent3D/2D)
- [ ] الأداء (FPS، ذاكرة، Godot debugger profiler)
- [ ] بناء APK + `unzip -l game.apk` + التحقق من التوقيع/التثبيت على جهاز/محاكي إن أمكن
- [ ] تشغيل اللعبة headless للتأكد من عدم وجود أخطاء سكربتات

## 4) الإغلاق — إلزامي بعد كل مهمة
```bash
bash scripts/checkpoint.sh "TASK-<n>: <وصف قصير>"        # commit + tag + push GitHub
```
+ تقرير MD من `templates/REPORT_TEMPLATE.md` → `reports/TASK_<n>_<name>.md`
+ نسخة احتياطية إلى Google Drive (مجلد `GodotGameDev_Backups/`) عبر موصّل Google Drive + تحقق sha256.
+ NEVER استبدال نسخة قديمة — كل نسخة باسم يحمل الطابع الزمني (قاعدة 13).
