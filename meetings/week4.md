# Week 4 Meeting Deliverables

## Agenda (35min)

- **Current App Status** (10min)
  - Discussion/AI functionality
- **Testing this week** (5min)
  - My (Julia) user test for discussion => sidebar preferred
- **Added features** (10min)
  - Discussion thread scrolling
  - Discussion styling
  - Sidebar dropdowns/size adjustment
  - AI overview enhancement
- **Questions** (5min)
  - AI summaries: reliability/fallback?
  - Discussion interactions: auto-scroll?
- **Plans/Decisions** (5min)
  - Summary/suggestions

## Current Status

Current App Features:
- Same 7 concepts
- Updated layout: everything besides video is dropdown in sidebar
- Discussing is dynamically styled
  - highlights current messages
  - auto-scrolls
- Adjustable layout: between sidebar/video, and AI/discussion
- AI summary: "enhance" option

Addressing last week's questions:
- join live watch is double-bordered/clearer
- Discussing styling: branched like commons, highlighted +- 5s, dropdown threads, auto-scroll
- Discussing "jump to": matches current view mode
- summarizing: two functionalities, (1) discussion-based like last week + (2) enhance with video

Testing progress:
- **User response**: My (Julia) mini-user test said:
  - Preferred discussion in sidebar (and everything else in sidebar)
  - Smaller unclear things (password requirements, starting local then choosing to join/start live)

## Issues

- **Auto-scrolling on discussion.** Is it clear it should resume auto-scrolling if you click off discussion? Maybe resume if you pause/play video? Maybe viewmode-dependent?
- **AI enhancement reliability.** Should we have a "general-knowledge"-based fallback? What should we do about model availability/reliability (got "model is in high demand" at times)?


## (post-meeting) Plans and Decisions

TODO

plans for next week and decisions made

