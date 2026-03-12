# TODO — pnotifier

## Phase 1: Project Scaffolding

- [ ] Initialize git repo and create `.gitignore` (ignoring `_build/`, `blib/`, `*.bak`, `*.tdy`)
- [ ] Create `Build.PL` with Module::Build configuration
- [ ] Create `cpanfile` with initial dependencies (YAML::XS, Test2::V0)
- [ ] Add `.perltidyrc` and `.perlcriticrc` config files
- [ ] Create directory structure: `lib/PNotifier/`, `bin/`, `t/unit/`, `t/integration/`, `t/fixtures/`, `config/`
- [ ] Write a minimal `bin/pnotifier` that just prints a usage message
- [ ] Verify `perl Build.PL && ./Build && prove -lr t/` works end to end (even with zero tests)

## Phase 2: Configuration Loading

- [ ] Design the YAML config schema (smtp settings, calendar credentials path, poll interval, log level)
- [ ] Write `lib/PNotifier/Config.pm` — load and validate a YAML config file
- [ ] Validate required keys at load time, `croak` on missing/invalid values
- [ ] Write `t/unit/config.t` with valid config, missing keys, and malformed YAML cases
- [ ] Create a sample `config/app.yaml.example` with commented fields
- [ ] Wire `bin/pnotifier` to accept `--config <path>` via Getopt::Long

## Phase 3: Email Template System

- [ ] Design the YAML template format (subject, body with placeholders, recipient defaults)
- [ ] Write `lib/PNotifier/Template.pm` — load templates from config dir and render with variable substitution
- [ ] Handle missing placeholders gracefully (warn, don't crash)
- [ ] Write `t/unit/template.t` — rendering, missing vars, multiple templates
- [ ] Create sample template files in `config/templates/`

## Phase 4: Email Sending (Mailer)

- [ ] Write `lib/PNotifier/Mailer.pm` — compose and send MIME email via SMTP
- [ ] Support TLS/STARTTLS and authentication (Email::Sender + Email::MIME)
- [ ] Accept a rendered template (subject + body) and recipient, return success/failure
- [ ] Write `t/unit/mailer.t` with a mock transport (Email::Sender::Transport::Test)
- [ ] Test: correct headers, body encoding, TLS config passed through

## Phase 5: Google Calendar Integration

- [ ] Create a Google Cloud project and set up OAuth2 credentials (document steps in README)
- [ ] Write `lib/PNotifier/Calendar.pm` — authenticate and fetch upcoming events
- [ ] Implement OAuth2 token refresh flow (store refresh token locally)
- [ ] Parse event descriptions for notification instructions (define a mini-syntax, e.g. `pnotify: template=invoice to=client@example.com`)
- [ ] Write `t/unit/calendar.t` — test description parsing with fixture data (mock the API)
- [ ] Handle API errors, rate limits, and empty calendars gracefully

## Phase 6: Event Description Parser

- [ ] Define the instruction syntax formally (document in README)
- [ ] Write `lib/PNotifier/Parser.pm` — extract notification directives from event description text
- [ ] Support fields: template name, recipient(s), extra template variables
- [ ] Write `t/unit/parser.t` — valid directives, missing fields, multiple directives, garbage input
- [ ] Return structured hashrefs ready to feed into Template + Mailer

## Phase 7: Scheduling & Main Loop

- [ ] Write the main loop in `bin/pnotifier`: poll calendar → parse events → check schedule → send
- [ ] Determine "should this notification fire now?" logic (event date vs current time, avoid duplicates)
- [ ] Track sent notifications to avoid re-sending (simple state file or SQLite)
- [ ] Write `lib/PNotifier/State.pm` — load/save notification-sent state
- [ ] Write `t/unit/state.t` — mark sent, check duplicates, state file corruption
- [ ] Make poll interval configurable, add a clean shutdown on SIGTERM/SIGINT

## Phase 8: Logging

- [ ] Write `lib/PNotifier/Logger.pm` — structured logging (timestamp, level, context fields)
- [ ] Support log levels: debug, info, warn, error
- [ ] Log to STDERR by default, support file output via config
- [ ] Replace all `say`/`warn` calls across the codebase with Logger calls
- [ ] Write `t/unit/logger.t` — output format, level filtering

## Phase 9: Error Handling & Resilience

- [ ] Add retry logic for transient failures (SMTP timeouts, Calendar API 5xx)
- [ ] Write `lib/PNotifier/Retry.pm` — exponential backoff with max attempts
- [ ] Ensure one failed notification doesn't block others in the same poll cycle
- [ ] Add a dead-letter log for permanently failed notifications
- [ ] Write `t/unit/retry.t` — backoff timing, max attempts, success-after-retry

## Phase 10: Integration Tests

- [ ] Write `t/integration/config_to_template.t` — load config, render template, verify output
- [ ] Write `t/integration/parse_and_send.t` — parse fixture event → render → send to mock transport
- [ ] Write `t/integration/full_cycle.t` — full poll-parse-render-send cycle with all components mocked
- [ ] Create realistic fixture data (sample calendar JSON responses, config files)

## Phase 11: Deployment & Packaging

- [ ] Write a systemd unit file for running as a service
- [ ] Document deployment steps in README (VM setup, Perl deps, config, credentials)
- [ ] Add a health-check mechanism (e.g. touch a heartbeat file each cycle)
- [ ] Write a `Dockerfile` if container deployment is desired
- [ ] Set up credential storage securely (file permissions, avoid secrets in config)

## Phase 12: Polish

- [ ] Write a proper README.md with project description, setup, and usage
- [ ] Run `perlcritic` at severity 4 across the whole codebase and fix all violations
- [ ] Run `perltidy` on all `.pm` and `.pl` files
- [ ] Review all error messages for clarity (would you understand them at 2am?)
- [ ] Add `--dry-run` flag to `bin/pnotifier` (do everything except actually send email)
- [ ] Add `--once` flag to run a single poll cycle and exit (useful for cron or testing)
