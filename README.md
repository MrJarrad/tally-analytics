# Tally

Cookieless website analytics in development, for understanding how a site performs and deciding what to improve.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="images/tally-1.png">
  <img src="images/tally-1.webp" alt="Tally’s dashboard, moving from the overview to a comparison of two periods">
</picture>

Tally shows how many people visit, where they come from, which pages they land on and what they do next. You can see traffic in real time, compare periods, break down results by device or campaign, and track events and goals. For a closer look, follow visitor journeys, see how far people read or where they leave a funnel, and compare first- and last-click attribution for enquiries.

- **Recommendations.** Tally shows what’s worth fixing first, the figures behind it and three sketches for how to address it. Mark an edit and it compares the relevant measure before and after. When there’s too little data to judge, it says so.

  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="images/tally-4.png">
    <img src="images/tally-4.webp" alt="A page before and after a change, and what the change did">
  </picture>

- **Showcases.** A full-screen walkthrough plays the week back over the site’s own pages, with visits drawn as strokes. Clients and teams can see how visitors read a page, what changed and what’s worth looking at next.

  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="images/tally-thing.png">
    <img src="images/tally-thing.webp" alt="Tally playing a week of visits back as a showcase, ending on what a change did">
  </picture>

- **Connections.** Search Console and Google Ads put search and campaign data alongside visits and enquiries. Claude can read supported reports through MCP.

A small JavaScript tracker sends data to Cloudflare Workers and D1. The dashboard uses React and Tailwind CSS, with WebGL for Showcases. Tally is live on [jarrad.design](https://jarrad.design), uses no cookies and never stores IP addresses.

The pictures use sample data. The code is private. See my other projects on [my profile](https://github.com/MrJarrad).
