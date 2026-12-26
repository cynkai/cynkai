I'm **Minjun Park**, an undergraduate research intern at [Sejong University's SysCore Lab](https://syscore.sejong.ac.kr/) and an aspiring cloud security engineer.

I build tools to investigate gaps in security logs, audit coding agents, and test alerts against past incidents.

## Two gaps in a security log

I ran two Falco collectors side by side and interrupted one twice. Each tick below is a heartbeat. **Did Falco miss any events?**

[![Falco heartbeats from two collectors. A 44.1-second gap on the test collector delayed events. A 41.2-second gap lost events. The control kept reporting.](assets/falco-heartbeats.svg)](https://github.com/cynkai/ebpf-observability-gap/blob/main/docs/experiments.md)

Only during the **shorter gap**. The 44.1-second gap came from a pause. Falco caught up when it resumed, and the kernel event counter rose by 897 with zero drops. The 41.2-second gap spanned a restart. Events during the outage went unrecorded.

[실험 기록 읽기](https://github.com/cynkai/ebpf-observability-gap/blob/main/docs/experiments.md) · [gapfind source (archived)](https://github.com/cynkai/ebpf-observability-gap)

## Tools you can try

- **[agent-soc](https://github.com/cynkai/agent-soc)** audits coding agent transcripts locally. [Investigate a sample session](https://github.com/cynkai/agent-soc/blob/main/docs/investigate.md) to see what a Git diff leaves out.
- **[incident-to-promtool](https://github.com/cynkai/incident-to-promtool)** turns Prometheus incidents into regression tests. [Compare two alert rules](https://github.com/cynkai/incident-to-promtool/blob/main/demo/record/review.md).
- **[git-whatelse](https://github.com/cynkai/git-whatelse)** uses Git history to suggest tests and docs you may have missed. [Try the browser demo](https://cynkai.github.io/git-whatelse/).
- **[Alarm Study](https://github.com/cynkai/alarm-study)** measures how long an alert takes to fire after a simulated failure. [Run the Prometheus and Grafana lab](https://github.com/cynkai/alarm-study#처음-띄우기).

<details>
<summary>More projects · AI experiments, backtests, and resale prices</summary>

- **[Model Behavior Lab](https://github.com/cynkai/model-behavior-lab)** compares observed responses across model settings. [Run a synthetic demo](https://github.com/cynkai/model-behavior-lab#1-try-it-on-synthetic-demo-data) · [Read the preliminary results](https://github.com/cynkai/model-behavior-lab#experimental-results)
- **[Backtest Review Lab](https://github.com/cynkai/backtest-review-lab)** asks whether a higher win rate meant higher profit. [Review five trades](https://cynkai.github.io/backtest-review-lab/?case=filter&lang=en) · [한국어로 풀기](https://cynkai.github.io/backtest-review-lab/?case=filter&lang=ko) · [Audit a CSV locally](https://cynkai.github.io/backtest-review-lab/ledger.html?lang=en) · [Compare two sample runs](https://cynkai.github.io/backtest-review-lab/compare.html?lang=en&example=1)
- **[얼마에 팔까](https://github.com/cynkai/resale-helper)** compares take-home amounts from a direct sale and a buyback offer after fees and shipping. [Run the app locally](https://github.com/cynkai/resale-helper#실행-방법)

</details>

## Open source

[100+ merged pull requests](https://github.com/search?q=author%3Acynkai+is%3Apr+is%3Amerged+-user%3Acynkai&type=pullrequests) in other projects, including [50+ in gajae-code](https://github.com/Yeachan-Heo/gajae-code/pulls?q=is%3Apr+is%3Amerged+author%3Acynkai) and [50+ in oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent/pulls?q=is%3Apr+is%3Amerged+author%3Acynkai).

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
