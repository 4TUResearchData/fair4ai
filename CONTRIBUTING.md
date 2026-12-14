# Contributing Guidelines

Thanks for your interest in contributing to **fair4ai**! 🎉
We welcome code, documentation, bug reports, and ideas.

## How to contribute

- **Report a bug or request a feature** by [opening an issue](https://github.com/4TUResearchData/fair4ai/issues).
- **Contribute code** by picking an open issue or proposing a new one, then
  opening a pull request from a fork.

## Sign your work (required)

Every contribution to fair4ai is accepted under our
[Contributor License Agreement](./CLA.md). You accept it by **signing off**
your commits with a **verified signature** — there is no form to fill in.

1. **Set up signing once** (GPG or SSH), so GitHub marks your commits
   **Verified**:

   ```bash
   git config --global commit.gpgsign true
   ```

   New to this? See GitHub's guide to
   [commit signature verification](https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification).

2. **Sign off every commit** with `-s`:

   ```bash
   git commit -s -m "your message"
   ```

   This adds a `Signed-off-by: Your Name <your.email>` line using your git
   `user.name` and `user.email`. They must match the commit author.

Both the **sign-off** and a **verified signature** are checked automatically on
every pull request ([the CLA workflow](./.github/workflows/cla.yml)). A commit
missing either one cannot be merged. To fix existing commits:

```bash
git rebase --signoff HEAD~<n>   # add sign-off to the last <n> commits
git push --force-with-lease
```

## Pull requests

1. Work from a **fork** and a feature branch.
2. Keep changes focused; write clear commit messages. When it fits, follow
   [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`,
   `fix:`, `docs:` …).
3. Open a PR against `main`, describe what and why, and link the related issue.
4. Make sure the CLA check and other CI are green.

⚠️ **Do not open an issue or PR for a security vulnerability.** Report it
privately — see [SECURITY.md](./SECURITY.md) if present, or contact the
maintainers.

## Use of AI tools

AI-assisted contributions are welcome and reviewed on the same merits as any
other. You are responsible for what you submit: review and test it, be able to
explain it, and make sure it is compatible with the
[Apache License 2.0](./LICENSE). Disclosure is encouraged (there is a field in
the PR template) but not required.

## License

Contributions are accepted under the project's licence, the
[Apache License 2.0](./LICENSE), plus the grants in the [CLA](./CLA.md).

---

💡 By contributing you help build a positive, supportive community. Thank you!
