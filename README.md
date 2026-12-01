# Awesome status pages  [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)

Awesome list of status pages opensource software, online services, and public status pages of major internet companies.

> [!WARNING]
> **Contribution rules. Read them before you open a pull request or an issue.**
>
> **1. No AI agents.** Pull requests and issues created by AI agents, bots, or coding assistants (Claude Code, Cursor, Copilot, Codex, Devin, and similar tools) are not accepted. They are closed without review. The author gets a permanent ban, and the proposed project or service will not be considered. No exceptions.
>
> **2. No commercial services.** New commercial products are not accepted: SaaS status page builders, uptime monitoring services, freemium and paid tools. A free tier, a trial, or an "open-core" edition does not make a product open source. The [Services](#services) section is closed for new entries.
>
> **3. Only two kinds of entries are accepted:**
> * **Open source software.** The full source code is public under an [OSI-approved license](https://opensource.org/licenses), and you can self-host the software without a paid account. "Source-available" licenses, open-core products, and SaaS products with a public repository do not qualify.
> * **Official public status pages.** A link to the status page that a company runs for its own product or infrastructure, for example `status.example.com`. Third-party aggregators, mirrors, and monitors of other companies' services are not accepted.
>
> **4. Quality.** AI-generated ("AI slop") projects are not reviewed until at least 3 months after their first release, sometimes longer. A project that adds nothing unique compared to the entries already on the list will most likely not be added.
>
> These rules exist because of the fast-growing volume of AI spam and low-quality AI-generated projects. Human contributors are always welcome.


### Table of Contents

* [Opensource](#opensource)
* [Services](#services)
* [Public Status Pages](#public-status-pages)
* [Hosting and Cloud](#hosting-and-cloud)

## Opensource
* [AIWatch](https://github.com/bentleypark/aiwatch) - Open-source dashboard for monitoring third-party AI services (31 services including Claude, OpenAI, Gemini, Mistral, Groq) with reliability scoring, incident analysis, and Discord/Slack alerts. Built on Cloudflare Workers + KV. Live demo at https://ai-watch.dev. AGPL-3.0.
* [aPulse](https://github.com/ybouane/aPulse) - A One-File Nodejs Server Status Monitoring Tool.
* [Cachet](https://cachethq.io/) - Laravel based status page system for everyone. [3.x coming soon](https://github.com/cachethq/cachet/discussions/4342).
* [Checkmate](https://github.com/bluewave-labs/Checkmate) (previously "BlueWave Uptime") - Checkmate is an open-source, self-hosted monitoring tool built with React.js, Node.js, and MongoDB, designed to track server uptime, response times, and incidents in real-time, featuring a modern UI. Additionally, Checkmate supports E-mail, Webhook, Discord and Slack notifications and has a multi-language frontend.
* [ClearStatus](https://github.com/weeblrpress/clearstatus/) - Hugo-based status page, supports Netlify. Supports events from Github, Gitlab or any git repo with markdown.
* [ciao](https://github.com/brotandgames/ciao) - checks HTTP(S) URL endpoints for a HTTP status code (or errors on the lower TCP stack) and sends a notification on status change via E-Mail or Webhooks.
* ~~[Corestats](https://github.com/jayfk/statuspage)~~ - *(Discontinued / Un-Supported)*
* [cState](https://github.com/cstate/cstate) - Simple, dev friendly, and free to host (Netlify & GitHub Pages)
* [dish](https://github.com/savla-dev/savla-dish) - Simple and fast socket checker written in Go, can be integrated with a Telegram bot
* [django-statusboard](https://github.com/edigiacomo/django-statusboard/) - Django status page application with browser and REST interface.
* [Fettle](https://github.com/mehatab/fettle) - An open-source, GitHub-powered status page project utilizing GitHub Pages, Actions, and Issues for real-time updates and incident management.
* [Gatus](https://github.com/TwinProduction/gatus) - Automated service health dashboard
* [GitHub Status Page](https://github.com/Bullrich/Status-Page) - GitHub powered status page utilizing GitHub Actions to fetch metrics, issues to generate report incidents and GitHub pages for hosting.
* [health](https://codeberg.org/ppatrzyk/health) - Self-hosted uptime monitoring for apps and cron jobs. Config as code. Single docker image with PostgreSQL dependency. Written in Elixir.
* [health_check](https://github.com/ianheggie/health_check) - Simple health check of Rails app for use with uptime checking sites like newrelic and pingdom
* [health-monitor-rails](https://github.com/lbeder/health-monitor-rails) - A Rails plugin which provides a health checking and monitoring API of various services and application aspects
* [HertzBeat](https://github.com/dromara/hertzbeat) - An open source, real-time monitoring system with agentless, cluster, prometheus-compatible, custom and status page.
* [Issue Status](https://github.com/tadhglewis/issue-status) - Simple, modern and flexible status page
* [Kardio](https://github.com/tmobile/kardio) - Simple Health Status Tool with Rich UI for Services deployed on Kubernetes and other platforms.
* ~~[LambStatus](https://lambstatus.github.io)~~ *(Discontinued / Un-Supported)*
* [Monitoror](https://monitoror.com/) - monitoring wallboard
* [MOSSboard](https://github.com/lanbugs/mossboard) - MOSSBoard is a self-hosted, Docker-based status page that monitors and displays the operational state of your services, built with python and vuejs.
* ~~[Okazanta](https://github.com/okazanta/Okazanta-legacy)~~ *(Discontinued / Un-Supported)*
* [OneUptime](https://oneuptime.com/product/status-page) - OneUptime public and private status pages
* [OpenStatus](https://www.openstatus.dev) - Opensource uptime monitoring with status pages with hosted service
* [Pagetron](https://github.com/agrrh/pagetron) - Status page generator, based on Prometheus, designed to be deployed to Kubernetes clusters
* [Server-Status](https://github.com/Pryx/server-status)
* [StashBoard](http://www.stashboard.org/) - Python, for Google App Engine (*Deprecated*)
* [Static status](https://github.com/Cyclenerd/static_status) - Bash script to generate a static status page
* [statping-ng](https://github.com/statping-ng/statping-ng) - Actively maintained fork of [statping/statping](https://github.com/statping/statping)
* [Statsig's Status Page](https://github.com/statsig-io/statuspage) - A simple, pure html/js, zero-dependency status page powered by GitHub Pages and Actions.
* ~~[Statusfy](https://marquez.co/statusfy)~~ *(Discontinued / Un-Supported)*
* [StatusOK](https://github.com/sanathp/statusok)
* [Statusphere](https://github.com/metoro-io/statusphere) - Api-first status page aggregator
* [Statusy](https://www.statusy.dev/) - Open source Statuspage aggregator
* ~~[statuspage](https://github.com/darkpixel/statuspage)~~ - Simple self-hosted open source status page site written in Django (inspired by [Cachet](https://cachethq.io/)) *(Discontinued)*
* [Staytus](https://staytus.co/)
* [status-page](https://github.com/rails-engine/status-page) - Mountable status page for your Rails application, to check Cache, Redis, Sidekiq
* ~~[Status-Page](https://github.com/Status-Page/Status-Page)~~ *(Discontinued)*
* [Statusimo](https://github.com/EvotecIT/Statusimo) - A PowerShell module that is able to generate a status page entirely from PowerShell.
* [Tinystatus](https://github.com/bderenzo/tinystatus) - A tiny static status page generator (written in pure shell)
* [Upptime](https://github.com/upptime/upptime) - monitor and status page powered by GitHub
* ~~[Uptimon](https://github.com/RatherLogical/Uptimon) - A PHP powered status page/monitoring solution.~~ *(Looks like project removed or set to private)*
* [Uptime-Kuma](https://github.com/louislam/uptime-kuma) - A self-hosted monitoring tool like "Uptime Robot".
* [Uptimepage](https://uptimepage.dev) - Rust-based self-hosted monitoring and public status pages. Auto-opened incidents and IaC via Terraform, REST API and MCP.
* [Peekaping](https://github.com/0xfurai/peekaping) - A self-hosted uptime monitoring with real-time dashboard, multi-channel notifications, status pages, and analytics.
* [Vigil](https://github.com/valeriansaliou/vigil) - Microservices Status Page. Monitors a distributed infrastructure and sends alerts (Slack, SMS, etc.).
* [WM Website Status](https://gitlab.com/WEB-Manufaktur/website-status-php-script) - A straightforward PHP script designed for monitoring the status and latency of multiple domains.
* [Workers Status Page](https://github.com/eidam/cf-workers-status-page) - Cloudflare Workers (completely on the edge) powered monitoring & status page.
* [UptimeFlare](https://github.com/lyc8503/UptimeFlare) - Another monitoring & status page completely powered by Cloudflare Workers & Pages.
* [Kener](https://kener.ing/) - A SvelteKit + Node.js status page with incident management.
* [YASP](https://yasp.io) - Yet Another Status Page based on Next.JS and Payload CMS. SMTP and Twilio integrations. One-click hostable on Vercel.
- [KubeStellar Console](https://github.com/kubestellar/console) — Multi-cluster Kubernetes management console with built-in cluster health dashboards; provides real-time status monitoring across cloud and edge Kubernetes deployments.

## Services
* [AdminLabs Statuspage](https://www.adminlabs.com/status-page/)
* [AI Status](https://ai-status.app) - Status of 9 AI APIs (OpenAI, Anthropic, Gemini, DeepSeek, Mistral, Groq and more) on one page: a keyless ping to each API endpoint every minute, shown next to the official status page. 90-day uptime history, web push alerts, 8 languages. Free, no sign-up.
* [Alerty Monitoring](https://www.alerty.ai) - APM & monitoring for your app and the services it depends on, with agents that help you debug.
* [API Status Check](https://apistatuscheck.com) - Real-time status monitoring for 188+ third-party APIs (OpenAI, Stripe, AWS, GitHub, etc.) with free dashboard and alert tiers
* [APIStatus.watch](https://apistatus.watch) - Status page aggregator for 110+ developer APIs and cloud services, with incident history, free email alerts, RSS feeds and embeddable status badges.
* [AppBeat Monitoring](https://www.appbeat.io/) - uptime monitoring with integrated status page
* ~~[Asserted.io](https://asserted.io) - uptime tests written in Mocha~~ *(Discontinued)*
* [Odown](https://odown.io) - Public Status Pages with built-in monitoring for websites and APIs
* [Better Stack](https://betterstack.com/status-page) - Uptime monitoring, on-call alerting, and status pages
* [Checkly](https://www.checklyhq.com) - API & E2E monitoring platform
* ~~[Chirp](https://getchirp.dev) - Monitoring and status pages for indie hackers and small teams, with uptime checks, incident management, and email notifications~~ *(Discontinued)*
* [Cronitor.io](https://cronitor.io/status-pages) - Status Pages with built-in monitoring for websites, APIs, cron jobs and heartbeats.
* [Drumbeats.io](https://drumbeats.io/) - Status pages and incident management for cron, heartbeat, HTTP, and uptime monitors. 
* [FlareWarden](https://flarewarden.com/status-pages) - Status pages with incident management, maintenance windows, and built-in multi-region uptime monitoring. Free tier available.
* [FreshStatus](https://www.freshworks.com/statuspage/)
* [Garmingo Status](https://garmingo.com/status) - Uptime monitoring and status pages for websites, APIs, ...
* [OneUptime](https://oneuptime.com/product/status-page) - OneUptime public and private status pages
* [HeartBeat.pm](https://heartbeat.pm) - Uptime monitoring (http,tcp,udp,ssl) with flexible alerting rules, heartbeats, status page
* [HetrixTools](https://hetrixtools.com) - uptime monitoring for ips and websites with an integrated status page
* [Hexadecimal](https://tryhexadecimal.com) - uptime & certificate monitoring and hosted status pages
* [Hund](https://hund.io/)
* [Hydrozen.io](https://hydrozen.io/) - Uptime monitoring with built in fast Statuspages & Analytics.
* [Hyperping](https://hyperping.com) - Public & private status pages with built-in uptime monitoring, on-call scheduling and incident updates.
* [IsDown.app](https://isdown.app) - Status page aggregator for all cloud dependencies, uptime monitoring, and internal, and private status pages.
* [Incident.io](https://incident.io) - Incident management, on-call alerting, and public, customer, and private status pages.
* [Instatus](https://instatus.com) - Free online service with a static & customizable page.
* [IncidentHub](https://incidenthub.cloud/) - Status page aggregator monitoring SaaS and Cloud providers/
* ~~[LambStatus](https://lambstatus.github.io/)~~ *(Discontinued / Un-Supported)*
* [Layeredy Uptime](https://layeredy.com/uptime) - Uptime monitoring and status-pages
* [LIVCK](https://livck.com) - Monitoring with private/public statuspage
* [NixStats](https://nixstats.com/) - service for servers, web, log and blacklists monitoring
* [Noticely](https://noticely.io/) - Hosted status pages with multi-region support – EU hosted
* [OnlineOrNot](https://onlineornot.com) - hosted public/private status pages with integrated uptime monitoring for websites and APIs
* [PageCalm](https://pagecalm.com) - Hosted status pages for small teams with AI-written incident updates.
* [PageFate.com](https://pagefate.com) - free online service with customisable design
* [PagerDuty Status Pages](https://www.pagerduty.com/platform/business-ops/status-pages/)
* [Pagerly](https://pagerly.io) - Oncalls and Incidence response with custom domain hosted status pages and uptime monitoring
* [PingPong](https://pingpong.one) - incident management, uptime & certificate monitoring and hosted status pages
* [Phare](https://phare.io/products/uptime/status-pages) - Uptime monitoring, alerts, incidents, analytics, and status pages
* [Rootly](https://rootly.io) - incident response platform with status pages built-in
* [Runframe](https://runframe.io) - On-call alerting, incident management, and public/private status pages
* [Pulsetic](https://pulsetic.com/) - create status pages & incident management reports and keep your visitors updated
* [Sematext Cloud](https://sematext.com/status-pages-and-incidents/) - public & private status pages with incidents, uptime metrics and charts offered as part of Sematext Synthetics
* [Middleware](https://middleware.io/product/synthetic-monitoring/) - track performance of API and webpages with real-time alerts and uptime monitoring
* [Sorry™](https://www.sorryapp.com)
* [Spork Status Pages](https://sporkops.com) - Status pages with custom domains, auto-incidents from uptime monitoring, and webhook/RSS notifications.
* [Squadcast](https://www.squadcast.com) - On-Call & SRE platform with StatusPages built-in
* [Status.io](https://status.io)
* [StatusCast](https://statuscast.com/)
* [StatusGator](https://statusgator.com/) - Status page aggregator with public and private status pages and website monitoring
* [whatbroke.today](https://whatbroke.today) - Aggregates status pages from cloud services. Telegram alerts, RSS feed, JSON API.
* [StatusHub](https://statushub.com/) - Communicate downtime with APIs, web-hooks, and automation
* [StatusKeeper](https://statuskeeper.com/)
* [StatusKit](https://statuskit.com/)
* [StatusList](https://statuslist.app) - Hosted status pages, uptime monitoring and debug tools in one dashboard.
* [Statuspage.io](https://www.statuspage.io) - online service from Atlassian
* [Statuspagebuddy](https://www.statuspagebuddy.com) - Free status pages for indie developers. 60-second setup, zero config.
* [Statuspal](https://statuspal.io) - Hosted status pages & monitoring.
* ~~[Statusy](https://statusy.co) *(Discontinued)*~~
* [StatusSight](https://statussight.com/) - status page aggregator for monitoring third-party services and APIs.
* [StatusRay](https://statusray.com) - Status Pages ( Public & Private ) with built-in Website Monitoring.
* [StatusTicker](https://statusticker.com) - Aggregated service provider incident and outage monitoring
* [TaskCall](http://taskcallapp.com/) - Offers status page along with incident response management.
* [UpDown.io](https://updown.io/) - uptime monitoring with flexible status with rest api
* [UpReport](https://up.report/free-status-page) - Free status page, uptime monitoring, and alerting for early-stage products
* [Uptime.com](https://uptime.com) - Website Monitoring, Status Pages (Private & Public) and Incident Management.
* [Uptime Robot](https://uptimerobot.com/)
* [Uptimeify.io](https://uptimeify.io) - Website and API monitoring with hosted status pages to visualize service uptime and performance.
* [UptimeToolbox](https://www.uptimetoolbox.com/) - Website/Server monitors with status pages.
* [Uptimia](https://www.uptimia.com/) - Website monitoring, on-call alerting with status pages.
* [Uptrack](https://uptrack.app) - Uptime monitoring with 30s free checks, consecutive-check alert confirmation, hosted status pages, and a built-in MCP server for AI agents.
* [WebGazer](https://www.webgazer.io) - Uptime monitoring, cron job monitoring and hosted status pages.
* [Xitoring](https://xitoring.com) - Uptime monitoring, Server monitoring, built-in hosted status pages.
* [DownForAI](https://downforai.com) - Status page aggregator for AI services with real-time monitoring of 800+ AI tools and APIs (OpenAI, Anthropic, Gemini, Groq, Midjourney, etc.). Free public API and SVG status badges.

## Public Status Pages
* [Absurd Design](https://status.absurd.design/) - Absurd Design status
* [Adobe System Status](https://status.adobe.com/) - Adobe services status
* [Akamai Status](https://cloudharmony.com/status-for-akamai) - Akamai Service Status
* [Amplitude status page](https://status.amplitude.com/) - Digital optimisation system status page
* [Anthropic](https://status.claude.com/) - Service status for Anthropic's services (such as Claude/Claude Code).
* [Atlassian cloud dashboard](https://status.atlassian.com/) - status page of Atlassian cloud services and public websites
* [Apple Developer Status](https://developer.apple.com/system-status/) - status page of Apple Developer services ecosystem
* [Apple Support System Status](https://www.apple.com/support/systemstatus/) - Apple support status
* [AppsFlyer](http://status.appsflyer.com/) - Apps Flyer (marketing app) support status
* [BambooHR](https://status.bamboohr.com/) - BambooHR status page
* [BigQuery](https://status.cloud.google.com/) - BigQuery status page
* [Bluesky](https://status.bsky.app) - Status page for Bluesky social network
* [Box Status](https://status.box.com/) - Box.net status page
* [Cloudflare Status](https://www.cloudflarestatus.com/) - Cloudflare System Status
* [CloudFront Status](https://cloudharmony.com/status-of-cdn-for-aws) - Amazon CloudFront Service Status
* [Crowdin](https://status.crowdin.com/) - CrowdIn status page
* [Datadog Status](https://status.datadoghq.com/) - the status of Datadog.
* [Designmodo Status](https://status.designmodo.com/) - the status of Designmodo.
* [DigitalOcean Status](https://status.digitalocean.com/) - DigitalOcean Status page
* [Discord App Status](https://discordstatus.com/) - Discord App (video conferencing & audio conferencing) status page
* [Dropbox Status](https://status.dropbox.com/) - Dropbox service status page
* [Epic Games Status](https://status.epicgames.com/) - Epic Status page
* [Facebook for Business Status](https://status.fb.com/) - Facebook platform status page
* [Facebook Platform Status](https://developers.facebook.com/status/dashboard/) - Facebook platform status page
* [Fastly Status Page](https://status.fastly.com/) - Fastly Status
* [GitHub Status API](https://status.github.com/api) - GitHub status using REST API
* [GitHub Status](https://status.github.com/) - GitHub status page
* [GitLab System Status](https://status.gitlab.com) - GitLab status page
* [Google Ads](https://ads.google.com/status/publisher/) - Google Ads status page
* [Google Search](https://status.search.google.com) - Google Search status page
* [Google Workspace Status](https://www.google.com/appsstatus) - Google Workspace (formerly G Suite) online status page
* [Grammarly](https://status.grammarly.com/) - Grammarly status page
* [Heroku Status](https://status.heroku.com/) - Heroku status page
* [HiBob](https://status.hibob.io/) - HiBob (HRIS systemm) status page
* [HubSpot](https://status.hubspot.com/) - HubSpot status page
* [Humanity](https://humanity.status.io/) - Humanity status page
* [Jitterbit](https://trust.jitterbit.com/) - JitterBit Page status page
* [Linear](https://linearstatus.com) - Linear status page
* [LucidApp](https://trust.jitterbit.com/) - LucidChart status page
* [Mail.ru cloud Status](https://status.mcs.mail.ru/) - Mail.ru Cloud Solutions status page
* [Microsoft Advertisement Status](https://status.ads.microsoft.com/) - Microsoft Advertisement status page
* [Microsoft Office365 Status](https://status.office365.com/) - Microsoft Office365 status page
* [Odoo](https://www.saashub.com/odoo-status) - Odoo Status page on 3rd-party page
* [Okta](https://status.okta.com/) - Okta public status page
* [OpenAI Status](https://status.openai.com/) - OpenAI's home for real-time and historical data on system performance
* [Paypal Status Page](https://www.paypal-status.com/product/production)
* [Pinterest Status Page](https://www.pintereststatus.com/)
* [Rackspace System Status](https://status.rackspace.com/) - Rackspace hosting and services status page
* [Revolut](https://www.revolut.com/system-status/) - Revolut neobanking service
* [reddit Status](https://www.redditstatus.com/) - reddit Social Media status page
* [Repetiti Status](https://status.repetiti.com/) - Repetiti 3d Printer Management Service status page
* [Salesforce Status](https://status.salesforce.com/) - Salesforce service availability and performance for Salesforce products.
* [Sematext Status](https://status.eu.sematext.com/ui/statuspages) - Sematext EU Status Page
* [Skype Status](https://support.skype.com/en/status/) - Microsoft Skype Status page
* [Slack Status](https://status.slack.com/) - Slack, chat platform, status page
* [Squdcast Status](https://status.squadcast.com/) - Squadcast Incident Management & Incident Response Status
* [Steam Status (Unofficial)](https://steamstat.us/) - Steam status page. Popular, but unofficial; Valve doesn't have an official page.
* [Stripe Status](https://status.stripe.com/) - Stripe system status page
* [Sumsub](https://status.sumsub.com/) - SumSub status page
* [Sony PlayStation](https://status.playstation.com/) - Sony PlayStation status page
* [Taskade](https://status.taskade.com/) - Taskade status page
* [Tailscale](https://status.tailscale.com/) - Tailscale status page
* [Trakt](https://status.trakt.tv) - Trakt status page
* [Twitter API Status](https://api.twitterstat.us/) - Twitter API status page
* [Udemy](https://status.udemy.com/) - Udemy status page
* [Vkontakte platform status](https://vk.com/dev.php?method=health) - Vkontakte (Russian based major social network) status page
* [WebGazer service status](https://status.webgazer.io) - WebGazer status page
* [Wikimedia status](https://www.wikimediastatus.net/) - Wikimedia status page
* [Wikipedia Frontend Monitoring](https://grafana.wikimedia.org/d/000000479/frontend-traffic?orgId=1) - Grafana based status page replacement for Wikipedia
* [Wispbyte Service Status](https://wispbyte.com/status) - Status page for all Wispbyte services and hosting regions/nodes.
* [Zendesk Status](https://status.zendesk.com/) - Zendesk status page
* [Zoom Cloud Status](https://status.zoom.us/) - Zoom (videoconferencing) status page
* [Wordnik](https://status.wordnik.com/) - Wordnik public status page based on MD and JSON files hosted on Github updated regularly by bot
  
## Hosting and Cloud
* [Alibaba Cloud](https://status.alibabacloud.com/) - Alibaba Cloud status page
* [AWS](https://status.aws.amazon.com/) - AWS status page
* [Cloudways](https://status.cloudways.com) - Cloudways status page
* [DigitalOcean](https://status.digitalocean.com) - DigitalOcean status page
* [DomaiNesia](https://www.domainesia.com/status) - DomaiNesia status page
* [Google Cloud](https://status.cloud.google.com/) - Google Cloud status page
* [Hetzner Online](https://status.hetzner.com/) - Hetzner Online status page
* [Hostinger](https://statuspage.hostinger.com) - Hostinger status page
* [Kinsta](https://status.kinsta.com) - Kinsta status page
* [Linode](https://status.linode.com) - Linode status page
* [Microsoft Azure](https://status.azure.com/en-us/status) - Microsoft Azure status page
* [Netlify](https://www.netlifystatus.com/) - Netlify status page
* [Oracle Cloud](https://ocistatus.oraclecloud.com/) - Oracle Cloud status page
* [OVHcloud](https://www.status-ovhcloud.com) - OVHcloud status page
* [Rackspace](https://status.apps.rackspace.com) - Rackspace status page
* [Scaleway](https://status.scaleway.com/) - Scaleway status page
* [UpCloud](https://status.upcloud.com) - UpCloud status page
* [Vercel](https://www.vercel-status.com/) - Vercel status page
* [Vultr](https://status.vultr.com) - Vultr status page
* [Workspace ONE](https://status.workspaceone.com) - VMware Workspace ONE status page
* [Yandex.Cloud](https://status.cloud.yandex.ru/) - Yandex.Cloud status page
