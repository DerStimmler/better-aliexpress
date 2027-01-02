# CodeRabbit

Configured in `.coderabbit.yaml`. It reviews a PR once when it opens or is marked ready, not on later pushes, and posts
no status check. Reviews are rate limited per hour.

- After opening a PR or marking it ready, check that CodeRabbit started a review. If it has not within 5 minutes,
  comment `@coderabbitai review` once.
- On a rate limit, don't retry right away. Tell the user.
- Verify each finding before changing code. If you reject one, reply with the reason.
- After fixes, push the whole batch first, then comment `@coderabbitai review` if another review is needed.
- Don't call a PR reviewed unless CodeRabbit posted a review.
