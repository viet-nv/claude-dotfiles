---
description: Implement a feature using the 3-agent pipeline (develop → review → test)
---

Implement the following feature using the multi-agent pipeline:

$ARGUMENTS

## Workflow:
1. Use the **senior-developer** agent to implement the feature
2. Use the **senior-reviewer** agent to review the changes
3. If reviewer found critical issues, use **senior-developer** again to fix them
4. Use the **senior-tester** agent to write and run tests
5. If tests fail, use **senior-developer** to fix, then re-run **senior-tester**
6. Maximum 3 rounds. Summarize the final status.

## Final report:
After all agents complete, provide:
- What was implemented
- Issues found and fixed during review
- Test results and coverage
- Any remaining TODOs
```

## How to Use

In Claude Code, just run:
```
/implement-feature Add Merkl reward claiming endpoint for KyberEarn
```

Claude will automatically chain the 3 agents in sequence. You can also invoke them individually:
```
Use the senior-reviewer agent to review my last commit
```
```
Use the senior-tester agent to add tests for the limit order service
