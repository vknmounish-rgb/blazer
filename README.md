# ATELIER — 3D Tailoring House

A browser-based 3D menswear showroom and outfit configurator.

## Run locally
Open `index.html` through a local web server (for example, VS Code Live Server). The 3D engine is loaded from jsDelivr, so an internet connection is required.

## Current experience
- Large walk-through 3D showroom with WASD movement, mouse-look and Shift to move faster.
- Interactive garment journey: blazer, trousers, shoes, shirt, tie and finishing details.
- Live colour, cut, lapel, leather, collar, cuff and button customisation.
- Procedural 3D mannequin and outfit preview.
- Session-only look summary and illustrative prices.

## Important limitations
This is a functional prototype, not yet a production tailoring or ecommerce system. The mannequin and garments are procedural 3D geometry, not photorealistic scanned assets. Measurements do not yet generate sewing patterns or guarantee a physical fit. Checkout, payments, inventory, customer accounts and order fulfilment are not connected. Product prices are illustrative.

## Next production milestones
1. Replace procedural garments with professionally authored, rigged GLB garment assets and cloth materials.
2. Add measurement capture and validated garment grading / pattern-generation pipeline.
3. Connect a product catalogue, inventory and real pricing.
4. Add secure customer accounts, saved measurements, basket, checkout and fulfilment.
5. Test on desktop, tablet and mobile devices with real users.
