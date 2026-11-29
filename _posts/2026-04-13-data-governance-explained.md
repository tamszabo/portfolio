---
layout: post
title: "Data Governance Explained: Why Your Numbers Don't Match (And What to Do About It)"
date: 2026-04-13
image: /assets/images/12-data-governance-header.png
categories: [Data Analysis, Best Practices, Data Governance, Career]
description: "Data governance explained for analysts: what it is, why it matters, and what happens when organizations ignore it. Real examples from enterprise data teams."
author: Tamas Szabo
tags: [data-governance, data-quality, analytics, kpi, data-management, enterprise-data]
---

# 🏛️ Data Governance Explained: Why Your Numbers Don't Match (And What to Do About It)

**What is a lead?**

It sounds like a simple question. But when I worked with Hyundai, it became a running joke. Ask ten people across ten countries and you'd get ten different answers. Some markets counted a test drive request as a lead. Others required a signed interest form. Some included online inquiries and others didn't. Nobody was exactly wrong. They had different data, different processes, and no shared definition forcing them to align.

That's a data governance problem, and in my experience it's far more common than most organizations want to admit.

---

## 🗂️ So what actually is data governance?

Data governance is the set of rules, processes and responsibilities that determine how data is defined, accessed and used across an organization. Think of it as the operating agreement for your data: who owns it, who can see it, what it means and how it should be measured.

For analysts, this isn't abstract. Bad governance is why you've sat in a meeting where two teams present conflicting sales numbers and nobody can explain why. It's why a simple question like "how many leads did we generate last month?" turns into a two-hour debate.

Good governance prevents that, or at least makes it much less likely.

---

## 📊 Data quality and validation: when nobody agrees on the numbers

I saw this repeatedly at large organizations: teams reporting different sales figures for the same period. Nobody was incompetent. They were all working from slightly different data.

Some teams didn't have access to the same granularity as others. Some had taken an export, manually adjusted it to remove what they considered "noise," and built their reporting on that modified version. Every department ended up with its own version of the truth, shaped by its own assumptions and, sometimes, its own incentive to look good.

Governing data quality means:

- **A single source of truth.** One certified dataset everyone pulls from, instead of local copies that drift over time.
- **No manual edits to raw data.** Transformations happen in code, are versioned, and are visible to others, not buried in an Excel file someone saved to their desktop.
- **Validation checks built into pipelines.** Row counts, null checks, range validations. Catch data issues before they reach a dashboard, not after a stakeholder spots them in a meeting.

Even if you can't control your organization's entire data infrastructure, you can control your own work. Document your assumptions. Log your transformations. Make your logic auditable.

---

## 🔐 Access control and security: different data, different realities

One root cause of the "What is a lead?" problem was that each country had access to different data: different systems, different fields, different histories. When people can only see a partial picture, they build their understanding around it and then defend it as truth.

Access control is a security concern, but it's also a data consistency concern. When access is inconsistent and undocumented, you get:

- Teams drawing different conclusions because they're looking at different slices of the data.
- Nobody knowing exactly who has access to what, which makes audits painful.
- Sensitive data (personal customer information, salary data, financial forecasts) visible to people who shouldn't see it.

Good access governance means access is intentional, documented and regularly reviewed. When access is restricted for legitimate reasons, there should be a governed, aggregated alternative, so teams aren't flying blind or building their own workarounds.

<div class="p-6 bg-[#3c6e71]/5 border-l-4 border-[#3c6e71] rounded-r-2xl my-8">
    <h4 class="text-white font-bold mb-2">The patchwork quilt problem</h4>
    <p class="text-[#b0bfc0] text-sm">At big companies especially, the IT infrastructure often resembles a patchwork quilt. Every acquisition added a new system. Every new product launched its own database. Nobody stepped back to streamline it all, either because they didn't have the resources or because it wasn't anyone's job. The result is a fragmented landscape where governance is close to impossible to enforce consistently. That's not an excuse. It's a warning sign that governance needs to be a deliberate investment, not an afterthought.</p>
</div>

---

## 🎯 KPIs and metrics ownership: who decides what a **lead** is?

Back to that question. **What is a lead?** became a joke at Hyundai because nobody owned the definition at the start. So each market did what any rational team would do and created its own. By the time the Marketing department stepped in to set an official definition, it was too late. Every country had built its reporting, its processes and its understanding of the business around its own local version of the truth.

And here's the uncomfortable part: even with a definition on paper, changing it was nearly impossible. The infrastructure wasn't ready for it. There was no centralized solution that worked across all markets. Each country sat on different systems, different data pipelines and different levels of access. Aligning them on one definition would have needed more than a policy change. It would have needed an overhaul of how data flowed across the organization.

That's the hidden cost of delayed governance. The longer an organization runs without clear definitions and ownership, the more entrenched the local workarounds become, and the harder they are to unwind.

Metrics ownership is one of the most underrated parts of data governance. Every KPI your organization tracks should have:

<div class="not-prose grid grid-cols-1 md:grid-cols-3 gap-4 my-8">
    <div class="p-5 bg-[#2a2a2a] border border-[#3c6e71]/30 rounded-2xl">
        <p class="text-[#4a8e91] font-bold text-xs uppercase tracking-widest mb-2">A clear definition</p>
        <p class="text-[#b0bfc0] text-sm">Written down, agreed upon and accessible, not living in someone's head or buried in a slide deck from three years ago.</p>
    </div>
    <div class="p-5 bg-[#2a2a2a] border border-[#3c6e71]/30 rounded-2xl">
        <p class="text-[#4a8e91] font-bold text-xs uppercase tracking-widest mb-2">An owner</p>
        <p class="text-[#b0bfc0] text-sm">A specific person or team responsible for maintaining that definition and flagging when it needs to change.</p>
    </div>
    <div class="p-5 bg-[#2a2a2a] border border-[#3c6e71]/30 rounded-2xl">
        <p class="text-[#4a8e91] font-bold text-xs uppercase tracking-widest mb-2">A change process</p>
        <p class="text-[#b0bfc0] text-sm">If the business evolves and the definition needs updating, that change should be communicated, versioned and applied consistently, not quietly made by one team.</p>
    </div>
</div>

For analysts, this matters a lot. If you're building a dashboard that tracks leads, conversions or revenue, you need to know which definition you're using, document it visibly, and flag any deviations. The worst thing you can do is assume everyone means the same thing when they use the same word.

---

## 💡 Why this matters to you

Data governance tends to get dismissed as a management or IT concern, something senior people worry about. I'd push back on that.

As an analyst, you're often the first to notice when the numbers don't add up. You're the one asked to reconcile two conflicting reports, and you build the dashboards stakeholders use to make decisions.

That puts you in a position to do something about it. You may not be able to fix your company's data infrastructure, but you can push for clearer definitions, push back when data is modified without documentation, and make your own work transparent and auditable.

Done well, governance is what makes your work trustworthy.

---

## 🧭 You can't be data-driven without data governance

Every organization wants to be data-driven. It's in the strategy decks, the all-hands presentations and the job descriptions. But data-driven decisions only work if everyone is using the same map.

If your leads mean something different in Germany than in Korea, you're not data-driven. You're opinion-driven with a spreadsheet attached. If your sales figures change depending on which team you ask, you're measuring each team's version of reality, not reality. If your infrastructure is a patchwork nobody fully understands, your dashboards rest on shaky ground.

Governance is what turns raw data into something you can trust. It's not glamorous work. It doesn't ship features or close deals. But without it, every insight is questionable, every report is a negotiation, and every dashboard is one awkward stakeholder question away from falling apart.

**You can't be data-driven without data governance.** And once you've seen what it looks like when it's missing, you'll notice it everywhere.

<div class="not-prose mt-12 p-8 bg-[#3c6e71]/5 border border-[#3c6e71]/20 rounded-3xl text-center space-y-4">
    <h3 class="text-white font-bold text-xl">Suspect your BI setup has a governance problem?</h3>
    <p class="text-[#b0bfc0] text-sm max-w-md mx-auto">A Dashboard Audit is often the fastest way to surface conflicting definitions, undocumented assumptions, and KPIs nobody actually owns.</p>
    <a href="/work-with-me/" class="inline-block bg-[#3c6e71] hover:bg-[#4a8e91] text-white font-bold px-6 py-3 rounded-xl transition-all text-sm uppercase tracking-widest">
        See the Dashboard Audit →
    </a>
</div>
