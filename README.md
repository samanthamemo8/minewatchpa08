# MineWatch — National AML Infrastructure & Subsidence Screening Hub

MineWatch is an interactive civic infrastructure screening dashboard originally built for Pennsylvania's 8th Congressional District (PA-08) and scaled across three major U.S. mining regions. It helps homeowners check, visualize, and understand abandoned mine land (AML) subsidence risks, geological micro-shifts, and state-backed mitigation resources across local ZIP codes and communities.

**Live Demo:** [minewatch-app.vercel.app](https://vercel.app)

## Core Features
- **Multi-Region Mining Field Controller**: Switch seamlessly across three distinct geological zones—the **Appalachian Anthracite Field** (Northeastern PA / PA-08), the **Central Bituminous Belt** (West Virginia), and the **Western Rocky Mountain Zone** (Colorado)—with localized Federal Bipartisan Infrastructure Law (BIL) allocation context.
- **Dynamic Subsidence Risk Dial**: An animated SVG structural gauge tracking risk index scores (0–100) across **Low**, **Moderate**, and **Critical** thresholds with reduced-motion accessibility support.
- **12-Month Geological Micro-Shift Telemetry**: Interactive trend visualization tracking trailing 12-month ground displacement (in millimeters) alongside historical mining depths, coal/hardrock vein layers (e.g., *Dunmore Vein #3*), soil stability ratings, and state insurance eligibility (such as PA Mine Subsidence Insurance).
- **Depth-Weighted Groundwater Impact Simulator**: An interactive environmental toggle modeling how heavy rainfall and soil saturation destabilize underground voids, dynamically adjusting risk scores (e.g., +9 depth-weighted risk points in Scranton Downtown) and micro-shift projections.
- **Incident Screening & Dispatch Portal**: A validated local reporting form (with photo attachment preview) that logs homeowner observations—such as foundation cracks, backyard depressions, and shifting sidewalks—into a live regional dispatch feed.
- **Legislative Tracker & Regional Action Protocol**: Displays dynamic, risk-tiered homeowner safety steps, federal AML reclamation updates, and direct state agency hotlines.
- **Print-Optimized Homeowner Briefing PDF**: Custom `@media print` styling that strips interactive controls and compiles a clean, single-pass structural briefing sheet for physical homeowner records or insurance review.
- **Developer Architecture & Accessibility Modes**: Includes a live component-boundary overlay (`Developer Architecture View`) and a high-contrast `Light/Accessibility Mode` toggle.

## Tech Stack
- **Frontend & Routing**: React 18, TypeScript, TanStack Router
- **Styling & UI**: Tailwind CSS 3, shadcn/ui, Lucide Icons
- **Validation & State**: Zod schema validation, React hooks
- **Tooling & Deployment**: Vite, Bun, Prettier, Vercel

## Running Locally
1. Clone the repository:
   ```bash
   git clone https://github.com
   cd minewatchpa08
   ```
2. Install dependencies:
   ```bash
   bun install
   ```
3. Start the development server:
   ```bash
   bun run dev
   ```

## Disclaimer
MineWatch is an educational and civic screening tool using modeled pilot data. It is not an official geological inspection, federal grant determination, or insurance underwriting decision.
