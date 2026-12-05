# Email vendors on their free tiers

Research for [#2](https://github.com/raghav-hranker/cohort-5-project/issues/2) (map: [#1](https://github.com/raghav-hranker/cohort-5-project/issues/1)). Sources were read on 2026-12-05. This compares vendors and names a shortlist. It does not pick one; the pick is [#6](https://github.com/raghav-hranker/cohort-5-project/issues/6).

Terms: a **Notification** is a one-to-one transactional email. An **Announcement** is a bulk email, such as a new course or a sale.

Constraints: hosted only, email only, free tier for now.

Repo note: the brief refers to `app/lib/mailer.server.ts` (`MailTransport { send({to, subject, body}): Promise<void> }`, plus a Postmark transport) and `GLOSSARY.md`. Neither file exists on `origin/main` as of b741ddd. "Fits `MailTransport`" below means the vendor has an HTTP API or Node SDK that can send one message from `{to, subject, body}` in a single awaited call. All six vendors can.

## Comparison

| | Postmark | Resend | Amazon SES | SendGrid | Mailgun | Brevo |
|---|---|---|---|---|---|---|
| **Free tier** | 100 emails/mo, no overages [P1] | Transactional: 3,000/mo with a cap of 100/day. Marketing: 1,000 contacts/mo [R1] | No SES-specific free quota. New AWS accounts get up to $200 in credits, on a free plan that lasts 6 months; credits expire after 12 months [S1] | **None.** 60-day trial at 100/day, once per account [G1][G2] | 100 emails/day, 1 domain, 1-day log retention [M1] | 300 emails/day after the account is approved for sending [B1] |
| **Permanent or trial** | Permanent: "never expires or runs out" [P1] | Permanent (no expiry stated) [R1] | Effectively a trial, because credits run out. After that, $0.10 per 1,000 emails [S1] | Trial. Sending stops after 60 days [G2] | Permanent. The FAQ describes only paid-plan trials [M1] | Permanent [B1] |
| **Cheapest paid plan** | $15/mo for 10k emails [P1] | $20/mo for 50k emails, no daily cap [R1] | Pay as you go [S1] | From $19.95/mo [G1] | $15/mo for 10k emails [M1] | Starter, about €7–9/mo; exact price varies by region [B1] |
| **Transactional and bulk kept apart** | Yes. Transactional and Broadcast message streams use separate IP pools ("do not mix ... including IP ranges") [P2] | Separate products: the `/emails` API and Broadcasts, each with its own quota [R1]. IP separation on shared plans was not verified | Split yourself with configuration sets. Dedicated IPs cost $24.95/IP/mo [S1][S4] | Not assessed (no free tier) | Not stated. Split with subdomains or tags; IP pools come with paid plans (not verified) | Separate products for transactional and campaigns [B3]. IP-level separation was not verified |
| **ToS on Announcements** | Broadcast covers "product updates, digests, ToS notices". Spam is the only use Postmark says it excludes. Customers are manually vetted [P2] | Explicit opt-in. Opt-outs honoured within 7 days. No purchased lists. Complaints must stay under 0.08% and bounces under 4% [R4] | You must tick a box agreeing to send only to people who explicitly asked for email, and declare Marketing or Transactional, before leaving the sandbox [S2] | — | "Clear, explicit and provable" consent. Unsubscribe link in every marketing email. No third-party lists. Complaints ≤0.08%, unsubscribes ≤1.4% [M3] | Not fetched (the help centre returned 403) |
| **Unsubscribe handling** | On Broadcast streams Postmark adds a one-click link and the `List-Unsubscribe` / `List-Unsubscribe-Post` headers. Each stream has its own suppression list, so an Announcement unsubscribe does not block Notifications [P3][P4] | Broadcasts: an unsubscribe placeholder gives a hosted flow, with Topics for per-type opt-out. `/emails` sends: you add the link and the headers yourself [R1][R2] | Subscription management: contact lists and topics, a hosted preference page, and automatic `List-Unsubscribe` headers. Requires Easy DKIM and a single recipient per send [S3] | — | `%unsubscribe_url%` and an optional automatic footer. Unsubscribes, bounces and complaints are suppressed per domain [M2]. One-click header not verified | Adds a `List-Unsubscribe` header to **every** email, Notifications included. Only Enterprise can swap it for `List-Help`. Blocklists for unsubscribes, complaints and bounces [B2][B3] |
| **Bounce and complaint webhooks** | Bounce, spam complaint and subscription-change webhooks, plus a Suppressions API [P4] | `email.bounced`, `email.complained`, `suppression.added`, `contact.topics.updated`. 1 endpoint on Free [R1][R3] | Bounce, Complaint and Subscription events through SNS or EventBridge, not plain HTTP. Needs AWS wiring [S4] | — | Yes, including an unsubscribe webhook [M1][M2] | `hard_bounce`, `spam`, `unsubscribed`, `blocked` [B4] |
| **Templates** | Hosted templates and an editor on every plan [P1] | Hosted templates sent as `template: {id, variables}`, or send our own HTML. React Email support [R5] | Hosted templates through the API (no editor) [S4] | — | Not on Free or Basic; they start at Foundation [M1] | Hosted templates and an editor [B1] |
| **DNS setup effort** | DKIM TXT plus Return-Path CNAME (not re-verified) | SPF/MX on a send subdomain plus DKIM TXT (not re-verified) | 3 Easy DKIM CNAMEs, optional custom MAIL FROM, then a production-access request with a reply in up to 96 h [S2] | — | SPF, DKIM, MX and tracking CNAME (not re-verified). Unsubscribe also needs DNS [M2] | Verification TXT, DKIM and DMARC (not re-verified) |
| **Lock-in** | Low for plain sends. Medium if we use hosted templates or stream suppressions | Low for `/emails`. Medium if we use Broadcasts, Contacts or Topics as the subscriber store | Low for sends. Medium-high if we use contact lists and the SNS/EventBridge plumbing | — | Low to medium | Medium-high: the CRM, contacts and campaigns are the product |
| **Bundling / digest (note only)** | None built in; Postmark lists "digests" as Broadcast content [P2] | None built in | None built in | — | None built in | Campaign tool, not digests |

All six offer SPF/DKIM-authenticated sending from a custom domain. DMARC is a DNS record we publish ourselves at the domain, whichever vendor we choose.

## Fit at Cadence's volume

- **Postmark**: 100 emails a month covers development and very little else. Notifications and Announcements share that 100. The free tier is a test tier, and real use means $15/mo. It has the cleanest model for our split: two streams with separate IPs, and per-stream suppressions, so an unsubscribe from Announcements never blocks a refund Notification. The stream-limit row in the pricing table is ambiguous: it reads "Up to 30 / 15 / 30 / Unlimited" across Free, Basic, Pro and Platform [P1].
- **Resend**: the most usable free tier for Notifications (3,000/mo, 100/day). Broadcasts have a separate free allowance of 1,000 contacts. One webhook endpoint on Free is enough: bounces, complaints and suppressions can all go to it. Notifications sent through `/emails` need our own unsubscribe link and headers.
- **Amazon SES**: the cheapest at scale ($0.10 per 1,000) and has the best built-in topic subscription management. It has no lasting free tier, only credits. It also has the most setup: an AWS account, the sandbox and a production-access request, and SNS or EventBridge between SES and our HTTP endpoint.
- **SendGrid**: out. The free plan was retired in 2025, and sending stops after a 60-day trial [G1][G2].
- **Mailgun**: 100/day free is workable for Notifications. It has no hosted templates on Free, keeps logs for 1 day, and its AUP sets the strictest consent-proof bar for Announcements.
- **Brevo**: the largest free allowance (300/day). It is a marketing CRM with a transactional API, so Announcements are its strength. Free emails carry the "Sent with Brevo" footer, because removing it is a paid feature [B1]. The forced `List-Unsubscribe` header on Notifications means a Student could unsubscribe from refund emails [B2].

## Shortlist (no pick)

1. **Resend**: the best free tier for Notifications today, with a modern HTTP API and Node SDK that map one-to-one onto `MailTransport`. Broadcasts and Topics cover Announcements. Trade-offs: we own unsubscribe handling on `/emails` sends, IP separation between the two kinds of mail on the free tier is not documented, and a 100/day cap could bite on a busy day.
2. **Postmark**: the best structural fit (separate streams and IPs, per-stream suppression, and a hosted one-click unsubscribe for Broadcasts), and the transport already exists in the code. Trade-off: the free tier is 100 emails a month, so in practice it is a $15/mo vendor. It is not a marketing tool either: we keep the subscriber lists in SQLite.
3. **Amazon SES** (or **Brevo** if we want a large free allowance and a marketing UI). SES has the lowest long-run cost and real topic-based subscription management, at the price of AWS setup and no lasting free tier. Brevo offers 300/day for free, but its branding footer and forced unsubscribe header on transactional mail count against it.

## Not verified

- Brevo pricing and help-centre pages: the help centre returned 403, so Brevo figures come from its pricing-page FAQ text and search snippets of brevo.com pages. Brevo's acceptable-use terms on bulk mail were not read.
- Resend and Mailgun: whether transactional and bulk mail go out on separate IPs on free or shared plans.
- Postmark: the per-plan stream limits (the table is ambiguous), and whether the free tier includes Broadcast streams. The table suggests it does.
- Mailgun: one-click `List-Unsubscribe-Post` support. The tracking page does not mention it.
- SendGrid: the pricing page redirects in a loop. Its Marketing Campaigns page still advertises a free plan, which contradicts the retirement notice [G2]. The notice is treated as authoritative.
- Exact DNS records for each vendor were not re-checked this session (the "not re-verified" cells).
- Node SDK package names (`postmark`, `resend`, `@aws-sdk/client-sesv2`, `mailgun.js`, `@getbrevo/brevo`) are from prior knowledge and were not fetched. Every vendor has a documented HTTP send endpoint either way.

## Sources

- [P1] Postmark pricing: https://postmarkapp.com/pricing
- [P2] Postmark message streams: https://postmarkapp.com/message-streams
- [P3] Postmark List-Unsubscribe header: https://postmarkapp.com/support/article/1299-how-to-include-a-list-unsubscribe-header ; Broadcast unsubscribe requirement: https://postmarkapp.com/support/article/1217-why-broadcasts-require-an-unsubscribe-link
- [P4] Postmark Subscription Change webhook: https://postmarkapp.com/developer/webhooks/subscription-change-webhook ; Message Streams API: https://postmarkapp.com/developer/api/message-streams-api
- [R1] Resend pricing: https://resend.com/pricing
- [R2] Resend unsubscribe list: https://resend.com/docs/dashboard/audiences/managing-unsubscribe-list
- [R3] Resend webhook events: https://resend.com/docs/dashboard/webhooks/event-types
- [R4] Resend acceptable use: https://resend.com/legal/acceptable-use
- [R5] Resend templates: https://resend.com/docs/dashboard/templates/introduction
- [S1] SES pricing: https://aws.amazon.com/ses/pricing/
- [S2] SES sandbox and production access: https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html
- [S3] SES subscription management: https://docs.aws.amazon.com/ses/latest/dg/sending-email-subscription-management.html
- [S4] SES event publishing: https://docs.aws.amazon.com/ses/latest/dg/monitor-using-event-publishing.html
- [G1] Twilio SendGrid Email API pricing: https://www.twilio.com/en-us/products/email-api/pricing
- [G2] SendGrid free plan retirement: https://www.twilio.com/en-us/changelog/sendgrid-free-plan ; 60-day trial: https://support.sendgrid.com/hc/en-us/articles/35270136965403-Overview-of-60-Day-Free-Trial-Plans-for-New-SendGrid-Accounts
- [M1] Mailgun pricing: https://www.mailgun.com/pricing/
- [M2] Mailgun tracking and unsubscribes: https://documentation.mailgun.com/docs/mailgun/user-manual/tracking-messages/
- [M3] Mailgun acceptable use policy: https://www.mailgun.com/legal/aup/
- [B1] Brevo pricing (FAQ text and the "No Brevo logo" feature): https://www.brevo.com/pricing/
- [B2] Brevo List-Unsubscribe FAQ: https://help.brevo.com/hc/en-us/articles/19100260472850-FAQs-About-list-unsubscribe-and-list-help-headers-in-emails ; What is a transactional email: https://help.brevo.com/hc/en-us/articles/7922954371858-What-is-a-transactional-email
- [B3] Brevo blocklisted contacts: https://help.brevo.com/hc/en-us/articles/5311015528594-View-your-blocklisted-contacts-unsubscriptions-complaints-hard-bounces
- [B4] Brevo transactional webhooks: https://developers.brevo.com/docs/transactional-webhooks
