# Contributing

Thanks for your interest in Journease. The project is at the planning stage, so the most useful contributions right now are feedback on the [vision](docs/vision.md), the [product plan](docs/product-plan.md), and the [data model](docs/data-model.md).

The full process is in [docs/sdlc.md](docs/sdlc.md). This page is the short version.

## Before you start

- Check existing issues, and open one before starting anything larger than a small fix, so the approach can be agreed first.
- The project has chosen the MIT License, and the `LICENSE` file has not been added yet. Until it is, please hold off on substantial code contributions.

## Workflow

1. Create a branch from `main` named `<type>/<short-topic>`, for example `feat/flow-highlight` or `docs/data-model`.
2. Make a focused change. One concern per pull request.
3. Write commits in [Conventional Commits](https://www.conventionalcommits.org/) form: `type(scope): summary`.
   - Types: `feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `perf`, `build`, `ci`
   - Scopes: `core`, `web`, `storage`, `auth`, `infra`
4. Open a draft pull request early and fill in the template. Link the issue with `Closes #123`.
5. Mark it ready when checks pass. Pull requests are squash merged, and the title becomes the commit message.

## Expectations for a change

- Tests cover new behavior, especially anything in `core`.
- Interface changes work with the keyboard and include a screenshot or short recording.
- User-visible changes add a line to `CHANGELOG.md` under "Unreleased".
- Documentation is updated in the same pull request.

## Changes to the data model

Map files outlive app releases, so these get extra care.

- Label the issue and pull request `schema-change`.
- Update [docs/data-model.md](docs/data-model.md) in the same pull request.
- If older readers would misread the new shape, bump `schemaVersion` and include a migration, fixtures for both versions, and a migration test.
- For changes with wide effect, propose an [ADR](docs/adr/README.md) first.

## Reporting bugs and suggesting features

Use the issue templates. For bugs, a map file that reproduces the problem is the most helpful thing you can attach, with anything private removed.

## Security

Please do not open a public issue for a security problem. Use GitHub's private vulnerability reporting on this repository.
