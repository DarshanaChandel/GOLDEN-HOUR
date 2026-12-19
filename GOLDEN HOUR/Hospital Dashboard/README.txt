GOLDEN HOUR - Hospital Emergency Dashboard
==========================================
Open index.html in any modern browser (Chrome, Edge, Firefox, Safari). No install or server needed.

- Fixed one-screen layout, no scrolling.
- Alert buzzer starts after your first click on the page and stops when you press ACKNOWLEDGE.
- Bottom bar: "Send demo ambulance alert" and "Reset" are test tools until the Ambulance dashboard exists.

Connecting real bed data
------------------------
Open index.html in a text editor and set BED_API_URL (search for it) to your bed-feed address.
Expected JSON, polled every 60 seconds:
{ "updatedAt": "2026-12-19T10:30:00Z",
  "icu": {"total": 60, "occupied": 56},
  "general": {"total": 500, "occupied": 440},
  "ventilators": {"total": 45, "occupied": 39},
  "specialists": {"Cardiologist": "Available"} }   (Available / Busy / Off duty)
The server must allow requests from the page (CORS). This has not been tested against a real BMC feed.

Bed numbers shown by default are a sample snapshot, not BMC data.
