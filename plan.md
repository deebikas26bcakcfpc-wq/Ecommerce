# Ecommerce Project Plan

## Overview
React + Vite based e-commerce storefront featuring iPhone 14 & 15 Pro/Max product showcases.

## Repository Structure
- `src/` (or root): `App.jsx`, `App.css`, `index.css`, `main.jsx`, `vite.config.js`
- `assets/` or `images/`: `iPhone 14 & 15 Pro - 5 (2).png`, `iPhone 14 & 15 Pro Max - 1 (4).png` through `5 (2).png`
- Docs: `README.md`, `project-breif.md`, `plan.md`

## Milestones
1. **Repo & Assets Setup**
   - Organize project files and product PNGs inside the `Ecommerce` folder structure.
   - Verify `.gitignore` excludes `node_modules` and build artifacts.
2. **Core UI & Product Showcase**
   - Build responsive layout matching the Figma frames (`430x932` mobile reference).
   - Render product gallery cards using the iPhone 14/15 Pro & Max images.
3. **Catalog & Cart Flow**
   - Add variant selection (model/storage/color), cart state, and quantity controls.
   - Connect checkout/order summary flow.
4. **Quality & Release**
   - Run lint (`oxlint`) and production Vite build checks.
   - Push final changes to `main` on GitHub.