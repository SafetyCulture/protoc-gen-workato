# Pull Request

<!-- Expectations for PRs:
https://safetyculture.atlassian.net/wiki/spaces/ENG/pages/2881716914/RFC66+Pull+Request+Code+Review+Standards
Review rules for this repo: REVIEW.md -->

## Summary

<!-- Short summary of what the PR does and a link to the Jira issue. -->

## Problem description

<!-- Description of the problem being solved. -->

## Pros/cons of approach implemented

## Shortcomings / trade-offs

## Testing

<!-- Commands run and results, or steps to test manually. For generator changes,
explain every .snapshots/ diff. -->

## Checklist

<!-- Does it make sense for this PR to be of this size? If the PR is large,
consider breaking it down into smaller incremental PRs. To check the box,
put an `x` in the box -->

- [ ] Is this PR a reasonable size?

<!-- If this PR is part of a broader set of changes, please provide a
deployment sequence that includes all relevant PRs, so that changes can be
reverted in the right order if a rollback were required. -->

- [ ] List deployment sequence with all relevant PRs.
  - ...

<!-- Does this PR cause breaking changes (plugin options, generated connector
output)? If so, it is your responsibility to check that other repositories are
not affected, or plan a deployment sequence. -->

- [ ] For breaking changes: I have confirmed that other repos are not affected, or I
  have planned a deployment sequence to address any impact.
- [ ] I have completed an AI self-review against `REVIEW.md` (local CodeRabbit/Claude
  review or `@coderabbitai review` on the draft).
- [ ] All CodeRabbit comments are addressed or explicitly rebutted, and review threads
  are resolved.
- [ ] The build and required checks pass before marking ready for review.

<!-- Respond to reviewer feedback before merging. Try to avoid taking feedback
personally. -->

---

**Code Review Guidelines** for Reviewers

- Try to review in a timely manner. Opinions/nitpicks should not be blockers.
- Overall design and approach should follow established patterns.
- Try to identify edge cases, over-engineering, lack of test coverage and complexity.
- If you don't feel qualified to review the code, pass it on to someone who is.
