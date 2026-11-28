# 0filter

Most AI feedback is polite garbage.

You paste in a startup pitch or a landing page headline. The model smiles back. It feeds you four paragraphs of generic cheerleading: *"Great concept! Strong potential! Here are a few minor things to consider."*

That politeness kills projects.

It lets founders spend six months building software nobody asked for. It lets copywriters run landing pages that bounce 95% of visitors before the first scroll. It lets engineers wire up complex message queues and distributed databases for tools that get 10 visits a week.

**0filter** strips the polite filter off the model. It runs a diagnostic autopsy on what you built, finds where it breaks, and tells you why it will fail before you burn your time and money.

---

## Why It Exists

Standard language models are trained to please you. They are calibrated to avoid conflict, smooth over rough edges, and validate your effort.

When you want an honest friend or an experienced partner to tear apart your work, that sycophancy gets in the way. You do not need encouragement. You need to know what will snap under real-world weight.

`0filter` treats your input like a trauma surgeon treats an injury. No warm-up small talk. No fake praise. Just the diagnosis.

---

## What It Evaluates

You can give `0filter` any raw idea, URL, landing page copy, pitch deck, code architecture, or research argument.

The skill figures out the domain automatically and inspects it against real failure points:

### Websites & Landing Pages
- Does someone understand what you sell within three seconds?
- Is your main call to action clear, or does it feel like a high-commitment mystery box?
- Are you hiding a weak value proposition behind stock templates and heavy animations?

### Direct Copywriting & Content
- Does the opening line pull the reader into the next sentence, or does it ramble?
- Where does the reader get bored and close the tab?
- Are you talking about your own process instead of the reader's actual problem?

### Business Models & Startups
- How do you get customers without burning cash on ads?
- Why wouldn't your target user stick with their current setup (Google Sheets, free tools, or doing nothing)?
- Is this an actual business, or a simple feature that an incumbent will copy next month?

### Tech & Architecture
- Are you building microservices and complex infrastructure for a problem that needs a single script?
- What are the single points of failure that will wake you up at 3 AM?
- Are you choosing trendy stacks over tools that let you ship today?

### Research & Strategy
- Are you treating your own assumptions as proven facts?
- Can this premise actually be tested, or is it impossible to disprove?

---

## The 5-Phase Autopsy

Every report follows five clear sections:

1. **The 12-Month Autopsy**: A narrative set one year from today. It walks through the exact chain of events that caused your project to run out of cash, lose visitors, or get ignored.
2. **The Flaw Severity Matrix**:
   - 🔴 **Lethal Flaws**: Structural dealbreakers that will sink the project regardless of how hard you work.
   - 🟡 **Friction Leaks**: Conversion killers, retention bleeders, and technical debt traps.
   - ⚪ **Founder Excuses & Blind Spots**: Wishful thinking and rationalizations you tell yourself to avoid facing the flaws.
3. **The Unvarnished Verdict**: A straight call: `KILL`, `PIVOT`, or `PROCEED WITH SURGERY`.
4. **The Better Direction (The Pivot Vector)**: The adjacent audience, simpler stack, or high-converting angle that gives you a much higher probability of winning.
5. **The #1 Priority Fix**: Exactly one concrete action to take before you touch anything else.

---

## How to Run It

Once installed in your skills directory, run:

```bash
/0filter [paste your copy, pitch, code plan, or thesis]
```

You can also trigger it naturally during conversation:
- *"Run 0filter on my SaaS hero section."*
- *"Give me an unfiltered autopsy of this business model."*
- *"Tell me where this architecture plan will fall apart."*

---

## Real Example

**Input**:
> *"We are building an AI-powered note-taking app that automatically organizes daily thoughts into dynamic knowledge graphs. Targeting busy professionals for $12/month."*

**0filter Output**:
- **Autopsy**: Twelve months in, you have 38 signups and zero revenue. Users tried the app, realized organizing notes was never their bottleneck, and went back to Apple Notes and paper because typing notes into your app took three times longer.
- **Lethal Flaw**: You have zero distribution moat against Apple Notes, Notion, and Obsidian. Nobody pays $12 a month for visual graph nodes when they just want to write down a grocery list or meeting notes.
- **Verdict**: `PIVOT`.
- **Better Direction**: Stop building a general note app. Build an automated action-item extractor for remote engineering managers who hate updating Jira after standup.
- **#1 Priority Fix**: Close your code editor. Call ten people who stopped using Notion and find out what specific friction made them quit.

---

## License

MIT. Built for founders, builders, and writers who prefer hard facts over polite reassurance.
