# Awesome Web Performance Budget Overview

⚡️Articles, Websites, Tools and Case Studies to implement performance budget to a website. (PR 's welcomed)

[🏠 Home](/README.md) · [🔥 Feed](https://www.trackawesomelist.com/pajaydev/awesome-web-performance-budget/rss.xml) · [📮 Subscribe](https://trackawesomelist.us17.list-manage.com/subscribe?u=d2f0117aa829c83a63ec63c2f&id=36a103854c) · [❤️  Sponsor](https://github.com/sponsors/theowenyoung) · [😺 pajaydev/awesome-web-performance-budget](https://github.com/pajaydev/awesome-web-performance-budget) · ⭐ 132 · 🏷️ Front-End Development

[ [Daily](/content/pajaydev/awesome-web-performance-budget/README.md) / [Weekly](/content/pajaydev/awesome-web-performance-budget/week/README.md) / Overview ]

---

# Awesome Web Performance Budget [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of articles, tools and case studies for setting, enforcing and monitoring web performance budgets.

A **performance budget** is a set of limits on the things that affect how fast your site feels, such as page weight, load timings or Lighthouse scores. Your team agrees not to exceed these limits. Budgets turn performance into a shared, measurable goal. Your build or CI can enforce them, so regressions get caught before they ship.

| Budget type      | What it limits          | Example                                  |
| ---------------- | ----------------------- | ---------------------------------------- |
| Quantity-based   | Asset size or count     | JavaScript ≤ 170 KB compressed on mobile |
| Milestone timing | User-centric metrics    | LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1     |
| Rule-based       | Scores from audit tools | Lighthouse performance score ≥ 90        |

**New to performance budgets?** Read *Performance budgets 101* under Articles, pick limits with the *Performance Budget Calculator*, then enforce them with one of the build and CI tools.

## Contents

*   [Learn](#learn)
    *   [Articles](#articles)
    *   [Videos](#videos)
    *   [Books](#books)
    *   [Case Studies](#case-studies)
    *   [Blogs](#blogs)
    *   [Podcasts](#podcasts)
*   [Tools](#tools)
    *   [Build and CI Tools](#build-and-ci-tools)
    *   [Measurement Tools](#measurement-tools)
    *   [Monitoring](#monitoring)
    *   [Bundle Analyzers](#bundle-analyzers)
    *   [Website Analyzers](#website-analyzers)

## Learn

### Articles

*   [Performance budgets 101](https://web.dev/articles/performance-budgets-101) - What a budget is and how to start setting one.
*   [Your first performance budget](https://web.dev/articles/your-first-performance-budget) - Define your first performance budget in a few simple steps.
*   [Incorporate performance budgets into your build process](https://web.dev/articles/incorporate-performance-budgets-into-your-build-tools) - Enforce budgets with webpack, bundlesize and Lighthouse.
*   [Start Performance Budgeting](https://addyosmani.com/blog/performance-budgets/) - Addy Osmani's guide to choosing metrics and setting budgets.
*   [JavaScript Start-up Performance](https://medium.com/reloading/javascript-start-up-performance-69200f43b201) - Why JavaScript parse and compile cost matters, by Addy Osmani.
*   [Can You Afford It?: Real-world Web Performance Budgets](https://infrequently.org/2017/10/can-you-afford-it-real-world-web-performance-budgets/) - Alex Russell on deriving budgets from real devices and networks.
*   [How to Make a Performance Budget](https://web.archive.org/web/20230224133739/http://v3.danielmall.com/articles/how-to-make-a-performance-budget/) - Dan Mall's step-by-step approach to building a budget (archived).
*   [Setting a Web Performance Budget](https://web.archive.org/web/20241110185738/https://www.invisionapp.com/inside-design/setting-a-web-performance-budget/) - InVision's Inside Design guide to setting a budget (archived).
*   [Web Performance Budget: How to Set Up, Calculate, and Apply](https://uxify.com/blog/web-performance-budget-guide/) - End-to-end guide from choosing metrics to applying the budget.
*   [Performance as Design](https://bradfrost.com/blog/post/performance-as-design/) - Brad Frost on treating performance as an essential design feature.
*   [Front-end Performance for Web Designers and Front-end Developers](https://csswizardry.com/2013/01/front-end-performance-for-web-designers-and-front-end-developers/) - Harry Roberts' primer on front-end performance fundamentals.
*   [How Angular CLI Budgets Saved My Day](https://medium.com/dailyjs/how-did-angular-cli-budgets-save-my-day-and-how-they-can-save-yours-300d534aae7a) - Implementing performance budgets in Angular projects.
*   [Impact of Page Weight on Load Time](https://paulcalvano.com/2018-07-02-impact-of-page-weight-on-load-time/) - Paul Calvano's HTTP Archive analysis of how page weight affects load time.
*   [How to improve the Core Web Vitals of a front-end app](https://vuetelemetry.com/articles/improve-core-web-vitals) - What LCP, INP and CLS measure and concrete fixes to stay inside a budget, SPA included.

### Videos

*   [Concept of Performance Budget](https://www.youtube.com/watch?list=PLYo5nh8xQFpkwsu9QNlCpPGkmCCuTTWDJ\&v=yqejmZrtmNg) - Performance budgets explained by Tim Kadlec.
*   [Implementing Performance Budgets](https://www.youtube.com/watch?v=vVlpCmK1l5k) - #AskChrome Live session on using budgets to prevent regressions.
*   [Design Decisions Through the Lens of a Performance Budget](https://vimeo.com/108328247) - Making smarter design decisions from the start of a project so the site performs well.
*   [Revisiting Performance Budgets](https://www.youtube.com/watch?v=cnr3CJwpaps) - Tammy Everts at performance.now() 2022 on what makes budgets work in practice.

### Books

*   [Designing for Performance](https://designingforperformance.com/) - Lara Hogan's book on weighing aesthetics and speed, free to read online.
*   [Web Performance Warrior](https://www.oreilly.com/library/view/web-performance-warrior/9781492048114/) - Andy Still on building performance into your development process.

### Case Studies

*   [WPO Stats](https://wpostats.com/) - Case studies and experiments showing the impact of web performance on user experience and business metrics.
*   [Zillow's Performance Budget](https://www.zillow.com/engineering/bigger-faster-more-engaging-budget/) - How Zillow uses performance budgeting.
*   [Netflix: Shipping Less JavaScript](https://medium.com/dev-channel/a-netflix-web-performance-case-study-c0bcde26a9d9) - A Netflix web performance case study.
*   [Pinterest PWA](https://medium.com/dev-channel/a-pinterest-progressive-web-app-performance-case-study-3bd6ed2e6154) - A Pinterest Progressive Web App performance case study.
*   [Tinder PWA](https://medium.com/@addyosmani/a-tinder-progressive-web-app-performance-case-study-78919d98ece0) - A Tinder Progressive Web App performance case study.
*   [Twitter Lite](https://medium.com/@paularmstrong/twitter-lite-and-high-performance-react-progressive-web-apps-at-scale-d28a00e780a3) - Building a high-performance React PWA at scale.
*   [Treebo PWA](https://medium.com/dev-channel/treebo-a-react-and-preact-progressive-web-app-performance-case-study-5e4f450d5299) - A React and Preact PWA performance case study.
*   [The Telegraph: Creating a Web Performance Culture](https://medium.com/the-telegraph-engineering/improving-third-party-web-performance-at-the-telegraph-a0a1000be5) - Improving third-party performance at The Telegraph.
*   [Casper.com: Self-hosting Optimizely](https://medium.com/caspertechteam/we-shaved-1-7-seconds-off-casper-com-by-self-hosting-optimizely-2704bcbff8ec) - How Casper shaved 1.7 seconds off load time.
*   [Smashing Magazine](https://www.smashingmagazine.com/2014/09/improving-smashing-magazine-performance-case-study/) - Improving Smashing Magazine's web performance.
*   [BBC: Cutting the Mustard](https://responsivenews.co.uk/post/18948466399/cutting-the-mustard) - How BBC News served a lean core experience to every browser.

### Blogs

*   [Web Performance Calendar](https://calendar.perfplanet.com/) - Yearly advent calendar of web performance articles, a favorite of speed geeks.

### Podcasts

*   [Chasing Waterfalls](https://web.archive.org/web/20241208004024/https://chasingwaterfalls.io/) - Conversations with people making the web faster, hosted by [Tim Kadlec](https://timkadlec.com/) (archived).
*   [ShopTalk Show](https://shoptalkshow.com/) - A podcast about building websites that often covers performance.

## Tools

### Build and CI Tools

*   [Lighthouse Budgets](https://web.dev/articles/use-lighthouse-for-performance-budgets) - Set a performance budget with [Lighthouse](https://developer.chrome.com/docs/lighthouse/overview/) and automate it with [Lighthouse Bot](https://web.dev/articles/using-lighthouse-bot-to-set-a-performance-budget).
*   [webpack Performance Hints](https://webpack.js.org/configuration/performance/) - Built-in webpack warnings or errors when assets exceed size limits.
*   [Size Limit (⭐7.1k)](https://github.com/ai/size-limit) - Calculate the real cost to run your JS app or library and fail the pull request if it exceeds the limit.
*   [bundlesize (⭐4.5k)](https://github.com/siddharthkp/bundlesize) - Keep your bundle size in check.
*   [size-plugin (⭐1.7k)](https://github.com/GoogleChromeLabs/size-plugin) - Track compressed webpack asset sizes over time.
*   [pr-bot (⭐183)](https://github.com/GoogleChromeLabs/pr-bot) - Compare your base branch with a pull request and report size differences.
*   [rollup-plugin-size-snapshot (⭐165)](https://github.com/TrySound/rollup-plugin-size-snapshot) - Track Rollup bundle sizes and treeshakability.
*   [grunt-perfbudget (⭐842)](https://github.com/tkadlec/grunt-perfbudget) - Grunt task for performance budgeting with WebPageTest.
*   [pwmetrics (⭐1.2k)](https://github.com/paulirish/pwmetrics) - CLI for collecting Lighthouse metrics and asserting budgets (no longer maintained).
*   [Import Cost](https://marketplace.visualstudio.com/items?itemName=wix.vscode-import-cost) - VS Code extension that shows the size of imported packages inline.

### Measurement Tools

*   [Performance Budget Calculator](https://www.performancebudget.io/) - Calculate a performance budget for your site.
*   [WebPageTest](https://www.webpagetest.org/easy) - Run lab tests from real browsers, devices and locations.
*   [SpeedCurve](https://www.speedcurve.com/) - Synthetic and real-user monitoring with budget alerts.
*   [sitespeed.io](https://www.sitespeed.io/) - Open source toolset to monitor and measure your site's performance.
*   [Yellow Lab Tools](https://yellowlab.tools/) - Online test to help speed up heavy web pages.
*   [lightest](https://lightest.app/) - Visualize your web performance against competitors.
*   [Perf Track](https://perf-track.web.app/) - Track framework performance at scale.
*   [SpokesX Video Bitrate Calculator](https://www.spokesx.com/tools/video-bitrate-file-size-calculator) - Free browser calculator for video payload budgets, bitrates, and codec file sizes without uploading files.

### Monitoring

*   [Perfume.js](https://zizzamia.github.io/perfume/) - Tiny web performance monitoring library that reports field data to your analytics tool.
*   [Falco (⭐762)](https://github.com/theodo/falco) - Open source dashboard to monitor, analyze and optimize your websites.

### Bundle Analyzers

*   [Bundlephobia](https://bundlephobia.com/) - Find the cost of adding an npm package to your bundle.
*   [webpack-bundle-analyzer (⭐13k)](https://github.com/webpack/webpack-bundle-analyzer) - Visualize webpack bundle contents as an interactive, zoomable treemap.
*   [Rollup Visualizer (⭐2.4k)](https://github.com/btd/rollup-plugin-visualizer) - Visualize and analyze your Rollup bundle to see which modules take up space.
*   [bundle-buddy](https://bundle-buddy.firebaseapp.com/) - Find source code duplication across your JavaScript chunks.
*   [Parcel Bundle Visualiser (⭐269)](https://github.com/gregtillbrook/parcel-plugin-bundle-visualiser) - Parcel plugin to visualise bundle contents.
*   [Disc](http://hughsk.io/disc/) - Visualise the module tree of Browserify bundles and track down bloat.
*   [lasso-analyzer (⭐4)](https://github.com/pajaydev/lasso-analyzer) - Analyze and visualise bundles created by Lasso.
*   [analyze-css (⭐695)](https://github.com/macbre/analyze-css) - CSS selector complexity and performance analyzer.

### Website Analyzers

*   [Lighthouse Metrics](https://lighthouse-metrics.com/) - Run Lighthouse tests from multiple locations at once.
*   [dxsrc Site Check](https://dxsrc.org/tools/check/) - Test your website in more than 90 tools (web-based and free).
*   [PageGuard](https://pageguard.org) - Free website health scanner that measures Core Web Vitals and suggests action plans. No signup required.
*   [Screpy](https://screpy.com/) - Track Core Web Vitals and page-speed changes across monitored pages.
*   [Betterloop](https://betterloopai.com/check) - Free website checker that ranks fixes and shows mobile and desktop PageSpeed Insights results. No signup required.

## Contributing

Contributions are welcome! Please read the [contribution guidelines](https://github.com/pajaydev/awesome-web-performance-budget/blob/master/README.md/CONTRIBUTING.md) first.

