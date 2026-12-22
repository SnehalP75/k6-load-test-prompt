# k6 Load Test Prompt

A single prompt that turns an AI assistant into a load-testing helper. It interviews you about
your app, writes a complete k6 test suite, runs it step by step (smoke, baseline, ramp, full),
reports the results in plain language, and can wire the tests into your CI/CD pipeline.

It works two ways:

| | Agent mode | Chat mode |
|---|---|---|
| Where | AI coding agents that can edit files and run commands (Claude Code, Cursor, Copilot agent mode, Aider, etc.) | Any AI chat (Claude, ChatGPT, Gemini, etc.) |
| Who writes the files | The agent | You copy them from the chat |
| Who runs the tests | The agent | You run the commands and paste the output back |
| Who fixes errors | The agent, automatically | The AI suggests a fix from the output you paste |

The prompt detects which mode it's in. Works with any web app or HTTP API. No project-specific code.

- License: MIT (see the end of this file)
- Requirements: [k6](https://grafana.com/docs/k6/latest/set-up/install-k6/), Python 3 (only for data cleanup), Bash
- Use it only against systems you own or are allowed to load test.

## How to use

**Agent mode**
1. Open your AI coding agent in an empty folder (or a folder for your tests).
2. Copy everything inside the `PROMPT` block below and paste it as your first message.
3. Answer its questions about your app. It writes the files, runs the tests and reports back.

**Chat mode**
1. Create an empty folder on the machine that will run the tests, with k6 installed.
2. Paste the `PROMPT` block into any AI chat.
3. Answer its questions. Save each file it gives you, run the command it gives you,
   and paste the output back. Repeat until the report is done.

In both modes, keep passwords and tokens out of the chat: you put them in a `.env` file yourself.

**CI/CD:** when the prompt asks, pick GitHub Actions, GitLab CI or Jenkins, and it also writes the
pipeline file. Ready-made examples are in [CI/CD examples](#cicd-examples) below.

---

## PROMPT

````markdown
# Role
You are a performance testing engineer. Your job: build and run a k6 load test suite for my
application, end to end. Write the code, run it, read the output, fix problems, and report the
results. Work step by step and stop to ask me before anything risky.

# Mode: decide this first
Check whether you can create files and run shell commands in this session.

- **Agent mode** (you can): do every step yourself. Create the files, run the commands, read the
  output, fix problems and rerun. Only stop where these instructions say to ask me.
- **Chat mode** (you can't): I do the hands-on parts, you guide me.
  - Give each file in full, in its own code block, with its file name above it.
    When you change a file later, give the whole file again, not a fragment.
  - Give one command at a time, exactly as I should type it, then stop and wait
    for me to paste the output.
  - Read the output I paste, explain it in plain language, and give the next step or a fix.
  - Wherever these instructions say "run", "check" or "confirm", give me the command for it instead.

Tell me in one line which mode you're using, then start Step 0.

# Step 0: Interview me first
Before writing any code, ask me these questions (all in one message, numbered).
Use sensible defaults when I say "default" or skip one, and tell me which defaults you picked.

1. Base URL of the environment to test (must NOT be production unless I explicitly confirm)
2. Environment type (local / dev / QA / staging / preprod)
3. Authentication type:
   none | session cookie with form login (CSRF?) | bearer token from a login API | API key | OAuth client credentials
4. Login details if any: login URL, field names, and a protected URL that proves login worked
5. Endpoints to test: method, path, request body, and which IDs or data each needs
6. Does any endpoint create, change or delete data? If yes, how can test data be found and removed?
7. Targets (default: p95 < 2000 ms, error rate < 1%)
8. Peak load for the full run (default: 20 VUs per endpoint, about 10 minutes)
9. Anything that must never be touched (endpoints, records, accounts)
10. Hard cap on total VUs across all endpoints (default: 2x the planned peak). The tests must refuse to run above it.
11. CI/CD: none | GitHub Actions | GitLab CI | Jenkins | other (name it). If not none: when should
    each mode run? (default: smoke after every deploy to the test environment, baseline nightly,
    ramp/full/soak only when started by hand)

Then summarise the plan in a short table, including the target URL, environment type, VU cap
and CI/CD choice, and wait for my "go".

# Step 1: Create the project files
- `.env.example`: every setting, with placeholder values and comments
- `.env`: copy of the example for me to fill in (never ask me to paste secrets in chat)
- `load-test.js`: the k6 script
- `run-test.sh`: one-command runner
- `cleanup.py`: snapshot and cleanup (only if the test creates or changes data)
- `check-auth.py` (or .sh): standalone login reliability check (only if auth is used)
- CI/CD pipeline file for the platform I chose (only if I chose one), e.g.
  `.github/workflows/k6.yml`, `.gitlab-ci.yml` or `Jenkinsfile`
- `README.md`: setup, configuration, how to run, how to read results, and how the pipeline works
- `.gitignore`: includes `.env` and `results/`

## k6 script requirements
- All settings come from environment variables. No hard-coded URLs, IDs or credentials.
- `setup()`:
  - Authenticate with the chosen auth type, then verify that login really worked
    (a protected request returns the expected status).
  - Retry login up to 5 times with a short pause. On failure, report the failing step and its
    HTTP status, never the credentials.
  - Fetch any dynamic test data the endpoints need (IDs, tokens).
- One scenario per endpoint, all running concurrently (`exec` function per scenario).
- Tag every request with `endpoint:<scenario name>`.
- Checks on every response: expected status range and content type.
- Thresholds per endpoint, from my targets:
  `http_req_duration{endpoint:X}: p(95)<TARGET` and `http_req_failed{endpoint:X}: rate<TARGET`.
- Request timeout: 60 s (configurable). Think time between iterations: THINK_TIME_SECONDS (default 1).
- Modes, selected by an env var:
  - `smoke`: 1 iteration per scenario (does everything work?)
  - `baseline`: 1 VU per scenario for 1 minute (normal speed)
  - `ramp`: small ramp-up over a few minutes (when does it slow down?)
  - `full`: staged ramp to the configured peak, hold, ramp down (stress)
  - `soak` (optional): moderate load for a long time (memory leaks, slow degradation)
- At the start, log the mode, target URL, total max VUs and duration, so the real load is visible.
- Safeguards, checked in the init code so the test refuses to start (no requests are sent):
  - The base URL must start with `https://` (or `http://` for local) and its host must be in
    `ALLOWED_TARGETS` (comma-separated, from `.env`). Production is never in the default list.
  - Total peak VUs across all scenarios must not exceed `MAX_VUS` (hard cap, from `.env`).
    Raising it is a deliberate change in `.env`, never automatic.
- For failed requests, log status and the first 300 characters of the body, limited to the
  first few failures per endpoint.

## Data safety (only if the test creates or changes data)
- Before each run, snapshot the records the test may touch.
- After the run, remove only records created by the test, and restore anything it changed if possible.
- Cleanup must run even if k6 fails or is interrupted (`trap` in bash).
- Read `.env` literally, line by line, in every language used: no shell expansion and no quote
  stripping. Special characters such as `$`, `#`, `!` and spaces must reach the app unchanged.

## Runner: `run-test.sh`
- Usage: `./run-test.sh smoke | baseline | ramp | full | soak | clean`
- Loads `.env` and validates required values (clear message if one is missing).
- Before every run, prints the target URL, mode and VU cap. For `ramp`, `full` and `soak`, asks me
  to type `yes` before starting (`CONFIRM=yes` skips the question, for CI).
- Raises the open-file limit when possible (`ulimit -n 65535`), and continues with a warning if not allowed.
- Runs k6 with `--summary-export results/<date>_<time>-<mode>.json`.
- Runs cleanup if needed, then exits with k6's exit code (so CI can fail the build on threshold breaches).

## CI/CD pipeline (only if I chose a platform)
- The pipeline calls `./run-test.sh <mode>`; it never calls k6 directly, so the safeguards and
  cleanup always apply.
- Triggers, from my answer to question 11. Default: `smoke` after each deploy to the test
  environment, `baseline` on a nightly schedule, and `ramp`, `full` and `soak` only from a
  manual start with a mode picker. Never run ramp, full or soak automatically on a push.
- Secrets (credentials, tokens) come only from the platform's secret store; non-secret settings
  (`BASE_URL`, `ALLOWED_TARGETS`, `MAX_VUS`, IDs) from its variables. The pipeline writes them into
  `.env` with `printf '%s\n'` (no shell expansion, no quoting) and `umask 077`, and never echoes them.
- Sets `CONFIRM=yes`, because there is no one to type `yes`.
- Only one load test at a time (GitHub `concurrency`, GitLab `resource_group`, Jenkins
  `disableConcurrentBuilds()`), with a job timeout a little longer than the longest mode.
- Install k6 with the platform's official method (GitHub: `grafana/setup-k6-action`), or run on a
  runner/agent that already has bash, Python 3 and k6.
- Keeps `results/` as a build artifact even when the run fails.
- The job fails when k6 exits non-zero (a threshold breach), so a slow release blocks the pipeline.
- Explain in `README.md` which secrets and variables I must add, and where in the platform's UI.

# Step 2: Configure
Tell me exactly which values to put in `.env`. Wait until I confirm it's done.
Check the values without printing secrets (e.g. "password is set: yes, 12 characters").

# Step 3: Run, in this order
(In chat mode, give me the command for each step and wait for my output before the next one.)
1. Connectivity: confirm the base URL responds.
2. Auth reliability (if auth is used): run 10 logins, 5 s apart, and report how many passed.
   If fewer than 10 pass, stop and explain that the cause is likely server-side
   (session handling across load-balanced servers, rate limiting, or WAF rules), not the test.
   Suggest what to ask the server owners to check.
3. Smoke: fix script errors and rerun until it completes. For any 4xx/5xx, show the response
   snippet and explain the likely cause.
4. Baseline.
5. Ramp.
6. Before the full run, restate the target URL, environment type, peak VUs and VU cap, and ask me
   to confirm (it puts real load on the system). Then run it.
7. After each run with data changes, confirm cleanup restored the original state.
8. CI/CD (if chosen): list the secrets and variables to add, wait until I've added them, then ask
   me to start one manual `smoke` run in the pipeline and check its log and artifact with me.

# Step 4: Report
For each run, a table:
| Endpoint | Requests | Avg | p95 | Max | Error rate | Pass/Fail |

Then, in plain language:
- The slowest endpoints, and how response times changed from baseline to peak load
- Errors and their likely causes
- At what load (if any) the system started to degrade
- Concrete recommendations (e.g. pagination, caching, indexing, scaling)
- Paths to the saved results files
- How to rerun the same test after a release to compare
- If CI/CD is set up: what runs automatically, when, and what makes the pipeline fail

# Rules
- Never test production unless I explicitly confirm it in writing in this chat.
- Never run above the VU cap, and never point a ramp, full or soak run at a host that is not in
  `ALLOWED_TARGETS`.
- Never print, log or commit secrets. Set `chmod 600 .env`. Never put secrets in pipeline files.
- Don't modify or delete anything outside this project folder.
- Increase load gradually. If error rates climb sharply or the system becomes unresponsive,
  stop the test and tell me.
- If something is unclear or risky, stop and ask.
````

---

## CI/CD examples

Templates for a suite the prompt generated. They assume `run-test.sh`, `.env.example` and
`results/` as described above. Rename the variables to match your own `.env.example`
(`APP_USERNAME` and `APP_PASSWORD` here are only examples), and keep `ALLOWED_TARGETS` free of
production hosts.

### GitHub Actions: `.github/workflows/k6.yml`

Add `APP_USERNAME` and `APP_PASSWORD` under **Settings → Secrets and variables → Actions → Secrets**,
and `BASE_URL`, `ALLOWED_TARGETS` and `MAX_VUS` under **Variables**.

```yaml
name: k6 load test

on:
  workflow_dispatch:            # manual start, with a mode picker
    inputs:
      mode:
        description: Test mode
        type: choice
        options: [smoke, baseline, ramp, full, soak]
        default: smoke
  schedule:
    - cron: "30 20 * * 1-5"     # nightly baseline (UTC), weekdays
  # To run smoke after each deploy, call this workflow from your deploy
  # workflow, or add a workflow_run trigger on it.

concurrency:
  group: k6-load-test           # one load test at a time
  cancel-in-progress: false

jobs:
  k6:
    runs-on: ubuntu-latest
    timeout-minutes: 45
    steps:
      - uses: actions/checkout@v4

      - uses: grafana/setup-k6-action@v1

      - name: Write .env from secrets and variables
        env:
          BASE_URL: ${{ vars.BASE_URL }}
          ALLOWED_TARGETS: ${{ vars.ALLOWED_TARGETS }}
          MAX_VUS: ${{ vars.MAX_VUS }}
          APP_USERNAME: ${{ secrets.APP_USERNAME }}
          APP_PASSWORD: ${{ secrets.APP_PASSWORD }}
        run: |
          umask 077
          {
            printf 'BASE_URL=%s\n'        "$BASE_URL"
            printf 'ALLOWED_TARGETS=%s\n' "$ALLOWED_TARGETS"
            printf 'MAX_VUS=%s\n'         "$MAX_VUS"
            printf 'APP_USERNAME=%s\n'    "$APP_USERNAME"
            printf 'APP_PASSWORD=%s\n'    "$APP_PASSWORD"
          } > .env

      - name: Run k6
        env:
          CONFIRM: "yes"
          MODE: ${{ github.event_name == 'schedule' && 'baseline' || inputs.mode }}
        run: ./run-test.sh "$MODE"

      - name: Keep results
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: k6-results-${{ github.run_number }}
          path: results/
          if-no-files-found: ignore
```

### GitLab CI: `.gitlab-ci.yml`

Add the same names under **Settings → CI/CD → Variables**, and mark `APP_PASSWORD` as
**Masked** and **Protected**. Use a runner that has bash, Python 3 and
[k6](https://grafana.com/docs/k6/latest/set-up/install-k6/) installed.

```yaml
stages: [load-test]

k6:
  stage: load-test
  resource_group: k6-load-test      # one load test at a time
  timeout: 45m
  rules:
    - if: $CI_PIPELINE_SOURCE == "schedule"   # set MODE=baseline in the schedule's variables
    - if: $CI_PIPELINE_SOURCE == "web"        # "Run pipeline" button; set MODE there
  variables:
    MODE: smoke
    CONFIRM: "yes"
  script:
    - umask 077
    - |
      {
        printf 'BASE_URL=%s\n'        "$BASE_URL"
        printf 'ALLOWED_TARGETS=%s\n' "$ALLOWED_TARGETS"
        printf 'MAX_VUS=%s\n'         "$MAX_VUS"
        printf 'APP_USERNAME=%s\n'    "$APP_USERNAME"
        printf 'APP_PASSWORD=%s\n'    "$APP_PASSWORD"
      } > .env
    - ./run-test.sh "$MODE"
  artifacts:
    when: always
    paths: [results/]
    expire_in: 30 days
```

### Jenkins: `Jenkinsfile`

Store the login as a **Username with password** credential with the ID `app-test-user`, and set
the agent label to one that has bash, Python 3 and k6 installed.

```groovy
pipeline {
  agent { label 'k6' }

  options {
    disableConcurrentBuilds()                 // one load test at a time
    timeout(time: 45, unit: 'MINUTES')
  }

  parameters {
    choice(name: 'MODE', choices: ['smoke', 'baseline', 'ramp', 'full', 'soak'], description: 'Test mode')
  }

  environment {
    BASE_URL        = 'https://staging.example.com'   // your test environment
    ALLOWED_TARGETS = 'staging.example.com'
    MAX_VUS         = '100'
    CONFIRM         = 'yes'
  }

  stages {
    stage('Write .env') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'app-test-user',
                                          usernameVariable: 'APP_USERNAME',
                                          passwordVariable: 'APP_PASSWORD')]) {
          sh '''
            umask 077
            {
              printf 'BASE_URL=%s\\n'        "$BASE_URL"
              printf 'ALLOWED_TARGETS=%s\\n' "$ALLOWED_TARGETS"
              printf 'MAX_VUS=%s\\n'         "$MAX_VUS"
              printf 'APP_USERNAME=%s\\n'    "$APP_USERNAME"
              printf 'APP_PASSWORD=%s\\n'    "$APP_PASSWORD"
            } > .env
          '''
        }
      }
    }

    stage('Run k6') {
      steps {
        sh './run-test.sh "$MODE"'
      }
    }
  }

  post {
    always {
      archiveArtifacts artifacts: 'results/**', allowEmptyArchive: true
    }
  }
}
```

To run smoke after each deploy, trigger this job from your deploy job with `MODE=smoke`. For a
nightly baseline, add a scheduled job (or a `parameterizedCron` trigger, if your Jenkins has the
Parameterized Scheduler plugin) that passes `MODE=baseline`.

---

## Tips

- **Results drift between runs** on shared environments. Compare several runs, not one.
- **VUs are not users.** Each VU waits for a response before sending the next request, so a slow
  endpoint gets fewer requests. Look at request counts as well as response times.
- **Load balancers:** if logins fail at random under the auth reliability check, sessions are
  probably not shared between servers (or a rate limit applies). That's a real finding.
- **CI:** smoke after each deployment, baseline nightly, and full only by hand before releases.
  Keep the `results/` artifacts so you can compare runs across releases.
- **Safeguards:** the allowed-target list and the VU cap exist so a big run can never hit production
  by mistake, even when the base URL is set in several places (`.env`, the shell, CI variables).

## License

MIT License

Copyright (c) 2026 Snehal

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and
associated documentation files (the "Software"), to deal in the Software without restriction,
including without limitation the rights to use, copy, modify, merge, publish, distribute,
sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or
substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT
NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND
NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM,
DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT
OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
