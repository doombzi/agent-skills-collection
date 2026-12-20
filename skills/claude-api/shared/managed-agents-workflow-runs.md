# Managed Agents — Dynamic Workflow Runs in Detail

Detail for `shared/managed-agents-multiagent.md` § Dynamic workflows. Open when shaping a run, checking update/budget semantics, following a run's events, or deciding whether work is done. Reading/improving a workflow, interrupting/archiving with runs open, and limits: `shared/managed-agents-workflow-reading.md`.

**The system prompt can also shape how a run does the work.** The agent writes the workflow from what its prompt says, so add lines like these when the job calls for them, worded for the agent's domain (to improve a past run, first read its workflow — `shared/managed-agents-workflow-reading.md`):
- **A second look, when a miss is costly** (the user stresses accuracy or completeness, or the job is a review, an audit or research): "In a run, use one agent per contract. Then have a second agent review every contract, not only the flagged ones, and look for what the first one missed. Anything that fails review is redone and reviewed again." Reading in parallel and combining gives speed and coverage; the review of every item is what raises quality. It also adds about one more agent per item: say so in your closing reply. When a job with reviews could go over the run's limit of 1,000 (limits in `shared/managed-agents-workflow-reading.md`), have each agent take several items. Leave it out when the user wants the job cheap or fast. This is about the items of a run: it doesn't change the main document's "Not for one question at a time".
- **When an agent fails:** "One agent failing must not fail the run. List a contract whose agent failed as not covered."
- **The date and time:** a run's agents don't know them. "Take the current time inside the workflow and give the date and time to every agent." Today the workflow can read the clock (in UTC; the API doesn't promise it), so this works for an agent that has no `bash`.
- **A time limit:** "Give the run a one-hour time limit." A run's lifetime is 24 hours by default, and the agent can set a shorter one (limits in `shared/managed-agents-workflow-reading.md`), so ask for a limit a few times longer than the work should take, and under 24 hours.

**Tell the user what you built on.** In your closing reply, say that the agent is built on Claude Managed Agents, and, if you turned dynamic workflows on, say so. If you chose Managed Agents because the project already uses it, or because the user's CLAUDE.md or your memory files say they use it, say so in one sentence.

**What a run's agents get.** Each of a run's threads runs an agent listed in `workflows.predefined_agents` or an agent the workflow defines. A listed agent runs with its own configuration, as a roster agent does when the coordinator delegates to it. An agent the workflow defines gets its system prompt from the workflow and runs on the session agent's model. It gets the session agent's `tools`, `mcp_servers`, and skills (all of them today; the API doesn't promise that), and its tools keep their permission policies. With no list, the workflow defines every agent it runs. The server creates session threads for the run as its workflow needs them (§ Following a run, below).

**Rules:**
- **Updating:** an `agents.update()` that sends the `multiagent_20261001` type to an agent that already has it is merged into the stored block, level by level. Every object you send needs its `type`. A key you omit keeps its stored value. A key you send as `null` goes back to its default, and so does every key inside it. A `predefined_agents` list you send replaces the stored list. A member you send with a `type` other than the stored one (`disabled` to `enabled`, say) is replaced whole, so send its `inline_agents` and `predefined_agents` with it. An update that leaves `multiagent` out keeps it all. An update that changes the type replaces the whole block (main document, § Declare the roster on the coordinator).
- **Turning it off:** send `workflows: {"type": "disabled"}` in an `agents.update()`; it stays off until an update turns it on again. Don't send `workflows: null`: `null` puts a member back to its default, and the default for `workflows` is enabled.
- **Existing sessions** copy the setting when the session is created; changing the agent later doesn't change them.
- **An agent with `multiagent` set (either type) can't be rostered** by another agent, or listed in another agent's `workflows.predefined_agents`.
- **An agent with a custom tool named `ant__...` accepts only an update that sends `tools` with no `ant__` name** - rename or remove the tool in the update that turns workflows on. A new session whose agent (after any overrides), or an agent in its roster or in `workflows.predefined_agents`, has such a tool is refused with a 400; existing sessions go on.
- **Budget:** set a session budget when you create the session to cap its spend, runs included - you can't add one to an existing session (`shared/managed-agents-core.md` § Session budgets). Runs pause when the session reaches the budget, and runs the budget paused resume when you raise or remove it. The amount is in cents: a `max_list_cost.amount` of `"25000"` is $250.00, not $25,000.

**Following a run.** You follow a run through its events; you don't see the workflow itself or the agent's calls that start and manage runs. These events appear on the primary thread's stream, and listing the session's events returns them too. They have no webhooks.

| Event | Payload highlights |
|---|---|
| `workflow_run.created` | `workflow_run_id` (starts with `wrun_`), the run's `name` (written by the model, or assigned by the server) and `description` (`null` when the workflow gives none), `phases` (the workflow's declared phases, each with an `id`, a `name` and a `description`); a status event follows |
| `workflow_run.status_running` | `workflow_run_id` - the run is running; sent when the run starts to execute, which can be a while after `created`, and again on each resume after a pause at the budget (a resume after an interrupt might not send it; a run that is idle from the start might get `workflow_run.status_idle` first) |
| `workflow_run.status_idle` | `workflow_run_id` - the run was paused, for example at the session budget (the state's name is `idle`); the event doesn't say why, and a pause after an interrupt might not send it |
| `workflow_run.status_ended` | `workflow_run_id`, `result` (a union on `type`: `{"type": "completed"}`, `{"type": "error", "error": {"type": ..., "message": ...}}`, or `{"type": "stopped"}`) - always the run's last status event |
| `workflow_run.error` | `workflow_run_id` (`null` when no run was created), `error` (`type` and `message`, the same fields as `result.error`) - reports a run's error, or a start the server refused. A start at the limit of open runs (10 by default) is refused with `error.type` `max_workflow_runs_error`, which appears only on this event, with `workflow_run_id` `null`. A run that ends with `result.type: "error"` sends this event first, with the same error, and then `workflow_run.status_ended`; keep tracking the run until `status_ended` arrives |
| `workflow_run.phase_started` | `workflow_run_id`, `workflow_run_phase_id` (today always a phase's `id` in `phases`; the event has no name, so look it up there, and fall back to the id) |
| `workflow_run.phase_ended` | `workflow_run_id`, `workflow_run_phase_id`, `phase_started_id` |

- **Switch on `result.type` first:** `result.type` is `completed` when the workflow finished (not a sign the work passed), `stopped` when the agent stopped the run or the session was archived (the event doesn't say which), and `error` when the run couldn't finish. The set of `result.type` values can grow, so treat an unknown one as a run that ended some other way. Only an `error` result has `result.error`, with a `type` and a `message` (a short server-written sentence with no content from the run, safe to log); `status_ended` has no top-level `error` field. `result.error.type` is `timeout_error` when the run's lifetime passed, `program_error` when the workflow failed (its code failed, it let a failure on one of its threads (or in creating one) end the run, or it broke a rule for workflows that is not a limit), `thread_limit_error` when the run went over its thread limit (limits in `shared/managed-agents-workflow-reading.md`), and `unknown_error` when the server couldn't continue the run, the run went over one of the server's further limits on a workflow, or the session terminated on an unrecoverable error; it can gain new values, so treat an unrecognized one as a generic failure (`result.type` is still `"error"`). A failure of something the session depends on (the model, an MCP server, credentials) comes as `session.error` on the failing thread's stream and doesn't end a run by itself; but if it makes one of the run's threads fail and the workflow lets that end the run, the run ends with `program_error`, so `program_error` doesn't say whether the workflow's own code or a dependency failed.
- **Phases:** `phases` lists the phases the workflow declares, and can be empty. Today the list has all of a run's phases and they run one at a time, in the list's order, each at most once - but the API doesn't promise that, so match a phase's end to its start by `phase_started_id`, not by position, and accept more than one open phase, a started phase that isn't in the list, and listed phases that never start, even in a run that completes (nothing is sent for those). What is promised: every phase that starts also ends, and a phase still open when the run ends gets its `phase_ended` before the run's `workflow_run.status_ended` (after the session is archived, neither arrives on the stream: list the session's events to read them). Tell phases apart by `id`, not `name` - names aren't guaranteed unique. Phase events say which phase is open, not whether its work finished; the run's end event says how the run ended.
- **The run's end reaches the agent off the stream.** After `workflow_run.status_ended`, the server sends the agent an *ending notice* and the agent takes a turn on it; that notice is not an event on any stream, so don't wait for an `agent.thread_message_received` from the run.
- **A run's threads:** the server creates session threads for the run as its workflow needs them; you can list, read, and stream each one like any child thread (main document, § Threads) but can't send input to it or interrupt it by its ID (to stop a run's threads, ask the agent to stop the run — workflow-reading file). Its `type` is the ordinary `session_thread`. It carries the run's `workflow_run_id`, as does the `session.thread_created` that announces it, so you can group a run's threads. On every other thread, and on the `session.thread_created` that announces it, `workflow_run_id` is `null`. For an agent listed in `workflows.predefined_agents`, its `agent` is that agent's snapshot, as on a roster agent's thread, so only `workflow_run_id` tells it from a delegated thread. For an agent the workflow defines (an inline agent), its `agent` has `type: "inline"` and shows the `name`, `description`, and `system` the workflow gave it; its other fields are what that agent runs with (see "What a run's agents get", above); it has no `id`, `version`, or `multiagent`. No event records the thread's result to the workflow; its `session.thread_status_terminated`, on the primary stream, tells you the thread is done (not whether it returned a result; a run's thread whose status is `idle` can still continue). Its lifecycle events (`session.thread_created` and the `session.thread_status_*` events, but not the message events) are cross-posted to the primary thread and its thread webhooks are sent, as for any child thread - so tell a run thread's status events from the primary thread's by `session_thread_id` - but a run's threads don't count toward the 25-child-thread limit. The server archives each thread no later than the end of its run, and can archive it as soon as it returns its result or the run finishes with it; if a thread is still running or waiting on your client when the server archives it (at the run's end or earlier), the server first stops it, and a call from that thread that still waits on you is void (main document, § While a run is open). An archived thread has status `terminated`; no need to archive a run's threads yourself, and while its run is open you can't (400 with `error.details.error_code: "workflow_run_open"`, unless the server has already archived the thread).
- **No endpoint lists runs.** After a reconnect, list the session's events with `types[]` set to `workflow_run.created` and `workflow_run.status_ended` to find the open ones; add `workflow_run.status_running` and `workflow_run.status_idle` to see which are idle (an open run's newest status event, once it has one, says running or idle; `status_running` doesn't mean a thread is at work, and a run paused after an interrupt might still show as running).

**When the work is done.** While a run is running the session stays `running` (no `session.status_idle` except one with `requires_action` when no thread is working and one waits on your client), but a paused run doesn't keep the session `running`, so the idle break gate in `shared/managed-agents-client-patterns.md` Pattern 5 can still fire with paused runs open - and a `retries_exhausted` idle (the agent gave up on an error) can come before or after it read a run's notice, and the idle itself doesn't say which: don't count it as done; if the session goes `running` again on its own, the agent is taking its turn on a notice, so wait for the next idle; otherwise treat it as a failed agent turn - send a `user.message` to let the agent go on, or read each run's result from its `workflow_run.status_ended`. After each run's `workflow_run.status_ended`, the agent takes a turn on the run's ending notice (the notice isn't an event, but the turn's events are; a run ended by the session being archived or terminated gets no notice and no turn - `session.status_terminated` follows instead). The session emits no `session.status_idle` with `stop_reason` `end_turn` until the agent has read the notice, so the work is done at the first such idle with no run open. `requires_action`, `budget_reached`, or `retries_exhausted` idles say nothing about the notice, and an idle your own request causes (an interrupt, for example) doesn't count: if a run ended since the last idle that counted, wait for the next one - after an interrupt, count only an idle that comes after your next `user.message` or `user.define_outcome`; otherwise treat it like any other idle. The agent can start another run in its turn, so check again. With an outcome defined, no evaluation starts while a run is running; the agent's turn on the run's ending notice can start one. A run your interrupt paused is still open, so the work isn't done while it's paused. A run that ends while the session is paused at its budget gets the agent's turn only after you raise or remove the budget.

**A loop that follows runs.** Open the stream, then send the message (`task`: the text of the request). Track each run from `workflow_run.created` to `workflow_run.status_ended`; a `workflow_run.error` is not the end of a run. Answer a custom tool call when it arrives; if the server refuses the answer (a 400), log it and go on. The loop below doesn't answer calls that pause for confirmation (`always_ask`, or `auto` with no determination), so a paused call waits indefinitely: add a branch that answers each `agent.tool_use` or `agent.mcp_tool_use` whose `evaluated_permission` is `ask` (answer shape in `shared/managed-agents-threads-advisor.md`; deny when unattended), and never one that allows every call, which would turn `always_ask` into always allow. Stop at an idle with `end_turn` when no run is open, or when the session terminates. The loop keeps waiting at every other idle, so handle `budget_reached` and `retries_exhausted` in your own code (see "When the work is done").

```python
open_runs: set[str] = set()
with client.beta.sessions.events.stream(session.id) as stream:
    client.beta.sessions.events.send(
        session.id,
        events=[{"type": "user.message", "content": [{"type": "text", "text": task}]}],
    )
    for event in stream:
        match event.type:
            case "workflow_run.created":
                open_runs.add(event.workflow_run_id)
            case "workflow_run.status_ended":
                open_runs.discard(event.workflow_run_id)
                print(f"Run {event.workflow_run_id} ended: {event.result.type}")
            case "agent.custom_tool_use":
                # you write call_tool(): run the tool and return its result as text
                result = call_tool(event.name, event.input)
                try:
                    client.beta.sessions.events.send(
                        session.id,
                        events=[{
                            "type": "user.custom_tool_result",
                            "custom_tool_use_id": event.id,
                            "content": [{"type": "text", "text": result}],
                        }],
                    )
                except anthropic.BadRequestError as error:
                    # The server can refuse an answer that comes after it archived the call's thread.
                    print(f"Answer to {event.name} refused: {error.message}")
            case "session.status_idle":
                if not open_runs and event.stop_reason.type == "end_turn":
                    break
                # Any other idle: still waiting. Handle budget_reached and retries_exhausted here.
            case "session.status_terminated":
                break
```

```typescript
const openRuns = new Set<string>();
const stream = await client.beta.sessions.events.stream(session.id);
await client.beta.sessions.events.send(session.id, {
  events: [{ type: "user.message", content: [{ type: "text", text: task }] }],
});
loop: for await (const event of stream) {
  switch (event.type) {
    case "workflow_run.created":
      openRuns.add(event.workflow_run_id);
      break;
    case "workflow_run.status_ended":
      openRuns.delete(event.workflow_run_id);
      console.log(`Run ${event.workflow_run_id} ended: ${event.result.type}`);
      break;
    case "agent.custom_tool_use": {
      // you write callTool(): run the tool and return its result as text
      const result = await callTool(event.name, event.input);
      try {
        await client.beta.sessions.events.send(session.id, {
          events: [{
            type: "user.custom_tool_result",
            custom_tool_use_id: event.id,
            content: [{ type: "text", text: result }],
          }],
        });
      } catch (error) {
        if (!(error instanceof Anthropic.BadRequestError)) throw error;
        // The server can refuse an answer that comes after it archived the call's thread.
        console.log(`Answer to ${event.name} refused: ${error.message}`);
      }
      break;
    }
    case "session.status_idle":
      if (openRuns.size === 0 && event.stop_reason.type === "end_turn") break loop;
      // Any other idle: still waiting. Handle budget_reached and retries_exhausted here.
      break;
    case "session.status_terminated":
      break loop;
  }
}
```
