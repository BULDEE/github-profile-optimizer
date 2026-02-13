---
description: "Audit existing GitHub profile README for issues and improvements"
---

# /profile:audit - GitHub Profile README Auditor

<version>v1.0 | 2025-02</version>

## Overview

Scan an existing GitHub profile README.md for broken links, outdated services, accessibility issues, and optimization opportunities. Returns actionable fixes.

## Activation

User invokes `/profile:audit` with either:
- Path to local README.md file
- GitHub username to fetch remote README
- No argument (uses current directory's README.md)

## Process

### Phase 1: Fetch README

<execute>
```bash
# Option 1: Local file
if [ -f "$1" ]; then
  cat "$1"
# Option 2: From GitHub username
elif [ -n "$1" ]; then
  gh api repos/$1/$1/readme --jq '.content' | base64 -d
# Option 3: Current directory
else
  cat README.md
fi
```
</execute>

### Phase 2: Automated Checks

<checks>
**1. Broken Links Detection**
```bash
# Extract all URLs from markdown
grep -oE 'https?://[^)>\s"]+' README.md | while read url; do
  status=$(curl -o /dev/null -s -w "%{http_code}" --max-time 5 "$url")
  [ "$status" != "200" ] && echo "BROKEN: $url ($status)"
done
```

**2. Deprecated Services**
| Service | Issue | Replacement |
|---------|-------|-------------|
| `profile-counter.glitch.me` | Unreliable | `komarev.com/ghpvc/` |
| `github-readme-stats.vercel.app` | Rate limited | Self-host or `github-profile-summary-cards` |
| `github-readme-streak-stats.herokuapp.com` | Deprecated | `streak-stats.demolab.com` |
| `shields.io/github/*` (some) | Rate limited | Static badges |
| `camo.githubusercontent.com` | Sometimes breaks | Direct URLs |

**3. Accessibility Issues**
- Images without alt text
- Low contrast badge colors
- Missing language/locale indicators
- Overly complex layouts

**4. Performance Issues**
- Too many external image requests (>20)
- Large GIF animations
- Unnecessary JavaScript embeds

**5. Content Quality**
- Placeholder text remaining
- Generic descriptions
- Outdated information (check dates)
- Inconsistent formatting
</checks>

### Phase 3: Report Generation

<output-format>
```markdown
# Profile README Audit: @{username}

## Summary
- 🔴 Critical Issues: {count}
- 🟡 Warnings: {count}
- 🟢 Suggestions: {count}
- ✅ Passed Checks: {count}

---

## 🔴 Critical Issues (Fix Immediately)

### Broken Links
| Line | URL | Status | Fix |
|------|-----|--------|-----|
| {line} | {url} | {status} | {suggestion} |

### Deprecated Services
| Service | Current | Replacement |
|---------|---------|-------------|
| {service} | {current_url} | {new_url} |

---

## 🟡 Warnings

### Accessibility
- [ ] {issue}: {location}

### Performance
- [ ] {issue}: {recommendation}

---

## 🟢 Suggestions

### Content Improvements
- {suggestion}

### Visual Enhancements
- {suggestion}

---

## Auto-Fix Available

The following issues can be automatically fixed:

```diff
- {old_line}
+ {new_line}
```

Run `/profile:audit --fix` to apply these changes.

---

## Checklist Before Publishing

- [ ] All links verified working
- [ ] No placeholder text
- [ ] Images have alt text
- [ ] Stats services are reliable
- [ ] Mobile-friendly layout
- [ ] Consistent language throughout

---

*Audit completed on {date}*
```
</output-format>

### Phase 4: Auto-Fix (Optional)

<auto-fix>
If user runs `/profile:audit --fix`:

1. Replace deprecated service URLs automatically
2. Add missing alt text with inferred descriptions
3. Fix common markdown formatting issues
4. Update outdated badges

Present diff for user approval before applying.
</auto-fix>

## Severity Definitions

| Level | Meaning | Action |
|-------|---------|--------|
| 🔴 Critical | Profile broken/unusable | Fix immediately |
| 🟡 Warning | Degraded experience | Fix soon |
| 🟢 Suggestion | Optimization opportunity | Consider |
| ✅ Passed | No issues found | No action |

## Related

- `/profile:optimize` - Generate new optimized README
- `/profile:analyze` - Deep profile analysis
