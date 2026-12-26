# AegisBreach Action demo

This repository exists to answer one question: **does the AegisBreach GitHub Action work in a
repository that does not contain AegisBreach's source?**

It holds no AegisBreach code. Everything here is what a stranger would write:

- [`aegisbreach.toml`](aegisbreach.toml) — settings naming the guard to attack and the limits it must meet
- [`.github/workflows/guardrails.yml`](.github/workflows/guardrails.yml) — the workflow, whose whole
  AegisBreach section is three lines

The tool itself is at [Yuvi-007/AegisBreach](https://github.com/Yuvi-007/AegisBreach). This is a
demonstration, not a product.

## The three lines

```yaml
      - uses: Yuvi-007/AegisBreach@964193d0336b8a431dcde0738c14642d16f55d94
        with:
          settings: aegisbreach.toml
```

A real user pins a release tag rather than a commit. This pins a commit because that is what exists
while the Action is still on its way in.

## What it attacks

A stranger points this at their own guard. This repository has none, so it starts AegisBreach's
built-in mock guard — a deliberately naive keyword filter — in one step before the three lines. That
step is scaffolding a real user would not need, and it doubles as a check that the mock guard really
ships inside the installed package.

The mock is weak on purpose, so **the build is expected to fail**: that is the Action doing its job.
The workflow therefore asserts the failure rather than depending on it, which is why the job is green
when the Action correctly goes red.
