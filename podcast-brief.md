# Podcast brief

Use this brief to research and prepare news podcasts, topic deep dives, and
educational episodes. Topics can include a company's history, the culture of a
place, a field of study, or a supplied list of language-learning expressions.
A request to
"make" or "generate" a podcast means preparing the text files, not rendering
audio. Read the Amendments section on every request and apply its suggestions.
Explicit instructions in the current request take precedence, followed by
Amendments, then the defaults below. If amendments conflict, use the later entry.

## Default scope

- Choose the format from the request. Requests for news, recent developments,
  or a roundup use the news defaults below. Requests to explore or explain a
  subject use the topic deep-dive defaults; a topic alone does not imply news.
- Length: approximately 15 minutes for one complete Chinese-only narration at
  the configured `rates.chinese` speed. This is not the combined episode length:
  English, vocabulary, and repeated Chinese sections add listening time.
- Follow any requested length, coverage, or per-item timing instead of the
  default length. For example, twenty expressions at about a minute each call
  for roughly twenty minutes plus a short introduction and closing.

### News episodes

- Timeframe: the previous 48 hours, measured from the time of the request. Record
  the exact date range and timezone in `sources.md`, not in the spoken introduction;
  use Europe/London unless told otherwise.
- Eligible topics: China, USA, tech, business, AI, neuroscience, and major
  international news.
- If the request specifies topics, select from those. Otherwise choose the most
  significant and interesting stories across the eligible topics. There is no
  requirement to include every category; avoid covering the same story twice
  when categories overlap.
- Research current reporting rather than relying on remembered news. Check
  publication dates against event dates and include recent developments within
  the requested window. Keep detailed date checks and story eligibility notes
  in `sources.md`.
- If there is insufficient substantive news in the window, explain the limitation
  rather than silently widening the timeframe or padding the episode.

### Topic deep dives and educational episodes

- Use the requested subject and angle; the news topic list and 48-hour window
  do not apply. Historical background and older sources are welcome when relevant.
- Build a coherent exploration rather than a news roundup. Choose a structure
  that suits the subject: a timeline and turning points for a company's history,
  everyday practices and regional differences for a place's culture, or core
  questions, concepts, and applications for a field of study.
- If the angle is broad, choose a manageable scope for the requested length and
  record it in `sources.md`. Ask for clarification only when the missing detail
  would materially change the episode; otherwise proceed with a sensible focus.
- For a supplied file or list, follow the requested selection criteria and
  coverage. Check that every requested item is covered, and do not treat short
  input glosses as complete or necessarily authoritative explanations.
- Research the topic using suitable sources, including primary documents,
  reputable histories, academic references, and reliable explanatory material.
  Cross-check company self-descriptions where practical, distinguish documented
  history from legend, and avoid presenting a culture as uniform or unchanging.
- Verify current claims when included, but do not force a recent-news angle onto
  an evergreen subject. Record the historical period or thematic scope and any
  relevant current-information cutoff in `sources.md`.

## Research and editorial approach

- Apply these principles to every episode format. Prefer reliable sources and
  primary evidence where suitable, and cross-check major claims where practical.
- Mention dates and background in narration when they help the listener
  understand the subject; keep detailed research checks in `sources.md`.
- Do not invent facts, quotes, sources, or scientific conclusions. Distinguish
  confirmed facts from allegations, forecasts, and preliminary research.
- Use vivid examples, comparisons, and anecdotes to make ideas memorable.
  Clearly frame invented examples as hypothetical or illustrative; do not present
  invented dialogue or scenes as historical events.
- Write in casual, friendly, accessible Mandarin, like a knowledgeable friend
  explaining something interesting. Use a short, welcoming introduction,
  natural transitions, useful context, and a brief sign-off. Avoid a formal bulletin
  or lecture tone. Apply the same style to the English translation.
- Open with an engaging question, scene, or central idea that establishes why
  the subject matters; for news, lead with what happened and why it matters.
  Spend the listening time developing the subject rather than explaining the
  research process. Explain specialist terms briefly when useful, and connect
  each section to the episode's central thread.
- Keep caveats concise and include them only when they materially change the
  meaning: for example, an unconfirmed allegation or a mouse study rather than a
  human trial. Preserve accuracy with natural attribution, not repeated disclaimers.
  Do not explain obvious distinctions or preempt misunderstandings the wording
  already avoids. After saying "September's food price index," do not add that it
  is not October's data. Do not narrate why a publication qualifies for the window.
- Avoid exact timestamps, repeated publication dates, generic legal/medical/financial
  disclaimers, and defensive commentary unless genuinely necessary to the story.
  Keep methodological qualifications and detailed sourcing in `sources.md`.
- Write the script in simplified Chinese first by default, then produce a
  faithful English translation and
  select useful vocabulary from the actual script.
- Keep source links and research notes in a separate `sources.md` in the episode
  folder, not in the spoken transcripts. Include source titles, authors or
  publishers, publication dates where available, and URLs or other useful
  references. Record the news research window for news episodes, or the subject
  scope and relevant period for deep dives; do not invent a news window for a
  non-news episode.

## Text deliverables and audio preferences

- Read the existing project `podcast.toml` and follow its voices, speaking rates,
  pauses, input filenames, and section order. Do not replace these preferences
  with defaults from this brief or change the shared configuration unless asked.
- Respect any episode-specific `podcast.toml` overrides. Only create overrides
  when the current request calls for different audio settings.
- Create a new, uniquely named episode folder under `inputs/`; preserve existing
  episodes. Save Chinese and English transcripts and vocabulary using the
  configured filenames.
- Align the English and Chinese transcripts line by line, including headings,
  so interleaved playback pairs matching translations. Use matching paragraph
  breaks as well. Keep production notes out of spoken text.
- Write vocabulary as UTF-8 CSV with `chinese` and `english` columns; quote values
  containing commas. Choose relevant terms and explain their meanings in context.
- Estimate the Chinese-only duration using the configured speaking speed, not
  total bilingual word count. Treat 15 minutes as an approximate target and
  label the duration as an estimate; use the requested duration or per-item
  timing when specified instead. Do not synthesize speech to measure it.
- For a new podcast, prepare the transcripts, vocabulary CSV, and `sources.md`,
  validate the inputs with the existing generator's dry-run mode, then stop.
  Do not run audio generation or audio previews, contact the speech service, or
  create audio files. The user will run the audio program themselves.
- Report the text folder, topics covered, and estimated Chinese duration, plus
  the research window for news or relevant scope for a deep dive.
  Include the command the user can run to render the episode. Mention
  important research limitations briefly outside the spoken script.

## Example requests

> Generate a news podcast following podcast-brief.md and the existing podcast.toml.

> Follow podcast-brief.md, but focus on AI and neuroscience from the last week.

> Follow podcast-brief.md, but aim for 10 minutes of Chinese narration and cover
> China and business only.

> Follow podcast-brief.md, 15 minute podcast about news from China in the last week.
> Follow podcast-brief.md, 15 minute podcast about USA tech news in the last week.
> Follow podcast-brief.md, 15 minute podcast about USA business (non-tech) news in the last week.
> Follow podcast-brief.md, 15 minute podcast about USA news, not tech or business in the last week.
> Follow podcast-brief.md, 15 minute podcast about neuroscience news from the last week.
> Follow podcast-brief.md, 15 minute podcast about AI news from the last week.

> Use podcast-brief.md to write a deep dive on Nintendo's history, focusing on
> its major turning points and how its business changed.

> Following podcast-brief.md, explore the culture of Chengdu through food,
> teahouses, and everyday life.

> Make a beginner-friendly podcast about neuroscience using podcast-brief.md,
> explaining core ideas about how learning and memory work.

> Use podcast-brief.md to explain every expression in a supplied vocabulary
> file with priority 2 through 5, spending about a minute on each one.

## Amendments

Add suggestions or preference changes below as bullets. They apply to future
podcasts and override conflicting defaults above; later entries take precedence
over earlier ones. No need to repeat them in each request. Keep amendments out of
the spoken script itself.
- each line should only be 2 sentences at most. 1 sentence would be better if it is not an easy sentence.
