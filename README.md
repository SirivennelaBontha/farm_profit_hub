# Farm Profit Hub (v3) - Team 9 App Prototype

Vertical Farming: "Where Did the Profit Go?" · Saint Louis University, Fall 2026
Team: Sirivennela Bontha, Madhu Sri Nagabhyru, Raviteja Mallela, Nandini Sridhar Bodigum

Flow: Staff record harvest -> stock becomes available -> customers order only from available stock (within min/max limits)
-> staff fulfil the order -> stock goes down and a sale record is created -> Management Dashboard updates the KPIs.

- Sign-in page with three roles, no password
- Create a profile: new restaurants, households and staff can sign up (saved in the farm database)
- Staff Portal: Record Harvest & Sale, Harvest Planner, Orders to Fulfil, My Entries
- Customer Portal: restaurant shop (2-25 kg per crop), household subscription box (2-5 kg, 2-4 crops) and extra items (0.5-3 kg), restaurant standing orders (recurring), add more than one subscription, order tracking
- Management Dashboard: overview, profit margin, production cost per kg, waste rate and labor productivity cards, charts by crop, channel and month, live stock, pricing tool, and a Before vs After tab (comparison dashboard, in the comparison/ folder)
- Data Flow page and guided tour

Static site (index.html, styles.css, app.js, seed.js, assets/chart.umd.js). No build step. Works on GitHub Pages.
