# Tally

Cookieless website analytics that show you what to improve.

![Tally showing the most useful thing to fix first, with a sketch of the page beside it](images/what-to-fix.png)

Tally follows what happens between someone arriving on a site and getting in touch. You can see how far people read, where they leave a funnel, and which sources first brought them to the site or brought them back before an enquiry.

When it finds an issue worth looking at, it shows the evidence and sketches three ways to address it. Mark a change and it compares the relevant measure before and after, or says when there haven’t been enough visits to tell.

A full-screen Showcase plays the week back over the site’s own pages, with visits drawn as strokes. It gives clients and teams something to look at together, from how a page was read to what’s worth fixing next. Search Console and Google Ads bring search and campaign data alongside on-site behaviour, and Claude can read supported reports through MCP.

![The overview, with visitors, visits and page views above a chart of one change over time](images/overview.png)

The tracker is under 2 KB, so it adds very little to the pages it measures. It uses no cookies and never stores IP addresses, and the code that tells visitors apart changes every month. Issues are picked by fixed rules rather than an AI model, so each one can be traced back to its figures. Tally runs on Cloudflare Workers and D1, with a dashboard in React and Tailwind CSS and Showcases drawn in WebGL. It’s live on [jarrad.design](https://jarrad.design).

The pictures here use sample data, and the code is private. See my other tools on [my profile](https://github.com/MrJarrad).
