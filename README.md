<p align="center">
  <img src="https://tako.software/logo-horizontal.svg" alt="TAKO" height="50" />
</p>

# TAKO

**TAKO is the Owned Business Suite: complete business infrastructure a company buys once and runs on its own server, or has hosted in Europe.** It replaces most of the subscription software a company pays for today. CRM, email, calendar, team chat, video meetings, e-signature, invoicing and ERP, HR, maps and a web shop run in one product, on your server, under your control.

**You buy it once and get the source code.** Install it, run it, and change any function, process, workflow or part of the architecture to fit how your company works. No per-seat fees and no vendor deciding what you may customise. Your data stays on the server you chose and leaves it only through services you connect yourself, such as an AI model or a mail provider.

**For business owners:** replace a stack of monthly SaaS bills with one system you own, with unlimited users and your data in your own hands.

**For IT partners:** give your clients an alternative to US subscription platforms. Deploy it on their infrastructure or yours, adapt it to their processes, and keep the customer relationship. See [Partners](https://tako.software/partners).

[tako.software](https://tako.software) | [Pricing](https://tako.software/pricing) | [Status](https://tako.software/status) | [Self hosting guide](https://tako.software/docs/self-hosting) | [AI connector guide](https://tako.software/docs/mcp-connector) | [Partners](https://tako.software/partners) | [Privacy](https://tako.software/privacy)

This README is published to the public repository from Fintery's private source repository. It has three parts: a short overview, a technical due diligence part, and an engineering reference with the dated history. File paths in the technical parts refer to the private source repository. Statements are checked against the code on 29 November 2026; where something could not be checked, it says so.

## Contents

1. [Overview](#overview): what TAKO is, components, pricing, languages, support, partners, licence, recent updates
2. [Technical due diligence](#technical-due-diligence): architecture, hosting, data and tenancy, permissions, security, privacy, APIs, quality, licences, known limits
3. [Engineering reference](#engineering-reference): features in detail, operations, API reference, integrations, deployment
4. [History](#history): dated record of what shipped

---

# Overview

## What TAKO is

- **Data ownership.** You can buy TAKO once and run it on your own server with unlimited users and the source code, or have TAKO host it. Either way it is the same software.
- **Self hosting or hosted.** Hosted instances run on a dedicated EU server. Self hosted instances install with one command on an Ubuntu or Debian server.
- **An AI connector.** TAKO runs an MCP server, so Claude and other MCP clients can read and work with your records under your own role and your workspace's limits.
- **Built for Europe.** The app speaks English, German, Spanish and French, and covers European invoicing formats (XRechnung, ZUGFeRD, DATEV export).

**Who it is for:** small and mid sized sales teams, agencies and service businesses in Europe that want one product for customers, deals, mail, meetings and paperwork, and want to decide where their data lives.

## Components

Seven rows in the table below are components sold on their own (CRM, ERP, Chat, Signing, HR, Geo and the Shop, as `SELF_SERVE` in `backend/catalogue_core.py` lists them). The other rows are capabilities included with them and have no price of their own. Each sold component can be bought once or hosted per seat (see [Pricing](#pricing)).

| Component | How it is sold | What it does today |
|-----------|----------------|--------------------|
| **CRM, with Calendar** | Sold component. The Calendar is included in the CRM. | Leads, contacts, companies and deals on pipelines; tasks; files, with AI documents as a category in Files; reports and forecasts; CSV import and export; roles and permissions; web forms. AI lead scoring and web researched enrichment. The Calendar has day, week, month, agenda and year views, bookings, working hours and colleagues' calendars. |
| **Chat** | Sold component. Meetings are licensed together with it. | Team chat with channels, threads, files, search, direct messages, guests from outside and phone notifications. Add from TAKO puts a file of the Files library (as a copy) or a document (as a link) into a message without leaving the conversation. Can run with or without the CRM. |
| **Meetings (TAKO video)** | Included with Chat (the licence components chat and meetings are granted together). | Video meetings on TAKO's own video server, started from a deal, company or contact, with invitations, guests by link, roles, consent before recording (agreed before entering, with an Always record setting per meeting and a Not recording warning for hosts), and transcripts and summaries on the record. |
| **Signing** | Sold component, on sale only while its switches are on (off by default in the code). | Send a PDF to one to five signers who sign in turn through an emailed link, without a TAKO account. Templates with placed fields, automatic reminders, signing from a deal or quote. |
| **HR** | Sold component. | Employees, documents, onboarding, an org chart and hiring (jobs, candidates and a hiring funnel), behind its own access fence so HR files are not visible to the rest of the workspace. |
| **Geo** | Sold component. | A map of your people and companies, with offline city lookup from the GeoNames dataset, so no location text leaves your server. |
| **ERP** | Sold component. Basic invoicing is free and never sold. | A product catalogue with stock per product and variant, quotes, sales orders (standard, framework and call-offs), traded packs with weights, lots with best before dates and goods receipts, partial deliveries that ship from their lots, with packages, GS1 pallet labels (SSCC), delivery notes and CMR freight letters, invoices (XRechnung and ZUGFeRD) that can bill several deliveries at once, expenses and DATEV export. A product is a record of its own: custom fields, up to 12 pictures shared with the Shop, the deals interested in it and a CSV export. |
| **Shop** | Sold component, on sale only while its switches are on (off by default in the code; on at tako.software since 30 November). | Checkout, payments into the merchant's own provider account, orders, shipping, discounts and legal pages, with public storefront pages for each shop; several shops per workspace. |
| **Email** | Included capability, no price of its own. | A native inbox over IMAP and SMTP: shared mailboxes, conversations, search, saved views, follow up detection, and drafts that wait for one tap. |
| **Campaigns** | Included capability, no price of its own. | Email campaigns with an editor, AI drafting, unsubscribe handling and delivery tracking per recipient, plus campaigns as events, webinars or outbound waves that follow people through stages. A Social planner opens a calendar of social posts across campaigns, with AI suggestions, approval and a record of the manual publication, and a campaign finances card compares budget and spend with revenue won. |
| **AI connector (MCP)** | Included capability, no price of its own. | A remote MCP server at `https://tako.software/api/mcp`, signed in with OAuth. It does what the person may do in the app, under their role, in pages of up to 1,000 rows. Deleting and bulk writes are on by default and owners can limit or switch them off. Files go in by `tako_upload_file` (up to about 3 MB) or, for larger local files, by `tako_begin_upload`, a PUT to a one time address valid 15 minutes, and `tako_finish_upload`; `tako_share_file` creates a tracked share link and is held by the workspace's AI send setting. `tako_get_product` reads a product with its own fields, its pictures and the deals interested in it. Guide: [tako.software/docs/mcp-connector](https://tako.software/docs/mcp-connector). |
| **Mobile apps** | Included, no price of its own. | TAKO installs from the browser on iPhone, iPad, Android and the Mac, with phone notifications. Native iOS and Android apps are built. The TAKO app for iPhone and iPad is available on the [App Store](https://apps.apple.com/de/app/tako-crm/id6839511991). |

Also in the product: Telegram and WhatsApp conversations, phone calls through Twilio, and API keys and webhooks for automation.

**The shop.** A shop component (TAKO Shop) is built: checkout, payments into the merchant's own provider account, orders, shipping, discounts and legal pages. A workspace can run several shops side by side (since 20 December, #1849), for example a merch shop, a shop for the boats it brokers and one for its events: each shop has its own address, name, look, language, legal pages, payment provider, categories, discount codes and orders, the products stay the workspace's and one product can be listed in several shops, and the order numbers run in one series across all shops. Each shop also has public storefront pages (home, collections, products, About and Contact) with a sitemap, a robots file and a fact file for search engines and AI assistants, and the owner can have the assistant draft catalogue texts and website pages, which are published only by hand. A buyer who orders in another language than the shop's keeps it on the order page, in the order mails and on return from the payment provider. Every new order gets a short number per workspace (shown as #12) in the Shop app, on the buyer's pages, in order mails and on the contact's timeline; older orders keep their long id. A shop that cannot take payments yet says so at the top of its checkout. An order that costs nothing books no invoice and uses no invoice number, and its order button says the order is free ("Place free order", in German "Kostenlos bestellen"). It has been **on sale since 30 November**.

## Pricing

Prices are net of VAT. [tako.software/pricing](https://tako.software/pricing) is the authoritative list; this table follows the same price list (`frontend/src/lib/priceList.json`, published by `backend/catalogue_core.py` at `GET /api/catalogue`, with a test that fails when the two differ).

| Component | Bought once, per instance | Hosted, per seat per month |
|-----------|--------------------------|----------------------------|
| CRM, Calendar included | 10,000 EUR | 25 EUR |
| ERP | 2,500 EUR | 8 EUR |
| Chat, with Meetings | 5,000 EUR | 8 EUR |
| Signing | 5,000 EUR | 12 EUR |
| HR | 2,500 EUR | 8 EUR |
| Geo | 2,500 EUR | 8 EUR |
| Shop | 1,500 EUR | 5 EUR |

- **Bought:** unlimited users, source code included, and a 30 day money back guarantee.
- **Hosted:** plus 99 EUR per month for the instance. Minimum 3 seats, maximum 500. Paying yearly charges 10 months instead of 12. Updates, backups and monitoring are included. Stop any time and take the instance with you.
- **Managed instance** (you own the licence, TAKO runs it in Germany): 299 EUR per month per instance, with maintenance included. It is sold online only once its switch is on; see the pricing page.
- **Maintenance and updates:** 12 percent of the bought licence value per year, minimum 999 EUR, optional. Without it your instance keeps running on the version you bought.
- **Currencies:** EUR and GBP. GBP equals the EUR figure 1 to 1 on every line. The online checkout charges EUR only.
- **Trial:** 14 days, with every part on sale included. A trial started with "Try TAKO free for 14 days" comes with sample data; a workspace made with "Create an organization" is the same 14 day trial without sample data.
- **Invoicing** (quotes, invoices, XRechnung, ZUGFeRD, DATEV export) is free and never sold.
- **Shop:** on sale since 30 November.
- **Signing:** in the price list and sold through the checkout only while its deployment switch (`TAKO_SIGNING_ENABLED`) and its sale flag (`TAKO_SIGNING_ON_SALE`) are both on; both are off by default and fail closed (`backend/signing/licensing.py`). The same holds for the Shop (`TAKO_SHOP_ENABLED`, `TAKO_SHOP_ON_SALE`).

**Services** (sold by mail, EUR; GBP is the same figure):

| Service | Price |
|---------|-------|
| Quick Start | 490 |
| Team Rollout | 2,900 |
| Business Rollout | 7,900 |
| Enterprise Rollout | from 25,000 |
| Enterprise discovery | 1,500 |
| Migration, small | 490 |
| Migration, large | 1,900 |
| Support, per hour | 80 |
| Consulting, per hour | 150 |
| Founder hour | 300 |

## Languages

- **App:** English, German, Spanish and French for every workspace. Arabic (right to left) was added on 26 November 2026 and is still being proofread by native speakers. Turkish (Türkçe) has been available to every workspace since 8 December 2026, with no switch to turn on (#1685, #1695). Italian and Dutch are available where a workspace has them switched on.
- **Website:** English, German, French, Spanish, Arabic and, since 8 December 2026, Turkish (`/tr`, with the Academy, the AI connector guide and the self hosting guide). The Resources footer links the public Own your stack worksheet (`/resources/own-your-stack`, #1725, 10 December): an outage impact worksheet with an example or a blank sheet, blocked capacity, confirmed losses and future renewal exposure calculated separately, and a personal PDF emailed to the visitor through the public form endpoint, with product news consent off by default, suppression respected and repeat submissions limited; a new visitor also gives the workspace owner a task ("Worksheet: <email>", due today 17:00) and an Inbound Leads post, a known contact only the post (#1729).

## Support

Write to support@tako.software, or use the support form inside TAKO. Privacy questions: privacy@tako.software.

## Partner programme

TAKO Partner Share pays partners a percentage of everything their customers pay, for as long as the customers stay. Rates come from `backend/catalogue_core.py`:

- **15 percent** Referral Partner.
- **20 percent** certified Agency Partner, or Referral Gold.
- **25 percent** Agency Gold.
- Gold means five distinct paying customers inside twelve months, held for twelve months once reached.
- The rate applies to bought licences (never below 500 EUR per order), hosted invoices, maintenance renewals and components a customer adds within 24 months of their first payment.
- Certified agencies also earn 750 EUR per onboarding and keep 100 percent of their own services.
- Commissions on bought licences clear after the 30 day money back window; payouts run on the 1st and 15th for balances of 100 EUR or more.

Details and the application: [tako.software/partners](https://tako.software/partners).

## Licence

Proprietary, by Fintery Ltd. All rights reserved. Purchasers receive a perpetual licence to use, modify and deploy TAKO on their own infrastructure. Redistribution or resale of the source code is not permitted. Third party components are listed in the notices that ship with every package; see [Licences](#licences-of-tako-and-of-what-it-contains).

Map tiles are (c) OpenStreetMap contributors (ODbL). City data is from GeoNames (`cities15000`, CC BY 4.0).

Fintery Ltd, Canbury Works, Units 6 and 7, Canbury Business Park, Elm Crescent, Kingston upon Thames, Surrey, KT2 6HJ, UK.

## Recent updates

- **24 and 25 November 2026:** repeating tasks; yes or no and multiple choice custom fields; more contacts on a deal, each with a role; pipelines limited to chosen members; a mail draft on entering a pipeline stage; import from Bigin; OpenAI, Grok or any OpenAI compatible provider for TAKO's own AI features; many chat additions (missed calls, voice messages, reminders, translation, polls, quiet hours); TAKO video as the default for meetings; the same 14 day trial for every new workspace.
- **26 November 2026:** audit fixes for deals, contacts and forms; the AI connector can delete records and write up to 1,000 rows a call, limited or switched off by the owner; web forms delivered once and routed by enquiry type; the app and website in Arabic, right to left; a restore command and restore drill for self hosted servers; private chat groups of up to 50 and public channels of up to 500.
- **27 November 2026:** easier use on an iPad and on iPhone Duo displays; "Try the demo" on the sign in page, a throwaway workspace with sample data deleted within 24 hours; ERP stock per product and variant.
- **28 November 2026:** Deals and Contacts list view with a record beside it and resizable, hideable columns; the iOS app submitted to App Review.
- **30 November 2026:** the likely camera problem and steps to fix it shown before a meeting; web form answers kept on the contact and the deal, one open follow up task per sender; a file received from outside released for sharing with Allow sharing; sending a file from TAKO for signature, saved as a draft first; events made in the TAKO calendar, and video meetings planned in the calendar or on the Meetings page, written to the organiser's Google Calendar, a video meeting with its join link.
- **1 December 2026:** each meeting type listed on the Bookings page with its own Copy link button; the host of a planned video meeting changes or cancels it from its calendar entry; the assistant button in chat no longer covers Send; a web form answer routed to a custom field no longer repeated in the contact or deal notes; the hosted sign up refusing basic automated sign ups without adding a step for people.
- **2 December 2026:** TAKO Shop storefront pages with discovery files, and assistant drafts of catalogue texts and website pages that are published only by hand, with a limit of 30 generations an hour for a workspace; automatic research writing in the workspace's language; newsletter sign ups on the website confirmed by a link in a mail; on a self hosted server that cannot send mail, a colleague added with a starting password.
- **3 and 4 December 2026:** a session on a hosted server lasts 30 days without use instead of 7, and the app renews its sign in at start so that only a refusal ends it; call scripts (the approach briefing) written in the workspace's language; the Shop keeps a buyer's language on the order page, in order mails and on return from the payment provider, names the field of a refused payment setting, protects its robots, sitemap and fact files with headers, advertises only the languages a page really exists in and links a shop with its own verified domain on that domain, and gives each new order a short number per workspace; the TAKO app for iPhone and iPad available on the App Store.
- **4 December 2026:** the knowledge base is now "AI documents", a category inside Files that people create and edit in the app as well as through the AI connector; saving booking settings no longer fails for a person without a personal booking address, and a person with no time zone on their booking settings is timed on their profile's time zone; a person who never set a time zone gets their device's zone stored when they first open the app; the mailbox settings window asks before closing with unsaved changes and the compose window shows the sending mailbox's signature; a Shop order that costs nothing books no invoice, and its button says the order is free.
- **5 December 2026:** TAKO asks once before it sends a mail that mentions an attachment and carries none, and the AI connector's send tool refuses it unless the call confirms; a planned video meeting takes notes and a place from the calendar, the quick editor and the Meetings page, and the notes show on the meeting page to the workspace until it starts; a marketing campaign links up to 10 projects and shows their progress, and a done project task tied to a campaign member counts as reached; a task marked done keeps its completion time whichever way it is done.
- **6 December 2026:** a host edits a booking's title, place and private notes, from the calendar and the bookings lists, and a change of title or place on a confirmed booking sends the visitor an updated calendar entry; a host confirms a booking for a guest who has not clicked the link and cancels one still waiting for the guest, also on a server that cannot send mail; a host cancels a confirmed booking with an optional reason and the guest is told in their language with a calendar cancellation; the bookings lists show the title and place and read on a phone screen; the inbox meeting panel edits the notes and place of a planned TAKO meeting for its host; the classic calendar takes notes over several lines.
- **7 December 2026:** the Opportunity Landscape under Deals: every opportunity across seven category pipelines (Tenders, Partners, Direct, Strategic, Speaking, Events, Investors) with its next action, date and owner, a Landscape card on My day, and a project created automatically once an opportunity has three linked tasks or three active people (#1648). The Landscape is off until an owner or admin of the workspace sets the seven categories up (a preview first), and the project rule stays off until an admin runs the project check and confirms it; a file's caption can be changed after upload and a new version can carry its own (#1624); Files takes several files, a whole folder or a desktop drop at once, up to 500 files or 2 GB, with a progress list (#1627), and its delete prompt says that the file and all its versions are deleted for good (#1630); "Send to this segment" says how many people can be mailed and who is left out, a campaign send takes up to 5 attachments of 15 MB together, a first contact can go from your own mailbox (up to 50 people a send, one every 20 seconds), and a campaign member counts as having had a meeting only when one took place (#1634); TAKO researches a business email address for a contact that has none and finds people for an ICP profile into a review list, once or every week (#1634); a link that names an event opens it in the new calendar and the classic calendar page is retired (#1641); below 640 px dialogs open as sheets from the bottom, and the bell counts unread notifications only (#1641); the website has a TAKO Academy page with two free practice exercises (#1639), a pricing entry, and on hosted TAKO a Practise now card under Support, Training.
- **8 December 2026:** the Academy can give a learner a throwaway practice workspace for each attempt and grade what the learner did there (hosted TAKO, reachable only with the Academy platform's key, #1651); Opportunities (the page's new name, formerly the Opportunity Landscape) leads with what needs action, by urgency and in colour, and lists a project tied to an opportunity only to people who see that opportunity, and a repeated classification never moves a deal a person placed (#1648); the Pipeline page shows one pipeline at a time, named by its category with its colour and deal count, its closed stages apart at the end, an All view grouped per pipeline, and the same choice on the deal board (#1648); on a customer's own server the admin console shows the server's own business and not TAKO's (#1655); tickets sent through the support form appear in the admin support queue (#1659); the mail composer and its dialogs, Telegram and WhatsApp sending, the map form, the command palette and the QR overlays open as sheets on a phone, and list rows no longer widen the page there (#1641, #1662).
- **9 December 2026:** Turkish for every workspace, on the website and in the Shop storefront picker (#1685, #1695); Opportunities (the page's new name) opens with a Needs action band of Overdue, Due this week, No next step and Next, and the My day answer agrees with the page on who may set it up (#1690, #1688); every deal opens with a Key dates timeline and a Decision summary, and agent run notes fold away in its history (#1700); the Inbox treats mail from inside the workspace as internal and sends no notice for it (#1687), ranks a calendar invitation that carries a CRM contact or company as a meeting (#1698), shows an invitation's attendees as one readable row each (#1697), and lets a reader file a colleague's message onto a deal its conversation is already on (#1682); support form submissions from bots are held as spam and never reach the team (#1693); the Shop takes no order while it has no way to mail the buyer (#1694) and offers consumers a withdrawal button in the storefront footer and on the order page (#1672, #1689); the server side of the store app's sign in with Microsoft and Google in the system sheet is live, including a Google sign up for a person with no workspace, and returns to the app through a verified https link (#1681, #1683; the store app versions 1.0.2 and 1.0.3 that use it are not released yet); long text no longer widens deal timelines, task panels and lists, and dark mode and phone layouts reach contrast and tap size limits (#1699, #1701, #1705).
- **10 December 2026:** the iPhone app stays signed in when it is reopened: a renewal whose answer never reached the phone can be recovered for 72 hours, only while the pair issued in its place was never used (`REFRESH_GRACE_HOURS`, #1569); an old link to a draft under the inbox opens the draft, or Approvals with a short note when the draft is gone, sent or not the reader's (#1714); Files keeps its folder tree in view while a long list scrolls, every file has Move to folder on its row with a searchable folder picker, and a file dragged onto a closed folder opens it after 700 milliseconds; the calendar event popover keeps its title and actions, Join included, in view while only the details scroll, long descriptions and host notes fold behind Show all, and dialog footers stay in view (#1716); the AI connector uploads real files by a one time address with `tako_begin_upload` and `tako_finish_upload` and creates a tracked share link with `tako_share_file`, which follows the workspace's AI send setting (#1717); text on buttons and badges in a custom brand colour is white or deep ink, whichever reaches AA contrast (#1706); a workspace chooses which of the seven Opportunities categories it works with (#1711).
- **10 December 2026, later in the day:** Add from TAKO in team chat (a Files library file as a copy, a document as a link, with a Files search from two characters), on the Files card of deals, contacts and companies, and in the task dialog (#1703, #1709, #1723); Opportunities shows a workspace's own pipelines as tabs under their own names, previews what setup creates and shows, and translates the pipeline limit refusal (#1719, #1723); a booking in the calendar lists its people and the host, a shared approver or an admin can add colleagues and guests to its video meeting (#1722); the public Own your stack worksheet at `/resources/own-your-stack`, whose visitors give the workspace owner a task and an Inbound Leads post, and webinar guests who joined by personal invitation link get their attendance filed on their contact (#1725, #1729); meetings can be set to Always record (also through the connector as `always_record` and `always_record_audio_only`, both false unless set), hosts see a Not recording warning, recordings that fail restart by themselves, and agreeing to be recorded is a condition of entering (#1730, #1731). Outside the code, tako.software now publishes a DMARC policy of quarantine and www.tako.software redirects to tako.software.
- **11 December 2026:** in a video meeting, More then Background offers None, Blur, three professional backgrounds (studio, wood wall, office) and, for members, their own picture, kept in the browser only (#1735); the We can't hear you hint waits for 30 seconds of complete silence and never returns for a microphone that has carried speech in the call (#1736); the meetings list gives each meeting's details the full width with the actions in a row underneath (#1739); the team chat composer's buttons wrap on a narrow screen so Send stays in view (#1743); the Own your stack worksheet accepts long entries and rounds its figures in the browser exactly as the emailed PDF does (#1733).
- **14 December 2026:** the connector's `tako_update_mailbox_signature` changes the signature and the sender name of the caller's own personal mailbox and nothing else of it; a colleague's mailbox and a shared mailbox are refused (#1751); Bookings has Copy exclusive link next to each meeting type's link, and `/book/<person>?type=<id>&only=1` shows only that type with no switcher, a convenience and not an access rule (#1752); a web form can hold access codes, each with an optional last valid day: with codes, a post without a valid `access_code` is refused 403 and logged with its reason, and the code used is kept on the contact (`web_form_code`, `web_form_codes`) (#1753); a mailbox signature is cleaned on save (scripts, frames and event handlers removed; links, images with their sizes, colours and fonts kept), at most 200,000 characters and the sender name at most 200, refused and never cut (#1754); a login refusal stops a mailbox only after three in a row over at least 15 minutes, so a short outage at the provider heals by itself (#1757).
- **15 December 2026:** the app menu can be widened or narrowed by dragging its edge, from 232 to 420 pixels (double click resets it to the standard 240, up from 220; arrow keys, Home and End work on the edge), the width is saved per person with the other menu settings (`sidebar_width` in `PUT /auth/me`, a whole number from 120 to 800 on the server, kept to 232 to 420 in the app), the edge is not offered on the phone drawer, the folded menu or the chat first layout, and menu labels wrap only between words, with an ellipsis and a tooltip as the last resort (#1771); in a TAKO video meeting the microphone check and Join come first, the answers, the host's Change and the notes sit in a Meeting details section beside the check on a wide screen and below it on a narrow one, folded there when the notes are long (more than 280 characters or more than six lines), and the room uses the full width with the side panel fully visible, because its grid now has one shrinkable column instead of one sized to the longest line (#1772); the ERP has sales orders (`erp_orders`, number series AB drawn at confirmation) as standard orders, framework orders with a total quantity and a validity window, and call-offs against them, with ordered, called off, delivered and remaining per line, stock reserved at confirmation of a standard order or a call-off (a framework order reserves none) and released by cancel and close, an order confirmation PDF and a draft order from an accepted quote, and deliveries (`erp_delivery_notes`, series LS drawn at shipping) that ship all or part of an order or call-off, with packages (parcel or pallet, carrier, tracking, optional SSCC) and a delivery note PDF without prices, a partial ship that books out only the shipped lines, and one draft invoice from several shipped deliveries of one customer; Orders and Deliveries are ERP pages, not offered in an Invoicing only workspace, and a signed in business buyer of a workspace with the ERP sees the open framework orders of their own company in the shop, places a call-off under the same rules and opens the delivery notes as PDFs (#1764); a workspace can limit the setting that links colleagues' mail in a conversation already on a record to up to 20 mail domains (`organizations.mail_link_colleagues_domains`, `PUT /api/settings/mail-auto-links` with `enabled` and `domains`): with a list, links cross mailboxes only between mailboxes whose address is on a listed domain, a mailbox outside it neither gives nor receives them, its own rules are unchanged, and an empty list keeps every mailbox (#1760); the daily chat task pass no longer suggests tasks from posts made through the connector (`source` `mcp_connector`) and skips a suggestion that names the same work as an open task already linked in the messages (#1766); `GET /api/organizations/current` leaves out, for a member who is not an owner or admin, the pipelines hidden from them, their entries in the opportunity categories and the lists of who may see a pipeline, while owners and admins read the record as stored (#1775).
- **16 December 2026:** connecting Google Calendar is offered only in Settings, under Integrations: the calendar rail's Connect Google Calendar link, the Google card in the calendar's settings sheet and the Bookings prompt to connect Google are gone (a Google Meet type with no working Google Calendar still shows a warning, and a connection Google rejects can still be renewed with Reconnect), the Google row in Settings has a plain letter instead of a brand logo, and the onboarding step, the calendar introduction and the help steps name no provider (#1784); the Google and Microsoft buttons on the sign in and sign up pages end in an asterisk, with one note under them that is also read to screen readers (`auth.providerNote` in the eight app languages): signing in through Google or Microsoft links TAKO access to the account there, they can see when you sign in, and anyone who gets into that account can also get into TAKO (#1785); `GET /api/export/{entity}` for contacts, companies, deals and tasks writes a `records_exported` audit row first (who, entity, number of rows, filters as given, never contents; when it cannot be written the export does not start, 503), refuses with 429 `export_rate_limited` after 20 exports a person per workspace per clock hour (UTC), 60 for owners, admins, deputy admins and super admins, reserving the slot with one atomic counter, and tells the workspace's owners and admins in the bell (never by mail, never the person who exported) of a file of more than 1,000 rows or of more than 5 exports by one person in 10 minutes; the file is unchanged (#1793); every address header (From, To, Cc, Reply-To) is built with `email.utils.formataddr`, so a name with a comma, an at sign or a non ASCII letter is quoted or encoded and cannot break the header, a display name that only repeats the address is dropped and the mail leaves with the bare address, the connector's `.eml` export uses the same formatting, the sender name field shows in the setup wizard for every provider, a personal mailbox connected without a name takes its owner's TAKO name (a shared one stays nameless), the name is at most 200 characters, refused and never cut, and it stays editable in Settings, Email for every mailbox, so existing mailboxes need no data change (#1796); Log Touch has a Time field that starts at now and sends the moment with its zone, a bare date means that day at the current time of day in the person's zone (the web only; the connector and the API keep their rule), the History timeline and the Context Lens break ties on `created_at`, a web touch stored at exactly 12:00 UTC on its creation day shows and sorts at its `created_at` without the stored row changing, and the Context Lens's relative times, the phone system's and power dialer's call subjects (stored in English, shown in the reader's language) and the AI next steps (written in the workspace language, which is part of their cache key) follow the workspace language (#1799); a folder can be set to `only_me` by its owner alone: `sealed()` and `can_enter` keep admins and super admins out of it and everything below it, a share link or room item made by anyone but the owner stops working for a file inside it, the workspace files export drops it, an API key never enters it, a move or reseal that would put one member's only me folder inside another's is refused 409, and the older Only me choice is relabelled Me and the admins (#1787); in the ERP, a product carries packs (`pk_` ids; GTIN, base quantity, parent pack, net and tare weight, fixed or measured weight with a tolerance, order multiple, price unit of pack, base unit or kg, buyer item codes per company), order lines, call-offs and delivery lines take a pack and a pack quantity, a measured pack takes the shipped weight in whole grams and a measured pack priced per kg cannot ship without it, and a product without packs behaves as before (#1788); lot tracking is switched on per product and not while it has stock, a tracked product's stock moves only through its lots (the stock row always equals their sum, `GET /api/erp/lots/check` reports any difference), lots carry supplier, origin, best before or use by date and lineage and can be adjusted, split, repacked and combined, each operation idempotent, and goods receipts (series WE) take partial receipts and discrepancies, post and reverse (refused once stock has left) (#1792); delivery lines of a tracked product carry `allocations` suggested first expired, first out and skipping held, expired and empty lots, shipping draws exactly those lots and the stock in one operation that a retry or the reconcile pass completes, Reverse shipment puts them back (not once invoiced), a lot can be put on a quality hold, and a package from one lot prints GS1 (10) and (15) or (17) on its label, with the workspace choosing whether (10) carries the internal lot or the supplier batch (`gs1.lot_on_label`) (#1801); and GS1 settings (company prefix, extension digit, label format, GLN), SSCCs from a counter per prefix and extension digit with a register of every SSCC ever used (unique per workspace, never reused), GS1-128 label PDFs in A6, A4 two up and thermal 100 by 150 mm with every print recorded and reprints marked, the mixed pallet rule, and a CMR freight letter in three copies (#1791).
- **17 December 2026:** pasting a screenshot or files into the team chat message box of a channel, direct message or thread, and dropping files on the conversation or the thread panel, adds them through the paperclip's own path (at most 10 a message, the same upload checks, the same chips), and a pasted image without a name of its own is called "Screenshot <date> <time>.png" in the person's language (`chat.files.pastedName`; live since 16 December, #1804); the floating call window keeps Leave whole in every language, Back to meeting shrinks to its icon with its name kept as label and title, and the Talk to TAKO button rises above the window through the composer clearance, also while the window is dragged (#1809); a project without a linked deal shows Key dates and a Summary built from its own `GET /api/projects/{id}` answer (its creation day, open tasks with a due date, the target date, and the next step only), Add milestone there creates a project task, and key dates name a task by its `title`, falling back to `outcome` (#1811); a self hosted server with video gets a TURN relay over TLS on port 443 at `turn.<video name>`, behind a small nginx SNI edge (`nginx:1.28.0-alpine`, pinned by digest) that hands every other name to Caddy unopened with the caller's address in a PROXY protocol header, plus 3478/udp, applied by the next update in place (self hosted packages only, #1812); `auth_policy.is_owner_tier` (the role `owner`, or `super_admin` or `deputy_admin` in its home workspace) now gates the demo data purge, the two factor reset and Microsoft unlink of owners and admins, the workspace rename and role changes, and `PUT /api/organizations/owner` and `PUT /api/admin/organizations/{org_id}/owner` set `organizations.owner_id` without changing a role, audited as `workspace_owner_set` first, while a platform account's role is changed in the team list only by a full super admin and never made `owner` there (409 `owner_of_record_instead`) (#1814); a copy icon beside a contact's email address and phone number in Details, with the mailto and tel links unchanged (#1817); the Files list, the file dialog, preview and versions, the Documents list and the document page show "Updated <date>, <time> <zone>" on the viewer's profile time zone, else the browser's, and changing a file's record link no longer moves `updated_at` (`link_changed_at` instead) (#1818); `GET /api/whatsapp/status` adds `ready` and `reason` and answers `not_ready` with `connected: false` unless Twilio's Messaging Senders API lists the sender as an online WhatsApp sender on the account (the sandbox number never; cached ten minutes; a failed lookup is `unknown` and blocks nothing), the WhatsApp page then hides New chat and the composer and says why, and `/api/health` reports `whatsapp` as `configured` only on the same rule (#1820).
- **18 December 2026:** a Social planner button on Campaigns (`SocialPlanner`, `backend/campaign_planner.py`, `backend/campaign_planner_ai.py`, plan in `campaign.planner` with a version counter; guide `docs/product/campaign-planner.md`): one calendar of the posts of all campaigns or of one (week, month, list; network, account and status filters), drafts by hand, from a CSV file (a template; at most 250 posts a campaign, identical rows skipped) or from Plan with AI (`PUT /api/marketing-campaigns/{id}` with `planner_suggestion`: four posts in one network, language and week, with an English review text, weekday times in the browser's zone; only the brief, language and network reach the model, and the call counts against the workspace AI cap, feature `campaign_planner`), review and approval before a post counts as ready (an edit asks for a fresh approval, a stale version is refused with 409), and a manual hand over: a calendar reminder, the copied caption and the live link recorded by the person who posted (nothing is published or queued by TAKO); a Campaign finances card holds a budget, actual spend, a revenue target and cash received by hand in one currency per campaign (an empty amount is unknown, zero is a confirmed zero) and shows budget left or overspend, won revenue from the campaign's won deals in that currency, cash less spend and the cash multiple, with no feed from accounting (#1794, #1797); on a self hosted server the recorder gets `TAKO_EGRESS_CPUS` (the machine's processors less two, at least 3, at most the machine's) written to `.env` by the installer on every run, with a `cpu_cost` block in `config/egress.yaml` that fits it, so video recordings are no longer refused, and an update repairs an older server and starts the recorder once (#1829); `GET` and `POST /api/admin/system/diagnostics` (super admin only, 404 on tako.software) and a read only Server diagnostics card in Settings, Billing, after Software update, show the host's `data/update/diagnostics.json`: containers with state, exit code and restarts, `COMPOSE_PROFILES` and `TAKO_COMPONENTS`, placeholders in the recorder and video server settings, the repairs of the last update and the last 80 log lines of `tako-egress` and `tako-livekit` with keys and tokens masked (#1826).
- **19 and 20 December 2026:** products are records (#1839, #1841): `product` is a custom field entity (`custom_fields.ENTITY_COLLECTIONS`, `erp_products`, same field types and required fields, no field groups), checked on `POST` and `PUT /api/erp/products` (422 naming the field), filtered in the Products list with `cf` and read by formulas; a product carries up to 12 pictures (`erp_products.images`, the first is the main one, PNG, JPEG or WebP through `GET`, `POST` and `PUT /api/erp/products/{id}/pictures`, with the workspace file limit and the malware scan) stored once with the Shop's images, so the storefront and the listing editor show the same pictures; `GET /api/erp/products/{id}/deals` and the Interested deals card list the deals that carry the product on a line item, with stage, owner, main contact, value and last activity, under the caller's deal visibility; `GET /api/export/products` exports the catalogue as CSV with one column per own field (read only role refused, audited and rate limited like the other exports); the connector's `tako_get_product` (by id, or by name, SKU or number) returns the record, the field descriptions, the pictures and the interested deals, and `tako_list_custom_fields` accepts `product`. Known limit: product fields are defined through the custom fields settings, which belong to the CRM, so a workspace with the ERP or the Shop but without the CRM cannot define them yet. In a video meeting set to record, a person whose agreement is stored while the gate moves people without one to the question stays in the room (`_rec_agreed_now` re-reads the agreement before the move; the room rejoins once by itself if the move happened anyway, #1830, #1832). Answering Cancel on the browser's "Leave site?" question during a call keeps the call: the video library no longer hangs up on `beforeunload` (`disconnectOnPageLeave: false`) and the room is left on `pagehide` (#1837, #1838). Spanish (and German, French, Italian and Arabic) for every bell notification (`notification_copy_i18n.py`; older English notifications are shown in the reader's language when they match a template), the summaries TAKO writes on the contact, company and deal timeline (`summary_key`), call statuses, and dates and numbers on the agent pages in the app's language (#1827, #1834). Contacts created from the recipients of a deal draft get their names (from the composer's `Name <address>`, a stored inbound mail, a contact of the deal, or the first reply's From name or signature), and no company is ever created from a mail domain: a company is linked only on an unambiguous match, and an unknown domain stays on the contact as `suggested_company_domain` (#1823, #1833).

The full dated record is under [History](#history).

---

# Technical due diligence

Everything here is checked against the source tree. Counts are as of 29 November 2026. Where a fact lives outside the code (for example an App Store state), it is marked.

## Architecture and stack

| Layer | Technology (as pinned in the repository) |
|-------|-------------------------------------------|
| Backend | Python 3.11 (container image `python:3.11-slim`), FastAPI 0.131, an async MongoDB driver (Motor 3.3.1 on PyMongo 4.5), APScheduler 3.11 for scheduled jobs. One large application module (`backend/server.py`) plus many feature modules and packages under `backend/` (for example `erp/`, `hr/`, `shop/`, `mail/`, `telephony/`, `scheduled/`). |
| Database | MongoDB. Tenant data is document based, one set of collections for all workspaces. |
| Frontend | React 18.2 single page app built with Create React App 5 through CRACO, Tailwind CSS and Shadcn/UI components. The public website is the same app, prerendered (`frontend/scripts/prerender.js`). |
| Mobile | `mobile/`: Expo (SDK 57) with React Native 0.86 and React 19; bundle id `software.tako.app`; store builds and listings through fastlane lanes and the `mobile-apps` workflow. TAKO also installs as a web app from the browser. |
| Video and meetings | LiveKit (server, with Redis or Valkey as its store). Optional local transcription of recorded meetings on the customer's machine. |
| Documents | Collabora, run as a separate service, for editing DOCX, XLSX and PPTX in Files (TAKO Office, enabled per workspace through an allowlist). PDFs are produced with WeasyPrint. |
| Mail | Native IMAP and SMTP inbox; Microsoft 365 and Google mailbox connectors; Resend for transactional and campaign mail. |
| Payments | Stripe (checkout, webhooks verified by signature and de-duplicated by event id). |
| Telephony and messaging | Twilio (voice, SMS, WhatsApp), Telegram bots, Meta WhatsApp Business API. |
| AI | Anthropic Claude through the `anthropic` SDK is the default; the platform also supports OpenAI, Grok or any OpenAI compatible provider for its own AI features (`openai` and `google-genai` clients are in `backend/requirements.txt`). A workspace can switch AI off entirely. |
| Errors and health | Sentry (optional, soft dependency), `GET /api/health`, public status page. |
| Edge | Caddy as reverse proxy with automatic Let's Encrypt certificates. |

The backend exposes its REST API under `/api`. `backend/server.py` alone declares more than 700 routes through its main router, and feature packages add their own. Business rules that need to be testable without a database live in pure `*_core.py` modules (for example `catalogue_core.py`, `entitlements_core.py`, `chat_core.py`), with no I/O.

## Hosting and deployment

- **Production (tako.software).** One production server at IONOS in Frankfurt am Main, Germany, as stated in the company's data protection policy. The stack runs with Docker Compose (MongoDB, backend, frontend, Caddy; `docker-compose.production.yml`). The backend and frontend deploy by GitHub Actions workflows (`deploy-backend.yml`, `deploy-frontend.yml`) on every push to `main` that touches the relevant paths, and each deploy smoke tests `GET /api/health`.
- **Release train.** Once a day the release train (`release-train.yml`, `scripts/ci/release_train.py`) decides whether `main` has moved by a merged product code change since the last release tag. If so it tags `vYYYY.MM.DD` (a later build the same day is `vYYYY.MM.DD.N`), but only after four gates pass: the PR test suite is green on main's head, the backend and frontend deploys both succeeded for that commit, `/api/health` answers 200 with the git sha of that commit, and the newest nightly backup is finished, recent and has an offsite copy. The tag starts the release workflow, which builds the distribution tarball and a GitHub release, and the train then syncs this README to the public repository.
- **Self hosted.** `scripts/self-host/install.sh` (one command, `curl ... | sudo bash`) installs on Ubuntu 22.04 or 24.04 or Debian 12: the app, MongoDB, Caddy with certificates, backups, and on request LiveKit video (with a relay on port 443 at `turn.<video name>` for guests on networks that let only 80 and 443 out, since 17 December, #1812), recorded meetings (the recorder gets the machine's processors less two, since 18 December, #1829), local transcription, a ClamAV malware scan of uploads and Collabora. Updates run in place (`self-update.sh`; instances check `/api/system/update-check` daily and show a banner). Backup and restore ship with it (`backup.sh`, `restore.sh`, and `restore-drill.sh`, which backs up, writes a marker, restores and fails unless the marker is gone and fingerprints match). An offline install is supported (`offline-docker.sh`, `build-offline-media.sh`). A server administrator sees a read only Server diagnostics card in Settings, Billing (since 18 December, #1826). Guide: [tako.software/docs/self-hosting](https://tako.software/docs/self-hosting).
- **What a buyer receives.** A stripped source tarball built by `scripts/build-distribution.sh`: full backend and frontend source and a pre-built frontend, without platform-only parts (the marketing pages, crypto payment routes, the self serve demo, internal docs, CI and tests). A verification gate fails the build on brand or platform residue. TAKO Chat has its own package (`scripts/chat-edition/`), built and checked in CI.
- **Backups (production).** A nightly run at 03:10 UTC dumps the database and the uploaded files, encrypts both archives on the server before anything leaves it, keeps 7 days on the server and copies the encrypted archives to a European storage box (Hetzner, Falkenstein), kept 30 days. The privacy page states the same 30 day limit. Monthly copies kept 12 months are planned and not yet in place. A restore drill script exists for the production backup (`scripts/ops/restore-drill.sh`).
- **Operations tooling.** An "ops bridge" runs reviewed scripts on the server from GitHub Actions branches, so operational changes leave a record in Git (`scripts/ops/`). Several one off and diagnostic workflows exist in `.github/workflows/`.

## Data model, workspaces and tenancy

- The unit of tenancy is the **workspace** (stored as an organization). Every CRM, HR, ERP, chat, file and campaign record carries the workspace id, and queries filter on the caller's workspace; the REST API, the v1 external API and the AI connector go through the same checks. One person can belong to several workspaces and switch between them; each call runs under their role in the workspace it names.
- Workspace roles: member, admin, owner, HR manager, ERP manager, deputy admin, plus the instance level roles super admin and support, and a read only role where permissions are switched on.
- **Archive and restore.** Platform operators archive a workspace instead of deleting it; the data, memberships, API keys and sign in configuration are kept and the workspace can be restored. Deleting data is a separate, explicit step.
- **Export.** Owners can export the workspace (a full export archive), and each list has a CSV export that follows the permission model, is recorded in the audit log, is limited per person per hour (20, owners and admins 60) and alerts owners and admins to an export of more than 1,000 rows or more than 5 exports in 10 minutes (#1793).
- **Trial workspaces.** A trial lasts 14 days (`DEMO_DURATION_DAYS`). A trial started with "Try TAKO free for 14 days" is seeded with sample data; a workspace made with "Create an organization" is a trial with none. An ended trial workspace is kept 90 days, with one warning mail 14 days before deletion; a workspace with a licence, a payment or a hosted order is never touched.
- **Own account deletion.** A person can delete their own account in Settings. It is scheduled 30 days ahead and can be cancelled; afterwards sign in data, tokens, devices, personal mailboxes, personal settings and memberships are purged for good and the user record keeps only an identifier (records that point at it stay intact).

## Permissions model

- **Roles** as above, with owners and admins always holding every right. Since 17 December (#1814) a super admin, and a deputy admin in their home workspace, pass every check reserved for the owner (`auth_policy.is_owner_tier`, `isOwnerTier` in `frontend/src/lib/roles.js`; a platform role switched into another workspace is not its owner), and a server administrator can be named the workspace owner of record (`organizations.owner_id`, crown and Owner badge in the team list) without anyone's role changing.
- **Data areas.** Per workspace, per area and role: none, read or write, and whether the CSV export of that area is allowed.
- **Field groups.** Per group of fields of a contact, company or deal: hidden, view only or editable.
- **One gate.** The app, the v1 API and the AI connector enforce the same rules in one place; every change to who may do what is written to the audit log before it is made.
- **Component fences.** HR files (candidate CVs, employee documents, hiring attachments) sit behind the HR fence wherever files are listed or downloaded; ERP and other components check the workspace's licence entitlement on every route. Switching a permission area on is done by the platform on request.
- **AI connector limits.** The workspace owner can limit or switch off deleting, bulk writes and sending outside the workspace for AI connectors, per kind of action and per person; the instance administrators can do the same, and a refusal names who set the limit.
- **Tests.** The permission model has dedicated test modules (for example `test_permissions_areas.py`, `test_permissions_app.py`, `test_permissions_access_audit.py`, `test_connector_policy_gate.py`).

## Security

- **Authentication.** Email verification before first sign in; dual token JWT (access 15 minutes, refresh 30 days without use on hosted TAKO, rotated on use; a self hosted server installed earlier may keep the 7 days written in its own configuration until it is reconfigured, #1576); Google sign in and Microsoft sign in, whose buttons end in an asterisk with a short note under them on what signing in through another company means (#1785); Sign in with Microsoft Entra ID per workspace (tenant, verified email domains, test sign in first, ID tokens validated in full); two factor sign in with an authenticator app and ten single use recovery codes, which a workspace can require; single use password reset tokens with a 1 hour life; per address rate limits on sign in and 2FA.
- **Secrets and encryption at rest.** OAuth tokens, call transcripts and the keys admins add under Settings, Integrations are encrypted field by field (`backend/field_crypto.py`, NaCl SecretBox through `mail/crypto.py`, versioned master key so it can be rotated, readable alongside older plaintext rows so a rollout needs no downtime). Mailbox passwords are encrypted with the same master key, and the backend refuses to start without it. Production backups are encrypted on the server before they leave it. Data in transit is TLS (Caddy). Disk level encryption of the production server is not stated in the repository and is not claimed here.
- **API protection.** API keys: 600 requests a minute per key and 3,000 per workspace by default (429 with `Retry-After`), an IP allow list per workspace (IPv4, IPv6 and CIDR, at most 100 entries), refusals audited. Stripe and Resend webhooks verify signatures and are idempotent.
- **Audit log.** Security events (admin actions, purchases, downloads, GDPR requests, permission changes) are kept 12 months and then deleted nightly; per address counters are kept 30 days. Owners and admins can filter the log and export it as CSV (up to 50,000 rows, the export itself logged), and TAKO can post the previous day's entries each night as JSON lines, signed with HMAC SHA256, to a workspace's SIEM.
- **Account hygiene.** Opt in suspension of members unused for 90 days (30 to 365 as set), with sessions ended and connector grants revoked; reactivation in one click.
- **Uploads.** Safe upload handling and, on self hosted instances, an optional ClamAV scan of every upload.
- **AI controls.** A workspace owner or admin can turn every AI feature off; with AI off no model call leaves TAKO. Lead scoring and qualification prompts do not carry the person's name, email address or LinkedIn link.
- **Dependency hygiene.** Dependabot, and a weekly audit of the backend (pip-audit on every pinned requirement) and frontend production dependencies (npm audit); a critical finding fails the run, other findings are listed with patch deadlines (written in the engineering cadence). A licence check runs on every dependency change (see Licences).
- **Policies.** An information security policy was approved on 27 November 2026 and a data protection policy covers roles, sub-processors, retention and breach handling; both are in the source tree under `docs/policies/`, with transfer impact assessments for Anthropic, Resend and Twilio. A host hardening guide covers an unprivileged deploy user, SSH key only access, firewall and a database bound to localhost.
- **Not verified here:** independent penetration test reports, SOC 2 or ISO 27001 certification. None is referenced in the repository.

## Privacy and GDPR

- **Controller and processor.** Fintery Ltd is the processor for customer workspace data under a data processing agreement; the privacy page [tako.software/privacy](https://tako.software/privacy) is authoritative. Data at rest on the platform stays on the server in Germany.
- **Sub-processors** as recorded in the data protection policy: IONOS SE (hosting, Germany), Anthropic (AI features, US, Standard Contractual Clauses), Resend (email, US, SCCs), Twilio (calls, SMS, WhatsApp, US, SCCs), Stripe (payments), Google (sign in, calendar sync), Meta (WhatsApp Business API, social listening), Apple (iOS notifications), the OpenStreetMap Foundation (map tiles and geocoding of company addresses), Hetzner (encrypted offsite backups, Germany), and MongoDB Atlas only where a customer's own installation is cloud hosted (not used by tako.software). The policy records GitHub (the code and its automation) as not yet listed to customers and its transfer assessment as open; both are open items, not claims of completion.
- **Rights of the people whose data is held.** Access and export, correction, deletion (own account deletion with a 30 day grace period), and objection; workspace data is returned within 30 days of a request and deleted within 90 days after a contract ends.
- **Retention.** Backups 7 days on the server and 30 days encrypted elsewhere (deleted data is gone from every backup within 30 days); audit security events 12 months; per address counters 30 days; social listener data 90 days by default (configurable); ended trial workspaces 90 days; Twilio recordings, transcripts and message bodies are removed at Twilio once TAKO holds a verified copy that a nightly backup also holds.
- **Transfers.** Outside the EU only through the sub-processors above, under the safeguard each one lists.
- **Guests and cookies.** A privacy notice for guests exists in the source tree (`docs/policies/`). Cookie and consent handling of the website is not described in this README.

## APIs and the AI connector

- **REST API.** The app's own API under `/api`, with JWT or API key authentication. The **External API v1** (`/api/v1`) takes `tako_...` API keys with scopes, serves contacts, companies, deals, tasks, activities, campaigns, email drafts, chat posts and more, and has webhooks signed with HMAC. Full route lists are in the [Engineering reference](#api-reference).
- **AI connector (MCP).** Remote MCP server over Streamable HTTP at `https://tako.software/api/mcp`, authorised with OAuth 2.1 and PKCE against TAKO's own authorization server (protected resource metadata, authorization server metadata, dynamic client registration and a consent screen that lists the scopes). It runs under the person's own role, reads in pages of up to 1,000 rows, writes every field the role may write, moves records to Trash, and creates or updates up to 1,000 rows in one call. Owner and administrator policies narrow it. Guide: [tako.software/docs/mcp-connector](https://tako.software/docs/mcp-connector).
- **Webhooks and automation.** Outbound webhooks, API keys for n8n, Zapier and similar tools, inbound web forms, and a browser extension.

## Integrations

Google (sign in, Calendar), Microsoft (Entra ID sign in, Microsoft 365 mailboxes), Stripe, Resend, Twilio, Telegram, WhatsApp Business, Meta social listening (Facebook and Instagram), LinkedIn queue, Kit.com, Bigin import, DATEV export, and the XRechnung and ZUGFeRD invoice formats (validated in CI with the KoSIT validator). The Engineering reference lists them in detail.

## Testing, CI and quality gates

- **Backend tests.** About 15,700 test methods in 817 modules under `backend/tests/` (counted from source on 29 November 2026; the CI run reports its own total), unittest style. CI runs `python -m unittest discover` against an in-memory database mock, with no external services.
- **Frontend tests.** 811 test files under `frontend/src`, run with `craco test` (Jest).
- **Pull request pipeline** (`.github/workflows/pr-tests.yml`): decides from the changed files which suites a change needs (documentation only changes skip them), then runs locale parity across the four app languages, the design token guardrail, website copy parity in English, German, French and Spanish, a pyflakes undefined name gate over every Python file, the backend and frontend suites, XRechnung sample documents validated with the KoSIT validator, a build of the stripped distribution, a build and check of the chat edition package, and a check of the self host installer in the package. A "proven tree" step lets a push to `main` reuse a green PR run of the same tree.
- **Other gates.** A licence check on every dependency change, a weekly dependency audit, an uptime check, and further scripts for money signs, Tailwind opacity and system rules in `frontend/scripts/`.
- **Review and merge.** Every pull request references an issue and merges only when green. The company's practice is that each PR is also reviewed by an automated reviewer; that is a team practice and is not enforced by a workflow in the repository, so it is not verified here.

## Licences of TAKO and of what it contains

- **TAKO itself** is proprietary software of Fintery Ltd, licensed to purchasers as described under Licence. There is no `LICENSE` file at the root of the repository; the terms are in the licence document that ships with a purchase (stamped with the customer's name by the distribution build) and in the terms accepted at checkout.
- **Third party components.** Policy: every production dependency and container image must carry a licence the policy accepts; AGPL, GPL, LGPL, SSPL, BUSL and non commercial licences are denied unless an entry in `scripts/licences/policy.json` lists the component with a reason. The inventory on 17 November 2026 counted 150 Python packages, 1,633 production frontend npm packages, 586 production mobile app npm packages and 5 font families. `THIRD_PARTY_NOTICES.md` is regenerated from the inventory, checked in CI (`licence-check.yml`) and shipped in every package. The mobile app directory carries its own MIT licence file inherited from the Expo template.
- **Data.** Map tiles (c) OpenStreetMap contributors (ODbL); city data from GeoNames (CC BY 4.0), bundled and resolved offline.

## Known limits and open work

- **TAKO Shop** is built (checkout, payments, orders, shipping, discounts, legal pages, public storefront pages) and on sale on tako.software since 30 November: it sells only when `TAKO_SHOP_ENABLED` and `TAKO_SHOP_ON_SALE` are both on, and both default to off on a new server.
  - **Several shops per workspace** (#1849, 20 December): one `shop_settings` row per shop with its own `shop_id`, one of them the default shop (`shop/shops.py`); listings, categories, orders, discount codes, payment connections and domains carry the `shop_id`. Every merchant route takes `?shop_id=` (without it the default shop answers, so the routes from before keep working); `GET/POST /api/shop/shops` and `PATCH /api/shop/shops/{id}` list, add (blank, a copy or from a template), rename, open and close shops. One order number series per workspace. The existing shop becomes the workspace's first shop through `scripts/backfill_shop_ids.py` (a dry run by default; running it on production waits for Florian's go); until then a second shop is refused with 409 `shop_multi_unavailable`. The Shop area has a shop switcher and a Figures tab: `GET /api/shop/report` (orders, open orders, revenue per currency, listings, what is still to set up) for the selected shop or `all_shops=true` with a row per shop, each order and listing counted once under its own shop; `GET /api/shop/exports/orders.csv` and `/api/shop/exports/listings.csv` carry `shop_id` and `shop_name` and take the same filter (`shop/reports.py`). The connector lists the shops (`tako_list_shops`) and names the shops a product is listed in (`tako_get_product`).
  - **Mail route and withdrawal** (#1694, #1672, #1689, 8 December): a shop takes no order, paid or free, unless a mail route exists, the shop's selected mailbox or the server's own sender; without one the buyer sees "This shop cannot take orders at the moment." and the merchant sees a blocking notice on the overview, in the checkout settings and beside the storefront switch (`GET /api/shop/readiness` returns `mail_route`). A server on Self Setup has no server sender by default, so a shop mailbox must be selected there. The storefront offers a withdrawal button for consumer orders ("Vertrag widerrufen" in German) in the footer of every page and on the order page, leading to a declaration form, a confirmation step and a page that names the time of receipt. The buyer is sent an acknowledgement, from the shop's mailbox or else the server's sender; the time is shown in the shop's time zone. Shop, Orders and a customer server's Refund requests list the declarations, open ones first, with refund and decline.
- **Product fields** (#1841): custom fields of products are defined in the custom fields settings, which belong to the CRM component, so a workspace with the ERP or the Shop but without the CRM cannot define product fields yet.
- **Signing** sells only when `TAKO_SIGNING_ENABLED` and `TAKO_SIGNING_ON_SALE` are both on; both default to off in the code. Whether a given deployment has them on is a deployment setting and is not stated here.
- **iOS app:** the TAKO app for iPhone and iPad is available on the [App Store](https://apps.apple.com/de/app/tako-crm/id6839511991) (it was submitted to App Review on 28 November 2026, free, 174 territories).
- **Android app:** built, with an upload path to the Play internal track in CI; whether it is published in Google Play is not stated in the repository and is not claimed here.
- **Arabic** in the app is released and still under native speaker proofreading; the legal pages, careers, status and changelog highlights stay in English. Italian and Dutch are available only where a workspace has them on.
- **iPhone Duo layouts** were built and checked in emulation, not yet on a physical device.
- **Data protection:** a transfer impact assessment for GitHub and the listing of GitHub as a sub-processor are open; monthly backup copies are planned.
- **Plain statements not made:** uptime figures, customer counts, revenue and security certifications are not in this document because the repository cannot confirm them. The public status page shows live uptime.

## Team and process

- Work is tracked as GitHub issues with labels for type, area and priority; dated commitments live on one sequencing issue; every pull request references an issue.
- The release cadence, the patch windows for dependencies and the incident response process are written down in `docs/operations/` (engineering cadence, incident response, backups).

---

# Engineering reference

This part is the detailed, feature by feature record that grew with the product. Its descriptions of features and routes are current as of the dates in the [History](#history); where it names a price or a decision of an earlier date, the price list in the Overview above is the current one. Names of people and customers have been removed.

## Features

### Core CRM
- **Leads**, Import via CSV, manual creation, AI enrichment & scoring, bulk operations, column visibility, business card capture
- **Contacts**, Convert from qualified leads, rich profiles (budget, timeline, decision maker, pain points); a copy icon beside the email address and the phone number in Details (#1815, 17 December)
- **Deals of the company, and owners** (#887): a contact shows the deals of its company; a company without an owner takes the owner of its contact or deal.
- **Deals**, Kanban pipeline with drag-and-drop + list view, entity linking (Lead/Contact/Company), lost deals excluded from pipeline
- **Key dates and decision summary** (#1700, 8 December): the top of every deal, and of a project linked to a deal, shows a Key dates timeline of the deal's date fields, its tasks with due dates, linked events and meetings, and stage changes. Overdue dates are red with the days overdue, the next date is highlighted and past dates are muted. Add milestone creates a deal task or sets a date field. A project without a linked deal (#1811, 17 December) builds the same card from its own answer: its creation day, its open tasks with a due date and its target date, with a Summary that carries the next step only, and Add milestone there creates a project task. Tasks are named by their title, as on the board. `GET /api/deals/{id}/key-dates` applies the member data lock and leaves out private tasks and events, HR tasks and hidden fields. A Decision summary beside it gives stage, probability, value, the next step with due date and owner, the latest decision a person recorded and the open questions. In the deal's history the notes written by agent runs (Scout, Sentinel, Tender Radar, Bid Manager, CRO Run, Mail Linker, Radar) fold under "Agent notes (n)", one line each; logged decisions stay in All and nothing is deleted. The notes field shows six lines with Show all, and long words and addresses wrap.
- **Opportunities** (#1648, 7 December; named Opportunity Landscape until 8 December): `/opportunities`, under Deals after Pipeline. Since 8 December the page leads with Needs action: Overdue (danger, with the days), Due this week (warning), No next step (none, or an undated step untouched for over 14 days) and Next, and the register is sorted the same way with an urgency bar and a colour per category; Scout's market news tasks are never a deal's next step. All opportunities, or one of seven categories (Tenders, Partners, Direct, Strategic, Speaking, Events, Investors), each a pipeline (`category` on the pipeline; `counts_revenue` false for Partners, Speaking, Events and Investors, so their values stay out of revenue figures). The page has the Tender Map's deadline panel, a register with opportunity, organisation, category, stage, owner, next action and its date (date only, exact with its zone, or undated), linked project, and evidence in the expanded row; search covers opportunity, organisation, partner and tender reference; the chosen filter is kept in the address and on the device, and Open pipeline opens that category's board (`/deals?pipeline=`). The Pipeline page (`GET /api/pipeline/report?pipeline=<id|all>`, `backend/pipeline_report.py`) shows one pipeline at a time with a switcher in category colours and counts, the default pipeline first; the closed stages sit apart at the end and never read as pipeline value; All groups the stages under a heading per pipeline; the choice is shared with the deal board in the browser (`frontend/src/lib/pipelineChoice.js`). A deal carries `related_deal_ids` (mirrored both ways) and `contributors` (members or contacts). The project rule (`backend/opportunity_projects.py`, also a 15 minute sweep in CRM workspaces) runs only in workspaces that set up the categories and switched it on with a confirmed project check, never for a deal in a pipeline limited to chosen people or in a workspace with the member data lock, and logs every write in `opportunity_project_log` so a run can be undone: at the third distinct linked task (done ones count) or third distinct active person it claims the deal once, reuses the deal's, a related deal's or an existing project, and links the tasks without changing owners, dates or access. A project tied to a deal is listed (`GET /api/projects`) and opened only for readers who see that deal, or who are members of the project. My day has a Landscape card with up to three priorities (`frontend/src/opportunities/`). **Categories per workspace** (#1710, #1711, 9 December): `organization.opportunity_categories` holds the categories the workspace works with (Direct always); `POST /api/opportunities/setup` takes `categories`, creates and tags only those, refuses (409) to leave out a category with open deals and never deletes a pipeline; without a stored choice, the categories that already have a tagged pipeline count as chosen, so earlier setups change nothing. The page offers the choice in the setup banner and **Choose categories** to administrators afterwards. Since 10 December a workspace can show pipelines it already has as tabs under their own names (`pl:<pipeline id>` keys, chosen under Your own pipelines, #1719; leaving one out is refused while it holds open deals), setup previews "Nothing new is created." or "New: ..." and then "Shown: ..." with the labels the tabs use, confirms with "Opportunities set up: N tabs.", hides the classify preview when nothing can be classified, and refuses a pipeline limit with a translated message that points to Your own pipelines (#1723).
- **Tasks**, Tasks v2 ships across four phases (Phase 1 → 3, May 2026):
  - **Pulse view** (Phase 1), outcome-first cards bucketed into Suggested by TAKO · Overdue · Today · This Week · Later · No due date, ranked by deal urgency, contact decay and external signals (not by raw due date). Multi-entity link chips (deal · company · contact · campaign · project) on every card; click a chip to jump to that entity. Inbound query-string filters from elsewhere in the app pre-scope the view (`?deal=…`, `?contact=…`, etc.). Click any task body to open the **Context Lens** right dock; edit from the pencil on the card or the Edit button in the dock.
  - **Sentinel suggestions** (Phase 2), daily 08:30 + Mon 06:00 catch-up cron walks the last 7 days of inbound email + activity, classifies threads via Haiku, extracts up to 3 grounded suggestions per positive thread via Sonnet, dedups against pending + last-7-days dismissed via source-hash, caps at 5 pending suggestions per user. Each carries a "why now" reasoning line. Strip across the top of /tasks; one-click Accept (promotes to a real task) / Dismiss (kept for dedup window).
  - **Multi-collaborators + sub-nav** (Phase 2.1), tasks have `assigned_to` (owner) plus `collaborators[]` (multi-person). Reassignment + collaborator-add fires in-app + email notifications via the cascade helper. Default Pulse scope is "involved" (owner OR collaborator), closes the pre-2.1 hole where every user could see every task. Contextual left **TaskNav** with FOCUS (Today / Overdue / This week / Later / No due date) · SURFACES (By deal / contact / campaign / project / Delegated) · SMART LISTS (4 outcome-driven lists) · BY OWNER (admin-only). Counts via `GET /api/tasks/smart-list-counts`. **NextSteps** AI-suggested actions appear in the Lens dock (Draft email · Add task · Block calendar) following the existing draft-email pattern.
  - **Constellation + Calendar + ⌘K + Janitor** (Phase 3, closing chapter), three new tabs on /tasks (Pulse | Constellation | Calendar) driven by `?view=`. **Constellation** is a hand-rolled radial SVG: entities arranged on a circle, tasks orbit their primary entity, halos tinted by urgency_signal (amber win-window / coral stalled / teal quiet), curved Bézier arms ("octopus arms"), cross-entity dashed teal links, pulsing ring on overdue task nodes. Cached 1h server-side. **Calendar auto-scheduler**, `POST /api/tasks/schedule` reads busy intervals from Google Calendar cache + scheduled_calls + time-pinned tasks, greedy-fits the day's involved-scope tasks (largest first; deep-work prefers morning, admin prefers afternoon). **Global ⌘K palette**, mounts once at app root, fires from any signed-in route (modifier-gated so plain "k" in inputs doesn't trigger), 300ms debounce → `POST /api/tasks/parse` → live preview with resolved entity chips → Enter creates the task. TopBar pill restyled to "⌘ capture" + clickable. **Janitor Sentinel slice**, sister to the email slice; finds deals with `last_touched_at < now-14d` not in closed-stages, generates one grounded suggestion per stalled deal (cap 3/user/day; one live suggestion per deal, with a 3-day default due date). Same Mon-Fri 08:30 + Mon 06:00 cron. Manual trigger via `run-janitor-once.yml` workflow.
  - **A task carries its source** (#832, November 2026): a task made from an email keeps the email, thread, mailbox, subject, sender and date; a sequence step task keeps its campaign, contact, step, previous step date, channel and LinkedIn address (`source_ref`, filled by the mail autopilot, Sentinel and the campaign runner, backfilled for existing tasks). Where the task is worked (the calendar popover, the Context Lens, the edit dialog, the task card) a source block shows the email's text with Open email and Reply into the mail page, or the step's message to copy, the previous step's date and the reply check (a note such as no reply from the contact since a date, or that the contact replied and the step should not fire) with Mark sent and Stop sequence. Only tasks, mailboxes and contacts the caller may see; the connector returns `source_ref` on tasks.
  - **Completion time** (#1610, 5 December): a task set to done or completed through any route (the app, `PUT /api/tasks/{id}`, `PATCH /api/v1/tasks/{id}`, `POST /api/tasks/{id}/complete`) carries `completed_at`; saving a task that is already done keeps its first time, and reopening it clears the time.
  - **Today's Focus card (Phase B)**, daily TaskRanker agent at Mon-Fri 06:55 Europe/London (5 minutes ahead of the campaign-runner so the focus card is fresh before any new step-2/3/4 tasks land). Per-user `priority_mode`: **Revenue** (deals near close, warm reply windows, high-value campaigns) · **Cost** (vendor renewals, expense audits, recurring-spend reviews) · **Balanced** (60/40 weighted blend). Three-mode pill on the focus card switches mode + instantly re-ranks (no 60s wait for the next cron). Top 3 still-open tasks render at the top of `/tasks`, with a one-line italic AI rationale per row (e.g. "overdue + warm reply window"). Rolling: when you complete a task, the next ranked one auto-promotes from the cached `ranked[]`. Manual **Refresh** button re-ranks on demand (rate-limited to 1/min/user). **Reserved**: greyed-out "Include private life" toggle wired schema-side (`users.include_private_chores` + `task.source` field) for the future Private Chores project.
  - The old kanban + list task views, subtasks/checklists, and comments were retired with the Pulse rewrite, they re-land in a future phase if usage signals call for them.
- **Projects**, Full workspace page per project (`/projects/:id`): click-to-edit name/description with autosave + "Saved" flash, drag-and-drop task board (To Do / In Progress / Done) with per-column quick-add + a list view, inline team management (add/remove members, synced to the project chat channel), target date, linked deal, progress tracking, auto-created chat channels
- **Companies**, Target company management with industry, size, and contact tracking. **AI-native typeahead** suggests existing org records + Claude lookups when adding a new company; **AI Enrich** fills missing fields (industry, size, location, founded year, HQ, competitors, key products) on existing records. Single-record and bulk-up-to-20 enrich.
- **Custom Fields**: every org can extend the core schema with their own taxonomy via Settings → Custom fields (org admins; gated to `owner` / `admin` / `super_admin` / `deputy_admin`). Super-admins additionally see the same panel at Admin → Custom Fields. Four field types (text, dropdown, number and date), per `(org, entity_type)` namespace, applies to contacts / companies / deals, and since 20 December to the catalogue's products (#1841; no field groups for products). A number field takes whole numbers only or decimals and an optional unit label (m, ft, EUR) shown after the value; the app reads and shows numbers the way the user's app language writes them (12,5 in German, 12.5 in English) and sends them as JSON numbers; dates are edited with the native date picker, stored as `YYYY-MM-DD` and shown in the user's language. A field's type can change only while no record holds a value for it. Any field can be marked required: a person creating a contact, company or deal (the app's create dialogs, which show the entity's custom fields with an asterisk on the required ones, /v1 contacts, companies and deals, the connector's create tools, the CSV import) must give it a value, and an edit cannot clear one (422 naming the field; an import reports the row and imports the rest). Records made before the field became required keep saving without it. Automatic inbound records never need one and are never refused for a value, so a lead is never lost: web form leads and /v1/leads, /v1/capture and card capture, bookings, signups and checkouts, and companies made from a contact's company name; a value that does not fit its field there is kept in the record's notes as "Label: value" instead. The one click paths that create a record without collecting custom fields stay exempt too: accepting a research prospect, adding a suggested person, an HR candidate disposition, and the companies the contacts and deals importers make from a company name. The company picker on a contact's page is a person making a company: while a company field is required it opens the New company dialog with the typed name. Values live in a `custom_fields` dict on each entity row; values stay on rows when a definition is deleted (recreating the same key restores them). Filterable on every list page, on the server (Any / value / (Empty) for dropdowns, substring contains for text, equal / greater / less / between / empty for numbers, before / after / on / between / empty for dates; multiple filters AND together). Shown and sorted on the lists: each list's Columns menu (Contacts, Companies, the Deals list view) lists the workspace's custom fields, remembered per user and list in the browser; a chosen field shows in every row as a labelled value ("Bootslaenge: 12,5 m", "Kranung: 14.05.2026") in a fixed slot, left empty where a record has no value, so the values line up down the list; the sort menu orders by any custom field ascending or descending on the server (`sort=cf.<key>&order=asc|desc`, empty values last), together with the filters and Load more. A deleted definition leaves the menu and the rows. Companies and Deals keep saved views (filters and sort) like Contacts; a view naming a field the workspace does not have drops that filter. The Deals list view also sorts by close date, deals without one last in both directions (GET /deals and the connector's tako_list_deals).
- **Calendar** (rebuilt in November 2026, epic #813, plan `docs/plans/2026-11-07-calendar-rebuild.md`): one page at `/calendar` with day, week, n days, month, agenda and year views, keyboard shortcuts, create, move, resize and edit in place, a rail of layers (your calendars, TAKO meetings, bookings, calls, task deadlines, deal closes, colleagues) with colours per source, working hours, overlapping events in columns and a cascade, a deadline row of at most three a day then "+n". **One time model**: events keep their own clock, so a series started in March still shows in November, a weekly meeting stays at its hour across the clock change, a multi day event shows on every day it covers, and invitation files carry the right times (#812, #816, #821, #823, #826, #828). **Personal by default**: your calendar is yours; colleagues appear as a layer showing details or busy time as each of them chose, only the organiser edits, private events stay private, and the calendar settings sheet on the page connects calendars, picks colleagues and sets who sees yours (#829, #831). **Every CalDAV calendar two way**, IONOS, iCloud, Nextcloud, Fastmail and the rest, signed in with the mailbox's own sign in where there is one (#819), next to the Google sync. **Follow ups from the calendar** (#833): one owner's sequence steps of one campaign fold into one pill a day that opens a follow up queue (the message to copy, Mark sent, Skip, Stop sequence, keyboard), and the task popover works the task: due state, owner, linked records, its source email or step, Mark complete, Snooze, Open. The classic page was retired on 7 December (#1641): `/calendar/classic` redirects to `/calendar`, and a link that names an event (`/calendar?event=<id>`) opens it there with its full panel (a sheet from the bottom on a phone). **Per-event reminder lead-time** (None · 5 / 10 / 15 / 30 min · 1 hr · 1 day), 60s cron fires an in-app `appointment_due` notification at the configured offset with a two-tone WebAudio chime + sonner toast (chime mutable per-user under Settings → Profile). Covers `calendar_events` + `scheduled_calls` + booking-confirm rows. **Recurring events**, Daily / Weekly / Monthly / Yearly + interval + end condition (Never / After N / On date) on the Create + Edit dialogs; instances expand at read time, edits to any occurrence update the series anchor. Clicking a task pill on the calendar deep-links into the full task edit dialog, the target task is fetched by id when it isn't already in the loaded Pulse feed, so calendar tasks always open their own dialog instead of dropping the operator on the task list. Tasks/deals with date-only due_dates now render correctly in the all-day strip instead of piling up at the 07:00 row. **Meeting notes from a transcript**: paste a meeting's transcript or upload the Teams transcript file (.vtt or .docx) on a TAKO event; TAKO reads all of it and writes summary, key points, decisions and next steps onto the meeting and onto the linked contact, deal or company's History, and files the next steps as suggestions in the review queue. **Reading an event** (#1716, 9 December): the popover keeps its title (two lines) and its actions (Join, Change, Cancel, Open) in view and only the details between them scroll, on a phone as a sheet; notes and host notes show six lines with Show all.
- **Campaigns**, Multi-channel (Email via Resend + Kit.com, Facebook, Instagram, LinkedIn), rich email editor (subject + Markdown body + live HTML preview + AI draft), AI-powered drafting (purpose + tone), channel picker on create, social campaigns linked to Listeners. **Per-recipient delivery tracking** with status pills (delivered, bounced, recipient_unknown, inbox_full, deferred, failed, replied, opted_out, pending) driven by Resend webhooks; aggregate counts denormalised on the campaign for cheap list rendering. **Send-batch semantics**: a "Send" only mails recipients whose row status is `pending`, already-delivered/bounced/replied rows are skipped, so adding new people to a sent campaign and pressing Send again only mails the new ones (no re-spam path). **Pending vs Deferred are separate aggregates**: the UI exposes a "Retry N deferred" button (orange band) distinct from "Send to N pending" so operator intent stays explicit. **Provider-safe pacing**, `RESEND_SEND_DELAY_S` (default 250ms ≈ 4 sends/sec) keeps batches under Resend's request-per-second limit. **Add to campaign from Lead detail**, single-lead button on the Lead detail dialog plus the existing bulk-list flow. **Closed-loop replies**, inbound replies are received via Resend Inbound, matched back to the recipient row OR to the underlying lead (via from-address) for transactional sends that bypassed campaigns, and surfaced inline with the full body (fetched from Resend's `/emails/receiving/{id}` API; HTML-only replies render sanitized via DOMPurify when no plain-text part is present). **Self-sourced loop guard** drops inbounds from our own sender domain (bounces, auto-replies, forwarded copies) so they don't overwrite `last_reply_from`. **BCC outbound capture** logs operator replies sent from their own mail client when they BCC `tako@tako.software`, with sender identification via user email or `email_aliases`. **AI suggestions on replies** classify intent (interested / objection / not_now / out_of_office / unsubscribe / question / other), draft a contextual response, and propose follow-up tasks; one-click **Send reply** (with `In-Reply-To` threading) and **Create task** (auto-linked to the lead/deal). **Soft delete + restore**, deleted campaigns + per-recipient history move to /trash; restoring brings the entire send history back intact. **Filter recipients by status** in the detail view. Sent campaigns can be renamed but content stays frozen post-send so history isn't rewritten. **Segment sends and first contacts** (#1634, 7 December): Send to this segment says how many people can be mailed and who is left out; a send takes up to 5 attachments, 15 MB together; a first contact can go from one of your own personal mailboxes (up to 50 people a send, 20 seconds apart, each in your Sent folder and on the contact, no tracking pixel, an editable last line, a Germany consent notice that asks once); a member counts as having had a meeting only when one took place.
- **Social planner and campaign finances** (#1794, #1797, 18 December): the Social planner button on Campaigns opens a calendar of the posts of all campaigns or of one, with drafts by hand, a CSV import or Plan with AI, approval, and a manual hand over (calendar reminder, copied caption, the live link recorded afterwards); each campaign also has a Campaign finances card (budget, actual spend, revenue target and cash received, entered by hand in one currency). Guide: `docs/product/campaign-planner.md`.
- **Products as records** (#1839, #1841, 20 December): under ERP, Products, each product has its own custom fields (defined in Settings, Custom fields, entity Product), up to 12 pictures that the Shop shows as well (the first is the main one and the list shows it as a thumbnail), and an Interested deals card with every deal that carries the product as a line item. The Products list filters by custom fields, the catalogue exports as CSV with one column per field (`GET /api/export/products`), and the AI connector reads a product with `tako_get_product`. A yacht, a car or a flat is a product with its fields, and its buyers are the deals.
- **Marketing campaigns and projects** (#1606, 5 December): a marketing campaign links up to 10 projects, on the campaign page (not in the create dialog). For each linked project the page shows the tasks done of the total and the next five open tasks with due date and assignee; the project page links back to its campaigns. A done task of a linked project that is tied to the contact of a campaign member, or to the company of one, and was completed on or after the campaign's start, counts as reached; a calendar event linked to such a task counts as meeting; a stage set by hand stays. Reading the progress (`GET /api/marketing-campaigns/{id}/projects`) and changing `project_ids` need access to tasks. The AI connector's campaign tools do not take `project_ids`.
- **Per-entity History**, Every Lead / Contact / Deal / Company detail dialog has a unified activity timeline aggregating emails sent (with full body + delivery status + provider error), tasks, deals, conversion events, chat activity, and creation/update anchors. Each row drills down to the granular trace; email rows link directly to the relevant Campaign detail.
- **Listeners**, AI social listening agents: keyword monitoring, Claude-powered hit classification (buying signal / complaint / question / mention / noise), confidence scoring, sentiment, suggested replies, auto task creation, digest reports, Meta Graph poller, Chrome extension device-code pairing
- **Files** (rebuilt from November 2026, epic #854, plan `docs/plans/2026-11-09-files-rebuild.md`): a library at `/files` with **folders** you create, nest, rename and move, each shared with everyone in the workspace, with chosen colleagues, kept to yourself and the admins, or kept to yourself alone (Only me, not even admins, offered to the folder's owner only: nobody else opens it or anything below it, and it stays out of lists, search, downloads, the workspace export and API key access, #1787; a folder inside a restricted folder is restricted at least as much, admins have access to every folder but another member's only me folder, and a folder only ever removes access the other rules grant); **versions** of a file with who, when and a note, every version downloadable; **search inside files** from the page's search box (PDF, Word, spreadsheets, text, CSV, JSON and HTML, with the place of the match shown), which returns only files the person could download; a **Files card on every deal, contact and company** with upload by button or by drop; a file **linked to a contact, a company or a deal from its detail dialog**; a file **moved** from its row with **Move to folder**, a picker listing every folder the member may enter with a search that shows each match's path and marks the current folder, in the same dialog as the selection bar's Move (#1716; the folder tree stays in view while a long list scrolls, and a file dragged onto a closed folder opens it after `SPRING_MS` = 700 ms); a file **renamed** from its row or its detail view (#1385, #1389: only the display name changes, the type stays, and versions, share links, deal rooms and links are untouched; the file's history records the rename; whoever may delete or move a file may rename it); **tracked share links** for people outside the company (expiry, optional passcode, downloads on or off, withdraw at any time; the sender sees opens and downloads with their times, is notified on the first open, and the open is noted on the contact; the recipient needs no account and opens the link at `/shared/<token>`; HR files and recordings cannot be shared; the link's record keeps the time and computer or phone, never an address); **file requests**: a link on which a customer or candidate without an account hands in documents against a checklist, straight onto a deal, contact or company (page `/request/<token>`; every upload is malware scanned and refused when the scanner is unavailable; the sender can never view or fetch anything; expiry, a file limit and an optional passcode; files that came in this way are marked as received from outside and are never summarised by AI unasked); **deal rooms**: one page per deal for the customer, without an account (`/room/<token>`), with a welcome message, the files the seller chose and next steps for both sides; the seller sees opens, which files were viewed and how long the room has been quiet, on a card on the deal's page; the same expiry, passcode and withdrawal as share links, and the deal's own fields never leave; a **history** for every file (who uploaded, versioned, downloaded, moved, linked, shared or opened it, and when; kept 400 days, and kept for a deleted file) with an activity view for admins; a **full export** for owners and admins (one archive, ready for 24 hours: every file and earlier version in its folder path, a manifest in JSON and CSV with links, summaries and checksums, folders with their sharing, share, request and room records without their secrets, the history and the text kept for search; chat files, signing documents, invoices and website images are not part of it); drag files onto folders, select all and a marker on files shared outside; files in the quick search bar beside contacts, companies and deals, found by name or by a word inside them; from the mail composer a file goes out as a tracked link instead of an attachment (one action on the attachment row, or "Insert a tracked link to a file"; a hint on large files); AI summary and one click tasks from its suggestions as before. Behind it: uploads read in chunks up to the workspace limit, programs and scripts refused by content, **malware scanning** by ClamAV on the server (an infected upload is refused, a scanner that is down never blocks an upload, the row says clean or unscanned), each file's bytes stored once per workspace by content (`backend/storage/`), and the record's visibility, the data areas, the HR fence and the folder rule applied wherever a file is reached by id or by list (the page, mail attachments, campaigns, the API, the connector). The text of HR files, recordings and transcripts is never kept for search. **AI documents** (#1593, 4 December): the texts TAKO's AI reads and answers from, called the knowledge base before, are a category inside Files, listed in the Files folder list with a short explanation; the menu has no separate Documents entry, and the addresses `/documents` and `/documents/<id>` keep working. A person whose role may change Files creates and edits AI documents in the app (title, text, collection and tags); a person with Files on Read only reads them. A changed text is saved as a new version next to the versions the AI assistant wrote, and earlier versions stay readable. When two people edit one AI document at the same time, the second to save is told that someone saved first and keeps the typed text on screen instead of overwriting the other version. **Captions and many files** (#1624, #1627, 7 December): the rename dialog changes a file's caption, a new version can carry its own, the row shows the version from the second; Upload files, Upload folder and a desktop drop take several files, a folder with its subfolders (an existing folder of the same name is used) or both, at most 500 files or 2 GB, with a progress list; a file's AI summary follows in the background during a batch. Since 17 December (#1816) the list, the file dialog (Last updated), the preview, the version history, the Documents list and the document page show when it was last updated with date, time and time zone on the viewer's clock; a new version or a document revision moves it, a rename or a change of the record link does not.
- **Signing**: a PDF goes to one to five signers who sign one after another through an emailed link, without a TAKO account, by typing or drawing their signature. Templates carry placed fields (signature, initials, date, text, checkbox) per signer role; reminders go out by themselves on day 3 and day 7 of a signer's turn and then weekly until the request expires (30 days by default); Send for signature starts from an upload, a deal (with the deal's contact as first signer and an optional stage to move to on completion), a quote or an employee file. Everyone receives the sealed PDF with an audit certificate. The level is the simple electronic signature under eIDAS. On sale as a component of its own since November (#683, see [Pricing](#pricing)); rollout facts in `backend/signing/README.md`.

### AI Features (Claude)
- **Lead Scoring**, AI assigns a 1 to 100 quality score based on profile completeness and signals
- **Lead Enrichment (web-grounded)**, Researches the lead's company via Anthropic web search and fills company info, tech stack, interests, recommended sales approach, with citations, per-field confidence, and Verified/Unverified marking. Falls back (clearly marked unverified) when web search is unavailable
- **Research language** (#1559, #1561): the free text of automatic research (enrichment, qualification, dossiers and discovery) is written in the workspace's language setting, else the language most members saved, else the language of the person who started the run, else English; names, addresses, codes and fixed choices stay as they are
- **Call scripts in the workspace's language** (#1574): the approach briefing a rep reads before a call (angle, opening line, talking points) is written in the workspace's language, by the same rule as research; a briefing kept in another language is written again when the contact is opened in Work Mode.
- **Research Autopilot**, ICP profiles (Settings → Research) drive a weekly web-research discovery agent that stages deduped prospect suggestions for one-click conversion to leads; on-demand company/lead/deal dossiers (news, key people, talking points, cited); meeting-prep briefs auto-compiled before calendar meetings with CRM-matched attendees **Business email addresses and finding people** (#1637, #1638, 7 December): Find address on a contact without one researches an address in public sources and lists candidates (Found or Inferred, confidence, source) that a person approves with Use this address; an ICP profile can also name roles, 1 to 3 people per company and a campaign, and Find people (once, or every week when the profile says so, off by default) lists matches with their source for Add or Dismiss; nothing is added automatically.
- **Company Suggest + Enrich**, Typeahead while creating a company merges hits from your own data (existing companies + names referenced on leads/contacts) with Claude-powered "what is this company" lookups. Operator-confirmation required (AI suggestions tagged "Verify"). Existing company records get a one-click **AI Enrich** that fills empty fields without overwriting operator-set ones; bulk variant up to 20 at a time.
- **Email Drafting**, Personalised sales emails with tone/purpose selection, embedded in the campaign editor with live HTML preview
- **Rewrite with AI** (#884): every email editor has "Rewrite with AI": choose a language (English, German, French, Spanish, Italian or Dutch) and a tone, add your own instructions, and undo. "Draft intro email" in To reach today opens in an editor that can be edited and sent.
- **Customer mail on the record** (#885, #887): a switch per workspace, off by default, set by its owner or admin. While it is on, email exchanged with a contact is linked to that contact automatically, including a reply in the same conversation from another address at the contact's company; a workspace owner or admin can read such mail from the record, read only, and each reading is logged; the rest of every mailbox stays private, and members see a notice in their mailbox settings. Mail involving job candidates, colleagues, junk and mass mailings is never linked. A sent email on a record says "No reply yet" or "Reply received on" a date. The privacy page describes it.
- **Reply Triage**, Inbound replies are auto-classified by Claude (intent + summary), get a drafted contextual response, and propose 0 to 3 follow-up tasks. Visible inline in the campaign detail expand row with one-click Send / Create Task.
- **Inbound Email Autopilot**: every fresh inbound email is auto-attributed (sender matched to contacts/leads, contact links created), intent-classified (interested / question / meeting request / objection / support / invoice / unsubscribe / newsletter / spam), and, when a reply is warranted, arrives with an AI-drafted response in the sender's language built from thread + CRM context (booking link included for meeting requests). Concrete follow-ups land as pending task suggestions. Runs as a budgeted queue worker so AI never slows mail sync; org toggle under Settings → Email compliance. Since #763 mail reaches the model only inside delimited blocks, and a draft or task suggestion that brings an address or a link of its own is withheld.
- **Mail assistant** (#781, #791, #800), with the workspace AI switch on: ask the mailbox a question from the search box, get an answer with its sources and summaries of conversations, confirm drafts, tasks and CRM links it proposes, and take or dismiss a suggested next step per message; nothing is sent. Details under [Communication](#communication).
- **AI Agents (agent core)**, In-platform Claude agents with real tool use (search CRM, read records, pipeline summary, the asker's tasks, file task suggestions, writes are always human-approved suggestions). Mention **@tako** in Team Chat for grounded answers; **Berny**, the chief-of-staff agent, runs on the same framework. Personas/models/toggles live per-org in Settings → AI Agents; every run is traced (tool calls, tokens, cost) and spend is feature-attributed against the daily cap.
- **Call Intelligence**, Voicemail and call transcripts are summarised (summary + sentiment) onto the call log, with follow-up suggestions filed for approval.
- **Scout, market changes into deal tasks** (#682): off until an owner or admin names up to 15 competitors and 10 market topics in Settings. Every weekday at 06:35 London one grounded web search per workspace asks for material changes of the past week (pricing, funding, leadership, launches, wins and losses, outages, acquisitions), each with its source; findings without a source or older than 90 days are dropped. A finding that touches a live deal (the competitor named on the deal, its company, its contacts or their activities) becomes a task on that deal for its owner, and a daily note in the knowledge base lists what was found. No model call decides the matching, and the run stays inside the workspace's daily AI cap.
- **Connector for Claude and other MCP clients** (`docs/mcp-connector.md`): the remote MCP server at `https://tako.software/api/mcp`, signed in with OAuth and a TAKO consent page that shows the scopes asked for. Besides records, pipeline, tasks and documents, it now reads your own mail (`tako_list_emails`, `tako_get_email`: the mailboxes you may read in the app, never a colleague's personal mailbox, #727), posts to team chat (`tako_post_chat_message`, #728), sends drafts to colleagues (`tako_send_email_draft`, internal recipients only, #728), and plans, changes and cancels TAKO meetings with their invitations (`tako_create_meeting`, `tako_update_meeting`, `tako_cancel_meeting`; people outside the workspace are mailed only when the call asks for it, #736). Since 26 November `tako_update_document` also adds a section to the end of a text or markdown document (`append`, with an optional `heading`, #1402, #1403): the server reads the current version, adds the text and saves a new version, so earlier text stays, two appends at the same moment both land, and PDF and Word documents are refused. The documents it reads and writes are the AI documents category in Files; since 4 December people can create and edit them in the app too, and a save from the app or from the connector is one version history. Tool names are unchanged. Every tool follows the user's role, data areas, field groups and the member data lock. A client that registers without naming a scope, as ChatGPT does, is accepted since 5 November (#731): checked on production up to TAKO's consent page.
- **Lead Summary**, Comprehensive AI profile analysis
- **Smart Search**, Natural language search across all TAKO data
- **Call Analysis**, AI feedback on recorded calls (score, strengths, improvements, next steps)
- **File Analysis**, Auto-summary and follow-up task suggestions on uploaded documents
- **Hit Classification**, Claude classifies social Listener hits in real time: category, confidence, sentiment, suggested reply
- **Digest Reports**, AI-generated daily/weekly summaries of Listener activity with recommended actions
- **Included AI**, Licensed TAKO instances ship with unlimited access to Claude via the platform key. Bring-your-own Anthropic key is also supported per organization (Settings → Integrations).

### Automation / Campaign Agent
- **Daily campaign-runner**, Mon-Fri 07:00 Europe/London cron via APScheduler iterates active campaigns, decides which leads are due for a step-2/3/4 follow-up, drafts each message in the operator's voice via Claude (`tako_ai_text`), and creates a ready-to-send Task with the draft body in the description. The operator opens TAKO, sees the day's drafts, copy-pastes to LinkedIn, done in 30 minutes.
- **Sequence config**, Per-campaign `sequence_config_key` (e.g. `outsourcing_beachhead_v1`) defines step count, delays (e.g. +0/+4/+9/+14 days), prompt templates, and voice rules. Adding a new campaign type = add a SequenceConfig + reference it from the Campaign doc. No new code per campaign.
- **Daily per-step cap**, `agent_daily_step_limit` (default 50) caps tasks-created-per-step-per-day. Leads are pre-sorted by `ai_score` desc (with a contactable + recency tiebreak) so the cap surfaces the highest-quality leads first; the rest roll forward to tomorrow. Prevents day-1 blast scenarios where 250+ tasks land in a single morning.
- **Triage tools**, One-shot admin actions in Settings → Organization → Campaign Agent:
  - **Bootstrap campaign**, create / update a campaign doc with `sequence_config_key` + `tag_filter` + daily cap.
  - **Run daily agent now**, manual trigger with a 90-second poll loop and inline result stats.
  - **Triage agent tasks**, keep top N by `ai_score`, soft-delete the rest (recoverable from /trash). Has a Preview mode.
  - **Cleanup link-less tasks**, soft-delete agent todos whose description has no http(s) URL (typically drafts for leads with no `linkedin_url`).
- **Idempotency**, Re-running the cron on the same day creates no duplicate tasks (Step N regex match on titles). Re-pressing "Send daily agent now" is safe.
- **Audit trail**, Every run writes a `db.agent_runs` row (`kind: campaign_runner | triage | triage_no_link`, stats, run_at, started_by_user_id) so operators can see what the agent did over time.
- **Out of scope (deferred)**, `reply_triager` (overlaps with the existing inbound email triage; will revisit when the LinkedIn channel ships via Unipile so the new path can be LinkedIn-only) and `prospect_discoverer` (source classes are documented stubs).
- **Source scaffold + architecture docs**, Reference scaffold (architecture write-up, integration guide, agent + scheduled-task Python files) lives at `docs/Automation/`. Files promoted from there into `backend/agents/` and `backend/scheduled/` are the live ones; the scaffold copies stay as "what was originally proposed" reference for the deferred pieces above.

### Communication
- **Inbox (TAKO Mail)**: native email integration via IMAP and SMTP. Three panes at `/inbox`, each scrolling on its own (#739): the navigator (views, every mailbox with its unread count, All mailboxes when there are several, saved views), the list (messages, or conversations) and the reading pane; on a phone one pane at a time (#794). What the rebuilt mailbox does is in the next bullet. **Setup wizard** at `/settings/email/add` with provider-specific guides for Gmail · Outlook / Microsoft 365 · iCloud · Custom (Fastmail / Migadu / your own server). **Edit account settings** via pencil icon on each row at `/settings/email` (also reachable as a dedicated **Email** tab on `/settings`): change display name, IMAP/SMTP host + port + SSL/TLS, signature HTML, or rotate the password. Server re-runs the IMAP + SMTP probe whenever connection-shaping fields change so a bad save can't break the poller; password rotation re-encrypts under the same `credentials_id` so the FK on account + email_links rows survives. **How a mailbox signs in**: Gmail, iCloud and other IMAP servers take an app password; a Microsoft 365 mailbox connects with Microsoft sign in (Entra OAuth, XOAUTH2 over IMAP and SMTP, `backend/mail/oauth_ms.py`), because Microsoft no longer accepts passwords for IMAP. **Personal mailboxes, named readers and shared mailboxes** (#733): a personal mailbox is its owner's; the owner may name up to 20 colleagues who can read it (a reader cannot reply, delete, log or send from it, and stops reading the moment they leave the workspace), every change to the readers is audited first, and workspace admins can repair a colleague's connection but never open their personal mail. Shared mailboxes are read by the workspace's admins, with the assignment / "Create task from email" surface for distributing inbound. **AI summary** on fresh inbound mail (one or two sentences via Haiku, in the recipient's TAKO language, written from the cleaned preview, #740): machine mail and the backfill of older mail get none, and a day at the AI cap leaves the summary empty rather than stopping the sync. **Log to CRM** by hand, a multi-select picker over contacts / deals / companies, keeps a copy of the message on the record; the inbound autopilot links the sender's contact or lead by itself. **Compose** with tiptap rich-text (bold / italic / link / bullet / numbered), variable-template-aware (`{{first_name}}` / `{{company}}` etc., the same vocabulary the campaign sender uses), localStorage draft persistence keyed by composeId so accidentally closing doesn't lose work, and since #787 an autosave of the draft to the server every 10 seconds. **Sent-folder sync** via IMAP APPEND so messages composed in TAKO appear in your real Sent folder threaded correctly. **What TAKO keeps per message**: the headers, the sender's and recipients' names, a cleaned preview of up to 500 characters of the message's own words (#740, decided on 6 November), the read state (#755), the AI summary, the autopilot's classification, and the CRM picture with the priority (#763). Bodies of received mail are not stored: TAKO fetches them from your mail server when a message is opened, or for the moment the autopilot reads one, and keeps the body only of a message you log to the CRM and of the mail you write in TAKO. No relays (your SMTP, your deliverability); no tracking pixels, ever. A conversation's summary is cached with the ids of the messages it covers, never a body (#781); an attachment saved to Files becomes a file of that record (#798). **New mail and read changes are pushed** to the open page within seconds through IMAP IDLE (#797), with the **30s polling** on `/inbox` kept as the fallback (a server without IDLE, or more than 8 IDLE connections in a workspace); **60s active-cadence / 5min sleeper** APScheduler poll cycle in the background. **Server-side delete reconcile**: UID-compare every cycle so deletes in Apple Mail / Gmail web propagate to TAKO; **Refresh button triggers an on-demand poll** (not just a re-paint) so the gap closes within seconds rather than 60s. **Bell pings** on inbound from a known CRM contact / lead (newsletters and unknown senders stay silent, so no bell-spam). **Backfill skips AI summary + bell** so cold-start doesn't burn the AI cap or dump 200 notifications on day-one connection. **Hover-row trash + detail-header Delete** with optional "also remove from real mailbox" checkbox (IMAP `STORE \Deleted` + EXPUNGE). **Compose pre-fills To** from the linked contact (preferred) → linked lead → primary contact at the company, with full overwrite. Master credential key (`TAKO_EMAIL_CRED_KEY`, libsodium secretbox) is non-negotiable: backend refuses to start without it. Production setup walkthrough at `docs/email/PRODUCTION_SETUP.md`.
  - **Internal senders, priority, invitations and filing** (#1687, #1698, #1697, #1682, 8 December): one rule (`backend/mail/internal_senders.py`) says a sender is internal when it is the mailbox or one of its aliases, any workspace mailbox, a workspace person, an address at a verified company domain or TAKO's own sending domain (a TAKO relay whose Reply-To is outside stays external). Internal mail scores 0, gets no CRM suggestions and shows a quiet "TAKO notification" card instead of the offer to create a contact; a reply from inside the workspace to a campaign is recorded without a forward, a bell or an AI suggestion, and DMARC reports are never relayed. On inbound mail the CRM contacts in To and Cc count as people on the mail, and a calendar invitation that carries a CRM contact, company or domain contact earns the triage term `meeting_contact` (25 points) with intent meeting request; the score version is 2. In the reading pane an invitation lists each attendee in one compact row (name, Organiser or Attendee, status chip, shortened address, company, CRM link or Create contact), and every response status has a label in all eight locales. A message is linked to a deal by its reference code and by conversation inheritance; the workspace switch `mail_link_colleagues_enabled` (off by default, a settings card) lets new messages in another mailbox inherit the deal their conversation is on. A reader the mailbox owner named may file a message onto a deal only when its conversation is already on that deal and the reader can see the deal ("This conversation is on <deal>", button "File this message there"); anything else stays 403, and the link records who filed it.
- **The rebuilt mailbox** (#737, merged on 6 November, live since release v2026.11.07). Every control asks its route first, so a server without one shows the inbox as before.
  - **Read state** (#755, #783): read and unread follow the mail server both ways: a message read on the phone shows as read, and a mark made in TAKO is written back to the mailbox (on by default, switched off per mailbox). Opening a message marks it read for the people who may change the mailbox, never for a named reader. Unread counts beside each mailbox, each watched folder and the Inbox tab.
  - **All mailboxes** (#762, #783): every mailbox the person reads in one list, newest first, each row naming its mailbox. A named reader's rows stay read only; a colleague's personal mailbox never appears, an admin's included.
  - **Conversations** (#757, #784): a toggle, remembered in the browser, lists one row per conversation; the reading pane shows its earlier messages oldest first, sent mail included. A conversation held by two mailboxes is one row.
  - **Rows and reading pane** (#740, #772): names instead of addresses, unread in bold, times in the user's language and time zone, a chip line only when there is something to say, comfortable or compact density; Reply all (`a`), and To and Cc by name. Remote images wait for "Show images" and then load through TAKO's image proxy (#756), which blocks known trackers and tracking pixels, so the sender's server never sees who opened the mail.
  - **Search** (#770, #772): `/` focuses the box; `from:`, `to:`, `cc:`, `subject:`, `has:attachment`, `filename:`, `is:unread`, `newer_than:`, `older_than:`, `after:`, `before:`, `in:`, quotes and a leading minus become chips, over one mailbox, several or all; accents never matter, and a count past 1,000 reads "1,000+".
  - **Writing** (#775, #778, #787, #792, #793): replies that quote the original (the server adds the quote and the threading headers, the attribution in the writer's language), forward with the original's attachments (`f`), snippets from the toolbar or `/` at the start of a line with `{{first_name}}`, `{{company}}` and `{{booking_link}}` filled from the recipient's contact (managed in Mail settings), suggestions for To, Cc and Bcc from contacts and recent correspondents, undo send (every send is held 10 seconds), and scheduled send (tomorrow at 8:00 or 13:00, next Monday at 8:00, or a date and time, in the user's time zone) with a Scheduled view to cancel. A held or scheduled reply or forward keeps its quote and its attachments. A named reader cannot reply or forward. Since 4 December (#1585, #1591) the compose window shows the signature of the sending mailbox under the text; it is added when the mail is sent. The mailbox settings window asks before it closes with unsaved changes, keeps Save in view and confirms a save. Since 5 December (#1572, #1600, #1602) the compose window and Approve and send ask once before a mail goes out that mentions an attachment and carries none; the quoted text of the mail being answered does not count, and a bulk send of drafts leaves such a draft out. The AI connector's `tako_send_email_draft` refuses it unless called with `confirm_no_attachment: true` (`docs/mcp-connector.md`).
  - **Selection and bulk actions** (#769, #783, #786): `x`, click and shift click, or every row of the view on the server; mark read or unread, archive (`e`; moved to the server's archive folder when write back is on), snooze, move, assign (shared mailboxes), log to CRM, create tasks and delete. Archive, snooze and read state come with a 10 second undo. Archived and Snoozed tabs, with Unarchive and Wake now.
  - **Views** (#795): Needs reply, Deals (largest open deal first), Unanswered, Assigned to me and With attachments, plus up to 30 saved views per person (search, mailbox, view and filters). They work with the AI switch off.
  - **Follow up detection** (#780): a conversation waits from the first mail it sent outside the workspace that no recipient has answered; auto replies and machine senders answer nothing, and a reply in a colleague's personal mailbox does not end your wait. Unanswered lists the conversations waiting three days or more, the longest first. A reminder per person and conversation (`PUT /api/email/threads/{thread_id}/reminder`, 1 to 90 days) rings the bell if nobody has answered by then; the app has no button for it yet.
  - **CRM rail** (#768, #784): beside the message, the contact (title, status, owner, last touch), the company with its open deals, each deal with stage, value (or "hidden") and next step, open tasks, the campaign and bookings; for a sender TAKO does not know, a card from the signature with Create contact. Records the person may not see stay out.
  - **Priority** (#763, #784): a score per row from its terms (open deal weighted by stage, needs a reply, urgency, days waiting, customer or qualified contact, campaign reply; an automated sender scores 0), a Why panel listing each term with its points, and a Priority first sort.
  - **Attachments** (#798, #803, #806): Save to Files puts an attachment on a contact's, company's or deal's Files under that record's permissions (not for a named reader; HTML, SVG, XML and scripts are stored as plain downloads), and PNG, JPEG, GIF and WebP images up to 5 MB preview in the pane.
  - **Shared mailboxes** (#796): internal comments on a conversation, kept as a thread in the mailbox's own team chat channel, seen only by the people who read the mailbox, never sent and never read by the chat assistant or the connector; and a notice naming who else is viewing or replying.
  - **On a phone** (#794): below 768 px one pane at a time, with the mailboxes as a sheet; swipes on a row (right: read state, or archive on a long swipe; left: snooze until tomorrow at 8:00) with a 10 second undo; a bottom bar with Reply, Archive, Snooze, Mark unread and Delete; the CRM rail and the assistant as sheets.
  - **Long lists** (#801, #804): past 300 loaded rows the list draws only the rows near the screen, so 5,000 rows scroll like 50, and the keyboard cursor and the screen reader positions stay right.
  - **Keyboard and accessibility** (#761, #799): `j` and `k`, Enter, Esc, `x`, `#`, `r`, `a`, `f`, `u`, `e`, `l`, `t`, `/`, `?` for the help sheet, and `g` then `i`, `s`, `d`, `t`, `n` or `$`; dialogs hold the focus and close on Esc; every text pair on the mail pages reaches 4.5:1 contrast, and axe finds nothing on the list, the pane, the composer or the assistant.
  - **Speed** (#771): an IMAP session pool per mailbox, so opening a message reuses a logged in session (in the test's measure, 184 ms down to 62 ms per open).
  - **Mail assistant** (#781, #791), with the workspace AI switch on: Ask from the search box turns a question into a filter shown as chips; "Answer from these messages" streams an answer from at most 20 messages with numbered sources that open them; Summarise on a conversation of three messages or more (cached without any body); cards for follow up drafts, tasks and CRM links act only on Confirm and send nothing. With AI off nothing is shown and no model is called; every call counts against the workspace's daily cap.
  - **Suggested next step and the daily order** (#800), with the AI switch on: under the message, the next step (TAKO's reply in Drafts, the booking link in Drafts, or a task) with Accept, Edit and Dismiss, and nothing is sent; once a day per mailbox the AI orders the top 20 by priority with a one line reason, shown only to readers the member data lock does not narrow.
  - **Under the member data lock** (#802, #805): mail search, the assistant's filters and sorts, and saved views match and order only on the deals, stages, statuses and campaigns the member may see; the deal value and urgency sorts fall back to newest first, and the sort chip says so.
- **Call Scheduling**, Calendar-based scheduling with configurable reminders
- **Telephony (live)**, Inbound calls to the org number: configurable greeting (EN/DE TTS) → forward to a team phone (recording notice announced before connecting when call recording is enabled, two-party consent) → voicemail fallback. Missed calls and voicemails create high-priority callback tasks matched to the caller's lead/contact with the recording attached; transcripts flow through an AI analyzer into call summaries + suggested follow-ups. All Twilio webhooks signature-validated. Configure under Settings → Telephony; outbound click-to-call from lead records. Once TAKO holds a verified copy, Twilio's own copy of a call recording, its transcript and message content is deleted there (#773, #766); nothing is deleted before a finished nightly backup that includes the files, and a copy that cannot be made yet is retried and kept at Twilio meanwhile.
- **Telegram** (#674): a workspace connects its own Telegram bot in Settings, Email tab; customers write to it, and the conversation lands in the Telegram inbox (`/telegram`), on the contact's History and in the touch ledger, answered from TAKO. Details under [Recent Updates](#november-2026-telegram-as-a-customer-channel).
- **Google Calendar**, OAuth integration, two-way sync, events displayed in calendar view; **CalDAV calendars** (IONOS, iCloud, Nextcloud, Fastmail and any server speaking CalDAV) sync two way as well, connected from the calendar page's settings sheet or Settings (Google Calendar from Settings only since 16 December, #1784), with the host key and credentials held encrypted on the server (#819, #831)
- **Video meetings (TAKO video)** (#688, #689, #691, #694, #695, #696, #743, #749): meetings on TAKO's own video server (LiveKit), started from a deal, a company or a contact, from a booking or from New meeting. **Plan ahead**: date, time, length, the linked records (one deal, one company and up to 20 contacts, from what the person may see; a deal suggests its company and contacts, a contact their company and open deals, #743), colleagues and up to 20 guests by email; everyone gets an invitation with a calendar file, and changes and cancellations follow the same way, all from TAKO's own sending address under an hourly mail budget; planned meetings show in the TAKO calendar of everyone who may open them. **Guests** join by link in the browser, with no account, and wait until the host or a co-host lets them in. **In the room**: video, audio, screen share, roles (host, co-host, presenter), remove and mute, a stage with pin, full screen and picture in picture. **Recording** starts only when everyone present has agreed, and each answer is stored; the recording and its transcript (self hosted Whisper on the same server, so the audio never leaves it) are filed on every linked record, and the summary lands on each as a meeting activity with follow up suggestions for approval; the meeting shows on each record's timeline, and links can change afterwards without mailing anyone. **Chat in the room** (#749): to everyone or one to one, stored in team chat. A huddle's chat is its channel; any other meeting gets a meeting conversation in team chat that goes on after the call; one to one between colleagues is their direct conversation, and with a guest a private thread kept with the meeting. Guests read only what was written to everyone since they were let in, and lose the chat when they leave. **Huddles** in every team chat channel run on the same rooms, for the channel's members and its guests, and are never recorded. **Booking pages** choose TAKO video or Google Meet per meeting type; a confirmed booking with TAKO video gets its own room and guest link. **Microphone check** (#1396, #1399): before anyone joins, a short check shows a level bar, a choice of microphone, speaker and camera (remembered on that computer) and Test speaker, for members and for guests once the host lets them in; a microphone that does not start gets a plain reason and the fix for Chrome, Edge, Safari, Firefox, macOS or Windows, or a note that another app holds it; in the room TAKO says We can't hear you after 30 seconds of complete silence with the microphone on, and never again for that microphone once it has carried speech in the call (#1736, 11 December), says You're muted when someone speaks while muted, and marks the picture of anyone whose microphone does not work. **Video meeting links in invitations** (#1400, #1401): Schedule meeting on a contact adds a TAKO video meeting by default where the workspace has video meetings, so the invitation carries the join link and the meeting shows in the calendar as a video meeting (a contact without an email address gets no mail and the dialog offers the guest link with Copy link); a calendar event offers Add TAKO video meeting on create and on edit, which puts the join link in the location and the notes and moves with the event, and is refused for all day events and series. Since 5 December (#1605) a planned video meeting also takes notes and a place: from the calendar's side panel with the video switch on, from the quick editor (which has a notes field for every event) and from the Meetings page dialog on create and edit; the notes show on the meeting page to people of the workspace until it starts, and are never in an invitation or a guest's view. **Always record and agreement before entering** (#1727, #1730, #1731, 10 December): a meeting can be set to Always record, with Audio only for sound alone, in the plan dialog and through the connector (`always_record` and `always_record_audio_only` on `tako_create_meeting` and `tako_update_meeting`, both false unless set); when the host opens the room TAKO raises the record request in the host's name and starts at once if the host is alone, and the invitation says the meeting will be recorded. Hosts and co-hosts see a Not recording banner, also over a full screen stage and in the tab title, naming who has not agreed with Move to the lobby for each; the REC timer counts from the server's start. A failed, aborted or limit reached segment of a live always record meeting restarts from the meeting sweep (at most 10 times) and notifies the host, and agreements of people still in the room carry over. Agreeing is a condition of entry for always recorded meetings and while a recording is requested or active: members and the host see the prompt at join, guests on the guest page before knocking ("This meeting is recorded. By joining you agree to be recorded. If you do not agree, you cannot join.", in eight languages, version 2026-12-10, with Agree and join and Do not join); anyone in the room without agreement is moved to the lobby, recording never waits, and each answer stores who, when, language, the text shown and its version. **Backgrounds** (#1734, #1735, 11 December): with the camera on, More, Background offers None, Blur, three professional backgrounds and, for members, Your own picture (JPEG, PNG or WebP up to 5 MB, kept only in that browser and never uploaded); guests get the picker without upload; the choice is remembered on the device, and a background that fails falls back to None. The segmentation runs in the browser with MediaPipe served from TAKO's own server and checked against fixed hashes, loaded only when a background is chosen. **Webinar attendance** (#1729): when a video meeting ends, each guest who joined through a personal invitation link has "Attended <title>" filed on their contact, with join and leave times (matched by email or created as New, once per guest; guests of the shared link unchanged).
- **Meeting room, redesigned** (#894, #895): the pictures fill the window, one bar of controls sits at the bottom, and one side panel holds the people, the chat and the guests.
- **Meetings end by themselves** (#909): a running meeting ends once the video server has reported its room empty twice, at least four minutes apart, so no meeting stays running for days. A recording without speech says no speech was found and is no longer shown as failed, and a recording is kept with its transcript when no AI summary can be written (#888). A guest's meeting link keeps working when the guest reloads the page (#888).
- **Booking meetings** (#676, #813, #909): every approved booking gets a TAKO meeting that can be edited afterwards; a booking type that deliberately uses Google Meet, a fixed link or no video keeps its choice. Booking time zone (4 December, #1587, #1590, #1586): a person without a personal booking address can save booking settings, and a person with no time zone on their booking settings is timed on the time zone of their profile, then on the default; the app stores the device's time zone for a person who never set one, the first time they open it, and the profile form keeps unsaved edits when the profile changes behind it. Host actions on a booking (6 December, #1613, #1615, #1616, #1619): edit its title, place and private notes, confirm it for a guest who has not clicked the link, and cancel it (waiting for the guest, or confirmed and not yet begun, with an optional reason the guest reads), for the host, a shared approver of the page and an admin of the workspace; the notes never leave the host's calendar. **People on a booking** (#1722, 10 December): a booking in the calendar lists the visitor, the host, colleagues and the guests of its video meeting, with a link to the meeting; the host, a shared approver of the page or an admin can Add people (`GET` and `POST /api/bookings/{id}/people`), colleagues (at most 50) or outside guests (at most 20 by email), through the same checks and invitation code as the meeting's Change dialog; only the newly added are mailed, the visitor is not mailed again, and an in person booking has no guest list, so the action is hidden.
- **Team Chat**, Real-time messaging with five channel kinds:
  - **DMs**, strict 1:1, only the two participants can read (admins blind in the UI; audit log still records when `CHAT_AUDIT_ENABLED`)
  - **Private groups**, invitation-only, members + org admins; up to 50 members
  - **Public groups**, anyone in org can read; only members + moderators write; up to 500 members
  - **Context channels**, auto-created per Lead / Deal / Task / Company / Project
  - **General**, org-wide read+write
  Promote a DM into a named private group when the conversation needs more people. Moderators (subset of members; org admins implicit) can invite, expel, and appoint other moderators.
- **Chat unread and notifications** (#684): per channel, per user `last_read_at` drives a small red badge next to every channel name (capped at 9+, name turns bold); replies inside a thread count for the thread's followers, not for the channel, and the navigation shows the total on Team Chat. Each channel is set to all messages, mentions only (the default for channels) or nothing; a direct message defaults to all. A mention rings one bell row; direct messages and channels set to all fold into one bell row per conversation, so a busy chat does not fill the bell. Nothing is mailed per message: the daily digest counts unread mentions and direct messages. Opening a channel marks it read; sitting in it keeps it read while new messages stream in.
- **Chat Audit**, Every channel/message event recorded in `chat_audit` (sent, edited, deleted, member added/removed, moderator added/removed, channel created/promoted/dm-opened). Forensic-grade super-admin viewer at `/admin/chat/audit` includes DM content for investigations. Disable per-region with `CHAT_AUDIT_ENABLED=false`.
- **Chat Archive**, Admins can archive channels, collapsible sidebar sections
- **Threads, files and search** (#684): any message takes replies in a thread panel beside the channel, and a reply can also go to the channel. Up to 10 files per message or reply; images show inline, everything else downloads as a card, and a chat file stays out of the Files page and the mail attachment picker, downloadable only by people who can open the channel. Search by words, person, channel, date range or files only, over the channels the reader may open and nothing else.
- **Incoming hooks** (#684): an admin creates a hook for a channel in its header; `POST /api/hooks/chat/{token}` with `{"text": "..."}` (the body Slack's incoming webhooks take) posts as a bot into that channel only, at most 20 posts a minute and 1,000 a day. The address is shown once and revoking it stops it at once.
- **Chat guests** (#700): a channel's moderators and the workspace's admins invite people from outside by email into chosen public or private channels (never general, direct messages or the chat about a record). A guest signs in with a six digit code sent to that address, takes no seat, and sees only those channels on a page of their own: messages, threads, reactions, files and the channel's huddle, never records, search or settings, always marked as a guest. Admins end a guest's access at any time, and the assistant never answers a guest. People of another workspace who hold a membership here (see workspace switching under [Platform](#platform)) see the channels they were added to plus general and public ones.
- **Chat, made live** (#862): new messages, edits, reactions, pins and the typing line arrive at once, without reloading; the page keeps the reader's place and falls back to its regular refresh if the live connection drops. A reader only receives events for channels they may open.
- **Chat on a phone** (#852, #859): phone notifications name the sender and the channel ("Sender (channel)" or "Sender (Direct message)") with the first line of the text, and a line in chat asks to switch notifications on in this browser; a muted channel still notifies on a direct mention; the tab title shows the unread chat count. On a narrow screen the page shows the conversation list or one conversation at a time, with a way back, and the message pane stays in view.
- **Presence, status and do not disturb** (#853): who is online, away or offline (with last seen) shows in the direct message list, headers, member lists and next to authors; each person can set a status with an emoji, a text and an end time, and switch on do not disturb, which holds chat phone notifications but never the bell. Guests see presence only of colleagues who are members of their channels.
- **Chat into the CRM** (#857): a task can be created from a message, keeping its source; a message can be linked to a deal, contact or company and is then filed as a note on that record; TAKO proposes tasks and record updates from conversations, and a person accepts or dismisses each. Suggestions from a conversation that is not public are visible only to the person they are for; messages from guests are context only, and so are posts an AI assistant made through the connector, which never become suggestions (#1766).
- **Add from TAKO** (#1702, #1703, #1709, #1723, 10 December): the message box and thread reply box have Add from TAKO next to the paperclip, a picker with Files (the Files library, same fences as the mail composer's picker; a search from two characters asks the server by name, description and text, newest first) and Documents (the knowledge base). A file is attached as a copy (`POST /api/chat/channels/{id}/files/from-library`), so the conversation's own rule decides who opens it and a direct message stays between its two people; a document goes in as its link, which the record cards recognise. File history has a `sent_to_chat` event. On a deal, contact or company, the Files card has Add from TAKO next to Upload file (`POST /api/files/{id}/copy-to-record`): a copy goes onto the record, the original stays, HR files are refused. The task dialog has an Add from TAKO icon by the description that inserts a link to a file or a document.
- **Paste and drop in chat** (#1804, 16 December): a screenshot or files pasted into the message box of a channel, a direct message or a thread, or files dropped on the conversation or the thread panel (with a drop highlight), become pending attachments through the paperclip's own path: the same limit of 10, upload route, scan and chips. A pasted image without a name of its own is called "Screenshot 2026-12-16 17.05.png" in the person's language. Text paste is unchanged. The public guest page keeps its own composer.
- **Formatting, several guests at once and pins** (#861): bold, italic, strikethrough, code, lists, quotes and links in messages (up to 20,000 characters) on the chat page, the thread panel and the guest page; several guests are invited in one step from a single field, each under the rules of a single invite and marked with a guest badge; messages can be pinned and unpinned, and the pinned messages are listed.
- **Notifications that arrive** (#882, #887): switching notifications on for a device works again (it had been failing); a call started in a conversation notifies the other people in it, in the bell and on their devices, respecting mute and do not disturb (do not disturb holds the device, never the bell); a "Turn on" row in the bell menu and the switch on the Profile tab of Settings.
- **Chat first layout** (#891): an optional layout, "Open TAKO on chat" in Settings, Profile, with Chats, Meetings, People and More as tabs on a phone and a slim sidebar on a wide window; the conversation header no longer overlaps on a narrow window (#884, #887). A colleague's email shows as a colleague in the inbox side panel.
- **Capture**, Live camera (getUserMedia) or file upload for business card scanning and lead creation

### Social Listening (Listeners)
- **Listener**, Per-campaign agent monitoring Facebook groups/pages for keyword matches
- **Sources**, Discover, approve, and manage group/page sources; `discover_groups` agent skill files tasks for human review
- **Hits**, Ingested posts/comments classified by Claude with confidence, sentiment, matched keywords, suggested reply
- **Reports**, AI digest with top hits, trends, and recommended actions (`generate_report` skill)
- **Pairing**, Chrome extension device-code pairing (token only issued to UI, never to extension)
- **Poller**, APScheduler jobs: `listener_poll_meta_pages` (per cadence), `listener_generate_digest` (daily/weekly), `listener_rescore_hits` (hourly)
- **Webhooks**, Generic receiver at `/api/webhooks/{provider}/{org_id}` for Meta and Chrome extension payloads

### Platform
- **Organizations**: roles member, admin, owner, HR manager, ERP manager, deputy_admin, super_admin and support, plus read only where permissions are switched on (see [Security](#security)). Self-hosted single-tenant or multi-tenant deployment. **Workspace switching** (#671): one sign in opens every workspace a person belongs to, chosen from the name menu; the choice belongs to the session (each device keeps its own), the target workspace's sign in rules apply, and every switch is written to the audit log first. **Company domain control** (#681): a workspace proves an email domain with a DNS TXT record (free mail domains are refused); anyone who then signs up with a confirmed address on that domain is offered Ask to join instead of a workspace of their own, and the workspace's admins approve or decline under Team, where they also see the accounts on their domains outside the workspace. Whether such people may still open a workspace of their own is a setting, off by default.
- **Per-org Integrations**, Each org manages their own API keys (Resend, Kit, Twilio, Google, Anthropic, Meta)
- **Customizable Stages**, Admins can add/remove/rename deal stages and task steps per org. **Drag-to-reorder** with `@hello-pangea/dnd`, the saved `order` field flows through to the Deals + Tasks kanban so column order matches Settings exactly. Custom stages get a neutral colour fallback on the kanban; default stages keep their tuned palette + win-probability mapping.
- **Trash & Recoverability**, Soft-delete is the default for leads, contacts, deals, tasks, companies, projects, campaigns, and calendar events. Deleting an entity sets `deleted_at` + `deleted_by` and writes an `audit_events` row (entity_type / entity_id / actor / timestamp). Live list queries filter `deleted_at: null` so trashed records vanish from operator views; sidebar "Trash" page lists what's recoverable. Member sees their own deletes; admin sees the org-wide trash. One-click restore brings the entity back exactly as it was. Cascade-deleted children (e.g. campaign_recipients on lead delete) are not auto-recreated on restore, relinking is the operator's responsibility.
- **Team Invitations**, Invite via link, email, or CSV import, unlimited users on every licence. On a self hosted server that cannot send mail (not on tako.software), an owner or admin adds a colleague under Settings, Team with a starting password: the server shows it once and stores only its hash, the colleague must choose their own at the first sign in, and an unused one stops working after 14 days (#1539)
- **Partner Programme (TAKO Partner Share)**: partners earn 15 %, 20 % or 25 % of everything their customers pay TAKO (bought licences with a €500 floor per order, every hosted invoice for life, every maintenance renewal, expansions within 24 months). Referral 15 %, certified Agency 20 %, plus 5 points at five paying customers in twelve months (Gold). Agencies also earn €750 per onboarding. One partner per customer, no chains
- **Self-serve Demo**, Two-stage flow:
  1. **`/demo` (public marketing page)**, intent-capture landing for cold traffic. Primary CTA books a 15-minute walkthrough with the operator via the native booking page; secondary "notify me when the sandbox is live" email-capture posts to `POST /api/newsletter` with `source: 'demo_page'`. Cold prospects always land somewhere useful instead of a generic signup form.
  2. **Trial org spin-up (post-signup)**, after standard signup + email verification, `SetupOrgPage` offers "Try TAKO free for 14 days" which calls `POST /api/demo/create` and seeds a fresh org with sample leads, deals, tasks, and calendar events. On expiry the tenant soft-locks: reads stay open, writes are blocked middleware-wide until the user upgrades. Super admins can extend, expire, or purge demos from the admin panel.
- **Distribution System**, `scripts/build-distribution.sh` produces a self-contained customer tarball (source + Docker + customer `.env.example` + install guide + backup script). Platform-only code, UNYT/crypto, self-serve demo, partner payouts, super-admin UI, distribution tooling, is stripped via sentinel-wrapped regions (`DEMO_BEGIN`/`PLATFORM_BEGIN` markers) so customers never see it.
- **Release Pipeline**: Tagging `vX.Y.Z` on `main` runs `.github/workflows/release.yml`, which builds the distribution tarball, generates SHA-256 checksums, creates a GitHub Release, and records the release on the running instance over the deploy SSH path (`scripts/ops/release-notify.sh` runs `python -m release_notify` inside the backend container with `--no-notify`) so the changelog and in-app update checker update automatically. Emailing the customers whose maintenance is active is a separate Run workflow on an existing tag with notify ticked.
- **In-app Update Checker**, Customer instances call `/api/system/update-check` once per day against the platform; if a newer version is tagged, a banner appears in the admin UI linking to the changelog and download page. Results are cached per-org for 24h to stay polite.
- **Cron Health Watchdog**, APScheduler event listeners stamp every job's last run into `db.job_runs_latest` (status / timestamp / truncated traceback / consecutive-error streak). A 5-minute `cron_health_watchdog` job checks two signals, `next_run_time` >10 min stale (scheduler wedged) or `consecutive_errors >= 3` (job failing every cycle), and bell-pings every super-admin with a `job_health_alert` notification. 1-hour dedup per `job_id`. `GET /api/admin/jobs/health` returns per-job status for ad-hoc inspection.
- **GDPR Compliance**: self-service data export (`/api/gdpr/export-my-data`), account deletion with grace period (`/api/gdpr/request-deletion` / `/api/gdpr/cancel-deletion`), and a public DPA endpoint at `/api/legal/dpa`. **Delete my account** (#702) sits in Settings, Data, in the browser and the app alike: the person confirms with their email and password (or a two factor code, or a sign in of the last 10 minutes), the deletion runs 30 days later unless cancelled, and the only owner of a workspace with other people in it hands ownership on first. The purge removes the person's sign ins, keys, devices, personal mailboxes and memberships; the workspace keeps its records, and the person's name reads "Former member".
- **UNYT Token Payments**, Pay with UNYT on Arbitrum via MetaMask or via [UNYT.shop](https://unyt.shop)
- **License & Billing**, One-time purchase or installment plans via Stripe. UNYT token payments via MetaMask or UNYT.shop. Optional annual maintenance renewal
- **A calmer look** (#903, #909): the frame, Contacts and Team Chat follow one set of design rules, with three button weights and fewer boxes.
- **TAKO Chat** (#888, #893, #910, #917): team chat and video meetings as a product of their own, on the customer's own server or hosted, with or without the CRM (`TAKO_CRM_ENABLED=0` runs it without the CRM); adding the CRM later costs the difference. The website has a page for it at `/tako-chat`.
- **Installable app with phone notifications** (#687): TAKO installs from the browser on iPhone, iPad, Android and the Mac (Add to Home Screen, Add to Dock, or the browser's own install), with an offline page. Each person turns on notifications per device in Settings, Mobile App (on iPhone and iPad once TAKO is on the Home Screen, iOS 16.4 or later): chat mentions, direct messages, followed threads, channels set to all, tasks given to them and meetings waiting for their approval. Notifications stay on when TAKO signs a person out by itself, as when a session runs out: the browser keeps its subscription and the next sign in sends it again (#1414, #1415); signing out on purpose, or a security change such as a new password, still forgets the device. On an iPhone or iPad with TAKO open in a Safari tab, iOS or iPadOS 16.4 or later, the prompt explains the Home Screen icon instead of offering a button that cannot work. A push carries a title, at most 100 characters and a link into TAKO; with the member data lock on, the text is neutral. **Store apps** (#699): the app for iPhone, iPad, Apple Silicon Macs (through the iPad app) and Android is built from one code base in `mobile/app`, with native notifications, camera and microphone for meetings and a choice of TAKO server; the TAKO app for iPhone and iPad is available on the [App Store](https://apps.apple.com/de/app/tako-crm/id6839511991) (it was submitted to Apple's App Review on 28 November 2026, free, 174 territories); the Android app is not in Google Play yet.
- **i18n**: English, German, Spanish and French in the app for every workspace, chosen from the user menu (the public website speaks the same four); Italian and Dutch in the app where a workspace has them switched on
- **API Keys and Webhooks**, Programmatic access for n8n, Notion, Zapier, and custom integrations
- **Reporting Engine**, User performance, pipeline forecasts, activity logs, CSV export
- **Onboarding & Support**, In-app onboarding checklist (localStorage-persisted), training modules, FAQ, in-app support ticket form, legal docs

---

## Security

TAKO ships with a defense-in-depth posture suitable for production use by European teams handling customer data. Key controls:

- **Email verification**, New accounts must verify via a tokenized link before they can log in; unverified accounts are blocked at login.
- **Dual-token JWT**, Access tokens expire in 15 minutes (`JWT_ACCESS_EXPIRY_MINUTES`), refresh tokens last 30 days without use (`JWT_REFRESH_EXPIRY_DAYS`, default 30 since 3 December 2026; a self hosted server installed earlier keeps the 7 days written in its own configuration until it is reconfigured, #1576). **Staying signed in** (#1573, #1575): the app renews its sign in at start, and only a refusal from the server ends the session, not a missing connection or a service restart, so a phone or browser on a poor connection stays signed in. A renewal whose answer never reached the device is recovered once for `REFRESH_GRACE_HOURS` (default 72): the retired token renews again only while the pair issued in its place was never used, and that unused pair ends in the same step (#1569). Refresh is rotated on use; the legacy single-token flow (`JWT_EXPIRY_HOURS`) is still honoured for in-flight sessions during upgrade.
- **Login rate limiting**, Password and 2FA endpoints throttle per-IP to blunt credential stuffing.
- **Password reset**, Tokens are single-use with a 1-hour TTL; reset emails never leak whether an account exists.
- **Stripe webhook hardening**, `/api/webhook/stripe` verifies the `Stripe-Signature` header against `STRIPE_WEBHOOK_SECRET` and de-duplicates events by `event.id` so retries are safe.
- **Invoice XSS hardening**, HTML invoices escape every user-controlled field before rendering; no template injection surface.
- **Session termination on org deletion**, When an organization is deleted, all associated sessions are revoked and users are force-logged-out on next request.
- **Sales invoice from the payment itself**: the invoice emailed after a checkout prints the net, tax and total the Stripe checkout session charged, never a rate of its own: no VAT line when Stripe collected no tax, the tax with its rate from Stripe's breakdown when it did. Its lines are the order (each component bought or hosted with seats and billing, a maintenance renewal, a legacy plan), and the email's licence note matches it (download, instance being set up, new maintenance date). `COMPANY_VAT_NUMBER` is printed only when it holds a real number; left blank, the invoice carries no seller VAT line instead of a placeholder. Once it is set, a zero tax sale to a buyer with a VAT ID is checked against Stripe's taxability reason, and a sale Stripe marks reverse charge carries a reverse charge note; have that note and any wording for sales outside the scope of UK VAT confirmed before setting it.
- **Tenant isolation**, All queries scope to the caller's `organization_id`; cross-tenant access is not possible via the REST or v1 external API.
- **Secrets at rest.** OAuth tokens are encrypted on write (`backend/oauth/__init__.py`), and so, since #475 (19 October), are the keys an admin brings in Settings, Integrations (`db.org_integrations`, `backend/org_integration_secrets.py`).
- **Sign in with Microsoft Entra ID** (#583): per workspace, set up by owners and admins in Settings, Security (tenant, client, email domains proved by a DNS TXT record, invite only or join on first sign in, a session cap). A test sign in comes first, then "Require Microsoft sign in for everyone"; owners keep their password, with two factor, as the way back in. ID tokens are checked in full (signature, issuer, audience, tenant, nonce, expiry), and every sign in or refusal is audited.
- **Two factor sign in** (#586): an authenticator app (TOTP) with ten single use recovery codes, for any account, after a password, Google or Microsoft. A workspace can require it for everyone; members without it set it up at their next sign in. A code works once, repeated wrong codes pause the account, and the person gets a mail on every change and lockout.
- **Read only role and permissions** (#580, #585, #587, #592, #594): a read only role, data areas (none, read or write per area and role, and the CSV export per area) and field groups (hidden, view only or editable per group of fields of a contact, company or deal), enforced in one gate for the app, the v1 API and the connector. Every change of who may do what is written to the audit log before it is made. Switched on per workspace by TAKO on request; owners and admins always keep every right. Guide: `docs/training/roles-and-permissions.md`.
- **Audit log export and SIEM feed** (#721): owners and admins read the workspace's audit log in Settings, Security, filter it, and download it as CSV (at most 50,000 rows, the export itself logged). TAKO can post the previous day's entries every night as JSON lines to the workspace's SIEM, signed with HMAC SHA256 like TAKO's webhooks, and retries a failed night. Only the workspace's own rows leave, without secrets.
- **API key rate limits and IP allow lists** (#721): 600 requests a minute per key and 3,000 per workspace by default (429 with `Retry-After` past it), and an IP allow list per workspace (single addresses or CIDR ranges, IPv4 and IPv6, at most 100) set by owners and admins in Settings, API. Refusals are audited.
- **Unused accounts are suspended** (#719): opt in per workspace in Settings, Security. Each night, members with no sign in, token refresh, API key or connector use for 90 days (or 30 to 365, as set) are suspended, their sessions end and their connector grants are revoked; an admin reactivates them in one click. Owners and platform accounts are never suspended.
- **Workspace AI switch** (#719): an owner or admin turns every AI feature off for the workspace in Settings, Security; with AI off no model call leaves TAKO, and the app hides its AI buttons. Lead scoring and qualification prompts no longer carry the person's name, email address or LinkedIn link.
- **Public status page** (#718): [tako.software/status](https://tako.software/status) checks TAKO live from the visitor's browser every minute and shows the last 30 days of uptime and incidents from the external uptime check, in English, German, French and Spanish.

See `docs/VPS-HARDENING.md` for the host-level companion guide (unprivileged deploy user, SSH key-only auth, UFW, MongoDB bind-address).

---

## Operations

- **Health check**, `GET /api/health` returns a JSON status payload covering MongoDB reachability, email sender readiness, Sentry init, and **Stripe + Resend webhook configuration**. Returns **200** when MongoDB is reachable, **503** when it is not, use it as the target for an external uptime monitor. Without credentials it answers status, mongo, git_sha and scheduler only; the protection and service fields (email, sentry, stripe_webhooks, resend_webhooks, malware_scan, ...) need the `X-Health-Key` header (env `HEALTH_MONITOR_KEY`) or an instance administrator. Since 17 December `whatsapp` reads `configured` only when the platform number is a registered, online WhatsApp sender at Twilio, `unknown` when Twilio could not be asked, and `not_configured` otherwise, the sandbox number included (#1820).
- **Error monitoring**: Set `SENTRY_DSN` (backend `.env`) and `REACT_APP_SENTRY_DSN` (frontend build env) to enable Sentry. Both are optional soft dependencies, the backend and frontend start without error if the SDK isn't installed or the DSN isn't set. `ENVIRONMENT` / `REACT_APP_ENVIRONMENT` tag events so staging and prod don't pollute each other. Sentry: SDK pin and DSN in phase 2 of the CTO programme (issue #377).
- **Server restore for self hosted installs** (#1377, #1405): `scripts/self-host/restore.sh [--yes] [<time>]` puts the newest complete backup, or the one with the given time stamp, back with one command: it stops the backend, restores the database and the uploaded files and starts the backend again. When the database or the uploads already hold data it refuses without `--yes`, and with it takes a fresh `backup.sh` first, with the backend stopped. The settings archive (which holds the key to stored mailbox passwords) is put back by hand. `scripts/self-host/restore-drill.sh --test-server` proves a backup on a test server: it backs up, writes a marker record and a marker file, restores, and exits non zero unless the marker is gone and the fingerprints match; it replaces the machine's data and refuses to run without the flag. Backup and restore share one lock. Both ship in the self host kit (`scripts/self-host/MANIFEST`) and are described in `SELF-HOST.md` and on the self hosting guide.
- **Backups**, `scripts/backup-mongo.sh` dumps MongoDB, tars the output, retains 7 days locally, **and uploads offsite** when configured. Two offsite paths:
  - **S3-compatible** (AWS, MinIO, Wasabi, Backblaze B2, Cloudflare R2): set `BACKUP_S3_BUCKET`, `BACKUP_S3_PREFIX` (optional), `BACKUP_S3_ENDPOINT` (optional, for non-AWS), `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`. Requires the `aws` CLI on the host.
  - **rclone** (Dropbox, Google Drive, etc.): set `BACKUP_RCLONE_REMOTE=dropbox:tako-backups` (or any configured rclone remote). Requires `rclone` on the host.
  Both are optional and no-op safe when unset, the local backup runs unchanged. Offsite failure does NOT fail the script (local copy is still good); the WARN line is what cron's `MAILTO` catches.
- **Restart helper**, `scripts/restart-backend.sh` recreates the backend container with the right compose-file chain (auto-detects host nginx and adds the `docker-compose.host-nginx.yml` overlay so port 8001 stays published). Use this, not `docker compose restart`, when picking up new env values; compose loads `env_file` at container creation, not on restart.
- **Backend auto-deploy**, `.github/workflows/deploy-backend.yml` deploys to the production VPS on every push to `main` that touches `backend/**`, `docker-compose*.yml`, `Caddyfile`, `scripts/deploy-production.sh`, or the workflow itself. Requires `DEPLOY_SSH_HOST`, `DEPLOY_SSH_USER`, `DEPLOY_SSH_PORT`, `DEPLOY_SSH_KEY`, `DEPLOY_SSH_KNOWN_HOSTS` in repo Secrets. Smoke-tests `/api/health` after the deploy script runs.
- **Resend webhook ingestion**, `POST /api/webhooks/resend` receives delivery events (sent, delivered, delivery_delayed, bounced, complained, opened, clicked, failed, suppressed). Svix-style HMAC-SHA256 signature verified against `RESEND_WEBHOOK_SECRET`; idempotent on `svix-id` via `processed_resend_events` (14-day TTL). Refuses unsigned events. Inbound replies receiver at `POST /api/webhooks/resend/inbound` (requires Resend Inbound DNS + dashboard config). **System-mail / DMARC filter**, inbound mail from auto-mailer addresses (`mailer-daemon`, `postmaster`, `bounce(s)`, `noreply` / `no-reply`, `dmarcreport`, `dmarc-feedback`, `auto-reply`, `autoresponder`, `abuse`, sub-addressed variants) and mail flagged by RFC 3834 / 2076 headers (`Auto-Submitted: auto-replied|auto-generated`, `Precedence: bulk|list|junk`) is silently swallowed, logged + recorded as `inbound.system-mail` in `processed_resend_events`, but no inbound forward, no bell, no "could not match a campaign or lead" alert. DMARC aggregate reports (Microsoft, Google, Yahoo) are the canonical case.
- **One-click ops workflows**, Trigger from the Actions tab (or `gh workflow run …`):
  - **`set-env.yml`**, surgical `.env` upsert + backend recreate; one key per call. Awk-based, won't touch unrelated keys.
  - **`recreate-backend.yml`**, restart the backend container with the right compose-file chain (host-nginx aware).
  - **`setup-stripe-products.yml`**, idempotent Stripe product + price setup; reads existing products by `metadata.tako_sku` so re-running is safe. Probes all six Stripe envs (`STRIPE_API_KEY`, `STRIPE_WEBHOOK_SECRET`, four `STRIPE_PRICE_*`) and reports presence without leaking values.
  - **`migrate-contacts-companies.yml`**, runs `scripts/migrate_contacts_to_company_join.py` (Phase 3 backfill of the M:N join collection). Default = dry-run; tick `apply` to write.
  - **`triage-tasks-once.yml`**, admin tools the Settings UI exposes (link-less agent-task cleanup + keep-top-N-by-ai-score). Idempotent.
  - **`verify-campaign-runner.yml`**, APScheduler health probe; reads `db.apscheduler_jobs` for next-run-time + last 5 `db.agent_runs` rows. Optional `fire_now=true` to trigger `run_daily_campaigns()` once.
  - **`smoke-probe.yml`**, generic ops probe: paste a Python snippet, runs inside the prod backend container with `from server import db` in scope. Used for one-off "did the row land?" checks.
  - **`rotate-stripe-key.yml`**, **`set-vps-secret.yml`**, **`env-cleanup-malformed.yml`**, operational hygiene utilities.
- **Support tickets**: Users submit issues from any page via `POST /api/support/ticket`, choosing Bug, Improvement or Question (the ticket's `class`: bug, feature, how_to; since 12 October, issue #410); tickets land in `db.support_tickets` with a `TAKO-NNNNNN` id and the user, org and environment metadata attached, ring a bell for every platform admin and roll into the hourly support intake message; the CTO lens support queue lists them for platform admins (phase 1 of the CTO programme, #338). Public (unauthenticated) contact enquiries go through `POST /api/support/contact`. Since 8 December the admin support queue lists the support form's tickets next to the contact form's requests and changes their status (#1659). Since 8 December (#1693) an anonymous submission needs a signed, single use form token between 3 seconds and 2 hours old and an empty hidden field, and a content check catches gibberish and near empty messages: a held ticket answers as usual but is stored as spam, with no bell, no message and no confirmation mail, and is left out of the admin queue unless `?spam=true`.
- **Host hardening**: `docs/VPS-HARDENING.md` walks through IONOS/VPS first-boot steps: unprivileged deploy user, SSH key-only auth, UFW, MongoDB bound to localhost.
- **Campaign operating artifacts**, Per-campaign durable knowledge (reusable copy, source-list notes, batch logs, lessons learned) lives at `docs/campaigns/`. One folder per campaign (one per campaign). Stored close to TAKO execution truth so deliverability fixes, suppression rules, and angle iterations stay close to the code that runs them.

---

## Distribution

TAKO is distributed to customers as a stripped source tarball, they run the same code we do, minus the platform-only plumbing.

### Build script

`scripts/build-distribution.sh [version] [--client <name>]` produces `dist/tako-crm-<version>[-<client>].tar.gz` plus an accompanying `.sha256`, `VERSION`, and `dist/manifest.json`. What it ships:

- Full backend and frontend source (minus stripped regions) + a pre-built frontend bundle
- `docker-compose.production.yml` (Caddy TLS + Mongo + backend + frontend), dev `docker-compose.yml`, `Caddyfile.example`
- Customer-facing env templates for backend (incl. Resend webhook secrets; no platform keys, no Stripe price IDs) and frontend
- `LICENSE.md` stamped with the client name on `--client` builds
- `scripts/backup-mongo.sh` + data migrations; install guide as the package `README.md`
- `docs/VPS-HARDENING.md`, `docs/BCC-OUTBOUND-CAPTURE.md` (whitelist, everything else in `docs/` stays internal)

What it strips:

- **Platform-only pages** (landing, pricing, demo, partners, download, changelog, subscription-success), overwritten with redirect stubs so routes survive without the content
- **UNYT / crypto payment routes and residue**, customers see Stripe only
- **Self-serve demo system**, founder-email super-admin checks, internal docs/CI/tests/configs

Inline platform-only code is stripped via sentinel markers `DEMO_BEGIN`/`DEMO_END` and `PLATFORM_BEGIN`/`PLATFORM_END` (matched as `(?P<kind>DEMO|PLATFORM)_BEGIN` … `(?P=kind)_END`), the pairs must stay matched. A verification gate (brand-residue grep + required/forbidden file checks) fails the build rather than emit a dirty package. New platform-only pages must be added to `PLATFORM_STUB_PAGES` in the script.

Per-client frontend variants: put whole-file overrides under `clients/<name>/overlay/**` (see `clients/README.md`) and build with `--client <name>`. The shared password downloads page (`tako.software/downloads`) is retired (#750): customers download from their account or by email from `/download-link`, and `release.yml` stages every base package on the running instance. Process docs: `docs/handover/RELEASE-PROCESS.md`.

### Release workflow

1. `git tag vX.Y.Z && git push --tags`.
2. `.github/workflows/release.yml` runs: builds the tarball, computes SHA-256, creates the GitHub Release with both artifacts attached, and records the release on the running instance over the deploy SSH path (`scripts/ops/release-notify.sh` runs `python -m release_notify` inside the backend container with the generated release notes as the changelog and `--no-notify`, the same writes as `/api/admin/releases/notify`, so no API token is needed) so `/api/releases` and `/changelog` pick it up immediately. A tag push emails nobody: emailing the customers whose maintenance is active is a management decision, and runs only from the Actions tab (Run workflow on an existing tag with notify ticked).
3. Customer instances hit `/api/system/update-check` on their next daily tick, see the new version, and surface a banner linking to `/download` with a fresh signed token from `POST /api/license/download`.

---

## Getting Started

### Prerequisites
- Python 3.11+, Node.js 20+, MongoDB, Docker (recommended)

### Docker (recommended)

```bash
git clone https://github.com/fbjk2000/tako-core.git
cd tako-core
cp backend/.env.example backend/.env   # fill in your values
docker compose up -d
```

App available at `http://localhost:3000` (frontend) and `http://localhost:8001` (backend API).

### Manual

```bash
# Backend
cd backend
pip install -r requirements.txt
cp .env.example .env
uvicorn server:app --host 0.0.0.0 --port 8001 --reload

# Frontend
cd frontend
npm install --legacy-peer-deps
REACT_APP_BACKEND_URL=http://localhost:8001 npm start
```

---

## Environment Variables

**Backend** (`/backend/.env`), see `backend/.env.example` for the full template.

**Required** (TAKO will not start without these):

```env
# Database
MONGO_URL=mongodb://localhost:27017
DB_NAME=tako_production

# Auth, dual-token JWT
JWT_SECRET=your_long_random_secret
JWT_ALGORITHM=HS256
JWT_ACCESS_EXPIRY_MINUTES=15
JWT_REFRESH_EXPIRY_DAYS=30
JWT_EXPIRY_HOURS=168          # legacy single-token flow; still honoured

# URLs
FRONTEND_URL=https://yourdomain.com
PUBLIC_URL=https://yourdomain.com

# Google OAuth (login)
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret

# AI (platform key, all licensed orgs use this automatically)
ANTHROPIC_API_KEY=sk-ant-...

# TAKO Mail, credential encryption master key (32 random bytes, base64).
# Backend refuses to start without this. Generate with:
#   python -c 'import secrets, base64; print(base64.b64encode(secrets.token_bytes(32)).decode())'
# Full setup walkthrough: docs/email/PRODUCTION_SETUP.md
TAKO_EMAIL_CRED_KEY=
```

**Optional**, set only the integrations you actually use:

```env
# Email (transactional + campaigns)
RESEND_API_KEY=re_...
SENDER_EMAIL=noreply@yourdomain.com
KIT_API_KEY=
KIT_API_SECRET=

# Calling
TWILIO_ACCOUNT_SID=AC...
TWILIO_AUTH_TOKEN=...
TWILIO_PHONE_FROM=+44...

# Social Listening (Facebook / Instagram)
META_APP_ID=your_meta_app_id
META_APP_SECRET=your_meta_app_secret

# Invoicing: your seller VAT number on the sales invoice emailed after a
# checkout. Leave it blank until you hold a real registration; blank prints
# no VAT number line. Set, it also turns on the reverse charge note for
# sales Stripe marks reverse charge: confirm that wording first.
COMPANY_VAT_NUMBER=

# Payments (only needed if you resell TAKO or accept Stripe payments)
STRIPE_API_KEY=sk_live_...
STRIPE_WEBHOOK_SECRET=whsec_...
STRIPE_PRICE_ONETIME=price_...
STRIPE_PRICE_12MO=price_...
STRIPE_PRICE_24MO=price_...
STRIPE_PRICE_MAINTENANCE=price_...

# Error monitoring (soft dependency, safe to leave blank)
SENTRY_DSN=
ENVIRONMENT=production

# Distribution output dir (platform-only, stripped from customer builds)
DISTRIBUTION_DIR=./dist

# Component deployment switches. Each is a kill switch only: the
# organisation also needs the matching licence grant (Admin licence
# editor, or Settings, Components where self serve is allowed) before
# the component actually turns on.
TAKO_ERP_ENABLED=
TAKO_INVOICING_ENABLED=
TAKO_SIGNING_ENABLED=
TAKO_HR_ENABLED=
TAKO_GEO_ENABLED=
# The CRM is on unless this is set to 0 (TAKO Chat, #888): a deployment that
# runs chat and meetings without the CRM sets TAKO_CRM_ENABLED=0.
TAKO_CRM_ENABLED=
```

**Frontend** (`/frontend/.env`):

```env
REACT_APP_BACKEND_URL=https://tako.software
REACT_APP_SENTRY_DSN=               # optional
REACT_APP_ENVIRONMENT=production    # optional
```

---

## Google OAuth Setup

1. Go to [Google Cloud Console](https://console.cloud.google.com/) → APIs & Services → Credentials
2. Create an OAuth 2.0 Client ID (Web application)
3. Add Authorised Redirect URIs:
   - `https://yourdomain.com/api/auth/google/login/callback` (login)
   - `https://yourdomain.com/api/calendar/google/callback` (calendar sync)
4. Set `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` in your backend `.env`

---

## AI Setup

TAKO uses **Anthropic Claude** for all AI features.

Set `ANTHROPIC_API_KEY` in your `.env` file. All AI features are included in your TAKO licence, no token limits, no trial periods. Every licensed organization uses the platform key automatically.

Admins can optionally switch an organization to its own Anthropic key in **Settings → Integrations → AI / LLM**.

---

## Social Listeners Setup

Listeners require a Meta app with **Page Public Content Access** permission (requires Meta app review, allow several weeks).

1. Create a Meta app at [developers.facebook.com](https://developers.facebook.com)
2. Add `META_APP_ID` and `META_APP_SECRET` to your backend `.env`
3. Run the Meta OAuth flow from **Settings → Integrations → Meta** to connect an account
4. Create a campaign with channel type `facebook`, then create a Listener on that campaign
5. *(Optional)* Pair the Chrome extension via **Listeners → Pair Extension** for passive browser-based ingestion

> **Note**: The Chrome extension is a separate repo (`tako-chrome-extension`). Device-code pairing is fully wired on the backend.

---

## Database Migrations

After deploying, run any pending migration scripts:

```bash
# Backfill channel_type on existing campaigns
python scripts/migrate_campaigns_add_channel.py
```

---

## API Reference

> **Base URL**: `https://yourdomain.com/api`

All endpoints require: `Authorization: Bearer <jwt_token>` unless otherwise noted.

### Automation & Agents (Automation-Max, July 2026)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/dashboard/my-day` | Personal morning payload: focus tasks, emails awaiting reply, today's meetings, my pipeline, badges |
| GET | `/api/dashboard/command` | Admin-only management aggregates: pipeline by owner, 7d activity, agent spend, team load, 14d series |
| GET/PUT | `/api/agents/configs[/{agent_key}]` | Admin: list/edit per-org agent configs (enabled, persona, model). Blank persona resets to default |
| GET/PUT | `/api/settings/telephony` | Admin: forward number, recording (consent-announced), voicemail, language, greeting |
| PATCH | `/api/email/{email_id}/autopilot/dismiss` | Hide an autopilot reply draft (classification chips stay) |
| GET | `/api/email/inbox?needs_reply=1` | Inbox filtered to autopilot-flagged inbound awaiting a reply |
| POST | `/api/webhooks/twilio/…` | Twilio voice webhooks (inbound, dial-action, call-status, recording-status, transcription, record-done). Unauthenticated but X-Twilio-Signature-validated |
| GET/POST/PUT/DELETE | `/api/research/icp-profiles[/{icp_id}]` | ICP profiles (member-readable; writes admin-only; max 10/org) |
| GET/POST | `/api/research/contacts/{id}/find-address` | The stored address research of a contact / research again (`refresh`); a contact on the do not contact list is refused (#1637) |
| POST | `/api/research/contacts/{id}/use-address`, `/api/research/address-batch` | Write the chosen candidate / research up to 25 contacts, two at a time, one batch a workspace (#1637) |
| POST/GET | `/api/research/profiles/{id}/people-search` | Start / read the people search of an ICP profile; `.../{run_id}` reads one run; `POST /api/research/people-suggestions/accept` adds people to the workspace (#1638) |
| GET | `/api/research/prospects?status=` | Discovery-staged prospect suggestions (default pending) |
| POST | `/api/research/prospects/{id}/accept` | Convert prospect → lead (source `research_discovery`); 409 if already actioned |
| POST | `/api/research/prospects/{id}/dismiss` | Dismiss a prospect (never re-suggested) |
| POST | `/api/research/dossier/{entity_type}/{entity_id}` | Queue a dossier compile (company/lead/deal; dedups to in-flight one) |
| GET | `/api/research/dossiers/{entity_type}/{entity_id}` | Dossier history for a record, newest first |
| GET | `/api/approvals[?kind=&count_only=1]` | Unified pending-approvals feed: task suggestions (mine), autopilot drafts (inbox-visible), prospects (org). Read-only; actions stay on the per-type endpoints |
| GET/POST/DELETE | `/api/webhooks[/{id}]` | Outbound webhooks. Create returns the signing `secret` ONCE; deliveries signed `X-Tako-Signature: sha256=<HMAC-SHA256 of body>`; https-only, private/loopback hosts rejected; retried once; last 50 deliveries logged per hook |
| POST | `/api/webhooks/{id}/test` | Fire a signed `webhook.test` event at one hook, result inline |

### Leads

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/leads` | List leads. Params: `status`, `source`, `tags` (csv, ANY-match), `q` (search across name/email/company/title), `assigned_to`, `has_email`, `campaign_id`, `not_in_campaign_id`, `limit`, `offset`. Returns `X-Total-Count` header |
| GET | `/api/export/{entity}` | CSV export for `leads` / `contacts` / `companies` / `deals` / `tasks`, same filter params as the list endpoints, streams all rows, UTF-8 BOM. Writes a `records_exported` audit row first (who, entity, row count, filters, never contents; no row, no export) and answers 429 `export_rate_limited` past 20 exports a person per clock hour (owners and admins 60) |
| GET | `/api/duplicates/{entity}` | Duplicate groups (email + normalized-name) for `leads` / `contacts` / `companies` |
| POST | `/api/duplicates/{entity}/merge` | Merge `duplicate_ids[]` into `survivor_id`, fills empty fields, unions tags, relinks references, losers go to Trash |
| POST | `/api/leads` | Create lead |
| GET | `/api/leads/{lead_id}` | Get single lead |
| PUT | `/api/leads/{lead_id}` | Update lead |
| DELETE | `/api/leads/{lead_id}` | Delete lead (cascades into `campaign_recipients`) |
| GET | `/api/leads/tags` | All distinct tags currently on this org's leads |
| POST | `/api/leads/import-csv` | Import from CSV |
| POST | `/api/leads/{lead_id}/score` | AI score |
| POST | `/api/leads/{lead_id}/enrich` | AI enrich |
| POST | `/api/leads/{lead_id}/convert-to-contact` | Convert to contact |

### Contacts / Deals / Tasks

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/contacts` | List. Params: `source`, `industry`, `decision_maker`, `tags` (csv), `q`, `has_email`, `campaign_id`, `not_in_campaign_id` |
| POST | `/api/contacts` | Create |
| GET/PUT/DELETE | `/api/contacts/{id}` | Read / update / delete (delete cascades into `campaign_recipients`) |
| GET | `/api/contacts/tags` | All distinct tags |
| POST | `/api/contacts/import-csv` | Import from CSV. Form fields: `file`, `default_status`, and the CSV import fields below |
| GET/POST | `/api/deals` | List / create |
| POST | `/api/deals/import-csv` | Import deals from CSV: name (required), value or amount, currency, stage (key or name in `pipeline_id`, the default pipeline when missing, case and accents ignored; Zoho's Closed Won and Closed Lost go to the pipeline's won and lost stages; any other stage refuses the row), expected close date, probability, tags, notes, company by name (created when missing), contact by email. A deal with the same name, company and contact as a live deal or an earlier row is a duplicate. The importing user owns the deals; a won or lost deal moves its contact as creating one does |
| PUT | `/api/deals/{id}/stage` | Move stage |
| GET | `/api/deals/tags` | All distinct tags |
| GET | `/api/opportunities` | The Opportunity Landscape (#1648): `categories` with counts of the records the caller may see, `setup`, `to_classify`, `rows` (filters `category`, `q`, `include_closed`; `if_ready` answers at once before setup, for My day) |
| POST | `/api/opportunities/setup` | Admin. Sets up the seven category pipelines once (`dry_run` true by default); a second run changes nothing. An existing pipeline that takes a category without revenue keeps counting and is listed in `to_review` with its deals and value |
| POST | `/api/opportunities/classify` | Admin. Moves clear cases from Direct to their category, keeps outcome, dates, probability and last touch, leaves unclear ones and broad tags (partner, event, vc) to classify; reports `leaves_revenue` and `value_leaving` per currency; never moves a deal a person placed or an earlier run moved (`already_placed`), only `choices` reach those; `dry_run` true by default |
| POST | `/api/opportunities/projects/check` | Admin. Runs the project rule over the workspace's open opportunities and reports how many qualify, were created, reused or already had a project or were left to people (`dry_run` true by default: only counts). Confirming switches the rule on for the workspace |
| GET/POST | `/api/tasks` | List (`status`, `assigned_to`, `project_id`) / create |
| GET | `/api/tasks/{id}` | One task, with `status` and `project_id` (5 December) |
| POST | `/api/tasks/{id}/comments` | Add comment |

**CSV import and custom fields (#381)**: the contacts, companies and deals importers map a column onto a custom field when its header is the field's key, its label (case and accents ignored, optionally followed by the unit) or `cf_<key>`; core columns win. Number cells take a decimal comma or point, thousands separators and the field's own unit (12,5 m, 1.250,00, 189000.00); date cells take 2026-05-14 (a time after it is dropped), 14.05.2026 (always day first, whatever `date_format` says), English and German month names (May 14, 2026; 14. Mai 2026; 31. Dez. 2026), and 14/05/2026 or 05/14/2026; two digit years are refused. A cell that reads two ways (1.250, 05/04/2026) is settled by the other cells of its column or by `number_format` (`auto`, `comma`, `dot`) and `date_format` (`auto`, `dmy`, `mdy`, for slashed dates), otherwise reported; a dropdown value must match an option. A file takes up to 20 MB and 50,000 rows (413 beyond). A row with any value that cannot be read is not imported and is listed in `invalid_details` (row, column, value, code, message). `dry_run=true` checks the file and writes nothing; the app always shows that check before importing. The answer also lists `custom_fields_mapped`, `columns_ignored`, `ambiguous_columns` and `formats_needed`.

### Companies

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/companies` | List companies for the org |
| POST | `/api/companies` | Create |
| POST | `/api/companies/import-csv` | Import from CSV, with the CSV import fields below |
| GET/PUT/DELETE | `/api/companies/{id}` | Read / update / delete |
| GET | `/api/companies/suggest` | Typeahead from own data (companies + lead/contact `company` distinct values). Param: `q` (≥ 2 chars) |
| GET | `/api/companies/suggest/ai` | LLM-powered company lookup. Param: `q`. Returns up to 3 candidates with name, domain, industry, location, description. Always tag as "Verify" in the UI |
| GET | `/api/companies/{id}/contacts` | List contacts linked to the company. Phase 3-aware: queries the `contact_companies` join collection AND falls back to legacy `contact.company_id`, unions + dedupes. Each row gets `link_role` + `link_is_primary` decoration when the link came via the join |
| GET | `/api/companies/{id}/leads` | List leads linked to the company via `lead.company_id` FK. Sorted `ai_score` desc so highest-priority leads bubble first. Symmetric to `/contacts` for the lead side of the graph |
| POST/PUT/DELETE | `/api/contacts/{id}/companies` | M:N link management. POST adds a `contact_companies` join row (with `role`, `is_primary`); PUT updates the role / primary flag; DELETE soft-removes. Setting `is_primary: true` mirrors the company name back into the contact's legacy `company_id` field for back-compat |
| POST | `/api/ai/enrich-company/{id}` | One-click enrich on existing record. Fills only empty fields; full enrichment payload (founded_year, HQ, competitors, products, tags) stored under `enrichment` |
| POST | `/api/bulk/enrich` | Body `{entity_type: "company", entity_ids: [...]}`. Cap 20 per call |

**Contact-Company Graph (CRM Phases 2 + 3 + 4)**, Leads, Contacts, and Companies form a graph instead of a 1:1 chain:

- **Typed multi-value channels (Phase 2)**, `Lead.emails` / `phones`, `Contact.emails` / `phones`, `Company.emails` / `phones` are arrays of `{value, label, primary}` (e.g. `[{value: "jane@acme.com", label: "work", primary: true}, {value: "jane@gmail.com", label: "personal"}]`). Exactly one entry per array can be `primary`; the primary is mirrored back to the legacy `email` / `phone` scalar fields so existing code that reads them keeps working. The frontend `<MultiValueInput>` component drives the edit UI.
- **M:N Contact ↔ Company (Phase 3)**, `contact_companies` join collection (`link_id`, `contact_id`, `company_id`, `role`, `is_primary`, `deleted_at`). One contact can be linked to many companies; one company can have many contacts. Lead conversion auto-creates a join row + a company doc if the lead's free-text company string doesn't match an existing record. Migration script: `scripts/migrate_contacts_to_company_join.py` (idempotent dry-run by default; trigger via `gh workflow run migrate-contacts-companies.yml -f apply=true`).
- **Search-graph traversal (Phase 4)**, `POST /api/ai/smart-search` walks the graph from each direct hit. Match a company → its contacts (via join) and leads (via FK) appear in `connected.contacts` / `connected.leads`. Match a contact → its companies appear in `connected.companies`. Match a lead → its company appears too. Each connected row has a `_via: {type, id, label}` field so the UI renders a "via Acme Co" badge. Soft-deleted entities filtered everywhere.

### Campaigns

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/campaigns` | List campaigns |
| POST | `/api/campaigns` | Create draft campaign |
| PUT | `/api/campaigns/{id}` | Edit (sent campaigns: rename only, content/subject/channel frozen) |
| DELETE | `/api/campaigns/{id}` | Delete (cascades into `campaign_recipients`) |
| POST | `/api/campaigns/{id}/send` | Fire send pipeline (Kit → Resend with per-recipient tracking) |
| GET | `/api/campaigns/{id}/recipients` | Per-recipient delivery status + aggregate totals (delivered, bounced, failed, replied, opted_out, **pending** = unsent only, **deferred** = retryable) |
| DELETE | `/api/campaigns/{id}/recipients/{recipient_id}` | Remove a single recipient (also yanks the email from the campaign's raw `recipients` array) |
| POST | `/api/campaigns/{id}/retry-deferred` | Reset `deferred` recipients to `pending` and re-fire the send pipeline with rate-limit pacing. Delivered/bounced/replied untouched (two independent guards). Returns `{deferred_found, retried, send_summary}` |
| POST | `/api/bulk/add-to-campaign` | Body `{campaign_id, entity_type: "lead"\|"contact", entity_ids: [...]}`. Returns `{added, skipped_already_on_campaign, skipped_no_email, total_recipients}` |

### Chat (1:1 DMs, private/public groups, moderators)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/chat/channels` | Visible channels (DMs filtered to participants; private to members + admins; public/general to all org) |
| POST | `/api/chat/channels` | Create. Body accepts `kind: "private" \| "public"`, `members`, `moderators` (≤ 50 for private, ≤ 500 for public) |
| GET | `/api/chat/channels/{id}/messages` | Visibility-checked. 403 for non-participants of DMs |
| POST | `/api/chat/channels/{id}/messages` | Visibility + write check |
| POST | `/api/chat/dm/{other_user_id}` | Open or get the deterministic 1:1 DM (idempotent) |
| POST | `/api/chat/channels/{id}/promote` | Promote a DM to a named private group (≤ 50 members; one-way) |
| POST | `/api/chat/channels/{id}/members` | Add member (mods + admins only) |
| DELETE | `/api/chat/channels/{id}/members/{user_id\|"me"}` | Expel (mod) / self-leave (anyone) |
| POST | `/api/chat/channels/{id}/moderators` | Appoint moderator (any moderator can; admins implicit) |
| DELETE | `/api/chat/channels/{id}/moderators/{user_id}` | Demote |
| GET | `/api/admin/chat/audit` | Forensic-grade audit log query (super-admin only). Filters: `channel_id`, `actor_user_id`, `event_type`, `since`, `limit`. Includes DM message content for investigations |

### Entity History

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/entity/{entity_type}/{entity_id}/history` | Unified activity timeline. `entity_type ∈ {lead, contact, deal, company}`. Aggregates: created/updated, email events (with full body + delivery status from `campaign_recipients`), `inbound_email` events (transactional replies via `inbound_messages`, lead-fallback matched), `outbound_email` events (operator BCC capture), tasks, linked deals, conversion events (lead→contact), contextual chat summary. Per-event drill-down fields included |
| PUT | `/api/auth/me/email-aliases` | Self-service: register additional sender addresses on the current user. Used by the BCC outbound matcher when the operator's send address differs from their TAKO login |

### Webhooks

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/webhook/stripe` | Stripe webhook receiver. Signature verified against `STRIPE_WEBHOOK_SECRET`; idempotent on `event.id` |
| POST | `/api/webhooks/resend` | Resend delivery events (sent, delivered, delivery_delayed, bounced, complained, opened, clicked, failed, suppressed). Svix HMAC-SHA256 verified against `RESEND_WEBHOOK_SECRET`; idempotent on `svix-id` |
| POST | `/api/webhooks/resend/inbound` | Resend inbound emails. Matches in this order: (1) `In-Reply-To` → `campaign_recipients.resend_email_id`, (2) `References` → same, (3) from-email → `campaign_recipients.email`, (4) **lead-fallback**: from-email → `leads.email` (most-recent across all orgs), (5) **BCC outbound**: from = a user (or alias) AND a TAKO address in BCC → log as outbound on the lead matched by To-address. Body fetched separately from Resend's `/emails/receiving/{id}` and persisted on the row. Same signature scheme as outbound. Requires Resend Inbound DNS + dashboard config |

### Listeners

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/listeners` | Create listener |
| GET | `/api/listeners` | List for org |
| PATCH | `/api/listeners/{id}` | Update / pause / resume |
| DELETE | `/api/listeners/{id}` | Delete |
| GET/POST | `/api/listeners/{id}/sources` | List / add sources |
| PATCH | `/api/listeners/{id}/sources/{src_id}` | Approve / reject source |
| GET | `/api/listeners/{id}/hits` | List hits |
| POST | `/api/listeners/{id}/hits/{hit_id}/create-task` | Create task from hit |
| GET | `/api/listeners/{id}/reports` | List reports |
| POST | `/api/listeners/{id}/reports/generate-now` | Generate report now |
| POST | `/api/listeners/{id}/discover` | Trigger group discovery |

### Files

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/files/upload` | Upload. Params: `linked_type`, `linked_id`, `description`, `folder_id`. Refuses programs, scripts and files a malware scan flags |
| GET | `/api/files` | List. Params: `linked_type`, `linked_id`, `folder_id` (a folder id, or `none` for files in no folder) |
| GET | `/api/quick-search?include_files=true` | The quick search with a `files` group (at most 5, through the same fences as the Files search; a file's record link is left out for a workspace without the CRM) |
| GET | `/api/files/{id}/history` | The file's history, newest first (ids inside reduced to what the reader may see) |
| GET | `/api/files/history` | Admins: the workspace's file activity |
| POST / GET | `/api/files/export` | Owners and admins with the data export right: start a full export; its status (`?estimate=true` for count and size) |
| GET | `/api/files/export/download` | The finished archive, for 24 hours |
| GET | `/api/files/search` | Search by name, description and the text inside files. Params: `q` (2 to 200 characters), `limit` (max 50). Each hit carries `match` and `snippet` |
| GET | `/api/files/{id}/download` | Download |
| DELETE | `/api/files/{id}` | Delete (with its versions) |
| PATCH | `/api/files/{file_id}` | Rename a file and/or change its caption (#1385, #1624): body `{name?, description?}`, at least one; `description: ""` clears the caption, at most 1000 characters; whoever may delete or move the file may do it; 409 when a version upload raced the call |
| POST | `/api/files/{file_id}/versions` | New version; optional `note` and `description` (the new caption; without it the caption stays) |
| POST | `/api/files/{id}/versions` | Upload a new version (multipart `file`, optional `note`) |
| GET | `/api/files/{id}/versions` | The versions, newest first |
| GET | `/api/files/{id}/versions/{n}/download` | Download one version |
| GET | `/api/files/folders` | The folders the member can enter, with file counts |
| POST | `/api/files/folders` | Create. Body: `name`, `parent_id`, `visibility` (`workspace`, `people`, `private`, `only_me`), `member_ids`. `private` is the owner and the admins; `only_me` is the owner alone, with no admin exception, and only the owner can set it |
| PATCH | `/api/files/folders/{id}` | Rename, move or change sharing (owner or admin) |
| DELETE | `/api/files/folders/{id}` | Delete an empty folder; `?contents=to_parent` moves its contents one level up first |
| POST | `/api/files/move` | Move files. Body: `file_ids` (1 to 200), `folder_id` or null |
| PATCH | `/api/files/{id}/link` | Link to a contact, a company or a deal, change the link or remove it. Body: `linked_type`, `linked_id` (both null removes) |
| POST | `/api/files/{id}/shares` | Create a tracked share link. Body: `recipient_name`, `recipient_email`, `contact_id`, `note`, `expires_in_days`, `passcode`, `allow_download` |
| GET | `/api/files/{id}/shares` | The file's links with state, opens and downloads |
| GET | `/api/files/shares` | My links (`?all=true` for admins) |
| PATCH / DELETE | `/api/files/shares/{share_id}` | Change a link, or withdraw it |
| GET | `/api/files/shares/{share_id}/events` | Opens, downloads and wrong passcodes of a link |
| POST / GET | `/api/files/requests` | Create a file request (`title`, `message`, `linked_type`, `linked_id`, `folder_id`, `items`, `expires_in_days`, `max_files`, `passcode`); list mine (`?all=true` for admins, or one record's) |
| GET / PATCH / DELETE | `/api/files/requests/{id}` | A request with its files and activity; change, mark complete or reopen; withdraw |
| GET | `/api/public/file-requests/{token}` | No sign in: what the request page shows. Every unusable link answers the same 404 |
| POST | `/api/public/file-requests/{token}/open` | No sign in: checks the passcode, returns a thirty minute upload grant |
| POST | `/api/public/file-requests/{token}/upload` | No sign in: one file (multipart `file`, `grant`, `item`, `name`); scanned, bounded by the workspace's size limit and the request's file limit |
| POST / GET / PATCH / DELETE | `/api/deals/{deal_id}/room` | A deal's room: create, read with per file views and signals, change (details, the ordered files, the steps), withdraw. `GET .../room/events` for its activity |
| GET | `/api/public/deal-rooms/{token}` | No sign in: what the room's first screen shows. Every unusable link answers the same 404 |
| POST | `/api/public/deal-rooms/{token}/open` | No sign in: checks the passcode, records the open, returns the room's content and a thirty minute grant |
| GET | `/api/public/deal-rooms/{token}/files/{key}` | No sign in: one file of the room by its opaque key, with a grant |
| GET | `/api/public/file-shares/{token}` | No sign in: what the recipient's page shows. Every unusable link answers the same 404 |
| POST | `/api/public/file-shares/{token}/open` | No sign in: checks the passcode, records the open, returns a ten minute download grant |
| GET | `/api/public/file-shares/{token}/download` | No sign in: the file's current version, with a grant |
| GET | `/api/documents` | The AI documents: collections with counts and a page of documents, filtered by collection, tag or words. Needs Files readable for the role |
| GET | `/api/documents/{id}` | One AI document and the text of its current or a chosen version (the page behind the link the connector returns) |
| GET | `/api/documents/{id}/versions` | The versions of one AI document, newest first |
| POST | `/api/documents` | Write a new AI document as version 1. Body: `title`, `text`, `collection`, `tags`, `content_type` (`text/markdown` or `text/plain`). Needs Files writable for the role |
| PUT | `/api/documents/{id}` | Change an AI document: a new text is a new version. Body: `expected_version` (and `expected_updated_at`) from the editor's read, then `title`, `text`, `collection`, `tags`. 409 when someone saved in between |
| POST | `/api/files/{id}/create-tasks` | Create tasks from AI suggestions |

### Settings

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET/PUT | `/api/settings/integrations` | Org integration keys (admin/owner) |
| GET | `/api/settings/ai-status` | AI availability for current user |
| GET/PUT | `/api/settings/stages` | Custom deal/task stages (with `order` field for drag-to-reorder) |

### Trash & Restore

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/trash` | List soft-deleted entities for the current org. Member sees their own deletes; admin sees the org-wide trash. Returns `{items, scope}` |
| POST | `/api/trash/restore/{entity_type}/{entity_id}` | Restore a soft-deleted lead / contact / deal / task / company / project / campaign / calendar_event. Member can only restore items they themselves deleted; admin can restore anything in their org's trash |

### Campaign Agent (admin)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/admin/agents/bootstrap-campaign` | Create / update a Campaign doc with agent fields (`sequence_config_key`, `tag_filter`, `owner_user_id`, `agent_daily_step_limit`). Idempotent on `campaign_id` |
| POST | `/api/admin/agents/run-daily` | Manual trigger for the daily campaign-runner. Runs as a background task; returns `{agent_run_id, started_at}` immediately |
| GET | `/api/admin/agents/last-run` | Most recent run record from `db.agent_runs` for the current org. UI polls this after triggering `run-daily` |
| POST | `/api/admin/agents/triage-tasks` | One-shot cleanup: keep top N agent-created `todo` tasks by linked-lead `ai_score` desc; soft-delete the rest. Body `{keep_top_n, dry_run, campaign_id?}` |
| POST | `/api/admin/agents/triage-no-link` | Soft-delete agent-created todos whose description has no http(s) URL. Body `{agent_only, dry_run}` |

### GDPR

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/gdpr/export-my-data` | Generate full data export for the calling user (JSON archive) |
| POST | `/api/gdpr/request-deletion` | Schedule account + associated data deletion (grace period) |
| POST | `/api/gdpr/cancel-deletion` | Cancel a pending deletion during the grace window |
| GET | `/api/legal/dpa` | Public Data Processing Agreement (no auth) |

### Support

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/support/contact` | Public contact form (no auth), routes to super admin inbox |
| POST | `/api/support/ticket` | Authenticated in-app support ticket with user/org/env auto-attached |

### License & Updates

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/license/renew-maintenance` | Start Stripe checkout to add or renew a year of maintenance (12% of the purchased licence value, minimum €999); it extends the update window from today or from its current end |
| GET | `/api/license/releases` | The releases the platform serves (the current build and every earlier base tarball kept in `DISTRIBUTION_DIR`), each marked downloadable or requiring active maintenance for the caller's workspace |
| POST | `/api/license/download` | Issue a short-lived signed token for one release (`version`, or the newest the workspace may download); a release published after the workspace's maintenance ended is refused with `requires_active_maintenance` (#750) |
| GET | `/api/license/download/{token}` | Redeem the signed token; checks the licence and the maintenance again, then streams that release's tarball from `DISTRIBUTION_DIR` |
| GET | `/api/version/latest` | Latest tagged version (public, no auth) |
| GET | `/api/version/check` | Per-caller version comparison (`current` vs `latest`, `update_available` flag) |
| GET | `/api/releases` | Last 20 releases, newest first (public, powers `/changelog`) |
| POST | `/api/admin/releases/notify` | Platform-only. Records a release and emails the customers whose maintenance is active; the release workflow performs the same writes over SSH with `python -m release_notify` |
| PUT | `/api/admin/releases/{version}/critical-security` | Platform-only, super admin and deputy. Flags a recorded release as a critical security release, downloadable by every licence holder whatever their maintenance (#750), or takes the flag off; every change is audit logged |
| GET | `/api/system/update-check` | Customer instance → platform daily check; 24h per-org cache |

### Public surfaces (no auth)

These endpoints power the marketing site and are public, auth is the absence of any auth header. All have rate-limiting / signature-verification where appropriate.

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/newsletter` | Newsletter signup. Body: `{email, source}`. Idempotent on email (duplicates return 200 without re-sending the welcome). Used by the footer form, the `/demo` page's "notify me when sandbox is live" capture, and any future opt-in surface. Since #1531 the first post stores the address as pending and mails one confirmation link (seven days, in the page's language); only the button on the confirm page makes it active. A repeat post gets a new link no sooner than 24 hours after the last mail. Where the server cannot send mail, the sign up is active at once |
| POST | `/api/partners/agency-application` | Founder Tier / Agency Partner application from the marketing `/partners` page. Body: `{full_name, work_email, company, website, linkedin, three_clients_text, founder_tier_intent}`. Inserts into `partner_applications`, fires the admin notification cascade (in-product → WhatsApp → email-to-every-admin) and sends the applicant an auto-response. Returns `{ok, application_id}` |
| POST | `/api/admin/partner-applications/{id}/approve` | Super-admin. Creates the partner (terms snapshot, founder slot, referral code wired into attribution), flips the application to `approved`, sends the welcome email (opt-out). Body `{notes?, booking_url?, as_standard?, send_email?}`; 409 on already-approved / slot-full (use `as_standard`) |
| POST | `/api/admin/partner-applications/{id}/reject` | Super-admin. Flips to `rejected`; optional generic decline email (default off; internal reason never leaves reviewer_notes) |
| GET/PUT | `/api/admin/partners[/{partner_id}]` | Super-admin. List (+ `founder_slots {total, used, remaining}`, per-partner referred-licence counts, 90-day condition) / pipeline update `{stage, notes}` (approved → certified → agreement_signed → active, paused suspends attribution) |
| POST | `/api/admin/partners/{partner_id}/onboardings` | Super-admin. Record a delivered onboarding; returns `condition_met_90d` for the founder free-licence condition |
| GET | `/api/partners/founder-slots` | Public. `{total, remaining}` founder slots, powers the live count on `/partners` |
| GET | `/api/booking/{user_id}/info` | Public booking host info (name, avatar, welcome message) plus a `meeting_types` array of active types (`type_id`, `label`, `description`, `duration_minutes`). Powers the `/book/:userId` route's header and type picker |
| GET | `/api/booking/{user_id}/available` | Available slots for a given date. Requires `type_id` query param (duration derives from the meeting type). May return `at_capacity: true` when that type's daily cap is reached |
| POST | `/api/booking/{user_id}/book` | Public booking submission. Body requires `type_id`; accepts an `Idempotency-Key` request header so retrying clients can't double-book. Returns 400 `unknown_or_inactive_meeting_type` or 409 `day_at_capacity`. Sets the row to `pending_confirmation` with a single-use token; deferred side-effects fire on confirm |
| POST | `/api/bookings/confirm` | Confirms a `pending_confirmation` booking via the token from the email. Creates the calendar event + fires the host notification. Returns 410 on expired token, 404 on invalid, 409 on already-cancelled |
| PATCH | `/api/bookings/{booking_id}` | The host's session route (6 December, #1613): moves a booking (`start_time`) and/or sets `title`, `location` and `host_private_notes` (`""` clears the place and the notes; a title is never empty). 400 `title_required`, `title_too_long`, `location_too_long`, `host_private_notes_too_long` or `nothing_to_change`. Open to the booking's host, a shared approver of the page and an admin of the workspace |
| POST | `/api/bookings/{booking_id}/confirm-as-host` | The host confirms a `pending_confirmation` booking for a guest who has not clicked the link (6 December, #1615). Same follow-on as the guest's click: a page that needs approval parks it as `pending_host_approval`. Returns `status` and `guest_notified`; works where the server cannot send mail. 409 when the booking is in another status |
| POST | `/api/bookings/{booking_id}/cancel-as-host` | The host cancels a booking that is `pending_confirmation` (nobody is told) or `confirmed` (the guest is mailed in their language with a calendar cancellation; optional body `{"reason": "..."}`, up to 1000 characters) (6 December, #1615, #1616). Returns `status` and `guest_notified`. 409 for another status and `booking_already_started` for a confirmed meeting that has begun |

### Admin / refund

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/admin/refund/{org_id}` | Issue a 30-day money-back refund (super-admin only). One-time licence → refund payment_intent in full. Instalment licence → cancel subscription + refund every paid invoice on it. Maintenance renewals excluded per Legal page. Pass `{"force": true}` in body to override the 30-day window for goodwill exceptions (audit-logged). Idempotent, returns 409 if the org is already refunded |

### Demo (platform-only)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/demo/create` | Spin up a seeded 14-day demo org. Triggered from `SetupOrgPage`'s "Try TAKO free for 14 days" button after standard signup + email verification, NOT directly from the public `/demo` route, which is the intent-capture marketing page |
| GET | `/api/admin/demos` | Super admin, list all active / expired demo orgs |
| POST | `/api/admin/demos/{org_id}/extend` | Extend a demo by N days |
| POST | `/api/admin/demos/{org_id}/expire` | Force-expire a demo (soft lock activates immediately) |
| DELETE | `/api/admin/demos/{org_id}` | Purge a demo org and all associated data |

### Health

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/health` | 200 when MongoDB is reachable, 503 otherwise. JSON body: Mongo, email, Sentry, Stripe status, and `malware_scan` (on, off or unreachable). |

---

## External API (v1)

**Base URL**: `https://yourdomain.com/api/v1`  
**Auth**: `Authorization: Bearer tako_<key>` **or** `X-API-Key: tako_<key>` (generate in Settings → API & Webhooks)

> Two-tier auth model: human-facing CRM at `/api/...` uses JWT/session; programmatic integrations (n8n, Notion, AI agents) live at `/api/v1/...` with `tako_...` keys. Pasting a `tako_...` key against `/api/leads` will fail with 401, that's by design. Use the `/v1/...` paths below.

### Leads / Contacts / Companies / Tasks / Projects

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/leads` | List. Params: `limit`, `status` |
| POST | `/api/v1/leads` | Create lead. Fires `lead.created` webhook |
| PUT | `/api/v1/leads/{id}` | Partial update, whitelisted fields only (name, email, phone, company, job_title, linkedin_url, status, source, ai_score, notes, tags, assigned_to, etc.) |
| GET | `/api/v1/contacts` | List |
| POST | `/api/v1/contacts` | Create contact. Fires `contact.created` |
| PUT | `/api/v1/contacts/{id}` | Partial update |
| GET | `/api/v1/companies` | List |
| GET | `/api/v1/deals` | List. Param: `stage` |
| GET | `/api/v1/tasks` | List. Param: `status` |
| POST | `/api/v1/tasks` | Create. Fires `task.created` |
| PATCH | `/api/v1/tasks/{id}` | Partial update with activity log |
| GET/POST | `/api/v1/projects` | List / create |

#### Custom fields over the API

Contacts, companies and deals carry `custom_fields`, an object keyed by field key; an admin defines the fields in Settings. Text and dropdown fields take a string. Number fields take a JSON number with a dot for decimals (`12.5`, `189000`); the string `"12.5"` is accepted, while `"12,5"`, `"1.250"` and `"12.5 m"` are refused instead of guessed, and a whole number field refuses decimals. Date fields take `"YYYY-MM-DD"` of a date that exists. `null` or `""` clears a number or date. A value that does not fit is refused with 422 and a message naming the field and the value; nothing is written. **PATCH and PUT replace the whole `custom_fields` object**: send every key you want to keep, or leave `custom_fields` out to keep them all. A field an admin marked required must have a value on POST `/api/v1/contacts`, `/companies` and `/deals`, and a PATCH may not clear one a record holds, including by leaving its key out of `custom_fields` (422 naming the field), while `POST /api/v1/leads` never requires one and keeps an unreadable value in the notes. `GET /api/v1/docs` carries the same rules.

#### Web forms (public intake, no key)

A landing page posts straight to TAKO with a form id and no secret. An owner or admin creates the form in Settings, Integrations, Web forms (name, tags to add, source label, owner of the follow-up task, task title and due rule, optional chat channel for an alert) and copies the snippet: a plain HTML form, a `fetch` call, or a Netlify `submission-created` function for sites that keep Netlify Forms.

```http
POST /api/forms/{form_id}/submit
Content-Type: application/x-www-form-urlencoded   # or application/json, or multipart/form-data

email=ada@example.com&name=Ada+Lovelace&company=Acme&phone=%2B49301&message=Please+call&utm_source=newsletter&utm_campaign=launch&src=footer
```

- Fields: `email` (required), `name` or `first_name` and `last_name`, `company`, `phone`, `message`, any `utm_*` key and `src`. Anything else is ignored.
- Spam trap: a filled `website` (or Netlify's `bot-field`) field answers like a success and stores nothing.
- The person is created or updated by email exactly as `POST /api/v1/leads` does it (status New, the form's tags plus `web-form`, the form's source label, and the message, utm values, `src` and the page (Referer) in the notes). The answer is always `{"ok": true}` and never says whether the person was known. The owner gets a follow-up task linked to the contact (due the same day or the next working day), and the chat channel, if set, gets one line.
- A `redirect` field that points to the same host as the `Referer` is answered `303` to it (for plain HTML forms); otherwise the answer is JSON.
- Errors: `404` unknown or inactive form, `400` invalid email, `413` body over 32 KB, `415` other content type, `429` over 10 posts a minute per address or 200 a day per form.
- CORS: `POST` from any origin on this route only, no credentials.
- Admin routes (session auth, owners and admins): `GET`, `POST /api/settings/web-forms`, `PUT` and `DELETE` (deactivate) `/api/settings/web-forms/{form_id}`.

### Campaigns (full programmatic loop, Berny et al.)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/v1/campaigns` | List campaigns |
| POST | `/api/v1/campaigns` | Create draft. Fires `campaign.created` |
| PUT | `/api/v1/campaigns/{id}` | Edit (sent: rename only) |
| DELETE | `/api/v1/campaigns/{id}` | Delete + cascade. Fires `campaign.deleted` |
| POST | `/api/v1/campaigns/{id}/send` | Fire send pipeline. Fires `campaign.sent` |
| POST | `/api/v1/campaigns/{id}/retry-deferred` | Reset `deferred` recipients to `pending` and re-fire the send pipeline (with rate-limit pacing). Delivered/bounced/replied stay untouched. Returns `{deferred_found, retried, send_summary}` |
| GET | `/api/v1/campaigns/{id}/recipients` | Per-recipient delivery state + aggregate totals (incl. `pending_count` = unsent only, `deferred_count` = retryable) |
| POST | `/api/v1/bulk/add-to-campaign` | Body `{campaign_id, entity_type: "lead"\|"contact", entity_ids: [...]}`. Fires `campaign.recipients_added` with granular counts |

### Files (programmatic upload, Berny et al.)

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/v1/files/upload` | Multipart upload. Form fields: `file` (required), `linked_type` (task / project / company / lead / deal / campaign), `linked_id`, `description`, `uploaded_by_name` (defaults to API key owner), `folder_id`. Reuses the same `db.files` shape + `UPLOAD_DIR` as in-app uploads, so files appear in the existing Files page; the same door checks apply (programs and scripts refused, malware scan, an unknown `linked_type` is a 400) |
| GET | `/api/v1/files` | List files for the org. Params: `linked_type`, `linked_id`, `limit` (1..500) |

### Chat / Capture / Notion / Docs

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET/POST | `/api/v1/chat/channels` | List / create. The list holds the channels the key owner may read in the app: no DM or private channel of other people. A DM (`channel_type: "direct"`) cannot be created here |
| GET | `/api/v1/chat/channels/{id}` | Get channel by ID or name. A channel the key owner may not read answers 404, like one that does not exist |
| GET | `/api/v1/chat/messages/{channel_id}` | Poll messages (`since`, `before`, `limit` up to 500). Same read rule as the list |
| POST | `/api/v1/chat/messages` | Post message. Needs write access to the channel (403 where the key owner can read but not post) and always posts as the API key's owner; `sender_id` in the body is ignored. `sender_name` is the display label and is signed with the owner's name ("Deploy Bot (via <owner>)"). An agent that needs its own identity gets its own user and its own key |
| POST | `/api/v1/capture` | Business card capture (multipart upload) |
| POST | `/api/v1/notion/sync` | Sync entity to Notion |
| GET | `/api/v1/docs` | API self-documentation |

```http
# Example: full campaign loop with one tako_... key
POST /api/v1/leads                                    # ingest
POST /api/v1/contacts
POST /api/v1/campaigns                                # create draft
POST /api/v1/bulk/add-to-campaign                     # attach
POST /api/v1/campaigns/{id}/send                      # fire
GET  /api/v1/campaigns/{id}/recipients                # poll delivery
```

```http
# Posting as an agent: the key's owner is the sender, the chat shows "Maestro (PM) (via <owner>)"
POST /api/v1/chat/messages
Authorization: Bearer tako_...

{
  "channel_id": "general",
  "content": "Booked a demo with @Jane",
  "sender_name": "Maestro (PM)"
}
```

---

## Integrations

| Service | Purpose | Configure |
|---------|---------|-----------|
| **Google OAuth** | Login + Calendar sync | Google Cloud Console → Credentials |
| **Anthropic Claude** | All AI features | Platform key in `.env` or per-org in Settings → Integrations |
| **Meta (Facebook)** | Social Listeners | Meta Developer Portal → `META_APP_ID` + `META_APP_SECRET` in `.env` |
| **Resend** | Transactional email + campaigns | Settings → Integrations |
| **Twilio** | Outbound/inbound calling | Settings → Integrations |
| **Stripe** | Licence purchase + installment billing | Admin panel (optional, only needed if you resell TAKO) |
| **Kit.com** | Email marketing automation | Settings → Integrations (optional) |
| **Google Calendar** | Two-way calendar sync | Settings → Integrations → Connect |
| **Microsoft Entra ID** | Sign in per workspace (#583); Microsoft 365 mailboxes | Settings, Security (sign in); the mailbox wizard (mail, `MS_OAUTH_*` in `.env`) |
| **Telegram** | Customer conversations through the workspace's own bot (#674) | Settings, Email tab, Telegram card |
| **LiveKit** | Video meetings, huddles and recording (Egress) (#688, #689) | `TAKO_LIVEKIT_URL`, `TAKO_LIVEKIT_API_KEY`, `TAKO_LIVEKIT_API_SECRET` in `.env`; recording and transcription behind the compose profile `media` (#691) |
| **Sentry** | Backend + frontend error monitoring (soft dep) | `SENTRY_DSN` / `REACT_APP_SENTRY_DSN` |

---

## Deployment

TAKO runs as three Docker containers behind nginx with SSL:

```
nginx (SSL termination)
  ├── tako-frontend  (React app, port 3000)
  ├── tako-backend   (FastAPI, port 8001)
  └── tako-mongo     (MongoDB, port 27017 internal only)
```

```bash
git clone https://github.com/fbjk2000/tako-core.git /opt/tako
cd /opt/tako
cp backend/.env.example backend/.env
docker compose up -d
```

> **Important**: `docker compose restart` only bounces the container without recompiling. After a code change always run:
> ```bash
> docker compose build <service> && docker compose up -d <service>
> ```

nginx config:
```nginx
server {
    listen 443 ssl;
    server_name tako.software;
    location /api/ { proxy_pass http://127.0.0.1:8001/api/; }
    location / { proxy_pass http://127.0.0.1:3000/; }
}
```

For host hardening, backups, health checks, and error monitoring details, see [Security](#security) and [Operations](#operations) above. For VPS-level steps (deploy user, SSH, UFW, MongoDB bind), see `docs/VPS-HARDENING.md`.

---


---

# History

Dated record of what shipped. Each entry describes what was true on its date; prices, flags and availability are current only in the Overview above (for example, ERP and Chat have been on the price list since 17 November 2026). Issue numbers refer to the private tracker.

### December 2026: what shipped since 1 December

Merged to main and deployed; each item is described in its section above.

- **1 December**: a list of the active meeting types under the booking page link on the Bookings page, each with a Copy link button that copies the link fixed to that type (#1513, #1511); Change and Cancel on the calendar entry of a planned video meeting for its host (#1515, #1510): Change opens the full edit of the Meetings page (title, date, time, length, colleagues, guests, linked records) with times in the calendar's time zone, Cancel asks first and tells those invited, anyone who is not the host sees no edit controls, and the copy in the host's Google calendar follows; the assistant button in chat and in a thread sitting above the message box instead of covering Send (#1517, #1516); a web form answer routed to a custom field no longer also written into the contact or deal notes, so the field's visibility is respected, while it stays in the field and in the form answers (#1514, #1499); the hosted sign up refusing basic automated sign ups without adding a step for people (#1506, #1505).
- **2 December**: TAKO Shop storefront pages for home, collections, products, About and Contact, with a sitemap, a robots file and a fact file for search engines and AI assistants (#1549, #1556, #1564); the owner has the assistant draft catalogue texts and website pages in English, German, French, Spanish or Arabic, edits them and publishes by hand (nothing is published automatically), generates one page again, restores an earlier draft and gets a design suggestion from the logo (#1549); a published product or collection text whose catalogue text has changed since is not shown, the shop shows the catalogue text (#1553); at most 30 generations an hour for a workspace and 2 running at once (#1553); automatic research (enrichment, qualification, dossiers, discovery) writing its free text in the workspace's language instead of always in English (#1561); newsletter sign ups on the website confirmed by a link in a mail (#1541); on a self hosted server that cannot send mail, an owner or admin adding a colleague with a starting password that must be changed at the first sign in and stops working after 14 days, not available on tako.software (#1543).
- **3 and 4 December**: the session lasts 30 days without use instead of 7 on hosted TAKO (`JWT_REFRESH_EXPIRY_DAYS`, default 30; a self hosted server installed earlier keeps the 7 written in its own configuration until it is reconfigured, #1576), and the app renews its sign in at start, so that only a refusal from the server ends the session (#1573, #1575); the approach briefing before a call (angle, opening line, talking points) written in the workspace's language and written again when a kept one is in another language and the contact is opened in Work Mode (#1574); the Shop keeps the buyer's language on the order page, in the order mails and on return from the payment provider (#1578); a refused payment key, signing secret, merchant account or endpoint prefix says which field to correct (#1579); the robots, sitemap and fact files carry protection headers, a page advertises only the languages it exists in, and a shop with its own verified domain is linked on that domain (#1580); a short order number per workspace for every new order (shown as #12), in the Shop app, on the buyer's pages, in order mails and on the contact timeline, older orders keeping their long id, a notice at the top of the checkout when the shop cannot take payments yet, and order entries on the timeline in the team's language (#1581); the iOS app available on the App Store.
- **4 December**: the knowledge base becomes "AI documents", a category inside Files, and people create and edit AI documents in the app (title, text, collection, tags) through the same writer as the AI connector, so a new text is a new version next to the ones the assistant wrote, two people editing at once are told instead of overwriting each other (409), the old addresses keep working and the separate Documents menu entry is gone (#1593, #1594); saving booking settings no longer fails for a person without a personal booking address (#1587); a person with no time zone on their booking settings is timed on their profile's time zone, then on the default, in the settings read, the booking page, the booking mails, reminders and replies (#1588, #1590); a person with no time zone stored gets the device's zone stored the first time the app opens, and the profile form keeps unsaved edits when the profile changes behind it (#1586); the mailbox settings window asks before closing with unsaved changes, keeps Save in view and confirms a save, and the compose window shows the signature of the sending mailbox under the text, added when the mail is sent (#1591); a Shop order that costs nothing books no invoice and uses no invoice number, and its order button reads "Place free order" (German "Kostenlos bestellen"; French, Spanish and Arabic follow the shop's language) (#1583, #1592).
- **5 December**: before a mail is sent that mentions an attachment (English, German, French, Spanish, Dutch and Italian words) and carries none, the compose window and the Approve and send of a reply ask once, "This message mentions an attachment, but none is attached. Send anyway?"; the quoted text of the mail being answered and a reply's inherited subject do not count; a bulk send of drafts leaves such a draft out with the reason "It mentions an attachment and carries none. Open it to add the file or to send it as it is." for its writer to open; `tako_send_email_draft` refuses it unless called with `confirm_no_attachment: true` (#1572, #1600, #1602); a planned video meeting takes notes and a place (`notes`, `location` on `POST /api/meetings` and `PUT /api/meetings/{id}`, stored since #1118 and never mailed) from the calendar's side panel with the video switch on, from the quick editor (a notes field for every event) and from the Meetings page dialog on create and edit, shown on the meeting page to people of the workspace until it starts and never in an invitation or a guest's view, and a video meeting scheduled from a contact or a deal keeps its notes (#1605, #1607); a marketing campaign links up to 10 projects (`project_ids`, set on the campaign page), whose progress the campaign page shows through `GET /api/marketing-campaigns/{id}/projects` (tasks done of total, the next five open tasks with due date and assignee), where a done task of a linked project tied to a campaign member's contact or its company, completed on or after the campaign's start, counts as reached and a calendar event linked to such a task as meeting, a stage set by hand stays, the project page links back to its campaigns, and reading the progress and changing the links need access to tasks (#1606, #1609); a task marked done keeps its completion time whichever route sets it, completing a done task again keeps the first time, reopening clears it, and `GET /api/tasks/{id}` carries `status` and `project_id` (#1610, #1611).
- **6 December**: a host edits a booking's title, place and private notes (`PATCH /api/bookings/{id}` with `title`, `location` and `host_private_notes`, from the calendar entry's Edit and the Edit button on My bookings and All bookings, #1613): the title is never empty and at most 200 characters, the place at most 300, the notes at most 5000; the notes are stored on the booking and on its calendar event for the host's calendar and are in no guest mail, calendar file or Google event; a change of title or place on a confirmed booking mails the guest in their language with the calendar entry updated in place (same UID, next sequence) and keeps the Google event in step, a request still waiting for the guest sends nothing, and a change of the notes alone tells nobody; a host confirms a booking for a guest who has not clicked the link (`POST /api/bookings/{id}/confirm-as-host`, the guest's own confirmation path, so a page that needs approval parks the booking for approval and tells the guest the request arrived) and cancels one still waiting for the guest (`POST /api/bookings/{id}/cancel-as-host`, nobody is told), neither needing mail to work (#1615); the same cancel route cancels a confirmed booking with an optional reason of at most 1000 characters: the time frees, the calendar entry and the Google event go, and the guest gets a mail in their language with a calendar file that withdraws the meeting, a meeting that has begun reads 409 `booking_already_started`, and where the server cannot send mail the prompt, the confirm dialog and the message after it say that nothing was sent (#1616, #1618); all three need the booking's host, a shared approver of the page or an admin of the workspace, in the booking's own workspace, and the AI connector and the API key routes gained none of them (#1613, #1615, #1616); My bookings and All bookings show the title and place the host wrote, never the notes, wrapping on a phone screen and shortened on a wide one (#1619, #1620); the inbox meeting panel of an invitation that is a planned TAKO meeting lets its host edit the notes and place (`GET /api/email/{id}/meeting` carries `tako_meeting` with `can_edit`, the save goes through `PUT /api/meetings/{id}`), a colleague who was invited reads the place and not the notes, and an invitation from outside stays read only (#1619); the classic calendar's notes field is a four row text box of up to 5000 characters in create and edit (#1619).
- **7 December**: the Opportunity Landscape at `/opportunities`, under Deals after Pipeline (#1648, plan `docs/plans/2026-12-07-opportunity-landscape.md`). Each category is a pipeline of its own with its own stages; an administrator sets the seven up once (existing pipelines, deal ids, stages and history kept; a second run changes nothing) and moves the clear cases, while unclear ones stay visible to classify. Only Tenders, Direct and Strategic count as sales revenue. Related opportunities link both ways and each is counted once. A project is created or reused automatically at the third linked task or the third active person (owner, assignees, named contributors), without changing tasks or granting access. My day shows up to three opportunity priorities, a task of your own apart from a shared deadline, each opening the exact opportunity. The Tender Map document view is kept. Later on 7 December: a file's caption changes after upload (`PATCH /api/files/{id}` with `description`, `POST /api/files/{id}/versions` with `description`, the connector tool `tako_update_file`, the version number on the row from the second version, #1624, #1626); Files uploads several files, a folder with its subfolders or a desktop drop (`POST /api/files/upload` with `batch=true`, at most 500 files or 2 GB in one selection, three uploads at a time, hidden system files skipped, a progress list with Try again and Cancel the rest, #1627, #1628), and the file delete prompt reads "The file and all its versions are deleted for good. This cannot be undone." (#1630, #1632); `POST /api/marketing-campaigns/{id}/segment-send/preview` counts who can be mailed and who is left out (no address, or on the do not contact list), and a segment send with nobody mailable creates nothing (#1634, #1635); `PUT /api/campaigns/{id}` takes `attachment_file_ids` (5 files, 15 MB together, drafts only, #1635); a send can use `send_via: "mailbox"` with one of the caller's own personal mailboxes, up to 50 people a send, 20 seconds apart, through the mail module's own send (Sent folder, contact link, no tracking pixel, an editable last line), with a Germany notice that asks once, and a row interrupted mid mail is marked failed instead of being mailed again (#1636, #1638); a campaign member counts as having had a meeting only when a TAKO meeting ended or is live, or a booking is confirmed and past, and a mail TAKO sent makes a member reached, not engaged (#1636); `/api/research/contacts/{id}/find-address` and `use-address` research a business email address from public sources for a contact that has none, with `address-batch` for up to 25 people (#1637); `POST /api/research/profiles/{id}/people-search` finds people for an ICP profile's roles (10 companies a run, 1 to 3 people a company, each with a cited page) into `people_suggestions` for review, the profile's `people_search` is `off` or `weekly` (off by default) and automatic joining is built in and off (#1638); `/calendar?event=<id>` opens an event in the new calendar with its full panel and `/calendar/classic` redirects to `/calendar` (#1641, #1642); below 640 px the shared Dialog and AlertDialog render as sheets from the bottom, the bell badge counts unread notifications only (exact to 99) with its list grouped Today, Yesterday and Earlier, and New task and the setup wizard follow (#1645, #1647); `/academy` and its four language addresses show the five certification levels and two free practice exercises (English and Spanish), with a pricing entry and, on hosted TAKO, a card under Support, Training that opens `/academy/practice` (#1640, #1643).
- **8 December**: Academy practice workspaces: `POST /api/academy/practice` and three more routes under `/api/academy/practice` answer only to `ACADEMY_PRACTICE_KEY` (at least 32 characters, compared in constant time; 404 without it), create a "Try the demo" style sandbox workspace seeded with the case of an attempt, give a single use entry link (`/academy/enter?code=`, ten minutes, one use, a session of 8 hours), return the facts of what the learner did (never text they wrote) and retire it; the workspace ends after 72 hours, at most 20 are created an hour and 200 are alive (#1651, #1652, hosted platform only, stripped from the customer package); the Landscape's project list and detail follow the visibility of the opportunity, and classification skips a deal a person placed (#1664); `GET /api/admin/contact-requests` lists the support form's tickets (TAKO-NNNNNN) with the contact form's requests and the status change reaches them (#1659, #1660); on a customer's own server the admin console no longer shows the licence refund queue, discount codes, the partner programme, TAKO's payment settings, critical releases or the Licence column, the group reads Shop and payments with the shop's own refunds, Platform settings reads Server settings, the Edit workspace dialog drops licence, AI trial and demo state, and TAKO's own Stripe card is not in Settings, Integrations (#1655, #1658, #1667, #1668); the mail composer and its dialogs, Telegram and WhatsApp sending, the map form, the command palette and the QR overlays open as sheets on a phone, and a row with a growing button no longer widens the page (#1654, #1663).
- **9 December**: Turkish (#1685, #1695), Opportunities with the Needs action band (#1690, #1688), Key dates and the decision summary on deals (#1700), internal senders, meeting invitations, invitation priority and mail filing in the Inbox (#1687, #1697, #1698, #1682), the support form bot filter (#1693), the Shop mail route gate and withdrawal button (#1694, #1672, #1689), the server side of the store app sign in (#1681, #1683) and the layout and contrast fixes (#1699, #1701, #1705). The details are in the sections above.
- **10 December**: the iPhone app stays signed in after reopening (#1569), old draft links open Approvals or the draft (#1714), Files Move to folder with a searchable picker and a folder tree that stays in view, the calendar popover keeping Join in view and dialog footers staying in view (#1716), connector uploads of real files by a one time address and tracked share links (#1717), readable text on brand colour buttons (#1706) and the choice of Opportunities categories per workspace (#1711). The details are in the sections above.
- **10 December, later**: Add from TAKO in chat, on records and in tasks (#1703, #1709, #1723), Opportunities own pipelines and clearer setup (#1719, #1723), people on a booking (#1722), the Own your stack worksheet and its follow up (#1725, #1729), Always record, the Not recording warning, self restarting recordings and agreeing before entering (#1730, #1731). The details are in the sections above.
- **11 December**: video meeting backgrounds (blur, three professional backgrounds and your own picture, #1735), a calmer We can't hear you hint (#1736), the meetings list with each meeting's details on the full width and its actions underneath (#1739), the team chat composer's buttons wrapping so Send stays in view on a narrow screen (#1743), and the Own your stack worksheet accepting long entries and rounding its figures in the browser exactly as in the PDF (#1733).
- **14 December**: the connector changes the signature and sender name of the caller's own mailbox (#1751), an exclusive booking link for one meeting type (#1752), access codes on web forms (#1753), mailbox signatures cleaned on save with a size limit (#1754), and a mailbox stopped only after repeated login refusals (#1757).
- **15 December**: an app menu you can widen or narrow, with labels that never break mid word (#1771), the video meeting check and Join first with the call at full width (#1772), ERP sales orders, framework call-offs, partial deliveries and delivery notes, with framework call-offs in the shop (#1764), a domain limit for automatic deal links across colleagues' mailboxes (#1760), no task suggestions from assistant posts or for tasks already linked (#1766), and hidden pipelines left out of the workspace record a member receives (#1775).
- **16 December**: connections to Google only in Settings, with no prompt to connect Google elsewhere in the app (#1784), an asterisk and a short note on the Google and Microsoft sign in buttons (#1785), CSV exports recorded in the audit log, limited per person per hour and flagged to owners and admins when very large or repeated (#1793), a valid sender line for every mail and a sender name for every mailbox type (#1796), the real time on hand logged entries, their order kept, and the contact page's relative times, call entries and AI next steps in the workspace language (#1799), Files folders that only their owner can open, not even admins (#1787), and in the ERP traded packs and weights (#1788), lots, best before dates and goods receipts (#1792), delivery lines shipped from their lots with lot data on labels (#1801), and GS1 pallet labels with SSCC and CMR freight letters (#1791).
- **17 December**: paste and drop of screenshots and files in team chat (#1804, live 16 December), a floating call window whose controls fit in every language and stay clear of the Talk to TAKO button (#1809), Key dates and a summary for a project without a deal (#1811), a video relay on port 443 for guests on office and hotel networks in the self hosted package (#1812), every owner check passed by a super admin and a server administrator named workspace owner without a role change (#1814), a copy icon for a contact's email address and phone number (#1817), an Updated stamp with date, time and time zone on files and documents (#1818), and WhatsApp shown as connected only with a registered WhatsApp business sender (#1820).
- **18 December**: a Social planner for campaigns, with Plan with AI, approval and a manual hand over, and campaign finances (#1794, #1797), recorded video meetings that work on a self hosted server (#1829), and a Server diagnostics card for server administrators (#1826).
- **19 and 20 December**: products as records with their own fields, up to 12 pictures shared with the Shop, the deals interested in each product, a CSV export and the connector's `tako_get_product` (#1839, #1841); an agreement to recording given while the gate runs keeps the person in the meeting (#1832); Cancel on the browser's "Leave site?" question keeps the call (#1838); the bell, the timeline, call statuses and dates in the reader's language for Spanish agents (#1834); contacts from deal drafts with their names and no stub companies (#1833).

### November 2026: what shipped since 23 October

Merged to main and deployed; each item is described in its section above.

- **Files rebuilt** (epic #854): safe uploads and a closed access gap on the upload link (#856), a Files card on deal, contact and company and a page for connector documents (#860), bytes stored once and versions (#863), folders with sharing inside the workspace (#864), the Files page as a library with search inside files (#865), malware scanning (#866), linking a file to a record from its detail dialog (#868) and tracked share links for people outside the company (#870).
- **Video meetings** in TAKO with planning, invitations, guests by link, roles, consent before recording, transcripts and summaries on the record, and huddles in team chat (#688, #689, #691, #694, #695, #696).
- **Team chat** with threads, files, search, notification settings, incoming hooks (#684) and guests from outside signed in by an email code (#700).
- **Team chat, 9 November**: live messages, reactions, pins and typing (#862), phone notifications that name sender and channel (#852), a phone layout (#859), presence, status and do not disturb (#853), tasks and record links from messages with suggestions from conversations (#857), formatting, several guests at once and pins (#861).
- **Twilio** keeps no recordings, transcripts or message content once TAKO holds the verified copy (#773).
- **Scout**: market changes that touch a live deal become tasks on that deal (#682).
- **Signing on sale**, with templates, reminders and signing from a deal or a quote (#683).
- **Telegram** as a customer channel (#674).
- **The installable app** with phone notifications (#687); the store apps are built (#699): the iPhone and iPad app is in the App Store since 1 December; the Android app is built and not yet in Google Play.
- **Delete my account** in Settings (#702).
- **Workspace switching** (#671) and **company domain control** (#681).
- **Pricing in EUR and GBP** from one price list (#712), and **updates come with maintenance** from day one (#714).
- **Security**: Microsoft Entra ID sign in (#583), two factor sign in (#586), the read only role, data areas and field groups (#580, #585, #587, #592, #594), audit log export and a SIEM feed, API key rate limits and IP allow lists (#721), suspension of unused accounts and a workspace AI switch (#719), and a public status page (#718).
- **The connector** reads your own mail (#727), posts team chat and sends drafts to colleagues (#728), plans TAKO meetings (#736), and accepts clients that register without a scope, as ChatGPT does (#731).
- **Mailboxes**: named readers for a personal mailbox, and admins no longer open a colleague's personal mail (#733).
- **The mailbox, rebuilt** (#737): every mailbox in one list, conversations, read state both ways, search, bulk actions with undo, views, follow up detection, the CRM rail and priority, snippets, undo and scheduled send, attachments to Files, internal comments on shared mailboxes, new mail pushed to the open page, the phone layout, and, with the AI switch on, the mail assistant and the suggested next step (#739, #740, #755 to #757, #761 to #763, #768 to #772, #775, #778, #780, #781, #783, #784, #786, #787, #791 to #806).
- **Meetings** linked to a deal, a company and contacts, with the recording, transcript and summary on each (#743), and chat in the room, to everyone or one to one (#749).
- **Downloads follow maintenance**: the newest release your maintenance covered stays downloadable, newer ones need a renewal, and critical security releases are free for every licence (#765).
- **The calendar, rebuilt** (#813): one time model so series, clock changes, multi day events and invitation times are right (#812, #816, #821); the new page with day, week, n days, month, agenda and year views, editing in place, layers and colours per source, working hours and overlaps in columns and a cascade (#817, #823, #826, #828); every CalDAV calendar two way, IONOS first (#819, #824); calendars personal by default with colleagues as a layer and only the organiser editing (#829); calendar settings on the page (#831); sequence steps grouped into a follow up queue and a task popover that works the task (#833).
- **A task carries its source**: the email or the sequence step it came from, shown where the task is worked, with Open email, Reply and the reply check for a step (#832); existing tasks were backfilled on 9 November.
- **Backups in Europe**: the encrypted nightly copies go to a Hetzner Storage Box in Falkenstein three times a day (#764).
- **Mail reading pane**: a wide newsletter stays inside its column, and the CRM column sits beside the message only on a wide window (#839).
- **12 November**: notifications that work, with a call notifying the people of its conversation (#882, #887); "Draft intro email" opens in an editor and every email editor has Rewrite with AI (#884); customer mail on the record, a switch per workspace that is off by default (#885, #887); the deals of a contact's company and an owner for a company without one (#887); a chat first layout and a header that fits a narrow window (#884, #887, #891).
- **13 November**: a redesigned meeting room (#894, #895); meetings that end when the room is really empty, and every approved booking with an editable TAKO meeting (#676, #813, #909); a calmer look across the frame, Contacts and Team Chat (#903, #909); a silent recording says no speech was found, and a guest's meeting link survives a reload (#888); files as tracked links from the mail composer, deal rooms, files in the quick search bar, a history for every file and a full export for owners and admins (#854, #902, #905, #906, #907); TAKO Chat as a product of its own, on the customer's server or hosted, with or without the CRM (#888, #910, #917).
- **14 November**: an empty contact list offers Import a file beside Add contact, so a first import is one click away; the host of a booked meeting sees which guests were removed from it; a third way to buy, "You own it, we run it" (the licence bought once plus a flat monthly fee per instance, not per user, with hosting in Germany and updates, backups, monitoring and maintenance included), and a guide on the pricing page, "Which one is right for us?", that compares the three ways to buy.
- **15 and 16 November**: setup priced by team size, migration by the number of records and hourly rates on the pricing page (#948); planning a meeting from a contact puts the contact in the guests, so the invitation goes out (#942); a project's chat button opens the project's own conversation (#934); the connector stores a file in TAKO and hands one back (`tako_upload_file`, `tako_get_file`, #936).
- **17 November and the night to 18 November**: campaigns as a first-class object (an event, an outbound wave, a webinar, a launch or a partner drive with a goal and a target; people join from tags, web forms, the event capture page and source values and move through signed up, meeting, proposal and won; funnel, breakdown by entry and source, filters on the card answers; "Send to this segment" prepares a draft send and never sends by itself; email campaigns are called Sends in the app, #1008); event capture mode for stands (#958); web forms that post sign ups into TAKO without a key, with source and campaign tracking, a follow up task and a chat alert (#978); an embeddable booking form and guest reminders per meeting type (#987); host controls in calls, camera off, ask for camera or microphone, ring in and remove (#975), a People panel for a channel's members and guests (#976), meeting chats in their own folder and a search field for chats (#982); meeting mails show who is coming and what TAKO holds on them (#986), a connected mailbox shared with named teammates (#1003), a batch of external drafts sent with one confirmation on the Approvals page (#1002), no reply draft or task for mail sent inside the workspace (#1011); a Documents page with documents in global search and markdown rendered (#984), selected files as one zip (#983), an admin set file size limit and a large file stored from a link through the connector (#977); Connect on LinkedIn and a clearer header on the contact card (#1001, #1007); TAKO Chat at 5,000 and ERP at 2,500 as bought modules on the pricing page and in the checkout, hosted ERP at 8 per user a month, and TAKO Chat buyers adding the CRM for the difference (#979, #993, #994); a one command installer for the full TAKO with a first run wizard (#996); a GDPR statement and the complete privacy policy (#953, #954, #985), the app refused in frames of other sites except the booking embed (#992), third party licence notices in the package (#990); a readable Setup and Services section on the pricing page and an About page with the team (#1006); a planned meeting started and ended early keeps its link (#952).
- **18 and 19 November**: a video meeting you organise or are invited to blocks its time on the booking page from the moment it is proposed (#1015), calendar events have a Blocks bookings switch, off by default for all day events (#1017), and a booking page answers only while it is switched on (#1085); the connector changes a calendar event (`tako_update_event`, #1019); a campaign counts each won deal once, shows other currencies apart and calls its goal Revenue won (#1025); a Preview for images, PDFs, video, audio and text files (#1040); job costing for projects, included for now: Costing and Time tabs with budget, cost to complete and margin, time entries with approvals and labour rates (#1046, #1047); money in different currencies never added together, one subtotal per currency on the deals board and list, the pipeline report, My day, the CEO, CRO and CFO views and the assistant connector (#1070, #1088); alerts about a person reach that person by email (#1074); releases never reload an open tab (#1069); the project page fits phone screens (#1077); labelled fields and linked policies on sign in, sign up and reset (#1078) and a return to the exact page and filter after sign in (#1079); the onboarding checklist counts only the person's own actions (#1080), every Settings section has its own link (#1081), a failed trial setup can be retried (#1082); the app says when it is updating or the database is unavailable and lets people in on its own once ready (#1083, #1094); screens say when loading failed, with a retry, instead of empty lists or zeros (#1086, #1087, #1091, #1092); Discover Groups for Listeners fixed (#1033) and confirmations show above the dialog they open from (#1035).
- **19 and 20 November**: Platform Admin in four groups, every section a direct link (#1096); the deals board shows stage counts and per currency subtotals for the whole filtered view and reaches every deal, 50 cards at a time (#1099); a workspace is archived instead of deleted, with an Archived organizations list and Restore (#1098); Send by email on My card goes from the connected mailbox (#1111); campaigns count logged and linked meetings from the start date, a tag alone only targets and a Sources rule gathers contact card people, and the connector sets a member's stage or removes a member (#1121); the connector's `tako_search` finds contacts by tag and filters on every tag listed (#1119); a mail sent that also lands in the inbox reaches Sent (#1123); meetings and events carry notes, a location and a Tentative mark, and the connector creates a calendar event (`tako_create_event`, #1125); a LinkedIn profile address is found in any spelling and opens as a safe link (#1120); the connector imports a list of up to 50 people, matched on LinkedIn address then email and never updated (`tako_import_contacts`, #1124); owners narrow what AI connectors may do in Settings, Security, AI connectors, and platform administrators in Admin (#1132, #1135, #1134); a LinkedIn step in campaigns, assisted by default, with a LinkedIn today list and the TAKO browser extension, automated or off for admins who choose it (#1131); several AI assistants connected and each switched on or off in Settings, Integrations (#1138).
- **Later on 20 November**: a video call keeps running in a small floating window when TAKO updates itself or you open another TAKO page, and a guest rejoins the chat at once when the host rejoins within 10 minutes (#1167); My day shows every meeting of the day from the calendar, with a clearer dashboard layout (#1165); My card has a searchable document picker and a full width layout (#1164); meeting reminders also arrive as push notifications on phone and computer (#1161); a contact created through the AI connector with a company name is linked to the company record, as in the app (#1159); AI Enrichment shows the suggested approach as readable text (#1158); a do not contact list, so an unsubscribe holds across every campaign (#1154); job costing phase 2 with supplier commitments, baselines, a decision log and scenarios (#1153).
- **21 November**: add people to a running meeting by name or email, colleagues rung on phone and computer and outside people sent a join link by email (#1180); Telegram groups inside TAKO, linked to a company or deal, with replies from TAKO (#1176); My day rows that open their place, tasks ticked off with Undo, and Private life working end to end with private tasks private everywhere (#1179); Show images loading remote images in the inbox (#1182); the CRM panel on sent mail showing the recipients, adding them in one click and setting the follow up (#1183); expenses with receipts inside ERP and billable expenses on invoices, invoices prepared by rule and sent with one tap, and voice actions for AI assistants, off by default and switched on per workspace (#1184, #1188); feature switches, one central page where an owner switches features off or on per workspace, all on by default (#1186); a power dialer that calls a list one after another with one tap outcomes, where telephony is set up (#1187); offline installation for closed networks, where TAKO hands over its own software and the customer fetches the third party parts from their publishers with a provided script (#1185, #1191); search finding records by their custom field text, owner changes in history showing names and the pipeline report counting each deal once (#1195).
- **23 November**: tasks opening their details first, with the whole description, the sent email or the existing draft and Back to the same task (#1221); a follow up queue that folds the day's follow ups into one entry, with a daily limit per workspace, the best first and no more follow ups after two without a reply (#1212); the calendar and Today list showing only your own tasks (#1202); LinkedIn addresses keeping their case (#1213); a connector note for adding TAKO from an iPad or phone (#1216); expenses included with Invoicing (#1227).
- **24 and 25 November**: repeating tasks, daily, weekly, monthly or yearly (#1248); custom fields of yes or no and multiple choice (#1247), and deal fields limited to chosen pipelines (#1255); further contacts on a deal, each with a role (#1253); pipelines limited to chosen members or teams (#1256); a mail draft on entering a pipeline stage, held for one tap (#1251); invoice rules with staged shares per stage (#1249); import from Bigin, with opt outs to the do not contact list (#1250); an automatic confirmation to a new web form enquiry (#1245); search ignoring special letters, so pawel finds Paweł (#1258); OpenAI, Grok or any OpenAI compatible provider for TAKO's own AI features (#1266); chat with missed calls and Call back (#1268), voice messages, a ringing screen, suggested times and recent calls (#1282), reminders, send later, status from the calendar and optional Seen marks (#1289), translate, a summary of what you missed, any emoji and @channel (#1303), and forward, save for later, record cards, link previews, polls, quiet hours, unsent text and search in voice messages (#1312); TAKO video as the default for meetings, and the guest link already sent staying valid (#1283, #1285); meeting invitations with accept, maybe or decline and add to calendar (#1325); a Sales Navigator address field on contacts (#1304) with duplicate warning, research lists, import template and hint (#1331); customer servers updating in place, with early access features on and a Support FAQ about that server (#1252, #1281, #1274); edit dialogs saving only what changed and refusing a stale write (#1317); one password rule, an owner hand-over question and booking privacy for API keys (#1318); sender addresses that need proof (#1321); one pipeline definition behind every figure and honest failure states (#1319); server refusals read as sentences and an invitation form that keeps and explains (#1316); trial mails, lock screen, trial bar and sample data removal (#1336), and the same 14 day trial for every new workspace (#1320); a page not found screen, a Support page and a faster, better protected website (#1322); imported won and lost deals keeping their close day (#1326); smaller fixes to booking mails, VAT defaults, document language note and the full export (#1320).
- **26 November**: audit fixes for deals, contacts and forms, with duplicate checks, limits on deal values and probability, a reason for a lost deal and a contacts import that reports a bad email instead of failing (#1337); phone layouts, keyboard and screen reader use and calmer tours (#1339); languages, mails and notifications to a colleague given a task (#1340); booking gaps per meeting type, multi line chat, WhatsApp saying when it is not connected and sample documents in a trial (#1342); sign in locking, a question before removing a stage that holds deals, saved keys never sent back and phone numbers surviving export (#1343); no refusal notice at sign in for a read only person (#1344); a purchase keeping the trial workspace and ended trials kept at least 90 days, with no deletion switched on (#1347); every part on sale included in a trial for its 14 days (#1358); unticking Block meetings freeing the time (#1350); a guest's decline from their own calendar, or from the copy in the host's Google calendar, cancelling the booking (#1351, #1353); partner companies and a Partner role on tender deals (#1352); the AI connector deleting records and writing up to 1,000 rows a call, on by default and limited or switched off by the owner, setting every writable field, with the owner's limits as settings (#1356); web forms delivered once, routed by enquiry type with typed fields and consent (#1357); event mail becoming calendar events, timed tasks at their time, same day reminders as push and crowded days collapsing (#1359); the client replying or asking for a call from the deal room (#1361).
- **Later on 26 November**: the app and the website in Arabic, written right to left (#1375, #1409, #1374, #1424, #1426): Arabic is in the app's language menu for every workspace and the choice stays on the device, every `/ar` page of the website renders right to left, and native speakers are still proofreading (the legal pages, careers, status and the changelog highlights stay in English); a microphone check before joining a meeting and clear help when the microphone fails (#1399); a TAKO video meeting link in the invitation from a contact and from a calendar event (#1401); notifications staying on after an automatic sign out, and the iPhone and iPad Home Screen hint (#1415); renaming a file (#1389); adding a section to the end of a document through the AI connector (#1403); ERP offers for a seller that is not VAT registered, English documents for a seller in Great Britain, a currency per quote and products listed by category (#1395); a restore command and a restore drill for self hosted servers (#1405); private chat groups of up to 50 and public channels of up to 500 (#1387).
- **27 November**: TAKO easier to use on an iPad (#1425): the navigation stays visible from 768 pixels, Contacts and Deals show the list beside the open record from 1024 pixels, tap targets are larger on a touch screen and the actions of a chat message open under the tapped message for touch and Apple Pencil; the same layout adapting to iPhone Duo displays (#1423): the chat list beside the conversation where there is room, the layout keeping clear of a fold where the browser or the app reports one, and an open form, chat or running meeting staying as it is when the display changes (not yet tried on a physical device); video meetings joining with the browser's default camera until a person picks one, and forgetting a remembered camera that no longer starts to try the default at once (#1432, #1433); Try the demo on the tako.software sign in page, a throwaway workspace with the sample data of the 14 day trial and no sign up, deleted within 24 hours, sending nothing outside TAKO and limited to at most 25 AI requests (#678, #1458); ERP stock per product and variant on the product record, with on hand, reserved and available, counted by owners, admins and ERP managers, and a product that holds stock archived only once counted out (#1443, #1455).
- **28 November**: the record view in List view on Deals and Contacts with resizable and hideable columns (#1475): the list, the record and its history can each be hidden and resized by dragging the divider or with the arrow keys, the choice is remembered per person and page, a Reset layout control restores the original, the columns sit side by side only when each fits at its minimum width (otherwise the list steps aside and the record takes the full width), and a deal opened from the Kanban board takes the full width (#1474).
- **30 November**: the likely camera failure and steps to fix it before a meeting (#1488, #1493): the check before joining asks the camera once and names the most likely cause, whether the browser blocks it, the computer hides it from the browser, another program holds it, or the camera saved last time is gone, with steps for Windows, a Mac, iPhone and iPad, Android and Chromebook, a Try again button that asks again without reloading, and Join without camera still possible; web form answers (#1491, #1494, #1496): line breaks kept in the Notes panel, one open follow up task per sender and enquiry that is updated with each section posted instead of a new task each time, every post stored as an answer block on the contact (Web form answers on the record, newest first, repeating groups as tables), and on the deal only when the form is bound to that deal or a routing rule created it, a first post from a new person written to the timeline, a form that can be bound to a company or a deal (through the API only, no settings screen yet), and a contact of the same company with the same name and no email address receiving the email address of the post; a file received from outside kept out of share links and deal rooms until a member who may change it chooses Allow sharing, with the release in the file's history (#1489, #1497); send for signature from a file in TAKO, with A file from this deal in the dialog beside Upload a PDF and a file source for the API and the AI connector, and a new request saved as a draft unless it is sent at once (#1490, #1498); events made in the TAKO calendar by someone who has connected Google Calendar written to that person's own Google calendar, with changes and deletes following, no guests added and no mail from Google, and on by default (#1502, #1503).

### November 2026: ERP and Chat on the price list (17 November, issue #888)

Decided on 17 November: Chat is a module of the pricing page (bought 5,000 EUR, hosted 8 EUR per seat a month) and ERP is a selectable module at 2,500 EUR bought (it was 15,000; decided on 17 November, evening: hosted 8 EUR per seat a month, it was 40). `backend/catalogue_core.py`: `SELLABLE` gains `chat`, `SELF_SERVE` is crm, erp, chat, signing, hr, geo, `HAND_SOLD` is empty and `DISPLAY_ONLY` for Chat is gone (`price_list()` keeps its shape: a `chat` row in `bought` and `hosted_seat_per_month`). SKUs `chat_once`, `chat_seat_month`, `chat_seat_year`; maintenance (12 %, minimum 999) applies to Chat like the others. A paid order that names `chat` grants chat and meetings (`entitlements_core.order_grants`); an order of Chat without the CRM, for a workspace that did not already hold it as a licensee, stores `crm` false with the `crm_off_since` marker and records `crm_off_by_order` on the transaction, so a refund puts the CRM back; a workspace that held the CRM keeps everything. Stripe Prices cannot be edited, so `create_tako_stripe_products.py --apply` creates a new Price when the catalogue amount differs and archives the old one, and `_resolve_price_id_by_sku` only hands the checkout a Price at the catalogue amount (a missing one answers 502, nothing is charged). The pricing page lists six modules, the partner page names ERP and Chat with their prices, and all copy carries the four website languages.

- **November 2026: Telegram as a customer channel** A workspace connects its own Telegram bot: an admin creates it with @BotFather and pastes the token into Settings, Email tab, Telegram card. TAKO checks the token, registers the webhook itself and keeps the token encrypted (`telegram_bots`, never returned by any route).

### Earlier entries

Older entries are listed by title only: the detailed feature descriptions are in the Engineering reference above, and entries that described individual customer cases were reduced to their titles.

- October 2026: an HR file id no longer opens the file by mail
- October 2026: meeting notes from a Teams transcript
- October 2026: a call summary comes only from what was said
- October 2026: Signing switched on for one workspace, still off sale
- October 2026: the price list sells only what gives the buyer something
- October 2026: documents signed electronically, from an upload, a quote or an employee file
- October 2026: a rename through the connector no longer empties the campaign
- October 2026: access gaps closed after the team access audit
- September 2026: groundwork for one Contacts list (Leads retire next)
- September 2026: a plain Send Email on the lead record
- September 2026: mail sent from Outlook or the phone counts
- September 2026: the AI knows the records behind a task
- September 2026: a task created from a record is about that record
- September 2026: a touch is a touch, wherever it came from
- September 2026: the FOCUS menu on /tasks changes what is on screen
- September 2026: the products table on a deal fits its column
- September 2026: sent mail reaches the mailbox's real Sent folder, and Work Mode notes show their text
- September 2026: one mail, once, and the token that stayed expired
- September 2026: tag picker suggestions clickable inside dialogs, typed tag survives Apply
- September 2026: every member can add products
- September 2026: Not selling works for cross-workspace members
- September 2026: products on deals
- September 2026: Mark done on the Dashboard focus card works
- September 2026: deleting a message from the Inbox detail pane works again
- September 2026: the first pipeline of a workspace can be saved again
- September 2026: account funnel on the CEO and CRO lenses
- September 2026: executive lenses on the dashboard (CEO, CRO, CFO)
- September 2026: TAKO Partner Share
- September 2026: quotes, invoices, XRechnung and ZUGFeRD, DATEV export
- September 2026: ERP skeleton with numbering, PDF and catalogue
- September 2026: components sold on the pricing page
- September 2026: legacy grant fields retired, customer builds carry the licence map
- September 2026: one licence document for every component
- September 2026: Every task TAKO creates can be accepted, edited or rejected with a reason (#284)
- September 2026: Log Touch schedules the next one, and the Notes-box backlog is readable (#283)
- September 2026: Lead, contact, company and deal rows open in a new tab (#281)
- August 2026: Adding a suggested contact sticks and never duplicates (#278)
- August 2026: Deals, companies and contacts open as pages too (#268, #269, #271)
- August 2026: The lead popup retires, a lead opens as a page (#264)
- August 2026: Personal surfaces show my work, not the whole workspace's (#260)
- August 2026: A lead mints its company the way a contact does (#265)
- August 2026: A company shows the leads that sit at it (#259)
- August 2026: The owner of a record can be changed (#258)
- August 2026: An evaluator can find the demo, use it, and clean it (#257)
- August 2026: A fresh demo finally shows its deals (#256)
- August 2026: The company page shows who works there and what is in play (#255)
- August 2026: Outreach moves the lead by itself (#253)
- August 2026: What the email said, not just that it was sent (#252)
- August 2026: The pricing page answers "but who does the work?" (#251)
- August 2026: Calling a business number, not an anonymous one (#249)
- August 2026: Outbound mail introduces itself with a name (#248)
- August 2026: The website catches up with the product (#246)
- August 2026: An email is the same account in any casing (#245)
- August 2026: A number written correctly is a number that dials (#243)
- August 2026: A touch can be recorded where it happened
- August 2026: An invitation can be taken back
- August 2026: One meeting, created once, mailed once
- August 2026: Answering an invitation ends somewhere
- August 2026: Schedule Meeting lives on the record now
- August 2026: The linked-record picker is searchable, and Send says why it did nothing
- August 2026: The expedition invite can finally be answered
- August 2026: An invitation carries its own Accept and Decline
- August 2026: Every row in the linked-record picker says something
- August 2026: Linking a person to a meeting now offers to invite them
- August 2026: A calendar invite is now actually an invitation
- August 2026: A deal can no longer be pushed out of its tenant (#227)
- August 2026: Pre-#225 lead replies backfilled onto their timelines (#226)
- August 2026: Lead replies reach the lead timeline (#225)
- August 2026: Sent mail reaches the lead timeline (#224)
- August 2026: AI emails on leads are editable, cancelling keeps them, and the From account sticks
- August 2026: Outbound calls become a real bridge (#221)
- August 2026: The dashboard shows development, week over week (#220)
- August 2026: File downloads actually download (#219)
- August 2026: MCP round three, the polish that removes the guesswork
- August 2026: Mail flow fixes for a new user's first week (#215, #216)
- August 2026: A booking that needs approval can no longer go quiet
- August 2026: Closing the five gaps that forced a human back into the loop
- August 2026: A managing workspace can see the workspaces it provisioned
- August 2026: One MCP session can act across every workspace its user belongs to
- August 2026: People inherit their employer's city, the backfill rung that had the data
- August 2026: Geo Selector, a map lens over the CRM with saved expeditions
- August 2026: Create endpoints stop trusting client-supplied ids and tenants
- August 2026: The MCP connector can finally see the day it writes into
- August 2026: Converting a lead keeps its whole history
- August 2026: Suggestion-vs-write, so research never writes what it cannot verify
- August 2026: Agent activity on record timelines
- August 2026: Deterministic AI-spend guards (compai quick wins)
- August 2026: A Drafts folder, so prepared mail is reviewed before it goes out
- August 2026: Attachments, and a way to start an email
- August 2026: Remote MCP connector, so Claude can work directly in TAKO
- August 2026: Sent and Outbox folders, and refused sends stop vanishing
- August 2026: Microsoft connector hardening
- August 2026: Microsoft 365 mailboxes connect again (Entra OAuth / XOAUTH2)
- Late July 2026: Reps get a guided working loop (Work Mode, owner lens, auto follow-ups)
- Late July 2026: The PR gate now runs the frontend suite (#173)
- Late July 2026: Dismissal is one write, everywhere
- Late July 2026: Frontend test drift repaired (PRs #154, #155)
- Late July 2026: Tasks on a deal
- Late July 2026: Tasks that reached no screen
- Late July 2026: App-wide usability sweep (delete gates, honest toasts, full German)
- Late July 2026: Hiring dead ends closed (CV attach, editable jobs)
- Late July 2026: WhatsApp Business channel (Twilio)
- Late July 2026: Org-configurable qualification rubric + structured lead scoring
- Late July 2026: Inbound email subjects decoded (Approve-and-send fix)
- Mid July 2026: Security hardening sweep (audit quick-wins)
- Mid July 2026: Send attachments with candidate outreach + real HR document uploads
- Mid July 2026: Stage-driven candidate messaging: the pipeline answers applicants for you
- Mid July 2026: Message candidates from the hiring board
- Mid July 2026: Hiring funnel polish: full-column drag-and-drop, clickable links on the record, ops scoring
- Mid July 2026: The candidate card becomes an action hub; meeting requests join Approvals
- Mid July 2026: Multi-word search fix + the candidate record grows up
- Mid July 2026: Leads flow into the hiring funnel: quick actions + tag-based auto-sourcing
- Mid July 2026: Multi-pipelines with qualification criteria: deals that advance themselves (with your approval)
- Mid July 2026: Sales-rep readiness: Approvals that flow, honest Private life, in-app guidance, Linear + Nuclino
- Early July 2026: Sovereign frontend serving: VPS-primary with runner-side prerender
- Early July 2026: Founding-partner approve flow
- Early July 2026: German call transcription (Automation-Max 4b)
- Early July 2026: Approvals, daily digest, Maestro, real outbound webhooks (Automation-Max 3b)
- Early July 2026: Research Autopilot: enrichment you can trust, prospects that find you
- Early July 2026: Telephony: the phone number goes live
- Early July 2026: Agent Core: @tako in Team Chat, Berny reborn, personas in Settings
- Early July 2026: Dashboards v2: My Day for every seat, Command for management
- Early July 2026: Inbound Email Autopilot: every email arrives pre-worked
- Early July 2026: Hardening: governed agent AI spend, CRM indexes, startup resilience
- Early July 2026: Tags v2: one tag experience across the whole CRM
- Late June 2026: Tag picker for Leads & Contacts
- Mid June 2026: HR module goes live: hiring funnel, editable org chart, documents & scorecards
- Mid June 2026: Soft-deleted orgs leave the admin list + a flaky-build fix
- Mid June 2026: Admin lists get multi-select + reachable row actions
- Mid June 2026: People picker gets its styles
- Mid June 2026: Buy without an account + Pricing v2
- Mid June 2026: Landing v3: the Dark Cinematic merge
- Mid June 2026: Chat becomes tasks + the Lens links itself
- Mid June 2026: One design language, everywhere + a luxury marketing pass
- Mid June 2026: Projects revamped into a real PM surface
- Mid June 2026: Self-host distribution refit + client downloads page
- Mid June 2026: Booking settings made wipe-proof
- Mid June 2026: Checkout fixes: VAT at checkout, installment plans unblocked
- Mid June 2026: Booking approval queue + mobile nav fix
- Mid June 2026: CI gates, template library, double opt-in (audit follow-ups closed)
- Mid June 2026: UI/UX plan Waves A to D: global search, record pages, bulk edit, saved views, funnel
- Mid June 2026: Data ownership pass: export, import integrity, duplicates, compliance (product audit P0 to P2)
- Mid June 2026: LLM/AI-search visibility for the marketing site
- Early June 2026: custom fields, appointment reminders, operator UX polish
- Late May 2026: Booking v2 Phase 1: named meeting types, caps, idempotency
- Late May 2026: TAKO Mail Phase 1, Today's Focus, contact-company auto-promote
- Mid May 2026: Tasks v2 closing chapter + design consolidation across the app
- Early May 2026: launch hardening (Stripe, /demo, CRM graph, ops workflows, system-mail filter)
- Late April 2026: outbound machine, chat overhaul, AI-native company picker, closed-loop replies
- Earlier April 2026
- Apr 2026: Pre-launch QA highlights
