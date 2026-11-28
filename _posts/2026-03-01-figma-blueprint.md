---
layout: post
title: "Figma: The Blueprint for My Dashboards"
date: 2026-03-01
image: "/assets/images/3-figma-blueprint-header.png"
categories: [Career, DataViz, Data Analysis]
description: "Most analysts start building in Tableau immediately. I start in Figma. Here's the dual-track workflow I use."
series: "The Analyst's Toolkit"
series_part: 2
author: Tamas Szabo
---

# 📐 The Analyst's Toolkit II.

Most data analysts start with a blank canvas in Tableau or Power BI. They drag a sheet, fight with containers, and hope a decent layout appears.

You usually end up with a static, "Excel-looking" report that's hard to navigate. It works, but nobody is excited to open it.

I learned the basics of dashboard UI at **Starschema** from my former team lead, [Tamas Varga](https://www.linkedin.com/in/tam%C3%A1s-varga-b0b5b286/) (shout out to him!). It changed how I see dashboards: a dashboard isn't just a report, it's a product.

---

## 🚀 The dual-track workflow

I work in two tracks at the same time:

1. **In Tableau:** I dig into the raw data with plain exploratory sheets. I want to see the distributions, find which charts show the insight best, and work out where the **story** is.
2. **In [Figma](https://www.figma.com/):** I sketch the layout. Because I know which charts are possible, I can design containers that fit the data, instead of squeezing a complex scatterplot into a tiny box later.

Going back and forth means the final design looks good and can actually be built.

---

## 🛠 Three reasons I use Figma

### 1. Performance (the background hack)
Tableau slows down with dozens of nested containers and images. I design the UI in Figma (borders, headers, section backgrounds) and export it as a single lightweight PNG. Tableau then only has to render the data, and the dashboard loads much faster.

### 2. Consistency and precision
Before I build a single sheet, I define a strict **Style Tile** in Figma:
* **Typography:** Clean, readable fonts at consistent sizes.
* **Palette:** I pick palettes on **Coolors** for contrast and mood (more on that in the next post).
* **Alignment:** Every element has an exact x,y position and size. I'm obsessive about this, and it's one of the things that separates a medior analyst from a senior one.

### 3. Stakeholder buy-in: the "real data" hook
Showing a stakeholder a polished mockup before launch is good. Showing them **their own sales data** inside that mockup is better. Once they see their current numbers laid out well, the question changes from *"Does this work?"* to *"When can we have this?"* and buy-in gets much easier.

---

## 🏁 Final thought

Figma lets me treat a dashboard as a product. The numbers have to be right. It also has to look good enough that people want to open it.

<div class="not-prose mt-12 p-8 bg-[#3c6e71]/5 border border-[#3c6e71]/20 rounded-3xl text-center space-y-4">
    <h3 class="text-white font-bold text-xl">Want to build something together?</h3>
    <p class="text-[#b0bfc0] text-sm">If you need executive-ready dashboards built with this approach, let's talk.</p>
    <a href="/work-with-me/#contact" class="inline-block bg-[#3c6e71] hover:bg-[#4a8e91] text-white font-bold px-6 py-3 rounded-xl transition-all text-sm uppercase tracking-widest">
        Get in Touch →
    </a>
</div>
