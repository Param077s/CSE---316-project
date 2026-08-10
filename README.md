# AdaptRes — Adaptive Resource Allocator

An operating-systems simulator that reallocates CPU and memory **while the system is under load**, instead of assigning a fixed share up front and letting processes starve.

**[▶ Run it in your browser](https://param077s.github.io/adaptres/)** — no install, no build step.

![AdaptRes under load: twelve processes, CPU at 100%, the reallocation log showing low-priority work being throttled](docs/screenshot.png)

## The idea

Classic scheduling algorithms decide once. A process arrives, it gets a slice, and the allocation holds until it finishes. That works on paper and falls apart the moment demand shifts — a low-priority process that was cheap at admission can grow until it crowds out work that matters more.

AdaptRes runs a **feedback loop** instead. Every tick it measures actual CPU and memory pressure across all running processes, and when pressure crosses a threshold it intervenes:

| Condition | Response |
|---|---|
| CPU above **88%** | Throttle the lowest-priority running process — cut its allocation to 65% and its demand to 80%. If nothing low-priority is running, deprioritise the most recently admitted medium process instead. |
| Memory above **83%** | Same escalation, applied to memory allocation. |
| A process starved too long | Flagged in the event log so the trade-off is visible rather than silent. |

The design point is that **the response is graduated, not binary.** Nothing is killed, and the highest-priority work is never touched. A throttled process keeps running slower, and recovers on its own once pressure drops — which is what separates this from simply terminating the biggest consumer.

## What you can do with it

- **Add processes** with a name and a priority (High / Medium / Low), and watch them contend.
- **Stress test** — admit eight processes at once and watch the allocator find equilibrium.
- **Simulate a bottleneck** — force a spike and see exactly which process gets throttled and why.
- **Toggle adaptive mode off** — the honest comparison. Run the same load with static allocation and watch the same scenario degrade.
- **Change the clock speed** — 0.5× to 5× — to watch a decision frame by frame or fast-forward to the steady state.

## What it shows you

- **Gantt chart** over the last 20 ticks — which process held the CPU, when
- **Live utilisation graphs** for CPU and memory
- **Allocation table** — allocated versus demanded, per process, updating every tick
- **Process states** — Running / Waiting / Blocked / Terminated
- **Metrics** — throughput, turnaround, bottleneck count, starvation events
- **Event log** — colour-coded, every intervention with the reason it fired
- **CSV export** of the metrics, so a run can be compared against another

## Running it

Zero dependencies. Open `index.html` in any browser, or use the hosted link above.

```bash
git clone https://github.com/Param077s/adaptres.git
open adaptres/index.html
```

Single file: HTML, CSS and vanilla JavaScript. No framework, no bundler, no server.

## Honest limits

- Process states fluctuate with a random component to keep the visualisation lively — this is a **teaching simulator, not a model validated against real kernel traces**. The allocation policy is real; the underlying workload is synthetic.
- The thresholds (88% CPU, 83% memory) are tuned so the behaviour is visible in a demo, not derived from measurement.
- Single core, single node. No I/O scheduling, no paging, no context-switch cost.

---

Built for CSE 316 (Operating Systems) at Lovely Professional University.
