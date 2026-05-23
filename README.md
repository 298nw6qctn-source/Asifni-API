# إسعفني API - ASP.NET Core 8

واجهة برمجية كاملة لمشروع "إسعفني" - تطبيق ذكي لدعم خدمات الطوارئ والإسعافات الأولية.

---

## متطلبات التشغيل

- .NET 8 SDK
- SQL Server Express (أو أي إصدار)
- Visual Studio 2022 أو VS Code

---

## خطوات التشغيل

### 1. إعداد قاعدة البيانات
شغّل ملف SQL المرفق في مشروع التخرج لإنشاء قاعدة البيانات `Esafni_DB`.

### 2. تعديل Connection String
افتح `appsettings.json` وعدّل السطر:
```json
"DefaultConnection": "Server=.\\SQLEXPRESS;Database=Esafni_DB;Trusted_Connection=True;TrustServerCertificate=True;"
```
غيّر `SQLEXPRESS` حسب اسم instance قاعدة البيانات لديك.

### 3. تشغيل المشروع
```bash
dotnet restore
dotnet run
```

افتح المتصفح على: `http://localhost:5000`

---

## الـ Endpoints المتاحة

### 🔐 Auth
| Method | URL | الوصف |
|--------|-----|--------|
| POST | `/api/auth/login` | تسجيل الدخول (role: user/paramedic/hospital/admin) |

### 👤 Users
| Method | URL | الوصف |
|--------|-----|--------|
| POST | `/api/users/register` | تسجيل مستخدم جديد |
| GET | `/api/users/{id}` | بيانات مستخدم |
| GET | `/api/users/{id}/medical-profile` | الملف الطبي الكامل |
| PUT | `/api/users/{id}` | تحديث البيانات |
| GET | `/api/users` | جميع المستخدمين (admin) |
| DELETE | `/api/users/{id}` | حذف مستخدم (admin) |

### 🏥 Hospitals
| Method | URL | الوصف |
|--------|-----|--------|
| POST | `/api/hospitals` | إضافة مستشفى (admin) |
| GET | `/api/hospitals` | جميع المستشفيات |
| GET | `/api/hospitals/{id}` | مستشفى بالمعرف |
| DELETE | `/api/hospitals/{id}` | حذف مستشفى (admin) |

### 🚑 Paramedics
| Method | URL | الوصف |
|--------|-----|--------|
| POST | `/api/paramedics` | إضافة مسعف (hospital/admin) |
| GET | `/api/paramedics/{id}` | مسعف بالمعرف |
| GET | `/api/paramedics/hospital/{hospitalId}` | مسعفو مستشفى |
| GET | `/api/paramedics` | جميع المسعفين (admin) |
| DELETE | `/api/paramedics/{id}` | حذف مسعف |

### 🆘 Emergency Cases
| Method | URL | الوصف |
|--------|-----|--------|
| POST | `/api/emergencycases` | إرسال بلاغ طارئ |
| GET | `/api/emergencycases/{id}` | بلاغ بالمعرف |
| GET | `/api/emergencycases/user/{userId}` | بلاغات مستخدم |
| GET | `/api/emergencycases?status=جديد` | جميع البلاغات مع فلتر |
| PATCH | `/api/emergencycases/{id}/status` | تحديث حالة البلاغ |
| GET | `/api/emergencycases/hospital/{hospitalId}` | بلاغات مستشفى |

### 📋 Assignments
| Method | URL | الوصف |
|--------|-----|--------|
| POST | `/api/assignments` | إسناد مسعف لحالة |
| GET | `/api/assignments/case/{caseId}` | تكليفات حالة |
| GET | `/api/assignments/paramedic/{paraId}` | تكليفات مسعف |

### 💬 Chat
| Method | URL | الوصف |
|--------|-----|--------|
| POST | `/api/chat` | إرسال رسالة |
| GET | `/api/chat/case/{caseId}` | رسائل حالة |

### 🩹 Aid First
| Method | URL | الوصف |
|--------|-----|--------|
| GET | `/api/aidfirst` | جميع تعليمات الإسعاف |
| GET | `/api/aidfirst/search?keyword=نزيف` | بحث بالنوع |
| GET | `/api/aidfirst/{id}` | تعليمة بالمعرف |
| POST | `/api/aidfirst` | إضافة تعليمة (admin) |
| PUT | `/api/aidfirst/{id}` | تحديث تعليمة (admin) |
| DELETE | `/api/aidfirst/{id}` | حذف تعليمة (admin) |

### 🏠 Dependents / Diseases / Shifts
- `POST /api/dependents` - إضافة تابع
- `GET /api/dependents/user/{userId}` - توابع مستخدم
- `GET /api/diseases` - قائمة الأمراض
- `POST /api/diseases/user` - ربط مرض بمستخدم
- `POST /api/shifts` - إضافة نوبة عمل

### 📊 Admin Dashboard
- `GET /api/admin/dashboard` - إحصائيات النظام

---

## الأدوار والصلاحيات

| الدور | الصلاحيات |
|-------|-----------|
| `user` | إرسال بلاغ، تحديث ملف طبي، دردشة |
| `paramedic` | استقبال بلاغات، تحديث حالة، إضافة إجراءات |
| `hospital` | إسناد مسعفين، عرض البلاغات، إدارة المسعفين |
| `admin` | إدارة كاملة للنظام |

---

## هيكل المشروع

```
EsafniAPI/
├── Controllers/
│   ├── AuthController.cs
│   ├── UsersController.cs
│   ├── HospitalsController.cs
│   ├── ParamedicsController.cs
│   ├── EmergencyCasesController.cs
│   ├── AssignmentsController.cs
│   └── OtherControllers.cs  (Chat, AidFirst, Dependents, Diseases, Shifts, Admin)
├── Data/
│   └── AppDbContext.cs
├── DTOs/
│   └── DTOs.cs
├── Helpers/
│   └── JwtHelper.cs
├── Models/
│   └── Models.cs
├── Program.cs
├── appsettings.json
└── EsafniAPI.csproj
```
