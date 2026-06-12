# Armolan Project — Session Context
## للصق في بداية محادثة Claude جديدة

أنا أعمل على مشروع **Armolan Smart Cutting Platform**.

### ما تم إنجازه:

**Phase 1 — Supplier Analysis (مكتمل)**
- تم تحليل 9 موردين
- المستبعدون: XPEL DAP، SunTek TruCut، Core/Eastman، 3M، TintTek، Compucut
- القائمة المختصرة:
  1. Platinum Cut (الأول) — White Label Enterprise معلن + 350K نمط + API
  2. DigiCut (الثاني) — White Label مُثبَت مع Avery Dennison + 200K نمط
  3. FVD / Film Designs 4 (الثالث) — REST API موجود + Offline + 130K نمط

**القرارات المتخذة (Grill Session):**
- الهدف: زيادة مبيعات الفيلم — الخدمة وسيلة
- الكريدت: يدوي في MVP، يُحسب حسب نوع السيارة
- السوق: موزعو Armolan الحاليون فقط في MVP
- White Label: ندفع للجودة من البداية
- GDPR: نطبقه من اليوم الأول
- الإطلاق: Beta مع 3-5 موزعين
- الفريق: أنا (Full Stack Developer) + AI

**Tech Stack المختار:**
- Frontend: Next.js 14 + TypeScript + Tailwind + shadcn/ui
- Backend: Node.js + Fastify + TypeScript
- Database: PostgreSQL + Prisma
- Auth: Better Auth (Multi-tenant)
- Real-time: WebSocket
- Storage: Cloudflare R2
- Desktop Bridge: Tauri (لجهاز القص)
- Hosting: Railway + Vercel

### الملفات الموجودة في OneDrive/Desktop/Cutting mashine/armolan-docs/:
- ARMOLAN_MASTER_PLAN.md — الخطة الشاملة
- PHASE1_FULL_REPORT.md — تقرير Phase 1 الكامل
- PRD_ARMOLAN_PLATFORM.md — وثيقة المتطلبات الرسمية

### الخطوة التالية:
- إكمال Phase 2 (تحليل قاعدة بيانات السيارات) June 8-11
- التواصل مع Platinum Cut وDigiCut وFVD مباشرة
- جمع بيانات أجهزة القص من الموزعين الحاليين
- تقسيم PRD إلى Issues قابلة للتنفيذ (to-issues)

### الأدوات المثبتة:
- mattpocock/skills (29 skill) في مجلد .agents/skills
