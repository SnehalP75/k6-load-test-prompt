# Contributing

Thanks for helping improve the k6 Load Test Prompt! Issues and pull requests are welcome.

## Reporting a problem

Open an [issue](../../issues) and include:

- Which mode you used (agent or chat) and which AI assistant
- What you expected, and what happened instead
- The relevant output (k6 summary, error messages)

Remove passwords, tokens, internal URLs and any other private data before posting.

## Suggesting an improvement

Ideas that make the prompt work for more apps are especially welcome, for example new auth
flows, test types or CI/CD platforms. Open an issue first for bigger changes, so we can agree on
the approach.

## Making a change

1. Fork the repository and create a branch.
2. Edit `README.md`. The prompt lives in the `PROMPT` block.
3. Test your change at least once, in agent mode or chat mode, on an app you're allowed to
   load test (a local app or a public test API).
4. Open a pull request that explains what changed, why, and how you tested it.

## Guidelines

- Keep the prompt generic: no project-specific URLs, endpoints or credentials.
- Keep the safety rules: never production by default, the VU cap, the allowed-target list,
  secrets only in `.env` or a CI secret store, and asking before heavy runs.
- Plain language over jargon, so beginners can follow it.

By contributing, you agree that your contributions are licensed under the [MIT License](LICENSE).
