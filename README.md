![Boss Check: Claude reads your message before your boss does. A free Claude skill by AI Put to Work](boss-check-banner.png)

# Boss Check

Claude reads your message as your boss, before your boss does.

It's a free skill for Claude. You type `/boss-check` and paste the message you're about to send. Claude goes through it as the person getting it, tells you what they'd think at each line, and guesses the reply you'd get. Then it says **Send it**, **Fix it first** or **Don't send this**. If it needs fixing, you get a new version in your own words.

It works for a client, a landlord, a teacher or a friend too. Just say who it's for.

## What it looks like

We gave it this message:

> Hi, sorry to bother you! I've been working really hard this year. Rent has gone up a lot too, so I wanted to ask about a raise. No worries if not!

Here's part of what came back:

| Your line | What your boss thinks |
|---|---|
| "I've been working really hard this year." | Lots of people work hard. What did you actually get done? |
| "Rent has gone up a lot too" | I'm sorry about that, but I can't set pay based on rent. |
| "No worries if not!" | So you're giving me a way out. I'll take it. |

**The reply you'd get:** "Thanks for raising it, budgets are tight right now. Let's see later in the year."

**The fixed version:**

> Hi, I'd like to talk about a raise. This year I [one result from this year] and [a second result, if you have one]. Could we find 20 minutes next week to talk about it?

**The reply to that one:** "Sure, how about Thursday afternoon?"

You fill in the gaps in [brackets]. We told it never to make up facts about you, so it asks you for them. Your answer will be worded a bit differently each time.

## Don't want to install anything?

Paste this into Claude with your message under it:

```
Read this message as my boss, busy and on a phone. Quote each line that gets a reaction and tell me what you'd think. Then give me the reply you'd probably send, and rewrite it in my own words. If it needs a fact you don't have, leave a gap.
```

The skill does more than this. It notices when Friday the 14th is really a Sunday, and when your message is already fine it says so and leaves it alone.

## Install it in the Claude app

Do this on a computer. Claude's help page says skills work on every plan, including Free.

1. Click [boss-check.zip](boss-check.zip) here on GitHub, then click the download button (the arrow pointing down). Don't unzip it.
2. In Claude, open **Settings > Capabilities** and check that **Code execution and file creation** is on. Some accounts call it **Create and edit files**.
3. Click **Plugins** in the sidebar, or go to [claude.ai/plugins](https://claude.ai/plugins).
4. Click **Add**, then **Upload plugin**, and pick `boss-check.zip`.
5. Start a new chat, type `/boss-check` and paste your message.

If your sidebar says **Customize** and not Plugins, go to [Customize > Skills](https://claude.ai/customize/skills), click **+**, then **+ Create skill**, then **Upload a skill**.

On a work account, an admin may have to turn skills on first.

These steps come from [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude), checked on 25 December 2026. If your screen looks different, that page will be newer than this one.

## Install it in Claude Code

If you've already added it in the Claude app and use the same account, you may not need to do anything. Claude Code picks it up when it starts.

To add it by hand, download and unzip `boss-check.zip`, then put the `boss-check` folder here:

- Mac or Linux: `~/.claude/skills/`
- Windows: `C:\Users\YOUR NAME\.claude\skills\`

You should end up with `.claude/skills/boss-check/SKILL.md`. Type `/boss-check` to run it. More in the [Claude Code skills guide](https://code.claude.com/docs/en/skills).

## How to use it

```
/boss-check Hi Sam, could I leave early on Thursday?
```

```
/boss-check This is for my landlord, I want the heating fixed: [your message]
```

You can also ask in normal words, like "does this sound okay to send to my boss?" Tell it anything you know about the person, such as "she hates long emails". When you've filled in the gaps, paste the new version and it'll read it again.

## Good to know

- It's guessing. It doesn't know your boss.
- If a message has a threat in it, or it's about harassment, unsafe work or a legal fight, it won't act out the reader. It'll point you to real help.
- What you paste goes to Claude like any other chat, so leave out anything private you wouldn't put there.

## What's inside

It's only text. There's no code, so you can read all of it before you install it.

- [SKILL.md](boss-check/SKILL.md) is the 1 page of instructions Claude follows.
- [readers.md](boss-check/references/readers.md) covers what a client, landlord or teacher looks for first.
- [moments.md](boss-check/references/moments.md) covers raises, time off, bad news, saying no and a few more.
- [examples.md](boss-check/references/examples.md) shows Claude how long an answer should be.

Made by AI Put to Work, [@aiputtowork](https://www.instagram.com/aiputtowork/) on Instagram. Free to use, change and share under the [MIT license](LICENSE). We're not connected to Anthropic, the company that makes Claude.
