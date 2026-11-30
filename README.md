# TableTap — restaurant QR ordering demo

A small, self-contained demo of dine-in ordering from a table QR code. It runs in a browser and uses sample menu items and browser-local storage. It does not connect to a restaurant, send orders to a kitchen, collect payment, or store data on a server.

Menu images are remote Unsplash photos loaded by the browser. Image credits and source pages are listed in [IMAGE-CREDITS.md](IMAGE-CREDITS.md). Guests can adjust quantities or remove a whole item from the order review. The menu names and prices are illustrative; replace them and the sample photos with the restaurant's approved menu and its own images before presenting this as that restaurant's food.

## Show the demo

Open `index.html` in a recent desktop or mobile browser. Use the **Guest view** to add sample items and place a demo order. Switch to **Staff view** to see the order appear and move it through the sample statuses. Data stays in that browser; **Reset demo** clears it.

For a shareable public demo, enable GitHub Pages for this repository and choose the root of the default branch. No build step or secrets are needed.

## What this demonstrates

- A guest scans a table QR code and sees the restaurant menu with its table preselected.
- Guests add items, adjust quantities, review a total, and submit a sample order.
- Staff see incoming orders and can mark them accepted, preparing, and ready.
- The layout adapts to phone and desktop screens.

## Before a real pilot

This is a prototype, not a production ordering system. A pilot still needs an agreed restaurant menu, a hosted backend with authentication and reliable order delivery, privacy and retention decisions, operational testing, and the restaurant's explicit approval. Payment and POS integration are deliberately outside this demo.
