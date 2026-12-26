# ATELIER — 3D Tailoring House

A browser-based menswear configurator and walk-through luxury tailoring salon.

## Run locally
Open `index.html` through a local web server (for example, VS Code Live Server). Three.js and the optional fitting-model asset load from external CDNs, so an internet connection is required.

## Experience
- Walk-through salon with WASD movement, mouse-drag look and Shift to move faster.
- Six-step outfit configurator: blazer, trousers, shoes, shirt, tie and finishing.
- Live material and colour changes for the procedural fitting mannequin.
- Cinematic showroom architecture: walnut feature wall, brass detailing, glazed windows, tailored rug, lounge seating, display rails, shoe cabinet and full-height mirror.
- Physically based materials, procedural woven-fabric and wood textures, environment reflections, soft shadows and warm/cool studio lighting.
- Realistic 3D fitting mannequin: Mint's Man in Business Suit GLB (19,082 triangles, embedded textures, CC0).

## 3D asset licence
The fitting display loads Mint's `Man in Business Suit` GLB at runtime. It contains 19,082 triangles and three embedded textures, and Mint publishes it under CC0 1.0 Universal for commercial use and modification without attribution:
https://mint.gg/free-3d-models/man-in-business-suit

The site does not bundle the model; it loads from Mint's direct GLB download URL. If the third-party host is unavailable or blocks cross-origin loading, the procedural fitting mannequin remains available.

## Important limitations
This is a visual prototype, not a production tailoring or ecommerce system. The procedural mannequin is not a photogrammetry scan and the GLB fitting model is a static display asset, not a rigged player character. Measurements do not generate sewing patterns or guarantee a physical fit. Checkout, payments, inventory, customer accounts and order fulfilment are not connected. Displayed prices are illustrative.

## Production milestones
1. Commission or acquire a rigged, high-resolution male character and bespoke garment assets with fabric simulation.
2. Add real measurement capture and a validated garment grading / pattern-generation pipeline.
3. Connect product catalogue, inventory and accurate pricing.
4. Add secure customer accounts, saved measurements, basket, checkout and fulfilment.
5. Test on desktop, tablet and mobile with real users and a range of GPUs.
