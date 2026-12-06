# owner-ops

Owner-approved operations for iCode agents. An agent requests a destructive operation (today: deleting branches in an `IcodeNet` repository) by starting the `owner-ops` workflow. GitHub holds the run until the owner approves it in the protected `owner-ops` environment, and only then does the job see the token.

This repository holds no secrets: the token is an environment secret. Run names, inputs and summaries are public, so requests name only the repository and branches, and reasons stay free of private details.

Setup, usage and rules: `docs/owner-ops/README.md` in the iCode head office (IcodeNet/icode-hq). Changes to the workflow are reviewed by PR and approved by the owner.
