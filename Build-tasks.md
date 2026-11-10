Each build task starts with a file pattern. When that pattern matches one or more files, Build knows which command to run.

Examples:

- `images/*.jpg` matches JPEG files directly inside `images/`
- `script/**/*.es6` matches ES6 files anywhere under `script/`
- `asset/**/*` matches every file under `asset/`

For one-off builds, Build checks each pattern in turn and runs the matching tasks once.
For watch mode, Build keeps checking the same patterns and reruns tasks when the modification time of a matched file changes.

## INI task format

In `build.ini`, each task is a section:

```ini
[script/**/*.es6]
name=Bundle JavaScript
require=node_modules/.bin/esbuild >=0.17, node >=18
execute=./node_modules/.bin/esbuild ./script/app.es6 --bundle --sourcemap --outfile=./www/script.js
```

The section name is the glob pattern.

The supported keys are:

- `name`: optional label used in success output
- `require`: optional comma-separated list of command/version pairs
- `execute`: required command line to run
- `run-once`: optional boolean; defaults to `false`

If `name` is omitted, Build logs the command instead.

If `require` is omitted, the task still runs, but Build will not check the environment first.

## The `require` line

The `require` line is a comma-separated list. Each item contains a command name followed by an optional version constraint.

```ini
require=node >=18, sass >=1.6, vendor/bin/sync ^1.3
```

These version constraints use Composer semver rules.

If the version is omitted, it defaults to `*`, which means “the command only needs to exist”.

```ini
require=esbuild, vendor/bin/sitemap ^1.0
```

## Locally installed commands

Build puts the project's `node_modules/.bin` at the front of PATH while checking requirements and running tasks. That means we can use the command name for a locally installed tool:

```ini
[script/**/*.es6]
name=Bundle JavaScript
require=esbuild >=0.17, node >=18
execute=esbuild ./script/app.es6 --bundle --sourcemap --outfile=./www/script.js
```

An explicit path such as `./node_modules/.bin/esbuild` still works too. See [[installing client-side packages]] for how Build gets the packages ready before checking these requirements.

## The `execute` line

The `execute` line is split into the command and its arguments.

```ini
execute=sass ./style/style.scss ./www/style.css
```

Quoted arguments are supported:

```ini
execute=./node_modules/.bin/esbuild "script/my cool script.es6" --bundle --outfile=./www/script.js
```

There are a few parser rules to be aware of:

- `execute` is required
- the command part may not be empty
- quoted arguments must be terminated correctly
- the line may not contain `;`, `#`, or line breaks

Those restrictions keep the configuration focused on one command invocation per task.

## Running a task once per session

Setup commands such as creating asset symlinks often only need to run once, even when other tasks keep watching for changes. Add `run-once=true` directly to the task:

```ini
[asset/**/*]
name=Publish static assets
require=vendor/bin/sync ^1.3
execute=vendor/bin/sync ./asset ./www/asset --symlink
run-once=true
```

The task runs when its pattern first matches at least one file. After its first successful execution, Build stops scanning that task's files and skips its command for the rest of the watch session. Other tasks continue rebuilding normally, including tasks that match the same files.

If the pattern matches nothing, the task waits for matching files to appear. A failed execution does not mark the task as completed: when watching continues, it can retry after matching files change. There is no automatic retry without a file change.

Restarting Build starts a new session, so the task can run again. Completion is not saved between invocations. Without `--watch`, it behaves like an ordinary task in the single build pass.

Omit `run-once` or set `run-once=false` to keep normal rebuilding behaviour. INI accepts `true` or `false`; other values are rejected. In JSON, use a boolean `"run-once": true` directly on the task, as shown in [[JSON configuration example]].

Mode files can override this setting in either direction. See [[different environments]].

## Missing commands

If Build cannot find a task's executable, it reports the command from the configuration:

```text
Error: The required command can not be found (./node_modules/.bin/something)
```

Check the `execute` line for a misspelt command or path. Relative paths are resolved from the project's working directory. Command names are looked up on PATH, with the project's `node_modules/.bin` added first.

For npm tools, check that the package is declared in `package.json` and install the project's dependencies with `npm install`. Build prints links to the Node.js and npm installation guides alongside the error. See [[installing client-side packages]] for the automatic package check.

If the script exists but still cannot be launched, check its executable permissions and whether its interpreter is installed. A launch failure does not always mean the script file itself is missing. Commands that start but exit unsuccessfully remain task execution failures.

## Full INI example

```ini
[script/**/*.es6]
name=Bundle JavaScript
require=node_modules/.bin/esbuild >=0.17, node >=18
execute=./node_modules/.bin/esbuild ./script/app.es6 --bundle --sourcemap --outfile=./www/script.js

[style/**/*.scss]
name=Compile Sass
require=sass >=1.6
execute=sass ./style/style.scss ./www/style.css

[page/**/*.php]
name=Generate sitemap
require=vendor/bin/sitemap ^1.0
execute=php vendor/bin/sitemap src/page www/sitemap.xml
```

## JSON is still supported

If a project already uses JSON, the same concepts are available through `build.json`, with `require` and `execute` written as nested objects.

See [[JSON configuration example]] for a complete example.

---

Next, move on to [[different environments]] to see how task definitions are overridden per mode.
