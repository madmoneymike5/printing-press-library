# Review Stack

This repository uses the central review stack at `madmoneymike5/review-stack-control`.

Order:

1. Native type, lint, test, and build gates.
2. OpenGrep, Gitleaks, and Trivy blocking checks.
3. CodeRabbit hosted PR review, plus optional local CodeRabbit CLI or Codex review; all are advisory.
4. Human review remains the merge decision for changes that require judgment.

The weekly TruffleHog workflow is deliberately separate from normal pull-request checks.
