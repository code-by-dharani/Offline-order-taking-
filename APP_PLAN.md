# DOLITO ICE WORLD Offline Order-Taking App

This repository is for the separate offline shopkeeper billing app. It must remain independent of the existing DOLITO ICE WORLD QR-ordering production repository.

## Intended workflow
- Shopkeeper selects dishes while taking a verbal order.
- Quantities and totals update automatically.
- Orders are saved on the device and remain available offline.
- A kitchen checklist lets staff mark ordered items as prepared.

## Constraints
- Android-first, touch-friendly interface.
- No customer QR scan, customer login, Firebase dependency, or changes to the existing live app.
- Cerelac is ₹15; nut-containing items are ₹15; other items are ₹10, subject to confirming the complete menu from the supplied menu photos.
