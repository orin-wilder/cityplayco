# City Play Co.

Static site for City Play Co. The home page features the next St. Pete Detective Club case (date not announced yet) and links to the Johnny Prime Halloween promo page at `/johnny_halloween/`.

## Preview

From the parent workspace: `python -m http.server 8000 --directory cityplayco`, then open http://localhost:8000. Use HTTP rather than file URLs so the YouTube embed receives a referrer.

## Sign-up (updated Oct 27, 2026)

Following @cityplayco on Instagram is the main call to action (header, hero, closing, mobile bar). The MailerLite form stays in the hero as the email option ("Email me the date").

## Custom games, contact and card (added Nov 24, 2026)

For the 1 Million Cups talk (Dec 2, 2026) the home page now pitches custom games for teams alongside the public game: a "For teams" strip and header link, and a `#teams` section after the hero (walkable mystery vs. social hunt at your venue; "up to 100 players, best for 20 to 60"). The Johnny Prime block is reframed as a played custom game.

- `/contact/` is a two-step intake (Dec 4, 2026). Step 1 is the Netlify Form `contact-start` (name, email, optional phone), sent by fetch so the lead is saved before step 2 shows. Step 2 is the Netlify Form `contact-details` (occasion, date, group, headcount, where, venue, activity time, format, feel, message), carrying the same name and email; checkbox picks are joined into one value. Both post to `/` by fetch and fall back to `/contact/thanks/` without JavaScript. No pricing on the page. **Email delivery to ryanmstock@gmail.com is set in the Netlify dashboard**, not in code: Site configuration → Forms → Form notifications → Add notification → Email notification, once for `contact-start` and once for `contact-details`. Netlify only detects the forms after a deploy with form detection enabled. The old `contact` form gets no new entries.
- Home page links to `/contact/` from the header (also on phones), the top banner, the #teams button, the closing section, the footer and the sticky phone bar ("Plan a custom game").
- `/card/` is the virtual business card (noindex), modeled on communityplaytools.com/card. The contact file is `assets/ryan-stock-cityplayco.vcf`; `_headers` serves it as text/vcard.
- `/card/` and `/contact/` share `assets/pages.css`; the home page keeps its inline styles. New links don't call `track()`, because the analytics table only accepts the existing placement values.

## Johnny Prime promo page

`johnny_halloween/index.html` celebrates The Banishment of Johnny Prime, City Play Co.'s Halloween party game (Oct 31, 2026, 6:30 PM to midnight, finale 11:11 PM, at the Home of Get Psyched, address by Instagram DM). It deliberately has no link or scannable QR code to the game itself (the poster screenshot is blurred). Screenshots are from test data and show no task prompts, answers, hints or recipe choices. Updated Nov 2026 to post-event copy. It embeds the final title intro (`QbWGjuFs0nE`), mini episode (`8pgK5O2B6Wk`) and credits (`Yq_zAhk7ils`). It also embeds the event highlight reel (`U851Ah8EasM`) in the "Built by" section. Since Nov 9, 2026 it doubles as a sales case study for custom games (corporate events first, then bespoke private parties): a plain-language summary and byline in the hero, a "Bring it to your team" section (#bring), an FAQ (#faq), and a JSON-LD @graph (Organization, Person, WebPage, Event, Service, 3 VideoObjects, FAQPage). The FAQ JSON-LD must match the visible FAQ text; edit both together. VideoObjects carry uploadDate (all Nov 9, 2026) and duration from YouTube Studio; the mini episode embed is the full cut (2:52), not the 2:30 party cut. Player counts from the night are kept private on purpose; public sizing is "up to 100 players, best for 20 to 60". When content changes, bump the visible "Updated" date, WebPage dateModified and the sitemap lastmod. The page sends no analytics: the analytics table only accepts the home page's event and placement values, so tracking it would need a migration in the case app's Supabase project.

## Detective Club page

`detective_club/index.html` is the showcase page for St. Pete Detective Club, built Nov 18, 2026 on the same structure as the Johnny Prime page (brand bar, hero with case card, videos, how it plays, what we built, stats, private cases, FAQ, closing) in the home page's detective palette and fonts. It deliberately names no Case 001 stops, clues, answers, characters or culprit. It embeds the Case 001 teaser (`GwQiVM1tk6U`) and the first-game Instagram reel. The map image is cropped from the private-event flier. The FAQ JSON-LD must match the visible FAQ text; edit both together. No ticket price or next-case date is shown until those are set. Linked from the home page hero, the "Walkable mystery" card in #teams and the footer. Private-case buttons go to `/contact/`.

## Waitlist (email)

The single MailerLite form sits in the hero. All waitlist links lead to it. Instagram appears beneath signup, in the success message, and in the footer. The mobile sticky button hides while signup is visible.

MailerLite account `2516137`, form `193256915046761884`, embed `43858234`. The success callback means form acceptance, not completed double opt-in. Verify double opt-in in MailerLite and complete a real signup/confirmation test with an authorized test address before publishing. No account settings were modified.

## Analytics

Project: [cityplayco-case001-prod](https://supabase.com/dashboard/project/fqgnfjmhxwtvxzvfjqhh).

Open **Table Editor → cityplayco_site_events**. The browser has insert-only access; use the signed-in dashboard for reports. Local previews do not send production analytics.

| Event | Meaning |
| --- | --- |
| `cityplayco_page_view` | Page load, including reloads |
| `cityplayco_mailing_list_cta_click` | Jump-to-signup click |
| `cityplayco_mailing_list_intent` | Form submission attempt |
| `cityplayco_mailing_list_success` | MailerLite success callback, not email confirmation |
| `cityplayco_instagram_click` | Outbound click, not a verified follow |

The placement column distinguishes header, hero, closing, mobile, footer, and signup_success. Records include a temporary per-tab session identifier, allowlisted UTM parameters, and referrer origin. No email address is sent to analytics. Tracking failures warn in the browser console without interrupting signup.

In **SQL Editor**, run:

```sql
select event, placement, count(*) as events,
       count(distinct session_id) as browser_sessions
from public.cityplayco_site_events
where created_at >= now() - interval '30 days'
group by event, placement
order by event, placement;
```

Sessions are not unique people. Direct form submissions need not include a CTA click. Confirmed subscriptions in MailerLite are the primary outcome.

Migration: `../cityplayco_case001/webapp/supabase/migrations/202609100001_cityplayco_site_analytics.sql`, applied September 10, 2026. No gameplay tables changed. Historical records are in `cityplayco_legacy_events`; see MIGRATION-NOTES.md.

## Publishing

Website edits remain local. Before deployment, verify MailerLite double opt-in, the teaser, social preview, and mobile signup. After deployment, verify page views and CTA clicks in the new table. The live page keeps its old configuration until deployed.

The old event-terms page is retained but unlinked from the homepage and privacy page. Replace its July details before linking it again when registration opens.

City Play Co. is a brand of Community Play Tools, LLC.
