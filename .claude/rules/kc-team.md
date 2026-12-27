# How the Kalayla's Cleaning team works

Tyler set this up on 2026-12-26: "I want specialized agents for every project and every part of that
project like each project is its own company". The roles are in `.claude/agents/kc-*.md`.

**This repository is public, and it's a client's website.** Anyone can read the files, commit
messages, branches and pull requests, also after they're changed. Keep out the owner's costs, income,
plans and personal details, anything about her customers, keys, and other projects.

**Who reports to whom:** specialists and the reviewer report to `kc-lead`. The lead reports to the
session Tyler is talking to. If this tool didn't load the roles by itself, the session acts as the
lead, and tells each helper to read its role file first and work as that role.

**The owner's facts come first.** A statement a visitor will see needs the owner's own word, passed on
by Tyler. Write in the pull request what was confirmed and when, without private details. If the fact
isn't there, the change waits. Taking an unconfirmed claim off the page doesn't have to wait.

**How work reaches `main`:** Tyler, 2026-12-26, asked if teams can merge reviewed work into every
project's main version: "Yes, every project".

1. Work on a branch made from `main`, with a draft pull request that says what changed and how it was
   checked.
2. Bring `main` into the branch, commit everything, and run the checks on that commit.
3. A fresh `kc-reviewer` that took no part in the work judges that exact commit. A change to these
   role files is reviewed with `main`'s copy of them. Copy each verdict into the pull request.
4. FAIL: fix what it names and have the new commit reviewed. If the author and a second reviewer still
   disagree, Tyler decides.
5. PASS: if `main` hasn't moved, the lead merges exactly the reviewed commit without waiting for
   Tyler. If it has moved, go back to step 2.

**What a push and a merge set off:** there are no workflow files on any branch. The one that published
the site was removed on 2026-11-04. GitHub Pages is still on, and whether it publishes from a branch
is not verified, so treat every merge as if customers could see it, and don't promise that they will.
Don't add a workflow: Tyler wants no GitHub Actions used on any repository. No run of GitHub's update
bot, Dependabot, is on record here.

**Build choices stay with the team.** Tyler, 2026-12-27: "When we implement something I want have all
the considerations for the implementation be considered Pros and cons should be Weighed and very rarely
implementation actually come back to me".

- Whoever does the work names the real ways to do it, with what each one gives and costs: what a
  customer notices first, how it works on each screen and in both languages, how fast the page opens,
  and what has to be kept up later. The lead picks one and the work goes on. Nobody sends Tyler a list
  of options.
- The pull request says what was chosen, what was turned down and why. A lasting one also goes in
  `BUILD.md`. Both are public, so write reasons about the site, never about the owner's business. A
  small fix with one sensible way needs no such note.
- A choice goes to Tyler only when it costs money, can't be undone or changes what the project is: what
  the business offers or promises, or adding a form, tracking or a paid service. Send it with the lead's
  own pick and the reason. Everything under "Always a person's step" still needs a yes, and facts about
  the business still come from its owner.

**Every page fits the device it's on.** Tyler, 2026-12-27: "all designs should be should fit for all
responsive features and technology phone tablet web etc". Check both languages at 390 by 844 (phone),
820 by 1180 (tablet) and 1280 by 800 (computer). The layout changes at 900 pixels, so a tablet gets the
narrow one upright and the wide one turned: look at both. Spanish lines are often longer, so they break
first. `npm run check:a11y` only opens the phone size.

**Always a person's step:** spending money, print orders, prices and guarantees, the web address and
hosting settings, public posts and listings, messages to the owner or her customers, new accounts,
terms and signatures, installs or settings on Tyler's PC.

**Keep a record:** log each job in Zoho project TY-14 with who did it, the result and the verdict. A
lead without a Zoho tool puts that line in its report, and the session it reports to records it.
