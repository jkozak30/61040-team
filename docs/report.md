# Final Project 7: Final Report

Julia Kozak, Hunter Liao, and Sophia Min

Our deployed app, WatchParty, is available [here](https://watchparty.mit-sdg.dev/).

## Problem Framing

### Domain

At MIT, recorded lectures are a resource that students use to review material before exams, review missed lectures, and revisit concepts that they did not understand the first time. MIT courses are frequently hosted on general-purpose platforms like YouTube -- such as MIT's [6.5940](https://www.youtube.com/@MITHANLab/live) -- and educational platforms like Panopto video. Reviewing a recording offers students the option to pause and rewind, allowing them to work through content at their own pace.

<!-- <p align="center">
  <img src="imgs/f2-panopto.png" width="80%">
  <br>
  <em>MIT's Panopto view. (source: MIT 6.S095 2025)</em>
</p> -->

Though recorded lectures offer the benefit of replay, watching alone gives students fewer opportunities to ask questions as they arise. Recitations often fill that gap: if an instructor's explanation is unclear, a student may ask follow-up questions and obtain clarification. Classmates can also offer their own explanations while the material is still in front of them. In contrast, a student watching the recording alone may have to work out connections on their own.

For this reason, some students prefer reviewing past material in groups, where they can stop at points of confusion and discuss. Group review can take place in person or remotely. In person, students can share notes and stream lecture videos, talking out loud and using a chalkboard to work through steps. Virtually, students can share notes or stream a lecture recording over a call, but the virtual environment can demand more coordination to work together than what is required in person.

### Bad Situations

When students review a recorded lecture remotely, they may use a call to discuss the material while one student shares the video. This lets the group watch the same recording, but it can make it harder for individuals to move at their own pace or revisit the discussion afterward. This creates several bad situations:

1. **Centralized playback controls.** Three classmates are reviewing a recorded lecture before an exam. When the lecturer moves to the next slide, one student is still trying to follow the previous equation. They ask the person sharing to rewind, but the video jumps back too far. The student has trouble explaining at what moment they want to pause, and the person sharing faces the added challenge of managing everyone's requests.
2. **Reduced video quality.** Two students are reviewing a recorded lecture in which the instructor walks through an implementation. The text in the code editor appears blurry in the screen share, making it difficult for one student to read the code as the instructor explains it. The student misses out on a key portion of the lecture, or they must open the recording themselves and review the content separately or asynchronously.
3. **Lost discussion context.** During a study group review, a student asks about a concept that was explained vaguely in lecture, and a classmate explains it. The next day, the student encounters the same concept on a practice exam, but can't recall their classmate's reasoning. The student can return to the lecture recording to rewatch the instructor's explanation, but they would need to work it out again or ask their classmate to repeat their explanation.

## Design Choices

WatchParty lets students review a recorded lecture together, return to questions they asked, and review content with AI-powered summaries; the room keeps video entries available after shared playback ends, so discussions, summaries, and suggested answers remain available for later review.

The following concepts govern the key functionality of our application:

| Concept | Key purpose |
| --- | --- |
| **Authenticating** | Create user accounts and verify sign-in credentials. |
| **Sessioning** | Maintain signed-in or guest identities across requests. |
| **RoomJoining** | Give a group a private room they can join and return to later. |
| **Presence** | Track which participants are still connected, separately from their lasting room membership. |
| **Watching** | Keep viewers at the same point during a shared watch, then retain its videos for review. |
| **Discussing** | Let viewers ask questions about specific moments and revisit the replies later. |
| **Summarizing** | Help viewers catch up on a discussion through a saved overview, with video context and suggested answers. |

Our design decisions listed below connect the bad situations to our concepts:

| Design decision | Connection to concepts | Benefits |
| --- | --- | --- |
| **Streaming video independently to each viewer.** | Watching stores the original media source, and shares the playback state across viewers. | Students can read small text and diagrams at the quality available from the source, relieving quality issues that can arise from screensharing methods. |
| **Shared live playback controls, and independent controls on review.** | Watching maintains a shared position for the group, and retains the video entries after the watch ends. | A student can benefit from both synchronous and asynchronous review: they can rewind for the group and discuss when they get stuck, then replay the same section at their own pace when studying alone. |
| **Keep one discussion across live watching and later review.** | Watching retains video entries, and Discussing uses each entry as its topic. | Students can return after the live watch ends and find earlier explanations at the same video moment. |
| **Discussion automatically tracks and scrolls with the video, unless selected.** | Discussing provides timestamped threads, and the frontend follows the current playback position until the user interacts with discussion. | Students can see conversations related to the current lecture moment, and still be able to stop and read earlier posts without being scrolled away. |
| **Generate a discussion summary only upon request.** | Summarizing receives threads from Discussing and saves an overview with references to those threads. | Students can get a quick refresher and follow a reference to the original explanation, without having to rely on the summary alone. |
| **Link suggested answers to their discussion threads, and vice versa.** | Summarizing associates suggested answers with their original discussion threads, and the frontend provides links in both directions. | Students can discover AI-powered features (suggested answers) from a question, and understand the context of a suggested answer by visiting its thread. |

### Design Changes Along the Way

We made several changes to the design over the course of implementation:

- **Prioritizing discussion context.** Our initial proposal focused more on making a synced-streaming platform, but we decided to focus more on lost discussion context. Adding timestamped comments was a substantial and useful addition, so we prioritized making discussion usable during both live watching and later review.
- **Reorganizing the layout.** Our initial layout draft had the discussion board placed below the video. This was difficult to work with, since it could be hidden or require scrolling depending on a user's browser dimensions. Thanks to preliminary feedback and team meetings, we learned that having discussion in the sidebar made more sense, and we reorganized the layout to match this. We also made the panels resizable and collapsible, so users can choose what panel they would like to focus on.
- **Separating presence from membership.** We considered the case of an active user closing their tab to leave, which does not necessarily perform an explicit "leave room" action and can have unintentional consequences for room hosting. To address this, we added Presence to detect inactive connections separately from room membership.
- **Following playback without interrupting reading.** While iterating, we added automatic discussion scrolling to draw attention to threads related to the playing video. However, we did not want auto-scroll to cut users off in the middle of reading a post. In response, we redesign so that interacting with discussion would pause auto-scrolling.
- **Adding video context to summaries.** In our initial design, we planned for the AI summary to use discussion content alone. In order to make this more revelatory for users, we later decided to incorporate video enhancement to provide a video overview and suggested answers. Along the way, we also discovered that AI requests could be slow or intermittently fail; in response, we expanded our design to handle failure cases, and generate its overview in two steps.
- **Deferring Panopto.** Our initial design plan proposed having support for both YouTube and Panopto. However, while thinking through the design, we realized that authentication created several coordination difficulties, such as sharing restricted content with an AI service. Since improving Discussing and Summarizing was our main priority, we decided to only focus on YouTube.

## Final Implementation

Our backend code is available here: [/src](../src/).

Our frontend code is available here: [/web](../web/).

## User Study Lessons

Our two user studies showed to us that participants could intuitively navigate the sign-in workflow, streaming player, and discussion. However, they had some difficulties discovering the AI-powered features and understanding the playback modes. In our first user test, the participant immediately associated an AI summary point with the conversation they had just joined, but needed clarification about the "enhance with video" button when asked to enhance with lecture context.
In our second test, the participant understood the links from AI overview bullet points to discussion threads, but needed time to search for the AI overview, and asked whether suggested answers would post underneath discussion questions. They also needed time to find where to initially add a video, pressed video "play" when asked to start a live watch, and initially submitted a password that was too short when creating an account. 

Our user tests and debriefing led us to implement the following improvements:

- **Improving AI overview discoverability.** The AI overview is now open by default, but initially only shows an action to view or generate the summary. This keeps the section small while making its functionality visible without first opening a collapsed menu.
- **Combining summary generation and enhancement.** Generating a discussion summary now requests video enhancement afterward, so users do not need to discover a separate action to obtain lecture context. The discussion summary appears first while enhancement runs, and if enhancement fails, the summary remains available and the user can retry enhancement separately.
- **Linking suggested answers from discussion.** Threads with open questions now display a link to the AI overview's suggested answer if provided; the link will open and highlight the corresponding answer in the AI overview when clicked. This makes AI features more discoverable from the discussion board, and makes it clearer how they fit into the larger functionality of the app.
- **Making the first video addition more visible.** Empty rooms now display an Add video button in a player-sized frame, with text explaining that no videos have been added yet. This makes the next action more apparent than just the small sidebar button alone.
- **Adding a "start live watch" option following video add.** After adding a video, users see a follow-up menu offering to add another video, start a live watch, or finish setup. This introduces the action during room setup, so the participant understands the step required to start a live watch.
- **Checking account requirements before submission.** Username and password requirements now appear below their respective fields and automatically check whether they are satisfied. This more clearly communicates password requirements without demanding that users submit to check if their inputs are valid.