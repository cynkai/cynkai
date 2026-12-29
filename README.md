I'm **Minjun Park**, an undergraduate research intern at [Sejong University's SysCore Lab](https://syscore.sejong.ac.kr/) and an aspiring cloud security engineer.

I build tools to investigate gaps in security logs, audit coding agents, and test alerts against past incidents.

## Which gap lost events?

Two Falco security monitors watched the same host, and each logged a heartbeat about every five seconds. I interrupted the test monitor twice. Its first heartbeat after each gap reported **0 dropped events**, but one gap had lost 13 alerts.

![Heartbeats from two Falco monitors. The control never stops. The test monitor goes silent for 44.1 seconds in gap A and 41.2 seconds in gap B. After gap A it reports up 85 seconds, 0 dropped. After gap B it reports up 0 seconds, 0 dropped.](assets/falco-gaps.svg)

Pick one:

<details>
<summary><b>Gap A</b>, 44.1 seconds</summary>

<br>

**Not this one.** Falco was only paused, and the kernel kept queuing events for it. All 14 alerts from the gap arrived late.

![The same timeline with alerts as dots. All 14 alerts from gap A are in the test log. None of the 13 alerts from gap B are.](assets/falco-gaps-answer.svg)

</details>

<details>
<summary><b>Gap B</b>, 41.2 seconds</summary>

<br>

**This one.** Falco had been removed and started again, so nothing was running to record the alerts or to count them as dropped. The clue is "up 0 s": a restart resets the drop counter, so its 0 says nothing about the gap.

![The same timeline with alerts as dots. All 14 alerts from gap A are in the test log. None of the 13 alerts from gap B are.](assets/falco-gaps-answer.svg)

</details>

My tool [gapfind](https://github.com/cynkai/ebpf-observability-gap) tells the two apart from the log · [Experiment record (Korean)](https://github.com/cynkai/ebpf-observability-gap/blob/main/docs/experiments.md)

## Five more records that looked fine

These come from my labs and sample data. Each row links to its evidence.

| The record said | What it left out |
| :-- | :-- |
| **Jenkins**<br>`SUCCESS` | The app was answering with HTTP 500.<br>[jenkins-ansible-cicd](https://github.com/cynkai/jenkins-ansible-cicd) · [Deploy and rollback log (Korean)](https://github.com/cynkai/jenkins-ansible-cicd#시나리오와-결과-실서버-2026-10-18) |
| **Git diff**<br>One edit to a build script | The coding agent also read `.env` and requested an upload.<br>[agent-soc](https://github.com/cynkai/agent-soc) · [Investigate the session](https://github.com/cynkai/agent-soc/blob/main/docs/investigate.md) |
| **Alert tests**<br>4 of 4 passed | The new rule blamed three different pods in turn.<br>[incident-to-promtool](https://github.com/cynkai/incident-to-promtool) · [Compare the two rules](https://github.com/cynkai/incident-to-promtool/blob/main/demo/churn/review.md) |
| **Alertmanager**<br>The alert fired | It took 5 min 50 s, then stayed on for about 7 of the outage's 20 minutes.<br>[Alarm Study](https://github.com/cynkai/alarm-study) · [Try it yourself (Korean)](https://github.com/cynkai/alarm-study#해볼-만한-실험) |
| **Commit**<br>Only the parser changed | Its test had changed in 4 of 5 earlier parser edits.<br>[git-whatelse](https://github.com/cynkai/git-whatelse) · [Browser demo](https://cynkai.github.io/git-whatelse/) |

<details>
<summary>More projects · AI experiments, backtests, and resale prices</summary>

- **[Model Behavior Lab](https://github.com/cynkai/model-behavior-lab)** compares observed responses across model settings. [Run a synthetic demo](https://github.com/cynkai/model-behavior-lab#1-try-it-on-synthetic-demo-data) · [Read the preliminary results](https://github.com/cynkai/model-behavior-lab#experimental-results)
- **[Backtest Review Lab](https://github.com/cynkai/backtest-review-lab)** asks whether a higher win rate meant higher profit. [Review five trades](https://cynkai.github.io/backtest-review-lab/?case=filter&lang=en) · [한국어로 풀기](https://cynkai.github.io/backtest-review-lab/?case=filter&lang=ko) · [Audit a CSV locally](https://cynkai.github.io/backtest-review-lab/ledger.html?lang=en) · [Compare two sample runs](https://cynkai.github.io/backtest-review-lab/compare.html?lang=en&example=1)
- **[얼마에 팔까](https://github.com/cynkai/resale-helper)** compares take-home amounts from a direct sale and a buyback offer after fees and shipping. [Run the app locally](https://github.com/cynkai/resale-helper#실행-방법)

</details>

## Open source

[160+ merged pull requests](https://github.com/search?q=author%3Acynkai+is%3Apr+is%3Amerged+-user%3Acynkai&type=pullrequests) in other projects, including [60+ in gajae-code](https://github.com/Yeachan-Heo/gajae-code/pulls?q=is%3Apr+is%3Amerged+author%3Acynkai) and [50+ in oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent/pulls?q=is%3Apr+is%3Amerged+author%3Acynkai).

- [AD1-tools #6](https://github.com/al3ks1s/AD1-tools/pull/6) — Fixed a 32-bit offset overflow when reading large forensic images.
- [gajae-code #7383](https://github.com/Yeachan-Heo/gajae-code/pull/7383) — Prevented a stopped SDK instance from overwriting the next instance's prompt records.
- [oh-my-openagent #12856](https://github.com/code-yeongyu/oh-my-openagent/pull/12856) — Buffered incoming messages until a listener connected and reported buffer overflows.

## Papers in preparation

- **Satellite communications** — I study hardware and firmware security in satellite communication equipment.
- **Sigma detection rules** — I compare rules from LLM coding agents with human-written SigmaHQ rules using [public attack logs](https://github.com/sbousseaden/EVTX-ATTACK-SAMPLES) and benign logs. I test zero-shot prompting, few-shot prompting, and revisions based on test feedback. I plan to submit this work to a KCI-indexed journal.

My other research interests include anomaly detection, prompt injection, and threat intelligence.

## Community

- I help organize [Grafana & Friends Seoul](https://github.com/Grafana-Friends-Seoul) meetups.
- I completed the Season 1 [Jenkins and Ansible CI/CD study](https://github.com/cynkai/jenkins-ansible-cicd) with [Cloud Club](https://github.com/cloud-club)'s 10th cohort.
