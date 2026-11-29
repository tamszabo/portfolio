---
layout: post
title: "Penpot vs. Figma for Data Visualization Framing"
date: 2026-08-15
image: "/assets/images/14-penpot-vs-figma-header.png"
categories: [Career, DataViz, Data Analysis, Open Source]
description: "Figma is my go-to design tool, but Penpot is making me question that. A comparison from an analyst's perspective, and why I haven't switched yet."
series: "The Analyst's Toolkit"
series_part: 5
author: Tamas Szabo
---
# 🛠 The Analyst's Toolkit V.

This post is partly a manifesto. I've gotten really into open source software lately, and **Penpot** is one of the best examples I know of what open source can do.

If you've followed this series, you know I've built my design workflow around a small set of tools: **Figma** for wireframing and layout, **Coolors** for color palettes and **Tableau Public** for the actual visualizations. Today I want to introduce a tool that's been on my mind for a while, and be straight about why I haven't switched to it yet, even though I want to.

---

## 🏢 Who's behind each tool?

Before comparing features, it's worth knowing who you're depending on when you choose a tool.

**[Figma](https://www.figma.com/)** was founded by Dylan Field and is based in San Francisco. After a high-profile attempted acquisition fell through in late 2023, it went public in 2025, one of the more anticipated tech IPOs of recent years. As a publicly traded company, it now faces pressure around growth, monetization and shareholder expectations.

**[Penpot](https://penpot.app/)** is built by Kaleidos, a Madrid-based startup founded in 2011 by Pablo Ruiz-Múzquiz and Enrique Posner. Its mission is to bridge the gap between designers and developers, and over 80,000 teams run on it, including Mozilla, Accenture, IBM, Google and Microsoft. It's a serious, growing platform with a clear philosophy: design tooling should be open, free and owned by nobody.

Ownership matters more than it might seem. Because Penpot is open source, the version you can run today can't be discontinued or paywalled retroactively, and you can always self-host it. Figma, now accountable to public market shareholders, can't offer that guarantee.

---

## ✅ What Figma does well

Figma is the industry standard for good reason.

It's fast and polished, and the collaboration is excellent: real-time multiuser editing, comments, design tokens, a mature component system, and a plugin for almost every niche need. Every designer you hire already knows it, every plugin you want already exists, and every design system reference you find online ships as a Figma library.

For analysts framing dashboards in Figma (sketching layouts, defining color systems, wireframing before building in Tableau), it's smooth and friction-free. Auto-layout is powerful, and once you've internalized it, it's fast.

The tradeoff: as a publicly traded company, Figma is under pressure to grow revenue. Price hikes, feature paywalling and shifting priorities are real risks for any tool that has gone from independent startup to listed company.

---

## 🌱 What Penpot does well

Penpot is no longer just an open source alternative. With Penpot 2.0 it has become a mature tool, with native CSS Grid layout and native design tokens. For analysts that may sound like a developer concern, but it matters for layout precision.

A few things Penpot gets right:

* **It's completely free.** Not freemium with paywalled collaboration. You can use the hosted version at no cost, or self-host it on your own infrastructure, which is a big advantage for organizations with data sovereignty requirements.
* **Open standards.** Penpot is built on SVG, CSS, HTML and JSON, so designs are natively accessible to developers. Your files aren't locked into a proprietary format. They're portable by design.
* **Self-hosting.** Figma lives entirely in the cloud, while Penpot can run on your own servers. For teams working with sensitive data or in regulated industries, that's a meaningful differentiator.
* **Prototyping.** Penpot's timeline-based animation system goes further than Figma's basic transitions, without the limits Figma puts on some features through premium pricing.

---

## ⚠️ Where Penpot still has ground to cover

I want to be fair here. I root for Penpot, but honesty matters more than cheerleading.

Penpot has flex layout, its answer to auto-layout, but Figma's auto-layout is still more mature and far better documented, with a much bigger ecosystem of templates and plugins around it. Design tokens are now native in Penpot, though Figma's variables are still the more established way to manage tokens at scale. Color management is functional but basic.

Figma's maturity still brings polish, scale and enterprise stability. Real-time editing and performance on massive design systems remain a high bar. Penpot can also be slow: files can render slowly, and some users report placeholder images appearing when zooming on the canvas. Friction like that slows you down when you're trying to work quickly.

---

## 🏁 My conclusion

I love what Penpot stands for: open source, community-driven, free from corporate ownership. I believe in those values, and I want to support tools that embody them.

But I can't make the full switch yet. I've spent years building muscle memory in Figma. I know where everything is, how auto-layout behaves, how to move fast. Switching now would slow me down in ways that would affect my actual work, and that's a real cost even when the reasons to switch are compelling.

Penpot is already in my toolkit as something I experiment with and keep an eye on. Every release it gets closer, and the gap is narrowing. The moment the friction of switching feels smaller than the discomfort of staying on a platform driven by public market expectations, I'll make the move.

For now: **if you're starting fresh, with no Figma habits to unlearn, give Penpot a serious look.** I think the concept and the direction are right, and the open source community deserves your support.

<div class="not-prose mt-12 p-8 bg-[#3c6e71]/5 border border-[#3c6e71]/20 rounded-3xl text-center space-y-4">
    <h3 class="text-white font-bold text-xl">Want to build something together?</h3>
    <p class="text-[#b0bfc0] text-sm">If you need executive-ready dashboards built with this approach, let's talk.</p>
    <a href="/work-with-me/#contact" class="inline-block bg-[#3c6e71] hover:bg-[#4a8e91] text-white font-bold px-6 py-3 rounded-xl transition-all text-sm uppercase tracking-widest">
        Get in Touch →
    </a>
</div>
