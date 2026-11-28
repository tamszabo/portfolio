---
layout: post
title: "Coolors: Color Palettes for Dashboards"
date: 2026-03-03
image: "/assets/images/4-coolors-palette.png"
categories: [Career, DataViz, Data Analysis]
description: "Color isn't decoration, it's communication. Here's how I use Coolors to build dashboard palettes that look professional, work for color-blind users, and point the eye at what matters."
series: "The Analyst's Toolkit"
series_part: 3
author: Tamas Szabo
---

# 🎨 The Analyst's Toolkit III.

A dashboard is more than a collection of charts. If you want executives to actually use it, color has to do three jobs: look professional, work for everyone, and show people where to look first.

The tool I use for this is [Coolors.co](https://coolors.co/).

## 💎 1. Style
A professional look comes from making choices on purpose. With Coolors I move away from software defaults and build my own palettes:
* **Matching tones:** Whether I need a crisp **Dark Mode** for a command center or a **Light & Airy** look for a monthly PDF report, I can generate a palette that fits the brand.
* **Thematic search:** I can search by topic, from seasonal themes like *Christmas* to industry vibes like *Space*, so the dashboard feels like its subject.

## 👓 2. Accessibility
A dashboard should work for everyone who uses it.
* **Eye comfort and contrast:** High-contrast palettes are tiring to look at, and low-contrast ones are unreadable. Coolors helps me find the middle.
* **Color blindness checks:** I use the built-in simulators to check that *Red vs. Green* KPIs are still distinguishable for the **8% of men** with color vision deficiency. If they can't read the status, the dashboard isn't doing its job.

## 🎯 3. Emphasis
The most common design mistake is making everything *pop*. If everything is bold, nothing is.
* **The 60-30-10 rule:** I pick a neutral primary color (60%), a secondary brand color (30%), and a high-contrast **action color** (10%) for the key insights.
* **Directing the eye:** I keep background data muted and use a vibrant *Indigo* for the most important KPI, so the user knows where to look first.

---

## 🔗 From Figma to Tableau
As I wrote in my [Figma Blueprint post](/blog/figma-blueprint/), the design starts in Figma with the **Coolors plugin**. I lock in the palette at the mockup stage, so by the time I'm in Tableau the colors are already settled.

## ⚙️ Custom palettes in Tableau
To use your own palette in Tableau, edit your **Preferences.tps** file instead of relying on the default palettes.

1. **Locate:** Go to **Documents > My Tableau Repository**.
2. **Edit:** Open **Preferences.tps** in a text editor (VS Code or Notepad both work).
3. **Add:** Put your hex codes inside the file. See the code below.

> **Pro Tip:** For more on palette types, see the [official Tableau documentation](https://help.tableau.com/current/pro/desktop/en-us/formatting_create_custom_colors.htm).

### 🎁 My favorite palettes
Here are some palettes I like, from *Black & Gold Elegance* to *Ocean Sunset*. Expand the code below and copy it into your Preferences file:

<details class="bg-[#252525]/50 rounded-xl border border-[#2a2a2a] p-4 mt-6">
<summary class="cursor-pointer font-bold text-[#4a8e91] hover:text-[#6aacaf] list-none flex justify-between items-center">
    <span>▶ Click to reveal Tableau XML Code</span>
    <button id="copy-palette-btn" onclick="copyPaletteCode(event)" class="text-xs bg-[#3c6e71]/20 hover:bg-[#3c6e71]/40 text-[#6aacaf] px-3 py-1 rounded-lg transition-all">Copy Code</button>
</summary>

<div class="mt-4 overflow-x-auto">
<pre id="tableauCode" class="text-sm text-[#d9d9d9] font-mono leading-relaxed bg-[#252525] p-4 rounded-lg border border-[#3c6e71]/50">
&lt;?xml version='1.0'?&gt;
&lt;workbook&gt;
  &lt;preferences&gt;

    &lt;color-palette name="Sunny Beach Day" type="regular"&gt;
      &lt;color&gt;#264653&lt;/color&gt;
      &lt;color&gt;#2A9D8F&lt;/color&gt;
      &lt;color&gt;#E9C46A&lt;/color&gt;
      &lt;color&gt;#F4A261&lt;/color&gt;
      &lt;color&gt;#E76F51&lt;/color&gt;
    &lt;/color-palette&gt;

    &lt;color-palette name="Black and Gold Elegance" type="regular"&gt;
      &lt;color&gt;#000000&lt;/color&gt;
      &lt;color&gt;#14213D&lt;/color&gt;
      &lt;color&gt;#FCA311&lt;/color&gt;
      &lt;color&gt;#E5E5E5&lt;/color&gt;
      &lt;color&gt;#FFFFFF&lt;/color&gt;
    &lt;/color-palette&gt;

    &lt;color-palette name="Ocean Sunset" type="regular"&gt;
      &lt;color&gt;#001219&lt;/color&gt;
      &lt;color&gt;#005F73&lt;/color&gt;
      &lt;color&gt;#0A9396&lt;/color&gt;
      &lt;color&gt;#94D2BD&lt;/color&gt;
      &lt;color&gt;#E9D8A6&lt;/color&gt;
      &lt;color&gt;#EE9B00&lt;/color&gt;
      &lt;color&gt;#CA6702&lt;/color&gt;
      &lt;color&gt;#BB3E03&lt;/color&gt;
      &lt;color&gt;#AE2012&lt;/color&gt;
      &lt;color&gt;#9B2226&lt;/color&gt;
    &lt;/color-palette&gt;

  &lt;/preferences&gt;
&lt;/workbook&gt;</pre>
</div>
</details>

<script>
function copyPaletteCode(e) {
    e.preventDefault();
    var code = document.getElementById('tableauCode').innerText;
    navigator.clipboard.writeText(code).then(function() {
        var btn = document.getElementById('copy-palette-btn');
        var original = btn.innerText;
        btn.innerText = '✓ Copied!';
        btn.classList.add('bg-[#3c6e71]/40', 'text-white');
        setTimeout(function() {
            btn.innerText = original;
            btn.classList.remove('bg-[#3c6e71]/40', 'text-white');
        }, 2000);
    });
}
</script>

<div class="not-prose mt-12 p-8 bg-[#3c6e71]/5 border border-[#3c6e71]/20 rounded-3xl text-center space-y-4">
    <h3 class="text-white font-bold text-xl">The Toolkit Series continues</h3>
    <p class="text-[#b0bfc0] text-sm">Tableau Public → Figma → Coolors — and more to come. The next post in the series is already in the works.</p>
    <a href="/blog/" class="inline-block bg-[#3c6e71] hover:bg-[#4a8e91] text-white font-bold px-6 py-3 rounded-xl transition-all text-sm uppercase tracking-widest">
        See All Posts →
    </a>
</div>
