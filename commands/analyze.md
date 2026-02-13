---
description: "Deep analysis of GitHub profile without generating README"
---

# /profile:analyze - GitHub Profile Analyzer

<version>v1.0 | 2025-02</version>

## Overview

Perform a comprehensive analysis of a GitHub profile to understand strengths, gaps, and optimization opportunities. Returns a detailed report without generating a new README.

## Activation

User invokes `/profile:analyze` or `/profile:analyze {username}`.

## Process

### Phase 1: Data Collection

<execute>
```bash
# Target user (self or specified)
USERNAME="${1:-$(gh api user --jq '.login')}"

# Profile completeness
gh api users/$USERNAME --jq '{
  has_name: (.name != null),
  has_bio: (.bio != null and .bio != ""),
  has_company: (.company != null),
  has_location: (.location != null),
  has_blog: (.blog != null and .blog != ""),
  has_twitter: (.twitter_username != null),
  has_email: (.email != null),
  hireable: .hireable
}'

# Profile README check
gh api repos/$USERNAME/$USERNAME --jq '.name' 2>/dev/null && echo "HAS_PROFILE_README=true" || echo "HAS_PROFILE_README=false"

# Repository analysis
gh repo list $USERNAME --limit 100 --json name,description,stargazerCount,forkCount,primaryLanguage,isArchived,pushedAt,topics

# Contribution patterns
gh api users/$USERNAME/events --jq 'group_by(.type) | map({type: .[0].type, count: length})'

# Pinned repos
gh api graphql -f query='
  query($username: String!) {
    user(login: $username) {
      pinnedItems(first: 6, types: REPOSITORY) {
        nodes {
          ... on Repository {
            name
            description
            stargazerCount
            primaryLanguage { name }
          }
        }
      }
    }
  }
' -f username=$USERNAME
```
</execute>

### Phase 2: Analysis

<scoring>
Calculate profile score across dimensions:

| Dimension | Weight | Criteria |
|-----------|--------|----------|
| **Completeness** | 20% | Bio, name, location, links, profile README |
| **Activity** | 25% | Recent commits, consistency, contribution graph |
| **Quality** | 25% | Star count, fork count, repo descriptions |
| **Discoverability** | 15% | Topics, README quality, pinned repos |
| **Professionalism** | 15% | Coherent narrative, clear specialization |

Score: 0-100 with letter grade (A/B/C/D/F)
</scoring>

<analysis-categories>
**1. Profile Completeness**
- Missing fields identified
- Recommendations for each missing element
- Priority: HIGH (bio, name) | MEDIUM (location, links) | LOW (hireable status)

**2. Repository Health**
- Repos with missing descriptions
- Archived vs active ratio
- Last activity dates
- Topics coverage

**3. Tech Stack Clarity**
- Primary languages detected
- Framework inference from repo names
- Specialization clarity (generalist vs specialist)

**4. Social Proof**
- Total stars across repos
- Fork count (others using your code)
- Follower/following ratio
- Notable contributions

**5. Narrative Coherence**
- Does bio match repo activity?
- Clear professional identity?
- Consistent branding?
</analysis-categories>

### Phase 3: Report Generation

<output-format>
```markdown
# GitHub Profile Analysis: @{username}

## Overall Score: {score}/100 ({grade})

### Executive Summary
{2-3 sentence overview of profile strengths and main improvement areas}

---

## Detailed Analysis

### Profile Completeness ({score}/20)
| Field | Status | Recommendation |
|-------|--------|----------------|
| Name | ✅/❌ | {recommendation} |
| Bio | ✅/❌ | {recommendation} |
| ... | ... | ... |

### Activity & Engagement ({score}/25)
- Last commit: {date}
- Contribution consistency: {pattern}
- Event distribution: {breakdown}

### Repository Quality ({score}/25)
- Total public repos: {count}
- Repos with descriptions: {count}/{total}
- Total stars: {count}
- Most starred: {repo} ({stars}⭐)

### Discoverability ({score}/15)
- Profile README: ✅/❌
- Pinned repos: {count}/6
- Topics coverage: {percentage}%

### Professional Narrative ({score}/15)
- Identity clarity: {assessment}
- Tech stack coherence: {assessment}
- Target audience: {inferred audience}

---

## Priority Recommendations

### 🔴 Critical (Do First)
1. {recommendation}
2. {recommendation}

### 🟡 Important (Do Soon)
1. {recommendation}
2. {recommendation}

### 🟢 Nice to Have
1. {recommendation}
2. {recommendation}

---

## Quick Wins
{3-5 changes that take <5 minutes but have high impact}

---

*Analysis generated on {date}*
*Run `/profile:optimize` to generate an optimized README*
```
</output-format>

## Language Adaptation

<multilingual>
- Detect user's locale from GitHub or ask
- Generate report in matching language
- Adapt recommendations to cultural context
</multilingual>

## Related

- `/profile:optimize` - Generate optimized README
- `/profile:audit` - Check existing profile README for issues
