# Sell the Install (Open-Source Wedges and Daily Governed Outbound)

Standing RIG sales and daily outbound doctrine distilled from Nick Puru (`https://www.youtube.com/watch?v=QHrFyB9Rp3g`, 2026-11-28) and calibrated against RIG's hosted Jev gate, Rex + JakeBrain Gate-D chain, Mautic sequencing, and LangGraph on LangSmith Cloud. Creator-claimed revenue figures are `UNVERIFIED_CREATOR_CLAIM` and never cited as RIG proof.

## The Seven Core Laws

1. **Sell the install, not the software.** Open-source repos are free; clients pay for safe configuration, sandboxing, training, and ongoing management.
2. **Three-part offer test.** Every offer carries a countable number, a risk-free guarantee (with a client-side condition so it is unexploitable), and why it matters in the buyer's customers' words.
3. **$15,000+ customer value filter.** Target verticals where one closed customer is worth $15,000+ to the buyer (custom trades, cash-pay clinics, architecture/engineering, CPA/legal, specialty manufacturers).
4. **Trust sales go warm and in-room.** Anything reading an inbox or private price book starts with warm relationships or a 45-minute live local workshop; show the working system before explaining it.
5. **Count the doors before calling.** Audit every public message channel on the prospect's site first and open with the counted gap, never the software.
6. **Zero AI, tool names, prices, or booking links in message one.** Keep first touches under 100 words with one tiny non-calendared ask; quote a real phrase from the prospect's own site or reviews.
7. **One system, five paid wedges.** The five repo shapes (7 a.m. Brief, Weekday Clip, One Shared Inbox, Right Price First Time, Chased Quotes) are named entry wedges into RIG's single Customer Acquisition System, stepping from a paid-proof install to recurring managed delivery.

## Gate Calibration Rules (RIG-Verified)

- Quote neither our price nor the prospect's published price in cold message one; money belongs on the call.
- Use a zero-calendar ask (for example, offering a one-page outline or security checklist) and a clear exit.
- State when and where a prospect fact was observed to satisfy claim verification.
- Never cold-send from the primary brand domain; route cold outbound through warmed secondary domains at 10-30 emails/day.

## Daily LangGraph and Mautic Operating Loop

- Execute daily via LangGraph (`sell_the_install_daily`) on LangSmith Cloud (`0 15 * * 1-5`, 08:00 MT weekdays).
- Enforce fail-closed pre-send filters inside the graph: suppression list, No-Oracle hard floor, hosted Jev `email.outreach` PASS, and Gate-D receipt logging before any dispatch.
- Enroll cleared cold contacts into Mautic multi-touch follow-up sequences (Day 2, Day 5, Day 10) with unsubscribe links; tag warm contacts separately and exclude them from cold drips.
- Source fresh local prospects via OpenSEO local business search and public directory enrichment; buy zero paid lead tools until positive replies validate the lane.
