# The Backpack workflow

**Made with Claude, ChatGPT and Claude Code.**

How I built Backpack, my own web app, without knowing how to code. Plan it with Claude. Design it with ChatGPT. Give both to Claude Code and let it build.

This is what I did, in order. The prompts are cleaned-up versions of what I asked. Hover over one (or tap it on your phone) and use the copy button in its corner.

| First design, Dec 23 | The app now (made-up numbers) |
|---|---|
| <img src="images/first-design.jpg" width="240" alt="First Backpack design: a pale green home page with a morning brief and a week calendar"> | <img src="images/app-now.jpg" width="240" alt="Backpack now: the Money page with glass cards over a dark picture"> |

**Jump to:** [Plan](#step-1-plan-before-you-build) · [Design](#step-2-fix-how-it-looks-first) · [Build](#step-3-give-claude-code-context-and-tools) · [Fix](#step-4-when-it-breaks-explain-it) · [Timeline](#my-timeline)

## What you need

- **Claude**, for the plan. Talk to it like a friend.
- **ChatGPT**, for the look. Send it screenshots.
- **[Claude Code](https://claude.com/claude-code)**, for the build. It writes the code. I used a paid Claude plan.
- **Your screenshots** of apps you already like. I used Rocket Money and Apple Photos.

## Step 1: Plan before you build

Tell Claude everything you want, even if it comes out messy. I rambled. Then let it ask you questions, and go back and forth until the plan sounds right.

Say no to things too. I cut Alexa and travel so the first version stayed small.

> "I want to build an app, first is the propsed app, then the reseach, then the mock up of how i want things to work, the references, then we build"
>
> My real first message, Dec 21, typos and all

**Start the plan**

```text
I want to build an app, and I have no coding experience. Don't build anything yet.

Here is everything I want it to do:
(ramble here: what it does, who it's for, what annoys you today, what apps you like)

First, ask me the questions you need answered, in plain words.
Then write me a plan with:
1. The problem it solves
2. The 3 things version 1 must do, and what can wait
3. Each screen and what is on it
4. What it will cost me and what could go wrong
5. The order to build it in

Stop after the plan and wait for my yes.
```

When you're done, get the plan as a file. That file is what everything else is built on.

**Get the plan out**

```text
Put the full plan in one file I can download. Then write a second file: a design brief I can give to ChatGPT, with the plan, the list of screens, and what I said I like and don't like.
```

## Step 2: Fix how it looks first

Take the plan to ChatGPT with screenshots of apps you like. For each one, say what you like about it: the big numbers, the cards, the spacing.

Say what you don't like just as clearly. ChatGPT gave me five new designs and I turned them all down, then went back to the one I liked and kept fixing it.

**Design it in ChatGPT**

```text
I'm designing an app and Claude Code will build it. I have no coding background. The plan is attached, and so are screenshots of apps I like.

1. For each screenshot, tell me exactly what to borrow: layout, spacing, colors, type.
2. Show me 3 different looks for the home screen. It needs its own look, not a copy.
3. Once I pick one, make a version I can click through, phone first, with made-up data.
4. Tell me what is missing or confusing, and what you would cut.

Change only what I ask for. Keep the rest the same.
```

At the end, have it pack everything into one folder. That way Claude Code gets the whole story and not only a picture.

**Pack it for Claude Code**

```text
Put everything into one folder for Claude Code: the latest version of the design, my reference screenshots, a list of every change I asked for and why, and what is real and what is made up. Add a README that says what to read first. Leave out anything personal.
```

## Step 3: Give Claude Code context and tools

If you only say "build this", you get slop. I gave it the plan, the design folder, and GitHub repos to learn from:

- [iayushch/liquid-glass-dashboard-react](https://github.com/iayushch/liquid-glass-dashboard-react): the glass look. It has no license, so learn from it and don't copy the code.
- [mattpocock/skills](https://github.com/mattpocock/skills): ideas for planning before building.
- [cursor/plugins, the pstack folder](https://github.com/cursor/plugins/tree/main/pstack): ideas for checking the work against the design.

Claude only read these. Nothing from them was installed.

**Build it in Claude Code**

```text
Read this folder from top to bottom before you do anything: (path to your design folder)
The plan is here: (path to your plan)

Understand how I want it to look and feel, not only what it does. The design is already approved, so match it and don't redesign it.

Learn from these repos. Read them only. Don't install or run anything, and check the license before you use any code:
(links)

Then tell me in plain words what you understood, what is missing, and the order you'll build in. After my yes, build version 1 with made-up data. Open it yourself, check every screen on a phone size, and compare it with the design before you show me. Make a save point after each part that works.
```

**Add one thing you found**

```text
I like how this looks: (link or screenshot)
I don't want you to change the whole thing. Just add this one part to what we already have, and show me before and after.
```

## Step 4: When it breaks, explain it

On Christmas Day my photos stopped showing when I left the app and came back. I didn't know why, so I told Claude what I tapped and what I saw.

It found the reason: the photos were only saved on each device, not in a database. Now they save to one, and they show up on my phone and my computer.

> "I'm clicking on moments, take me there. And the picture shows I've uploaded something, but I can't even view that."
>
> Part of my real message, Dec 25

**Tell it what broke**

```text
Something broke.
What I did: (each tap, in order)
What I expected:
What I saw instead: (add a screenshot)
Where: (phone or computer, which browser)

Find the real reason first and explain it to me in plain words. Make it break again yourself, fix it, then show me it no longer happens. Check that nothing else changed.
```

## Keep it safe

- **Use made-up data first.** Connect your real calendar or email only after the app works.
- **Never paste passwords or bank logins into a chat.** My Money page still runs on made-up numbers.
- **Ask for save points.** If a change ruins something, you can go back.
- **Send a screenshot with every note.** "This box, move it up" is enough when Claude can see the box.

## My timeline

| When | What happened |
|---|---|
| Dec 21 | First message to Claude. Just the idea. |
| Dec 23 | Plan finished, then over to ChatGPT for the design. |
| Dec 24, 10:06 PM | Gave the design folder to Claude Code. |
| Dec 24, 11:05 PM | First working version. |
| Dec 25 | Photos broke. We fixed them the same day. |

You don't need to know how to code. You need to know how to explain your idea. If you build something, show me: [@osabtw](https://www.instagram.com/osabtw/)
