<!-- Header -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,50:0f3460,100:00d4ff&height=200&section=header&text=Rayen%20Massek&fontSize=56&fontColor=ffffff&fontAlignY=36&desc=Backend%20%C2%B7%20Distributed%20Systems%20%C2%B7%20Applied%20AI&descAlignY=58&descSize=18&animation=fadeIn" alt="Rayen Massek" />
</p>

<p align="center">
  <a href="https://github.com/ryn-is-not-available">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3200&pause=900&color=00D4FF&center=true&vCenter=true&width=620&lines=I+build+systems+that+keep+running+when+things+break.;Real-time+data+pipelines+in+Rust+%26+Python.;Distributed+observability+with+mTLS%2C+gRPC+%26+NATS.;Applied+AI+that+ships+%E2%80%94+not+just+notebooks." alt="Typing intro" />
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/rayen-messek-206322249/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:rayenmessek0@gmail.com"><img src="https://img.shields.io/badge/Email-0d1117?style=for-the-badge&logo=gmail&logoColor=00d4ff" alt="Email" /></a>
  <img src="https://komarev.com/ghpvc/?username=ryn-is-not-available&style=for-the-badge&color=0f3460&label=PROFILE+VIEWS" alt="Profile views" />
</p>

---

### `$ whoami`

```yaml
name:       Rayen Massek
studying:   Software Engineering @ INSAT (Tunis)
previously: AI Platform Engineering intern @ CMR Group
focus:      [backend, distributed systems, real-time data, applied ML]
building:   hl-radar — real-time order-flow intelligence in Rust
open_to:    software / backend / AI engineering internships
```

---

## 🛰️ Flagship — [NetWatch](https://github.com/ryn-is-not-available/netwatch)

> **Distributed network observability platform** — agents never open an inbound port, the control plane survives a leader crash, and you can *time-travel* through the topology.

```mermaid
flowchart LR
    A["🖥️ Node agents ×5<br/>outbound-only mTLS gRPC"] -- "heartbeats · probes" --> CP["⚙️ Control plane ×2<br/>FastAPI + gRPC<br/>advisory-lock leader election"]
    A -- "telemetry" --> N[["📨 NATS JetStream"]]
    N --> W["🔁 Dedup batch worker"]
    W --> DB[("🗄️ TimescaleDB<br/>bitemporal topology")]
    CP <--> DB
    CP --> UI["🗺️ Live topology console<br/>drift detection · time-travel"]
    DB --> AI["🤖 AI diagnosis<br/>evidence-cited, read-only"]
    AI --> CP
```

| | |
|---|---|
| 🔐 **Zero inbound ports** | Agents dial out over mTLS; a 1,000-tick ring buffer means no telemetry is lost during a NATS outage |
| 🧭 **High availability** | Active-passive control planes with epoch-fenced writes — a stale leader can't corrupt state |
| ⏳ **Bitemporal storage** | Every topology change is recorded with *valid* and *recorded* time — replay the network at any instant |
| 📊 **Benchmarked** | 15-container stack, 5 healthy nodes in ~30 s, full mesh observed in ~46 s · 60 unit tests · CI on every push |

`Python` `gRPC` `Protobuf` `NATS` `PostgreSQL` `TimescaleDB` `Docker` `Prometheus` `Grafana` `Cytoscape.js`

---

## 🔭 More things I've built

<table>
<tr>
<td width="50%" valign="top">

### ⚡ [hl-radar](https://github.com/ryn-is-not-available/hl-radar)
Real-time **Hyperliquid order-flow engine** in Rust. Groups a wallet's fills into sweeps, flushes anything over **$150k**, enriches it with the trader's equity and leverage, and classifies the intent — *long entry, short cover, trim, flip*. Streams events over WebSocket and Telegram, and reconnects on its own.

`Rust` `Tokio` `WebSockets` `async`

</td>
<td width="50%" valign="top">

### 🧠 [LumenSense](https://github.com/ryn-is-not-available/LumenSenseAPI)
**AI triage layer for B2B sales chatbots.** Reads a chat history, scores buying intent (0–100) with Llama-3.3-70B on Groq, and pages a human on Slack when a hot lead shows up — without adding latency to the bot.

`FastAPI` `LLMs` `Groq` `Pydantic` `Slack API`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🩸 [Nightmare Daily](https://github.com/ryn-is-not-available/Nightmare)
A **Flutter horror-story app**: two stories a day, offline-first, with narrated audio and push notifications when a new one drops. Riverpod state, Hive cache, Firebase backend.

`Flutter` `Dart` `Riverpod` `Firebase` `Cloud Functions`

</td>
<td width="50%" valign="top">

### ✋ [Telekinesis](https://github.com/ryn-is-not-available/Telekinesis)
**Control your PC without touching it.** Real-time hand tracking moves the cursor, a pinch clicks, and a fist-and-pull gesture switches windows or shows the desktop.

`Python` `OpenCV` `MediaPipe` `Computer Vision`

</td>
</tr>
</table>

---

## 🧰 Toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=go,rust,python,dart,java,cs,cpp,ts&theme=dark" alt="Languages" /><br/><br/>
  <img src="https://skillicons.dev/icons?i=fastapi,dotnet,flutter,firebase,postgres,pytorch,sklearn&theme=dark" alt="Frameworks" /><br/><br/>
  <img src="https://skillicons.dev/icons?i=docker,kubernetes,linux,prometheus,grafana,githubactions,git,bash&theme=dark" alt="Infra" />
</p>

---

## 📈 Activity

<p align="center">
  <img src="https://streak-stats.demolab.com?user=ryn-is-not-available&theme=tokyonight&hide_border=true&background=0d1117&ring=00d4ff&fire=00d4ff&currStreakLabel=00d4ff" alt="GitHub streak" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ryn-is-not-available/ryn-is-not-available/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ryn-is-not-available/ryn-is-not-available/output/github-contribution-grid-snake.svg" />
    <img alt="Contribution snake" src="https://raw.githubusercontent.com/ryn-is-not-available/ryn-is-not-available/output/github-contribution-grid-snake-dark.svg" />
  </picture>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00d4ff,50:0f3460,100:0d1117&height=110&section=footer" alt="footer" />
</p>
