# five-hats

Five product archetypes as agents, plus a dispatcher that tells you which one your product actually needs right now. Subagents for Claude Code, portable skills for Codex CLI, Cursor, Gemini CLI, and any harness on the Agent Skills standard.

Roles are hats, not job titles. Same builder, different definition of done.

## The idea

In [a post on X](https://x.com/bcherny/status/2071379474277613732), Boris Cherny (Anthropic, creator of Claude Code) described five archetypes he sees on the Claude Code team, roles that cut across engineering, design, PM, and data science:

1. **Prototyper**: comes up with brand new ideas; churns out many, most of which don't ship
2. **Builder**: quickly turns a prototype into production-grade product and infra
3. **Sweeper**: cleans up the UI, simplifies the code and system, unships, optimizes
4. **Grower**: takes a built product and iterates it toward product-market fit
5. **Maintainer**: owns a mature system to keep it secure, reliable, fast, and efficient

What separates the archetypes is not skill set but *definition of done*. The Prototyper is done at "runnable demo". The Builder is done at "deployable". The Sweeper is done at "net-negative diff". That makes them a natural fit for agents: an agent is exactly as good as the objective function you give it.

This repo turns each archetype into a Claude Code subagent with a distinct definition of done, explicit forbidden moves, and operating principles drawn from named practitioners, plus a `/which-hat` skill that encodes the stage logic of which hat a product needs when.

## Install

**Any harness** (Claude Code, Codex CLI, Cursor, Gemini CLI, and the 30+ tools that support the [Agent Skills open standard](https://agentskills.io)):

```bash
npx skills add rmomberg/five-hats
```

**Claude Code, full subagent form** (recommended if you use Claude Code):

```bash
git clone https://github.com/rmomberg/five-hats.git
cp -r five-hats/.claude/ your-project/.claude/
```

## Two forms: subagents and skills

The hats ship in two forms, and the difference matters:

- **Subagents** (`.claude/agents/`, Claude Code only). Each hat is a worker you delegate to. It runs in its own context, does the work alone, and reports back. This is the richer form and matches the original framing: these are roles that own work.
- **Skills** (`skills/`, every harness). Each hat is a mode your current session wears. Same definition of done, same canon, same forbidden moves, but the agent you are already talking to puts the hat on instead of handing the task off.

If your harness supports both, prefer the subagent form for self-contained tasks and the skill form when the work needs your conversation's context. The skill form follows the Agent Skills open standard; the subagent form is tested in Claude Code.

## The five hats

| Hat | Done means | Canon it follows | Forbidden |
|---|---|---|---|
| `prototyper` | A runnable demo that tests the riskiest assumption | Do things that don't scale (Paul Graham); cupcake scoping (Brandon Schauer) | Refactors, infra, polish |
| `builder` | Deployable: tests, error handling, migrations | Choose boring technology (Dan McKinley); twelve-factor; YAGNI | Scope creep, new frameworks unflagged |
| `sweeper` | A net-negative diff, behavior preserved | Tidy first (Kent Beck); simple vs. easy (Rich Hickey) | Adding anything |
| `grower` | A validation plan you can execute this week | Sean Ellis test via Rahul Vohra's PMF engine; assumption mapping (David J. Bland) | Building features, generic advice |
| `maintainer` | Measurably healthier, numbers before and after | Google SRE: error budgets, toil elimination | Rewrites, unmeasured optimization |

Invoke any hat explicitly:

```
Use the sweeper agent to simplify the payments module.
Use the prototyper agent to spike a CSV-import flow.
```

## The dispatcher: /which-hat

Picking an agent is easy when you know what the task needs. The hard part is misreading the product's stage: reaching for the Builder when the system needs a Sweeper, or prototyping past the point where the product should be learning from users. From the original post:

- Pre-PMF products need Prototyper + Builder + Sweeper
- Products finding PMF need Builder + Sweeper + Grower, and some Maintainer
- Post-PMF products need Sweeper + Grower + Maintainer, and some Builder

`/which-hat` reads your task and your repo, infers the stage (asking at most one question), and recommends a hat with its reasoning. It is advisory only: it never auto-delegates. You stay the orchestrator.

## Why Grower is different

Four hats produce code. Grower cannot: product-market fit lives in user behavior, which no agent can see from a repository. Pretending otherwise produces the vague "make the product better" slop that plagues agent collections.

So Grower's deliverable is a validation plan: it reads your codebase as a list of unstated bets about users, ranks them by what kills the product first, and produces specific interview questions, experiment designs, and instrumentation gaps. Feed it real data (funnel numbers, interview notes) and it re-ranks. It tells you what to learn before you build more.

## Founder mode vs. verbose

Every hat reports in founder mode by default: outcome, verification, decisions needed, risks. A few sentences, then it stops. Add the word "verbose" to your invocation to get the comprehensive report: reasoning, tradeoffs, alternatives.

The constraint applies only to the final report, never to the work. Agents think, explore, and verify at full depth either way; brevity that constrains the work itself is a known way to degrade results, and these prompts guard against it explicitly.

## Example

Illustrative session on a post-launch SaaS app:

```
> /which-hat users sign up but don't come back after day one

Hat: grower
Why: The task is a retention question, not a build request. The repo shows a
mature app (CI, migrations, Stripe integration) with almost no analytics
events past signup, so you currently can't see where day-one users drop.
Stage and task agree: this is finding-PMF territory.
Done looks like: a validation plan you can execute this week.
Invoke: "Use the grower agent to find out why day-one users don't return."

> Use the grower agent to find out why day-one users don't return.

[grower reads the codebase]

Top three bets your code is making:
1. Onboarding assumes users import their data on day one (import wizard is
   the default landing view), but nothing tracks whether imports complete.
   If wrong, users hit an empty dashboard and leave. Ask five recent
   signups: "walk me through your first ten minutes."
2. ...
```

## Sources

- Boris Cherny's five-archetypes post: https://x.com/bcherny/status/2071379474277613732
- Paul Graham, Do Things That Don't Scale: http://paulgraham.com/ds.html
- Dan McKinley, Choose Boring Technology: https://boringtechnology.club
- Kent Beck, Tidy First?: https://www.oreilly.com/library/view/tidy-first/9781098151232/
- Rahul Vohra, How Superhuman Built an Engine to Find Product-Market Fit: https://review.firstround.com/how-superhuman-built-an-engine-to-find-product-market-fit/
- David J. Bland and Alexander Osterwalder, Testing Business Ideas
- Google SRE Book: https://sre.google/sre-book/table-of-contents/
- The Twelve-Factor App: https://12factor.net

## Credits

Concept: Boris Cherny's archetypes post. This repo is one interpretation of it as working agents. Built by [@rmomberg](https://github.com/rmomberg).

## License

MIT
