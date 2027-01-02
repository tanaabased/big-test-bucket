# Contributing

To change an issue form, start with the [sandbox overview](README.md) and work locally. You don't need to create a live issue to review a form.

## Install

Use Git and Bun. From your development directory:

```sh
# get the sandbox and install the locked development tools
git clone https://github.com/tanaabased/big-test-bucket.git
cd big-test-bucket
bun install --frozen-lockfile
```

## Development

Keep the task, bug and feature forms in sync with their Canon templates. Check the chooser alongside them. Preserve field IDs and required answers unless you've checked the change with the projects that consume them.

Leave the debug card preview, limerick and historical reports intact. Agent System uses the `agent-system-test-` prefix to identify disposable work. Don't rename it or clean up someone else's issues, labels, assignments or branches.

## Testing

```sh
# check JavaScript configuration and formatting
bun run lint
bun run format:check
```

Use `bun run format` to fix formatting and inspect the diff. Parse changed form YAML and compare the questions and required fields with the previous version. The projects using the sandbox own their live integration tests.

## Submitting changes

In your pull request, explain what changed, how you checked it and which external scenarios could be affected. Separate local results from live test evidence.
