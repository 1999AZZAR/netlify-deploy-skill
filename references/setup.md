# Netlify Setup

Use this reference only when the current environment is not yet ready to run Netlify deploy commands.

## Minimum requirements

- Terminal command execution is available.
- The user can authenticate with Netlify.
- `npx` is available so the CLI can be invoked as `npx netlify`.

## Verify the CLI

```bash
npx netlify --version
```

If this fails because Node.js or `npx` is unavailable, install the required runtime before continuing.

## Authentication

Primary approach:

```bash
npx netlify login
npx netlify status
```

Alternative approach for non-browser environments:
- Set `NETLIFY_AUTH_TOKEN` in the shell or host environment.
- Generate tokens from Netlify personal access tokens in the user's account settings.

## Linked site status

Check whether the current directory is already linked:

```bash
npx netlify status
```

If it is not linked:

```bash
git remote show origin
npx netlify link --git-remote-url <REMOTE_URL>
```

If that does not find a matching site:

```bash
npx netlify init
```

## Network restrictions

Some hosts sandbox outbound network access. If Netlify commands fail with connectivity or DNS errors, rerun them with that host's elevated or unrestricted network mode when available.
