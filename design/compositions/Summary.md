# Summary

A room member [reads the AI overview](reaction:Summary.Read) for a listed video entry.
The [discussion access view](view:Discussion.DiscussionAccess) verifies the session,
room membership, and listed entry. The composition supplies current discussion items
to Summarizing so reads check the exact source fingerprint. Unknown overviews return
null; previously generated but changed discussion returns a stale marker without
its old text or suggested answers. A cached video overview remains readable.

A member [generates a discussion recap](reaction:Summary.Request). The composition
reads the version before retrieving original discussion items. Summarizing retains
the three-section discussion-only recap (what the discussion covered, questions raised, still open). Version and generation-claim
checks reject outdated results, including concurrent regeneration requests.

A member [enhances the exact baseline](reaction:Summary.Enhance). The composition
retrieves the saved source from Watching, not from client-supplied URLs, along with
verified discussion items. Summarizing sends the public YouTube video as media input
for an overall video overview and evidence-based suggested answers. Additions are
stored separately; the original recap is unchanged. Answers cite supplied thread
identities and include video timestamps only when supported by the video. Unsupported evidence is omitted. Failed enhancement
preserves a valid baseline. Baseline identity and version checks reject late results.

The enhancement request includes the duration reported by the current player, when available.
Generated citations must point within that duration. Without a duration, enhancement can still
return a video overview or general-knowledge answers. The interface also checks saved citations
against the loaded video's duration before showing them as jump links.

Generate or Update summary builds a fresh discussion recap, renders that intermediate result, then invokes enhancement for that exact baseline in sequence from the frontend. If recap generation fails or the entry changes, enhancement does not start. If enhancement fails, the recap is retained and Enhance with video remains available for retry. Viewing an already current summary does not automatically invoke enhancement. A cached overview of the same video is reused verbatim; the video is still supplied when producing new answers.

The UI shows Generate or Regenerate for absent or stale recaps,
Enhance with video for current unenhanced recaps, and Regenerate
answers for current enhanced recaps. Regenerating answers invokes
Enhance again with the same baseline identity. Previous answers
remain visible while new answers are generated, provided the
discussion has not changed. Failed enhancement preserves the last
valid result.

Every successful new thread, reply, actual edit, or deletion invalidates the
recap and suggested answers. The composition preserves video-only context.

```endpoints
Summary.Read at /summary/read
Summary.Request at /summary/request
Summary.Enhance at /summary/enhance
```

```computations
summaryVideoSource(entries: Watching.VideoList, entry: Watching.VideoEntry) : (source: MediaSource)
  Selects the source of the already verified listed entry. The caller cannot supply a different video URL.
```

The UI shows a cached video overview first, followed by the three discussion sections. Suggested answers remain blue additions inside Still open. Yellow timestamp citations open and hold the matching discussion thread without changing playback; blue video timestamps explicitly seek the video. Inline citations preserve the model's actual thread associations; any unplaced references appear in a compact row before the unverified-answer notice.

Enhancement uses one whole-video request with a concise overall-video prompt, preserving any cached overview verbatim. Established subject knowledge may answer general factual and conceptual questions, even when the video does not directly address them. Answers may combine video evidence with additional knowledge but must not attribute outside knowledge to the video. Video-supported answers include relevant timestamps in seconds. Answers based solely on general knowledge have no video timestamps. Evidence kinds restrict transcription to wording questions and artist inspiration to explicit statements. Counts of objects in the video require visual counts or explicit statements, while
general factual counting questions may use established knowledge. Answers for unrelated message IDs, incompatible evidence kinds,
or nonlocal wording timestamps are omitted. Answers for unrelated message IDs, incompatible evidence kinds, or nonlocal wording timestamps are omitted. No follow-up clip requests are made. The video request has a 120-second deadline and uses Gemini 3.5 Flash-Lite by default, with minimal thinking and short output. A transient failure, timeout, unavailable model, or malformed response can trigger one text-only fallback with a separate 45-second deadline; there are no repeated video attempts. The fallback uses verified discussion context, the source title, and any cached video overview to answer suitable general factual and conceptual questions. It does not create a video overview or fabricate video evidence. A successful fallback may save answers without a video overview; if no supported answers are available, enhancement fails and remains retryable. Older answer formats are hidden so Enhance becomes available again, retaining the discussion recap and cached video overview.

Each recap bullet represents one coherent topic or tightly related question group. Closely related observations or follow-ups may be combined when they develop the same point or need the same explanation; independent topics are not merged merely because they concern the same video. A recap from an older prompt format returns a format-stale marker, enabling regeneration without changing discussion messages. Cached video-only context is retained.

Threads with current suggested answers show a small blue View AI-suggested answers link after their messages. This opens and reveals the AI overview, scrolls its own content area to the matching answer, and highlights it without seeking the video. Both directions use the existing thread identities; answers remain AI overview data and are not inserted as discussion posts. Stale answers and entry changes remove these links. This navigation does not itself generate or enhance a summary.
