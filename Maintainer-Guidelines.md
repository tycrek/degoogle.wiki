### Don't merge README edits

- The [build script] is responsible for any edits to the README.
- The [README Protection Action] should block any PR's that try to edit the README.
- The README is also protected by the [`CODEOWNERS`] file, and is owned by [@degoogle-bot]

[build script]: https://github.com/tycrek/degoogle/blob/master/.github/workflows/build.yml
[README Protection Action]: https://github.com/tycrek/degoogle/blob/master/.github/workflows/readme-protection.yml
[`CODEOWNERS`]: https://github.com/tycrek/degoogle/blob/master/.github/CODEOWNERS#L14-L15
[@degoogle-bot]: https://github.com/degoogle-bot

### Be objective when considering a submission or removal request

- Any claims should be backed up by evidence.
- Opinions of others should be respected, but not considered as evidence.

### Submissions by project owners of their own projects

These should be considered more carefully, especially in the case of for-profit projects.

### Build script edits must be reviewed by @tycrek

GitHub should email me directly for these but feel free to ping me if I miss any.

# General advice

- for mobile apps, when source code is available, ensure that the repo is reasonably up to date with currently supported OS versions and support schedules. For example, it may not be a great idea to accept an app that hasn’t received an update in 8 years.
- The [Useful-Forks](https://useful-forks.github.io/) project can help maintainers find updated forks of projects.
- Users are welcome to submit via Issues, and maintainers should be the ones to open a PR if a user has not. Not every GitHub user is a developer comfortable with using Pull Requests.