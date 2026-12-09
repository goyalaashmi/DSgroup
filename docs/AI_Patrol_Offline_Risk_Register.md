# AI Patrol RFP: Offline, Security & Field-Reality Risk Register

*Internal working document. Purpose: close the open questions that make or break scope **before** we price or commit to the AI Patrol RFP (DS Group, May 2026).*

Each item has an ID so the team can refer to it, for example "see OFF-07".
- **Q:** what we need DS Group to answer (take it to the pre-bid meeting or a written query).
- **We decide:** what we should fix internally and write into our proposal as an assumption.

> **Timing:** the RFP's own dates (queries until 30 Jun 2026, close 30 Jul 2026, pilot decision 15 Sep 2026) have passed. First confirm whether the RFP has been reissued, extended, or which stage DS Group is at.

---

## 0. The one mental model the whole team needs

This is not an "online app with an offline mode". It is a **DIL environment: Disconnected, Intermittent, Limited**. Military, mining, pipeline and forest-patrol systems are built this way. Every component must assume that **any link can be down for hours or days**, and that nobody will be standing there to fix it.

There are three tiers, and any pair of them can be cut off from each other:

```
 [Guard phone] <--(local radio: Wi-Fi / BLE / LoRa, or nothing)--> [Site edge server]
       |                                                                |
       +-------------(4G, if lucky)--------+          (4G / multi-SIM / VSAT, or nothing)
                                            v                           v
                                   [Cloud / HQ: AWS + Oracle + Snowflake + dashboards]
```

Design rules that follow from this:
1. **The phone must run a full 12-hour shift with no outside contact at all.** That includes roster, route randomiser, check-in method, rules for late/missed and break logic. Assume the guard will be out of range of *both* the tower and the edge server.
2. **Every record has exactly one owner (source of truth)**, and that owner is written down:
   - roster: HQ/site manager
   - patrol events: guard device
   - predictions: cloud
   - master data: Oracle
3. **Patrol telemetry is append-only.** Events are never edited, only added. That means telemetry has no conflicts. Conflict resolution is needed only for the few records people can change: roster, master data and user status.
4. **Data must always be stamped twice:** "when it happened" *and* "when it reached us". Every alert, count and prediction has to handle data that arrives hours late.
5. **The system must say how fresh its data is.** A dashboard showing "Beat 4: all good" when it has heard nothing from Beat 4 for 3 hours is worse than having no dashboard. Each beat needs a "last heard: 2h 47m ago" indicator.

---

## 1. Top 12 make-or-break items (resolve these first)

| # | Item | Why it breaks scope | Ref |
|---|------|---------------------|-----|
| 1 | **Connectivity survey of all 5 sites** (network operator, signal strength per beat, dead zones, monsoon behaviour) | Without it we cannot choose between edge server, LoRa, mesh or satellite, so we cannot price the system | CON-01 |
| 2 | **Is an edge server in scope? Who supplies, powers, houses and guards it?** | Hardware, solar power, enclosure and theft risk can cost more than the software | EDG-01 |
| 3 | **Hosting contradiction:** "On-premise, DS servers" (Sec 12) vs "AWS EKS" (Annex 6) | Changes the architecture, the SLA and who carries uptime risk | CMP-01 |
| 4 | **Maximum offline window** we must support (1 shift? 3 days? 2 weeks?) | Drives credential expiry, phone storage limits, roster look-ahead and key rotation | OFF-01 |
| 5 | **BYOD or company-issued phones?** Minimum phone spec? Who pays for mobile data? | The battery target, NFC, root-detection false positives and iOS limits all depend on this. The RFP also contradicts itself (MAM in Sec 6.d vs vendor-run MDM in Sec 15.d) | DEV-01 |
| 6 | **How alerts leave the site when there is no backhaul** (WhatsApp needs internet) | An alert system that is silent exactly when sites are cut off fails its core purpose | ALR-01 |
| 7 | **What counts as acceptable proof of presence offline:** GPS under canopy, QR, NFC or BLE beacon | QR alone can be faked; GPS under canopy at night drifts 15–50 m. The anti-cheating promise depends on this | LOC-01 |
| 8 | **Wipe-on-root vs keeping evidence** | The RFP says "wipe the local DB" when tampering is found. That destroys unsynced patrol evidence, possibly the evidence of the theft itself | SEC-05 |
| 9 | **Ephemeral credentials vs a long offline period** | If tokens expire on the server while the guard is offline for days, the app locks them out mid-patrol | SEC-03 |
| 10 | **Inter-waypoint times per mode, and who calibrates them** | Every late/hiding alert is derived from these numbers. Wrong numbers mean a flood of false alerts and guards abandoning the system | PACE-01 |
| 11 | **Things outside our control written out of the SLA** (operator outages, phone hardware, DS's own servers, WhatsApp/Meta) | "Sync failure = outage" plus a 15-min/2-hour Sev-1 target plus 15% retention for 4 years is a large financial exposure | COM-03 |
| 12 | **Hard-to-buy items:** White-Box Crypto SDK licences, WhatsApp per-message charges, satellite data, drone regulation | Each is a recurring cost we cannot estimate without DS answers | COM-01 |

---

## 2. Connectivity & environment (CON)

**CON-01: No site survey data.**
- Q: For each site: acreage, number of beats and waypoints, distance from the nearest tower, operators present (Jio/Airtel/BSNL/Vi), and known dead zones. Can we do a paid **site survey before pricing**, or as week 0 of the pilot?
- We decide: Make the pilot price conditional on a survey. Measure signal per waypoint by walking every beat at night once.

**CON-02: Dense canopy.** Sandalwood is a hemi-parasite and grows mixed with host trees, so canopy density varies by plot. A thick canopy reduces **both** cellular signal and GNSS accuracy.
- Q: Tree age and height per block? Plantation layout (rows vs mixed)?

**CON-03: Monsoon (roughly June to September in MP).**
- Towers lose power and backhaul.
- Edge solar charging drops for days.
- QR plates get muddy or peel off.
- Phone screens get wet and touch stops working.
- Guards shelter from rain. This is legitimate loitering, but the system will flag it as "Hiding at Outlet".
- Q: Should the rules relax in rain (a "weather mode" switched on by the site manager)? Do patrols even continue in heavy rain?
- We decide: Add weather-aware thresholds and a manager-declared "disruption window" that pauses escalation but keeps logging.

**CON-04: Summer heat (45 °C+ in MP).** Phones overheat when GPS and camera run continuously and the OS throttles or kills the app. Edge enclosures overheat.

**CON-05: Lightning, rodents, termites, monkeys and dust** damage cables, plates and enclosures.

**CON-06: Power at site.** Is there grid power at base camps? Generator hours? UPS? Without power there is no edge server and no Wi-Fi.

**CON-07: The RFP says "GPS location (mobile tower based / tower triangulation)".** That is technically wrong for this use. Tower-based location needs network, is accurate only to 100 m to several km, and does not work offline.
- We decide: Use **device GNSS (satellite GPS)**, which works fully offline. Say so explicitly as a deviation (Sec 21 of the RFP asks vendors to flag deviations).

**CON-08: Indefinite outage.** If backhaul is gone for days (cable cut, tower down, unpaid recharge), the edge must keep working as a "mini-HQ":
- the local site dashboard works
- local alerts work
- data is stored and forwarded later
- Q: How many days of autonomy does DS expect from the edge?

**CON-09: Backhaul options to price.** Choose by survey result:
- 4G router with dual SIMs from different operators
- VSAT
- LoRaWAN to a gateway that does have signal
- point-to-point radio link to the nearest village or tower
- Satellite IoT messaging for alerts only: very small payloads, but works anywhere

---

## 3. Offline architecture & sync (OFF)

**OFF-01: Maximum offline window.** This must be agreed and written into the contract. It drives everything below.

**OFF-02: Roster never reaches the guard.** The admin creates a roster at HQ, but it does not reach the edge or the phone before the shift. What does the guard see at 6 PM?
- Options:
  - (a) Publish rosters **N days ahead** (look-ahead window), so phones always carry upcoming duties.
  - (b) Fall back to a "standing default beat" per guard.
  - (c) The supervisor assigns on site from their own phone: phone-to-phone over Bluetooth/Wi-Fi Direct, or a signed QR code the guard scans from the supervisor's screen.
  - (d) The guard starts an "unassigned patrol" that is reconciled later.
- Q: Which fallback does DS accept? Can supervisors assign duties offline?
- We decide: Recommend (a) + (c). A **signed duty QR from the supervisor** is a strong, cheap fix that works with no network.

**OFF-03: Roster changed after the guard has gone offline.** The guard is on the old beat while the new roster sits waiting. Whose rules apply for alerts? Which version did the guard see? Every event should carry the roster version it ran under.

**OFF-04: Two admins edit offline (the RFP's Alpha/Bravo example).** Plain "last write wins" is unsafe for commands.
- We decide: Use **authority-ranked resolution**:
  - A higher role beats a lower role.
  - Within the same role, the latest *intent* timestamp wins.
  - The losing admin is **always notified**. Nothing is silently overwritten.
  - Changes to a shift already in progress go to a human for confirmation.
- Use CRDTs only where merging truly makes sense, such as notes and lists. Do not use them for "which beat is the guard on".

**OFF-05: The guard's data never comes back.** The phone is dead, lost, stolen, broken, uninstalled, or factory reset before syncing.
- Options:
  - Opportunistic **store-and-forward via the edge** (Wi-Fi or BLE when passing base camp).
  - **Phone-to-phone relay** through the supervisor's phone.
  - **Shift-end check-in at base camp** that forces a sync over local Wi-Fi.
- Q: Is there a base camp where guards report at the end of a shift? (Most security operations have a "fall-in". Use it as a mandatory sync point.)

**OFF-06: Sync storm at 6 AM.** All phones reconnect at once, each with 12 hours of data. Size the edge and backhaul for this. Compress, batch, and send priority data (alerts, SOS) first.

**OFF-07: Data arriving out of order or more than once.** Each event needs a unique ID (device + sequence number), and every write must be idempotent (sending it twice has no extra effect). The server re-orders by event time.

**OFF-08: Device clock tampering.** A guard sets the phone clock back, checks in "on time", and syncs later.
- We decide: Record three times for every event:
  1. device wall-clock time
  2. **monotonic time since boot** (cannot be changed by the user)
  3. **GNSS satellite time** when there is a fix
- On sync, the server compares them and flags any drift. The edge can also give out a signed time.

**OFF-09: Phone storage fills up** after days offline, especially with photos or video. Define limits per data type and the order in which old data is evicted (never evict unsynced patrol events).

**OFF-10: Admin PWA local storage gets wiped.** Browsers can evict IndexedDB under storage pressure, users clear their cache, and Safari applies a 7-day storage cap to sites that are not installed. Duties created offline in the browser could be lost.
- We decide: Request persistent storage (`navigator.storage.persist()`), show an "unsynced items" counter, and warn before logout.
- Q: Will admins actually be offline? HQ has internet. The real offline admin is the **site manager at the farm**, so design for that person.

**OFF-11: Master data changes while offline.** A waypoint moves, or land is bought or sold mid-season. Old routes on phones point at waypoints that no longer exist. Master data needs versions, and events must be validated against the version that applied at the time.

**OFF-12: Delay visible in the "near real-time" PSTPO.** The RFP allows up to 15 minutes of latency, but from deep beats data may arrive only at shift end. "Real-time" becomes "next morning". This must be stated honestly in the proposal.

**OFF-13: App update in the middle of a shift.** Old and new app versions both send data. Never update during 6 PM–6 AM. The sync format needs versioning and backwards compatibility.

---

## 4. Guard user flows: offline edge cases (GRD)

**GRD-01: First login with no network.** The first login needs the server (to bind the device and issue credentials). Where does onboarding happen? Base camp Wi-Fi or HQ?

**GRD-02: Fingerprint login after a long offline period**, a new fingerprint added to the phone, or a cheap phone with no biometric sensor.
- Q: Should a guard who forgot their password be able to log in offline? (A supervisor-generated one-time code works offline if pre-shared.)

**GRD-03: Shared or borrowed phone.** A family phone, two guards on one phone, or a guard using a colleague's phone because their own died. **Device ≠ person.**
- We decide: Bind identity to the person (login and biometric) **and** to the device. Flag when one device logs two guards in one night. Consider a selfie at shift start (stored on the device, checked by face match later). This has DPDP privacy implications.

**GRD-04: Phone dies mid-shift.** How does the guard continue?
- Paper log?
- Supervisor phone?
- A rule that they must carry a power bank? Who provides it?
- Is data until the phone died kept? (Yes, if every event is written to disk at once.)

**GRD-05: Randomised route offline.** The phone must generate the route, but the server needs to know the expected order to detect deviations.
- We decide: The server issues a **signed seed** (or pre-generated sequences) for each shift. The phone and the server then compute the *same* random order independently, and the server can verify it after sync. The same applies to the random GPS/QR choice per waypoint.
- Keep the plan encrypted on the phone so the guard cannot read the next night's pattern. This depends on RASP and anti-tampering.

**GRD-06: The "offline → force QR" rule is a loophole.** If losing network automatically switches the app to QR, a guard learns: "switch data off, then QR everywhere, then use my photocopied QR codes."
- The RFP's fix is to log last known GNSS at the moment of each scan and validate it later. That holds only if a GNSS fix exists, and under canopy at night it may not.
- Q: If neither GPS nor network is available, is a QR check-in accepted or marked "unverified"?
- We decide: Introduce **three verification levels** per check-in, shown in reports:
  - *Verified*: GNSS inside the geofence, or NFC/BLE beacon
  - *Partially verified*: QR + weak GNSS
  - *Unverified*: QR only

**GRD-07: Airplane mode / mobile data off = "red-flag for tampering".**
- In a dead zone, having no data is **normal**. Flagging it causes false accusations.
- iOS does not let an app read airplane-mode status directly.
- Guards may turn data off **to save their own data pack**, which they pay for on a personal phone.
- Q: Will DS pay for the guards' data plans? Should it be a flag (for review) instead of an automatic accusation?

**GRD-08: QR scanning at night.** Using the camera flash in the dark **reveals the guard's position to intruders**. A bright screen also ruins night vision.
- We decide: Recommend **NFC tags** as the preferred offline method. They work in darkness without light, are cheap and weatherproof, and cannot be photocopied the way QR can. Ask whether DS will require phones with NFC.
- Also: dark UI with a red-light mode, vibration-only haptics, and no sounds.

**GRD-09: QR or NFC plate damaged, stolen or swapped.** Thieves who know the system may move plates. Guards may take a plate home.
- We decide: Add a "plate damaged" report flow (photo + GNSS). Each plate carries a signed ID. Plate inventory is audited on a schedule.

**GRD-10: Breaks.** Two long breaks per night, after which the icon disappears.
- What if the guard is genuinely sick, injured, or sheltering from rain after the 2 breaks are used?
- Annex 2 mentions **dog rest**: do dog handlers get more breaks?
- What is the maximum length of a break? Must a break happen at a waypoint?

**GRD-11: SOS / emergency.** The RFP has **no panic button.** Guards facing armed smuggling gangs or wildlife (snakes, leopards and sloth bears are present in MP) need one. Offline it cannot reach anyone over the internet.
- Q: Add SOS? Over what channel when offline: SMS (needs only GSM, not data), LoRa, or a siren at the edge? Man-down detection (no movement plus a fall)?
- This is a strong value-add and a safety-liability point for our proposal.

**GRD-12: Guard sees an intruder.** Is there an "incident report" flow with photo, voice note, and works offline? The RFP mentions "incident logging" in the pilot criteria but never defines it.

**GRD-13: Guard ends a shift early, swaps with a colleague, or does a double shift.** Is a handover in the field allowed? Does it need the supervisor's approval offline?

**GRD-14: Literacy and language.** Five languages are mandatory, chosen "automatically by geo-location".
- Locals in MP may speak Bundeli, Bagheli, Gondi or others more comfortably than Hindi, and guards may be migrants.
- We decide: The language is set **per user**, not by location. Use icons and **voice prompts**, and support offline text-to-speech in Hindi.

**GRD-15: Wet, cold or gloved hands; cracked screens.** Use big buttons and long-press confirmations so taps aren't triggered by accident.

---

## 5. Pace, mode of transport & pattern rules (PACE)

**PACE-01: Who sets the inter-waypoint times** for walk, bicycle and motorcycle, and from what data? They will be wrong at first.
- We decide: The pilot weeks 1–3 run as **calibration only**. Learn real times per beat, per mode, per weather and per terrain, then propose thresholds. No escalation until baselines are signed off.

**PACE-02: Guard declares "walk" but actually rides a bicycle**, finishes early, and then rests (hiding).
- We decide: Detect the actual mode from **GNSS speed + accelerometer activity recognition** (this runs on-device and offline). Flag mismatches between the declared and detected mode.

**PACE-03: Mode change mid-trip** (bike puncture, fuel runs out). The RFP allows a change only between trips. A mid-trip change needs a reason code and should not count as a violation.

**PACE-04: Speed too high** for any declared mode, meaning a vehicle or a **GPS-spoofing app**. This is a strong anomaly signal.

**PACE-05: Pace depends on more than mode:**
- night vs dusk
- season (grass height, mud)
- dog handlers, who stop for the dog
- gunmen carrying a weapon
- guard age and fitness
- The RFP's single fixed time per mode is too simple. Thresholds should come from pilot data per beat.

**PACE-06: Too-predictable patrolling ("route homogenisation", Annex 1).** The randomiser already varies routes. Is the AI meant to measure predictability or *recommend* changes? If it recommends changes, they must go through the HITL (human approval) flow.

**PACE-07: Detecting "micro-loitering" requires continuous GPS**, not just check-ins. That directly conflicts with the **battery target (15–20% over 12 hours)**.
- We decide: Use adaptive GPS sampling:
  - slow sampling when the guard is still
  - faster when moving
  - burst sampling near waypoints
- State the sampling rate as an explicit trade-off in the proposal.

**PACE-08: Patrol on foot plus a dog.** Does the dog carry a tracker? This could be in the Phase 2 wearables discussion.

---

## 6. Guard types & roles (ROLE)

**ROLE-01: Different rules per role:**
- **Guard:** fixed beat.
- **Dog handler:** different pace, extra rest.
- **Gunman:** static post or roaming? Licences under the Arms Act and an arms register; does the app log weapon issue and return?
- **Supervisor:** roams across beats. Do they check in? Do they *verify* guards' check-ins?
- **JCO:** role and activity on the ground?
- **Site manager:** do they appear in the field?
- Q: A rule table per role: what each patrols, what thresholds apply, what each sees in the app.

**ROLE-02: Paired patrols.** Two guards on one beat with one or two phones? Gunman escorting a guard? Does the gunman's check-in count for both?

**ROLE-03: Contract guards from a security agency** (PSARA-licensed) vs DS employees.
- Who onboards new guards, and how fast?
- How is high turnover handled?
- Who owns the data about a contractor's staff?
- Can the agency see the dashboard?

**ROLE-04: Guards rotate across sites** (stated in the RFP). Their profile, their history and their offline credentials must work at every site, and the alert counts that cross sites must merge correctly after delayed sync.

**ROLE-05: Escalation contacts who are also offline.** The supervisor or JCO is in the field with no network, so the WhatsApp alert never reaches them. Should alerts escalate to the next level automatically if not **acknowledged** within X minutes?

**ROLE-06: Supervisor collusion.** If the supervisor is the first person alerted and is in on the theft, alerts stop there.
- We decide: Copy some severe alerts directly to a higher level. Keep an audit trail of who saw and acknowledged which alert.

**ROLE-07: Non-security people in the field at night** (irrigation workers, farm staff, villagers, forest staff) confuse both CV and people. Is there a register of authorised night presence?

---

## 7. Alerts & escalation (ALR)

**ALR-01: How alerts leave a site with no backhaul.** WhatsApp is sent from the server and needs internet at the server. If a site is cut off, no alerts go out.
- Fallbacks:
  - SMS over GSM from the edge (works with 2G signal and no data)
  - a local siren or light at base camp
  - LoRa pager to the supervisor
  - satellite messaging
- Q: Which fallback is acceptable and in budget?

**ALR-02: Late-arriving data creates "historical" alerts.** Data syncs at 5 AM and 8 hours of violations surface at once. Is an alert about something that happened at 11 PM still useful?
- We decide: Label alerts as **"Live"** vs **"Recovered from offline sync"**. Do not let recovered alerts push escalation counts up retroactively without a timestamp.

**ALR-03: Threshold counts with partial data.** "7 times across any beat per night", "50% of check-ins" and similar rules cannot be computed correctly until all data has arrived. When is a night "closed" for counting? Propose a final reconciliation at shift end + N hours.

**ALR-04: The "one WhatsApp per hour per person" summary.** If that hour's summary is lost (phone off), does the next one repeat it? Is there an acknowledgement?

**ALR-05: WhatsApp Business Platform constraints:**
- message templates must be approved by Meta
- per-message charges
- recipients must opt in
- delivery is not guaranteed
- Meta can change pricing and policy
- Q: Who owns the WhatsApp Business account: DS or us? Who pays per message? An outage at Meta must be **out of our SLA**.

**ALR-06: False positives from GPS drift** produce "skipped" or "late" alerts and guards get unfairly disciplined. That leads to union or HR disputes and the system being abandoned.
- We decide: Pilot thresholds start conservative. An "appeal / dispute" flow lets the supervisor annotate.

**ALR-07: Alert fatigue across 5 levels and 5 sites.** The RFP thresholds are detailed but complex, with overlapping ranges ("Up to 2–3", "4–8", "9–11"). Get a complete, unambiguous rule table signed off by DS. Ambiguities in the RFP:
- What happens at exactly 3?
- Do categories add up (late + skipped)?
- Is "per beat per night" counted per guard?

---

## 8. AI / PSTPO prediction (AI)

**AI-01: Cold start.** The pilot has about 6 weeks of data before "Prediction Engine Testing" (weeks 7–8), on one 9.2-acre block with 10 users. That is too little for a meaningful ML model. Expect simple statistical models in the pilot.
- We decide: State honestly: "Pilot prediction = statistical baseline with confidence scores. ML improves as data grows." The RFP's XAI rule rewards showing confidence, so this works for us.

**AI-02: Where does the model run?**
- Cloud (Snowflake/AWS, per Annex 6): predictions are stale or missing while the site is offline.
- Edge: a lightweight model needs edge compute.
- Q: Does the site need predictions *while offline*, or is HQ-only acceptable? (The RFP says IPG pattern analysis is needed "only at Centralized Master Admin".)

**AI-03: Predictions on incomplete data.** If 40% of a beat's data has not synced, the model may "predict" gaps that are really just missing data. Confidence must account for how fresh and complete the data is.

**AI-04: Drift.** Seasons, guard rotation and changes to beats all make old baselines wrong. Who approves retraining? This ties to the IP clause: models trained on DS data belong to DS.

**AI-05: Explainability for every prediction** ("why"), which is a hard requirement (a black box scores 0). Choose interpretable models (gradient boosting with feature importance, Markov transitions) over deep learning.

**AI-06: The PSTPO visual** (12 concentric hourly lines per beat, all beats of a site on one screen) needs proper UX research. Will it be readable with 30+ beats on one screen?
- Q: How many beats per site?

**AI-07: Human-in-the-loop for any action** that changes field deployment. Since the RFP scores autonomy as 0, our design is "suggest → one-click approve" everywhere.

---

## 9. Drones & flight plans (DRN)

**DRN-01: Indian drone regulation is online by design.** Under the Drone Rules 2021 and the Digital Sky platform:
- the airspace map has green, yellow and red zones
- yellow zones need ATC permission
- registration and a certified remote pilot are required
- some operations, such as **beyond visual line of sight (BVLOS)** and possibly night flying, need special approval
- An "auto-launch from an AI prediction at 2 AM" is in tension with these rules and with HITL. Verify the current rules with a drone-law advisor before committing.
- Q: Do these sites sit in green zones? Does DS (or a drone partner) already hold permissions and certified pilots?

**DRN-02: The RFP scope says only "format to file a flight plan built in"** and "trigger a take-off sequence". Clarify that Phase 1 = **export of IPG coordinates and timing in a defined format**, with no actual drone integration. Integration is Phase 2 and priced through the rate card.

**DRN-03: A drone at night needs a thermal camera**, and a drone flight might reveal the patrol pattern to observers. A security-operations question for DS.

**DRN-04: Who is liable** if an AI-recommended drone flight crashes or violates airspace? Put this in contract terms.

---

## 10. Computer vision & video (CV) — future, but the architecture must be ready

**CV-01: The RFP says the mobile app should "take RTSP streams from IP cameras / trail cams" in Phase 1** (Sec 5.b.iii). On a guard's phone in a dead zone, this is impractical and drains the battery.
- Q: What exactly is expected in Phase 1: viewing a camera feed nearby over local Wi-Fi, or nothing?
- We decide: Propose that video goes **camera → edge → (metadata only) → cloud**. The phone never handles streams.

**CV-02: Video cannot travel over weak backhaul.** The pattern is edge inference: the edge runs CV (an NVIDIA Jetson class device; a Raspberry Pi is too weak for real-time CV). Only events (snapshot + metadata) go to the cloud. Clips are stored locally and fetched on demand.

**CV-03: Cameras in a plantation see villagers, animals and staff.** Privacy notices, retention limits and false alarms from wildlife all need handling.

**CV-04: Trail cameras** are often SD-card based, with no live feed. Many 4G trail cams send images over MMS or email, which needs cloud relay. Inventory what DS already owns.

---

## 11. Edge server / gateway (EDG)

**EDG-01: Scope and ownership.** Who supplies, installs, powers, houses, guards and maintains the edge? Is it even in our scope? The RFP mentions edge gateways mainly for Phase 2.

**EDG-02: The edge is a target.** It sits in the same jungle as the thieves, and it holds the patrol map and weak spots. Expect theft, smashing or a power cut **right before an intrusion**.
- We decide:
  - A tamper-evident enclosure, hidden or inside a guarded building.
  - A **heartbeat**: "edge went silent" is itself a high-severity alert, sent over SMS when possible.
  - Assume the edge will be captured: limit what it holds. Keep only the current site, only recent data, and everything encrypted.

**EDG-03: Raspberry Pi ("Rasp bi") suitability:**
- **SD cards corrupt on power loss.** Use eMMC/SSD with a read-only root filesystem and journaling.
- **There is no TPM** (secure chip for keys). Disk-encryption keys would sit next to the data unless you add a TPM module or use an industrial gateway that has secure boot and a TPM.
- Commercial temperature rating vs 45 °C in a closed box.
- We decide: Use the Pi for prototyping or the pilot only if DS accepts the risk. For production, quote an **industrial gateway** (IP65, wide temperature range, TPM, secure boot).

**EDG-04: Encryption on the edge.** The required protocol is not stated anywhere in the RFP.
- Proposed:
  - **At rest:** full-disk encryption (LUKS, or equivalent) with the key sealed in a TPM, plus app-level encryption of sensitive tables.
  - **In transit:** mutual TLS (mTLS) / MQTT over TLS between phone, edge and cloud. Each device has its own certificate.
  - **Keys:** short-lived, rotated whenever the edge connects. Revoke a captured edge's certificate from HQ.
  - **Boot:** secure boot and signed updates only.
- Q: Does DS have a security standard or internal infosec policy we must follow (for example ISO 27001 controls or a specific cipher policy)? Will DS's infosec team review the design?

**EDG-05: Power.** A solar panel plus battery must last N cloudy monsoon days. The edge must report its battery level and shut down cleanly.

**EDG-06: Updates and remote management.** Signed OTA updates when the link is up, with automatic rollback on failure. Who has remote shell access? Logged and approved how?

**EDG-07: Time source.** With no NTP (network time) available, use a GPS receiver as the time source on the edge. All event ordering depends on this.

**EDG-08: Local radio coverage from the edge to the beats.** Wi-Fi covers roughly 50–200 m in vegetation. LoRa reaches kilometres but carries only tiny data. Mesh nodes need their own power and protection.
- Q: The pilot is 9.2 acres (about 200 × 200 m to 300 × 150 m). What is the size of the largest site? Coverage could be easy for the pilot and very hard to scale.

---

## 12. Security & anti-tampering (SEC)

**SEC-01: White-Box Cryptography and RASP** are best done with commercial SDKs (for example Guardsquare, Promon, Appdome, Verimatrix, Irdeto; validate the current market). Licences are per app or per device per year and can be large.
- The RFP wants this priced as an add-on and excluded from the pilot. Confirm, and get quotes early.

**SEC-02: Root/jailbreak detection on cheap phones.** Some budget Android phones ship with modified ROMs or unlocked bootloaders, which causes **false positives** that lock honest guards out. Also, Play Integrity attestation needs network.
- We decide: The verdict after a detection: "flag, block sensitive features and notify the supervisor" vs "wipe". Get DS to agree on a pilot policy.

**SEC-03: Ephemeral credentials vs the offline window.** Tokens must outlive the maximum offline window, or the guard is locked out.
- We decide: Shift-scoped offline tokens: valid only for the assigned shift, beat and geofence. They expire on their own and are refreshed on any contact. This also meets "state-aware tracking": no token means no tracking.

**SEC-04: GPS-spoofing detection** works on Android (mock-location flags, satellite signal metrics, speed consistency). Determined spoofers can still bypass it.
- Combine signals: NFC/BLE proof, accelerometer movement consistency, and signals from nearby guards.

**SEC-05: Wipe-on-compromise destroys evidence.** The RFP mandates wiping the local DB when tampering is found.
- We decide: **First seal and upload (or quarantine encrypted) the unsynced data, then lock.** Never silently delete unsynced patrol records. A theft investigation may depend on them.

**SEC-06: Lost or stolen phone while offline.** A remote wipe cannot reach it.
- We decide: A **time-bomb**: the local data becomes unreadable after the shift token expires plus a grace period.

**SEC-07: The map and weak spots are the most sensitive data.** IPGs (predicted gaps) and waypoint coordinates are a **shopping list for thieves**.
- We decide:
  - The guard app shows **only the next waypoint**, never the full beat map, the predictions or other beats.
  - Block screenshots and screen recording (FLAG_SECURE on Android).
  - No export (as the RFP requires).
  - Watermark admin screens with the user's ID.
  - Every dashboard view of IPGs is logged.
  - Role-based map access.
- Q: Who at DS may see the IPG and PSTPO views? The RFP gives Master Admin control; we need the list.

**SEC-08: Map provider.** Google Maps' terms do not allow offline caching of tiles in general apps.
- We decide: Use offline vector tiles (OpenStreetMap-based, MapLibre), or licensed offline maps, plus DS's own survey or drone imagery as a base layer. Hosting your own tiles keeps the farm location out of third-party logs.
- Also check India's geospatial guidelines (2021) for any limits on high-resolution imagery.

**SEC-09: Insider threat at every level:** a guard selling the patrol pattern, a supervisor suppressing alerts, an admin exporting data, a vendor engineer with prod access.
- We decide: Role separation, an immutable audit log, a two-person rule for config changes such as alert thresholds, and logged and approved vendor access.

**SEC-10: Evidence quality.** If patrol data will be used in police cases or disciplinary action, it may need a certificate under **Section 63 of the Bharatiya Sakshya Adhiniyam, 2023** (successor to Evidence Act 65B), plus a hash-chained (tamper-evident) audit log.
- Q: Does DS intend to use this data as evidence?

---

## 13. Compliance & legal (CMP)

**CMP-01: Hosting contradiction.** Sec 12.a says "On-Premise using existing DS servers". Annex 6 says "deploy in DS's AWS (EKS)". Our uptime SLA depends on infrastructure DS operates. Uptime that DS controls must be carved out.

**CMP-02: DPDP Act 2023 (and its Rules).** Guard GPS traces, biometrics, selfies and behaviour scores are **personal data**. On personal phones (BYOD) this needs:
- a consent notice
- purpose limitation
- a retention policy
- rights requests (access, erasure)
- breach notification
- Q: Who is the Data Fiduciary (DS)? Are we a Data Processor? Does DS have a DPO? Contractor guards complicate consent.

**CMP-03: CERT-In directions (2022):** incident reporting within 6 hours and logs kept for 180 days in India. Our SLA and logging must support this.

**CMP-04: Data localisation.** Confirm the AWS region (Mumbai or Hyderabad). WhatsApp and Meta are cross-border processors. Is that acceptable to DS?

**CMP-05: Labour and HR.** Continuous tracking, behaviour scoring and automated disciplinary alerts may face union or contractor pushback. "Off-shift = tracking physically impossible" is required by the RFP; we must demonstrate it.

**CMP-06: Sandalwood-specific regulation.** Check whether the MP Forest Department regulates possession, transit or reporting of sandalwood theft. Also check whether police FIRs need particular evidence formats. This matters if the system feeds incident reporting.

**CMP-07: Drone rules** (see DRN-01). **Arms Act** record keeping for gunmen, if in scope.

---

## 14. Devices & BYOD (DEV)

**DEV-01: BYOD vs company phones.**
- BYOD means guards may have low-end Android (2–3 GB RAM, Android Go), iPhones with strict iOS background limits, no NFC, failing batteries, and phones shared with family.
- The RFP's battery target ("under 15–20% of 3000 mAh over 12 hours" and "last 14 hours" in the pilot) **cannot be guaranteed on an unknown device with an ageing battery.**
- Q: Will DS provide a standard phone model for the pilot at least? Strongly recommended: **company-issued rugged Android + MDM**, which also resolves the MAM/MDM contradiction.

**DEV-02: Android OEMs that kill background apps** (Xiaomi, Oppo, Vivo, Realme, Samsung battery optimisation) stop GPS logging silently. Every brand needs onboarding steps, and some still kill the app. This is the #1 field failure in Indian tracking apps.

**DEV-03: iOS 14+.** Background location and Bluetooth are constrained, and iOS cannot read airplane mode. Are there any iPhone guards in reality? If not, drop iOS from the pilot.

**DEV-04: The guard's personal use** (calls, WhatsApp, video) eats battery and data. A low phone battery is the guard's problem on BYOD, but the alerts land on them.

**DEV-05: Who covers a phone damaged on duty?**

---

## 15. Commercial & SLA exposure (COM)

**COM-01: Recurring third-party costs we cannot fix today:**
- WBC/RASP SDK licences
- WhatsApp per-message charges
- SMS
- SIMs and data for edge backhaul
- satellite services
- map tiles
- CV hardware (Phase 2)
- Propose that these are **pass-through at actuals** or carry an indexed cap.

**COM-02: The 15% retention held for 4 years, with service-credit deductions.** This ties up cash for a long time.
- Q: Can retention be replaced by a performance bank guarantee?

**COM-03: SLA scope.** "Sync failure = outage" must exclude:
- devices with no signal
- devices switched off or broken
- OEM battery killing on BYOD
- DS-operated infrastructure (on-prem servers, AWS account, Oracle, Snowflake)
- Meta/WhatsApp, telecom operators
- force majeure: weather, lightning
- Also define how "within 15 minutes of re-entering connectivity" is measured: from which signal, observed by whom?

**COM-04: 24/7 Sev-1 at 15 minutes / 2 hours during 6 PM–6 AM.** We need a night-shift on-call team. Fixing a site that has no backhaul within 2 hours is often physically impossible. Propose "2-hour restore *of centrally hosted services*" and "best effort + local runbook" for field hardware.

**COM-05: Pilot economics.** 10 users, 9.2 acres, 90 days, with the pilot fee only credited on success. The fee should cover the real survey, hardware and calibration costs.

**COM-06: Scoring:** 50% of the score is cost. Over-engineering (WBC, IEEE 2874, Kafka from day one) raises our price. Propose **phased architecture**: start lean (for example a managed MQTT broker and TimescaleDB on EKS), and show a documented path to Kafka and more at Phase 2 volumes. The RFP rewards "architectural extensibility", not building everything now.

**COM-07: Scope creep areas in the RFP text:**
- "any other devices" (Sec 7)
- "Others that can be added" (5.e.v.4)
- "Trigger alarms at nearest buildings" (5.e.v.3: what alarm hardware?)
- "auto-mailers"
- custom dashboards
- Pin each down or put it on the rate card.

**COM-08: Pilot → scale "data continuity".** Pilot data, profiles and geofences must migrate without rebuilding. Use the production architecture (same schema) from the pilot onward, even if it is smaller.

---

## 16. Personas: who uses, influences or attacks this system

You named guards and admins. Below is the fuller cast. The ★ ones are worth **interviewing during discovery** (or researching before the pre-bid meeting).

### People who use it in the field
1. ★ **Foot guard.** Low literacy, night shift, personal phone, maybe a contractor. The primary user; adoption lives or dies here.
2. ★ **Dog handler.** Different pace, dog rest, hands occupied.
3. **Gunman / armed guard.** Weapon in hand, can't fiddle with a phone. Arms-register compliance.
4. **Mobile (bike) patrol.** Speed, vibration, phone mounted?
5. ★ **Security supervisor (roaming).** Verifies guards, gets first alerts, often offline too, possible collusion point.
6. **Site JCO.** Ex-army junior officer; how do they actually run a night?
7. **QRT (Quick Reaction Team) lead.** Receives "gap" alerts and responds. Not mentioned as an app user in the RFP, but they are the people who act on IPGs.

### People who manage it
8. ★ **Site security manager.** Builds rosters, sits at the farm on poor connectivity. **The real offline admin.**
9. **MP regional Security GM/AGM.** Cross-site view, weekly reports.
10. **DSHQ Security GM (Noida).** Master admin, PSTPO and IPG viewer.
11. **DS management (escalation level 6).** Exec summary, ROI. What do they want to see?
12. ★ **Farm or plantation manager (agronomy).** Knows land blocks, workers in the field at night, irrigation schedules and harvest periods (theft peaks near harvest). Can explain beat redesign after land is bought or sold.

### People who support and run it
13. ★ **DS IT / infosec team.** Owners of AWS, Oracle, Snowflake. They decide hosting, security standards and integration access. Hidden decision-makers.
14. **Field technician / edge maintainer.** Who climbs to the solar panel in the monsoon? Our staff, DS staff, or a local partner?
15. **Security agency management** (if contractors). Guard onboarding, attrition, payroll disputes over penalties.
16. **HR / payroll.** Will patrol data be used for attendance or penalties? This raises legal stakes.
17. **Our L1/L2/L3 night on-call engineer.** The SLA demands them; what can they actually see and do remotely?
18. **DPO / legal / compliance.** DPDP, evidence use, BYOD consent.
19. ★ **Drone operator / remote pilot (Phase 2)** and a drone vendor. What format do they actually need from us?

### People outside DS
20. **Police / MP Forest Department.** Recipients of theft reports. Evidence format requirements.
21. **Insurer.** Theft claims may need patrol logs as proof of reasonable security.
22. **Villagers / neighbours.** Seen by cameras and drones; local relations; possible informants or adversaries.
23. **Telecom operator, WhatsApp BSP, SDK vendors.** Dependencies with their own SLAs.

### Adversary personas (threat modelling, essential for a security system)
24. ★ **Organised sandalwood smuggling gang.** Watches patrol timing, may bribe insiders, may jam or cut power, comes armed. *What would they do once they know the system exists?*
25. ★ **Insider guard.** Wants to sleep, or sells the timing. Photocopies QR codes, spoofs GPS, turns off data, lends the phone to a friend.
26. **Colluding supervisor or manager.** Suppresses alerts, edits rosters to create gaps.
27. **Opportunistic thief / local villager.** Steals the edge box, solar panel or QR plates.

### Who to benchmark against (research before the pre-bid)
- **M-STrIPES** (NTCA / Wildlife Institute of India): offline patrol monitoring used by forest guards in Indian tiger reserves. The closest Indian analogue: low-literacy guards, dead zones, rugged terrain.
- **SMART (Spatial Monitoring and Reporting Tool)**: anti-poaching patrol software used globally, offline-first.
- **EarthRanger**: protected-area operations platform that combines patrols, sensors and alerts.
- **Guard-tour systems** used at Indian industrial sites (NFC / RFID baton systems): what has already failed in the field?
- **Perimeter security for linear assets** (pipelines, railways, border smart fencing such as BSF's CIBMS): edge-heavy, intermittent-backhaul designs.
- **Experts to speak with:** a former forest range officer who has run M-STrIPES patrols, a security-agency ops head running night guards in rural MP, an IoT/LoRa field deployment engineer, and a drone-regulation consultant.

---

## 17. Pre-bid / clarification question list (prioritised)

**P1: needed before we can architect or price**
1. Connectivity per site and beat: survey data available, or a paid survey allowed? (CON-01)
2. Edge server in scope? Who owns power, housing, security and maintenance? (EDG-01)
3. On-prem vs AWS: final answer. Who operates the infrastructure? (CMP-01)
4. Maximum offline period to design for: device and site. (OFF-01, CON-08)
5. BYOD or company phones? Minimum spec? NFC mandatory? iOS in pilot? Data plan cost? (DEV-01)
6. Alert path when a site has no internet: SMS, siren, satellite? (ALR-01)
7. Acceptable proof of presence offline; how to treat QR without GNSS. (GRD-06, LOC)
8. Policy on tampering detection: lock vs wipe vs quarantine. (SEC-05, SEC-02)
9. Site sizes, number of beats and waypoints per site, guards per shift. (AI-06, EDG-08)
10. Complete, unambiguous escalation rule table. (ALR-07)

**P2: needed before the pilot plan**
11. Roster fallback when the roster has not reached the guard; can supervisors assign offline? (OFF-02)
12. Base camp / shift-end fall-in available as a sync point? (OFF-05)
13. Inter-waypoint baseline times: who provides them? Calibration period accepted? (PACE-01)
14. Rules per role: dog handler, gunman, supervisor, JCO. Paired patrols? (ROLE-01/02)
15. SOS / incident reporting wanted? (GRD-11/12)
16. Weather or disruption mode accepted? (CON-03)
17. Who may see IPG and PSTPO maps? Access matrix. (SEC-07)
18. Map base layer: do DS have survey or drone imagery of blocks? (SEC-08)
19. Contract vs employee guards; agency involvement. (ROLE-03)
20. Intended use of data as evidence or for discipline. (SEC-10, CMP-05)

**P3: commercial and legal**
21. WhatsApp Business account ownership and message costs. (ALR-05)
22. Third-party costs as pass-through? (COM-01)
23. SLA exclusions and the measurement method. (COM-03/04)
24. Retention replaced by a bank guarantee? (COM-02)
25. Drone permissions and zones; Phase 1 = data export only? (DRN-01/02)
26. DPDP roles, consent model, retention periods. (CMP-02)
27. DS infosec standards and review process. (EDG-04)
28. Current RFP timeline and stage. (Section 0 note)

---

## 18. Assumptions we should write into the proposal (if DS doesn't answer)

1. Location comes from device GNSS, not tower triangulation. Check-ins carry a verification level (Verified / Partial / Unverified).
2. Patrol telemetry is append-only. Conflicts are resolved only on roster and master data, using authority-ranked rules with notification.
3. Rosters publish 7 days ahead. Supervisors can issue signed duty QRs offline.
4. The device supports a minimum of 72 hours fully offline (to be confirmed by DS).
5. Pilot weeks 1–3 are calibration only. Escalation goes live after DS signs off the thresholds.
6. Pilot predictions are a statistical baseline with confidence scores. Advanced ML follows as data volume grows.
7. Unsynced data is never deleted on tamper detection; it is sealed and quarantined.
8. The guard app never displays beat maps, predictions or IPGs.
9. SLA excludes telecom, device hardware, DS-operated infrastructure, Meta/WhatsApp and weather events.
10. Phase 1 drone scope = IPG export in an agreed format. No flight control.
11. Third-party recurring costs are at actuals.
12. Edge hardware for production is an industrial gateway. A Raspberry Pi is used for the pilot only if DS accepts the listed risks.
