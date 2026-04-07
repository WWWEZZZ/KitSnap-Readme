# KitSnap

The source code for this application is currently undergoing a security and IP audit prior to public release, as it is actively being tested in a live commercial MEP environment. A full architectural breakdown is provided below, and a live demonstration is available upon request.

**Headless Chain-of-Custody & Asset Tracker for MEP Contractors**

KitSnap is an ultra-lean, Progressive Web App (PWA) designed to track the real-time custody of high-value mechanical and electrical assets (e.g., core drills, test instruments, shared fleet vans). It completely removes the friction of legacy inventory management by turning physical QR stickers into instant digital claim tokens.
## The Problem: The "Lost Asset" Hemorrhage
MEP contractors routinely lose thousands of pounds a year to misplaced tools and expired calibration instruments. Traditional inventory software fails to solve this because it relies on field engineers navigating clunky, bloated app store applications to manually "check out" equipment.
When software requires a login, three menus, and a search bar just to borrow a drill, engineers simply won't use it. If the software is harder to use than sending a text to the WhatsApp group, compliance drops to zero.
## The Solution: Zero-Friction QR Custody
KitSnap was built with a ruthless focus on minimalism and adoption. It acts as a pure state machine: *Who has this QR code right now?*
 1. **Zero Install:** The app is a lightweight PWA. Engineers scan a physical QR code on a tool with their native phone camera, which instantly opens the web app.
 2. **One-Tap Claim:** Because the session is securely cached behind a 4-digit PIN, the engineer taps "Claim Asset" and walks away. Total interaction time: < 3 seconds.
 3. **Immutable History:** Project managers get a real-time dashboard showing exactly who holds what, and a complete historical ledger of every time an asset changed hands, went in for maintenance, or was reported broken.
## Architecture & Tech Stack
KitSnap deliberately avoids heavy SPA frameworks in favor of a blazing-fast, vanilla stack, pushing complex state calculations down to the database layer.
### Frontend: Vanilla PWA & Edge-Speed UX
 * **Vanilla HTML/CSS/JS:** Built without React or Vue to achieve microscopic payload sizes and instant load times. No build step overhead.
 * **Native-Speed Scanning:** Utilizes a custom requestAnimationFrame loop with a vendored jsQR library for high-speed, client-side QR decoding directly from the getUserMedia video stream.
 * **Banking-Grade Session Vault:** Features a custom **AES-256-GCM PIN Vault**. JWTs generated via Supabase Phone OTP are encrypted locally using a PBKDF2-derived key (100k iterations). This allows secure, passwordless re-entry on shared job sites.
### Database: PostgreSQL (Supabase) as a State Machine
 * **True Multi-Tenancy:** Hardened by strict **Row Level Security (RLS)**. All database queries natively enforce company_id isolation, meaning the frontend can query the database directly with absolute security.
 * **Self-Healing Auth Triggers:** Uses PostgreSQL triggers (AFTER INSERT ON auth.users) with built-in EXCEPTION WHEN OTHERS fallback RPCs to guarantee custom user profile creation, mitigating race conditions during SMS OTP onboarding.
### Backend: FastAPI (Python)
 * **Secure Proxying:** A lean FastAPI service handles proxying secure routes (/auth, /scan) and enforcing rate limits (via slowapi) to protect the database from abuse.
## Key Engineering Decisions
 * **The Append-Only Ledger:** Instead of using a traditional UPDATE statement to change an asset's "current holder" (which destroys historical data and introduces race conditions), KitSnap uses an append-only custody_events table. It operates like a financial ledger—recording every claim, return, and maintenance event sequentially.
 * **Offloading Compute via SQL Views:** To determine who currently holds a tool, the system uses a PostgreSQL View leveraging DISTINCT ON (asset_id) ordered by created_at DESC. This resolves the state machine entirely at the database engine level, completely eliminating the need for a bloated middle-tier API to filter and map data.
 * **Defensive "Double Claim" Guards:** The backend enforces strict uniqueness checks to ensure a user cannot accidentally claim the same asset twice in poor network conditions, silently dropping duplicate concurrent requests to maintain ledger integrity.
