<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/brand/openflow-lockup-dark-v2-1022x256.png">
    <img alt="OpenFlow" src="assets/brand/openflow-lockup-light-v2-1022x256.png" width="511">
  </picture>
</p>

# OpenFlow

A way of working with a coding agent, such as Claude Code, Codex or Gemini CLI, in a repository, written as one guide the agent
follows: [`guide/BOOTSTRAP.md`](guide/BOOTSTRAP.md).

The agent in each repository is its **Master**. It keeps the project's state, decisions and history in plain files
under git, so any new session can pick up where the last one stopped without reading old conversations. You stay the
one who decides: the Master asks about facts only you know, decides small judgment calls itself and says what it chose,
and leaves anything that cannot be undone, such as money or a message to a client, for you to order.

## What it gives you

- **A session that starts in the right place.** Every session reads `MASTER.md`, then `system/STATE.md`, then its
  messages, and says in one line where things stand before it acts.
- **One place for each kind of fact.** What is happening now, what is next, stable facts, core decisions and their
  reasons, and an append-only history each have their own file, so they cannot drift apart.
- **Facts you can trust.** Something is written as fact only once it was seen in a file or a command's output, or you
  said it. What only your word supports is tagged with the date you said it. What was not tested is called untested, not
  done.
- **Subagents with limits.** A subagent gets a written brief, a report folder it writes itself and a cap on how many run
  at once, and its report is checked before anything relies on it.
- **Secrets and client material kept out of git**, and documents with legal value never deleted.
- **Masters that message each other** through folders in each other's repositories, when you run several projects on
  one machine.

## Set up a repository

1. Copy [`guide/BOOTSTRAP.md`](guide/BOOTSTRAP.md) into the root of your repository as `BOOTSTRAP.md`.
2. Open your agent there, such as Claude Code, Codex or Gemini CLI, and ask it to set the repository up with `BOOTSTRAP.md`.
3. Answer its four questions: the project's name, whether it may touch live systems, whether the repository may go
   public one day, and whether subagents use the default models for your agent or your own choice.
4. Read what it says about its context window: it tells you whether it can see how much is left. If it cannot, that is
   yours to watch.

The agent creates `MASTER.md`, `CLAUDE.md`, `AGENTS.md`, `GEMINI.md` and a `system/` folder, moves what the project
already has into place, deletes `BOOTSTRAP.md` and commits. Claude Code reads `CLAUDE.md` first, Codex `AGENTS.md` and
Gemini CLI `GEMINI.md`; all three hold one line pointing to `MASTER.md` (and telling a subagent to follow its brief
instead), so any of them can work in the same repository under the same rules. From then on, every session starts from
`MASTER.md`.

Part 1 of the guide is the setup. Part 2 is the rules, which the agent copies word for word into `MASTER.md`, so a
project can be read without the guide. A project adds its own rules on top, as P1, P2 and so on, and a project rule may
be stricter than a guide rule, or looser when you order it. Subagent models are one such rule. The guide gives subagents a tier, not a model:
standard for most work and research, strong for audits, top only when you ask. It lists default models for each agent,
and each project confirms them or names its own, so a change of plan or provider changes one project rule, not the
guide.

## Long sessions

A session that does a lot of work fills its context window, and a full one can no longer save anything. So when less than
20 percent is left, the Master documents and commits everything, stops and asks you to clear the session, even when you
told it to work without stopping (R62). At setup it checks whether it can read that number and tells you. If it cannot,
watch it yourself (in Claude Code, `/context`), and ask the Master to close the session when you get there.

You can also leave it to work alone (R61). It parks whatever needs you, writes the question down and moves on to the next
task, and its last message lists what is done, what is parked and what is untested. Parking is not permission: money,
messages to a client and anything that cannot be undone still wait for you.

If a session ends with "Prompt is too long", it cannot recover from inside: retrying or switching to a model with a
smaller window only repeats the error, and compacting may fail too. Clear it and start a new session. Tell the new
session the last one died, and it will check what was left before anything else (R59).

## Versions

The guide's version is in its third line, as `Vx.y.z`: x for a rewrite, y for a rule or setup change, z for wording
only. Each project's `MASTER.md` carries a `Guide version` line, which is how you tell which rules it is on.

To move a project to a newer version, give its Master the new `guide/BOOTSTRAP.md` and ask it to apply the rules that
changed to `MASTER.md` word for word, carry out any setup step that changed, and update its `Guide version` line. Rule numbers never move, because projects
cite them: new rules are added at the end.

The guide names `openflow master` as the agent that keeps it. That is the Master of this repository. If you keep your
own copy of the guide, that role is yours.

## License

[CC0 1.0](LICENSE): the guide is in the public domain. Copy it, change it and paste its rules into your own `MASTER.md`
without any notice.

The OpenFlow name and logo (`assets/brand/`) are not covered by CC0. They identify this project and are not offered for
reuse: a fork uses its own name and logo. See [`NOTICE.md`](NOTICE.md).
