GOLDEN HOUR - Family Tracking Page
==================================
Open index.html in any modern browser, including phones. No install or server needed.

- One screen, no scrolling; works on phones, tablets and computers.
- Languages: English, Hindi, Marathi (buttons at the top right).
- The journey shown is simulated and restarts automatically.

To use real data
----------------
In index.html, find the REC object and simulate() function. Replace simulate() with your live feed and set:
  REC.phase          0-4 (on the way, hospital confirmed, getting ready, arrived, with doctors)
  REC.amb.d          ambulance distance to the hospital in km
  REC.hospital.name / confirmed, REC.patient, REC.type, REC.id
  REC.amb.phone      driver's phone number (the Call button becomes active once this is set)
