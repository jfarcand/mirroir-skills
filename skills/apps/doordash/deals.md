---
version: 1
name: Food Delivery Deals Near Me
app: DoorDash
ios_min: "17.0"
locale: "en_US"
tags: ["doordash", "food", "deals", "read-only", "remember", "summarize", "assistant"]
---

List the best DoorDash deals around the user right now: discounts, free
items and free delivery. Nothing is added to the cart and nothing is ordered.

What the screens do (measured in DoorDash for iOS 26, English):
- Typing "DoorDash" in Spotlight shows the app as Top Hit with shortcuts
  "Search", "Deals" and "Orders". "Deals" opens the deals page directly; it
  shows a grey skeleton for about five seconds first.
- The deals page has the filters "Cuisines", "Deal Type" and "Ratings". Each
  card is a photo, the store name, "4.0 * (500+) • 2.0 km • 34 min", the
  delivery fee ("$0 delivery fee over $15") and the deal ("Free item reward",
  "Buy 1, get 1 free • Sponsored", "$15 off on $50+", "30% off select items").
- Some store names appear only in the logo: read them from the screenshot.
- A red "VIEW CART" bar can show a cart the user left: never tap it.

## Steps

1. Open Spotlight
2. Type "DoorDash"
3. Tap "Deals"
4. Wait for "Deal Type" to appear
5. Remember: Scroll the deals, up to ${MAX_SWIPES:-8} swipes. For each card note the store, the deal, the delivery fee, the rating, the distance and the time. If the user named a cuisine (${CUISINE:-any}), keep only the stores that serve it.
6. Summarize: The ${TOP:-5} best deals, best value first (a percentage or dollar amount off beats a free item, which beats free delivery), one line each with store, deal, delivery time and rating; mention which ones are sponsored.
