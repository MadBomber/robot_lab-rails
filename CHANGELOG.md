## [Unreleased]

### Changed

- Requires `robot_lab` 0.6.3 or newer (adds the `RobotLab::Delegate` tool and binds each tool in a robot's `local_tools` to that robot on every run).
- **Requires robot_lab 0.6.2 or newer.** robot_lab 0.6.2 applies the configured `ruby_llm.provider` to robots built without `provider:`, so `config.robot_lab.default_provider` now takes effect. The install generator's initializer and the docs no longer tell you to repeat the provider in every `RobotLab.build`.

### Fixed

- **`RobotLab::Job` is now defined** (an alias of `RobotLab::RailsIntegration::Job`). Generated jobs and the documented snippets referenced a constant that did not exist and raised `NameError`.
- **`rails g robot_lab:install` completes.** Its migration step was named `create_migration`, which shadowed the Rails generator method of the same name and raised `ArgumentError` after writing only the initializer.
- **`config.robot_lab.default_model` / `default_provider` no longer crash boot.** They are written to `RobotLab.config.ruby_llm.model` / `.provider` by the new `RailsIntegration::Configurator`.
- **`app/robots` and `app/tools` autoload paths resolve against the application root**, not the gem's directory.
- **The gem loads in an app that has not yet loaded ActiveJob**; it now requires `active_job` before defining the job class.
- **`RobotLab::Job` offers the robot its tools.** The job called `robot.run` without `tools:`, and `Robot#run` sends none by default, so a robot built with `local_tools:` never called them from a job. The job now passes `tools: :inherit` unless `tools:` is given at enqueue time.
- **`rails g robot_lab:robot NAME --tools=a,b`** accepts comma- or space-separated tool names.

## [0.6.1] - 2026-11-19

### Changed

- **Minimum Ruby raised to 4.0.9.** `required_ruby_version` is now `>= 4.0.9` (was `>= 3.2.0`), and a `.ruby-version` file pins development to 4.0.9.
- **Requires `robot_lab ~> 0.6`** (was `~> 0.3.0`). Verified against robot_lab 0.6.1 and ruby_llm 2.2.3; no code changes were needed.

## [0.2.8] - 2026-09-09

Released in lockstep with `robot_lab` core v0.2.8: this gem now resolves the released core gem from RubyGems instead of the local sibling checkout (local-path development remains available via `BUNDLE_GEMFILE=Gemfile.local`). Also in this release: 6 reek false positives annotated inline, reek added to the development bundle, and gem lifecycle moved to asgard with `RAILS_ROOT` set for the Rails-aware quality gates.

### Added
- `.loki` Asgard task file: `test`, `rubocop`, `rubocop_fix`, `flog`, `flay`, `quality`, `build`, `install`, `release`, and `console` tasks via the Asgard task runner
- `flay_check` Rake task: structural code duplication gate (mass threshold 50); integrated into the `quality` Rake task
- `flay` and `minitest-reporters` gems added to development dependencies
- `test_output.txt`, `flay_output.txt`, `flog_output.txt`, and `rubocop_output.txt` added to `.gitignore`

### Changed
- `test/test_helper.rb`: test output redirected to `test_output.txt` via `$stdout` reassignment; `TerminalSummaryReporter` prints a single PASS/FAIL summary line to the terminal
- `Rakefile`: `rubocop` and `rubocop_fix` tasks removed (now owned by Asgard); `flay_check` integrated into the `quality` gate

## [0.2.1] - 2026-05-19

### Added
- Rails Engine — autoloads `app/robots/` and `app/tools/` in the host application via Zeitwerk
- Railtie — wires `RobotLab.config.logger` to `Rails.logger` on boot and applies Rails-specific defaults
- `RobotLab::Job` (`RobotLab::RailsIntegration::Job`) — ActiveJob base class handling robot-class resolution, `RobotLabThread` persistence, Turbo Stream wiring, and completion/error broadcasting
- `robot_class` DSL on `RobotLab::Job` subclasses — binds a dedicated job to a specific robot class without requiring `robot_class:` at enqueue time
- `TurboStreamCallbacks` — streams content tokens and tool-call badges to `#robot_response` and `#robot_tools` targets in real time; graceful no-op when `turbo-rails` is absent
- Generator `robot_lab:install` — creates initializer, migration, models (`RobotLabThread`, `RobotLabResult`), `RobotRunJob`, and `app/robots/` / `app/tools/` directories
- Generator `robot_lab:robot NAME` — generates a robot class stub in `app/robots/`
- Generator `robot_lab:job NAME [--queue QUEUE]` — generates a dedicated job subclass pre-bound to a robot class
- Default retry/discard policy on `RobotLab::Job`: `retry_on StandardError` (3 attempts, 5 s wait); `discard_on ActiveJob::DeserializationError`

### Changed
- Version synchronized with robot_lab core 0.2.1

## [0.1.0] - 2026-05-07

- Initial release
