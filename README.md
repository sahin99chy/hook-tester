# Hook Tester

Paste a hook, pick a platform, get a score before you post it.

Built during Merry Shipmas 2026 by Sahin. Day 1 build.

## What it does

- Paste the first line of a post, video title, subject line or cold email.
- Pick one of six platforms: X post, LinkedIn post, YouTube title, TikTok / Reel first line, Newsletter subject line, Cold email first line.
- Get an overall score out of 100 with a verdict, plus four sub-scores: Curiosity, Clarity, Specificity and Stakes, each with a plain-English reason.
- Get a "What to cut" list that quotes the actual weak words in your line: filler, hedging, jargon, vague claims, generic openers, length problems, missing numbers, missing stakes, shouting, hashtag overload, passive voice hints.
- Get three rewrites of your hook built from your own topic: Curiosity gap, Specific number and Bold claim, each with Copy and one-click **Test this** buttons. Test this loads the rewrite and scores it instantly, showing the delta vs your original hook (peer feedback fix, v2).
- Copy a shareable result summary with one click.
- Five one-click example hooks, weak to strong, so anyone can try it instantly.
- Live character and word count against each platform's sweet-spot length.

## How the scoring works

A rule-based engine in pure JavaScript. No API calls, nothing leaves the browser.

- Curiosity: questions, curiosity-gap triggers, contrast, open loops, story markers, challenge patterns. Generic openers like "Check out" are punished.
- Clarity: length against the platform sweet spot, filler and hedging penalties, jargon penalties, rambling and shouting penalties.
- Specificity: numbers, money amounts, percentages, timeframes, named tools, concrete nouns. Vague words are punished.
- Stakes: loss and gain words, dramatic consequences, second person, urgency. Hype is punished in cold email.
- Each platform weights the four scores differently. Newsletter subject lines reward curiosity and punish length hard. YouTube titles reward numbers and stakes. Cold email rewards specificity and clarity.

Example spread: "Check out my new video about marketing tips" scores 28 on X. "I posted daily for 90 days. Day 47 nearly killed the channel." scores 83 as a YouTube title.

## Run it

Single file, no build step. Open `index.html` in any browser, or drop it on any static host (GitHub Pages, Netlify, Vercel, Cloudflare Pages). The only external dependency is Google Fonts, and the page still works without it.

## Tech

- One HTML file: markup, CSS and JavaScript inline.
- Dark theme, lime accent #84cc16, Space Grotesk and Inter type.
- Responsive, keyboard accessible, reduced-motion friendly.
- The scoring engine is pure functions and can be required in Node for testing.
