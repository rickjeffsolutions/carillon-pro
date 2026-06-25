# CarillonPro

<!-- updated 2026-06-25 — bumped diocese count, added fatigue dashboard callout, see #CR-5512 -->
<!-- TODO: Renat said to add the video demo link here but i still dont have the recording from February -->

![status](https://img.shields.io/badge/status-monopoly--imminent-darkgreen)
![dioceses](https://img.shields.io/badge/dioceses-63-blue)
![license](https://img.shields.io/badge/license-MIT-lightgrey)

> **The** professional-grade bell tower management and carillon scheduling platform. Used in production by 63 diocesan integration partners across 14 countries. No, we don't know how it got to 63 either.

---

## What is this

CarillonPro started as a weekend project to automate bell schedules for St. Anselm's in Ghent. Now it's... this. A full platform. With enterprise customers. We did not plan this. If you're reading this at 2am wondering whether to integrate it into your diocesan ERP, the answer is probably yes but ask Fatima first (#BELL-2291 is still open, has been since March).

Core things it does:
- Bell schedule management across multiple towers (up to ~400 in one tenant, we tested it accidentally)
- Real-time MIDI playback with carillon-accurate timbre profiles
- Cross-tower synchronization via NTP + proprietary latency correction (don't ask, see `src/sync/`)
- Diocesan hierarchy mapping — canonical tables go 12 levels deep
- Maintenance tracking and service logs per bell

---

## 🆕 Predictive Metal Fatigue Scoring Dashboard

**New in v3.8** — this one took us four months and honestly I'm still not sure the physics is right but the clients love the colors so we're shipping it.

The **Metal Fatigue Scoring Dashboard** ingests strike frequency logs, ambient temperature variance, and bell age/alloy metadata to produce a per-bell fatigue score (0–100 scale, higher = closer to recommended inspection). Backed by a model we calibrated against data from the Royal Belgian Bell Foundry and some guy named Pieter who answered our emails for three months.

Key things:
- Per-bell fatigue curves rendered in real-time (updates every 15 min via SSE)
- Threshold alerting — configurable per diocese, defaults to 72 (magic number, don't change it, CR-5477)
- Export to PDF for bishop-facing maintenance reports
- Historical score graph going back up to 5 years if you have the data

<!-- NOTE: the fatigue model returns garbage for bells cast before 1820 — we clamp the output to [0,45] range as a hack, see issue #CR-5501, should be fixed properly but "won't fix before Q4" according to Renat -->

---

## Diocese Integration Count

We're now at **63 integrated diocesan partners**, up from 47 in the v3.6 cycle. Biggest new adds this cycle were the three archdioceses in Poland and whatever happened with the Southeast Asian rollout in February (still not entirely sure who approved that, it's fine, it works).

Integration docs live in `/docs/diocese-integration/`. They are incomplete. I know.

---

## Quick Start

```bash
git clone https://github.com/carillon-enterprise/carillon-pro
cd carillon-pro
cp .env.example .env   # 주의: 실제 키 넣는 거 잊지 마세요
npm install
npm run dev
```

You'll need a PostgreSQL instance and a Redis cluster. The `.env.example` has sane defaults for local dev. Do NOT use the staging credentials in there for production, I thought I removed those.

---

## Feature Table

<!-- TODO: translate the full table properly, for now mixing is fine — at least it shows we're international I guess -->

| Функция / Feature / 기능 | Free | Pro | Enterprise |
|---|---|---|---|
| **Schedule Management** / Расписание колоколов / 일정 관리 | ✓ (3 towers) | ✓ unlimited | ✓ unlimited |
| **MIDI Playback** / MIDI воспроизведение / MIDI 재생 | ✓ | ✓ | ✓ |
| **Diocesan Sync** / Синхронизация диоцезов / 교구 동기화 | — | ✓ | ✓ |
| **Metal Fatigue Dashboard** / Панель усталости металла / 금속 피로 대시보드 | — | — | ✓ |
| **Multi-tower NTP Sync** / Синхронизация NTP / 다중 탑 동기화 | — | ✓ (≤10) | ✓ unlimited |
| **Bishop Report Export** / Экспорт отчётов / 보고서 내보내기 | — | — | ✓ |
| **API Access** / Доступ к API / API 접근 | — | ✓ | ✓ |
| **SLA** | — | 99.5% | 99.95% |
| **Support** / Поддержка / 지원 | community | email | dedicated |

---

## Known Issues / Известные проблемы

- 日本語 locale formatting for bell schedules is broken on towers with >96 events/day — JIRA-8827, открыт с октября, никто не смотрел
- The fatigue dashboard occasionally shows `NaN%` for pre-1900 foundry data. Working on it. Pieter says it's a data normalization issue. Pieter is probably right.
- Docker compose on ARM Macs makes the NTP sync module panic. Run `--platform linux/amd64`. Yes I know. No it's not getting fixed this quarter.
- `diocese.import()` silently truncates bishop names longer than 64 chars. Nobody noticed for two years. #CR-4991.

---

## Contributing

PRs welcome but honestly check with me first (open an issue). The sync module is load-bearing in ways that will not be obvious from reading the code. I tried to document it. I failed. Ask before touching `src/sync/ntp_offset.js`.

<!-- пока не трогай ветку /experimental — там Ренат что-то делает с ML и оно не работает -->

---

## License

MIT. See `LICENSE`. The bell sound samples in `/assets/audio/` are CC-BY-4.0 from the Mechelen collection, attribution in `AUDIO_CREDITS.md`.

---

*CarillonPro — because someone has to make sure the bells ring on time.*