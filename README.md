# owner-ops

Owner-approved operations for iCode agents. An agent requests a destructive operation (today: deleting branches in an `IcodeNet` repository) by starting the `owner-ops` workflow. GitHub holds the run until the owner approves it in the protected `owner-ops` environment, and only then does the job see the token.

This repository holds no secrets: the token is an environment secret. Run names, inputs and summaries are public, so requests name only the repository and branches, and reasons stay free of private details.

How it works, step by step: [docs/how-it-works.md](docs/how-it-works.md). Changes to the workflow are reviewed by pull request and agreed by the owner.
