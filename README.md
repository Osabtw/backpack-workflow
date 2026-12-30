# The Backpack workflow, by @Osabtw

<img src="images/osabtw-print.png" width="120" alt="A fingerprint made of the word OSABTW">

**Follow me:** [Instagram](https://www.instagram.com/osabtw/) · [TikTok](https://www.tiktok.com/@osabtw) · [YouTube](https://www.youtube.com/@osabtw)

**[Open the website version](https://osabtw.github.io/backpack-workflow/)**, with a copy button on every prompt.

<img src="images/logo-claude.png" width="28" alt="Claude"> **Claude Code** &nbsp; <img src="images/logo-codex.png" width="28" alt="Codex"> **Codex** &nbsp; <img src="images/logo-github.png" width="28" alt="GitHub"> **GitHub**

How I built Backpack, my own web app, without knowing how to code. Plan it in Claude Code. Design it in Codex. Then give Claude Code the design, your references and a few GitHub repos, and let it build. This is what I did, in order.

The prompts are longer, cleaned-up versions of mine, filled in with my own app so you can see how much detail to give. Swap in yours. The quotes are what I really typed or said, shortened.

| First design, Dec 23 | The app now (made-up numbers) |
|---|---|
| <img src="images/first-design.jpg" width="240" alt="First Backpack design: a pale green home page with a morning brief and a week calendar"> | <img src="images/app-now.jpg" width="240" alt="Backpack now: the Money page with glass cards over a dark picture"> |

**Jump to:** [Plan](#step-1-plan-before-you-build) · [Design](#step-2-fix-how-it-looks-first) · [Build](#step-3-give-claude-code-context-and-tools) · [Fix](#step-4-when-it-breaks-explain-it) · [Timeline](#my-timeline)

## What you need

- <img src="images/logo-claude.png" width="28" alt="Claude"> **[Claude Code](https://claude.com/claude-code)**: For the plan and the build. I used the Opus 5.6 model on a paid Claude plan.
- <img src="images/logo-codex.png" width="28" alt="Codex"> **[Codex](https://openai.com/codex/)**: For the design. It is inside the ChatGPT app.
- <img src="images/logo-github.png" width="28" alt="GitHub"> **GitHub repos**: Free projects other people share. Claude Code reads them to learn how something is done.
- <img src="images/logo-rocket-money.png" width="28" alt="Rocket Money"> <img src="images/logo-photos.png" width="28" alt="Apple Photos"> **References**: Apps, screenshots, recordings and fonts you like. I used Rocket Money, Apple Photos and Google Calendar.

## Step 1: Plan before you build

<img src="images/logo-claude.png" width="28" alt="Claude"> **Claude Code, with Opus 5.6**

Tell it everything you want, even if it comes out messy. I talked out loud and rambled. Say what annoys you today, which apps you like, and that you can't code.

Then go back and forth. Every round I added things, cut things and asked it to poke holes in the plan. I cut Alexa and travel so the first version stayed small.

Don't let it build yet. End with two files: the full plan, and a design brief for Codex.

<img src="images/plan.jpg" width="620" alt="Part of my real plan: version 1, with a done-when test for each part">

*Part of my real plan: version 1, with a done-when test for each part.*

<img src="images/brief.jpg" width="620" alt="Part of the real design brief I gave Codex">

*Part of the real design brief I gave Codex.*

**What I actually said**

> "The app I'm looking to build is more of a personal one, like a central hub for everything that I do." (Dec 21)
>
> "I have 0 coding experience. This is going to be fully vibe coded. But what I do know how to do is provide references" (Dec 23)
>
> "Room Alexa, I think we could just take that one out, just not to overcomplicate it." (Dec 23)
>
> "I like the UI of Rocket Money, so we're going to reverse engineer Rocket Money and see how that thing works." (Dec 23)
>
> "look at the current idea, foolproof it, and see the margin for success and error" (Dec 23)
>
> "Export the chat and the PRD into a file." (Dec 23)

### 1. Tell it everything

```text
I want to build an app. I have 0 coding experience, so this will be fully vibe coded. What I can do is give you references and tell you what I like. We are only planning right now. Don't build anything yet.

WHAT IT IS
A personal hub for everything I do, in one place.

WHAT I WANT IT TO DO
- Every morning: a brief with my calendar, emails that need a reply, and what is due.
- Every evening: "This is the money that was spent today." Then ask me who, where and what it was for. If it was food, was it breakfast, lunch or dinner?
- Career: every job I applied to, by company. When I click one, show the role, the date, the stage and who I talked to.
- Email: sorted into boxes, so I stop missing important ones.
- It has to work on my phone and my computer.

WHAT ANNOYS ME TODAY
My money, email, calendar and contacts all live in different apps, and things get missed.

APPS I LIKE
Rocket Money, for the clean cards and big numbers.

WHAT I ALREADY PAY FOR
[your subscriptions, so it doesn't suggest new ones]

Before you write a plan:
1. Tell me back what you understood, in plain words.
2. Ask me the questions that would change the plan. Give me your pick for each one.
3. Tell me what is hard, what costs money, and what I should leave out of version 1.

Prompt from the Backpack workflow by @Osabtw: osabtw.github.io/backpack-workflow
```

### 2. Make it foolproof

```text
Look at the current plan and foolproof it. Assume it fails. Tell me why it failed and what we should change now.

Then draft the next steps for everything it needs:
- Front end: each screen, and what is on it from top to bottom
- Back end: where my information is saved, and what runs on its own
- Accounts, keys and subscriptions: what each one is for, what it costs a month, and whether there is a free option
- Privacy: what it can see, what it must never do, and what needs my yes first

Then write the PRD (the full plan) with:
1. The problem, in two sentences
2. Goals, with a number for each so I know if it works
3. Version 1: only 3 things. For each one, what it does and a "done when" test I can check myself
4. Version 2, later, and what we are not building
5. The order to build it in
6. The risks, and the odds this works

Example of a "done when" test: the morning brief arrives by 8 AM, 7 mornings in a row.

Use plain words and explain any technical term the first time. Stop after the PRD and wait for my yes.

Prompt from the Backpack workflow by @Osabtw: osabtw.github.io/backpack-workflow
```

### 3. Save it and write the design brief

```text
Export this into two files I can keep.

File 1: the full plan, plus our chat, so nothing gets lost.

File 2: a design brief I can give to Codex. It should make sense to someone who never saw this chat. Include:
- What the app is, who it is for, and that I have no coding background
- Every screen in version 1 and what is on it
- What I said I like and don't like, in my own words
- What I want back: real examples to borrow from, 3 different looks, the phone layout of each screen, and what is missing or confusing
- What is already decided, so it doesn't start over

Leave out passwords, account numbers and private names. Tell me where both files are saved.

Prompt from the Backpack workflow by @Osabtw: osabtw.github.io/backpack-workflow
```

**Step 1 of Backpack, by @Osabtw.** This is my own project. Follow along to see what I build next. [Instagram](https://www.instagram.com/osabtw/) · [TikTok](https://www.tiktok.com/@osabtw) · [YouTube](https://www.youtube.com/@osabtw)

## Step 2: Fix how it looks first

<img src="images/logo-codex.png" width="28" alt="Codex"> **Codex, in the ChatGPT app**

Give Codex both files and your references. A reference can be a screenshot, a screen recording or a font. For each one, say what you want from it.

Then point at things. I clicked on the exact spot in the design and left a short note, like "more space".

When it changes too much, say so and go back. I asked for five drafts, didn't like any of them, and returned to the one I had.

<img src="images/ref-google-calendar.jpg" width="380" alt="Google Calendar, for the week view (my events are blurred)"> <img src="images/ref-fonts.jpg" width="380" alt="Fonts I liked">

*Google Calendar, for the week view (my events are blurred). Fonts I liked.*

<img src="images/six-designs.jpg" width="620" alt="Five drafts Codex made. I turned them all down and kept the sixth, the one with the bright outline.">

*Five drafts Codex made. I turned them all down and kept the sixth, the one with the bright outline.*

<img src="images/kept-design.jpg" width="620" alt="The design I kept and handed to Claude Code (made-up data)">

*The design I kept and handed to Claude Code (made-up data).*

<img src="images/folder.jpg" width="620" alt="Part of the real folder Codex packed for Claude Code">

*Part of the real folder Codex packed for Claude Code.*

**What I actually said**

> "I need it to be a little bit like, you know, the four boxy, like the, like the Apple, the Apple one." (Dec 23)
>
> "I only want it to refresh the calendar, not the whole page." (Dec 23)
>
> "I love what I already had. I just need you to pitch suggestions based on the videos" (Dec 23)

### 4. Start the design

```text
I'm building an app: one central hub for my day. I attached the plan and the design brief from Claude Code. I want us to work on how it looks, together. You design, Claude Code builds it later.

First:
1. Read both files and check the plan. Tell me what is missing, confusing or too much.
2. Ask me any and all questions you need to make this real.

Then make a version I can open and click through, with made-up data:
- Home: good morning, today's priorities, a calendar that looks like a real calendar, what needs my attention, money, and the evening check-in
- On a computer: boxes side by side, four together, like Apple's widgets
- On a phone: the same boxes, one below the other
- A side menu where the name shows when I hover over an icon

Give me 3 looks that are really different, not the same page in 3 colors. For each one, tell me the colors, the font and how it should feel.

Prompt from the Backpack workflow by @Osabtw: osabtw.github.io/backpack-workflow
```

### 5. Use my references

```text
I attached my references. Borrow the idea. Don't copy the brand.

- Google Calendar screenshot: I want the week view, and the small pop-up when I click on an event.
- Rocket Money recording: I want the clean cards, the big numbers, and one clear thing per section.
- Fonts screenshot: add these as choices in Settings.
- [your reference]: [the one thing you like about it]

For each one, tell me first:
1. What exactly makes it feel good: spacing, size, color or motion
2. Where it fits in my app
3. What you would not borrow, and why

Then add them one at a time and show me each one.

Prompt from the Backpack workflow by @Osabtw: osabtw.github.io/backpack-workflow
```

### 6. Fix it without starting over

```text
Keep everything I already have. Change only what is on this list:

1. Calendar: when I go to the next week, refresh only the calendar, not the whole page.
2. Calendar: highlight today. Right now the wrong day is highlighted.
3. Side menu: the hover shape and the clicked shape should be the same size, with rounded corners.
4. Home: more space between the title and the first box.
5. Video previews: the glow is too big. Make the picture lift a little instead.

After each fix, look at it on a computer and on a phone. Then tell me what changed and what you left alone. If you think something else should change, pitch it to me. Don't do it yet.

Prompt from the Backpack workflow by @Osabtw: osabtw.github.io/backpack-workflow
```

### 7. Turn videos into design rules

```text
I attached videos from designers I like. Go through them closely: the spacing, the type, the colors, the motion, and what they remove.

1. Write me a one-page design philosophy for my app based on them. Give exact rules, like which spacing sizes to use and when something is allowed to move.
2. Wait for me to approve it.
3. Then keep my design the way it is and pitch the changes you would make. For each one: what it is now, what it would be, and why it helps.

I'll pick the ones I like. Don't redesign the whole thing.

Prompt from the Backpack workflow by @Osabtw: osabtw.github.io/backpack-workflow
```

### 8. Pack it for Claude Code

```text
We've done great work. Now pack everything so I can take it to Claude Code and keep building. Sort it into folders:

- app: the latest version of the design
- versions: every older version we still have, and which ones I turned down
- references: every screenshot, video and font I gave you, and what I liked about each
- notes: every change I asked for, in order, and why

Then write a README that says:
1. What to read first
2. What the app is and how I want it to feel, in extreme detail
3. What is real, what is only a picture, and what uses made-up data
4. What I never want changed
5. What is still not done

Leave out resumes, passwords, real names and anything personal. List what you left out.

Prompt from the Backpack workflow by @Osabtw: osabtw.github.io/backpack-workflow
```

**Step 2 of Backpack, by @Osabtw.** I picked this look myself, note by note. More of my work is here. [Instagram](https://www.instagram.com/osabtw/) · [TikTok](https://www.tiktok.com/@osabtw) · [YouTube](https://www.youtube.com/@osabtw)

## Step 3: Give Claude Code context and tools

<img src="images/logo-claude.png" width="28" alt="Claude"> <img src="images/logo-github.png" width="28" alt="GitHub"> **Claude Code with Opus 5.6, plus GitHub repos**

If you only say "build this", you get slop. I gave it the plan, the design folder, my references, and GitHub repos to learn from.

Make it explain the project back to you before it writes anything. If it got something wrong, that is the cheapest time to fix it.

- [iayushch/liquid-glass-dashboard-react](https://github.com/iayushch/liquid-glass-dashboard-react): The glass look. It has no license, so learn from it and don't copy the code.
- [mattpocock/skills](https://github.com/mattpocock/skills): Ideas for planning before building.
- [cursor/plugins, the pstack folder](https://github.com/cursor/plugins/tree/main/pstack): Ideas for checking the work against the design.

Claude Code only read these. Nothing from them was installed.

<img src="images/rules.jpg" width="620" alt="The look rules Claude Code reads before it changes a screen">

*The look rules Claude Code reads before it changes a screen.*

<img src="images/gloss.jpg" width="620" alt="Part of my real glossary: my words on the left, the real word next to it">

*Part of my real glossary: my words on the left, the real word next to it.*

**What I actually said**

> "understand everything that we did do: from the chats and the references I included to the way my UI works and the way I want my UI to feel." (Dec 24)
>
> "whatever code we write, I want us to be checked." (Dec 24)
>
> "one thing that I do miss is that my sidebar is completely changed from the original version." (Dec 24)

### 9. Read everything first

```text
Take a look at this folder: [path to your design folder]
The plan is here: [path to your plan]

This is a continuation of the app I'm building. Do a deep analysis of everything in there, from top to bottom: the chats, the references and the progress. Start with the README.

The design is newer than the plan, so where they don't agree, the design wins.

Don't write any code yet. Tell me, in plain words:
1. What the app is and how I want it to feel
2. What already works, and what is only a picture
3. What has to happen behind the scenes for each screen to work for real
4. What is missing, and what you need from me
5. The order you would build it in, and why

Ask me about anything you are not sure of. Don't guess.

Prompt from the Backpack workflow by @Osabtw: osabtw.github.io/backpack-workflow
```

### 10. Learn from GitHub repos

```text
Before we build, learn from these repos. Read them only. Don't install or run anything.

- https://github.com/iayushch/liquid-glass-dashboard-react (the glass look)
- https://github.com/mattpocock/skills (how to plan and work in small steps)
- https://github.com/cursor/plugins/tree/main/pstack (how to check your own work)
- [any repo you found]

For each one, tell me:
1. What it does, in one plain sentence
2. The one or two ideas worth using in my app
3. The license, and whether I'm allowed to use the code. If there is no license, take the idea only and write our own.
4. Anything that looks unsafe

Then turn the best ideas into short rules for this project and save them where you will read them every time.

Prompt from the Backpack workflow by @Osabtw: osabtw.github.io/backpack-workflow
```

### 11. Build version 1

```text
My yes is for version 1 only. Build it in this order:
1. The home screen and the menu, matching the design
2. Saving my information, so it is still there when I close the app
3. The calendar
4. To-dos
5. Everything else, one part at a time

Rules:
- The design is approved. Match it. Don't redesign the menu or move things around.
- Use made-up data until I say to connect something real.
- Never put my emails, contacts or passwords in the code.
- Make a save point after each part that works, so we can go back.
- Ask me before anything that costs money, sends something, or deletes something.

After each part, open the app yourself on a phone size and a computer size. Click every button, put it next to the design, and fix what doesn't match. Then show me.

Prompt from the Backpack workflow by @Osabtw: osabtw.github.io/backpack-workflow
```

### 12. Add one thing you found

```text
I saw someone with a dashboard I really like: [link or screenshot]

I like the glass look. I don't want you to change my whole app. Keep my layout, my colors and my menu.

1. Tell me what makes it look like that.
2. Try it on one box first, and show me before and after.
3. If I like it, use it everywhere it makes sense.
4. In Settings, let me turn it on or off and choose how strong it is.

Make sure I can still read everything, and that it stays smooth on my phone.

Prompt from the Backpack workflow by @Osabtw: osabtw.github.io/backpack-workflow
```

### 13. Teach it your words

```text
I don't know the technical words for things. I'll say "I want this bar to glow when I move it."

Keep a small glossary in this project. When I describe something, write down:
- what I said
- the real word for it
- where it is in my app

Use my words when you talk to me, and the real word in your work. If what I said could mean two things, show me both and ask which one.

Prompt from the Backpack workflow by @Osabtw: osabtw.github.io/backpack-workflow
```

**Step 3 of Backpack, by @Osabtw.** Building something with this? Tag me so I can see it. [Instagram](https://www.instagram.com/osabtw/) · [TikTok](https://www.tiktok.com/@osabtw) · [YouTube](https://www.youtube.com/@osabtw)

## Step 4: When it breaks, explain it

<img src="images/logo-claude.png" width="28" alt="Claude"> **Claude Code, with Opus 5.6**

On Christmas Day my photos stopped showing when I left the app and came back. I didn't know why, so I said what I tapped and what I saw.

It found the reason: the photos were only saved on each device, not in a database. Now they save to one, and they show up on my phone and my computer.

You don't need the right word. I said the app looked like "15 FPS" and told it that might be the wrong term. It still knew what I meant.

<img src="images/app-todos.jpg" width="380" alt="To-dos with a day, a priority and details"> <img src="images/app-theme.jpg" width="380" alt="Themes, because I asked to change the look myself">

*To-dos with a day, a priority and details. Themes, because I asked to change the look myself.*

**What I actually said**

> "I'm clicking on moments, take me there. And the picture shows I've uploaded something, but I can't even view that." (Dec 25)
>
> "it looks like it's moving at like 15 FPS. Like, why is it not smooth?" (Dec 25)
>
> "Make sure when I tap something, it goes immediately." (Dec 25)
>
> "I'm gonna record it and you can analyze the footage." (Dec 26)

### 14. Tell it what broke

```text
Something broke.

What I did: I opened the app on my phone, went to Moments and added a picture. Then I closed the app and came back.
What I expected: my picture is still there, on my phone and on my computer.
What I saw: it says I uploaded something, but I can't view it.
Where: my phone. It worked before I closed the app.
[add a screenshot or a screen recording]

1. Make it happen again yourself before you change anything.
2. Find the real reason and explain it to me in plain words.
3. Check that my pictures are saved in a database, not only on one phone. If they aren't, set that up.
4. Fix it. Then do my exact steps again and show me it works.
5. Check that nothing else changed, and add a test so it can't break again without us knowing.

Prompt from the Backpack workflow by @Osabtw: osabtw.github.io/backpack-workflow
```

### 15. Send small fixes in one list

```text
Everything looks good. Here are my notes, with a screenshot for each one:

1. Money: when I tap Recurring, the page jumps back to the top. Keep me where I was.
2. Menu: if I tap while the page is still scrolling, it only stops the scroll. One tap should always switch pages.
3. Home: the button at the bottom is too close to the box above it. Add space.
4. To-dos: let me pick high, medium, low or no priority, and add details.

Do them one at a time. For each one, tell me what caused it and show me before and after. If two of them have the same cause, fix the cause. Don't touch anything that is not on this list.

Prompt from the Backpack workflow by @Osabtw: osabtw.github.io/backpack-workflow
```

### 16. Make it feel smooth

```text
I opened the app and the motion doesn't look smooth. It looks like 15 FPS, and I want 60. That might be the wrong term, but hopefully you get what I mean.

[add a screen recording]

1. Go through my recording and tell me the exact moment it gets slow.
2. Measure it. Don't guess.
3. Find what is making it slow, and fix that before you remove any of the design.
4. Measure it again and give me the before and after numbers.
5. Test it on a phone size while scrolling, switching pages and opening a box.

Prompt from the Backpack workflow by @Osabtw: osabtw.github.io/backpack-workflow
```

**Step 4 of Backpack, by @Osabtw.** Fixed yours? Show me what you made. [Instagram](https://www.instagram.com/osabtw/) · [TikTok](https://www.tiktok.com/@osabtw) · [YouTube](https://www.youtube.com/@osabtw)

## Keep it safe

- **Use made-up data first.** Connect your real calendar or email only after the app works.
- **Never paste passwords or bank logins into a chat.** My Money page still runs on made-up numbers.
- **Ask for save points.** If a change ruins something, you can go back.
- **Send a screenshot with every note.** "This box, move it up" is enough when it can see the box.

## This one is mine

Every ridge in this fingerprint is my name. The dates, quotes and pictures are from my own project, and GitHub keeps a dated record of every change I make to this guide.

- **Use the prompts.** Copy them, change them and build your own app. That is what they are for.
- **Share the link.** Send people here and tag @Osabtw.
- **Don't repost it as yours.** That means this guide, its pictures, the Backpack name, the lamp logo and the fingerprint.

The full rules are in [LICENSE.md](LICENSE.md).

## My timeline

| When | What happened |
|---|---|
| Dec 21 | First message in Claude Code. Just the idea. |
| Dec 23 | Plan finished with Opus 5.6, then over to Codex for the design. |
| Dec 24, 10:06 PM | Gave the design folder to Claude Code. |
| Dec 24, 11:05 PM | First working version. |
| Dec 25 | Photos broke. We fixed them the same day. |

You don't need to know how to code. You need to know how to explain your idea. If you build something, show me: [@osabtw](https://www.instagram.com/osabtw/)
