---
contrarian: false
generated_at: '2026-11-29T17:28:48.655170+00:00'
pillar: architecture
sources:
- https://kadhar.dev/blog/multi-agent-systems-from-scratch
- https://github.com/lmnr-ai/flow
- https://github.com/Ido-Levi/Hephaestus
status: pending_review
subtitle: Walk away knowing which multi-agent topologies actually scale, how message
  flows are implemented, and see coordination patterns used in production—backed by
  working Python code.
title: 'Practical Multi-Agent System Patterns: How Real Agents Communicate and Orchestrate
  Tasks'
---

```markdown
# Practical Multi-Agent System Patterns: How Real Agents Communicate and Orchestrate Tasks

## Pure Multi-Agent Topologies Break Under Load

Textbook multi-agent systems describe topologies like broadcast, blackboard, peer-to-peer, and hub-and-spoke. In practice, these fail quickly under real load and coordination demands. Broadcast—every agent talks to every other agent—doesn’t scale beyond a few agents, flooding channels and forcing all agents to process irrelevant messages. Blackboard topologies collapse under heavy contention; you end up with complicated locks or endless retries.

Hub-and-spoke centralizes the bottleneck and provides a prominent single point of failure. Peer-to-peer explodes with races, state drift, and debugging disasters once you move past a handful of agents.

No open-source multi-agent framework runs these models in their pure form. Production deployments always combine patterns: sharded hubs, message buses, selective state sync, and out-of-band failure detection.

Hybrids dominate because every theoretical topology explodes somewhere important in production.

## Production Systems Default to Hub-and-Spoke Plus Workarounds

Examine the guts of [Flow](https://github.com/lmnr-ai/flow) or [Hephaestus](https://github.com/Ido-Levi/Hephaestus). Both claim "flexibility" and "pluggability," but default configs stick to hub-and-spoke for flow orchestration, patched with extra sub-task and messaging hacks.

**Flow** brands itself as a general LLM automation tool, but dispatch, resource management, and most feedback loops go through a central runner and task queue—classic hub-and-spoke.

**Hephaestus** exposes a peer-to-peer veneer, but the Orchestrator owns all real state. Even the chat-style demos always route important output and errors through the Orchestrator—not true peer links.

Both bolt on hybrids: message buses, extra caches, or a pub/sub overlay just to make limited peer or broadcast messaging possible.

Pure topologies don’t survive contact with real requirements. The hub-and-spoke base sticks because it’s transparent, debuggable, and tolerates coordination bugs with less pain.

## Concrete Code: Hub-and-Spoke Is the Default, but Coordination Gets Messy

Runnable Python below—a dead-simple hub-and-spoke agent system. Orchestrator decomposes tasks, assigns subtasks, collects results, and handles explicit failures. Each worker agent runs as a thread, receives tasks, responds on a queue, and can fail at random. Swap in any message broker for `queue.Queue` as needed.

```python
import threading
import queue
import time
import random

TASK_LATENCY = (0.5, 1.5)
FAIL_RATE = 0.2

class WorkerAgent(threading.Thread):
    def __init__(self, agent_id, task_queue, response_queue):
        super().__init__()
        self.agent_id = agent_id
        self.task_queue = task_queue
        self.response_queue = response_queue
        self.daemon = True

    def run(self):
        while True:
            task = self.task_queue.get()
            if task is None:
                self.task_queue.task_done()
                break
            result, err = self.process(task)
            self.response_queue.put({
                "agent_id": self.agent_id,
                "task_id": task['task_id'],
                "result": result,
                "error": err
            })
            self.task_queue.task_done()

    def process(self, task):
        try:
            time.sleep(random.uniform(*TASK_LATENCY))
            if random.random() < FAIL_RATE:
                raise RuntimeError("Task failed internally")
            return f"Worker {self.agent_id} completed {task['payload']}", None
        except Exception as e:
            return None, str(e)

class Orchestrator:
    def __init__(self, num_agents):
        self.task_queues = [queue.Queue(maxsize=2) for _ in range(num_agents)]
        self.response_queue = queue.Queue()
        self.workers = [
            WorkerAgent(i, self.task_queues[i], self.response_queue) 
            for i in range(num_agents)
        ]
        for w in self.workers:
            w.start()

    def submit_job(self, master_task):
        subtasks = self.decompose(master_task)
        results = []
        pending = {}
        for i, subtask in enumerate(subtasks):
            subtask['task_id'] = f"{master_task['job_id']}-t{i}"
            pending[subtask['task_id']] = subtask
            self.task_queues[i % len(self.workers)].put(subtask)

        tries = {tid: 0 for tid in pending}
        while pending:
            resp = self.response_queue.get(timeout=5)
            tid = resp['task_id']
            if resp['error']:
                if tries[tid] < 2:
                    self.task_queues[int(resp['agent_id'])].put(pending[tid])
                    tries[tid] += 1
                else:
                    results.append((tid, None, resp['error']))
                    del pending[tid]
            else:
                results.append((tid, resp['result'], None))
                del pending[tid]
        return results

    def decompose(self, master_task):
        return [
            {'payload': f"{master_task['payload']} - part {i}"}
            for i in range(master_task['n_parts'])
        ]

    def shutdown(self):
        for q in self.task_queues:
            q.put(None)
        for w in self.workers:
            w.join()

if __name__ == "__main__":
    orchestrator = Orchestrator(num_agents=3)
    master_task = {'job_id': '42', 'payload': 'classify batch', 'n_parts': 4}
    results = orchestrator.submit_job(master_task)
    print("Got results:", results)
    orchestrator.shutdown()
```

This pattern includes:  
- Decomposition of tasks  
- Round-robin subtask dispatch  
- Recoverable agent failure  
- Orchestrator-driven per-task retry logic  
- Worker lifecycle and graceful shutdown

Replace `Queue` with MQ/Redis/REST—nothing else changes. Scaling means sharding or queue fronting the Orchestrator. The base limitations remain.

## Peer-to-Peer Patterns Fail on Synchronization and State

Peer-to-peer sounds resilient but breaks on state and failure. In code, debugging real peer flows means untangling race conditions, state drift, and missing handoffs—unless you bolt on external consensus, a central log, or strict timeouts.

- Coordination for retries is almost impossible.
- State goes inconsistent after partial handoff, unless you layer consensus.
- Messages disappear or pile up undelivered, poisoning the workflow.

Below: direct peer-to-peer task handoff with queues and shared state. No failure recovery, no synchronization—expect races and state loss.

```python
import threading
import queue

class P2PAgent(threading.Thread):
    def __init__(self, agent_id, peers, shared_state):
        super().__init__()
        self.agent_id = agent_id
        self.peers = peers
        self.inbox = queue.Queue()
        self.shared_state = shared_state
        self.daemon = True

    def send(self, target_id, msg):
        self.peers[target_id].inbox.put(msg)

    def run(self):
        while True:
            msg = self.inbox.get()
            if msg == "STOP":
                break
            if msg["type"] == "TASK":
                result = f"Agent {self.agent_id} finished " + msg['payload']
                self.shared_state[self.agent_id] = result
                next_id = msg.get("chain", []).pop(0) if msg.get("chain") else None
                if next_id is not None:
                    self.send(next_id, {"type": "TASK", "payload": result, "chain": msg.get("chain")})
            self.inbox.task_done()

def peer_to_peer_demo():
    shared_state = {}
    agents = {}
    for name in ['A', 'B', 'C']:
        agents[name] = None

    for name in agents:
        peers = {n: None for n in agents}
        agents[name] = P2PAgent(name, agents, shared_state)

    for name in agents:
        agents[name].peers = agents

    for a in agents.values():
        a.start()

    agents["A"].inbox.put({"type": "TASK", "payload": "initial", "chain": ["B", "C"]})

    import time
    time.sleep(2)
    print("Shared state after chain:", shared_state)

    for a in agents.values():
        a.inbox.put("STOP")
    for a in agents.values():
        a.join()

if __name__ == "__main__":
    peer_to_peer_demo()
```

**None of these rough edges go away on larger graphs:**  
- No global view of progress; lost tasks get stuck forever.  
- If B dies, C never triggers.  
- Shared state is updated without locks: race condition time bomb.  
- Message order and completion depend on system timing.

This reflects the true challenge with peer-to-peer even at prototype scale.

## Real-World Multi-Agent Architectures Always Mix Patterns

A typical hybrid multi-agent deployment includes:

- **Orchestrator:** One or a small sharded pool per workflow. Horizontal scaling via workflow partitioning or sharded orchestration.
- **Worker Agents:** Each with its own state, inbox, and LLM/toolchain.
- **Monitor/Healthchecker:** Watches agent states and events, often as a sidecar or polling service.
- **Messaging paths:**
  - *Hub-and-spoke/task bus:* Orchestrator to worker via queue or pub/sub; results return by the same path.
  - *Peer-to-peer overlay:* Agents may negotiate peer handoff outside the main channels, often point-to-point via ephemeral messaging.
  - *Blackboard/shared store:* Agents update progress or results in a backing store—Postgres, Redis, S3. Orchestrator reads or rolls back as needed.
- **Orchestration hooks:**
  - At split: orchestrator shards and assigns tasks.
  - At gather: orchestrator collects, joins, and triggers downstream or retries failed tasks.
  - At failure: orchestrator or monitor detects and initiates reroute or alert.

**Trust boundaries:**  
- Orchestrator asserts workflow and retry policy.  
- Workers only trusted for single-task execution.  
- No critical state should flow exclusively via direct peer channels.

## Frameworks Gloss Over Real Coordination and Recovery Bugs

The docs sell "robustness"—the day-to-day reality is different:

- Coordination bugs show up fast. Double-processing, lost messages, and orphans are routine.
- Task handoff to workers is inherently flaky. Failures mid-task, missed dispatches, and congested queues hit reliability. You’ll need a replay log, idempotent processing, and visible error signals.
- Partial failures aren’t an edge case—they’re constant. Split-brain results, stale tasks, and ambiguous completion are routine. Orchestrator logic must handle late arrivals, inconsistent states, and reruns automatically. Most frameworks barely address these issues.

Flow and Hephaestus issue trackers are full of open tickets on consistency, recovery, and message ordering. Building a reliability and recovery layer is unavoidable if you want production correctness or uptime.

Single-topology architectures don’t hold up. Use hybrid deployment, centralize orchestration for critical flows, bolt on failure and recovery logic, and treat direct peer messaging as an advanced tool for very specific needs.
```