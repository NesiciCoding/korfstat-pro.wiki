# Research Notes: Halftime/Post-Match Social Highlights

Investigating the automated generation of social-media-ready "Stat Cards" and highlight summaries.

## Goal
Empower clubs to share professional-looking match updates to Instagram, X, and Facebook with zero manual editing.

## Core Templates

### 1. Halftime "Quick Stat" Card
- **Resolution**: 1080x1080 (Square).
- **Data**: Score, Top Scorer (Home/Away), Shooting % comparison.
- **Visual**: Dynamic progress bars between teams.

### 2. "Player of the Match" (POTM) Card
- **Resolution**: 1080x1920 (Story/Reel).
- **Data**: Player photo, goals, assists, rebounds, and +/-.
- **Visual**: "Glow" effects around the top performer.

### 3. Final Result "Mega-Graphic"
- **Resolution**: 1920x1080 (Landscape/Feed).
- **Data**: Final score, scoring timeline (miniature version of the Shot Timeline), and MVP.

## Technical Approach

### 1. Canvas-to-Image Generation
- Use `html-to-image` or `Puppeteer` (server-side) to render CSS/HTML templates into PNG/JPG.
- Direct CSS styling allows for branding (gradients, fonts, logos).

### 2. Automated Triggering
- When the timer reaches Halftime or the Final Whistle:
    1. KorfStat generates the images in the background.
    2. A notification appears: "Social graphics are ready! [Download] [Share]".

### 3. Gemini AI Summaries
- Generate a 280-character "Match Thread" summary using Gemini.
- Example: "A clinical second half by @ClubA turns the game around! #Korfball"

## Pros & Cons

| Feature | Pros | Cons |
|---------|------|------|
| **Instant Branding** | Professionalizes local clubs. | Image rendering can be heavy for low-end devices. |
| **AI Captions** | Saves social media managers time. | Requires Gemini API for best results. |
| **Interactive Templates** | High engagement rates. | Maintenance of multiple layout variations. |

## Implementation Roadmap

### Phase 1: Image Export Core
- Integrate `html-to-image` dependency.
- Create experimental `SocialCanvas` component.

### Phase 2: Template Library
- Design 3-5 standard templates (Halftime, Final, POTM).
- Support for "Club Colors" injection into CSS variables.

### Phase 3: Distribution Hub
- "Send to Mobile" feature: Generate a QR code that players/fans can scan to download the graphic locally on their phones.

## Advanced Workflow: The "Live Story"
- Automatically post to a configured webhook (e.g., Buffer, Hootsuite) the moment a goal is scored, including a mini-map of the shot location.
