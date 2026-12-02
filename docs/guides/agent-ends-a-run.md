---
title: Let an agent end a run it can't do
description: Turn on allowAgentAbort so a code pipeline's coding agent ends a run whose work can't be done, and says why, instead of faking the work.
sidebar:
  order: 2
---

# Let an agent end a run it can't do

Ask a coding agent for something that can't be done, such as a change to a library that doesn't exist, two
requirements that contradict each other, or work that needs access it doesn't have, and it may fake the work:
stub it out, hard-code a result, or report success. This guide turns on `allowAgentAbort` for a
[code pipeline](../concepts/code-pipelines.md), so the agent ends the run and tells you why, and shows how to tell
such a run from any other failure.

You need a code pipeline that already runs, such as the one from
[tutorial 22](../tutorials/22-code-pipelines.md).

## 1. Turn it on

In the pipeline's `pipeline-definition.json`, add one line to each agent that writes the code, beside its `name`:

```json
"allowAgentAbort": true,
```

Leave it off the agents that review or summarise the work: their job is to judge or describe it, not to decide it
can't be done. Setting `allowAgentAbort` on the pipeline itself makes it the default for every agent, and an agent's
own `false` still turns it off.

Deploy the project again. Runs started from the new version can be ended by those agents. A run keeps the version it
started with, so runs already going are not affected.

**Done when:** those agents in the pipeline's latest version have `allowAgentAbort` set to `true`.

## 2. What the agents are told

Each agent that may end the run is told, with its own address to post to, that when the whole task is impossible,
contradicts itself, or needs access or information it can't get, it must not fake the work. It ends the run instead,
and writes a reason for the person who reads it: what it found and tried, why the work can't be done, and what would
make it possible. Files are named by their path inside the repository.

It is also told to use this only when the whole task can't be done, never because it is hard or long, and never for
one missing piece it can stand in for, such as a small placeholder for work another step owns. A step that has to
return a structured result still does. When the pipeline also sets `allowHumanInteraction`, a decision the agent
can't make is a question for you, not a reason to end the run. Agents that may not end the run are told nothing
about it.

An agent can end the run only until the run first pushes work. Once a step has pushed, the steps that start after it
aren't told about ending the run, and an agent that tries anyway is refused and told to put the problem in its result
instead: ending the run then would leave the work already on the branch with no result.

## 3. Tell an ended run apart

An ended run finishes `Error`, with `failureReason` `AgentAborted` and the agent's reason in `failureDetails`. By the
time it ends:

- the run had pushed nothing before the agent asked (or the agent would have been refused), and the agent's own step
  pushes nothing;
- no hook has run and nothing has been retried after it;
- any step running beside it in the same phase has been stopped, and a question another step had asked has been
  withdrawn. One of those steps can still finish and push its own work in the moment between the agent asking and
  the run stopping; that work stays on the work branch.

`run()` throws when a run ends `Error`. To read the run instead, pass `throwOnFailure: false` in the run options, after
the start request:

```ts
const run = await mt.pipelines.run("add-feature", { inputs: { request: "Port the app to Fortran 66." }, repos }, { throwOnFailure: false });
if (run.failureReason === "AgentAborted") console.log(`The agent ended the run: ${run.failureDetails}`);
```

In Python, pass `throw_on_failure=False` and read `run.failure_reason` and `run.failure_details`. In C#, set
`ThrowOnFailure = false` in the run options and read `run.FailureReason` and `run.FailureDetails`. Live events and
webhooks carry `failureReason` too, so a listener can route an ended run without fetching it.

Show the reason to whoever asked for the work. Running the same request again gets the same answer: change the
request, or give the agents what they were missing, and start a new run.

## If it didn't work

- **The run never ends this way.** Check that, in the version the run used, the agent doing the work has
  `allowAgentAbort` set to `true` (or the pipeline does, and the agent doesn't turn it off): a run keeps the version
  it started with. An agent ends a run only when the whole task can't be done; a hard task still runs to the end.
- **A run ended that shouldn't have.** Read its `failureDetails`. If the reason is a decision rather than an
  impossibility, set `allowHumanInteraction` as well, so the agent can ask you instead.
- **An agent said in its result that the task can't be done, and the run carried on.** The run had already pushed
  work, so it could no longer be ended. Read that step's result.
