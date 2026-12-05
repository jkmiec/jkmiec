# Hi, I'm Jerry Kmiec

I run a few small businesses and I build the automation for them as a **team of Grok Bot agents**: each agent has one job (content, social, SEO, video editing, review queue, GPU scheduling), and I stay in the loop as the approver for anything public or irreversible.

## What I run
- **[Vegas Volt Studio](https://vegasvoltstudio.com)**: video and marketing production studio.
- **Loot & Layer**: a 3D-print shop.
- **GTA 6 Daily Rundown**: a news and guides channel.
- A few other side projects.

## How the agent team works
- One agent per role, with scripts doing the cheap, repeatable checks and waking an agent only when something changes (exit code `0` = silent, `10` = wake).
- A shared review queue: agents draft, I approve. Posting, publishing, deploying and spending are gated behind my explicit approval.
- Every automation ships **dry-run by default** and needs several independent switches before it can go live.

## Open-source tools from that setup
| Repo | What it is |
|---|---|
| [yt-shorts-uploader](https://github.com/jkmiec/yt-shorts-uploader) | Approval-gated YouTube Shorts uploader: exact-ID approvals, dedup, quota guard, encrypted tokens. |
| [x-reply-worker](https://github.com/jkmiec/x-reply-worker) | Cloudflare Worker that drafts (never posts) X replies: per-account OAuth, cron polling, dedup table, confidence threshold, human review hand-off. |
| [clip-republisher](https://github.com/jkmiec/clip-republisher) | Ledger-backed Rumble and Dailymotion republisher with slot planning and copy lint, plus an LLM-free topic watcher. |
| [seo-desk-tools](https://github.com/jkmiec/seo-desk-tools) | Read-only SEO monitors (Search Console, site crawl, page QA, Keyword Planner batches) and a userspace scheduler that wakes an agent only when needed. |
| [gpu-queue](https://github.com/jkmiec/gpu-queue) | File-share GPU job queue in PowerShell: one job per GPU, heartbeats, Wake-on-LAN. |

Each repo's README says what is tested and what is not.

## Contact
Website: [vegasvoltstudio.com](https://vegasvoltstudio.com)
