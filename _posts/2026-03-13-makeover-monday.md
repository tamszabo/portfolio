---
layout: post
title: "Makeover Monday: The Weekly Habit That Keeps Me Sharp"
date: 2026-03-13
image: /assets/images/6-makeover-monday.png
categories: [Career, DataViz, Data Analysis]
description: "Makeover Monday is the weekly practice habit I'd recommend to any analyst. Here's how I use it to stay sharp and build a public portfolio, one dataset at a time."
series: "The Analyst's Toolkit"
series_part: 4
author: Tamas Szabo
---

# 📅 The Analyst's Toolkit IV.

Musicians practice scales and athletes run drills. Data analysts have **[Makeover Monday](https://www.makeovermonday.co.uk/)**.

---

## 🔄 What is Makeover Monday?

Makeover Monday is a free weekly data visualization challenge. Each week the organizers publish a dataset and an existing chart. Your job is to **take the data, redesign the visual, and share it.**

There's no brief, no boss and no stakeholder asking for an Excel export. Just you, the data and a blank Tableau canvas.

The community has run since 2016, with thousands of submissions on Tableau Public over the years. You're not practicing alone. You're part of one of the largest open data viz communities.

---

## 🏋️ Why I treat it as a weekly drill

When I joined **Starschema**, I was surrounded by analysts who were exceptional at Tableau, and the gap between us felt enormous. Reading the documentation didn't close it. Watching tutorials didn't either.

What moved the needle was deliberate repetition on real datasets, and Makeover Monday gave me that.

Here's what a typical week looks like for me:

<div class="not-prose grid grid-cols-1 md:grid-cols-3 gap-4 my-8">
    <div class="flex flex-col gap-2 p-5 bg-[#2a2a2a]/40 border border-[#3c6e71] rounded-2xl">
        <span class="text-[#4a8e91] font-black text-xs uppercase tracking-widest">Monday</span>
        <span class="text-white font-bold text-sm">Download the dataset</span>
        <span class="text-[#b0bfc0] text-sm">Look at the original chart. Note what's working and more importantly what isn't. What story is it trying to tell? Is it succeeding?</span>
    </div>
    <div class="flex flex-col gap-2 p-5 bg-[#2a2a2a]/40 border border-[#3c6e71] rounded-2xl">
        <span class="text-[#4a8e91] font-black text-xs uppercase tracking-widest">Tuesday</span>
        <span class="text-white font-bold text-sm">Build the redesign</span>
        <span class="text-[#b0bfc0] text-sm">One to two hours maximum. The time constraint is intentional. It mirrors real corporate deadlines and forces you to make decisions instead of perfecting forever.</span>
    </div>
    <div class="flex flex-col gap-2 p-5 bg-[#2a2a2a]/40 border border-[#3c6e71] rounded-2xl">
        <span class="text-[#4a8e91] font-black text-xs uppercase tracking-widest">Wednesday</span>
        <span class="text-white font-bold text-sm">Publish and review</span>
        <span class="text-[#b0bfc0] text-sm">Post to Tableau Public. Then spend 20 minutes browsing other submissions. This is where the real learning happens. You'll see approaches you'd never have thought of.</span>
    </div>
</div>

Three to four hours a week, kept up for months, adds up.

---

## 💡 What it actually teaches

Most analysts think Makeover Monday is about making prettier charts. After years of doing it, I think it trains something else:

**Critical thinking about existing visuals.** Every week starts with the same question: *what is wrong with this chart?* After a year of asking it, you start spotting bad data communication right away, in client dashboards, in board presentations and in your own work.

**Speed.** The self-imposed time limit teaches you to make a good decision in two minutes instead of a perfect one in two hours. In a corporate environment, that speed is a big part of what separates senior analysts from junior ones.

**Breadth.** One week it's financial markets, the next it's global health data. Then climate, sport, economics. Each dataset makes you ask which chart type fits *this* data, not which one you're most comfortable with.

**A public portfolio, built as you go.** Every submission you publish becomes a Tableau Public viz with a shareable URL. After a year you have 40+ pieces across dozens of topics and chart types, all visible to recruiters and clients.

---

## 📊 My entry: financial markets

Here's one of my own submissions: a redesign of a financial markets dataset.

The original chart was a dense table with conditional formatting. Readable, but it buried the trend and made the viewer do the analysis themselves.

My redesign makes the market movement obvious, so the viewer gets the story before reading a single number.

<div class="not-prose my-10">
    <div class="w-full rounded-2xl overflow-hidden border border-[#3c6e71] shadow-2xl">
        <div class='tableauPlaceholder' id='viz1773385905398' style='position: relative; width: 100%;'>
            <noscript>
                <a href='#'>
                    <img alt='Financial Markets' src='https://public.tableau.com/static/images/Fi/FinancialMarkets_17280507711200/FinancialMarkets/1_rss.png' style='border: none' />
                </a>
            </noscript>
            <object class='tableauViz' style='display:none;'>
                <param name='host_url' value='https%3A%2F%2Fpublic.tableau.com%2F' />
                <param name='embed_code_version' value='3' />
                <param name='site_root' value='' />
                <param name='name' value='FinancialMarkets_17280507711200/FinancialMarkets' />
                <param name='tabs' value='no' />
                <param name='toolbar' value='yes' />
                <param name='static_image' value='https://public.tableau.com/static/images/Fi/FinancialMarkets_17280507711200/FinancialMarkets/1.png' />
                <param name='animate_transition' value='yes' />
                <param name='display_static_image' value='yes' />
                <param name='display_spinner' value='yes' />
                <param name='display_overlay' value='yes' />
                <param name='display_count' value='yes' />
                <param name='language' value='en-US' />
            </object>
        </div>
        <script type='text/javascript'>
            var divElement = document.getElementById('viz1773385905398');
            var vizElement = divElement.getElementsByTagName('object')[0];
            vizElement.style.width = '100%';
            vizElement.style.height = (divElement.offsetWidth * 0.73) + 'px';
            var scriptElement = document.createElement('script');
            scriptElement.src = 'https://public.tableau.com/javascripts/api/viz_v1.js';
            vizElement.parentNode.insertBefore(scriptElement, vizElement);
        </script>
    </div>
    <p class="text-[#8a9a9b] text-xs text-center mt-3 font-mono">Interactive — hover over any element to explore the data. <a href="https://public.tableau.com/app/profile/tamasszabo/viz/FinancialMarkets_17280507711200/FinancialMarkets" target="_blank" class="text-[#4a8e91] hover:underline">Open full screen on Tableau Public →</a></p>
</div>

---

## 🚀 How to get started

If you've never taken part, it's easier to start than you think:

1. Go to **[makeovermonday.co.uk](https://www.makeovermonday.co.uk/)** and download the current week's dataset.
2. Open Tableau Public (free) and build something in under two hours.
3. Publish to your Tableau Public profile.
4. Share it on LinkedIn or X with the hashtag **#MakeoverMonday**.

That's the whole process.

<div class="p-6 bg-[#3c6e71]/5 border-l-4 border-[#3c6e71] rounded-r-2xl my-8">
    <h4 class="text-white font-bold mb-2">💡 One rule I follow</h4>
    <p class="text-[#b0bfc0] text-sm">I never look at other people's submissions <em>before</em> I build mine. The moment you see someone else's elegant solution, your brain stops exploring and starts copying. Protect your creative process: publish first, browse second.</p>
</div>

---

## 🔑 The takeaway

Tableau Public gave me the stage. Figma gave me the blueprint. Coolors gave me the palette. Makeover Monday gave me the **repetitions**.

You don't get good at data visualization by reading about it. You get good by doing it weekly, on real data, in public, under a deadline you set yourself, and then looking honestly at the gap between your viz and the best submissions.

That gap closes faster than you'd expect, as long as you keep showing up.

<div class="not-prose mt-12 p-8 bg-[#3c6e71]/5 border border-[#3c6e71]/20 rounded-3xl text-center space-y-4">
    <h3 class="text-white font-bold text-xl">The Toolkit Series continues</h3>
    <p class="text-[#b0bfc0] text-sm">Tableau Public → Figma → Coolors → Makeover Monday — the full practice stack, one post at a time.</p>
    <a href="/blog/" class="inline-block bg-[#3c6e71] hover:bg-[#4a8e91] text-white font-bold px-6 py-3 rounded-xl transition-all text-sm uppercase tracking-widest">
        See All Posts →
    </a>
</div>

<div class="not-prose mt-12 grid grid-cols-1 md:grid-cols-2 gap-6">

<!-- Community CTA -->
<div class="p-8 bg-[#3c6e71]/5 border border-[#3c6e71]/20 rounded-3xl space-y-4">
    <p class="text-[#4a8e91] font-black text-xs uppercase tracking-widest">Join the Challenge</p>
    <h3 class="text-white font-bold text-xl leading-snug">Try Makeover Monday yourself</h3>
    <p class="text-[#b0bfc0] text-sm">Every Monday, a new dataset. Free, open to everyone, and the best Tableau practice I know of.</p>
    <a href="https://www.makeovermonday.co.uk/" target="_blank"
       class="inline-block border border-[#3c6e71] text-[#4a8e91] hover:bg-[#3c6e71] hover:text-white font-bold px-6 py-3 rounded-xl transition-all text-sm uppercase tracking-widest">
        makeovermonday.co.uk →
    </a>
</div>

<!-- Tableau profile CTA -->
<div class="p-8 bg-[#3c6e71]/10 border border-[#3c6e71]/40 rounded-3xl space-y-4">
    <p class="text-[#4a8e91] font-black text-xs uppercase tracking-widest">My Work</p>
    <h3 class="text-white font-bold text-xl leading-snug">See the full archive</h3>
    <p class="text-[#b0bfc0] text-sm">Every Makeover Monday viz I've published — plus executive dashboards, sport analytics, and more on Tableau Public.</p>
    <a href="https://public.tableau.com/app/profile/tamasszabo/vizzes" target="_blank"
       class="inline-block bg-[#3c6e71] hover:bg-[#4a8e91] text-white font-bold px-6 py-3 rounded-xl transition-all text-sm uppercase tracking-widest">
        View Tableau Profile →
    </a>
</div>

</div>
