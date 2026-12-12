# Portfolio Website Presentation Script

下面是一份可以直接用于录制的视频脚本。正常语速约 4 分钟。网站整体部分尽量快速浏览，Website Analytics 和 RevealJS 页面各保留约 1.5 分钟。

## Slide 1 · Yushan Huang

**建议时间：5–10 秒**

Hello, my name is Yushan Huang. This is my digital marketing and analytics portfolio website. In this presentation, I will briefly introduce the website, explain its design, and show how the analytics and RevealJS pages support the portfolio.

## Slide 2 · Website purpose and audience

**建议时间：20 秒**

The main audience for this website is prospective employers and collaborators. I designed the site to answer three questions quickly: what I can do, what I have worked on, and how I turn analysis into a useful marketing decision. My positioning combines digital marketing, analytics, and clear communication.

## Slide 3 · Website structure

**建议时间：10 秒**

The navigation follows a simple path. Home introduces my profile. About gives more context about my background. Portfolio shows my projects. Website Analytics explains the measurement plan. Skills, Resume, and Presentation provide additional evidence of my work.

## Slide 4 · Design philosophy

**建议时间：15 秒**

The design uses a calm, evidence-first visual system. Deep teal creates structure and trust. Dusty blue and light blue provide emphasis and softer surfaces. I also used large headings, clear spacing, responsive layouts, descriptive image text, and reduced-motion support so the site is easier to scan and use.

## Slide 5 · Home and About

**建议时间：15 秒**

The Home page gives visitors a quick introduction, shows my main positioning, and provides direct links to my work and resume. The About page adds my portrait, current work, education, and working approach. I put personal context before the detailed projects so visitors understand who is presenting the work.

## Slide 6 · Portfolio and Resume

**建议时间：15 秒**

The Portfolio page organizes projects by digital marketing and analytics. The featured CEP case study presents my current work on CALIPER, human benchmarking, and AO3 robustness analysis for personalization evidence. The Resume page keeps the full PDF available both in the browser and as a download.

## Slide 7 · Website Traffic Analytics

**建议时间：1 minute 15 seconds**

This is the Website Traffic Analytics page. It defines how I would evaluate whether the portfolio is reaching and helping its intended audience.

The first question is where visitors come from. I would review source, medium, campaign, landing page, and device information. The second question is which pages earn attention. I would compare page views, engagement, and useful actions on the main portfolio pages. The third question is whether visitors reach evidence of my skills, such as the CEP case study, the Resume, or the Presentation page.

The page uses GA4 as the measurement platform and GTM for event implementation. Planned events include `page_view`, CTA clicks, resume downloads, and a future `form_start` event. At this stage, I am showing a measurement plan rather than invented traffic numbers. Before publishing results, I would test consent behavior, campaign attribution, duplicate events, and privacy. Names, email addresses, and free-text content would not be sent to analytics.

## Slide 8 · RevealJS and technical build

**建议时间：1 minute 15 seconds**

This page is the RevealJS presentation page. I created the slides from a QMD source file and used Quarto to render the source into HTML. The final site can then be published through GitHub Pages.

The presentation uses the same teal and blue color system as the rest of the website. I also used editable tables, Mermaid flowcharts, responsive CSS, and clear section labels to make the information easier to follow. The workflow is reproducible because I edit the source file and render it again, instead of manually changing a static slide image.

The technical design also supports the portfolio itself. The website uses Quarto pages, shared CSS, reusable project layouts, and responsive rules that change multi-column content into a single column on smaller screens.

## Slide 9 · Closing takeaway

**建议时间：10 秒**

Overall, this website presents me as someone who can connect marketing context, research evidence, analytics implementation, and clear communication. Thank you for visiting my portfolio.

## Recording reminders

- 网站整体部分快速浏览，不需要逐字读完每个页面。
- 在 Slide 7 停留在 Website Analytics 页面，重点讲三个问题、GA4/GTM 和隐私边界。
- 在 Slide 8 展示 RevealJS 页面和流程图，说明 QMD、Quarto、HTML 和 GitHub Pages 的关系。
- 目标总时长约 4 分钟。
