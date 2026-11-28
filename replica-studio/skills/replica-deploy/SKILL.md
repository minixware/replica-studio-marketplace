---
name: replica-deploy
description: >-
  Ships an app clone live on the user's own domain: a preflight gate (tests
  green, parity must-haves done, rebrand sweep clean, listing linted, legal
  pages up), production database and env vars, the host, DNS records for the
  domain and for email, Stripe live mode, OAuth redirects, monitoring, and
  mobile builds to TestFlight and Play. Use when the user says "deploy it",
  "ship it", "put it live", "connect my domain", "go to production",
  "publish the app", or after replica-launch. 中文触发：部署上线、发布到我的域名、接域名、上生产环境、发布正式版、把应用放到线上。
---

# replica-deploy

本技能来自 replica-studio 插件，为纯分析/写作流程，无需外部脚本。
工作根目录：当前会话的工作区。文中 `replica/recon.md`、`replica/screens/` 等
均相对该目录，等价于 `$PWD/replica/...`。跨技能调用按技能名，不用斜杠命令。

Reads everything in `replica/`. Writes `replica/deploy.md` (the checklist in
`preflight.md` in this folder, filled in).

## The rules

- **Nothing goes live without the user's go.** Show the preflight results and
  ask.
- **The user buys and signs in.** Claude never buys a domain, enters a card,
  types a password or pastes a live key. Claude writes the exact DNS records,
  env var names and commands; the user does the account steps.
- **Not until it is rebranded.** The sweep must be clean. No exceptions.

## Step 1: preflight

Run every check and paste the results into `deploy.md`:

```bash
npx playwright test                                                  # replica-test
# 调用技能 replica-diff 执行 parity.py（输入 replica/features.csv，检查 must-have 完成度）
# 调用技能 replica-brand 执行 sweep.py（输入 replica/brand.json，退出码必须为 0）
# 调用技能 replica-launch 执行 listing.py（输入 replica/launch/listing.json，上架时执行）
npm run build                                                        # production build passes
```

（预检工具已内联在各自技能中，按技能名调用即可，无固定安装路径。域名、DNS 与商店账号由用户本人在注册商与开发者后台操作；WorkBuddy 环境下也可改用 sites / cloud-service 技能完成托管与发布。）

Plus by hand: no open S1 or S2 bugs, privacy policy and terms pages live
(listing every processor), cookie banner if you use non-essential cookies in
the EU or UK, account deletion works, the favicon, titles and OG image are
yours.

Any failure stops the deploy. Say which and why.

## Step 2: production services

- A **separate production project** for the database (never the dev one),
  backups on, migrations run by the deploy, not by hand.
- Env vars set in the host for production, matching `.env.example`. Live
  keys only here.
- **Stripe**: switch to live mode, recreate products and prices, add the
  production webhook endpoint and its signing secret, test one real
  purchase and refund it.
- **OAuth**: add the production domain to every provider's redirect URIs and
  authorised origins. Google scopes that need verification must be approved,
  or only test users can sign in.
- **Email**: the sending domain verified with the provider.

## Step 3: host and domain

Default: Vercel for Next.js (Netlify, Cloudflare Pages, Fly or Render
otherwise). Connect the repo so `main` deploys and pull requests get preview
URLs.

The domain, after the user buys it at any registrar:

| record | name | value |
| --- | --- | --- |
| A | @ | the host's apex IP (Vercel: shown in the domain settings) |
| CNAME | www | the host's target (Vercel: `cname.vercel-dns.com`) |
| TXT | @ or a subdomain | the host's verification value, if asked |

Email DNS from the email provider: SPF (TXT), DKIM (CNAME or TXT), and a
DMARC record starting at `v=DMARC1; p=none; rua=mailto:you@yourdomain` then
tightened to `quarantine` once reports are clean. Without these, your
confirmation emails go to spam.

Pick one canonical host (apex or www) and redirect the other. HTTPS is
automatic on the hosts above; check it.

## Step 4: watch it

Error tracking (Sentry or the host's), uptime checks on the home page and the
core flow's API, logs kept, analytics (a privacy-friendly one avoids the
cookie banner), and an alert to the user's email or phone. Then do the core
flow on the live site yourself, and ask the user to do it on their phone.

## Step 5: mobile, if there is an app

Expo: `eas build` then `eas submit` to TestFlight and Play internal testing.
Native: archive in Xcode, upload to App Store Connect; Gradle bundle to Play
Console. The user owns the developer accounts ($99 a year for Apple, $25 once
for Google). Beta first, then review with the listing from replica-launch.

## Output

`replica/deploy.md` with every check and its result, the live URL, the DNS
records set, and what to watch in the first week. The clone is now an app
with your name on it.

## 附：随技能附带的模板

下列模板已随插件分发，直接复制到工作区的对应路径即可；无需查找插件安装目录。


目标路径 `replica/deploy.md`：

```markdown
# Deploy checklist: {{your app}}

Date: {{YYYY-MM-DD}}  Commit: {{sha}}  Go from user: {{yes / not yet}}

## Preflight (all must pass)

- [ ] e2e suite green: {{n passed / n}}
- [ ] no open S1 or S2 bugs
- [ ] parity: all must-haves done ({{n/n}}), feature score {{n}}
- [ ] rebrand sweep clean (`sweep.py` exit 0)
- [ ] store listing passes (`listing.py` exit 0), if shipping to stores
- [ ] production build passes
- [ ] privacy policy and terms live, every processor listed
- [ ] account deletion works
- [ ] favicon, titles, OG image, emails, app icon are yours

## Production

- [ ] separate production database, backups on, migrations in the deploy
- [ ] env vars set (names match .env.example)
- [ ] Stripe live: products, prices, webhook endpoint + secret, one real purchase refunded
- [ ] OAuth redirect URIs and origins include the production domain
- [ ] Google OAuth verification approved (if using sensitive scopes)
- [ ] email sending domain verified

## Domain

- [ ] A @ -> {{value}}
- [ ] CNAME www -> {{value}}
- [ ] SPF, DKIM, DMARC set
- [ ] canonical host chosen, the other redirects
- [ ] HTTPS valid

## Watch

- [ ] error tracking
- [ ] uptime checks
- [ ] analytics
- [ ] core flow done on the live site, desktop and phone
```
