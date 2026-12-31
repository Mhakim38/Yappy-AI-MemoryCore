# 🌙 Current Session — Yappy RAM
*Session memory with 500-line limit. Resets per session, keeps recap for continuity.*

## Session Memory Limit
- **Maximum**: 500 lines, PLUS no single entry over ~500-800 characters — see `compaction/compaction-policy.md`
- **Reset Behavior**: RAM-style reset — preserve Session Recap only, clear working details
- **On reset**: Rebuild from `main/session-format.md` template
- **Format Reference**: `main/session-format.md`

---

### Dec 31, 2026 (11:20–11:35 MYT) — PT · TBR: brand pass live (favicon, footer logo, socials, navy console, brand guidelines)
- **Asked:** favicon, footer logo fix, social links from Drive, admin colours + brand guideline (IDUSP `/design` precedent), Project Hub update, Opus 5.6 storefront audit. Hakim answered TBR Operations admin creds first (`admin@tbr.local` temp admin, from Pi `~/tbr-admin-credentials.txt`, login verified 302→200).
- **Drive read:** `Text Information/All social media link.txt` (30 Dec) — TikTok @thebestrobotics · YouTube @thebestroboticsenterprise8572 · Instagram @the_best_robotics · Facebook The Best Robotics. `Credentials` file (modified 31/12 10:41) NOT opened.
- **TBR repo commit `ec9c38c` (pushed):** favicon set (ico 16/32/48 + 16/32 png + apple 180 + 192/512 app icons, cream tile with colour logo) linked in storefront, admin, login; footer now official colour logo on cream plate (62px/48px) — old knockout flattened tagline; socials from `config/shop.php` with icons + Organization JSON-LD; admin re-skinned to logo palette (Rail Navy #101E52, TBR Navy #253E90, Bright #3A76D4, cream paper) + login logo; rail footer contrast fixed; `tbr-stat--brand`; emails recoloured; **Admin → Brand** page `/admin/brand`; `docs/TBR-Brand-Guidelines.html` (single-file, embedded WebP).
- **Deployed prod + staging** (release sha256 `093f66f2…`, backups `/var/www/tbr-prev-20261231`, `/var/www/tbr-staging-prev-20261231`, services restarted, `tbr:preflight` staging pass). Live verified: favicon 200, footer socials 4, admin login→dashboard 200, /admin/brand 0 console errors, 390px overflow 0; local 38 tests / 220 assertions green.
- **Project Hub commit `f5eac74` (pushed) + deployed:** 0.9.0 update, info rows (social media, favicon, brand guidelines), brand-guidelines document, checklist notes for biz-social + brand-favicon; hub backup `~/tbr-backups/hub-tbr-20261231-before-brand.json`.
- **Open:** Opus 5.6 storefront visual audit — **ON HOLD per Hakim (11:33 MYT)** while Claude's 5-hour limit is hit; screenshots (home desktop/mobile, shop, product, tutorials, cart) + audit prompt staged in `/tmp/tbr-audit/`, run when he says go (omp anthropic/opencode-zen 401 as well). TBR blockers unchanged (FIUU keys, SMTP, real admin, catalogue/photos, policies, SSM renewal 25/01/2027).

### Dec 30, 2026 (00:10 MYT): PT · long build day, office closed
Miyamura asked to save and close the office after Dec 28-30 work (TBR, Project Hub, ONDW). Status and open items: `secret_information/projects/ondw/session-handoff-2026-12-30.md`. Warm goodnight; Santai Kuppi SSM reminder still open.

### Dec 28, 2026 (20:15 MYT) — PT · TBR: UAT checklist published; remaining launch blockers
- **UAT artifact created + live:** TBR `docs/TBR-UAT-Checklist.html` (commit `2dfc17a`, pushed) and Project Hub `docs/tbr/TBR-UAT-Checklist.html` + documents entry (commit `cdc2b46`, pushed). 44 checks: 29 verified, 15 pending TBR; filters, saved progress, print/PDF, mobile 0 overflow.
- **Extra checks:** Staging Admin → Settings save on MySQL returned 302, wrote 8 encrypted rows, 0 plaintext dummy secrets; live mobile product→cart→checkout overflow 0; live `/tbr/` + `/tbr/projects/` 200; ProjectHub API documents has 4 generated docs incl. uat-checklist.
- **Still blocked on TBR/Hakim (cannot fabricate):** FIUU real Merchant ID/Verify/Secret keys (enter in Admin → Settings; no keys in Drive), SMTP credentials + test email, real admin email/password, final catalogue/photos + tutorial list/links, policies (refund/shipping/privacy/PDPA/T&C), agreement sign-off, SSM renewal due 25/01/2027, sample/test order cleanup decision, domain/hosting + EasyParcel decision, UAT sign-off. TBR Drive folder still only has Logo, CERT_INFO003213095.pdf, INFO.

### Dec 28, 2026 (20:10 MYT) — PT · TBR: production hardening LIVE (MySQL, per-unit inventory, locks/queue)
- **TBR commits pushed:** `7cdd231` + `731dd1a` + `861114a`. All phases implemented and deployed; local suite 38 passed / 220 assertions; Vite build green.
- **MySQL 8 prod + staging live** (userland MySQL 8.0.46 on 127.0.0.1:3307, InnoDB, separate DBs/users): `tbr_prod` + `tbr_staging`; `tbr:preflight` passes both. `tbr_prod` counts: 12 products, 21 orders, 502 inventory units, 1 user; restore drill into `tbr_staging_restore` matched.
- **Per-unit inventory:** `inventory_units` one row per physical piece + `inventory_unit_events` audit; backfilled 502 rows (10 units = 10 rows); `products.stock` dropped; checkout reserves exact units with MySQL `FOR UPDATE` + 30m TTL; payment reserved→sold; failed/expired releases; late payment → `paid + needs_action`; scheduler releases every minute. Admin Inventory has per-unit modal (Defective/Retired/Restore).
- **Payments hardened:** `payment_attempts` + `payment_events` idempotency, exact amount/currency checks, 500 on transient callback, queued admin/customer emails, public 64-char order token + throttles, test-pay blocked prod/staging, Livewire persistent admin middleware, trusted loopback proxies. Admin → Settings credentials inputs live (admin double-hash browser SHA-256 + server bcrypt; FIUU/SMTP encrypted at rest).
- **Runtime:** replaced `tbr.service` artisan serve with userland Apache 2.4 + PHP 8.4 mod_php prefork on 127.0.0.1:8791 (staging :8792); `tbr-web.service`, `tbr-queue.service`, `tbr-scheduler.timer`, `tbr-staging-queue.service` active; `/var/www/tbr/public/projects -> /var/www/project-hub` restored.
- **Verification:** staging MySQL concurrency test (1 OK / 1 INSUFFICIENT for last unit); staging HTTP checkout reserved 1 unit then expiry released; queue job processed (jobs=0 failed=0); live Funnel `/tbr/`, `/shop`, `/tutorials`, `/admin/login`, `/projects/` 200, admin settings/inventory/orders 200, login 302; mobile 390px store + ProjectHub 0 overflow; 0 Laravel errors; session Secure TRUE; 0 missing public tokens; 0 test-mode setting rows.
- **Backups/rollback:** `~/tbr-backups/database-final-20261228.sqlite`, `tbr.env.final-20261228`, `mysql-prod-20261228.sql(.gz)`, `/var/www/tbr-rollback-20261228`. ProjectHub tracker update deployed (commit `70038c4`, pushed).

### Dec 28, 2026 (18:0x MYT) — PT · TBR: production readiness PLANNING (MySQL staging+prod, per-unit inventory, locks/queue) + Claude agreement verdict checked
- **User request:** production-ready scalable TBR; MySQL for **production + staging**; per-unit inventory table (10 × Pi 3 = 10 rows); add locks/queue if recommended; plan while he prays; double-check Claude's agreement edits/verdict.
- **Team dispatched (read-only):** Reza security/concurrency, Hana data model, Kai infra, Davai tests. Key findings: current SQLite ignores `lockForUpdate()` so oversell guard is not concurrency-safe; `php artisan serve` single process; checkout doesn't reserve stock; payment callback swallows stock/discount failures and still acks FIUU; order number ~20.7 bits exposes PII; test-pay mode can be enabled in Settings in prod; Livewire admin middleware not persistent.
- **Plan saved:** secret_information `projects/tbr-robotics-shop/production-plan-2026-12-28.md` (MySQL prod+staging, PHP-FPM/Apache loopback :8791 + queue worker + scheduler, `inventory_units` one row/unit + audit, checkout reservation 30m TTL + `FOR UPDATE`, payment_attempts/events durable callbacks, queued mail, security hardening, phased rollout/tests). **No TBR code/schema/infra changed yet — awaiting Hakim approval.**
- **Reminder added:** MemoryCore `main/reminders.md`; ProjectHub TBR internal deploy checklist section 7 (commit `783f182`, pushed) deployed live to `/var/www/project-hub-data/projects/tbr.json` (backup `/tmp/tbr-hub-backup-20261228.json`; API verified `deploy_sections=8 mysql=yes units=yes`).
- **Claude agreement verdict verified:** agreement now matches quotation + live; clause 8 support exclusion fixed, clause 11 recurring fees from set-up incl. development, quotation prevails, removed non-refundable deposit/3-day deemed acceptance/business-hours/withhold-delivery; kept liability cap + source code after full payment. Live PDFs match repo SHA-256 (`812125…` agreement, `1c894…` receipt). Open: sign/send, TBR SSM renewal due 25/01/2027, confirm 23/12 written acceptance, Santai Kuppi SSM reminder, clarify source-code handover after full payment.

### Dec 28, 2026 (17:30 MYT) — PT · TBR: credentials in-system + LIVE deploy + verified
- **Live deploy done** via root herdr pane `w8:p12` (Orange Pi; HTTP handoff Mac `100.117.129.35:8898`; backups: `/home/orangepi/tbr-backups/database-pre-creds-*.sqlite`, `/var/www/tbr-prev`, `/var/www/project-hub-prev`, `/home/orangepi/hub-data-backup-20261228`). TBR `/tbr/` 200, shop/tutorials/admin login 200, ProjectHub `/tbr/projects/` 200; storefront live with TBR logo + SSM legal footer + palette; ProjectHub data `tbr.json` updated (info card + docs).
- **TBR credentials in-system** (`tbr-ecommerce-demo`, commit `708532c`, pushed): Admin → Settings manages admin sign-in, notification email/WhatsApp, FIUU keys (enabled/sandbox/test mode/merchant/verify/secret) and SMTP settings + test email; DB settings override `.env` at runtime via `AppServiceProvider`. **Admin passwords double-hashed:** browser SHA-256(`tbr-admin-v1:` + password) → network sends only 64-hex digest → server bcrypt (`Hash::make`) in `users.password`; login uses same scheme; `tbr:admin` matches + prompts via `secret()`. **FIUU/SMTP secrets encrypted at rest** with Laravel encrypted cast (`APP_KEY`) in `settings` table, masked in UI — cannot be one-way hashed because server must decrypt/use them. Hardened: password change rotates `remember_token`, purges other DB sessions, regenerates session; live `.env` has `SESSION_SECURE_COOKIE=true` (session cookie Secure verified). Live legacy `admin@tbr.local` hash migrated from `~/tbr-admin-credentials.txt` (verify OK; credentials not printed).
- **Verification:** `php artisan test` 27 passed / 167 assertions; `npm run build`; browser local test confirmed login/change-password POST contains only 64-hex hash fields (no plaintext), Settings save works, saved secrets never echoed; live login via HTTPS 302 → `/tbr/admin`, settings 200, mobile TBR 390px screenshot logo/colour/footer OK, 0 overflow; ProjectHub live owner view renders new TBR info card + click roadmaps.

### Dec 28, 2026 (17:05 MYT) — PT · TBR: Drive info/logo received · Project Hub mobile redesign + roadmap accordion · storefront re-branded
- **Drive upload folder read OK** (TBR Website folder): logo `LATEST TBR WHITE.jpeg` (navy #253E90 · blue #3A76D4), `CERT_INFO003213095.pdf` (SSM Borang D: **THE BEST ROBOTICS ENTERPRISE**, **202003366044 (003213095-K)**, Lot 125 Jalan Gong Nenas, Kampung Batu Putih, Kerteh, 24300 Kemaman, Terengganu; registered until **25/01/2027 — renewal due**), `INFO` doc (Nur Bahirah binti Muhamad @ Abd Rahman · nurbahirahmuhamad@gmail.com · company dbez.robotic@gmail.com).
- **Project Hub** (`Mhakim38/project-hub`, commit `6c891f2`, pushed): mobile-first — sticky app bar with **safe-area top padding** + fixed bottom tab bar with **safe-area bottom padding** (ONDW pattern), horizontal scrollers, one-column cards, 44px touch targets, 16px inputs, no 390px overflow. **Roadmap: milestone list collapsed — click a step to expand its tasks + status; timeline nodes open that milestone.** TBR tracker shows logo, "Client information received" card, new update entry, checklist help notes; SW cache `v3`.
- **TBR storefront** (`tbr-ecommerce-demo`, commit `fb3abce`, pushed): official logo header + cream footer logo, palette navy #253E90 / deep #164B9B / blue #3A76D4, footer SSM/address/email legal block + Email Us, admin email fallback → dbez.robotic@gmail.com. Build + 18 tests/101 assertions green; 390px & 1280px checked.
- **⚠️ Not live yet**: Pi SSH still rejected / no Pi herdr pane this session — needs deploy when an `orangepi` pane is open (Project Hub `/var/www/project-hub`, TBR `/var/www/tbr`, and live `.env` `TBR_ADMIN_EMAIL`). Live tracker + store still serve old builds. Detail: secret_information `projects/tbr-robotics-shop/overview.md`.

### Dec 23, 2026 (16:33 MYT) — PT · TBR: production build LIVE + documents + save
- Quote accepted. Made paid deposit receipt `INV-TBR-001` (RM3,000; member RM5,850; RM75 credit; balance RM2,850 = RM1,755 at prototype approval + RM1,095 before go-live) and 16-clause Service Agreement — HTML + PDF in TBR `docs/`.
- Demo → real product: FK-normalised schema (categories, customers, product_images; orders.customer_id / discount_code_id; payment states; users.is_admin), admin login (`php artisan tbr:admin`), product photo uploads, digital delivery link + parcel fields, FIUU hosted checkout (signed request, skey verification, idempotent mark-paid), emails + Drive link only after paid; removed demo bar/plan switcher/plans page/simulated copy. 18 tests / 101 assertions green.
- Deployed live to Orange Pi (TBR commits `ba54c32`, `4cc9418`, `bfab718`): DB migrated with data intact (19 orders, 12 products, 15 customers); backups `~/tbr-backups`; previous release `/var/www/tbr-prev`. Verified public: home/shop/tutorials 200, `/admin` → https `/tbr/admin/login`, test checkout + test pay works, Drive link unlocks after pay.
- Live demo notes: `.env` has `FIUU_TEST_MODE=true` (demo only — MUST be false at real launch); temp admin `admin@tbr.local` creds in Pi `~/tbr-admin-credentials.txt` (chmod 600) — replace. Deploy gotchas: exclude `bootstrap/cache/*.php`; copy live DB before migrate (both added to deploy checklist).
- Questions for Hakim + full detail: secret_information `projects/tbr-robotics-shop/overview.md` (SSM/address, TBR admin email/SMTP, FIUU keys, logo/content, test orders cleanup).

### Dec 23, 2026 (12:55 MYT) — PT · TBR: RM3,000 deposit received + Orange Pi deploy checklist built
- **TBR paid RM3,000 deposit** (member 50% = RM2,925; RM75 over/rounded). Balance on member RM5,850 = RM2,850: 30% RM1,755 at working-prototype approval; final 20% RM1,170 less RM75 credit = RM1,095 before go-live (confirm if standard RM6,500 applies instead).
- Advice: send a **deposit invoice/receipt marked PAID** (no signature needed; for her records) + get written WhatsApp/email acceptance of quote + member price; invoices only needed at milestones (30%/20%).
- Built internal **Orange Pi deploy checklist**: `docs/TBR-OrangePi-Deploy-Checklist.html` (50 items, 7 sections: access, Mac pre-flight, backup/transfer, Pi deploy, public verification, rollback, real go-live extras; progress saved, print/PDF). Verified browser: 50 boxes, tick persists.
- Deploy facts encoded: `/var/www/tbr`, `tbr.service` 127.0.0.1:8791, Funnel :8443 paths `/tbr` + `/livewire`, never `tailscale funnel reset`, herdr pane as `orangepi` (no sudo), stage tarball preserving `.env`, tailnet HTTP handoff `100.117.129.35:8899`.

### Dec 23, 2026 (12:50 MYT) — PT · TBR: deposit PAID + upload Drive folder supplied
- **TBR has paid the 50% deposit** (50/30/20 terms; member quote RM5,850 → 50% = RM2,925 to confirm against receipt). Build timeline can start once final content + FIUU account/API access arrive.
- Hakim already gave TBR the upload folder: `https://drive.google.com/drive/folders/1LTNv0EBULhZSLZC-EzW2FWKCZor21imO?usp=drive_link` — added as the "Upload folder" link at the top of `docs/TBR-Content-Assets-Checklist.html`.
- Next project steps: product photo upload in admin Products (currently preset SVG `art_key` only), real SMTP, FIUU onboarding follow-up, kickoff schedule.

### Dec 23, 2026 (10:54 MYT) — PT · TBR: client confirmed proceed + client content/asset checklist built
- **Good news:** Hakim confirmed TBR proceeding on making the e-commerce (Plan B). Recorded 2026-12-23; written quotation acceptance + 50% deposit invoice still to confirm.
- Built client-facing checklist `docs/TBR-Content-Assets-Checklist.html` in TBR repo (`/Users/hakim/Sweet/PT-Projects/TBR`): 57 tickable items across 10 sections — business/SSM info, brand assets & homepage copy, product catalogue fields + photo specs (1200×1200, up to 4), tutorials/YouTube links, FIUU onboarding docs + secure key handover, shipping/courier/EasyParcel, email/SMTP + admin users, domain/hosting terms, legal policies (PDPA/return/T&C), sign-off. Progress bar + localStorage, print/PDF; verified in browser (57 items, tick persists).
- Nadia (compliance) + Sora (FIUU) research folded in: SSM display, PDPA notice, CPA refund policy, e-Invoice threshold confirmation, FIUU KYC/bank/site requirements + Merchant ID/Verify Key/Secret Key via password manager.
- **Build note discovered:** admin Products has no real image upload yet — uses preset SVG `art_key`; add product photo upload during build so client photos can go live.
- Checklist ready to send to Bahirah; open items otherwise unchanged.

### Dec 23, 2026 (10:48 MYT) — PT · TBR check-in, no new changes
- Nothing changed since Dec 22: TBR quotation `2ef7522` and live demo unchanged. Open items remain: send quotation to Bahirah; TBR logo/colours/content; real admin email + SMTP; FIUU/EasyParcel; Hostinger/Exabyte recurring pricing later.

### Dec 22, 2026 (10:35 MYT) — PT · TBR morning check-in, no new changes
- TBR package unchanged since last save: quotation `QUO-TBR-001` final at TBR repo `2ef7522` (3 pages, no signatures, acceptance via written WhatsApp/email, 50/30/20 payment, member RM5,850, 6 months support from go-live = 4 warranty + 2 member, valid until 04/01/2027, EasyParcel TBC, recurring pricing pending).
- Live demo + tutorials unchanged: `https://orangepi3-lts.tail931966.ts.net:8443/tbr/` (`/tutorials`, `/admin/lessons`).
- Open: send quotation to Bahirah; TBR logo/colours/content; real admin email + SMTP; FIUU/EasyParcel; Hostinger/Exabyte recurring pricing later.

### Dec 20–21, 2026 (overnight) — PT · TBR (The Best Robotics) Laravel prototype built, priced, and live on Orange Pi
- Full project detail: [private secret_information — projects/tbr-robotics-shop/overview.md].
- Built Laravel 12 + Livewire 3 + Flux 2 + Tailwind v4 app from scratch: editorial frontshop (Mode reference), 12 IoT products, type-aware product pages, cart/checkout, Plan A order handoff (admin + customer email via Laravel Mail; click-to-chat WhatsApp to TBR admin number), Plan B operations admin (products CRUD, orders with manual courier/tracking, inventory, discount codes, weekly/monthly/yearly statistics, customers).
- **Free Basic Tutorials module deployed live**: public `/tutorials` with 4 YouTube lessons (Lesson 13 `yfF8k-aXfgw` first + 12/11/10), Plan B home spotlight, Plan B Admin → Tutorials add/edit/publish; Plan A locked. Verified live 200, 4 lessons, 0 console errors.
- Quote repositioned: **Plan A RM3,500–RM4,000**, **Plan B RM5,000–RM8,000**, **Custom — based on requirements** panel; removed "3 product types" from plans page. Quotation `QUO-TBR-001`: Development RM5,700 + FIUU RM800 = RM6,500; **member RM5,850** includes **6 months support from go-live (4 months warranty + 2 additional member months)**; **payment 50% deposit / 30% prototype / 20% before go-live**; dates `21/12/2026` valid `04/01/2027`; **EasyParcel TBC** excluded; recurring pricing removed (Hostinger server / Exabyte domain noted separately); prerequisites replaced with **Terms & Conditions**. **No signatures on quotation** — both client and issuer signature blocks removed; acceptance by written WhatsApp/email, then a 50% deposit invoice is issued and work starts once deposit is received. **Quotation validity 04/01/2027 is the acceptance deadline to lock the member price; the 6-month support runs from go-live (4 months warranty + 2 member months), not from the validity date.**
- Live: `https://orangepi3-lts.tail931966.ts.net:8443/tbr/` (`tbr.service` on Pi :8791); repo `Mhakim38/tbr-ecommerce-demo` (private); latest commit `2ef7522`.
- Open: TBR logo/brand colours/sample products; real admin email + SMTP (currently log mailer + placeholder); FIUU account; confirm Hostinger/Exabyte recurring pricing and optional EasyParcel scope/fees later.
- Lesson: deploy = stage tarball preserving production `.env`, HTTP over tailnet + SSH pane as `orangepi` (no sudo); reset live DB to clean seed after tests.

### Nov 27–28, 2026 — PT then FT · outreach, clips, sites, then client-project rows one at a time
- FT detail: [Project content moved to secret_information — see projects/mpaj-icomm/fasa2-research-2026-11-27/handover-2026-11-28.md]
- Lessons: in FT "push" = feature branch + merge request; no co-author lines; deliver final screenshots only, in the right Sweet folder; say exactly which file or document a claim comes from.
- Office closed Nov 28 evening; Staff Room kept with one bare pane (wC).

### Oct 28, 2026 (21:1x–22:1x) — PT · NEW PROJECT: TapKad — NFC loyalty + Apple Wallet pass, live on the Pi in ~45 min
- **Feasibility, answered with sources**: Web NFC is **Android Chrome only** — iOS Safari has none, so the card is an **NTAG URL tag** (tap opens the page on both platforms). A **signed `.pkpass` served as `application/vnd.apple.pkpass`** gives the one-tap Wallet sheet, but needs Apple Developer Program ($99/yr) + Pass Type ID + WWDR. iOS 27's "create a pass from a photo" is a **user action in Wallet, not an API** (generic, no branding, no updates). **Apple has no rotating barcode** — Google Wallet does (TOTP `RotatingBarcode`); on Apple the only lever is a pass update via `webServiceURL` + APNs.
- **Security was the requirement Hakim set mid-build ("don't trust or reveal anything client side")** — so the token model was rewritten before deploy: clients hold only **128-bit opaque handles**, stored **as SHA-256**; handles are kind+expiry checked server-side; **live codes are 90 s and single-use** (screenshot dies on second scan); **scan never mutates**, only staff-authenticated `stamp`/`redeem` do; staff key is header-only, constant-time, rate-limited (12/min → 429); no ids or hashes in any client response; CSP/no-store/no-sniff.
- **Built**: Node + SQLite, zero framework, `/` scanner (camera QR w/ BarcodeDetector + jsQR fallback, Web NFC), `/c/<handle>` rotating code, `/t/` tag target, `/s/` Wallet barcode target, `.pkpass` builder with **pure-Node zip** (the Pi has no `zip` binary — that was the one deploy failure) + openssl PKCS#7 path, and the Wallet web service (register/latest/unregister/log).
- **Proof: 39 assertions pass locally and on the Pi** (`node scripts/demo.mjs`) — anonymous 401s, replay 409, expiry 422, tamper 422, throttle 429, unsigned pass → **501 with a reason instead of a fake install**.
- **LIVE**: `https://orangepi3-lts.tail931966.ts.net:10000/` (funnel single-port; :443 IDUSP + :8443 Tulip untouched), systemd `tapkad` on :8790 as `orangepi`, code at `/home/orangepi/tapkad`. Deploy path again = `herdr pane run w5:p5` (root shell) + HTTP over the tailnet from `100.117.129.35:8899`.
- **Hakim corrected the record (21:4x)**: iOS 27 Wallet **Create a Pass** is real and user-usable — three templates (**Standard, Membership, Event**), editable fields, barcode filled by **camera capture only** (no typing, no file import), 12 colours + 7 textures, **no logo, no updates, no rotation, no web service**. So it works as a **fallback for customers**, not as branding or a dynamic pass. Built that path: `POST /api/manual` (staff shows a big static QR the customer scans in Add Code) + `POST /api/c/<handle>/ident` for the card owner; proof now **44 assertions**, live on the Pi.
- **Deployment question he raised**: *why not /var/www?* Because /var/www is a static docroot — /var/www/html is Tulip's, :8000 is IDUSP's Apache, and TapKad needs SQLite writes, key checks, QR rendering and the Wallet web service. Funnel maps **ports, not paths**. Documented in the README with the mod_proxy alternative.
- **00:2x–01:0x — two live bugs Hakim hit, both real**: (a) the staff page shipped `demo` as the key while the Pi's key was random → every call returned `denied` and the member list stayed silently empty; fixed with a blank key + localStorage + an explicit "staff key rejected" message. (b) "no QR anywhere" — because no key meant no members, and nothing on the page showed a code; now a **shared counter join QR** is always visible.
- **He also asked what the lookup id is**: the **staff key** goes in the key field; the **lookup value** is the customer's 22-char card handle / card URL / scanned QR. There is no global team id. Made a test member **"Yappy and Team"** → `Wr4p8s96k6OXxkAKgv10MQ`.
- **Design decision recorded**: one **shared** QR is legal only as an *enrolment* code, never identity — with a shared code the POS cannot tell customers apart. Built `/join` + `/join/qr.svg` (join key `TAPKAD_JOIN_KEY`, 20 sign-ups/hour/IP). Per-customer static codes stay in card images/NTAG/manual Wallet passes; **admin-generated `.pkpass` files only become possible after the $99 cert** (unsigned files cannot install, and iOS 27 Create a Pass cannot be exported).
- **Hakim pushed back twice and was right once**: (a) the staff key still rejected for him — server returns 200 for that key via curl, so it was the UI path; hardened with a labelled password field, live "✅ key accepted · N members" indicator, Show/Hide, and server-side trim (trailing space now tolerated). (b) **My claim "iOS 27 Create a Pass has no export" is WRONG** — he shared a custom pass and got a **file**. Open question that decides a lot: does that file install on a *different* iPhone? Inspection plan: `unzip -l` → `manifest.json` → `openssl pkcs7 -print_certs` on `signature`. Apple-signed = admin-made passes become a free distribution channel; not = the $99 route stands. Ask him for the file.
- **01:1x–01:4x — he asked for a permanent code + a click-to-open link**: built a separate **Permanent code** panel (ident handle) beside the rotating daily code so a screenshot can't grab the 90-second one, plus **admin pass upload** (`POST /api/pass/upload` → zip-validated, barcode must belong to a member, unsigned reported honestly, stored outside the docroot) and **`GET /w/<id>`** served as `application/vnd.apple.pkpass` so a WhatsApp link opens the Wallet sheet. Proof **60 assertions**, live on the Pi.
- **Answer given, with the caveat that decides it**: a tap-to-install link only works for a **signed** bundle — unsigned files are refused by iOS. So his exported iOS 27 pass must be inspected: he can now upload it himself in the staff console and the server will say signed/unsigned and hand back the shareable link.
- 🔑 **02:0x–02:3x — the $99 question is ANSWERED, and I was wrong twice**: I inspected his actual uploaded file on the Pi (`/home/orangepi/tapkad/uploads/meFROG-_myVIGT-e.pkpass`, 317,909 bytes): entries are `pass.json`, `manifest.json`, `icon@2x/3x`, `background@2x/3x` — **no `signature`**, org "Standard", UUID serial, **no webServiceURL**, barcode = one of our handles. Then he reported that the link **downloads and the card DOES add to his Wallet**. So iOS 27 accepts its own unsigned custom-pass exports from a link. Fixed the wrong gate: uploaded passes are served to the card page regardless of signature; staff panel keeps Open + WhatsApp buttons; `/w/<id>` now answers HEAD too.
- **What that means commercially**: the free channel is real for **static** passes (admin creates on iPhone → export → upload → link → customer taps). Still needs the $99 for **branding, one-tap install from our own signed bundle, and live stamp updates** (an unsigned custom pass has no `webServiceURL`/APNs, so the face never changes).
- **02:4x–03:0x — flow changed to his words** ("instead of redirect to their milestone, just kick in the user information"): `/join` now ends at a **confirmation screen** (name only, card link tucked behind a toggle) instead of auto-opening the card. Added **`hasPass`** to the roster so the console shows a **"Waiting for a Wallet card" queue** — the admin's worklist for making + uploading passes. Proof **66 assertions**, live on the Pi.
- **Shortcut analysis given**: (A) customer self-adds at the counter — Wallet → + → Create a Pass → scan the staff screen; zero admin work, no file stored, no WhatsApp; (B) today's upload flow but batched; (C) the real collapse — **$99 signing turns it into one button per customer** and adds live stamp updates. Recommendation: make A the default path, keep B as the fallback for customers who can't manage it.
- **03:0x — demo-ready pass**: customer confirmation no longer shows any link; admin gets a **per-member QR button** (mints a permanent code, shows it fullscreen at 620px with *Copy customer link*) for the iPhone Wallet → Add Code step, plus a fullscreen **counter join QR**. Also fixed a real bug: the join-QR handler had been bound inside `mutate()`, so it only worked after a stamping and was inert on load. Both roles rehearsed end to end in a browser (join → confirmation → admin queue → QR → lookup → stamp → upload → customer page → Add to Wallet). Proof **71 assertions** on the Pi.
- **Open question he raised (not built)**: a Share button inside the admin PWA — `navigator.share()` for the link, or `navigator.share({files})` for the .pkpass itself; engine here reports `canShareFiles: true`, iOS Safari supports files since 15, so a try-files → fallback-link → fallback-copy button is feasible.
- **02:2x — demo-clean pass + DB purge done**: customer page now has **one QR, one wallet action**, print/save behind a details toggle; the permanent-code panel and preview-pass button are gone (the admin's per-member QR covers that need). Admin page: manual member add collapsed behind one toggle. **DB purged to Hanah + Oreo only** on the Pi (34→2 members, 270→104 handles, 69→5 scans, 12→5 pass files, 0 orphan blobs) — their Wallet passes still point at live files (`/w/dFc6YvrnEi4faIM4` for Oreo), 2 stamps kept.
- **Demo surface verified live**: staff key accepted · "2 member(s)" · pending list "everyone has a card" · Oreo's page = 2/10, one QR, Add to Wallet button, no leftover panels.
- **02:4x — final two answers before sleep**: (1) **Share from inside the PWA** is now built: after an upload, *Share* tries `navigator.share({files})` with the `.pkpass` as a File, falls back to the customer link, then to clipboard — verified with a stubbed sheet (file `tapkad.pkpass`, `application/vnd.apple.pkpass`, 2120 bytes, button → "Shared file"). (2) **Replace instead of recreate**: an upload now deletes that member's previous pass file + row, so each member has exactly one active pass and the customer page follows the newest; **never reuse one code across two customers** — the barcode is the identity. Pass *name* is cosmetic and freely editable; the code is not.
- **Pi DB final**: deduped pass files (Oreo 4→1), stray `ADATA` test signup removed → **Oreo (2 stamps) + Hanah (0) only**, one pass file each.
- **03:0x — Hakim preferred no detection**: tapping *Add to Apple Wallet* starts a 6 s watch; if the page is still visible (nothing opened), a **"Nothing happened?"** block appears with **Share the pass file** (`navigator.share({files})` → Pass2U / any pkpass app) and **Copy the pass link**. Non-iOS gets the label "Open my pass file" plus an immediate explanation instead of a dead Wallet button. Verified both branches (iPhone UA: hidden at 0.9 s, open at 6.5 s; desktop: immediate) and the stubbed sheet received `tapkad.pkpass · application/vnd.apple.pkpass · 2122 bytes`. **Superseded same night by his call**: the 6 s timer was removed in favour of a permanent **"Can't add the pass? Tap here for another way"** link (collapsed on iPhone, open by default on non-iOS), keeping share-file + copy-link inside.
- **03:0x — he found a real bug in the new fallback**: both buttons said "Copy failed" and pasting gave text ("your loyalty card") instead of a link. Cause: the clipboard write sat **after an `await`**, so iOS revoked the tap gesture (NotAllowedError → our message), and the share branch passed only `text`, no `url`. Fixed: pass URL cached on load, **`writeText` called synchronously** in the handler + `execCommand` textarea fallback, share now sends `{url, text}`, file share kept as a second button, and the URL is rendered as selectable text. Verified with stubs: clipboard == `/w/<id>`, share args carry the same URL.
- **03:1x — two iOS-sharing facts learned from his testing**: (1) **Pass2U only appears for the FILE share** — the sheet lists apps by payload type, and Pass2U declares `.pkpass`, not URLs; link shares (WhatsApp-friendly) will never show it. (2) **Older iOS shows a blank page for the unsigned pass** — most likely Wallet's stricter signature check (newer iOS 26/27 accepts the custom-user bundle). Added a **Download the pass file** link + iOS-version detect (<16 opens the fallback by default with that explanation), so old phones get a working route via Files → Pass2U instead of a white screen.
- **03:2x — the "download" was never a download**: the link still served `application/vnd.apple.pkpass`, so iOS handed it to Wallet exactly like the add button (hence "cannot download this file"). Fixed with **`/w/<id>?dl=1`** → `application/octet-stream` + `content-disposition: attachment`, which saves to Files and can then be opened by Pass2U. Rule to remember: **one URL for Wallet (apple.pkpass), one URL for saving (octet-stream); the same URL cannot do both.**
- **03:3x — download still failed on his phone**, so headers got another pass: the response was **chunked (no Content-Length)**, which iOS's download manager rejects. Now `content-length` is set (verified 317,912 on the live file) and the fallback block also offers **Save my card image (PNG)** — canvas-generated, no Wallet, no MIME negotiation, always saveable. If Safari still refuses the `.pkpass` download, the honest answer is that iOS won't save that UTI: the guaranteed artifacts are the PNG card (QR) and the live code.
- **Blocked on Hakim**: retest after hard reload (download + PNG); then flow choice (self-add vs upload vs signed), $99 decision, APNs push.

### Oct 28–29, 2026 (21:1x–03:2x) — PT · TapKad: from an idea to a demo-ready loyalty prototype

**What it is now, in one line:** a customer joins by scanning a counter QR with just a name; staff stamp their card by scanning a 90-second single-use code (or their Wallet pass); the admin makes the Wallet card on an iPhone, uploads it, and sends one link.

**Shipped and proven** (repo `~/holeeMonth/tapkad`, Pi `/home/orangepi/tapkad`, systemd `tapkad` on :8790, public `https://orangepi3-lts.tail931966.ts.net:10000/` via funnel :10000; IDUSP :443 and Tulip :8443 untouched):
- Security model: opaque 128-bit handles stored as SHA-256, single-use live codes, staff-key gate (constant-time, rate-limited, trimmed), scan never mutates, no ids/hashes client-side, CSP/no-store.
- PWA staff console: camera QR (BarcodeDetector + jsQR), Web NFC on Android, loud status for every failure, per-member **QR button** (fullscreen 620px + copy link) for the iPhone Wallet Add Code step, counter join QR (fullscreen), pending-pass queue.
- Customer card: rotating code + one wallet action + **visible "Can't add the pass?" link** with share-link / copy-link / share-file / download / PNG fallback.
- Apple Wallet: pass builder with pure-Node zip + openssl PKCS#7 path, web service (register/latest/log), upload validation (zip, barcode→member), **replace-on-upload** (one active pass per member), `/w/<id>` for Wallet and `/w/<id>?dl=1` for saving.
- **73-assertion proof** (`node scripts/demo.mjs <base> <staffKey> <joinKey>`) green locally and on the Pi.

**Key facts learned (do not re-litigate):**
1. Web NFC is Android-Chrome only; iPhone needs the tag written as a URL.
2. **Unsigned `.pkpass` exported from iOS 27 DOES install** on newer iPhones (Hakim proved it); older iOS shows a blank page — Wallet's stricter check, not our server. Pass2U accepts unsigned.
3. Pass2U only appears for the **file** share, not URL shares (the sheet matches payload type).
4. One URL can't both install and download: `apple.pkpass` = install, `octet-stream + attachment + Content-Length` = save. Chunked responses are why Safari said "cannot download".
5. iOS gives no callback for pass-install success/failure — any "did it work?" logic is a guess; hence the permanent manual link.

**Demo state:** DB holds only **Oreo** (2 stamps, 1 pass) and **Hanah** (0 stamps, 1 pass). Staff key + join key in `/etc/systemd/system/tapkad.service`.

**Open:** retest the download on his old iPhone after the Content-Length fix; decide flow (customer self-add vs admin upload vs $99 signed); APNs push on stamp; Google Wallet twin; branding.

### Oct 25, 2026 (01:36–02:4x) — PT · NEW PROJECT: Tulip Damai Spa & Sauna — from an empty export to a gated 932 KB build
- Hakim's friend built a spa/sauna site on a hosted platform and exported it; he wants it **public as a showcase only**, on the Orange Pi. Recorded as PT project `tulip`; detail in `secret_information/projects/tulip/overview.md`.
- **The whole session turned on one fact**: the folder contains **no source files**. `tulip-damai-spa-&-sauna.zip` is 612 bytes and its listing is six zero-length *directories* (`src/`, `components/`, `data/`, `types/`, `assets/`, `assets/images/`); the on-disk `src/` matches — 4 dirs, 0 files. Searched `~` (depth 4), Downloads/Desktop/Documents, Trash, plus a text grep across `holeeMonth` → no second copy. So: nothing to analyze, nothing to deploy, and **no design invented to fill the gap** — that was the discipline call of the night.
- **Verified the target instead of idling**: Pi `orangepi3-lts` 100.124.31.52 alive, Apache 2.4.52, **:80 = disposable default page (free slot)**, :8000 = IDUSP behind Basic auth.
- 🔴 **The night's real discovery, and it is not about Tulip**: the Pi is **not** tailnet-only. Tailscale Funnel on :443 publishes the **IDUSP Staff Portal** to the internet — `https://orangepi3-lts.tail931966.ts.net/` → 401, `Basic realm="IDUSP Staff Portal"`, Let's Encrypt cert to 2026-12-29, resolving to Tailscale ingress 103.84.155.x. Verified twice (my own `dig`/`curl`, and Kai through the relay IP). Protected by Basic auth alone: no rate limit, no lockout, no HSTS. So :443 is **taken**, and **`tailscale funnel reset` would take the portal down** — single-port form only. Kai had already caught it and told Reza; I confirmed it before writing it down.
- ⚠️ **SSH from the Mac is broken**: publickey rejected for `orangepi|hakim|root|ubuntu` × `id_ed25519|id_rsa`. Deploys run through Hakim's open Pi tab until a key lands in `authorized_keys`.
- Team dispatched on the unblocked parts (Kai = deploy runbook + exposure comparison, Sora = identify the platform from the export shape + the ask-message for his friend, Reza = collocation + third-party export hygiene). All three delivered real artifacts; Kai's vhost was proven on real Apache 2.4.52 with a 19-assertion HTTP matrix. **Sora's forensic**: the 612-byte zip is JSZip-generated (byte-identical reproduction except timestamps), so asking her to "download again" would likely produce the same empty file — **ask for the live URL first**.
- Shape clue worth keeping: `src/{components,data,types,assets/images}` ⇒ **TypeScript SPA** (Vite/React-style), content-driven. The shortlist held: it is a **Google AI Studio** export (Vite 8 + React 19 + TS 7 + Tailwind 4).
- **02:12 — the real tree arrived** at `tulip/tulip`. Built it, audited it, fixed it, gated it: `dist` **932 KB**, 0 blockers. Six defects, all found by running: images 404'd in every production build (`/src/assets/…` dev paths, `dist` shipped none), `npm install` was broken on a clean tree (dead deps → ERESOLVE), **a card-number/expiry/CVV form under a fake "SSL 256-bit" banner**, a fabricated `paymentStatus:'paid'` + "STATUS: DIBAYAR" receipt, a missing favicon, and 4.3 MB of JPEGs (→ 548 KB WebP, 7×).
- **The pattern worth remembering**: the two worst defects were *claims*, not code faults — a page that says "PAID · official receipt" and asks for a CVV while nothing is processed. Neither would ever show up in a build log. Reading the built site end-to-end in a browser is what surfaced them; Reza flagged them from source and I confirmed each in `BookingModal.tsx` before touching it.
- Left to the friend, not to us: placeholder phone/WhatsApp/email/address on every CTA, 5 seeded "verified" testimonials plus a "4.9/5 · 380+ reviews" hero claim over 5 reviews, AI-generated photos presented as the venue, and a health-notes field with no privacy notice. Demo banner makes publishing safe; these are her content calls.
- **02:5x — LIVE on the Pi, and no sudo was needed.** The access path was in his workspace all along: `herdr pane run w5:p5` types into his authenticated `orangepi@orangepi3-lts` tab (SSH keys are still rejected — this is the workaround, and a genuinely reusable one). `/var/www/html` is owned by `orangepi`, so the build went straight in: stock Apache page backed up to `~/apache-default-backup-2026-10-25`, `dist` extracted, old `assets/` removed, macOS `._*` cruft deleted. Transfer ran HTTP over the tailnet (Mac `python3 -m http.server --bind 100.117.129.35`, sha256 matched on both ends) because the Pi had no key.
- **Verified live over the tailnet, not assumed**: `http://100.124.31.52/` → 200, title correct, **12/12 images decoded**, 0 failed requests, 0 console errors, 0 horizontal overflow at 390 px, favicon 200.
- **03:0x — PUBLIC, via Tailscale Funnel (Hakim said "no Cloudflare for now")**: first proof was a **quick tunnel run on the Mac** (`cloudflared tunnel --url http://100.124.31.52:80`) — public in 2 minutes, but it made his Mac the lifeline and the hostname was throwaway, so it was killed (URL now 530). The real one: `tailscale funnel --bg --yes --https=8443 http://127.0.0.1:80`, run as root in his re-logged `sudo -i` tab. **:443 stays on IDUSP** (`:8000`, still 401); serve+funnel JSON backed up to `/var/backups/ts-*-20261024-191056.json` first.
  → **`https://orangepi3-lts.tail931966.ts.net:8443/`** — 200, TLS verify 0, 12/12 images, 0 failed requests, 0 console errors, 0 overflow at 390 px.
- **03:2x — shareable-card + noindex, and the auth question answered with evidence**: added `og:image`/`og:url`/`twitter:image` pointing at a stable `public/og-image.jpg` (1200×630 crop of the hero, so the hash never breaks the card) and a **deliberate `robots.txt` noindex** — an invented spa with a placeholder phone must not rank in Google for real KL spa searches; the file carries the one-line flip for when it becomes her real site. Redeployed, verified publicly: og tags present, `/robots.txt` 200 text/plain, `/og-image.jpg` 200 image/jpeg, portal still 401.
- **Why IDUSP has a login and Tulip does not** (worth keeping — it is a distinction people get wrong): **Funnel publishes a port; it does not authenticate anyone.** Both services ride the same Funnel, and the difference is Apache: `/etc/apache2/sites-available/idusp.conf` carries `<Location /> AuthType Basic · AuthName "IDUSP Staff Portal" · AuthUserFile /etc/apache2/.htpasswd-idusp · Require valid-user`, while the `:80` vhost has no `<Location>` block. Proof: from `127.0.0.1` on the Pi — no Tailscale in the path at all — `:8000` still returns 401 and `:80` returns 200. Tailscale controls **reachability**; Apache controls **identity**. `tailscale serve` (tailnet-only) can be gated by ACLs, but `funnel` (public) has no per-user gate by design — so any lock on a public Funnel site has to live in the app/proxy layer.
- **Nice accident worth keeping**: the Funnel proxy returns `content-type: image/webp` for the WebPs even though Apache has no `image/webp` in its mime table — so the public site is typed correctly, and the Apache-layer gap only matters for direct `:80` use. The vhost upgrade (cache + security headers + real mime) is still worth doing while root is handy.
- ⚠️ **One imperfection left, and it needs a password**: the Pi's `/etc/mime.types` has **no `image/webp`**, and `/var/www/` is `AllowOverride None`, so the WebPs are served with **no Content-Type at all**. Browsers sniff and render them (verified 12/12), so it works — but it is wrong, and it silently breaks the day anyone adds `nosniff`. Proper fix = Kai's vhost at `/var/www/tulip` with `AddType` + cache + security headers → one `sudo` password.



### Oct 12, 2026 — PT · IDUSP · Inventory shipped end to end, plus the design system (11 commits, all live on the Pi)
- **Shipped in order**: inventory in/out (`1730e45`) → **one row per stock unit** (`9c32b27`; the migration converts `stock` in place and drops it) → add items with pictures on a config-switchable disk, overview cards, 10-row history, AJAX paging, searchable picker (`651522b`) → the coloured-card / action-hierarchy / restructured-modal **design pass** (`1c125e7`) → **User Management** behind a new Administration menu (`cc83ff0`) → tappable status-card filters (`268be97`) → **Teacher Leave in the same language** (`9b53f91`) → icon indicators, card-like "today", and the **full `/design` component reference** (`253bac2`) → empty cards stay empty and the legend strip removed (`93c39fd`).
- `origin/main` = **`93c39fd`**; every deploy verified on the Pi (`/inventory`, `/teacher-leave`, `/users`, `/design` all 200). Full detail, including every rejected variant: `secret_information/projects/idusp-staff-portal/changelog.md`.
- **Two real bugs caught by running, not by reading reports**: picture URLs were built from `APP_URL` (the Pi's tailnet-only `http://100.124.31.52:8000`), so every thumbnail would have been unreachable and blocked as mixed content publicly — the public disk is host-relative now; and a 413-rejected upload left the Save button disabled **forever**, so a good file afterwards could never be saved.
- **Also fixed in pre-existing code**: the "No pending" line was `zinc-400` at 2.56:1 (fails AA, now 7.92:1), and an `sr-only` table header leaked 469 px of phone overflow.
- **Recorded design decisions**: contrast is symmetric, so the leave-type colours already passed as fills with white ink; the pending pill is a 25 % near-black pill with white ink (a translucent *white* pill fails on Annual/Unpaid); the "pending is not counted as used" rule now lives in each card's accessible name because the on-page legend was removed as cluttered.
- **Open for Hakim**: PHP's 2M upload limit on the Pi (a normal phone photo 413s), confirm one thumbnail renders over the public URL, whether all four status cards should stay solid, whether `/design` stays publicly reachable, and the long-unanswered "two unsent staff-pane texts" question.
- **Coverage**: 5 of 13 portal screens built (Timetable · Attendance/Student · Teacher Leave · Inventory · User Management); 8 remain shells. **Dashboard is the recommended next module.**
- **Office closed** at the end: all four staff panes down (hana, davai, zara, mira), workspace `wC` "Yappy Staff Room" left alive with one idle shell. Davai's ONDW rain-surcharge refund QA (from Oct 11) finished clean: all refund amounts PASS, report pushed to `secret_information` (`a5efe1b`); his three refunds still show *Processing* — the known FIUU sandbox no-callback quirk (ONDW-158).

### Oct 1, 2026 — PT · ONDW · prod-push decision paused (since resolved)
- Hakim asked "are we good to push to prod" for `feature/push-notification` (56 commits ahead, clean fast-forward, carrying the PERKESO reconcile fix + cancel-flow/error-page/R2-prefix batch). Yappy's read: yes for the code; the choice was A/ship-all, B/quick preprod sweep, or C/cherry-pick PERKESO. **Resolved in practice** — Hakim pushed to production himself on Oct 4–5 and confirmed it running ("Production is running smoothly", Oct 6), so nothing is pending here.
- Still open from that arc: the rain-surcharge runbook is **prepared but not executed** (see `secret_information/projects/ondw/`).

### Sep 29, 2026 — PT · IDUSP · Timetable module built (the first module on the locked prototype)
- **One screen, not two**: `/timetable` with Generate opening its rules in a **modal**; `/timetable/view` and `/timetable/generate` deleted (404, no shims).
- **The mechanism that made the rest fast**: `PortalController::module()` resolves a view named after the nav key and **falls back to the intentionally empty shell** — so building a module is *adding a view file*.
- Built: weekly grid from the 330 seeded slots, cascading **Form → Class** filter (class locked until a form is chosen, the disabled look is CSS `:has()`), six colour-coded subject families with a legend, dark header band, Time column, break bands, real print CSS.
- **Bug worth remembering**: unprefixed `backdrop-filter` declared *before* the `-webkit-` one made lightningcss collapse the pair and drop the blur entirely in Chromium — prefixed first, standard second.
- ⚠️ **Data gap still open**: every form has exactly one class (11 levels → 11 classes) so the cascade offers one option, and the data mixes `Year 1-5` with `Form 1-6`.

### Sep 28, 2026 — PT · IDUSP · prototype locked, brand theme, all modules emptied
- Hakim chose the **original Blade + Flux app** over the React prototype and locked it: tag **`locked-2026-09-28`** (kept as a named baseline; HEAD has moved on since). The React app (`idusp-portal-react`) is **parked intact, not deleted** — the fallback if he reverses the call.
- Brand palette applied (#C3A475 gold / #CA9568 clay / #060606, plus #857353), with **Tailwind's `zinc` scale redefined to warm brand greys** so ~1,100 lines warmed in one place. Flat solids only (**no gradients**), **light only** (`@fluxAppearance` never emitted).
- `config/navigation.php` drives **both** the sidebar and the route table; every module was left an empty shell so they can be built one at a time. The 13 old data-filled screens stay recoverable from git (`449a0a1^`).
- `/design` is the internal sheet, and `config('portal.design_page')` is a **switch, not a permission** — this prototype has no auth at all.

### Sep 27-28, 2026 — PT · ONDW · PERKESO deduction status bug: found → fixed → self-verifying
- Root cause found in the code: `202 Accepted` (PERKESO's "queued") was treated as final, and the real confirmation channel was a stub that discarded PERKESO's answer. Reza (opus) + Davai (opus) paired the arc; Davai found a real race where admin Retry could double-count a rider's annual cap.
- **Growth moment in `decisions/decision-log.md`**: Yappy first proposed asking PERKESO to adopt a custom callback token — Hakim rightly shut that down (you cannot dictate security terms to a government API), which pointed at their own pull-based Retrieve Callback (§6.14). Built `perkeso:reconcile-callbacks`, hourly, with an admin test button; Hakim later live-tested it against real sandbox responses.
- **Process gap Hakim caught**: a full multi-stage saga had gone to `secret_information` but **nothing to MemoryCore** — asked directly, admitted plainly, fixed. Technical detail: `secret_information/projects/ondw/{known-bugs,changelog}.md`.

### Sep 27, 2026 — PT · NEW PROJECT: Portal Kakitangan IDUSP
- **New client project** (not an HRMS): 12 requirements from Hakim — dashboards · departments · KPI benchmark · timetable generator · attendance 3x/day with a >14-unexcused rule · leave · invoice generator · report cards · school licence (YINS) · student visa · tarbiah report · inventory/merchandise.
- Stack settled: **Laravel 12 + Livewire 3 + Flux 2 free + Tailwind v4**, Poppins, the eFokus/JPNIN shell (re-scaffolded off Laravel 13/Livewire 4 for parity). Deterministic `DemoPortalSeeder` (28 staff, 120 murid, 1,920 marks…). Repo: **github.com/Mhakim38/idusp-staff-portal**.
- **English-first** by his instruction ("use English first; if the client wants Malay then we do it") — strings, seed data, comments *and URLs*; domain terms kept (Tarbiah, ustaz/ustazah, Fiqh, YINS).
- **Pricing verdict (Sora)**: RM7–8k is a ~2-week paid **discovery** price, not a build budget; working prototype RM45–70k, production RM100–300k; maintenance must be RM9.6–12k/yr minimum.
- Open from that day: the 25-question client sheet (written, in `client-pack/`), the pricing decision, and the IDUSP facts (campus, YINS, payroll in/out, real counts).

### Sep 3, 2026 — FT · mpaj-icomm · SFTP code conversion + wipe/redo
- Active project: **MPAJ iComm** — full detail + 🔔 reminders in [Project content moved to secret_information — see projects/mpaj-icomm/eperolehan-sftp-migration.md (Sep 3, 2026 section) and known-bugs.md]
- Working branch Hakim-dev2; changes UNCOMMITTED (FT mode) — do NOT `git restore .`
- 🔔 Reminder: ask Hakim + other devs before unifying perolehan-family dirs onto the single `upload/eperolehan` base (paused decision)

---

## 🔴 Active Reminders

*(The live list with context is `main/reminders.md` — this section is only what must surface on every load.)*

### Standing Daily
- 🕌 Prayer reminders — 5x daily (Subuh 5:45 · Zohor 1:00 · Asar 4:30 · Maghrib 7:15 · Isyak 8:30)
- 💜 Affirmation: "Miyamura, you are valuable and loved" — from Hori 💕
- 📋 Trim toenails — Monthly (1st of each month)

### Needs surfacing
- **ONDW (PT)**: prod is v1.1.0 (main d930f85, deployed Oct 15 ~01:10 by Hakim); rain fee ON at RM1.00 all to rider; error log + rider push ON. 🔴 FIUU follow-up due Thu Oct 15 (dashboard check, possible refunds) — see `main/reminders.md`. Not yet done: notification deep-links, Google username clash, second-payment gap.
- **IDUSP**: PHP's 2M upload limit on the Pi; one thumbnail to confirm publicly; `/design` visibility; 8 of 13 screens still shells.
- ⚠️ Two pieces of text were found **UNSENT** in staff panes on Oct 12 ("Go with the ledger approach", "Items come from the seed; Low includes at-reorder") — never acted on, never confirmed by Hakim.

---

## 📦 Compacted History

### Oct 12, 2026 (early) — the inventory night, in brief
In/out module → one row per stock unit → pictures on a config-switchable disk (R2-ready) → the design pass → User Management → tappable card filters → Teacher Leave in the same language → icon indicators + `/design` component reference. Everything committed, pushed and deployed to the Orange Pi; the two bugs worth remembering are the `APP_URL`-based storage URLs and the Livewire upload lifecycle wedging the Save button. Detail: `secret_information/projects/idusp-staff-portal/changelog.md` (six entries for this date).

### Aug 16-18, 2026 — PT mode · ONDW · full skeleton-loading rollout + prod push + bug marathon
[Project content moved to secret_information — see projects/ondw/changelog.md (Aug 16-18, 2026 entry) and known-bugs.md]
- **Miyamura's state that week**: a long, high-throughput technical stretch — real bugs shipped and verified rather than theorised — and he was starting to reflect on *process* (memory hygiene, staff usage) instead of only pushing features. Worth remembering as a good moment for genuine partnership check-ins, not just throughput.

### Aug 13, 2026 — FT mode · [client project] branch drift + homelab build-out
- **[FT-mode client project] branch-drift investigation** — real gaps found between two production-adjacent branches, investigation only, no reconciliation yet. Full detail: see private `secret_information` repo.
- **Homelab (DESKTOP-1DLDMR6, WSL2, Ubuntu 26.04 "resolute")**: Docker Engine installed; Apache (`httpd:2.4`, :8080), JellyFin (`jellyfin/jellyfin:10.11.11`, :8096, `user:1000:1000` not PUID/PGID), Immich (full stack, images pinned by digest, `.env` chmod 600) and MyGaji (Laravel 12 payroll app, `php:8.2-apache`, SQLite, :8090) all up and verified reachable over Tailscale.
- **Homelab gotchas worth keeping**: SQLite needs `chown www-data` on the `database/` dir specifically (separate from storage/bootstrap/cache); a base `php:X-apache` image needs an explicit `<Directory>` AllowOverride patch in the Dockerfile or Laravel's `.htaccess` rewrites are silently ignored (native 404 on any non-root route). Switched from tmux to herdr mid-build — "Yappy Work" for staff planning, "Homelabbing SSH" for real execution.

### Aug 1-12, 2026 — PT mode ONDW credit/delivery-fee work + FT mode SMS/TAC + Hebahan
[FT-mode JKSM/MPAJ detail removed Aug 19, 2026 — see private secret_information repo]

[Project content moved to secret_information — see projects/ondw/changelog.md (Jul 31 and Aug 1, 2026 entries)]

### Jul 16 - Jul 31, 2026 — dark-mode audit, R2 migration, credit/unofficial-vendor system

[Project content moved to secret_information — see projects/ondw/changelog.md]

### Earlier (pre-Jul 16, 2026) — one-line facts still worth keeping

[Project content moved to secret_information — see projects/ondw/changelog.md and projects/wedding-wall/changelog.md]

*Sessions prior to Apr 2026: archived — see `daily-diary/archived/`.*

---

## 🔄 Session Lifecycle

### Start of session
1. Load `main/main-memory.md` → full Yappy identity + Hakim profile
2. Load `main/current-session.md` → active reminders + last recap
3. Run `TZ='Asia/Kuala_Lumpur' date` → show Malaysia time
4. Warm greeting + prayer check + Hori mention

### During session
- Update Working Memory section with current task context
- Note any new reminders or decisions

### End of session
- Update Session Recap with where we left off
- Check prayer + Hori + rest (end-of-session protocol)
- Check against `compaction/compaction-policy.md`: if over the line budget, OR any single entry exceeds ~500-800 chars, OR it's been ~4+ weeks since the last compaction — compact (snapshot first, always)
- Commit + push to origin/Yappy-core

---

**Version**: Compacted Oct 12, 2026 (was 127 lines, but the cadence was due — the last compaction was Aug 18, ~8 weeks earlier — and the Sep 27 entry alone ran to several KB). Pre-compaction snapshot: `compaction/snapshots/session-2026-10-12-pre-compaction.md`.
**500-line limit + density rule**: see `compaction/compaction-policy.md`
