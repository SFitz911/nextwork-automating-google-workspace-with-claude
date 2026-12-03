# Review

**What I tested:** whether adding more sources changes a plan, and whether the assistant can keep two documents in sync after a late change.

**What worked**
- The four-source plan tagged each item with where it came from (inbox, calendar, notes, task list).
- It produced both documents in a paste-ready format and the Action list used the columns I asked for.
- After the late change it moved the fridge repair to Thursday in the Action list.

**What didn't**
- Adding the calendar, notes and tasks didn't change the top three at all, which is the point of the exercise.
- The timed plan booked work at 13:00 and 14:00 even though I said I'm at the dentist 13:00-14:30.
- The self-check repeated the plan instead of listing mistakes.
- The late change claimed the supplier call moved to 11:00 but the schedule wasn't actually edited, and it printed both files in full instead of only the changed lines.

**Verdict:** partial. The workflow is right, but a 3B local model doesn't reason over several sources reliably. I'd check every time and date by hand.
