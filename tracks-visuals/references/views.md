# Tracks view recipes

## Existing plan

Use for “show me my plan,” “open the plan for my lab practical,” or “what steps are left?” Resolve a grade-item plan by its explicit class and source relationship. When the connector returns the linked project ID, open that exact project to get its latest revision and steps. Use the bounded grade-item preview only if the project cannot be opened, and label partial coverage.

Show the plan title and linked class or assignment, the deadline if present, and progress where counts are known. Highlight the first incomplete step and display steps in their returned order. Each step shows its completion state and its date if scheduled. Render a compact checklist for an undated plan. Use a timeline only when there are enough dated steps to make it useful. Keep the saved plan read-only in the view.

## Plan breakdown

Use for “break this down” or “help me start.” Read the project's deadline, linked assignment, existing ordered steps, and any recorded constraints. Propose a short ordered sequence with a concrete next action and optional user-adjustable estimates. Label estimates Claude proposes. Present the draft in the formatted plan view, beside existing steps if there are any. Use a supported preview tool when available.

## Plan adjustment

Use for “I slipped a few days” or “move the work around.” Open the formatted plan view with current and proposed steps side by side with additions, moves, and removals. Preserve completed work, pinned dates and explicit dependencies. Identify collisions or missing slack before applying. Use preview_tracks_dev_project_replan when available to validate the proposed change against the saved revision before presenting the comparison. Use one revision-bound approval for the selected change set. A chart click or date slider only changes the draft.

## Grade what-if

Use for “What if I get 90?” or “What do I need to reach a B?” Pair recorded values with an interactive hypothetical score and a target line where meaningful. Prefer the app's calculator for weighted groups, points, dropped scores, choice pools, and GPA. A simple local formula is suitable only when the source establishes a complete, simple model. Show assumptions, denominator, remaining work, and rounding. Keep grade entry separate.

## Class drill-down

Use for “show me my gradebook” or “what’s left in this class?” Start with class identity and term. Use the scoped gradebook reader when available. Keep its native group order and retain each raw score and maximum. A score of zero is graded; an absent score is ungraded unless the row is a pass/fail gate or a requirements result. Label dropped choices and estimates. Pass the same revision when paging and show publishedRows versus totalRows if the preview is incomplete. Provide filters for upcoming, missing date, scored, and linked plan. Use the grade-item plan overview for plan coverage, not as a source of scores. Open a linked plan only through an explicit relationship.

## Plan overview

Use for “which items already have a plan?” List supported items in the selected class. The connector's grade-item plan overview can page with nextOffset and revision. Restart if the revision changes. Show linked plan status and progress counts. Use the single-item plan tool to open an ordered preview and identify the next incomplete step. If the preview is truncated, display its limit. Missing supported-item coverage and an item with no plan mean different things.

## Big picture

Use for “where do I stand this term?” Show coverage across classes and active projects, with the largest near-term risks and one or two useful drill-downs. Keep overdue, undated, finished, and unestimated work separate. Use portable totals and avoid comparing raw grade percentages as a GPA unless the app supplies the correct credit and scale calculations.

## Plan ahead and weekly workload

Use for “help me plan the next two weeks” or “which days are packed?” Plot deadlines, fixed calendar commitments, and proposed focus blocks on a chronological timeline. Show counts and recorded estimated minutes separately. Flag days with no estimates and avoid claiming that available time is known without calendar coverage. A proposed schedule stays a draft until the user approves a supported write.

## Progress brief

Use for “give me an advisor update” or “what changed since last week?” Summarize completed work, upcoming work, risk, and next action. Give a concise shareable draft with minimal sensitive detail. Separate measured progress from guesses and do not expose Coach text or attachment contents unless explicitly requested and authorized.
