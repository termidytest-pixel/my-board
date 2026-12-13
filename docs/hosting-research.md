# Hosting research: free static hosting for My Board

My Board is plain HTML, CSS and JavaScript with no build step, so any static host works.
Checked on 2026-12-12. Every fact comes from the provider's own pages, linked in each row.

| Provider | Free plan price | Own domain on free plan | Main limits on the free plan | Sources |
| --- | --- | --- | --- | --- |
| GitHub Pages | Free with GitHub Free for a public repository. The pages read give no price; they say a site published from a private repository is unpublished when an account goes from GitHub Pro to GitHub Free, so a private repository needs a paid plan. | Yes: apex domain, `www` or any subdomain. No number limit stated. | Published site at most 1 GB. Soft bandwidth limit of 100 GB a month. Soft limit of 10 builds an hour (not for a custom GitHub Actions workflow). Deployments time out after 10 minutes. One user site per account, one site per repository. Not allowed as a free host for an online business, e-commerce or commercial SaaS. | [Limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits), [What is GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages), [Custom domains](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/about-custom-domains-and-github-pages) |
| Netlify | Free plan: $0, "You'll never be charged for the Free plan." | Yes, custom domains with SSL on every plan. | 300 credits a month with a hard limit, no top-up and no rollover. Bandwidth costs 20 credits per GB and each production deploy 15 credits, so 300 credits is about 15 GB, or about 20 deploys, if spent on one thing only (our sums, not Netlify's). Deploy previews and branch deploys are not metered. 1 build at a time, up to 500 projects. | [Pricing](https://www.netlify.com/pricing/), [Credit-based plans](https://docs.netlify.com/manage/accounts-and-billing/billing/billing-for-credit-based-plans/credit-based-pricing-plans/) |
| Cloudflare Pages | Free plan. The limits page has a "Free" column; the pages read show no price in dollars. | Yes, up to 100 custom domains per project. An apex domain must be added to Cloudflare as a zone (nameservers); a subdomain can use a CNAME. | 500 builds a month, 1 at a time, 20-minute build timeout. Up to 20,000 files per site, 25 MiB per file. 100 projects per account. No bandwidth limit stated. | [Limits](https://developers.cloudflare.com/pages/platform/limits/), [Custom domains](https://developers.cloudflare.com/pages/configuration/custom-domains/) |
| Vercel (Hobby) | Hobby plan: $0 a month. | Yes, up to 50 domains per project. | 100 GB Fast Data Transfer a month. 100 deployments a day, 200 projects. Over a limit, the feature stops until 30 days have passed; Hobby cannot buy extra usage. A Hobby project cannot connect to Git repositories owned by a Git organization. | [Pricing](https://vercel.com/pricing), [Hobby plan](https://vercel.com/docs/plans/hobby), [Limits](https://vercel.com/docs/limits) |
| GitLab Pages | Free tier: $0, no credit card required; Pages is in every tier at no extra cost. | Yes, up to 150 custom domains per site; domain verification required. | Site at most 1 GB. 400 CI/CD compute minutes a month per top-level group (the site is published by a CI job). 10 GiB storage per project. GitLab's shared runners need card details; your own runners do not. No server-side code such as PHP. | [Pages](https://docs.gitlab.com/user/project/pages/), [Custom domains](https://docs.gitlab.com/user/project/pages/custom_domains_ssl_tls_certification/), [GitLab.com settings](https://docs.gitlab.com/user/gitlab_com/), [Pricing](https://about.gitlab.com/pricing/) |

## Notes

- GitHub Pages does not state its price on the pages read; "free for a public repository" is drawn from what the
  custom domains page says about downgrading to GitHub Free.
- Netlify's pages do not say what happens to a live site once the 300 credits run out, only that the limit is "hard".
- Cloudflare's pages do not state a price in dollars for the Pages free plan, nor a bandwidth limit.
- Vercel's pages read do not state whether Hobby is for personal use only; check Vercel's terms before using it
  for anything commercial.
- Limits change often: check the linked pages again before choosing.
