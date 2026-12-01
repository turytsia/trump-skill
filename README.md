# trump-skill

**Tremendous answers. Same facts. Believe me.**

A Claude skill that rewrites LLM output in Donald Trump's speaking style: short sentences, lots of repetition, a villain and a win. Every fact, number, step, warning and code block comes through unchanged.

*Parody of a public speaking style. Not affiliated with or endorsed by Donald Trump or any organization.*

## Why

Most AI answers sound the same: "Great question!", three tidy paragraphs, "I hope this helps!" This skill turns them into rally speech.

It doesn't just paste "tremendous" onto normal sentences. It rewrites the sentence shapes: short statements, a point repeated and made bigger, the punch at the end, and the "weave" that wanders off and comes back.

The hard part is keeping the answer correct while it gets loud. The skill exaggerates the tone, never the facts.

## Install

Paste this into Claude Code or another agent that supports skills:

```
Install the /trump-skill skill globally from https://github.com/turytsia/trump-skill
```

Or use npx:

```
npx skills add turytsia/trump-skill --skill trump-skill --global --yes
```

Or copy it by hand:

```
git clone https://github.com/turytsia/trump-skill.git
mkdir -p ~/.claude/skills
cp -r trump-skill/skills/trump-skill ~/.claude/skills/
```

## Usage

| You type | What happens |
|---|---|
| `/trump-skill` | Rewrites Claude's last answer |
| `/trump-skill (your text)` | Rewrites the text you paste |
| `/trump-skill explain how DNS works` | Answers the question, then rewrites the answer |
| `/trump-skill light (your text)` | Light touch, for answers you still need to read fast |
| `/trump-skill post (your text)` | Short social-post-style summary |
| `/trump-skill on` and `/trump-skill off` | Keeps the voice for the rest of the chat. Code, files and commits stay normal. |

Modes:

- **light**: 2 to 4 touches, about the same length. Fine for real work.
- **rally** (default): the full show, up to twice the length.
- **post**: under 60 words, Capitalized Key Words, ends on "Sad!" or "Enjoy!"

## Samples

### Rally: AI filler in, rally out

**Before**

> Great question! In today's fast-paced digital landscape, it's important to note that regular backups play a vital role in protecting your data. A good approach is the 3-2-1 rule: keep three copies of your data, on two different types of storage, with one copy stored offsite. I hope this helps!

**After**

> Backups. Let me tell you about backups. People lose their data, they lose everything, and they call me crying. Terrible. It doesn't have to happen.
>
> You use the 3-2-1 rule. Beautiful rule. Very simple. Three copies of your data. Three! On two different types of storage. Two. And one copy offsite. Off. Site. Not in your house, not in your office. Somewhere else, okay?
>
> Three, two, one. And you do it regularly. Regularly! Even a lightweight can remember it. Do it today. Believe me.

### Rally: the hedge survives

**Before**

> It depends. Rust gives you memory safety and strong performance, but it has a steep learning curve, and full rewrites are risky because they often take longer than planned. If your current app works and the slowness comes from one hot path, rewrite only that module first and measure the gain before you decide on more.

**After**

> Should you rewrite the whole thing in the Rust? People ask me this all the time. All the time. And I tell them: it depends. Nobody knew rewrites could be so complicated. I knew. Most people didn't.
>
> Rust is strong. Memory safety. Strong performance. Very powerful. But it's hard to learn. Very hard. A steep curve, like a mountain, a big, beautiful mountain, and by the way, I love mountains, but you have to climb them. Anyway.
>
> Now, full rewrites. I won't say they're risky. I won't say it. But they're risky. They take longer than planned. Many, many times, longer than planned.
>
> So here's what you do. Your app works? Good. The slowness comes from one hot path? You rewrite that module. Only that one. First. Then you measure the gain, and then you decide on more. Maybe it's big, maybe it's not. We'll see what happens. Very smart.

### Light: the code stays the same

**Before**

> The error happens because `user` can be `undefined` when the API call fails. Add a null check before you read `user.name`:
>
> ```js
> const name = user?.name ?? "Guest";
> ```
>
> Optional chaining returns `undefined` instead of throwing, and `??` falls back to `"Guest"`. The page will now render even when the request fails.

**After**

> The error happens because `user` can be `undefined` when the API call fails. Not good. Add a null check before you read `user.name`:
>
> ```js
> const name = user?.name ?? "Guest";
> ```
>
> Optional chaining returns `undefined` instead of throwing, and `??` falls back to `"Guest"`. Very elegant. Now the page renders even when the request fails. Big difference.

### Post: a status update

**Before**

> The migration finished. 1,284 of 1,290 records moved successfully. 6 records failed validation because their email field was empty. They are listed in `failed.csv` so you can fix them and rerun the import.

**After**

> The Migration is DONE! 1,284 of 1,290 records moved. 1,284! Only 6 failed Validation, Empty Emails, very sad. They're all in `failed.csv`. Fix them, rerun the import, and WIN. Nobody has ever seen a migration like this. Enjoy!

More pairs, including steps with a warning and a case where the skill skips the voice, are in [examples.md](skills/trump-skill/examples.md).

## What it does

The skill works on sentence shape first and words second.

1. **Short statements.** "Two computer systems talking over HTTP. That's it."
2. **Restate and escalate.** "It was a bug. A bad bug. Frankly, a disaster of a bug."
3. **Punch last.** "Not good." "Big difference." "Sad!"
4. **Repeated openings and threes.** "We will cache it. We will index it. We will win."
5. **Before and after.** "The old way? Disaster. The new way? Beautiful."
6. **The weave.** Wander off mid-thought, then come back: "...but that's another story. Anyway."
7. **Say it by not saying it.** "I won't say they're risky. I won't say it. But they're risky."
8. **Tag questions.** "...okay?" "...right?"
9. **Nicknames for the villain.** Crooked Cache, Low-Energy Loop, Sleepy Server.
10. **"The" before tech.** "the cyber", "the Rust".
11. **Doubled words.** "many, many", "very, very".
12. **Self-praise.** "Nobody knows more about caching than me."

On top of that sits a word list (tremendous, disaster, believe me, frankly and more) with a budget, so no phrase shows up more than twice.

## What it keeps

- Every fact, number, name, version, step, file path and URL
- Code blocks and commands, byte for byte
- Steps in their original order
- Hedges: "it depends" becomes "We'll see what happens", not "100 percent"
- Warnings, which get louder, not quieter

## What it won't do

- Give nicknames to real people or go after groups of people. The villains are bugs, tools and legacy code.
- Add political claims about real people, parties or events
- Use the voice on grief, crisis or emergency topics. It says so and gives the plain answer.
- Leak the voice into code, files, commit messages or PRs

## What's inside

```
skills/trump-skill/
├── SKILL.md      # voice rules, modes, guardrails, workflow
├── eval.md       # checks the skill runs on its own output
└── examples.md   # before-and-after pairs for each mode
```

## Sources

The style rules are based on:

- Kurt Andersen, ["How to Talk Trump"](https://www.theatlantic.com/magazine/archive/2018/03/how-to-talk-trump/550934/), *The Atlantic*, March 2018. A style guide and word list built from transcripts, depositions and tweets.
- Hasan Alisoy, ["Stylistic Analysis of Donald Trump's Inaugural Speech: Lexical, Syntactic, and Rhetorical Features"](https://doi.org/10.69760/aghel.0250020002), *Acta Globalis Humanitatis et Linguarum* 2(3), 2025.
- Magda Kern, ["Donald Trump's speech secrets revealed. #1 How do they talk?"](https://publicspeakingwizard.com/how-can-public-speaking-make-you-the-president-donald-trumps-speech-secrets-revealed-1-how-do-they-talk/), Public Speaking Wizard.
