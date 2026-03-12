# AGENTS.md — pnotifier

Cloud-hosted service that reads Google Calendar events, parses notification
instructions from event descriptions, and sends templated emails on schedule.
Written in Perl 5.40+.

## Project Structure

```
pnotifier/
├── lib/PNotifier/        # Application modules
│   ├── Calendar.pm       # Google Calendar API integration
│   ├── Mailer.pm         # Email composition and sending
│   ├── Config.pm         # YAML config / template loading
│   └── ...
├── bin/pnotifier         # Main entry-point script
├── t/                    # Tests (*.t files)
│   ├── unit/             # Unit tests
│   └── integration/      # Integration / end-to-end tests
├── config/               # YAML email templates and app config
├── Build.PL              # Module::Build build script
├── cpanfile              # Dependency declarations
├── .perlcriticrc         # Perl::Critic policy config
├── .perltidyrc           # Perl::Tidy formatting config
└── AGENTS.md             # This file
```

## Build & Run Commands

```bash
# Install dependencies (via cpanm + cpanfile)
cpanm --installdeps .

# Build
perl Build.PL
./Build

# Run the service
perl bin/pnotifier --config config/app.yaml
```

## Test Commands

```bash
# Run the full test suite
prove -lr t/

# Run a single test file
prove -lv t/unit/config.t

# Run tests matching a pattern (via shell glob)
prove -lv t/unit/calendar_*.t

# Run only unit tests
prove -lr t/unit/

# Run only integration tests
prove -lr t/integration/

# Run tests with verbose TAP output
prove -lv t/

# Run a single test directly (useful for debugging)
perl -Ilib t/unit/config.t
```

Key flags: `-l` adds `lib/` to `@INC`, `-r` recurses into subdirectories,
`-v` enables verbose output.

## Lint & Format Commands

```bash
# Lint all Perl files with Perl::Critic
perlcritic lib/ bin/ t/

# Lint a single file
perlcritic lib/PNotifier/Calendar.pm

# Auto-format a file in place
perltidy -b lib/PNotifier/Calendar.pm

# Check formatting without modifying (exit 1 if changes needed)
perltidy -st lib/PNotifier/Calendar.pm | diff - lib/PNotifier/Calendar.pm

# Syntax check without running
perl -c -Ilib lib/PNotifier/Calendar.pm
```

## Code Style Guidelines

### Perl Version & Pragmas

Every `.pm` and `.pl` file MUST begin with:

```perl
use v5.40;
use warnings;
```

`use v5.40` enables: `strict`, `say`, `signatures`, `feature 'class'` (if
needed later), `try/catch`, `defer`, `for_list`, and disables indirect
object syntax. Do NOT add redundant `use strict` or `use feature` lines.

### Subroutine Signatures

Always use native signatures — never `@_` unpacking:

```perl
sub send_email ($to, $subject, $body, %opts) { ... }
```

### Naming Conventions

| Element          | Convention          | Example                      |
|------------------|---------------------|------------------------------|
| Packages         | CamelCase           | `PNotifier::Calendar`        |
| Subroutines      | snake_case          | `fetch_events`               |
| Variables        | snake_case          | `$event_list`, `@templates`  |
| Constants        | UPPER_SNAKE_CASE    | `$MAX_RETRIES`               |
| Hash keys        | snake_case          | `$config->{smtp_host}`       |
| File names (.pm) | CamelCase           | `Calendar.pm`                |
| File names (.t)  | snake_case          | `calendar_parse.t`           |
| Private subs     | leading underscore  | `_build_mime_message`        |

### Imports & Module Loading

- Use `use` for compile-time loading (the common case).
- Import only what you need: `use List::Util qw(any first);`
- Group imports in this order, separated by blank lines:
  1. Pragmas (`use v5.40; use warnings;`)
  2. Core modules (`use File::Spec;`)
  3. CPAN modules (`use YAML::XS qw(LoadFile);`)
  4. Project modules (`use PNotifier::Config;`)
- Never use `require` unless you need conditional/runtime loading.

### Error Handling

Use `try/catch` (native in 5.40) for recoverable errors:

```perl
try {
    my $data = fetch_calendar_events($calendar_id);
    process_events($data);
} catch ($e) {
    log_error("Calendar fetch failed: $e");
    # decide: retry, skip, or die
}
```

Use `die` / `Carp::croak` for unrecoverable programming errors.
Never silently swallow exceptions. Always log or propagate.

### Formatting Rules (perltidy)

Follow the `.perltidyrc` in the repo root. Key settings:

- 4-space indentation, no tabs
- Opening brace on the same line (K&R style)
- Max line length: 100 characters
- Cuddled `else`: `} else {`
- Vertical alignment of `=>` in hashes

### Writing Tests (Test2::V0)

```perl
use v5.40;
use warnings;
use Test2::V0;

use PNotifier::Config;

subtest 'loads valid YAML config' => sub {
    my $cfg = PNotifier::Config::load('t/fixtures/sample.yaml');
    is($cfg->{smtp_host}, 'mail.example.com', 'smtp_host parsed');
    ok(exists $cfg->{templates}, 'templates key present');
};

done_testing;
```

- One `done_testing` at the end of every test file.
- Use `subtest` to group related assertions.
- Use `is` for equality, `ok` for boolean, `like` for regex matching.
- Place test fixture files in `t/fixtures/`.
- Name test files to mirror the module they test:
  `lib/PNotifier/Calendar.pm` -> `t/unit/calendar.t`

### Perl::Critic Policy

Target severity: `stern` (level 4). Key policies enforced:

- `ProhibitUnusedVariables`
- `RequireUseWarnings`
- `ProhibitBarewordFileHandles`
- `ProhibitStringyEval`
- `RequireCheckedSyscalls` — always check return values of `open`, `close`, etc.

### General Principles

- Keep subroutines short — under 40 lines if possible.
- Prefer hashes/hashrefs for anything with more than 2-3 named parameters.
- Use `Carp::croak` instead of `die` in library code (reports caller's location).
- Return early to avoid deep nesting.
- Configuration (YAML) should be validated at load time, not at use time.
- Log with structured context: `log_error("msg", calendar_id => $id)`.
- No global mutable state; pass dependencies as arguments.
