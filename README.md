# ATELIER — 3D Tailoring House

A browser-based made-to-measure menswear configurator presented in a focused luxury fitting studio.

## Run locally
Open `index.html` through a local web server (for example, VS Code Live Server). Three.js and the environment assets load from external CDNs, so an internet connection is required. The player and clothing geometry are generated locally in Three.js; there is no fragile third-party character download.

## Experience
- Focused fitting-studio presentation with a centered 3D fitting model, drag-to-orbit camera and scroll-to-zoom controls; the arcade-style walk-through HUD is removed.
- Articulated procedural player with shoulder, elbow, hip and knee pivots, counter-swinging arms, knee lift, body sway and a damped follow camera.
- Seven-stage made-to-measure journey: personal measurement profile, blazer, trousers, shoes, shirt, tie and finishing.
- Rebuilt procedural outfit construction: layered jacket fronts, notch/peak/shawl lapels, welt and flap/patch/jetted pockets, button layouts, vents, shirt collar points and placket, cuff details, tapered or bow tie, trouser waist/pleats/fit, and shaped shoe uppers and soles.
- Customisation controls now include blazer fit, pocket type and back vent; trouser pleats and hem; shoe sole construction; tie patterns; and finishing details including pocket square and cuff monogram.
- Independent 30-shade fabric colour library for each cloth garment, plus leather colour selection for shoes; each piece keeps its own colour.
- Measurement profile captures height, chest, waist, hips, shoulder width, sleeve length, neck and inside leg. Measurements adjust the avatar proportions and the blazer/trouser silhouette in the live preview.
- No retail prices or checkout are shown; this is a private design and fitting prototype.
- Selections rebuild the relevant garment geometry and materials in the 3D scene immediately.
- Restrained cream, stone and brass fitting-studio backdrop, with the tailoring controls and garment summary kept prominent.
- Physically based materials, procedural woven-fabric and wood textures, fabric micro-weave normal maps, procedural skin microtexture and physically based skin shading, facial features and groomed hair detail, environment reflections, soft shadows and warm/cool studio lighting.


## Important limitations
This is a procedural visual prototype, not a production tailoring or ecommerce system. Garments are stylised Three.js meshes rather than scanned bespoke garments or cloth-simulated fabric. The player is a procedural articulated character, not a photogrammetry scan or high-resolution scanned human model. Its joints and walk cycle are a prototype, not motion-captured animation. Measurements adjust a simplified visual model but do not generate sewing patterns or guarantee a physical fit. Checkout, payments, inventory, customer accounts and order fulfilment are not connected.

## Production milestones
1. Commission or acquire a rigged, high-resolution male character and bespoke garment assets with fabric simulation.
2. Add real measurement capture and a validated garment grading / pattern-generation pipeline.
3. Connect product catalogue, inventory and accurate pricing.
4. Add secure customer accounts, saved measurements, basket, checkout and fulfilment.
5. Test on desktop, tablet and mobile with real users and a range of GPUs.


## Latest tailoring geometry refinement

The bespoke fitting scene now uses curved jacket front quarters, a shaped waist profile, separate side-body panels and discreet waist darts. Lapels have an additional roll-line and pick-stitch treatment. The trouser waistband has a raised band, belt-loop details and a refined fly seam. These remain procedural visual tailoring details rather than simulated cloth or production-ready pattern pieces.


## Visual direction

The configurator presentation follows the saved Disegno Sarto jacket-customiser reference: a clean garment-first preview, restrained cream and navy palette, tactile fabric swatches and clear detail controls. The experience remains a tailoring configurator rather than a game interface.

## Garment studies and fitting model

- Each made-to-measure category (blazer, trousers, shoes, shirt, tie and finishing) has its own interactive 3D garment-study modal.
- The garment viewer uses the live fitting selections, highlights the selected garment, and supports drag-to-rotate and scroll-to-zoom.
- The measurement profile also includes a full-human 3D fitting preview.
- The human fitting asset is the high-detail rigged Man Base Mesh from Grab3D, released under CC0 1.0. Its source listing describes a 262,348-triangle high-detail model with 4K PBR textures; the rigged download is used for the animated fitting preview.
- The non-shop interface includes working House, Made to Measure and Fabric Library navigation, with a refined lookbook and measurement panel.

The 3D body preview is a visual fitting aid. It does not generate a production sewing pattern or guarantee final garment fit.
