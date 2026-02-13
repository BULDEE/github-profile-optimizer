---
description: "Generate an optimized GitHub profile README with AI analysis"
---

# /profile:optimize - GitHub Profile Optimizer

<version>v1.0 | 2025-02</version>

## Overview

Transform your GitHub profile into a powerful personal branding tool. This command analyzes your GitHub activity, tech stack, and professional background to generate an optimized README.md for your profile repository.

## Activation

User invokes `/profile:optimize` or asks to optimize their GitHub profile.

## Process

### Phase 1: Data Collection

<decision-tree>
Ask the user which data source they prefer:

1. **GitHub Analysis** (Recommended)
   - Requires: `gh` CLI authenticated
   - Automatically extracts: repos, languages, contributions, bio
   - Command: Proceed to [GitHub Analysis Mode]

2. **Documentation Upload**
   - User provides: CV, LinkedIn export, portfolio description
   - Command: Proceed to [Documentation Mode]

3. **Interactive Questions**
   - No preparation needed
   - Command: Proceed to [Interview Mode]
</decision-tree>

---

### GitHub Analysis Mode

<execute>
```bash
# Verify gh CLI is available and authenticated
gh auth status

# Get user info
gh api user --jq '{
  login: .login,
  name: .name,
  bio: .bio,
  company: .company,
  location: .location,
  blog: .blog,
  twitter: .twitter_username,
  followers: .followers,
  following: .following,
  public_repos: .public_repos,
  created_at: .created_at
}'

# Get top repositories by stars
gh repo list --limit 10 --json name,description,stargazerCount,primaryLanguage,url --jq 'sort_by(-.stargazerCount)'

# Get languages distribution
gh api user/repos --paginate --jq '[.[].language | select(. != null)] | group_by(.) | map({language: .[0], count: length}) | sort_by(-.count) | .[0:10]'

# Get recent activity
gh api users/{username}/events --jq '.[0:20] | group_by(.type) | map({type: .[0].type, count: length})'
```
</execute>

<analysis>
From the GitHub data, extract:
- **Identity**: name, username, location, company
- **Tech Stack**: primary languages, frameworks (infer from repo names/descriptions)
- **Highlights**: top starred repos, contribution patterns
- **Social**: followers count, blog, twitter
- **Experience Level**: account age, total repos, activity patterns
</analysis>

---

### Documentation Mode

<prompt>
Please share one or more of the following:
- Your CV/Resume (text or file path)
- LinkedIn profile summary
- Portfolio description
- Any other professional documentation

I'll extract the relevant information to build your profile.
</prompt>

<extraction>
Parse the documentation to identify:
- Professional title and experience
- Tech stack and skills
- Notable projects and achievements
- Current focus and mission
- Contact information and social links
</extraction>

---

### Interview Mode

<questions>
Ask these questions sequentially, adapting based on previous answers:

1. **Identity**
   - What's your professional title? (e.g., "Senior Software Engineer", "AI Architect")
   - Where are you located?
   - What company/organization do you work for? (or "Independent/Freelance")

2. **Tech Stack**
   - What are your primary programming languages? (top 3-5)
   - What frameworks/tools do you use daily?
   - Any specialized domains? (AI/ML, DevOps, Mobile, etc.)

3. **Current Focus**
   - What are you currently working on?
   - What's your professional mission in one sentence?

4. **Highlights**
   - Any notable open source contributions?
   - Projects you're proud of? (with links if available)
   - Certifications or achievements?

5. **Social & Contact**
   - Website/Portfolio URL?
   - LinkedIn profile?
   - Twitter/X handle?
   - Other relevant links? (Medium, Dev.to, YouTube, etc.)

6. **Style Preference**
   - Preferred profile style: Minimal | Professional | Creative | Technical
   - Preferred language: English | French | Other
</questions>

---

### Phase 2: Profile Generation

<language-adaptation>
Detect or ask for preferred language:
- **English**: Professional, action-oriented tone
- **French**: Vouvoiement professionnel or tutoiement according to preference
- **Other**: Adapt formality and cultural conventions
</language-adaptation>

<template-selection>
Based on user preference and profile analysis:

| Style | Characteristics | Best For |
|-------|----------------|----------|
| **Minimal** | Clean, focused, no animations | Senior devs, enterprise |
| **Professional** | Balanced, stats, clear sections | Most professionals |
| **Creative** | Animations, badges, visual | Personal branding, content creators |
| **Technical** | Code blocks, detailed stack | OSS contributors, specialists |
</template-selection>

<generation-rules>
1. **Header Section**
   - Typing SVG or static title based on style
   - Key social badges (LinkedIn, Website, Twitter)
   - Visitor counter (optional, based on style)

2. **About Section**
   - Code block introduction (TypeScript/JSON style)
   - One-liner mission statement
   - Current focus

3. **Tech Stack Section**
   - Use skillicons.dev for main stack (max 12 icons)
   - Custom shields.io badges for specialized tools
   - Organize by category: Languages | Frameworks | Tools | AI/ML

4. **Featured Work Section**
   - Top 3-4 projects or contributions
   - Clear value proposition for each
   - Links to repos or live demos

5. **Stats Section**
   - github-profile-summary-cards (self-hosted, no rate limits)
   - Contribution snake animation (optional)
   - Keep if meaningful, remove if sparse

6. **Connect Section**
   - Clear CTA (Call to Action)
   - Contact methods
   - Professional tagline or quote
</generation-rules>

<validation-checklist>
Before outputting the README:
- [ ] All links are valid URLs
- [ ] No placeholder text remaining
- [ ] Images use reliable services (skillicons.dev, shields.io, raw.githubusercontent)
- [ ] No rate-limited services (github-readme-stats.vercel.app) without fallback
- [ ] Consistent styling throughout
- [ ] Mobile-friendly (no overly wide elements)
- [ ] Respects user's language preference
</validation-checklist>

---

### Phase 3: Delivery

<output>
1. Generate the complete README.md content
2. Provide setup instructions:
   - Create repo `{username}/{username}` if not exists
   - Required GitHub Actions workflows (snake, stats)
   - Environment variables or secrets needed

3. Offer to:
   - Create the repo structure locally
   - Push to GitHub directly (with user confirmation)
   - Explain each section for customization
</output>

<workflows>
If animations/stats are included, generate necessary workflow files:
- `.github/workflows/generate-snake.yml` (contribution snake)
- `.github/workflows/profile-summary-cards.yml` (stats cards)

Always include `permissions: contents: write` for GitHub Actions.
</workflows>

---

## Quality Gates

<before-delivery>
- [ ] README renders correctly in markdown preview
- [ ] All external services are reliable (no glitch.me, no herokuapp)
- [ ] Stats workflows have proper permissions
- [ ] Profile tells a coherent professional story
- [ ] No grammatical errors in chosen language
</before-delivery>

## Examples

<example lang="en">
User: "Optimize my GitHub profile"
→ Ask for data source preference
→ Analyze GitHub via `gh` CLI
→ Generate Professional-style README in English
→ Provide complete setup instructions
</example>

<example lang="fr">
User: "Optimise mon profil GitHub"
→ Demander la source de données préférée
→ Analyser GitHub via `gh` CLI
→ Générer README style Professionnel en Français
→ Fournir instructions de configuration complètes
</example>

## Anti-patterns

<avoid>
- Using rate-limited services without fallback
- Overloading with badges (max 15-20 total)
- Generic descriptions ("I love coding")
- Broken image links
- Outdated contribution stats for inactive accounts
- Overpromising skills not reflected in repos
</avoid>

## Related

- `/profile:analyze` - Deep analysis without generation
- `/profile:update` - Update existing profile
- `/profile:audit` - Check existing profile for issues
