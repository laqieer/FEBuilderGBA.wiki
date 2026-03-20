# Prompts

## Claude Code

`/pua:high-agency /pua:pua /superpowers:systematic-debugging /superpowers:verification-before-completion follow DEVELOPMENT-WORKFLOW.md to complete the
implementation`

`/ralph-loop:ralph-loop "Follow DEVELOPMENT-WORKFLOW.md to resolve the oldest open issue. Output <promise>ALL RESOLVED</promise> if no open issue." --max-iterations 50 --completion-promise "ALL RESOLVED"`