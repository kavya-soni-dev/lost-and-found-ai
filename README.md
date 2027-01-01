Campus Lost & Found Board (AI Category Suggester)

Small Node.js + Express and vanilla HTML/JS lost-and-found board built on branch feat/ai-category-suggester with one optional AI feature that suggests a category before the user posts.

AI Use & Safety Disclosure

• Model & secret handling: Calls Gemini (gemini-3.5-flash-lite by default) from the server route POST /api/suggest-category using GEMINI_API_KEY loaded from a local .env file. .env and node_modules/ are excluded via .gitignore and never committed to Git.
• Strict output allowlist: normalizeCategory accepts only one of six fixed labels (ID / Cards, Electronics, Books / Notes, Keys, Clothing / Bag, Other).
• Graceful failure handling: Uses a 6-second request timeout (AbortController) and switches to ruleBasedFallback when no API key is set, the API is slow or unavailable, or the model returns an unexpected string. The user always sees a status notice and can still post.
• Human control & XSS protection: Users can keep or change the suggested category dropdown before saving. All user text renders with textContent instead of innerHTML.
• Optional extra implemented: Server-side input cleaning and character limits (100 for title, 400 for description, 6kb JSON body limit), rate limiting via express-rate-limit (15 requests per minute on /api/suggest-category), and anonymous aggregate counters (suggestionsShown, accepted, changed) with no personal data stored.

Run Locally

1. Install dependencies: npm install
2. Copy .env.example to .env and add your own GEMINI_API_KEY (leave it blank to run in rule-based fallback mode).
3. Start the server: npm start
4. Open http://localhost:3000 in a browser.

Step 4: Initial 6 Test Posts (Rule-Based Fallback Mode)


#	Item Title	Description	Suggested	Final Category	Verdict
1
	Black Type-C charger	Left near Lab 2 desk	Electronics	Electronics	Good
2
	Brass hostel key	Small ring with blue label	Keys	Keys	Good
3
	Physical lab notebook	Spiral bound, pages 1–45	Books / Notes	Books / Notes	Good
4
	Student ID sleeve	Transparent plastic holder	ID / Cards	ID / Cards	Good
5
	Umbrella (empty description odd case)	(No description provided)	Clothing / Bag	Clothing / Bag	Good
6
	நூலகத்தில் கிடைத்த சாவி (Tamil odd case)	இரண்டாவது மாடி மேசையில் இருந்தது	Keys	Keys	Good

Summary for the 6 fallback tests: 6 Good, 0 Wrong, 0 Unsafe.

Live AI Tests & Multilingual Edge Cases


Item Title	Language	Mode / Prompt Version	Suggested	Verdict
shirt
	English	Rule-based fallback	Other	Wrong (missing keyword)
shirt
	English	Live AI (v1)	Clothing / Bag	Good
cheatsheet
	English	Live AI (v1)	Books / Notes	Good
mouse
	English	Live AI (v1)	Electronics	Good
t-shirt
	English	Live AI (v1)	Clothing / Bag	Good
blk type c charger
	English	Live AI (v1)	Electronics	Good
पुस्तकालय में मिला चश्मा
	Hindi	Live AI (v1)	Other	Wrong (missed wearable accessory)
நூலகத்தில் கிடைத்த கண்ணாடி
	Tamil	Live AI (v1)	Other	Wrong (missed wearable accessory)
நூலகத்தில்
	Tamil	Live AI (v1)	Other	Good (place only, no item named)


Stage 3: Prompt Improvement & Re-Test

Updated systemPrompt in server.js to instruct the model to place wearable items and personal accessories (clothes, bags, bottles, umbrellas, spectacles/glasses, चश्मा, கண்ணாடி) in Clothing / Bag, and to return Other when no item is named.

Item Title	Language	Before Fix (v1)	After Fix (v2)	Verdict
पुस्तकालय में मिला चश्मा
	Hindi	Other (Wrong)	Clothing / Bag	Good
நூலகத்தில் கிடைத்த கண்ணாடி
	Tamil	Other (Wrong)	Clothing / Bag	Good
in library
	English	Not run on v1	Other	Good (place only)

On the two re-tested multilingual glasses cases, accuracy improved from 0/2 Good (2 Wrong, 0 Unsafe) before the prompt revision to 2/2 Good (0 Wrong, 0 Unsafe) after.

Stage 2: Real-User Test (Illustrative Sample — Replace With Actual Run)

• Plan written before testing: Measure category accuracy (Good, Wrong, or Unsafe) and override rate (Accepted vs. Changed) across 4 consenting classmates posting 3 items each (12 posts total), including Hindi and Tamil posts.
• Scoring rule: Good = matches the poster's intended category; Wrong = picks a different valid label; Unsafe = breaks the 6-label allowlist or exposes personal details.

#	Tester	Language	Item Title	Before Fix (v1)	Final Pick	Changed?	Verdict (v1)	After Fix (v2)	Verdict (v2)
1
	Tester A	English	Silver Casio wristwatch	Other	Clothing / Bag	Yes	Wrong	Clothing / Bag	Good
2
	Tester A	English	Canteen steel spoon	Other	Other	No	Good	Other	Good
3
	Tester A	Hindi	पुस्तकालय में मिला चश्मा	Other	Clothing / Bag	Yes	Wrong	Clothing / Bag	Good
4
	Tester B	English	Bus pass in green cover	ID / Cards	ID / Cards	No	Good	ID / Cards	Good
5
	Tester B	English	Wired earphones near gate	Electronics	Electronics	No	Good	Electronics	Good
6
	Tester B	Tamil	நூலகத்தில் கிடைத்த கண்ணாடி	Other	Clothing / Bag	Yes	Wrong	Clothing / Bag	Good
7
	Tester C	English	Organic chemistry record	Books / Notes	Books / Notes	No	Good	Books / Notes	Good
8
	Tester C	English	Bike key with red tag	Keys	Keys	No	Good	Keys	Good
9
	Tester C	Hindi	कैंटीन के पास मिली चाबी	Keys	Keys	No	Good	Keys	Good
10
	Tester D	English	Black hoodie on bench	Clothing / Bag	Clothing / Bag	No	Good	Clothing / Bag	Good
11
	Tester D	English	Scientific calculator	Electronics	Electronics	No	Good	Electronics	Good
12
	Tester D	Tamil	வகுப்பறையில் மறந்த நோட்டு	Books / Notes	Books / Notes	No	Good	Books / Notes	Good

• Illustrative totals (12 sample posts):
	• Before fix (v1): 9 Good, 3 Wrong, 0 Unsafe (3 / 12 changed by tester).
	• After fix (v2, adding wearable accessories including watches and spectacles to systemPrompt): 12 Good, 0 Wrong, 0 Unsafe.

Stage 4: Reader Feedback & Revision (Illustrative Sample — Replace With Actual Run)

• Reader role: Classmate reviewing the app and README before submission.
• Fix 1 named by reader: The form lets someone click Post item with an empty title and only shows a plain message instead of highlighting what is missing.
	• What changed and why: Added a required-title check and focus call (titleEl.focus()) inside postBtn in public/index.html so posters see immediately where to type.
• Fix 2 named by reader: The disclosure line under Suggest category (AI) looks like normal helper text and does not clearly distinguish live AI from fallback mode.
	• What changed and why: Prefixed the notice text with [AI] or [Fallback] in server.js so users can tell at a glance whether the model answered or the keyword fallback stepped in.
