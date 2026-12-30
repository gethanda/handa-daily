# How do you turn meeting notes into tasks someone can actually finish?

2026-12-30 · English

![Nine numbered lines from an invented meeting drop into four bins: Parked, Don't touch, Waiting and Ready. Only one, "Show the promised delivery date", lands in Ready.](1.gif)

**Short answer:** Don't hand over the transcript. Before the meeting ends, read back each decision out loud: what changes, what must stay the same, who asked, and how you'll know it's done. Anything you can't finish reading aloud is still a question, so ask it while everyone is in the room.

It helps a colleague or a contractor. An AI agent needs it far more, as the study below shows.

## The notes are the easy part

A transcript records everything people said. It doesn't say which sentence won.

A December 2026 paper called Omni-CoWork tested this on AI agents. They had to follow a team's discussion, then make the agreed changes to the files themselves. [1]

| Test set | Tasks | Best of seven AI agents | People |
|---|---:|---:|---:|
| Human-recorded | 124 | 4.0% | 87.9% |
| Synthetic | 1,213 | 24.3% | 92.5% (on a sample of 120) |

When the authors gave one agent, Claude Opus 4.8, correct written instructions, its success on the human-recorded tasks rose from 0.0% to 61.3%. They conclude that understanding what the group meant is a major bottleneck, though not the only one. We found the paper through Jonathan Kemper's report in The Decoder. [2]

## Try it: nine lines, how many tasks?

This meeting is invented. Three people are discussing the order screen their team uses. Dana runs the order desk and has the final say.

> 1. **Dana:** Let's show the promised delivery date on the order list. If there isn't one, say "no date".
> 2. **Omar:** And make the late ones red.
> 3. **Dana:** Red already means canceled. Orange.
> 4. **Omar:** Fine, orange.
> 5. **Priya:** At some point customers should edit their own orders.
> 6. **Omar:** Can we drop the fax column?
> 7. **Dana:** Two customers still fax. Leave it.
> 8. **Priya:** Email me when an order is late.
> 9. **Dana:** Good idea. Everyone on the desk, not just you.

Count the tasks before you open the answer.

<details>
<summary><b>Answer: one is ready to build</b></summary>

| Lines | What was decided | Status |
|---|---|---|
| 1 | Show the promised delivery date, or "no date" | **Ready** |
| 2 to 4 | Show late orders in orange. Red still means canceled | **Waiting:** what counts as late? |
| 5 | Customers editing their own orders | **Parked.** Nobody agreed to it |
| 6 to 7 | Keep the fax column | **Don't touch** |
| 8 to 9 | Email everyone on the order desk about late orders | **Waiting:** what counts as late? |

Two tasks depend on the word "late", and nobody said what it means. Past the promised date? Not shipped by noon that day? One person builds the orange rule, another builds the email, and by Thursday the screen and the inbox disagree.

</details>

Three traps are hiding in there:

- **The replaced idea.** Search the notes for "red" and you'll build the version that lost.
- **The decision to leave something alone.** "Keep the fax column" produces no task, so it vanishes from the task list. Then someone tidies the column away.
- **The shared word.** Everyone nods at "late" because everyone has a definition. They have different ones.

## Sort each line before you write a ticket

```mermaid
flowchart TD
    A[Something was said] --> B{Did someone later replace it?}
    B -->|Yes| C[Keep only the last version]
    B -->|No| D{Did the person who decides agree?}
    C --> D
    D -->|No| E[Park it, with a name]
    D -->|Yes| F{Does it change anything?}
    F -->|No| G[Write it under Must stay the same]
    F -->|Yes| H{Can you say how you'd check it?}
    H -->|No| I[Ask now, before people leave]
    H -->|Yes| J[Ready to build]
```

## Copy this template

```markdown
### [What changes, in one sentence]
- Asked by:
- Decided by:
- Must stay the same:
- Done when: [something a person can look at and answer yes or no]
- Still open: [question, who answers it, by when]
```

Filled in for line 1:

```markdown
### Show the promised delivery date on the order list
- Asked by: Dana
- Decided by: Dana
- Must stay the same: the fax column, and red for canceled orders
- Done when: every open order shows a promised date or "no date"
- Still open: nothing
```

Dana's "no date" sounds fussy. Leave it out, and the first empty cell gets reported as a bug. Writing "Done when" is where gaps like that show up, so read it back to the person who asked.

## One afternoon, from a real client

On October 20, 2026, Handa met a supplier to TV shopping channels in Japan at 13:30. The client asked for six changes. All six were released at 17:49 the same day. [3]

| What they asked for | Built and checked |
|---|---|
| Search products on other shopping channels too | 17:18 |
| Mark the companies we already buy from | 17:19 |
| Read manufacturer documents into the register | 17:20 |
| Share saved products across the team | 17:21 |
| Sort by my own preferences | 17:23 |
| A personal page for each employee | 17:23 |

Each request fits on one line. That isn't always enough: "Sort by my own preferences" still needs a "Done when" before anyone can check it. AI builds the software, and a person inspects it and signs it off.

Some limits. This is one day with one client, not a benchmark or a delivery promise. The page doesn't say how the requests were written down, so it isn't evidence for the template above. It is also a different test from the paper's, where agents worked alone with no person to ask.

## FAQ

**Can AI turn a meeting recording into finished work?**
Sometimes, but don't count on it unattended. In the paper above, the best of seven agents finished 4.0% of the human-recorded tasks. Let AI draft the list of decisions, then have someone who was in the room correct it.

**Who should do the read-back?**
Whoever has to do the work. They'll hear the gaps first.

**How long does a read-back take?**
One sentence per decision. If a sentence starts an argument, the meeting wasn't finished, and you found out at the cheapest moment.

**What if the decision-maker isn't in the meeting?**
Mark the item as parked and write down their name. "The team agreed" isn't a name.

## Notes

1. Hongcheng Liu and co-authors, "Omni-CoWork: From Collaborative Audio-Visual Discussions to Workspace Edits," arXiv, December 21, 2026. Figures are from the abstract and Table 3. <https://arxiv.org/abs/2612.33997>
2. Jonathan Kemper, "AI agents still struggle to turn meeting videos into finished file edits, study shows," The Decoder, December 25, 2026. This report is how we found the paper.
3. Handa, speed section, read December 26, 2026. Figures are from Handa's own records. <https://gethanda.com/en?utm_source=github&utm_medium=post&utm_campaign=en-meeting-notes-to-tasks#speed>

*The meeting and the filled-in template are invented. Published by Handa, which builds software for small and mid-sized companies.*

Stuck on a list like this from your own meeting? Send it to us with the names taken out: https://gethanda.com/en/contact?utm_source=github&utm_medium=post&utm_campaign=en-meeting-notes-to-tasks
