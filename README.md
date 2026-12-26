# ATELIER — 3D Tailoring House

A browser-based menswear configurator and walk-through luxury tailoring salon.

## Run locally
Open `index.html` through a local web server (for example, VS Code Live Server). Three.js and the optional fitting-model asset load from external CDNs, so an internet connection is required.

## Experience
- Expanded walk-through tailoring house with WASD movement, mouse-drag look, smooth acceleration and Shift to move faster.
- Articulated procedural player with shoulder, elbow, hip and knee pivots, counter-swinging arms, knee lift, body sway and a damped follow camera.
- Six-step outfit configurator: blazer, trousers, shoes, shirt, tie and finishing.
- Live material and colour changes for the procedural fitting mannequin.
- Larger 28 × 28 metre showroom footprint with walnut feature wall, brass detailing, glazed windows, tailored rug, lounge seating, garment rails, dedicated shoe and tie displays, shirt and coat rails, and full-height mirror.
- Physically based materials, procedural woven-fabric and wood textures, environment reflections, soft shadows and warm/cool studio lighting.


## Important limitations
This is a visual prototype, not a production tailoring or ecommerce system. The player is a procedural articulated character, not a photogrammetry scan or high-resolution scanned human model. Its joints and walk cycle are a prototype, not motion-captured animation. Measurements do not generate sewing patterns or guarantee a physical fit. Checkout, payments, inventory, customer accounts and order fulfilment are not connected. Displayed prices are illustrative.

## Production milestones
1. Commission or acquire a rigged, high-resolution male character and bespoke garment assets with fabric simulation.
2. Add real measurement capture and a validated garment grading / pattern-generation pipeline.
3. Connect product catalogue, inventory and accurate pricing.
4. Add secure customer accounts, saved measurements, basket, checkout and fulfilment.
5. Test on desktop, tablet and mobile with real users and a range of GPUs.
