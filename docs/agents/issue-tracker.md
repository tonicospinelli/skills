# Issue tracker

The upstream GitHub repository, `mattpocock/skills`, handles bug reports and feedback on existing skills. The `tonicospinelli/skills` fork has GitHub Issues disabled. Follow [`CONTRIBUTING.md`](../../CONTRIBUTING.md) for request types that go to GitHub Discussions.

Develop the new vertical slice architecture skill in the fork. For feedback on a skill already maintained upstream, describe the observed failure from a real session and the expected behavior, as required by [`SCOPE.md`](../../SCOPE.md).

Pass `--repo mattpocock/skills` explicitly when reading or listing upstream issues with `gh`. Replace `123` with the issue number.

```sh
gh issue view 123 --repo mattpocock/skills --comments
gh issue list --repo mattpocock/skills --state open
```

Agents can draft contribution issues for the user to post. Check [`SCOPE.md`](../../SCOPE.md) and the contribution guidelines before drafting. Pull requests are limited to upstream collaborators. Use the project’s own tracker for specs and tickets about a separate project.
