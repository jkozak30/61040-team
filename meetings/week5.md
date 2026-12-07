# Week 5 Meeting Deliverables

## Agenda (35min)

- **User Testing Recap** (10min)
  - Positives/negatives
- **Potential new features** (15min)
  - Video enhancement discovery
  - Clearer initial add video
  - Clearer "start live watch"
  - Password requirements
  - Suggested answers + AI mutual linking
  - From last week:
    - naming rooms/streams?
    - deleting from video list
- **Final demo preparation** (5min)
  - Final deliverables?
- **Plans/Decisions** (5min)
  - Summary/suggestions

## Current Status

User Testing Recap:
- main weaknesses were:
  - Confusion on what AI "enhancement" means
  - "start live watch" is automatic?
  - unclear initial add video
  - need to submit before discovering password doesn't meet length requirements
  - expectation that suggested answers display below discussion posts

Potential features to address:
- Video enhancement by default open
  - don't want it too large on the page => click to view/generate only?
- Better "add video" menu workflow => secondary menu after added (add another/start live watch/done)
- "Add video" button small => make a larger one for when stream is empty (in place of frame)
- Auto-checking password requirements in the frontend
- Discussion links to related AI answers => makes AI features more discoverable too

Considerations from last week:
- Being able to name rooms/streams
- Video list deletion when no discussion present

## Issues

- **Video enhancement clarity.** Would adding a "?" icon with info, by-default-open menu, etc. be good solutions?
- **AI feature discoverability.** Would adding links to related AI answers in the discussion (if generated) be helpful for discoverability? What downsides could this have (ex. maybe users don't want it visible)?
- **Adding videos workflow.** Would adding a secondary menu get annoying for users repeatedly clicking through?

More on Panopto:
- Hard to determine whether we can integrate its private content with AI features anyway




## (post-meeting) Plans and Decisions

<!-- TODO

plans for next week and decisions made -->

- mostly linguistic clarifications: enhancement, synced instead of live
- enhancement:
  - popup/explanation of what it does
  - link suggested answers within the discussion
- combine enhancement and summary
  - really just frontend: do the two in sequence
  - clarify error cases (ex. no discussion case)
- AI feature discoverability
  - include "?"
  - suggestion popups => below unanswered questions, link to ai section (or immediately generate)
- start live watch clarity
  - second popup menu
  - "would you like to start live watch?" => yes/add another video
- password requirements
 - explain issue in error
 - auto-check in frontend
- ai features in the way?
  - style so that it is not overwhelming
- combining panopto auth with room creation



