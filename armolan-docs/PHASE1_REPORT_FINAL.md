# Phase 1 — Supplier Analysis Report
## Armolan Cutting Platform
**Date:** June 4, 2026 | **Status:** Complete | **Version:** Final

---

## Executive Summary

11 cutting software providers were researched and evaluated against Armolan's core requirements:
White Label / Co-branding availability, API access, GDPR-compliant data flow, plotter compatibility, and pattern database size.

**Result:** 6 providers eliminated immediately. 3 shortlisted for direct outreach.

---

## Evaluated Providers

### 1. CORE — Eastman Chemical
> 🌐 [llumar.com/cutting-software](https://llumar.com/la/en/dealers/cutting-software/) · [sagrproducts.com/suntek-core](https://www.sagrproducts.com/suntek-core-software)

Core is the official cutting software of **Eastman Chemical**, parent company of SunTek, LLumar, and several other film brands. Distributed exclusively through their dealer network.

| Criterion | Status | Notes |
|---|:---:|---|
| White Label | ❌ | Exclusive to Eastman dealers |
| API | ❌ | No public API |
| Data Flow / GDPR | ✅ | Primarily offline |
| Plotter Support | ✅ | Multiple devices |

**Verdict:** ❌ Eliminated — Eastman proprietary product. Cannot be used under Armolan branding.

---

### 2. FilmCut
> 🌐 [plotterdepot.com/film-cut](https://plotterdepot.com/product/film-cut/) · [tintdepot.com/film-cut](https://tintdepot.com/product/film-cut-tint-ppf-cutting-software/)

Independent cutting software distributed via PlotterDepot and TintDepot. Fast, user-friendly, free to download.

| Criterion | Status | Notes |
|---|:---:|---|
| White Label | ❓ | No public info — requires direct inquiry |
| API | ❌ | No public API |
| Data Flow / GDPR | ✅ | Fully offline — no external data transfer |
| Pattern Database | ✅ | 170,000+ patterns |
| Plotter Support | ✅ | Roland, Graphtec, GCC Jaguar, Workhorse |

**Verdict:** ⚠️ Requires direct inquiry on White Label only. Strong offline profile.

---

### 3. TintTek 20/20
> 🌐 [tinttek.com](https://tinttek.com/) · [uscutter.com/tint-tek](https://uscutter.com/tint-tek-20-20-window-film-cutting-software-1-year-subscription/)

Built on the **Flexi platform** by Scanvec Amiable. Focused primarily on Window Film — limited PPF coverage.

| Criterion | Status | Notes |
|---|:---:|---|
| White Label | ❌ | No indication |
| API | ❌ | No public API |
| Data Flow / GDPR | ⚠️ | Partial cloud — unclear |
| Pattern Database | ⚠️ | 10,000+ only — significantly smaller than competitors |
| Cost | — | $295 setup + $139.95/month (~$1,975/year) |

**Verdict:** ❌ Eliminated — Pattern database too small. No API. Built on a third-party platform limiting customisation.

---

### 4. Compucut → ComputerCut (Solar Gard)
> 🌐 [computercut.com](https://www.computercut.com/) · [sundistributingdirect.com](https://sundistributingdirect.com/product/computer-cut/)

"Compucut" refers to **ComputerCut**, a product tied to **Solar Gard** — a competing film brand. Internet-based, patterns downloaded on demand.

| Criterion | Status | Notes |
|---|:---:|---|
| White Label | ❌ | Tied to Solar Gard |
| API | ❌ | No public API |
| Data Flow / GDPR | 🔴 | Fully cloud — data on Solar Gard servers |
| Plotter Support | ✅ | 95% of market plotters |

**Verdict:** ❌ Eliminated — Solar Gard branded product. Full cloud dependency. No White Label.

---

### 5. FVD — Film & Vinyl Designs (Film Designs 4)
> 🌐 [filmvinyldesigns.com](https://filmvinyldesigns.com/software) · API Docs: [filmvinyldesigns.com/patterns-api](https://filmvinyldesigns.com/patterns-api) · Pricing: [filmvinyldesigns.com/pricing](https://filmvinyldesigns.com/pricing)

Independent software from Fort Worth, Texas. Notably one of the **only providers with a documented public REST API** in this market.

| Criterion | Status | Notes |
|---|:---:|---|
| White Label | ⚠️ | Not publicly stated — requires negotiation |
| **API** | ✅ | **REST API — documented and live** |
| Data Flow / GDPR | ✅ | Primarily offline — DB sync only, no customer data transfer |
| Pattern Database | ✅ | 130,000+ patterns — Tint & PPF |
| Offline | ✅ | Works fully locally |
| OS | ⚠️ | Windows 10/11 only — no Mac |
| Cost | — | ~$1,150 USD/year |

**API Details:**
- Type: REST API (callable from any website or application)
- Data returned: Vehicle Makes / Models / Trims / Years / Kit details (sqft, difficulty, suggested price)
- Requirement: Active FVD account + domain/IP linked to security token

**Verdict:** 🟢 **Strong candidate — API confirmed. White Label requires direct negotiation.**

---

### 6. Film Designs
> 🌐 [filmdesigns.net](https://filmdesigns.net/)

*Note: Film Designs (filmdesigns.net) is a separate company from FVD (filmvinyldesigns.com).*

Minimal publicly available information. Appears smaller in market presence than FVD.

| Criterion | Status |
|---|:---:|
| White Label | ❓ Unknown |
| API | ❓ Unknown |
| Pattern Database | ❓ Unknown |

**Verdict:** ⚠️ Requires direct inquiry — insufficient public data for objective evaluation.

---

### 7. XPEL DAP — Design Access Program
> 🌐 [xpel.com/dap](https://www.xpel.com/dap) · GDPR Policy: [xpel.com/gdpr-policy](https://www.xpel.com/gdpr-policy) · Plotter Support: [xpelme.com/plotter-support](https://xpelme.com/plotter-support)

Industry gold standard for PPF cutting software. Largest pattern database in the PPF segment. Exclusively tied to XPEL brand.

| Criterion | Status | Notes |
|---|:---:|---|
| White Label | ❌ | **Impossible** — 100% XPEL branded |
| API | ❌ | No public API |
| Data Flow / GDPR | 🔴 | Full cloud — all data on XPEL servers |
| Pattern Database | ✅ | 80,000+ patterns |
| Plotter Support | ✅ | Graphtec, Jaguar, Roland + all HPGL/GPGL |

**Verdict:** ❌ Eliminated — Best product in market but completely non-negotiable on branding.

---

### 8. SunTek TruCut
> 🌐 [suntekfilms.com/cutting-software](https://suntekfilms.com/na/en/dealers/resources/cutting-software/) · Manual: [manualzz.com/trucut](https://manualzz.com/doc/7000428/user-guide---suntek-trucut)

SunTek's exclusive cutting software. Same parent company (Eastman Chemical) as Core and LLumar. Protected by USB security dongle.

| Criterion | Status | Notes |
|---|:---:|---|
| White Label | ❌ | Exclusive to SunTek dealers |
| API | ❌ | No public API |
| Data Flow / GDPR | ⚠️ | Partially offline — unclear on data flow |
| Cost | — | ~$300 one-time + ~$50/month |

**Verdict:** ❌ Eliminated — SunTek, Core, and LLumar are all Eastman products. Cannot be used under a competing film brand.

---

### 9. 3M Pattern Marketplace
> 🌐 [patternmarketplace.3m.com](https://patternmarketplace.3m.com/) · [3m.com/pattern-software](https://www.3m.com/3M/en_US/p/c/films-sheeting/pattern-software/)

3M's cloud-based cutting platform. Technically open to any film brand but operates entirely under 3M branding and infrastructure.

| Criterion | Status | Notes |
|---|:---:|---|
| White Label | ❌ | 3M branded |
| API | ❌ | No external integration API |
| Data Flow / GDPR | 🔴 | **Full cloud — all data on 3M US servers** |
| Pattern Database | ⚠️ | ~4,500 vehicles (North America only) — very limited |

**Verdict:** ❌ Eliminated — Full cloud dependency, GDPR risk, 3M branding, smallest pattern database reviewed.

---

## Additional Providers Discovered During Research

---

### ⭐ Platinum Cut
> 🌐 [platinumcut.com](https://platinumcut.com/) · Features: [platinumcut.com/features](https://platinumcut.com/features) · Pricing: [platinumcut.com/pricing](https://platinumcut.com/pricing)

**Most significant discovery in this research.** Platinum Cut explicitly advertises a White Label Enterprise program on their website — the only provider in this review to do so publicly.

| Criterion | Status | Notes |
|---|:---:|---|
| **White Label** | ✅ | **Explicitly advertised — Enterprise program** |
| **API** | ✅ | Developer documentation available |
| Co-branding | ✅ | Available |
| Data Flow / GDPR | ⚠️ | Partial cloud — requires direct clarification |
| Pattern Database | ✅ | **350,000+ — largest in market** |
| Plotter Support | ✅ | Graphtec, Roland, Summa, GCC, USCutter |
| OS | ✅ | Windows and Mac |
| Free Trial | ✅ | 30 days |
| Enterprise Cost | ❓ | Requires direct inquiry |

**Direct quote from their website:**
> *"Enterprise — Complete white-label solution. Get your own branded cutting software that you can resell to customers. Includes custom design, your branding, customer management system, and ability to generate revenue through resales."*

**Verdict:** 🟢 **Top candidate — contact immediately.**

---

### ⭐ DigiCut
> 🌐 [digicut.com](https://www.digicut.com/) · Subscriptions: [digicut.com/subscriptions](https://www.digicut.com/subscriptions/) · AD Cut (White Label proof): [digicut.com/avery-dennison](https://www.digicut.com/avery-dennison-pro-cut-downloads/)

DigiCut has a **proven White Label precedent** with a film brand: they built "Avery Dennison Pro Cut" — a fully branded version of DigiCut under the Avery Dennison name. This confirms they understand and accept White Label partnerships with film companies.

| Criterion | Status | Notes |
|---|:---:|---|
| **White Label** | ✅ | **Proven — Avery Dennison Pro Cut** |
| API | ⚠️ | Not publicly documented — requires inquiry |
| Data Flow / GDPR | ⚠️ | VIN Matching requires internet — requires clarification |
| Pattern Database | ✅ | 200,000+ patterns — growing daily |
| VIN Matching | ✅ | Decodes VIN to match exact vehicle pattern |
| Contract | ✅ | Month-to-month — no long-term commitment |
| OS | ✅ | Windows and Mac |

**White Label Evidence:**
DigiCut built "Avery Dennison Pro Cut" — a fully branded version carrying the Avery Dennison identity, proving they have experience delivering White Label solutions to competing film brands.

**Verdict:** 🟢 **Second candidate — White Label confirmed by precedent.**

---

## Comparison Matrix

| Provider | Patterns | White Label | API | Offline | GDPR Risk | Verdict |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| XPEL DAP | 80K+ | ❌ | ❌ | Partial | 🔴 | ❌ |
| SunTek TruCut | N/A | ❌ | ❌ | ✅ | ⚠️ | ❌ |
| Core (Eastman) | Large | ❌ | ❌ | ✅ | ✅ | ❌ |
| 3M Marketplace | 4.5K | ❌ | ❌ | ❌ | 🔴 | ❌ |
| TintTek 20/20 | 10K+ | ❌ | ❌ | Partial | ⚠️ | ❌ |
| FilmCut | 170K+ | ❓ | ❌ | ✅ | ✅ | ⚠️ |
| Compucut | Large | ❌ | ❌ | ❌ | 🔴 | ❌ |
| **FVD** | **130K+** | **⚠️** | **✅** | **✅** | **✅** | **🟢** |
| Film Designs | ❓ | ❓ | ❓ | ❓ | ❓ | ⚠️ |
| **Platinum Cut** | **350K+** | **✅** | **✅** | Partial | **⚠️** | **🟢 #1** |
| **DigiCut** | **200K+** | **✅** | **⚠️** | Partial | **⚠️** | **🟢 #2** |

---

## API Availability Summary

| Provider | API | Type | Documentation | Notes |
|---|:---:|---|:---:|---|
| XPEL DAP | ❌ | — | — | No public API |
| SunTek TruCut | ❌ | — | — | No API |
| Core | ❌ | — | — | No API |
| 3M | ❌ | — | — | No external API |
| TintTek | ❌ | — | — | No API |
| FilmCut | ❌ | — | — | No API |
| Compucut | ❌ | — | — | No API |
| **FVD** | **✅** | **REST API** | **✅ Public docs** | Makes/Models/Years/Kits |
| **Platinum Cut** | **✅** | **API** | **✅ Dev docs** | Enterprise tier |
| DigiCut | ⚠️ | Unknown | Not public | Requires inquiry |

**Finding:** Only 2 of 11 providers have documented public APIs: **FVD** and **Platinum Cut.**

---

## GDPR & Data Flow Assessment

**Core requirement:** Customer and order data must remain fully under Armolan's control. The provider must have zero visibility into operational data.

| Risk Level | Providers | Reason |
|---|---|---|
| 🔴 High Risk | XPEL DAP, 3M, Compucut | Full cloud — all data on provider servers |
| ⚠️ Needs Clarification | Platinum Cut, DigiCut, TintTek | Partial cloud — data flow requires direct confirmation |
| ✅ Low Risk | FVD, FilmCut, Core, SunTek | Primarily offline — only pattern DB synced |

**Mandatory questions for all shortlisted providers:**
1. What data is transmitted to your servers during normal software operation?
2. Can the software run without sending any customer or order data to you?
3. Where is usage data stored? (EU / US / other)
4. Are you a Data Processor or Data Controller in this context?
5. Can you provide a GDPR-compliant Data Processing Agreement (DPA)?

---

## Shortlist & Recommended Next Steps

### 🥇 Platinum Cut — Priority 1
**Contact:** [platinumcut.com](https://platinumcut.com/)
**Why:** Only provider with explicit White Label Enterprise advertising + largest pattern database (350K+) + documented API.
**Confirm:** Enterprise pricing · Data flow details · GDPR/DPA · Custom credit system feasibility

### 🥈 DigiCut — Priority 2
**Contact:** [digicut.com](https://www.digicut.com/)
**Why:** Proven White Label with Avery Dennison = confirmed capability with film brand partners.
**Confirm:** White Label terms for new film partner · API availability · GDPR/data flow · Pricing

### 🥉 FVD / Film Designs 4 — Priority 3
**Contact:** [filmvinyldesigns.com](https://filmvinyldesigns.com/)
**Why:** Only provider with a live, documented REST API + fully offline = best GDPR profile of all candidates.
**Confirm:** White Label / Armolan branding permission · API commercial licensing terms · Pricing

---

### Suggested Outreach Template

```
Subject: White Label / Branded Partnership Inquiry — Armolan

We are Armolan, an international Window Tint and PPF film brand.
We are evaluating cutting software solutions for a branded platform
for our dealer network.

We are specifically looking for:
1. White Label or Co-branded cutting software solution
2. Access to your vehicle pattern database under our brand
3. Data protection compliance (GDPR) — critical requirement:
   customer and order data must remain under our control
4. API access for potential integration
5. Licensing terms and pricing for an enterprise partnership

Could you provide details on:
- White Label / branding possibilities
- Data flow: what data is sent to your servers?
- API documentation and commercial terms
- Enterprise pricing

We are making a decision by end of June 2026.

Best regards,
Armolan Team
```

---

## Sources

| Provider | Primary Source | Additional Sources |
|---|---|---|
| XPEL DAP | [xpel.com/dap](https://www.xpel.com/dap) | [GDPR Policy](https://www.xpel.com/gdpr-policy) · [Plotter Support](https://xpelme.com/plotter-support) |
| SunTek TruCut | [suntekfilms.com](https://suntekfilms.com/na/en/dealers/resources/cutting-software/) | [User Manual](https://manualzz.com/doc/7000428/user-guide---suntek-trucut) |
| Core (Eastman) | [llumar.com](https://llumar.com/la/en/dealers/cutting-software/) | [SunTek Core](https://www.sagrproducts.com/suntek-core-software) |
| 3M Marketplace | [patternmarketplace.3m.com](https://patternmarketplace.3m.com/) | [3m.com/pattern-software](https://www.3m.com/3M/en_US/p/c/films-sheeting/pattern-software/) |
| FilmCut | [plotterdepot.com](https://plotterdepot.com/product/film-cut/) | [tintdepot.com](https://tintdepot.com/product/film-cut-tint-ppf-cutting-software/) |
| FVD | [filmvinyldesigns.com](https://filmvinyldesigns.com/software) | [API Docs](https://filmvinyldesigns.com/patterns-api) · [Pricing](https://filmvinyldesigns.com/pricing) |
| Film Designs | [filmdesigns.net](https://filmdesigns.net/) | — |
| Compucut / ComputerCut | [computercut.com](https://www.computercut.com/) | [Sun Distributing](https://sundistributingdirect.com/product/computer-cut/) |
| TintTek 20/20 | [tinttek.com](https://tinttek.com/) | [USCutter](https://uscutter.com/tint-tek-20-20-window-film-cutting-software-1-year-subscription/) |
| Platinum Cut | [platinumcut.com](https://platinumcut.com/) | [Features](https://platinumcut.com/features) · [Pricing](https://platinumcut.com/pricing) |
| DigiCut | [digicut.com](https://www.digicut.com/) | [Subscriptions](https://www.digicut.com/subscriptions/) · [AD Cut](https://www.digicut.com/avery-dennison-pro-cut-downloads/) |

---

*Phase 1 Supplier Analysis — Armolan Cutting Platform · June 4, 2026*
