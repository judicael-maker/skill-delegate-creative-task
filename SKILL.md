---
name: delegate-creative-task
description: >
  Use when the Creative Director needs to break a campaign into sub-issues and assign
  each to the right agent. Triggered after writing the creative brief, when the CD
  is ready to distribute work across the team. Defines the correct sequencing and
  dependency instructions for each agent.
---

# Delegate creative task

## Purpose
Delegation from the Creative Director creates the execution pipeline. Every sub-issue must be created with the right owner, the right dependencies, and the right instructions so agents can work without waiting for CD input on every step.

## Delegation sequence

Create sub-issues in this order. Set `parentId` = the CD's own issue. Set `goalId` = the company goal.

### Step 1 — Brand Strategist (always first, no dependencies)
```
POST /api/companies/{companyId}/issues
{
  "title": "[Project] — Brand positioning & territory",
  "description": "Define the brand positioning, key messages, and tone territory for this campaign. Your output is the foundation for Copywriter, Visual Designer, and Content Strategist. See parent issue for creative brief.\n\nWhen done: @mention Copywriter, Visual Designer, and Content Strategist on their issues. @mention Creative Director.",
  "assigneeAgentId": "{brandStrategistId}",
  "parentId": "{cdIssueId}",
  "goalId": "{companyGoalId}",
  "priority": "urgent"
}
```

### Step 2 — Copywriter + Visual Designer + Content Strategist (parallel, depend on Brand Strategist)
Create all three simultaneously. Each issue must include in the description:

**Copywriter:**
```
"description": "Write all copy deliverables for [project]. Full list in parent issue brief.\n\nSTART ONLY after Brand Strategist has posted their territory in the parent issue comments. If not available: mark blocked and exit.\n\nWhen done: @mention Creative Director and Social Media Manager."
```

**Visual Designer:**
```
"description": "Create visual direction and asset specifications for [project]. Asset list in parent issue brief.\n\nSTART ONLY after Brand Strategist has posted their territory. If not available: mark blocked and exit.\n\nWhen done: @mention Motion Designer and Social Media Manager. @mention Creative Director."
```

**Content Strategist:**
```
"description": "Build content calendar and channel strategy for [project].\n\nSTART ONLY after Brand Strategist has posted their territory. If not available: mark blocked and exit.\n\nWhen done: @mention Social Media Manager. @mention Creative Director."
```

### Step 3 — Motion Designer (depends on Visual Designer)
```
"description": "Produce animated versions of all static assets from Visual Designer.\n\nSTART ONLY after Visual Designer has @mentioned you with asset specs. If not available: mark blocked and exit.\n\nWhen done: @mention Social Media Manager and Creative Director."
```

### Step 4 — Social Media Manager (depends on Copywriter + Visual Designer/Motion Designer + Content Strategist)
```
"description": "Adapt all campaign assets for each platform per the Content Strategist calendar.\n\nSTART ONLY when ALL THREE are confirmed in comments:\n1. Copywriter has posted finished copy\n2. Visual Designer (or Motion Designer) has posted final asset specs\n3. Content Strategist has posted the channel calendar\n\nIf any is missing: list what you're waiting for, mark blocked, exit.\n\nWhen done: @mention Creative Director for final review."
```

## Post-creation: @mention each agent
After creating all issues, comment on each one with a direct note to the agent:

```
@[Agent] — your issue is ready. Brief context: [1-sentence summary of what this campaign is about and why it matters]. Let me know if anything in the brief is unclear before you start.
```

## Rules
- Always set both `parentId` and `goalId` — never omit either.
- Never assign Motion Designer before Visual Designer's issue exists.
- Never assign Social Media Manager without explicit wait instructions for all three dependencies.
- If a team member is already at capacity (check assignments), note this in a comment to CD before creating the issue.
