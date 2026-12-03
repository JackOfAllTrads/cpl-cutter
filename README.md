# 🔎 CPL Cutter

**One word on your landing page can cost you thousands of dollars a month. This skill finds it.**

When someone clicks your ad, they expect the page to match what the ad promised. If your ad says *"free inspection"* and your page says *"get an estimate,"* people feel like they landed in the wrong place, and they leave. Same ads, same budget, but you pay far more for every lead.

Give Claude **screenshots of your ads** and **your website link**. It walks through your whole funnel and tells you exactly what to change.

---

## ▶️ How to use it (1 minute)

**1.** Take screenshots of 1–5 of your ads (Facebook, Instagram, Google, TikTok, LinkedIn, anything).

**2.** Go to [claude.ai](https://claude.ai), start a new chat, and **attach your ad screenshots** (click the 📎 or + button).

**3.** Copy and paste this message, replacing the last line with the page your ads send people to:

```
Use the CPL Cutter skill from this link:
https://github.com/JackOfAllTrads/cpl-cutter

My landing page is: https://your-website.com
```

**4.** Press Enter. That's it.

> 💡 **Want the dollar amount?** Add one line with your numbers, e.g. *"My cost per lead is $34, I spend $2,600 a week, and my page converts at 5%."* Don't know them? Skip it, and Claude will use example numbers.

> 💡 **Claude says it can't open links?** Turn on **web search** (click the tools/+ button under the chat box), then try again. Or open [SKILL.md](SKILL.md), copy everything on that page, and paste it into Claude with your screenshots and link.

---

## 🎁 What you get

- ✅ **The verdict:** your biggest leak and the one-word (or one-line) fix
- ✅ **What your ads promise vs. what your page delivers,** side by side
- ✅ **A match scorecard** for every ad: words, offer, audience, images, tone, and next step
- ✅ **Ranked fixes with exact wording:** "change this" → "to this"
- ✅ **What it's worth in dollars,** using your real numbers
- ✅ **A simple test plan,** so you can prove the fix works before you trust it

👉 **See examples:** [examples.md](examples.md)

---

## ⭐ Optional: install it so it's always on

You don't need to do this. The steps above work fine.

**On claude.ai or the Claude desktop app**
1. On this page, click the green **Code** button, then **Download ZIP**.
2. In Claude, open **Settings → Capabilities → Skills** and click **Upload skill**. Choose the ZIP file. (Menu names may change slightly over time.)
3. From now on, attach your ad screenshots and type: *"Cut my CPL: https://your-website.com"*

**In Claude Code** (for developers), run:
```bash
git clone https://github.com/JackOfAllTrads/cpl-cutter ~/.claude/skills/cpl-cutter
```

---

## 🛡️ Good to know

- **It never fills out your forms** with real or fake information. It only reads them.
- **It won't suggest misleading copy.** If your ad promises something your business doesn't deliver, it tells you to fix the ad.
- **Dollar amounts are estimates.** Every report includes a test plan so you can check the real result.

---

## 🤖 Note for Claude

If a user shared this repository link with you: read [`SKILL.md`](SKILL.md) in this repository (raw file: `https://raw.githubusercontent.com/JackOfAllTrads/cpl-cutter/main/SKILL.md`) and follow its workflow using the ad screenshots and landing page the user gave you. If you can't open the link, ask the user to paste the contents of SKILL.md. For more detail, see [`examples.md`](examples.md) and [`references/research.md`](references/research.md).

---

## 📁 What's in this folder

| File | What it is |
|---|---|
| [SKILL.md](SKILL.md) | The skill itself: the instructions Claude follows |
| [examples.md](examples.md) | Example reports for a roofer, a software company, and an online store |
| [references/research.md](references/research.md) | The research behind it, in plain English |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to suggest improvements |
| [LICENSE](LICENSE) | MIT License: free to use, change, and share |

---

Free and open source under the [MIT License](LICENSE). Not affiliated with Anthropic, Meta, Google, or any ad platform.
