# Victory Society pages for GoHighLevel

| File | Page | GHL page address (on victoryinsured.com) | Page background |
|---|---|---|---|
| `victory-village-home.html` | Victory Society Sales Page | `victoryinsured.com/victorysociety` | `#0b0907` |
| `victory-village-membership.html` | Membership (plans, add-ons, compare, Strategist Call) | `victoryinsured.com/victorysociety-membership` | `#0b0907` |
| `victory-village-support.html` | Help Center | `victoryinsured.com/victorysociety-support` | `#fbf7f2` |
| `victory-village-assessment.html` | Free Career Assessment (10 questions, email step, Career Lane results) | `victoryinsured.com/victorysociety-assessment` | `#0b0907` |

The sales pages live in GHL on `victoryinsured.com` (so GHL ad tracking works). Members sign in to the portal at `joinvictorysociety.com/login`. The pages link to each other through the four addresses above; if GHL gives a page a different address, search the files for `victoryinsured.com/victorysociety` and update it. Legal pages and the support-ticket and Career Diagnostic placeholders still point to `thevictoryvillage.com`.

`victory-village-home.html` is the whole page in one file: styles, content and a little script.

## Light membership page
The **membership page** used to be light; it now matches the dark sales page. (Old note:) The membership page was light from top to bottom: ivory and white backgrounds, dark text and gold accents, with only the footer dark. In the hero, the menu sits on its own ivory strip and the lounge photo fades into ivory on the left, where the headline is. The light colors live in the `LIGHT SECTIONS` style block near the top of that file; any section with `class="light"` uses them.

The **support** page is now a light help center (see below). The **career assessment** page matches the sales page.

## Add it to GoHighLevel
1. Go to **Sites → Websites (or Funnels) →** your page → **Edit**.
2. Add a new **Section** and set it to **Full Width**. Set its padding and margin to 0 and its background to none. Do the same for its row and column.
3. Drag a **Code / Custom JS/HTML** element into the column.
4. Open the element, click **Open Code Editor**, paste the entire contents of `victory-village-home.html`, then click **Save**.
5. In **Settings → SEO / Page settings**, set the page background to `#0b0907` so no white strip shows at the edges.
6. Preview on desktop and mobile, then publish.

## Hero: The Career Intelligence Map
**Latest header:** "CLAIMS CAREER INTELLIGENCE", the headline "Discover How Your Experience Could Lead to a *Career in Claims.*", the intro, and two buttons: **Discover My Claims Career Path** (goes to `/assessment`) and **Watch How It Works (90s)** (jumps to the Career Match section until a video link is added; search `LINK: "how it works" video`). Gold light ribbons drift behind the headline. Four feature items (Discover Career Paths, Understand Requirements, Get Starter Training, Build Your Plan) sit along the bottom of the hero, and the whole hero fits one screen.

The hero follows the Career Intelligence Map mockup:
- Your desk photo (gold-lit wall, vase, city window, marble desk with the V notebook and coffee) runs full width along the bottom of the hero and fades into the dark wall above it. Swap it at `--backdrop` near the end of the style blocks; a copy is in `images/hero-backdrop.jpg`.
- Fonts: the headline is Cormorant Garamond Italic, weight 400. Navigation and body text are Inter 400–500. Small uppercase labels are Inter 600 with 3px letter spacing.
- Logo lockup: laurel V, VICTORY SOCIETY and "by Victory Institute", with a thin gold divider before the menu.
- Centered header: "THE CAREER INTELLIGENCE MAP" between two gold lines, the italic headline "From Your Experience to Real Opportunities", and the intro line.
- A glowing gold-edged glass panel with four columns: **Your Experience** (clickable; the selected one is gold) → **Transferable Skills** (dark pills with icons) → **Claims Roles** (cream pills with icons) → **Expanded Opportunities** (dark outlined pills).
- Gold lines gather into a glowing junction between columns and fan back out; dotted gold lines run to the expanded opportunities. Small gold dots travel along the lines. Hovering any pill lights up its whole route.
- Under the panel, the **Explore Your Career Path — $47/month** button (payment link) and the fine print.
- The headline stays on one line, and the hero is sized to the screen height so the menu, headline, map and button fill the screen when the page opens, and the icon strip starts just below the bottom edge (checked down to a 1280×720 laptop screen).
- A soft white and blush wash sits over the photo (behind the text and map) to lighten the hero. Adjust it in the `BLUSH LIGHT` style block: raise the numbers like `.30` and `.26` to make it lighter, lower them to make it darker.
- Until someone clicks, the map cycles through all five backgrounds. On phones the columns become rows. The top bar has only the logo, **Log In** and **Join the Society** (the menu links were removed); on phones only Join the Society shows.

To change a background or its roles, edit `WEBS` in the last `<script>` of `victory-village-home.html` (`skills`, `roles`, `grow`). To add a background, add an entry to `WEBS` and its key to `ORDER`.

## Images
Your Career Match photo is **built into the page**, so it shows up as soon as you paste it. You don't need Drive links or sharing settings.
- Compressed copies of your photos are in `images/` if you ever want them in your GHL Media Library. To use a Media Library link instead, find `--match-img` at the bottom of the `<style>` block and replace everything inside `url('...')` with your link.
- **Feature cards:** AI Victory Coach, Job Board and Expert Guidance use close-up crops of your two photos (copies are in `images/card-*.jpg`). The other five cards (Resume Revamp, Live Events, Community Access, Resource Library, Ongoing Support) use built-in gold illustrations. To use your own photo on any card, follow the `IMAGE:` note above the cards in the file.
- Search the file for `IMAGE:` to see where you can add testimonial videos and headshots.

## Glowing buttons
The gold buttons glow gently and a light sweeps across them every few seconds. To tone the glow down, lower the numbers inside `@keyframes vv-glow`. To remove the light sweep, delete the `#vv .btn::after` rule. Visitors whose device is set to reduce motion see a still glow with no animation.

## Offers and links
**Pricing (Dec 2026):** three plans ($47 Toolkit, $97 Pro, $197 Elite) and two add-ons (the $27 Career Diagnostic, and the $197 Strategist Call with Victoria, which needs the diagnostic first and is limited to 10 a month). Only Elite includes the AI applier and auto-add to tracker; on the Toolkit and Pro members add jobs and apply themselves. The plans, add-ons, the three-plan comparison and the Strategist Call steps live on the **membership page**. The public booking calendar was removed so the call cannot be booked without the diagnostic; it is booked in the portal. The home page has a short **Membership** band that sends people there, and the top bar's **Join the Society** button goes there too.

| Offer | Price | Button link |
|---|---|---|
| Victory Toolkit (job-hunting tools only) | $47/month | `https://link.fastpaydirect.com/payment-link/6b0b4e4321a48a3872d2a2ee` (membership page, plus the home page hero and closing buttons) |
| Victory Society Pro (Toolkit + community, workshops, co-working, deeper analysis) | $97/month | `https://link.fastpaydirect.com/payment-link/6b0b4f45906a8b62055da9cb` (membership page) |
| Victory Society Elite (Pro + AI applier + auto-add to tracker) | $197/month | `https://link.fastpaydirect.com/payment-link/6b0b4f91906a8b62055da9cd` (membership page, mockup). The name "Elite" is a placeholder until the plan name is confirmed. |
| Career Diagnostic | $27 one time | **PLACEHOLDER** `https://thevictoryvillage.com/career-diagnostic` until the GHL payment link exists (membership page, mockup, assessment results). Search `Career Diagnostic checkout`. |
| Strategist Call with Victoria | $197 one time, 10 a month, after the diagnostic | No public checkout on purpose: the page explains the steps and sends people to log in, where the portal checks the diagnostic was bought. |
| Career assessment | | `https://victoryinsured.com/victorysociety-assessment` ("Try the Career Assessment" and the hero button on the home page) |

Search each file for `LINK:` to find every button. **Log In** and "Log in to book" go to the Victory Society sign-in, `https://joinvictorysociety.com` (emailed code). Support articles about courses, certificates and password resets still point to the Moodle Student Portal, `https://portal.thevictoryvillage.com`. **Manage Subscription** links and the cancel FAQs tell members to email support@victoryinsured.com to cancel, because subscriptions are paid through GHL, not Moodle. Cancel them in GHL by hand.

## Membership page
Set it up like the others (full-width section, Custom JS/HTML element, page background `#0b0907`). It has: a hero that matches the sales page (desk photo with the blush light, a menu with only Log In and Join Victory Society, the italic headline, and a glowing panel with the three offers), How It Works in three steps, the three plans, a Toolkit-vs-Pro comparison table, the four Strategy Sessions, membership FAQs, and a closing call to action. The FAQ about upgrading says members contact support to switch plans; change it if upgrading works another way.

## Support page (Help Center)
`victory-village-support.html` is a light, airy help center in the cream, burgundy, gold and blush colors. In GHL, set the **page background to `#fbf7f2`** (not the dark color), using the same full-width section and Custom JS/HTML element as the other pages. The older dark support page is saved as `victory-village-support-classic.html` if you ever want it back.

What's on the page:
- **Floating pill menu** with Home, Membership, Student Portal, Contact and a burgundy **Submit ticket** button.
- **"Welcome to our Help Center"** with a search bar over a soft gold and blush gradient. Results show as you type; click one to open the answer. Popular questions sit under the search bar.
- **Six topic cards** (Getting Started, Membership & Billing, Courses & Training, Job Board, Community & Events, Technical Help). Each has an icon tile and "Browse questions →".
- **Article view:** categories on the left (with their own filter box and a "Need more help? Submit ticket" card), the answer on the right with a breadcrumb, "Was this helpful?", and related questions.
- **Contact options:** Submit a Ticket, Live Chat (shows Online Mon–Fri 9 AM–6 PM Eastern, Offline otherwise), and Email (support@victoryinsured.com).
- A burgundy "Still need help?" band and the footer. (There is no booking calendar on the support page; it stays on the membership page.)

**To edit questions:** change the `ARTICLES` list in the last `<script>` (each has a topic, question and answer). Topics live in `TOPICS` just above it.

**Links to set** (search the file for `LINK:`):
- **Submit ticket:** placeholder `https://thevictoryvillage.com/support-ticket`. Point it at a GHL form or survey page.
- **Live Chat** opens the GHL chat widget if it's installed (Sites → Chat Widget); otherwise it falls back to email.

## Career Assessment page
`victory-village-assessment.html` is a 10-question assessment in the same style as the sales hero. Visitors answer one question per screen, enter their name and email, and see their **Career Lane**, the claims roles to target, the skills they bring, where it can lead, and the right offer (the $47 Toolkit for people just starting, the $27 Career Diagnostic (which leads to the $197 Strategist Call) for people with claims experience, a license, or interview trouble).

**Coming from the membership page:** when someone types their job in the "What do you do now?" box and clicks **Find my path**, the assessment opens with their job shown at the top. If it matches one of the question-1 fields (nurse → Nursing or healthcare, bank teller → Banking, and so on), question 1 is answered for them and they start on question 2; a **Change it** link lets them pick again. If it doesn't match, they start at question 1 as usual. Their typed job also shows on the results screen and is sent to GHL as `current_job`. The matching words live in `FIELD_WORDS` in the script.

Every finished assessment is sent to GoHighLevel through an Inbound Webhook. Paste the webhook URL into `var WEBHOOK_URL = '';` near the top of the script. Full GHL steps are in `career-assessment-survey.md` under "Quick setup for the assessment page". The "Try the Career Assessment" button on the sales page links to `/assessment`.
