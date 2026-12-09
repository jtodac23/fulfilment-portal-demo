# Client Fulfilment Portal

An order-to-delivery portal for same-day spare parts, designed and built by Jordan Chang.

**Try it:** https://jtodac23.github.io/fulfilment-portal-case-study/

## What it does

A field technician orders a part. The control tower assigns a driver. The driver collects the part,
delivers it, gets a signature and closes the job. Both sides then read the same record.

The page is a working demo, not screenshots. You play every role in five guided steps, in about
two minutes:

1. **Order**: the technician sets the route, pickup and delivery deadlines, priority and parts
2. **Assign**: the control tower offers the order to a driver, seeing who is free
3. **Collect**: on the driver app, accept, take the pickup photo, count the parts (any short count needs a reason)
4. **Deliver**: take the delivery photo, get a signature, confirm delivery and close the job
5. **Record**: compare how the client and the logistics side each read the finished order

The demo starts empty, so the only orders are the ones you place. **Reset demo** clears everything.

Switch on **Design notes** to see the problem behind key screens and the decision made for each.

## How it is built

One self-contained HTML file with no build step, dependencies or server. State is kept in your
browser's local storage, and nothing is sent anywhere. All names, sites and data are illustrative.
