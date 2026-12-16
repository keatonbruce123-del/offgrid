# OFF GRID | Design workstation

A browser-run design research prototype for making architectural studies from available roundwood, developed by Alex Limber, Emma Sheffer and Keaton Bruce for SCI 6514 Generative Ground: Tools, Traces, and Geo/Spatial Intelligence, Harvard University Graduate School of Design, Fall 2026.

## Start a new project

Open the GitHub Pages site, or download this repository and open `index.html` in a modern browser. No installation, registration with Off Grid, or paid software is required. Inputs start blank and the stock inventory is created for each project.

1. Enter a design brief, starting location and any known site details.
2. Find free logs on Facebook Marketplace (use your own account if required), enter the usable count, length, diameter, pickup location, source and capture date for each lot, or import a CSV/JSON inventory. Add stock already on-site as a separate lot. Confirm that listings and stock remain available; a listing is not a log measurement.
3. Screen the saved Massachusetts and New Hampshire parcels if relevant, or enter a known site elsewhere in the United States. Suggestions require review of ownership, access, current conditions, local requirements, soils, and other missing evidence. Saved parcels are limited historical study data, not a live nationwide GIS service.
4. For a free-form brief, copy the generated AI request to an AI assistant of your choice. Paste the response JSON back into Off Grid. This avoids requiring a shared service key or paid hosted AI backend. Alternatively, run the local cabin rules for supported small single-storey shelter forms. The rules path runs without AI. The AI and rules paths are distinguished in the output.
5. Inspect the model's plan, elevation and axonometric drawings, its log allocation, unresolved checks, and the proposed assembly. Export the construction study packet as an HTML file that can be opened in a browser and printed or saved to PDF.

The design model is constrained to supported, small roundwood building forms, wall courses and roof types. AI suggestions must satisfy the documented schema; arbitrary text is accepted, but arbitrary programs and complex geometries may require review or a revised proposal. Allocation tests estimated usable stock against modeled members. They do not certify physical soundness, joinery, grades, felling safety, site suitability, structural or code compliance. Engineering, site access, current stock verification, and field decisions remain human responsibilities. Treat the output as conceptual construction documentation for review, not authorization to build.

## Architecture

A static HTML/CSS/JavaScript application. All geometry, stock allocation, the dimensioned SVG drawings, and HTML packet generation run in the user's browser. The repository carries limited saved GIS screening layers from Off Grid's earlier November 2026 study. QGIS and Rhino were used to develop the research and document the field prototype, but neither is required to run this version. Those tools remain optional downstream tools if additional GIS analysis or native editable CAD is needed.

The AI handoff and user-assisted procurement are intentional boundaries. GitHub Pages serves static files, not a live server-side AI, Marketplace crawler, or desktop QGIS/Rhino process. There are no embedded account credentials, API keys, or historical Marketplace inventories. The included GIS files are historical mapped screening context; verify all data and permissions before making site decisions.

## Deployment

Publish the repository through GitHub Pages (Settings → Pages → Deploy from a branch → main → / (root)). Open the Pages URL in a modern browser. The static distribution can also be opened locally. Use the public Pages site to start with a new project; the separately submitted hunting blind case study contains its own archived sample inputs and outputs.

