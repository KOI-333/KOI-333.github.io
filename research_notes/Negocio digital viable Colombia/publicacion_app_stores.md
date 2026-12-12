# Publishing a finance-adjacent mobile app (group savings / payment collection / micro-business tools) from Colombia on Google Play and the App Store, 2026–2027

Research date: 2026-12-12. Scope: a solo founder in Colombia. The app **records** payments and sends reminders. It does **not** hold money, lend, or process payments.
Method note: in this session only WebSearch and developer.apple.com could be reached. support.google.com, android-developers.googleblog.com, supabase.com and expo.dev could not be fetched directly (DNS blocked). Claims about those sites come from search-engine extracts of the official pages, and those extracts are marked as such. Figures from third-party blogs are flagged.

---

## 1. Developer accounts: Google Play and the Apple Developer Program (cost, requirements, timelines)

### Takeaway
Google Play costs US$25 once. A new **personal** Play account must run a closed test with **12+ testers opted in continuously for 14 days** before it can request production access. An **organization** account avoids that test but needs a D-U-N-S number, and verification "can take up to 30 days". Apple costs US$99/yr. An individual enrollment needs no D-U-N-S. An organization (e.g., a Colombian SAS) needs a D-U-N-S in the SAS's exact legal name, plus a company-domain email and a public website. Apple guideline 5.1.1(ix) says apps in "banking and financial services" should be submitted by a legal entity, so a SAS is the safer route for a finance-adjacent app.

### Cited Findings
**Google Play**
- Personal developer accounts created after Nov 13, 2023 "must run a closed test for their app with a minimum of 12 testers who have been opted in continuously for at least 14 days" before applying for production access — [Play Console Help 14151465 (via search extract)](https://support.google.com/googleplay/android-developer/answer/14151465?hl=en)
- The requirement was originally 20 testers and was later reduced to 12 (reported as a Dec 2024 update). The 14 days stayed the same — [Choicely blog](https://www.choicely.com/blog/google-play-12-tester-rule); [Adalo forum](https://forum.adalo.com/t/unable-to-get-testers-for-my-app/65783/2)
- Internal testing and open testing do **not** count toward the 12-tester/14-day rule. Third-party blogs say that dropping below 12 testers can stall the timer (this is not Google's wording) — [Indie Hackers guide](https://www.indiehackers.com/post/google-play-internal-vs-closed-vs-open-testing-guide-ffe63a3057); [ProAndroidDev](https://proandroiddev.com/how-to-get-12-testers-for-google-play-closed-testing-and-actually-pass-6a2ab52a0779); [RevenueCat on the 14-day rule](https://www.revenuecat.com/blog/engineering/google-play-14-day/)
- Several blogs say organization accounts are exempt from the closed-testing requirement. This was not verified against Google's own text — [Choicely](https://www.choicely.com/blog/google-play-12-tester-rule); [Android Authority](https://www.androidauthority.com/google-play-app-testing-requirement-3510580)
- New organization Play Console accounts must provide a D-U-N-S number. Verification "can take up to 30 days, so we encourage you to plan ahead" (2023 announcement) — [Android Developers Blog, Jul 2023](https://android-developers.googleblog.com/2023/07/boosting-trust-and-transparency-in-google-play.html?m=1); [Play Console Help 13634888](https://support.google.com/googleplay/android-developer/answer/13634888?hl=en)
- The legal name and address on the D-U-N-S record must match the Google payments profile. If they don't, the developer has 28 days to fix it or the account and apps are removed. Verification also needs a private email and phone number, organization type and size, and a website — [Google PDF: Verifying your Play Console developer account for organizations](https://play.google.com/console/about/static/pdf/Verifying_your_Play_Console_developer_account_for_organizations.pdf)
- A third-party help article says verification requirements now apply to existing accounts as well as new ones, and that unverified accounts can lose the ability to update apps — [Tapcart help 2026](https://help.tapcart.com/en/articles/13800709-google-play-console-2026-requirements)

**Apple**
- The program costs 99 USD per membership year, shown in local currency at enrollment. Fee waivers exist only for nonprofits, schools and government — [Apple: Enroll](https://developer.apple.com/programs/enroll/); [Apple Account Help: enrollment](https://developer.apple.com/help/account/membership/program-enrollment/)
- Individuals need no D-U-N-S, but Apple verifies their legal identity and requires an Apple Account with two-factor authentication. Companies need a D-U-N-S "registered to their legal entity". DBAs, trade names and branches are not accepted. The enrolling person must have legal authority to bind the company. A work email on the company domain and a public, functional website are required — [Apple D-U-N-S support](https://developer.apple.com/support/D-U-N-S/); [Apple identity verification](https://developer.apple.com/help/account/membership/identity-verification/)
- Timeline: allow up to 5 business days to receive a new D-U-N-S from D&B, then up to 2 business days for Apple to receive it. Forum posts describe organization enrollments stuck for weeks or declined after document requests (anecdotal) — [Apple D-U-N-S support](https://developer.apple.com/support/D-U-N-S/); [Apple forum thread 839063](https://developer.apple.com/forums/thread/839063); [thread 840067](https://developer.apple.com/forums/thread/840067)
- Guideline 5.1.1(ix): "Apps that provide services in highly regulated fields (such as banking and financial services, …) or that require sensitive user information should be submitted by a legal entity that provides the services, and not by an individual developer." — [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
- Guideline 3.2.1(viii): "Apps used for financial trading, investing, or money management should be submitted by the financial institution performing such services and must have necessary licensing…" — [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)

### Inferences
- **Recommended path:** set up a Colombian SAS, then get a free D-U-N-S (Apple has a lookup and request tool), a company domain, an email on that domain, and a landing page. Then enroll in both stores as an **organization**. This (a) removes the 12-tester/14-day hurdle on Play (per blogs), (b) protects against Apple 5.1.1(ix) rejections for "financial" apps submitted by individuals, and (c) puts the company name, not the founder's personal name, on the store listing. Budget about 2–6 weeks for D-U-N-S plus both verifications.
- If the founder starts as an individual on Play for speed, recruit 12–20 testers (e.g., real natillera organizers) on a closed track at least 3 weeks before the planned launch.
- An app that only *records* contributions is arguably not "money management by a financial institution" (3.2.1(viii)). Still, reviewers decide case by case, and an individual account increases the risk.

### Gaps
- Could not fetch Google's own text confirming that organization accounts are exempt from the 12-tester rule (support.google.com blocked).
- No data found on the timeline for D-U-N-S issuance specifically in Colombia (D&B Colombia/Informa).
- Did not research Android's new "developer verification" program for sideloaded apps, announced in 2025. It matters only if distributing outside Play.

---

## 2. Store policies for finance-adjacent apps (Google Financial Services, data safety, Apple 3.x / 5.1.1)

### Takeaway
Under both stores' policies, a ledger/reminder app that never touches funds is low risk, **as long as** (a) it does not present itself as offering loans, deposits, investments or payments, (b) it requests no sensitive permissions (contacts, SMS, photos), and (c) it completes the declarations correctly: Google's Financial features declaration and Data safety form, and Apple's privacy policy, account deletion and privacy labels. Google's personal-loan rules (Finance category, no repayment ≤60 days, licence proof in listed countries, no contacts/photos access) apply only if the app offers or facilitates loans. Natilleras that lend to members ("préstamos a socios") are the main trap.

### Cited Findings
**Google Play**
- Apps that provide personal loans, including lead generators and apps that connect consumers with third-party lenders, must set App Category = Finance. Loans due in full within 60 days are prohibited. Google may require documents linking the developer account to licences — [Play Console Help: Financial Services 9876821 (via search extract)](https://support.google.com/googleplay/android-developer/answer/9876821?hl=en)
- Personal-loan apps targeting the countries listed in the policy must upload proof of a valid licence from the relevant authority via the **Financial features declaration** in Play Console. Country-specific rules exist for India (RBI), Thailand, Nigeria, Kenya and others. **Colombia was not found named** in the extracts retrieved — [Play Console Help: Financial features declaration 13849271](https://support.google.com/googleplay/android-developer/answer/13849271?hl=en); [credolab summary](https://www.credolab.com/policies/google-play-personal-loans-policy)
- Lending apps are prohibited from accessing sensitive data such as contacts or photos — [Financial Services policy via search extract](https://support.google.com/googleplay/android-developer/answer/9876821?hl=en&visit_id=638771034515960612-1496587464&rd=1); [iubenda overview](https://www.iubenda.com/en/blog/an-overview-of-google-plays-requirements-and-restrictions-for-app-submission/)
- Colombian context: predatory "gota a gota" style spyware loan apps (e.g., Joy Crédito) kept reappearing on Play in 2024 despite bans. This explains why reviewers scrutinize finance-labelled apps aimed at Colombia — [Rest of World, 2024](https://restofworld.org/2024/google-play-store-scam-loan-apps/)
- In Colombia, licensed lenders are supervised by the Superintendencia Financiera (SFC). Many non-bank lending apps operate as commercial companies under the SIC rather than the SFC — [finmercado.co 2026](https://www.finmercado.co/blogs/prestamos-legales-en-colombia); [Wikipedia: SFC](https://en.wikipedia.org/wiki/Superintendencia_Financiera_de_Colombia)

**Apple**
- 3.2.2(ix): personal-loan apps must disclose all loan terms, including maximum APR and due date. Maximum APR is 36% including fees, and loans may not require repayment in full in 60 days or less — [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
- 3.2.2(iv): collecting funds for charities or fundraisers in-app is not allowed unless the developer is an approved nonprofit — [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
- 5.1.1(i): a privacy policy link is required both in App Store Connect and inside the app. It must describe the data collected, its uses, retention and deletion, and how to revoke consent — [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
- 5.1.1(v): if the app supports account creation, it must offer **account deletion within the app**. Do not require login unless the app has significant account-based features — [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
- 5.1.1(ii)/(iii): consent is required even for "anonymous" data, and collection must be minimized. Use pickers or share sheets rather than full Contacts access — [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)

### Inferences
- **Likely rejection triggers for a natillera/collections app:** (1) features or copy implying that the app holds or moves money ("ahorra en la app", "recibe tu dinero") → treated as money management or payments, and Apple 3.2.1(viii)/5.1.1(ix) then requires a licensed institution as the submitter; (2) a "préstamos a socios" module with interest, which brings the app under both stores' personal-loan rules (Play: Finance category and possibly licence proof; Apple: 36% APR and >60 days) — natillera loans are often short-term at 2–5% monthly, which breaks both limits; (3) bulk access to contacts or SMS for inviting members or reading bank SMS (a high-risk signal on Play for finance apps); (4) no in-app account deletion; (5) a thin WebView wrapper (see section 4).
- **Mitigation:** describe the app as "registro y recordatorios" (bookkeeping and reminders). Add an explicit in-app disclaimer that the app does not custody or move funds. In Play's Financial features declaration, select the option for no financial features or "other", per the declaration's options. Choose the "Finance" or "Productivity/Business" category deliberately. Fill out Data safety honestly: phone number, name, and financial info such as "user payment history / other financial info" if amounts are stored. If loan tracking is added, make it purely a record ("registro de préstamos entre socios") with no APR calculation or offer flow, and test it with reviewers early.
- For Colombia's own data law (Ley 1581 de 2012, habeas data), a privacy policy written in Spanish is needed anyway. This is outside this note's scope.

### Gaps
- Could not confirm whether Colombia is in Google's list of countries requiring personal-loan licence proof (support.google.com blocked; search extracts silent). Check the "Personal loans → country-specific requirements" section of answer/9876821 directly.
- Did not retrieve the exact answer options of the Financial features declaration form.

---

## 3. Monetization: IAP / Play Billing commissions, billing outside the stores, and the 2024–2026 rulings

### Takeaway
Both stores require their own billing for digital functionality unlocked **inside** the app, and that includes B2B SaaS subscriptions. Google says business and consumer apps are treated the same. Apple's 3.1.3(c) "Enterprise" exception covers only sales made directly to organizations for their employees or students. "Consumer, single user, or family sales must use in-app purchase", and a micro-business owner buying for themselves is effectively a single user. The US anti-steering relief (Apple since April 2025; Google programs since Dec 2025) and Google's June 2026 fee restructure cover the **US, UK and EEA first**. For Colombia, IAP rules apply as before: Apple 15% under the Small Business Program, Google 15% for subscriptions and the first $1M under its legacy model. Google says other markets follow "by 2027" (unconfirmed).

### Cited Findings
- Apple 3.1.1: unlocking features or functionality (including subscriptions) requires in-app purchase. Outside the US storefront, apps "may not include buttons, external links, or other calls to action that direct customers to purchasing mechanisms other than in-app purchase" — [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
- Apple 3.1.3 exceptions (quoted): (a) Reader apps (magazines, books, audio, music, video only); (b) Multiplatform — content bought elsewhere may be accessed "provided those items are also available as in-app purchases"; (c) Enterprise — "only sold directly by you to organizations or groups for their employees or students… Consumer, single user, or family sales must use in-app purchase"; (d) one-to-one real-time person-to-person services; (e) physical goods/services consumed outside the app **must not** use IAP; (f) free companion apps only for VoIP, cloud storage, email and web hosting — [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)
- Apple Small Business Program: 15% commission for developers with under US$1M in prior-year proceeds (vs 30%) — [Apple Small Business Program](https://developer.apple.com/app-store/small-business-program/); [RevenueCat explainer](https://www.revenuecat.com/blog/engineering/small-business-program)
- US: since the April 30, 2025 contempt order in Epic v. Apple, Apple cannot charge commission on purchases made through approved external links in the **US storefront**. In Aug 2026 Apple proposed 15% / 10% / 5% (Small Business Program) link commissions, which are pending in district court. Apple asked the Supreme Court to vacate the order, with argument reportedly set for Jan 11, 2027 — [RevenueCat on the anti-steering ruling](https://www.revenuecat.com/blog/growth/apple-anti-steering-ruling-monetization-strategy); [AppleInsider Aug 2026](https://appleinsider.com/articles/26/08/13/apples-latest-commission-rates-for-external-app-store-purchases-havent-satisfied-epic); [TechTimes Nov 2026](https://www.techtimes.com/articles/330796/20261116/apple-supreme-court-contempt-epic-says-27-link-fee-defied-order-solicitor-general-disagrees.htm); [Oyez docket](https://www.oyez.org/cases/2026/25-1311)
- Google Payments policy: Play-distributed apps that accept payment for in-app features or services "must use Google Play's billing system". "Business or consumer apps… are all treated the same." Exceptions: physical goods/services, peer-to-peer payments, and digital goods consumable **only** outside the app. Developers may communicate other options outside the app (e.g., email) but may not steer in-app unless the policy permits — [Google Play Payments policy](https://play.google.com/about/monetization-ads/payments); [Play Console Help 10281818](https://support.google.com/googleplay/android-developer/answer/10281818?hl=en); [Play Console Help 9858738](https://support.google.com/googleplay/android-developer/answer/9858738?hl=en)
- Google 2026 restructure (announced June 2026): the commission is split into a service fee (from 10% on the first US$1M of annual earnings, regardless of billing method) plus a 5% Google Play Billing fee. This starts June 30, 2026 in the **US, EEA and UK**, and the rest of the world is reported to follow "by 2027". Secondary sources conflict on the details — [Android Developers Blog, Jun 2026](https://android-developers.googleblog.com/2026/06/play-expanded-billing.html); [9to5Google](https://9to5google.com/2026/06/24/google-play-store-external-billing-june-30/); [Android Headlines](https://www.androidheadlines.com/2026/06/google-play-store-external-billing-fee-changes.html); [FoxData (secondary)](https://foxdata.com/en/blogs/google-play-store-opens-external-billing-fees-drop-to-10-starting-june-30-2026/)
- US Epic v. Google remedies: Google opened alternative billing and external content links in the US in Dec 2025. A service fee on those US purchases has applied since Oct 1, 2026 — [RefundHalt](https://refundhalt.com/blog/google-play-us-alternative-billing-refunds); [Strataigize](https://www.strataigize.com/insights/google-play-external-payments-fee-changes-2026/)

### Inferences
- **For a Colombian solo SaaS in 2026–27:** (1) If the app sells premium tiers in-app, use IAP/Play Billing at about 15%, preferably through RevenueCat, which is free under roughly US$2.5k MTR (pricing not verified here). (2) A common, lower-commission pattern is the **"no purchase inside the app" model**: sell plans on the web (Wompi/Mercado Pago/PSE, which also handle Colombian tax invoicing), and keep the app free with login only, with no price mentions or links. Apple formally allows this only under 3.1.3(a)/(b)/(c)/(f). Many B2B SaaS apps do it in practice, but it is a **rejection risk** under 3.1.1 when the users are micro-business owners (single users). The safer hybrid is to offer IAP in the app at a higher price and a cheaper plan on the web, with no in-app steering. That is explicitly allowed by 3.1.3(b) and Google's policy. (3) If users pay the *organizer* for natillera contributions, those are real-world money flows between people, not digital goods. The app should not process them, and they fall outside IAP anyway (Apple 3.1.3(e); Google peer-to-peer/physical exception).
- US-storefront link relief does not help a Colombia-focused app. Google's lower fees and external links may reach LatAm in 2027, so watch for an announcement.

### Gaps
- Could not confirm the official date and fees for Google's rest-of-world rollout, or whether Colombia is in the first wave (android-developers blog blocked; only secondary sources).
- No Colombia-specific court or regulator ruling (SIC) on app-store anti-steering was found.

---

## 4. Recommended stack for a solo founder working with AI (Expo/React Native vs Flutter vs PWA/TWA; Supabase; OTP; push; WhatsApp)

### Takeaway
**Expo (React Native) + Supabase** is the pragmatic default. It uses TypeScript, which AI assistants handle well, one codebase gives iOS, Android and web, EAS Build/Submit is free for up to 15 iOS + 15 Android builds a month, and there are OTA updates. Flutter is equally viable for store approval but less convenient for web and code sharing. A PWA wrapped as a TWA works on Play but is risky on Apple (thin-wrapper rejections under 4.2). For login, **avoid SMS OTP through Twilio** (about US$0.059 per SMS to Colombia). Use WhatsApp authentication templates (about US$0.0008–0.0009) or email magic links. Send reminders by FCM/APNs push (via Expo Push) first, with WhatsApp utility templates (about US$0.0009 each) as the paid channel.

### Cited Findings
- **Expo/EAS pricing:** Free $0 = up to 15 Android + 15 iOS low-priority builds a month. Starter $19/mo + usage (includes $45 credit). Production $199/mo + usage (includes $225 credit). Builds that fail on Expo's side don't count against the quota (since May 2024) — [Expo pricing](https://expo.dev/pricing); [Expo billing plans docs](https://docs.expo.dev/billing/plans/); [Expo changelog May 2024](https://expo.dev/changelog/2024-05-02-fast-failed-builds-exclusion). Unverified tracker: Free-plan build concurrency rose from 1 to 5 in Oct 2026 — [pricingsaas](https://pricingsaas.com/companies/expo/diffs/2026W43)
- Expo is the framework the React Native team recommends, so the real comparison is "Flutter vs React Native via Expo". Blogs favour RN+Expo for solo developers with React/TypeScript skills and for OTA updates. Flutter Web produces large bundles with weaker SEO — [The New Stack](https://thenewstack.io/expo-vs-flutter-how-to-choose-the-right-mobile-framework/); [MobiLoud](https://www.mobiloud.com/blog/flutter-vs-expo); [pkgpulse 2026](https://www.pkgpulse.com/guides/react-native-vs-flutter-vs-expo-2026)
- **Supabase:** Pro from $25/mo (first project, $10 compute credit covering a Micro instance, 100K MAU). Free: 500 MB DB, 50K MAU (per third-party sources), 2 active projects, **paused after 7 days of inactivity** — [Supabase pricing](https://supabase.com/pricing); [Supabase billing docs](https://supabase.com/docs/guides/platform/billing-on-supabase); [activepieces 2026](https://www.activepieces.com/blog/supabase-pricing-free-tier-limits-pro-costs-egress); [Schematic 2026](https://schematichq.com/blog/supabase-pricing)
- **Supabase phone auth:** uses your own SMS provider (Twilio, MessageBird, Vonage, Textlocal), billed by that provider. The default is one OTP request per 60 s, and test numbers with fixed codes are available for development — [Supabase phone login docs](https://supabase.com/docs/guides/auth/phone-login); [Supabase + Twilio](https://supabase.com/docs/guides/auth/phone-login/twilio)
- **Twilio SMS to Colombia:** about US$0.0592 per outbound segment (a Twilio-resold rate updated Nov 2026). A third-party site gives US$0.0525 base — [Twilio SMS pricing CO](https://www.twilio.com/en-us/sms/pricing/co); [Close telephony pricing CO](https://close.com/telephony-pricing/colombia); [sent.dm](https://sent.dm/en/resources/sms-pricing/colombia-sms-pricing)
- **WhatsApp Business Platform:** per-message pricing since July 1, 2025, by category and market, with volume tiers for utility and authentication. Colombia rates for utility and authentication were *increased* in a Meta changelog. Utility templates inside the 24-h customer service window were free from Jul 2025 to Sep 2026, and resellers report they are billable again from Oct 1, 2026 — [Meta pricing docs](https://developers.facebook.com/documentation/business-messaging/whatsapp/pricing); [WATI](https://support.wati.io/en/articles/11561662-message-based-pricing-all-you-need-to-know); [Zoho community](https://help.zoho.com/portal/es/community/topic/whatsapp-pricing-changes-pay-per-message-starting-july-1-2025)
- Colombia WhatsApp rates (resellers, verify with Meta): marketing US$0.0144, utility US$0.0009 (Jan 2026). Utility/authentication from US$0.0008 (Apr 2026). COP 2.9455 per utility message, down to COP 2.3564 at top volume tier (Oct 2026) — [ManyChat](https://help.manychat.com/hc/en-us/articles/14281380243740); [Zernio](https://zernio.com/blog/whatsapp-business-api-pricing); [Invent CO](https://www.useinvent.com/whatsapp-pricing/colombia)
- Apple 4.2 (Minimum Functionality) is in the same guidelines document. Apps that are little more than a repackaged website risk rejection — [App Review Guidelines](https://developer.apple.com/app-store/review/guidelines/#minimum-functionality)

### Inferences
- **Recommended stack:** Expo SDK (managed workflow, expo-router, TypeScript) + Supabase (Postgres + RLS, Auth, Edge Functions, pg_cron for scheduled reminders) + Expo Push Service (wraps FCM/APNs, free) + WhatsApp Cloud API called from a Supabase Edge Function for templated reminders ("Recordatorio: tu cuota de natillera de $50.000 vence el 15") + RevenueCat if IAP is used + Sentry free tier. The same codebase gives a web dashboard via Expo web for organizers.
- **Auth:** WhatsApp is near-universal in Colombia. Supabase supports WhatsApp OTP through Twilio Verify/MessageBird channels (not verified in this session), or a custom Send-SMS hook that calls the WhatsApp authentication template directly. At about US$0.001 vs about US$0.06 per SMS, this is roughly 60x cheaper. Keep email OTP or Google/Apple sign-in as fallbacks. If any third-party social login is offered on iOS, Apple 4.8 requires an equivalent privacy-focused option like Sign in with Apple (not fetched this session).
- **PWA/TWA:** acceptable as an *additional* channel on Android (Bubblewrap TWA on Play), but for iOS a native Expo build avoids 4.2 risk and gives reliable push.

### Gaps
- Could not verify Firebase Cloud Messaging and Expo Push pricing in this session. Both are widely documented as free, but no source was retrieved.
- Did not confirm the current official Meta Colombia rate card (Meta pages only via search extracts).
- No TWA-specific App Store rejection data retrieved.

---

## 5. Estimated monthly cost to run an MVP with up to ~5,000 users

### Takeaway
About **US$40–75/month** if WhatsApp handles OTP and reminders, or about **US$150–200/month** if SMS OTP is used. Fixed one-time costs: Google US$25 and Apple US$99/yr. A SAS and D-U-N-S add Colombian incorporation costs (not researched here).

### Cited Findings (unit prices; see sections above for sources)
- Apple US$99/yr ≈ US$8.25/mo — [Apple enroll](https://developer.apple.com/programs/enroll/)
- Google Play US$25 one-time — [Play Console Help 14151465 via search](https://support.google.com/googleplay/android-developer/answer/14151465?hl=en) (the fee is documented in the Play Console signup flow; not directly fetched)
- Supabase Pro US$25/mo (100K MAU, Micro compute covered) — [Supabase pricing](https://supabase.com/pricing)
- Expo EAS Free US$0 (15+15 builds a month) or Starter US$19/mo — [Expo pricing](https://expo.dev/pricing)
- Twilio SMS to Colombia ≈ US$0.0592/msg — [Twilio CO](https://www.twilio.com/en-us/sms/pricing/co)
- WhatsApp utility/authentication in Colombia ≈ US$0.0008–0.0009/msg — [Zernio](https://zernio.com/blog/whatsapp-business-api-pricing); [ManyChat](https://help.manychat.com/hc/en-us/articles/14281380243740)

### Inferences (calculation, assumptions stated)
Assumptions: 5,000 registered users; about 1,500 logins needing OTP per month (new sign-ups plus device changes); each user gets about 4 reminders a month, half by free push and half by WhatsApp, giving about 10,000 WhatsApp utility messages.

| Item | Lean (WhatsApp OTP) | SMS OTP variant |
|---|---|---|
| Supabase Pro | $25 | $25 |
| Expo EAS (Free → Starter when shipping often) | $0–19 | $0–19 |
| Apple program (prorated) | $8 | $8 |
| OTP: 1,500 × $0.0009 WA / × $0.0592 SMS | ~$1.4 | ~$89 |
| WhatsApp reminders: 10,000 × $0.0009 | ~$9 | ~$9 |
| Push (Expo/FCM/APNs) | $0 (unverified) | $0 |
| Domain + email (Google Workspace/Zoho), Sentry free | ~$2–8 | ~$2–8 |
| **Total / month** | **≈ $45–70** | **≈ $135–160** |
| + store commission on revenue if IAP is used | 15% (Apple SBP / Google subs) | 15% |

- Moving reminders entirely to WhatsApp (about 20k messages) adds about US$9. Marketing templates at about US$0.0144 each are about 16x the price of utility templates, so reminders should be approved as *utility* templates.
- The Supabase Free tier ($0) is possible only for development. Its 7-day inactivity pause makes it unsuitable for production.

### Gaps
- Colombian costs (SAS constitution, DIAN electronic invoicing, IVA on digital services, and Colombian withholding on Apple/Google payouts) were not researched in this assignment.
- WhatsApp Business account setup costs via a BSP (if one is used instead of Meta Cloud API directly) are not included.
