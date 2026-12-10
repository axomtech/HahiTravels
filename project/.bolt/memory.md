# Project memory

## Product intent & audience

- Car rental / taxi service website serving Duliajan, Assam; customers searching locally for bookings.
- Services: car booking in Duliajan, Dibrugarh airport pickup/drop, outstation trips (Dibrugarh, Tinsukia, Guwahati), wedding and corporate travel.
- Owner wants local SEO visibility (Duliajan/Assam keywords) and has an SEO-optimized FAQ section.
- Primary conversion channel is WhatsApp — bookings funnel into a pre-filled WhatsApp message the owner confirms manually.

## Brand personality & voice

- Trustworthy, service-oriented local business tone.
- Content matches local search phrasing (location-qualified).
- Booking UX favors low-friction, mobile-first flows (no payment gateway; WhatsApp handoff).

## Visual design & UX direction

- Theme: navy and gold; reuse existing stylesheet tokens, never hardcode colors.
- Hero is center-aligned (heading, description, "View Our Cars" button, and booking widget all centered) — user explicitly removed the former left-aligned highlight bullets ("Easy WhatsApp Booking", "Local & Outstation Travel", "Personalized Trip Enquiries"); avoid re-adding hero feature highlights.
- Hero quick trip-booking widget: tappable trip-type buttons (Local Trip, Airport Transfer, Outstation, Wedding/Event) that highlight on selection, plus fields for pickup location, destination, travel date, and vehicle ("Any Vehicle" default). Trip-type buttons and the note under the booking button are centered.
- Widget's "Book Now on WhatsApp" builds a formatted WhatsApp message; friendly validation for missing required fields.
- No standalone green "Book on WhatsApp" button in hero — only "View Our Cars" beside the widget.
- Car cards (Swift Dzire, Innova Crysta, Ertiga) each have a single full-width gold "Book This Car" button (pre-selects that car in the hero widget and scrolls to it); standalone "Enquire on WhatsApp" buttons removed from car and service cards.
- Service cards show icon, title, and description only (no CTA buttons).
- FAQ uses tap-to-open/close accordion; section sits between About Us and Contact; FAQ link in top nav and footer.
- Single-page site structure (About Us, FAQ, Contact, Our Cars, hero booking widget); floating WhatsApp button remains site-wide.

## Decisions, constraints & rationale

- WhatsApp-based checkout chosen over a payment/booking backend; booking is only final after owner confirms on WhatsApp.
- Trip type is selected first in the widget, then details — mirrors how customers think about trips.
- All booking flows converge on the hero widget (car cards, forms) rather than duplicating forms/buttons — per user, redundant per-card WhatsApp CTAs were removed.
- User favors a clean, uncluttered hero: prefers removing redundant content blocks over adding them.
- SEO locally targeted: optimized title ("Car Rental Duliajan Assam | Taxi Service & Airport Transfer"), meta description, phone number in search results, location/keyword tags, business coordinates, "open 7 days" hours.
- FAQ section paired with FAQPage structured data; Open Graph / Twitter card tags added.
- User advised to submit site to Google Search Console and update Google Business Profile — follow-up status unknown.

## Open questions & assumptions

- Confirm embedded business name, phone number, and coordinates in metadata are correct.
- Unknown: whether Search Console / Google Business Profile setup was completed; current rankings.
- Assumes single-page static site; no evidence of additional pages or sitemap yet.
- Assumed WhatsApp number used by the widget matches the owner's business number — verify.
- Vehicle list in widget/car cards is current (Dzire, Innova Crysta, Ertiga) — confirm fleet is complete.