# Contributing

Thanks for helping. Pull requests and issues are welcome.

## Run it locally

```bash
git clone https://github.com/navbuildz/multi-account-gmail-mcp.git
cd multi-account-gmail-mcp
npm install
cp .env.example .env
npm run dev
```

You need a Google Cloud project with the Gmail API enabled and an OAuth client; the README's setup guide walks through it.

## Before you open a pull request

1. Keep the change focused: one fix or one feature.
2. Run `npm run build` and make sure it compiles.
3. If you touch the unsubscribe parser, add a case to `test/unsubscribe-parse.test.ts`.
4. Describe what you changed and why in the pull request.

## Ideas that are open

See the checklist under Contributing in the README: attachment download, a `delete_email` tool, `mark_as_read` and `mark_as_unread`, `remove_label`, and Google Workspace accounts.

## Security

If you find a security problem, please open a private security advisory on GitHub instead of a public issue.
