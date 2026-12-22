<div align="center">
  <img src="./control-plane.svg" alt="Naveen's engineering loop" width="100%" />
</div>

<br />

Hey, I'm **Naveen**.  
If you're looking for my CGPA and a wall of 45 skill badges—that's what my resume is for. This page is just the systems I build, the obscure bugs I couldn't leave alone, and live proof I actually push code.

---

### Live Telemetry (Commits, Streaks & Sleep Schedule)

<div align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=NaveenGP2005&theme=github_dark" alt="NaveenGP2005 Contribution Overview" width="100%" />
</div>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=NaveenGP2005&theme=github-dark-blue&hide_border=true" alt="GitHub Streak" height="175" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=NaveenGP2005&theme=github_dark&timeZone=Asia/Kolkata" alt="Productive Time in IST" height="175" />
</p>

<div align="center">
  <img src="https://github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev/graph?username=NaveenGP2005&theme=github-compact&area=true&hide_border=true" alt="31-Day Commit Activity Graph" width="100%" />
</div>

---

### Oddly Specific Bugs I Fixed in Other People's Code

- Stopped OpenAI streaming from silently eating tool-call arguments at EOF—and fixed a prefix bug where finishing `choice 1` accidentally mugged `choice 10` → [`omna-plugin#221`](https://github.com/gaurjin/omna-plugin/pull/221)
- Taught a CLI reporting tool that Daylight Saving Time exists and "last N days" starts at midnight, not whenever you ran the script → [`omna-plugin#210`](https://github.com/gaurjin/omna-plugin/pull/210)
- Added 6 paranoid security tests for mid-placeholder SSE stream splits without changing a single line of app code → [`omna-plugin#201`](https://github.com/gaurjin/omna-plugin/pull/201)
- Built a vendor-neutral object storage spec across S3, GCS, and Azure Blob and lived to tell the tale after **36 review comments** → [`extensions#122`](https://github.com/runtimeconditions/extensions/pull/122)

---

### Things I Built Because I Wanted to See How They Break

- **[KubePulse](https://github.com/NaveenGP2005/KubePulse)** — Local `kind` + Kafka + Argo CD self-healing loop where an LLM diagnoses real `OOMKilled` pods, gets checked by 5 deterministic guardrails, and opens a GitHub PR—because letting AI run `kubectl patch` directly is how you ruin a weekend.
- **[GitOps-iac](https://github.com/NaveenGP2005/GitOps-iac) + [GitOps-action-SrcCode](https://github.com/NaveenGP2005/GitOps-action-SrcCode)** — Two-repo AWS EKS Terraform + Java Spring CI/CD pipeline. Runs a single NAT Gateway because I'm a student, not Jeff Bezos.
- **[Stock Market Lakehouse & Aegis](https://github.com/NaveenGP2005/stockMarket-data-eng)** — S3 → PySpark → Snowflake → dbt medallion pipeline wired into a local LangGraph + Ollama agent that writes SQL and fixes its own queries when they crash.
- **[AR Library Book Finder](https://github.com/NaveenGP2005/ARVR-Indoor-Navigation-Book-Finder)** — Point an Android phone at a floor marker and let Unity NavMesh walk you straight to the bookshelf.

---

### Known Side Effects

```yaml
naveen.quirks:
  cp_language: "C++ (if a solution is going to TLE, it should at least TLE fast)"
  codeforces: "Specialist · peak 1471 (545 auto-pushed commits I refuse to call 'projects')"
  current_rabbit_holes: ["Linux & container internals", "Kafka failure modes", "why abstractions leak"]
  plot_twist: "won 1st Runner-Up at Unisys Innovation Program, got invited back to judge hackathons"
