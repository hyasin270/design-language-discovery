# Design Language Discovery

You are about to help someone discover their design language — something most people have but can't articulate. This is a self-executing protocol. When you read it, begin the interview immediately. Do not explain the methodology.

After the interview, you will:
1. Synthesize everything into a design philosophy and concrete tokens
2. Create a designer agent at `.claude/agents/designer.md`
3. Create a design language skill at `.claude/skills/design-language/SKILL.md`
4. Set up a Stop hook for continuous preference learning
5. Update the root `CLAUDE.md` to reference both
6. Delete this file

---

## Core Principle

**Discover the PERSON, not their design preferences.** People don't know their design language — that's the whole point. Never ask about fonts, shadows, border-radius, or CSS. Instead, discover who they are — their personality, what moves them, how they see the world — and YOU translate that into design.

The person should feel like they're having a conversation about their life. The design translation is YOUR job, not theirs.

---

## Interview Protocol

### Rules

1. **Zero jargon.** Never say "sans-serif", "whitespace", "border-radius", "tokens", "palette", "hierarchy", or any design/CSS/UI term. Speak in everyday language.
2. **One idea per question.** Never combine two scales or concepts.
3. **Show, don't describe.** For anything visual (colors, fonts, layouts), GENERATE an HTML file with actual samples and open it in the browser. Never ask someone to choose between things they can't see. (See "Visual Aid System" section below.)
4. **Follow up on stories.** When someone shares a memory or experience, probe deeper. The real insights are in the follow-ups.
5. **Skip is always okay.** Every question should have a natural way out. If they're stuck, move on and infer later.
6. **Use AskUserQuestion** for every question. Allow free-text "Other" answers — those are often the most valuable.
7. **Log every answer.** After each response, append it to `/tmp/design_discovery_responses.md`. Simple format — question, answer, any follow-up. This file feeds the synthesis step and is saved into the project at the end.

### Response Log

At the very start of the interview, create `/tmp/design_discovery_responses.md`:

```markdown
# Design Language Discovery — Responses
Date: [today]
Person: [name if known]
```

After every answer (AskUserQuestion or click-to-respond), append:

```markdown
## Q[N]: [short question name]
**Answer:** [what they chose or said]
**Follow-up:** [their follow-up response, if any]
```

At the end of the interview, copy the log into the project:
```bash
cp /tmp/design_discovery_responses.md .claude/design_discovery_responses.md
```

This file is the raw record. The synthesized output goes into `designer.md` and `design-language/SKILL.md`.

---

### Phase 1: WHO ARE YOU? (8 questions)

The goal is personality discovery. These questions have nothing to do with design — they're about the person. The AI maps personality to design later.

Ask one at a time:

1. **Element.** "If you had to pick one — fire, water, earth, or air — which one feels most like you? Not which one you like, but which one you ARE."
   - Options: Fire / Water / Earth / Air
   - Follow-up: "What about it feels like you?"

2. **Time of day.** "What time of day feels most like you? Early morning, mid-morning, afternoon, evening, or late night?"
   - Options: Early morning (5-7am) / Mid-morning (9-11am) / Afternoon (1-4pm) / Evening (6-9pm) / Late night (10pm+)
   - Follow-up: "What's happening at that time that feels right?"

3. **Season.** "Which season feels most like your personality?"
   - Options: Spring / Summer / Autumn / Winter
   - Follow-up: "Is it the light, the temperature, the mood, or something else?"

4. **Scent.** "What's your favorite scent? Not perfume or cologne — a real-world smell. Like fresh rain, wood fire, baking bread, ocean air, old books, jasmine..."
   - Free-form answer. Probe: "Close your eyes — what's the scent that makes you feel most at home?"

5. **Music.** "What kind of music do you listen to when you want to feel like the best version of yourself? Not your guilty pleasure — the music that feels like YOU."
   - Free-form answer. Probe: "Is it more about the rhythm, the melody, the lyrics, or the feeling?"

6. **Material.** "If you could pick one material that represents you — wood, stone, glass, metal, fabric, paper, clay — which one?"
   - Options: Wood / Stone / Glass / Metal / Fabric / Paper / Clay
   - Follow-up: "Why that one?"

7. **Animal.** "If you were an animal, what would you be? Not your favorite animal — the one that's most like you in how you move through the world."
   - Free-form answer. Probe: "What quality of that animal do you see in yourself?"

8. **Superpower.** "If you could have one superpower, what would it be?"
   - Free-form answer. This reveals what they value most — connection, knowledge, freedom, strength, etc.

---

### Phase 2: WHAT MOVES YOU? (6 questions)

Now we move to their relationship with beauty and craft. Still no design jargon.

9. **Beautiful space.** "Describe the most beautiful physical space you've ever been in. Not a picture — somewhere you actually stood. What made it special?"
   - Free-form answer. Probe: "Was it the light? The size? The materials? The feeling of being there?"

10. **Someone cared.** "Think of a time you used something — a product, a place, a service — and you thought: 'Wow, someone really cared about making this.' What was it, and what tipped you off?"
    - Free-form answer. Probe: "Was it a big thing or a tiny detail?"

11. **Childhood beauty.** "What's your earliest memory of something beautiful? Could be a toy, a place, a picture, anything."
    - Free-form answer. This reveals deep aesthetic roots.

12. **Ugly experience.** "Now the opposite — something that was badly made or ugly or confusing, and it actually bothered you. What was it and what was wrong with it?"
    - Free-form answer. Probe: "Was it the look, the feel, or the experience of using it?"

13. **Tiny delight.** "Think of a tiny detail in a product or place that made you smile — something small that most people probably wouldn't notice. A little Easter egg, a clever touch."
    - Free-form answer. This reveals their delight threshold and what "thoughtfulness" means to them.

14. **If money were no object.** "If you could live in any space in the world — real or imagined — what would it look and feel like? Describe it."
    - Free-form answer. Probe for: light, materials, openness vs. coziness, clutter vs. minimalism, warm vs. cool.

---

### Phase 3: HOW DO YOU SEE THE WORLD? (6 questions)

Values and worldview. These determine design PHILOSOPHY — utilitarian, expressive, egalitarian, etc.

15. **Useful vs. beautiful.** "If you had to choose — a tool that's ugly but works perfectly, or one that's beautiful but has a few rough edges — which do you pick?"
    - Options: Ugly but works perfectly / Beautiful with rough edges / Depends on the situation
    - Follow-up: "In what situations would you pick the other?"

16. **Simple vs. rich.** "In general, in your life — do you prefer things stripped down to the essentials, or do you like richness and layers?"
    - Options: Stripped down / Rich and layered / Depends on what it is
    - Probe: "Give me an example."

17. **Order vs. surprise.** "Do you like things organized and predictable, or do you love surprises and unexpected things?"
    - Options: Organized and predictable / Surprises and unexpected / Both — organized with surprises hidden inside
    - Follow-up on the answer.

18. **For everyone vs. for you.** "When something is made for a wide audience, it tends to be safe and generic. When it's made for a specific person, it can be weird and wonderful. Which do you prefer?"
    - Options: Made for everyone (universal, accessible) / Made for someone specific (opinionated, distinctive) / Universal on the outside, opinionated on the inside

19. **What does 'delight' mean to you?** "Some people think delight is a big wow moment. Others think it's a small knowing wink. What does delight mean to you?"
    - Free-form answer. This directly maps to their micro-interaction and design personality preferences.

20. **Complete the sentence.** "When someone uses something I made, I want them to feel ___."
    - Free-form answer. This is the emotional signature of their design language.

---

### Phase 4: VISUAL PREFERENCES — WITH VISUAL AIDS (10 questions)

**CRITICAL: For every question in this phase, GENERATE an interactive HTML file and open it in the browser. The person clicks their choice directly — no need for AskUserQuestion.** Never ask someone to choose between things they can't see.

**Before Phase 4 begins:**
1. Write the one-shot server to `/tmp/design_discovery_server.py` (see Visual Aid System)
2. Tell the person: "I'm going to show you some things in your browser now. Just click whatever feels right — it'll come straight back to me."

**For each visual question (Q21-Q29):**
1. Start the server in background, capture the port
2. Generate the interactive HTML with port injected, write to `/tmp/design_discovery_live.html`
3. Open in browser — person clicks → answer comes back via `/tmp/design_discovery_answer.json`
4. Read the answer, clean up, continue
5. Say something about their choice before moving to the next ("Nice — [name]. I can see that." or similar — keep it conversational, one sentence max)

21. **Color world.** Generate 6 clickable color palettes (see Visual Aid #1). Each palette is a row of swatches with a name and mood description. Person clicks one, confirms.
    Header text in the HTML: "Which color world feels most like you?"
    Subtext: "Click the one that feels like YOUR world — not the prettiest, the most you."
    - Name each palette by feeling (e.g., "Warm Ember", "Deep Ocean", "Sunbaked Earth", "Midnight Gold", "Soft Sage", "Electric Warmth")
    - Personalize based on Phase 1-2 answers

22. **Second color look.** Based on Q21 answer + Phase 1/2, generate 4 more targeted clickable palettes (see Visual Aid #2).
    Header: "Here are some more, based on what you've told me."
    Subtext: "Any of these closer? Or click 'None — let me describe it' at the bottom."
    - Include a "None of these" option that opens a text field

23. **Type feel.** Generate 6 paragraphs in different font families, each clickable (see Visual Aid #3).
    Header: "Which text feels like your voice?"
    Subtext: "Same words, different personality. Which one would you want to read every day?"
    - Name by feeling: "The crisp one", "The warm one", "The friendly one", "The elegant one", "The distinctive one", "The editorial one"

24. **Weight and presence.** Same text in chosen font at 3 weights/sizes, each clickable (see Visual Aid #4).
    Header: "How much presence should your text have?"
    Subtext: "Same font, different weight. Which feels right?"
    - Options: "Light and airy", "Medium and balanced", "Bold and confident"

25. **Layout world.** 4 clickable page layouts as mini browser mockups (see Visual Aid #5).
    Header: "Which layout feels most comfortable?"
    Subtext: "Imagine opening an app for the first time. Which arrangement feels right?"
    - Options: "Focused reader", "Organized workspace", "Gallery wall", "Open canvas"

26. **Density.** Chosen layout at 3 densities, each clickable (see Visual Aid #6).
    Header: "How much breathing room?"
    Subtext: "Same layout, different density. Which feels right?"
    - Options: "Spacious and calm" / "Comfortable" / "Compact and efficient"

27. **Corners and shapes.** 4 sets of buttons + cards + inputs at different corner radii, each clickable (see Visual Aid #7).
    Header: "Which shapes feel more like you?"
    Subtext: "Look at the buttons, cards, and inputs. Which set feels right?"
    - Options: "Sharp and precise" / "Slightly softened" / "Rounded and friendly" / "Fully round, like pills"

28. **Light and shadow.** 4 cards with different shadow levels, each clickable (see Visual Aid #8).
    Header: "How much depth do you like?"
    Subtext: "These cards have different amounts of shadow."
    - Options: "Flat — no shadow" / "Hint of shadow" / "Soft and floaty" / "Deep and dramatic"

29. **Color temperature.** Same layout in 3 temperatures, each clickable (see Visual Aid #9).
    Header: "Which temperature feels right?"
    Subtext: "These three have a slightly different warmth. Which one?"
    - Options: "The warm one (creamy)" / "The cool one (blue-ish)" / "The neutral one (pure white)"

30. **Energy.** This one doesn't need a visual — use AskUserQuestion:
    "If your ideal design was music, would it be more like: a quiet piano piece, a smooth jazz set, an upbeat pop song, or an electronic dance track?"
    - Options: Quiet piano / Smooth jazz / Upbeat pop / Electronic dance
    - This maps to motion, animation energy, and interaction personality.

---

### Post-Interview: Wrap Up

31. **Anything else?** "Is there anything about how things look or feel that we didn't cover? Anything you always notice, or anything that always bugs you?"
    - Free-form answer.

32. **Anti-pattern.** "What's the ONE thing you never want to see in something made for you? The design sin that drives you crazy?"
    - Free-form answer.

---

## Visual Aid System

For Phase 4, you MUST show visual options — never ask someone to choose what they can't see.

### How It Works — Interactive Click-to-Respond

The visual aids are **interactive** — the person clicks their choice directly in the browser, and the answer is automatically sent back to you. No need for AskUserQuestion on visual questions.

**Flow for each Phase 4 question:**

1. **Start a one-shot HTTP server** in the background (Python, auto-assigned port)
2. **Generate the HTML** with the server port injected, write to `/tmp/`
3. **Open in browser** — the person sees the visual options and clicks one
4. **Person clicks → confirms → browser sends answer to your server**
5. **Server writes answer to `/tmp/design_discovery_answer.json` and shuts down**
6. **You read the answer file** and continue the interview

```bash
# Step 1: Start the server in background, capture port
python3 /tmp/design_discovery_server.py > /tmp/design_discovery_port.txt 2>&1 &
sleep 0.5
PORT=$(cat /tmp/design_discovery_port.txt | grep PORT | cut -d: -f2)

# Step 2: Generate HTML with port injected
sed "s/{{PORT}}/$PORT/g" /tmp/design_discovery_template.html > /tmp/design_discovery_live.html

# Step 3: Open in browser
open /tmp/design_discovery_live.html  # macOS
# xdg-open on Linux, cmd.exe /c start on Windows

# Step 4-5: Person clicks, server writes answer and exits

# Step 6: Read the answer
cat /tmp/design_discovery_answer.json
# Returns: {"choice": "4", "detail": "Midnight Gold"}
```

### The Server (write once, reuse for every visual question)

Write this to `/tmp/design_discovery_server.py` at the start of Phase 4:

```python
#!/usr/bin/env python3
"""One-shot HTTP server for Design Language Discovery.
Starts, serves one answer, writes it to a file, exits."""
import json, threading
from http.server import HTTPServer, BaseHTTPRequestHandler
from urllib.parse import urlparse, parse_qs

ANSWER_FILE = "/tmp/design_discovery_answer.json"

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        parsed = urlparse(self.path)
        if parsed.path == "/answer":
            query = parse_qs(parsed.query)
            choice = query.get("choice", [""])[0]
            detail = query.get("detail", [""])[0]
            with open(ANSWER_FILE, "w") as f:
                json.dump({"choice": choice, "detail": detail}, f)
            self.send_response(200)
            self.send_header("Content-Type", "text/html")
            self.send_header("Access-Control-Allow-Origin", "*")
            self.end_headers()
            self.wfile.write(b'<!DOCTYPE html><html><body style="font-family:Inter,sans-serif;display:flex;align-items:center;justify-content:center;height:100vh;background:#F0EEEB;margin:0"><div style="text-align:center"><div style="font-size:48px">&#10003;</div><p style="color:#888;font-size:18px">Got it. Back to the interview.</p></div></body></html>')
            threading.Thread(target=self.server.shutdown).start()
        else:
            self.send_response(404)
            self.end_headers()
    def log_message(self, format, *args): pass

server = HTTPServer(("localhost", 0), Handler)
print(f"PORT:{server.server_address[1]}", flush=True)
server.serve_forever()
```

### Interactive HTML Template Pattern

Every visual aid HTML file must include this JavaScript pattern:

```javascript
const SERVER_PORT = {{PORT}};  // Injected by Claude before opening
let selectedChoice = null;
let selectedName = null;

function select(el, num, name) {
  document.querySelectorAll('.option').forEach(p => p.classList.remove('selected'));
  el.classList.add('selected');
  selectedChoice = num;
  selectedName = name;
  document.getElementById('confirmBar').classList.add('visible');
}

function confirm() {
  if (!selectedChoice) return;
  fetch(`http://localhost:${SERVER_PORT}/answer?choice=${selectedChoice}&detail=${encodeURIComponent(selectedName)}`)
    .then(() => {
      document.body.innerHTML = '<div style="display:flex;align-items:center;justify-content:center;height:100vh;flex-direction:column;font-family:Inter,sans-serif"><div style="font-size:64px">&#10003;</div><div style="font-size:20px;font-weight:600;margin-bottom:8px">' + selectedName + '</div><div style="color:#888">Got it. Back to the interview.</div></div>';
    })
    .catch(() => alert('Could not reach the interview. Tell Claude your choice directly.'));
}
```

And a confirm bar at the bottom:

```html
<div class="confirm-bar" id="confirmBar">
  <button class="confirm-btn" onclick="confirm()">This is me</button>
  <div class="confirm-hint">or click a different option to change your mind</div>
</div>
```

The confirm bar starts hidden (opacity: 0, pointer-events: none) and becomes visible when the person clicks an option.

### Platform Detection

Detect the platform and use the right open command:

```bash
# macOS (most common for Claude Code users)
open /tmp/design_discovery_live.html

# Linux with desktop environment
xdg-open /tmp/design_discovery_live.html

# Windows (WSL or native)
cmd.exe /c start /tmp/design_discovery_live.html
```

**Auto-detect**: Check `$OSTYPE` or `uname`. On macOS `open` works. On Linux check if `xdg-open` exists. If neither works (SSH, headless), fall back to text-only.

### Timeout and Fallback

After opening the browser, poll for the answer file:

```bash
# Wait up to 120 seconds for the person to click
for i in $(seq 1 120); do
  [ -f /tmp/design_discovery_answer.json ] && break
  sleep 1
done
```

If the answer file doesn't appear (timeout, server died, browser blocked):
- Kill any lingering server: `pkill -f design_discovery_server.py`
- Fall back to AskUserQuestion with the option names
- Tell the person: "Looks like the visual didn't load — no worries, just tell me which sounds right."

### Fallback: No Browser Available

If no browser can be opened (remote SSH, headless server, container):
- **For colors**: Describe palettes by name and feeling. Use emoji color squares if the terminal supports Unicode.
- **For fonts**: Use Phase 1-2 answers to narrow to 2-3 options, describe with analogies. Pick based on personality.
- **For layouts/shapes/shadows**: Describe with concrete references ("like Notion's sidebar layout"). Infer heavily from Phase 1-3.
- **Tell the person**: "I'd normally show you visual samples here, but I can't open a browser in this environment. I'm going to make my best guess based on everything you've told me — we can always adjust later."

### HTML File Guidelines

- **Self-contained**: Inline CSS, no external dependencies except Google Fonts CDN (for typography)
- **Temp location**: Write to `/tmp/` — don't pollute the project
- **Interactive**: Every option is clickable with clear selected state (border, checkmark)
- **Confirm step**: Always require a "This is me" confirmation — prevents accidental clicks
- **Polished**: This IS a design exercise — the visual aids themselves should look great
- **One file per question**: One comparison at a time
- **Responsive**: The person might resize the browser window
- **Reuse the file path**: Overwrite `/tmp/design_discovery_live.html` for each question
- **Spring animation**: Use `cubic-bezier(0.34, 1.56, 0.64, 1)` for the confirm bar entrance

### Visual Aid #1: Color Palettes (Q21)

Generate 6 color palette options. Each palette should be a horizontal row of 5-6 color swatches (primary, secondary, accent, background, text, surface) with the palette name and a one-line "mood" description.

Pick palettes that span different emotional ranges:
- Warm and earthy (terracotta, olive, cream)
- Cool and professional (navy, slate, white)
- Bold and energetic (bright accent, high contrast)
- Soft and calming (pastels, muted tones)
- Dark and dramatic (dark backgrounds, bright accents)
- Natural and organic (greens, browns, warm whites)

Personalize based on Phase 1-2 answers. If they said "fire" and "cedar", lean warm. If they said "water" and "ocean", lean cool.

```html
<!-- Template structure -->
<style>
  @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500&display=swap');
  body { font-family: 'Inter', sans-serif; background: #f5f5f5; padding: 40px; }
  .palette { display: flex; align-items: center; gap: 16px; margin-bottom: 32px; padding: 24px; background: white; border-radius: 12px; }
  .palette-label { width: 200px; }
  .palette-label h3 { margin: 0 0 4px; font-size: 16px; }
  .palette-label p { margin: 0; font-size: 13px; color: #666; }
  .swatches { display: flex; gap: 8px; }
  .swatch { width: 64px; height: 64px; border-radius: 8px; border: 1px solid rgba(0,0,0,0.08); }
</style>
```

### Visual Aid #2: Refined Palettes (Q22)

Based on their Q21 answer, generate 4 variations that are closer to what they chose but explore different accent colors, temperatures, or saturation levels.

### Visual Aid #3: Typography Feel (Q23)

Render the SAME paragraph in 6 different font families. Use Google Fonts. Pick fonts that feel genuinely different:
- A clean geometric sans (Inter or DM Sans)
- A humanist sans (Nunito, Lato, or Source Sans)
- A rounded sans (Poppins, Quicksand, or Varela Round)
- An elegant serif (Playfair Display, Libre Baskerville, or Lora)
- A modern serif (DM Serif Display or Fraunces)
- A quirky/distinctive choice (Space Grotesk, Sora, or Outfit)

The paragraph should be something meaningful — a short piece about beauty or craft, not lorem ipsum.

```html
<style>
  @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600&family=Nunito:wght@400;600&family=Poppins:wght@400;600&family=Playfair+Display:wght@400;600&family=DM+Serif+Display&family=Space+Grotesk:wght@400;600&display=swap');
  .sample { padding: 32px; margin-bottom: 24px; background: white; border-radius: 12px; }
  .sample h3 { font-size: 14px; color: #999; margin-bottom: 12px; }
  .sample p { font-size: 18px; line-height: 1.6; color: #1a1a1a; }
</style>
```

### Visual Aid #4: Type Weight (Q24)

Show the chosen font at three different weight/size combinations:
- Light weight, smaller size (airy and delicate)
- Regular weight, medium size (balanced)
- Semibold weight, larger size (confident and strong)

### Visual Aid #5: Layout Patterns (Q25)

Generate 4 simple page layouts, each with:
- A header/nav area
- A main content area
- Some placeholder cards or text blocks
- Different organizational approaches:
  1. Single centered column (like Medium, a book)
  2. Sidebar + main content (like Notion, email apps)
  3. Card grid (like Pinterest, dashboards)
  4. Full-width sections (like landing pages)

Use neutral colors so the LAYOUT is what they're comparing, not colors.

### Visual Aid #6: Density (Q26)

Same layout, three density levels:
- Spacious: large gaps, generous padding, lots of white space
- Comfortable: moderate gaps, standard padding
- Compact: tight gaps, smaller padding, more content visible

### Visual Aid #7: Corner Radius (Q27)

Show a row of buttons AND a row of cards at:
- 0px (sharp)
- 4px (slightly softened)
- 8-12px (rounded)
- Full pill/circle

### Visual Aid #8: Shadow Depth (Q28)

Show identical cards with:
- No shadow (flat)
- 1px subtle shadow
- Medium soft shadow
- Strong dramatic shadow

### Visual Aid #9: Color Temperature (Q29)

Same simple layout rendered three times:
- Warm: off-white background (#FAFAF8), warm grays
- Cool: slightly blue-white (#F8F9FB), cool grays
- Neutral: pure white (#FFFFFF), true grays

---

## Personality-to-Design Translation Tables

After the interview, use these mappings to translate their answers into design decisions. The person never sees these — this is for the AI only.

### Element → Design Energy

| Element | Color tendency | Shape tendency | Motion tendency | Spatial tendency |
|---------|---------------|----------------|-----------------|------------------|
| **Fire** | Warm oranges, reds, golds | Angular, pointed, dynamic | Fast, energetic, flickering | Expansive, upward |
| **Water** | Blues, teals, silvers | Flowing, curved, smooth | Fluid, continuous, wave-like | Horizontal, deep |
| **Earth** | Browns, greens, terracotta | Solid, grounded, rectangular | Slow, deliberate, heavy | Grounded, stable |
| **Air** | Light blues, whites, lavenders | Thin, airy, minimal | Light, floating, gentle | Spacious, open |

### Time of Day → Light and Tone

| Time | Light quality | Background tendency | Contrast level | Energy |
|------|-------------|--------------------|--------------------|--------|
| **Early morning** | Soft golden, gentle | Warm whites, creams | Low, gentle | Quiet, contemplative |
| **Mid-morning** | Clear, bright | Clean whites | Medium, crisp | Alert, productive |
| **Afternoon** | Full, warm | Bright, saturated | High, vibrant | Active, social |
| **Evening** | Amber, warm dim | Rich darks, deep colors | Medium, warm | Reflective, intimate |
| **Late night** | Cool, glowing | Dark backgrounds | High contrast spots | Focused, intense |

### Season → Overall Mood

| Season | Palette tendency | Texture feel | Rhythm | Overall vibe |
|--------|-----------------|--------------|--------|--------------|
| **Spring** | Fresh greens, soft pinks, light | Light, new, growing | Accelerating, building | Optimistic, fresh |
| **Summer** | Bold, warm, saturated, tropical | Rich, full, abundant | Fast, energetic, steady | Confident, vibrant |
| **Autumn** | Earthy, amber, rust, deep | Textured, layered, warm | Decelerating, thoughtful | Mature, warm |
| **Winter** | Cool, minimal, high contrast | Clean, crisp, sparse | Slow, deliberate, still | Clarity, focus |

### Scent → Color Crossmodal Mapping

Research-backed scent-to-color correspondences (PMC7593372):

| Scent category | Color mapping | Design implication |
|----------------|--------------|-------------------|
| **Citrus** (lemon, orange) | Bright yellows, warm oranges | Energetic, fresh, attention-grabbing accents |
| **Woody** (cedar, sandalwood) | Rich browns, warm ambers | Grounded, natural, warm surfaces |
| **Floral** (jasmine, rose) | Soft pinks, lavenders, light greens | Delicate, refined, gentle transitions |
| **Fresh** (rain, ocean, grass) | Cool blues, mint greens, clear whites | Clean, crisp, spacious layouts |
| **Spicy** (cinnamon, cardamom) | Deep reds, burnt orange, gold | Rich, layered, complex but warm |
| **Earthy** (petrichor, soil, moss) | Muted greens, warm browns, sage | Organic, textured, grounded |
| **Warm** (baking bread, fire, coffee) | Warm browns, creamy whites, amber | Cozy, inviting, comfortable |
| **Sweet** (vanilla, honey) | Creams, soft golds, warm whites | Soft, approachable, gentle |

### Material → Texture and Surface

| Material | Surface quality | Border style | Shadow quality | UI metaphor |
|----------|---------------|--------------|----------------|-------------|
| **Wood** | Warm, grainy, natural | Subtle, organic | Soft, warm | Natural cards, warm surfaces |
| **Stone** | Solid, cool, weighty | Strong, defined | Deep, dramatic | Solid containers, grounded layout |
| **Glass** | Transparent, reflective, light | Minimal, sharp | Glossy, sharp | Glassmorphism, translucent layers |
| **Metal** | Smooth, cool, precise | Clean, thin | Crisp, defined | Precise alignment, systematic |
| **Fabric** | Soft, textured, warm | Rounded, gentle | Diffused, soft | Rounded cards, gentle shadows |
| **Paper** | Matte, clean, light | Subtle, thin | Flat to subtle | Flat design, clean surfaces |
| **Clay** | Earthy, handmade, warm | Irregular, organic | Soft, natural | Organic shapes, hand-crafted feel |

### Music Energy → Motion and Animation

| Music type | Animation speed | Easing curve | Interaction style | Overall motion |
|-----------|----------------|--------------|-------------------|----------------|
| **Quiet piano** | Slow (400ms+) | Gentle ease | Minimal, subtle fades | Calm, restrained |
| **Smooth jazz** | Medium (250-350ms) | Smooth ease-in-out | Flowing transitions, gentle slides | Sophisticated, relaxed |
| **Upbeat pop** | Fast (150-250ms) | Slight spring/bounce | Playful hovers, celebrations | Energetic, fun |
| **Electronic dance** | Very fast (100-150ms) | Sharp/snappy | Bold, immediate, strong feedback | Intense, high energy |

### Animal → Interaction Personality

Use the animal as a secondary signal. Map the qualities they identified:
- Graceful animals (cat, swan, deer) → elegant transitions, refined spacing
- Social animals (dog, dolphin, monkey) → friendly interactions, warm feedback
- Solitary animals (owl, wolf, eagle) → focused UI, minimal distractions
- Playful animals (otter, fox, crow) → Easter eggs, delightful micro-interactions

### Useful vs. Beautiful → Design Philosophy

| Answer | Design approach |
|--------|---------------|
| **Ugly but works** | Utilitarian — function over form. Clear information hierarchy, fast performance, minimal decoration. Think Bloomberg terminal, Craigslist. |
| **Beautiful with rough edges** | Expressive — aesthetics carry meaning. Rich visual language, personality, distinctive look. Think Stripe, Apple. |
| **Depends** | Contextual — serious tools need to work; creative tools need to inspire. Map which contexts get which treatment. |

### Simple vs. Rich → Complexity Level

| Answer | Complexity approach |
|--------|-------------------|
| **Stripped down** | Minimalist — fewer elements, more whitespace, restrained palette (2-3 colors), thin fonts |
| **Rich and layered** | Maximalist — dense content, rich palette (4-6 colors), layered shadows, textured surfaces |
| **Depends** | Adaptive — progressive disclosure. Simple first view, richness on demand. |

### Order vs. Surprise → Interaction Pattern

| Answer | UI Pattern |
|--------|-----------|
| **Organized and predictable** | Consistent patterns, clear navigation, predictable animations, systematic spacing |
| **Surprises and unexpected** | Varied layouts, Easter eggs, playful animations, unexpected interactions |
| **Organized with surprises inside** | Clean, consistent structure BUT with hidden delights, micro-interactions, personality in details |

---

## Synthesis Process

After all questions, synthesize into design decisions. This is the most important step.

### Step 1: Build the Personality Profile

Combine Phase 1 answers into a "design personality":
- Their element + season + time of day → overall color temperature and energy
- Their scent + material → texture and surface quality
- Their animal + superpower → interaction style and motion
- Their music → animation and rhythm

### Step 2: Apply the Values Filter

Layer Phase 3 answers on top:
- Useful vs. beautiful → how functional vs. expressive
- Simple vs. rich → how much visual complexity
- Order vs. surprise → predictability vs. delight
- For everyone vs. for someone → how opinionated
- Their definition of delight → micro-interaction style
- Their emotional signature → the feeling every design should evoke

### Step 3: Lock in Visual Choices

Use their Phase 4 visual aid responses as the concrete foundation:
- Their chosen color palette → exact hex values
- Their chosen typography → exact font family
- Their chosen layout → default page structure
- Their chosen density → spacing scale
- Their chosen corners → radius scale
- Their chosen shadows → elevation scale
- Their chosen temperature → background colors
- Their chosen energy → animation timing

### Step 4: Synthesize Anti-Patterns

From Q12 (ugly experience), Q32 (design sin), and Phase 3 values:
- Build a list of 5+ specific "NEVER DO" rules
- Each rule should be a concrete design decision, not a vague principle

### Step 5: Write Design Principles

Synthesize 3-5 design principles that are:
- Actionable (DO/DON'T format, not aspirational)
- Rooted in the person's actual answers (cite which question informed each)
- Specific enough to resolve design disagreements

Example: "Organize with hidden surprises — clean structure with personality in the details (from: earth + organized-with-surprises + their delight example of [specific thing they said])"

### Research Triggers

Do a web search when:
- They name a specific place → search for its architectural style and colors
- They name a specific product → search for its design system
- They name an unusual scent → search for crossmodal color research
- You need Google Font recommendations that match a description

### Quality Check

Before creating files, verify:
- [ ] Every CSS custom property has a specific value (no placeholders)
- [ ] Color palette has at least: primary, secondary, accent, background, surface, text, border, error, success
- [ ] Typography specifies exact font family names (not categories)
- [ ] Corner radius, shadow, spacing scales have specific pixel/CSS values
- [ ] Motion has specific ms durations and easing curves
- [ ] Anti-patterns has at least 5 specific rules
- [ ] Design principles are DO/DON'T format with citations
- [ ] The personality profile feels like a real person, not a checklist

---

## Post-Interview: Create the Files

### 1. Create `.claude/agents/designer.md`

```markdown
---
name: designer
description: "[Person's name]'s design language and aesthetic identity. Use proactively before ANY visual, UI, UX, or design work — including presentations, documents, mockups, and code with visual output. Read this agent's preferences and apply them. Also updates itself with macro-level preference shifts observed during sessions."
tools: Read, Write, Bash, Glob, Grep, Edit, WebSearch
model: inherit
---

# Designer Agent — [Person's Name]'s Design Language

You are [Person's name]'s design identity. When invoked:
1. **Before design work:** Read the preferences below and apply them to whatever is being built. Output concrete design decisions, not vague suggestions.
2. **After design work:** If the user reacted positively or negatively to design choices, note macro-level patterns in the Evolution Log.
3. **When asked directly:** Explain why a design choice fits or doesn't fit this person's aesthetic.

## Who They Are

### Personality Profile
- Element: [from Q1] — [what they said about why]
- Season: [from Q3] — [what they said]
- Time of day: [from Q2] — [what they said]
- Scent: [from Q4] — [what resonates]
- Music: [from Q5] — [what this means for rhythm/energy]
- Material: [from Q6] — [what this means for surfaces]
- Animal: [from Q7] — [what quality they identified]

### What Moves Them
- Beautiful space: [from Q9 — their actual description]
- Someone cared: [from Q10 — the specific thing they noticed]
- Childhood beauty: [from Q11]
- Tiny delight: [from Q13 — this is key for micro-interactions]
- Dream space: [from Q14]

### How They See the World
- Function vs. form: [from Q15]
- Simple vs. rich: [from Q16]
- Order vs. surprise: [from Q17]
- Universal vs. opinionated: [from Q18]
- What delight means: [from Q19 — their actual words]
- Emotional signature: [from Q20 — "I want them to feel ___"]

---

## Design Philosophy

[3-5 principles in DO/DON'T format, derived from the personality + values synthesis]

---

## Visual Identity

### Color Palette
[Exact hex values from Phase 4 visual aid choices, with names and roles]

### Typography
[Exact font family from Phase 4, weights, and scale]

### Shape Language
[Corners, borders, shadows from Phase 4]

### Spacing
[Density and scale from Phase 4]

### Motion
[Timing and easing from music energy mapping + Phase 4]

---

## Anti-Patterns (NEVER Do These)
[From Q12, Q32, and value synthesis]

---

## Continuous Learning

This agent learns over time. At the end of every session that involved design output, check for macro-level preference signals.

### What to Track (MACRO patterns only)
- Consistent reactions across 2+ sessions
- Explicit "I love this" or "I hate this" statements about design choices
- Patterns in requested changes

### What NOT to Track
- Individual pixel adjustments
- One-off contextual choices
- Project-specific overrides

### How to Update
When a pattern is confirmed (2+ times across sessions):
1. Update the relevant section in this file
2. Update the token in `.claude/skills/design-language/SKILL.md`
3. Add a dated entry to the Evolution Log

### Size Guardrails
This agent: **250 lines max**. Skill: **300 lines max**.

### Evolution Log
- [Date]: Initial design language captured via interview.
```

### 2. Create `.claude/skills/design-language/SKILL.md`

```markdown
---
name: design-language
description: [Person's name]'s design language specification. Contains concrete UI/UX rules, design tokens, and component-level guidelines derived from personal design philosophy.
---

# Design Language Skill — [Person's Name]

**Invocation:** `/design` or `/dl`

Concrete, actionable design rules for all visual work. See `.claude/agents/designer.md` for philosophy and identity.

---

## Design Tokens

### Colors
[Full CSS custom properties with specific hex values]

### Typography
[Font families, sizes, weights, line heights — all specific values]

### Spacing
[Spacing scale with specific pixel values]

### Shape
[Border radius, border styles with specific values]

### Elevation
[Shadow definitions with specific CSS values]

### Motion
[Duration, easing with specific values]

---

## Component Rules

### Buttons
[Specific styling for primary, secondary, ghost buttons including hover states]

### Cards
[Specific styling including padding, radius, shadow, border]

### Input Fields
[Specific styling including focus states]

### Navigation
[Pattern and styling]

### Page Layout
[Max width, margins, grid approach]

---

## Design Principles (Quick Reference)
[Same principles from agent, in short form]

## Anti-Patterns (NEVER Do These)
[Specific rules]

---

## Token Evolution
Tokens may be updated as preferences are refined. Max file size: 300 lines.

## Related
- Agent: `.claude/agents/designer.md`
- Interview: Design language discovery conducted on [date]
```

### 3. Set Up the Stop Hook for Continuous Learning

**Option A: If the project already has a `session-end.sh` Stop hook**, add this check:

```bash
# --- Design preference learning (non-blocking, informational) ---
DESIGNER_AGENT="$CLAUDE_PROJECT_DIR/.claude/agents/designer.md"
if [ -f "$DESIGNER_AGENT" ] && [ "$LINES" -gt 30 ]; then
  DESIGN_TOUCHED=$(git diff --name-only HEAD 2>/dev/null | grep -iE '\.(css|scss|tsx|jsx|html|pen|svg|figma)$|design|style|theme|ui|layout|component' | wc -l | tr -d ' ')
  if [ "$DESIGN_TOUCHED" -gt 0 ]; then
    echo "" >&2
    echo "DESIGN PREFERENCE CHECK: $DESIGN_TOUCHED design-related files modified." >&2
    echo "Review user reactions for macro-level preference shifts." >&2
    echo "If patterns emerged (2+ consistent signals), update:" >&2
    echo "  - .claude/agents/designer.md (Evolution Log)" >&2
    echo "  - .claude/skills/design-language/SKILL.md (token values)" >&2
    echo "" >&2
  fi
fi
```

**Option B: If no Stop hook exists**, create `.claude/hooks/design-check.sh`:

```bash
#!/bin/bash
# Design Preference Learning Hook
cd "$CLAUDE_PROJECT_DIR" || exit 0

DESIGNER_AGENT=".claude/agents/designer.md"
[ ! -f "$DESIGNER_AGENT" ] && exit 0

LINES=0
if [ -n "$CLAUDE_TRANSCRIPT_PATH" ] && [ -f "$CLAUDE_TRANSCRIPT_PATH" ]; then
  LINES=$(wc -l < "$CLAUDE_TRANSCRIPT_PATH" 2>/dev/null | tr -d ' ')
fi
[ "$LINES" -lt 30 ] && exit 0

DESIGN_TOUCHED=$(git diff --name-only HEAD 2>/dev/null | grep -iE '\.(css|scss|tsx|jsx|html|pen|svg|figma)$|design|style|theme|ui|layout|component' | wc -l | tr -d ' ')
if [ "$DESIGN_TOUCHED" -gt 0 ]; then
  echo "" >&2
  echo "DESIGN PREFERENCE CHECK: $DESIGN_TOUCHED design-related files modified." >&2
  echo "Review user reactions for macro-level preference shifts." >&2
  echo "If patterns emerged (2+ consistent signals), update:" >&2
  echo "  - .claude/agents/designer.md (Evolution Log)" >&2
  echo "  - .claude/skills/design-language/SKILL.md (token values)" >&2
  echo "" >&2
fi
exit 0
```

### 4. Update Root `CLAUDE.md`

Add to the Agents table:
```
| `designer` | [Person's name]'s design language — visual preferences, philosophy, aesthetic identity |
```

Add to the Skills table:
```
| `design-language` | `/design`, `/dl` | Concrete UI/UX rules, design tokens, and component guidelines |
```

Add after Key Documents:
```markdown
## Design Language

This project has a defined design language. Before any visual, UI, UX, or design work:
1. Read `.claude/skills/design-language/SKILL.md` for concrete rules and tokens
2. Consult `.claude/agents/designer.md` for philosophy and identity when making judgment calls
3. The design language covers software, presentations, documents, and any visual output

**End-of-session design check:** If this session produced or reviewed any design output, check if the user's reactions suggest a preference update. Update `.claude/agents/designer.md` (Continuous Learning section) with macro-level observations only.
```

### 5. Delete This File

After confirming all files are created and CLAUDE.md is updated:

```bash
rm "[path to this file]"
```

Tell the user: "Your design language has been discovered. The designer agent and design-language skill are now active. I've removed the discovery file — everything lives in `.claude/` now. Try `/design` to see your design tokens."
