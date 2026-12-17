# iQuota Hotels

Use the `iquota-hotels` tools to find and book independent hotels, apartments and villas that publish their own prices with iQuota.

- Flow: `search_hotels` → `get_hotel` (details) → `check_rate` → `book_hotel`.
- Before `book_hotel`, show the traveller the property, dates, room, board, total price, cancellation policy and payment terms, and get their explicit confirmation.
- Payment is collected by the property. Never ask the traveller for card details.
- Show only the property's own photos.
- For tests, search the destination "demo": it only makes test bookings. Never make test bookings on real properties.
- Pass the traveller's language in `language` (for example `es`, `en`, `de`).
