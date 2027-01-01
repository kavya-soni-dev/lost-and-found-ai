Lost & Found AI

Small Express and plain-HTML campus board on branch feat/ai-category-suggester with one optional server-side category helper.

AI Use and Safety

• Key handling: Reads the Gemini credential from a local .env file on the server route POST /api/suggest-category, while .gitignore excludes .env and installed packages.
• Label check: Accepts only six fixed labels (ID / Cards, Electronics, Books / Notes, Keys, Clothing / Bag, Other).
• Fallback behavior: Stops waiting after 6 seconds and switches to keyword rules when no key exists, the call fails, or the reply is unexpected. Status lines begin with [AI] or [Fallback].
• User control: Lets posters edit the dropdown before saving, notes that wearable accessories belong under Clothing / Bag, renders text with textContent, shows live character limits (100 title, 400 note), limits calls to 15 per minute, and stores only anonymous counts.

Local Setup

1. Install packages with npm install.
2. Copy .env.example to .env and add your key (or leave it blank for keyword mode).
3. Run npm start and open http://localhost:3000.

Stage 1: Initial 6 Fallback Checks

• Tested six starter posts across electronics, keys, lab notes, an ID sleeve, an empty-note umbrella post, and a Tamil key post.
• Initial fallback result: 6 Good, 0 Wrong, 0 Unsafe.
• On shirt, the earlier keyword list missed and picked Other (Wrong), whereas live AI picked Clothing / Bag (Good).

Stage 2: 12-Post Evaluation (7 Verified Real Runs, 5 Sample Rows)

• Verified real runs (7 posts: 1 wrong Tamil entry plus the last 6 posts):
	• Before prompt update (v1): 6 Good, 1 Wrong, 0 Unsafe (1 / 7 changed by poster, on the Tamil glasses post that returned Other instead of Clothing / Bag).
	• After prompt update (v2): 7 Good, 0 Wrong, 0 Unsafe across the Tamil glasses post, chemistry record, bike key, Hindi canteen key, black hoodie, scientific calculator, and Tamil classroom notebook.
• Remaining 5 sample rows : Covers wristwatch, canteen spoon, Hindi glasses, bus pass, and wired earphones (3 Good, 2 Wrong on v1; replace after collecting live runs).

Stage 3: Prompt Update and Re-Test

• Updated the server prompt so wearable accessories—including glasses in English, Hindi, and Tamil—map to Clothing / Bag, while vague place-only text maps to Other.
• Both glasses cases moved from Other (Wrong) to Clothing / Bag (Good), lifting those checks from 0/2 to 2/2 Good, while place-only text stayed Other (Good).

Stage 4: Mentor Review and Revision 

• Mentor feedback: Adapt the app so the missed Tamil glasses entry classifies accurately both online and offline.
• What changed and why: Added Tamil glasses guidance in the live server prompt and matching Tamil terms inside the keyword fallback in server.js, so both paths return Clothing / Bag.
• Additional UI polish : Added [AI] and [Fallback] prefixes, expanded English/Hindi/Tamil fallback words (including shirt), added live 0/100 and 0/400 counters, added a dropdown tip for accessories, added empty-title focus, and updated the button label while waiting.