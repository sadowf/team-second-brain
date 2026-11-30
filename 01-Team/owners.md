---
steward: sadowf
areas:
  product:
    owner: sadowf
    backup: null
  domain:
    owner: sadowf
    backup: null
  research:
    owner: sadowf
    backup: null
  maintenance:
    owner: sadowf
    backup: null
---
# Ownership

Assign a `steward` before adding knowledge or project pages. For each area in use, assign an `owner` and a different `backup`. Use real GitHub logins when mapping these responsibilities to [CODEOWNERS](../.github/CODEOWNERS). A file does not grant repository access.

**Current state (solo setup):** `sadowf` is the steward and owner of all areas. No backup has been named, so no one other than the author is available to review; review stays pending until the steward assigns a backup. The write access of `sadowf` and CODEOWNERS activation are not yet verified, so [CODEOWNERS](../.github/CODEOWNERS) is unchanged.

| Area | Typical content |
| --- | --- |
| `product` | Projects, decisions and open questions |
| `domain` | Definitions and metrics |
| `research` | Customer knowledge and research practices |
| `maintenance` | Repository instructions and skills |

The backup reviews when the owner authored the change or is unavailable. The steward resolves missing assignments. A page can name its own `owner`; the area's backup still applies. Adapt the areas to the actual team. Reviewer is a role on a specific PR, not a permanent repository-wide assignment; a change spanning several areas needs review coverage for those areas.
