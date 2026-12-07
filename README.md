<p align="center">
  <img src="src/main/resources/static/img/logo.webp" alt="Fantasy Scout" width="420">
</p>

<p align="center">
  <b>Your NBA fantasy scout.</b> It reads every player's recent form each morning and tells you who to keep,
  who to drop and which free agents to grab.
</p>

<p align="center">
  <a href="https://nba-fantasy-scout-1.onrender.com"><img alt="Live site" src="https://img.shields.io/badge/live%20site-open-f47a20?style=for-the-badge"></a>
  <img alt="Java 21" src="https://img.shields.io/badge/Java-21-2fd5f2?style=for-the-badge">
  <img alt="Spring Boot 4" src="https://img.shields.io/badge/Spring%20Boot-4-3ddc84?style=for-the-badge">
  <a href="https://github.com/leibori/nba-fantasy-scout/actions/workflows/tests.yml"><img alt="Tests" src="https://img.shields.io/github/actions/workflow/status/leibori/nba-fantasy-scout/tests.yml?branch=main&label=tests&style=for-the-badge"></a>
  <a href="https://github.com/leibori/nba-fantasy-scout/actions/workflows/daily-sync.yml"><img alt="Daily sync" src="https://github.com/leibori/nba-fantasy-scout/actions/workflows/daily-sync.yml/badge.svg"></a>
</p>

<p align="center">
  <a href="https://nba-fantasy-scout-1.onrender.com"><b>Try it live</b></a>: use your public Yahoo league, or click
  "Try a sample roster". On the free host the first visit can take up to a minute while the server wakes up.
</p>

<p align="center">
  <img src="docs/images/landing.webp" alt="Fantasy Scout home page: the scout form and today's risers" width="900">
</p>

## What it does

| Feature | What you get |
|---|---|
| **Keep, watch or drop** | Enter a public Yahoo league ID, pick your team from the league's list, and get a verdict on every player you own, each drop paired with the free agent to pick up instead. The league's own format is read from Yahoo: points or 9-cat. No league? Type your roster. |
| **Short on one stat** | The best free agents in any single category (blocks, threes, FG%, fewest turnovers...), ranked by this season's numbers against the league. |
| **Who plays this week** | Games left this week for every player, counted from the day a pickup can really play (today for a free agent, the waiver date for a claim, read from Yahoo), the free agents worth streaming (value times games left), and the teams that play the most and fewest games. |
| **Who's heating up** | Players rising in their last 3 games against their own baseline, ranked by fantasy value, filterable by position and scoring format. |
| **Category risers** | The biggest jump per game in one category (points, rebounds, blocks, FG%...), for 9-cat streaming. |
| **What the crowd is doing** | Adds and drops from Sleeper, cross-checked with the stats: a confirmed breakout, hype, an early pickup nobody has noticed, or a panic drop worth holding. |
| **On your home screen** | Install it on your phone like an app: a small popup offers it on Android, and shows the Add to Home Screen steps on iPhone. Every open loads the live site, so it is always up to date. |

<p align="center">
  <img src="docs/images/verdict.webp" alt="The verdict for a sample roster: two drops, each with the free agent to add instead" width="900">
</p>

<p align="center">
  <img src="docs/images/week.webp" alt="Stream this week: the teams with the most and fewest games left, and the best free agents to stream" width="900">
</p>

<p align="center">
  <img src="docs/images/categories.webp" alt="Need a category: the best free agents in one stat, here points per game" width="900">
</p>

<table>
  <tr>
    <td width="66%"><img src="docs/images/heating-up.webp" alt="Players heating up, with value, heat score and last-3-games stats"></td>
    <td width="34%"><img src="docs/images/phone.webp" alt="The scout form on a phone, with the popup to install it on the home screen"></td>
  </tr>
</table>

## How it decides

Two numbers per player, because "better than before" and "good right now" are different questions:

- **Heat**: his last 3 games against his own earlier games, built from minutes, shot attempts and usage, not from
  shooting luck. Early in the season, until he has 5 earlier games to compare with, it compares with last season.
- **Value**: how good he is right now against every NBA player in real minutes this season, as a z-score. For 9-cat
  it sums the nine categories, with FG% and FT% weighted by volume; for points leagues it uses the league's own
  point values.

Together they give a form (hot, returning, good, steady, cold), and a chain of rules turns form, value, injuries
and crowd signals into the verdict. A player is dropped only when a healthy free agent is clearly better, by a
margin set per format so that noise doesn't trigger swaps, and a cold player is kept when nobody on the wire is
worth more. A player whose team has played 3 games without him
counts as not playing: his old form no longer counts, and he is never suggested as a pickup.

## Under the hood

<p align="center">
  <img src="docs/images/architecture.webp" alt="Architecture: every morning a sync pulls ESPN and Sleeper data into PostgreSQL; every request is served from a cached season snapshot, with Yahoo leagues read live" width="900">
</p>

| Area | How it's built |
|---|---|
| **Concurrent sync** | Game logs for ~525 players fetched in parallel behind a shared rate limiter, with retries and backoff: **162 s down to 47 s** on 8 threads |
| **Idempotent writes** | One batch upsert (`ON CONFLICT DO UPDATE ... WHERE ... IS DISTINCT FROM`): new games in, stat corrections applied, unchanged rows never rewritten |
| **Caching** | The season snapshot is computed once with stampede protection: **860 ms cold, 30 ms per request** after, refreshed by an event after each sync |
| **Long jobs over HTTP** | `POST /sync/daily` returns **202** and a job to poll; a compare-and-set allows one sync at a time, and the job id tags every log line |
| **Modern Java** | Sealed interfaces with pattern-matching `switch`, Strategy for scoring, Chain of Responsibility for roster rules, records, no Spring in the domain |
| **Name matching** | ESPN, Yahoo and Sleeper share no ids: a hand-written normalizer and Levenshtein distance join them, and weak matches are flagged |
| **Safe to share** | Content Security Policy and other security headers, size limits on every input with clear error messages, a per-visitor limit on roster checks, a token on the sync endpoint; dependencies checked against known vulnerabilities |
| **Tested** | 125 tests: JUnit 5, Mockito, `@WebMvcTest`, and Testcontainers against a real PostgreSQL, run by GitHub Actions on every push; a daily job checks that ESPN, Sleeper and Yahoo still answer in the same format |

## API

| Endpoint | |
|---|---|
| `GET /api/v1/leagues/{leagueId}/teams` | The teams of a public Yahoo league with their logos, to pick yours |
| `POST /api/v1/roster/from-yahoo` | Advice for a team in a public Yahoo league: `{ "leagueId": 12345, "teamName": "...", "samePosition": false }` |
| `POST /api/v1/roster` | The same advice for typed names: `{ "myRoster": [...], "freeAgents": [...] }` |
| `GET /api/v1/recommendations/hot` | Players heating up; `?position=G\|F\|C`, `?scoring=points\|categories`, `?limit=` |
| `GET /api/v1/recommendations/{category}` | Biggest risers in one category: `pts`, `reb`, `ast`, `stl`, `blk`, `threes`, `fg_pct`, `ft_pct`, `to` |
| `GET /api/v1/players/{id}/trend` | One player by ESPN id |
| `GET /api/v1/schedule/week` | This week's games per team, most games left first |
| `POST /api/v1/sync/daily` | Starts the daily sync (needs the `X-Sync-Token` header), returns 202 and a job |
| `GET /api/v1/sync/jobs/{jobId}` | A sync job's status and result |

Interactive docs: [Swagger UI](https://nba-fantasy-scout-1.onrender.com/swagger-ui.html).

<details>
<summary>Example: roster advice</summary>

```bash
curl -X POST https://nba-fantasy-scout-1.onrender.com/api/v1/roster \
  -H "Content-Type: application/json" \
  -d '{"myRoster": ["Jamal Shead", "Joel Embiid"], "freeAgents": ["Moussa Diabate", "Grayson Allen"]}'
```

```json
{
  "roster": [
    {
      "name": "Jamal Shead",
      "advice": "DROP",
      "reason": "Moussa Diabate is worth 0.86 more",
      "player":      { "name": "Jamal Shead",    "team": "TOR", "position": "G", "form": "NEUTRAL", "value": -0.377, "hotScore": 0.004 },
      "replacement": { "name": "Moussa Diabate", "team": "CHA", "position": "F", "form": "HOT",     "value": 0.483,  "hotScore": 0.192 }
    },
    {
      "name": "Joel Embiid",
      "advice": "KEEP",
      "reason": "Form: HOT",
      "player": { "name": "Joel Embiid", "team": "PHI", "position": "C", "form": "HOT", "value": 1.506, "hotScore": 0.194 }
    }
  ]
}
```

(Trimmed: each player also carries his recent and baseline stat lines and the crowd signal.)
</details>

## Run it locally

You need Java 21 and Docker.

```bash
docker compose up -d        # PostgreSQL 16
./gradlew bootRun           # http://localhost:8080
./gradlew test              # Testcontainers starts its own database
```

The database starts empty. Set `SCOUT_SYNC_TOKEN` before starting the app, then load today's data (about a minute):

```bash
curl -X POST -H "X-Sync-Token: $SCOUT_SYNC_TOKEN" http://localhost:8080/api/v1/sync/daily
```

Thresholds, weights, point values and limits live in `src/main/resources/application.yml`.

## Stack and hosting

**Java 21, Spring Boot 4** (Web, Data JPA, Validation, Cache), **PostgreSQL 16** with **Flyway** migrations,
**Resilience4j** (rate limiting, retries), **Caffeine**, JUnit 5, Mockito, Testcontainers, springdoc OpenAPI.
The front end is one HTML page with vanilla JavaScript and no build step.

Runs for free: a Docker image on **Render**, the database on **Neon**, and **GitHub Actions** for the morning sync,
the tests on every push and a daily check of the data sources. The app pings its own public URL to stay awake.

## Author

Designed and built by **Ori Leibovitz**: [LinkedIn](https://www.linkedin.com/in/ori-leibovitz/)

Stats come from ESPN, adds and drops from Sleeper, and leagues from Yahoo's public read-only API. Not affiliated with
the NBA, ESPN, Sleeper or Yahoo.
