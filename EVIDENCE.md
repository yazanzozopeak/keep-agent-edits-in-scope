# Evidence and validation

The skill addresses reports of [unwanted edits despite instructions](https://www.reddit.com/r/ClaudeAI/comments/1su5pto/claude_code_ignoring_instructions_and_making/) and [difficulty reviewing large agent diffs](https://www.reddit.com/r/ClaudeAI/comments/1ygau6c/how_do_you_review_a_claude_code_change_that/). These are anecdotal reports, not a frequency estimate. Git commands follow [git-status](https://git-scm.com/docs/git-status) and [git-diff](https://git-scm.com/docs/git-diff).

In a disposable repository, the Git workflow distinguished newly staged scope drift, preserved an untracked user file and a pre-existing staged change, and detected an intentional overwrite of a user hunk close to the requested edit despite identical porcelain status. These checks exercise Git's behavior, not agent accuracy across models or repositories.
