# Prompts

## Claude Code

`/pua:high-agency /pua:pua /superpowers:systematic-debugging /superpowers:verification-before-completion follow DEVELOPMENT-WORKFLOW.md to complete the
implementation`

`/high-agency /pua:pua /superpowers:systematic-debugging /superpowers:verification-before-completion check HANDOFF.md, follow DEVELOPMENT-WORKFLOW.md, continue to implement`

`/ralph-loop:ralph-loop "Follow DEVELOPMENT-WORKFLOW.md to resolve the oldest open issue. Never close the issue if it is not fully resolved. Output <promise>ALL RESOLVED</promise> if no open issue." --max-iterations 50 --completion-promise "ALL RESOLVED"`

`/ralph-loop:ralph-loop "Follow DEVELOPMENT-WORKFLOW.md to resolve the latest open issue. Never close the issue if it is not fully resolved. Output <promise>ALL RESOLVED</promise> if no open issue." --max-iterations 50 --completion-promise "ALL RESOLVED"`